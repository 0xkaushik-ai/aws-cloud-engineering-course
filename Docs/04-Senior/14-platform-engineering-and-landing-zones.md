# Chapter 14 · Platform Engineering and Landing Zones

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md), [Chapter 03 · Identity at Scale](03-identity-at-scale.md), [Chapter 11 · Governance and Compliance](11-governance-and-compliance.md), [Professional Chapter 02 · Terraform on AWS](../03-Professional/02-terraform-on-aws.md), [Professional Chapter 04 · CI/CD Pipelines](../03-Professional/04-ci-cd-pipelines.md)
> **Exam relevance:** SAP-C02, Domain 1 (Design Solutions for Organizational Complexity) and Domain 2 (Design for New Solutions)

## Learning objectives

By the end of this chapter you can:

- Define a landing zone and list the capabilities a production-ready one must provide.
- Choose between AWS Control Tower, Landing Zone Accelerator on AWS and a custom landing zone, and defend the choice.
- Explain how Account Factory and Account Factory for Terraform (AFT) vend accounts, and where customizations belong.
- Design golden paths and self-service products with AWS Service Catalog.
- Explain what an internal developer platform is, and run a platform as a product with users, a roadmap and metrics.
- Balance paved roads against guardrails, and decide when a team may leave the road.

---

## 1. Theory

### 1.1 The problem platforms solve

At 5 engineers, everyone knows how to deploy. At 50, each team has its own pipeline, its own Terraform style, its own logging and its own way of asking for an account. At 500, the organization spends more effort on infrastructure variation than on product.

| Symptom | Cost |
|---|---|
| Every team builds its own CI/CD, VPC, logging | Duplicate effort; inconsistent security |
| New account takes 3 weeks of tickets | Teams share accounts, blast radius grows |
| Security reviews every design from scratch | Security becomes the bottleneck |
| Nobody knows which of 14 Terraform modules is "right" | Drift, outdated patterns, upgrades are impossible |
| Senior engineers spend days on onboarding | Slow hiring ramp-up |

**Platform engineering** is the discipline of building and running an internal platform that gives product teams self-service access to infrastructure and tooling, with security, compliance and operational standards built in. The **landing zone** is its foundation layer on AWS.

### 1.2 What a landing zone is

**A landing zone is a well-architected, multi-account AWS environment that is the starting point for every workload: accounts, identity, network, security, logging and governance set up before the first application lands.**

```
                         Management account (billing, Organizations, nothing else)
                                       │
      ┌───────────────┬────────────────┼──────────────────┬──────────────────┐
  OU: Security     OU: Infrastructure  OU: Workloads      OU: Sandbox     OU: Suspended
  ├ Log Archive    ├ Network (TGW,     ├ Prod OU          ├ dev-alice     (closed/
  │ (CloudTrail,   │  egress, DNS,     │  ├ app1-prod     └ dev-bob        quarantined
  │  Config, VPC   │  inspection)      │  └ app2-prod                       accounts)
  │  flow logs)    ├ Shared services   └ Non-prod OU
  └ Audit/Security │  (CI/CD, AMIs,       ├ app1-dev
    (GuardDuty,    │   artifact repos)    └ app1-staging
    Security Hub,
    delegated admins)
```

**The capabilities a landing zone must provide** (and the chapters where you met them):

| Capability | What "done" looks like | Chapter |
|---|---|---|
| Account structure | OUs by function and environment; account per workload per environment | 02 |
| Identity | IAM Identity Center with IdP federation; permission sets; no IAM users | 03 |
| Logging | Org CloudTrail and Config into an immutable Log Archive account | 11 |
| Security services | GuardDuty, Security Hub, Access Analyzer, Inspector with delegated admin in the Audit account | 10, Prof. 11 |
| Guardrails | Preventive, proactive and detective controls per OU | 11 |
| Network | Hub-and-spoke with Transit Gateway, centralized egress and inspection, IPAM, hybrid connectivity, DNS | 04 |
| Account vending | Self-service, automated, baseline applied on creation | This chapter |
| Cost | Budgets, tag policies, cost allocation, anomaly detection | 08 |
| Backup and DR | Organization backup policies, cross-account vaults | 06 |

### 1.3 Three ways to build it

| | **AWS Control Tower** | **Landing Zone Accelerator on AWS (LZA)** | **Custom** (Terraform/CDK from scratch) |
|---|---|---|---|
| What it is | Managed AWS service that sets up and governs a landing zone | AWS solution (open source, deployed by CloudFormation and a pipeline) driven by YAML config files; can run on top of Control Tower | Your own code using Organizations, SCPs, StackSets, Terraform modules |
| Speed to first landing zone | Hours to days | Days to weeks | Months |
| Opinionation | High (fixed core accounts, controls catalog) | High, compliance-oriented; built-in configs for regulated sectors | Whatever you choose |
| Customization | Via controls, Account Factory customizations, AFT, Customizations for Control Tower (CfCT) | Extensive through config files (network, security, IAM, accounts) | Unlimited |
| Upgrades | AWS-managed landing zone versions; you trigger updates | You update the solution version and pipeline | You own every upgrade forever |
| Best for | Most organizations; teams that want AWS to own the undifferentiated foundation | Regulated industries, public sector, complex networking and compliance needs; teams comfortable with its config model | Organizations with very specific needs and a strong, durable platform team |
| Main risk | Constraints you cannot change; must work within its lifecycle | Complexity; a large solution your team must understand | Unbounded maintenance; key-person risk; reinventing well-solved problems |

**Decision guidance:**

```
Do you have an existing complex Organization you cannot restructure?
   └ yes ─► evaluate enrolling into Control Tower incrementally, or LZA; custom only if neither fits
Do you have heavy regulatory requirements (e.g. government frameworks) with prescribed configs?
   └ yes ─► LZA (usually on top of Control Tower)
Otherwise ─► Control Tower, extended with AFT or CfCT for customizations
Custom ─► only with a written reason why the managed options cannot meet a requirement,
          and a funded team to own it for years
```

**How to defend "not custom".** Engineers often prefer building their own because it is interesting. The senior question is: *what does the business gain from a bespoke landing zone that it cannot get from a managed one?* If the answer is "control", ask which specific control, and whether it can be added on top of Control Tower. Landing zone code is undifferentiated: nobody's customers buy a product because of its account vending machine.

### 1.4 Account vending: Account Factory and AFT

**Account Factory** is Control Tower's built-in account vending, published as a product in AWS Service Catalog. You provide the account name, email, SSO user and target OU; Control Tower creates the account, enrolls it, applies controls and baseline resources.

**Account Factory for Terraform (AFT)** adds a GitOps pipeline around account vending, using Terraform:

```
 aft-account-request repo          AFT pipeline (in an AFT management account)
 (one Terraform module per         ┌──────────────────────────────────────────────┐
  account request)          ──PR──►│ 1. Create/update account via Account Factory │
                                   │ 2. Global customizations (every account)     │
 aft-global-customizations  ──────►│    e.g. baseline IAM roles, budgets, tags    │
 aft-account-customizations ──────►│ 3. Account-specific customizations           │
 aft-account-provisioning-  ──────►│    e.g. VPC from network team module          │
   customizations                  │ 4. Optional: provisioning hooks (Step Fns)   │
                                   └──────────────────────────────────────────────┘
```

An account request is a Terraform module call:

```hcl
module "payments_prod" {
  source = "./modules/aft-account-request"

  control_tower_parameters = {
    AccountEmail              = "aws+payments-prod@example.com"
    AccountName               = "payments-prod"
    ManagedOrganizationalUnit = "Workloads/Prod"
    SSOUserEmail              = "platform-team@example.com"
    SSOUserFirstName          = "Platform"
    SSOUserLastName           = "Team"
  }

  account_tags = {
    CostCenter = "CC-200"
    Owner      = "payments"
    DataClass  = "restricted"
  }

  change_management_parameters = {
    change_requested_by = "payments team"
    change_reason       = "new production account for payments API"
  }

  custom_fields = {
    environment = "prod"
  }

  account_customizations_name = "workload-prod"
}
```

**Where customizations belong:**

| Customization | Put it in | Why |
|---|---|---|
| Must be in every account (security baseline, budget, logging roles) | Control Tower baseline + global customizations / StackSets | Consistency; nobody can skip it |
| Depends on account type (prod VPC vs sandbox no-VPC) | Account customizations by template name | Reuse across similar accounts |
| Application infrastructure (ECS services, databases) | **The application team's own IaC pipeline**, not the vending pipeline | Account vending should stop at the "paved foundation"; mixing in app resources couples teams to the platform's release cycle |

**Failure mode: the vending machine that does everything.** When account vending also deploys application stacks, every app change waits on the platform team. Keep vending to the foundation; give teams paved-road modules for the rest.

### 1.5 Golden paths and paved roads

A **golden path** (also called a paved road) is an opinionated, supported, well-documented way to build and run a common kind of software: for example "a containerized HTTP service on ECS Fargate with an ALB, CI/CD, logging, metrics, alarms, secrets and a database".

What a golden path includes:

```
 Template / scaffolding    ──► repo with app skeleton, Dockerfile, IaC module, pipeline
 IaC modules (versioned)   ──► VPC attachment, service, database, alarms, dashboards
 Pipeline                  ──► build, test, scan, deploy (blue/green or canary), rollback
 Observability defaults    ──► structured logs, traces, SLO dashboards, alert routing
 Security defaults         ──► least-privilege roles, secrets, encryption, WAF if public
 Documentation + support   ──► "how to", runbook template, a channel with real humans
```

**Paved roads vs guardrails:**

| | Paved road | Guardrail |
|---|---|---|
| Message | "This is the easiest way, and it's already compliant" | "You may not do this" |
| Mechanism | Templates, modules, products, docs | SCPs, controls, policies |
| Adoption | Earned by being better | Enforced |
| When it fails | Teams ignore it if it is slower or worse than DIY | Teams route around it or demand exceptions |

You need both. **Guardrails define the edges; paved roads make the middle comfortable.** A platform that is all guardrails feels like a police force. A platform with only paved roads has no floor for teams that leave the road.

**Leaving the road.** Some teams will have legitimate needs the golden path does not cover (GPU workloads, unusual data stores). A good platform has an explicit policy: you may leave the paved road, you stay inside the guardrails, and you own what you build (operations, patching, on-call). Their solution may later become a new paved road.

### 1.6 AWS Service Catalog

**AWS Service Catalog** lets a central team publish approved infrastructure as **products** (CloudFormation templates, or Terraform configurations) that users can launch self-service, without needing permissions to create the underlying resources.

| Concept | Meaning |
|---|---|
| **Product** | A versioned IaC template (e.g. "encrypted S3 bucket with logging") |
| **Provisioning artifact** | A version of a product (v1, v2) |
| **Portfolio** | A collection of products, shared with principals and accounts |
| **Launch constraint** | An IAM role Service Catalog assumes to create resources, so end users need no direct permissions |
| **Template constraint** | Limits on parameter values (e.g. allowed instance types) |
| **Tag options** | Tags automatically applied or offered to users |
| **Provisioned product** | A launched instance of a product, which can be updated or terminated |

Portfolios can be shared across an organization (to OUs), so a central account manages products for every account. Control Tower's Account Factory itself is a Service Catalog product.

**When Service Catalog fits:** self-service for teams that do not write IaC (data scientists needing a notebook environment, analysts needing a bucket), standard building blocks for regulated environments, account vending. **When it does not:** teams that already have mature IaC pipelines usually prefer versioned Terraform or CDK modules consumed in their own repos; forcing them through a catalog UI adds friction.

### 1.7 Internal developer platforms

An **internal developer platform (IDP)** is the sum of tools, services and workflows the platform team provides, usually fronted by a developer portal (for example the open-source Backstage, or a commercial portal) that offers:

- A **software catalog**: every service, its owner, its docs, its dependencies, its dashboards.
- **Scaffolding**: "create a new service" from golden path templates.
- **Self-service actions**: request an account, a database, a preview environment.
- **Scorecards**: is this service on a supported runtime, does it have alarms, an on-call rotation, an SLO?

**A portal is not a platform.** Teams often start with the portal because it is visible. Without solid paved roads behind it, it is a nice website that links to tickets. Build capabilities first (account vending, pipelines, modules), then a portal over them.

### 1.8 Platform as a product

The most important idea in platform engineering is not technical: **treat the platform as a product whose customers are internal developers.**

| Product practice | Platform application |
|---|---|
| Know your users | Interview product teams; watch them onboard; map their journey from idea to production |
| Roadmap | Public, prioritized by user pain and business risk, not by what the platform team finds interesting |
| Voluntary adoption as the goal | Mandate guardrails, but aim to win adoption of paved roads on merit |
| Measure outcomes | Lead time to first deploy for a new service, time to new account, % of services on golden paths, developer satisfaction, change failure rate |
| Support and docs | A real support channel, office hours, docs that are tested |
| Deprecation policy | Versioned modules, upgrade guides, end-of-support dates |

**Team Topologies vocabulary** helps here: the platform team is a *platform team* that reduces the cognitive load of *stream-aligned* (product) teams, with *enabling teams* helping adoption. The interaction mode should mostly be "X-as-a-Service", not "collaboration on every request".

**Failure modes of platform teams:**

| Failure | Symptom | Fix |
|---|---|---|
| Ticket-ops | Everything requires a ticket to the platform team | Self-service APIs and products; the platform team builds capabilities, not provisions resources |
| Ivory tower | Platform built in isolation, nobody uses it | User research, early adopters, measure adoption |
| Golden cage | Paved road is mandatory and inflexible | Allow leaving the road within guardrails |
| Feature factory | Many features, none finished | Fewer, complete capabilities with docs and support |
| Underfunded | One person "owns the platform" part-time | A platform is a long-lived product; fund it like one or buy more of it |

### 1.9 Build vs buy for the platform

Every layer has a buy option: Control Tower over custom landing zones, managed CI/CD over self-hosted, a commercial portal over a self-hosted Backstage. The rule (expanded in Chapter 15): **build what differentiates you or what no product does acceptably; buy or adopt everything else**, and count the total cost of ownership, including the engineers who must maintain it after the original author leaves.

---

## 2. Real-world scenario

### "Larkspur Insurance" replaces its ticket-driven cloud

**The company:** a mid-size insurer, 35 product teams, 120 AWS accounts created by hand over four years. New accounts take 15 business days. Each team owns its pipelines and Terraform; there are 9 different VPC designs and 4 logging approaches. The regulator has asked for evidence of consistent controls across all environments.

**The design review: three options for the foundation.**

| Option | Description | Time to value | Ongoing cost | Risk |
|---|---|---|---|---|
| A · Custom Terraform landing zone | Platform team writes org, SCPs, logging, network, vending in Terraform | 9-12 months | High: 4+ engineers permanently | Key-person risk; reinvents managed features |
| B · Control Tower + AFT | Enroll existing accounts into Control Tower OU by OU; AFT for vending and baseline customizations; network module via account customizations | 3-4 months | Medium: 2-3 engineers | Constraints of Control Tower; enrollment of legacy accounts needs cleanup |
| C · LZA on top of Control Tower | Config-driven, including network and security config, with compliance-oriented defaults | 4-5 months | Medium | Steeper learning curve; large solution to understand |

**Decision:** Option B. The team had strong Terraform skills; LZA's main advantages (prescriptive configurations for specific government frameworks) were not required by this regulator. Custom was rejected because nothing in the requirements needed it. The ADR (Chapter 15) recorded that LZA would be re-evaluated if requirements changed.

**What was built:**

| Need | Implementation |
|---|---|
| Foundation | Control Tower landing zone; legacy accounts enrolled in batches after fixing conflicts (existing Config recorders, conflicting roles) |
| Account vending | AFT; requests as pull requests in `aft-account-request`, approved by the platform team; time to new account dropped to about one hour after approval |
| Baseline | Global customizations: budget, standard IAM roles, tag defaults, Security Hub standards |
| Network | Account customization `workload-prod` attaches a VPC from IPAM to the Transit Gateway |
| Golden path | "Container service" template: repo scaffolding, Terraform module for ECS Fargate + ALB + Aurora, pipeline with canary deploys, dashboards and alarms |
| Self-service for non-IaC users | Service Catalog portfolio shared to the analytics OU: "analytics bucket", "SageMaker notebook" |
| Portal | Backstage introduced in month 6, after golden paths existed, with a catalog and scorecards |

**Outcome after 12 months:** 28 of 35 teams on the container golden path (voluntary); median time from "new service idea" to first production deploy went from 6 weeks to 4 days; the regulator received control evidence from org-wide Config aggregation (Chapter 11). Seven teams stayed off the path (two with GPU workloads, five with legacy apps), inside guardrails.

**Lesson:** the platform succeeded because the compliant way became the fastest way. Enforcement handled the edges; adoption was earned.

---

## 3. Commands

### 3.1 Control Tower landing zone status

```bash
aws controltower list-landing-zones

aws controltower get-landing-zone \
  --landing-zone-identifier arn:aws:controltower:us-east-1:111111111111:landingzone/1A2B3C4D5E6F7G8H \
  --query "landingZone.{version:version,status:status,latest:latestAvailableVersion,drift:driftStatus.status}"
```

- `list-landing-zones`: returns the landing zone ARN (there is at most one per management account).
- `get-landing-zone`: current version, status, latest available version and drift status. Drift means someone changed a Control Tower-managed resource outside Control Tower.

```bash
# Baselines applied to OUs (newer Control Tower API model)
aws controltower list-enabled-baselines \
  --query "enabledBaselines[].[targetIdentifier,baselineIdentifier,statusSummary.status]" --output table
```

### 3.2 Account Factory through Service Catalog

```bash
# Find the Account Factory product
aws servicecatalog search-products \
  --filters FullTextSearch="AWS Control Tower Account Factory" \
  --query "ProductViewSummaries[].[Name,ProductId]"

# Provision a new account
aws servicecatalog provision-product \
  --product-name "AWS Control Tower Account Factory" \
  --provisioning-artifact-name "AWS Control Tower Account Factory" \
  --provisioned-product-name sandbox-dana \
  --provisioning-parameters \
    Key=AccountName,Value=sandbox-dana \
    Key=AccountEmail,Value=aws+sandbox-dana@example.com \
    Key=SSOUserEmail,Value=dana@example.com \
    Key=SSOUserFirstName,Value=Dana \
    Key=SSOUserLastName,Value=Lee \
    Key=ManagedOrganizationalUnit,Value="Sandbox (ou-abcd-22222222)"

aws servicecatalog describe-record --id rec-abcdefgh12345 \
  --query "RecordDetail.{status:Status,errors:RecordErrors}"
```

- Run from the management account (or with a principal granted access to the Account Factory portfolio).
- `ManagedOrganizationalUnit`: the OU name and ID in the format Control Tower expects (as shown in the Account Factory console). Check the exact format in your environment.
- `provisioning-artifact-name`: in many environments matches the product name; confirm with `aws servicecatalog describe-product --name "AWS Control Tower Account Factory"`.
- Account creation takes tens of minutes; `describe-record` moves from `IN_PROGRESS` to `SUCCEEDED`.

### 3.3 AFT: deploy and request an account

AFT is deployed once with Terraform from the management account context into a dedicated AFT management account:

```hcl
module "aft" {
  source = "aws-ia/control_tower_account_factory/aws"

  ct_management_account_id    = "111111111111"
  log_archive_account_id      = "222222222222"
  audit_account_id            = "333333333333"
  aft_management_account_id   = "444444444444"
  ct_home_region              = "us-east-1"
  tf_backend_secondary_region = "us-west-2"

  vcs_provider                                  = "github"
  account_request_repo_name                     = "example-org/aft-account-request"
  global_customizations_repo_name               = "example-org/aft-global-customizations"
  account_customizations_repo_name              = "example-org/aft-account-customizations"
  account_provisioning_customizations_repo_name = "example-org/aft-account-provisioning-customizations"
}
```

Pin the module to a released version (`version = "..."`) and check the AFT documentation for current inputs. Then requesting an account is a Git workflow:

```bash
git checkout -b request/payments-prod
# add the module block from section 1.4 to terraform/payments-prod.tf
git add terraform/payments-prod.tf
git commit -m "Request account payments-prod (CC-200, owner payments)"
git push -u origin request/payments-prod
# open a pull request; on merge, the AFT pipeline creates and customizes the account
```

### 3.4 Service Catalog: publish a golden-path product

Save as `secure-bucket.yaml` and upload it to an S3 bucket you control:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Encrypted, versioned, private S3 bucket (golden path v1)
Parameters:
  CostCenter:
    Type: String
    AllowedValues: [CC-100, CC-200, CC-300]
Resources:
  Bucket:
    Type: AWS::S3::Bucket
    Properties:
      VersioningConfiguration: { Status: Enabled }
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault: { SSEAlgorithm: aws:kms }
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      Tags:
        - { Key: CostCenter, Value: !Ref CostCenter }
        - { Key: ManagedBy, Value: service-catalog }
Outputs:
  BucketName:
    Value: !Ref Bucket
```

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws s3 mb s3://sc-templates-$ACCOUNT_ID
aws s3 cp secure-bucket.yaml s3://sc-templates-$ACCOUNT_ID/secure-bucket/v1.yaml

aws servicecatalog create-portfolio \
  --display-name "Golden Path - Storage" --provider-name "Platform Team" \
  --query "PortfolioDetail.Id" --output text

aws servicecatalog create-product \
  --name "Secure S3 Bucket" --owner "Platform Team" \
  --product-type CLOUD_FORMATION_TEMPLATE \
  --provisioning-artifact-parameters \
    Name=v1,Description="Initial version",Type=CLOUD_FORMATION_TEMPLATE,Info={LoadTemplateFromURL=https://sc-templates-$ACCOUNT_ID.s3.amazonaws.com/secure-bucket/v1.yaml} \
  --query "[ProductViewDetail.ProductViewSummary.ProductId,ProvisioningArtifactDetail.Id]" --output text

aws servicecatalog associate-product-with-portfolio \
  --product-id prod-abcdefgh12345 --portfolio-id port-abcdefgh12345
```

- `--product-type CLOUD_FORMATION_TEMPLATE`: Terraform products use a different product type and need a Terraform provisioning engine.
- `LoadTemplateFromURL`: the S3 HTTPS URL of the template.

### 3.5 Service Catalog: access, launch constraint and provisioning

```bash
# Who may see and launch the portfolio
aws servicecatalog associate-principal-with-portfolio \
  --portfolio-id port-abcdefgh12345 \
  --principal-arn arn:aws:iam::$ACCOUNT_ID:role/AppDeveloper \
  --principal-type IAM

# Role Service Catalog uses to create resources (users need no S3 permissions)
aws servicecatalog create-constraint \
  --portfolio-id port-abcdefgh12345 --product-id prod-abcdefgh12345 \
  --type LAUNCH \
  --parameters "{\"RoleArn\":\"arn:aws:iam::$ACCOUNT_ID:role/sc-launch-storage\"}"

# As an end user: launch the product
aws servicecatalog provision-product \
  --product-id prod-abcdefgh12345 \
  --provisioning-artifact-id pa-abcdefgh12345 \
  --provisioned-product-name team-a-reports \
  --provisioning-parameters Key=CostCenter,Value=CC-200

aws servicecatalog scan-provisioned-products \
  --query "ProvisionedProducts[].[Name,Status,Id]" --output table
```

- The launch role must be trusted by `servicecatalog.amazonaws.com` and allow CloudFormation and S3 actions for the template.
- `scan-provisioned-products`: products you have provisioned; status `AVAILABLE` means done, `ERROR` shows a status message.

### 3.6 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws controltower list-landing-zones` / `get-landing-zone` | Landing zone version and drift |
| `aws controltower list-enabled-baselines` | Baselines applied to OUs |
| `aws servicecatalog provision-product` (Account Factory) | Vend an account through Control Tower |
| `terraform` + `git` (AFT) | GitOps account vending and customizations |
| `aws servicecatalog create-portfolio` / `create-product` | Publish golden-path products |
| `aws servicecatalog associate-principal-with-portfolio` | Grant access to a portfolio |
| `aws servicecatalog create-constraint --type LAUNCH` | Launch with a central role, not user permissions |
| `aws servicecatalog provision-product` / `terminate-provisioned-product` | Self-service lifecycle |

---

## 4. Hands-on lab

**Goal:** publish a golden-path product in Service Catalog, launch it as a "developer" with no direct S3 permissions, and evolve it to v2.

**Cost:** Service Catalog and the S3 buckets are effectively free at this scale. Nothing expensive is created.

1. **Template.** Write `secure-bucket.yaml` (section 3.4) and upload it.
2. **Launch role.** Create `sc-launch-storage` trusted by `servicecatalog.amazonaws.com` with permissions for `cloudformation:*` on stacks named `SC-*`, `s3:*` on buckets (scope it down if you can), and `s3:GetObject` on the template bucket.
3. **Developer role.** Create role `AppDeveloper` trusted by your own account with only the `AWSServiceCatalogEndUserFullAccess` managed policy.
4. **Portfolio and product.** Create them, associate, add the `AppDeveloper` principal and the launch constraint (sections 3.4 and 3.5).
5. **Launch as the developer.** Assume `AppDeveloper` (`aws sts assume-role`, Associate Chapter 14), export the credentials and run `provision-product` with `CostCenter=CC-200`. Then try `aws s3 mb s3://direct-attempt-$ACCOUNT_ID` with the same credentials and confirm it is denied: the developer can only create buckets through the paved road.
6. **Verify the result** as your admin identity: the bucket exists, is versioned, encrypted, private, and tagged.
7. **Evolve the product.** Add a lifecycle rule to the template, upload as `v2.yaml`, and add a version: `aws servicecatalog create-provisioning-artifact --product-id <id> --parameters Name=v2,Type=CLOUD_FORMATION_TEMPLATE,Info={LoadTemplateFromURL=<v2-url>}`. As the developer, update the provisioned product to v2 with `aws servicecatalog update-provisioned-product --provisioned-product-name team-a-reports --product-id <id> --provisioning-artifact-id <v2-id>`.
8. **Reflect:** write three sentences on what the platform team would have to provide (docs, support, deprecation of v1) for this to be a product rather than a template.

## 5. Cleanup

As your admin identity, in this order:

```bash
aws servicecatalog terminate-provisioned-product --provisioned-product-name team-a-reports
# if the bucket has objects, empty it first; termination fails on a non-empty bucket

aws servicecatalog list-constraints-for-portfolio --portfolio-id <port-id> \
  --query "ConstraintDetails[].ConstraintId"
aws servicecatalog delete-constraint --id <constraint-id>
aws servicecatalog disassociate-principal-from-portfolio --portfolio-id <port-id> \
  --principal-arn arn:aws:iam::$ACCOUNT_ID:role/AppDeveloper
aws servicecatalog disassociate-product-from-portfolio --product-id <prod-id> --portfolio-id <port-id>
aws servicecatalog delete-product --id <prod-id>
aws servicecatalog delete-portfolio --id <port-id>

aws s3 rb s3://sc-templates-$ACCOUNT_ID --force
```

Then delete the IAM roles `AppDeveloper` and `sc-launch-storage` (detach managed policies and delete inline policies first). Do not provision real accounts through Account Factory just for practice: closing AWS accounts has a waiting period and quotas.

## 6. Common mistakes

- **Building a custom landing zone because it is interesting.** Write down which requirement the managed options cannot meet; usually there is none.
- **Starting with a developer portal.** A portal without paved roads is a link page to tickets.
- **Account vending that deploys application stacks.** Couples every team to the platform team's release cycle.
- **Mandatory golden paths with no exit.** Teams with legitimate needs work around the platform or escalate.
- **Golden paths that are never versioned or upgraded.** Last year's template becomes next year's vulnerability.
- **Editing Control Tower-managed SCPs or stacks directly.** Creates drift and breaks landing zone updates; add your own resources alongside.
- **Measuring the platform by features shipped.** Measure adoption, lead time, onboarding time and developer satisfaction.
- **No ownership model for teams off the road.** Leaving the paved road must come with owning operations.

## 7. Review questions

1. What is a landing zone, and what capabilities must a production one provide?
2. Compare Control Tower, LZA and a custom landing zone on time to value, flexibility and ongoing cost.
3. What does AFT add to Account Factory, and which kinds of resources should not go through account vending?
4. What is a Service Catalog launch constraint and why does it matter?
5. *Scenario:* A 40-engineer startup with 6 accounts wants a "proper" landing zone. The lead engineer proposes writing it in Terraform from scratch "so we control everything". How do you respond?
6. *Scenario:* Your platform team built a golden path, but after 6 months only 3 of 20 teams use it. What do you investigate and change?
7. *Scenario:* A government agency must meet a prescriptive national security framework with detailed network inspection requirements. Which landing zone approach would you evaluate first, and why?
8. Explain "paved roads and guardrails" and what happens to a platform that has only one of them.

<details>
<summary>Answers</summary>

1. A preconfigured, well-architected multi-account environment that every workload starts in. It provides account structure (OUs), identity federation, centralized immutable logging, security services with delegated admins, guardrails, network, automated account vending, cost controls and backup policies.
2. Control Tower: fastest, AWS-managed, opinionated, customizable within its model. LZA: config-driven and compliance-oriented, more setup and learning, very configurable within its framework. Custom: slowest, unlimited flexibility, highest permanent maintenance cost and key-person risk.
3. A GitOps pipeline with Terraform: account requests as code reviewed through pull requests, global and per-account customizations, provisioning hooks. Application infrastructure should be deployed by the application team's own pipelines, not by account vending.
4. An IAM role Service Catalog assumes to create the product's resources, so end users need permission only to launch the product, not to create the underlying resources. It enforces the paved road and least privilege.
5. Ask which requirement Control Tower (plus AFT if they want Terraform) cannot meet. At 6 accounts and 40 engineers, a custom landing zone would consume a large share of engineering capacity for undifferentiated work, and they would own every upgrade. Recommend Control Tower with AFT and record the decision in an ADR, including what would trigger re-evaluation.
6. Talk to the 17 non-adopting teams: is the path slower, missing features, poorly documented, hard to migrate to, or unsupported? Check onboarding time and failure points. Change: fix top friction points, provide migration help (an enabling team), publish a roadmap based on their needs, measure adoption and satisfaction. Do not mandate it to hide product problems.
7. Landing Zone Accelerator on AWS (typically on top of Control Tower), because it is designed to align with compliance frameworks and supports detailed network and security configuration through config files.
8. Paved roads make the compliant way the easy way; guardrails stop catastrophic actions. Only guardrails: teams feel policed, work around rules, demand exceptions. Only paved roads: nothing stops dangerous actions when teams leave the road.

</details>

## Key takeaways

- A landing zone is the foundation every workload lands in: accounts, identity, logging, security, network, guardrails, vending.
- Default to Control Tower (extended with AFT or CfCT); choose LZA for heavy compliance needs; go custom only with a written reason and a long-term team.
- Account vending builds foundations; application teams own their application infrastructure.
- Golden paths win adoption by being the easiest compliant way; guardrails define the edges.
- Run the platform as a product: users, roadmap, support, deprecation policy and outcome metrics.

**Previous:** [Chapter 13 · Chaos Engineering and Resilience Testing](13-chaos-engineering-and-resilience.md) · **Next:** [Chapter 15 · Architecture Decisions, Design Reviews and Leading Cloud Teams](15-architecture-decisions-and-leading-teams.md)
