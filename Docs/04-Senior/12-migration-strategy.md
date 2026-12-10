# Chapter 12 · Migration Strategy: the 7 Rs, MGN and DMS

> **Level:** Senior · **Time:** ~5 hours · **Prerequisites:** [Chapter 04 · Hybrid Networking](04-hybrid-networking.md), [Chapter 06 · Disaster Recovery](06-disaster-recovery.md), [Associate Chapter 06 · RDS in Depth and Aurora](../02-Associate/06-rds-in-depth-and-aurora.md)
> **Exam relevance:** SAP-C02, Domain 4 (Accelerate Workload Migration and Modernization), which is about a fifth of the exam

## Learning objectives

By the end of this chapter you can:

- Apply the 7 Rs to a portfolio and defend each choice in terms of cost, risk and time.
- Plan discovery with Migration Hub, Application Discovery Service and Migration Evaluator, and explain why dependency mapping matters more than server counts.
- Build a wave plan that groups applications by dependency and risk.
- Explain how AWS Application Migration Service (MGN) rehosts servers with block-level replication, and run its test-then-cutover lifecycle.
- Migrate databases with DMS and schema conversion tools, including change data capture (CDC) for minimal downtime.
- Choose between DataSync, the Snow family, Transfer Family and network transfer for bulk data.
- Write a cutover runbook with explicit go/no-go criteria and a rollback plan.

---

## 1. Theory

### 1.1 Why migrations fail

Most large migrations that fail do not fail on technology. They fail because of:

| Failure mode | What it looks like | Prevention |
|---|---|---|
| Unknown dependencies | App moves, a nightly batch job on another server breaks | Dependency discovery before wave planning |
| Big-bang thinking | 400 servers in one weekend | Waves, starting small, learning per wave |
| Modernizing everything at once | "While we're moving, let's rewrite it" turns 6 months into 3 years | Move first, improve second, unless the business case demands otherwise |
| Data gravity ignored | Moving 200 TB over a 1 Gbps link was "a detail" | Calculate transfer time early (section 1.8) |
| No rollback | Cutover fails at 4 a.m. and nobody knows how to go back | Written rollback plan with a decision time |
| Run costs surprise | Lift-and-shift of oversized servers costs more than on-premises | Right-size from utilization data, not from server specs |
| The licensing trap | Licenses not portable, or more expensive in the cloud | License review in discovery |

AWS describes migration in three phases: **assess** (business case, readiness), **mobilize** (landing zone, skills, detailed portfolio plan, pilots) and **migrate and modernize** (waves). Each phase has a deliverable a senior engineer should insist on.

### 1.2 The 7 Rs

| Strategy | What it means | Typical example | Speed | Cloud benefit | Risk |
|---|---|---|---|---|---|
| **Retire** | Turn it off | Unused reporting server nobody logged into for a year | Fastest | Saves 100% of its cost | Low, if you verify usage |
| **Retain** | Keep on-premises (for now) | Mainframe with a 3-year exit plan; app with a hardware dongle | N/A | None | Low short-term |
| **Rehost** ("lift and shift") | Move the server as-is to EC2 | Windows app server with no available source code | Fast | Low at first; opens the door to later optimization | Low |
| **Relocate** | Move a whole platform without changing it | VMware Cloud on AWS; moving EC2 or containers to another account/region | Fast | Low | Low |
| **Replatform** ("lift, tinker and shift") | Small changes to use managed services | Self-managed MySQL to RDS; app server to Elastic Beanstalk or containers | Medium | Medium: less undifferentiated work | Medium |
| **Repurchase** ("drop and shop") | Replace with SaaS | On-premises CRM to a SaaS CRM | Medium | High for commodity functions | Data migration and process change |
| **Refactor / re-architect** | Redesign for cloud-native | Monolith to event-driven services on Lambda and DynamoDB | Slow | Highest | Highest |

**The decision framework.** For each application ask, in order:

```
Is it still needed? ──no──► RETIRE
        │yes
Can it move now? (licensing, latency to on-prem, hardware, compliance) ──no──► RETAIN (set a review date)
        │yes
Is there a SaaS that does this well, and is it commodity? ──yes──► REPURCHASE
        │no
Is there a business driver that the current architecture blocks?
 (scale, release speed, cost at scale) ──yes──► REFACTOR (fund it as a product project)
        │no
Is there a cheap, low-risk managed-service swap? (DB to RDS, OS upgrade) ──yes──► REPLATFORM
        │no
Is it a whole VMware estate to evacuate quickly? ──yes──► RELOCATE
        │no
REHOST
```

**How to defend rehost.** Rehost is often criticized as "just moving the mess". The senior answer: rehost is a risk-reduction tactic, not an end state. It gets you out of a data center contract, onto infrastructure you can measure, right-size and automate, and it frees the team to modernize one application at a time with real production data. The failure mode is stopping there: budget a post-migration optimization phase (right-sizing, Savings Plans, managed databases) or the cloud bill will be worse than the data center.

**How to defend refactor.** Only with a business case that names what the business gets (faster releases, a new market, elastic scale) and a measured cost. Refactoring during a time-boxed data center exit is the most common way to miss the deadline.

### 1.3 Discovery: know what you have

You cannot plan waves without three kinds of data:

| Data | Why | Source |
|---|---|---|
| Inventory (servers, OS, CPU, RAM, disks) | Sizing and licensing | CMDB (often wrong), discovery tools |
| Utilization over time (CPU, memory, I/O, network) | Right-sizing; on-premises servers are commonly far larger than they need to be | Discovery agents or collectors over 2-4+ weeks |
| Dependencies (who talks to whom, on which ports) | Wave grouping; avoiding broken integrations | Network connection data from agents, flow logs, interviews |

**AWS tools:**

- **AWS Migration Hub:** a single place to track a migration across tools, with a home region that stores the portfolio data. It also offers strategy recommendations.
- **AWS Application Discovery Service (ADS):** collects inventory and utilization. Two collection methods:
  - **Agentless collector** (runs in VMware vCenter): inventory and utilization for VMs, no per-server install.
  - **Discovery agent** (installed on each server): adds running processes and network connections, which is what you need for **dependency mapping**.
  - You can also **import** an existing inventory spreadsheet.
- **Migration Evaluator:** builds the business case (a projected TCO of running the estate on AWS, right-sized, with licensing options). Usually engaged through your AWS account team or a partner.

AWS has been consolidating parts of its migration tooling (for example, AI-assisted migration under AWS Transform). Check the current availability of Migration Hub and ADS for new customers before you design your discovery process around them; the concepts (inventory, utilization, dependencies, business case) are the same whichever tool collects the data.

**Failure mode: trusting the CMDB.** Configuration management databases are almost always incomplete. Run discovery tooling and reconcile with the CMDB; the differences are where the surprises live (the forgotten FTP server that 30 partners upload to every night).

### 1.4 Wave planning

A **wave** is a group of applications migrated together. Good waves are:

- **Dependency-closed:** tightly coupled applications (chatty, low-latency, shared database) move together, or the dependency is explicitly bridged (Direct Connect or VPN, Chapter 04).
- **Risk-ordered:** early waves are low-risk and teach the team; critical systems come once the process is proven.
- **Sized to the team's capacity:** a team that can handle 20 servers per weekend should not schedule 80.

```
Wave 0 (pilot)    : 2-3 non-critical apps, mixed OS. Goal: prove the factory
                    (landing zone, network, MGN, runbooks, monitoring).
Wave 1-2          : low-risk internal apps, rehost. Measure: hours per server, defects.
Wave 3-n          : business apps grouped by dependency cluster, mixed Rs.
Final waves       : critical, complex, regulated (ERP, core DB) with full rehearsals.
Decommission      : turn off source servers after a stabilization period, exit contracts.
```

A **migration factory** is the repeatable process behind waves: standard runbooks, automation (MGN post-launch actions, scripts), a defined RACI and metrics per wave. Speed comes from the factory, not from heroics.

### 1.5 AWS Application Migration Service (MGN)

**MGN** is the primary AWS service for rehost. It performs **continuous block-level replication** from source servers (physical, VMware, Hyper-V, other clouds, or EC2 in another region) into a staging area in your AWS account, then launches EC2 instances from the replicated data.

```
 Source server (on-prem)                          AWS account, target region
 ┌──────────────────────┐   TCP 1500 (data)     ┌──────────────────────────────────┐
 │ AWS Replication Agent│ ────────────────────► │ Staging subnet                    │
 │ (block-level, cont.) │   HTTPS 443 (control) │  replication servers (small EC2)  │
 └──────────────────────┘ ────► MGN endpoint    │  staging EBS volumes (cheap type) │
                                                │                                   │
                                                │   launch test / cutover           │
                                                │        ▼                          │
                                                │ Target subnet: EC2 instance       │
                                                │  (converted: drivers, boot,       │
                                                │   right-sized per launch template)│
                                                └──────────────────────────────────┘
```

**Lifecycle of a source server:**

```
NOT_READY ──(initial sync done)──► READY_FOR_TEST ──(launch test)──► TESTING
   ──(mark ready)──► READY_FOR_CUTOVER ──(launch cutover)──► CUTTING_OVER
   ──► CUTOVER ──(finalize)──► (archive, disconnect)
```

Key design points:

- **Testing is free of downtime:** test instances launch from the replicated data while the source keeps running. Test every server before cutover.
- **Cutover downtime is short:** stop the application, wait for the last blocks to replicate (seconds to minutes), launch cutover instances, switch DNS.
- **Launch settings** (EC2 launch templates per server) control instance type, subnet, security groups and tags. Right-sizing can be applied here.
- **Post-launch actions** can run SSM documents on launched instances (install the SSM agent, CloudWatch agent, remove old monitoring agents).
- **Network:** the agent needs outbound TCP 443 to MGN and S3, and TCP 1500 to the replication servers. Replication can go over the internet (encrypted in transit) or private connectivity.
- **Cost:** MGN offers a free period per source server (check the current number of free hours); you pay for the staging replication servers, EBS and snapshots, then the target instances.

### 1.6 Database migration: DMS and schema conversion

**AWS Database Migration Service (DMS)** moves data between databases while the source stays online.

| Migration type | Description | Example |
|---|---|---|
| **Homogeneous** | Same engine | MySQL on-prem to RDS for MySQL. Often native tools (dump/restore, native replication) are simpler; DMS is useful for CDC or filtering |
| **Heterogeneous** | Different engines | Oracle to Aurora PostgreSQL. Needs **schema conversion** first |

**Schema conversion:** the **AWS Schema Conversion Tool (SCT)** (a desktop app) or **DMS Schema Conversion** (managed, in the console) converts tables, views, stored procedures and functions, and produces an **assessment report** that estimates how much code cannot be converted automatically. That report is a key input to the 7 Rs decision: an Oracle database with 40,000 lines of PL/SQL that converts at 70% is a refactor project, not a quick replatform.

**DMS components:**

```
 Source endpoint ──► Replication instance (or DMS Serverless) ──► Target endpoint
                     │ task: full load, then CDC
                     │ table mappings: which schemas/tables, transformations
                     └ task settings: LOB mode, validation, logging
```

**Migration types for a task:**

| Type | Meaning | Use |
|---|---|---|
| `full-load` | Copy existing data once | Downtime acceptable for the whole copy |
| `cdc` | Replicate ongoing changes only | Initial load done by native tools |
| `full-load-and-cdc` | Copy everything, then stream changes | **Minimal-downtime migrations** |

**How CDC works:** DMS reads the source's transaction log (MySQL binary log, PostgreSQL logical replication, Oracle redo via LogMiner or Binary Reader, SQL Server transaction log/CDC). Prerequisites are engine-specific: for MySQL, binary logging must be enabled with `binlog_format=ROW` and logs retained long enough; for RDS MySQL that means automated backups on and a binlog retention setting.

**Minimal-downtime cutover with CDC:**

```
T-14d  full load starts ──► completes ──► CDC keeps target in sync (lag: seconds)
T-7d   validation (DMS data validation, row counts, app read tests against target)
T-0    stop writes on source ──► wait for CDC lag = 0 ──► validate
       ──► point app at target ──► smoke tests ──► go / no-go
```

**DMS limitations to know:** it migrates data, not everything around it. Secondary indexes, foreign keys, triggers, users, sequences and stored code are not created by DMS during load (create them with schema conversion or native tools, typically after full load for speed). LOB columns need explicit LOB settings and can be slow. Very high change rates may exceed what a replication instance can apply; size and test.

### 1.7 Choosing the data transfer path

**Calculate before you choose.** Transfer time ≈ data size ÷ effective throughput. At roughly 80% efficiency:

| Data | 100 Mbps | 1 Gbps | 10 Gbps |
|---|---|---|---|
| 1 TB | ~1.2 days | ~3 hours | ~17 min |
| 10 TB | ~12 days | ~1.2 days | ~3 hours |
| 100 TB | ~4 months | ~12 days | ~1.2 days |

| Option | Best for | Notes |
|---|---|---|
| **AWS DataSync** | Online transfer of files and objects (NFS, SMB, HDFS, object stores) to S3, EFS, FSx | Agent on-premises; handles scheduling, integrity checks, incremental sync, bandwidth throttling |
| **Snow family** (Snowball Edge devices) | Large datasets where the network is too slow or too expensive | Physical device shipped to you. AWS has changed Snow family availability in recent years (some devices discontinued, availability for new customers restricted); check what is currently offered |
| **AWS Transfer Family** | Partners who must keep using SFTP/FTPS/AS2 | Managed endpoint in front of S3 or EFS; often part of the target architecture, not just migration |
| **S3 directly** (`aws s3 sync`, multipart, Transfer Acceleration) | Small to medium datasets, simple sources | No agent, no scheduling or verification extras |
| **Storage Gateway** | Hybrid period where on-prem apps keep writing | Bridges on-prem protocols to S3/FSx during a long migration |
| **Direct Connect** | Ongoing high, predictable throughput | Lead time of weeks; plan it in the mobilize phase (Chapter 04) |

### 1.8 Cutover planning and rollback

The cutover runbook is the most important migration document. It contains:

1. **Timeline** in minutes, with an owner per step.
2. **Pre-checks:** replication healthy, test results signed off, DNS TTLs lowered days before (to 60 seconds or less), backups taken, communications sent.
3. **Freeze:** stop writes on the source (maintenance page, stop services).
4. **Sync:** final replication (MGN) and CDC lag to zero (DMS).
5. **Switch:** launch cutover instances, update DNS or load balancer targets, update connection strings.
6. **Validation:** smoke tests, business transactions, monitoring dashboards.
7. **Go/no-go decision** at a fixed time, by a named person, against written criteria.
8. **Rollback plan** and its **point of no return**.

**Rollback is a design decision, not an afterthought.** The key question: after cutover, the target receives new writes. If you roll back, what happens to them?

| Rollback approach | How | Trade-off |
|---|---|---|
| Restart the source, discard new writes | Only possible before real users write to the target | Simple; defines a short point of no return |
| Reverse replication | DMS task from new target back to old source, started at cutover | Keeps rollback possible for days; more complex, must be tested |
| Forward-fix only | Accept no rollback after go-live; fix issues in AWS | Honest for some systems; must be an explicit, agreed decision |

**Failure mode: the untested rollback.** A rollback that has never been rehearsed is not a plan. Rehearse the full cutover, including rollback, at least once for critical systems.

---

## 2. Real-world scenario

### "Harbor Freight Lines" exits its data center in 14 months

**The company:** a logistics firm with a data center lease ending in 14 months. 480 VMs (VMware), 3 physical database servers (2 Oracle, 1 SQL Server), 60 TB of file shares, 35 business applications. 1 Gbps internet link; Direct Connect was ordered in month 1.

**Discovery findings (after 4 weeks of agentless collection and agents on 120 critical servers):**

- 74 VMs had no meaningful CPU or network activity: candidates to retire.
- Average CPU utilization across the rest was low; most VMs could drop one or two instance sizes.
- A shipment-tracking cluster of 18 VMs talked constantly to the main Oracle database: they must move together.
- A partner SFTP server received files from 30 partners nightly; it was not in the CMDB.

**The design review: three strategies were compared for the portfolio.**

| Option | Description | Timeline estimate | Risk | Year-1 run cost vs DC |
|---|---|---|---|---|
| A · Rehost everything | MGN for all VMs, Oracle on EC2 | ~9 months | Low | Higher until optimized (oversized, Oracle licensing on EC2) |
| B · Refactor core systems during migration | Rewrite shipment tracking on containers and Aurora | 20+ months | Misses the lease deadline | Lowest eventually |
| **C · Mixed, by application** | Retire 74 VMs; rehost most apps with right-sizing; replatform SQL Server to RDS; Oracle to RDS for Oracle for now, with a post-migration Aurora PostgreSQL project; repurchase the HR app as SaaS; Transfer Family for partner SFTP | ~12 months | Medium | Roughly equal in year 1, lower after Savings Plans |

**Decision:** Option C, with two explicit guardrails written into the plan: no refactoring before the lease exit, and a funded optimization phase in months 13-18. The SCT assessment showed the main Oracle schema had a large amount of PL/SQL that would need manual conversion, which is why Oracle went to RDS for Oracle first rather than straight to PostgreSQL.

**Execution:**

| Need | Solution |
|---|---|
| Discovery | Application Discovery Service agentless collector plus agents on critical servers; dependency groups became waves |
| Business case | Migration Evaluator report for the CFO |
| Waves | 1 pilot wave (3 apps), 8 production waves, Oracle cluster in wave 7 after two full rehearsals |
| Rehost | MGN, launch templates right-sized from utilization data, post-launch actions installing CloudWatch and SSM agents |
| Databases | DMS full load + CDC for SQL Server to RDS and Oracle to RDS for Oracle; reverse DMS task prepared for 72-hour rollback window |
| File shares | DataSync over Direct Connect, incremental syncs nightly, final sync at cutover |
| Partner SFTP | AWS Transfer Family with the same hostname via DNS, partner keys imported |

**Outcome:** the data center was emptied in month 12. One wave was rolled back (a licensing server whose MAC-address-bound license failed on EC2); it was fixed and re-migrated two weeks later. Run costs dropped below data center costs in month 16 after right-sizing and Savings Plans.

**Lesson:** the 7 Rs are applied per application, not per company. The plan that works is boring: discover thoroughly, move first, optimize second, and always know how to go back.

---

## 3. Commands

### 3.1 Application Discovery Service

```bash
# Discovery agents and collectors that have registered
aws discovery describe-agents \
  --query "agentsInfo[].[agentId,hostName,health,collectionStatus]" --output table

# Start data collection on specific agents
aws discovery start-data-collection-by-agent-ids --agent-ids o-1234567890abcdef0

# Discovered servers
aws discovery list-configurations --configuration-type SERVER --max-results 50

# Import an existing inventory (CSV in the ADS import template format, uploaded to S3)
aws discovery start-import-task \
  --name cmdb-import-2026-12 \
  --import-url s3://migration-discovery-123456789012/import/servers.csv

# Export everything collected to S3 (for analysis in Athena or a spreadsheet)
aws discovery start-export-task
aws discovery describe-export-tasks
```

- `describe-agents`: `health` should be `HEALTHY`; `collectionStatus` shows whether data is being collected.
- `start-import-task`: the CSV must follow the import template downloadable from the console.
- `start-export-task`: with no filters, exports all data; poll `describe-export-tasks` for the S3 URL.

### 3.2 MGN: initialize and install the agent

```bash
aws mgn initialize-service --region us-east-1
```

This creates the service roles and default replication settings. Run once per region.

On a Linux source server (with credentials for an IAM identity that has the `AWSApplicationMigrationAgentInstallationPolicy` managed policy, or a temporary token as documented):

```bash
wget -O ./aws-replication-installer-init \
  https://aws-application-migration-service-us-east-1.s3.us-east-1.amazonaws.com/latest/linux/aws-replication-installer-init
chmod +x aws-replication-installer-init
sudo ./aws-replication-installer-init --region us-east-1
```

The installer prompts for credentials and which disks to replicate. Check the MGN documentation for the current installer URL and options for your OS; they differ between Linux and Windows.

### 3.3 MGN: test, cutover, finalize

```bash
# List source servers and their lifecycle state
aws mgn describe-source-servers \
  --query "items[].[sourceServerID,sourceProperties.identificationHints.hostname,lifeCycle.state,dataReplicationInfo.dataReplicationState]" \
  --output table
```

Example output:

```
-------------------------------------------------------------------------
|                         DescribeSourceServers                         |
+-----------------------+-----------+--------------------+--------------+
|  s-1234567890abcdef0  |  app01    |  READY_FOR_TEST    |  CONTINUOUS  |
|  s-0fedcba0987654321  |  app02    |  NOT_READY         |  INITIAL_SYNC|
+-----------------------+-----------+--------------------+--------------+
```

```bash
# Launch test instances (source keeps running)
aws mgn start-test --source-server-ids s-1234567890abcdef0

# Follow the job
aws mgn describe-jobs --filters jobIDs=mgnjob-0123456789abcdef0

# After tests pass: launch cutover instances
aws mgn start-cutover --source-server-ids s-1234567890abcdef0

# After validation: finalize (stops replication; staging resources are cleaned up)
aws mgn finalize-cutover --source-server-id s-1234567890abcdef0

# Archive and disconnect when the source is decommissioned
aws mgn mark-as-archived --source-server-id s-1234567890abcdef0
```

- `start-test` / `start-cutover`: return a job; instances launch from the server's launch template.
- `finalize-cutover`: the point of no return for MGN; do it only after your go decision and stabilization.
- Note the singular `--source-server-id` on `finalize-cutover` and `mark-as-archived`.

### 3.4 DMS: networking, instance and endpoints

The DMS CLI needs a role called `dms-vpc-role` to exist (the console creates it automatically; the CLI does not):

```bash
cat > dms-trust.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow",
    "Principal": { "Service": "dms.amazonaws.com" },
    "Action": "sts:AssumeRole" }] }
EOF
aws iam create-role --role-name dms-vpc-role \
  --assume-role-policy-document file://dms-trust.json
aws iam attach-role-policy --role-name dms-vpc-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonDMSVPCManagementRole
```

```bash
aws dms create-replication-subnet-group \
  --replication-subnet-group-identifier dms-lab-subnets \
  --replication-subnet-group-description "DMS lab" \
  --subnet-ids subnet-aaaa1111 subnet-bbbb2222

aws dms create-replication-instance \
  --replication-instance-identifier dms-lab \
  --replication-instance-class dms.t3.micro \
  --allocated-storage 20 \
  --replication-subnet-group-identifier dms-lab-subnets \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --no-multi-az --no-publicly-accessible
```

- `--replication-instance-class`: `dms.t3.micro` is the smallest; production uses compute-optimized or memory-optimized classes sized by testing.
- `--no-multi-az`: fine for a lab; production replication instances for long CDC should be Multi-AZ.

```bash
aws dms create-endpoint \
  --endpoint-identifier src-mysql \
  --endpoint-type source --engine-name mysql \
  --server-name dms-src.abcdefgh.us-east-1.rds.amazonaws.com --port 3306 \
  --username admin --password 'REPLACE_ME' --database-name shop

aws dms create-endpoint \
  --endpoint-identifier tgt-s3 \
  --endpoint-type target --engine-name s3 \
  --s3-settings ServiceAccessRoleArn=arn:aws:iam::123456789012:role/dms-s3-target,BucketName=dms-lab-target-123456789012,DataFormat=parquet

aws dms test-connection \
  --replication-instance-arn <replication-instance-arn> --endpoint-arn <endpoint-arn>
aws dms describe-connections --query "Connections[].[EndpointIdentifier,Status,LastFailureMessage]"
```

- In production, store the database password in Secrets Manager and use the endpoint's Secrets Manager settings instead of `--password`.
- `--s3-settings DataFormat=parquet`: write Parquet instead of CSV.

### 3.5 DMS: the task

Save as `table-mappings.json`:

```json
{
  "rules": [{
    "rule-type": "selection",
    "rule-id": "1",
    "rule-name": "include-shop",
    "object-locator": { "schema-name": "shop", "table-name": "%" },
    "rule-action": "include"
  }]
}
```

```bash
aws dms create-replication-task \
  --replication-task-identifier shop-to-s3 \
  --source-endpoint-arn <src-arn> --target-endpoint-arn <tgt-arn> \
  --replication-instance-arn <ri-arn> \
  --migration-type full-load-and-cdc \
  --table-mappings file://table-mappings.json

aws dms start-replication-task \
  --replication-task-arn <task-arn> \
  --start-replication-task-type start-replication

aws dms describe-table-statistics --replication-task-arn <task-arn> \
  --query "TableStatistics[].[TableName,FullLoadRows,Inserts,Updates,Deletes,TableState]" \
  --output table
```

- `--migration-type full-load-and-cdc`: copy, then stream changes.
- `--start-replication-task-type start-replication`: first start. Others: `resume-processing`, `reload-target`.
- `describe-table-statistics`: per-table progress; `Inserts`/`Updates` counting up proves CDC is working.

### 3.6 DataSync (outline)

```bash
aws datasync create-location-nfs \
  --server-hostname 10.10.1.20 --subdirectory /exports/shares \
  --on-prem-config AgentArns=arn:aws:datasync:us-east-1:123456789012:agent/agent-0123456789abcdef0

aws datasync create-location-s3 \
  --s3-bucket-arn arn:aws:s3:::fileshare-migration-123456789012 \
  --s3-config BucketAccessRoleArn=arn:aws:iam::123456789012:role/datasync-s3

aws datasync create-task --name shares-to-s3 \
  --source-location-arn <nfs-location-arn> --destination-location-arn <s3-location-arn>

aws datasync start-task-execution --task-arn <task-arn>
```

The agent is deployed on-premises as a VM (or on EC2) and activated first; then repeated executions transfer only changes.

### 3.7 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws discovery describe-agents` / `list-configurations` | Discovery status and inventory |
| `aws discovery start-import-task` / `start-export-task` | Import a CMDB, export collected data |
| `aws mgn initialize-service` | Set up MGN in a region |
| `aws mgn describe-source-servers` | Replication and lifecycle state |
| `aws mgn start-test` / `start-cutover` / `finalize-cutover` | The rehost lifecycle |
| `aws dms create-replication-instance` / `create-endpoint` / `test-connection` | DMS building blocks |
| `aws dms create-replication-task --migration-type full-load-and-cdc` | Minimal-downtime data migration |
| `aws dms describe-table-statistics` | Per-table progress and CDC activity |
| `aws datasync create-task` / `start-task-execution` | Online file transfer |

---

## 4. Hands-on lab

**Goal:** migrate a live MySQL database to an S3 data lake with full load and CDC, prove that changes stream, and write a cutover runbook.

**Cost warning:** an RDS `db.t3.micro` (Free Tier eligible for new accounts), a `dms.t3.micro` replication instance (billed per hour; check whether it is covered by your free allowance) and a little S3. Budget about a dollar if you finish within a few hours, and clean up the same day.

1. **Portfolio exercise (no AWS).** Make a table of 8 applications you know (or invent them: CRM, wiki, payroll, legacy reporting, e-commerce site, mainframe batch, file server, CI server). Assign each an R using the decision tree in section 1.2 and write one sentence defending each choice.
2. **Source database.** Create a DB parameter group for MySQL 8.0 with `binlog_format=ROW`, then an RDS MySQL `db.t3.micro` using it, with automated backups enabled (retention 1 day) and no public access. Put it in the default VPC.

   ```bash
   aws rds create-db-parameter-group --db-parameter-group-name dms-src-mysql80 \
     --db-parameter-group-family mysql8.0 --description "binlog ROW for DMS"
   aws rds modify-db-parameter-group --db-parameter-group-name dms-src-mysql80 \
     --parameters "ParameterName=binlog_format,ParameterValue=ROW,ApplyMethod=immediate"
   aws rds create-db-instance --db-instance-identifier dms-src \
     --engine mysql --db-instance-class db.t3.micro --allocated-storage 20 \
     --master-username admin --master-user-password 'REPLACE_ME_Str0ng' \
     --db-parameter-group-name dms-src-mysql80 --backup-retention-period 1 \
     --no-publicly-accessible
   ```

3. **Seed data.** From an EC2 instance or CloudShell VPC environment that can reach the database, create schema `shop` with an `orders` table and insert 100 rows. Run `call mysql.rds_set_configuration('binlog retention hours', 24);`.
4. **Target.** Create bucket `dms-lab-target-<account>` and an IAM role `dms-s3-target` trusted by `dms.amazonaws.com` with `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket` on that bucket.
5. **DMS.** Create `dms-vpc-role`, the subnet group, replication instance, both endpoints and test connections (section 3.4). Allow the replication instance's security group to reach MySQL on 3306.
6. **Task.** Create and start the `full-load-and-cdc` task (section 3.5). When `FullLoadRows` is 100, insert 10 more rows and update 5. Confirm `Inserts` and `Updates` rise and new files appear under the bucket's CDC prefix.
7. **Runbook.** Write a one-page cutover runbook for this database as if the target were a production RDS instance: pre-checks, freeze, wait for zero lag, switch, validation, go/no-go criteria, rollback and point of no return.

## 5. Cleanup

Delete in this order (the replication instance and RDS instance bill per hour):

```bash
aws dms stop-replication-task --replication-task-arn <task-arn>
aws dms delete-replication-task --replication-task-arn <task-arn>
# wait until the task is gone, then:
aws dms delete-endpoint --endpoint-arn <src-endpoint-arn>
aws dms delete-endpoint --endpoint-arn <tgt-endpoint-arn>
aws dms delete-replication-instance --replication-instance-arn <ri-arn>
# wait until the instance is deleted, then:
aws dms delete-replication-subnet-group --replication-subnet-group-identifier dms-lab-subnets

aws rds delete-db-instance --db-instance-identifier dms-src \
  --skip-final-snapshot --delete-automated-backups
aws rds wait db-instance-deleted --db-instance-identifier dms-src
aws rds delete-db-parameter-group --db-parameter-group-name dms-src-mysql80

aws s3 rb s3://dms-lab-target-$ACCOUNT_ID --force
aws iam delete-role-policy --role-name dms-s3-target --policy-name <inline-policy-name>
aws iam delete-role --role-name dms-s3-target
```

Keep `dms-vpc-role` if you will use DMS again; otherwise detach `AmazonDMSVPCManagementRole` and delete it. Delete any EC2 instance you used to seed the data.

## 6. Common mistakes

- **Planning waves from server lists instead of dependencies.** The broken integration you didn't know about is the outage.
- **Refactoring during a deadline-driven exit.** Move first, modernize second, unless the business case requires otherwise.
- **Rehosting oversized servers as-is.** Use utilization data to right-size at launch.
- **Forgetting DNS TTLs.** A 24-hour TTL means a 24-hour cutover for some clients. Lower TTLs days in advance.
- **Skipping MGN test launches.** Boot problems, drivers and licensing surface in tests, not at cutover.
- **Assuming DMS migrates everything.** Indexes, constraints, users, sequences and stored code need schema conversion or native tools.
- **CDC prerequisites missing.** No binlog, wrong format or too-short log retention breaks CDC silently or after a restart.
- **No point of no return.** Without a fixed go/no-go time and owner, cutovers drift into Monday morning.
- **Never decommissioning.** Paying for the data center and AWS at the same time destroys the business case.

## 7. Review questions

1. List the 7 Rs and give one example of each.
2. Why is network connection data from discovery agents more valuable for wave planning than inventory data?
3. Describe the MGN lifecycle from agent installation to finalized cutover.
4. *Scenario:* A company must move a 2 TB Oracle database with heavy PL/SQL to AWS within 4 months, with under 30 minutes of downtime. The CTO wants it on Aurora PostgreSQL. What do you recommend and why?
5. *Scenario:* 150 TB of file data must move to S3. The site has a 500 Mbps internet link that is already 60% utilized during business hours. The deadline is 6 weeks. Estimate the transfer time and propose an approach.
6. *Scenario:* After cutover of an order system, users have written orders to the new database for 6 hours when a critical defect is found. What rollback options exist, and what should have been decided beforehand?
7. When is rehost the right answer, and what must you plan so that it does not become the end state?
8. What is a migration factory, and why does Wave 0 matter?

<details>
<summary>Answers</summary>

1. Retire (unused report server), Retain (mainframe for now), Rehost (VM to EC2 with MGN), Relocate (VMware Cloud on AWS), Replatform (self-managed MySQL to RDS), Repurchase (on-prem CRM to SaaS), Refactor (monolith to serverless).
2. Inventory tells you what exists; connection data tells you what must move together or be bridged. Waves that split chatty dependencies cause outages and latency problems.
3. Install the replication agent, initial sync (NOT_READY), READY_FOR_TEST, launch test instances (TESTING), mark ready for cutover, launch cutover (CUTTING_OVER, CUTOVER), finalize cutover, then archive and disconnect the source.
4. Run SCT/DMS Schema Conversion first to size the conversion effort. With heavy PL/SQL and a 4-month deadline, replatform to RDS for Oracle using DMS full load + CDC (or native Oracle tools) to meet the downtime target, then plan the PostgreSQL conversion as a separate project. Converting under deadline risks both the date and correctness.
5. Available bandwidth off-hours plus throttled daytime is perhaps 300 Mbps on average; 150 TB at ~300 Mbps is roughly 46 days of continuous transfer, too close to 6 weeks with no margin. Use offline transfer devices (if currently available in your region) for the bulk, or temporarily increase bandwidth/Direct Connect, then DataSync for incremental changes and the final sync.
6. Options: forward-fix in AWS; roll back to the source and replay the 6 hours of writes (requires reverse replication, e.g. a DMS task from target to source started at cutover); or roll back and reconcile manually. The rollback approach, its window and the point of no return should have been decided and rehearsed before cutover.
7. When speed, risk reduction or a hard deadline (lease exit) dominates and the app has no immediate business driver for change. Plan a funded post-migration optimization phase: right-sizing, purchase commitments, managed services, and a modernization backlog.
8. A repeatable process (runbooks, automation, roles, metrics) for migrating waves. Wave 0 proves the factory (landing zone, network, tools, runbooks) on low-risk apps, so problems are found when they are cheap.

</details>

## Key takeaways

- The 7 Rs are chosen per application, defended with cost, risk and time, and revisited after migration.
- Discovery is about utilization and dependencies; the CMDB is a starting point, not the truth.
- Waves are dependency-closed and risk-ordered; Wave 0 proves the factory.
- MGN rehosts with continuous replication and non-disruptive tests; DMS with full load plus CDC enables minimal-downtime database moves; schema conversion assessments drive the database strategy.
- Every cutover needs go/no-go criteria, a rehearsed rollback and a point of no return.

**Previous:** [Chapter 11 · Governance and Compliance](11-governance-and-compliance.md) · **Next:** [Chapter 13 · Chaos Engineering and Resilience Testing](13-chaos-engineering-and-resilience.md)
