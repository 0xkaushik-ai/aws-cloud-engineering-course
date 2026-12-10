# Chapter 02 · Terraform on AWS

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Chapter 01 · Infrastructure as Code with CloudFormation](01-iac-with-cloudformation.md), [Associate Chapter 01 · Custom VPC Design](../02-Associate/01-custom-vpc-design.md), [Associate Chapter 09 · S3 Advanced](../02-Associate/09-s3-advanced.md)
> **Exam relevance:** DOP-C02 Domain 2 (Configuration Management and IaC). AWS exams focus on CloudFormation and CDK, but Terraform is the most common IaC tool in job postings and interviews.

## Learning objectives

By the end of this chapter you can:

- Read and write HCL: providers, resources, data sources, variables, locals and outputs.
- Explain what Terraform state is, why it matters, and how to store it remotely in S3 with native S3 locking.
- Structure code with modules, and choose between workspaces and separate directories per environment.
- Run the core workflow: `init`, `fmt`, `validate`, `plan`, `apply`, `destroy`, and bring existing resources under management with `import`.
- Use `count` and `for_each` correctly, and know why `for_each` is usually the better choice.
- Compare Terraform with CloudFormation, and know what OpenTofu is.

---

## 1. Theory

### 1.1 What Terraform is

**Terraform** (by HashiCorp) is a declarative IaC tool that works with almost any API through **providers**. You write `.tf` files in **HCL** (HashiCorp Configuration Language), Terraform compares them with its **state** and with reality, and produces a **plan** of API calls.

```
   *.tf files ──┐
                ├──▶ terraform plan ──▶ diff ──▶ terraform apply ──▶ AWS APIs
   state file ──┤         ▲                              │
   real AWS ────┘         └────────── refresh ◀──────────┘ (state updated)
```

The big difference from CloudFormation: **you own the state.** CloudFormation keeps state inside AWS; Terraform keeps it in a file that you must store, lock, back up and protect.

### 1.2 HCL building blocks

```hcl
terraform {                                  # settings for Terraform itself
  required_version = ">= 1.11"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"                     # any 6.x, never 7.0
    }
  }
}

provider "aws" {                             # configure a provider
  region = var.region
  default_tags {
    tags = { Project = "ch02", ManagedBy = "terraform" }
  }
}

variable "region" {                          # input
  type    = string
  default = "us-east-1"
}

locals {                                     # computed values, reusable inside the module
  name_prefix = "ch02-${terraform.workspace}"
}

data "aws_availability_zones" "available" {  # read something that already exists
  state = "available"
}

resource "aws_vpc" "main" {                  # create and manage something
  cidr_block = "10.40.0.0/16"
  tags       = { Name = "${local.name_prefix}-vpc" }
}

output "vpc_id" {                            # value printed after apply, readable by others
  value = aws_vpc.main.id
}
```

| Block | Purpose | Referenced as |
|---|---|---|
| `resource "TYPE" "NAME"` | Create/update/delete a real object | `aws_vpc.main.id` |
| `data "TYPE" "NAME"` | Read-only lookup of an existing object | `data.aws_availability_zones.available.names` |
| `variable "NAME"` | Input to a module | `var.region` |
| `locals { }` | Named expressions | `local.name_prefix` |
| `output "NAME"` | Output of a module | `module.network.vpc_id` (from a parent) |
| `module "NAME"` | Call another module | `module.network.<output>` |
| `provider "NAME"` | Configure credentials, region, defaults | implicit, or `provider = aws.west` with aliases |

**References create the dependency graph.** Because the subnet references `aws_vpc.main.id`, Terraform creates the VPC first. Use `depends_on` only for hidden dependencies.

**Version constraints:** `~> 6.0` allows `6.x`; `~> 6.2.0` allows only `6.2.x`. `terraform init` records exact provider versions and checksums in `.terraform.lock.hcl`. **Commit the lock file.**

### 1.3 Providers and authentication

The AWS provider uses the same credential chain as the AWS CLI: environment variables, `~/.aws/config` profiles, SSO, container and instance roles. Never put access keys in `.tf` files.

```hcl
provider "aws" {
  region = "us-east-1"
  assume_role {
    role_arn = "arn:aws:iam::222222222222:role/terraform-deploy"   # deploy into another account
  }
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_s3_bucket" "replica" {
  provider = aws.west            # created in us-west-2
  bucket   = "my-replica-bucket-123456789012"
}
```

`default_tags` applies tags to every taggable resource the provider creates. It is the easiest way to get consistent cost allocation tags (Foundation Chapter 15).

### 1.4 Variables, types and validation

```hcl
variable "environment" {
  type        = string
  description = "dev, staging or prod"
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging or prod."
  }
}

variable "subnets" {
  type = map(object({
    cidr = string
    az   = string
  }))
}

variable "db_password" {
  type      = string
  sensitive = true          # redacted in plan output, but STILL stored in state in plain text
}
```

Values come from, lowest to highest precedence: the `default`, environment variables `TF_VAR_name`, `terraform.tfvars`, `*.auto.tfvars` files, then `-var` and `-var-file` on the command line (later flags win). In practice: one `.tfvars` file per environment, passed with `-var-file`.

### 1.5 State

The state file (`terraform.tfstate`, JSON) maps each resource address (`aws_vpc.main`) to a real ID (`vpc-0abc...`) and caches attributes.

Why it matters:

- **Without state, Terraform cannot know what it created.** Lose it and Terraform will try to create everything again (and fail on names, or duplicate resources).
- **State contains secrets.** Database passwords, private keys and tokens appear in plain text. Treat the state file as sensitive data.
- **Two people applying at once can corrupt it.** You need locking.

**Never keep state on a laptop or in Git for real work.** Use a remote backend.

### 1.6 Remote state in S3 with native locking

```
  engineer / CI ──terraform apply──▶ 1. create lock object  s3://bucket/path/terraform.tfstate.tflock
                                     2. read state          s3://bucket/path/terraform.tfstate
                                     3. call AWS APIs
                                     4. write new state     (new S3 object version)
                                     5. delete lock object
```

```hcl
terraform {
  backend "s3" {
    bucket       = "tfstate-123456789012-us-east-1"
    key          = "network/dev/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

- `use_lockfile = true` turns on **S3-native locking**: Terraform creates a `.tflock` object next to the state using S3 conditional writes. Another `apply` that finds the lock waits or fails with a lock error. This arrived in Terraform 1.10 and is the recommended approach from 1.11 onwards.
- **Legacy DynamoDB locking:** older setups use `dynamodb_table = "terraform-locks"` (a table with a `LockID` string partition key). It still works but is deprecated in favor of `use_lockfile`. When migrating, you can set both for a transition period, then remove the DynamoDB table.
- **State bucket hardening:** versioning on (your undo button for corrupted state), Block Public Access on, default encryption (SSE-S3 or SSE-KMS), a bucket policy that denies non-TLS access, and IAM limited to the CI role and a small admin group.
- **Backend blocks cannot use variables.** For per-environment values use partial configuration: `terraform init -backend-config=dev.s3.tfbackend`.
- **Chicken and egg:** the state bucket must exist before `init`. Create it once with the CLI (section 3.1) or a tiny bootstrap configuration with local state.

**Reading another configuration's outputs:**

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "tfstate-123456789012-us-east-1"
    key    = "network/dev/terraform.tfstate"
    region = "us-east-1"
  }
}
# data.terraform_remote_state.network.outputs.vpc_id
```

This gives read access to the *whole* state of the other configuration, secrets included. Publishing values to SSM Parameter Store and reading them with `data "aws_ssm_parameter"` is a looser, safer coupling, the same advice as for CloudFormation exports.

### 1.7 Modules

A **module** is any directory of `.tf` files. The directory you run Terraform in is the **root module**; it calls **child modules**.

```
infra/
├── modules/
│   └── network/              ← reusable child module
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── envs/
    ├── dev/                  ← root module, own state
    │   ├── main.tf           (module "network" { source = "../../modules/network" ... })
    │   ├── backend.tf
    │   └── terraform.tfvars
    └── prod/                 ← root module, own state
        └── ...
```

```hcl
module "network" {
  source      = "../../modules/network"     # local path
  # source    = "terraform-aws-modules/vpc/aws"   # public registry
  # version   = "~> 5.0"                          # pin registry module versions
  name        = "dev"
  cidr_block  = "10.40.0.0/16"
}
```

Module design rules: small, single-purpose, inputs with types and descriptions, outputs for everything a caller might need, no provider blocks inside reusable modules (let the caller pass providers), and pin versions of anything remote.

### 1.8 Workspaces vs separate directories per environment

| | CLI workspaces | Separate root directories (or separate state keys) |
|---|---|---|
| How | `terraform workspace new prod`; same code, state stored under a `env:/prod/` prefix | `envs/dev`, `envs/prod`, each with its own backend key |
| Code differences between envs | Must be expressed with `terraform.workspace` conditionals | Each env can call modules with different inputs, or even different module versions |
| Credentials / accounts | Same backend, usually the same account | Easy to point each env at a different account and role |
| Risk | Easy to apply to the wrong workspace; no visible difference in the code | You see which env you are in from the path |
| Best for | Short-lived copies (feature branches, test environments) of the same thing | Long-lived dev/staging/prod, especially in separate accounts |

**Recommendation:** separate directories (or a wrapper such as Terragrunt) for real environments, workspaces for ephemeral copies.

### 1.9 `count` vs `for_each`

```hcl
# count: indexed by number
resource "aws_subnet" "by_count" {
  count      = 3
  vpc_id     = aws_vpc.main.id
  cidr_block = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index)
}
# addresses: aws_subnet.by_count[0], [1], [2]

# for_each: indexed by key
resource "aws_subnet" "by_key" {
  for_each          = var.subnets            # map(object({cidr, az}))
  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value.cidr
  availability_zone = each.value.az
  tags              = { Name = each.key }
}
# addresses: aws_subnet.by_key["public-a"], ["public-b"]
```

**Why `for_each` is usually better:** remove the first element of a `count` list and every later index shifts, so Terraform destroys and recreates subnets 1 and 2. With `for_each`, removing `"public-a"` affects only that one key.

Use `count` for simple on/off switches: `count = var.enable_nat ? 1 : 0`.

### 1.10 Plan, apply, import and refactoring

- `terraform plan -out=tfplan` saves an exact plan; `terraform apply tfplan` applies *that* plan, no more, no less. In CI, plan in one job, review, apply the saved file in another.
- Plan symbols: `+` create, `~` update in place, `-` destroy, `-/+` destroy then create (replacement), `+/-` create then destroy (with `create_before_destroy`). Like CloudFormation's `Replacement: True`, **`-/+` on a stateful resource is the line to read twice.**
- **Import** existing resources: the `import` block (Terraform 1.5+) is reviewable in a plan, and `terraform plan -generate-config-out=generated.tf` can write the resource block for you. The older `terraform import ADDRESS ID` command changes state immediately with no plan.
- **Refactor without destroying:** a `moved` block tells Terraform that `aws_subnet.by_count[0]` is now `aws_subnet.by_key["public-a"]`. A `removed` block stops managing a resource without destroying it.
- `lifecycle { prevent_destroy = true }` makes any plan that would destroy the resource fail. `lifecycle { ignore_changes = [tags["LastScanned"]] }` ignores attributes something else manages.

### 1.11 Drift in Terraform

Every `plan` refreshes state from AWS and shows differences. `terraform plan -refresh-only` shows *only* drift without proposing config changes; `terraform apply -refresh-only` accepts reality into state. Unlike CloudFormation, a normal `apply` will **revert** drift back to the code. Scheduled `plan -detailed-exitcode` jobs (exit code 2 means changes) are a cheap drift detector.

### 1.12 Terraform vs CloudFormation

| | Terraform | CloudFormation |
|---|---|---|
| Scope | Multi-cloud and SaaS (AWS, GitHub, Datadog, Cloudflare...) | AWS (plus registry extensions) |
| Language | HCL with real expressions, `for_each`, functions | JSON/YAML with intrinsic functions |
| State | You manage it (S3 + lock) | Managed by AWS |
| Preview | `plan` (very readable) | Change sets |
| Rollback on failure | None: partial apply stays, you fix forward | Automatic rollback |
| Drift | Shown in every plan; apply reverts it | On-demand detection; no auto-fix |
| Multi-account rollout | Your own pipeline / tooling | StackSets |
| New AWS features | Provider release needed (usually quick, open source) | Often available at launch (check per feature) |
| Cost | CLI free; HCP Terraform has paid tiers | Free |
| License | Business Source License (BSL 1.1) since August 2023 | Proprietary service |

**When NOT to use Terraform:** an AWS-only organization that relies heavily on StackSets, Service Catalog or Control Tower customizations, with no appetite for owning state. **When it shines:** multi-provider estates, platform teams that want one tool for AWS plus GitHub plus DNS plus monitoring.

### 1.13 OpenTofu

In August 2023 HashiCorp moved Terraform from the open source MPL 2.0 license to the Business Source License. The community forked the last MPL version as **OpenTofu**, now hosted by the Linux Foundation. Its CLI is `tofu` (`tofu init`, `tofu plan`...), it reads the same HCL and AWS provider, and it has added its own features such as client-side state encryption. Most of this chapter applies to both; check compatibility notes for newer features before switching, since the two projects diverge over time.

---

## 2. Real-world scenario

**Company:** Brightwater Media, a video platform with 3 AWS accounts (dev, staging, prod) plus Cloudflare DNS and Datadog monitoring.

**Problem:** six engineers ran Terraform from laptops with local state copied around on Slack. In one month:

- Two engineers applied at the same time; the state file was overwritten and 14 resources were "forgotten". Re-importing them took a day.
- A `count`-based list of 12 S3 buckets had its first element removed; the plan proposed destroying and recreating 11 buckets. It was caught by luck in review.
- The database password appeared in a state file attached to a support ticket.

**Solution:**

| Problem | Change |
|---|---|
| Local state, no locking | S3 backend per account and env, `use_lockfile = true`, versioning on, SSE-KMS with a dedicated key |
| Who can touch state | Only the CI deploy role and two platform admins can read the state bucket; bucket policy denies everyone else |
| Laptop applies | Applies only from CI via OIDC roles (Chapter 04); humans run `plan` read-only |
| Index-shift disasters | Refactor to `for_each` with `moved` blocks; no resources were recreated |
| Secrets in state | RDS password generated and stored by RDS-managed Secrets Manager integration, so Terraform never sees it |
| Environment confusion | Workspaces replaced by `envs/dev`, `envs/staging`, `envs/prod` directories, each assuming a role in its own account |

**Outcome:** no state conflicts in the following six months; plan review time fell because diffs were small and keyed by name; one tool now manages AWS, Cloudflare and Datadog together.

**Lesson:** Terraform's power comes with the job of guarding state. Lock it, version it, encrypt it, and treat it as a secret.

---

## 3. Commands

Install Terraform 1.11 or later (or OpenTofu) from the official package repositories, then:

```bash
terraform version
```

### 3.1 Bootstrap the state bucket (once per account)

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="tfstate-${ACCOUNT_ID}-us-east-1"

aws s3api create-bucket --bucket "$BUCKET" --region us-east-1
aws s3api put-bucket-versioning --bucket "$BUCKET" \
  --versioning-configuration Status=Enabled
aws s3api put-public-access-block --bucket "$BUCKET" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-encryption --bucket "$BUCKET" \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

- `create-bucket` in `us-east-1` needs no `--create-bucket-configuration`; every other region requires `LocationConstraint`.
- Versioning lets you restore an earlier state version if a bad apply corrupts it.

### 3.2 The lab configuration

Create a directory `ch02/` with these files.

`versions.tf`:

```hcl
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
  backend "s3" {
    key          = "ch02/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
    # bucket is supplied at init time with -backend-config
  }
}

provider "aws" {
  region = var.region
  default_tags {
    tags = { Project = "ch02", ManagedBy = "terraform" }
  }
}
```

`variables.tf`:

```hcl
variable "region" {
  type    = string
  default = "us-east-1"
}

variable "vpc_cidr" {
  type    = string
  default = "10.40.0.0/16"
}

variable "subnets" {
  description = "Subnet name => index used to carve the CIDR and pick an AZ"
  type        = map(number)
  default = {
    "public-a" = 0
    "public-b" = 1
  }
}
```

`main.tf`:

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  name = "ch02-${terraform.workspace}"
}

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  tags                 = { Name = "${local.name}-vpc" }
}

resource "aws_subnet" "public" {
  for_each          = var.subnets
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, each.value)
  availability_zone = data.aws_availability_zones.available.names[each.value]
  tags              = { Name = "${local.name}-${each.key}" }
}

resource "aws_security_group" "web" {
  name_prefix = "${local.name}-web-"
  description = "HTTPS from anywhere"
  vpc_id      = aws_vpc.main.id
}

resource "aws_vpc_security_group_ingress_rule" "https" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}

resource "aws_ssm_parameter" "vpc_id" {
  name  = "/ch02/${terraform.workspace}/vpc_id"
  type  = "String"
  value = aws_vpc.main.id
}
```

`outputs.tf`:

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_ids" {
  value = { for k, s in aws_subnet.public : k => s.id }
}
```

Everything here is free: VPCs, subnets, security groups and standard SSM parameters cost nothing.

### 3.3 Init, format, validate

```bash
cd ch02
terraform init -backend-config="bucket=${BUCKET}"
terraform fmt -recursive
terraform validate
```

- `init`: downloads providers into `.terraform/`, writes `.terraform.lock.hcl`, configures the backend. `-backend-config` fills in partial backend settings. Add `-upgrade` to move to newer allowed provider versions; `-reconfigure` or `-migrate-state` when changing backends.
- `fmt -recursive`: rewrites files in canonical style. In CI use `terraform fmt -check -recursive` (non-zero exit if anything is unformatted).
- `validate`: checks syntax and references without calling AWS.

### 3.4 Plan and apply

```bash
terraform plan -out=tfplan
terraform show tfplan          # human-readable view of the saved plan
terraform apply tfplan
```

Example plan summary:

```
Plan: 6 to add, 0 to change, 0 to destroy.
```

- `-out=tfplan`: saves the plan; `apply tfplan` does not ask again because you already reviewed it.
- `-var 'vpc_cidr=10.50.0.0/16'` / `-var-file=prod.tfvars`: supply variables.
- `-target=ADDRESS`: limit to one resource. For emergencies only; it hides the rest of the drift.
- `-detailed-exitcode` (plan): exit 0 no changes, 1 error, 2 changes present.
- `-auto-approve` (apply without a plan file): skip the prompt. Only in pipelines that apply a reviewed plan.

### 3.5 Inspect state and outputs

```bash
terraform state list
terraform state show 'aws_subnet.public["public-a"]'
terraform output
terraform output -json subnet_ids
aws s3 ls "s3://${BUCKET}/ch02/"
```

Quote addresses containing `[` and `"` so your shell doesn't interpret them. While an apply is running, the `aws s3 ls` shows a `terraform.tfstate.tflock` object.

### 3.6 Refactoring and import

Rename a key safely with a `moved` block:

```hcl
moved {
  from = aws_subnet.public["public-a"]
  to   = aws_subnet.public["web-a"]
}
```

Import a security group created outside Terraform:

```hcl
import {
  to = aws_security_group.legacy
  id = "sg-0123456789abcdef0"
}
```

```bash
terraform plan -generate-config-out=generated.tf
```

- Terraform writes a `resource "aws_security_group" "legacy"` block into `generated.tf`. Review and tidy it, then `apply` to record it in state. Remove the `import` block afterwards.
- Legacy one-shot form: `terraform import aws_security_group.legacy sg-0123456789abcdef0`.

Other state commands: `terraform state mv` (old way to rename), `terraform state rm` (forget without destroying), `terraform force-unlock LOCK_ID` (only when you are certain the lock holder has died).

### 3.7 Workspaces

```bash
terraform workspace list
terraform workspace new test
terraform workspace select test
terraform plan          # local.name is now ch02-test, state key env:/test/ch02/terraform.tfstate
terraform workspace select default
```

### 3.8 Destroy

```bash
terraform plan -destroy -out=destroy.tfplan
terraform apply destroy.tfplan
# or simply: terraform destroy
```

### 3.9 Command reference

| Command | Purpose |
|---|---|
| `terraform init [-backend-config=...] [-upgrade]` | Download providers/modules, configure backend |
| `terraform fmt [-check] -recursive` | Format code |
| `terraform validate` | Static validation |
| `terraform plan -out=tfplan` | Preview and save the plan |
| `terraform apply tfplan` | Apply a saved plan |
| `terraform plan -refresh-only` | Show drift only |
| `terraform destroy` | Delete everything in this state |
| `terraform state list` / `state show` / `state rm` / `state mv` | Inspect and edit state |
| `terraform output [-json]` | Read outputs |
| `terraform import` / `import {}` block | Adopt existing resources |
| `terraform workspace new/select/list/delete` | Manage workspaces |
| `terraform force-unlock ID` | Remove a stale lock |
| `terraform providers lock -platform=...` | Record checksums for other OS/CPU platforms |
| `tofu <same subcommands>` | OpenTofu equivalent |

---

## 4. Hands-on lab

**Goal:** a VPC with two subnets, a security group and an SSM parameter, state in S3 with native locking, then a safe refactor and an import. **Cost:** free (S3 state storage is a few KB).

1. Run section 3.1 to create and harden the state bucket.
2. Create the four files from section 3.2. Run `init`, `fmt`, `validate`.
3. `terraform plan -out=tfplan`, read every line, then `terraform apply tfplan`.
4. In the S3 console or with `aws s3api list-object-versions --bucket "$BUCKET" --prefix ch02/`, look at the state object. Open it (`aws s3 cp s3://$BUCKET/ch02/terraform.tfstate -`) and find the VPC ID. Notice how much detail it holds.
5. **Locking test:** open two terminals in `ch02/`. In terminal 1 run `terraform apply` and leave it at the "Enter a value" prompt. In terminal 2 run `terraform plan`. Read the lock error and the lock info. Answer `no` in terminal 1.
6. **count vs for_each thought experiment:** add `"public-c" = 2` to the `subnets` default, plan, and confirm only one subnet is added. Then remove `"public-a"` and confirm only that subnet would be destroyed. Restore the original map. Ask yourself what would happen with a `count` over a list.
7. **Safe rename:** rename key `public-a` to `web-a` in the variable default and add the `moved` block from section 3.6. Plan: it must show `has moved to`, with 0 to add and 0 to destroy (tags change in place because the `Name` tag includes the key). Apply.
8. **Drift:** add a tag to the VPC in the console (`Owner = me`). Run `terraform plan -refresh-only` and then `terraform plan`. Note that a normal apply would remove the tag.
9. **Import:** create a security group outside Terraform:

   ```bash
   VPC_ID=$(terraform output -raw vpc_id)
   aws ec2 create-security-group --group-name ch02-legacy \
     --description "created by hand" --vpc-id "$VPC_ID" --query GroupId --output text
   ```

   Add an `import` block with that ID, run `terraform plan -generate-config-out=generated.tf`, inspect the generated file, and apply.
10. **Workspaces:** run section 3.7, `terraform apply` in the `test` workspace, and confirm a second VPC named `ch02-test-vpc` exists with its own state key. Then `terraform destroy` in `test` and switch back to `default`.

## 5. Cleanup

```bash
cd ch02

# destroy anything left in the test workspace
terraform workspace select test && terraform destroy -auto-approve
terraform workspace select default
terraform workspace delete test

# destroy the main stack (includes the imported legacy SG)
terraform destroy -auto-approve

# delete every version of every object in the state bucket, then the bucket
aws s3api list-object-versions --bucket "$BUCKET" \
  --query '{Objects: [Versions,DeleteMarkers][][].{Key:Key,VersionId:VersionId}}' \
  --output json > /tmp/ch02-versions.json
aws s3api delete-objects --bucket "$BUCKET" --delete file:///tmp/ch02-versions.json
aws s3api delete-bucket --bucket "$BUCKET"
```

`delete-objects` accepts up to 1,000 keys per call, far more than this lab creates. If the bucket still has objects, rerun the last three commands. Keep the bucket instead if you plan to continue with Terraform in later chapters. Remove local files with `rm -rf .terraform tfplan destroy.tfplan generated.tf`.

## 6. Common mistakes

- **Committing `terraform.tfstate` or `.terraform/` to Git.** Add them to `.gitignore`. Do commit `.terraform.lock.hcl`.
- **Not locking state.** Two concurrent applies will eventually corrupt it. Use `use_lockfile = true`.
- **Assuming `sensitive = true` encrypts anything.** It only hides values in CLI output. State still holds them in plain text.
- **Using `count` over lists of named things.** Index shifts cause mass recreation. Use `for_each` with stable keys.
- **Unpinned providers and modules.** A new major version arrives and your next plan wants to rewrite half the estate. Pin with `~>` and upgrade deliberately.
- **Applying without a saved plan in CI.** The world can change between plan and apply. Apply the exact plan file you reviewed.
- **`-target` as a habit.** It leaves the rest of the configuration unreconciled.
- **Huge monolithic root modules.** A single state for everything means slow plans and a huge blast radius. Split by lifecycle and ownership (network, data, apps).
- **`terraform force-unlock` while someone else is still applying.** Confirm the holder is gone first.

## 7. Review questions

1. What are the three things Terraform compares when it builds a plan?
2. What does `use_lockfile = true` do, and what did teams use before it?
3. A plan shows `-/+ aws_db_instance.main (forces replacement)`. What does that mean and what should you do?
4. Why does removing the first item from a list used with `count` cause trouble, and how does `for_each` avoid it?
5. *Scenario:* A company has dev, staging and prod in three separate AWS accounts with different instance sizes and different module versions under test. Should they use workspaces or separate directories? Why?
6. *Scenario:* A security review finds that an RDS master password is readable by every developer. Developers have read access to the Terraform state bucket. Give two fixes.
7. How do you bring an existing, hand-built S3 bucket under Terraform management in a reviewable way?
8. Name two differences in failure handling and drift handling between Terraform and CloudFormation.

<details>
<summary>Answers</summary>

1. The configuration (`.tf` files), the state file, and the real infrastructure (refreshed from the provider APIs).
2. It enables S3-native state locking: Terraform writes a `.tflock` object with a conditional write, so a second run cannot take the lock. Before it, teams used a DynamoDB table (`dynamodb_table`), which is now deprecated.
3. The database will be destroyed and recreated, losing data unless restored. Find the attribute forcing replacement, change the code to avoid it, or plan a snapshot/restore migration; add `lifecycle { prevent_destroy = true }` to guard it.
4. Addresses are positional (`[0]`, `[1]`...), so every later element shifts index and Terraform sees changed resources at each index, recreating them. `for_each` keys by stable strings so only the removed key is affected.
5. Separate directories (separate root modules and state per env), because they need different inputs, module versions and accounts/roles. Workspaces share code and backend and hide which environment you are in.
6. Restrict state bucket access to the CI role and a small admin group (bucket policy plus IAM, KMS key policy for SSE-KMS); stop Terraform from knowing the password at all (RDS-managed master password in Secrets Manager, or generate and rotate it outside Terraform).
7. Write an `import` block with the bucket name as ID, run `terraform plan -generate-config-out=...` to get the resource code, review, then apply.
8. Terraform has no automatic rollback: a failed apply leaves partial changes and you fix forward; CloudFormation rolls back automatically. Terraform shows drift in every plan and reverts it on apply; CloudFormation only detects drift on request and never fixes it automatically.

</details>

## Key takeaways

- Terraform is declarative, provider-based and multi-cloud. HCL gives you real expressions, `for_each` and modules.
- State is the heart of Terraform: store it in S3 with versioning, encryption, tight access and `use_lockfile = true`. DynamoDB locking is legacy.
- Prefer `for_each` over `count`, pin provider and module versions, commit the lock file.
- Apply saved plans in CI; read every `-/+` before approving.
- Separate directories per long-lived environment; workspaces for short-lived copies.
- Use `import` and `moved` blocks to adopt and refactor without downtime.
- OpenTofu is the open source fork; most skills transfer directly.

**Previous:** [Chapter 01 · Infrastructure as Code with CloudFormation](01-iac-with-cloudformation.md) · **Next:** [Chapter 03 · AWS CDK](03-aws-cdk.md)
