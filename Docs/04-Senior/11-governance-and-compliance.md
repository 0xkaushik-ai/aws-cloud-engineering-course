# Chapter 11 · Governance and Compliance

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md), [Chapter 10 · Security Architecture and Incident Response](10-security-architecture-and-incident-response.md), [Professional Chapter 11 · Threat Detection](../03-Professional/11-threat-detection.md)
> **Exam relevance:** SAP-C02, Domain 1 (Design Solutions for Organizational Complexity) and Domain 3 (Continuous Improvement for Existing Solutions)

## Learning objectives

By the end of this chapter you can:

- Explain governance as a system of guardrails, and classify any control as preventive, detective, proactive or responsive.
- Choose where a rule should live: SCP, RCP, IAM permissions boundary, CloudFormation hook, Config rule or pipeline check.
- Use Control Tower controls, Config conformance packs and organization-wide aggregators to measure compliance across many accounts.
- Explain what PCI DSS, HIPAA, SOC 2, ISO 27001 and GDPR ask of a cloud team, at the level an architect needs.
- Use AWS Artifact and AWS Audit Manager to answer auditors with evidence instead of screenshots.
- Design for data residency and enforce tagging with tag policies.
- Defend a governance design against the two classic objections: "it slows us down" and "it doesn't actually stop anything".

---

## 1. Theory

### 1.1 What governance is (and what it is not)

**Governance is the set of rules an organization agrees on, plus the mechanisms that make those rules true without relying on people remembering them.**

It is not a document. A 40-page cloud policy that nobody reads is not governance; it is a liability, because it creates the illusion of control. A senior engineer measures governance by one question: **"If an engineer tries to break this rule at 2 a.m. under pressure, what happens?"** There are only four possible answers, and they map to the four control types.

| Control type | What happens at 2 a.m. | AWS mechanisms | Strength | Cost to developers |
|---|---|---|---|---|
| **Preventive** | The action is refused | SCPs, RCPs, IAM policies, permissions boundaries, S3 Block Public Access at account level, declarative policies | Strongest | Highest friction if badly designed |
| **Proactive** | The deployment is refused before resources exist | CloudFormation Hooks, Control Tower proactive controls, policy-as-code in CI (cfn-guard, OPA, Checkov) | Strong, but only on the paved path | Low: fails fast with a clear message |
| **Detective** | It succeeds, and someone finds out later | AWS Config rules, Security Hub, GuardDuty, Access Analyzer | Weak alone: depends on someone acting | None at deploy time |
| **Responsive (corrective)** | It succeeds, then is automatically undone | Config remediation (SSM Automation), EventBridge + Lambda | Medium: there is a window of exposure | Can surprise people if silent |

**The analogy:** preventive is a locked door, proactive is the receptionist who checks your badge before you reach the door, detective is the CCTV camera, responsive is the guard who walks over when the camera sees something. A building with only cameras gets robbed on video.

### 1.2 Layering: where each rule should live

The hardest governance question is not "which service?" but "at which layer?". Every rule has a natural home. Put it in the wrong layer and you either fail to enforce it or block legitimate work.

```
              Organization root
                    │   SCP / RCP: things nobody may ever do
                    │   ("leave the org", "disable CloudTrail", "use unapproved regions")
         ┌──────────┴───────────┐
       OU: Prod              OU: Sandbox
         │  SCP: stricter       │  SCP: looser, plus budget caps
         │  (no IAM users,      │
         │   encryption req.)   │
      Account                 Account
         │  IAM policies + permissions boundaries: who in this account may do what
         │  CloudFormation hooks: what a template is allowed to create
         │  Config rules + conformance packs: is the result still compliant?
      Pipeline
            policy-as-code in CI: fail the pull request before anything is deployed
```

A practical rule of thumb:

| If the rule is... | Put it in | Why |
|---|---|---|
| Absolute, never to be broken by anyone (including admins) | SCP (identities) or RCP (resources) at root or OU | Cannot be overridden from inside the account |
| About the shape of a resource ("buckets must be encrypted with KMS") | Proactive control + detective Config rule | Proactive stops new violations; detective catches drift and console changes |
| About who may delegate permissions | Permissions boundary | Lets teams create roles without escalating privilege |
| Context-dependent ("prod changes need a ticket") | Pipeline + change management, not IAM | IAM cannot read your ticketing system |
| A recommendation ("prefer Graviton") | Dashboard and report, never a block | Blocking a preference destroys trust in the whole system |

**Failure mode: SCP sprawl.** Teams that discover SCPs often try to express everything as a deny. SCPs have a size limit (check the current value; it is a few kilobytes per policy) and a limit on the number attached per target, and they produce opaque `AccessDenied` errors with no explanation. Reserve SCPs for the short list of things that would be catastrophic. Everything else goes to proactive and detective controls, which can explain themselves.

### 1.3 Control Tower controls

AWS Control Tower (Chapter 02, and Chapter 14 for its landing zone role) packages controls (formerly "guardrails") into a catalog you enable per OU.

| Dimension | Values | Meaning |
|---|---|---|
| **Behavior** | Preventive | Implemented as SCPs (and, for resource controls, RCPs) |
| | Detective | Implemented as AWS Config rules deployed into each enrolled account |
| | Proactive | Implemented as CloudFormation Hooks that check resources before provisioning |
| **Guidance** | Mandatory | Always on; protect Control Tower's own resources (log archive, audit roles) |
| | Strongly recommended | AWS best practice for most organizations |
| | Elective | For specific needs (e.g. disallow changes to a particular resource type) |

Control Tower also offers a **Region deny** control, applied at the landing zone level or per OU, which denies API calls outside the regions you govern (with exceptions for global services such as IAM, Organizations, Route 53, CloudFront and Support).

**Trade-off: Control Tower controls vs hand-written SCPs and Config rules.**

| | Control Tower controls | Hand-written |
|---|---|---|
| Speed to adopt | Fast, catalog of hundreds | Slow, you write and test each |
| Drift detection | Built in; Control Tower reports drift if someone edits the SCP | You build it |
| Flexibility | Limited parameters on most controls | Anything you can express |
| Lock-in | Tied to Control Tower's lifecycle and upgrade cadence | Portable to any tooling |
| Mixing | You can attach your own SCPs alongside; do not edit Control Tower-managed ones | N/A |

Most organizations use both: Control Tower controls for the standard baseline, a small number of custom SCPs for company-specific absolutes.

### 1.4 AWS Config at organization scale

You met AWS Config in Professional Chapter 11. At senior level the questions change from "is this resource compliant?" to "what is our compliance posture across 300 accounts and 4 regions, and can we prove it for the last 12 months?".

**Conformance packs** are a collection of Config rules (and optional remediation actions) packaged as one YAML template and deployed as a unit. AWS publishes sample packs mapped to frameworks: Operational Best Practices for PCI DSS, HIPAA Security, NIST 800-53, CIS benchmarks and others. Treat these as starting points: they are mappings AWS suggests, not a certification.

```
Conformance pack "baseline-storage"
├── s3-bucket-public-read-prohibited      (managed rule)
├── s3-bucket-server-side-encryption      (managed rule)
├── encrypted-volumes                     (managed rule)
├── rds-storage-encrypted                 (managed rule)
└── required-tags  (CostCenter, Owner)    (managed rule, parameterized)
          │
          ▼
  compliance score: % of rule-resource combinations that are compliant
```

**Organization conformance packs** are deployed from the management account (or a delegated administrator, typically the Audit account) into every member account. Member accounts cannot delete them.

**Aggregators** collect configuration and compliance data from many accounts and regions into one account, so you can query the whole estate:

```
 Account A (us-east-1, us-west-2) ─┐
 Account B (us-east-1)            ─┼──►  Aggregator in Audit account ──► advanced queries,
 Account C (eu-west-1)            ─┘     (organization source)            dashboards, evidence
```

An aggregator is read-only. It does not deploy rules; it only collects what the per-account recorders already produce.

**Cost warning.** AWS Config bills per configuration item recorded and per rule evaluation; conformance packs bill per evaluation too (check current prices). In an account with heavy churn (autoscaling, containers recreated constantly), recording every resource type continuously can become a noticeable line item. Senior options: record only the resource types you have rules for, use periodic recording for noisy types, and exclude ephemeral resource types where compliance is checked elsewhere.

### 1.5 Compliance frameworks at the architect's level

You will not become an auditor from this chapter, and you should not try to. What you need is enough fluency to translate a framework into architecture requirements and to know where the shared responsibility line falls.

| Framework | What it is | Who it applies to | What it means for the architecture |
|---|---|---|---|
| **PCI DSS** | Payment Card Industry Data Security Standard; a contractual standard from the card brands | Anyone storing, processing or transmitting cardholder data | Minimize the **cardholder data environment (CDE)**: isolate it in its own accounts and VPCs, tokenize so most systems never see card numbers, strong segmentation, encryption, logging retained and reviewed, quarterly scans |
| **HIPAA** | US law protecting health information (PHI) | US healthcare providers, insurers and their business associates | Sign a **Business Associate Addendum (BAA)** with AWS (through AWS Artifact), use only HIPAA-eligible services for PHI, encrypt, audit access, plan for breach notification |
| **SOC 2** | An attestation report (AICPA) against Trust Services Criteria: security, availability, processing integrity, confidentiality, privacy | SaaS vendors whose customers demand it | Show that controls exist **and operated over a period** (Type II, usually 6-12 months): change management, access reviews, monitoring, incident response |
| **ISO/IEC 27001** | International standard for an Information Security Management System (ISMS) | Any organization seeking certification | It is about the management system: risk assessment, policies, a Statement of Applicability, continual improvement. Technical controls come from Annex A |
| **GDPR** | EU regulation on personal data of people in the EU | Anyone processing EU residents' personal data, wherever located | Lawful basis, data minimization, right to erasure and access, breach notification within 72 hours, rules on transfers outside the EU. Drives data residency and deletion design |

**Three ideas to carry into every compliance conversation:**

1. **AWS's compliance is not your compliance.** AWS being PCI DSS Level 1 certified means the infrastructure layer is assessed. Your application, your IAM and your data handling are assessed separately. This is shared responsibility (Foundation Chapter 01) applied to audits.
2. **Scope is the biggest lever.** The cheapest PCI audit is the one that covers 3 accounts instead of 300. Architecture that keeps regulated data in a small, isolated blast radius saves more money than any tool.
3. **Auditors want evidence over time, not intentions.** "We have an encryption policy" is worth nothing. "Here is the Config compliance history for `encrypted-volumes` across all prod accounts for the last 12 months, with exceptions and their approvals" is what passes.

### 1.6 AWS Artifact

**AWS Artifact** is the self-service portal for AWS's own compliance documents and agreements:

- **Reports:** AWS SOC 1/2/3 reports, PCI DSS Attestation of Compliance, ISO certificates, and many more. Your auditors use these to verify the AWS side of shared responsibility.
- **Agreements:** accept or terminate agreements such as the BAA (HIPAA) for one account or for the whole organization from the management account.

Many reports are confidential and require accepting terms before download. Artifact is free. Artifact also has an API (reports can be listed and fetched from the CLI), which is useful for automating "collect the latest AWS SOC 2 report each quarter" into your evidence store.

### 1.7 AWS Audit Manager

**AWS Audit Manager** continuously collects evidence from your accounts and maps it to controls in a framework.

```
 Framework (prebuilt: e.g. PCI DSS, HIPAA, SOC 2, CIS, GDPR; or custom)
     └── Control sets
           └── Controls
                 └── Data sources: Config rules, Security Hub checks,
                     CloudTrail activity, API calls (configuration snapshots),
                     manual evidence (uploaded documents)
 Assessment = framework + scope (accounts, services) + owners
     └── evidence folders, collected daily ──► assessment report (signed, in S3)
```

When it helps: SOC 2 Type II and similar audits where the burden is proving controls operated over months; the daily evidence collection turns an audit from a scramble into an export.

When it does not: it does not make you compliant, it does not interpret ambiguous controls, and its prebuilt mappings are AWS's opinion, not your auditor's. Agree on the control mapping with your auditor first. Audit Manager is a paid service (per evidence resource assessed; check current pricing and the service's current availability in your region before designing around it).

### 1.8 Data residency and sovereignty

**Data residency** is where data is stored and processed. **Data sovereignty** is whose laws apply to it. A requirement like "customer data for German customers must stay in the EU" becomes a set of architectural controls:

| Layer | Control |
|---|---|
| Region choice | Deploy regulated workloads only in approved regions (e.g. `eu-central-1`, `eu-west-1`) |
| Preventive | SCP or Control Tower Region deny control using `aws:RequestedRegion`, with exceptions for global services |
| Replication | Audit S3 Cross-Region Replication, DynamoDB global tables, Aurora global databases, backup copy jobs: replication to a non-approved region is the most common accidental violation |
| Edge and global services | CloudFront caches content at edge locations worldwide; IAM and Route 53 are global. Decide explicitly whether that is acceptable for each data class |
| Logs | Logs often contain personal data (IP addresses, emails). The central log archive must also be in an approved region |
| Support and operations | Who can access the data from where; AWS also offers options such as sovereign-cloud offerings in some jurisdictions (check current availability) |

A minimal region-restriction SCP looks like this (the `NotAction` list exempts global services that are served from `us-east-1`; review the list against current AWS guidance before using it):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOutsideApprovedRegions",
    "Effect": "Deny",
    "NotAction": [
      "iam:*", "organizations:*", "route53:*", "cloudfront:*",
      "support:*", "sts:*", "budgets:*", "ce:*", "health:*", "trustedadvisor:*"
    ],
    "Resource": "*",
    "Condition": {
      "StringNotEquals": { "aws:RequestedRegion": ["eu-central-1", "eu-west-1"] },
      "ArnNotLike": { "aws:PrincipalARN": "arn:aws:iam::*:role/BreakGlassAdmin" }
    }
  }]
}
```

### 1.9 Tag policies and tagging governance

Tags are how you answer "who owns this, what does it cost, how sensitive is it?". Without enforced tags, cost allocation (Chapter 08), incident response (Chapter 10) and data classification all degrade.

**Tag policies** (an AWS Organizations policy type) standardize tag keys and allowed values:

```json
{
  "tags": {
    "costcenter": {
      "tag_key":   { "@@assign": "CostCenter" },
      "tag_value": { "@@assign": ["CC-100", "CC-200", "CC-300"] },
      "enforced_for": { "@@assign": ["ec2:instance", "s3:bucket"] }
    },
    "dataclass": {
      "tag_key":   { "@@assign": "DataClass" },
      "tag_value": { "@@assign": ["public", "internal", "confidential", "restricted"] }
    }
  }
}
```

- `tag_key` fixes the capitalization (`CostCenter`, not `costcenter` or `Cost-Center`).
- `tag_value` restricts the allowed values.
- `enforced_for` makes non-compliant tagging operations **fail** for the listed resource types. Without it, the policy only reports non-compliance.

**Key limitation:** tag policies validate tags **when they are set**. They do not require that a tag exists. To require a tag at creation, combine:

| Need | Mechanism |
|---|---|
| Tag must have the right key casing and value | Tag policy (`enforced_for`) |
| Tag must be present at creation | SCP with `aws:RequestTag/CostCenter` and `Null` condition, or proactive control / CloudFormation hook |
| Find resources missing tags | Config `required-tags` rule, tag policy compliance report |
| Make tagging the default | IaC modules and Service Catalog products that set tags automatically (Chapter 14) |

### 1.10 Evidence collection as an engineering system

Treat audit evidence like any other data pipeline:

```
 Sources                        Store                           Consumers
 CloudTrail (org trail)  ──┐
 Config history + agg.   ──┤
 Security Hub findings   ──┼──► Log Archive account: S3 with    ──► auditors (read-only role)
 Audit Manager reports   ──┤    Object Lock (compliance mode),       Athena queries
 Artifact downloads      ──┤    versioning, KMS, lifecycle to        dashboards
 Pipeline approvals      ──┘    Glacier, retention per framework
```

Design principles:

- **Immutable:** S3 Object Lock and an SCP that denies deleting the trail and the log buckets.
- **Separated:** evidence lives in an account workload teams cannot administer.
- **Queryable:** Athena over CloudTrail and Config snapshots beats screenshots.
- **Retained to the strictest framework** that applies (PCI DSS log retention requirements, for example, are longer than many teams assume; check the current version of each standard).
- **Exceptions are evidence too:** a waiver with an owner, an expiry date and a compensating control is compliant; an undocumented exception is a finding.

### 1.11 Defending a governance design

Two objections come up in every review. Have the answers ready.

**"This will slow us down."** Answer with data and design: preventive controls only for catastrophic actions (list them, there should be fewer than 20); proactive checks that fail in seconds with a fix-it message; a documented, fast exception process with expiry; and golden paths (Chapter 14) that are compliant by default, so the compliant way is also the easiest way. Measure lead time before and after.

**"Detective controls don't stop anything."** Correct, and that is why they are paired with ownership and SLAs: every finding routes to the owning team (via tags), critical findings have an auto-remediation or a page, and the mean time to remediate is a tracked metric. A detective control without an owner and an SLA is decoration.

**When NOT to add a control:** when it duplicates an existing one at a stronger layer, when nobody will act on its findings, or when the risk it addresses is smaller than the productivity it costs. Every control has a maintenance cost; governance debt is real.

---

## 2. Real-world scenario

### "Kestrel Pay" prepares for PCI DSS and SOC 2 at the same time

**The company:** Kestrel Pay is a payments startup with 140 engineers and 62 AWS accounts in an AWS Organization, set up quickly over two years. It has just signed a bank partner who requires PCI DSS compliance within 9 months and an enterprise customer who requires a SOC 2 Type II report.

**The starting point:**

- Card numbers flow through 11 microservices; 23 accounts could plausibly be "in scope".
- AWS Config is enabled in 40 of 62 accounts, only in `us-east-1`.
- 31% of resources have a `CostCenter` tag, in six different spellings.
- Evidence for the last internal review was 400 screenshots in a shared drive.

**The design review: three options were compared.**

| Option | Description | Pros | Cons | Estimated effort |
|---|---|---|---|---|
| A · Certify everything | Apply PCI controls to all 62 accounts | No scoping arguments | Huge audit scope, every team slowed down, audit cost scales with accounts | 9+ months, high risk of missing deadline |
| B · Buy a third-party CSPM | Add a commercial posture tool, keep architecture | Fast dashboards | Does not reduce scope; still 23 accounts in the CDE | 3 months tooling, audit still large |
| **C · Shrink scope, then automate evidence** | Tokenize card numbers at the edge into a new 3-account CDE OU; everything else handles only tokens. Org-wide Config, conformance packs and Audit Manager | Scope drops from 23 to 3 accounts; most teams unaffected | Requires re-architecting the payment ingest path | 6 months |

**Decision:** Option C. The deciding argument presented to the CFO was cost: external audit fees and engineering time both scale with the number of in-scope systems, and Option C reduced in-scope accounts by about 87%.

**What was built:**

| Need | Implementation |
|---|---|
| Isolated CDE | New `CDE` OU with 3 accounts; SCP denies VPC peering and Transit Gateway attachments except to an approved inspection VPC; Region deny for all but two regions |
| Tokenization | Card data enters only a tokenization service in the CDE; other services receive tokens |
| Detective baseline | Delegated Config admin in the Audit account; organization conformance pack based on the PCI DSS sample pack, trimmed to rules the auditor agreed were relevant |
| Visibility | Organization aggregator in the Audit account, all regions |
| Proactive | Control Tower proactive controls for encryption on S3, RDS and EBS in the CDE OU |
| Tagging | Tag policy with `enforced_for` on `CostCenter` and `DataClass`; IaC modules set them by default |
| Evidence | Audit Manager assessments for PCI DSS and SOC 2 scoped to the right accounts; reports delivered to the Log Archive account with Object Lock |
| AWS side | PCI DSS AOC and SOC 2 report downloaded from AWS Artifact into the evidence store |

**Outcome:** the PCI assessment covered 3 accounts. The SOC 2 Type II observation period started in month 4 with evidence collected daily. Tag compliance rose from 31% to 96% in two months, mainly because the IaC modules set tags by default, not because of enforcement. The 400 screenshots were replaced with an Athena query library.

**Lesson:** the most powerful compliance tool is architecture that reduces scope. Tools measure and prove; design decides how much there is to prove.

---

## 3. Commands

Run these in the management account or in a delegated administrator account where noted. Region `us-east-1`.

### 3.1 Control Tower: see and enable controls

```bash
# Find the OU ARN you want to govern
aws organizations list-organizational-units-for-parent \
  --parent-id r-abcd \
  --query "OrganizationalUnits[].[Name,Arn]" --output table

# List controls already enabled on an OU
aws controltower list-enabled-controls \
  --target-identifier arn:aws:organizations::111111111111:ou/o-exampleorg/ou-abcd-11111111
```

- `--target-identifier`: the OU ARN (not the OU ID).
- Output lists `controlIdentifier` ARNs and their status.

```bash
# Enable a control on an OU
aws controltower enable-control \
  --control-identifier arn:aws:controltower:us-east-1::control/EXAMPLE_CONTROL_ID \
  --target-identifier arn:aws:organizations::111111111111:ou/o-exampleorg/ou-abcd-11111111

# Track the asynchronous operation
aws controltower get-control-operation --operation-identifier <operationIdentifier-from-output>
```

- `--control-identifier`: copy the exact ARN from the Control Tower console or the Control Catalog; identifiers differ by control and region, so do not guess them.
- Enabling is asynchronous; `get-control-operation` returns `IN_PROGRESS`, `SUCCEEDED` or `FAILED`.

### 3.2 Config: enable a recorder (single account)

If Config is not already on from Professional Chapter 11:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

aws iam create-service-linked-role --aws-service-name config.amazonaws.com

aws s3 mb s3://config-gov-lab-$ACCOUNT_ID --region us-east-1
```

Save as `config-bucket-policy.json` (replace the account ID):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "AWSConfigBucketPermissionsCheck", "Effect": "Allow",
      "Principal": { "Service": "config.amazonaws.com" },
      "Action": ["s3:GetBucketAcl", "s3:ListBucket"],
      "Resource": "arn:aws:s3:::config-gov-lab-123456789012" },
    { "Sid": "AWSConfigBucketDelivery", "Effect": "Allow",
      "Principal": { "Service": "config.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::config-gov-lab-123456789012/AWSLogs/123456789012/Config/*",
      "Condition": { "StringEquals": { "s3:x-amz-acl": "bucket-owner-full-control" } } }
  ]
}
```

```bash
aws s3api put-bucket-policy --bucket config-gov-lab-$ACCOUNT_ID \
  --policy file://config-bucket-policy.json

aws configservice put-configuration-recorder \
  --configuration-recorder name=default,roleARN=arn:aws:iam::$ACCOUNT_ID:role/aws-service-role/config.amazonaws.com/AWSServiceRoleForConfig \
  --recording-group allSupported=true,includeGlobalResourceTypes=false

aws configservice put-delivery-channel \
  --delivery-channel name=default,s3BucketName=config-gov-lab-$ACCOUNT_ID

aws configservice start-configuration-recorder --configuration-recorder-name default

aws configservice describe-configuration-recorder-status
```

- `create-service-linked-role`: creates `AWSServiceRoleForConfig`. If it already exists you get an error you can ignore.
- `allSupported=true`: record every supported resource type. In production, consider restricting types to control cost (section 1.4).
- `includeGlobalResourceTypes=false`: record IAM resources in only one region to avoid duplicates (set `true` in exactly one region if you want them).
- `describe-configuration-recorder-status`: look for `"recording": true` and `"lastStatus": "SUCCESS"`.

### 3.3 Deploy a conformance pack

Save as `baseline-storage-pack.yaml`:

```yaml
Resources:
  S3PublicReadProhibited:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: s3-bucket-public-read-prohibited
      Source:
        Owner: AWS
        SourceIdentifier: S3_BUCKET_PUBLIC_READ_PROHIBITED
  S3Encryption:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: s3-bucket-server-side-encryption-enabled
      Source:
        Owner: AWS
        SourceIdentifier: S3_BUCKET_SERVER_SIDE_ENCRYPTION_ENABLED
  EncryptedVolumes:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: encrypted-volumes
      Scope:
        ComplianceResourceTypes:
          - AWS::EC2::Volume
      Source:
        Owner: AWS
        SourceIdentifier: ENCRYPTED_VOLUMES
  RequiredTags:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: required-tags-costcenter-owner
      InputParameters:
        tag1Key: CostCenter
        tag2Key: Owner
      Scope:
        ComplianceResourceTypes:
          - AWS::S3::Bucket
          - AWS::EC2::Instance
      Source:
        Owner: AWS
        SourceIdentifier: REQUIRED_TAGS
```

```bash
aws configservice put-conformance-pack \
  --conformance-pack-name baseline-storage \
  --template-body file://baseline-storage-pack.yaml

aws configservice describe-conformance-pack-status \
  --conformance-pack-names baseline-storage

aws configservice get-conformance-pack-compliance-summary \
  --conformance-pack-names baseline-storage

aws configservice describe-conformance-pack-compliance \
  --conformance-pack-name baseline-storage \
  --query "ConformancePackRuleComplianceList[].[ConfigRuleName,ComplianceType]" \
  --output table
```

- `put-conformance-pack --template-body`: inline template; for large packs use `--template-s3-uri s3://bucket/key`.
- `describe-conformance-pack-status`: wait for `CREATE_COMPLETE`.
- `get-conformance-pack-compliance-summary`: overall `COMPLIANT` / `NON_COMPLIANT`.
- `describe-conformance-pack-compliance`: per rule. Example output:

```
-----------------------------------------------------------------
|               DescribeConformancePackCompliance               |
+-------------------------------------------+-------------------+
|  encrypted-volumes                        |  COMPLIANT        |
|  required-tags-costcenter-owner           |  NON_COMPLIANT    |
|  s3-bucket-public-read-prohibited         |  COMPLIANT        |
|  s3-bucket-server-side-encryption-enabled |  COMPLIANT        |
+-------------------------------------------+-------------------+
```

At organization scale, the same template is deployed from the management or delegated admin account:

```bash
aws configservice put-organization-conformance-pack \
  --organization-conformance-pack-name org-baseline-storage \
  --template-s3-uri s3://org-config-templates-111111111111/baseline-storage-pack.yaml \
  --excluded-accounts 222222222222
```

- `--excluded-accounts`: accounts to skip (for example a sandbox with its own rules).

### 3.4 Organization aggregator and advanced queries

```bash
aws configservice put-configuration-aggregator \
  --configuration-aggregator-name org-aggregator \
  --organization-aggregation-source RoleArn=arn:aws:iam::333333333333:role/ConfigAggregatorRole,AllAwsRegions=true
```

- `--organization-aggregation-source`: aggregate every account in the organization; the role needs the `AWSConfigRoleForOrganizations` managed policy and must be trusted by `config.amazonaws.com`.
- `AllAwsRegions=true`: include current and future regions.

```bash
# Unencrypted EBS volumes anywhere in the organization
aws configservice select-aggregate-resource-config \
  --configuration-aggregator-name org-aggregator \
  --expression "SELECT accountId, awsRegion, resourceId WHERE resourceType = 'AWS::EC2::Volume' AND configuration.encrypted = false"

# Same style of query in a single account (no aggregator needed)
aws configservice select-resource-config \
  --expression "SELECT resourceId, tags WHERE resourceType = 'AWS::S3::Bucket'"
```

The expression language is a SQL subset: `SELECT ... WHERE ...`, with limited `GROUP BY` and `COUNT`. No joins.

### 3.5 Tag policies

```bash
aws organizations enable-policy-type --root-id r-abcd --policy-type TAG_POLICY

aws organizations create-policy \
  --name costcenter-dataclass \
  --description "Standard CostCenter and DataClass tags" \
  --type TAG_POLICY \
  --content file://tag-policy.json

aws organizations attach-policy --policy-id p-examplepolicy --target-id ou-abcd-11111111

# Effective policy for one account (after inheritance)
aws organizations describe-effective-policy \
  --policy-type TAG_POLICY --target-id 444444444444
```

Compliance reporting (management account, `us-east-1`):

```bash
aws resourcegroupstaggingapi get-compliance-summary --region us-east-1

aws resourcegroupstaggingapi start-report-creation \
  --s3-bucket org-tag-reports-111111111111 --region us-east-1

# From inside a member account: list non-compliant resources
aws resourcegroupstaggingapi get-resources \
  --include-compliance-details --exclude-compliant-resources \
  --query "ResourceTagMappingList[].[ResourceARN,ComplianceDetails.NoncompliantKeys]"
```

### 3.6 AWS Artifact and Audit Manager

```bash
# AWS compliance reports available to you
aws artifact list-reports \
  --query "reports[].[id,name,category]" --output table

# Audit Manager: check status, register, list prebuilt frameworks
aws auditmanager get-account-status
aws auditmanager register-account
aws auditmanager list-assessment-frameworks --framework-type Standard \
  --query "frameworkMetadataList[].name"
```

- `artifact list-reports`: report metadata; downloading a confidential report also requires accepting its terms (the console flow is simpler for a one-off download).
- `auditmanager register-account`: enables Audit Manager in the account and region. Assessments are created with `create-assessment`, which needs a scope, roles and an S3 destination; the console is easier the first time.

### 3.7 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws controltower list-enabled-controls` / `enable-control` | Inspect and enable Control Tower controls on an OU |
| `aws configservice put-configuration-recorder` / `start-configuration-recorder` | Turn Config on in an account and region |
| `aws configservice put-conformance-pack` | Deploy a pack of rules as one unit |
| `aws configservice put-organization-conformance-pack` | Deploy a pack to every account |
| `aws configservice put-configuration-aggregator` | Collect config and compliance data org-wide |
| `aws configservice select-(aggregate-)resource-config` | SQL-like inventory and compliance queries |
| `aws organizations create-policy --type TAG_POLICY` | Standardize tag keys and values |
| `aws resourcegroupstaggingapi get-compliance-summary` | Organization tag compliance |
| `aws artifact list-reports` | AWS's own compliance reports |
| `aws auditmanager register-account` / `list-assessment-frameworks` | Continuous evidence collection |

---

## 4. Hands-on lab

**Goal:** deploy a detective baseline in one account, break it on purpose, and produce an evidence query an auditor would accept.

**Cost:** AWS Config bills per configuration item and per rule evaluation. This lab costs well under a dollar if you clean up the same day.

1. Enable the Config recorder and delivery channel (section 3.2), unless already enabled.
2. Deploy the `baseline-storage` conformance pack (section 3.3) and wait for `CREATE_COMPLETE`.
3. Create one compliant and one non-compliant bucket:

   ```bash
   aws s3api create-bucket --bucket gov-lab-good-$ACCOUNT_ID
   aws s3api put-bucket-tagging --bucket gov-lab-good-$ACCOUNT_ID \
     --tagging 'TagSet=[{Key=CostCenter,Value=CC-100},{Key=Owner,Value=platform}]'
   aws s3api create-bucket --bucket gov-lab-bad-$ACCOUNT_ID
   ```

4. Trigger evaluation and read the results:

   ```bash
   aws configservice start-config-rules-evaluation \
     --config-rule-names required-tags-costcenter-owner
   aws configservice get-compliance-details-by-config-rule \
     --config-rule-name required-tags-costcenter-owner \
     --query "EvaluationResults[].[EvaluationResultIdentifier.EvaluationResultQualifier.ResourceId,ComplianceType]" \
     --output table
   ```

   Conformance pack rules get a suffix in their real names; if the command says the rule does not exist, list names with `aws configservice describe-config-rules --query "ConfigRules[].ConfigRuleName"`.
5. Fix the bad bucket by adding the two tags, re-run the evaluation and confirm it becomes `COMPLIANT`.
6. Run an advanced query that an auditor could re-run: all S3 buckets with their tags (section 3.4, `select-resource-config`). Save the output as `evidence-$(date +%F).json`.
7. Write a one-paragraph "control narrative" for the required-tags control: what it checks, where it runs, who owns findings, and what the remediation SLA is.
8. *(Optional, if you have an Organization)* Write a tag policy (section 1.9) and use `describe-effective-policy` to see it from a member account.

## 5. Cleanup

Delete in this order:

```bash
aws configservice delete-conformance-pack --conformance-pack-name baseline-storage

aws s3 rb s3://gov-lab-good-$ACCOUNT_ID --force
aws s3 rb s3://gov-lab-bad-$ACCOUNT_ID --force
```

If you enabled Config only for this lab, turn it off too (it keeps billing while recording):

```bash
aws configservice stop-configuration-recorder --configuration-recorder-name default
aws configservice delete-delivery-channel --delivery-channel-name default
aws configservice delete-configuration-recorder --configuration-recorder-name default
aws s3 rb s3://config-gov-lab-$ACCOUNT_ID --force
```

If you created a tag policy: `aws organizations detach-policy --policy-id <id> --target-id <ou>` then `aws organizations delete-policy --policy-id <id>`.

## 6. Common mistakes

- **Treating AWS's certifications as yours.** AWS's PCI DSS AOC covers AWS's layer only.
- **Only detective controls.** Dashboards full of red findings with no owner and no SLA. Pair every detective control with routing and a remediation target.
- **Expressing everything as SCPs.** Unexplained `AccessDenied` errors erode trust and drive teams to request broad exceptions.
- **Recording every resource type everywhere without looking at the bill.** Config cost can surprise you in high-churn accounts.
- **Assuming tag policies require tags.** They validate tag values when set; requiring presence needs an SCP condition, a proactive control or IaC defaults.
- **Forgetting replication paths in data residency.** Cross-region replication, global tables and backup copies quietly move data out of the approved region.
- **Adopting a sample conformance pack wholesale.** Agree the control mapping with your auditor; irrelevant rules create noise and false findings.
- **Evidence in mutable storage.** If an admin can delete the log bucket, an auditor will discount it.

## 7. Review questions

1. Classify each as preventive, proactive, detective or responsive: an SCP denying `cloudtrail:StopLogging`; a Config rule for encrypted volumes; a CloudFormation Hook rejecting unencrypted RDS; an SSM Automation that blocks public access on any bucket flagged by Config.
2. What is the difference between a conformance pack and an aggregator?
3. Your auditor says "AWS is SOC 2 compliant, so are you". Explain what is wrong with this statement and where to get AWS's report.
4. *Scenario:* A company must keep all EU customer data in the EU. Engineers can deploy in any region, and the analytics team has S3 Cross-Region Replication to `us-east-1` for a reporting tool. List the controls you would add, by layer.
5. *Scenario:* Finance reports that 40% of spend cannot be allocated because tags are missing or misspelled. A tag policy with `enforced_for` was deployed three months ago. Why didn't it fix the problem, and what would?
6. *Scenario:* A payments company has card data flowing through 20 accounts and must pass PCI DSS in six months. Which single architectural change most reduces audit cost, and why?
7. When would you choose not to use Control Tower's controls and write your own SCPs and Config rules instead?
8. What does Audit Manager do, and what does it not do?

<details>
<summary>Answers</summary>

1. SCP: preventive. Config rule: detective. CloudFormation Hook: proactive. SSM Automation from Config: responsive (corrective).
2. A conformance pack deploys and evaluates a set of rules (and remediations) in an account or organization. An aggregator only collects configuration and compliance data from many accounts and regions into one place for querying; it deploys nothing.
3. Shared responsibility: AWS's SOC 2 report covers AWS's controls over the infrastructure and services, not the customer's application, access management, change management or data handling. AWS's report is available in AWS Artifact; the company needs its own SOC 2 examination for its controls.
4. Preventive: SCP or Control Tower Region deny restricting `aws:RequestedRegion` to EU regions for accounts holding EU data, plus SCP denying replication configuration changes. Replication: remove or redirect the CRR to an EU region (or replicate only anonymized data after a documented assessment). Detective: Config rules and advanced queries for replication rules, global tables and backup copy destinations. Logs: keep the log archive in the EU. Document decisions about global services such as CloudFront.
5. Tag policies validate values and casing when tags are applied; they do not require tags to exist, and `enforced_for` covers only listed resource types. Fix: IaC modules and Service Catalog products that set tags by default, an SCP or proactive control that requires the tag at creation for key resource types, a Config `required-tags` rule with owner routing, and a backfill campaign for existing resources.
6. Shrink the cardholder data environment: tokenize card data at the entry point and isolate the systems that still handle raw card numbers in a small number of dedicated accounts. Audit scope (and effort) scales with the number of in-scope systems.
7. When you need controls Control Tower's catalog does not offer, need fine-grained parameters, cannot adopt Control Tower (existing complex organization, unsupported regions, or a separate landing zone solution), or need portability across tooling. Many organizations use both.
8. It continuously collects evidence (Config, Security Hub, CloudTrail, API snapshots, manual uploads) and maps it to framework controls, producing assessment reports. It does not make you compliant, does not replace an auditor's judgment and its mappings need to be agreed with your auditor.

</details>

## Key takeaways

- Governance is mechanisms, not documents: ask what happens when someone breaks a rule at 2 a.m.
- Layer controls: preventive for the catastrophic few, proactive for resource shape, detective with owners and SLAs for everything else.
- Control Tower controls, conformance packs and aggregators give you baseline, measurement and org-wide visibility.
- Compliance scope is an architecture decision; shrinking it saves more than any tool.
- Evidence must be immutable, separated, queryable and retained; exceptions with owners and expiry dates are evidence too.

**Previous:** [Chapter 10 · Security Architecture and Incident Response](10-security-architecture-and-incident-response.md) · **Next:** [Chapter 12 · Migration Strategy: the 7 Rs, MGN and DMS](12-migration-strategy.md)
