# Chapter 05 · Multi-Region Architecture

> **Level:** Senior · **Time:** ~5 hours · **Prerequisites:** [Chapter 04 · Hybrid Networking](04-hybrid-networking.md), [Associate Chapter 05 · Route 53 and DNS Routing](../02-Associate/05-route53-and-dns-routing.md), [Associate Chapter 06 · RDS in Depth and Aurora](../02-Associate/06-rds-in-depth-and-aurora.md), [Associate Chapter 07 · DynamoDB](../02-Associate/07-dynamodb.md), [Associate Chapter 09 · S3 Advanced](../02-Associate/09-s3-advanced.md)
> **Exam relevance:** Solutions Architect Professional (SAP-C02), Domain 2 (Design for New Solutions: business continuity, reliability) and Domain 3 (Continuous Improvement: reliability); heavily tested through "lowest RTO/RPO" and "most cost-effective" scenarios

## Learning objectives

By the end of this chapter you can:

- Decide whether a workload should be multi-region, and argue convincingly when it should not.
- Compare active-passive and active-active designs, and the variants of each.
- Choose a data replication technology (Aurora Global Database, DynamoDB global tables, S3 replication and others) and state its consistency and failover behaviour.
- Explain the consistency trade-offs of multi-region writes and design around them.
- Route users between regions with Route 53 and AWS Global Accelerator, and know their failover characteristics.
- Apply cell-based architecture and static stability to limit blast radius.
- Use Amazon Application Recovery Controller (ARC) for zonal shift and region failover.
- Estimate the cost multiplier of a multi-region design.

---

## 1. Theory

### 1.1 Why multi-region, and why often not

A region is a set of isolated Availability Zones (Foundation Chapter 02). A well-built multi-AZ workload already survives the loss of a data centre or a whole AZ. Going multi-region protects against something rarer, at a much higher price.

**Good reasons to go multi-region:**

| Driver | Example |
|---|---|
| Latency for a global user base | Users in Sydney and Frankfurt both need sub-100 ms API responses |
| Data residency | EU customer data must stay in the EU; US data in the US (this is "many regions", not necessarily "failover between regions") |
| Business continuity requirement beyond one region | Regulator or contract requires recovery from a regional event within hours, with near-zero data loss |
| Regional service impairment risk for very high-value workloads | A payments network where an hour offline costs millions |

**Reasons it is often the wrong answer:**

- **Most outages are self-inflicted.** Bad deployments, configuration changes, expired certificates and dependency failures cause far more downtime than regional events. Multi-region does not help with a bad deploy pushed to both regions; it can make it worse.
- **Complexity reduces availability.** Every failover mechanism is new code that can fail. An untested failover is a liability.
- **Data consistency becomes your problem.** Replication is asynchronous across regions; someone must decide what happens to writes in flight.
- **Cost multiplies** (section 1.10), and so does operational load: two of everything to patch, monitor and test.
- **Your dependencies may be single-region.** Third-party SaaS, on-premises systems or your identity provider may not survive the event anyway.

**The senior rule:** first make the workload excellent in **one region with multiple AZs** (deployment safety, cells, static stability, tested backups). Then add regions only for a requirement the single region provably cannot meet: the RTO/RPO, latency or residency target.

### 1.2 A decision framework

| Question | If yes | If no |
|---|---|---|
| Is the required RTO lower than restoring into another region from backups would take? | Need standby infrastructure in a second region | Backup and restore across regions (Chapter 06) is enough |
| Is the required RPO lower than backup frequency allows (minutes or seconds)? | Need continuous cross-region replication | Periodic cross-region backup copies |
| Do users on several continents need low latency for **writes**? | Active-active with a write strategy | Read replicas or CDN for reads; one write region |
| Must data stay in specific jurisdictions? | Regional deployments with data partitioned by residency | No residency constraint |
| Can the business tolerate a short, manual, decision-driven failover? | Active-passive with human-in-the-loop failover | Automated failover, with strong safeguards against flapping and split brain |
| Is the cost (often 1.3x to 2.5x) justified by the cost of downtime? | Proceed | Improve single-region resilience instead |

Disaster recovery strategies (backup and restore, pilot light, warm standby, multi-site active/active) are covered in depth in [Chapter 06](06-disaster-recovery.md). This chapter focuses on the architecture of running in more than one region.

### 1.3 Active-passive vs active-active

```
  ACTIVE-PASSIVE                                ACTIVE-ACTIVE
  users ──> Route 53 / GA                       users ──> Route 53 latency / GA
              │ 100%      │ 0%                              │ ~50%        │ ~50%
              v           v                                 v             v
        us-east-1     us-west-2                       us-east-1      us-west-2
        app (full)    app (scaled down or full)       app (full)     app (full)
        DB writer ──> DB replica (read-only)          DB ◄──────────► DB
                async replication                     multi-writer or partitioned writes
```

| | Active-passive | Active-active |
|---|---|---|
| Traffic | One region serves; the other waits | All regions serve |
| Writes | One writer region | Multi-writer (conflicts possible) or partitioned by key/user |
| Failover | Promote standby, shift traffic: minutes | Remove a region from routing: seconds to minutes |
| Standby confidence | Lower: the passive region is not exercised by real traffic | Higher: every region serves real users daily |
| Data complexity | Lower | Higher: conflicts, ordering, uniqueness |
| Cost | Lower if the standby is scaled down (but must scale up under pressure) | Higher: each region sized to absorb the others' load |

**Active-active variants:**

| Variant | How writes work | Good for |
|---|---|---|
| **Read local, write global** | Reads served in every region; writes go to one home region | Read-heavy apps (catalogues, content) |
| **Partitioned (home region per entity)** | Each user/tenant/account has a home region that owns its writes | SaaS tenants, user profiles, residency |
| **Write anywhere** | Any region accepts writes; replication resolves conflicts (for example last writer wins) | Data where conflicts are rare or harmless (session data, carts, preferences) |

**Capacity rule for active-active:** with N regions, each must survive the load of the others failing. Two regions each running at 50% of their capacity is the same capacity you would provision for active-passive with a full-size standby, which is why active-active is not as expensive relative to "hot standby" as it first seems.

### 1.4 Data replication options

| Technology | Model | Typical lag | Writes in secondary | Failover behaviour |
|---|---|---|---|---|
| **Aurora Global Database** | Storage-level async replication from one primary cluster to secondary clusters in other regions | Typically under a second (monitor it) | No (read-only); write forwarding can send writes to the primary | **Switchover** (planned): no data loss, roles swapped. **Failover** (unplanned): promote a secondary; RPO = replication lag at the moment of failure |
| **DynamoDB global tables** | Multi-active: every replica accepts writes; async replication | Typically around a second | Yes, everywhere | No failover needed: route traffic elsewhere. Conflicts resolved by last writer wins. A multi-region strong consistency mode exists with stricter region requirements and higher write latency (check current regions and constraints). |
| **S3 Cross-Region Replication (CRR)** | Async object replication, rules per prefix/tag | Most objects within minutes; **Replication Time Control** gives an SLA-backed 15-minute target | Either bucket can be written; two-way replication possible | Point applications at the other bucket, or use **S3 Multi-Region Access Points** with failover controls |
| **RDS cross-region read replica** | Engine-native async replication | Seconds to minutes | No | Promote replica (becomes standalone; re-create replication after) |
| **ElastiCache Global Datastore** | Async replication from a primary cluster | Typically sub-second | No | Promote a secondary |
| **DocumentDB global clusters** | Similar to Aurora Global | Typically sub-second | No | Promote a secondary |
| Supporting services | KMS multi-Region keys, Secrets Manager replica secrets, ECR replication, AMI/snapshot copies, AWS Backup cross-region copies | Varies | n/a | Make sure every dependency of the app exists in the standby region |

The last row is where real failovers fail: the database is replicated, but the KMS key, the secret, the container image, the parameter or the IAM role only exists in the primary region.

### 1.5 Consistency trade-offs

Across regions, light in fibre takes tens of milliseconds. Every system must choose (the PACELC view): during a **partition**, availability or consistency; **else**, latency or consistency.

| Choice | What you get | Cost |
|---|---|---|
| Synchronous cross-region writes (strong consistency) | No lost or conflicting writes | Every write pays cross-region round-trip latency; a partition can block writes |
| Asynchronous replication (eventual consistency) | Local write latency, regions independent | Writes in flight are lost on failover (RPO > 0); concurrent writes can conflict |

Design techniques:

1. **Classify data by its consistency need.** Account balances, inventory counts and unique usernames need a single writer or strong consistency. Carts, preferences, telemetry and session state tolerate eventual consistency.
2. **Give each entity a home region.** Writes for tenant 4711 always go to us-east-1; other regions forward. No conflicts, local latency for most users, failover changes the home.
3. **Make writes idempotent and commutative** where possible (append events, increment counters with idempotency keys) so replays and reordering do no harm.
4. **Avoid global uniqueness checks under write-anywhere.** Two regions can both accept `username=alice`. Reserve such writes to one region.
5. **Measure and alarm on replication lag** (`AuroraGlobalDBReplicationLag`, DynamoDB `ReplicationLatency`, S3 replication metrics). Your real RPO is the lag at the moment of failure.
6. **Decide what happens to in-flight writes** before the incident: reconcile from logs, accept loss, or block failover until lag is zero (only possible in a planned switchover).

### 1.6 Routing users between regions

**Amazon Route 53** (Associate Chapter 05):

| Policy | Multi-region use |
|---|---|
| Failover | Primary/secondary records with health checks: active-passive |
| Latency | Send each user to the lowest-latency healthy region: active-active |
| Geolocation / geoproximity | Residency and regional assignment |
| Weighted | Gradual traffic shifts, region evacuation in steps |

Caveats: DNS answers are cached by resolvers and clients, so failover takes at least the TTL and often longer for clients that ignore TTLs. Use short TTLs (30-60 seconds) on failover records. **Health-check-driven failover** uses Route 53's data plane, which is designed for very high availability; **editing records** during an incident uses the control plane, which you should not depend on in a crisis (section 1.8).

**AWS Global Accelerator:**

- Two **static anycast IP addresses**, advertised from AWS edge locations worldwide. Users enter the AWS network at the nearest edge.
- **Endpoint groups** per region with health checks; unhealthy endpoints are removed in seconds, with **no DNS caching problem** because the IPs never change.
- **Traffic dials** (percentage of traffic per region) and **endpoint weights** for controlled shifts.
- TCP and UDP, so it works for non-HTTP protocols.
- Trade-off: an extra hourly and per-GB cost (check current prices), and the API is homed in us-west-2.

| Need | Prefer |
|---|---|
| Fastest, cache-proof failover, static IPs for allow-lists, non-HTTP | Global Accelerator |
| Simple, cheap, HTTP(S), tolerant of DNS caching | Route 53 |
| Static content and cacheable GETs | CloudFront with origin failover (origin groups) |

### 1.7 Cell-based architecture

Multi-region protects against regional failure. **Cells** protect against the much more common failure: a bad deploy, a poison-pill request, a noisy tenant, a runaway hot key. A cell is a **complete, independent copy of the workload** (compute, data, queues) serving a subset of customers.

```
                       Cell router (thin, simple, highly available)
                  customer -> cell mapping (e.g. hash of tenant ID)
          ┌──────────────┬──────────────┬──────────────┬──────────────┐
          v              v              v              v
       Cell 1         Cell 2         Cell 3         Cell 4        (each: ALB, service,
     tenants A-F    tenants G-M    tenants N-S    tenants T-Z      DB, queue; multi-AZ)
```

| Property | Benefit |
|---|---|
| Blast radius | A failure affects one cell: with 10 cells, roughly 10% of customers |
| Deployment safety | Deploy one cell first (a natural canary), then waves |
| Known scale | Each cell has a maximum size you have load-tested; grow by adding cells, not by growing cells |
| Noisy neighbour isolation | A heavy tenant can get its own cell |

**Shuffle sharding** extends the idea: assign each customer to a random combination of workers, so two customers rarely share all of their resources; a poison-pill customer takes down only its own combination.

Costs and pitfalls: the **router** becomes critical (keep it trivial and statically stable); cross-cell operations (reports across all tenants) need a separate path; cell migration of a tenant needs tooling; there is per-cell overhead. Cells can live within one region and be replicated across regions; many large AWS services are built this way.

### 1.8 Static stability

A **statically stable** system keeps working when a dependency fails, **without needing to make changes**. The core idea: during an outage, control planes (APIs that create, modify or scale resources) are the most likely to be impaired and overloaded; data planes (the things already running) usually keep working.

| Not statically stable | Statically stable |
|---|---|
| Passive region at 10% capacity; failover relies on Auto Scaling launching hundreds of instances during a regional event when everyone else is launching too | Passive region pre-scaled to handle the load (or close to it), or capacity reserved |
| Failover requires editing Route 53 records (control plane) | Failover flips health-check state or ARC routing controls (data plane) |
| Each AZ sized for 50% of load; losing one AZ of three needs scaling | Each AZ sized so that two AZs carry 100% of load |
| App reads config from a central service on every request | App caches last-known-good config and continues if the service is down |
| Recovery runbook needs IAM changes, new security groups, new secrets | Everything the standby needs already exists and is tested |

Also check **quotas** in the standby region: a failover that needs 400 vCPUs where the account quota is 128 fails at the worst moment (Chapter 09).

### 1.9 Amazon Application Recovery Controller (ARC)

ARC (formerly Route 53 Application Recovery Controller) provides data-plane tools for recovery decisions:

| Capability | What it does | Notes |
|---|---|---|
| **Zonal shift** | Temporarily moves traffic away from one AZ for a supported load balancer (and some other resources), with an expiry | For gray failures in one AZ; no extra cost at the time of writing; works on the AZ ID (`use1-az1`) |
| **Zonal autoshift** | AWS shifts your traffic away from an AZ automatically when AWS detects an AZ impairment; includes periodic practice runs | You must be pre-scaled to run without the AZ (static stability) |
| **Routing control** | On/off switches (in a highly available cluster with endpoints in five regions) wired to Route 53 health checks, to move traffic between regions or cells | Safety rules prevent turning everything off at once; the cluster has a significant hourly cost (check current price) |
| **Readiness checks** | Audit that replicas match: capacity, quotas, configuration | Check the current documentation for status and alternatives |
| **Region switch** | Orchestrated plans for region failover and failback across multiple resource types | A newer capability; check current documentation and supported services |

**Why routing control instead of editing DNS:** updating a routing control state is a data-plane call against any of five regional cluster endpoints. It works even if the Route 53 control plane is impaired, and safety rules ("at least one region must be on") stop a tired operator from black-holing all traffic.

**Who decides?** Many teams deliberately keep region failover **manual** (a human flips the routing control) but fully **prepared** (all capacity and data ready). Automatic regional failover risks flapping and split brain on a partial failure; automatic AZ evacuation (autoshift) is safer because AZs are designed to be interchangeable.

### 1.10 Cost multipliers

| Cost line | Why it grows | Typical effect |
|---|---|---|
| Compute | Second region: scaled-down (pilot light/warm standby) or full (hot/active-active) | 1.1x to 2x |
| Databases | Global database secondaries, replicated write capacity (for example DynamoDB replicated writes are charged in every replica region) | Up to roughly 2x per extra region for write-heavy tables |
| Inter-region data transfer | Replication traffic and cross-region calls billed per GB (check current rates) | Can dominate for chatty or write-heavy systems |
| Routing and control | Global Accelerator, health checks, ARC routing control cluster | Small to moderate fixed cost |
| Supporting copies | Backups, images, logs, secrets, keys in each region | Small |
| People and process | Testing failover regularly, duplicate operations, more complex deploys | Often the largest hidden cost |

A rough mental model: **warm standby costs 1.3x to 1.6x a single region; active-active 1.8x to 2.5x**, before people costs. Always compare against the business cost of the downtime it prevents.

### 1.11 Failure modes

| Failure mode | What happens | Defence |
|---|---|---|
| Untested failover | The first real failover fails (missing secret, wrong IAM, quota) | Regular game days; fail over for real, including failback |
| Split brain | Both regions think they are primary and accept conflicting writes | Single control mechanism (routing control), fencing the old primary, write partitioning |
| Hidden single-region dependency | Identity, CI/CD, a third-party API or a global singleton only in the failed region | Dependency mapping; test with the primary region blocked |
| Control-plane dependency in recovery | Failover needs APIs that are impaired | Static stability, data-plane failover |
| Replication lag spike | RPO silently grows to minutes | Alarm on lag metrics |
| Configuration drift between regions | Standby runs an older version or different settings | Same pipeline deploys to all regions, drift detection |
| Correlated deploy failure | Bad release breaks both regions | Deploy region by region (and cell by cell), with bake time |

---

## 2. Real-world scenario

### "Fernway Travel": does the booking platform need a second region?

**The company:** online travel bookings, 70% of users in North America, 25% in Europe. Single region (us-east-1), multi-AZ: ECS services, Aurora PostgreSQL (bookings, payments), DynamoDB (search cache, sessions), S3 (documents). Revenue: about $40,000 per hour at peak. After a widely reported regional service impairment caused a 3-hour partial outage, the board asks for "multi-region".

**Requirements agreed with the business** (after asking, not assuming):

- RTO for booking: 30 minutes for a regional event. RPO: under 1 minute for bookings and payments.
- European search latency: currently ~180 ms; target under 100 ms.
- Budget: up to +60% infrastructure cost.

**Options in the design review:**

| Option | Design | RTO / RPO | EU latency | Cost | Risks |
|---|---|---|---|---|---|
| A: Improve single region | Cells, zonal autoshift, deployment safety, cross-region backups | Hours / hours for regional event | No change | +10% | Does not meet regional RTO/RPO |
| B: Warm standby in us-west-2 | Aurora Global Database, DynamoDB global tables, S3 CRR, ECS at 30% in us-west-2, ARC routing control, manual failover | ~20 min / seconds | No change | +45% | Standby capacity must scale during failover (static stability gap) |
| C: Active-active us-east-1 + eu-west-1 | Global Accelerator; reads local; bookings and payments written in a home region per customer; DynamoDB global tables for sessions/search | Seconds-minutes / seconds | ~60 ms | +110% | Home-region logic, conflict handling, double ops load; over budget |
| D: Hybrid | Option B for bookings (us-east-1 primary, us-west-2 standby) **plus** eu-west-1 read-only search stack with DynamoDB global table replica and Aurora read replica | ~20 min / seconds; EU search survives US outage read-only | ~70 ms for search | +60% | Two extra regions' configuration to keep in sync |

**Decision:** Option D, documented in an ADR (Chapter 15). Key details:

| Concern | Decision |
|---|---|
| Static stability | us-west-2 ECS pre-scaled to 60% of peak with capacity headroom confirmed in quotas; Aurora secondary on the same instance class as primary |
| Failover trigger | Manual, by the incident commander, via ARC routing control; safety rule keeps at least one booking region on |
| Data | Aurora Global Database (bookings, payments), alarm on replication lag above 5 seconds; DynamoDB global tables (sessions, search cache: last writer wins is acceptable); S3 CRR with Replication Time Control for documents |
| Dependencies | Secrets Manager replica secrets, KMS multi-Region keys, ECR replication, identity provider confirmed multi-region |
| Testing | Quarterly switchover (planned, zero data loss) in a low-traffic window; annual full failover exercise including failback |

**Outcome:** the first quarterly switchover found two missing items (an SSM parameter and an SES identity in us-west-2) and a quota for NAT gateways. After fixes, the second switchover completed in 14 minutes. EU search p50 latency dropped to 68 ms.

**Lesson:** "multi-region" was not one decision. Different parts of the system got different strategies, driven by agreed RTO/RPO and latency numbers. The exercise that found the missing parameter was worth more than the architecture diagram.

---

## 3. Commands

These commands use us-east-1 and us-west-2. **Aurora Global Database, Global Accelerator and ARC routing control clusters cost money per hour**; the lab only uses DynamoDB and S3.

### 3.1 DynamoDB global table

```bash
aws dynamodb create-table \
  --region us-east-1 \
  --table-name orders-global \
  --attribute-definitions AttributeName=pk,AttributeType=S \
  --key-schema AttributeName=pk,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES

aws dynamodb wait table-exists --region us-east-1 --table-name orders-global

aws dynamodb update-table \
  --region us-east-1 \
  --table-name orders-global \
  --replica-updates '[{"Create":{"RegionName":"us-west-2"}}]'

aws dynamodb describe-table --region us-east-1 --table-name orders-global \
  --query "Table.Replicas[].[RegionName,ReplicaStatus]" --output table
```

- `--billing-mode PAY_PER_REQUEST`: on-demand; simplest for global tables (provisioned mode needs auto scaling configured).
- `--stream-specification`: global tables replicate through streams.
- `--replica-updates`: `Create` or `Delete` replicas in other regions.

Replication latency metric:

```bash
aws cloudwatch get-metric-statistics --region us-east-1 \
  --namespace AWS/DynamoDB --metric-name ReplicationLatency \
  --dimensions Name=TableName,Value=orders-global Name=ReceivingRegion,Value=us-west-2 \
  --start-time "$(date -u -d '-1 hour' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
  --period 300 --statistics Average Maximum
```

### 3.2 Aurora Global Database (read and plan; costs money)

```bash
aws rds create-global-cluster \
  --global-cluster-identifier bookings-global \
  --source-db-cluster-identifier arn:aws:rds:us-east-1:123456789012:cluster:bookings

aws rds describe-global-clusters --global-cluster-identifier bookings-global \
  --query "GlobalClusters[0].GlobalClusterMembers[].[DBClusterArn,IsWriter]" --output table
```

- `create-global-cluster` with `--source-db-cluster-identifier`: turns an existing Aurora cluster into the primary of a global database. You then create a secondary cluster in another region with `aws rds create-db-cluster --region us-west-2 --global-cluster-identifier bookings-global --engine <same engine>` plus a DB instance in it.

Planned switchover (no data loss) and unplanned failover:

```bash
aws rds switchover-global-cluster \
  --global-cluster-identifier bookings-global \
  --target-db-cluster-identifier arn:aws:rds:us-west-2:123456789012:cluster:bookings-west

aws rds failover-global-cluster \
  --global-cluster-identifier bookings-global \
  --target-db-cluster-identifier arn:aws:rds:us-west-2:123456789012:cluster:bookings-west \
  --allow-data-loss
```

- `switchover-global-cluster`: waits for the secondary to catch up, then swaps roles. Use for drills and maintenance.
- `failover-global-cluster --allow-data-loss`: promotes the secondary when the primary region is impaired; anything not yet replicated is lost (RPO = lag).

### 3.3 S3 Cross-Region Replication

```bash
aws s3api put-bucket-versioning --bucket src-bucket --versioning-configuration Status=Enabled
aws s3api put-bucket-versioning --bucket dst-bucket --versioning-configuration Status=Enabled

aws s3api put-bucket-replication \
  --bucket src-bucket \
  --replication-configuration file://replication.json
```

`replication.json`:

```json
{
  "Role": "arn:aws:iam::123456789012:role/s3-crr-role",
  "Rules": [{
    "ID": "all-objects",
    "Status": "Enabled",
    "Priority": 1,
    "Filter": {},
    "DeleteMarkerReplication": { "Status": "Disabled" },
    "Destination": { "Bucket": "arn:aws:s3:::dst-bucket" }
  }]
}
```

- Versioning is required on both buckets.
- `Role`: S3 assumes it to read from source and write to destination.
- Add `"ReplicationTime": {"Status":"Enabled","Time":{"Minutes":15}}` and `"Metrics": {"Status":"Enabled","EventThreshold":{"Minutes":15}}` inside `Destination` for Replication Time Control (extra cost).
- Existing objects are not replicated by a new rule; use S3 Batch Replication for them.

### 3.4 Route 53 health check and failover record

```bash
HC_ID=$(aws route53 create-health-check \
  --caller-reference "api-use1-$(date +%s)" \
  --health-check-config Type=HTTPS,FullyQualifiedDomainName=api-use1.example.com,Port=443,ResourcePath=/health,RequestInterval=30,FailureThreshold=3 \
  --query "HealthCheck.Id" --output text)

aws route53 change-resource-record-sets \
  --hosted-zone-id Z0123456789ABC \
  --change-batch file://failover.json
```

`failover.json` (primary shown; add a matching `SECONDARY` record for `api-usw2.example.com`):

```json
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "api.example.com",
      "Type": "CNAME",
      "SetIdentifier": "use1-primary",
      "Failover": "PRIMARY",
      "TTL": 60,
      "HealthCheckId": "<HC_ID>",
      "ResourceRecords": [{ "Value": "api-use1.example.com" }]
    }
  }]
}
```

- `--caller-reference`: unique idempotency string.
- `FailureThreshold`: consecutive failures before unhealthy.
- `TTL 60`: short, so clients re-resolve quickly after failover.

### 3.5 Global Accelerator

```bash
ACC_ARN=$(aws globalaccelerator create-accelerator --region us-west-2 \
  --name bookings-ga --ip-address-type IPV4 --enabled \
  --query "Accelerator.AcceleratorArn" --output text)

LSN_ARN=$(aws globalaccelerator create-listener --region us-west-2 \
  --accelerator-arn "$ACC_ARN" \
  --protocol TCP --port-ranges FromPort=443,ToPort=443 \
  --query "Listener.ListenerArn" --output text)

aws globalaccelerator create-endpoint-group --region us-west-2 \
  --listener-arn "$LSN_ARN" \
  --endpoint-group-region us-east-1 \
  --endpoint-configurations EndpointId=arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/web/abc,Weight=100 \
  --traffic-dial-percentage 100
```

- `--region us-west-2`: the Global Accelerator API is served from us-west-2, whatever regions your endpoints are in.
- `--endpoint-group-region`: where the endpoints live; create one group per region.
- `--traffic-dial-percentage`: share of traffic for that region's group. To drain a region: `aws globalaccelerator update-endpoint-group --region us-west-2 --endpoint-group-arn <arn> --traffic-dial-percentage 0`.

### 3.6 ARC zonal shift and routing control

```bash
aws arc-zonal-shift list-managed-resources \
  --query "items[].[name,arn]" --output table

aws arc-zonal-shift start-zonal-shift \
  --resource-identifier arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/web/abc \
  --away-from use1-az1 \
  --expires-in 2h \
  --comment "Elevated 5xx in use1-az1, incident 4821"

aws arc-zonal-shift list-zonal-shifts --status ACTIVE
aws arc-zonal-shift cancel-zonal-shift --zonal-shift-id <id>
```

- `--away-from`: the AZ **ID** (not name); AZ names map to different IDs in different accounts.
- `--expires-in`: the shift ends automatically; extend it with `update-zonal-shift` if needed.

Routing control state change (data plane, against a cluster endpoint):

```bash
aws route53-recovery-cluster update-routing-control-state \
  --routing-control-arn arn:aws:route53-recovery-control::123456789012:controlpanel/abc/routingcontrol/def \
  --routing-control-state Off \
  --region us-west-2 \
  --endpoint-url https://<cluster-endpoint-host>/v1
```

- Use one of the cluster's five regional endpoints (from `aws route53-recovery-control-config describe-cluster`); if one fails, try the next. Keep the endpoint list in your runbook, not only in a console.

### 3.7 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws dynamodb update-table --replica-updates` | Add or remove global table replicas |
| `aws cloudwatch get-metric-statistics ... ReplicationLatency` | Measure DynamoDB replication lag |
| `aws rds create-global-cluster` | Create an Aurora Global Database |
| `aws rds switchover-global-cluster` | Planned, no-data-loss role swap |
| `aws rds failover-global-cluster --allow-data-loss` | Unplanned regional failover |
| `aws s3api put-bucket-replication` | Configure CRR |
| `aws route53 create-health-check` / `change-resource-record-sets` | DNS failover |
| `aws globalaccelerator create-accelerator` / `create-endpoint-group` / `update-endpoint-group` | Anycast routing and traffic dials |
| `aws arc-zonal-shift start-zonal-shift` | Move traffic away from an AZ |
| `aws route53-recovery-cluster update-routing-control-state` | Data-plane region or cell failover |

---

## 4. Hands-on lab

**Goal:** build the data layer of a two-region design (DynamoDB global table and S3 CRR between us-east-1 and us-west-2), observe replication and last-writer-wins conflict resolution, and measure lag. Cost: a few cents (on-demand DynamoDB requests, replicated writes, S3 storage and cross-region transfer for tiny objects).

1. Set variables:

   ```bash
   ACCT=$(aws sts get-caller-identity --query Account --output text)
   SRC=lab-crr-src-$ACCT
   DST=lab-crr-dst-$ACCT
   ```

2. **Global table.** Run section 3.1 with table name `lab-orders`. Wait until the us-west-2 replica is `ACTIVE` (several minutes).

3. Write in one region, read in the other:

   ```bash
   aws dynamodb put-item --region us-east-1 --table-name lab-orders \
     --item '{"pk":{"S":"order-1"},"status":{"S":"CREATED"},"by":{"S":"us-east-1"}}'
   sleep 3
   aws dynamodb get-item --region us-west-2 --table-name lab-orders --key '{"pk":{"S":"order-1"}}'
   ```

4. **Conflict.** Write the same key in both regions at almost the same time:

   ```bash
   aws dynamodb put-item --region us-east-1 --table-name lab-orders \
     --item '{"pk":{"S":"order-2"},"status":{"S":"PAID"},"by":{"S":"us-east-1"}}' &
   aws dynamodb put-item --region us-west-2 --table-name lab-orders \
     --item '{"pk":{"S":"order-2"},"status":{"S":"CANCELLED"},"by":{"S":"us-west-2"}}' &
   wait; sleep 5
   for R in us-east-1 us-west-2; do
     aws dynamodb get-item --region $R --table-name lab-orders --key '{"pk":{"S":"order-2"}}' \
       --query "Item.[status.S,by.S]" --output text
   done
   ```

   Both regions converge on the same item: last writer wins. Write down why this would be unacceptable for an order that was both paid and cancelled, and how a home-region design avoids it.

5. **S3 CRR.** Create the buckets and enable versioning:

   ```bash
   aws s3api create-bucket --bucket "$SRC" --region us-east-1
   aws s3api create-bucket --bucket "$DST" --region us-west-2 \
     --create-bucket-configuration LocationConstraint=us-west-2
   aws s3api put-bucket-versioning --bucket "$SRC" --versioning-configuration Status=Enabled
   aws s3api put-bucket-versioning --bucket "$DST" --versioning-configuration Status=Enabled
   ```

6. Create the replication role:

   ```bash
   cat > trust.json <<'EOF'
   {"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"s3.amazonaws.com"},"Action":"sts:AssumeRole"}]}
   EOF
   cat > crr-policy.json <<EOF
   {"Version":"2012-10-17","Statement":[
     {"Effect":"Allow","Action":["s3:GetReplicationConfiguration","s3:ListBucket"],"Resource":"arn:aws:s3:::$SRC"},
     {"Effect":"Allow","Action":["s3:GetObjectVersionForReplication","s3:GetObjectVersionAcl","s3:GetObjectVersionTagging"],"Resource":"arn:aws:s3:::$SRC/*"},
     {"Effect":"Allow","Action":["s3:ReplicateObject","s3:ReplicateDelete","s3:ReplicateTags"],"Resource":"arn:aws:s3:::$DST/*"}
   ]}
   EOF
   aws iam create-role --role-name lab-s3-crr --assume-role-policy-document file://trust.json
   aws iam put-role-policy --role-name lab-s3-crr --policy-name crr --policy-document file://crr-policy.json
   ```

7. Write `replication.json` from section 3.3 with your role ARN and `$DST`, then apply it with `put-bucket-replication` on `$SRC`. (If it fails with an invalid role error, wait 10 seconds for IAM propagation and retry.)

8. Upload and watch the replication status:

   ```bash
   echo "itinerary 42" > doc.txt
   aws s3 cp doc.txt "s3://$SRC/docs/doc.txt"
   aws s3api head-object --bucket "$SRC" --key docs/doc.txt --query ReplicationStatus
   sleep 30
   aws s3api head-object --bucket "$DST" --key docs/doc.txt --region us-west-2 --query ReplicationStatus
   ```

   Source shows `PENDING` then `COMPLETED`; destination shows `REPLICA`.

9. Delete the object in the source (`aws s3 rm`) and check the destination. Because `DeleteMarkerReplication` is disabled, the replica remains. Discuss when that is desirable (protection against accidental or malicious deletes) and when not.

10. Check DynamoDB replication latency (section 3.1 metric command, with `lab-orders`).

11. Design exercise: for each dependency of your Lab 3 application (images, secrets, keys, parameters, DNS, CI/CD, identity), write where it would come from during a us-east-1 outage.

## 5. Cleanup

In dependency order:

```bash
# DynamoDB: remove the replica first, then the table
aws dynamodb update-table --region us-east-1 --table-name lab-orders \
  --replica-updates '[{"Delete":{"RegionName":"us-west-2"}}]'
# wait until describe-table shows no replicas (several minutes), then:
aws dynamodb delete-table --region us-east-1 --table-name lab-orders

# S3: remove replication, empty both versioned buckets, delete them
aws s3api delete-bucket-replication --bucket "$SRC"
for B in "$SRC" "$DST"; do
  aws s3api delete-objects --bucket "$B" --delete "$(aws s3api list-object-versions --bucket "$B" \
    --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json)" 2>/dev/null
  aws s3api delete-objects --bucket "$B" --delete "$(aws s3api list-object-versions --bucket "$B" \
    --query '{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}' --output json)" 2>/dev/null
  aws s3api delete-bucket --bucket "$B"
done

# IAM
aws iam delete-role-policy --role-name lab-s3-crr --policy-name crr
aws iam delete-role --role-name lab-s3-crr
rm -f trust.json crr-policy.json replication.json doc.txt
```

If you experimented with section 3 beyond the lab, also delete: Route 53 health checks (`aws route53 delete-health-check`), Global Accelerator (disable with `update-accelerator --no-enabled`, wait, delete endpoint groups, listeners, then the accelerator), Aurora global clusters (remove secondary with `remove-from-global-cluster`, delete instances and clusters, then `delete-global-cluster`), and any ARC cluster. **Aurora instances, Global Accelerator and ARC clusters bill per hour.**

## 6. Common mistakes

- **Going multi-region before mastering multi-AZ.** Most availability comes from deployment safety and AZ resilience.
- **Replicating the database but not its dependencies.** KMS keys, secrets, parameters, images, IAM, certificates and quotas must exist in the standby region.
- **Assuming zero RPO with asynchronous replication.** The real RPO is the lag at the moment of failure. Monitor it.
- **Write-anywhere for data that cannot tolerate conflicts.** Money, inventory and uniqueness need a single writer or strong consistency.
- **Relying on scaling up the standby during a regional event.** Not statically stable; capacity may be scarce exactly then.
- **Editing DNS records as the failover mechanism.** Use health checks, routing controls or Global Accelerator dials.
- **Never testing failback.** Getting back to the primary is often harder than leaving it.
- **Deploying to all regions at once.** A bad release takes out the redundancy you paid for.
- **Ignoring DNS caching.** Long TTLs and clients that cache forever slow Route 53-based failover.
- **Forgetting the cost of replicated writes and inter-region transfer** in the business case.

## 7. Review questions

1. Give three good reasons and three bad reasons for making a workload multi-region.
2. Compare Aurora Global Database switchover and failover.
3. Why do DynamoDB global tables not need a "failover", and what risk do they introduce instead?
4. *Scenario:* A SaaS company has customers in the US and EU, must keep EU data in the EU, and wants low latency for both. Design the region strategy and the write model.
5. *Scenario:* During a regional failover drill, the standby region's Auto Scaling group could not launch instances fast enough. What principle was violated, and what do you change?
6. *Scenario (SAP-style):* A gaming company uses UDP, needs failover between regions within a minute, and players' firewalls allow-list fixed IPs. Which routing service do you use?
7. What is cell-based architecture, and which failures does it protect against that multi-region does not?
8. *Scenario (SAP-style):* An application uses Aurora PostgreSQL and needs an RPO of about 1 second and an RTO under 1 minute for the database tier during a regional outage, at the lowest operational effort. What do you recommend?

<details>
<summary>Answers</summary>

1. Good: global user latency, data residency, contractual or regulatory regional RTO/RPO, very high cost of downtime. Bad: "for availability" without measured requirements; to protect against bad deploys (it does not); because a competitor did; when dependencies are single-region anyway.
2. Switchover is planned: Aurora waits for the secondary to be fully synchronised, then swaps roles with no data loss. Failover (with `--allow-data-loss`) is for an impaired primary region: the secondary is promoted immediately and writes not yet replicated are lost.
3. Every replica accepts reads and writes, so you only move traffic. The risk is conflicting concurrent writes to the same item in different regions, resolved by last writer wins, which can silently discard a write.
4. Separate regional stacks (for example us-east-1 and eu-central-1), each the home region for its customers' data; routing by customer (geolocation or tenant-aware routing) rather than by latency alone; no replication of EU personal data outside the EU (DR for EU data in a second EU region). Shared non-personal data can replicate globally.
5. Static stability: recovery depended on a control-plane action (scaling) during an event. Pre-scale the standby to the capacity needed (or reserve capacity), confirm quotas, and test.
6. AWS Global Accelerator: static anycast IPs, UDP support, health-check-based failover in seconds, traffic dials, no DNS caching issues.
7. Splitting the workload into independent full copies, each serving a subset of customers, behind a thin router. It limits blast radius for bad deployments, poison-pill requests, noisy neighbours and scaling limits, which multi-region (where every region runs the same code and data model) does not.
8. Aurora Global Database (typically sub-second replication) with a secondary cluster in the second region; use managed failover (`failover-global-cluster`) as the regional failover procedure, with applications using endpoints that can be redirected (for example via Route 53 or the global writer endpoint where available). Monitor replication lag to keep RPO near 1 second.

</details>

## Key takeaways

- Multi-region is a response to specific requirements (RTO/RPO, latency, residency) that one well-built multi-AZ region cannot meet. Often it is not needed.
- Active-passive is simpler; active-active exercises every region daily but forces you to solve write consistency.
- Asynchronous replication means RPO > 0. Classify data, give entities a home region, and alarm on lag.
- Route 53 is cheap and DNS-cache-bound; Global Accelerator is fast and cache-proof; prefer data-plane failover mechanisms.
- Cells limit blast radius for the common failures; static stability makes recovery work without control planes.
- ARC provides zonal shift, autoshift and routing controls for safe, data-plane recovery decisions.
- Budget 1.3x to 2.5x plus people costs, and test failover and failback regularly or the investment is wasted.

**Previous:** [Chapter 04 · Hybrid Networking: VPN, Direct Connect, Transit Gateway](04-hybrid-networking.md) · **Next:** [Chapter 06 · Disaster Recovery: RPO, RTO and Strategies](06-disaster-recovery.md)
