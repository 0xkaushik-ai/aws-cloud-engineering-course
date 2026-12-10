# Chapter 09 · Quotas, Limits and Scaling at Scale

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md), [Chapter 05 · Multi-Region Architecture](05-multi-region-architecture.md), [Chapter 06 · Disaster Recovery](06-disaster-recovery.md), [Associate Chapter 04 · Auto Scaling and Launch Templates](../02-Associate/04-auto-scaling-and-launch-templates.md), [Associate Chapter 11 · Lambda Fundamentals](../02-Associate/11-lambda-fundamentals.md), [Associate Chapter 15 · CloudWatch in Depth](../02-Associate/15-cloudwatch-in-depth.md)
> **Exam relevance:** SAP-C02 Domain 2 (Design for New Solutions: performance and reliability) and Domain 3 (Continuous Improvement for Existing Solutions: reliability and performance); Well-Architected Reliability pillar (REL 1: manage service quotas and constraints)

## Learning objectives

By the end of this chapter you can:

- Distinguish adjustable service quotas from hard limits, and design around the ones you cannot raise.
- Inventory, monitor and raise quotas with Service Quotas, CloudWatch usage metrics and quota request templates.
- Explain why API throttling happens, and implement exponential backoff with jitter without creating retry storms.
- Reason about account-level shared limits such as Lambda concurrency and EC2 vCPU quotas, and protect critical workloads from noisy neighbors in the same account.
- Diagnose and fix ENI and IP address exhaustion in VPCs that run Lambda, ECS, EKS and endpoints.
- Explain shuffle sharding and cell-based isolation, and compute the blast radius they buy.
- Plan a load test that finds the first limit before customers do.
- Choose between On-Demand Capacity Reservations, zonal Reserved Instances and capacity diversification.

---

## 1. Theory

### 1.1 Every system has a ceiling; the question is whether you know where it is

At Associate level you learned to scale out: more instances, more Lambda executions, more partitions. At Senior level you learn the uncomfortable corollary: **every scaling mechanism eventually hits a limit you did not design**. Most large-scale outages in the cloud are not "AWS ran out of computers". They are:

- an account quota nobody checked (vCPUs, Lambda concurrency, EIPs, NAT gateways per AZ);
- an API rate limit hit by a deployment tool, an autoscaler or a runaway script;
- a subnet that ran out of IP addresses during a scale-out;
- a per-partition hot spot (one DynamoDB partition key, one S3 prefix, one Kinesis shard);
- a downstream dependency (database connections, a third-party API) that had a much lower ceiling than the compute in front of it;
- retries multiplying a small slowdown into a full outage.

Analogy: a motorway can carry 6,000 cars an hour, but the exit ramp carries 900. Widening the motorway does nothing for traffic heading to that exit. A senior engineer's job is to find the exit ramps before rush hour.

### 1.2 Quotas versus hard limits

| | Service quota (soft limit) | Hard limit |
|---|---|---|
| Can it be raised? | Yes, by request (some auto-approved, some reviewed) | No, it is a property of the service design |
| Scope | Usually per account, per region; some global (IAM) | Per resource, per request, per partition |
| Examples | Running On-Demand vCPUs per instance family group, Lambda concurrent executions, VPCs per region, EIPs, NAT gateways per AZ, API Gateway account-level request rate | Lambda maximum timeout (15 minutes), DynamoDB item size (400 KB), S3 object size (5 TB), per-partition DynamoDB throughput (3,000 RCU / 1,000 WCU), S3 request rate per prefix (3,500 writes / 5,500 reads per second), Kinesis shard write (1 MB/s or 1,000 records/s) |
| How you design for it | Monitor usage, raise ahead of need, keep headroom in every region you might fail over to | Change the design: chunk payloads, shard keys, split prefixes, use Step Functions for long work |

Two things trip people up:

1. **"Adjustable" does not mean "instant" or "unlimited".** A request for a large increase can take days, may need a business justification and may be partially approved. Never plan a launch that depends on an increase you have not received yet.
2. **Hard limits change too.** AWS raises hard limits over time (Lambda memory, SQS message size, S3 buckets per account have all grown). Build designs around the documented value at the time, and say "check current value" in your design documents rather than freezing numbers.

**Per-resource limits that act like quotas:** security group rules per group, rules per network ACL, targets per target group, listeners per load balancer, routes per route table. They are often adjustable, but raising one sometimes lowers another (for example, security group rules per group multiplied by groups per ENI has a combined ceiling). Read the quota description before you ask.

### 1.3 Service Quotas, Trusted Advisor and usage metrics

**Service Quotas** is the central API and console for quotas:

- It lists quotas per service with a **quota code** (for example `L-1216C47A` is "Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances", measured in vCPUs).
- Each quota has an **AWS default value** and an **applied value** (your account's current value after any increases).
- It shows whether a quota is **adjustable** and whether it is **global** or **regional**.
- It accepts **increase requests** and keeps a history of them.
- For many quotas, it publishes **usage** to CloudWatch in the `AWS/Usage` namespace, so you can alarm on usage as a percentage of the quota with the `SERVICE_QUOTA()` metric math function.

**Quota request templates** (in AWS Organizations): you list quota increases once, and Service Quotas automatically requests them for every **new** account created in the organization. This is how a landing zone (Chapter 14) avoids every new workload account starting at default values. Templates do not apply retroactively to existing accounts.

**Trusted Advisor** has service limit checks (with Business or Enterprise Support you get the full set and the API). The open-source **Quota Monitor for AWS** solution aggregates Trusted Advisor and Service Quotas data across an organization and sends notifications. Check the current scope of each before relying on it: not every quota publishes usage.

```
       +--------------------+       usage metrics       +-------------------+
       |  Workload accounts | ------------------------> |  CloudWatch        |
       |  (EC2, Lambda, VPC)|   AWS/Usage namespace     |  alarm: usage /    |
       +--------------------+                           |  SERVICE_QUOTA >80%|
                 ^                                      +---------+---------+
                 | auto-requested at account creation             |
       +--------------------+                                     v
       | Quota request      |                           +-------------------+
       | template (Org mgmt)|                           | Platform team:     |
       +--------------------+                           | request increase,  |
                                                        | or redesign        |
                                                        +-------------------+
```

### 1.4 Account-level shared limits: the noisy neighbor inside your own account

Many quotas are **shared by everything in an account and region**. This is one of the strongest technical arguments for the multi-account strategy in Chapter 02.

**Lambda concurrency.** The account has one regional concurrency pool (the default has historically been 1,000; new accounts may start lower; check your account). Every function draws from it. One function that suddenly scales (a bug, a retry loop, a backfill job) can consume the pool and throttle every other function in the region, including your checkout API.

| Control | What it does | Trade-off |
|---|---|---|
| **Reserved concurrency** | Guarantees a function N executions and caps it at N | Capped: the function itself throttles above N. AWS keeps a minimum unreserved pool (100), so you cannot reserve everything |
| **Provisioned concurrency** | Pre-initialized execution environments (no cold starts), drawn from the pool | Costs money per hour whether used or not |
| **Maximum concurrency on SQS event sources** | Limits how many concurrent invocations a queue can drive | Only for SQS triggers |
| **Separate accounts** | Separate pools entirely | More accounts to operate |

Also know the **scaling rate**: concurrency per function does not jump from 0 to 10,000 instantly. Lambda adds capacity at a documented rate per function (check current value). A traffic spike faster than the scaling rate throttles even when you have quota left. Provisioned concurrency or a queue in front fixes that.

**EC2 vCPU quotas.** On-Demand quotas are expressed in vCPUs per instance family group, per region. A `c7i.24xlarge` uses 96 vCPUs of your "Standard" quota. Spot has separate vCPU quotas. Two different errors look similar in an Auto Scaling group's activity history and need opposite fixes:

| Error | Meaning | Fix |
|---|---|---|
| `VcpuLimitExceeded` (or "You have requested more vCPU capacity than your current vCPU limit") | Your **account quota** is the ceiling | Request an increase; reduce usage elsewhere in the account |
| `InsufficientInstanceCapacity` | **AWS does not have that instance type** available in that AZ at that moment | Diversify instance types (mixed instances policy, attribute-based selection), use more AZs, retry, or reserve capacity |

**API rate limits** are also per account per region, usually per API action or action category. EC2, for example, throttles with `RequestLimitExceeded` using token buckets. A monitoring tool that calls `DescribeInstances` every second in a busy account can throttle your deployment pipeline and your Auto Scaling group's own calls. Put heavy automation in separate accounts, cache describe results, and use events (EventBridge) instead of polling.

### 1.5 Throttling, retries and the retry storm

Throttling is a service protecting itself. The client's job is to back off so the service can recover. Error names vary by service:

| Service | Throttling signal |
|---|---|
| EC2 API | `RequestLimitExceeded` |
| Most JSON APIs (DynamoDB control plane, KMS, STS, CloudWatch...) | `ThrottlingException`, `Throttling`, `TooManyRequestsException` |
| Lambda `Invoke` | `TooManyRequestsException` (HTTP 429) |
| DynamoDB data plane | `ProvisionedThroughputExceededException`, `ThrottlingException` |
| S3 | HTTP 503 `SlowDown` |
| API Gateway (your own API) | HTTP 429 to your clients |

**Exponential backoff with jitter.** After each failed attempt, wait longer, and randomize the wait so thousands of clients do not retry in lockstep:

```
attempt 1 fails -> sleep random(0, base * 2^1)
attempt 2 fails -> sleep random(0, base * 2^2)
attempt 3 fails -> sleep random(0, min(cap, base * 2^3))
...
give up after N attempts or a total deadline
```

| Strategy | Wait | Behavior |
|---|---|---|
| No backoff | 0 | Hammers the service; makes throttling worse |
| Exponential, no jitter | `base * 2^n` | Clients synchronize and retry in waves |
| **Full jitter** | `random(0, min(cap, base * 2^n))` | Spreads retries evenly; the usual default |
| Equal jitter | half fixed, half random | Guarantees some wait; slightly more total work |
| Decorrelated jitter | `min(cap, random(base, previous * 3))` | Good spread, adapts to the previous wait |

The AWS SDKs and CLI v2 already implement this. Their **retry modes**:

| Mode | Behavior |
|---|---|
| `legacy` | Older per-SDK behavior; avoid for new code |
| `standard` | Exponential backoff with jitter, a retry quota that stops retrying when the service is clearly unhealthy, default 3 total attempts |
| `adaptive` | `standard` plus client-side rate limiting that slows the client down when it sees throttles |

Set them with `AWS_RETRY_MODE` and `AWS_MAX_ATTEMPTS`, the `retry_mode` and `max_attempts` keys in `~/.aws/config`, or the SDK's configuration object.

**The retry storm.** Retries multiply load. If a request passes through three layers and each layer retries 3 times, one user click can become 3 x 3 x 3 = 27 calls to the bottom layer, exactly when it is already struggling. Rules a senior engineer enforces:

1. **Retry at one layer** (usually the one closest to the user or the one that owns the operation), not at every layer.
2. **Give every request a deadline** and stop retrying when the deadline passes; do not retry work the caller has already abandoned.
3. **Use a retry budget or circuit breaker:** if more than, say, 10% of calls are failing, stop retrying and fail fast.
4. **Make operations idempotent** before you retry them: client tokens (`--client-token` on EC2 `RunInstances`), idempotency keys in your APIs, conditional writes in DynamoDB.
5. **Do not retry non-retryable errors** (validation errors, access denied).
6. **Queue instead of retrying** when work can be asynchronous: SQS absorbs spikes and lets consumers drain at a sustainable rate (load leveling).

### 1.6 ENI and IP address exhaustion

A VPC subnet is a finite pool of IPv4 addresses (minus 5 reserved by AWS in every subnet). Things that take addresses, often silently:

| Consumer | How many IPs |
|---|---|
| EC2 instance | One per ENI, plus any secondary IPs |
| EKS pods with the VPC CNI | **One VPC IP per pod** by default, and the CNI pre-allocates warm IPs per node |
| ECS tasks in `awsvpc` mode and every Fargate task | One ENI (one IP) per task |
| Lambda in a VPC | Hyperplane ENIs shared per subnet and security group combination (far fewer than before 2019, but still some) |
| Interface VPC endpoints | One ENI per endpoint per subnet |
| ALB / NLB | Several per subnet, and the ALB scales by adding nodes (ALB needs at least 8 free IPs per subnet; check current guidance) |
| RDS, ElastiCache, OpenSearch, EFS mount targets | One or more per subnet |

Per-instance limits matter too: each instance type supports a maximum number of ENIs and IPs per ENI, which caps pods per node on EKS.

**Symptoms:** pods stuck `Pending` or `ContainerCreating` with CNI errors, Fargate tasks failing with "no free IP addresses in subnet", ALB failing to scale, Lambda functions failing to create ENIs.

**Fixes, from cheapest to most structural:**

1. **Monitor** `AvailableIpAddressCount` per subnet and alarm well before zero.
2. **Tune the EKS CNI** warm pool (`WARM_IP_TARGET`, `MINIMUM_IP_TARGET`) to stop hoarding.
3. **Prefix delegation** on EKS: assign /28 prefixes to ENIs, raising pods per node (but each prefix still consumes 16 addresses from the subnet, so the subnet needs contiguous free space).
4. **Add a secondary CIDR** to the VPC (for example from `100.64.0.0/10`) and put pods or tasks in new subnets there (EKS custom networking). Addresses in that range are not routable on-premises, which is usually fine for pods behind a load balancer.
5. **IPv6** (dual-stack subnets, IPv6 EKS clusters): effectively removes IP exhaustion, at the cost of compatibility testing.
6. **Plan CIDRs with IPAM** at the organization level (Chapter 04 and Chapter 14) so new VPCs get large enough, non-overlapping ranges.

The design lesson: **size subnets for peak scale-out plus deployment surge**, not for steady state. During a blue/green deployment, every task or pod briefly exists twice.

### 1.7 Shuffle sharding and cell-based isolation

Scaling up raises the ceiling. **Isolation limits how much damage one bad actor or one bad request can do** when you hit it anyway.

**Plain sharding:** 8 workers split into 4 shards of 2. Each customer is assigned a shard. A "poison" customer (a pathological query, a traffic flood) takes down its shard: **25% of customers** are affected.

**Shuffle sharding:** each customer is assigned a random **combination** of 2 workers out of 8. There are C(8,2) = 28 possible combinations. A poison customer takes down its two workers. Another customer is fully affected only if it has the **same pair**: about 1 in 28 (about 3.6%). Customers that share one worker still have the other and keep working if clients retry against both.

```
Workers:     W1  W2  W3  W4  W5  W6  W7  W8
Customer A:  X           X                     (poison: W1, W4 overloaded)
Customer B:      X               X             unaffected
Customer C:  X                       X         degraded (W1 down, W7 ok)
Customer D:  X           X                     fully affected (same pair, 1 in 28)
```

With more workers and larger shards the numbers become dramatic: 100 workers and shards of 5 give over 75 million combinations. Route 53 uses shuffle sharding to spread customer hosted zones across name servers, which is why each hosted zone gets four seemingly random name servers.

**Cell-based architecture** goes further: the whole stack (compute, data, queues) is duplicated into independent **cells**, each serving a subset of customers, with a thin routing layer in front. A cell is sized to stay well below every quota and limit, so you scale by adding cells rather than growing one cell toward the ceiling. Cells often map to accounts, which also gives each cell its own quota pool.

| Approach | Blast radius | Cost and complexity | When to use |
|---|---|---|---|
| Single shared fleet | 100% | Lowest | Small systems, low tenant risk |
| Sharding | 1 / shards | Low | Many tenants, simple routing |
| Shuffle sharding | Very small for full outage | Medium: needs client retry across shard members | Multi-tenant services where one tenant can hurt others |
| Cells | 1 / cells, including data | High: routing layer, migrations between cells, per-cell ops | Large platforms where one outage is a company-level event |

**When not to use it:** a single-tenant internal app with ten users does not need cells. Isolation pays off when a single failure would affect many independent customers.

### 1.8 Load testing: finding the first limit on purpose

A load test is not "can it handle 10,000 requests per second?". It is **"what breaks first, at what load, and how does it fail?"**

1. **Model the load:** peak requests per second, request mix (reads vs writes, heavy endpoints), payload sizes, number of distinct users or tenants (hot keys!), ramp shape (marketing email at 09:00 is a step, not a ramp).
2. **Write down expected limits before the test:** quotas (vCPU, Lambda concurrency, API Gateway account rate), connection limits (RDS `max_connections`, RDS Proxy), partition limits, third-party API rate limits, NAT gateway bandwidth and connection limits, subnet IPs.
3. **Test in a production-like account,** with production quotas. A load test in a sandbox account at default quotas mostly measures the sandbox quotas.
4. **Ramp in steps** (for example 25%, 50%, 100%, 150%, 200% of expected peak), hold each step long enough for autoscaling to react, and watch saturation signals, not just latency.
5. **Test the scale-out path, not just the steady state:** new instances booting, new pods getting IPs, Lambda scaling rate, ALB scaling.
6. **Generate load from outside the system under test** (separate account or region) so the load generator does not share quotas with the target.
7. **Follow AWS policy:** most load testing needs no approval, but simulated DDoS testing and some network stress testing have specific rules. Read the current AWS penetration testing and simulated events policy first.

Tools: k6, Locust, JMeter, Gatling, or the **Distributed Load Testing on AWS** solution, which runs load generators on Fargate. Load testing costs money (generators, plus the target scaling up), so budget for it.

### 1.9 Capacity reservations and capacity strategy

A quota says you are **allowed** to run 2,000 vCPUs. It does not guarantee AWS **has** them in your AZ at 09:00 on launch day. For capacity you cannot afford to miss:

| Option | Guarantees capacity? | Discount? | Commitment | Notes |
|---|---|---|---|---|
| **On-Demand Capacity Reservation (ODCR)** | Yes, in one AZ for one instance type and platform | No by itself; combine with Savings Plans or regional RIs for a discount | None for immediate reservations (cancel any time); future-dated reservations have a minimum commitment (check current) | **Billed at On-Demand rate whether instances use it or not.** `open` (any matching instance uses it) or `targeted` (only instances that name it) |
| **Zonal Reserved Instance** | Yes, in one AZ | Yes | 1 or 3 years | Inflexible; mostly replaced by ODCR + Savings Plans |
| **Capacity Blocks for ML** | Yes, GPU instances for a fixed future window | Priced per block | Short, scheduled | For training runs |
| **Diversification** | No, but makes shortages unlikely to matter | No | None | Many instance types across many AZs in one ASG; usually the first answer |
| **Warm pools / over-provisioning** | You already hold the instances | No | None | Pay for idle capacity; fast scale-out |

Capacity reservations count toward your On-Demand vCPU quota, so raise the quota first. Reservations can be grouped (resource groups) and Auto Scaling groups can be configured to use them.

**DR connection:** a pilot-light or warm-standby region (Chapter 06) that must scale up during a regional event will compete with every other customer failing over at the same time. If the RTO is strict, either pre-provision, reserve capacity in the recovery region, or accept the risk explicitly in the design document. Also make sure **quotas in the recovery region match production**: a DR plan that fails on `VcpuLimitExceeded` is a common finding in DR tests.

### 1.10 Defending a scaling design

Questions a reviewer will ask, and the evidence you should bring:

| Question | Evidence |
|---|---|
| What is the first thing that breaks at 2x peak? | Load test report with the limit named |
| Which quotas does this design depend on, in which accounts and regions, including DR? | Quota inventory table with applied values and current usage |
| How do you find out you are at 80% of a quota? | Alarms on `AWS/Usage` with `SERVICE_QUOTA()` or Quota Monitor |
| What happens when a dependency throttles? | Retry policy (one layer, jitter, deadline), queue, circuit breaker |
| Can one tenant or job take down everyone? | Reserved concurrency, shuffle sharding, cells, separate accounts |
| What if AWS has no capacity of your instance type? | Instance diversification, reservations for the critical floor |
| Do subnets have room for scale-out plus deployment surge? | IP capacity math per subnet |

---

## 2. Real-world scenario

### Design review: "Ledgerline" and the April filing peak

**The company:** Ledgerline, a tax-preparation SaaS. Traffic is flat for most of the year and then rises sharply in the last two weeks before the filing deadline. Last year's peak was 4,200 requests per second at the API; this year marketing forecasts 11,000. The architecture: API Gateway, about 40 Lambda functions (all in one production account), an EKS cluster for document OCR, Aurora PostgreSQL, and a third-party e-filing API.

**What the pre-peak load test found** (run in a production-like account with production quotas, ramping to 150% of forecast):

| Load | First failure | Root cause |
|---|---|---|
| 5,500 rps | API returns 429 on all endpoints | API Gateway account-level throttle in the region (default value, never raised) |
| 7,000 rps (after raising it) | Checkout and login functions throttle | One OCR-trigger Lambda fan-out consumed most of the regional Lambda concurrency |
| 7,000 rps | OCR pods `Pending` | EKS subnets (/24 each) out of IPs; CNI warm pool hoarding |
| 8,500 rps | p99 latency 9 s, then errors | Aurora connections exhausted by Lambda; retries at three layers |
| Any load | E-filing submissions fail in bursts | Partner API limit 200 req/s; clients retried immediately without jitter |

**Options considered:**

| Option | Description | Cost | Risk | Decision |
|---|---|---|---|---|
| A. "Raise everything" | Request increases for API Gateway rate and Lambda concurrency; bigger Aurora instance | Low | Leaves noisy-neighbor and retry problems; Aurora still the bottleneck | Partial: raise quotas, but not enough on its own |
| B. Isolate and level | Reserved concurrency for login/checkout; OCR fan-out through SQS with maximum concurrency; RDS Proxy; e-filing through a queue drained at 180 req/s | Medium | Asynchronous e-filing changes the UX (status page) | **Chosen** |
| C. Fix the IP problem | Secondary CIDR `100.64.0.0/16` with EKS custom networking, prefix delegation, tuned warm targets | Low | One-time migration of node groups | **Chosen** |
| D. Cells per customer segment | Separate cells for consumer vs professional preparers | High | Months of work, not ready for this peak | Deferred to next year (ADR written) |
| E. Reserve capacity | ODCRs for the EKS node floor in 3 AZs for the final 2 weeks | Reservation cost on top of usage for 2 weeks | Low | **Chosen** for the critical floor only |

**Retry policy decided in the review:** retries only in the API-facing Lambda (SDK `standard` mode, maximum 3 attempts, 2 s deadline); internal services fail fast; partner calls go through the queue with full jitter and a 15-minute deadline per filing.

**How it was defended:** the team presented the load test table, the quota inventory (including the DR region, where three quotas were still at default), and the cost of reservations (about 6% of that month's compute bill) against the cost of an outage during the two most valuable weeks of the year.

**Outcome:** the second load test reached 16,000 rps before the first failure (Aurora CPU, with a clear scale-up plan). During the real peak the system served 10,400 rps with no customer-facing throttling. The partner API slowed down for 40 minutes on deadline day; the queue grew to 90,000 filings and drained in 25 minutes with no lost submissions.

**Lesson:** the system's capacity was set by its lowest ceiling, and four of the five ceilings were configuration or design choices, not AWS capacity. Load testing found them; isolation and load leveling, not just bigger numbers, fixed them.

---

## 3. Commands

All commands use `us-east-1` unless stated. Service Quotas is regional: run each command in every region you depend on, including your DR region.

### 3.1 Find services and quotas

```bash
aws service-quotas list-services \
  --query 'Services[?contains(ServiceName, `Lambda`) || contains(ServiceName, `EC2`)].[ServiceCode,ServiceName]' \
  --output table
```

- `list-services` returns every service code (`ec2`, `lambda`, `vpc`, `apigateway`...). You need the code for every other call.

```bash
aws service-quotas list-service-quotas --service-code ec2 \
  --query 'Quotas[?contains(QuotaName, `On-Demand`)].[QuotaCode,QuotaName,Value,Adjustable]' \
  --output table
```

- `list-service-quotas`: **applied** values for your account (falls back to defaults where nothing was changed).
- `--query`: filters to On-Demand instance quotas and shows code, name, value and whether it can be raised.

```bash
aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A
aws service-quotas get-aws-default-service-quota --service-code ec2 --quota-code L-1216C47A
```

- `get-service-quota`: your applied value for one quota. `L-1216C47A` is the Standard On-Demand vCPU quota.
- `get-aws-default-service-quota`: the AWS default, to compare against what you have.

Example (trimmed):

```json
{
  "Quota": {
    "ServiceCode": "ec2",
    "QuotaCode": "L-1216C47A",
    "QuotaName": "Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances",
    "Value": 640.0,
    "Unit": "None",
    "Adjustable": true,
    "GlobalQuota": false,
    "UsageMetric": {
      "MetricNamespace": "AWS/Usage",
      "MetricName": "ResourceCount",
      "MetricDimensions": {"Class": "Standard/OnDemand", "Resource": "vCPU", "Service": "EC2", "Type": "Resource"},
      "MetricStatisticRecommendation": "Maximum"
    }
  }
}
```

The `UsageMetric` block tells you exactly which CloudWatch metric to alarm on.

### 3.2 Compare quotas between regions (production vs DR)

```bash
for r in us-east-1 us-west-2; do
  printf '%s\t' "$r"
  aws service-quotas get-service-quota --region "$r" \
    --service-code lambda --quota-code L-B99A9384 \
    --query 'Quota.Value' --output text
done
```

- `L-B99A9384` is Lambda "Concurrent executions". If the two numbers differ, your DR plan has a gap. Repeat for every quota in your inventory.

### 3.3 Request an increase and track it

```bash
aws service-quotas request-service-quota-increase \
  --service-code ec2 --quota-code L-1216C47A --desired-value 1024

aws service-quotas list-requested-service-quota-change-history \
  --service-code ec2 \
  --query 'RequestedQuotas[].[QuotaCode,DesiredValue,Status,Created]' --output table

aws service-quotas get-requested-service-quota-change --request-id <request-id>
```

- `--desired-value`: the **new total**, not the amount to add.
- Status moves through `PENDING`, `CASE_OPENED`, `APPROVED`, `DENIED` or `CASE_CLOSED`. Large requests open a support case; answer its questions quickly.

### 3.4 Quota request templates for new accounts (management account)

```bash
aws service-quotas associate-service-quota-template

aws service-quotas put-service-quota-increase-request-into-template \
  --service-code lambda --quota-code L-B99A9384 \
  --aws-region us-east-1 --desired-value 3000

aws service-quotas list-service-quota-increase-requests-in-template \
  --aws-region us-east-1
```

- `associate-service-quota-template`: turns the template on for the organization. Run once, from the management account.
- `put-service-quota-increase-request-into-template`: adds one quota and region. Every account created afterwards gets the request automatically. The template has a size limit (check current value).

### 3.5 Alarm on usage as a percentage of the quota

```bash
cat > metrics.json <<'EOF'
[
  {"Id": "usage", "ReturnData": false,
   "MetricStat": {"Metric": {"Namespace": "AWS/Usage", "MetricName": "ResourceCount",
     "Dimensions": [{"Name": "Service", "Value": "EC2"}, {"Name": "Type", "Value": "Resource"},
                    {"Name": "Resource", "Value": "vCPU"}, {"Name": "Class", "Value": "Standard/OnDemand"}]},
     "Period": 300, "Stat": "Maximum"}},
  {"Id": "pct", "Expression": "(usage / SERVICE_QUOTA(usage)) * 100",
   "Label": "Standard vCPU usage percent", "ReturnData": true}
]
EOF

aws cloudwatch put-metric-alarm --alarm-name ec2-standard-vcpu-80pct \
  --metrics file://metrics.json \
  --comparison-operator GreaterThanThreshold --threshold 80 \
  --evaluation-periods 1 --datapoints-to-alarm 1 \
  --treat-missing-data notBreaching
```

- `SERVICE_QUOTA(usage)`: metric math function that returns the applied quota for that usage metric.
- `--treat-missing-data notBreaching`: no usage data (no instances) is not an alarm.
- Add `--alarm-actions <sns-topic-arn>` to notify a team.

### 3.6 Lambda concurrency

```bash
aws lambda get-account-settings \
  --query 'AccountLimit.[ConcurrentExecutions,UnreservedConcurrentExecutions]'

aws lambda put-function-concurrency --function-name checkout-api \
  --reserved-concurrent-executions 200

aws lambda get-function-concurrency --function-name checkout-api
aws lambda delete-function-concurrency --function-name checkout-api
```

- `ConcurrentExecutions` is the regional quota; `UnreservedConcurrentExecutions` is what remains for functions without reservations.
- `put-function-concurrency` fails if it would push unreserved concurrency below the minimum AWS keeps.

### 3.7 Subnet IP headroom and ENI limits

```bash
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-0abc1234def567890 \
  --query 'Subnets[].[SubnetId,AvailabilityZone,CidrBlock,AvailableIpAddressCount]' \
  --output table

aws ec2 describe-instance-types --instance-types m6i.large c6i.4xlarge \
  --query 'InstanceTypes[].[InstanceType,NetworkInfo.MaximumNetworkInterfaces,NetworkInfo.Ipv4AddressesPerInterface]' \
  --output table

aws ec2 associate-vpc-cidr-block --vpc-id vpc-0abc1234def567890 --cidr-block 100.64.0.0/16
```

- `AvailableIpAddressCount`: free addresses now. Alarm or report on it.
- `describe-instance-types ... NetworkInfo`: maximum ENIs and IPv4 addresses per ENI, which bound pods per node with the EKS VPC CNI.
- `associate-vpc-cidr-block`: adds a secondary CIDR to the VPC. Create new subnets in it afterwards.

On EKS, prefix delegation is a setting of the VPC CNI DaemonSet:

```bash
kubectl set env daemonset aws-node -n kube-system ENABLE_PREFIX_DELEGATION=true
```

New nodes then receive /28 prefixes; existing nodes need to be replaced to benefit, and the node group's max pods setting must be raised to use the extra capacity.

### 3.8 Configure SDK and CLI retries

```bash
export AWS_RETRY_MODE=adaptive
export AWS_MAX_ATTEMPTS=8
```

Or permanently in `~/.aws/config`:

```ini
[profile batch-jobs]
region = us-east-1
retry_mode = standard
max_attempts = 5
```

In Python (boto3):

```python
import boto3
from botocore.config import Config

ec2 = boto3.client("ec2", config=Config(retries={"mode": "standard", "max_attempts": 5}))
```

Hand-written backoff with full jitter, for calls the SDK does not wrap (for example a partner HTTP API):

```python
import random, time

def call_with_backoff(fn, base=0.2, cap=20.0, max_attempts=6, deadline_s=30.0):
    start = time.monotonic()
    for attempt in range(max_attempts):
        try:
            return fn()
        except RetryableError:
            sleep = random.uniform(0, min(cap, base * 2 ** attempt))
            if time.monotonic() + sleep - start > deadline_s:
                raise
            time.sleep(sleep)
    raise RuntimeError("retries exhausted")
```

`RetryableError` stands for whatever your client raises on 429/503; never include validation or authorization errors.

### 3.9 Capacity reservations

```bash
aws ec2 create-capacity-reservation \
  --instance-type m6i.large --instance-platform Linux/UNIX \
  --availability-zone us-east-1a --instance-count 4 \
  --instance-match-criteria targeted \
  --end-date-type limited --end-date 2027-04-16T23:59:59Z \
  --tag-specifications 'ResourceType=capacity-reservation,Tags=[{Key=purpose,Value=filing-peak}]'

aws ec2 describe-capacity-reservations \
  --query 'CapacityReservations[].[CapacityReservationId,InstanceType,AvailabilityZone,TotalInstanceCount,AvailableInstanceCount,State]' \
  --output table

aws ec2 cancel-capacity-reservation --capacity-reservation-id cr-0123456789abcdef0
```

- `--instance-match-criteria targeted`: only instances launched with this reservation's ID use it; `open` lets any matching instance use it.
- `--end-date-type limited --end-date`: the reservation ends automatically. `unlimited` runs until you cancel.
- Billing starts when the reservation becomes `active` and continues until it is cancelled or expires, whether or not instances run in it.

### 3.10 Command reference

| Command | Purpose |
|---|---|
| `aws service-quotas list-services` | Find service codes |
| `aws service-quotas list-service-quotas` | Applied quotas for a service |
| `aws service-quotas get-service-quota` / `get-aws-default-service-quota` | Applied vs default for one quota |
| `aws service-quotas request-service-quota-increase` | Ask for a higher value |
| `aws service-quotas list-requested-service-quota-change-history` | Track requests |
| `aws service-quotas associate-service-quota-template` / `put-service-quota-increase-request-into-template` | Automatic increases for new accounts |
| `aws cloudwatch put-metric-alarm` with `SERVICE_QUOTA()` | Alarm on usage percent |
| `aws lambda get-account-settings` / `put-function-concurrency` | Lambda pool and reservations |
| `aws ec2 describe-subnets` | Free IPs per subnet |
| `aws ec2 describe-instance-types` | ENI and IP limits per type |
| `aws ec2 associate-vpc-cidr-block` | Add a secondary CIDR |
| `aws ec2 create-capacity-reservation` / `cancel-capacity-reservation` | Reserve and release capacity |
| `AWS_RETRY_MODE`, `AWS_MAX_ATTEMPTS` | SDK and CLI retry behavior |

---

## 4. Hands-on lab

**Goal:** build a quota inventory, alarm on quota usage, and watch throttling and retries happen on a Lambda function you control.

**Cost:** a few Lambda invocations and one CloudWatch alarm (cents or Free Tier). The optional capacity reservation step bills at the On-Demand rate of a `t3.micro` for as long as it exists; cancel it within minutes.

1. **Quota inventory.** For `us-east-1` and `us-west-2`, record in a table the applied and default values of: EC2 Standard On-Demand vCPUs (`ec2`, `L-1216C47A`), Lambda concurrent executions (`lambda`, `L-B99A9384`), and VPCs per region (find the code with `list-service-quotas --service-code vpc`). Use 3.1 and 3.2. Note any difference between regions.
2. **Quota alarm.** Create the vCPU percentage alarm from 3.5. Check its state with:

   ```bash
   aws cloudwatch describe-alarms --alarm-names ec2-standard-vcpu-80pct \
     --query 'MetricAlarms[0].StateValue'
   ```

3. **Subnet headroom.** Run the `describe-subnets` command from 3.7 against your default VPC. Calculate how many Fargate tasks the smallest subnet could hold if nothing else used it.
4. **Create a slow Lambda function:**

   ```bash
   cat > trust.json <<'EOF'
   {"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}
   EOF
   aws iam create-role --role-name quota-lab-role --assume-role-policy-document file://trust.json
   aws iam attach-role-policy --role-name quota-lab-role \
     --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

   cat > app.py <<'EOF'
   import time
   def handler(event, context):
       time.sleep(3)
       return {"ok": True}
   EOF
   zip function.zip app.py
   sleep 10   # let the new role propagate
   aws lambda create-function --function-name quota-lab \
     --runtime python3.12 --handler app.handler --zip-file fileb://function.zip \
     --role arn:aws:iam::111122223333:role/quota-lab-role --timeout 10
   ```

5. **Cap its concurrency at 1:**

   ```bash
   aws lambda put-function-concurrency --function-name quota-lab --reserved-concurrent-executions 1
   ```

   If this fails because your account's concurrency quota is too low to keep the minimum unreserved pool, use `--reserved-concurrent-executions 0` instead (every invocation will throttle) and note in your lab notes why the first value failed. That is itself a quota finding.

6. **Throttle without retries.** Fire 6 invocations at once with retries disabled:

   ```bash
   export AWS_MAX_ATTEMPTS=1
   for i in 1 2 3 4 5 6; do
     aws lambda invoke --function-name quota-lab out-$i.json > /dev/null 2> err-$i.txt &
   done; wait
   grep -l TooManyRequestsException err-*.txt | wc -l
   ```

   Expect most to fail with `TooManyRequestsException`.

7. **Throttle with adaptive retries.** Repeat with `export AWS_RETRY_MODE=adaptive AWS_MAX_ATTEMPTS=10`. Count failures again; most or all should now succeed, more slowly. Write down the total wall-clock time of both runs: retries trade latency for success.
8. **Jitter on paper.** Using the function in 3.8 with `base=0.2` and `cap=20`, write down the maximum possible wait for attempts 0 to 6. At which attempt does the cap start to apply?
9. **(Optional, costs money) Capacity reservation.** Create a `t3.micro` reservation in `us-east-1a` with `--instance-count 1 --end-date-type unlimited`, describe it (3.9), then cancel it immediately.
10. **Write a one-page scaling review** for a system you know: the top five limits it depends on, their current headroom, the alarm for each, and the first thing you expect to break at 2x load.

## 5. Cleanup

```bash
unset AWS_MAX_ATTEMPTS AWS_RETRY_MODE

aws lambda delete-function-concurrency --function-name quota-lab
aws lambda delete-function --function-name quota-lab
aws logs delete-log-group --log-group-name /aws/lambda/quota-lab

aws iam detach-role-policy --role-name quota-lab-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name quota-lab-role

aws cloudwatch delete-alarms --alarm-names ec2-standard-vcpu-80pct

# Only if you did step 9 and did not cancel it already
aws ec2 describe-capacity-reservations --filters Name=state,Values=active \
  --query 'CapacityReservations[].CapacityReservationId'
aws ec2 cancel-capacity-reservation --capacity-reservation-id <id>

rm -f trust.json app.py function.zip metrics.json out-*.json err-*.txt
```

- A capacity reservation left `active` bills every hour. Confirm the `describe-capacity-reservations` query returns an empty list.
- The log group may not exist if no invocation succeeded; ignore that error.
- Quota increase requests cannot be "deleted" and cost nothing; an approved higher quota is harmless.

## 6. Common mistakes

- **Discovering quotas during the launch.** Quota inventory and increases belong in the design and the launch checklist.
- **Raising quotas in production but not in the DR region,** or not in the accounts that a new environment will use.
- **Confusing `VcpuLimitExceeded` with `InsufficientInstanceCapacity`.** One is your quota, the other is AWS capacity; the fixes are different.
- **Retrying at every layer,** turning a brownout into an outage.
- **Backoff without jitter,** so clients retry in synchronized waves.
- **Retrying non-idempotent operations** and creating duplicate orders or resources.
- **All Lambda functions in one account with no reserved concurrency,** so a batch job can starve the customer-facing API.
- **Sizing subnets for steady state,** then running out of IPs during scale-out or blue/green deployments.
- **Load testing in a sandbox with default quotas** and concluding the system tops out at the sandbox's limits.
- **Polling AWS APIs aggressively** from monitoring tools in the same account as production automation.
- **Buying capacity reservations and forgetting them,** paying On-Demand rates for empty capacity.
- **Treating "adjustable" as "guaranteed".** Large increases can be refused or take days.

## 7. Review questions

1. What is the difference between a service quota and a hard limit? Give two examples of each and the design response to a hard limit.
2. *Scenario:* An Auto Scaling group fails to launch instances during a traffic spike. Activity history shows `InsufficientInstanceCapacity` for `c6i.2xlarge` in `us-east-1b`. The team proposes a vCPU quota increase. What do you recommend instead?
3. *Scenario:* A nightly backfill Lambda in the production account scales to 900 concurrent executions. At the same time the customer-facing API returns 429 errors from Lambda. The account concurrency quota is 1,000. Give two fixes, one short-term and one structural.
4. Why does exponential backoff need jitter, and what extra rules prevent a retry storm in a multi-layer system?
5. *Scenario:* An EKS cluster in three /24 subnets cannot schedule new pods during peak; nodes have spare CPU and memory. What is the likely cause and what are three fixes?
6. A service has 64 workers and assigns each customer a shuffle shard of 4 workers. Roughly how many distinct shards exist, and why does this reduce the blast radius of a poison customer compared with 16 plain shards of 4?
7. *Scenario:* Your warm-standby DR plan scales the recovery region from 10 to 200 instances within 30 minutes. What two capacity-related risks should the DR test check, and how would you mitigate each?
8. When is an On-Demand Capacity Reservation the right tool, and what is its main cost risk?

<details>
<summary>Answers</summary>

1. A quota is an adjustable per-account (usually per-region) ceiling, such as EC2 On-Demand vCPUs or Lambda concurrent executions. A hard limit is a fixed property of the service, such as the 15-minute Lambda timeout or the 400 KB DynamoDB item size. You design around hard limits: split long work into Step Functions steps, store large payloads in S3 and pass references, spread keys across partitions.
2. `InsufficientInstanceCapacity` means AWS lacks that instance type in that AZ at that moment; the quota is not the problem. Use a mixed instances policy or attribute-based instance type selection with several similar types, spread across more AZs, and for a critical minimum, reserve capacity with ODCRs.
3. Short-term: set reserved concurrency on the backfill function (capping it) and on the API functions (guaranteeing them capacity), or drive the backfill from SQS with maximum concurrency. Structural: move batch workloads to a separate account so they have their own concurrency pool, and raise the quota where justified.
4. Without jitter, clients that failed together retry together and create synchronized load spikes. Also: retry at only one layer, set a deadline per request, use a retry budget or circuit breaker, only retry idempotent operations and retryable errors, and prefer queues for asynchronous work.
5. IP exhaustion: the VPC CNI gives each pod a VPC IP and pre-allocates warm IPs, so /24 subnets run out before CPU does. Fixes: tune `WARM_IP_TARGET` / `MINIMUM_IP_TARGET`, enable prefix delegation, add a secondary CIDR (for example `100.64.0.0/16`) with custom networking, or move to IPv6.
6. C(64,4) = 635,376 shards. With 16 plain shards, a poison customer takes down its shard and every customer on it (1/16 of all customers). With shuffle sharding, only customers whose 4 workers exactly match lose all their capacity (about 1 in 635,376); customers sharing some workers still have others to retry against.
7. Quotas: the recovery region's vCPU (and other) quotas may still be at default; check and raise them to match production, and alarm on them. Capacity: during a regional event many customers scale up in the same recovery region; diversify instance types and AZs, keep a larger warm floor, or hold capacity reservations for the minimum needed to meet the RTO.
8. When you must be certain that specific instance capacity exists in a specific AZ at a specific time (launch event, DR floor, a licensed workload pinned to an instance type). The cost risk: it bills at the On-Demand rate whether instances use it or not, so forgotten or oversized reservations are pure waste. Combine it with Savings Plans for a discount and give it an end date.

</details>

## Key takeaways

- Systems fail at their lowest ceiling, and most ceilings are quotas, partition limits, IP space or downstream dependencies, not AWS capacity.
- Inventory the quotas a design depends on, in every account and region including DR; alarm on usage with `SERVICE_QUOTA()`; use quota request templates for new accounts.
- Shared account-level limits (Lambda concurrency, API rate limits) are a reason for reserved concurrency and for separate accounts.
- Back off exponentially with jitter, retry at one layer with a deadline, make operations idempotent, and queue what can wait.
- Size subnets for peak plus deployment surge; fix IP exhaustion with prefix delegation, secondary CIDRs or IPv6.
- Shuffle sharding and cells limit blast radius; use them where one failure would hit many independent customers.
- Load test to find the first limit, in a production-like account with production quotas.
- Quotas give permission, reservations give capacity; reserve only the floor you cannot afford to miss, and give reservations end dates.

**Previous:** [Chapter 08 · Cost Optimization and FinOps](08-cost-optimization-and-finops.md) · **Next:** [Chapter 10 · Security Architecture and Incident Response](10-security-architecture-and-incident-response.md)
