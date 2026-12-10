# Chapter 01 · Infrastructure as Code with CloudFormation

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** Foundation level, [Associate Chapter 01 · Custom VPC Design](../02-Associate/01-custom-vpc-design.md), [Associate Chapter 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md), [Lab 2](../02-Associate/lab-2-highly-available-three-tier-app.md)
> **Exam relevance:** DOP-C02 Domain 2 (Configuration Management and IaC) and Domain 1 (SDLC Automation); SCS-C02 (stack policies, drift as a control); SAP-C02 (StackSets for multi-account governance)

## Learning objectives

By the end of this chapter you can:

- Explain why Infrastructure as Code (IaC) beats console clicking, and what it does not solve on its own.
- Read and write a CloudFormation template: parameters, mappings, conditions, resources and outputs.
- Use the intrinsic functions you will meet every day: `Ref`, `Fn::GetAtt`, `Fn::Sub`, `Fn::If`, `Fn::FindInMap`, `Fn::ImportValue` and friends.
- Update stacks safely with change sets, and protect critical resources with stack policies, `DeletionPolicy` and termination protection.
- Detect and reason about drift.
- Choose between nested stacks, cross-stack exports and StackSets.
- Predict what CloudFormation does when a create or update fails, and recover from `UPDATE_ROLLBACK_FAILED`.
- Lint templates with `cfn-lint` before they ever reach AWS.

---

## 1. Theory

### 1.1 Why Infrastructure as Code

In Lab 2 you built a three-tier app with many CLI commands. Now imagine you have to build it again in another region, for another team, or after someone deleted a route table by accident at 2 a.m. You would have to replay every command in the right order, with the right IDs, and hope nothing was missed.

**Infrastructure as Code** means describing infrastructure in text files that a tool turns into real resources. The file is the source of truth; the tool works out the API calls.

| Without IaC (click-ops / scripts) | With IaC |
|---|---|
| Knowledge lives in people's heads and wiki pages | Knowledge lives in a versioned file |
| Every environment is slightly different ("snowflakes") | Dev, staging and prod come from the same template |
| Changes are invisible until something breaks | Changes go through pull requests and review |
| Rebuilding after a disaster is slow and error-prone | Rebuild is one command |
| Hard to audit who changed what | Git history plus CloudTrail tell the whole story |
| Imperative: "do step 1, then step 2" | Declarative: "this is the end state; you figure out the steps" |

**Declarative vs imperative.** A shell script says *how*: create VPC, wait, capture ID, create subnet. A CloudFormation template says *what*: "there is a VPC with this CIDR and a subnet inside it". CloudFormation builds a dependency graph, creates things in parallel where it can, and on update works out the difference between what exists and what you declared.

**What IaC does not solve by itself:**

- A bad design written as code is still a bad design, just reproducible.
- People can still change resources in the console. That is called **drift** (section 1.8).
- Secrets do not belong in templates. Reference Secrets Manager or SSM Parameter Store (Chapter 09).
- Data is not infrastructure. Recreating an RDS instance from a template does not bring your rows back.

### 1.2 How CloudFormation works

```
  template.yaml ──upload──▶ CloudFormation ──API calls──▶ VPC, subnets, EC2, ...
        │                        │
        │                        ├─ Stack: the unit of deployment (a named set of resources)
        │                        ├─ Events: every create/update/delete step, with reasons
        │                        └─ State: stored by AWS (you never manage a state file)
        ▼
   Git repository (reviewed, versioned)
```

Key words:

| Term | Meaning |
|---|---|
| **Template** | A JSON or YAML file describing resources. Up to a size limit when passed inline, larger when uploaded to S3 (check current quotas) |
| **Stack** | One deployed instance of a template. Created, updated and deleted as a unit |
| **Logical ID** | The name of a resource inside the template, e.g. `WebServer` |
| **Physical ID** | The real AWS identifier, e.g. `i-0abc123...` |
| **Change set** | A preview of what an update will do before it does it |
| **Stack events** | The log of operations, the first place to look when something fails |
| **Service role** | An IAM role CloudFormation assumes to make the calls, so users don't need broad permissions |

CloudFormation itself is free for AWS resource types. You pay for the resources it creates (and for third-party resource handler operations, which are rare in day-to-day work).

**Analogy.** The template is an architect's blueprint. CloudFormation is the general contractor: it reads the blueprint, decides the order (foundations before walls), hires the trades (calls each service API), and if the roof cannot be built it tears down what it built that day and hands the site back the way it was.

### 1.3 Template anatomy

```yaml
AWSTemplateFormatVersion: "2010-09-09"   # the only valid value; optional but conventional
Description: What this stack is for     # shown in the console
Metadata: {}                             # console parameter grouping, cfn-lint config, etc.
Parameters: {}                           # inputs at deploy time
Rules: {}                                # validate parameter combinations
Mappings: {}                             # static lookup tables
Conditions: {}                           # booleans that switch resources/properties on and off
Transform: []                            # macros, e.g. AWS::Serverless-2016-10-31 (SAM)
Resources: {}                            # REQUIRED: the things to create
Outputs: {}                              # values to show or export to other stacks
```

Only `Resources` is mandatory. Each resource has a `Type` and usually `Properties`, plus optional attributes:

| Attribute | Purpose |
|---|---|
| `DependsOn` | Force ordering when CloudFormation cannot infer it (e.g. a route that needs the IGW attachment) |
| `DeletionPolicy` | `Delete` (default for most), `Retain`, `Snapshot` (RDS, EBS, ElastiCache and others), `RetainExceptOnCreate` |
| `UpdateReplacePolicy` | What to do with the *old* physical resource when an update requires replacement |
| `CreationPolicy` | Wait for a signal (e.g. `cfn-signal` from EC2 user data) before marking the resource complete |
| `UpdatePolicy` | How to roll Auto Scaling groups, Lambda aliases and similar resources |
| `Condition` | Only create this resource if the named condition is true |
| `Metadata` | Free-form data, used by `cfn-init` to describe packages, files and services |

### 1.4 Parameters, mappings, conditions and outputs

**Parameters** make one template serve many situations.

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues: [dev, prod]
    Default: dev
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
  DbPassword:
    Type: String
    NoEcho: true          # hidden in console and describe output, but NOT a secret store
```

Useful parameter types: `String`, `Number`, `CommaDelimitedList`, AWS-specific types such as `AWS::EC2::VPC::Id` and `AWS::EC2::KeyPair::KeyName` (the console shows a dropdown and validates the value), and SSM parameter types that resolve the value at deploy time. The SSM AMI parameter above is the standard way to always get the current Amazon Linux AMI without hard-coding IDs per region.

**Mappings** are static lookup tables, typically keyed by region or environment:

```yaml
Mappings:
  EnvConfig:
    dev:  { InstanceType: t3.micro, VpcCidr: 10.20.0.0/16 }
    prod: { InstanceType: t3.small, VpcCidr: 10.30.0.0/16 }
```

`!FindInMap [EnvConfig, !Ref Environment, InstanceType]` returns `t3.micro` in dev.

**Conditions** are booleans evaluated once, at deploy time:

```yaml
Conditions:
  IsProd: !Equals [!Ref Environment, prod]
```

Use them on whole resources (`Condition: IsProd`) or inside properties with `!If [IsProd, valueIfTrue, valueIfFalse]`. `!Ref AWS::NoValue` as one branch removes the property completely.

**Outputs** show values after deployment and can be **exported** for other stacks:

```yaml
Outputs:
  VpcId:
    Value: !Ref Vpc
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"
```

### 1.5 Intrinsic functions and pseudo parameters

| Function (long / short form) | What it does | Example |
|---|---|---|
| `Ref` / `!Ref` | Parameter value, or the resource's primary ID | `!Ref Vpc` → `vpc-0abc...` |
| `Fn::GetAtt` / `!GetAtt` | A specific attribute of a resource | `!GetAtt WebServer.PublicIp` |
| `Fn::Sub` / `!Sub` | String interpolation | `!Sub "arn:aws:s3:::${BucketName}/*"` |
| `Fn::Join` / `!Join` | Join a list with a delimiter | `!Join [",", [a, b]]` |
| `Fn::Select` / `!Select` | Pick an item from a list | `!Select [0, !GetAZs ""]` |
| `Fn::Split` / `!Split` | Split a string into a list | `!Split [",", "a,b"]` |
| `Fn::GetAZs` / `!GetAZs` | AZs in a region (`""` means current region) | `!GetAZs ""` |
| `Fn::Cidr` / `!Cidr` | Carve a CIDR into smaller blocks | `!Cidr [10.0.0.0/16, 4, 8]` → four /24s |
| `Fn::FindInMap` / `!FindInMap` | Look up a mapping | see above |
| `Fn::If`, `Fn::Equals`, `Fn::Not`, `Fn::And`, `Fn::Or` | Condition logic | `!If [IsProd, 3, 1]` |
| `Fn::ImportValue` / `!ImportValue` | Read another stack's export | `!ImportValue network-VpcId` |
| `Fn::Base64` / `!Base64` | Encode user data | `Fn::Base64: !Sub \|` ... |

**Pseudo parameters** are always available: `AWS::Region`, `AWS::AccountId`, `AWS::StackName`, `AWS::StackId`, `AWS::Partition` (use it to build ARNs that also work in GovCloud and China), `AWS::URLSuffix` and `AWS::NoValue`.

**Dynamic references** pull values at deploy time without putting them in the template:

```yaml
MasterUserPassword: "{{resolve:secretsmanager:prod/db/master:SecretString:password}}"
```

The `AWS::LanguageExtensions` transform adds `Fn::ForEach`, `Fn::Length` and `Fn::ToJsonString`. Useful, but if you need real loops and abstraction, that is a sign to look at CDK or Terraform (Chapters 02 and 03).

**YAML gotcha:** a YAML node can carry only one tag, so two short forms in a row such as `!Base64 !Sub "..."` are invalid. Use the long form for the outer function: `Fn::Base64: !Sub "..."`. The same applies to `Fn::GetAZs: !Ref AWS::Region` and similar chains.

### 1.6 Updates: what really happens to a resource

Every property in the resource reference documentation lists its **update behavior**:

| Update behavior | What happens | Example |
|---|---|---|
| **No interruption** | Changed in place | Adding a tag to an EC2 instance |
| **Some interruption** | Changed in place, but the resource restarts | Changing EC2 `InstanceType` (stop/start) |
| **Replacement** | A new resource is created, references are switched, the old one is deleted | Changing an EC2 `ImageId`, renaming an S3 bucket, changing an RDS `DBInstanceIdentifier` |

Replacement is where outages and data loss happen. A renamed RDS instance is a *new, empty* database unless you planned for snapshots. That is the reason change sets exist.

### 1.7 Change sets

A **change set** is a dry run: CloudFormation compares the new template and parameters with the running stack and lists every action, including whether each change requires replacement.

```
  edit template ─▶ create-change-set ─▶ describe-change-set ─▶ review ─┬─▶ execute-change-set
                                                                       └─▶ delete-change-set
```

The `Replacement` column (`True`, `False`, `Conditional`) is the one to read first. `Conditional` means "it depends on a value only known at deploy time": treat it as `True`.

`aws cloudformation deploy` creates and executes a change set for you in one step. In CI pipelines a common pattern is: create a change set in the build stage, post it for review, and execute it only after a manual approval (Chapter 04).

### 1.8 Drift detection

**Drift** is the difference between what the template says and what actually exists, caused by changes made outside CloudFormation.

```
  Template says:  SG allows 443 from 0.0.0.0/0
  Reality:        someone added 22 from 0.0.0.0/0 in the console
  Drift status:   MODIFIED  (property-level diff shown)
```

- Drift detection runs on demand (`detect-stack-drift`) and compares **only properties you set explicitly** on resource types that support drift detection.
- Statuses: `IN_SYNC`, `MODIFIED`, `DELETED`, `NOT_CHECKED`.
- CloudFormation does **not** fix drift. You either update the template to match reality or update the stack / undo the manual change. For continuous detection, AWS Config has a managed rule (`cloudformation-stack-drift-detection-check`) that you can wire to alerts (Chapter 11).
- The best cure is prevention: deny console writes in production via IAM, and make the pipeline the only path to change.

### 1.9 Protecting stacks and resources

| Mechanism | Protects against | Notes |
|---|---|---|
| **Stack policy** | Updates that modify/replace/delete specific resources | JSON policy on the stack. Once set, a stack has one forever; you can replace it, or override it temporarily for one update |
| **Termination protection** | Deleting the whole stack | Must be disabled before `delete-stack` will work |
| **`DeletionPolicy: Retain` / `Snapshot`** | Losing the resource when it is removed from the template or the stack is deleted | Retained resources become orphans you clean up yourself |
| **`UpdateReplacePolicy`** | Losing the old resource on replacement | Set it together with `DeletionPolicy` for databases |
| **IAM / service role** | People doing things outside CloudFormation | Give humans `cloudformation:*` on the stack, not broad service rights |

Example stack policy that blocks replacement or deletion of the production database but allows everything else:

```json
{
  "Statement": [
    { "Effect": "Allow", "Principal": "*", "Action": "Update:*", "Resource": "*" },
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["Update:Replace", "Update:Delete"],
      "Resource": "LogicalResourceId/ProdDatabase"
    }
  ]
}
```

Note the `Principal` is always `*`: a stack policy is not an IAM policy, it applies to every update regardless of who runs it.

### 1.10 Rollback behavior

| Situation | Default behavior | Status you'll see |
|---|---|---|
| Create fails | Everything created so far is deleted | `ROLLBACK_COMPLETE` (the stack can only be deleted, not updated) |
| Create fails with `--disable-rollback` / `--on-failure DO_NOTHING` | Resources are kept for debugging | `CREATE_FAILED` |
| Update fails | Stack is returned to the last known good state | `UPDATE_ROLLBACK_COMPLETE` |
| Rollback itself fails (e.g. someone deleted a resource the rollback needs) | Stuck | `UPDATE_ROLLBACK_FAILED` → fix the cause or use `continue-update-rollback --resources-to-skip` |
| Rollback triggers | A CloudWatch alarm in ALARM during or shortly after the update causes a rollback | Configured with `--rollback-configuration` |

Two failure modes catch everyone:

1. **A create that fails leaves a stack in `ROLLBACK_COMPLETE`.** You must delete it before you can create a stack with the same name.
2. **Rollback of resources with `DeletionPolicy: Retain`** leaves those resources behind. Names that must be unique (S3 buckets, IAM roles with fixed names) then block the next attempt. Prefer letting CloudFormation generate names.

### 1.11 Organizing many stacks: nested stacks, cross-stack exports and StackSets

```
 Nested stacks                       Cross-stack exports                 StackSets
 ─────────────                       ───────────────────                 ─────────
   root stack                         network stack ──export VpcId──┐     one template
    ├─ vpc.yaml       (child)         app stack A ◀──ImportValue────┤       │
    ├─ security.yaml  (child)         app stack B ◀──ImportValue────┘       ├─▶ account 1 / us-east-1
    └─ app.yaml       (child)                                               ├─▶ account 1 / us-west-2
   one lifecycle, deployed together   independent lifecycles                └─▶ account 2 / us-east-1
```

| | Nested stacks | Cross-stack exports | StackSets |
|---|---|---|---|
| **Use for** | Reusing components inside one deployment | Sharing values between stacks owned by different teams or lifecycles | Same stack in many accounts and/or regions |
| **Lifecycle** | Child stacks update with the parent | Each stack updates on its own | Managed centrally, rolled out per instance |
| **Coupling** | Tight, but contained | Hard lock: you cannot change or remove an export while any stack imports it | Central template, independent instances |
| **Scope** | One account, one region | One account, one region | Many accounts and regions |
| **Typical example** | A standard "VPC module" used in many app templates | A shared network stack exporting VPC and subnet IDs | GuardDuty/Config/IAM baseline across an AWS Organization |

**When NOT to use exports:** for values that change. Exports are effectively immutable while imported. A softer coupling is to write values to SSM Parameter Store and read them with an SSM parameter type, which lets the producer change the value without a deadlock.

**StackSets** have two permission models:

- **Self-managed:** you create `AWSCloudFormationStackSetAdministrationRole` in the admin account and `AWSCloudFormationStackSetExecutionRole` in each target account.
- **Service-managed:** integrated with AWS Organizations. Target organizational units (OUs) instead of accounts, and optionally enable **automatic deployment** so new accounts in the OU get the stack automatically. This is the standard choice for landing zones (Senior Chapter 14).

Operation preferences control blast radius: `MaxConcurrentCount`/`MaxConcurrentPercentage` and `FailureToleranceCount`/`FailureTolerancePercentage`, plus region order.

### 1.12 Validation and policy-as-code

| Tool | Checks | Where to run it |
|---|---|---|
| `aws cloudformation validate-template` | JSON/YAML syntax and basic template structure only | Anywhere with credentials |
| **cfn-lint** | Resource types, property names and value types, valid enum values, best practices, region availability | Laptop, pre-commit hook, CI. Open source, no AWS credentials needed |
| **cfn-guard** | Your organization's rules ("every bucket must have encryption", "no 0.0.0.0/0 on port 22") | CI, before deploy |
| **CloudFormation Hooks** | Rules enforced by the service itself at deploy time | Account/organization level |

Run cfn-lint on every commit. It catches typos like `InstanceTpye` that `validate-template` happily accepts and that would only fail minutes into a deployment.

### 1.13 Where CloudFormation fits

| Strength | Weakness |
|---|---|
| State managed by AWS: no state file to lose or lock | YAML gets long and repetitive for big systems |
| Automatic rollback | Limited abstraction (no real loops/functions without transforms or macros) |
| Deep AWS integration: StackSets, Service Catalog, Control Tower, Config | AWS only |
| New AWS features often available early (check per feature) | Slow feedback on some resource types (e.g. CloudFront) |
| Free | Errors can be cryptic until you learn to read stack events |

Chapters 02 (Terraform) and 03 (CDK) compare the alternatives. CDK actually *generates* CloudFormation, so everything in this chapter still applies there.

---

## 2. Real-world scenario

**Company:** Larkspur Logistics, a freight tracking SaaS with 40 engineers and 3 environments.

**Problem:** Larkspur's infrastructure was built by hand over two years. In one quarter:

- A staging security group was "temporarily" opened to `0.0.0.0/0` on port 5432 and stayed that way for 71 days.
- Rebuilding a broken dev environment took two engineers 3 days because nobody knew all the settings.
- Prod and staging had different RDS parameter groups, so a query that passed staging tests timed out in production and caused a 40-minute incident.

**Solution:**

| Problem | Change |
|---|---|
| Snowflake environments | One set of templates; environment differences expressed as parameters and mappings only |
| No review of changes | Templates in Git, pull requests required, `cfn-lint` and `cfn-guard` in CI |
| Surprise replacements | Pipeline creates a change set; any `Replacement: True` on a stateful resource requires a senior approver |
| Database at risk | `DeletionPolicy: Snapshot`, `UpdateReplacePolicy: Snapshot` and a stack policy denying `Update:Replace` on RDS |
| Console changes | Engineers' production roles lose write access to EC2/RDS; drift check runs nightly through AWS Config and alerts on `NON_COMPLIANT` |
| Shared networking | A network stack per environment exports VPC and subnet IDs to SSM Parameter Store; app stacks read them |
| Security baseline across 6 accounts | A service-managed StackSet deploys a CloudTrail, Config and IAM baseline to every account in the workloads OU |

**Outcome:** a full environment rebuild dropped from 3 days to about 25 minutes. In the next two quarters there were zero incidents caused by environment differences, and two attempted manual changes in production were caught by drift alerts within a day.

**Lesson:** the template is the easy part. The value comes from making the template the *only* way infrastructure changes, and from previewing every change before it runs.

---

## 3. Commands

All commands use `--region us-east-1` implicitly through your profile. Install the linter first:

```bash
pip install cfn-lint        # or: pipx install cfn-lint / brew install cfn-lint
cfn-lint --version
```

### 3.1 The full example template

Save as `vpc-ec2.yaml`. It builds a VPC, a public subnet, an internet gateway, a route table, a security group allowing HTTP only, and one small EC2 instance running a web server reachable over HTTP with no SSH (use Session Manager if you need a shell).

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Chapter 01 demo - VPC, public subnet and one web server

Parameters:
  Environment:
    Type: String
    AllowedValues: [dev, prod]
    Default: dev
    Description: Deployment environment
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
  AllowedHttpCidr:
    Type: String
    Default: 0.0.0.0/0
    AllowedPattern: '^(\d{1,3}\.){3}\d{1,3}/\d{1,2}$'
    Description: CIDR allowed to reach port 80

Mappings:
  EnvConfig:
    dev:  { InstanceType: t3.micro, VpcCidr: 10.20.0.0/16 }
    prod: { InstanceType: t3.small, VpcCidr: 10.30.0.0/16 }

Conditions:
  IsProd: !Equals [!Ref Environment, prod]

Resources:
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !FindInMap [EnvConfig, !Ref Environment, VpcCidr]
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - { Key: Name, Value: !Sub "${AWS::StackName}-vpc" }

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  GatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref Vpc
      InternetGatewayId: !Ref InternetGateway

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: !Select [0, !Cidr [!GetAtt Vpc.CidrBlock, 4, 8]]
      AvailabilityZone: !Select [0, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags:
        - { Key: Name, Value: !Sub "${AWS::StackName}-public-a" }

  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc

  DefaultRoute:
    Type: AWS::EC2::Route
    DependsOn: GatewayAttachment          # route to an IGW needs the attachment first
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  PublicSubnetAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      RouteTableId: !Ref PublicRouteTable

  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: HTTP only
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: !Ref AllowedHttpCidr

  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: !FindInMap [EnvConfig, !Ref Environment, InstanceType]
      SubnetId: !Ref PublicSubnet
      SecurityGroupIds: [!Ref WebSecurityGroup]
      Monitoring: !If [IsProd, true, false]     # detailed monitoring costs extra
      MetadataOptions:
        HttpTokens: required                    # IMDSv2 only
      UserData: !Base64 |
        #!/bin/bash
        dnf install -y nginx
        echo "<h1>Deployed by CloudFormation</h1>" > /usr/share/nginx/html/index.html
        systemctl enable --now nginx
      Tags:
        - { Key: Name, Value: !Sub "${AWS::StackName}-web" }
        - { Key: Environment, Value: !Ref Environment }

Outputs:
  VpcId:
    Description: VPC ID
    Value: !Ref Vpc
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"
  PublicSubnetId:
    Value: !Ref PublicSubnet
    Export:
      Name: !Sub "${AWS::StackName}-PublicSubnetId"
  WebUrl:
    Description: URL of the web server
    Value: !Sub "http://${WebServer.PublicDnsName}"
```

Things to notice: no hard-coded AMI ID or AZ name, CIDRs computed with `!Cidr`, IMDSv2 enforced, the `DependsOn` on the route, and the conditional monitoring flag.

### 3.2 Lint and validate

```bash
cfn-lint vpc-ec2.yaml
aws cloudformation validate-template --template-body file://vpc-ec2.yaml
```

- `cfn-lint` exits non-zero on errors, so it fails a CI job automatically. No output means clean.
- `validate-template` returns the parameters and the `Description`. It catches syntax errors only.

### 3.3 Create a stack

```bash
aws cloudformation create-stack \
  --stack-name ch01-demo \
  --template-body file://vpc-ec2.yaml \
  --parameters ParameterKey=Environment,ParameterValue=dev \
  --tags Key=Project,Value=ch01 \
  --on-failure ROLLBACK

aws cloudformation wait stack-create-complete --stack-name ch01-demo
```

- `--template-body file://...`: inline upload for small templates. Large templates use `--template-url https://...s3...`.
- `--parameters`: unspecified parameters take their defaults.
- `--tags`: propagated to supported resources in the stack.
- `--on-failure`: `ROLLBACK` (default), `DO_NOTHING` (keep resources to debug), or `DELETE`.
- `--capabilities CAPABILITY_IAM` or `CAPABILITY_NAMED_IAM`: required when a template creates IAM resources (named ones need the second). `CAPABILITY_AUTO_EXPAND` is needed for macros and nested stacks with transforms. This template needs none.
- `wait stack-create-complete`: blocks until done; exits non-zero if creation fails.

### 3.4 Inspect a stack

```bash
aws cloudformation describe-stacks --stack-name ch01-demo \
  --query "Stacks[0].[StackStatus,Outputs]" --output json

aws cloudformation describe-stack-events --stack-name ch01-demo \
  --query "StackEvents[?contains(ResourceStatus,'FAILED')].[LogicalResourceId,ResourceStatusReason]" \
  --output table

aws cloudformation list-stack-resources --stack-name ch01-demo \
  --query "StackResourceSummaries[].[LogicalResourceId,ResourceType,PhysicalResourceId]" --output table

aws cloudformation list-exports --query "Exports[].[Name,Value]" --output table
```

The `describe-stack-events` filter is the single most useful debugging query: it shows only the failed steps and *why*.

### 3.5 Change sets

Edit the template (for example, change the `Name` tag on the instance), then:

```bash
aws cloudformation create-change-set \
  --stack-name ch01-demo \
  --change-set-name add-tag-v2 \
  --template-body file://vpc-ec2.yaml \
  --parameters ParameterKey=Environment,UsePreviousValue=true

aws cloudformation wait change-set-create-complete \
  --stack-name ch01-demo --change-set-name add-tag-v2

aws cloudformation describe-change-set \
  --stack-name ch01-demo --change-set-name add-tag-v2 \
  --query "Changes[].ResourceChange.[Action,LogicalResourceId,ResourceType,Replacement]" \
  --output table
```

Example output:

```
---------------------------------------------------------
|                  DescribeChangeSet                    |
+---------+------------+----------------------+---------+
|  Modify |  WebServer |  AWS::EC2::Instance  |  False  |
+---------+------------+----------------------+---------+
```

- `UsePreviousValue=true`: keep the value the stack already has.
- `--change-set-type CREATE`: lets you preview a brand new stack too.
- If the change set has no changes, its status is `FAILED` with a reason saying so. That is normal; delete it.

Execute or discard:

```bash
aws cloudformation execute-change-set --stack-name ch01-demo --change-set-name add-tag-v2
aws cloudformation wait stack-update-complete --stack-name ch01-demo
# or
aws cloudformation delete-change-set --stack-name ch01-demo --change-set-name add-tag-v2
```

**The shortcut:** `aws cloudformation deploy` does create-or-update through a change set:

```bash
aws cloudformation deploy \
  --stack-name ch01-demo \
  --template-file vpc-ec2.yaml \
  --parameter-overrides Environment=dev \
  --no-fail-on-empty-changeset
```

- `--parameter-overrides Key=Value`: note the different syntax from `create-stack`.
- `--no-execute-changeset`: create the change set and stop, for review.
- `--no-fail-on-empty-changeset`: exit 0 when nothing changed (useful in CI).

### 3.6 Drift detection

```bash
DRIFT_ID=$(aws cloudformation detect-stack-drift --stack-name ch01-demo \
  --query StackDriftDetectionId --output text)

aws cloudformation describe-stack-drift-detection-status \
  --stack-drift-detection-id "$DRIFT_ID" \
  --query "[DetectionStatus,StackDriftStatus,DriftedStackResourceCount]"

aws cloudformation describe-stack-resource-drifts --stack-name ch01-demo \
  --stack-resource-drift-status-filters MODIFIED DELETED \
  --query "StackResourceDrifts[].[LogicalResourceId,StackResourceDriftStatus,PropertyDifferences]"
```

Detection is asynchronous: poll the status until `DetectionStatus` is `DETECTION_COMPLETE`.

### 3.7 Protection

```bash
aws cloudformation set-stack-policy --stack-name ch01-demo \
  --stack-policy-body file://stack-policy.json

aws cloudformation update-termination-protection \
  --stack-name ch01-demo --enable-termination-protection
```

- To intentionally change a protected resource, pass `--stack-policy-during-update-body` to `update-stack` for that single update.
- `--no-enable-termination-protection` turns it off again.

### 3.8 Rollback recovery

```bash
aws cloudformation continue-update-rollback --stack-name my-stack \
  --resources-to-skip ProblemResource

aws cloudformation cancel-update-stack --stack-name my-stack
```

- `continue-update-rollback`: for `UPDATE_ROLLBACK_FAILED`. Skipped resources are marked complete without being rolled back, so fix them by hand afterwards.
- `cancel-update-stack`: stop an in-progress update and roll it back.

### 3.9 Nested stacks and StackSets

Package local child templates to S3 and rewrite `TemplateURL`s:

```bash
aws cloudformation package \
  --template-file root.yaml \
  --s3-bucket my-cfn-artifacts-123456789012 \
  --output-template-file root.packaged.yaml
```

Service-managed StackSet across an OU (run from the management or delegated admin account):

```bash
aws cloudformation create-stack-set \
  --stack-set-name security-baseline \
  --template-body file://baseline.yaml \
  --permission-model SERVICE_MANAGED \
  --auto-deployment Enabled=true,RetainStacksOnAccountRemoval=false \
  --capabilities CAPABILITY_NAMED_IAM

aws cloudformation create-stack-instances \
  --stack-set-name security-baseline \
  --deployment-targets OrganizationalUnitIds=ou-abcd-11111111 \
  --regions us-east-1 us-west-2 \
  --operation-preferences MaxConcurrentPercentage=25,FailureTolerancePercentage=10

aws cloudformation list-stack-instances --stack-set-name security-baseline \
  --query "Summaries[].[Account,Region,Status]" --output table
```

### 3.10 Delete

```bash
aws cloudformation delete-stack --stack-name ch01-demo
aws cloudformation wait stack-delete-complete --stack-name ch01-demo
```

### 3.11 Command reference

| Command | Purpose |
|---|---|
| `cfn-lint template.yaml` | Lint before deploying |
| `aws cloudformation validate-template` | Syntax check |
| `aws cloudformation create-stack` / `update-stack` / `delete-stack` | Basic lifecycle |
| `aws cloudformation deploy` | Create or update via a change set in one step |
| `aws cloudformation wait stack-create-complete` (etc.) | Block until finished |
| `aws cloudformation describe-stack-events` | Debug failures |
| `aws cloudformation create-change-set` / `describe-change-set` / `execute-change-set` | Preview and apply changes |
| `aws cloudformation detect-stack-drift` / `describe-stack-resource-drifts` | Find manual changes |
| `aws cloudformation set-stack-policy` | Protect resources from updates |
| `aws cloudformation update-termination-protection` | Protect the stack from deletion |
| `aws cloudformation continue-update-rollback` | Recover from `UPDATE_ROLLBACK_FAILED` |
| `aws cloudformation package` | Upload nested templates/artifacts to S3 |
| `aws cloudformation create-stack-set` / `create-stack-instances` | Multi-account/region deployment |
| `aws cloudformation list-exports` | See exported values |

---

## 4. Hands-on lab

**Goal:** deploy the template, change it safely, catch drift and protect it. **Cost:** one `t3.micro` (Free Tier eligible on many accounts) plus a public IPv4 address, which is billed hourly (check current price). Under a dollar if you clean up the same day.

1. Save `vpc-ec2.yaml` from section 3.1. Run `cfn-lint vpc-ec2.yaml`. Then introduce a typo (`InstanceTpye`) and run it again to see the error. Fix it.
2. Create the stack with `create-stack` (section 3.3) and wait for it.
3. Read the `WebUrl` output and open it in a browser (allow a minute or two for user data to finish).
4. List the stack resources and match every logical ID to its physical ID.
5. **Change set with no replacement:** add a tag `Owner: <your-name>` to `WebServer`. Create a change set and confirm `Replacement` is `False`. Execute it.
6. **Change set with replacement:** change `InstanceType` mapping for dev to `t3.small` and, separately, edit the user data text. Create a change set for each and compare `Replacement` values. (Instance type is an in-place update with a stop/start; changing user data also requires a stop/start; changing `ImageId` would be a replacement.) Delete these change sets without executing.
7. **Drift:** in the console or CLI, add an inbound rule for port 8080 to the stack's security group:

   ```bash
   SG=$(aws cloudformation describe-stack-resource --stack-name ch01-demo \
     --logical-resource-id WebSecurityGroup \
     --query StackResourceDetail.PhysicalResourceId --output text)
   aws ec2 authorize-security-group-ingress --group-id "$SG" \
     --protocol tcp --port 8080 --cidr 0.0.0.0/0
   ```

   Run drift detection (section 3.6) and find the property difference. Then remove the rule with `revoke-security-group-ingress` (same flags) and detect drift again until it is `IN_SYNC`.
8. **Stack policy:** save the policy from section 1.9, replacing `ProdDatabase` with `Vpc`. Apply it. Then change the VPC CIDR in the mapping and try `deploy`. Observe the failure reason in the stack events. Revert the template.
9. **Failure and rollback:** create a second stack `ch01-broken` with `--parameters ParameterKey=AllowedHttpCidr,ParameterValue=999.0.0.0/8`. Look at the events, find the failing resource and its reason, and note the final status. Delete the stack.
10. Enable termination protection on `ch01-demo`, try `delete-stack`, read the error, then proceed to cleanup.

## 5. Cleanup

```bash
aws cloudformation update-termination-protection \
  --stack-name ch01-demo --no-enable-termination-protection

aws cloudformation delete-stack --stack-name ch01-demo
aws cloudformation wait stack-delete-complete --stack-name ch01-demo

# in case step 9's stack is still present
aws cloudformation delete-stack --stack-name ch01-broken
aws cloudformation wait stack-delete-complete --stack-name ch01-broken

aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE \
  --query "StackSummaries[?starts_with(StackName,'ch01')].StackName"
```

The stack policy does not block stack deletion, only updates. Deleting the stack removes the instance, its public IP, the IGW, the VPC and everything else. The last command should return an empty list. If you tried StackSets or `package`, delete those stack instances (`delete-stack-instances --no-retain-stacks`), then the stack set, then empty and delete the artifacts bucket.

## 6. Common mistakes

- **Hard-coding AMI IDs, AZ names or account IDs.** Templates break in other regions and accounts. Use SSM parameter types, `!GetAZs` and pseudo parameters.
- **Giving resources fixed names.** Fixed names block replacement (the new resource can't take the name while the old one exists) and break when the same template is deployed twice. Let CloudFormation name things, and output the names.
- **Skipping change sets in production.** The `Replacement` column is the difference between a tag change and a new, empty database.
- **Putting secrets in parameters or defaults.** `NoEcho` hides display only. Use dynamic references to Secrets Manager or SSM SecureString.
- **Using exports for things that change.** You will be unable to update the producer stack. Use SSM parameters for loose coupling.
- **Fixing production in the console during an incident and never back-porting to the template.** The next deployment silently reverts the fix. Always reconcile drift.
- **Ignoring `ROLLBACK_COMPLETE`.** That stack cannot be updated. Delete and recreate it.
- **Forgetting `DeletionPolicy` on stateful resources.** Removing a database from the template deletes it.

## 7. Review questions

1. What is the only mandatory section of a CloudFormation template?
2. A change set shows `Replacement: Conditional` for an RDS instance. What should you do?
3. A team exports a VPC ID from a network stack and five app stacks import it. The network team now needs to replace the VPC. What happens, and what design would have avoided the problem?
4. A stack is in `UPDATE_ROLLBACK_FAILED` because an engineer manually deleted a security group the rollback needs. How do you recover?
5. *Scenario:* A company must deploy an identical IAM role and AWS Config rules to every current and future account in two OUs, in two regions, with no manual work when new accounts are created. What should they use?
6. *Scenario:* An auditor wants assurance that nobody can replace or delete the production DynamoDB table through CloudFormation, even accidentally, while other resources in the stack remain updatable. Which two mechanisms combined give the strongest protection?
7. Why does `aws cloudformation validate-template` pass a template that later fails with "Encountered unsupported property InstanceTpye"? What would have caught it?
8. Which intrinsic function and pseudo parameter would you use to build an ARN that works in both commercial AWS and GovCloud?

<details>
<summary>Answers</summary>

1. `Resources`.
2. Treat it as a replacement. Check which property triggers it, confirm a snapshot/backup strategy (`DeletionPolicy` and `UpdateReplacePolicy: Snapshot`), and only execute after explicit approval, or change the template to avoid the replacing property change.
3. CloudFormation refuses to change or remove an export while any stack imports it, so the network stack update fails. The importers must stop importing first. Publishing values to SSM Parameter Store (or using a nested-stack/shared-module design within one lifecycle) avoids the hard lock.
4. Recreate the missing resource or resolve the cause if possible; otherwise run `continue-update-rollback --resources-to-skip <LogicalId>`, then fix the skipped resource and reconcile the template.
5. A CloudFormation StackSet with the **service-managed** permission model targeting the two OUs in both regions, with **automatic deployment** enabled.
6. A **stack policy** denying `Update:Replace` and `Update:Delete` on the table's logical ID, plus `DeletionPolicy: Retain` and `UpdateReplacePolicy: Retain` on the table (and termination protection on the stack). IAM restrictions on direct `dynamodb:DeleteTable` complete the picture.
7. `validate-template` only checks syntax and structure, not resource property schemas. `cfn-lint` validates property names against the resource specification and would have flagged it.
8. `!Sub` with `${AWS::Partition}`, e.g. `!Sub "arn:${AWS::Partition}:s3:::${BucketName}"`.

</details>

## Key takeaways

- IaC makes infrastructure reviewable, repeatable and recoverable. It only works if the template becomes the *only* path to change.
- Templates are declarative: Parameters and Mappings for variation, Conditions for switches, Outputs for sharing, intrinsic functions to wire it all together.
- Always preview with change sets and read the `Replacement` column before touching stateful resources.
- Protect data with `DeletionPolicy`, `UpdateReplacePolicy`, stack policies and termination protection.
- Detect drift regularly, and fix the cause, not just the symptom.
- Nested stacks for reuse in one lifecycle, exports or SSM parameters for sharing between lifecycles, StackSets for many accounts and regions.
- Lint every template with `cfn-lint` before it reaches AWS.

**Previous:** [Lab 2 · A Highly Available Three-Tier App](../02-Associate/lab-2-highly-available-three-tier-app.md) · **Next:** [Chapter 02 · Terraform on AWS](02-terraform-on-aws.md)
