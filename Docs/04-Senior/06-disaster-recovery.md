# Chapter 06 · Disaster Recovery: RPO, RTO and Strategies

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Chapter 05 · Multi-Region Architecture](05-multi-region-architecture.md), [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md), [S3 Advanced](../02-Associate/09-s3-advanced.md), [RDS in Depth and Aurora](../02-Associate/06-rds-in-depth-and-aurora.md), [Encryption with KMS](../03-Professional/10-encryption-with-kms.md)
> **Exam relevance:** SAP-C02 Domain 1 (Design for organizational complexity: business continuity) and Domain 2 (Design for new solutions: reliability, DR strategy selection); also DOP-C02 Domain 3 (Resilient cloud solutions) and SCS-C02 (ransomware, backup protection)

## Learning objectives

By the end of this chapter you can:

- Define RPO and RTO precisely and derive them from a business impact analysis rather than from guesswork.
- Choose between backup and restore, pilot light, warm standby and multi-site active/active, and defend the choice with cost and risk numbers.
- Design an AWS Backup strategy with plans, vaults, cross-account and cross-region copies, and Vault Lock.
- Explain where AWS Elastic Disaster Recovery fits and where it does not.
- Run a DR test that produces evidence, not just a checkmark.
- Design for ransomware: the attacker who has your admin credentials, not just the region that fails.

---

## 1. Theory

### 1.1 What a disaster actually is

"Disaster" in AWS conversations is often read as "a region goes down". That is the rarest event on the list. A senior architect plans for the full spectrum:

| Event class | Example | Frequency | Usual blast radius | Typical defense |
|---|---|---|---|---|
| Component failure | Instance, disk, AZ network blip | Weekly at scale | One resource / one AZ | Multi-AZ, Auto Scaling (Associate level) |
| AZ impairment | Power or cooling event in one AZ | A few times a year somewhere | One AZ in one region | Multi-AZ design |
| Regional service impairment | A control plane API degraded for hours | Rare but real | One service in one region | Static stability, multi-region for critical paths |
| **Data corruption** | Bad migration, buggy deploy writes garbage | More common than region loss | All replicas (replication copies the corruption) | Point-in-time backups, versioning |
| **Human error** | `terraform destroy` in the wrong account | Common | Whatever the role could touch | Least privilege, deletion protection, backups in another account |
| **Malicious action** | Ransomware, insider, stolen admin keys | Increasing | Everything the attacker can reach | Immutable, isolated backups (Vault Lock, separate account) |
| Full region loss | Region unreachable for a long period | Very rare | One region | Cross-region DR |

The key insight: **replication is not backup.** Multi-AZ, Aurora Global Database and S3 Cross-Region Replication copy your bad writes and deletes just as faithfully as your good ones. High availability protects against infrastructure failure; backups protect against *logical* failure. You need both, and they answer different questions.

### 1.2 RPO and RTO

```
          last good          disaster           service
          recovery point     strikes            restored
               |                |                   |
  -------------*----------------X-------------------*------------> time
               |<----- RPO ---->|<------- RTO ----->|
               data you lose      time you are down
```

- **Recovery Point Objective (RPO):** the maximum acceptable *data loss*, measured in time. RPO of 15 minutes means you may lose up to the last 15 minutes of writes.
- **Recovery Time Objective (RTO):** the maximum acceptable *downtime*, from the moment of disruption to the moment service is restored to an acceptable level.

Two related terms that show up in mature organizations:

- **MTD (maximum tolerable downtime):** the point beyond which the business suffers irreparable harm. RTO must be comfortably less than MTD.
- **WRT (work recovery time):** after systems are back, time to verify data, replay queued work and reconcile. Teams forget it, then miss their RTO by hours.

**Objectives versus actuals.** RPO and RTO are *objectives* (what the business asked for). What you measure in a test is the *recovery point actual* and *recovery time actual*. A DR plan that has never been tested has an unknown actual, which in practice means "much worse than the objective".

### 1.3 Business impact analysis: where the numbers come from

Engineers love to pick "RPO 0, RTO 0" because it sounds responsible. It is also the most expensive and complex possible answer. A **business impact analysis (BIA)** grounds the numbers in money and obligations.

For each business capability (not each server), ask:

1. **What does an hour of downtime cost?** Lost revenue, SLA credits, staff idle time, reputational damage.
2. **What does losing an hour of data cost?** Re-keying orders, regulatory exposure, customer trust.
3. **Are there hard obligations?** Regulators (banking, health), contracts with SLA penalties.
4. **What are the dependencies?** Checkout depends on payments, identity and inventory. A capability's RTO cannot be better than its slowest critical dependency.
5. **Is there a manual workaround?** A warehouse that can run on paper for a day changes the numbers dramatically.

Then **tier** your workloads. Most organizations end up with three or four tiers:

| Tier | Example | RPO | RTO | Typical strategy |
|---|---|---|---|---|
| 0 (mission critical) | Payments, trading, identity | Seconds | Minutes | Multi-site active/active or warm standby |
| 1 (business critical) | Customer-facing web, order management | Minutes | < 1 hour | Warm standby or pilot light |
| 2 (important) | Internal tools, reporting | Hours | < 24 hours | Pilot light or backup and restore |
| 3 (deferrable) | Dev/test, archives | 24 hours | Days | Backup and restore |

The tier table becomes a **contract** between engineering and the business. When someone asks for Tier 0 treatment, the conversation is now "that costs roughly 2x the current infrastructure plus an on-call rotation; is an hour of outage worth that?"

**Decision rule:** the annual cost of the DR strategy should be lower than the expected annual loss it prevents (probability of event x cost of the event at the slower strategy's RTO/RPO). It rarely needs to be calculated precisely, but doing the arithmetic once usually ends the "everything must be active/active" argument.

### 1.4 The four DR strategies

AWS describes four strategies on a spectrum of cost versus recovery speed.

```
 cheaper, slower                                              expensive, faster
 <------------------------------------------------------------------------------>
 Backup & restore     Pilot light         Warm standby        Multi-site active/active
 data only            data live,          scaled-down but     full capacity in
 in DR region         core infra off      running copy        2+ regions, serving
 RPO hours            RPO minutes         RPO seconds-min     RPO near zero
 RTO hours-a day      RTO tens of min     RTO minutes         RTO near zero
```

#### Backup and restore

Data is backed up and copied to the recovery region (or account). Infrastructure is defined as code but not deployed. In a disaster you deploy the stack and restore the data.

- **Cost:** storage of backups only.
- **RTO driver:** how long the IaC deploy plus the largest data restore take. A 5 TB database restore can take hours. Measure it.
- **Failure modes:** AMIs, secrets or KMS keys not present in the recovery region; IaC that has drifted and no longer deploys; quotas in the DR region at default values (Chapter 09).

#### Pilot light

The data layer is **live** in the recovery region (for example an Aurora Global Database secondary, DynamoDB global table, S3 replication). Compute is defined but off, or at zero (Auto Scaling group with desired 0).

- **Cost:** replicated data stores plus minimal infrastructure.
- **RTO driver:** promoting the database and scaling compute from zero, plus DNS cutover.
- **Failure modes:** scaling from zero depends on control plane APIs (EC2 RunInstances, Auto Scaling) working in the DR region under load from every other customer failing over at the same moment. Capacity is not guaranteed.

#### Warm standby

A complete, **functional but scaled-down** copy runs in the recovery region. It can serve traffic immediately, at reduced capacity, and scales up.

- **Cost:** replicated data plus a small always-on footprint.
- **RTO driver:** DNS or routing cutover plus scale-up time.
- **Big advantage:** you can test it continuously (send a small percentage of synthetic or real traffic). Pilot light is only proven when you turn it on.

#### Multi-site active/active

Two or more regions serve production traffic at the same time. Losing one region is a capacity event, not a recovery event.

- **Cost:** roughly 2x infrastructure, plus significant engineering cost: data must be multi-writer (DynamoDB global tables, Aurora Global Database with write forwarding or application-level partitioning) and the application must handle conflicts and replication lag.
- **Failure modes:** split brain, write conflicts, "last writer wins" silently discarding data, a bad deploy pushed to both regions at once (active/active does not protect against your own bugs).

A variant is **hot standby (active/passive at full scale)**: full capacity in the DR region, but it does not take traffic until failover. It gives active/active RTO without multi-writer complexity.

### 1.5 Cost versus RTO: the comparison table

| Strategy | Typical RPO | Typical RTO | Relative infra cost (vs single region = 1.0) | Operational complexity | Testability |
|---|---|---|---|---|---|
| Backup and restore | Hours (backup frequency) | Hours to a day | ~1.05-1.1 | Low | Low unless you restore regularly |
| Pilot light | Minutes (replication lag) | 10s of minutes to hours | ~1.1-1.3 | Medium | Only when switched on |
| Warm standby | Seconds to minutes | Minutes | ~1.3-1.6 | Medium-high | Continuous |
| Hot standby | Seconds | Minutes | ~2.0 | High | Continuous |
| Multi-site active/active | Near zero | Near zero | ~2.0+ plus engineering | Very high | Continuous (it is production) |

The multipliers are rough planning ranges, not quotes. Model your own workload with the AWS Pricing Calculator.

### 1.6 Static stability and the data plane rule

A recovery plan that calls control plane APIs during the disaster is fragile. Control planes (create, update, delete) are more complex and generally have lower availability than data planes (read the object, route the packet, resolve the DNS name).

- **Prefer pre-provisioned capacity** in the DR region for tight RTOs.
- **Fail over with data plane operations:** Route 53 health checks that flip DNS answers are data plane; editing records via the Route 53 API is control plane. Route 53 Application Recovery Controller (ARC) routing controls were built for exactly this: flipping state through highly available data plane endpoints.
- **Do not depend on the failed region** to fail over. If your runbook's first step is "log in to the console in us-east-1", it fails when us-east-1 is impaired. Know which services have global control planes homed in a single region (IAM, Route 53 record changes, CloudFront configuration) and design so failover does not require changing them.

### 1.7 AWS Backup

AWS Backup centralizes backup policy across EBS, EC2, RDS, Aurora, DynamoDB, EFS, FSx, S3, Storage Gateway, DocumentDB, Neptune, Redshift and more (check the current supported-services list).

Core objects:

```
  Backup plan ---------------------------> Backup vault (encrypted with a KMS key)
   |  rules: schedule, window,              |  recovery points
   |  lifecycle (cold storage, delete),     |  access policy
   |  copy actions (other region/account)   |  Vault Lock (WORM)
   |                                        |
  Backup selection                         Copy -> vault in DR region / DR account
   (resources by tag or ARN,
    IAM role AWS Backup assumes)
```

- **Backup plan:** one or more **rules**. Each rule has a schedule (cron), start and completion windows, a lifecycle (transition to cold storage, delete after N days), optional continuous backup (point-in-time recovery for supported services such as RDS and S3) and **copy actions**.
- **Backup selection:** which resources the plan covers, usually by tag (`backup=daily`). Tag-based selection means new resources are protected automatically when teams tag them, which is how you scale.
- **Backup vault:** the container for recovery points, encrypted with a KMS key. A vault has an access policy, so you can deny `backup:DeleteRecoveryPoint` to everyone.
- **Cross-region copy:** a copy action that sends recovery points to a vault in another region. Protects against regional loss.
- **Cross-account copy:** sends copies to a vault in a different account, ideally a dedicated **backup account** in its own OU. Protects against account compromise. Requires AWS Organizations and cross-account backup enabled in the management account.
- **Organization backup policies:** a policy type in AWS Organizations that pushes backup plans to member accounts, so the central team does not rely on each team to configure backups.
- **Restore testing:** AWS Backup can run scheduled restore tests of recovery points and report the restore duration, which gives you measured RTO evidence for auditors.

#### Vault Lock

Vault Lock enforces write-once-read-many (WORM) on a vault:

| Mode | How it is set | Can it be removed? | Use |
|---|---|---|---|
| **Governance** | `put-backup-vault-lock-configuration` without `--changeable-for-days` | Yes, by principals with the right IAM permissions | Testing, guarding against accidents |
| **Compliance** | With `--changeable-for-days` (a cooling-off grace period, minimum 3 days) | **No.** After the grace period, nobody (not root, not AWS Support) can remove the lock or delete recovery points before their retention ends | Regulatory retention, ransomware protection |

Lock settings include minimum and maximum retention days. A recovery point whose lifecycle is shorter than the minimum will fail to be created in the vault, so align your plans with the lock.

AWS also offers **logically air-gapped vaults**, which are locked by default, encrypted with AWS-owned keys and shareable to a recovery account through AWS RAM. They are designed for "the whole organization is compromised" recovery scenarios. Check current regional availability and supported resource types.

### 1.8 AWS Elastic Disaster Recovery (DRS)

DRS continuously replicates block-level data from servers (on-premises, other clouds or EC2 in another region) into a low-cost **staging area** subnet in the target AWS region. On recovery, it launches full-size EC2 instances from the replicated data.

```
  Source servers (on-prem / EC2 in region A)
     | replication agent: continuous block-level replication
     v
  Staging area subnet (region B): small replication servers + cheap EBS
     | launch on drill or recovery
     v
  Recovery instances (right-sized EC2) in region B
```

- **RPO:** typically seconds (continuous replication).
- **RTO:** typically minutes (boot plus conversion), dominated by your application's own startup and DNS.
- **Drills:** you can launch drill instances without stopping replication, which makes regular testing cheap.
- **Point-in-time:** keeps snapshots so you can recover to a point before corruption or ransomware.

**When to use it:** lift-and-shift workloads, Windows/Linux servers with state on disk, on-premises DR into AWS. **When not to:** cloud-native stacks built on managed services (Aurora, DynamoDB, Lambda). DRS replicates servers, not managed services; use native replication and AWS Backup for those.

### 1.9 Ransomware resilience

The ransomware threat model is different from the region-failure model. Assume the attacker:

- Has administrator credentials in your **workload account**.
- Will try to delete or encrypt backups **before** encrypting production.
- May schedule KMS key deletion so your encrypted backups become unreadable.
- May wait weeks before acting, so recent backups already contain their persistence.

Design responses:

| Attacker capability | Control |
|---|---|
| Deletes backups in the workload account | Copy to a separate **backup account**; workload admins have no access there |
| Deletes backups in the backup account | **Vault Lock compliance mode**; SCPs denying `backup:DeleteBackupVault`, `backup:DeleteRecoveryPoint`, `backup:PutBackupVaultAccessPolicy` changes |
| Schedules KMS key deletion | Backup vault encrypted with a key **owned by the backup account**; SCP denying `kms:ScheduleKeyDeletion` and `kms:DisableKey` except for a break-glass role |
| Changes retention to zero | Vault Lock min retention; organization backup policies |
| Dwell time (weeks) | Retention long enough to reach a clean point (often 35-90 days for critical data); GuardDuty and detection to shorten dwell time |
| Encrypts S3 objects in place | S3 Versioning plus Object Lock; MFA Delete where operationally possible |
| You restore into a compromised environment | A clean **recovery account** and IaC to rebuild from scratch, not into the infected account |

"Immutable, isolated, tested" is the summary. Backups that are immutable but never restored are a hope, not a plan.

### 1.10 DR testing and game days

| Test type | What it proves | Effort | Frequency |
|---|---|---|---|
| Tabletop | The runbook makes sense; people know their roles | Low | Quarterly |
| Component restore | One backup actually restores; measures restore time | Low | Continuous (AWS Backup restore testing) |
| DR drill (isolated) | Stack deploys and data restores in DR region, without touching production traffic | Medium | Quarterly to twice a year |
| Full failover game day | Real traffic moves to the DR region and back | High | Yearly for Tier 0/1 |

Rules for a useful game day:

- **Define success up front:** "Checkout serves 95% of requests successfully in us-west-2 within 30 minutes; data loss under 5 minutes."
- **Measure the actuals** and compare to RPO/RTO. Record every manual step and how long it took.
- **Use the people who will be on call,** not the architect who wrote the runbook.
- **Fail back.** Failing back is often harder than failing over (data written in DR must flow back), and it is the part nobody rehearses.
- **Produce actions,** each with an owner and a date. A game day without follow-ups is theatre.

Chapter 13 covers fault injection (AWS FIS) in depth.

### 1.11 When NOT to go multi-region for DR

- The workload is Tier 2 or 3 and backup and restore meets the BIA.
- The team cannot operate one region well yet (no IaC, no automated deploys). Adding a second region doubles the surface for misconfiguration.
- The dominant risk is data corruption or ransomware; a second live region does not help with those, backups do.
- Data residency rules forbid a copy in another region; consider a second AZ-diverse design plus offline backups in-country.

---

## 2. Real-world scenario

### Design review: "Ledgerly" and the board's demand for "zero downtime"

**The company:** Ledgerly is a B2B invoicing platform, 1,800 business customers, $42M annual revenue, running in us-east-1. After a competitor's 9-hour outage made headlines, the board asks for "zero downtime and zero data loss".

**BIA findings:**

| Capability | Revenue/impact per hour down | Data loss impact | Agreed tier |
|---|---|---|---|
| Invoice API (customers' ERPs call it) | ~$4,800 direct + SLA credits (99.9% SLA) | Lost invoices are a legal problem | Tier 1: RPO 1 min, RTO 30 min |
| Customer web portal | ~$1,500 | Low (reads mostly) | Tier 1: RPO 1 min, RTO 1 h |
| Reporting / analytics | Negligible for a day | Rebuildable from source | Tier 3: RPO 24 h, RTO 48 h |
| Internal admin tools | Staff inconvenience | Low | Tier 2: RPO 4 h, RTO 8 h |

**Options compared for the Invoice API:**

| Option | Est. extra annual cost | RPO actual (tested) | RTO actual (tested) | Engineering effort | Risk |
|---|---|---|---|---|---|
| A. Backup and restore to us-west-2 | ~$18k | 1 h (backup frequency) | ~5 h (DB restore dominates) | 2 weeks | Misses RTO |
| B. Pilot light (Aurora Global DB, ASG at 0) | ~$70k | < 1 s typical lag | ~45 min (scale-out from zero was slow in drill) | 6 weeks | Capacity at DR time not guaranteed |
| C. Warm standby (Aurora Global DB, 2 small tasks always on, ARC routing control) | ~$110k | < 1 s typical lag | ~12 min | 8 weeks | Moderate |
| D. Active/active (DynamoDB global tables rewrite) | ~$450k + 6-month rewrite | ~0 | ~0 | 6+ months | High: conflict handling in an invoicing system |

**Decision:** Option C for the Invoice API and portal; backup and restore for reporting and admin tools. All tiers get AWS Backup with cross-account copies to a locked backup account, because the BIA showed ransomware was the most likely catastrophic event and none of options B-D protect against it alone.

**How it was defended to the board:**

- "Zero downtime" was reframed as "under 30 minutes, measured twice a year". Option D cost ~4x Option C to reduce expected annual downtime by minutes.
- The expected loss argument: a regional outage of several hours costs ~$25-50k in this business; option C's cost is justified by SLA exposure and contract renewals, option D is not.
- The ransomware control (compliance-mode Vault Lock, 35-day retention, separate account) was presented as the highest value item per dollar.

**Outcome after the first game day:** RTO actual 19 minutes, not 12. The DR region's ECS service had an outdated task definition (a pipeline only deployed to us-east-1), and a Secrets Manager secret had not been replicated. Both were fixed by adding the DR region to the deployment pipeline. The second game day measured 11 minutes.

**Lesson:** the strategy choice is a business decision expressed in numbers. The engineering decision is making sure the DR region gets every deploy, every secret and every quota increase that production gets, or the measured RTO will not match the slide.

---

## 3. Commands

These commands use AWS Backup with DynamoDB, which is cheap to practice on. Replace account IDs and ARNs with your own.

### 3.1 Create backup vaults in two regions

```bash
aws backup create-backup-vault \
  --backup-vault-name ledgerly-primary \
  --region us-east-1

aws backup create-backup-vault \
  --backup-vault-name ledgerly-dr \
  --region us-west-2
```

- `--backup-vault-name`: unique per account and region.
- Without `--encryption-key-arn` the vault uses an AWS managed key for AWS Backup. In production, pass a customer managed key (`--encryption-key-arn arn:aws:kms:...`) so you control the key policy; cross-account copies need a customer managed key.

### 3.2 Create a backup plan with a cross-region copy

`plan.json`:

```json
{
  "BackupPlanName": "tier1-daily",
  "Rules": [
    {
      "RuleName": "daily-35d",
      "TargetBackupVaultName": "ledgerly-primary",
      "ScheduleExpression": "cron(0 5 ? * * *)",
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 240,
      "Lifecycle": { "DeleteAfterDays": 35 },
      "CopyActions": [
        {
          "DestinationBackupVaultArn": "arn:aws:backup:us-west-2:111122223333:backup-vault:ledgerly-dr",
          "Lifecycle": { "DeleteAfterDays": 35 }
        }
      ]
    }
  ]
}
```

```bash
aws backup create-backup-plan --backup-plan file://plan.json --region us-east-1
```

- `ScheduleExpression`: AWS cron in UTC (05:00 daily here).
- `StartWindowMinutes` / `CompletionWindowMinutes`: if the job has not started or finished in these windows it is marked failed or expired. Alarm on that.
- `CopyActions`: the cross-region (or cross-account) copy. Copy has its own lifecycle.

Output includes `BackupPlanId`; save it.

### 3.3 Select resources by tag

`selection.json`:

```json
{
  "SelectionName": "tier1-tagged",
  "IamRoleArn": "arn:aws:iam::111122223333:role/service-role/AWSBackupDefaultServiceRole",
  "ListOfTags": [
    { "ConditionType": "STRINGEQUALS", "ConditionKey": "backup", "ConditionValue": "tier1" }
  ]
}
```

```bash
aws backup create-backup-selection \
  --backup-plan-id <BackupPlanId> \
  --backup-selection file://selection.json
```

- `IamRoleArn`: the role AWS Backup assumes to read and restore resources. The console creates `AWSBackupDefaultServiceRole` the first time you use it; otherwise create a role trusted by `backup.amazonaws.com` with the managed policies `AWSBackupServiceRolePolicyForBackup` and `AWSBackupServiceRolePolicyForRestores`.

### 3.4 On-demand backup, copy and restore

```bash
aws backup start-backup-job \
  --backup-vault-name ledgerly-primary \
  --resource-arn arn:aws:dynamodb:us-east-1:111122223333:table/invoices \
  --iam-role-arn arn:aws:iam::111122223333:role/service-role/AWSBackupDefaultServiceRole

aws backup describe-backup-job --backup-job-id <BackupJobId> \
  --query '{State:State,RecoveryPoint:RecoveryPointArn}'
```

```bash
aws backup start-copy-job \
  --recovery-point-arn <RecoveryPointArn> \
  --source-backup-vault-name ledgerly-primary \
  --destination-backup-vault-arn arn:aws:backup:us-west-2:111122223333:backup-vault:ledgerly-dr \
  --iam-role-arn arn:aws:iam::111122223333:role/service-role/AWSBackupDefaultServiceRole
```

Restore uses resource-type-specific metadata. Fetch it first, edit, then pass it back:

```bash
aws backup get-recovery-point-restore-metadata \
  --backup-vault-name ledgerly-primary \
  --recovery-point-arn <RecoveryPointArn>

aws backup start-restore-job \
  --recovery-point-arn <RecoveryPointArn> \
  --iam-role-arn arn:aws:iam::111122223333:role/service-role/AWSBackupDefaultServiceRole \
  --metadata targetTableName=invoices-restored

aws backup describe-restore-job --restore-job-id <RestoreJobId> \
  --query '{Status:Status,Created:CreationDate,Completed:CompletionDate}'
```

`CompletionDate - CreationDate` is your measured restore time for this data size, the raw input to an RTO estimate.

### 3.5 Vault Lock

```bash
# Governance mode (removable): no --changeable-for-days
aws backup put-backup-vault-lock-configuration \
  --backup-vault-name ledgerly-dr \
  --min-retention-days 7 \
  --max-retention-days 365 \
  --region us-west-2

# Compliance mode (IRREVERSIBLE after the grace period). Do not run in a lab.
# aws backup put-backup-vault-lock-configuration \
#   --backup-vault-name prod-locked --min-retention-days 35 \
#   --max-retention-days 365 --changeable-for-days 3
```

- `--changeable-for-days`: turns on compliance mode after this many days. Until then you can still remove the lock with `delete-backup-vault-lock-configuration`; after it, nobody can.

### 3.6 Monitoring jobs

```bash
aws backup list-backup-jobs --by-state FAILED --by-created-after 2026-12-01T00:00:00Z
aws backup list-copy-jobs --by-state FAILED
aws backup list-recovery-points-by-backup-vault --backup-vault-name ledgerly-dr --region us-west-2
```

AWS Backup emits events to EventBridge; route `FAILED` and `EXPIRED` states to your alerting.

### 3.7 Elastic Disaster Recovery (reference)

```bash
aws drs initialize-service --region us-west-2
aws drs describe-source-servers --region us-west-2
aws drs start-recovery --is-drill \
  --source-servers sourceServerID=s-1234567890abcdef0 \
  --region us-west-2
```

- `initialize-service`: one-time setup per region (creates required roles and templates).
- `--is-drill`: launches drill instances without affecting replication. Use it for every test.

DRS bills per replicating source server per hour plus staging EBS and launched instances; it is not part of the lab.

### 3.8 Command reference

| Command | Purpose |
|---|---|
| `aws backup create-backup-vault` | Create a vault |
| `aws backup create-backup-plan` | Define schedule, lifecycle, copy actions |
| `aws backup create-backup-selection` | Assign resources to a plan (by tag or ARN) |
| `aws backup start-backup-job` | On-demand backup |
| `aws backup start-copy-job` | Copy a recovery point to another vault/region/account |
| `aws backup get-recovery-point-restore-metadata` | Fetch restore parameters |
| `aws backup start-restore-job` / `describe-restore-job` | Restore and measure duration |
| `aws backup put-backup-vault-lock-configuration` | WORM lock (governance or compliance) |
| `aws backup list-backup-jobs --by-state FAILED` | Find failed jobs |
| `aws drs start-recovery --is-drill` | DRS drill |

---

## 4. Hands-on lab

**Goal:** back up a DynamoDB table, copy it to us-west-2, lock the DR vault in governance mode, restore in the DR region and measure your restore time. Cost: cents (on-demand DynamoDB, tiny backups).

1. **Create a test table and data:**

   ```bash
   aws dynamodb create-table --table-name dr-lab-invoices \
     --attribute-definitions AttributeName=id,AttributeType=S \
     --key-schema AttributeName=id,KeyType=HASH \
     --billing-mode PAY_PER_REQUEST \
     --tags Key=backup,Value=tier1 --region us-east-1
   aws dynamodb wait table-exists --table-name dr-lab-invoices
   for i in $(seq 1 50); do
     aws dynamodb put-item --table-name dr-lab-invoices \
       --item "{\"id\":{\"S\":\"inv-$i\"},\"amount\":{\"N\":\"$((i*10))\"}}"
   done
   ```

2. **Create the two vaults** (section 3.1) named `dr-lab-primary` (us-east-1) and `dr-lab-dr` (us-west-2).
3. **Ensure the service role exists.** If `aws iam get-role --role-name AWSBackupDefaultServiceRole --path-prefix /service-role/` fails, open AWS Backup in the console once and create an on-demand backup, which creates it, or create your own role as described in 3.3.
4. **Create the plan and tag selection** (3.2, 3.3) pointing at `dr-lab-primary` with a copy action to `dr-lab-dr`. Save the plan ID and selection ID.
5. **Run an on-demand backup** of `dr-lab-invoices` (3.4). Poll `describe-backup-job` until `COMPLETED`.
6. **Copy it to us-west-2** with `start-copy-job`. Poll with `aws backup describe-copy-job --copy-job-id <id>`. Note the destination recovery point ARN.
7. **Lock the DR vault in governance mode** (3.5, without `--changeable-for-days`).
8. **Simulate an incident:** delete 10 items from the source table. Note the time.
9. **Restore in us-west-2** from the copied recovery point, to a table named `dr-lab-restored`. Use `--region us-west-2`.
10. **Measure:** compute restore duration from `describe-restore-job`. Count items in the restored table:

    ```bash
    aws dynamodb scan --table-name dr-lab-restored --select COUNT --region us-west-2
    ```

    Expected: 50. Write down your RPO actual (time between backup and "incident") and restore time.
11. **Reflect:** write a three-line DR runbook entry for this table, including who runs it and how you would detect that a restore is needed.

## 5. Cleanup

Order matters: the lock and recovery points block vault deletion.

```bash
# 1. Remove the governance lock on the DR vault
aws backup delete-backup-vault-lock-configuration --backup-vault-name dr-lab-dr --region us-west-2

# 2. Delete the backup selection, then the plan
aws backup delete-backup-selection --backup-plan-id <PlanId> --selection-id <SelectionId>
aws backup delete-backup-plan --backup-plan-id <PlanId>

# 3. Delete every recovery point in both vaults
for rp in $(aws backup list-recovery-points-by-backup-vault --backup-vault-name dr-lab-primary \
    --query 'RecoveryPoints[].RecoveryPointArn' --output text); do
  aws backup delete-recovery-point --backup-vault-name dr-lab-primary --recovery-point-arn "$rp"
done
for rp in $(aws backup list-recovery-points-by-backup-vault --backup-vault-name dr-lab-dr \
    --region us-west-2 --query 'RecoveryPoints[].RecoveryPointArn' --output text); do
  aws backup delete-recovery-point --backup-vault-name dr-lab-dr --recovery-point-arn "$rp" --region us-west-2
done

# 4. Delete vaults (wait until recovery point deletion finishes)
aws backup delete-backup-vault --backup-vault-name dr-lab-primary
aws backup delete-backup-vault --backup-vault-name dr-lab-dr --region us-west-2

# 5. Delete tables
aws dynamodb delete-table --table-name dr-lab-invoices --region us-east-1
aws dynamodb delete-table --table-name dr-lab-restored --region us-west-2
```

If you accidentally ran compliance mode and the grace period has passed, you cannot delete the recovery points until retention expires. The storage cost for this lab is tiny, but this is exactly why compliance mode is never used casually.

## 6. Common mistakes

- **Treating replication as backup.** Global tables and replicas copy deletes and corruption instantly.
- **Picking RPO/RTO without a BIA.** Engineering-chosen numbers are either too expensive or not defensible.
- **Backups in the same account as production.** One compromised admin deletes both.
- **KMS keys that do not exist in the DR region or account.** Encrypted snapshots cannot be restored without the key. Plan multi-Region keys or re-encryption on copy.
- **DR region not in the deployment pipeline.** Stale task definitions, missing secrets, old AMIs.
- **Default quotas in the DR region.** The failover tries to launch 200 instances against a default vCPU quota.
- **Runbooks that need the failed region's control plane.**
- **Never testing failback.**
- **Compliance-mode Vault Lock in a test account,** locking you into storage costs for years.
- **Restoring into the compromised account** after ransomware.

## 7. Review questions

1. Define RPO and RTO and give one AWS design decision that improves each.
2. A team has Aurora Multi-AZ and a cross-region read replica. A developer runs a faulty migration that drops a column. Which of these protects them? What should they have?
3. *Scenario:* A retailer's BIA gives RPO 15 minutes and RTO 4 hours for its order system. Budget is tight. The data layer is RDS for PostgreSQL. Which DR strategy is most cost-effective, and how would you meet the RPO?
4. *Scenario:* A company must retain financial backups for 7 years and prove that no administrator, including root, can delete them early. Which AWS Backup feature and mode meet this?
5. Why is a warm standby easier to trust than a pilot light at the same RTO target?
6. *Scenario:* A healthcare company runs 120 Windows and Linux servers on-premises and wants DR into AWS with an RPO of seconds and the ability to test monthly without disrupting replication. Which service?
7. List three controls that protect backups from an attacker with administrator access in the workload account.
8. Why should failover rely on data plane operations? Give an example.

<details>
<summary>Answers</summary>

1. RPO is the maximum acceptable data loss in time; RTO is the maximum acceptable downtime. RPO improves with more frequent backups or continuous replication (PITR, Aurora Global Database). RTO improves with pre-provisioned infrastructure in the recovery site (warm standby) and automated failover.
2. Neither; both replicate the drop. They need point-in-time recovery (automated backups/AWS Backup continuous backup) or snapshots to restore to a time before the migration.
3. Backup and restore (or pilot light if the restore time is too long) with RDS automated backups and cross-region automated backup replication or AWS Backup cross-region copies. Continuous backup/PITR with cross-region replication of automated backups supports a minutes-level RPO; the 4-hour RTO allows deploying compute via IaC and restoring. Measure restore time to confirm.
4. AWS Backup Vault Lock in compliance mode with a minimum retention of 7 years (2,555 days), ideally in a separate backup account.
5. A warm standby is running and can take real or synthetic traffic continuously, so its readiness is constantly proven. A pilot light is only validated when you scale it up, and scale-up depends on control planes and capacity at the worst moment.
6. AWS Elastic Disaster Recovery, using drill launches (`--is-drill`) for monthly tests.
7. Cross-account copy to a dedicated backup account; Vault Lock compliance mode; SCPs denying deletion of vaults/recovery points and KMS key deletion; vault encrypted with a key owned by the backup account.
8. Control planes are more complex and less available, and may be impaired in the same event. Example: Route 53 health checks automatically changing DNS answers (or ARC routing controls) instead of editing records through the API during the outage.

</details>

## Key takeaways

- RPO is data you can lose; RTO is time you can be down. Both come from a business impact analysis, tiered by capability.
- The four strategies trade cost for speed: backup and restore, pilot light, warm standby, active/active. Most organizations need a mix.
- Replication protects against infrastructure failure; immutable, isolated backups protect against corruption, mistakes and ransomware.
- AWS Backup gives policy-driven backups with cross-region and cross-account copies; Vault Lock compliance mode makes them undeletable.
- An untested DR plan has an unknown RTO. Measure actuals in game days, including failback, and fix what they reveal.

**Previous:** [Chapter 05 · Multi-Region Architecture](05-multi-region-architecture.md) · **Next:** [Chapter 07 · Data Platforms: Data Lake, Glue, Athena, Kinesis](07-data-platforms.md)
