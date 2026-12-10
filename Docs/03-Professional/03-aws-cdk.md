# Chapter 03 · AWS CDK

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Chapter 01 · Infrastructure as Code with CloudFormation](01-iac-with-cloudformation.md), [Chapter 02 · Terraform on AWS](02-terraform-on-aws.md), [Associate Chapter 11 · Lambda Fundamentals](../02-Associate/11-lambda-fundamentals.md); basic TypeScript or Python
> **Exam relevance:** DOP-C02 Domain 2 (Configuration Management and IaC) and Domain 1 (SDLC Automation, testing IaC); DVA-C02 (deploying serverless apps with CDK/SAM)

## Learning objectives

By the end of this chapter you can:

- Explain what the AWS Cloud Development Kit (CDK) is and how it relates to CloudFormation.
- Tell L1, L2 and L3 constructs apart and pick the right level.
- Structure a CDK app into apps, stacks and constructs, in TypeScript (and recognize the Python equivalent).
- Run the CDK lifecycle: `bootstrap`, `synth`, `diff`, `deploy`, `destroy`.
- Use context for per-environment values and understand `cdk.context.json`.
- Enforce rules across a whole app with Aspects.
- Unit-test infrastructure with the `assertions` module.
- Decide between CDK, Terraform and raw CloudFormation for a given team.

---

## 1. Theory

### 1.1 What CDK is

The **AWS CDK** lets you define infrastructure in a general-purpose programming language (TypeScript, JavaScript, Python, Java, C#/.NET, Go). Your program does not call AWS APIs. It **synthesizes** a CloudFormation template, and CloudFormation deploys it.

```
  TypeScript / Python code
          │  cdk synth  (runs your program)
          ▼
  cdk.out/  ── CloudFormation templates + asset manifests (Lambda zips, Docker images)
          │  cdk deploy  (uploads assets, creates a change set, executes it)
          ▼
  CloudFormation stack ──▶ AWS resources
```

So everything from Chapter 01 still applies: stacks, change sets, rollback, drift, `DeletionPolicy`, stack events. CDK is a better way to *write* templates, not a different deployment engine.

What a programming language gives you over YAML:

- Loops, functions, classes and types (your IDE autocompletes every property and catches typos at compile time).
- Sensible, secure defaults encoded by AWS in high-level constructs.
- One-line permission wiring: `bucket.grantRead(fn)` writes a least-privilege IAM policy for you.
- Packaging of code assets: point at a folder, CDK zips and uploads it.
- Real unit tests for infrastructure.

The cost: a build toolchain (Node.js is required for the CLI even if you write Python), more moving parts, and the temptation to write "clever" infrastructure code that nobody can review.

### 1.2 Constructs: L1, L2, L3

Everything in CDK is a **construct**, a node in a tree. Constructs come in three levels:

| Level | What it is | Naming | Example | When to use |
|---|---|---|---|---|
| **L1** (CFN resources) | 1:1 generated from the CloudFormation spec. Every property, no defaults, no helpers | `Cfn` prefix | `s3.CfnBucket`, `ec2.CfnVPC` | A brand-new feature that L2 doesn't cover yet, or exact control |
| **L2** (curated) | Hand-written by AWS: secure defaults, helper methods, grants, metrics | Plain name | `s3.Bucket`, `lambda.Function`, `ec2.Vpc` | The default choice |
| **L3** (patterns) | Several resources wired into a common architecture | Descriptive name | `ecs_patterns.ApplicationLoadBalancedFargateService` (ALB + ECS service + task definition + roles + log group) | Quick, standard architectures; check what it creates before production |

```
  App
   └── Stack "Ch03-dev"
        ├── Bucket "Data"            (L2)
        │    ├── CfnBucket "Resource"          (L1, the defaultChild)
        │    └── BucketPolicy "Policy"
        │         └── CfnBucketPolicy "Resource"
        └── Function "Lister"        (L2)
             ├── Role "ServiceRole"
             │    └── Policy "DefaultPolicy"   (created by bucket.grantRead)
             └── CfnFunction "Resource"
```

**Escape hatches.** When an L2 lacks a property, reach down to its L1:

```ts
const cfnBucket = bucket.node.defaultChild as s3.CfnBucket;
cfnBucket.overrideLogicalId('DataBucket');                 // keep a stable logical ID
cfnBucket.addPropertyOverride('SomeNewProperty', 'value'); // raw CloudFormation override
```

**Construct IDs and logical IDs.** CDK builds logical IDs from the construct path plus a hash (e.g. `DataBucketE3889A50`). **Renaming or moving a construct changes its logical ID, and CloudFormation treats that as delete-and-create.** For stateful resources, keep IDs stable or use `overrideLogicalId`.

### 1.3 App and stack structure

```
ch03/
├── bin/ch03.ts          ← entry point: creates the App and Stacks
├── lib/ch03-stack.ts    ← stack class(es) and your own constructs
├── test/ch03.test.ts    ← Jest tests
├── cdk.json             ← how to run the app, plus context and feature flags
├── cdk.context.json     ← cached lookup results (commit this)
├── package.json
└── tsconfig.json
```

| Concept | Role |
|---|---|
| **App** | The root. One `cdk synth` runs one app, which can hold many stacks |
| **Stack** | Maps 1:1 to a CloudFormation stack. Has an **environment** (account + region) |
| **Stage** | A group of stacks deployed together as one environment (used heavily with CDK Pipelines) |
| **Construct** | Your reusable building blocks; a class extending `Construct` |

**Environments.** A stack with no `env` is *environment-agnostic*: it can't do lookups such as `Vpc.fromLookup`, and AZs are resolved at deploy time. For real work, set `env` explicitly:

```ts
env: { account: '123456789012', region: 'us-east-1' }
// or for your current CLI credentials:
env: { account: process.env.CDK_DEFAULT_ACCOUNT, region: process.env.CDK_DEFAULT_REGION }
```

**Design advice:** split stacks by lifecycle (network, data, app) like you would in CloudFormation. Passing a resource from one stack to another in the same app (`props.vpc`) makes CDK create exports and imports automatically, with the same "can't remove an export while it's imported" lock from Chapter 01.

### 1.4 Bootstrapping

Before the first deploy to an account/region pair, run `cdk bootstrap`. It deploys a CloudFormation stack named **CDKToolkit** containing:

| Resource | Purpose |
|---|---|
| S3 bucket (`cdk-<qualifier>-assets-<account>-<region>`) | File assets: Lambda zips, large templates |
| ECR repository | Docker image assets |
| IAM roles: deploy, file publishing, image publishing, lookup, CloudFormation execution | Deployments assume these instead of using your credentials directly |
| SSM parameter `/cdk-bootstrap/<qualifier>/version` | Lets the CLI check bootstrap version compatibility |

The default qualifier is `hnb659fds`. Two important security points:

- By default the **CloudFormation execution role has `AdministratorAccess`**. Anyone who can assume the deploy role can effectively do anything. In shared or production accounts, pass `--cloudformation-execution-policies` with a narrower policy, and use a permissions boundary.
- For cross-account pipelines, `--trust <pipeline-account-id>` lets another account deploy into this one. Trust deliberately.

### 1.5 The CDK CLI lifecycle

| Command | What it does |
|---|---|
| `cdk init app --language typescript` | Scaffold a project |
| `cdk ls` | List stacks in the app |
| `cdk synth [Stack]` | Run your code, write templates to `cdk.out/`, print YAML |
| `cdk diff [Stack]` | Compare synthesized template with the deployed stack (resources, IAM and security group changes highlighted) |
| `cdk deploy [Stack]` | Publish assets, create and execute a change set |
| `cdk destroy [Stack]` | Delete the stack |
| `cdk watch` / `cdk deploy --hotswap` | Fast dev loops that update Lambda code etc. directly, bypassing CloudFormation. **Never in production**: it introduces drift |
| `cdk import` / `cdk migrate` | Adopt existing resources / convert a template or deployed stack into CDK code |
| `cdk doctor` | Show environment and version info for troubleshooting |

`cdk deploy --require-approval` controls when you are prompted: `never`, `any-change`, or `broadening` (the default: prompt when IAM or security group permissions widen).

**Versions:** CDK v2 ships the whole construct library as one package, `aws-cdk-lib`, plus `constructs`. The CLI (`aws-cdk` npm package) is versioned separately from the library; keep the CLI at least as new as the library. CDK v1 is end-of-support; don't start anything on it.

### 1.6 Context

**Context** is key-value configuration available to your app at synth time.

| Source | Example | Use |
|---|---|---|
| `cdk.json` `"context"` | `"stage": "dev"`, feature flags | Defaults committed with the code |
| Command line | `cdk deploy -c stage=prod` | Pick an environment per run |
| `cdk.context.json` | Cached results of lookups (`Vpc.fromLookup`, AMI lookups, AZs) | Makes synth deterministic. Commit it |

```ts
const stage = app.node.tryGetContext('stage') ?? 'dev';
```

**Why lookups are cached:** if `Vpc.fromLookup` queried AWS on every synth, the template could change between your review and your deploy. Caching freezes the answer until you deliberately run `cdk context --reset KEY` or `cdk context --clear`.

**Feature flags** in `cdk.json` (keys like `@aws-cdk/...`) opt new projects into improved behaviors that would be breaking for old ones. Leave the ones `cdk init` generates.

### 1.7 Aspects

An **Aspect** visits every construct in a scope after your code runs and before synthesis completes. Use them to enforce or apply cross-cutting rules.

```ts
import { IAspect, Annotations } from 'aws-cdk-lib';
import { IConstruct } from 'constructs';
import * as s3 from 'aws-cdk-lib/aws-s3';

export class BucketVersioningChecker implements IAspect {
  public visit(node: IConstruct): void {
    if (node instanceof s3.CfnBucket) {
      const v = node.versioningConfiguration as s3.CfnBucket.VersioningConfigurationProperty | undefined;
      if (!v || v.status !== 'Enabled') {
        Annotations.of(node).addError('S3 buckets must have versioning enabled');
      }
    }
  }
}

// in bin/ch03.ts
Aspects.of(app).add(new BucketVersioningChecker());
```

- `addError` fails `cdk synth` (and therefore deploy); `addWarning` prints and continues (`cdk synth --strict` turns warnings into failures).
- `Tags.of(scope).add('Project', 'ch03')` is itself implemented as an Aspect.
- **cdk-nag** is a popular open source rule pack (`AwsSolutionsChecks`, plus HIPAA, NIST and PCI packs) applied as an Aspect.

### 1.8 Testing infrastructure

The `aws-cdk-lib/assertions` module tests the *synthesized template*.

| Test type | API | Catches |
|---|---|---|
| **Fine-grained assertions** | `Template.fromStack(stack).hasResourceProperties(type, props)`, `resourceCountIs`, `Match.objectLike`, `Match.arrayWith`, `Match.absent()` | Missing encryption, wrong runtime, public access, missing alarms |
| **Snapshot tests** | `expect(template.toJSON()).toMatchSnapshot()` (Jest) | Any unintended change; noisy on library upgrades, so review diffs, don't blindly update |
| **Validation tests** | Synthesize and check `Annotations.fromStack(stack).hasError(...)` | Your Aspects and rules fire |
| **Integration tests** | `integ-tests-alpha` / deploy to a sandbox account | Things that only fail in real AWS |

Unit tests run in seconds with no AWS credentials, which makes them cheap gates in CI (Chapter 04).

### 1.9 TypeScript and Python side by side

```ts
// TypeScript
const bucket = new s3.Bucket(this, 'Data', {
  versioned: true,
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
});
```

```python
# Python
bucket = s3.Bucket(self, "Data",
    versioned=True,
    block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
)
```

Same constructs, same synthesized template. Python uses `snake_case` properties, `self` instead of `this`, a virtual environment (`cdk init app --language python` creates `.venv`), and `pytest` with the same `assertions` module (`from aws_cdk.assertions import Template`). The CDK itself is written in TypeScript and other languages run through a bridge (jsii), so TypeScript usually gets the best documentation and examples.

### 1.10 CDK vs Terraform vs raw CloudFormation

| | Raw CloudFormation | CDK | Terraform |
|---|---|---|---|
| Language | YAML/JSON | TypeScript, Python, Java, C#, Go | HCL |
| Engine / state | CloudFormation, AWS-managed | CloudFormation, AWS-managed | Terraform, state you manage |
| Abstraction | Low | High (L2/L3, your own classes) | Medium (modules) |
| Rollback | Automatic | Automatic | None (fix forward) |
| Multi-cloud / SaaS | No | AWS only (CDKTF existed for Terraform but is no longer actively developed; check status) | Yes |
| Testing | cfn-lint, cfn-guard | Unit tests + cfn tools on output | `terraform test`, plan checks |
| Learning curve | Low to start, painful at scale | Needs programming skills | Moderate |
| Reviewability | What you see is what deploys | Must read `cdk diff` / synthesized output | `plan` is very readable |
| Best fit | Small templates, StackSets, Service Catalog, auditors who want raw templates | AWS-only teams of developers who want abstraction and tests | Multi-provider estates, platform teams, existing Terraform skills |

**When NOT to use CDK:** your team is mostly operators without programming habits, your organization requires a reviewer to read exactly what deploys (they can, via `cdk synth`, but it is an extra step), or most of your estate is outside AWS.

---

## 2. Real-world scenario

**Company:** Fernhill Health, a telemedicine startup with 25 developers and 30 Lambda-based microservices, subject to HIPAA.

**Problem:** each team copied a 900-line CloudFormation template for every new service. Copies drifted: in an audit, 7 of 30 services had S3 buckets without versioning, 4 had Lambda functions with `s3:*` on `*`, and 3 had no CloudWatch alarms. Fixing a pattern meant editing 30 templates.

**Solution:**

| Problem | Change |
|---|---|
| Copy-paste templates | A shared internal construct library (`@fernhill/constructs`, published to a private npm registry via AWS CodeArtifact) with a `StandardService` L3 construct: Lambda, API route, DynamoDB table, alarms and dashboards |
| Over-broad IAM | Teams use `table.grantReadWriteData(fn)` instead of writing policies; a test asserts no `"Action": "*"` |
| Inconsistent controls | cdk-nag `HIPAASecurityChecks` and a custom Aspect run on every synth; errors fail the build |
| Hard-to-review changes | CI posts `cdk diff` output on every pull request; IAM-broadening changes require a security reviewer |
| Unsafe bootstrap | Bootstrapped with a restricted execution policy and a permissions boundary instead of `AdministratorAccess` |

**Outcome:** a new service went from about 2 days of template work to under an hour. The next audit found zero buckets without versioning and zero wildcard IAM actions. A logging improvement was rolled out to all 30 services by bumping one library version.

**Lesson:** CDK's real value is encoding your organization's standards once, as tested code, and reusing them everywhere. The cost is that you now run a software library, with versioning and release discipline.

---

## 3. Commands

### 3.1 Install and scaffold

```bash
node --version                 # use an active LTS release of Node.js
npm install -g aws-cdk
cdk --version

mkdir ch03 && cd ch03
cdk init app --language typescript
```

- `npm install -g aws-cdk`: installs the CLI. Many teams instead add `aws-cdk` as a dev dependency and run `npx cdk ...` so everyone uses the same version.
- `cdk init app --language typescript`: creates the layout in section 1.3, installs dependencies and initializes a Git repository. Use `--language python` for Python.

### 3.2 Bootstrap

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
cdk bootstrap aws://${ACCOUNT_ID}/us-east-1
```

Hardened variant for shared accounts:

```bash
cdk bootstrap aws://${ACCOUNT_ID}/us-east-1 \
  --cloudformation-execution-policies arn:aws:iam::${ACCOUNT_ID}:policy/CdkDeployScoped \
  --trust 111111111111 \
  --trust-for-lookup 111111111111
```

- `--cloudformation-execution-policies`: managed policy ARNs for the execution role (default is `AdministratorAccess`). You must create `CdkDeployScoped` first.
- `--trust`: account allowed to deploy into this one (e.g. a pipeline account).
- `--trust-for-lookup`: account allowed only to do context lookups.

Rerunning `cdk bootstrap` upgrades the toolkit stack in place.

### 3.3 The app

`lib/ch03-stack.ts`:

```ts
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as logs from 'aws-cdk-lib/aws-logs';

export interface Ch03StackProps extends cdk.StackProps {
  stage: string;
}

export class Ch03Stack extends cdk.Stack {
  constructor(scope: Construct, id: string, props: Ch03StackProps) {
    super(scope, id, props);
    const isProd = props.stage === 'prod';

    // L2 construct with secure settings
    const bucket = new s3.Bucket(this, 'Data', {
      versioned: true,
      encryption: s3.BucketEncryption.S3_MANAGED,
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      enforceSSL: true,
      removalPolicy: isProd ? cdk.RemovalPolicy.RETAIN : cdk.RemovalPolicy.DESTROY,
      autoDeleteObjects: !isProd,   // dev only: empties the bucket on destroy
    });

    const logGroup = new logs.LogGroup(this, 'ListerLogs', {
      retention: logs.RetentionDays.ONE_WEEK,
      removalPolicy: cdk.RemovalPolicy.DESTROY,
    });

    const fn = new lambda.Function(this, 'Lister', {
      runtime: lambda.Runtime.NODEJS_22_X,
      handler: 'index.handler',
      memorySize: 128,
      timeout: cdk.Duration.seconds(10),
      environment: { BUCKET_NAME: bucket.bucketName },
      logGroup,                     // explicit log group with retention, deleted with the stack
      code: lambda.Code.fromInline(`
        const { S3Client, ListObjectsV2Command } = require('@aws-sdk/client-s3');
        const s3 = new S3Client({});
        exports.handler = async () => {
          const out = await s3.send(new ListObjectsV2Command({ Bucket: process.env.BUCKET_NAME }));
          return { count: out.KeyCount ?? 0, keys: (out.Contents ?? []).map(o => o.Key) };
        };
      `),
    });

    // One line, least-privilege IAM: s3:GetObject*, s3:GetBucket*, s3:List* on this bucket only
    bucket.grantRead(fn);

    new cdk.CfnOutput(this, 'BucketName', { value: bucket.bucketName });
    new cdk.CfnOutput(this, 'FunctionName', { value: fn.functionName });
  }
}
```

Notes: `autoDeleteObjects` adds a small custom-resource Lambda that empties the bucket before deletion. Creating the log group explicitly (instead of letting Lambda create `/aws/lambda/<name>` on first invoke) means CloudFormation owns it: retention is set and the group is deleted with the stack. The older `logRetention` property does something similar through a helper custom resource and is deprecated in recent CDK versions.

`lib/aspects.ts`: the `BucketVersioningChecker` class from section 1.7.

`bin/ch03.ts`:

```ts
#!/usr/bin/env node
import * as cdk from 'aws-cdk-lib';
import { Ch03Stack } from '../lib/ch03-stack';
import { BucketVersioningChecker } from '../lib/aspects';

const app = new cdk.App();
const stage: string = app.node.tryGetContext('stage') ?? 'dev';

new Ch03Stack(app, `Ch03-${stage}`, {
  stage,
  env: { account: process.env.CDK_DEFAULT_ACCOUNT, region: 'us-east-1' },
});

cdk.Tags.of(app).add('Project', 'ch03');
cdk.Aspects.of(app).add(new BucketVersioningChecker());
```

### 3.4 Synthesize, diff, deploy

```bash
npm run build                      # tsc; optional, cdk runs ts-node via cdk.json
cdk ls
cdk synth Ch03-dev > template.yaml
cdk diff Ch03-dev
cdk deploy Ch03-dev --require-approval broadening
```

- `cdk synth`: writes `cdk.out/Ch03-dev.template.json` and prints YAML. Open it and find the IAM policy `grantRead` generated.
- `cdk diff`: before the first deploy it shows everything as new; afterwards it shows only changes, with a separate table for IAM statement and security group changes.
- `cdk deploy`: shows progress per resource and prints the outputs:

```
 Ch03-dev: deployed

Outputs:
Ch03-dev.BucketName = ch03-dev-data1234abcd-5k3j2h1g0f9e
Ch03-dev.FunctionName = Ch03-dev-Lister9A1B2C3D-AbCdEfGhIjKl
```

Other useful flags: `--all` (every stack), `-c stage=prod` (context), `--outputs-file out.json` (write outputs for scripts), `--no-rollback` (keep failed resources for debugging, dev only).

### 3.5 Exercise the deployment

```bash
BUCKET=$(aws cloudformation describe-stacks --stack-name Ch03-dev \
  --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" --output text)
FN=$(aws cloudformation describe-stacks --stack-name Ch03-dev \
  --query "Stacks[0].Outputs[?OutputKey=='FunctionName'].OutputValue" --output text)

echo hello > hello.txt
aws s3 cp hello.txt "s3://${BUCKET}/hello.txt"
aws lambda invoke --function-name "$FN" response.json && cat response.json
```

Expected: `{"count":1,"keys":["hello.txt"]}`.

### 3.6 Tests

`test/ch03.test.ts`:

```ts
import * as cdk from 'aws-cdk-lib';
import { Template, Match } from 'aws-cdk-lib/assertions';
import { Ch03Stack } from '../lib/ch03-stack';

const app = new cdk.App();
const stack = new Ch03Stack(app, 'TestStack', { stage: 'dev' });
const template = Template.fromStack(stack);

test('exactly one data bucket, versioned and private', () => {
  template.resourceCountIs('AWS::S3::Bucket', 1);
  template.hasResourceProperties('AWS::S3::Bucket', {
    VersioningConfiguration: { Status: 'Enabled' },
    PublicAccessBlockConfiguration: Match.objectLike({
      BlockPublicAcls: true,
      RestrictPublicBuckets: true,
    }),
  });
});

test('function runs on Node.js 22', () => {
  template.hasResourceProperties('AWS::Lambda::Function', {
    Runtime: 'nodejs22.x',
    Handler: 'index.handler',
  });
});

test('no IAM statement grants every action', () => {
  const policies = template.findResources('AWS::IAM::Policy');
  const json = JSON.stringify(policies);
  expect(json).not.toContain('"Action":"*"');
});

test('prod retains the bucket', () => {
  const prodApp = new cdk.App();
  const prod = new Ch03Stack(prodApp, 'Prod', { stage: 'prod' });
  Template.fromStack(prod).hasResource('AWS::S3::Bucket', {
    DeletionPolicy: 'Retain',
    UpdateReplacePolicy: 'Retain',
  });
});
```

```bash
npm test
```

`hasResourceProperties` checks the `Properties` block; `hasResource` checks the whole resource including `DeletionPolicy`. Note that in dev, the `autoDeleteObjects` helper also creates a Lambda function, which is why we don't use `resourceCountIs` on functions.

### 3.7 Context and cleanup commands

```bash
cdk context                      # list cached context values
cdk context --clear              # forget cached lookups
cdk synth -c stage=prod          # synthesize the prod variant (stack Ch03-prod)
cdk destroy Ch03-dev --force     # delete without the confirmation prompt
```

### 3.8 Command reference

| Command | Purpose |
|---|---|
| `npm install -g aws-cdk` / `npx cdk` | Install / run the CLI |
| `cdk init app --language typescript\|python` | New project |
| `cdk bootstrap aws://ACCOUNT/REGION` | One-time toolkit stack per account and region |
| `cdk ls` | List stacks |
| `cdk synth` | Generate CloudFormation |
| `cdk diff` | Preview changes |
| `cdk deploy [--all] [-c k=v] [--require-approval ...]` | Deploy |
| `cdk destroy` | Delete stacks |
| `cdk context [--clear]` | Manage cached context |
| `cdk watch` / `--hotswap` | Fast dev iteration (never prod) |
| `cdk import` / `cdk migrate` | Adopt existing resources / convert templates |
| `cdk doctor` | Diagnose environment |
| `npm test` / `pytest` | Run infrastructure unit tests |

---

## 4. Hands-on lab

**Goal:** build, test, deploy, change and destroy a CDK app with an enforced rule. **Cost:** free tier for Lambda and S3; the bootstrap stack's S3 bucket and ECR repository cost cents or nothing at this size.

1. Scaffold the project (section 3.1) and bootstrap us-east-1 (section 3.2, default variant).
2. Write `lib/ch03-stack.ts`, `lib/aspects.ts` and `bin/ch03.ts` from section 3.3. Delete the sample test `cdk init` created and add the tests from section 3.6.
3. Run `npm test`. All four tests must pass.
4. Run `cdk synth Ch03-dev` and find in the output: the bucket policy enforcing TLS (`aws:SecureTransport`), the IAM policy from `grantRead`, and the `Project` tag. Count how many resources you got from about 40 lines of code.
5. **Prove the Aspect works:** change `versioned: true` to `versioned: false`. Run `cdk synth`; it must fail with your error message. Run `npm test` and watch the versioning test fail too. Revert.
6. `cdk diff Ch03-dev`, then `cdk deploy Ch03-dev`. Approve the IAM changes when prompted.
7. Exercise the stack with section 3.5.
8. **A change:** set `memorySize: 256`. Run `cdk diff` and confirm only the function is modified. Deploy.
9. **Logical ID trap:** rename the construct ID `'Data'` to `'DataStore'`. Run `cdk diff`. You will see the old bucket destroyed and a new one created. Revert the rename (this is why stateful construct IDs must stay stable).
10. Synthesize the prod variant with `cdk synth -c stage=prod` and confirm `DeletionPolicy: Retain` on the bucket and no auto-delete custom resource. Do not deploy it.
11. *(Optional, Python)* in a new folder run `cdk init app --language python`, recreate the bucket in Python, and compare `cdk synth` output with the TypeScript version.

## 5. Cleanup

```bash
cdk destroy Ch03-dev --force
aws cloudformation describe-stacks --stack-name Ch03-dev 2>&1 | grep -q "does not exist" && echo "stack gone"
```

The dev bucket is emptied and deleted by `autoDeleteObjects`, and the log group is deleted with the stack. If you deployed the prod variant anyway, its bucket is **retained** after `cdk destroy`: empty it (`aws s3 rm s3://BUCKET --recursive`, then delete all object versions as in Chapter 02's cleanup) and delete it with `aws s3api delete-bucket`. The auto-delete helper function may leave a log group behind: check with `aws logs describe-log-groups --log-group-name-prefix /aws/lambda/Ch03` and remove any with `aws logs delete-log-group --log-group-name <name>`.

**Keep the CDKToolkit stack** if you will use CDK again (later chapters and Lab 3 do). To remove it completely: empty its versioned assets bucket (all versions), delete the images in its ECR repository, then `aws cloudformation delete-stack --stack-name CDKToolkit`. The bucket and repository are retained by design, so delete them afterwards with `aws s3api delete-bucket` and `aws ecr delete-repository --force`.

## 6. Common mistakes

- **Renaming construct IDs of stateful resources.** The logical ID changes and CloudFormation replaces the resource. Keep IDs stable or use `overrideLogicalId`.
- **Deploying without `cdk diff`.** CDK hides a lot of generated resources; the diff is your review surface.
- **Leaving the default `AdministratorAccess` execution role in shared accounts.** Restrict it at bootstrap.
- **Using `--hotswap` or `cdk watch` against shared or production stacks.** It bypasses CloudFormation and creates drift.
- **Not committing `cdk.context.json`.** Synth results then differ between machines and CI.
- **Environment-agnostic stacks that need lookups.** `fromLookup` requires an explicit account and region.
- **Doing AWS API calls in your CDK code at synth time.** Synth should be deterministic; use context lookups or custom resources instead.
- **`RemovalPolicy.DESTROY` and `autoDeleteObjects` copied into production code.** Make them conditional on stage, and test for it.
- **Mixing CDK library versions** (`aws-cdk-lib` in several versions in one app, or a CLI older than the library).

## 7. Review questions

1. What does `cdk deploy` actually hand to AWS?
2. Name the three construct levels and give one example of each.
3. Why should `cdk.context.json` be committed to Git?
4. A developer renames `new dynamodb.Table(this, 'Orders', ...)` to `new dynamodb.Table(this, 'OrdersTable', ...)`. What will `cdk diff` show and why is it dangerous?
5. *Scenario:* A security team requires that every S3 bucket created by any team's CDK app is encrypted and versioned, and that violations block deployment before anything reaches AWS. What CDK feature do you use, and where does it run?
6. *Scenario:* A central pipeline account (111111111111) must deploy CDK apps into a workload account (222222222222) using least privilege. Which `cdk bootstrap` options do you use in the workload account?
7. When would you choose raw CloudFormation over CDK?
8. Which assertions API checks a resource's `DeletionPolicy`, and why can't `hasResourceProperties` do it?

<details>
<summary>Answers</summary>

1. A synthesized CloudFormation template (plus assets uploaded to the bootstrap bucket/ECR), deployed through a CloudFormation change set.
2. L1: `s3.CfnBucket` (raw CloudFormation). L2: `s3.Bucket` (curated, defaults and grants). L3: `ecs_patterns.ApplicationLoadBalancedFargateService` (multi-resource pattern).
3. It caches lookup results so synth is deterministic across machines and over time; without it, templates could change between review and deploy.
4. The logical ID changes, so the diff shows the old table being destroyed and a new one created. All data in the old table is lost (unless it has a retain policy, in which case it becomes an orphan and the app points to an empty table).
5. An Aspect (custom or cdk-nag) applied to the app that adds errors for non-compliant `CfnBucket`s. It runs during `cdk synth`, locally and in CI, so deployment never starts. Back it with unit tests.
6. `cdk bootstrap aws://222222222222/us-east-1 --trust 111111111111 --cloudformation-execution-policies <scoped policy ARN>` (optionally `--trust-for-lookup`), instead of the default `AdministratorAccess`.
7. For small or static templates, StackSets/Service Catalog products, teams without programming experience, or when reviewers must read exactly the template that deploys without a build step.
8. `Template.hasResource(type, { DeletionPolicy: 'Retain' })`. `hasResourceProperties` only matches inside the `Properties` block, and `DeletionPolicy` is a resource attribute outside it.

</details>

## Key takeaways

- CDK is code that generates CloudFormation; all CloudFormation behavior (change sets, rollback, drift) still applies.
- L2 constructs are the default; L1 for gaps; L3 patterns for speed once you know what they create.
- `bootstrap` once per account/region, then `synth`, `diff`, `deploy`. Harden the bootstrap execution role.
- Context makes environments configurable; `cdk.context.json` makes synth deterministic.
- Aspects and cdk-nag enforce standards at synth time; the `assertions` module turns infrastructure rules into fast unit tests.
- Keep construct IDs of stateful resources stable.
- Choose CDK for developer-heavy, AWS-only teams; Terraform for multi-provider estates; raw CloudFormation for simple, auditable templates.

**Previous:** [Chapter 02 · Terraform on AWS](02-terraform-on-aws.md) · **Next:** [Chapter 04 · CI/CD Pipelines](04-ci-cd-pipelines.md)
