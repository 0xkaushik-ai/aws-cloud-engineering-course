# Chapter 04 · CI/CD Pipelines

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Chapter 01 · Infrastructure as Code with CloudFormation](01-iac-with-cloudformation.md), [Chapter 03 · AWS CDK](03-aws-cdk.md), [Associate 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md), [Associate 09 · S3 Advanced](../02-Associate/09-s3-advanced.md); a GitHub account and basic Git
> **Exam relevance:** DOP-C02 Domain 1 (SDLC Automation: the largest domain) and Domain 6 (Security and Compliance: pipeline credentials); DVA-C02 Domain 3 (Deployment with CodeBuild/CodePipeline); SCS-C02 Domain 4 (federated access for workloads)

## Learning objectives

By the end of this chapter you can:

- Tell continuous integration, continuous delivery and continuous deployment apart, and say which one a team actually needs.
- Lay out the stages of a production pipeline and what each one must prove before the next runs.
- Let GitHub Actions deploy to AWS with OIDC federation and a tightly scoped IAM role, with no long-lived access keys anywhere.
- Build with CodeBuild using a `buildspec.yml`, and orchestrate with CodePipeline (V2), including artifact storage in S3.
- Promote one build artifact through dev, staging and production, with a manual approval gate.
- Secure the pipeline itself: least-privilege roles, protected branches, cross-account deployment and supply-chain controls.

---

## 1. Theory

### 1.1 CI, continuous delivery and continuous deployment

The three terms are related but they are not synonyms, and the exam tests the difference.

| Practice | What it means | Ends with | Human in the loop? |
|---|---|---|---|
| **Continuous integration (CI)** | Every push is merged often and automatically built and tested | A tested, versioned artifact | No (but people review pull requests) |
| **Continuous delivery** | Every change that passes CI is *deployable* and is deployed automatically to pre-production | An artifact that *can* go to production at the push of a button | Yes: a person (or a change window) approves production |
| **Continuous deployment** | Every change that passes all automated stages goes to production with no manual step | Production running the change | No |

```
  commit ─▶ build ─▶ unit test ─▶ package ─▶ deploy dev ─▶ integration tests ─▶ deploy staging ─▶ [approve?] ─▶ deploy prod
  └──────────── continuous integration ────────────┘
  └───────────────────────── continuous delivery (manual approval before prod) ──────────────────────────────┘
  └───────────────────────── continuous deployment (no manual approval; automated checks only) ──────────────┘
```

An analogy: CI is a kitchen where every dish is tasted as soon as it is made. Continuous delivery is plating it and keeping it under the heat lamp, ready for the waiter. Continuous deployment is a conveyor belt straight to the table, with sensors instead of a waiter.

**Which one do you need?** Continuous deployment needs strong automated tests, good monitoring and automatic rollback (Chapter 15). Without those, it just ships bugs faster. Regulated teams often stop at continuous delivery because an auditor wants a named approver. Both are valid; what is *not* valid is "CI" that runs tests nobody looks at and a manual production deploy from a laptop.

### 1.2 Pipeline stages and what each must prove

| Stage | Typical tools | Must prove | Fails when |
|---|---|---|---|
| **Source** | GitHub, GitLab, CodeCommit, S3 | Which exact commit is being built | Webhook missing, branch filter wrong |
| **Build** | CodeBuild, GitHub Actions runner | Code compiles, dependencies resolve | Compile error, dependency not found |
| **Static checks** | Linters, `cfn-lint`, `cdk synth` + cdk-nag, `terraform validate`, gitleaks (Chapter 09) | Style, IaC rules, no secrets in code | Rule violation |
| **Unit test** | Jest, pytest, JUnit | Logic is correct in isolation | Test failure, coverage below threshold |
| **Package** | `docker build`, zip, `cdk synth` | A single immutable artifact with a version | Build not reproducible |
| **Security scan** | ECR/Inspector scan (Chapter 05), SCA, SAST | No critical vulnerabilities | CVE above threshold |
| **Deploy (dev)** | CloudFormation, CDK, Terraform, ECS, CodeDeploy | The artifact deploys cleanly | Stack rollback |
| **Integration / smoke test** | Postman/newman, pytest against an endpoint | The deployed system works end to end | HTTP 5xx, timeouts |
| **Approval** | CodePipeline manual approval, GitHub environment reviewers | A human or a change window said yes | Rejected or timed out |
| **Deploy (prod)** | Same tool as dev, different account | Same artifact, now in production | Alarms fire during bake time |

Two rules make this work:

1. **Build once, deploy many.** The artifact produced in the Package stage (a container image digest, a zip with a hash, a synthesized template) is the *same bytes* promoted to every environment. Rebuilding per environment means production runs something that was never tested.
2. **Fail fast and cheap first.** Order stages so the cheapest, most likely failures (lint, unit tests) run before the expensive ones (deploys, integration tests).

### 1.3 The credential problem, and OIDC federation

A pipeline that deploys to AWS needs AWS credentials. The old pattern was an IAM user with an access key pasted into the CI system's secret store. That key:

- never expires unless someone rotates it,
- works from anywhere on the internet if it leaks,
- is shared by every job and every branch in the repository,
- shows up in CloudTrail as one user, so you cannot tell which workflow did what.

**OpenID Connect (OIDC) federation** removes it. GitHub (or GitLab, Bitbucket, CircleCI, and others) acts as an identity provider. For each job, GitHub mints a short-lived, signed JSON Web Token (JWT) describing *exactly* which repository, branch, environment and workflow is running. AWS STS verifies the signature against GitHub's published keys and, if the role's trust policy accepts the token's claims, returns temporary credentials (default one hour).

```
  GitHub Actions job                         AWS account
  ───────────────────                        ───────────
  1. request OIDC token  ──▶ GitHub OIDC provider
                         ◀── JWT { iss: token.actions.githubusercontent.com,
                                   aud: sts.amazonaws.com,
                                   sub: repo:acme/web:environment:prod, ... }
  2. sts:AssumeRoleWithWebIdentity(role, JWT) ───────────────▶ STS
                                                               │ verify signature (IAM OIDC provider)
                                                               │ check trust policy conditions (aud, sub)
  3. temporary credentials (1h) ◀──────────────────────────────┘
  4. aws s3 sync / cdk deploy / ...   (CloudTrail shows role session name per run)
```

Important JWT claims you will write conditions against:

| Claim | Example value | Use |
|---|---|---|
| `aud` | `sts.amazonaws.com` | Must match; set by the `configure-aws-credentials` action |
| `sub` | `repo:acme/web:ref:refs/heads/main` | Main condition: which repo and which branch/tag/environment/PR |
| `sub` (environment job) | `repo:acme/web:environment:prod` | Jobs that use a GitHub *environment* get this form instead of the `ref` form |
| `sub` (pull request) | `repo:acme/web:pull_request` | Never give a PR-triggered job a deploy role |
| `repository_owner`, `job_workflow_ref` | `acme`, `acme/shared/.github/workflows/deploy.yml@refs/heads/main` | Finer-grained conditions; `job_workflow_ref` pins reusable workflows |

**The classic mistake** is a trust policy with `"token.actions.githubusercontent.com:sub": "repo:acme/*"` or, worse, no `sub` condition at all. Then *any* repository (in the org, or on all of GitHub) can assume your role. AWS now rejects role trust policies for the GitHub provider that lack a `sub` condition, but a wildcard that is too wide is still accepted. Scope `sub` to one repository and one branch or environment.

### 1.4 GitHub Actions in brief

| Concept | Meaning |
|---|---|
| Workflow | YAML file in `.github/workflows/`, triggered by events (`push`, `pull_request`, `workflow_dispatch`, `release`) |
| Job | Runs on a runner (GitHub-hosted VM or self-hosted); jobs run in parallel unless `needs:` orders them |
| Step | A shell command (`run:`) or an action (`uses:`) |
| Environment | Named target (`dev`, `prod`) with protection rules: required reviewers, wait timer, branch restrictions, environment secrets/variables |
| `permissions:` | Scopes the job's `GITHUB_TOKEN` and whether it may request an OIDC token (`id-token: write`) |

Pin third-party actions to a full commit SHA in production pipelines; a tag like `@v4` can be moved by whoever controls the action's repository.

### 1.5 AWS CodeBuild

CodeBuild is a managed build service: each build runs in a fresh container (Linux, Windows, Arm, GPU, or Lambda compute) and you pay per build minute (check current price; there is a small monthly free allowance). No build servers to patch.

The build is described by `buildspec.yml` at the repository root (or inline in the project):

```yaml
version: 0.2

env:
  variables:
    APP_NAME: web
  parameter-store:
    API_BASE_URL: /web/dev/api-base-url       # read from SSM Parameter Store at build start
  secrets-manager:
    NPM_TOKEN: ci/npm-token:token             # secret-id:json-key
  exported-variables:
    - IMAGE_TAG                               # visible to later CodePipeline actions

phases:
  install:
    runtime-versions:
      nodejs: 20
    commands:
      - npm ci
  pre_build:
    commands:
      - npm run lint
      - export IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c1-8)
  build:
    commands:
      - npm test -- --ci --reporters=default --reporters=jest-junit
      - npm run build
  post_build:
    commands:
      - echo "Build finished for $IMAGE_TAG"

reports:
  unit-tests:
    files: ['junit.xml']
    file-format: JUNITXML

artifacts:
  base-directory: dist
  files:
    - '**/*'

cache:
  paths:
    - 'node_modules/**/*'
```

| Section | Purpose |
|---|---|
| `version: 0.2` | Current buildspec version; always use it |
| `env` | Plain variables, SSM parameters and Secrets Manager values (the build role needs read access to them) |
| `phases` | `install`, `pre_build`, `build`, `post_build`. A failing command fails the phase; `post_build` still runs after a failed `build` unless you set `on-failure: ABORT` |
| `reports` | Test and coverage reports shown in the console |
| `artifacts` | What is uploaded as the build output (to S3 or handed to CodePipeline) |
| `cache` | Paths cached between builds (S3 or local cache) |

Useful built-in variables: `CODEBUILD_RESOLVED_SOURCE_VERSION` (commit ID), `CODEBUILD_BUILD_NUMBER`, `CODEBUILD_SRC_DIR`, `AWS_REGION`. Building Docker images requires **privileged mode** on the project (Chapter 05).

### 1.6 AWS CodePipeline

CodePipeline orchestrates stages; each stage has one or more **actions** (Source, Build, Test, Deploy, Approval, Invoke). Actions pass **artifacts** (zip files) through an **artifact store**: an S3 bucket per region, ideally encrypted with a customer managed KMS key when the pipeline deploys cross-account.

```
  ┌────────────┐   SourceOutput   ┌────────────┐  BuildOutput  ┌──────────┐   ┌─────────────┐   ┌──────────┐
  │ Source     │ ───────────────▶ │ Build      │ ────────────▶ │ Deploy   │──▶│ Approval    │──▶│ Deploy   │
  │ GitHub via │  (zip in S3      │ CodeBuild  │               │ staging  │   │ Manual +SNS │   │ prod     │
  │ connection │   artifact store)│            │               │ (CFN/ECS)│   │             │   │ (CFN/ECS)│
  └────────────┘                  └────────────┘               └──────────┘   └─────────────┘   └──────────┘
```

Key facts:

- **Pipeline type V2** (current default) adds triggers with Git filters (branches, tags, file paths), pipeline-level variables, stage-level rollback and conditions, and three **execution modes**: `SUPERSEDED` (a newer execution can overtake an older one waiting between stages; the V1 behaviour), `QUEUED` (strict one-at-a-time order) and `PARALLEL` (independent executions, useful for feature branches). V2 is billed per action execution minute; V1 per active pipeline per month (check current pricing).
- **GitHub, GitLab and Bitbucket sources** use a **connection** (AWS CodeConnections, formerly CodeStar Connections). A connection is created in the `PENDING` state and must be completed once in the console (an OAuth handshake into the GitHub app).
- **Deploy providers** include CloudFormation (create/update stack or change sets), ECS (rolling), CodeDeploy (ECS blue/green, Lambda, EC2), S3, Elastic Beanstalk, and others.
- **Cross-account deploys** use a role in the target account that the pipeline role assumes, plus a KMS key and bucket policy that let the target account read artifacts.

### 1.7 Environment promotion and manual approvals

```
   Tools account (pipeline, artifact bucket, KMS key)
        │ assumes role
        ├──────────────▶ Dev account      deploy on every merge to main
        ├──────────────▶ Staging account  deploy after dev smoke tests pass
        │                  [Manual approval: SNS email, 7-day timeout]
        └──────────────▶ Prod account     deploy the same artifact
```

- **One account per environment** (Senior Chapter 02) limits the blast radius of a bad deploy or a compromised pipeline role.
- **Approvals**: a CodePipeline `Manual` approval action can publish to an SNS topic, show a review URL and custom text, and waits up to 7 days before failing. Approvers need `codepipeline:PutApprovalResult` on that action. In GitHub, the equivalent is an **environment** with required reviewers.
- **What changes between environments** should be configuration only (parameters, context, tfvars, SSM parameters, Chapter 09), never the code or image.
- **Automated gates** are often better than humans: CloudWatch alarm checks, test pass rates, bake time. A human approving a diff they did not read adds delay, not safety.

### 1.8 Pipeline security

A pipeline that can deploy to production *is* production access. Treat it that way.

| Threat | Control |
|---|---|
| Leaked long-lived keys | OIDC federation (GitHub), IAM roles (CodeBuild); no IAM users for CI |
| Any branch or fork can deploy | `sub` condition on branch/environment; deploy jobs never triggered by `pull_request` from forks |
| Pipeline role too powerful | Scope to the resources it deploys; for CloudFormation/CDK pass a separate execution role (`iam:PassRole` restricted) |
| Someone edits the workflow to deploy unreviewed code | Branch protection, required reviews, CODEOWNERS on `.github/workflows/` and `buildspec.yml` |
| Compromised third-party action or dependency | Pin actions to SHAs, lock files, dependency scanning, private package mirrors (CodeArtifact) |
| Secrets in build logs | Read secrets from Secrets Manager/Parameter Store; never `echo` them; CodeBuild masks `secrets-manager` values in logs |
| Tampered artifact between stages | Encrypted artifact bucket, restrictive bucket policy, deploy by image digest, sign images (AWS Signer / Notation) |
| No audit trail | CloudTrail shows `AssumeRoleWithWebIdentity` with the JWT subject; set `role-session-name` to the run ID |

**When NOT to build a heavy pipeline:** a throwaway prototype or a one-person experiment. A single workflow that runs tests and `cdk deploy` with OIDC is plenty. Add stages when you add people, environments or risk.

---

## 2. Real-world scenario

**Company:** Larkspur Health, a 25-engineer telehealth startup.

**Problem:** Deploys happen from a senior engineer's laptop with an IAM user's access key that has `AdministratorAccess`. The same key is stored as a GitHub secret in 14 repositories. A security review finds the key is 640 days old and was once pasted into a Slack channel. Releases happen every two weeks, take half a day, and three of the last ten caused an outage because staging was built from a different commit than production.

**Solution:**

| Problem | Change |
|---|---|
| Long-lived admin key in 14 repos | One IAM OIDC provider per account; one role per repo per environment with a `sub` condition (`repo:larkspur/api:environment:prod`); key deleted |
| Admin permissions | Deploy role can only call CloudFormation and pass a scoped CDK execution role (Chapter 03 bootstrap) |
| Staging and prod built separately | Build once: image pushed to ECR by digest; staging and prod deploy that digest |
| No approval record | GitHub `prod` environment with two required reviewers from the on-call group; approvals logged |
| Workflow edits bypass review | CODEOWNERS on `.github/` requires the platform team |

**Outcome:** release frequency went from every two weeks to several times a day. Change failure rate dropped from 30% to under 5% in a quarter. The key-rotation audit finding was closed by deleting every CI IAM user; CloudTrail now shows which repository and run made each change.

**Lesson:** the biggest security and reliability wins in CI/CD come from *what the pipeline is allowed to do* and *what artifact it promotes*, not from the choice of CI product.

---

## 3. Commands

Set variables used throughout:

```bash
export AWS_REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export GH_ORG=your-github-user-or-org        # change me
export GH_REPO=ch04-demo                     # change me
```

### 3.1 GitHub OIDC provider and deploy role

Create the OIDC identity provider (once per account):

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

- `--url`: GitHub's OIDC issuer. Must match the token's `iss` claim exactly.
- `--client-id-list`: allowed audiences; `sts.amazonaws.com` is what the official action requests.
- `--thumbprint-list`: certificate thumbprint of the issuer. For GitHub, IAM validates using its own library of trusted root CAs, so this value is not relied on; current CLI versions also let you omit it. Check current IAM documentation.

Trust policy, `trust-github.json`. It allows only the `main` branch and the `prod` environment of one repository:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GitHubActionsOIDC",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": [
            "repo:GH_ORG/GH_REPO:ref:refs/heads/main",
            "repo:GH_ORG/GH_REPO:environment:prod"
          ]
        }
      }
    }
  ]
}
```

- `Principal.Federated`: the provider you just created, not `"*"`.
- `aud` with `StringEquals`: exact audience match.
- `sub` with `StringLike`: a list means OR. No `*` in the repo part. If you only ever deploy from an environment, keep only the `environment:` line.

```bash
sed -e "s/ACCOUNT_ID/$ACCOUNT_ID/" -e "s/GH_ORG/$GH_ORG/" -e "s/GH_REPO/$GH_REPO/" \
  trust-github.json > trust-github.rendered.json

aws iam create-role \
  --role-name ch04-github-deploy \
  --assume-role-policy-document file://trust-github.rendered.json \
  --max-session-duration 3600
```

Permissions: let it sync one bucket only (the lab's website bucket).

```bash
export SITE_BUCKET=ch04-site-$ACCOUNT_ID

cat > deploy-perms.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::$SITE_BUCKET" },
    { "Effect": "Allow", "Action": ["s3:PutObject", "s3:DeleteObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::$SITE_BUCKET/*" }
  ]
}
EOF

aws iam put-role-policy --role-name ch04-github-deploy \
  --policy-name deploy-site --policy-document file://deploy-perms.json
```

### 3.2 GitHub Actions workflow

`.github/workflows/deploy.yml`:

```yaml
name: build-and-deploy

on:
  push:
    branches: [main]
  pull_request:            # PRs run tests only; the deploy job is skipped
  workflow_dispatch:

permissions:
  contents: read           # least privilege for GITHUB_TOKEN

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Unit tests
        run: |
          test -f site/index.html
          grep -q "<title>" site/index.html

  deploy:
    needs: test
    if: github.event_name != 'pull_request' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: prod      # sub claim becomes repo:ORG/REPO:environment:prod
    permissions:
      id-token: write      # allow this job to request the OIDC JWT
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT_ID }}:role/ch04-github-deploy
          role-session-name: gh-${{ github.run_id }}
          aws-region: us-east-1
      - name: Who am I
        run: aws sts get-caller-identity
      - name: Deploy
        run: aws s3 sync site/ s3://${{ vars.SITE_BUCKET }}/ --delete
```

- `permissions: id-token: write` is required for OIDC; without it the action fails with "Credentials could not be loaded".
- `environment: prod` applies the environment's protection rules (reviewers) *and* changes the `sub` claim to the `environment:` form, which is why the trust policy lists it.
- `vars.*` are repository variables (not secrets: the account ID and bucket name are not secret).
- `role-session-name` puts the run ID in CloudTrail.
- Check the current major version of `aws-actions/configure-aws-credentials` and pin to a commit SHA for production.

### 3.3 CodeBuild project

Service role trusted by CodeBuild:

```bash
cat > trust-codebuild.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Principal": { "Service": "codebuild.amazonaws.com" },
                  "Action": "sts:AssumeRole" }] }
EOF
aws iam create-role --role-name ch04-codebuild-role \
  --assume-role-policy-document file://trust-codebuild.json

export ARTIFACT_BUCKET=ch04-artifacts-$ACCOUNT_ID
cat > codebuild-perms.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["logs:CreateLogGroup","logs:CreateLogStream","logs:PutLogEvents"],
      "Resource": "arn:aws:logs:$AWS_REGION:$ACCOUNT_ID:log-group:/aws/codebuild/ch04-build*" },
    { "Effect": "Allow", "Action": ["s3:GetObject","s3:GetObjectVersion","s3:PutObject"],
      "Resource": "arn:aws:s3:::$ARTIFACT_BUCKET/*" }
  ] }
EOF
aws iam put-role-policy --role-name ch04-codebuild-role \
  --policy-name build --policy-document file://codebuild-perms.json
```

Create the project, wired to CodePipeline for source and artifacts:

```bash
aws codebuild create-project \
  --name ch04-build \
  --source type=CODEPIPELINE \
  --artifacts type=CODEPIPELINE \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/standard:7.0,computeType=BUILD_GENERAL1_SMALL \
  --service-role arn:aws:iam::$ACCOUNT_ID:role/ch04-codebuild-role \
  --timeout-in-minutes 15
```

- `--source type=CODEPIPELINE`: the source arrives as the pipeline's input artifact; the buildspec is read from `buildspec.yml` in it.
- `--environment`: a managed Ubuntu image (check the current list with `aws codebuild list-curated-environment-images`); `BUILD_GENERAL1_SMALL` is the cheapest Linux size. Add `privilegedMode=true` only when building Docker images.
- `--timeout-in-minutes`: cap runaway builds.

Run and inspect builds outside a pipeline (for a project with an S3/GitHub source):

```bash
aws codebuild start-build --project-name ch04-build
aws codebuild list-builds-for-project --project-name ch04-build --max-items 5
aws codebuild batch-get-builds --ids <build-id> \
  --query 'builds[0].[buildStatus,currentPhase,logs.deepLink]'
```

### 3.4 CodePipeline with S3 source, approval and deploy

The lab uses an S3 source so you do not need a GitHub connection. For GitHub you would create a connection instead:

```bash
aws codestar-connections create-connection --provider-type GitHub --connection-name ch04-github
# Status is PENDING until you complete the handshake in the console (Developer Tools > Connections).
```

Pipeline role:

```bash
cat > trust-pipeline.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Principal": { "Service": "codepipeline.amazonaws.com" },
                  "Action": "sts:AssumeRole" }] }
EOF
aws iam create-role --role-name ch04-pipeline-role \
  --assume-role-policy-document file://trust-pipeline.json

cat > pipeline-perms.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:GetObject","s3:GetObjectVersion","s3:PutObject","s3:GetBucketVersioning","s3:ListBucket"],
      "Resource": ["arn:aws:s3:::$ARTIFACT_BUCKET","arn:aws:s3:::$ARTIFACT_BUCKET/*",
                   "arn:aws:s3:::$SITE_BUCKET","arn:aws:s3:::$SITE_BUCKET/*"] },
    { "Effect": "Allow", "Action": ["codebuild:StartBuild","codebuild:BatchGetBuilds"],
      "Resource": "arn:aws:codebuild:$AWS_REGION:$ACCOUNT_ID:project/ch04-build" }
  ] }
EOF
aws iam put-role-policy --role-name ch04-pipeline-role \
  --policy-name pipeline --policy-document file://pipeline-perms.json
```

`pipeline.json`:

```json
{
  "pipeline": {
    "name": "ch04-pipeline",
    "roleArn": "arn:aws:iam::ACCOUNT_ID:role/ch04-pipeline-role",
    "pipelineType": "V2",
    "executionMode": "QUEUED",
    "artifactStore": { "type": "S3", "location": "ARTIFACT_BUCKET" },
    "stages": [
      { "name": "Source",
        "actions": [{ "name": "Source",
          "actionTypeId": { "category": "Source", "owner": "AWS", "provider": "S3", "version": "1" },
          "configuration": { "S3Bucket": "ARTIFACT_BUCKET", "S3ObjectKey": "source/source.zip", "PollForSourceChanges": "false" },
          "outputArtifacts": [{ "name": "SourceOutput" }] }] },
      { "name": "Build",
        "actions": [{ "name": "Build",
          "actionTypeId": { "category": "Build", "owner": "AWS", "provider": "CodeBuild", "version": "1" },
          "configuration": { "ProjectName": "ch04-build" },
          "inputArtifacts": [{ "name": "SourceOutput" }],
          "outputArtifacts": [{ "name": "BuildOutput" }] }] },
      { "name": "Approve",
        "actions": [{ "name": "ProdApproval",
          "actionTypeId": { "category": "Approval", "owner": "AWS", "provider": "Manual", "version": "1" },
          "configuration": { "CustomData": "Check the build report, then approve the production deploy." } }] },
      { "name": "Deploy",
        "actions": [{ "name": "DeploySite",
          "actionTypeId": { "category": "Deploy", "owner": "AWS", "provider": "S3", "version": "1" },
          "configuration": { "BucketName": "SITE_BUCKET", "Extract": "true" },
          "inputArtifacts": [{ "name": "BuildOutput" }] }] }
    ]
  }
}
```

- `artifactStore`: the S3 bucket that holds every artifact zip between stages. It must be in the pipeline's region.
- `PollForSourceChanges: false`: you will start executions manually (in production, use an EventBridge rule or a connection trigger instead of polling).
- The Approval action can also take `NotificationArn` (an SNS topic) and `ExternalEntityLink`.

```bash
sed -e "s/ACCOUNT_ID/$ACCOUNT_ID/" -e "s/ARTIFACT_BUCKET/$ARTIFACT_BUCKET/g" -e "s/SITE_BUCKET/$SITE_BUCKET/" \
  pipeline.json > pipeline.rendered.json
aws codepipeline create-pipeline --cli-input-json file://pipeline.rendered.json
```

Operate the pipeline:

```bash
aws codepipeline start-pipeline-execution --name ch04-pipeline

aws codepipeline get-pipeline-state --name ch04-pipeline \
  --query 'stageStates[].[stageName,latestExecution.status]' --output table
```

Example output while waiting for approval:

```
-----------------------------
|     GetPipelineState      |
+----------+----------------+
|  Source  |  Succeeded     |
|  Build   |  Succeeded     |
|  Approve |  InProgress    |
|  Deploy  |  None          |
+----------+----------------+
```

Approve from the CLI (the token identifies this specific approval request):

```bash
TOKEN=$(aws codepipeline get-pipeline-state --name ch04-pipeline \
  --query 'stageStates[?stageName==`Approve`].actionStates[0].latestExecution.token' --output text)

aws codepipeline put-approval-result \
  --pipeline-name ch04-pipeline --stage-name Approve --action-name ProdApproval \
  --result summary="Reviewed build report",status=Approved \
  --token "$TOKEN"
```

### 3.5 Command reference

| Command | Purpose |
|---|---|
| `aws iam create-open-id-connect-provider --url ... --client-id-list sts.amazonaws.com` | Register GitHub as an identity provider |
| `aws iam create-role --assume-role-policy-document file://...` | Role assumed via OIDC or by a service |
| `aws iam list-open-id-connect-providers` | List OIDC providers |
| `aws codebuild create-project` / `update-project` | Define a build project |
| `aws codebuild start-build --project-name` | Start a build |
| `aws codebuild batch-get-builds --ids` | Status, phases and log links |
| `aws codebuild list-curated-environment-images` | Managed build images |
| `aws codestar-connections create-connection` | GitHub/GitLab/Bitbucket connection (completed in console) |
| `aws codepipeline create-pipeline` / `update-pipeline` / `get-pipeline` | Manage pipeline definition |
| `aws codepipeline start-pipeline-execution --name` | Run the pipeline |
| `aws codepipeline get-pipeline-state --name` | Current stage and action states |
| `aws codepipeline list-pipeline-executions --pipeline-name` | Execution history |
| `aws codepipeline put-approval-result` | Approve or reject a manual approval |

---

## 4. Hands-on lab

**Goal:** deploy a static page from GitHub Actions with OIDC (no keys), then build and promote it through a CodeBuild + CodePipeline flow with a manual approval. **Cost:** S3 and IAM are free at this size; CodeBuild minutes and the CodePipeline V2 action minutes cost cents or fall within the free allowance (check current pricing).

1. Run the variable block at the top of section 3. Create both buckets:
   ```bash
   aws s3api create-bucket --bucket $SITE_BUCKET
   aws s3api create-bucket --bucket $ARTIFACT_BUCKET
   aws s3api put-bucket-versioning --bucket $ARTIFACT_BUCKET --versioning-configuration Status=Enabled
   ```
   (The S3 source action requires a versioned bucket.)
2. **OIDC.** Create the provider, role and permissions from section 3.1.
3. In GitHub, create a repository named `$GH_REPO`. Under *Settings > Environments*, create `prod` and add yourself as a required reviewer. Under *Settings > Secrets and variables > Actions > Variables*, add `AWS_ACCOUNT_ID` and `SITE_BUCKET`.
4. Push a `site/index.html` (any page with a `<title>`) and the workflow from section 3.2. Open the **Actions** tab, approve the `prod` deployment, and watch `aws sts get-caller-identity` print an assumed-role ARN ending in `gh-<run id>`.
5. **Prove the scoping.** Create a branch `feature-x`, change the workflow's `if:` to allow any branch and remove `environment: prod`, and push. The deploy step fails with `Not authorized to perform sts:AssumeRoleWithWebIdentity` because the `sub` claim is now `repo:ORG/REPO:ref:refs/heads/feature-x`. Delete the branch.
6. Check CloudTrail: `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRoleWithWebIdentity --max-results 5` and find the GitHub subject in the event.
7. **CodeBuild + CodePipeline.** Create the CodeBuild role and project (3.3) and the pipeline role and pipeline (3.4).
8. Create the source bundle locally:
   ```bash
   mkdir -p src/site && cd src
   echo '<html><head><title>ch04</title></head><body>Built by CodeBuild</body></html>' > site/index.html
   cat > buildspec.yml <<'EOF'
   version: 0.2
   phases:
     build:
       commands:
         - grep -q "<title>" site/index.html
         - echo "<!-- build $CODEBUILD_BUILD_NUMBER commit $CODEBUILD_RESOLVED_SOURCE_VERSION -->" >> site/index.html
   artifacts:
     base-directory: site
     files: ['**/*']
   EOF
   zip -r ../source.zip . && cd ..
   aws s3 cp source.zip s3://$ARTIFACT_BUCKET/source/source.zip
   ```
9. `aws codepipeline start-pipeline-execution --name ch04-pipeline`. Watch the state table until `Approve` is `InProgress`.
10. Browse the artifact bucket (`aws s3 ls s3://$ARTIFACT_BUCKET --recursive`) and find the zipped `SourceOutput` and `BuildOutput` artifacts.
11. Approve with `put-approval-result`. Confirm `aws s3 cp s3://$SITE_BUCKET/index.html -` shows the build comment.
12. Run the pipeline again and this time reject with `status=Rejected`. Note the execution ends as `Failed` and the site is unchanged.

## 5. Cleanup

Delete in this order. Nothing here is expensive, but an idle V1 pipeline would bill monthly and stored artifacts cost S3 storage.

```bash
aws codepipeline delete-pipeline --name ch04-pipeline
aws codebuild delete-project --name ch04-build

# Empty and delete the versioned artifact bucket (all versions and delete markers)
aws s3api delete-objects --bucket $ARTIFACT_BUCKET --delete "$(aws s3api list-object-versions \
  --bucket $ARTIFACT_BUCKET --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json)"
aws s3api delete-objects --bucket $ARTIFACT_BUCKET --delete "$(aws s3api list-object-versions \
  --bucket $ARTIFACT_BUCKET --query '{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}' --output json)"
aws s3api delete-bucket --bucket $ARTIFACT_BUCKET

aws s3 rm s3://$SITE_BUCKET --recursive
aws s3api delete-bucket --bucket $SITE_BUCKET

for r in ch04-pipeline-role:pipeline ch04-codebuild-role:build ch04-github-deploy:deploy-site; do
  aws iam delete-role-policy --role-name ${r%%:*} --policy-name ${r##*:}
  aws iam delete-role --role-name ${r%%:*}
done

aws logs delete-log-group --log-group-name /aws/codebuild/ch04-build

# Only if no other workflow uses it (Lab 3 does):
aws iam delete-open-id-connect-provider \
  --open-id-connect-provider-arn arn:aws:iam::$ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com

# If you created a GitHub connection:
aws codestar-connections list-connections --query 'Connections[].ConnectionArn'
aws codestar-connections delete-connection --connection-arn <arn>
```

The second `delete-objects` call errors harmlessly if there are no delete markers. In GitHub, delete the repository or its `prod` environment and variables.

## 6. Common mistakes

- **IAM users and access keys for CI.** Use OIDC for external CI and service roles for CodeBuild. A key in a CI secret store is still a long-lived key.
- **Trust policy without a tight `sub` condition** (`repo:org/*`, `repo:*`, or only an `aud` check). Any repository that matches can deploy to your account.
- **Forgetting `permissions: id-token: write`** in the workflow, or setting top-level `permissions:` that drops it for the deploy job.
- **Branch condition that does not match environment jobs.** A job with `environment:` gets `sub` = `repo:...:environment:NAME`, not the `ref:` form; trust policies that only list `ref:refs/heads/main` fail.
- **Rebuilding per environment.** Staging tests one artifact and production runs another. Build once, promote by digest or version.
- **Deploy permissions on pull request workflows**, especially from forks.
- **Pipeline role with `AdministratorAccess`.** Scope it and use separate execution roles for CloudFormation/CDK.
- **Unencrypted or world-readable artifact buckets.** Artifacts contain your code and often configuration.
- **Manual approvals as the only safety net.** Add automated tests, alarms and rollback; approvers rarely read the diff.
- **Missing `privilegedMode` for Docker builds in CodeBuild**, producing "Cannot connect to the Docker daemon".

## 7. Review questions

1. What is the difference between continuous delivery and continuous deployment?
2. Why is "build once, deploy many" important, and how do you implement it for a container service?
3. Which two claims must a GitHub OIDC trust policy check, and what operator do you use for each?
4. What does the CodeBuild `post_build` phase do after the `build` phase fails?
5. *Scenario:* A company's GitHub Actions workflows deploy to AWS using an IAM user's access key stored as a repository secret. The security team requires that no long-lived credentials exist and that only the `main` branch of the `payments` repository can deploy. What do you implement?
6. *Scenario:* A CodePipeline in a tools account must deploy CloudFormation stacks into a production account. The deploy action fails with access denied when reading the input artifact. What is most likely missing?
7. *Scenario:* A team wants every merge to `main` to reach staging automatically, but production must only change after a named person signs off, with an email notification. What is the simplest AWS-native design?
8. Which CodePipeline V2 execution mode guarantees executions run strictly in the order they started?

<details>
<summary>Answers</summary>

1. Continuous delivery keeps every passing change deployable and deploys to pre-production automatically, but a human (or change window) triggers production. Continuous deployment pushes every passing change to production with no manual step.
2. So production runs the exact bytes that were tested. For containers: build and push the image once, record its digest, and deploy that digest to each environment; only configuration differs.
3. `aud` = `sts.amazonaws.com` with `StringEquals`, and `sub` = `repo:ORG/REPO:ref:refs/heads/main` (or `:environment:NAME`) with `StringEquals` or `StringLike` (no broad wildcards).
4. It still runs (unless the phase uses `on-failure: ABORT`), which is why `post_build` commands should check `CODEBUILD_BUILD_SUCCEEDING` before pushing or notifying success.
5. Create an IAM OIDC provider for `token.actions.githubusercontent.com`, a role whose trust policy requires `aud` = `sts.amazonaws.com` and `sub` = `repo:ORG/payments:ref:refs/heads/main`, grant it only the needed permissions, add `id-token: write` and `aws-actions/configure-aws-credentials` to the workflow, then delete the IAM user and key.
6. Cross-account access to the artifacts: the artifact bucket must be encrypted with a customer managed KMS key (not the default AWS managed key) whose key policy, along with the bucket policy, allows the production account's deploy role to read and decrypt. The pipeline must also assume a role in the production account.
7. A CodePipeline with Source, Build, Deploy-staging, a Manual approval action with an SNS topic (email subscription) for notification, then Deploy-prod. Grant `codepipeline:PutApprovalResult` only to the approvers.
8. `QUEUED`.

</details>

## Key takeaways

- CI produces a tested artifact; continuous delivery makes it deployable with a human gate; continuous deployment removes the gate and needs strong automated checks and rollback.
- Build once, promote the same artifact, and change only configuration per environment.
- Use OIDC federation for external CI: short-lived credentials, a tight `sub` condition, `id-token: write`, no IAM users.
- CodeBuild runs `buildspec.yml` phases in fresh containers; CodePipeline moves artifacts through an S3 artifact store between stages and supports manual approvals.
- One account per environment, cross-account deploy roles and KMS-encrypted artifacts limit blast radius.
- The pipeline is production access: least privilege, protected workflow files, pinned dependencies, and CloudTrail traceability.

**Previous:** [Chapter 03 · AWS CDK](03-aws-cdk.md) · **Next:** [Chapter 05 · Containers, Docker and ECR](05-containers-docker-and-ecr.md)
