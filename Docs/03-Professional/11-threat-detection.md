# Chapter 11 · Threat Detection: GuardDuty, Security Hub, Inspector, Config

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Foundation 14 · Monitoring with CloudWatch and CloudTrail](../01-Foundation/14-monitoring-cloudwatch-and-cloudtrail.md), [Associate 13 · Messaging: SQS, SNS and EventBridge](../02-Associate/13-messaging-sqs-sns-eventbridge.md), [Associate 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md), [Chapter 10 · Encryption with KMS](10-encryption-with-kms.md)
> **Exam relevance:** SCS-C02 Domain 1 (Threat Detection and Incident Response) and Domain 2 (Security Logging and Monitoring); DOP-C02 Domain 5 (Incident and Event Response) and Domain 6 (Security and Compliance)

## Learning objectives

By the end of this chapter you can:

- Explain what GuardDuty, Security Hub, Inspector, Config, Detective and Macie each do, and which question each one answers.
- Read a GuardDuty finding type name and choose which protection plans to enable for a workload.
- Enable Security Hub standards (FSBP, CIS) and aggregate findings across Regions and accounts.
- Turn on Inspector scanning for EC2, ECR and Lambda, and interpret its findings.
- Record configuration with AWS Config, evaluate it with managed rules and conformance packs, and remediate automatically.
- Build an automated response path: finding → EventBridge → SNS or Lambda.
- Decide when each service is worth its cost, and when it is not.

---

## 1. Theory

### 1.1 Four questions, four services

Detective controls answer different questions. Mixing them up is the most common reason teams pay for overlapping tools and still miss incidents.

| Question | Service | Looks at | Output |
|---|---|---|---|
| "Is something **behaving** maliciously right now?" | **GuardDuty** | Logs and runtime events (CloudTrail, VPC Flow Logs, DNS, EKS audit logs, runtime agents) | Threat findings |
| "Is my software **vulnerable**?" | **Inspector** | Packages and code on EC2, container images in ECR, Lambda functions | CVE and code findings |
| "Is my **configuration** compliant, and how did it change?" | **AWS Config** | Resource configuration snapshots and their history | Compliance results, timeline |
| "What is my overall **security posture**?" | **Security Hub** | Its own control checks plus findings from all of the above | Prioritized, normalized findings and scores |
| "**How** did this incident happen and what else did it touch?" | **Detective** | A behavior graph built from logs and GuardDuty findings | Investigation visualizations |
| "Where is my **sensitive data**?" | **Macie** | Objects in S3 | Sensitive-data and bucket-policy findings |

**Analogy:** a building. Config is the building inspector with blueprints and a change log ("this fire door was propped open on Tuesday"). Inspector checks the locks for known defects. GuardDuty is the security guard watching cameras for burglars. Security Hub is the control room where all their reports land on one screen. Detective is the investigator who replays the footage after a break-in. Macie is the auditor who finds the filing cabinet full of passport scans in the lobby.

```
   CloudTrail   VPC Flow Logs   DNS logs   EKS audit   runtime agent
        │            │             │           │             │
        └────────────┴──────┬──────┴───────────┴─────────────┘
                            ▼
                      ┌───────────┐           ┌───────────┐
                      │ GuardDuty │──findings─►│ Detective │ (investigate)
                      └─────┬─────┘           └───────────┘
   ┌──────────┐             │       ┌───────┐       ┌────────┐
   │Inspector │──findings──►│◄──────│ Macie │       │ Config │
   └──────────┘             ▼       └───────┘       └───┬────┘
                      ┌──────────────┐  control checks  │
                      │ Security Hub │◄─────────────────┘
                      └──────┬───────┘
                             │ every finding is also an event
                             ▼
                      ┌─────────────┐     ┌─────────┐
                      │ EventBridge │────►│ Lambda  │ auto-remediate
                      └─────────────┘     ├─────────┤
                                          │  SNS    │ page a human
                                          ├─────────┤
                                          │ SSM     │ Automation runbook
                                          └─────────┘
```

All of these are **regional**. A detector enabled in `us-east-1` sees nothing in `eu-west-1`. Attackers know this: crypto-mining in an unused Region is a classic. Enable GuardDuty in every Region you have not blocked with an SCP (Senior chapter 02).

### 1.2 Amazon GuardDuty

GuardDuty is a managed threat-detection service. You turn it on; AWS reads the logs directly from its own pipelines. **You do not have to enable VPC Flow Logs, DNS query logging or a CloudTrail trail for GuardDuty to see them**; it consumes independent copies. That is also why it costs money: you pay per volume of events analyzed (check current pricing; there is a 30-day free trial per Region).

**Foundational data sources** (always on once GuardDuty is enabled):

- CloudTrail management events.
- VPC Flow Logs (for EC2 network traffic).
- Route 53 Resolver DNS query logs (only when instances use the AWS DNS resolver).

**Protection plans** (optional, priced separately, enabled per feature):

| Plan | What it adds | Enable when |
|---|---|---|
| **S3 Protection** | CloudTrail S3 data events: suspicious `GetObject`, `ListObjects` from unusual places | You keep anything valuable in S3 (almost always) |
| **EKS Protection** | Kubernetes audit logs | You run EKS |
| **Runtime Monitoring** | A security agent on EKS nodes, ECS (including Fargate) and EC2 sees processes, file access, network connections | Containers or instances where host-level visibility matters |
| **Malware Protection for EC2** | Agentless scan of EBS volumes when a finding suggests malware | EC2 workloads |
| **Malware Protection for S3** | Scans newly uploaded objects in chosen buckets | Buckets that accept user uploads |
| **RDS Protection** | Anomalous login activity on Aurora (and supported RDS engines) | Aurora/RDS databases |
| **Lambda Protection** | Network activity logs from Lambda functions | Lambda-heavy workloads |

GuardDuty also correlates multiple signals into **attack sequence** findings (Extended Threat Detection), for example credential discovery followed by privilege escalation followed by data exfiltration. These carry the **Critical** severity.

**Reading a finding type.** Every finding type follows one grammar:

```
ThreatPurpose : ResourceTypeAffected / ThreatFamilyName . DetectionMechanism ! Artifact

UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS
│                  │       │                               │
│                  │       │                               └─ mechanism: creds used outside AWS
│                  │       └─ family: instance role credentials stolen
│                  └─ resource: an IAM identity
└─ purpose: unauthorized access
```

| Finding type | What it usually means | First response |
|---|---|---|
| `Recon:EC2/PortProbeUnprotectedPort` | Internet scanners hit an open port | Close the port; usually noise if the port must be public |
| `UnauthorizedAccess:EC2/SSHBruteForce` | Password guessing against SSH | Close 22, use Session Manager (Chapter 14) |
| `CryptoCurrency:EC2/BitcoinTool.B!DNS` | The instance resolves mining pool domains | Isolate the instance, snapshot, investigate |
| `Backdoor:EC2/C&CActivity.B` | Instance talks to a known command-and-control server | Isolate immediately |
| `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` | Instance role credentials used from an outside IP (often via SSRF) | Revoke role sessions, enforce IMDSv2 |
| `Policy:S3/BucketBlockPublicAccessDisabled` | Someone turned off Block Public Access | Verify intent, revert |
| `Discovery:S3/MaliciousIPCaller` | Known bad IP is listing your S3 | Check bucket policies, block the principal |
| `Trojan:EC2/DNSDataExfiltration` | Data hidden in DNS queries | Isolate; review DNS Firewall |

**Severity scale:** Low (1.0-3.9), Medium (4.0-6.9), High (7.0-8.9), Critical (9.0-10.0). Base automation on severity bands, not on individual types, so new types are covered automatically.

**Trusted IP lists and threat lists.** You can upload your own known-good IP list (findings from those IPs are suppressed) and your own threat-intel list. **Suppression rules** auto-archive findings that match a filter, for example port probes on a public web server. Suppress noise narrowly; never suppress a whole finding family.

**Multi-account.** In an Organization, designate a **delegated administrator** account (usually a security tooling account) that auto-enables GuardDuty for every new member account and sees all findings. Do the same for Security Hub, Inspector, Macie and Detective.

### 1.3 AWS Security Hub

Security Hub has two jobs:

1. **Posture management (CSPM):** it runs **controls**, automated checks against **standards**, mostly implemented as AWS Config rules it manages for you. **Security Hub controls need AWS Config recording turned on** in each account and Region.
2. **Aggregation:** it ingests findings from GuardDuty, Inspector, Macie, Config, IAM Access Analyzer, Firewall Manager and dozens of third-party tools, normalizes them to the **AWS Security Finding Format (ASFF)**, and gives you one place to triage.

> Naming note: in 2025 AWS introduced a broader, re-designed Security Hub experience and began calling the original posture-management capability **Security Hub CSPM**. The CLI namespace remains `aws securityhub`. Check the current console naming when you read this.

| Standard | What it is | Use it for |
|---|---|---|
| **AWS Foundational Security Best Practices (FSBP)** | AWS's own control set across many services | The default; enable it everywhere |
| **CIS AWS Foundations Benchmark** (several versions) | Industry benchmark, focused on IAM, logging, monitoring, networking | Auditors who ask for "CIS" |
| **PCI DSS** | Card-payment requirements | Cardholder-data environments |
| **NIST SP 800-53 Rev. 5** | US federal control catalog | Government and regulated work |
| **AWS Resource Tagging Standard** | Checks required tags | Cost allocation hygiene |

Each control produces a `PASSED`/`FAILED` result per resource, and Security Hub computes a **security score** per standard. Important features:

- **Cross-Region aggregation:** pick a home Region; findings from linked Regions are replicated there. One view, but you still must enable Security Hub (and Config) in each Region.
- **Central configuration:** from the delegated admin, create **configuration policies** that enable standards and disable specific controls for whole OUs.
- **Automation rules:** change findings on ingestion, for example raise severity for anything tagged `env=prod` or suppress a control for a sandbox account.
- **Workflow status:** `NEW` → `NOTIFIED` → `RESOLVED` or `SUPPRESSED`. Track this like tickets.

**When NOT to rely on it:** Security Hub is a dashboard and a router. It does not stop anything. A 40% score with no owner for each failed control is theater. Disable controls that do not apply (with a documented reason) instead of letting them rot as noise.

### 1.4 Amazon Inspector

Inspector continuously scans for software vulnerabilities (CVEs) and unintended network exposure. It rescans automatically when a new CVE is published, so a clean image today can produce findings tomorrow without any change on your side.

| Resource | How it scans | Notes |
|---|---|---|
| **EC2** | Agent-based through the SSM Agent (instance must be a managed instance, Chapter 14), or agentless via EBS snapshots in hybrid mode | Also network reachability findings (open path from the internet to a port) |
| **ECR** | Enhanced scanning replaces ECR basic scanning: scan on push plus continuous rescans for a configurable duration | OS packages and language packages (pip, npm, Maven, Go...) |
| **Lambda (standard)** | Scans function package dependencies | |
| **Lambda (code scanning)** | Static analysis of your own function code for issues like injection or hardcoded secrets | Separate feature |

Each finding gets an **Inspector score** that adjusts the base CVSS for your environment (for example, lower if the instance has no network path from the internet). Inspector can also export **SBOMs** (software bills of materials) and run **CIS benchmark** assessments on EC2 operating systems.

**ECR basic vs enhanced.** Basic scanning (free, on push, OS packages only) is a configuration on the ECR registry. Turning on Inspector ECR scanning switches the registry to enhanced. Do not plan on running both for the same repository.

### 1.5 AWS Config

Config is the configuration **flight recorder**. The **configuration recorder** captures a **configuration item** each time a supported resource changes, and the **delivery channel** writes snapshots and history to S3 (and optionally SNS).

```
 resource change ──► configuration recorder ──► configuration item (CI)
                                                     │
                       ┌─────────────────────────────┼─────────────────────┐
                       ▼                             ▼                     ▼
                 config rules evaluate       delivery channel        resource timeline
                 COMPLIANT / NON_COMPLIANT    S3 bucket (+ SNS)      "who changed what, when"
                       │                                             (links to CloudTrail)
                       ▼
                 remediation (SSM Automation document)
```

**Rules:**

| Kind | Trigger | Example |
|---|---|---|
| **Managed rules** (hundreds, AWS-maintained) | Configuration change or periodic | `S3_BUCKET_VERSIONING_ENABLED`, `INCOMING_SSH_DISABLED`, `ENCRYPTED_VOLUMES`, `IAM_ROOT_ACCESS_KEY_CHECK` |
| **Custom Lambda rules** | Your Lambda returns the evaluation | "Every RDS instance must have tag `data-class`" |
| **Custom Guard rules** | A CloudFormation Guard policy evaluated by Config, no Lambda needed | Simple attribute checks |
| **Proactive mode** (some managed rules) | Evaluate a resource definition **before** it is deployed | Shift-left checks in a pipeline |

**Conformance packs** bundle rules and remediation actions into one YAML template you deploy as a unit, to an account or a whole Organization. AWS publishes sample packs (for example "Operational Best Practices for CIS", "for PCI DSS"). Conformance packs are the Config-native way to say "this account must follow this policy set".

**Remediation** uses Systems Manager **Automation documents** (Chapter 14). It can be manual (a button) or automatic with retries. Automatic remediation is powerful and dangerous: a rule that "fixes" a resource someone needs will fight them forever. Start manual, then go automatic for controls nobody has a legitimate reason to break (public buckets, unencrypted volumes in prod).

**Aggregators** collect compliance data from many accounts and Regions into one view. **Advanced queries** let you search current configuration with SQL-like syntax ("all EBS volumes not attached").

**Cost model.** Config charges per configuration item recorded and per rule evaluation (check current pricing). Busy resources (for example, network interfaces in an autoscaling fleet) can generate a lot of items. Use **periodic recording** or exclude noisy resource types for non-production accounts.

### 1.6 Automating response with EventBridge

Every GuardDuty, Security Hub, Inspector, Config and Macie finding is also an EventBridge event on the default bus. That makes response a routing problem:

```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": { "severity": [{ "numeric": [">=", 7] }] }
}
```

| Pattern | Target | Use |
|---|---|---|
| GuardDuty severity >= 7 | SNS topic → pager/chat | Humans look at high findings quickly |
| `Recon:EC2/*` on tagged dev instances | Nothing (suppression rule instead) | Noise reduction |
| `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration*` | Lambda: attach a deny-all policy with `aws:TokenIssueTime` condition to the role | Revoke stolen sessions |
| `CryptoCurrency:EC2/*` | Step Functions: tag, swap SG to an isolation SG, snapshot EBS, notify | Containment playbook |
| Security Hub `Findings - Imported` with `SeverityLabel=CRITICAL` | Ticketing system | Workflow tracking |

**Design rules for auto-response:**

- **Contain, don't destroy.** Isolate an instance (empty security group, remove from target group) and snapshot it; never terminate. You need the evidence (Senior chapter 10).
- **Idempotent and logged.** The same finding can arrive more than once (GuardDuty updates findings on repeat occurrence).
- **Least privilege for the responder.** The remediation Lambda can modify security groups; it should not be able to delete them.
- **Human in the loop for production** until a playbook has run correctly many times.

GuardDuty's `--finding-publishing-frequency` controls how often **updates to existing findings** are sent (15 minutes, 1 hour, 6 hours). New findings are published within about five minutes regardless.

### 1.7 Amazon Detective (introduction)

Detective builds a **behavior graph** from CloudTrail, VPC Flow Logs, EKS audit logs and GuardDuty findings, keeping up to a year of history. From a GuardDuty finding you pivot to "what else did this IP do?", "what did this role do in the hours before?", "is this API call volume normal for this user?". It has no rules and raises no alerts of its own; it speeds up investigation. GuardDuty must be enabled first. Enable it in the security account when you have analysts who will use it; it is wasted money in a sandbox.

### 1.8 Amazon Macie

Macie discovers **sensitive data in S3** (names, credit card numbers, credentials, national IDs, custom regex or keyword identifiers) and evaluates **bucket security** (public, unencrypted, shared outside the account).

- **Automated sensitive data discovery:** samples objects across all buckets continuously and builds a sensitivity score per bucket. Cost-controlled sampling.
- **Classification jobs:** you choose buckets and run a one-time or scheduled full scan. Priced per GB inspected (check current pricing); scoping is how you control cost.
- **Findings:** policy findings (`Policy:IAMUser/S3BucketPublic`) and sensitive data findings (`SensitiveData:S3Object/Personal`).

Typical use: after an acquisition, find which of 3,000 inherited buckets actually contain customer PII, and prioritize those for encryption, access review and lifecycle deletion.

### 1.9 Trade-offs and failure modes

| Trap | Effect | Fix |
|---|---|---|
| Enabled in one Region only | Attacks in other Regions go unseen | Enable everywhere or deny unused Regions with SCPs |
| Findings with no owner or route | Alert graveyard; real incidents missed | EventBridge routes by severity; a named owner per account |
| Config recorder off | Security Hub controls show no data or "NO_DATA" | Enable Config (at least the resource types the controls need) |
| Automatic remediation everywhere | Production changes fought by a bot | Manual first; automatic only for "never legitimate" states |
| Everything enabled in every sandbox | Bills that exceed the workload | Tier your accounts: full in prod, foundational in dev |
| Suppressing by type broadly | Missing the one real event | Suppress on type **plus** resource tag or IP |

---

## 2. Real-world scenario

### "Ledgerline" and the stolen instance credentials

**The company:** Ledgerline, a 120-person fintech, runs 14 AWS accounts. Each team "had security tools on" but nobody could say where.

**The incident:** a Friday-night GuardDuty finding `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` (severity 8) sat unread for 61 hours. An SSRF bug in a reporting service let an attacker read the instance role's credentials from IMDSv1. The role could read a bucket of 2.1 million customer statements. CloudTrail later showed 38,000 `GetObject` calls from a hosting provider IP.

**What the review found:**

- GuardDuty was on in only 3 of 14 accounts and only in `us-east-1`.
- Findings went nowhere: no EventBridge rule, no Security Hub.
- Inspector was off; the reporting service's image had a known SSRF-related library CVE for 4 months.
- Config was off, so nobody could prove when IMDSv1 had been re-enabled.

**The solution:**

| Gap | Change | Service |
|---|---|---|
| Partial coverage | Delegated admin in the security account; auto-enable for all accounts and Regions | GuardDuty, Security Hub, Inspector |
| Unread findings | EventBridge rule: severity >= 7 → SNS → on-call pager, 15-minute response target | EventBridge, SNS |
| Stolen sessions | Lambda playbook: attaches an inline deny with `aws:TokenIssueTime` older than now to the role | Lambda |
| IMDSv1 drift | Config rule `EC2_IMDSV2_CHECK` with automatic remediation | Config, SSM Automation |
| Vulnerable images | Inspector ECR enhanced scanning; pipeline fails on CRITICAL | Inspector, CodePipeline |
| "Which buckets hold statements?" | Macie automated discovery; 9 sensitive buckets reclassified | Macie |

**Outcome:** a red-team exercise three months later triggered the same finding type. The page went out in 4 minutes, the playbook revoked sessions in under 1 minute, and the attacker's stolen credentials made zero successful data calls. Monthly cost of the detection stack across 14 accounts: about 1.5% of the AWS bill.

**Lesson:** detection that nobody receives is not detection. Coverage (all accounts, all Regions) plus routing (EventBridge to a human or a playbook) matters more than which features are switched on.

---

## 3. Commands

All commands run in `us-east-1`. Replace `123456789012` with your account ID.

### 3.1 GuardDuty: enable, sample findings, query

```bash
aws guardduty create-detector \
  --enable \
  --finding-publishing-frequency FIFTEEN_MINUTES
```

- `--enable`: start the detector immediately.
- `--finding-publishing-frequency`: how often **updated** findings are re-exported (`FIFTEEN_MINUTES`, `ONE_HOUR`, `SIX_HOURS`).
- Returns `{"DetectorId": "12abc34d567e8fa901bc2d34e56789f0"}`. There is one detector per account per Region.

```bash
DETECTOR=$(aws guardduty list-detectors --query "DetectorIds[0]" --output text)

aws guardduty update-detector --detector-id "$DETECTOR" \
  --features '[{"Name":"S3_DATA_EVENTS","Status":"ENABLED"}]'

aws guardduty get-detector --detector-id "$DETECTOR" \
  --query "Features[].[Name,Status]" --output table
```

- `--features`: switch protection plans on or off. Other names include `EKS_AUDIT_LOGS`, `EBS_MALWARE_PROTECTION`, `RDS_LOGIN_EVENTS`, `LAMBDA_NETWORK_LOGS`, `RUNTIME_MONITORING`.

```bash
aws guardduty create-sample-findings --detector-id "$DETECTOR" \
  --finding-types "Recon:EC2/PortProbeUnprotectedPort" "CryptoCurrency:EC2/BitcoinTool.B!DNS"
```

- Generates fake findings (title prefixed with `[SAMPLE]`) so you can test routing without an attack.

```bash
aws guardduty list-findings --detector-id "$DETECTOR" \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}'

aws guardduty get-findings --detector-id "$DETECTOR" \
  --finding-ids <finding-id> \
  --query "Findings[].[Type,Severity,Resource.ResourceType,Title]" --output table
```

- `--finding-criteria`: a filter; `Gte` means greater than or equal. Other useful keys: `type`, `resource.instanceDetails.instanceId`, `service.archived`.

```bash
aws guardduty create-filter --detector-id "$DETECTOR" \
  --name suppress-probes-on-public-web --action ARCHIVE --rank 1 \
  --finding-criteria '{"Criterion":{"type":{"Eq":["Recon:EC2/PortProbeUnprotectedPort"]},"resource.instanceDetails.tags.value":{"Eq":["public-web"]}}}'
```

- `--action ARCHIVE` makes this a **suppression rule**: matching findings are archived on arrival. `--rank` orders filters.

### 3.2 Security Hub: enable, standards, findings, aggregation

```bash
aws securityhub enable-security-hub --enable-default-standards
```

- `--enable-default-standards`: subscribes to the default standards (FSBP and CIS). Use `--no-enable-default-standards` to choose yourself.

```bash
aws securityhub describe-standards --query "Standards[].[Name,StandardsArn]" --output table
aws securityhub get-enabled-standards \
  --query "StandardsSubscriptions[].[StandardsArn,StandardsStatus]" --output table

aws securityhub batch-enable-standards --standards-subscription-requests \
  StandardsArn=arn:aws:securityhub:us-east-1::standards/aws-foundational-security-best-practices/v/1.0.0
```

- `describe-standards`: lists every available standard and its ARN (use these exact ARNs rather than typing them from memory).

```bash
aws securityhub get-findings --max-items 10 --filters '{
  "SeverityLabel": [{"Value":"CRITICAL","Comparison":"EQUALS"},{"Value":"HIGH","Comparison":"EQUALS"}],
  "RecordState":   [{"Value":"ACTIVE","Comparison":"EQUALS"}],
  "WorkflowStatus":[{"Value":"NEW","Comparison":"EQUALS"}]
}' --query "Findings[].[ProductName,Severity.Label,Title]" --output table
```

- Multiple values in one filter key are OR-ed; different keys are AND-ed.

```bash
aws securityhub create-finding-aggregator --region-linking-mode ALL_REGIONS
```

- Run in the home Region. Other modes: `ALL_REGIONS_EXCEPT_SPECIFIED`, `SPECIFIED_REGIONS` (with `--regions`).

### 3.3 Inspector

```bash
aws inspector2 enable --resource-types EC2 ECR LAMBDA

aws inspector2 batch-get-account-status \
  --query "accounts[].resourceState" --output json

aws inspector2 list-coverage \
  --query "coveredResources[].[resourceType,resourceId,scanStatus.statusCode]" --output table

aws inspector2 list-findings --max-results 20 --filter-criteria '{
  "severity":[{"comparison":"EQUALS","value":"CRITICAL"}],
  "findingStatus":[{"comparison":"EQUALS","value":"ACTIVE"}]
}' --query "findings[].[severity,title,resources[0].id]" --output table
```

- `--resource-types`: `EC2`, `ECR`, `LAMBDA` (dependency scanning) and `LAMBDA_CODE` (code scanning).
- `list-coverage`: shows what is actually scanned. An EC2 instance that is not an SSM managed instance shows as not covered in agent-based mode.

### 3.4 AWS Config: recorder, rules, remediation, conformance packs

```bash
aws iam create-service-linked-role --aws-service-name config.amazonaws.com

aws configservice put-configuration-recorder \
  --configuration-recorder name=default,roleARN=arn:aws:iam::123456789012:role/aws-service-role/config.amazonaws.com/AWSServiceRoleForConfig \
  --recording-group allSupported=true,includeGlobalResourceTypes=false

aws configservice put-delivery-channel \
  --delivery-channel name=default,s3BucketName=lab11-config-123456789012

aws configservice start-configuration-recorder --configuration-recorder-name default
```

- The service-linked role gives Config read access to your resources. (`create-service-linked-role` errors harmlessly if it already exists.)
- `allSupported=true`: record every supported resource type. `includeGlobalResourceTypes=false`: record IAM only in one Region to avoid duplicates.
- The delivery bucket needs a bucket policy that lets `config.amazonaws.com` write; the lab gives it.

```bash
aws configservice put-config-rule --config-rule '{
  "ConfigRuleName": "s3-versioning-enabled",
  "Source": {"Owner": "AWS", "SourceIdentifier": "S3_BUCKET_VERSIONING_ENABLED"},
  "Scope": {"ComplianceResourceTypes": ["AWS::S3::Bucket"]}
}'

aws configservice start-config-rules-evaluation --config-rule-names s3-versioning-enabled

aws configservice describe-compliance-by-config-rule \
  --query "ComplianceByConfigRules[].[ConfigRuleName,Compliance.ComplianceType]" --output table

aws configservice get-compliance-details-by-config-rule \
  --config-rule-name s3-versioning-enabled --compliance-types NON_COMPLIANT \
  --query "EvaluationResults[].EvaluationResultIdentifier.EvaluationResultQualifier.ResourceId"
```

- `Owner: AWS` plus `SourceIdentifier` selects a managed rule.
- `start-config-rules-evaluation`: re-evaluate now instead of waiting for a change.

```bash
aws configservice put-remediation-configurations --remediation-configurations '[{
  "ConfigRuleName": "s3-versioning-enabled",
  "TargetType": "SSM_DOCUMENT",
  "TargetId": "AWS-ConfigureS3BucketVersioning",
  "Parameters": {
    "BucketName":           {"ResourceValue": {"Value": "RESOURCE_ID"}},
    "VersioningState":      {"StaticValue":   {"Values": ["Enabled"]}},
    "AutomationAssumeRole": {"StaticValue":   {"Values": ["arn:aws:iam::123456789012:role/lab11-remediation"]}}
  },
  "Automatic": true,
  "MaximumAutomaticAttempts": 3,
  "RetryAttemptSeconds": 60
}]'
```

- `TargetId`: an SSM Automation document. `RESOURCE_ID` passes the noncompliant bucket's name.
- `AutomationAssumeRole`: the role the runbook uses; it needs `s3:PutBucketVersioning`.
- `Automatic: true`: remediate without a human. Set `false` to get a "Remediate" button instead.

```bash
aws configservice put-conformance-pack --conformance-pack-name lab11-pack \
  --template-body file://pack.yaml
aws configservice describe-conformance-pack-compliance --conformance-pack-name lab11-pack
```

A conformance pack template is CloudFormation-style YAML containing `AWS::Config::ConfigRule` (and optionally remediation) resources.

### 3.5 Route findings with EventBridge

```bash
aws events put-rule --name lab11-guardduty-high \
  --event-pattern '{"source":["aws.guardduty"],"detail-type":["GuardDuty Finding"],"detail":{"severity":[{"numeric":[">=",7]}]}}'

aws events put-targets --rule lab11-guardduty-high \
  --targets Id=sns,Arn=arn:aws:sns:us-east-1:123456789012:lab11-security-alerts
```

- `numeric` matching filters on the severity value. The SNS topic policy must allow `events.amazonaws.com` to publish (lab step 5).

### 3.6 Detective and Macie

```bash
aws detective create-graph                     # returns GraphArn
aws detective list-graphs

aws macie2 enable-macie
aws macie2 create-classification-job --job-type ONE_TIME --name lab11-scan \
  --s3-job-definition '{"bucketDefinitions":[{"accountId":"123456789012","buckets":["lab11-pii-123456789012"]}]}'
aws macie2 list-findings
aws macie2 get-findings --finding-ids <id> --query "findings[].[type,severity.description,resourcesAffected.s3Object.key]"
```

### 3.7 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws guardduty create-detector` / `update-detector` / `delete-detector` | Enable, configure plans, disable GuardDuty |
| `aws guardduty create-sample-findings` | Test routing with fake findings |
| `aws guardduty list-findings` / `get-findings` / `create-filter` | Query findings, suppression rules |
| `aws securityhub enable-security-hub` / `batch-enable-standards` | Turn on Security Hub and standards |
| `aws securityhub get-findings` / `create-finding-aggregator` | Triage and cross-Region aggregation |
| `aws inspector2 enable` / `list-coverage` / `list-findings` | Vulnerability scanning |
| `aws configservice put-configuration-recorder` / `put-delivery-channel` / `start-configuration-recorder` | Turn on Config |
| `aws configservice put-config-rule` / `describe-compliance-by-config-rule` | Rules and compliance |
| `aws configservice put-remediation-configurations` / `put-conformance-pack` | Remediation and packs |
| `aws events put-rule` / `put-targets` | Route findings |
| `aws detective create-graph` / `aws macie2 enable-macie` / `create-classification-job` | Investigation and sensitive data |

---

## 4. Hands-on lab

**Goal:** enable the detection stack in one Region, send high-severity GuardDuty findings to your email, and auto-remediate a noncompliant S3 bucket with Config.

**Cost:** GuardDuty, Security Hub, Inspector and Macie offer 30-day free trials per Region for new enablements (check current terms). Config charges per item and evaluation; this lab costs cents. Disable everything in section 5 the same day.

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

1. **GuardDuty.** Run section 3.1 to create the detector and enable S3 Protection. Save `$DETECTOR`.
2. **Security Hub.** `aws securityhub enable-security-hub --enable-default-standards`. Run `get-enabled-standards` and note the two ARNs.
3. **Config bucket and recorder.**

   ```bash
   CFG_BUCKET=lab11-config-$ACCOUNT_ID
   aws s3api create-bucket --bucket $CFG_BUCKET
   cat > config-bucket-policy.json <<EOF
   {"Version":"2012-10-17","Statement":[
    {"Sid":"AclCheck","Effect":"Allow","Principal":{"Service":"config.amazonaws.com"},
     "Action":"s3:GetBucketAcl","Resource":"arn:aws:s3:::$CFG_BUCKET",
     "Condition":{"StringEquals":{"AWS:SourceAccount":"$ACCOUNT_ID"}}},
    {"Sid":"Write","Effect":"Allow","Principal":{"Service":"config.amazonaws.com"},
     "Action":"s3:PutObject","Resource":"arn:aws:s3:::$CFG_BUCKET/AWSLogs/$ACCOUNT_ID/Config/*",
     "Condition":{"StringEquals":{"s3:x-amz-acl":"bucket-owner-full-control","AWS:SourceAccount":"$ACCOUNT_ID"}}}]}
   EOF
   aws s3api put-bucket-policy --bucket $CFG_BUCKET --policy file://config-bucket-policy.json
   ```

   Then run the four Config commands in section 3.4 (service-linked role, recorder, delivery channel, start).
4. **Inspector.** `aws inspector2 enable --resource-types ECR LAMBDA`. If you have any Lambda functions or ECR images, check `list-coverage` after 15 minutes.
5. **Alert route.**

   ```bash
   TOPIC=$(aws sns create-topic --name lab11-security-alerts --query TopicArn --output text)
   aws sns subscribe --topic-arn $TOPIC --protocol email --notification-endpoint you@example.com
   aws sns set-topic-attributes --topic-arn $TOPIC --attribute-name Policy --attribute-value "{
     \"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",
     \"Principal\":{\"Service\":\"events.amazonaws.com\"},\"Action\":\"sns:Publish\",
     \"Resource\":\"$TOPIC\"}]}"
   ```

   Confirm the subscription email, then create the rule and target from section 3.5 using `$TOPIC`.
6. **Test the route.** Run `create-sample-findings` with `CryptoCurrency:EC2/BitcoinTool.B!DNS` (severity High). Within a few minutes an email with the raw JSON event arrives. Find `detail.type` and `detail.severity` in it.
7. **Remediation role.**

   ```bash
   aws iam create-role --role-name lab11-remediation --assume-role-policy-document '{
     "Version":"2012-10-17","Statement":[{"Effect":"Allow",
     "Principal":{"Service":"ssm.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
   aws iam put-role-policy --role-name lab11-remediation --policy-name versioning \
     --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
     "Action":["s3:PutBucketVersioning","s3:GetBucketVersioning"],"Resource":"arn:aws:s3:::lab11-*"}]}'
   ```

8. **Noncompliant bucket.** `aws s3api create-bucket --bucket lab11-unversioned-$ACCOUNT_ID`. Create the Config rule and the remediation configuration from section 3.4 (use your account ID in the role ARN). Then run `start-config-rules-evaluation`.
9. **Watch it fix itself.** After a few minutes:

   ```bash
   aws s3api get-bucket-versioning --bucket lab11-unversioned-$ACCOUNT_ID   # "Status": "Enabled"
   aws configservice describe-remediation-execution-status --config-rule-name s3-versioning-enabled
   ```

10. **Look at the timeline.** In the Config console, open the bucket's **Resource timeline** and see the configuration change with its CloudTrail link.
11. **Security Hub view.** After an hour or so, run the `get-findings` query in section 3.2 and find the GuardDuty sample finding and FSBP control failures side by side.
12. *(Optional)* Upload a CSV of fake names and card-number-shaped test data to a `lab11-pii-$ACCOUNT_ID` bucket and run the Macie job in section 3.6. Macie charges per GB scanned; keep it to a few KB.

## 5. Cleanup

Disable in this order (rules and remediation before the recorder; aggregator before Security Hub):

```bash
aws configservice delete-remediation-configuration --config-rule-name s3-versioning-enabled
aws configservice delete-config-rule --config-rule-name s3-versioning-enabled
aws configservice delete-conformance-pack --conformance-pack-name lab11-pack 2>/dev/null
aws configservice stop-configuration-recorder --configuration-recorder-name default
aws configservice delete-delivery-channel --delivery-channel-name default
aws configservice delete-configuration-recorder --configuration-recorder-name default

aws events remove-targets --rule lab11-guardduty-high --ids sns
aws events delete-rule --name lab11-guardduty-high
aws sns delete-topic --topic-arn $TOPIC

aws guardduty delete-detector --detector-id "$DETECTOR"

AGG=$(aws securityhub list-finding-aggregators --query "FindingAggregators[0].FindingAggregatorArn" --output text)
[ "$AGG" != "None" ] && aws securityhub delete-finding-aggregator --finding-aggregator-arn "$AGG"
aws securityhub disable-security-hub

aws inspector2 disable --resource-types EC2 ECR LAMBDA
aws macie2 disable-macie 2>/dev/null
GRAPH=$(aws detective list-graphs --query "GraphList[0].Arn" --output text)
[ "$GRAPH" != "None" ] && aws detective delete-graph --graph-arn "$GRAPH"

aws iam delete-role-policy --role-name lab11-remediation --policy-name versioning
aws iam delete-role --role-name lab11-remediation

for B in lab11-unversioned-$ACCOUNT_ID lab11-config-$ACCOUNT_ID lab11-pii-$ACCOUNT_ID; do
  aws s3 rm s3://$B --recursive 2>/dev/null
  aws s3api delete-objects --bucket $B --delete "$(aws s3api list-object-versions --bucket $B \
    --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json)" 2>/dev/null
  aws s3api delete-bucket --bucket $B 2>/dev/null
done
```

- The unversioned bucket became versioned during the lab, so delete object versions before the bucket.
- **Cost warning:** if you keep any of these services on after the free trial, they bill continuously. In a real account you usually *should* keep GuardDuty and Security Hub on; in a personal lab account, decide deliberately.

## 6. Common mistakes

- **Enabling GuardDuty in one Region.** Mining in `ap-southeast-3` goes unnoticed. Enable all Regions or block unused ones.
- **Enabling Security Hub without Config.** Controls report no data; the score is meaningless.
- **Thinking GuardDuty prevents attacks.** It detects. Prevention is IAM, SCPs, security groups, WAF (Chapter 12).
- **Auto-remediating by terminating instances.** You destroy the forensic evidence. Isolate and snapshot instead.
- **Suppressing a whole finding family** because one public server is noisy. Scope suppression rules with tags or IPs.
- **Recording every resource type in every dev account.** Config bills per configuration item; autoscaling churn adds up.
- **Running ECR basic and Inspector enhanced scanning and expecting both.** Enhanced replaces basic on that registry.
- **Leaving Macie classification jobs unscoped.** A full scan of a petabyte data lake is an expensive surprise.

## 7. Review questions

1. Which service answers "is this EC2 instance talking to a crypto-mining pool?" and which answers "does this instance have a vulnerable OpenSSL package?"
2. You enable Security Hub and the FSBP standard, but every control shows no data after 24 hours. What is the most likely cause?
3. Decode `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`. What preventive control most often stops it?
4. *Scenario:* a security team wants any S3 bucket that becomes public to be made private again within minutes, across 40 accounts, with an audit record. Which combination of services do you use?
5. *Scenario:* an EC2 instance generates a `CryptoCurrency:EC2/BitcoinTool.B!DNS` finding at 03:00. Design an automated response that preserves evidence.
6. Must you enable VPC Flow Logs for GuardDuty to analyze network traffic? Why or why not?
7. What is the difference between a Config rule, a conformance pack and a Security Hub standard?
8. *Scenario:* after an acquisition you inherit 2,500 buckets and must find which contain passport numbers, without scanning everything at full cost. Which service and which feature?

<details>
<summary>Answers</summary>

1. GuardDuty (behavioral threat detection from DNS and network logs). Inspector (CVE scanning).
2. AWS Config is not recording in that account/Region. Security Hub controls are built on Config rules.
3. Purpose: unauthorized access; resource: an IAM identity; family: credentials issued to an EC2 instance role were exfiltrated; mechanism: used from outside AWS. Requiring IMDSv2 (plus fixing SSRF bugs) is the main preventive control; respond by revoking the role's sessions.
4. AWS Config managed rule (for example `S3_BUCKET_LEVEL_PUBLIC_ACCESS_PROHIBITED`) with automatic remediation through an SSM Automation document, deployed to all accounts with an organization conformance pack; CloudTrail and the Config timeline provide the audit record. Prevention: account-level S3 Block Public Access and an SCP.
5. EventBridge rule on `aws.guardduty` with `type` prefix `CryptoCurrency:EC2/` → Step Functions or Lambda that tags the instance, replaces its security groups with an isolation group that allows nothing, removes it from target groups and Auto Scaling, snapshots its EBS volumes, and notifies SNS. Never terminate before evidence is captured.
6. No. GuardDuty reads an independent stream of flow logs, DNS logs and CloudTrail management events directly.
7. A Config rule evaluates resources against one condition. A conformance pack is a deployable bundle of Config rules and remediations. A Security Hub standard is a set of Security Hub controls (mostly backed by Config rules) with a score and normalized findings.
8. Amazon Macie: automated sensitive data discovery (sampling) to rank buckets, then targeted classification jobs with a custom data identifier on the high-scoring ones.

</details>

## Key takeaways

- GuardDuty detects behavior, Inspector finds vulnerabilities, Config records and judges configuration, Security Hub aggregates and scores, Detective investigates, Macie finds sensitive data.
- Coverage is everything: every account, every Region, through delegated administrators.
- Findings are EventBridge events; route them by severity to people or to containment playbooks.
- Security Hub controls require AWS Config recording.
- Contain, snapshot and notify; never destroy evidence in an automated response.
- Each service has a cost model you must understand before enabling it everywhere.

**Previous:** [Chapter 10 · Encryption with KMS](10-encryption-with-kms.md) · **Next:** [Chapter 12 · Edge Security: WAF, Shield and Network Firewall](12-edge-security-waf-shield-firewall.md)
