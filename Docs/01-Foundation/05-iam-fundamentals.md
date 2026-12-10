# Chapter 05 · IAM Fundamentals

> **Level:** Foundation · **Time:** ~3 hours · **Prerequisites:** Chapters 01-04
> **Exam relevance:** Cloud Practitioner, Domain 2 (Security and Compliance: IAM, least privilege, MFA); core to every Associate exam

## Learning objectives

By the end of this chapter you can:

- Explain the difference between authentication and authorization, and between users, groups and roles.
- Read and write a JSON IAM policy: `Version`, `Statement`, `Effect`, `Action`, `Resource`, `Condition`.
- Choose between AWS managed, customer managed and inline policies.
- Apply least privilege, and explain why an explicit deny always wins.
- Create, rotate and delete access keys safely, and set an account password policy.
- Use IAM Access Analyzer and the credential report to find risky access.

---

## 1. Theory

### 1.1 What IAM is

**AWS Identity and Access Management (IAM)** decides **who** can do **what** on **which** resources, under **which conditions**. It is a global service (Chapter 02) and is free.

Every API request goes through two checks:

| Step | Question | IAM concept |
|---|---|---|
| **Authentication** (AuthN) | Who are you? | Password + MFA, access keys, temporary credentials from a role |
| **Authorization** (AuthZ) | Are you allowed to do this? | Policies attached to the identity and the resource |

**Analogy:** a company building. Authentication is the guard checking your badge. Authorization is the badge reader on each door deciding whether that badge opens that door.

### 1.2 The principals: users, groups, roles

| Identity | What it is | Credentials | Typical use |
|---|---|---|---|
| **Root user** | The account owner | Email + password (+ MFA) | Almost never (Chapter 03) |
| **IAM user** | A long-lived identity in one account | Console password and/or up to 2 access keys | Legacy, break-glass, third-party tools that can't use roles |
| **IAM group** | A collection of users; **not** an identity itself | None | Attach permissions once, add users to it |
| **IAM role** | An identity with permissions but no permanent credentials; it is **assumed** | Temporary credentials from AWS STS (15 min to 12 h) | EC2 instances, Lambda functions, cross-account access, SSO users, CI/CD |

```
                 ┌──────────── Group: Developers ──── policy: DevAccess
  User: alice ───┤
                 └──────────── Group: OnCall ──────── policy: ReadOnlyAccess

  EC2 instance ──(assumes)──► Role: app-server-role ── policy: read S3 bucket "app-config"
                                  │
                                  └── trust policy: "ec2.amazonaws.com may assume me"
```

Key facts:

- Groups can't be nested and can't be used as a principal in a resource policy.
- A user can be in up to 10 groups.
- A role has **two** policies: a **trust policy** (who may assume it) and **permissions policies** (what it can do once assumed).
- AWS's guidance: humans sign in through IAM Identity Center (which uses roles), and workloads use roles. IAM users with long-lived keys are the exception.

### 1.3 Policies: the JSON documents that grant access

A policy is a JSON document. Here's a complete one:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadAppBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::acme-app-config",
        "arn:aws:s3:::acme-app-config/*"
      ],
      "Condition": {
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
      }
    },
    {
      "Sid": "NeverDeleteBuckets",
      "Effect": "Deny",
      "Action": "s3:DeleteBucket",
      "Resource": "*"
    }
  ]
}
```

| Element | Required? | Meaning |
|---|---|---|
| `Version` | Yes (in practice) | Policy language version. Always `"2012-10-17"`; the older `2008-10-17` lacks features such as policy variables |
| `Statement` | Yes | One statement object or a list of them |
| `Sid` | No | Statement ID, a label for humans |
| `Effect` | Yes | `Allow` or `Deny` |
| `Action` | Yes (or `NotAction`) | API actions, as `service:Operation`. Wildcards allowed: `s3:Get*`, `ec2:Describe*` |
| `Resource` | Yes in identity policies (or `NotResource`) | ARNs the statement applies to. `*` means all |
| `Condition` | No | Extra tests: `{ operator: { key: value } }` |
| `Principal` | Only in resource-based and trust policies | Who the policy applies to |

**Notice `s3:ListBucket` targets the bucket ARN, while `s3:GetObject` targets objects (`bucket/*`).** Getting the resource type wrong is the most common reason a policy "doesn't work".

Common condition operators and keys:

| Operator | Example | Use |
|---|---|---|
| `StringEquals` | `"aws:RequestedRegion": "us-east-1"` | Restrict Region |
| `StringLike` | `"s3:prefix": "home/${aws:username}/*"` | Wildcard match, policy variables |
| `IpAddress` / `NotIpAddress` | `"aws:SourceIp": "203.0.113.0/24"` | Only from the office network |
| `Bool` | `"aws:MultiFactorAuthPresent": "true"` | Require MFA |
| `Bool` | `"aws:SecureTransport": "true"` | Require HTTPS |
| `DateLessThan` | `"aws:CurrentTime": "2026-12-31T23:59:59Z"` | Temporary access |
| `StringEquals` | `"aws:ResourceTag/Env": "dev"` | Tag-based access control (ABAC) |

### 1.4 Policy types

| Type | Attached to | Contains `Principal`? | Purpose |
|---|---|---|---|
| **Identity-based** | User, group or role | No | What this identity can do |
| **Resource-based** | A resource (S3 bucket policy, SQS queue policy, KMS key policy, role trust policy) | Yes | Who can access this resource, including other accounts |
| **Permissions boundary** | User or role | No | Maximum permissions an identity can ever have (delegation) |
| **Service control policy (SCP)** | AWS Organizations account/OU | No | Maximum permissions for a whole account (Senior level) |
| **Session policy** | Passed when assuming a role | No | Further limits a single session |

Identity-based policies come in three flavors:

| Flavor | Who writes it | Reusable? | Versioned? | When to use |
|---|---|---|---|---|
| **AWS managed** (e.g. `ReadOnlyAccess`, `AmazonS3ReadOnlyAccess`) | AWS | Yes | Yes, updated by AWS | Getting started, job-function access |
| **Customer managed** | You | Yes, attach to many identities | Yes, up to 5 versions, rollback possible | Your standard, least-privilege policies |
| **Inline** | You | No, embedded in one identity | No | Strict 1:1 relationship; deleted with the identity |

Prefer **customer managed** for anything you write. AWS managed policies are convenient but often broader than you need.

### 1.5 How AWS evaluates a request

For a request within a single account, the logic is:

```
                 ┌──────────────────────────────────┐
  Request ──────►│ 1. Any explicit Deny that matches?│──── yes ──► DENY (final)
                 └────────────────┬─────────────────┘
                                  │ no
                 ┌────────────────▼─────────────────┐
                 │ 2. SCP / boundary / session policy│──── doesn't allow ──► DENY
                 │    (if present) allows it?        │
                 └────────────────┬─────────────────┘
                                  │ yes / not present
                 ┌────────────────▼─────────────────┐
                 │ 3. Identity or resource policy    │──── no ──► DENY (implicit)
                 │    explicitly Allows it?          │
                 └────────────────┬─────────────────┘
                                  │ yes
                                ALLOW
```

Three rules to memorize:

1. **Default deny.** Everything is denied unless something allows it (except root).
2. **An explicit `Allow` overrides the default deny.**
3. **An explicit `Deny` overrides any `Allow`.** No exceptions.

So if `alice` is in a group with `AdministratorAccess` and also has a policy that denies `s3:DeleteBucket`, she cannot delete buckets. Use explicit denies as guardrails ("never disable CloudTrail", "never act outside approved Regions").

### 1.6 Least privilege

**Grant only the permissions needed to perform a task, and nothing more.**

In practice:

1. Start with a narrow AWS managed policy (or `ReadOnlyAccess`) while exploring.
2. Watch what's actually used (Access Analyzer policy generation from CloudTrail, "last accessed" data).
3. Replace with a customer managed policy listing specific actions and resource ARNs.
4. Review regularly; remove unused users, roles, keys and permissions.

| Too broad | Least privilege |
|---|---|
| `"Action": "s3:*", "Resource": "*"` | `"Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::acme-reports/*"` |
| `AdministratorAccess` for a deploy pipeline | Only the CloudFormation, S3 and IAM `PassRole` actions it uses |
| One shared `dev` user for 5 people | 5 identities in a `Developers` group |

### 1.7 Access keys and their lifecycle

An access key is a pair: an **access key ID** (`AKIA...`, not secret, appears in logs) and a **secret access key** (shown once, never retrievable again). Temporary keys from roles start with `ASIA...` and come with a session token.

Rotation without downtime (an IAM user can have at most 2 keys):

```
  Key 1 Active ─► create Key 2 ─► deploy Key 2 everywhere ─► Key 1 Inactive ─► watch for errors ─► delete Key 1
                                                               (reversible)       (a few days)
```

Rules: rotate at least every 90 days, never embed keys in code or AMIs, prefer roles so there's nothing to rotate, and check `get-access-key-last-used` before deleting.

### 1.8 Password policy

The account password policy applies to IAM users (not root, not Identity Center users). A reasonable baseline:

| Setting | Recommended |
|---|---|
| Minimum length | 14+ |
| Require upper, lower, number, symbol | Yes (or long passphrases) |
| Allow users to change their own password | Yes |
| Password expiry | Optional (modern NIST guidance favors long passwords + MFA over forced rotation) |
| Prevent reuse | Last 24 |

### 1.9 Finding problems: Access Analyzer and the credential report

| Tool | What it answers | Cost |
|---|---|---|
| **IAM Access Analyzer: external access** | Which of my resources (S3 buckets, roles, KMS keys, SQS queues, Lambda, Secrets) can be accessed from **outside** my account or organization? | Free |
| **IAM Access Analyzer: unused access** | Which roles, users, keys, passwords and permissions haven't been used recently? | Paid, per IAM role/user analyzed |
| **IAM Access Analyzer: policy validation** | Does this policy have errors, security warnings or best-practice issues? | Free |
| **Access Analyzer policy generation** | Build a least-privilege policy from CloudTrail activity | Free |
| **Credential report** | A CSV of every user: password age, last login, MFA status, key age and last use | Free |
| **Last accessed information** | Which services has an identity actually used, and when? | Free |

---

## 2. Real-world scenario

### "BrightPath Learning" cleans up its IAM

**The company:** BrightPath is an e-learning platform with 35 engineers and one AWS account.

**What an audit found:**

- 52 IAM users, 11 of them belonging to people who had left; 4 had logged in within the last 60 days.
- 29 users had `AdministratorAccess` attached **directly**.
- 38 active access keys; 17 older than a year; 6 never used.
- The web servers read config from S3 using an access key stored in `/etc/app/config.ini` on every instance (and in the AMI).
- One S3 bucket with course videos had a bucket policy allowing `"Principal": "*"` for `s3:*`.
- 9 users had no MFA.

**The fix:**

| Finding | Action | Concept |
|---|---|---|
| Ex-employees' users | Disabled within an hour, deleted after a week | Lifecycle, credential report |
| Admin attached to 29 users | Groups `Admins` (3 people), `Developers` (custom policy), `ReadOnly`; policies only on groups | Groups, least privilege |
| Keys on servers and in the AMI | EC2 instance role with `s3:GetObject` on `arn:aws:s3:::brightpath-config/*` only; keys deleted | Roles, temporary credentials |
| Old and unused keys | Rotated or deleted using `get-access-key-last-used` | Key rotation |
| Public bucket with `s3:*` | Found by Access Analyzer; replaced with CloudFront access only | Resource policies, external access |
| No MFA | Policy that denies everything except MFA setup unless `aws:MultiFactorAuthPresent` is true; later migration to Identity Center | Explicit deny, conditions |
| Accidental deletion risk | Explicit `Deny` on `cloudtrail:StopLogging` and `cloudtrail:DeleteTrail` for everyone except a break-glass role | Explicit deny wins |

**Outcome:** users dropped from 52 to 4 (break-glass and a legacy tool); everyone else moved to Identity Center. Active long-lived keys dropped from 38 to 1. The next penetration test found no IAM-related high-severity issues, compared with seven the year before.

**Lesson:** IAM rot happens quietly. Groups and roles keep permissions manageable, explicit denies protect what must never happen, and the credential report plus Access Analyzer show you the problems before an attacker does.

---

## 3. Commands

Run as your admin profile. Replace `123456789012` with your account ID.

### 3.1 Create a customer managed policy

Save as `s3-read-lab.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListTheBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::iam-lab-123456789012"
    },
    {
      "Sid": "ReadObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::iam-lab-123456789012/*"
    }
  ]
}
```

Validate it first, then create it:

```bash
aws accessanalyzer validate-policy \
  --policy-document file://s3-read-lab.json \
  --policy-type IDENTITY_POLICY \
  --query "findings[].[findingType,issueCode,findingDetails]" --output table

aws iam create-policy \
  --policy-name S3ReadLab \
  --policy-document file://s3-read-lab.json \
  --description "Read-only access to the IAM lab bucket"
```

- `validate-policy --policy-type IDENTITY_POLICY`: returns `ERROR`, `SECURITY_WARNING`, `WARNING` or `SUGGESTION` findings. An empty result is good.
- `create-policy`: returns the policy ARN, e.g. `arn:aws:iam::123456789012:policy/S3ReadLab`.

### 3.2 Groups and users

```bash
aws iam create-group --group-name lab-readers
aws iam attach-group-policy --group-name lab-readers \
  --policy-arn arn:aws:iam::123456789012:policy/S3ReadLab

aws iam create-user --user-name lab-carol --tags Key=Purpose,Value=iam-lab
aws iam add-user-to-group --user-name lab-carol --group-name lab-readers

aws iam list-groups-for-user --user-name lab-carol --query "Groups[].GroupName"
aws iam list-attached-group-policies --group-name lab-readers
```

- `--tags Key=...,Value=...`: tag users like any other resource.
- `list-attached-group-policies`: managed policies on the group. Inline ones are listed by `list-group-policies`.

### 3.3 Inline policy with an explicit deny

Save as `deny-delete.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": ["s3:DeleteObject", "s3:DeleteBucket"],
    "Resource": "*"
  }]
}
```

```bash
aws iam put-user-policy --user-name lab-carol \
  --policy-name DenyS3Deletes --policy-document file://deny-delete.json

aws iam list-user-policies --user-name lab-carol
```

- `put-user-policy`: creates or replaces an **inline** policy embedded in the user.

### 3.4 Test policies without using the identity

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:user/lab-carol \
  --action-names s3:GetObject s3:PutObject s3:DeleteObject \
  --resource-arns "arn:aws:s3:::iam-lab-123456789012/notes.txt" \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output table
```

```
-------------------------------------
|      SimulatePrincipalPolicy      |
+-----------------+-----------------+
|  s3:GetObject   |  allowed        |
|  s3:PutObject   |  implicitDeny   |
|  s3:DeleteObject|  explicitDeny   |
+-----------------+-----------------+
```

- `--policy-source-arn`: the identity to simulate (evaluates all its attached, group and inline policies).
- `implicitDeny` = nothing allowed it; `explicitDeny` = a `Deny` statement matched. That's section 1.5 made visible.

### 3.5 Create a role for EC2

Trust policy, `ec2-trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

```bash
aws iam create-role --role-name lab-ec2-s3-reader \
  --assume-role-policy-document file://ec2-trust.json

aws iam attach-role-policy --role-name lab-ec2-s3-reader \
  --policy-arn arn:aws:iam::123456789012:policy/S3ReadLab

aws iam create-instance-profile --instance-profile-name lab-ec2-s3-reader
aws iam add-role-to-instance-profile \
  --instance-profile-name lab-ec2-s3-reader --role-name lab-ec2-s3-reader
```

- `--assume-role-policy-document`: the trust policy (who may assume).
- An **instance profile** is the container that attaches a role to an EC2 instance. The console creates it automatically; the CLI doesn't. Chapter 08 uses it.

### 3.6 Access keys: create, rotate, delete

```bash
aws iam create-access-key --user-name lab-carol                # key 1
aws iam list-access-keys --user-name lab-carol
aws iam get-access-key-last-used --access-key-id AKIAEXAMPLEKEY1

# Rotation
aws iam create-access-key --user-name lab-carol                # key 2, deploy it
aws iam update-access-key --user-name lab-carol \
  --access-key-id AKIAEXAMPLEKEY1 --status Inactive            # reversible
aws iam delete-access-key --user-name lab-carol --access-key-id AKIAEXAMPLEKEY1
```

- `get-access-key-last-used`: shows date, service and Region of last use. `N/A` means never used.
- `update-access-key --status Inactive`: disables without deleting; set `Active` to undo.

### 3.7 Account password policy

```bash
aws iam update-account-password-policy \
  --minimum-password-length 14 \
  --require-symbols --require-numbers \
  --require-uppercase-characters --require-lowercase-characters \
  --allow-users-to-change-password \
  --password-reuse-prevention 24

aws iam get-account-password-policy
```

- Each `--require-*` flag is a boolean switch; the `--no-require-*` forms turn them off.
- `--password-reuse-prevention 24`: remember the last 24 passwords.
- Add `--max-password-age 90` only if your compliance rules demand expiry.

### 3.8 Credential report

```bash
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 --decode > cred-report.csv
column -s, -t < cred-report.csv | cut -c1-200 | head
```

- `generate-credential-report`: starts generation; returns `STARTED` then `COMPLETE` (run again after a few seconds). Reports are cached for 4 hours.
- `Content` is base64-encoded CSV.
- Useful columns: `password_last_used`, `mfa_active`, `access_key_1_last_rotated`, `access_key_1_last_used_date`.

### 3.9 IAM Access Analyzer

```bash
aws accessanalyzer create-analyzer --analyzer-name lab-account-analyzer --type ACCOUNT

aws accessanalyzer list-findings \
  --analyzer-arn arn:aws:access-analyzer:us-east-1:123456789012:analyzer/lab-account-analyzer \
  --query "findings[].[resourceType,resource,status,isPublic]" --output table
```

- `--type ACCOUNT`: zone of trust is this account; anything shared outside it becomes a finding. `ORGANIZATION` uses the whole organization. `ACCOUNT_UNUSED_ACCESS` creates the paid unused-access analyzer.
- Analyzers are **regional**: they analyze resources in the Region where they're created (plus global IAM roles).

### 3.10 Last accessed data

```bash
JOB=$(aws iam generate-service-last-accessed-details \
  --arn arn:aws:iam::123456789012:user/lab-carol --query JobId --output text)
aws iam get-service-last-accessed-details --job-id "$JOB" \
  --query "ServicesLastAccessed[].[ServiceNamespace,LastAuthenticated]" --output table
```

### 3.11 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws iam create-policy` / `create-policy-version` / `delete-policy` | Customer managed policies |
| `aws iam create-group` / `attach-group-policy` / `add-user-to-group` | Groups |
| `aws iam create-user` / `delete-user` | Users |
| `aws iam put-user-policy` / `delete-user-policy` | Inline policies |
| `aws iam create-role` / `attach-role-policy` / `create-instance-profile` | Roles for services |
| `aws iam simulate-principal-policy` | Test what an identity can do |
| `aws iam create-access-key` / `update-access-key` / `delete-access-key` / `get-access-key-last-used` | Key lifecycle |
| `aws iam update-account-password-policy` | Password rules |
| `aws iam generate-credential-report` / `get-credential-report` | Account-wide credential audit |
| `aws accessanalyzer validate-policy` / `create-analyzer` / `list-findings` | Policy checks and external access |

---

## 4. Hands-on lab

**Goal:** build a least-privilege setup, prove that explicit deny wins, and audit the account.

1. Create a bucket for the lab: `aws s3 mb s3://iam-lab-123456789012 --region us-east-1` and upload a file: `echo hello > notes.txt && aws s3 cp notes.txt s3://iam-lab-123456789012/`.
2. Write `s3-read-lab.json` (section 3.1), validate it with Access Analyzer, then create `S3ReadLab`.
3. Change the second statement's `Resource` to the bucket ARN without `/*` and run `validate-policy` again. Does it catch the mistake? (It may not; that's why you also test.) Change it back.
4. Create group `lab-readers`, user `lab-carol`, attach the policy to the group, add the user (section 3.2).
5. Add the `DenyS3Deletes` inline policy (section 3.3).
6. Run `simulate-principal-policy` (section 3.4). Confirm `allowed`, `implicitDeny` and `explicitDeny`.
7. Now attach `AmazonS3FullAccess` directly to `lab-carol` (`aws iam attach-user-policy --user-name lab-carol --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess`) and simulate again. `PutObject` becomes allowed, but `DeleteObject` stays `explicitDeny`. Why?
8. Create an access key for `lab-carol`, configure it as profile `carol` (`aws configure --profile carol`), and run `aws s3 ls s3://iam-lab-123456789012 --profile carol` and `aws s3 rm s3://iam-lab-123456789012/notes.txt --profile carol`. Observe the AccessDenied.
9. Rotate the key (section 3.6): create a second, update the `carol` profile, deactivate and then delete the first.
10. Set the password policy (section 3.7).
11. Create the EC2 role and instance profile (section 3.5).
12. Generate and read the credential report (section 3.8). Find `lab-carol`'s row.
13. Create an account analyzer (section 3.9) and list findings. An empty list means nothing in this Region is shared outside your account; if anything appears, read the finding and decide whether the sharing is intended.

## 5. Cleanup

Delete in dependency order. IAM refuses to delete a user, group, role or policy that still has attachments.

```bash
ACCT=123456789012

# User lab-carol
for k in $(aws iam list-access-keys --user-name lab-carol --query "AccessKeyMetadata[].AccessKeyId" --output text); do
  aws iam delete-access-key --user-name lab-carol --access-key-id "$k"
done
aws iam delete-user-policy --user-name lab-carol --policy-name DenyS3Deletes
aws iam detach-user-policy --user-name lab-carol --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
aws iam remove-user-from-group --user-name lab-carol --group-name lab-readers
aws iam delete-user --user-name lab-carol

# Group
aws iam detach-group-policy --group-name lab-readers --policy-arn arn:aws:iam::$ACCT:policy/S3ReadLab
aws iam delete-group --group-name lab-readers

# Role and instance profile
aws iam remove-role-from-instance-profile --instance-profile-name lab-ec2-s3-reader --role-name lab-ec2-s3-reader
aws iam delete-instance-profile --instance-profile-name lab-ec2-s3-reader
aws iam detach-role-policy --role-name lab-ec2-s3-reader --policy-arn arn:aws:iam::$ACCT:policy/S3ReadLab
aws iam delete-role --role-name lab-ec2-s3-reader

# Policy (delete non-default versions first, if you created any)
aws iam list-policy-versions --policy-arn arn:aws:iam::$ACCT:policy/S3ReadLab
aws iam delete-policy --policy-arn arn:aws:iam::$ACCT:policy/S3ReadLab

# Analyzer, bucket, local files and profile
aws accessanalyzer delete-analyzer --analyzer-name lab-account-analyzer
aws s3 rb s3://iam-lab-123456789012 --force
rm -f notes.txt cred-report.csv s3-read-lab.json deny-delete.json ec2-trust.json
# finally, remove the [carol] section from ~/.aws/credentials and [profile carol] from ~/.aws/config in a text editor
```

Keep the password policy; it's a good default. To remove it: `aws iam delete-account-password-policy`.

## 6. Common mistakes

- **Attaching policies directly to users.** It doesn't scale and hides who has what. Use groups (or Identity Center permission sets).
- **`"Action": "*", "Resource": "*"` "just to get it working".** It always stays. Start narrow and widen with evidence.
- **Wrong resource ARN level.** `s3:ListBucket` needs the bucket ARN; `s3:GetObject` needs `bucket/*`.
- **Forgetting that explicit deny wins.** An admin who "can't do X" often has a deny somewhere: in an inline policy, a boundary or an SCP.
- **Access keys on EC2 or in Lambda environment variables.** Use roles; credentials are delivered and rotated automatically.
- **Deleting a key without checking last use.** Deactivate first, watch for errors, then delete.
- **Assuming the password policy covers root or Identity Center users.** It covers IAM users only.
- **Creating an Access Analyzer in one Region and assuming it covers all.** It's regional for most resource types.

## 7. Review questions

1. What's the difference between an IAM user and an IAM role? Which uses temporary credentials?
2. A user is in a group with `AdministratorAccess` and has an inline policy denying `ec2:TerminateInstances`. Can they terminate an instance? Why?
3. Name the six possible top-level elements of a policy statement and say which are required.
4. When should you use an inline policy instead of a customer managed policy?
5. Describe the steps to rotate an access key without downtime.
6. Which tool would you use to find S3 buckets that are shared with other accounts, and which to find users without MFA?
7. Why does the following statement fail to let a user list a bucket? `{"Effect":"Allow","Action":"s3:ListBucket","Resource":"arn:aws:s3:::reports/*"}`

<details>
<summary>Answers</summary>

1. A user is a long-lived identity with a password and/or access keys. A role has no permanent credentials; it is assumed and the role is the one that uses temporary credentials, issued by STS.
2. No. An explicit deny always overrides any allow.
3. `Sid` (optional), `Effect` (required), `Action`/`NotAction` (required), `Resource`/`NotResource` (required in identity policies), `Condition` (optional), `Principal`/`NotPrincipal` (required in resource-based policies only).
4. When the permissions must belong to exactly one identity and should be deleted with it, never reused elsewhere.
5. Create a second key, deploy it to every consumer, deactivate the old key, monitor for errors (check `get-access-key-last-used`), then delete the old key.
6. IAM Access Analyzer (external access analyzer) for shared buckets; the credential report (`mfa_active` column) for users without MFA.
7. `s3:ListBucket` applies to the bucket resource `arn:aws:s3:::reports`, not to objects `reports/*`.

</details>

## Key takeaways

- IAM = authentication (who) + authorization (what). Default deny, explicit allow, **explicit deny always wins**.
- Users are for people (and are being replaced by Identity Center), groups hold permissions, roles give temporary credentials to services and sessions.
- A policy statement is Effect + Action + Resource (+ Condition). Prefer customer managed policies scoped to specific ARNs.
- Long-lived access keys are a liability: prefer roles, rotate what remains, delete what's unused.
- Audit continuously with the credential report, last-accessed data and IAM Access Analyzer.

**Previous:** [Chapter 04 · The AWS Console and CLI](04-console-and-cli.md)

**Next:** [Chapter 06 · Networking Basics for the Cloud](06-networking-basics.md)
