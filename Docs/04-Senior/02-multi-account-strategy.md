# Chapter 02 · Multi-Account Strategy: Organizations and SCPs

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Chapter 01 · The Well-Architected Framework](01-well-architected-framework.md), [Associate Chapter 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md), [Professional Chapter 11 · Threat Detection](../03-Professional/11-threat-detection.md)
> **Exam relevance:** Solutions Architect Professional (SAP-C02), Domain 1 (Design Solutions for Organizational Complexity): multi-account structure, SCPs, centralised logging and security; also Security Specialty

## Learning objectives

By the end of this chapter you can:

- Explain why an AWS account is the strongest isolation boundary, and argue for multiple accounts to a sceptical manager.
- Design an OU structure following AWS guidance: Security, Infrastructure, Workloads, Sandbox, Suspended and when to add more.
- Write service control policies (SCPs) using the deny-list strategy: region restriction, protecting CloudTrail, denying root, preventing leaving the organization.
- Explain resource control policies (RCPs) and how SCPs and RCPs together build a data perimeter.
- Use delegated administrators to keep the management account empty.
- Explain consolidated billing and its effect on discounts.
- Manage an organization from the CLI.

---

## 1. Theory

### 1.1 Why multiple accounts

An AWS account is a **hard boundary**. By default, nothing in account A can touch anything in account B: IAM, quotas, billing and most resource namespaces are per account. Inside one account, isolation depends on every IAM policy being right, forever.

| Reason | One account | Many accounts |
|---|---|---|
| **Blast radius** | A leaked admin key exposes everything | A leaked key exposes one account |
| **Security controls** | IAM conditions and tags, easy to get wrong | Account boundary plus SCPs that even admins cannot override |
| **Quotas** | Prod and a dev load test share the same Lambda concurrency and API rate limits | Each account has its own quotas |
| **Cost attribution** | Depends on perfect tagging | Account = cost centre, automatic |
| **Compliance scope** | The whole account is in PCI scope | Only the cardholder-data accounts are |
| **Autonomy** | Teams step on each other | Teams own their accounts |
| **Experimentation** | Sandbox resources next to prod | Sandbox is a separate account with a budget |

The costs of many accounts are real: cross-account networking, identity, logging and tooling become platform problems. That's why multi-account is a **platform investment** (Chapter 14), not a checkbox.

**When fewer accounts is right:** a 5-person startup with one product does fine with three or four accounts (management, prod, non-prod, maybe security). The mistake is not "too few accounts on day one"; it is never planning the split, then having to migrate a monolithic account under pressure.

### 1.2 AWS Organizations: the building blocks

```
                         Organization (o-abc123)
                                  |
                              Root (r-ab12)
        +-----------+-------------+-------------+-------------+-----------+
        |           |             |             |             |           |
    Security   Infrastructure  Workloads      Sandbox     Suspended   (Policy
       OU           OU            OU            OU            OU       Staging OU)
    +---+---+    +---+---+     +---+---+         |             |
    |       |    |       |     |       |      sandbox-*    closed /
 log-     audit network shared Prod  NonProd  accounts     quarantined
 archive         (TGW,   svcs  OU     OU                    accounts
                 DX)            |       |
                              app-a-  app-a-
                              prod    dev, test
```

| Concept | What it is |
|---|---|
| **Management account** | Creates the organization, pays the bill. **Not** restricted by SCPs. Keep it empty of workloads. |
| **Member account** | Any other account. Belongs to exactly one organization at a time. |
| **Root** | The top container. Policies attached here apply to every member account. |
| **Organizational unit (OU)** | A container for accounts and other OUs. Nesting is limited (5 levels below the root at the time of writing; check current value). |
| **Policies** | SCPs, RCPs, tag policies, backup policies, AI services opt-out, declarative policies and others, attached to the root, OUs or accounts. |
| **Feature set** | `ALL` (policies and integrations) or `CONSOLIDATED_BILLING` only. Always use `ALL`. |

### 1.3 OU design per AWS guidance

AWS's whitepaper *Organizing Your AWS Environment Using Multiple Accounts* recommends structuring OUs by **function and policy needs**, not by org chart. Org charts change every reorg; security and compliance needs change rarely.

**Foundational OUs:**

| OU | Accounts | Purpose and typical policies |
|---|---|---|
| **Security** | Log Archive, Security Tooling (Audit) | Immutable logs (org CloudTrail, Config, VPC Flow Logs); delegated admin for GuardDuty, Security Hub, Inspector, Macie. Very few humans have access. SCPs deny deleting logs. |
| **Infrastructure** | Network, Shared Services | Transit Gateway, Direct Connect, DNS, IPAM, shared CI tooling, directory services. Network team owns it. |

**Additional OUs:**

| OU | Purpose |
|---|---|
| **Workloads** | Business applications, usually split into child OUs `Prod` and `NonProd` (or `SDLC`), because prod gets stricter SCPs |
| **Sandbox** | Personal or team experimentation accounts, disconnected from the corporate network, strict budgets, broad permissions, periodic nuking |
| **Suspended** | Accounts being closed or quarantined. An SCP denies everything. |
| **Policy Staging** | Test new SCPs on test accounts before attaching them to Prod |
| **Exceptions** | Accounts that need a documented exemption from a common SCP |
| **Deployments** | CI/CD tooling accounts that deploy into workload accounts |
| **Transitional** | Accounts arriving from an acquisition, before they are brought to standard |
| **Individual Business Users** | Business teams' accounts with limited, non-workload use |

Design rules:

1. **Apply policy at the OU, not at the account.** If you find yourself attaching SCPs to individual accounts, your OUs do not match your policy needs.
2. **One account per workload per environment.** `payments-prod`, `payments-staging`, `payments-dev`. Shared "dev" accounts become a mess.
3. **Keep the tree shallow.** Two or three levels is usually enough. Deep trees make inherited policies hard to reason about.
4. **Name for function.** `Workloads/Prod` is stable; `Engineering/TeamBlue` is not.

### 1.4 Service control policies (SCPs)

An SCP is a JSON policy that sets the **maximum permissions** for principals in member accounts. It **never grants** anything. An action is allowed only if the SCPs allow it **and** an identity or resource policy grants it.

```
   SCPs (org guardrail)       RCPs (resource guardrail)
          |                            |
          v                            v
   +------------------------------------------+
   |  Identity policy ALLOWS?  Resource policy?|  -> plus permissions boundary,
   +------------------------------------------+     session policy
                     |
        Effective permission = intersection; any explicit Deny wins
```

What SCPs affect and what they do not:

| Affected | Not affected |
|---|---|
| All IAM users and roles in member accounts | The management account (any principal in it) |
| The **root user** of member accounts | Service-linked roles |
| Principals that are assumed into the account from outside | Principals outside the org accessing your resources (that is what RCPs are for) |

**Inheritance:** every account inherits SCPs from the root and every OU above it. For an action to be allowed, it must be allowed at **every level** (root, each OU, the account). A Deny at any level wins.

### 1.5 Allow-list vs deny-list strategy

When you enable SCPs, AWS attaches the managed policy `FullAWSAccess` (Allow `*` on `*`) to every node.

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Deny list** (recommended default) | Keep `FullAWSAccess`, add SCPs with explicit `Deny` statements | New services work automatically; each SCP is readable; easy to layer | Must think of what to deny |
| **Allow list** | Replace `FullAWSAccess` with SCPs that `Allow` only listed services | Tight control | Every new service needs an SCP change at every level; teams blocked constantly; easy to break things |

Most organisations use a deny list everywhere and an allow list only for very regulated OUs.

### 1.6 SCP examples (deny list)

**Region restriction.** Deny everything outside approved regions, except global services (which are served from us-east-1 and would break otherwise) and an emergency role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*", "organizations:*", "account:*", "sts:*",
        "cloudfront:*", "route53:*", "route53domains:*", "globalaccelerator:*",
        "waf:*", "wafv2:*", "shield:*", "support:*", "trustedadvisor:*",
        "budgets:*", "ce:*", "cur:*", "health:*", "pricing:*", "sso:*",
        "s3:ListAllMyBuckets", "s3:GetAccountPublic*", "s3:PutAccountPublic*",
        "ec2:DescribeRegions", "directconnect:*", "networkmanager:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["us-east-1", "us-west-2"] },
        "ArnNotLike": { "aws:PrincipalARN": "arn:aws:iam::*:role/OrgBreakGlass" }
      }
    }
  ]
}
```

- `NotAction` with `Deny`: deny every action **except** those listed. The list is of global services; take the current list from the AWS documentation example, because new global services appear.
- `aws:RequestedRegion`: the region the API call targets.
- `ArnNotLike aws:PrincipalARN`: exempts a break-glass role.

**Protect the audit trail:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectCloudTrail",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging", "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail", "cloudtrail:PutEventSelectors"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ProtectSecurityServices",
      "Effect": "Deny",
      "Action": [
        "guardduty:DeleteDetector", "guardduty:DisassociateFromMasterAccount",
        "guardduty:DisassociateFromAdministratorAccount",
        "config:StopConfigurationRecorder", "config:DeleteConfigurationRecorder",
        "securityhub:DisableSecurityHub"
      ],
      "Resource": "*"
    }
  ]
}
```

An organization trail created from the management account cannot be modified by member accounts anyway; this SCP also protects account-level trails and security services.

**Deny the root user of member accounts, and deny leaving the organization:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyRootUser",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": { "StringLike": { "aws:PrincipalArn": "arn:aws:iam::*:root" } }
    },
    {
      "Sid": "DenyLeaveOrg",
      "Effect": "Deny",
      "Action": "organizations:LeaveOrganization",
      "Resource": "*"
    }
  ]
}
```

Other common deny SCPs: deny creating IAM users and access keys (`iam:CreateUser`, `iam:CreateAccessKey`) to force Identity Center (Chapter 03); deny disabling EBS default encryption; deny modifying the network built by the platform team (`ec2:CreateInternetGateway`, `ec2:AttachInternetGateway` in workload accounts); deny everything in the Suspended OU.

**SCP limits** (check current values): a maximum number of SCPs per node (5 at the time of writing) and a maximum policy size (5,120 characters). These limits shape design: combine related statements into one policy, and use `NotAction` and wildcards carefully.

### 1.7 Resource control policies (RCPs)

SCPs limit **your principals**. They do nothing when a principal from **another** organization accesses your S3 bucket through a bucket policy that someone wrote too loosely. **RCPs** (launched late 2024) close that gap: they set the maximum permissions on **resources** in your accounts, whoever the caller is.

| | SCP | RCP |
|---|---|---|
| Limits | Principals in your accounts | Resources in your accounts |
| Covers callers from outside the org? | No | Yes |
| Services | All | A growing set; launched with S3, STS, KMS, SQS and Secrets Manager. Check the current list. |
| Default policy | `FullAWSAccess` | `RCPFullAWSAccess` |
| Statements | Allow or Deny | Deny only (custom RCPs), `Principal` must be `"*"` |
| Management account | Not affected | Resources there not affected |

**Example: S3 and KMS data perimeter.** Only principals from our organization (and AWS services acting for us) can access our buckets and keys, and only over TLS:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceOrgIdentities",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:*", "kms:*", "sqs:*", "secretsmanager:*", "sts:AssumeRole"],
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": { "aws:PrincipalOrgID": "o-abc123" },
        "BoolIfExists": { "aws:PrincipalIsAWSService": "false" }
      }
    },
    {
      "Sid": "EnforceTLS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:*"],
      "Resource": "*",
      "Condition": { "BoolIfExists": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

Senior judgment: an identity perimeter RCP breaks legitimate external access (a partner reading a shared bucket, a SaaS vendor role). Before attaching, use CloudTrail and IAM Access Analyzer to find current external access, and add documented exceptions (for example `aws:PrincipalAccount` for a named partner) or put those accounts in an Exceptions OU.

**Data perimeter in one picture:**

```
  Identity perimeter:   only trusted identities  -> SCP (our principals) + RCP (our resources)
  Resource perimeter:   only trusted resources   -> SCP with aws:ResourceOrgID
  Network perimeter:    only expected networks   -> SCP/RCP with aws:SourceVpc, aws:SourceIp,
                                                    VPC endpoint policies
```

### 1.8 Other organization policy types

| Type | What it does |
|---|---|
| Tag policies | Standardise tag keys and allowed values; report or enforce non-compliance |
| Backup policies | Deploy AWS Backup plans to accounts centrally |
| AI services opt-out | Stop AWS AI services storing your content for service improvement |
| Declarative policies | Enforce a desired configuration of a service (for example, block public access for EC2 AMIs and snapshots) that persists even as APIs change |

### 1.9 Delegated administrators

Many security and governance services can be run org-wide. By default the management account administers them, which means people need to log in to the most powerful account in the company. **Delegated administration** lets a member account (usually Security Tooling) administer the service for the whole organization.

| Service | Typical delegated admin account |
|---|---|
| GuardDuty, Security Hub, Inspector, Macie, Detective | Security Tooling |
| IAM Access Analyzer, Config (aggregator), Firewall Manager | Security Tooling |
| IAM Identity Center | A dedicated identity account or Shared Services |
| CloudFormation StackSets | Deployments or Shared Services |
| IPAM | Network |
| AWS Backup | A backup admin account |

Rule: **the management account should contain nothing but Organizations, billing, and the few things that cannot be delegated.** Every person with access to it can, in principle, detach every SCP.

### 1.10 Consolidated billing

All accounts in an organization roll up to one bill paid by the management account.

- **Volume pricing aggregates.** S3 storage tiers and data transfer tiers are calculated on combined usage across accounts.
- **Reserved Instances and Savings Plans are shared** across accounts by default. You can turn sharing off for specific accounts (for example, when a business unit buys its own commitments and wants the benefit).
- **One payment method, one invoice**, with per-account line items. Cost Explorer and the Cost and Usage Report break it down per account.
- **Free tier** applies once per organization, not per account.

### 1.11 Failure modes and how to defend the design

| Failure | What happens | Prevention |
|---|---|---|
| Workloads in the management account | SCPs do not protect them; admins there can do anything | Move them out; deny people access |
| SCP attached straight to Prod | A typo blocks production deployments org-wide | Policy Staging OU, test accounts, IaC with review |
| Region SCP without global service exemptions | IAM, CloudFront, Route 53 calls fail | Use the AWS example list; test |
| No break-glass exemption | You lock yourself out during an incident | Exempt a monitored break-glass role |
| Over-nested OUs | Nobody can tell what applies to an account | Keep 2-3 levels; document effective policies |
| RCP applied without discovery | Partner integrations break silently | Access Analyzer and CloudTrail review first |

When a manager asks "why not just one account with good IAM?", the defensible answer is: **IAM is a policy you must get right everywhere, forever; an account boundary is a default you have to deliberately open.** Combine that with the quota, cost attribution and compliance arguments and the design defends itself.

---

## 2. Real-world scenario

### "Northwind Logistics": from one account to an organization

**The company:** freight-tracking SaaS, 140 engineers, eight product teams. Everything lives in two accounts: `northwind-prod` and `northwind-dev`. Monthly bill: $410,000.

**Triggering events:**

- A load test in dev exhausted the shared Lambda concurrency quota... in the dev account, but the dev account also hosted the staging environment used for a customer demo, which failed live.
- An auditor scoping SOC 2 said the whole prod account (including internal analytics) was in scope.
- 35% of spend could not be attributed to a team.
- A former contractor's IAM user still had access keys.

**Options in the design review:**

| Option | Description | Pros | Cons |
|---|---|---|---|
| A: Stay, fix with IAM and tags | Tag-based ABAC, stricter policies, tag enforcement | No migration | Does not fix quotas or compliance scope; relies on perfect policies |
| B: Account per team | 8 accounts, one per team, all environments inside | Simple | Prod and dev still mixed; reorgs break the structure |
| C: Account per workload per environment, OUs by function | Security, Infrastructure, Workloads/Prod, Workloads/NonProd, Sandbox, Suspended, Policy Staging | Isolation, clear policies, attribution, smaller audit scope | Migration effort; needs a platform team; cross-account networking |

**Decision:** Option C, migrated in waves, with a Control Tower landing zone (Chapter 14) to vend accounts.

| Element | Design |
|---|---|
| Accounts | ~45 at launch: 2 security, 2 infrastructure, 18 prod, 18 non-prod, 5 sandbox |
| SCPs on root | Deny leaving org, protect CloudTrail/Config/GuardDuty, deny member root user |
| SCPs on Workloads | Region restriction to us-east-1 and us-west-2; deny IAM user creation; deny IGW creation outside network account |
| SCP on Sandbox | Region restriction, deny expensive instance families, deny Direct Connect/VPN |
| SCP on Suspended | Deny all |
| RCP (phase 2) | S3/KMS identity perimeter, after a 6-week Access Analyzer discovery found 3 partner integrations needing exceptions |
| Delegated admins | GuardDuty, Security Hub, Config aggregator in Security Tooling; IPAM in Network |

**Outcome after nine months:** 98% of spend attributed by account; SOC 2 scope reduced to 11 accounts; no more cross-environment quota incidents; IAM users reduced from 210 to 2 break-glass users in the management account.

**Lesson:** the structure was designed around **policy boundaries** (prod vs non-prod, security vs workloads), not around the org chart. When the company reorganised into four "tribes" the following year, not a single account moved.

---

## 3. Commands

Run these from the management account (or a delegated administrator for the parts that allow it). Organizations is a global service; the CLI sends calls to us-east-1.

### 3.1 Create or inspect the organization

```bash
aws organizations create-organization --feature-set ALL
aws organizations describe-organization
```

- `--feature-set ALL`: enables policies and service integrations. `CONSOLIDATED_BILLING` is only for special cases.
- If your account already belongs to an organization, `create-organization` fails. Never run the lab in a company account.

### 3.2 Find the root and build OUs

```bash
ROOT_ID=$(aws organizations list-roots --query "Roots[0].Id" --output text)

SEC_OU=$(aws organizations create-organizational-unit --parent-id "$ROOT_ID" \
  --name Security --query "OrganizationalUnit.Id" --output text)
INFRA_OU=$(aws organizations create-organizational-unit --parent-id "$ROOT_ID" \
  --name Infrastructure --query "OrganizationalUnit.Id" --output text)
WL_OU=$(aws organizations create-organizational-unit --parent-id "$ROOT_ID" \
  --name Workloads --query "OrganizationalUnit.Id" --output text)
SBX_OU=$(aws organizations create-organizational-unit --parent-id "$ROOT_ID" \
  --name Sandbox --query "OrganizationalUnit.Id" --output text)
SUS_OU=$(aws organizations create-organizational-unit --parent-id "$ROOT_ID" \
  --name Suspended --query "OrganizationalUnit.Id" --output text)

aws organizations list-organizational-units-for-parent --parent-id "$ROOT_ID" \
  --query "OrganizationalUnits[].[Name,Id]" --output table
```

- `--parent-id`: the root (`r-...`) or another OU (`ou-...`) for nested OUs.

### 3.3 Create a member account

```bash
aws organizations create-account \
  --email "you+sandbox-lab@example.com" \
  --account-name "sandbox-lab" \
  --role-name OrganizationAccountAccessRole \
  --iam-user-access-to-billing DENY
```

- `--email`: must be unique across all of AWS; plus-addressing works with many mail providers.
- `--role-name`: a role created in the new account that the management account can assume (admin access).
- `--iam-user-access-to-billing`: `ALLOW` or `DENY`.

Account creation is asynchronous:

```bash
aws organizations list-create-account-status --states IN_PROGRESS SUCCEEDED FAILED \
  --query "CreateAccountStatuses[].[AccountName,State,AccountId,FailureReason]" --output table
```

### 3.4 Move the account into an OU

```bash
aws organizations move-account \
  --account-id 111122223333 \
  --source-parent-id "$ROOT_ID" \
  --destination-parent-id "$SBX_OU"
```

### 3.5 Enable policy types and create an SCP

```bash
aws organizations enable-policy-type --root-id "$ROOT_ID" --policy-type SERVICE_CONTROL_POLICY

aws organizations create-policy \
  --name deny-outside-regions \
  --description "Deny actions outside us-east-1 and us-west-2" \
  --type SERVICE_CONTROL_POLICY \
  --content file://scp-regions.json \
  --query "Policy.PolicySummary.Id" --output text
```

- `--type`: `SERVICE_CONTROL_POLICY`, `RESOURCE_CONTROL_POLICY`, `TAG_POLICY`, `BACKUP_POLICY`, `AISERVICES_OPT_OUT_POLICY` and others.
- `--content file://...`: the JSON document from section 1.6.

### 3.6 Attach, inspect, detach

```bash
aws organizations attach-policy --policy-id p-examplescp1 --target-id "$SBX_OU"

aws organizations list-policies-for-target --target-id "$SBX_OU" \
  --filter SERVICE_CONTROL_POLICY --query "Policies[].Name"

aws organizations list-targets-for-policy --policy-id p-examplescp1

aws organizations detach-policy --policy-id p-examplescp1 --target-id "$SBX_OU"
```

- `--target-id`: root, OU or account ID.
- `list-targets-for-policy`: answers "where is this SCP applied?" before you change it.

### 3.7 Resource control policies

```bash
aws organizations enable-policy-type --root-id "$ROOT_ID" --policy-type RESOURCE_CONTROL_POLICY

aws organizations create-policy \
  --name s3-kms-identity-perimeter \
  --description "Only org principals may access S3/KMS resources" \
  --type RESOURCE_CONTROL_POLICY \
  --content file://rcp-perimeter.json
```

Enabling RCPs attaches `RCPFullAWSAccess` to every node; you then attach your deny RCPs like SCPs.

### 3.8 Delegated administrators and trusted access

```bash
aws organizations enable-aws-service-access --service-principal access-analyzer.amazonaws.com
aws organizations register-delegated-administrator \
  --account-id 444455556666 \
  --service-principal access-analyzer.amazonaws.com

aws guardduty enable-organization-admin-account --admin-account-id 444455556666

aws organizations list-delegated-administrators \
  --query "DelegatedAdministrators[].[Id,Name]" --output table
aws organizations list-aws-service-access-for-organization
```

- `enable-aws-service-access`: lets a service create the roles it needs in member accounts ("trusted access").
- `register-delegated-administrator`: generic registration. Some services (GuardDuty, Security Hub, Macie) have their own API that you should use instead, because they do extra setup.

### 3.9 Inventory and close accounts

```bash
aws organizations list-accounts \
  --query "Accounts[].[Name,Id,Status,Email]" --output table

aws organizations list-accounts-for-parent --parent-id "$WL_OU"

aws organizations close-account --account-id 111122223333
```

- `close-account`: the account moves to `SUSPENDED` and is permanently closed after a post-closure period (90 days at the time of writing). There is a quota on how many accounts you can close in a rolling period; check current values.

### 3.10 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws organizations create-organization --feature-set ALL` | Create the organization |
| `aws organizations list-roots` | Get the root ID |
| `aws organizations create-organizational-unit` | Create an OU |
| `aws organizations create-account` / `list-create-account-status` | Vend an account |
| `aws organizations move-account` | Move an account between OUs |
| `aws organizations enable-policy-type` | Turn on SCPs, RCPs, tag policies... |
| `aws organizations create-policy` / `update-policy` / `delete-policy` | Manage policies |
| `aws organizations attach-policy` / `detach-policy` | Apply policies to targets |
| `aws organizations list-policies-for-target` / `list-targets-for-policy` | Inspect policy placement |
| `aws organizations register-delegated-administrator` | Delegate a service |
| `aws organizations enable-aws-service-access` | Trusted access for a service |
| `aws organizations close-account` | Close a member account |

---

## 4. Hands-on lab

**Goal:** build a minimal organization, apply a region-restriction SCP to a Sandbox OU, and prove it works from inside a member account.

**Cost:** Organizations, OUs and SCPs are free. The member account is free while empty. **Use a personal learning account, never a company account.** Creating a member account requires a unique email address, and closing it later has a 90-day post-closure period.

1. From your learning account (it becomes the management account), create the organization (section 3.1) unless it already is one.

2. Create the five OUs from section 3.2. Verify with `list-organizational-units-for-parent`.

3. Enable SCPs (section 3.5).

4. Save the region SCP from section 1.6 as `scp-regions.json`, but change the break-glass role name to one that does not exist yet. Create the policy and note its ID in `SCP_ID`.

5. Create a member account `sandbox-lab` (section 3.3). Poll `list-create-account-status` until it shows `SUCCEEDED`. Note the account ID in `SBX_ACCT`.

6. Move it to the Sandbox OU (section 3.4).

7. Before attaching the SCP, prove you can work in a non-approved region. Assume the access role:

   ```bash
   CREDS=$(aws sts assume-role \
     --role-arn "arn:aws:iam::${SBX_ACCT}:role/OrganizationAccountAccessRole" \
     --role-session-name scp-test --query Credentials --output json)
   export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | jq -r .AccessKeyId)
   export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | jq -r .SecretAccessKey)
   export AWS_SESSION_TOKEN=$(echo "$CREDS" | jq -r .SessionToken)
   aws sts get-caller-identity
   aws ec2 describe-vpcs --region eu-west-1 --query "Vpcs[].VpcId"
   ```

   This should succeed. Then `unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN` to return to the management account.

8. Attach the SCP to the Sandbox OU (section 3.6).

9. Assume the role again (step 7) and repeat:

   ```bash
   aws ec2 describe-vpcs --region eu-west-1      # expect AccessDenied ... with an explicit deny in a service control policy
   aws ec2 describe-vpcs --region us-east-1      # expect success
   aws iam list-roles --max-items 1              # global service: expect success
   ```

10. Unset the credentials. Create a second SCP that denies `organizations:LeaveOrganization` and attach it to the root. List all policies on the Sandbox OU and on the account and explain which apply and why (`list-policies-for-target` on the account, OU and root).

11. Design exercise: on paper, draw the OU tree for a company with three products, PCI data in one product, and an acquisition arriving next quarter. Mark which SCPs go on which OU.

## 5. Cleanup

Keep the organization and OUs if you plan to do Chapter 03 (it uses them). Otherwise, in dependency order:

```bash
# 1. Detach and delete the SCPs
aws organizations detach-policy --policy-id "$SCP_ID" --target-id "$SBX_OU"
aws organizations delete-policy --policy-id "$SCP_ID"
# (repeat for the LeaveOrganization SCP attached to the root)

# 2. Move the member account to Suspended, then close it
#    (it stays visible as SUSPENDED for the post-closure period)
aws organizations move-account --account-id "$SBX_ACCT" \
  --source-parent-id "$SBX_OU" --destination-parent-id "$SUS_OU"
aws organizations close-account --account-id "$SBX_ACCT"

# 3. Delete empty OUs (an OU must have no accounts or child OUs)
aws organizations delete-organizational-unit --organizational-unit-id "$SEC_OU"
aws organizations delete-organizational-unit --organizational-unit-id "$INFRA_OU"
aws organizations delete-organizational-unit --organizational-unit-id "$WL_OU"
aws organizations delete-organizational-unit --organizational-unit-id "$SBX_OU"
```

Notes:

- Leave the Suspended OU until the closed account disappears from the organization.
- `delete-organization` only works when there are no member accounts left, so you may have to wait out the post-closure period. An empty organization costs nothing; leaving it in place is fine.
- Nothing in this lab incurs charges unless you launched resources inside the member account.

## 6. Common mistakes

- **Running workloads in the management account.** SCPs do not apply there. It should be the emptiest account you own.
- **Expecting SCPs to grant access.** They only filter. A user still needs an IAM policy.
- **Region SCPs that break global services.** Forgetting IAM, STS, CloudFront, Route 53 or Support in the `NotAction` list.
- **No break-glass exemption, or one that nobody monitors.** Both are wrong: exempt a role, and alert on every use.
- **Detaching `FullAWSAccess` without an allow list.** Everything in that OU stops working.
- **Testing SCPs in prod.** Use a Policy Staging OU with a test account first.
- **Designing OUs after the org chart.** The next reorg forces account moves and policy churn.
- **Thinking SCPs protect against external access to your resources.** That needs resource policies and RCPs.
- **Forgetting that service-linked roles are exempt.** SCPs cannot stop a service acting through its service-linked role.

## 7. Review questions

1. Give four reasons to use multiple AWS accounts instead of one.
2. Which principals are not affected by SCPs?
3. An SCP on the Workloads OU allows only `ec2:*` and `s3:*` (no `FullAWSAccess`). The account below it has `FullAWSAccess`. Can a user with `AdministratorAccess` call `dynamodb:PutItem`? Why?
4. What problem do RCPs solve that SCPs cannot?
5. *Scenario:* Developers must only use us-east-1 and eu-central-1, but the security team must be able to investigate in any region. Design the SCP.
6. *Scenario:* The CISO wants the management account to have no human logins except in emergencies, but the security team runs GuardDuty and Security Hub for all accounts. What do you do?
7. *Scenario (SAP-style):* A company acquires another company with 30 AWS accounts in its own organization. It wants to bring them in with minimal disruption and apply guardrails gradually. What is the approach?
8. Why is a deny-list SCP strategy usually preferred over an allow list?

<details>
<summary>Answers</summary>

1. Blast-radius isolation, separate quotas, cost attribution by account, smaller compliance scope, team autonomy, safe sandboxes (any four).
2. Principals in the management account and service-linked roles. (SCPs also do not restrict principals from other organizations accessing your resources.)
3. No. For an action to be allowed it must be allowed at every level of the hierarchy. The Workloads OU's SCP does not allow DynamoDB, so it is filtered out regardless of the account-level SCP or IAM policy.
4. They limit access to your resources by any principal, including principals from outside your organization, so a too-permissive bucket or key policy cannot expose data beyond the perimeter.
5. A deny SCP with `NotAction` for global services, `StringNotEquals aws:RequestedRegion` for the two regions, and `ArnNotLike aws:PrincipalARN` exempting the security team's investigation role (deployed in every account via StackSets and assumable only from the Security Tooling account).
6. Register the Security Tooling account as delegated administrator for GuardDuty and Security Hub (and other services that support it), give the security team access only there, and keep a monitored break-glass path to the management account.
7. Each account leaves the old organization and accepts an invitation to the new one. Place them first in a Transitional OU with only baseline SCPs (protect logs, deny leaving the org), then onboard logging, identity and security services, then move them to their target OUs. Old management account becomes a member or is closed.
8. New services work without policy changes; each SCP states clearly what is forbidden; layering is easier; the risk of accidentally blocking production is lower. Allow lists require updates at every level for every new service.

</details>

## Key takeaways

- The account is the strongest isolation boundary in AWS. Multiple accounts limit blast radius, separate quotas, attribute cost and shrink compliance scope.
- Design OUs by **policy need** (Security, Infrastructure, Workloads/Prod, Workloads/NonProd, Sandbox, Suspended), not by org chart.
- SCPs set the maximum permissions for your principals; they never grant. Prefer deny lists and always test in a staging OU.
- RCPs set the maximum access to your resources, including by outsiders; together with SCPs they form a data perimeter.
- Keep the management account empty; delegate security services to a Security Tooling account.
- Consolidated billing aggregates volume pricing and shares commitments across the organization.

**Previous:** [Chapter 01 · The Well-Architected Framework](01-well-architected-framework.md) · **Next:** [Chapter 03 · Identity at Scale: IAM Identity Center and Federation](03-identity-at-scale.md)
