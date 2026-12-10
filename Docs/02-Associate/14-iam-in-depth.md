# Chapter 14 · IAM in Depth: Roles, STS and Policy Evaluation

> **Level:** Associate · **Time:** ~4 hours · **Prerequisites:** [Foundation Chapter 05 · IAM Fundamentals](../01-Foundation/05-iam-fundamentals.md), [Chapter 11 · Lambda Fundamentals](11-lambda-fundamentals.md)
> **Exam relevance:** SAA-C03 Domain 1 (Design Secure Architectures), DVA-C02 Domain 2 (Security), SOA-C02 Domain 4 (Security and Compliance). Cross-account roles, policy evaluation and permission boundaries appear on all three.

## Learning objectives

By the end of this chapter you can:

- Explain the two halves of every role: the trust policy (who may assume it) and the permission policies (what it may do).
- Describe what AWS STS does, what temporary credentials contain and how long they last.
- Set up cross-account access with a role, and protect a third-party role with an external ID.
- Walk through the full policy evaluation logic, including SCPs, resource-based policies, permission boundaries and session policies.
- Write conditions with global condition keys (`aws:SourceIp`, `aws:PrincipalOrgID`, `aws:MultiFactorAuthPresent`, `aws:SourceArn` and more).
- Build attribute-based access control (ABAC) with principal and resource tags.
- Use IAM Access Analyzer to validate policies and find unused access, and `simulate-principal-policy` to test decisions before they hit production.

---

## 1. Theory

Foundation Chapter 05 covered users, groups, roles, policy JSON and "explicit deny wins". This chapter goes one layer down: how roles actually hand out credentials, and exactly how AWS decides "allow" or "deny" when five different kinds of policy are in play.

### 1.1 A role has two policies, and they answer different questions

```
                    ┌──────────────────────────── IAM role "app-reader" ─────────────┐
                    │                                                                 │
  "Who may become   │  TRUST POLICY (a resource-based policy on the role)             │
   this role?"  ──► │    Principal: ec2.amazonaws.com / an account / a role / a SAML  │
                    │    Action: sts:AssumeRole (or AssumeRoleWithWebIdentity/SAML)   │
                    │    Condition: external ID, MFA, source account...               │
                    │                                                                 │
  "What may the     │  PERMISSION POLICIES (identity-based)                           │
   role do once     │    managed + inline: s3:GetObject on arn:aws:s3:::reports/*     │
   assumed?"    ──► │                                                                 │
                    │  PERMISSIONS BOUNDARY (optional): the maximum it can ever do    │
                    └─────────────────────────────────────────────────────────────────┘
```

| | Trust policy | Permission policy |
|---|---|---|
| Type | Resource-based (the role is the resource) | Identity-based |
| Has a `Principal` element? | Yes, required | No |
| Typical action | `sts:AssumeRole`, `sts:AssumeRoleWithWebIdentity`, `sts:AssumeRoleWithSAML`, `sts:TagSession`, `sts:SetSourceIdentity` | Any service action |
| How many per role | Exactly one | Up to the managed/inline quota (check current value) |
| CLI | `create-role --assume-role-policy-document`, `update-assume-role-policy` | `attach-role-policy`, `put-role-policy` |

A common failure: the permission policy is perfect, but the trust policy doesn't name the caller, so `AssumeRole` returns `AccessDenied`. The reverse also happens: anyone can assume the role, but it can do nothing. **Always debug both halves.**

Assuming a role is itself an action that needs permission on **both** sides:

- The **trust policy** must allow the caller (resource side).
- The **caller's** own identity policy must allow `sts:AssumeRole` on that role ARN (identity side). The exception: when the trust policy names a whole account (`arn:aws:iam::111111111111:root`), that account's admin decides which of its identities get `sts:AssumeRole`.

### 1.2 STS and temporary credentials

**AWS Security Token Service (STS)** issues short-lived credentials. Every role session, every EC2 instance profile, every Lambda execution role and every IAM Identity Center login is STS underneath.

A set of temporary credentials has three parts:

| Part | Looks like | Notes |
|---|---|---|
| Access key ID | `ASIA...` | `ASIA` = temporary; long-term user keys start with `AKIA` |
| Secret access key | 40 characters | Never logged by AWS |
| Session token | long base64 string | Must be sent with every request; without it the key is useless |
| Expiration | timestamp | Cannot be revoked one by one; see section 1.9 for how to cut off a leaked session |

Main STS APIs:

| API | Who calls it | Typical use |
|---|---|---|
| `AssumeRole` | An IAM user or role with existing AWS credentials | Cross-account access, role switching, CI/CD |
| `AssumeRoleWithWebIdentity` | An app holding an OIDC token (GitHub Actions, EKS service accounts, Cognito) | Keyless CI/CD and pods |
| `AssumeRoleWithSAML` | A user federated from a corporate IdP | Enterprise SSO (Senior chapter 03) |
| `GetSessionToken` | An IAM user | Get MFA-backed temporary credentials for the same user |
| `GetCallerIdentity` | Anyone | "Who am I?"; works even with zero permissions |

**Session duration.** `AssumeRole` defaults to 1 hour. The role's `MaxSessionDuration` can be raised to up to 12 hours. **Role chaining** (using a role session to assume another role) is capped at 1 hour regardless.

**Session name.** `--role-session-name` appears in the assumed-role ARN (`arn:aws:sts::111111111111:assumed-role/app-reader/alice-deploy`) and in CloudTrail. Use something that identifies the human or job; it's your audit trail.

**Regional endpoints.** STS has regional endpoints (`sts.us-east-1.amazonaws.com`). AWS CLI v2 and current SDKs use them by default. Prefer them for latency and so one region's issue doesn't block others.

### 1.3 Cross-account access

Two patterns exist. Know when each fits.

```
Pattern A: role assumption (most common)

 Account A (111111111111, "tools")          Account B (222222222222, "prod")
 ┌──────────────────────────┐               ┌───────────────────────────────────┐
 │ role "ci-deployer"        │ sts:AssumeRole│ role "prod-deploy"                 │
 │ identity policy allows    │──────────────►│ trust: Principal = A's ci-deployer │
 │ sts:AssumeRole on B's role│               │ permissions: ecs:UpdateService ... │
 └──────────────────────────┘               └───────────────────────────────────┘
           caller now acts AS a principal of account B

Pattern B: resource-based policy (S3, SQS, SNS, KMS, Lambda, Secrets Manager...)

 Account A                                  Account B
 ┌──────────────────────────┐   s3:GetObject ┌───────────────────────────────────┐
 │ role "analytics"          │──────────────►│ bucket policy:                     │
 │ identity policy allows    │               │ Principal = A's analytics role     │
 │ s3:GetObject on B's bucket│               │ Action s3:GetObject                │
 └──────────────────────────┘               └───────────────────────────────────┘
           caller keeps its OWN identity; no role switch
```

| | Role assumption | Resource-based policy |
|---|---|---|
| Caller gives up its own permissions? | Yes, during the session it only has the role's | No, it keeps them |
| Works for every service? | Yes | Only services that support resource policies |
| Good for | Operating in another account (deploys, admin) | Sharing one resource (a bucket, a queue, a key) |
| Example exam clue | "Copy data from bucket in A to bucket in B in one call" | Resource policy (the caller needs access to both at once) |

In **both** patterns, cross-account access needs an allow on **both** sides: the identity policy in the caller's account and the trust/resource policy in the target account. Same-account access usually needs only one.

### 1.4 External ID and the confused deputy problem

You run a SaaS monitoring product, "WatchCo". Customers give you a role in their account to read CloudWatch. Your service assumes it with its own credentials.

```
 Attacker (WatchCo customer)  ──► "my role ARN is arn:aws:iam::VICTIM:role/WatchCoRead"
                                         │
 WatchCo service (the deputy) ──AssumeRole──► Victim's role trusts WatchCo's account
                                         │
                                         ▼
                 WatchCo now shows the VICTIM's data to the ATTACKER
```

WatchCo is the **confused deputy**: it has legitimate power, and a third party tricked it into using that power on their behalf. The fix is an **external ID**:

1. WatchCo generates a unique, unguessable ID per customer and shows it in its console. The customer cannot choose it.
2. The customer's trust policy requires it:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::999999999999:root" },
  "Action": "sts:AssumeRole",
  "Condition": { "StringEquals": { "sts:ExternalId": "wc-7f3a91c2-customer-4411" } }
}
```

3. WatchCo always passes **that customer's** ID when assuming that customer's role. If an attacker submits the victim's role ARN, WatchCo sends the attacker's external ID, the condition fails, and access is denied.

External ID is not a secret password; it's a binding between a customer record and a role. It matters for **third parties that serve many customers**. Inside your own organization use `aws:PrincipalOrgID` or explicit role ARNs instead.

**The service-side version.** AWS services can be confused deputies too (for example, SNS writing to your SQS queue, or CloudTrail writing to your bucket). In resource policies that grant to a service principal, add `aws:SourceArn` and/or `aws:SourceAccount`:

```json
"Condition": {
  "ArnEquals":   { "aws:SourceArn": "arn:aws:sns:us-east-1:111111111111:orders" },
  "StringEquals": { "aws:SourceAccount": "111111111111" }
}
```

### 1.5 The full policy evaluation logic

Foundation taught: default deny, an allow grants, an explicit deny overrides. Real accounts have up to seven policy types. Here's the full picture for a request **within one account**:

| Policy type | Attached to | Grants permissions? | Role in evaluation |
|---|---|---|---|
| **Identity-based** | User, group, role | Yes | The normal source of "Allow" |
| **Resource-based** | Resource (bucket, queue, key, role trust) | Yes | Can grant on its own in the same account |
| **SCP** (Service Control Policy) | AWS Organizations OU or account | No, only limits | Maximum for all principals in member accounts (not the management account) |
| **RCP** (Resource Control Policy) | Organizations OU or account | No, only limits | Maximum for resources in member accounts, for supported services |
| **Permissions boundary** | User or role | No, only limits | Maximum for that one identity |
| **Session policy** | Passed with `AssumeRole --policy` / `--policy-arns` | No, only limits | Maximum for that one session |
| **ACLs** | S3, some legacy services | Yes (cross-account) | Mostly disabled today |

The decision flow:

```
                 Request arrives (principal, action, resource, context)
                                     │
             ┌───────────────────────▼────────────────────────┐
         1   │ Any explicit Deny in ANY applicable policy?     │── yes ─► DENY
             └───────────────────────┬────────────────────────┘
                                     │ no
         2   │ RCP (if org uses them) allows?                   │── no ──► DENY
         3   │ SCP allows? (every level: root → OU → account)   │── no ──► DENY
                                     │ yes
         4   │ Resource-based policy allows this principal?     │── yes ─► ALLOW*
                                     │ no
         5   │ Identity-based policy allows?                    │── no ──► DENY (implicit)
                                     │ yes
         6   │ Permissions boundary (if any) allows?            │── no ──► DENY
         7   │ Session policy (if any) allows?                  │── no ──► DENY
                                     │ yes
                                   ALLOW
```

\* Step 4 shortcut, the subtle part: in the **same account**, a resource-based policy that names an IAM **user** or a **role session ARN** directly can grant access even if identity policies, boundaries or session policies don't. If it names the **role ARN** (the usual case), the role's boundary and session policies still apply. When in doubt, test with the simulator (section 3.8).

**Effective permissions are an intersection:**

```
  identity policies  ∩  permissions boundary  ∩  SCPs  ∩  session policy
  (minus anything any policy explicitly denies)
```

Mnemonic: **identity policies say what you *may* do; everything else says what you *can never exceed*.** A boundary of `s3:*` with an identity policy of `ec2:*` grants **nothing**.

**Cross-account:** the request must be allowed by the caller's account (identity policy, boundary, session policy, the caller account's SCPs) **and** by the resource's account (its resource-based policy, plus any RCPs on the resource's account). If either side says no, it's no.

**SCP facts the exams love:**

- SCPs never apply to the **management account** and never to **service-linked roles**.
- SCPs affect the root user of member accounts too.
- An SCP allow-list with only `ec2:*` means nobody in that account can use S3, even admins.
- SCPs don't grant anything; you still need IAM policies inside the account.

### 1.6 Permissions boundaries: safe delegation

Scenario: developers must create roles for their Lambda functions, but must not be able to create a role more powerful than themselves (privilege escalation).

The pattern:

1. Create a managed policy `DevBoundary` that defines the maximum any developer-created role may do.
2. Give developers `iam:CreateRole` and `iam:PutRolePolicy`/`iam:AttachRolePolicy` **only if** the new role carries that boundary:

```json
{
  "Effect": "Allow",
  "Action": ["iam:CreateRole", "iam:AttachRolePolicy", "iam:PutRolePolicy"],
  "Resource": "arn:aws:iam::111111111111:role/app-*",
  "Condition": {
    "StringEquals": { "iam:PermissionsBoundary": "arn:aws:iam::111111111111:policy/DevBoundary" }
  }
}
```

3. Deny `iam:DeleteRolePermissionsBoundary`, `iam:PutRolePermissionsBoundary` and any change to `DevBoundary` itself, otherwise the developer simply removes the fence.
4. Allow `iam:PassRole` only for `app-*` roles so they can attach them to Lambda.

Boundaries are per-identity and work in a single account. SCPs are per-account and need Organizations. Use both: SCPs as org-wide guardrails, boundaries for delegated administration.

### 1.7 Session policies

When you call `AssumeRole` you can pass an inline policy (`--policy`) and/or up to 10 managed policy ARNs (`--policy-arns`). The session gets the **intersection** of the role's permissions and the session policy. Uses:

- A broker service assumes one broad role and scopes each session down to one tenant's prefix.
- A human assumes an admin role but, for a risky script, passes a read-only session policy.

Session policies can never add permissions the role doesn't have.

### 1.8 Conditions and global condition keys

A condition block is `"Condition": { "<Operator>": { "<key>": <value(s)> } }`. Multiple operators are ANDed; multiple values for one key are ORed.

| Operator family | Examples | Note |
|---|---|---|
| String | `StringEquals`, `StringNotEquals`, `StringLike` (with `*`, `?`), `StringEqualsIgnoreCase` | Most common |
| ARN | `ArnEquals`, `ArnLike` | Use for ARN keys like `aws:SourceArn` |
| Numeric / Date | `NumericLessThan`, `DateGreaterThan` | e.g. `aws:MultiFactorAuthAge` |
| Bool | `Bool` | `aws:SecureTransport`, `aws:MultiFactorAuthPresent` |
| IP | `IpAddress`, `NotIpAddress` | `aws:SourceIp` |
| Null | `Null` | `"Null": {"aws:MultiFactorAuthPresent": "true"}` means "key absent" |
| Set modifiers | `ForAllValues:`, `ForAnyValue:` | For multi-valued keys such as `aws:TagKeys` |
| `...IfExists` | `StringEqualsIfExists` | Match if the key is missing too |

Global condition keys you should recognize:

| Key | Meaning | Typical use |
|---|---|---|
| `aws:PrincipalOrgID` | Organization ID of the caller | Bucket readable by every account in your org, nobody else |
| `aws:PrincipalArn` | ARN of the calling principal (role ARN, not session) | Exempt a break-glass role from a deny |
| `aws:SourceIp` | Public IP of the caller | Office-only access. Does **not** work through VPC endpoints (use `aws:SourceVpce`/`aws:SourceVpc`) |
| `aws:SourceVpce`, `aws:SourceVpc` | VPC endpoint / VPC the request came through | "Bucket only reachable via my endpoint" (Chapter 02) |
| `aws:SecureTransport` | Request used TLS | Deny plain HTTP to S3 |
| `aws:MultiFactorAuthPresent`, `aws:MultiFactorAuthAge` | Caller signed in with MFA, and how long ago | Require MFA for destructive actions |
| `aws:RequestedRegion` | Target region of the call | SCP: only allow us-east-1 and us-west-2 |
| `aws:SourceArn`, `aws:SourceAccount` | Resource/account of the service calling on your behalf | Confused-deputy protection for service principals |
| `aws:PrincipalTag/<key>` | Tag on the calling user/role/session | ABAC |
| `aws:ResourceTag/<key>` | Tag on the target resource | ABAC |
| `aws:RequestTag/<key>`, `aws:TagKeys` | Tags in the create/tag request | Enforce tagging on creation |
| `aws:CalledVia` | Services that made the call on your behalf | Allow KMS only via S3, for example |

**The MFA trap.** `"Bool": {"aws:MultiFactorAuthPresent": "false"}` in a Deny doesn't match requests made with long-term access keys, because the key is **absent**, not false. To deny "no MFA" use `BoolIfExists` with `false`, or `Null` with `true`.

### 1.9 ABAC: attribute-based access control

**RBAC** (role-based) means one policy per resource set: `team-blue` policy lists blue's ARNs, `team-red` policy lists red's. Every new project means a policy change.

**ABAC** means one policy that compares tags:

```json
{
  "Effect": "Allow",
  "Action": ["ssm:GetParameter", "ssm:GetParameters"],
  "Resource": "arn:aws:ssm:us-east-1:111111111111:parameter/*",
  "Condition": {
    "StringEquals": { "aws:ResourceTag/team": "${aws:PrincipalTag/team}" }
  }
}
```

`${aws:PrincipalTag/team}` is a **policy variable**: at request time it becomes the caller's own `team` tag. A principal tagged `team=blue` can read parameters tagged `team=blue`, and nothing else. A new team needs new tags, not new policies.

| | RBAC | ABAC |
|---|---|---|
| Policy count | Grows with teams × resources | Stays small and fixed |
| New project | Edit policies | Tag the resources and principals |
| Risk | Policy sprawl | Anyone who can change tags can change access |
| Must also | — | Control `TagResource`/`UntagResource` and `iam:TagRole`, enforce tags at create time with `aws:RequestTag` |

Principal tags can come from the IAM role, or as **session tags** passed during `AssumeRole --tags` (or from a SAML/OIDC IdP). Session tags require `sts:TagSession` in the trust policy. Not every action supports `aws:ResourceTag`; check the Service Authorization Reference for each action.

**Revoking a leaked session.** You can't delete an STS token. Instead attach a deny conditioned on `aws:TokenIssueTime` being earlier than now; the console's "Revoke active sessions" button on a role does exactly that (it adds the `AWSRevokeOlderSessions` inline policy).

### 1.10 IAM Access Analyzer

Access Analyzer has several independent features:

| Feature | What it answers | Cost |
|---|---|---|
| **External access analyzer** | Which of my resources (buckets, roles, KMS keys, queues, secrets...) are shared outside my account or org? | Free |
| **Unused access analyzer** | Which roles, users, access keys, passwords and permissions haven't been used in N days? | Paid per analyzed IAM role/user per month (check current value) |
| **Policy validation** | Is this policy JSON valid, and does it follow best practice? Returns `ERROR`, `SECURITY_WARNING`, `WARNING`, `SUGGESTION` | Free |
| **Custom policy checks** | Does this new policy grant more than the old one? Does it grant a forbidden action? | Paid per check (check current value) |
| **Policy generation** | Generate a least-privilege policy from CloudTrail activity | Free (needs a trail) |

Run `validate-policy` in CI on every policy change: it catches `Allow` + `NotAction` combos, `iam:PassRole` with `*`, missing `Version` and typo'd actions before they ship.

### 1.11 The policy simulator

`aws iam simulate-principal-policy` evaluates a real principal's policies (identity, group, boundary) against actions and resources, optionally with context keys such as MFA or source IP. `simulate-custom-policy` evaluates policy JSON you haven't attached yet. Limits to remember: the simulator does **not** evaluate SCPs from Organizations in every case, and only evaluates resource-based policies when you supply them (`--resource-policy`). Treat it as a fast first check, not as proof.

---

## 2. Real-world scenario

### "Lumen Freight" untangles its cross-account access

**The company:** Lumen Freight, a logistics platform, has 6 AWS accounts (tools, dev, staging, prod, logs, security) under AWS Organizations, 40 engineers and one SaaS cost-monitoring vendor.

**The problems found in an audit:**

- 14 IAM users with long-term access keys exist in the prod account so the CI server in tools can deploy. Three keys are over 400 days old.
- The cost vendor's role in prod trusts the vendor's account with no external ID.
- Developers in dev ask the platform team for every new Lambda role, waiting ~2 days each; ~30 requests a month.
- A bucket in logs is readable by "any principal in account 444455556666", an account nobody recognizes (a former contractor).
- 60 near-identical policies exist, one per project per team.

**The solution:**

| Problem | Fix | Section |
|---|---|---|
| Long-term keys for CI | CI uses OIDC → role in tools → `AssumeRole` into `prod-deploy` role in prod. All 14 users deleted | 1.2, 1.3 |
| Vendor role without external ID | Trust policy updated with `sts:ExternalId` from the vendor console | 1.4 |
| Role creation bottleneck | Developers can create `app-*` roles only with `DevBoundary` attached | 1.6 |
| Unknown external access | Access Analyzer (org-level external access) flagged the bucket; policy changed to `aws:PrincipalOrgID` | 1.8, 1.10 |
| 60 policies | Replaced by 3 ABAC policies keyed on `team` and `env` tags; tag changes restricted by SCP | 1.9 |
| Region sprawl | SCP denying everything outside us-east-1 and us-west-2 (with `NotAction` for global services) | 1.5, 1.8 |
| Over-permissioned roles | Unused access analyzer findings reviewed monthly; unused permissions removed | 1.10 |

**Outcome:** zero long-term access keys in prod. Role requests to the platform team fell from ~30 to ~2 a month. The policy count dropped from 60 to 3. Two months later a developer's laptop was compromised; the attacker got credentials valid for under an hour, scoped to dev, unable to leave the boundary.

**Lesson:** IAM at the Associate level isn't about writing one perfect policy. It's about layering: short-lived credentials, trust that is narrow, guardrails (SCPs, boundaries) that hold even when an individual policy is wrong, and tooling that tells you when access drifts.

---

## 3. Commands

Replace `111111111111` with your account ID. Get it with `ACCOUNT=$(aws sts get-caller-identity --query Account --output text)`.

### 3.1 Create a role with a trust policy that requires an external ID

`trust-extid.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111111111111:root" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "lab14-ext-8842" } }
  }]
}
```

```bash
aws iam create-role --role-name lab14-partner-read \
  --assume-role-policy-document file://trust-extid.json \
  --max-session-duration 3600 \
  --tags Key=Project,Value=lab14

aws iam attach-role-policy --role-name lab14-partner-read \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

- `--assume-role-policy-document`: the trust policy. `file://` reads it from disk.
- `--max-session-duration`: maximum seconds a session may last (3600 to 43200).
- `--tags`: tag roles like any resource; tags also feed ABAC.

Change the trust policy later with:

```bash
aws iam update-assume-role-policy --role-name lab14-partner-read \
  --policy-document file://trust-extid.json
```

### 3.2 Assume the role

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::111111111111:role/lab14-partner-read \
  --role-session-name alice-audit \
  --external-id lab14-ext-8842 \
  --duration-seconds 900
```

```json
{
    "Credentials": {
        "AccessKeyId": "ASIAXXXXXXXXXXXXXXXX",
        "SecretAccessKey": "wJalr...",
        "SessionToken": "IQoJb3JpZ2luX2Vj...",
        "Expiration": "2026-12-10T22:15:00+00:00"
    },
    "AssumedRoleUser": {
        "AssumedRoleId": "AROAXXXXXXXXXXXXXXXXX:alice-audit",
        "Arn": "arn:aws:sts::111111111111:assumed-role/lab14-partner-read/alice-audit"
    }
}
```

- `--role-session-name`: appears in the session ARN and CloudTrail.
- `--external-id`: must match the trust condition, or you get `AccessDenied`.
- `--duration-seconds`: 900 is the minimum; cannot exceed the role's maximum.

Use the credentials in the current shell:

```bash
read AK SK ST <<< $(aws sts assume-role \
  --role-arn arn:aws:iam::111111111111:role/lab14-partner-read \
  --role-session-name alice-audit --external-id lab14-ext-8842 \
  --query "Credentials.[AccessKeyId,SecretAccessKey,SessionToken]" --output text)
export AWS_ACCESS_KEY_ID=$AK AWS_SECRET_ACCESS_KEY=$SK AWS_SESSION_TOKEN=$ST
aws sts get-caller-identity          # now shows the assumed-role ARN
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
```

### 3.3 Let the CLI assume roles for you (profiles)

In `~/.aws/config`:

```ini
[profile partner]
role_arn = arn:aws:iam::111111111111:role/lab14-partner-read
source_profile = default
external_id = lab14-ext-8842
role_session_name = alice-audit
duration_seconds = 900
# mfa_serial = arn:aws:iam::111111111111:mfa/alice   (if the trust requires MFA)
```

```bash
aws s3 ls --profile partner
```

The CLI calls `AssumeRole`, caches the credentials under `~/.aws/cli/cache/` and refreshes them when they expire.

### 3.4 Session policies: scope down a session

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::111111111111:role/lab14-partner-read \
  --role-session-name scoped --external-id lab14-ext-8842 \
  --policy '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:ListAllMyBuckets","Resource":"*"}]}'
```

- `--policy`: inline session policy JSON. The session can now only list buckets, even though the role has `ReadOnlyAccess`.
- `--policy-arns arn=<policy-arn>`: the managed-policy form (up to 10).

### 3.5 Session tags

Requires `sts:TagSession` in the trust policy (section 4 adds it).

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::111111111111:role/lab14-abac \
  --role-session-name blue-dev \
  --tags Key=team,Value=blue
```

- `--tags`: become `aws:PrincipalTag/team` for this session.
- `--transitive-tag-keys team`: (optional) keep the tag if this session assumes another role (role chaining).

### 3.6 Permissions boundaries

```bash
aws iam create-policy --policy-name lab14-boundary \
  --policy-document file://boundary.json

aws iam put-role-permissions-boundary --role-name lab14-abac \
  --permissions-boundary arn:aws:iam::111111111111:policy/lab14-boundary

aws iam get-role --role-name lab14-abac --query "Role.PermissionsBoundary"
aws iam delete-role-permissions-boundary --role-name lab14-abac
```

- `create-role --permissions-boundary <arn>` sets it at creation time; `put-user-permissions-boundary` exists for users.

### 3.7 Validate policies with Access Analyzer

```bash
aws accessanalyzer validate-policy \
  --policy-type IDENTITY_POLICY \
  --policy-document file://abac-policy.json \
  --query "findings[].[findingType,issueCode,findingDetails]" --output table
```

- `--policy-type`: `IDENTITY_POLICY`, `RESOURCE_POLICY`, `SERVICE_CONTROL_POLICY` (and `RESOURCE_CONTROL_POLICY`).
- Empty output means no findings. Fail your CI job on any `ERROR` or `SECURITY_WARNING`.

Custom policy check (paid per call), "does the new version grant anything the old one didn't?":

```bash
aws accessanalyzer check-no-new-access \
  --policy-type IDENTITY_POLICY \
  --existing-policy-document file://policy-v1.json \
  --new-policy-document file://policy-v2.json
```

Returns `"result": "PASS"` or `"FAIL"` with reasons.

### 3.8 Simulate decisions

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111111111111:role/lab14-abac \
  --action-names ssm:GetParameter iam:CreateUser \
  --resource-arns "arn:aws:ssm:us-east-1:111111111111:parameter/lab14/blue/db-url" \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output table
```

With context keys (for conditions such as tags or MFA):

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111111111111:role/lab14-abac \
  --action-names ssm:GetParameter \
  --resource-arns "arn:aws:ssm:us-east-1:111111111111:parameter/lab14/red/db-url" \
  --context-entries \
    "ContextKeyName=aws:PrincipalTag/team,ContextKeyValues=blue,ContextKeyType=string" \
    "ContextKeyName=aws:ResourceTag/team,ContextKeyValues=red,ContextKeyType=string" \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output table
```

- `--context-entries`: supplies values the simulator can't know (tags, IP, MFA).
- `--permissions-boundary-policy-input-list`: test a candidate boundary as JSON.
- `simulate-custom-policy --policy-input-list file://x.json ...`: test unattached policies.

`EvalDecision` is `allowed`, `implicitDeny` or `explicitDeny`. `explicitDeny` plus `MatchedStatements` in the full JSON output tells you which statement blocked it.

### 3.9 Decode an "encoded authorization failure message"

Some services (notably EC2) return an encoded reason:

```bash
aws sts decode-authorization-message --encoded-message "<long string>" \
  --query DecodedMessage --output text | python3 -m json.tool
```

The caller needs `sts:DecodeAuthorizationMessage`. The output shows which policy type denied the request.

### 3.10 Unused access analyzer

```bash
aws accessanalyzer create-analyzer --analyzer-name lab14-unused \
  --type ACCOUNT_UNUSED_ACCESS \
  --configuration '{"unusedAccess":{"unusedAccessAge":90}}'

aws accessanalyzer list-findings-v2 \
  --analyzer-arn arn:aws:access-analyzer:us-east-1:111111111111:analyzer/lab14-unused \
  --query "findings[].[findingType,resource,status]" --output table
```

- `--type ACCOUNT_UNUSED_ACCESS`: finds unused roles, access keys, passwords and permissions. **This analyzer type is billed** per IAM role and user analyzed per month; delete it after the lab.
- Free alternative for one role: `generate-service-last-accessed-details` (Foundation Chapter 05).

### 3.11 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws iam create-role --assume-role-policy-document` | Create a role with its trust policy |
| `aws iam update-assume-role-policy` | Replace a role's trust policy |
| `aws sts assume-role` | Get temporary credentials for a role |
| `aws sts assume-role --external-id / --policy / --tags` | Third-party binding / session scope-down / session tags |
| `aws sts get-caller-identity` | Which principal am I right now |
| `aws sts decode-authorization-message` | Explain an encoded access-denied message |
| `aws iam put-role-permissions-boundary` | Cap a role's maximum permissions |
| `aws iam tag-role` | Add ABAC tags to a role |
| `aws iam simulate-principal-policy` | Test a real principal's policies |
| `aws iam simulate-custom-policy` | Test unattached policy JSON |
| `aws accessanalyzer validate-policy` | Lint a policy (free) |
| `aws accessanalyzer check-no-new-access` | Detect permission growth between versions (paid) |
| `aws accessanalyzer create-analyzer --type ACCOUNT_UNUSED_ACCESS` | Find unused access (paid) |

---

## 4. Hands-on lab

**Goal:** build an ABAC role with session tags, a permissions boundary and an external ID, then prove each control works. Everything here is free except optional step 9.

1. **Set variables.**

   ```bash
   export AWS_REGION=us-east-1
   ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
   ME=$(aws sts get-caller-identity --query Arn --output text)
   echo $ACCOUNT $ME
   ```

2. **Create two tagged SSM parameters** (Standard tier parameters are free):

   ```bash
   aws ssm put-parameter --name /lab14/blue/db-url --type String \
     --value "blue-db.internal" --tags Key=team,Value=blue
   aws ssm put-parameter --name /lab14/red/db-url --type String \
     --value "red-db.internal" --tags Key=team,Value=red
   ```

3. **Write the trust policy** `trust-abac.json`, allowing your own identity, requiring an external ID and permitting session tags:

   ```bash
   cat > trust-abac.json <<EOF
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "AWS": "$ME" },
       "Action": ["sts:AssumeRole", "sts:TagSession"],
       "Condition": { "StringEquals": { "sts:ExternalId": "lab14-ext-8842" } }
     }]
   }
   EOF
   ```

   If `$ME` is an assumed-role session ARN (for example from IAM Identity Center), use the account root ARN `arn:aws:iam::$ACCOUNT:root` instead; trust policies can't name session ARNs.

4. **Write the ABAC permission policy** `abac-policy.json`:

   ```bash
   cat > abac-policy.json <<EOF
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Sid": "ReadOwnTeamParams",
       "Effect": "Allow",
       "Action": ["ssm:GetParameter"],
       "Resource": "arn:aws:ssm:us-east-1:$ACCOUNT:parameter/lab14/*",
       "Condition": { "StringEquals": { "aws:ResourceTag/team": "\${aws:PrincipalTag/team}" } }
     }]
   }
   EOF
   aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY \
     --policy-document file://abac-policy.json
   ```

   Note the escaped `\$`, so the shell leaves the policy variable alone.

5. **Create the role, attach the policy, and add a boundary that allows only `ssm:GetParameter`** (step 8 shows that the boundary, not the identity policy, is the limit):

   ```bash
   aws iam create-role --role-name lab14-abac \
     --assume-role-policy-document file://trust-abac.json --tags Key=Project,Value=lab14
   aws iam put-role-policy --role-name lab14-abac --policy-name abac \
     --policy-document file://abac-policy.json

   cat > boundary.json <<EOF
   {"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"ssm:GetParameter","Resource":"*"}]}
   EOF
   aws iam create-policy --policy-name lab14-boundary --policy-document file://boundary.json
   aws iam put-role-permissions-boundary --role-name lab14-abac \
     --permissions-boundary arn:aws:iam::$ACCOUNT:policy/lab14-boundary
   ```

   Wait about 10 seconds for IAM to propagate.

6. **Prove the external ID check.** This should fail with `AccessDenied`:

   ```bash
   aws sts assume-role --role-arn arn:aws:iam::$ACCOUNT:role/lab14-abac \
     --role-session-name noext --tags Key=team,Value=blue
   ```

7. **Assume as team blue and test ABAC:**

   ```bash
   read AK SK ST <<< $(aws sts assume-role --role-arn arn:aws:iam::$ACCOUNT:role/lab14-abac \
     --role-session-name blue-dev --external-id lab14-ext-8842 --tags Key=team,Value=blue \
     --query "Credentials.[AccessKeyId,SecretAccessKey,SessionToken]" --output text)
   AWS_ACCESS_KEY_ID=$AK AWS_SECRET_ACCESS_KEY=$SK AWS_SESSION_TOKEN=$ST \
     aws ssm get-parameter --name /lab14/blue/db-url --query Parameter.Value   # works
   AWS_ACCESS_KEY_ID=$AK AWS_SECRET_ACCESS_KEY=$SK AWS_SESSION_TOKEN=$ST \
     aws ssm get-parameter --name /lab14/red/db-url                            # AccessDenied
   ```

   Repeat with `Value=red` and confirm the results flip. No policy changed; only a tag did.

8. **Prove the boundary.** Add `iam:ListRoles` to the role's identity policy, then try it as the role:

   ```bash
   aws iam put-role-policy --role-name lab14-abac --policy-name list-roles \
     --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"iam:ListRoles","Resource":"*"}]}'
   aws iam simulate-principal-policy \
     --policy-source-arn arn:aws:iam::$ACCOUNT:role/lab14-abac \
     --action-names iam:ListRoles --query "EvaluationResults[].EvalDecision"
   ```

   Expected: `implicitDeny`, because the boundary doesn't include `iam:ListRoles`. The identity policy alone isn't enough.

9. **(Optional, paid)** Create the unused access analyzer from section 3.10, look at findings after it finishes its first scan, then delete it in cleanup.

10. **Find your sessions in CloudTrail** (events take a few minutes to appear):

    ```bash
    aws cloudtrail lookup-events \
      --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole \
      --max-results 5 --query "Events[].[EventTime,Username]" --output table
    ```

## 5. Cleanup

Inline policies, boundary and attached policies must go before the role; the boundary policy can only be deleted once no role uses it.

```bash
aws iam delete-role-permissions-boundary --role-name lab14-abac
aws iam delete-role-policy --role-name lab14-abac --policy-name abac
aws iam delete-role-policy --role-name lab14-abac --policy-name list-roles
aws iam delete-role --role-name lab14-abac
aws iam delete-policy --policy-arn arn:aws:iam::$ACCOUNT:policy/lab14-boundary

# Role from section 3.1, if you created it
aws iam detach-role-policy --role-name lab14-partner-read \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam delete-role --role-name lab14-partner-read

aws ssm delete-parameters --names /lab14/blue/db-url /lab14/red/db-url

# Paid analyzer (step 9 / section 3.10): delete it, it bills monthly per analyzed identity
aws accessanalyzer delete-analyzer --analyzer-name lab14-unused

rm -f trust-abac.json trust-extid.json abac-policy.json boundary.json
# remove the [profile partner] section from ~/.aws/config if you added it
```

## 6. Common mistakes

- **Fixing only one half of a role.** `AssumeRole` denied: check the trust policy *and* the caller's `sts:AssumeRole` permission. Action denied after assuming: check permission policies, boundary, session policy and SCPs.
- **Thinking a boundary grants access.** It only caps. Identity policy ∩ boundary is what you get.
- **Using `aws:SourceIp` with VPC endpoints or AWS-service calls.** Requests through a gateway or interface endpoint carry a private IP; use `aws:SourceVpce`/`aws:SourceVpc`.
- **`Bool` instead of `BoolIfExists` for MFA denies.** Long-term key requests have no MFA key at all and slip through.
- **Trusting `arn:aws:iam::<account>:root` and assuming it means only the root user.** It means "the whole account, subject to that account's own IAM policies".
- **External ID chosen by the customer, or reused across customers.** It must be generated by the vendor and unique per customer.
- **ABAC without protecting tags.** If users can `ssm:AddTagsToResource` or `iam:TagRole` freely, they can grant themselves access. Restrict tag changes with `aws:RequestTag`/`aws:TagKeys` conditions or SCPs.
- **Expecting an SCP to affect the management account or a service-linked role.** It doesn't.
- **Wildcard `iam:PassRole`.** Lets a user hand any role, including admin, to a Lambda or EC2 they control. Scope `PassRole` to specific role ARNs and use `iam:PassedToService`.
- **Treating the simulator as final.** It can't fully reproduce SCPs, RCPs and all resource policies; verify with a real call.

## 7. Review questions

1. A developer has `AdministratorAccess` attached but gets `AccessDenied` on `s3:PutObject`. List four policy types that could cause this.
2. Account A's role must read objects in account B's bucket using a bucket policy. What must exist in account A and what in account B?
3. *Scenario (SAA):* A company uses a third-party SaaS that needs read access to CloudWatch in the company's account. The security team worries another customer of the SaaS could trick it into reading their data. What should the trust policy include?
4. *Scenario (SOA):* Developers must be able to create IAM roles for their Lambda functions without being able to escalate privileges. What is the most operationally efficient solution?
5. *Scenario (DVA):* A batch job uses one role but must, for each tenant, only touch that tenant's S3 prefix. Without creating a role per tenant, how?
6. What's wrong with `"Condition": {"Bool": {"aws:MultiFactorAuthPresent": "false"}}` in a Deny statement?
7. *Scenario (SAA):* An S3 bucket must be readable by every account in the company's AWS Organization and by nobody else, even as accounts are added. Which condition key?
8. Two teams share one ABAC policy. What two additional controls are needed to keep ABAC secure?

<details>
<summary>Answers</summary>

1. An SCP on the account or OU, a permissions boundary on the user/role, a session policy (if a role session), an explicit deny in the bucket policy (or an RCP, or a KMS key policy if the object is SSE-KMS encrypted). Any explicit deny anywhere wins.
2. Account A: the role's identity policy allows `s3:GetObject` on B's bucket ARN. Account B: the bucket policy allows A's role as `Principal` for `s3:GetObject`. Cross-account needs both sides.
3. A `sts:ExternalId` condition with a unique ID generated by the vendor for this customer (confused-deputy protection), plus the vendor's account as the only principal.
4. Permissions boundaries: allow `iam:CreateRole` only with the `iam:PermissionsBoundary` condition set to a developer boundary policy, deny boundary removal and edits to the boundary policy, and scope `iam:PassRole`.
5. Session policies: assume the role per tenant passing `--policy` that allows only `arn:aws:s3:::bucket/tenant-123/*` (or session tags plus an ABAC policy using `${aws:PrincipalTag/tenant}`).
6. Requests made with long-term access keys don't carry the key at all, so `Bool ... false` doesn't match and the deny doesn't apply. Use `BoolIfExists` with `false`.
7. `aws:PrincipalOrgID` in the bucket policy, with `Principal: "*"`.
8. Prevent principals from changing their own tags and resource tags (deny `iam:TagRole`/`UntagRole`, service tag actions, or restrict with `aws:TagKeys`/`aws:RequestTag`), and enforce correct tags at resource creation with `aws:RequestTag` conditions. Also verify every action you rely on supports `aws:ResourceTag`.

</details>

## Key takeaways

- A role is a trust policy (who can become it) plus permission policies (what it can do). Debug both.
- STS hands out temporary `ASIA...` credentials; prefer them everywhere over long-term keys.
- Cross-account access needs an allow on both sides. External IDs stop confused-deputy attacks against third-party vendors; `aws:SourceArn`/`aws:SourceAccount` do the same for AWS services.
- Effective permissions = identity policies ∩ boundary ∩ SCPs ∩ session policy, minus any explicit deny.
- Condition keys and ABAC tags let a few policies scale to many teams, as long as tags themselves are protected.
- Validate with Access Analyzer, test with the simulator, and confirm with a real call.

**Previous:** [Chapter 13 · Messaging: SQS, SNS and EventBridge](13-messaging-sqs-sns-eventbridge.md) · **Next:** [Chapter 15 · CloudWatch in Depth: Logs, Dashboards and Alerting](15-cloudwatch-in-depth.md)
