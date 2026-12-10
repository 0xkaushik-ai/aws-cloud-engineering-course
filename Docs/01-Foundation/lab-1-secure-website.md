# Lab 1 · A Secure Website on EC2 and S3

> **Level:** Foundation capstone · **Time:** ~3 hours · **Prerequisites:** Chapters 01-15
> **Exam relevance:** Cloud Practitioner, all four domains in one practical build

This lab ties the whole Foundation level together. You will build a small but properly secured website: an nginx web server on EC2 that serves a page and image assets it pulls from a private S3 bucket, with no SSH port, a least-privilege IAM role, monitoring with email alerts, a billing guardrail, an audit trail you can query, and a complete teardown at the end.

There is no new theory here. When you get stuck, the chapter number in each part tells you where to look.

---

## 1. Overview and architecture

```
                               Internet
                                  │
                       HTTP :80   │   (no port 22 anywhere)
                                  ▼
 ┌──────────────────────── us-east-1 · default VPC ─────────────────────────┐
 │                                                                          │
 │   ┌──── public subnet (us-east-1x) ─────────────────────────┐            │
 │   │                                                         │            │
 │   │   Security group "lab1-web"                             │            │
 │   │   inbound: TCP 80 from 0.0.0.0/0   (nothing else)       │            │
 │   │   ┌──────────────────────────────────────┐              │            │
 │   │   │ EC2 t3.micro · Amazon Linux 2023      │              │            │
 │   │   │ nginx  /usr/share/nginx/html          │              │            │
 │   │   │ IMDSv2 required                       │              │            │
 │   │   │ instance profile "lab1-web-profile"   │──────┐       │            │
 │   │   └───────────────▲──────────────────────┘      │       │            │
 │   └───────────────────┼─────────────────────────────┼───────┘            │
 │                       │ Session Manager (HTTPS,     │ s3:GetObject       │
 │                       │ outbound from the instance) │ s3:ListBucket      │
 │                       │                             ▼ (assets/ only)     │
 │                Your laptop:                 ┌────────────────────────┐   │
 │                aws ssm start-session        │ S3 bucket              │   │
 │                                             │ lab1-assets-<account>  │   │
 │                                             │ Block Public Access ON │   │
 │                                             │ assets/logo.svg ...    │   │
 │                                             └────────────────────────┘   │
 │                                                                          │
 │  CloudWatch alarm (CPU > 70%) ──► SNS topic "lab1-alerts" ──► your email │
 │  CloudTrail event history: who created, changed, connected               │
 └──────────────────────────────────────────────────────────────────────────┘
   AWS Budgets "lab1-budget" ($5/month) ──► your email
```

**Key design decisions:**

- **No SSH.** Port 22 is closed. You administer the instance with Session Manager, which needs no inbound port and logs every session start to CloudTrail.
- **No public bucket.** S3 Block Public Access stays on. Visitors never talk to S3; the instance copies the assets using its IAM role, and nginx serves them.
- **No access keys on the server.** The instance gets short-lived credentials from its instance profile.
- **Least privilege.** The role can read only the `assets/` prefix of one bucket.

## 2. What you'll practice

| Part | Skill | Chapter |
|---|---|---|
| Prerequisites | Safe account, MFA, admin IAM user, CLI profile | 03, 04 |
| 1 | Billing budget with email alerts | 15 |
| 2 | IAM role, trust policy, inline least-privilege policy, instance profile | 05 |
| 3 | Security group in the default VPC, no SSH | 06, 12 |
| 4 | Private S3 bucket, Block Public Access, uploads | 10, 11 |
| 5 | EC2 launch with user data, IMDSv2, Session Manager | 07, 08 |
| 5 | EBS root volume tagging and delete-on-termination | 09 |
| 6 | CloudWatch alarm and SNS email notifications | 14 |
| 7 | Verification with curl; auditing with CloudTrail | 14 |
| Teardown | Dependency-ordered cleanup, all-region leftovers sweep | 15 |
| Throughout | Regions, AZs, shared responsibility | 01, 02 |
| Not used (by design) | RDS: a database isn't needed for a static site | 13 |

## 3. Prerequisites

- An AWS account set up as in Chapter 03: root MFA on, root not used, an IAM user or Identity Center user with administrator access and MFA.
- AWS CLI v2 configured for that identity. `aws sts get-caller-identity` must **not** show `:root`.
- The **Session Manager plugin** for the AWS CLI installed (Chapter 08). Check with `session-manager-plugin --version`.
- `curl` and `jq` on your machine.
- An email address you can read during the lab.
- A working directory for the lab's local files:

```bash
mkdir -p ~/lab1 && cd ~/lab1
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET=lab1-assets-$ACCOUNT_ID
EMAIL=you@example.com            # replace with your address
echo "$ACCOUNT_ID $BUCKET $EMAIL"
```

Keep this terminal open for the whole lab: later parts use these variables. If you lose them, section 8 shows how to look each resource up again.

## 4. Estimated cost

| Resource | Price (us-east-1, approx.) | 3-hour lab |
|---|---|---|
| EC2 `t3.micro` | $0.0104/hour | ~$0.03 |
| Public IPv4 address | $0.005/hour | ~$0.02 |
| EBS gp3 root volume, 8 GiB | $0.08/GB-month | < $0.01 |
| S3 storage and requests | Pennies per GB | < $0.01 |
| CloudWatch alarm, SNS email, Budgets | Free Tier / free | $0.00 |
| **Total** | | **under $0.10**, usually covered by Free Tier or credits |

The cost becomes real only if you skip the teardown. A forgotten `t3.micro` with its public IP is about $11 a month.

---

## 5. Step-by-step

### Part 1 · Billing guardrail (Chapter 15)

Create a small monthly budget that emails you at 50% actual spend and 100% forecasted spend.

```bash
cat > budget.json <<'EOF'
{ "BudgetName": "lab1-budget",
  "BudgetLimit": { "Amount": "5", "Unit": "USD" },
  "TimeUnit": "MONTHLY", "BudgetType": "COST" }
EOF

cat > budget-notifications.json <<EOF
[
  { "Notification": { "NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN",
                      "Threshold": 50, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "$EMAIL" } ] },
  { "Notification": { "NotificationType": "FORECASTED", "ComparisonOperator": "GREATER_THAN",
                      "Threshold": 100, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "$EMAIL" } ] }
]
EOF

aws budgets create-budget --account-id $ACCOUNT_ID \
  --budget file://budget.json \
  --notifications-with-subscribers file://budget-notifications.json

aws budgets describe-budget --account-id $ACCOUNT_ID --budget-name lab1-budget \
  --query "Budget.[BudgetName,BudgetLimit.Amount,TimeUnit]" --output text
```

**Checkpoint:** the last command prints `lab1-budget 5.0 MONTHLY`.

### Part 2 · IAM role with least-privilege S3 read (Chapter 05)

**2a. Trust policy:** who may assume the role (the EC2 service).

```bash
cat > ec2-trust.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow",
                   "Principal": { "Service": "ec2.amazonaws.com" },
                   "Action": "sts:AssumeRole" } ] }
EOF

aws iam create-role --role-name lab1-web-role \
  --assume-role-policy-document file://ec2-trust.json \
  --tags Key=Project,Value=lab1
```

**2b. Permissions policy:** read only `assets/` in one bucket. `s3:ListBucket` applies to the bucket ARN (and is needed by `aws s3 sync`); `s3:GetObject` applies to object ARNs.

```bash
cat > s3-read-assets.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [
    { "Sid": "ListAssetsPrefixOnly",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::$BUCKET",
      "Condition": { "StringLike": { "s3:prefix": ["assets/", "assets/*"] } } },
    { "Sid": "ReadAssetObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/assets/*" }
  ] }
EOF

aws iam put-role-policy --role-name lab1-web-role \
  --policy-name lab1-s3-read-assets --policy-document file://s3-read-assets.json
```

**2c. Session Manager permissions** (AWS managed policy):

```bash
aws iam attach-role-policy --role-name lab1-web-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
```

**2d. Instance profile:** the container EC2 uses to pass the role to an instance.

```bash
aws iam create-instance-profile --instance-profile-name lab1-web-profile
aws iam add-role-to-instance-profile --instance-profile-name lab1-web-profile \
  --role-name lab1-web-role
```

**Checkpoint:**

```bash
aws iam get-instance-profile --instance-profile-name lab1-web-profile \
  --query "InstanceProfile.Roles[].RoleName" --output text      # lab1-web-role
aws iam list-role-policies --role-name lab1-web-role             # lab1-s3-read-assets
aws iam list-attached-role-policies --role-name lab1-web-role    # AmazonSSMManagedInstanceCore
```

Note what the role **can't** do: write to S3, read other prefixes or buckets, or touch any other service except Systems Manager.

### Part 3 · Security group: HTTP only, no SSH (Chapters 06 and 12)

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query "Vpcs[0].VpcId" --output text)

SG_ID=$(aws ec2 create-security-group --group-name lab1-web \
  --description "Lab 1 web server: HTTP only" --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Project,Value=lab1}]' \
  --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --ip-permissions 'IpProtocol=tcp,FromPort=80,ToPort=80,IpRanges=[{CidrIp=0.0.0.0/0,Description="HTTP from anywhere"}]'
```

**Checkpoint:** exactly one inbound rule, and it's port 80.

```bash
aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG_ID \
  --query "SecurityGroupRules[?IsEgress==\`false\`].[IpProtocol,FromPort,ToPort,CidrIpv4]" --output table
```

The default outbound rule (all traffic) stays: the instance needs outbound HTTPS to reach S3, the package repositories and the Systems Manager endpoints.

### Part 4 · Private S3 bucket for assets (Chapters 10 and 11)

```bash
aws s3api create-bucket --bucket $BUCKET --region us-east-1

aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3api put-bucket-tagging --bucket $BUCKET \
  --tagging 'TagSet=[{Key=Project,Value=lab1}]'
```

- In `us-east-1`, `create-bucket` takes no `--create-bucket-configuration`; every other region needs `LocationConstraint`.
- New buckets already have Block Public Access on and default SSE-S3 encryption. Setting it explicitly documents intent and protects against account-level changes.

Create two small assets (an SVG image and a stylesheet), then upload them under `assets/`:

```bash
mkdir -p assets
cat > assets/logo.svg <<'EOF'
<svg xmlns="http://www.w3.org/2000/svg" width="240" height="80" viewBox="0 0 240 80">
  <rect width="240" height="80" rx="12" fill="#232f3e"/>
  <text x="120" y="50" font-family="sans-serif" font-size="28" fill="#ff9900" text-anchor="middle">Lab 1</text>
</svg>
EOF
cat > assets/style.css <<'EOF'
body { font-family: sans-serif; max-width: 640px; margin: 3rem auto; color: #232f3e; }
code { background: #f2f2f2; padding: 0 .3rem; }
EOF

aws s3 cp assets/ s3://$BUCKET/assets/ --recursive
aws s3 ls s3://$BUCKET/assets/
```

**Checkpoint:** a direct anonymous request to S3 is refused.

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://$BUCKET.s3.amazonaws.com/assets/logo.svg   # 403
```

### Part 5 · EC2 with user data (Chapters 07, 08 and 09)

The user data script runs once as root at first boot. It installs nginx, copies the assets from S3 using the instance role (the AWS CLI is preinstalled on Amazon Linux 2023), writes the home page and starts nginx.

```bash
cat > user-data.sh <<EOF
#!/bin/bash
set -euxo pipefail
dnf install -y nginx
mkdir -p /usr/share/nginx/html/assets
aws s3 sync s3://$BUCKET/assets/ /usr/share/nginx/html/assets/ --region us-east-1
cat > /usr/share/nginx/html/index.html <<'HTML'
<!DOCTYPE html>
<html>
<head><title>Lab 1</title><link rel="stylesheet" href="/assets/style.css"></head>
<body>
  <img src="/assets/logo.svg" alt="Lab 1 logo">
  <h1>Hello from a locked-down EC2 instance</h1>
  <p>Assets were copied from a private S3 bucket using an IAM role. No SSH, no access keys.</p>
</body>
</html>
HTML
systemctl enable --now nginx
EOF
```

`$BUCKET` is expanded now, on your machine; the inner `'HTML'` heredoc is copied as-is. Check with `grep s3:// user-data.sh`.

Launch the instance:

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --security-group-ids $SG_ID \
  --iam-instance-profile Name=lab1-web-profile \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --user-data file://user-data.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab1-web},{Key=Project,Value=lab1}]' \
                       'ResourceType=volume,Tags=[{Key=Project,Value=lab1}]' \
  --query "Instances[0].InstanceId" --output text)
echo $INSTANCE_ID
```

| Flag | Why |
|---|---|
| `--image-id resolve:ssm:...` | Always the latest Amazon Linux 2023 AMI, without hard-coding an ID |
| `--instance-type t3.micro` | Free Tier eligible |
| `--security-group-ids` | HTTP only (Part 3) |
| `--iam-instance-profile Name=` | Gives the instance the Part 2 role |
| `--metadata-options HttpTokens=required` | Enforce IMDSv2, which blocks a class of SSRF credential theft |
| `--user-data file://` | The boot script; the CLI base64-encodes it for you |
| `--tag-specifications` (instance and volume) | Ownership and cost tracking |
| *(no `--key-name`)* | No SSH key pair at all |

If `run-instances` fails with `Invalid IAM Instance Profile name`, the profile hasn't propagated yet: wait 15 seconds and retry.

```bash
aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query "Reservations[0].Instances[0].PublicIpAddress" --output text)
echo "http://$PUBLIC_IP/"
```

The root EBS volume of an AMI-launched instance has `DeleteOnTermination=true` by default, so teardown removes it. Confirm:

```bash
aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query "Reservations[0].Instances[0].BlockDeviceMappings[].[DeviceName,Ebs.DeleteOnTermination]" --output text
```

**Connect with Session Manager** (no SSH):

```bash
aws ssm start-session --target $INSTANCE_ID
```

On the instance, check the boot script and the role:

```bash
sudo tail -n 20 /var/log/cloud-init-output.log      # user data output
ls -l /usr/share/nginx/html/assets/
aws sts get-caller-identity                         # shows assumed-role/lab1-web-role/i-...
aws s3 ls s3://<your-bucket>/assets/                # allowed
aws s3 ls s3://<your-bucket>/                       # AccessDenied: outside assets/
echo test | aws s3 cp - s3://<your-bucket>/assets/x.txt   # AccessDenied: no write
exit
```

The two `AccessDenied` results are the point: least privilege is working.

### Part 6 · CloudWatch CPU alarm with SNS email (Chapter 14)

```bash
TOPIC_ARN=$(aws sns create-topic --name lab1-alerts \
  --tags Key=Project,Value=lab1 --query TopicArn --output text)

aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint $EMAIL
```

**Confirm the subscription from your inbox now.** Then create the alarm:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name lab1-web-high-cpu \
  --alarm-description "lab1-web CPU above 70% for 10 minutes" \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --statistic Average --period 300 \
  --evaluation-periods 2 --datapoints-to-alarm 2 \
  --threshold 70 --comparison-operator GreaterThanThreshold \
  --treat-missing-data missing \
  --alarm-actions $TOPIC_ARN --ok-actions $TOPIC_ARN \
  --tags Key=Project,Value=lab1
```

**Test 1: the notification path** (instant):

```bash
aws cloudwatch set-alarm-state --alarm-name lab1-web-high-cpu \
  --state-value ALARM --state-reason "Lab 1 notification test"
```

**Test 2: a real breach** (about 15 minutes). In a Session Manager session, saturate both vCPUs, then stop the load once the email arrives:

```bash
yes > /dev/null & yes > /dev/null &
# ...wait for the ALARM email (10-15 minutes)...
kill %1 %2
```

A `t3.micro` in its default *unlimited* credit mode may accrue a fraction of a cent in surplus CPU credit charges during this test.

```bash
aws cloudwatch describe-alarm-history --alarm-name lab1-web-high-cpu \
  --history-item-type StateUpdate \
  --query "AlarmHistoryItems[].[Timestamp,HistorySummary]" --output table
```

### Part 7 · Verify and audit (Chapter 14)

**From your machine:**

```bash
curl -s -o /dev/null -w "home page: %{http_code}\n" http://$PUBLIC_IP/
curl -s http://$PUBLIC_IP/ | grep -o "<h1>.*</h1>"
curl -sI http://$PUBLIC_IP/assets/logo.svg | head -n 4
curl -s -o /dev/null -w "direct S3: %{http_code}\n" https://$BUCKET.s3.amazonaws.com/assets/logo.svg
nc -vz -w 5 $PUBLIC_IP 22 || echo "SSH port closed, as intended"
```

Expected: home page `200`, the heading text, `Content-Type: image/svg+xml` for the logo, direct S3 `403`, and port 22 timing out. Then open `http://<PUBLIC_IP>/` in a browser and see the logo.

**From CloudTrail event history** (events take about 5 minutes to appear):

```bash
# Everything that touched the instance
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=$INSTANCE_ID \
  --query "Events[].[EventTime,EventName,Username]" --output table

# Who created the role, and who gave it permissions
for ev in CreateRole PutRolePolicy AttachRolePolicy; do
  aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=$ev \
    --max-results 3 --query "Events[].[EventTime,EventName,Username]" --output text
done

# Who opened port 80, and from which IP
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
  --max-results 3 --query "Events[].CloudTrailEvent" --output text \
  | jq -r '[.eventTime, .userIdentity.arn, .sourceIPAddress, .requestParameters.groupId] | @tsv'

# Session Manager sessions you opened
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=StartSession \
  --query "Events[].[EventTime,Username]" --output table
```

Notice what's **missing**: the instance's `GetObject` calls on your bucket. Those are S3 data events, which event history doesn't record (Chapter 14).

---

## 6. Validation checklist

Tick every line before teardown.

- [ ] `aws budgets describe-budgets` shows `lab1-budget` with two notifications.
- [ ] The instance role can list and read `assets/` but gets `AccessDenied` on the bucket root and on writes.
- [ ] The security group has exactly one inbound rule: TCP 80 from `0.0.0.0/0`.
- [ ] The instance has no key pair: `describe-instances` shows no `KeyName`.
- [ ] IMDSv2 is required: `MetadataOptions.HttpTokens` is `required`.
- [ ] `curl http://<PUBLIC_IP>/` returns `200` and the page shows the logo.
- [ ] Direct anonymous access to the S3 object returns `403`.
- [ ] Port 22 is unreachable; Session Manager works.
- [ ] You received at least one ALARM email from `lab1-alerts`.
- [ ] `lookup-events` shows who ran `RunInstances`, `CreateRole` and `AuthorizeSecurityGroupIngress`.
- [ ] Every resource carries the `Project=lab1` tag (instance, volume, SG, bucket, topic, alarm, role).

## 7. Stretch goals

1. **Keep assets in sync.** Install a systemd timer (or `dnf install -y cronie`) that runs `aws s3 sync` every 5 minutes; upload a new image and watch it appear without touching the server.
2. **Billing alarm the CloudWatch way.** Enable *Receive CloudWatch billing alerts* in Billing preferences, then create an alarm on `AWS/Billing` `EstimatedCharges` with dimension `Currency=USD` in `us-east-1`.
3. **Disk and memory metrics.** Attach `CloudWatchAgentServerPolicy` to the role, install `amazon-cloudwatch-agent`, and alarm on `mem_used_percent`.
4. **A permanent trail.** Create a multi-region CloudTrail trail to its own bucket (Chapter 14, section 3.7), and add S3 data events for `$BUCKET` so the instance's `GetObject` calls become visible.
5. **Flow logs.** Enable VPC Flow Logs (REJECT only) on the instance's network interface and find a rejected port 22 attempt from your `nc` test.
6. **Snapshot and rebuild.** Snapshot the root volume (Chapter 09), create an AMI from the instance, and launch a second instance from it with no user data.
7. **HTTPS.** Explain why you can't simply add port 443 here, and what Associate-level services (ALB + ACM, or CloudFront) solve it.

---

## 8. Full teardown

Delete in dependency order: things that use other things go first. If your shell lost the variables, recover them:

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET=lab1-assets-$ACCOUNT_ID
INSTANCE_ID=$(aws ec2 describe-instances --filters Name=tag:Name,Values=lab1-web \
  Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query "Reservations[].Instances[].InstanceId" --output text)
SG_ID=$(aws ec2 describe-security-groups --filters Name=group-name,Values=lab1-web \
  --query "SecurityGroups[0].GroupId" --output text)
TOPIC_ARN=arn:aws:sns:us-east-1:$ACCOUNT_ID:lab1-alerts
```

**Step 1: the alarm** (it references the instance and the topic).

```bash
aws cloudwatch delete-alarms --alarm-names lab1-web-high-cpu
```

**Step 2: the instance** (it uses the security group and the instance profile; its root volume goes with it).

```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID
```

**Step 3: the security group** (can only be deleted once no network interface uses it).

```bash
aws ec2 delete-security-group --group-id $SG_ID
```

**Step 4: IAM** (profile before role; policies before role).

```bash
aws iam remove-role-from-instance-profile --instance-profile-name lab1-web-profile --role-name lab1-web-role
aws iam delete-instance-profile --instance-profile-name lab1-web-profile
aws iam delete-role-policy --role-name lab1-web-role --policy-name lab1-s3-read-assets
aws iam detach-role-policy --role-name lab1-web-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name lab1-web-role
```

**Step 5: S3** (a bucket must be empty before deletion).

```bash
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
```

**Step 6: SNS** (deleting the topic removes its subscriptions).

```bash
aws sns delete-topic --topic-arn $TOPIC_ARN
```

**Step 7: the budget.** Optional: it's free, and you may prefer to keep a budget permanently. To remove it:

```bash
aws budgets delete-budget --account-id $ACCOUNT_ID --budget-name lab1-budget
```

**Step 8: local files.**

```bash
cd ~ && rm -rf ~/lab1
```

**Step 9: verify nothing is left.**

```bash
aws ec2 describe-instances --filters Name=tag:Project,Values=lab1 \
  Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query "Reservations[].Instances[].InstanceId" --output text     # empty
aws ec2 describe-volumes --filters Name=tag:Project,Values=lab1 \
  --query "Volumes[].VolumeId" --output text                         # empty
aws iam get-role --role-name lab1-web-role 2>&1 | grep -o NoSuchEntity
aws s3api head-bucket --bucket $BUCKET 2>&1 | grep -oE "404|Not Found"
bash find-leftovers.sh      # the all-regions script from Chapter 15, section 3.7
```

CloudTrail event history and the CloudWatch metrics for the terminated instance need no cleanup; they expire on their own and cost nothing.

---

## 9. Reflection questions

1. Visitors see the logo, but the bucket is private. Trace the path of the image bytes from S3 to a visitor's browser and name the identity that reads from S3.
2. Why is Session Manager safer than SSH with a key pair, even if the SSH port were limited to your home IP?
3. The role's `ListBucket` statement has a `s3:prefix` condition. What would an attacker who compromised nginx gain if you had used `AmazonS3ReadOnlyAccess` instead?
4. Using the shared responsibility model, list three things in this lab that were your responsibility and three that were AWS's.
5. Your teardown order put the instance before the security group and the instance profile. What error do you get if you reverse it, and why?
6. Which parts of this design are single points of failure? Which Associate-level services from the course map would remove each one?
7. If your bill shows $11 next month for this lab, which two tools from Chapter 15 should have warned you, and which command would find the culprit?

**Previous:** [Chapter 15 · Pricing, Billing and Cost Control](15-pricing-billing-and-cost-control.md)
**Next:** [Level 2 · Associate](../02-Associate/README.md)
