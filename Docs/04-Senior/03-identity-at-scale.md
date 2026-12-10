# Chapter 03 · Identity at Scale: IAM Identity Center and Federation

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md), [Associate Chapter 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md), [Professional Chapter 09 · Secrets and Configuration](../03-Professional/09-secrets-and-configuration.md)
> **Exam relevance:** Solutions Architect Professional (SAP-C02), Domain 1 (cross-account access, federated identity, IAM Identity Center); Security Specialty, Domain 4 (Identity and Access Management)

## Learning objectives

By the end of this chapter you can:

- Explain why identity is the first thing to centralise in a multi-account organization.
- Connect IAM Identity Center to an external identity provider (Microsoft Entra ID, Okta) with SAML 2.0 and SCIM, and know what breaks.
- Design permission sets and account assignments that scale to hundreds of accounts.
- Implement attribute-based access control (ABAC) with Identity Center attributes.
- Design break-glass access that works when the identity provider is down.
- Build a plan to eliminate IAM users, for humans and for machines.
- Log in with `aws sso login`, and choose the right cross-account role pattern for workloads and pipelines.

---

## 1. Theory

### 1.1 The problem with identity in many accounts

In a single account, IAM users are tolerable. In an organization with 50 accounts, they are a disaster:

```
  Without central identity                        With IAM Identity Center
  ------------------------                        ------------------------
  alice  -> IAM user in acct A (key 1)            alice (in Entra ID / Okta)
         -> IAM user in acct B (key 2)                 |  SAML (login) + SCIM (sync)
         -> IAM user in acct C (key 3)                 v
  bob    -> IAM user in acct A ...                IAM Identity Center
  leaver -> forgotten user in acct D, key active      |  permission sets
                                                      v
  N people x M accounts credentials               temporary role sessions in each account
  offboarding = hunt through every account        offboarding = disable in IdP, done
```

The goals of identity at scale:

1. **One identity per person**, owned by the corporate identity provider (IdP) that HR already manages.
2. **No long-lived credentials** for humans. Every session is temporary.
3. **Access defined once**, as code, and applied to many accounts.
4. **Joiner/mover/leaver** handled automatically by the IdP.
5. **Auditable**: every action in CloudTrail traces back to a named human.

### 1.2 IAM Identity Center architecture

**IAM Identity Center** (formerly AWS SSO) is the AWS service for workforce access to many accounts and applications.

| Component | What it is |
|---|---|
| **Instance** | One organization instance per organization, homed in one region you choose. (Account instances exist for standalone use with specific applications.) |
| **Identity source** | Where users and groups come from: the built-in Identity Center directory, Active Directory (AWS Managed Microsoft AD or AD Connector), or an **external IdP** via SAML 2.0 |
| **Identity store** | Identity Center's copy of users and groups (populated by SCIM, AD sync or manual creation) |
| **Permission set** | A template of IAM policies (managed, inline, customer managed references, permissions boundary) plus a session duration |
| **Account assignment** | (principal: user or group) x (permission set) x (account) |
| **Provisioned role** | When you assign, Identity Center creates an IAM role in the target account named `AWSReservedSSO_<PermissionSet>_<suffix>` |
| **AWS access portal** | The start URL (`https://d-xxxxxxxxxx.awsapps.com/start` or a custom alias) where users pick account and role |

```
  Entra ID / Okta                IAM Identity Center (home region)         Member accounts
  +-------------+   SCIM push    +-----------------------------+
  | Users       | -------------> | Identity store              |
  | Groups      |                |  users, groups              |
  +-------------+                |                             |   provisions   +-------------------+
        ^                        | Permission sets             | ------------>  | IAM role          |
        | SAML assertion         |  DevReadOnly, PlatformAdmin |                | AWSReservedSSO_.. |
        |                        | Assignments                 |                +-------------------+
   user logs in at portal        |  group x permset x account  |                   ^
                                 +-----------------------------+                   | temporary creds
                                                                     user / CLI ---+
```

**Delegate administration.** Register a member account (an identity or shared services account) as delegated administrator for Identity Center so day-to-day administration does not need the management account. One limit: a delegated admin cannot manage permission sets provisioned into the management account itself, which is another reason to keep people out of it.

### 1.3 Connecting an external IdP: SAML and SCIM

Two protocols do two different jobs. Confusing them is the most common design error.

| | SAML 2.0 | SCIM 2.0 |
|---|---|---|
| Purpose | **Authentication**: proves who the user is at login | **Provisioning**: creates, updates, deletes users and groups in Identity Center |
| Direction | Browser carries a signed assertion from IdP to AWS | IdP calls the Identity Center SCIM endpoint |
| When | Every login | Continuously, on a schedule or on change |
| Without it | Nobody can log in | Users and groups must be created manually in Identity Center, and assignments reference IDs that do not exist |

Setup outline (same shape for Entra ID and Okta, both have a gallery application for Identity Center):

1. In Identity Center, change the identity source to **External identity provider**. Download the AWS SAML metadata (ACS URL, issuer).
2. In the IdP, add the IAM Identity Center application. Upload the AWS metadata; download the IdP metadata and upload it to Identity Center.
3. In Identity Center, **enable automatic provisioning**: it shows a SCIM endpoint and an access token. Paste both into the IdP provisioning settings.
4. Assign IdP groups to the application (only assigned users and groups are provisioned).
5. Make sure the SAML `NameID` (usually email or UPN) matches the `userName` SCIM sends. A mismatch means the user logs in and Identity Center cannot find them.

**Things that break in practice:**

| Issue | Detail |
|---|---|
| **SCIM token expiry** | The access token is valid for a limited time (one year at the time of writing). When it expires, provisioning silently stops: new joiners cannot log in, leavers are not removed. Put the expiry date in a calendar and monitor it. |
| **Nested groups** | Identity Center does not flatten nested groups from Entra ID. Assign the leaf groups. |
| **Provisioning lag** | Entra ID's provisioning cycle runs periodically (tens of minutes). A new joiner may wait; an urgent removal should disable the user in Identity Center directly as well. |
| **Changing identity source** | Switching from the built-in directory to an external IdP can delete existing users and assignments. Plan it as a migration. |
| **Attribute mapping** | Users without required attributes (for example, missing email or display name) fail to provision. |

### 1.4 Permission sets: designing for scale

A permission set is defined once and provisioned into each account where it is assigned. Every account where it is used gets its own IAM role.

Design patterns:

| Pattern | Example | Notes |
|---|---|---|
| **Job-function sets** | `ReadOnly`, `Developer`, `Operator`, `PlatformAdmin`, `SecurityAudit`, `BillingViewer` | A small catalogue (10-20 sets), not one per person |
| **AWS managed + inline deny** | `PowerUserAccess` plus an inline policy denying IAM and network changes | Quick start, easy to reason about |
| **Customer managed policy references** | The permission set references a policy *name*; each account has its own version of that policy | Lets the same permission set mean "access to this account's KMS key ARN" |
| **Permissions boundary** | Attach a boundary to the permission set | Developers can create roles for their apps, but those roles cannot exceed the boundary |
| **Session duration** | 1 hour for admin, up to 12 hours for read-only | Shorter sessions limit the value of a stolen token |

**Assign to groups, never to users.** A user-level assignment is invisible to whoever manages the IdP and survives role changes. Groups named after the access they grant (`aws-payments-prod-operator`) make IdP access reviews meaningful.

**Scale math:** 20 permission sets x 200 accounts x a handful of groups is thousands of assignments. Do it as code: Terraform (`aws_ssoadmin_account_assignment`), CloudFormation (`AWS::SSO::Assignment`) or CDK, driven by a mapping such as "OU Workloads/Prod gets group X with Operator". Some teams build an assignment pipeline that reads account tags and assigns automatically when an account is vended (Chapter 14).

### 1.5 Attribute-based access control (ABAC)

Role-based access control (RBAC) means one permission set per team per resource set; it multiplies. **ABAC** uses tags instead: "you can touch resources whose `team` tag equals your `team` attribute".

Identity Center supports ABAC through **attributes for access control**: user attributes from the identity store (populated by SCIM) or from the SAML assertion become **session tags** on the role session.

```
   IdP user attribute  costCenter = "cc-4410"
          |  SCIM / SAML
          v
   Identity Center attribute mapping  CostCenter <- ${path:enterprise.costCenter}
          |
          v
   Role session tag   aws:PrincipalTag/CostCenter = "cc-4410"
          |
          v
   Policy condition   aws:ResourceTag/CostCenter == aws:PrincipalTag/CostCenter
```

An ABAC policy in a permission set:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageOwnCostCenterInstances",
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances", "ec2:RebootInstances"],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/CostCenter": "${aws:PrincipalTag/CostCenter}" }
      }
    },
    {
      "Sid": "DenyRetagging",
      "Effect": "Deny",
      "Action": ["ec2:CreateTags", "ec2:DeleteTags"],
      "Resource": "*",
      "Condition": { "Null": { "aws:ResourceTag/CostCenter": "false" } }
    }
  ]
}
```

**Trade-offs:**

| ABAC strengths | ABAC weaknesses |
|---|---|
| One permission set serves many teams | Only as good as tag hygiene; untagged resources fall outside |
| New team = new attribute value, no new policy | Not every action supports resource tag conditions; check the service authorisation reference |
| Access follows HR data automatically | Users who can change tags can grant themselves access: deny tag changes (as above) and enforce tags with tag policies and SCPs |

Most organisations combine them: RBAC for **what kind** of access (job function), ABAC for **which** resources inside a shared account.

### 1.6 Break-glass access

Identity Center depends on your IdP, on Identity Center's home region and on network access to both. If Okta or Entra ID has an outage, or a misconfiguration breaks SAML, **nobody can log in to AWS**, possibly in the middle of an incident.

Break-glass design:

| Element | Recommendation |
|---|---|
| Identities | Two IAM users (or roles assumable only by them) in a dedicated, locked-down account or in the management account, with admin access via `OrganizationAccountAccessRole` or equivalent roles in every account |
| Authentication | Strong password plus FIDO2 hardware MFA; passwords and keys sealed (physical safe or split knowledge between two people) |
| No access keys | Console only, or keys generated only during an emergency |
| SCP exemptions | The break-glass role is exempt from region and other restrictive SCPs (Chapter 02) |
| Alerting | EventBridge rule on `ConsoleLogin` (and any API activity) by these principals, paging the security team immediately |
| Testing | Log in on a schedule (quarterly) to prove it works; rotate afterwards |
| Process | Documented criteria for use; post-use review |

**Root users.** With **centralised root access management** (late 2024), the management account (or a delegated admin) can remove root credentials from member accounts entirely and perform the few root-only tasks (such as unlocking a bucket policy that denies everyone) with short-lived, task-scoped privileged sessions via `sts assume-root`. This removes hundreds of root passwords and MFA devices from your threat model. Keep the management account's root user protected with hardware MFA in a safe.

### 1.7 Eliminating IAM users

IAM users with access keys are the most common root cause of AWS breaches. The senior goal is **zero IAM users except break-glass**, enforced by an SCP denying `iam:CreateUser` and `iam:CreateAccessKey` outside an exceptions OU.

| Who uses the IAM user today | Replacement |
|---|---|
| Humans (console and CLI) | Identity Center + `aws sso login` |
| Code on EC2, ECS, EKS, Lambda | Instance profiles, task roles, IRSA / EKS Pod Identity, execution roles |
| CI/CD in GitHub Actions, GitLab, etc. | OIDC federation to an IAM role (no stored secret) |
| On-premises servers and appliances | **IAM Roles Anywhere** (X.509 certificates from your PKI exchanged for temporary credentials) |
| Third-party SaaS that needs access | Cross-account role with an `ExternalId` |
| Truly legacy tool that cannot use any of the above | An IAM user in an exceptions account, minimum permissions, key rotation, alarms; documented with an end date |

Migration plan: run the credential report, sort by `access_key_last_used_date`, kill unused keys first (they are pure risk), then migrate by consumer type.

### 1.8 Cross-account role patterns

Workloads and pipelines (not humans) still need to cross accounts. The building block is `sts:AssumeRole` with a trust policy.

**Pattern 1: hub-and-spoke deployment.** A pipeline role in the Deployments account assumes a deploy role in each workload account.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::222233334444:role/pipeline-deployer" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "aws:PrincipalOrgID": "o-abc123" } }
  }]
}
```

**Pattern 2: any role in the org with a specific tag or path.** Useful for central tooling: trust the account root but require `aws:PrincipalOrgID` and `aws:PrincipalTag/team`.

**Pattern 3: third party (confused deputy protection).** Require an `ExternalId` unique per customer:

```json
"Condition": { "StringEquals": { "sts:ExternalId": "larkspur-7f3c9a" } }
```

**Pattern 4: trusting Identity Center roles from resource policies.** The provisioned role name has a random suffix that changes if the permission set is re-provisioned after deletion. Match it with a wildcard:

```json
"Condition": {
  "ArnLike": {
    "aws:PrincipalArn": "arn:aws:iam::*:role/aws-reserved/sso.amazonaws.com/*/AWSReservedSSO_SecurityAudit_*"
  }
}
```

**Pattern 5: resource-based policies instead of roles.** For S3, KMS, SQS, Secrets Manager and others, granting the other account's role directly in the resource policy avoids role hops; combine with RCPs (Chapter 02) for the perimeter.

Pitfalls:

- **Role chaining** (assuming a role from an assumed-role session) caps the session at one hour, whatever `MaxSessionDuration` says.
- Trusting `arn:aws:iam::ACCOUNT:root` trusts **every** principal in that account whose own policy allows `sts:AssumeRole` on your role. Add conditions.
- Always set `--role-session-name` to something traceable (pipeline run ID, user name); CloudTrail shows it.

### 1.9 Failure modes

| Failure | Impact | Mitigation |
|---|---|---|
| IdP outage or broken SAML certificate | No human access to AWS | Break-glass; monitor IdP certificate expiry |
| SCIM token expired | Leavers keep access in Identity Center, joiners cannot log in | Calendar plus monitoring; disable in both places for urgent leavers |
| Identity Center home region impaired | Portal and new sessions affected | Break-glass path that does not depend on Identity Center; check current multi-region options in the docs |
| Permission set edited in console, drifted from code | Unreviewed privilege | Manage as code; detect drift |
| Over-broad `AdministratorAccess` assigned to a large group | Every member is an admin everywhere | Small admin group, short sessions, separate prod admin permission set |
| Tag-based ABAC without tag protection | Privilege escalation by retagging | Deny tag changes; tag policies |

---

## 2. Real-world scenario

### "Cobalt Health": 900 people, 70 accounts, 640 IAM users

**The company:** a health-tech provider, HIPAA-regulated. Microsoft Entra ID is the corporate directory. 70 AWS accounts in an organization, but each with its own IAM users. A penetration test found a developer's access key in a public Git repository, still active, with `PowerUserAccess` in a prod account.

**Design review options:**

| Option | Description | Pros | Cons |
|---|---|---|---|
| A: Rotate keys, enforce MFA on IAM users | Keep IAM users, add policies | Fast | 640 users x 70 accounts remains; leavers still manual |
| B: SAML federation directly to IAM roles in each account | Entra ID enterprise app per account, IAM SAML provider in each | No IAM users | 70 SAML providers and role mappings to maintain; poor CLI experience |
| C: IAM Identity Center with Entra ID (SAML + SCIM) | Central permission sets and group assignments as code | One integration; automatic joiner/leaver; good CLI (`aws sso login`); CloudTrail shows user identity | SCIM limitations (no nested groups); dependency on Entra ID requires break-glass |

**Decision: Option C**, with these specifics:

| Element | Design |
|---|---|
| Identity source | Entra ID via SAML; SCIM provisioning of groups prefixed `aws-` only |
| Permission sets | 12, including `ReadOnly` (12h), `Developer` (8h, permissions boundary), `ProdOperator` (2h), `PlatformAdmin` (1h), `SecurityAudit`, `PHIDataAccess` (1h, requires a separate approved group) |
| Assignments | Terraform, mapping OUs to groups; new accounts get baseline assignments automatically |
| ABAC | `CostCenter` and `Team` attributes for shared analytics accounts |
| Machines | GitHub Actions via OIDC; on-prem lab instruments via IAM Roles Anywhere |
| Break-glass | Two IAM users in the management account, FIDO2 keys in two safes, EventBridge alert to on-call security, quarterly test |
| Root | Centralised root access management; member account root credentials removed |
| Guardrail | SCP denying `iam:CreateUser`/`iam:CreateAccessKey` outside an Exceptions OU |

**Outcome after five months:** IAM users from 640 to 2 (break-glass) plus 4 documented exceptions for a legacy vendor tool. Offboarding time from "days, often incomplete" to "minutes, automatic". The HIPAA auditor accepted IdP group membership reviews as access evidence for all 70 accounts.

**Lesson:** the hard part was not configuring Identity Center; it was the 4 exceptions and the break-glass design. A senior engineer plans for the failure of the new central dependency on day one.

---

## 3. Commands

These commands assume an organization instance of IAM Identity Center is enabled (console: IAM Identity Center, Enable) and that you run them from the management account or the delegated administrator, in the Identity Center home region.

### 3.1 Find the instance and identity store

```bash
aws sso-admin list-instances
INSTANCE_ARN=$(aws sso-admin list-instances --query "Instances[0].InstanceArn" --output text)
IDSTORE_ID=$(aws sso-admin list-instances --query "Instances[0].IdentityStoreId" --output text)
```

- `InstanceArn`: needed by every `sso-admin` call.
- `IdentityStoreId` (`d-xxxxxxxxxx`): needed by every `identitystore` call.

### 3.2 Users and groups (built-in directory)

With an external IdP, SCIM creates these; you only create them by hand when using the built-in directory.

```bash
USER_ID=$(aws identitystore create-user \
  --identity-store-id "$IDSTORE_ID" \
  --user-name alice \
  --display-name "Alice Ng" \
  --name GivenName=Alice,FamilyName=Ng \
  --emails Value=alice@example.com,Type=work,Primary=true \
  --query UserId --output text)

GROUP_ID=$(aws identitystore create-group \
  --identity-store-id "$IDSTORE_ID" \
  --display-name aws-sandbox-readonly \
  --description "Read-only access to sandbox accounts" \
  --query GroupId --output text)

aws identitystore create-group-membership \
  --identity-store-id "$IDSTORE_ID" \
  --group-id "$GROUP_ID" \
  --member-id UserId="$USER_ID"
```

- `--member-id UserId=...`: shorthand for the member structure.

### 3.3 Create a permission set

```bash
PS_ARN=$(aws sso-admin create-permission-set \
  --instance-arn "$INSTANCE_ARN" \
  --name ReadOnlyNoSecrets \
  --description "ReadOnlyAccess minus secret values" \
  --session-duration PT4H \
  --query "PermissionSet.PermissionSetArn" --output text)

aws sso-admin attach-managed-policy-to-permission-set \
  --instance-arn "$INSTANCE_ARN" \
  --permission-set-arn "$PS_ARN" \
  --managed-policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

cat > deny-secrets.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": ["secretsmanager:GetSecretValue", "ssm:GetParameter*", "kms:Decrypt"],
    "Resource": "*"
  }]
}
EOF

aws sso-admin put-inline-policy-to-permission-set \
  --instance-arn "$INSTANCE_ARN" \
  --permission-set-arn "$PS_ARN" \
  --inline-policy file://deny-secrets.json
```

- `--session-duration`: ISO 8601 duration, `PT1H` to `PT12H`.
- `attach-managed-policy-to-permission-set`: AWS managed policies. For your own policies that exist in each account, use `attach-customer-managed-policy-reference-to-permission-set --customer-managed-policy-reference Name=MyPolicy,Path=/`.
- `put-inline-policy-to-permission-set`: one inline policy per permission set.

### 3.4 Assign a group to an account

```bash
aws sso-admin create-account-assignment \
  --instance-arn "$INSTANCE_ARN" \
  --target-id 111122223333 \
  --target-type AWS_ACCOUNT \
  --permission-set-arn "$PS_ARN" \
  --principal-type GROUP \
  --principal-id "$GROUP_ID"
```

The call is asynchronous; it returns a request ID:

```bash
aws sso-admin describe-account-assignment-creation-status \
  --instance-arn "$INSTANCE_ARN" \
  --account-assignment-creation-request-id <RequestId>
```

When it shows `SUCCEEDED`, the `AWSReservedSSO_ReadOnlyNoSecrets_*` role exists in the account.

### 3.5 Re-provision after changing a permission set

```bash
aws sso-admin provision-permission-set \
  --instance-arn "$INSTANCE_ARN" \
  --permission-set-arn "$PS_ARN" \
  --target-type ALL_PROVISIONED_ACCOUNTS
```

Editing a permission set does not update existing roles until you provision it (the console does this for you; the API does not).

### 3.6 ABAC attributes

```bash
cat > abac.json <<'EOF'
{
  "AccessControlAttributes": [
    { "Key": "CostCenter", "Value": { "Source": ["${path:enterprise.costCenter}"] } },
    { "Key": "Team",       "Value": { "Source": ["${path:enterprise.department}"] } }
  ]
}
EOF

aws sso-admin create-instance-access-control-attribute-configuration \
  --instance-arn "$INSTANCE_ARN" \
  --instance-access-control-attribute-configuration file://abac.json
```

- `Key`: the session tag name your policies use as `aws:PrincipalTag/<Key>`.
- `Source`: the identity store attribute path. The quoted heredoc stops the shell expanding `${...}`.

### 3.7 Configure and use CLI login

```bash
aws configure sso
```

The wizard asks for a session name, the start URL, the Identity Center region and scopes, opens a browser to authorise, then lets you pick an account and role. It writes `~/.aws/config`:

```ini
[sso-session corp]
sso_start_url = https://d-1234567890.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access

[profile sandbox-ro]
sso_session = corp
sso_account_id = 111122223333
sso_role_name = ReadOnlyNoSecrets
region = us-east-1
```

Daily use:

```bash
aws sso login --sso-session corp          # one browser login, valid for all profiles using this session
aws sts get-caller-identity --profile sandbox-ro
aws s3 ls --profile sandbox-ro
aws sso logout
```

- On a machine without a browser, `aws sso login --use-device-code` prints a code to enter on another device.
- `aws configure export-credentials --profile sandbox-ro --format env` prints temporary credentials for tools that cannot read SSO profiles.

### 3.8 Cross-account assume-role and OIDC provider for CI

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::111122223333:role/deploy \
  --role-session-name "pipeline-run-4821" \
  --external-id larkspur-7f3c9a \
  --duration-seconds 3600

aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

- `--external-id`: only for roles whose trust policy requires it (third-party pattern).
- The OIDC provider lets GitHub Actions assume a role whose trust policy checks `token.actions.githubusercontent.com:sub` (for example `repo:my-org/my-repo:ref:refs/heads/main`).

### 3.9 Centralised root access management

```bash
aws organizations enable-aws-service-access --service-principal iam.amazonaws.com
aws iam enable-organizations-root-credentials-management
aws iam enable-organizations-root-sessions
aws iam list-organizations-features

aws sts assume-root \
  --target-principal 111122223333 \
  --task-policy-arn arn=arn:aws:iam::aws:policy/root-task/IAMAuditRootUserCredentials
```

- `assume-root`: a short-lived root session in a member account, limited to the named task policy.

### 3.10 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws sso-admin list-instances` | Instance ARN and identity store ID |
| `aws identitystore create-user` / `create-group` / `create-group-membership` | Manage built-in directory identities |
| `aws sso-admin create-permission-set` | Define a permission set |
| `aws sso-admin attach-managed-policy-to-permission-set` | Add an AWS managed policy |
| `aws sso-admin put-inline-policy-to-permission-set` | Add an inline policy |
| `aws sso-admin create-account-assignment` | Grant a group a permission set in an account |
| `aws sso-admin provision-permission-set` | Push permission set changes to accounts |
| `aws sso-admin create-instance-access-control-attribute-configuration` | Enable ABAC attributes |
| `aws configure sso` / `aws sso login` / `aws sso logout` | CLI login with Identity Center |
| `aws sts assume-role` | Cross-account role session |
| `aws iam create-open-id-connect-provider` | OIDC federation for CI |
| `aws iam enable-organizations-root-credentials-management` / `aws sts assume-root` | Centralised root access |

---

## 4. Hands-on lab

**Goal:** give a user read-only, secret-free access to an account through Identity Center and use it from the CLI. Cost: IAM Identity Center is free.

**Prerequisites:** the organization from Chapter 02 (a personal learning account). You can assign to the management account itself or to a member account you kept.

1. In the console, open IAM Identity Center in us-east-1 and choose **Enable**. Keep the built-in Identity Center directory as the identity source.

2. Run section 3.1 to capture `INSTANCE_ARN` and `IDSTORE_ID`. Note the AWS access portal URL from the console dashboard.

3. Create user `alice` (use an email address you can read), the group `aws-sandbox-readonly`, and the membership (section 3.2).

4. In the console, open the user and choose **Reset password**, then **Generate a one-time password**. Note it.

5. Create the `ReadOnlyNoSecrets` permission set with both policies (section 3.3).

6. Assign the group to your target account (section 3.4). Poll until `SUCCEEDED`.

7. Verify the role exists in the target account:

   ```bash
   aws iam list-roles --path-prefix /aws-reserved/sso.amazonaws.com/ \
     --query "Roles[].RoleName"
   ```

8. Open the access portal URL in a private browser window and log in as `alice` (set a password and register an MFA device when prompted). Confirm you see the account and the role.

9. Run `aws configure sso` (section 3.7) as alice, create profile `sandbox-ro`, then:

   ```bash
   aws sts get-caller-identity --profile sandbox-ro
   aws ec2 describe-vpcs --profile sandbox-ro --query "Vpcs[].VpcId"
   aws secretsmanager list-secrets --profile sandbox-ro            # allowed (metadata)
   aws ssm get-parameter --name /any/param --profile sandbox-ro    # AccessDenied from the inline deny
   ```

   Note how the ARN from `get-caller-identity` contains `AWSReservedSSO_ReadOnlyNoSecrets` and the session name is `alice`.

10. In CloudTrail Event history (target account), find a `ListSecrets` event and confirm `userIdentity` shows the role session for alice.

11. Change the session duration to `PT1H` with `aws sso-admin update-permission-set --instance-arn "$INSTANCE_ARN" --permission-set-arn "$PS_ARN" --session-duration PT1H`, then run `provision-permission-set` (section 3.5).

12. Design exercise: write the permission set catalogue (names, policies, session durations, which OUs) for a company with platform, product and data teams plus auditors. Include a break-glass section.

## 5. Cleanup

Delete in dependency order: assignments, then permission sets, then users and groups.

```bash
aws sso-admin delete-account-assignment \
  --instance-arn "$INSTANCE_ARN" --target-id 111122223333 --target-type AWS_ACCOUNT \
  --permission-set-arn "$PS_ARN" --principal-type GROUP --principal-id "$GROUP_ID"
# wait until describe-account-assignment-deletion-status shows SUCCEEDED

aws sso-admin delete-permission-set --instance-arn "$INSTANCE_ARN" --permission-set-arn "$PS_ARN"

MEMBERSHIP_ID=$(aws identitystore list-group-memberships --identity-store-id "$IDSTORE_ID" \
  --group-id "$GROUP_ID" --query "GroupMemberships[0].MembershipId" --output text)
aws identitystore delete-group-membership --identity-store-id "$IDSTORE_ID" --membership-id "$MEMBERSHIP_ID"
aws identitystore delete-group --identity-store-id "$IDSTORE_ID" --group-id "$GROUP_ID"
aws identitystore delete-user --identity-store-id "$IDSTORE_ID" --user-id "$USER_ID"

aws sso logout
rm -f deny-secrets.json abac.json
```

If you created the ABAC configuration, remove it with `aws sso-admin delete-instance-access-control-attribute-configuration --instance-arn "$INSTANCE_ARN"`. You can leave Identity Center enabled (free) for later chapters, or delete the instance from the console settings. Remove the `[profile sandbox-ro]` and `[sso-session corp]` blocks from `~/.aws/config`. Nothing in this lab costs money.

## 6. Common mistakes

- **Assigning permission sets to individual users.** Assign to groups so the IdP controls access.
- **Confusing SAML and SCIM.** SAML logs people in; SCIM keeps the user and group list in sync. You need both.
- **Letting the SCIM token expire.** Provisioning stops silently.
- **No break-glass, or untested break-glass.** The day the IdP fails is the day you need AWS most.
- **One giant `AdministratorAccess` permission set everywhere.** Separate prod admin from non-prod and keep sessions short.
- **Editing permission sets in the console when they are managed as code.** Drift, then a surprise rollback on the next apply.
- **Hard-coding the `AWSReservedSSO_..._<suffix>` role ARN** in bucket or key policies. Use `ArnLike` with a wildcard on the suffix.
- **ABAC without protecting tags.** Users who can change tags can grant themselves access.
- **Keeping IAM users "just for the CLI".** `aws sso login` makes them unnecessary.

## 7. Review questions

1. What do SAML and SCIM each do in an Identity Center integration with Entra ID?
2. Why assign permission sets to groups rather than users?
3. What happens in each member account when you create an account assignment?
4. *Scenario:* An engineer leaves on Friday. Okta disables the account at 17:00. At 17:20 they still have an active CLI session. Is this possible, and how do you limit the exposure?
5. *Scenario:* A shared analytics account holds data for 15 business units. Each unit's analysts may only access their own S3 prefixes and Glue tables. Compare RBAC and ABAC solutions.
6. *Scenario (SAP-style):* A company uses Okta and has 200 accounts. It wants to give a central security team read-only access to all accounts, including new ones, with the least ongoing effort. What do you do?
7. Design a break-glass procedure for an organization whose only identity source is an external IdP.
8. List replacements for IAM users for four kinds of consumers.

<details>
<summary>Answers</summary>

1. SAML authenticates the user at login (the IdP sends a signed assertion). SCIM provisions users and groups from the IdP into the Identity Center identity store and keeps them in sync.
2. The IdP then controls access through group membership, access reviews in the IdP are meaningful, and access changes automatically when people move teams.
3. Identity Center provisions an IAM role named `AWSReservedSSO_<PermissionSet>_<suffix>` with the permission set's policies and a trust policy for the Identity Center SAML provider.
4. Yes: existing role sessions remain valid until they expire (up to the permission set session duration). Limit exposure with short session durations for sensitive permission sets, disabling the user directly in Identity Center as well as the IdP, and, for urgent cases, revoking active sessions (for example with an IAM policy denying sessions issued before a time via `aws:TokenIssueTime`).
5. RBAC: 15 permission sets (or customer managed policies per unit), one per business unit, assigned to 15 groups: simple but multiplies with every new unit. ABAC: one permission set with conditions comparing `aws:PrincipalTag/BusinessUnit` to resource tags or prefix variables, attributes from Okta/Entra: scales, but requires disciplined tagging and protection against retagging, and some actions do not support tag conditions.
6. Create a `SecurityAudit` permission set, assign the security group via an automated assignment (IaC or an EventBridge-triggered pipeline on account creation) to every account; register a delegated administrator for Identity Center so this is not done from the management account.
7. Two IAM users (or roles assumable only by them) independent of the IdP, with FIDO2 MFA, credentials sealed under split knowledge, exempt from restrictive SCPs, cross-account admin roles in every account, real-time alerts on any use, quarterly tests, documented criteria and post-use review.
8. Humans: Identity Center. Compute: instance profiles, task roles, Pod Identity/IRSA, Lambda execution roles. CI/CD: OIDC federation. On-premises: IAM Roles Anywhere. Third-party SaaS: cross-account role with ExternalId.

</details>

## Key takeaways

- Centralise identity first: one person, one IdP identity, temporary sessions in every account through IAM Identity Center.
- **SAML authenticates, SCIM provisions.** Watch SCIM token expiry and nested group limits.
- A small catalogue of job-function permission sets, assigned to groups, managed as code, scales to hundreds of accounts.
- ABAC with Identity Center attributes reduces policy sprawl, if tags are enforced and protected.
- Every central dependency needs a tested break-glass path.
- The target is zero IAM users: roles for compute, OIDC for CI, Roles Anywhere for on-prem, Identity Center for people.

**Previous:** [Chapter 02 · Multi-Account Strategy: Organizations and SCPs](02-multi-account-strategy.md) · **Next:** [Chapter 04 · Hybrid Networking: VPN, Direct Connect, Transit Gateway](04-hybrid-networking.md)
