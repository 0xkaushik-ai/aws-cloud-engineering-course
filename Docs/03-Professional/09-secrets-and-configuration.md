# Chapter 09 · Secrets and Configuration

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Chapter 04 · CI/CD Pipelines](04-ci-cd-pipelines.md), [Chapter 06 · ECS and Fargate](06-ecs-and-fargate.md), [Chapter 08 · Serverless Architecture and Step Functions](08-serverless-and-step-functions.md), [Associate 06 · RDS in Depth and Aurora](../02-Associate/06-rds-in-depth-and-aurora.md), [Associate 11 · Lambda Fundamentals](../02-Associate/11-lambda-fundamentals.md)
> **Exam relevance:** SCS-C02 Domain 5 (Data Protection: secrets management) and Domain 4 (IAM); DOP-C02 Domain 2 (Configuration Management) and Domain 6 (Security); DVA-C02 Domain 2 (Security: secrets in application code); SAA-C03 (Secrets Manager vs Parameter Store)

## Learning objectives

By the end of this chapter you can:

- Separate **secrets** from **configuration** and choose where each lives.
- Compare AWS Secrets Manager and SSM Parameter Store on features, limits and cost, and pick one for a given requirement.
- Store encrypted values as Parameter Store `SecureString` parameters and control access with IAM and KMS.
- Explain how Secrets Manager rotation works (the four Lambda steps, staging labels, single-user vs alternating-users) and use managed rotation for RDS.
- Deliver secrets to ECS tasks and Lambda functions, and decide between injection at start-up and retrieval at runtime with caching.
- Roll out configuration and feature flags safely with AWS AppConfig.
- Keep secrets out of Git, images, logs and plain environment variables, and catch leaks with gitleaks.

---

## 1. Theory

### 1.1 Secrets vs configuration

| | Configuration | Secret |
|---|---|---|
| Examples | Log level, feature flags, API base URL, timeouts, table names | Database passwords, API keys, OAuth client secrets, signing keys, TLS private keys |
| Harm if leaked | Low (information disclosure) | High (access to data or systems) |
| Changes | Frequently, by developers or operators | Rarely by hand; ideally rotated automatically |
| Needs | Versioning, validation, safe rollout | Encryption, tight access control, audit, rotation |
| AWS home | Parameter Store (`String`), AppConfig | Secrets Manager, Parameter Store (`SecureString`) |

The twelve-factor rule "store config in the environment" predates managed secret stores. Today the guidance is: **configuration may be injected; secrets should be fetched from a secret store by an identity that is allowed to read them**, and never committed, baked into images, or passed around in plain text.

Where secrets leak in practice:

```
  developer laptop ─▶ .env committed to Git ─▶ public fork / CI logs
  Dockerfile ENV / ARG ─▶ image layer ─▶ anyone with ecr:BatchGetImage
  Lambda/ECS plain environment variable ─▶ anyone with lambda:GetFunctionConfiguration / ecs:DescribeTaskDefinition
  CloudFormation parameter without NoEcho ─▶ stack console
  application log line "connecting with password=..." ─▶ CloudWatch Logs readers
```

### 1.2 Secrets Manager vs Parameter Store

| Feature | SSM Parameter Store | AWS Secrets Manager |
|---|---|---|
| Purpose | Hierarchical configuration and simple secrets | Secrets with a lifecycle |
| Types | `String`, `StringList`, `SecureString` | Secret string or binary (usually JSON) |
| Encryption | Optional (`SecureString`, KMS) | Always (KMS: AWS managed `aws/secretsmanager` or customer managed key) |
| Max value size | 4 KB standard, 8 KB advanced | 64 KB |
| Built-in rotation | No (build your own with EventBridge + Lambda) | Yes: Lambda rotation functions, AWS templates, and **managed rotation** for some services (RDS, Aurora, Redshift, and others) |
| Versioning | Version numbers and labels | Versions with staging labels (`AWSCURRENT`, `AWSPENDING`, `AWSPREVIOUS`) |
| Cross-account access | Advanced tier parameters can be shared via AWS RAM | Resource policy on the secret (plus KMS key policy) |
| Cross-region | No | Replica secrets in other regions |
| Hierarchy and bulk read | Yes: `/app/prod/db/host`, `GetParametersByPath` | No hierarchy (names may contain `/`), `BatchGetSecretValue` |
| Generate random passwords | No | `get-random-password` |
| Native integrations | CloudFormation, ECS, EC2, CodeBuild, Lambda extension | CloudFormation dynamic references, ECS, EKS (CSI driver), RDS, Redshift, CodeBuild, Lambda extension |
| Cost | Standard: free storage and standard throughput; advanced and higher throughput are paid | Per secret per month plus per API call (check current price) |

Decision guide:

- **Needs rotation, cross-region replicas, cross-account access by resource policy, or values over 8 KB** → Secrets Manager.
- **Plain configuration, or many low-value parameters, cost-sensitive, hierarchical** → Parameter Store.
- **Feature flags and configuration that need validation, gradual rollout and automatic rollback** → AppConfig.
- Parameter Store can *reference* Secrets Manager: `GetParameter` on `/aws/reference/secretsmanager/<secret-name>` returns the secret, so code that already reads parameters can read secrets.

Parameter Store also offers **public parameters**, such as the latest Amazon Linux AMI ID at `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`.

### 1.3 SecureString and KMS

A `SecureString` parameter is encrypted with a KMS key: the AWS managed key `alias/aws/ssm` by default, or a customer managed key (Chapter 10). Reading the plaintext requires both:

1. `ssm:GetParameter` (or `GetParameters`, `GetParametersByPath`) on the parameter ARN, **with** `--with-decryption`, and
2. `kms:Decrypt` on the key (implicitly allowed for the AWS managed key to principals with SSM access in the account; explicitly granted in the key policy or IAM for a customer managed key).

Using a **customer managed key** gives you a second, independent control: you can let an operator list and describe parameters without being able to decrypt them, and you can share across accounts (AWS managed keys cannot be used cross-account).

Least-privilege IAM by path:

```json
{
  "Effect": "Allow",
  "Action": ["ssm:GetParameter", "ssm:GetParametersByPath"],
  "Resource": "arn:aws:ssm:us-east-1:111122223333:parameter/orders/prod/*"
}
```

### 1.4 Rotation with Secrets Manager

Rotation replaces a credential on a schedule so a leaked value stops working. Secrets Manager versions the secret and moves **staging labels** between versions:

| Label | Meaning |
|---|---|
| `AWSCURRENT` | The version applications should use (what `GetSecretValue` returns by default) |
| `AWSPENDING` | The new version being created during rotation |
| `AWSPREVIOUS` | The last good version, kept for rollback |

A rotation Lambda function is invoked four times, once per step, with `SecretId`, `ClientRequestToken` (the new version ID) and `Step`:

```
  1. createSecret  generate a new password, store it as a new version labeled AWSPENDING
  2. setSecret     change the password in the database / service to the AWSPENDING value
  3. testSecret    log in with AWSPENDING to prove it works
  4. finishSecret  move AWSCURRENT to the new version (old one becomes AWSPREVIOUS)
```

If any step fails, `AWSCURRENT` stays on the old version and applications keep working. Rotation can be scheduled every N days or by a `cron()`/`rate()` expression, optionally within a window.

**Rotation strategies:**

| Strategy | How it works | Trade-off |
|---|---|---|
| **Single user** | Changes the password of the same database user | Simple; brief window where clients with a cached old password fail until they refresh |
| **Alternating users** | Two users (`app` and `app_clone`); each rotation updates the *inactive* one and switches `AWSCURRENT` to it | No failed logins during rotation; needs a superuser secret to manage the clone |

AWS publishes **rotation function templates** for RDS/Aurora (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB), Redshift, DocumentDB and others; for anything else (a third-party API key) you write the four steps yourself.

The rotation function needs network access both to the database (VPC, security group) and to the Secrets Manager API (NAT or an interface VPC endpoint `com.amazonaws.REGION.secretsmanager`). A rotation function in a private subnet without either is the classic cause of "rotation failed: task timed out".

### 1.5 Managed rotation for RDS

For RDS and Aurora you can skip the Lambda entirely. With `--manage-master-user-password`, RDS generates the master password, stores it in a Secrets Manager secret it owns, and rotates it automatically (every 7 days by default; you can change the schedule). You cannot read the password from the RDS API, only from the secret, so there is no password in your CLI history, Terraform state or CloudFormation template.

| | Managed (RDS-owned secret) | Lambda rotation |
|---|---|---|
| Setup | One flag on the DB instance or cluster | Deploy a rotation function, network access, IAM |
| Scope | The master user | Any user (application users, read-only users) |
| Strategy | Single user | Single or alternating users |
| Recommended for | Master credentials | Application credentials |

Best practice: let RDS manage the master password, and give applications their own users (or IAM database authentication, Associate Chapter 06) with their own rotated secrets.

### 1.6 Getting secrets to the application

Two families of delivery:

| | Injection at start-up | Retrieval at runtime |
|---|---|---|
| How | Platform resolves the secret and sets an environment variable or file before your code starts | Your code calls the API (through an SDK, a cache library or an extension) |
| Examples | ECS task definition `secrets`, EKS Secrets Store CSI driver, CodeBuild `env.secrets-manager` | SDK `GetSecretValue`, AWS Parameters and Secrets Lambda Extension, Powertools Parameters, Secrets Manager caching libraries |
| Code changes | None | Some |
| Picks up rotation | Only when the task/pod restarts | On next cache refresh |
| Visible in env | Yes, inside the running process (but not in the task definition) | No |

**ECS.** The task definition references the secret's ARN; ECS fetches it at task start using the **task execution role** (not the task role) and sets an environment variable in the container:

```json
"secrets": [
  { "name": "DB_PASSWORD",
    "valueFrom": "arn:aws:secretsmanager:us-east-1:111122223333:secret:orders/prod/db-AbCdEf:password::" },
  { "name": "API_BASE_URL",
    "valueFrom": "arn:aws:ssm:us-east-1:111122223333:parameter/orders/prod/api-base-url" }
]
```

The `:password::` suffix selects one JSON key (format `secret-arn:json-key:version-stage:version-id`). The value never appears in the task definition. After rotation, running tasks keep the old value: force a new deployment (`aws ecs update-service --force-new-deployment`) or use alternating-users rotation so the previous credentials stay valid.

**Lambda.** There is no native "secret reference" for Lambda environment variables. Do **not** use a CloudFormation `{{resolve:secretsmanager:...}}` dynamic reference into a Lambda environment variable: it resolves at deploy time and stores the plaintext in the function configuration. Instead fetch at runtime:

- the **AWS Parameters and Secrets Lambda Extension** (a layer that runs a local HTTP cache on port 2773; your code calls `http://localhost:2773/secretsmanager/get?secretId=...` with header `X-Aws-Parameters-Secrets-Token: $AWS_SESSION_TOKEN`; default TTL 300 seconds), or
- an SDK call made **outside the handler** with an in-memory cache and TTL, or Powertools for AWS Lambda's Parameters utility.

**Caching** matters for cost (Secrets Manager bills per API call), latency and throttling. Cache with a TTL short enough to pick up rotation (minutes, not days), and on an authentication failure refresh once before failing.

### 1.7 AWS AppConfig for configuration and feature flags

Changing configuration is one of the most common causes of outages, and a bad value deploys to every instance at once. **AWS AppConfig** (a capability of Systems Manager) treats configuration like code deployment:

```
  Application ─▶ Environment (dev, prod) ─▶ Configuration profile (feature flags or freeform JSON/YAML/text)
                                               │  source: AppConfig hosted, S3, Parameter Store, Secrets Manager, SSM document, CodePipeline
                                               │  validators: JSON Schema, or a Lambda function
                                               ▼
   start-deployment(version, deployment strategy) ──▶ gradual rollout ──▶ bake time
                                                        │ CloudWatch alarm fires?
                                                        └──▶ automatic rollback
```

| Concept | Meaning |
|---|---|
| Application | Logical namespace, e.g. `orders` |
| Environment | A deployment target, optionally with CloudWatch alarms that trigger rollback |
| Configuration profile | What is deployed and where it comes from; type `AWS.AppConfig.FeatureFlags` or `AWS.Freeform` |
| Hosted configuration version | An immutable version of the data stored by AppConfig |
| Deployment strategy | Growth type (linear or exponential), growth factor, duration and bake time. Predefined: `AppConfig.AllAtOnce`, `AppConfig.Linear50PercentEvery30Seconds`, `AppConfig.Canary10Percent20Minutes`, and others |

Applications retrieve configuration through the **AppConfig Data** API: `StartConfigurationSession` returns a token, then `GetLatestConfiguration` polls with that token and only returns data when it has changed. On Lambda and containers, the **AppConfig agent/extension** (localhost port 2772) does the polling and caching for you.

Feature flag JSON (type `AWS.AppConfig.FeatureFlags`):

```json
{
  "version": "1",
  "flags":  { "newCheckout": { "name": "New checkout flow" } },
  "values": { "newCheckout": { "enabled": false } }
}
```

**When NOT to use AppConfig:** values that never change after deploy (put them in IaC), secrets (keep them in Secrets Manager, even if AppConfig can point to them), or per-user experimentation with complex targeting (a dedicated feature-flag product may fit better; AppConfig supports multi-variant flags with simple rules, check current capabilities).

### 1.8 Keeping secrets out of Git and plain environment variables

| Layer | Control |
|---|---|
| Developer machine | `.gitignore` for `.env`, `*.pem`, `credentials`; pre-commit hook running **gitleaks** |
| Repository | CI job running gitleaks on every push and PR; GitHub secret scanning and push protection |
| Pipeline | Secrets read from Secrets Manager/Parameter Store by role (Chapter 04); never echoed |
| Images | No `ENV`/`ARG` secrets; BuildKit `--mount=type=secret` for build-time secrets (Chapter 05) |
| Runtime | ECS `secrets`, Lambda extension; restrict `lambda:GetFunctionConfiguration` and `ecs:DescribeTaskDefinition` anyway |
| Logs | Do not log request headers or config objects wholesale; CloudWatch Logs data protection policies can mask patterns |
| IaC | CloudFormation `NoEcho` parameters or dynamic references; RDS `ManageMasterUserPassword`; Terraform state treated as secret (encrypted S3 backend) |

**If a secret is committed:** treat it as compromised. Rotate or revoke it *first*, then remove it from history (`git filter-repo`), because forks, clones and CI caches already have it. Deleting it in a new commit does nothing; it is still in history. AWS also scans public GitHub for AWS access keys and will open a support case and attach a quarantine policy to the leaked user.

---

## 2. Real-world scenario

**Company:** Bramblewood Pay, a payments processor with 60 services on ECS and Lambda, PCI DSS in scope.

**Problem:** An auditor samples five services and finds: database passwords as plain environment variables in task definitions (readable by 140 IAM principals with `ecs:Describe*`); one Lambda's Stripe-style API key committed to a repository two years ago; database passwords never rotated since launch; and a configuration change that set a timeout to `0` in production, causing a 40-minute outage because it went to all 300 tasks at once.

**Solution:**

| Issue | Change |
|---|---|
| Plaintext passwords in task definitions | Moved to Secrets Manager; task definitions use `secrets` with `valueFrom`; only the execution role of each service can read its own secrets (path-scoped by name prefix) |
| Committed API key | Revoked and reissued by the provider first; stored in Secrets Manager; history rewritten; gitleaks as a pre-commit hook and a required CI check |
| No rotation | RDS master passwords on managed rotation; application users on alternating-users Lambda rotation every 30 days |
| Big-bang config changes | Runtime settings moved to AppConfig with a JSON Schema validator (`timeoutMs` minimum 100) and `Linear 20% every 6 minutes` with CloudWatch alarm rollback |
| Cost of 300 tasks calling Secrets Manager | Values injected at start; Lambda functions use the extension with a 5-minute TTL |

**Outcome:** audit findings closed in six weeks. Two months later a bad flag value was caught by the validator before deployment; another was rolled back automatically after 6% of traffic saw errors.

**Lesson:** secrets and configuration need different tools. Secrets need encryption, least-privilege reads and rotation; configuration needs validation and gradual rollout.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

### 3.1 Parameter Store

```bash
aws ssm put-parameter --name /ch09/dev/log-level --type String --value INFO
aws ssm put-parameter --name /ch09/dev/api-key --type SecureString --value 'demo-not-a-real-key'
```

- `--type SecureString`: encrypted with `alias/aws/ssm`; add `--key-id alias/<your-key>` for a customer managed key.
- `--tier Advanced`: for values over 4 KB or parameter policies (expiration notifications); costs money.
- Add `--overwrite` to update an existing parameter (creates a new version).

```bash
aws ssm get-parameter --name /ch09/dev/api-key --query Parameter.Value --output text
# AQICAHh...  (ciphertext: you asked without decryption)

aws ssm get-parameter --name /ch09/dev/api-key --with-decryption --query Parameter.Value --output text
# demo-not-a-real-key

aws ssm get-parameters-by-path --path /ch09/dev --recursive --with-decryption \
  --query 'Parameters[].[Name,Type,Version]' --output table

aws ssm get-parameter-history --name /ch09/dev/log-level --query 'Parameters[].[Version,Value]'
```

### 3.2 Secrets Manager

```bash
PW=$(aws secretsmanager get-random-password --password-length 32 \
       --exclude-punctuation --query RandomPassword --output text)

aws secretsmanager create-secret \
  --name ch09/dev/db \
  --description "Demo DB credentials" \
  --secret-string "{\"username\":\"app\",\"password\":\"$PW\",\"host\":\"db.internal\",\"port\":5432}"
unset PW
```

- `--secret-string`: JSON is conventional; the RDS rotation templates expect `username`, `password`, `host`, `port`, `engine`.
- `--kms-key-id`: a customer managed key, required for cross-account access.
- `--add-replica-regions Region=us-west-2`: replicate for multi-region applications.

```bash
aws secretsmanager get-secret-value --secret-id ch09/dev/db --query SecretString --output text
aws secretsmanager describe-secret --secret-id ch09/dev/db \
  --query '{rotation:RotationEnabled,versions:VersionIdsToStages}'
```

Write a new value and watch the labels move:

```bash
aws secretsmanager put-secret-value --secret-id ch09/dev/db \
  --secret-string '{"username":"app","password":"second-value","host":"db.internal","port":5432}'

aws secretsmanager list-secret-version-ids --secret-id ch09/dev/db \
  --query 'Versions[].[VersionId,join(`,`,VersionStages)]' --output table
```

Example output:

```
-------------------------------------------------------------
|                   ListSecretVersionIds                    |
+---------------------------------------+-------------------+
|  0b6f2c1e-...                         |  AWSPREVIOUS      |
|  9a7d41b3-...                         |  AWSCURRENT       |
+---------------------------------------+-------------------+
```

Read the previous version (what a rollback would use):

```bash
aws secretsmanager get-secret-value --secret-id ch09/dev/db --version-stage AWSPREVIOUS \
  --query SecretString --output text
```

Configure Lambda-based rotation (for a function you deployed from an AWS template or wrote yourself):

```bash
aws secretsmanager rotate-secret \
  --secret-id orders/prod/db-app \
  --rotation-lambda-arn arn:aws:lambda:us-east-1:111122223333:function:orders-db-rotation \
  --rotation-rules '{"ScheduleExpression":"rate(30 days)","Duration":"2h"}'
```

- `--rotation-lambda-arn`: the function implementing the four steps. Secrets Manager must be allowed to invoke it (`aws lambda add-permission --principal secretsmanager.amazonaws.com`).
- `--rotation-rules`: `AutomaticallyAfterDays` or `ScheduleExpression` (`rate()` or `cron()`), plus an optional window `Duration`.
- Running `rotate-secret` also triggers an immediate rotation unless you pass `--no-rotate-immediately`.

Managed master password for RDS (shown for reference; the lab does not create a database):

```bash
aws rds create-db-instance \
  --db-instance-identifier orders-db \
  --engine postgres --db-instance-class db.t4g.micro --allocated-storage 20 \
  --master-username dbadmin \
  --manage-master-user-password \
  --no-publicly-accessible

aws rds describe-db-instances --db-instance-identifier orders-db \
  --query 'DBInstances[0].MasterUserSecret'     # SecretArn, SecretStatus, KmsKeyId
```

- `--manage-master-user-password`: no `--master-user-password`; RDS creates and rotates the secret. Add `--master-user-secret-kms-key-id` for a customer managed key. Existing instances can switch with `modify-db-instance --manage-master-user-password`.

### 3.3 Reading at runtime with caching (Python Lambda)

```python
import json, os, time, boto3

_sm = boto3.client("secretsmanager")      # created once per execution environment
_cache = {"value": None, "expires": 0.0}
TTL = int(os.environ.get("SECRET_TTL_SECONDS", "300"))

def get_db_secret(force=False):
    now = time.time()
    if force or _cache["value"] is None or now >= _cache["expires"]:
        resp = _sm.get_secret_value(SecretId=os.environ["SECRET_ID"])
        _cache["value"] = json.loads(resp["SecretString"])
        _cache["expires"] = now + TTL
    return _cache["value"]

def handler(event, context):
    secret = get_db_secret()
    # Never log the secret itself
    return {"user": secret["username"], "cached_until": int(_cache["expires"])}
```

Only the secret's ARN/name is in the environment; the value is fetched with the function's role and cached across warm invocations. In production, also call `get_db_secret(force=True)` once when the database rejects the credentials (rotation happened).

### 3.4 AppConfig feature flags

```bash
APP_ID=$(aws appconfig create-application --name ch09-app --query Id --output text)
ENV_ID=$(aws appconfig create-environment --application-id $APP_ID --name dev --query Id --output text)
PROF_ID=$(aws appconfig create-configuration-profile --application-id $APP_ID \
  --name flags --location-uri hosted --type AWS.AppConfig.FeatureFlags --query Id --output text)
```

- `--location-uri hosted`: AppConfig stores the data itself (other sources: `ssm-parameter://...`, `s3://...`).
- `--type AWS.AppConfig.FeatureFlags`: enables the flags schema and console editor.

Create a version and deploy it:

```bash
cat > flags.json <<'EOF'
{ "version": "1",
  "flags":  { "newCheckout": { "name": "New checkout flow" } },
  "values": { "newCheckout": { "enabled": true } } }
EOF

VERSION=$(aws appconfig create-hosted-configuration-version \
  --application-id $APP_ID --configuration-profile-id $PROF_ID \
  --content-type application/json --content fileb://flags.json \
  version-out.json --query VersionNumber --output text)

STRATEGY=$(aws appconfig list-deployment-strategies \
  --query "Items[?Name=='AppConfig.AllAtOnce'].Id" --output text)

aws appconfig start-deployment --application-id $APP_ID --environment-id $ENV_ID \
  --deployment-strategy-id $STRATEGY --configuration-profile-id $PROF_ID \
  --configuration-version $VERSION
```

- `fileb://`: the content is sent as raw bytes. The trailing `version-out.json` is the required outfile positional argument.
- `--deployment-strategy-id`: use a linear or canary strategy in production; `AllAtOnce` is for labs.

Retrieve it as an application would:

```bash
TOKEN=$(aws appconfigdata start-configuration-session \
  --application-identifier ch09-app --environment-identifier dev \
  --configuration-profile-identifier flags \
  --query InitialConfigurationToken --output text)

aws appconfigdata get-latest-configuration --configuration-token $TOKEN flags-out.json
cat flags-out.json     # {"newCheckout":{"enabled":true}}
```

The response includes `NextPollConfigurationToken`; a real client polls with it, and receives empty content when nothing changed.

### 3.5 gitleaks

```bash
# Scan the full Git history of the current repository (gitleaks v8.19+ syntax)
gitleaks git -v .

# Scan a directory without Git (e.g. a build context)
gitleaks dir -v .

# Older v8 releases use: gitleaks detect --source . -v
```

Pre-commit hook (`.pre-commit-config.yaml`; check the latest release tag):

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
```

A non-zero exit code means leaks were found, so the same command fails a CI job.

### 3.6 Command reference

| Command | Purpose |
|---|---|
| `aws ssm put-parameter --type String\|SecureString [--overwrite]` | Create or update a parameter |
| `aws ssm get-parameter --with-decryption` | Read a (decrypted) parameter |
| `aws ssm get-parameters-by-path --path --recursive` | Read a hierarchy |
| `aws ssm get-parameter-history` / `delete-parameter` | Versions / delete |
| `aws secretsmanager create-secret` / `put-secret-value` | Create / new version |
| `aws secretsmanager get-secret-value [--version-stage]` | Read a secret |
| `aws secretsmanager get-random-password` | Generate a password |
| `aws secretsmanager rotate-secret` / `cancel-rotate-secret` | Configure or trigger / stop rotation |
| `aws secretsmanager list-secret-version-ids` | Versions and staging labels |
| `aws secretsmanager put-resource-policy` | Cross-account access |
| `aws secretsmanager delete-secret [--recovery-window-in-days \| --force-delete-without-recovery]` | Delete |
| `aws rds create-db-instance --manage-master-user-password` | RDS-managed rotated master secret |
| `aws appconfig create-application/-environment/-configuration-profile` | AppConfig setup |
| `aws appconfig create-hosted-configuration-version` / `start-deployment` | Publish and roll out a version |
| `aws appconfigdata start-configuration-session` / `get-latest-configuration` | Retrieve configuration |
| `gitleaks git` / `gitleaks dir` | Scan for committed secrets |

---

## 4. Hands-on lab

**Goal:** store config and secrets, read them from a Lambda with least privilege and caching, observe versioning, and toggle a feature flag through AppConfig. **Cost:** Parameter Store standard is free; one Secrets Manager secret is billed per month prorated (a day costs a fraction of a cent, and new secrets may have a free trial, check current terms); Lambda and AppConfig at this volume are within free tiers or cost cents.

1. Create the parameters (3.1) and the secret (3.2). Confirm `get-parameter` without `--with-decryption` returns ciphertext.
2. Create the Lambda role, allowed to read only this secret:
   ```bash
   cat > trust-lambda.json <<'EOF'
   { "Version": "2012-10-17", "Statement": [{ "Effect": "Allow",
     "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" }] }
   EOF
   aws iam create-role --role-name ch09-lambda-role --assume-role-policy-document file://trust-lambda.json
   aws iam attach-role-policy --role-name ch09-lambda-role \
     --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
   SECRET_ARN=$(aws secretsmanager describe-secret --secret-id ch09/dev/db --query ARN --output text)
   aws iam put-role-policy --role-name ch09-lambda-role --policy-name read-secret --policy-document \
     "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"secretsmanager:GetSecretValue\",\"Resource\":\"$SECRET_ARN\"}]}"
   ```
3. Save the code from 3.3 as `app.py`, zip it and create the function (wait about 10 seconds after creating the role):
   ```bash
   zip fn.zip app.py
   aws lambda create-function --function-name ch09-secret-reader \
     --runtime python3.12 --handler app.handler --zip-file fileb://fn.zip \
     --role arn:aws:iam::$ACCOUNT_ID:role/ch09-lambda-role \
     --environment "Variables={SECRET_ID=ch09/dev/db,SECRET_TTL_SECONDS=60}"
   ```
4. Invoke it twice: `aws lambda invoke --function-name ch09-secret-reader out.json && cat out.json`. The second call within 60 seconds returns the same `cached_until`.
5. Run `aws lambda get-function-configuration --function-name ch09-secret-reader --query Environment`. Only the secret *name* is visible.
6. **Least privilege check:** change `SECRET_ID` to `ch09/dev/other` with `update-function-configuration` and invoke. Expect `AccessDeniedException` (or `ResourceNotFoundException`, depending on whether it exists). Change it back.
7. **Versions:** run `put-secret-value` (3.2) and list versions. Invoke the function: within the TTL it still returns the cached value; after 60 seconds it picks up the new one. This is exactly the window rotation must tolerate.
8. **AppConfig:** run all of 3.4. Then edit `flags.json` to `"enabled": false`, create a new hosted version, deploy it, and retrieve again with a *new* session. Check deployment status with `aws appconfig get-deployment --application-id $APP_ID --environment-id $ENV_ID --deployment-number 2 --query State`.
9. **gitleaks:** in a scratch Git repository, commit a file containing `aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` (the AWS documentation example key) and run `gitleaks git -v .`. Observe the finding, then delete the scratch repository.

## 5. Cleanup

```bash
aws lambda delete-function --function-name ch09-secret-reader
aws logs delete-log-group --log-group-name /aws/lambda/ch09-secret-reader
aws iam delete-role-policy --role-name ch09-lambda-role --policy-name read-secret
aws iam detach-role-policy --role-name ch09-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name ch09-lambda-role

# Secrets Manager keeps deleted secrets for 7-30 days (and still bills) unless forced
aws secretsmanager delete-secret --secret-id ch09/dev/db --force-delete-without-recovery

aws ssm delete-parameters --names /ch09/dev/log-level /ch09/dev/api-key

# AppConfig: environment, hosted versions, profile, application (in that order).
# AppConfig.AllAtOnce still has a bake time; if delete-environment says a deployment is in progress,
# wait for it to complete (get-deployment ... --query State) and retry.
aws appconfig delete-environment --application-id $APP_ID --environment-id $ENV_ID
for v in $(aws appconfig list-hosted-configuration-versions --application-id $APP_ID \
             --configuration-profile-id $PROF_ID --query 'Items[].VersionNumber' --output text); do
  aws appconfig delete-hosted-configuration-version --application-id $APP_ID \
    --configuration-profile-id $PROF_ID --version-number $v
done
aws appconfig delete-configuration-profile --application-id $APP_ID --configuration-profile-id $PROF_ID
aws appconfig delete-application --application-id $APP_ID

rm -f fn.zip out.json flags.json flags-out.json version-out.json trust-lambda.json
```

If you created the RDS instance from 3.2 anyway, delete it (`aws rds delete-db-instance --db-instance-identifier orders-db --skip-final-snapshot`): RDS bills per hour. Its managed secret is deleted with it.

## 6. Common mistakes

- **Secrets in plain environment variables** of task definitions or Lambda configuration, readable by anyone with describe permissions and often copied into logs.
- **CloudFormation dynamic references into Lambda environment variables**, which write plaintext into the function configuration.
- **Using the task role instead of the task execution role** for ECS `secrets`. The execution role fetches injected secrets; the task role is for calls your code makes.
- **Forgetting `kms:Decrypt`** on a customer managed key, causing `AccessDenied` even with correct `ssm` or `secretsmanager` permissions.
- **Rotation Lambda without network path** to the database or the Secrets Manager endpoint; rotation times out.
- **Rotating without the app refreshing**: injected values only change on restart, and caches with long TTLs keep stale passwords. Use alternating users or refresh on auth failure.
- **Calling `GetSecretValue` on every request** without caching: cost, latency and throttling.
- **Deleting a committed secret in a new commit** and considering it fixed. Rotate first; history and forks still have it.
- **Deleting a secret and recreating one with the same name** during the recovery window: it fails until you restore or force-delete.
- **Feature flags with no validation and instant rollout**: the same blast radius as a bad code deploy, with fewer safeguards.

## 7. Review questions

1. Name three reasons to choose Secrets Manager over Parameter Store `SecureString`.
2. List the four steps of a Secrets Manager rotation function and what `AWSPENDING` means.
3. Which IAM role does ECS use to inject a secret into a container, and what must it be allowed to do?
4. *Scenario:* A company must rotate the master password of an Aurora PostgreSQL cluster every 30 days with the least operational overhead, and nobody should know the password. What do you configure?
5. *Scenario:* A Lambda function reads an API key from Secrets Manager on every invocation. At peak it is invoked 2,000 times per second; costs are high and some calls are throttled. What is the best fix with minimal code change?
6. *Scenario:* Application users report login errors for a few minutes every time a database credential rotates. What rotation strategy change removes this?
7. *Scenario:* A team wants to change a timeout value used by 500 containers in production, reject invalid values, roll out to 10% first, and roll back automatically if an error-rate alarm fires. Which service and features?
8. A developer accidentally pushed an AWS access key to a public repository and then pushed a commit removing it. What should happen next, in order?

<details>
<summary>Answers</summary>

1. Built-in rotation (including managed rotation and AWS templates), cross-region replication, resource-based policies for cross-account access, larger values (64 KB), random password generation. (Parameter Store is cheaper and hierarchical.)
2. `createSecret`, `setSecret`, `testSecret`, `finishSecret`. `AWSPENDING` labels the new version being created and tested; it becomes `AWSCURRENT` in `finishSecret`.
3. The task execution role. It needs `secretsmanager:GetSecretValue` (or `ssm:GetParameters`) on the referenced ARNs and `kms:Decrypt` if a customer managed key is used.
4. Enable `ManageMasterUserPassword` (`--manage-master-user-password`) on the cluster so RDS stores the password in Secrets Manager and rotates it, and set the rotation schedule on that secret to 30 days. No custom Lambda.
5. Cache the secret: add the AWS Parameters and Secrets Lambda Extension layer and read through `localhost:2773` (or cache in a global variable with a TTL). This cuts API calls and latency.
6. Switch from single-user to alternating-users rotation, so the previous credentials remain valid while clients refresh.
7. AWS AppConfig: a configuration profile with a JSON Schema (or Lambda) validator, a deployment strategy such as a 10% canary or linear growth with bake time, and an environment monitor on the CloudWatch alarm for automatic rollback.
8. Deactivate and delete the key (and investigate CloudTrail for misuse) immediately, issue new credentials (preferably roles instead of keys), then purge the key from Git history, and add gitleaks/secret scanning to prevent recurrence. Removing it in a later commit does not help.

</details>

## Key takeaways

- Secrets and configuration are different problems: secrets need encryption, least-privilege reads and rotation; configuration needs validation and safe rollout.
- Parameter Store is cheap, hierarchical and fine for configuration and simple secrets; Secrets Manager adds rotation, replication, resource policies and larger values.
- Rotation moves `AWSPENDING` to `AWSCURRENT` through four Lambda steps; prefer managed rotation for RDS master users and alternating users for applications.
- ECS injects secrets at start using the execution role; Lambda should fetch at runtime with a cache (extension or SDK).
- AppConfig deploys configuration and feature flags with validators, gradual rollout and alarm-based rollback.
- Never put secrets in Git, images, logs or plain environment variables; scan with gitleaks and rotate first when something leaks.

**Previous:** [Chapter 08 · Serverless Architecture and Step Functions](08-serverless-and-step-functions.md) · **Next:** [Chapter 10 · Encryption with KMS](10-encryption-with-kms.md)
