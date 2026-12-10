# Chapter 03 · Setting Up Your Account Safely

> **Level:** Foundation · **Time:** ~2 hours · **Prerequisites:** Chapters 01-02, a credit or debit card, a phone or hardware key for MFA
> **Exam relevance:** Cloud Practitioner, Domain 2 (Security and Compliance) and Domain 4 (Billing, Pricing and Support)

## Learning objectives

By the end of this chapter you can:

- Explain what the root user is, what only it can do, and why you lock it away.
- Enable MFA on the root user and remove any root access keys.
- Create a daily-use administrator identity, using IAM Identity Center (recommended) or an IAM user (alternative).
- Set up AWS Budgets and Free Tier alerts so a mistake can't silently cost you money.
- Configure the AWS CLI with `aws configure` and `aws configure sso`, using named profiles.
- Read and edit `~/.aws/config` and `~/.aws/credentials`, and explain the credential precedence order.

---

## 1. Theory

### 1.1 Why "safely" comes first

Most painful AWS stories start in the first week: an access key pushed to a public GitHub repository, scraped by a bot within minutes, and used to launch hundreds of GPU instances for crypto mining. Bills of $20,000 to $50,000 overnight are not rare. AWS often forgives the first incident, but not always, and it takes days of stress.

Almost all of that is prevented by six steps you'll do in this chapter:

1. MFA on the root user.
2. No root access keys, ever.
3. A separate admin identity for daily work.
4. Short-lived credentials for the CLI where possible.
5. A budget with email alerts.
6. Free Tier usage alerts.

### 1.2 The root user

When you sign up, AWS creates the **root user**: the email address and password you registered with. It has complete, unrestricted access to everything in the account, and IAM policies cannot limit it (in a standalone account).

A handful of tasks **require** root. You'll do them rarely:

| Task that requires root | How often |
|---|---|
| Change account name, root email or root password | Rarely |
| Close the AWS account | Once |
| Change or cancel the AWS Support plan | Rarely |
| Restore IAM permissions if every admin has locked themselves out | Emergency |
| Enable IAM access to the Billing console (the "IAM user and role access to Billing information" setting) | Once, at setup |
| Register as a seller in the Reserved Instance Marketplace | Rarely |
| Configure an S3 bucket to require MFA delete | Rarely |
| Sign up for GovCloud | Rarely |

**Analogy:** the root user is the master key to the building. You don't carry it around every day; you put it in a safe and use an employee badge (your admin identity) instead.

**Root rules:**

- Use a strong, unique password stored in a password manager.
- Enable MFA, preferably two devices (AWS lets you register up to 8 MFA devices on root).
- Never create root access keys. If any exist, delete them.
- Use a group email (e.g. `aws-root@yourcompany.com`) for company accounts, so access doesn't depend on one person.

In AWS Organizations (Senior level), member accounts can have root credentials removed entirely with **centralized root access management**. For a personal account, MFA and no keys is the standard.

### 1.3 Multi-factor authentication (MFA)

MFA means "something you know" (password) plus "something you have" (a device). AWS supports:

| MFA type | Example | Phishing-resistant? | Notes |
|---|---|---|---|
| **Passkey / FIDO2 security key** | YubiKey, phone or laptop passkey | Yes | Best option; strongly recommended for root |
| **Virtual authenticator app** | Google Authenticator, Authy, 1Password, Microsoft Authenticator | No (codes can be phished) | Free, fine for learning |
| **Hardware TOTP token** | Gemalto token | No | Physical device showing a 6-digit code |

AWS now enforces MFA for root users of standalone accounts at sign-in. Even so, set it up yourself on day one, and register a second device so a lost phone doesn't lock you out.

### 1.4 Your daily identity: two options

You need an identity with admin rights that **is not root**. AWS offers two ways.

```
Option A (recommended)                         Option B (simpler, older)
IAM Identity Center                            IAM user
─────────────────────                          ─────────
Sign-in portal URL                             Account sign-in URL
  https://d-xxxxxxxxxx.awsapps.com/start         https://<account-id>.signin.aws.amazon.com/console
User ─► Permission set ─► Account               User ─► Group ─► Policy
CLI gets temporary credentials (1-12 h)        CLI uses long-lived access keys
Scales to many accounts                        One account only
```

| | IAM Identity Center | IAM user |
|---|---|---|
| Credential lifetime for CLI | Temporary (session-based, refreshed via browser login) | Long-lived access keys until you rotate them |
| Multiple accounts | One login for all accounts | Separate user per account |
| Leaked-credential risk | Low: keys expire in hours | High: keys work until deleted |
| Setup effort | ~10 minutes | ~5 minutes |
| AWS recommendation | **Yes**, for human users | Only for specific cases (e.g. tools that can't use SSO) |

**IAM Identity Center** concepts:

- **Identity source:** where users live. The default is the built-in Identity Center directory; companies connect Microsoft Entra ID, Okta or Google Workspace instead.
- **User / group:** a person or team in that directory.
- **Permission set:** a template of policies (e.g. `AdministratorAccess`) that becomes an IAM role in each assigned account.
- **Account assignment:** "user X gets permission set Y in account Z".
- **AWS access portal:** the URL where users sign in and choose an account and role.

Identity Center is enabled per Region (its home Region), but it gives access to all Regions. Enable it in the Region you use most, e.g. `us-east-1`. Enabling it in a standalone account creates an **account instance**; enabling it with AWS Organizations (recommended by AWS, and free) creates an **organization instance** that can manage many accounts.

### 1.5 Billing safety nets

AWS doesn't cap spending. You need alarms.

| Tool | What it does | Cost |
|---|---|---|
| **AWS Budgets** | Alerts (email/SNS) when actual or forecasted spend crosses a threshold | First 2 action-enabled budgets free; extra budgets cost a few cents per day |
| **Zero-spend budget** template | Emails you as soon as spend exceeds $0.01 | Free (counts as a budget) |
| **Free Tier usage alerts** | Emails when usage reaches 85% of a Free Tier limit | Free; toggled in Billing and Cost Management > Preferences |
| **CloudWatch billing alarm** | Alarm on the `EstimatedCharges` metric (us-east-1 only) | Free within CloudWatch free tier |
| **Cost Anomaly Detection** | ML-based alerts for unusual spend | Free |

**About the Free Tier.** Accounts created before 15 July 2025 have the classic 12-month Free Tier (e.g. 750 hours/month of t2.micro or t3.micro). Accounts created after that date choose a **Free plan** (up to 6 months, with $100 in credits plus up to $100 more for completing onboarding activities) or a **Paid plan**. Either way, some services are "always free" (e.g. 1 million Lambda requests a month). Check the Billing console to see which applies to you. In both cases, a budget alert is mandatory practice.

### 1.6 How the CLI finds credentials

The CLI stores settings in two files in your home directory:

```
~/.aws/
├── config        ← settings: region, output, SSO, role chaining. Profile sections are [profile name]
└── credentials   ← secrets: access keys. Sections are [name] (no "profile" prefix)
```

Example `~/.aws/config`:

```ini
[default]
region = us-east-1
output = json

[profile admin-sso]
sso_session = my-sso
sso_account_id = 123456789012
sso_role_name = AdministratorAccess
region = us-east-1
output = json

[sso-session my-sso]
sso_start_url = https://d-1234567890.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access

[profile lab-user]
region = eu-west-1
```

Example `~/.aws/credentials`:

```ini
[lab-user]
aws_access_key_id = AKIAIOSFODNN7EXAMPLE
aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

Note the asymmetry: in `config` it's `[profile lab-user]`, in `credentials` it's `[lab-user]`. The default profile is `[default]` in both.

**Named profiles** let you switch identities and accounts: `--profile admin-sso` on a command, or `export AWS_PROFILE=admin-sso` for a whole shell session.

### 1.7 Credential precedence

When several sources are present, the CLI uses the **first** one it finds, in this order:

| # | Source | Example |
|---|---|---|
| 1 | Command-line options | `--profile`, `--region`, `--output` on the command |
| 2 | Environment variables | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` |
| 3 | Assume role (from a profile's `role_arn`) | `role_arn` + `source_profile` in config |
| 4 | Assume role with web identity | `web_identity_token_file` (e.g. EKS, GitHub Actions OIDC) |
| 5 | IAM Identity Center | `sso_session` / `sso_account_id` in config |
| 6 | Credentials file | `~/.aws/credentials` |
| 7 | Custom process | `credential_process` in config |
| 8 | Config file | keys placed directly in `~/.aws/config` |
| 9 | Container credentials | ECS task role |
| 10 | EC2 instance profile | Instance metadata service (IMDS) |

Rows 3-8 are all resolved **within the selected profile**; `--profile` or `AWS_PROFILE` selects the profile. The classic surprise: an explicit `--profile` on the command line wins over environment keys, but `AWS_PROFILE` (itself an environment variable) **loses** to `AWS_ACCESS_KEY_ID`. So keys left in your shell from an old session silently override the profile you exported. When in doubt, run `aws configure list` (section 3.5) and `aws sts get-caller-identity`.

Region has its own chain: `--region` > `AWS_REGION` > `AWS_DEFAULT_REGION` > profile's `region` setting.

---

## 2. Real-world scenario

### "PixelForge" and the $14,300 weekend

**The company:** PixelForge is a 4-person game studio. The founder created the AWS account, generated **root access keys**, and shared them with the team in a Slack channel to "keep things simple".

**What happened:**

- A contractor copied the keys into a script and pushed it to a public GitHub repository on Friday at 18:40.
- At 18:46 a bot found the keys and launched 64 `p3.8xlarge` GPU instances in `ap-southeast-1` and `sa-east-1`, Regions the team never used.
- No budget existed. AWS's abuse team emailed the root address (the founder's personal inbox) on Saturday; it went unread.
- By Monday morning: **$14,300** of charges. Because root keys were used, the attacker also could have closed the account or changed the root email.

**The fix:**

| Problem | Control | Chapter section |
|---|---|---|
| Root keys existed and were shared | Root keys deleted; root password reset; MFA (2 security keys) enabled | 1.2, 1.3 |
| Everyone shared one identity | IAM Identity Center with one user per person, `AdministratorAccess` only for the founder, `PowerUserAccess` for developers | 1.4 |
| Long-lived keys in scripts | Developers use `aws configure sso`; credentials expire after 8 hours | 1.6, 3.3 |
| No spend visibility | Monthly $300 budget with alerts at 50%, 80%, 100% actual and 100% forecasted; zero-spend budget | 1.5, 3.6 |
| Alerts went to one person | Root email changed to a team alias, alerts sent to the same alias | 1.2 |
| Attacker used unused Regions | (Next step, Senior level) Service control policy restricting Regions | Senior 02 |

**Outcome:** AWS waived most of the bill after PixelForge showed the remediation steps. Six months later a developer accidentally committed an SSO session cache file; it had expired 3 hours earlier and was useless to anyone.

**Lesson:** security setup is not paperwork. Root without MFA, shared credentials and no budget are three independent failures; any one of the controls would have limited the damage.

---

## 3. Commands

Some steps (root MFA, deleting root keys, enabling Identity Center, Free Tier alerts) are done in the console because they require root or a browser. Everything else is CLI.

### 3.1 Console-only steps, signed in as root

1. **Enable root MFA:** account menu (top right) > **Security credentials** > **Multi-factor authentication (MFA)** > **Assign MFA device**. Choose *Passkey or security key* or *Authenticator app*, follow the prompts. Repeat to add a second device.
2. **Check for root access keys:** same page, **Access keys** section. If any exist, **Deactivate**, then **Delete**.
3. **Allow IAM access to billing:** account menu > **Account** > **IAM user and role access to Billing information** > **Edit** > *Activate IAM Access*.
4. **Free Tier alerts:** Billing and Cost Management > **Billing preferences** > **Alert preferences** > enable *Receive AWS Free Tier alerts* and enter an email.
5. **Billing alerts for CloudWatch:** same Preferences page > enable *Receive CloudWatch billing alerts*.

### 3.2 Option A: an admin in IAM Identity Center

First enable Identity Center in the console (search "IAM Identity Center" > **Enable**, in `us-east-1`). This one-time step can't be done from a fresh account with the CLI, because you don't have a non-root CLI identity yet. Then, from CloudShell (opened as root just this once, or as an existing admin):

```bash
# Look up the Identity Center instance ARN and identity store ID
aws sso-admin list-instances
```

```json
{
    "Instances": [
        {
            "InstanceArn": "arn:aws:sso:::instance/ssoins-1234567890abcdef",
            "IdentityStoreId": "d-1234567890",
            ...
        }
    ]
}
```

```bash
INSTANCE_ARN=$(aws sso-admin list-instances --query "Instances[0].InstanceArn" --output text)
STORE_ID=$(aws sso-admin list-instances --query "Instances[0].IdentityStoreId" --output text)
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

- `--query ... --output text`: extract one value as plain text so it can go in a shell variable.

Create a user in the Identity Center directory:

```bash
USER_ID=$(aws identitystore create-user \
  --identity-store-id "$STORE_ID" \
  --user-name alice \
  --display-name "Alice Admin" \
  --name GivenName=Alice,FamilyName=Admin \
  --emails Value=alice@example.com,Type=work,Primary=true \
  --query UserId --output text)
```

- `--identity-store-id`: which directory.
- `--user-name`: the sign-in name.
- `--name GivenName=...,FamilyName=...`: shorthand syntax for a structure.
- `--emails`: a list of email structures; mark one `Primary=true`.

Create a permission set with an 8-hour session and attach the AWS-managed admin policy:

```bash
PS_ARN=$(aws sso-admin create-permission-set \
  --instance-arn "$INSTANCE_ARN" \
  --name AdministratorAccess \
  --session-duration PT8H \
  --query "PermissionSet.PermissionSetArn" --output text)

aws sso-admin attach-managed-policy-to-permission-set \
  --instance-arn "$INSTANCE_ARN" \
  --permission-set-arn "$PS_ARN" \
  --managed-policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

- `--session-duration PT8H`: ISO-8601 duration; how long CLI/console sessions last (max `PT12H`).
- `--managed-policy-arn`: the AWS-managed policy to include.

Assign the user to this account with that permission set:

```bash
aws sso-admin create-account-assignment \
  --instance-arn "$INSTANCE_ARN" \
  --target-id "$ACCOUNT_ID" \
  --target-type AWS_ACCOUNT \
  --permission-set-arn "$PS_ARN" \
  --principal-type USER \
  --principal-id "$USER_ID"
```

- `--target-type AWS_ACCOUNT`: assignments always target an account.
- `--principal-type USER`: or `GROUP` to assign a whole group.

In the Identity Center console, choose the user and **Send email verification link** / **Reset password** to set Alice's password, then sign in at the AWS access portal URL and register MFA (Identity Center requires MFA by default).

### 3.3 Configure the CLI for Identity Center: `aws configure sso`

```bash
aws configure sso
```

The wizard asks:

```
SSO session name (Recommended): my-sso
SSO start URL [None]: https://d-1234567890.awsapps.com/start
SSO region [None]: us-east-1
SSO registration scopes [sso:account:access]:
```

It opens a browser to approve the login, then:

```
The only AWS account available to you is: 123456789012
Using the account ID 123456789012
The only role available to you is: AdministratorAccess
CLI default client Region [None]: us-east-1
CLI default output format [None]: json
Profile name [AdministratorAccess-123456789012]: admin-sso
```

This writes the `[profile admin-sso]` and `[sso-session my-sso]` blocks you saw in section 1.6. Use it:

```bash
aws sts get-caller-identity --profile admin-sso
aws sso login --profile admin-sso     # when the session expires
aws sso logout                         # end all SSO sessions and clear cached tokens
```

The `Arn` will look like `arn:aws:sts::123456789012:assumed-role/AWSReservedSSO_AdministratorAccess_abc123/alice`: a temporary role session, not a user.

### 3.4 Option B: an admin IAM user

Use this if you can't use Identity Center. Run as an existing admin (or in CloudShell as root, once).

```bash
aws iam create-group --group-name Admins
aws iam attach-group-policy --group-name Admins \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

aws iam create-user --user-name bob-admin
aws iam add-user-to-group --user-name bob-admin --group-name Admins

aws iam create-login-profile --user-name bob-admin \
  --password 'Change-Me-Now-2026!x' \
  --password-reset-required
```

- `create-group` / `attach-group-policy`: permissions go on groups, not on individual users (Chapter 05 explains why).
- `create-login-profile`: gives the user a console password.
- `--password-reset-required`: forces a new password on first sign-in.

Then sign in as `bob-admin` at `https://<account-id>.signin.aws.amazon.com/console`, open **Security credentials**, and assign an MFA device. Optionally, give the account a friendly sign-in URL:

```bash
aws iam create-account-alias --account-alias pixelforge-dev
# sign-in URL becomes https://pixelforge-dev.signin.aws.amazon.com/console
```

Only if this user needs the CLI and SSO is not an option, create an access key:

```bash
aws iam create-access-key --user-name bob-admin
```

```json
{
    "AccessKey": {
        "UserName": "bob-admin",
        "AccessKeyId": "AKIAIOSFODNN7EXAMPLE",
        "Status": "Active",
        "SecretAccessKey": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
        "CreateDate": "2026-12-10T09:12:44+00:00"
    }
}
```

The secret is shown **once**. Configure it immediately (next section), then clear your terminal scrollback.

### 3.5 `aws configure` and managing profiles

```bash
aws configure --profile bob
```

```
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-east-1
Default output format [None]: json
```

- Without `--profile`, it writes the `[default]` profile.
- Keys go to `~/.aws/credentials`; region and output go to `~/.aws/config`.

Inspect and change settings without the wizard:

```bash
aws configure list                          # what the current command would use, and where each value came from
aws configure list --profile admin-sso
aws configure list-profiles                 # all profile names
aws configure get region --profile bob      # read one setting
aws configure set region eu-west-1 --profile bob   # write one setting
```

Example `aws configure list` output:

```
      Name                    Value             Type    Location
      ----                    -----             ----    --------
   profile                admin-sso           manual    --profile
access_key     ****************ABCD              sso
secret_key     ****************wxyz              sso
    region                us-east-1      config-file    ~/.aws/config
```

The `Type` column tells you **where** each value came from: `env`, `manual`, `config-file`, `shared-credentials-file`, `sso`, `iam-role`. It's the fastest way to debug precedence surprises.

### 3.6 Environment variables

```bash
export AWS_PROFILE=admin-sso          # select a profile for this shell
export AWS_REGION=us-east-1           # override region
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN   # remove stray keys
env | grep ^AWS_                      # show every AWS variable set
```

Other useful variables: `AWS_DEFAULT_OUTPUT`, `AWS_CONFIG_FILE` and `AWS_SHARED_CREDENTIALS_FILE` (alternative file paths).

### 3.7 Create a budget with email alerts

Save the budget definition as `budget.json`:

```json
{
  "BudgetName": "monthly-10-usd",
  "BudgetLimit": { "Amount": "10", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
```

And the alert rules as `notifications.json`:

```json
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 80,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "you@example.com" } ]
  },
  {
    "Notification": {
      "NotificationType": "FORECASTED",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 100,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "you@example.com" } ]
  }
]
```

```bash
aws budgets create-budget \
  --account-id "$(aws sts get-caller-identity --query Account --output text)" \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

- `--account-id`: Budgets requires the account ID explicitly.
- `--budget file://budget.json`: `file://` tells the CLI to read the parameter from a local file.
- `ACTUAL` alerts on real spend; `FORECASTED` alerts when AWS predicts you'll exceed the threshold by month end.

Verify:

```bash
aws budgets describe-budgets --account-id 123456789012 \
  --query "Budgets[].[BudgetName,BudgetLimit.Amount,CalculatedSpend.ActualSpend.Amount]" --output table
```

### 3.8 Check account security posture

```bash
aws iam get-account-summary \
  --query "SummaryMap.[AccountMFAEnabled,AccountAccessKeysPresent]"
```

Expected `[1, 0]`: root MFA enabled (1), no root access keys (0). Anything else needs fixing.

### 3.9 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws sso-admin list-instances` | Find the Identity Center instance and identity store |
| `aws identitystore create-user` | Create an Identity Center user |
| `aws sso-admin create-permission-set` / `attach-managed-policy-to-permission-set` | Define what a role can do |
| `aws sso-admin create-account-assignment` | Give a user/group a permission set in an account |
| `aws configure sso` / `aws sso login` / `aws sso logout` | Set up and refresh SSO CLI access |
| `aws iam create-user` / `create-group` / `add-user-to-group` / `create-login-profile` | IAM user alternative |
| `aws configure [--profile p]` | Store access keys and defaults |
| `aws configure list` / `list-profiles` / `get` / `set` | Inspect and edit CLI settings |
| `aws budgets create-budget` / `describe-budgets` | Cost alerts |
| `aws iam get-account-summary` | Check root MFA and root keys |

---

## 4. Hands-on lab

**Goal:** finish with a locked-down root user, an SSO admin for daily work, and a budget that will email you.

1. Sign in as root. Enable MFA (section 3.1, step 1). Confirm there are no root access keys (step 2).
2. Turn on IAM access to billing, Free Tier alerts and CloudWatch billing alerts (steps 3-5).
3. Enable IAM Identity Center in `us-east-1`. Note the AWS access portal URL.
4. Open CloudShell and run section 3.2 to create user `alice` with the `AdministratorAccess` permission set. Set her password and register MFA via the access portal.
5. **Sign out of root.** From now on, sign in through the access portal.
6. On your own machine, run `aws configure sso` (section 3.3) and name the profile `admin-sso`. Run `aws sts get-caller-identity --profile admin-sso` and confirm the ARN contains `assumed-role/AWSReservedSSO_`.
7. Set `export AWS_PROFILE=admin-sso` and run `aws configure list`. Note where each value comes from.
8. Precedence experiment: run `AWS_REGION=eu-west-1 aws configure list` and then `AWS_REGION=eu-west-1 aws configure list --region ap-south-1`. Which region wins each time, and why?
9. Create the `monthly-10-usd` budget (section 3.7) with your email. Confirm it with `describe-budgets`.
10. Run the posture check (section 3.8). You should see `[1, 0]`.
11. *(Optional, Option B practice)* Create `bob-admin` (section 3.4) without an access key, sign in once, then delete it in cleanup.

## 5. Cleanup

**Keep** the root MFA, the Identity Center user `alice`, the `admin-sso` profile and the budget. They are free and protect you for the rest of the course.

Delete only what was practice. If you created `bob-admin` (step 11):

```bash
aws iam delete-login-profile --user-name bob-admin
# if you created an access key:
aws iam list-access-keys --user-name bob-admin --query "AccessKeyMetadata[].AccessKeyId" --output text
aws iam delete-access-key --user-name bob-admin --access-key-id AKIAIOSFODNN7EXAMPLE
# if you registered an MFA device for bob-admin, deactivate it first:
aws iam list-mfa-devices --user-name bob-admin
aws iam deactivate-mfa-device --user-name bob-admin --serial-number arn:aws:iam::123456789012:mfa/bob-phone
aws iam delete-virtual-mfa-device --serial-number arn:aws:iam::123456789012:mfa/bob-phone
aws iam remove-user-from-group --user-name bob-admin --group-name Admins
aws iam delete-user --user-name bob-admin
aws iam detach-group-policy --group-name Admins --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam delete-group --group-name Admins
aws iam delete-account-alias --account-alias pixelforge-dev   # only if you created one
```

If you ever want to remove the budget:

```bash
aws budgets delete-budget --account-id 123456789012 --budget-name monthly-10-usd
```

Remove the local profile for `bob` from `~/.aws/credentials` and `~/.aws/config` with a text editor.

## 6. Common mistakes

- **Using root for daily work.** Every session as root is a session where a phishing page or malware can take the whole account.
- **Creating root access keys "just for the CLI".** There is no legitimate everyday reason. Delete them.
- **Pasting access keys into code, `.env` files committed to Git, or chat.** Bots scan GitHub in real time. Use SSO, and add `.aws/` and `.env` to `.gitignore`.
- **Only one MFA device.** Lose the phone and you're in a multi-day account recovery process. Register two.
- **No budget, or alerts sent to an unmonitored inbox.** A budget that emails nobody is not a control.
- **Mixing up `[profile x]` and `[x]`.** `config` uses the prefix, `credentials` doesn't. A wrong header means "profile not found".
- **Stale environment variables overriding profiles.** If `aws sts get-caller-identity` shows an unexpected identity, run `env | grep ^AWS_` and `aws configure list`.

## 7. Review questions

1. Name three tasks that only the root user can perform.
2. Why is IAM Identity Center preferred over IAM users with access keys for human CLI access?
3. You have `AWS_PROFILE=dev` exported and also `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` set in your shell. Which credentials does `aws s3 ls` use?
4. In which file, and under which section header, would you find the access key for a profile named `staging`?
5. What is the difference between an `ACTUAL` and a `FORECASTED` budget notification?
6. `aws iam get-account-summary` returns `AccountAccessKeysPresent: 1`. What does it mean and what do you do?
7. Which command shows where each CLI setting (key, region, profile) is coming from?

<details>
<summary>Answers</summary>

1. Any three of: close the account, change the root email/password or account name, change the Support plan, enable IAM access to billing, restore locked-out IAM admin permissions, register as an RI Marketplace seller, configure MFA delete on S3, sign up for GovCloud.
2. Identity Center gives temporary credentials that expire within hours, one login works across many accounts, and MFA and lifecycle are managed centrally. Long-lived keys work until someone deletes them, so a leak is far more dangerous.
3. The environment variable keys. `AWS_ACCESS_KEY_ID` (precedence 2) wins over the profile selected by `AWS_PROFILE`. Only `--profile` on the command line would override them.
4. `~/.aws/credentials`, under `[staging]` (no `profile` prefix).
5. `ACTUAL` fires when real spend crosses the threshold; `FORECASTED` fires when AWS predicts that spend will cross it by the end of the period.
6. The root user has an access key. Delete it immediately (as root: Security credentials > Access keys), then check CloudTrail for any use of it.
7. `aws configure list` (add `--profile name` for a specific profile).

</details>

## Key takeaways

- Lock the root user away: strong password, MFA on two devices, no access keys.
- Do daily work as a separate admin identity, preferably through IAM Identity Center with temporary credentials.
- Budgets and Free Tier alerts are your smoke detectors. Set them up before launching anything.
- The CLI reads `~/.aws/config` and `~/.aws/credentials`; named profiles switch between identities.
- Precedence: command-line options > environment variables > profile settings > container/instance roles. `aws configure list` and `aws sts get-caller-identity` show you the truth.

**Previous:** [Chapter 02 · AWS Global Infrastructure](02-aws-global-infrastructure.md)

**Next:** [Chapter 04 · The AWS Console and CLI](04-console-and-cli.md)
