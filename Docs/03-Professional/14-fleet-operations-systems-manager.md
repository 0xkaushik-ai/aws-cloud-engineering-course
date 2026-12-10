# Chapter 14 · Fleet Operations with Systems Manager

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Foundation 08 · Connecting to and Managing EC2](../01-Foundation/08-connecting-and-managing-ec2.md), [Associate 04 · Auto Scaling and Launch Templates](../02-Associate/04-auto-scaling-and-launch-templates.md), [Associate 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md), [Chapter 09 · Secrets and Configuration](09-secrets-and-configuration.md), [Chapter 11 · Threat Detection](11-threat-detection.md)
> **Exam relevance:** DOP-C02 Domain 2 (Configuration Management and IaC) and Domain 5 (Incident and Event Response); SCS-C02 Domain 3 (Infrastructure Security: patching, secure access) and Domain 2 (session logging)

## Learning objectives

By the end of this chapter you can:

- Explain how the SSM Agent, IAM and the Systems Manager endpoints make an instance "managed".
- Replace SSH and bastion hosts with Session Manager, with full session logging.
- Run commands across a fleet safely with Run Command rate controls.
- Patch a fleet with Patch Manager baselines, patch groups or patch policies, and maintenance windows.
- Enforce desired state with State Manager and automate operational procedures with Automation runbooks.
- Collect software inventory, manage servers outside AWS with hybrid activations, and know what Fleet Manager and Parameter Store add.

---

## 1. Theory

### 1.1 What Systems Manager is

AWS Systems Manager (SSM) is a collection of operations tools for **managed nodes**: EC2 instances, on-premises servers, VMs in other clouds and edge devices. Its idea is simple: an **agent on each node polls AWS** for work over HTTPS. Nothing connects *in* to the node, so you need no open inbound ports, no SSH keys and no bastion host.

```
            ┌───────────────────── AWS Systems Manager (regional) ─────────────────────┐
            │ Session Manager  Run Command  Patch Manager  State Manager  Automation   │
            │ Inventory        Fleet Manager  Parameter Store  Maintenance Windows      │
            └───────────────▲───────────────────────────────────────▲─────────────────┘
                            │ HTTPS 443, outbound only               │
             ┌──────────────┴──────────────┐          ┌──────────────┴──────────────┐
             │ EC2 instance                │          │ On-prem server (hybrid)     │
             │ SSM Agent + instance profile│          │ SSM Agent + activation code │
             │ (or Default Host Mgmt role) │          │ → "mi-" managed node ID     │
             └─────────────────────────────┘          └─────────────────────────────┘
```

**Analogy:** instead of a technician driving to each branch office with keys (SSH), every office has a staff member who phones head office every few minutes and asks "anything for me?". Head office hands them signed instructions and they report back. The doors stay locked.

### 1.2 Becoming a managed node

Three conditions must all be true:

| Requirement | Detail | Typical failure |
|---|---|---|
| **SSM Agent installed and running** | Preinstalled on Amazon Linux 2/2023, recent Ubuntu, Windows Server AMIs from AWS | Custom or older AMIs without the agent |
| **Permissions** | An instance profile with the managed policy `AmazonSSMManagedInstanceCore`, **or** account-wide **Default Host Management Configuration (DHMC)**, which gives every EC2 instance a role automatically (IMDSv2 required) | No instance profile; policy missing |
| **Network path** to the SSM endpoints | Internet via IGW/NAT, **or** VPC interface endpoints for `ssm`, `ssmmessages` and `ec2messages` (Associate chapter 02) | Private subnet with no NAT and no endpoints |

When all three hold, the node appears in `aws ssm describe-instance-information` with `PingStatus: Online`. If it does not, check these three in order; it is almost always one of them.

**Default Host Management Configuration** is an account- and Region-level setting. It is the best way to make *every* instance manageable without touching each instance profile, and it keeps working even if an application team replaces the instance profile with their own.

### 1.3 Session Manager

Session Manager gives you an interactive shell (or a port forward) to a managed node through the AWS API.

| | SSH + bastion | Session Manager |
|---|---|---|
| Inbound ports | 22 open somewhere | None |
| Credentials | Key files to distribute, rotate, revoke | IAM (and SSO); MFA through your identity provider |
| Authorization | Whoever has the key | IAM policy: which users, which instances (by tag), which documents |
| Audit | Shell history, if anyone kept it | CloudTrail `StartSession` + full session transcript to S3/CloudWatch Logs |
| Private instances | Bastion host needed | Works through VPC endpoints |
| Port forwarding | `ssh -L` | `AWS-StartPortForwardingSession` and `AWS-StartPortForwardingSessionToRemoteHost` (reach an RDS database through an instance) |

**Session preferences** live in a Session-type document named `SSM-SessionManagerRunShell`. They control:

- **Logging**: send session output to an S3 bucket and/or a CloudWatch Logs group, optionally requiring encryption. Streaming to CloudWatch Logs gives near real-time transcripts.
- **KMS encryption** of the session data channel (Chapter 10), on top of TLS.
- **Run As**: start Linux sessions as a specific OS user instead of `ssm-user`, optionally per IAM principal via the `SSMSessionRunAs` tag.
- **Idle and maximum session timeouts**.
- **Shell profile**: commands run at session start (for example `exec bash`, or setting a banner).

**Limiting who can connect to what** with IAM:

```json
{
  "Effect": "Allow",
  "Action": "ssm:StartSession",
  "Resource": "arn:aws:ec2:us-east-1:123456789012:instance/*",
  "Condition": {"StringEquals": {"ssm:resourceTag/Team": "${aws:PrincipalTag/Team}"}}
}
```

Pair it with `ssm:TerminateSession` restricted to the user's own sessions (resource `arn:aws:ssm:*:*:session/${aws:username}-*`).

### 1.4 Run Command

Run Command executes an **SSM document** (a JSON/YAML definition of steps) on many nodes at once. Common AWS documents: `AWS-RunShellScript`, `AWS-RunPowerShellScript`, `AWS-RunPatchBaseline`, `AWS-ConfigureAWSPackage`, `AWS-UpdateSSMAgent`.

**Targeting:** by instance IDs, by **tags** (`Key=tag:Env,Values=prod`), or by resource group.

**Rate controls** protect you from breaking the whole fleet at once:

- `--max-concurrency`: how many nodes run at the same time (`10` or `10%`).
- `--max-errors`: stop sending to new nodes after this many failures (`1` or `5%`).

**Output:** the console shows only the first part of the output (check current limit); send full output to S3 or CloudWatch Logs (`--output-s3-bucket-name`, `--cloud-watch-output-config`).

**Run Command vs SSH loops:** every invocation is logged in CloudTrail and SSM, permissions are IAM-based per document, and you get per-node status. A `for host in $(cat hosts); do ssh ...` loop gives you none of that.

### 1.5 Patch Manager

```
 Patch baseline           which patches are approved
   (rules + exceptions)   e.g. Security + Critical/Important, auto-approve after 7 days
        │
        ▼
 Patch group / patch policy   which nodes use which baseline
        │
        ▼
 Maintenance window       when it may happen (cron, duration, cutoff)
        │
        ▼
 AWS-RunPatchBaseline     Operation=Scan (report only) or Install (patch + reboot option)
        │
        ▼
 Compliance data          per node: installed, missing, failed → Config / Security Hub / Explorer
```

**Patch baselines:**

- AWS provides **predefined** baselines per OS (for example `AWS-AmazonLinux2023DefaultPatchBaseline`).
- **Custom** baselines define approval rules by classification and severity, an auto-approval delay (`ApproveAfterDays`) or a cut-off date, explicitly approved and rejected patches, and alternate repositories.
- The auto-approval delay gives you a **soak period**: patches go to dev on day 0 and to prod after 7 days, using the same baseline rules.

**Assigning baselines:**

- **Patch policies** (through Quick Setup) are the current recommended way: one policy defines baselines, scan and install schedules, and targets across accounts and Regions in an Organization.
- **Patch groups** (the `Patch Group` or `PatchGroup` tag on the instance, registered to a baseline) are the older mechanism, still common in existing estates and on the exams.

**Scan vs Install:** run `Scan` often (daily) for compliance visibility; run `Install` in maintenance windows. Use `RebootOption=RebootIfNeeded` (default for Install) or `NoReboot` when the application orchestrates its own reboots.

**Immutable alternative:** in Auto Scaling fleets, many teams do not patch in place; they bake a new AMI (EC2 Image Builder) and roll it out with an instance refresh (Chapter 15). Patch Manager then serves as a compliance **scanner** and as the tool for long-lived servers.

### 1.6 Maintenance windows

A maintenance window has a **schedule** (cron or rate, with time zone), a **duration** (hours) and a **cutoff** (stop starting new tasks this many hours before the end). You register **targets** (tags or instance IDs) and **tasks** (Run Command, Automation, Lambda or Step Functions), each with its own concurrency and error limits and a priority.

Typical pattern: Sunday 03:00 local, duration 3 hours, cutoff 1 hour, task 1 = `AWS-RunPatchBaseline` Install at 25% concurrency, task 2 = a health-check script.

### 1.7 State Manager

State Manager keeps nodes in a **desired state** by applying an **association**: a document plus targets plus a schedule. If something drifts, the next run fixes it, and new nodes that match the targets are configured automatically when they register.

Examples:

- Keep the CloudWatch agent installed and configured on every `Env=prod` instance.
- Run `AWS-GatherSoftwareInventory` every 12 hours.
- Ensure an OS hardening script or an Ansible playbook (`AWS-ApplyAnsiblePlaybooks`) is applied daily.
- Join Windows instances to a domain on first boot.

Association compliance (`COMPLIANT`/`NON_COMPLIANT`) is reported to Systems Manager compliance and can feed Config and Security Hub.

### 1.8 Automation runbooks

Automation documents (runbooks) orchestrate **AWS API calls** and steps, not just commands on an instance: `aws:executeAwsApi`, `aws:runCommand`, `aws:waitForAwsResourceProperty`, `aws:approve` (manual approval), `aws:branch`, `aws:executeScript` (Python/PowerShell), `aws:invokeLambdaFunction`.

| Use | Example runbook |
|---|---|
| Routine operations | `AWS-RestartEC2Instance`, `AWS-StopEC2Instance` |
| Image pipelines | `AWS-UpdateLinuxAmi` (patch and create a new AMI) |
| Config remediation (Chapter 11) | `AWS-ConfigureS3BucketVersioning`, `AWS-DisablePublicAccessForSecurityGroup` |
| Incident response | Isolate an instance, snapshot volumes, collect logs |
| Troubleshooting | `AWSSupport-TroubleshootSSH`, `AWSSupport-ExecuteEC2Rescue` |

Runbooks run under the caller's permissions or an **`AutomationAssumeRole`**, support rate control across many targets, multi-account and multi-Region execution, and change approval through **Change Manager**. They are the bridge between "a finding fired" (EventBridge) and "something was done, safely and audibly".

### 1.9 Inventory, Fleet Manager, Parameter Store

- **Inventory** collects installed applications, packages, network config, Windows updates, services, files and custom data from nodes. A **resource data sync** exports it to S3 for Athena queries across accounts ("which instances still run OpenSSL 1.1?").
- **Fleet Manager** is a console UI over the managed fleet: file system browser, process and user lists, performance counters, Windows registry and event logs, and RDP to Windows through Session Manager without opening port 3389.
- **Parameter Store** (covered in [Chapter 09](09-secrets-and-configuration.md)) is part of Systems Manager. Documents and runbooks reference parameters as `{{ssm:/app/prod/log-level}}`, and the public parameters `/aws/service/ami-amazon-linux-latest/...` resolve the latest AMI IDs.

**Other capabilities in brief:** **OpsCenter** (operational work items, OpsItems, created from alarms and events), **Incident Manager** (on-call, escalation and response plans), **Distributor** (package your own agents), **Explorer** and the unified Systems Manager console for an Organization-wide view (check current naming and features).

### 1.10 Hybrid activations

Servers outside AWS become managed nodes with a **hybrid activation**:

1. Create an IAM **service role** that Systems Manager assumes on behalf of hybrid nodes (trust `ssm.amazonaws.com`, policy `AmazonSSMManagedInstanceCore`).
2. `aws ssm create-activation` returns an **activation code** and **activation ID**, with a registration limit and expiry.
3. On the server, install the SSM Agent and register with the code and ID.
4. The node appears with an ID starting with `mi-`.

Notes: hybrid nodes use the **advanced-instances tier** for Session Manager access to on-prem nodes and for higher node counts (paid per node-hour; check current pricing). Treat activation codes like secrets and give them short expirations.

### 1.11 Trade-offs and failure modes

| Trap | Effect | Fix |
|---|---|---|
| Instances not showing as managed | Nothing works | Agent, permissions, network: check in that order; enable DHMC |
| Session logging not configured | No transcript of what admins typed | Set preferences once per Region via IaC; enforce encryption |
| `--max-concurrency 100%` with a bad script | Whole fleet broken in seconds | Small concurrency and low `max-errors`; test on one tag first |
| Patching all AZs at once | Outage during reboots | Target by AZ or use 25% concurrency; ensure ALB health checks drain |
| Patching immutable ASG instances in place | Drift between AMI and running fleet | Bake AMIs and refresh; use Patch Manager only to scan |
| Broad `ssm:SendCommand` permissions | Root on every instance for anyone with the permission | Restrict by document and by target tags |

**Security note:** `ssm:SendCommand` and `ssm:StartSession` are equivalent to root access on the targeted nodes. Grant them as carefully as you would SSH keys to production.

---

## 2. Real-world scenario

### "Northgrid Energy" and the 900 unpatched servers

**The company:** Northgrid runs 640 EC2 instances across 6 accounts plus 260 on-prem Linux and Windows servers in two plants.

**The problem:**

- An audit found 38% of servers more than 90 days behind on critical patches. Patching was a manual SSH/RDP process by a 4-person ops team.
- 31 people held SSH keys to production; 4 of them had left the company. Two bastion hosts had port 22 open to a /16 corporate range.
- A critical OpenSSL CVE was announced; it took the team 11 days to even *list* the affected servers.
- Change records showed "ran script on servers" with no output stored.

**The solution:**

| Problem | Systems Manager feature | Detail |
|---|---|---|
| Instances not managed | DHMC in every account and Region; VPC endpoints in private VPCs | 640 of 640 EC2 online within a week |
| On-prem servers | Hybrid activation, advanced tier | 260 `mi-` nodes |
| Patch backlog | Patch policy: Security/Critical+Important, 3-day delay for dev, 10-day for prod | Weekly maintenance windows per AZ at 25% concurrency |
| SSH keys and bastions | Session Manager with tag-based IAM, KMS encryption, CloudWatch Logs transcripts | Port 22 closed everywhere; bastions deleted |
| "Which servers have OpenSSL X?" | Inventory every 12 h + resource data sync to S3 + Athena | Answer in one query |
| Unrecorded changes | Run Command with S3 output; Change Manager approvals for prod runbooks | Full audit trail |

**Outcome:** patch compliance went from 62% to 97% in eight weeks. The next critical CVE was inventoried in 20 minutes and patched across the fleet in 4 days, without a single SSH key. Two bastion hosts and their costs disappeared.

**Lesson:** fleet operations at scale is about removing human access paths and replacing them with audited, rate-controlled automation.

---

## 3. Commands

### 3.1 Is the node managed?

```bash
aws ssm describe-instance-information \
  --query "InstanceInformationList[].[InstanceId,PingStatus,PlatformName,AgentVersion]" --output table
```

- Lists every node that has registered; `PingStatus` should be `Online`.

```bash
aws ssm update-service-setting \
  --setting-id arn:aws:ssm:us-east-1:123456789012:servicesetting/ssm/managed-instance/default-ec2-instance-management-role \
  --setting-value service-role/AWSSystemsManagerDefaultEC2InstanceManagementRole
```

- Enables Default Host Management Configuration in this Region. The named role must exist (the console's DHMC setup creates it with the `AmazonSSMManagedEC2InstanceDefaultPolicy` policy).

### 3.2 Session Manager

```bash
aws ssm start-session --target i-0123456789abcdef0
```

- Requires the **Session Manager plugin** installed locally next to the AWS CLI.

```bash
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["mydb.cluster-abc.us-east-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```

- Forwards `localhost:15432` through the instance to the database. No inbound rule on the instance; the database SG must allow the instance.

Session preferences (logging to CloudWatch Logs), `session-prefs.json`:

```json
{
  "schemaVersion": "1.0",
  "description": "Session Manager preferences",
  "sessionType": "Standard_Stream",
  "inputs": {
    "s3BucketName": "",
    "cloudWatchLogGroupName": "/ssm/sessions",
    "cloudWatchEncryptionEnabled": false,
    "cloudWatchStreamingEnabled": true,
    "kmsKeyId": "",
    "runAsEnabled": false,
    "idleSessionTimeout": "20"
  }
}
```

```bash
aws ssm create-document --name SSM-SessionManagerRunShell \
  --document-type Session --content file://session-prefs.json
# if it already exists:
aws ssm update-document --name SSM-SessionManagerRunShell \
  --content file://session-prefs.json --document-version '$LATEST'
```

- The instance role needs `logs:CreateLogStream`, `logs:PutLogEvents` and `logs:DescribeLogGroups`/`DescribeLogStreams` on the group for streaming to work.
- Set `cloudWatchEncryptionEnabled: true` only if the log group is KMS-encrypted.

### 3.3 Run Command

```bash
CMD=$(aws ssm send-command \
  --document-name AWS-RunShellScript \
  --targets Key=tag:Env,Values=lab14 \
  --parameters 'commands=["uptime","df -h /","rpm -q openssl"]' \
  --max-concurrency 50% --max-errors 1 \
  --comment "lab14 health check" \
  --cloud-watch-output-config CloudWatchOutputEnabled=true,CloudWatchLogGroupName=/ssm/runcommand \
  --query Command.CommandId --output text)

aws ssm list-command-invocations --command-id $CMD --details \
  --query "CommandInvocations[].[InstanceId,Status,CommandPlugins[0].Output]" --output text
```

- `--targets Key=tag:Env,Values=lab14`: every managed node with that tag.
- `--parameters`: document parameters; `commands` is a list of shell lines.
- `--max-concurrency` / `--max-errors`: rate controls (section 1.4).
- `--cloud-watch-output-config`: full stdout/stderr to CloudWatch Logs.

```bash
aws ssm get-command-invocation --command-id $CMD --instance-id i-0123456789abcdef0 \
  --query "[Status,StandardOutputContent]"
```

### 3.4 Patch Manager

```bash
aws ssm describe-patch-baselines --filters Key=OWNER,Values=AWS \
  --query "BaselineIdentities[?OperatingSystem=='AMAZON_LINUX_2023'].[BaselineName,BaselineId]" --output table

BASELINE=$(aws ssm create-patch-baseline --name lab14-al2023-security \
  --operating-system AMAZON_LINUX_2023 \
  --approval-rules 'PatchRules=[{PatchFilterGroup={PatchFilters=[{Key=CLASSIFICATION,Values=[Security]},{Key=SEVERITY,Values=[Critical,Important]}]},ApproveAfterDays=7}]' \
  --description "Security, critical and important, 7-day soak" \
  --query BaselineId --output text)

aws ssm register-patch-baseline-for-patch-group --baseline-id $BASELINE --patch-group lab14
```

- `--approval-rules`: approve Security patches with Critical or Important severity 7 days after release.
- `register-patch-baseline-for-patch-group`: instances tagged `Patch Group=lab14` (or `PatchGroup=lab14`) now use this baseline.

```bash
aws ssm send-command --document-name AWS-RunPatchBaseline \
  --targets Key=tag:Env,Values=lab14 --parameters Operation=Scan

aws ssm describe-instance-patch-states --instance-ids i-0123456789abcdef0 \
  --query "InstancePatchStates[].[InstanceId,BaselineId,InstalledCount,MissingCount,FailedCount,Operation]" --output table

aws ssm describe-instance-patches --instance-ids i-0123456789abcdef0 \
  --filters Key=State,Values=Missing --query "Patches[].[Title,Severity]" --output table
```

### 3.5 Maintenance windows

```bash
MW=$(aws ssm create-maintenance-window --name lab14-sunday \
  --schedule "cron(0 3 ? * SUN *)" --schedule-timezone "Europe/London" \
  --duration 3 --cutoff 1 --no-allow-unassociated-targets \
  --query WindowId --output text)

TGT=$(aws ssm register-target-with-maintenance-window --window-id $MW \
  --resource-type INSTANCE --targets Key=tag:Env,Values=lab14 \
  --query WindowTargetId --output text)

aws ssm register-task-with-maintenance-window --window-id $MW \
  --task-arn AWS-RunPatchBaseline --task-type RUN_COMMAND \
  --targets Key=WindowTargetIds,Values=$TGT \
  --max-concurrency 25% --max-errors 1 --priority 1 \
  --task-invocation-parameters '{"RunCommand":{"Parameters":{"Operation":["Install"]}}}'
```

- `--schedule`: cron in the AWS six-field format; `--schedule-timezone` makes it local time.
- `--duration 3 --cutoff 1`: window lasts 3 hours; no new tasks start in the last hour.
- `--targets Key=WindowTargetIds`: run the task on the registered window target.

### 3.6 State Manager and Inventory

```bash
aws ssm create-association --association-name lab14-inventory \
  --name AWS-GatherSoftwareInventory \
  --targets Key=InstanceIds,Values=* \
  --schedule-expression "rate(12 hours)"

aws ssm create-association --association-name lab14-cwagent \
  --name AWS-ConfigureAWSPackage \
  --targets Key=tag:Env,Values=lab14 \
  --parameters action=Install,name=AmazonCloudWatchAgent \
  --schedule-expression "rate(1 day)"

aws ssm list-inventory-entries --instance-id i-0123456789abcdef0 \
  --type-name AWS:Application --query "Entries[?Name=='openssl']"
```

- `Key=InstanceIds,Values=*`: all managed nodes, including future ones.
- An association runs immediately on creation and then on its schedule.

### 3.7 Automation

```bash
EXEC=$(aws ssm start-automation-execution --document-name AWS-RestartEC2Instance \
  --parameters InstanceId=i-0123456789abcdef0 --query AutomationExecutionId --output text)

aws ssm get-automation-execution --automation-execution-id $EXEC \
  --query "AutomationExecution.[AutomationExecutionStatus,StepExecutions[].[StepName,StepStatus]]"
```

### 3.8 Hybrid activation

```bash
aws ssm create-activation --default-instance-name onprem-web \
  --iam-role SSMServiceRole --registration-limit 5 \
  --expiration-date 2026-12-17T00:00:00Z \
  --tags Key=Env,Value=onprem
# returns ActivationId and ActivationCode

# on the server (Linux, after installing the agent package):
sudo amazon-ssm-agent -register -code "<ActivationCode>" -id "<ActivationId>" -region us-east-1
sudo systemctl restart amazon-ssm-agent
```

### 3.9 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws ssm describe-instance-information` | Which nodes are managed and online |
| `aws ssm update-service-setting` (DHMC) | Make every EC2 instance manageable |
| `aws ssm start-session` | Shell or port forwarding without SSH |
| `aws ssm create-document` / `update-document` (`SSM-SessionManagerRunShell`) | Session logging preferences |
| `aws ssm send-command` / `list-command-invocations` / `get-command-invocation` | Run Command |
| `aws ssm create-patch-baseline` / `register-patch-baseline-for-patch-group` | Patch baselines |
| `aws ssm describe-instance-patch-states` / `describe-instance-patches` | Patch compliance |
| `aws ssm create-maintenance-window` / `register-target-with-maintenance-window` / `register-task-with-maintenance-window` | Scheduled operations |
| `aws ssm create-association` / `list-inventory-entries` | State Manager and Inventory |
| `aws ssm start-automation-execution` / `get-automation-execution` | Runbooks |
| `aws ssm create-activation` | Hybrid nodes |

---

## 4. Hands-on lab

**Goal:** launch two managed instances with no SSH, log sessions to CloudWatch, run a command across the fleet, scan for patches, set a maintenance window and collect inventory.

**Cost:** two `t3.micro` instances (Free Tier eligible for `t2.micro`/`t3.micro` depending on account; otherwise a few cents an hour). CloudWatch Logs pennies. Terminate them in section 5.

1. **Instance role.**

   ```bash
   export AWS_REGION=us-east-1
   aws iam create-role --role-name lab14-ec2 --assume-role-policy-document '{
     "Version":"2012-10-17","Statement":[{"Effect":"Allow",
     "Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
   aws iam attach-role-policy --role-name lab14-ec2 \
     --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
   aws iam attach-role-policy --role-name lab14-ec2 \
     --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
   aws iam create-instance-profile --instance-profile-name lab14-ec2
   aws iam add-role-to-instance-profile --instance-profile-name lab14-ec2 --role-name lab14-ec2
   ```

   `CloudWatchAgentServerPolicy` lets the instance write session logs and agent metrics.

2. **Security group with no inbound rules.**

   ```bash
   VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query "Vpcs[0].VpcId" --output text)
   SG=$(aws ec2 create-security-group --group-name lab14-noinbound --description "no inbound" \
     --vpc-id $VPC --query GroupId --output text)
   ```

3. **Launch two instances** (wait ~10 s after step 1 for the profile to propagate):

   ```bash
   aws ec2 run-instances --count 2 --instance-type t3.micro \
     --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --iam-instance-profile Name=lab14-ec2 --security-group-ids $SG \
     --metadata-options HttpTokens=required \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Env,Value=lab14},{Key=PatchGroup,Value=lab14}]' \
     --query "Instances[].InstanceId" --output text
   ```

4. **Wait until managed** (2-5 minutes), then run section 3.1's `describe-instance-information`.
5. **Session logging.** `aws logs create-log-group --log-group-name /ssm/sessions`, then create or update the preferences document from section 3.2.
6. **Connect.** `aws ssm start-session --target <instance-id>`. Run `whoami`, `sudo dnf check-update | head`, then `exit`. Open the `/ssm/sessions` log group: your keystrokes' output is there. In CloudTrail event history, find the `StartSession` event.
7. **Run Command.** Create the `/ssm/runcommand` log group and run section 3.3 against `tag:Env=lab14`. Confirm both instances report `Success`.
8. **Patch baseline and scan.** Run section 3.4: create the baseline, register patch group `lab14`, run `Scan`, then view `describe-instance-patch-states`. Note `MissingCount`.
9. **Maintenance window.** Create the window, target and task from section 3.5. (It will only run on Sunday; that is fine. Inspect it with `aws ssm get-maintenance-window --window-id $MW`.)
10. **Inventory and desired state.** Create both associations from section 3.6. After a few minutes, query `list-inventory-entries` for `openssl` on one instance.
11. **Automation.** Restart one instance with section 3.7 and watch the step statuses.
12. **Break it on purpose.** Detach `AmazonSSMManagedInstanceCore` from the role, wait 15 minutes or reboot an instance, and watch its `PingStatus` change. Re-attach it. This is the most common "Session Manager doesn't work" cause.

## 5. Cleanup

```bash
aws ssm delete-association --association-id $(aws ssm list-associations \
  --association-filter-list key=AssociationName,value=lab14-inventory --query "Associations[0].AssociationId" --output text)
aws ssm delete-association --association-id $(aws ssm list-associations \
  --association-filter-list key=AssociationName,value=lab14-cwagent --query "Associations[0].AssociationId" --output text)

aws ssm delete-maintenance-window --window-id $MW            # also removes its targets and tasks
aws ssm deregister-patch-baseline-for-patch-group --baseline-id $BASELINE --patch-group lab14
aws ssm delete-patch-baseline --baseline-id $BASELINE

IDS=$(aws ec2 describe-instances --filters Name=tag:Env,Values=lab14 \
  Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query "Reservations[].Instances[].InstanceId" --output text)
aws ec2 terminate-instances --instance-ids $IDS
aws ec2 wait instance-terminated --instance-ids $IDS
aws ec2 delete-security-group --group-id $SG

aws iam remove-role-from-instance-profile --instance-profile-name lab14-ec2 --role-name lab14-ec2
aws iam delete-instance-profile --instance-profile-name lab14-ec2
aws iam detach-role-policy --role-name lab14-ec2 --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam detach-role-policy --role-name lab14-ec2 --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
aws iam delete-role --role-name lab14-ec2

aws logs delete-log-group --log-group-name /ssm/sessions
aws logs delete-log-group --log-group-name /ssm/runcommand
```

Keep the `SSM-SessionManagerRunShell` preferences document if you want session logging in future labs (it costs nothing); otherwise `aws ssm delete-document --name SSM-SessionManagerRunShell`. If you created a hybrid activation, `aws ssm delete-activation --activation-id <id>` and `aws ssm deregister-managed-instance --instance-id mi-...`.

## 6. Common mistakes

- **Instance in a private subnet with no NAT and no `ssm`/`ssmmessages`/`ec2messages` endpoints.** The agent cannot reach SSM.
- **Forgetting the instance profile** or using a role without `AmazonSSMManagedInstanceCore`. Enable DHMC to avoid this class of problem.
- **Keeping port 22 open "just in case".** It defeats the point. Close it.
- **No session logging.** Without it, Session Manager is only marginally more auditable than SSH.
- **Running fleet-wide commands at 100% concurrency.** Always set `--max-concurrency` and `--max-errors`.
- **Overly broad `ssm:SendCommand`/`ssm:StartSession` permissions.** They are root on the instance; scope them by tag and document.
- **Patching every instance in an Auto Scaling group simultaneously.** Use concurrency limits per AZ, or bake new AMIs instead.
- **Treating `Scan` as `Install`.** Scan only reports.

## 7. Review questions

1. List the three conditions for an EC2 instance to become a managed node.
2. How does Session Manager improve on SSH through a bastion host? Give four reasons.
3. *Scenario:* 400 instances in private subnets of a VPC with no internet access must be managed with Session Manager. What do you add?
4. What is the difference between Run Command and State Manager?
5. *Scenario:* security requires that critical OS patches reach production within 14 days of release, but only after 7 days in dev without incident. Design it with Patch Manager.
6. *Scenario:* an auditor asks for a transcript of everything an engineer did on a production server last Tuesday. Which settings must already have been in place?
7. Which SSM capability would you use to restart a service and verify health across 300 instances, stopping if more than 5 fail?
8. How do you bring 50 on-prem servers under Systems Manager management?

<details>
<summary>Answers</summary>

1. SSM Agent installed and running; permissions via an instance profile with `AmazonSSMManagedInstanceCore` or Default Host Management Configuration; network path to the SSM endpoints (internet/NAT or VPC interface endpoints).
2. No inbound ports; no SSH keys to distribute or revoke; IAM-based authorization with tag conditions and SSO/MFA; every session start in CloudTrail and full transcripts in S3/CloudWatch Logs; works for private instances without a bastion.
3. VPC interface endpoints for `com.amazonaws.us-east-1.ssm`, `ssmmessages` and `ec2messages` (with private DNS), a security group allowing 443 from the instances, plus a logs endpoint (and S3 gateway endpoint) if session logs go to CloudWatch Logs or S3.
4. Run Command executes a document once, on demand. State Manager applies a document on a schedule through an association to keep nodes in a desired state, including new nodes that match the targets.
5. One custom baseline approving Security/Critical patches; for dev, a baseline (or patch policy) with `ApproveAfterDays=0` and a weekly maintenance window; for prod, `ApproveAfterDays=7` and a weekly window, so any patch is installed in prod between day 7 and day 14. Track with `describe-instance-patch-states` and compliance reports.
6. Session Manager used for access (no SSH), session preferences with logging to S3 and/or CloudWatch Logs (ideally encrypted with KMS), and CloudTrail recording `StartSession` to identify who connected.
7. Run Command (`AWS-RunShellScript`) targeted by tag with `--max-concurrency` (for example 10%) and `--max-errors 5`; or an Automation runbook with the same rate controls if it needs API steps.
8. Create an IAM service role for SSM, create a hybrid activation (`create-activation`) with a registration limit of 50, install the SSM Agent on each server and register it with the activation code and ID; enable the advanced tier if you need Session Manager on them.

</details>

## Key takeaways

- Systems Manager manages nodes through an outbound-only agent: no inbound ports, no keys.
- Managed = agent + permissions + network. DHMC makes the permissions part automatic.
- Session Manager with logging replaces SSH and bastions with audited, IAM-controlled access.
- Run Command for one-off actions, State Manager for desired state, Automation for multi-step API workflows, all with rate controls.
- Patch Manager baselines plus maintenance windows give you staged, compliant patching; immutable fleets bake AMIs instead.
- Inventory answers "where is this vulnerable package?" in minutes, across AWS and on-prem.

**Previous:** [Chapter 13 · Observability: Tracing and Structured Logging](13-observability-tracing-and-logging.md) · **Next:** [Chapter 15 · Deployment Strategies: Blue/Green, Canary and Rollback](15-deployment-strategies.md)
