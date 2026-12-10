# Chapter 08 · Cost Optimization and FinOps

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Pricing, Billing and Cost Control](../01-Foundation/15-pricing-billing-and-cost-control.md), [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md), [Chapter 07 · Data Platforms](07-data-platforms.md), [Auto Scaling and Launch Templates](../02-Associate/04-auto-scaling-and-launch-templates.md)
> **Exam relevance:** SAP-C02 Domain 3 (Continuous improvement for existing solutions: cost) and Domain 1 (Organizational complexity: cost visibility and controls across accounts); Well-Architected Cost Optimization pillar

## Learning objectives

By the end of this chapter you can:

- Explain the FinOps framework (inform, optimize, operate) and who does what.
- Define unit economics for a workload and use them to judge whether spend is "good" or "bad".
- Design a tagging strategy and enforce it with tag policies, SCPs and IaC.
- Build cost visibility from CUR 2.0 (Data Exports) and Athena.
- Choose a commitment strategy between Savings Plans and Reserved Instances, and size it safely.
- Apply Spot, rightsizing (Compute Optimizer), Graviton, storage and data transfer optimizations in the order of their value.
- Set up organization-wide budgets and anomaly detection, and run showback or chargeback.

---

## 1. Theory

### 1.1 Cost is an architecture property

At Foundation level, cost control meant "set a budget, delete what you do not use". At Senior level, cost is a **non-functional requirement** like latency or availability: designs are judged on cost per unit of business value, and trade-offs are explicit. A design review that does not include a cost estimate is incomplete.

Three truths that shape everything in this chapter:

1. **Most cloud waste is decided at design time** (instance families, data transfer paths, storage classes, logging volume), not at billing time.
2. **Engineers make spending decisions** every time they deploy. Visibility must reach them, not just finance.
3. **Cheapest is not the goal.** The goal is the most business value per dollar. Cutting a cache that keeps p99 latency under 200 ms to save $2,000/month can cost far more in conversions.

### 1.2 The FinOps framework

The FinOps Foundation describes a lifecycle with three iterative phases:

```
        +-----------+
        |  INFORM   |  visibility, allocation, benchmarks, forecasts
        +-----------+
         ^         \
        /           v
 +-----------+   +-----------+
 |  OPERATE  |<--| OPTIMIZE  |  rates (commitments) and usage (rightsizing,
 +-----------+   +-----------+  scheduling, architecture)
 governance, policies, KPIs, continuous improvement
```

| Phase | Questions | AWS tools |
|---|---|---|
| **Inform** | Who spends what, on which product? Is it trending up? Forecast? | Cost Explorer, CUR 2.0 / Data Exports, cost allocation tags, Cost Categories, Budgets |
| **Optimize** | Are we paying the best rate? Are we using what we pay for? | Savings Plans, RIs, Spot, Compute Optimizer, Trusted Advisor, Cost Optimization Hub |
| **Operate** | Are the policies followed? Do teams own their costs? | Tag policies, SCPs, Budgets actions, anomaly detection, regular reviews |

**Who:** FinOps is a cultural practice, not a team that does cost work for everyone. A small central FinOps function (often in the platform or finance team) owns tooling, commitments and reporting. **Engineering teams own their usage.** Finance owns forecasts and budgets. Leadership sets targets.

**Maturity model:** crawl, walk, run. A crawl-stage organization has some tags and a monthly bill review. A run-stage organization has near-complete allocation, unit cost KPIs per product, automated anomaly response and commitment coverage managed weekly. Do not try to jump to "run" in one quarter.

### 1.3 Unit economics

Total spend going up is not necessarily bad. If revenue grows faster, the business is getting healthier. Unit economics normalize cost against a business driver:

| Business | Unit metric | Example |
|---|---|---|
| SaaS | Cost per active customer / per tenant | $1.84 per active customer per month |
| E-commerce | Cost per order | $0.031 per order |
| Media | Cost per stream hour | $0.004 per hour streamed |
| API platform | Cost per million requests | $2.10 per 1M API calls |
| Data platform | Cost per TB processed | $11 per TB ingested and curated |

How to build it:

1. Allocate cost to the product (tags, accounts, Cost Categories).
2. Get the business volume from the product's own metrics (orders from the database, requests from CloudWatch or logs).
3. Divide, per month and per week, and track the trend.
4. Include shared costs (networking, security tooling, support) with an agreed split, or report them separately. Hiding them makes unit costs look better than they are.

**Decision use:** a feature that raises cost per order from $0.031 to $0.045 needs a business case. An optimization that drops it to $0.024 can be expressed as annual savings at forecast volume, which is how you prioritize engineering time.

### 1.4 Cost allocation: accounts, tags and Cost Categories

Allocation answers "who owns this dollar". Three mechanisms, strongest first:

1. **Accounts.** A multi-account structure (Chapter 02) where each workload-environment has its own account is the most reliable allocation: every resource and every line item (including untaggable ones) is in exactly one account.
2. **Cost allocation tags.** User-defined tags (`team`, `product`, `env`, `cost-center`) must be **activated** in the management (payer) account before they appear in billing data; activation is not retroactive. AWS-generated tags such as `aws:createdBy` can also be activated.
3. **Cost Categories.** Rules that map accounts, tags, services or charge types into business groupings (for example, "Platform", "Checkout", "Search"), including splitting shared costs proportionally. They appear in Cost Explorer, Budgets and CUR.

#### A tagging strategy that survives contact with reality

- **Few mandatory tags,** clearly defined: for example `team`, `product`, `env`, `cost-center`. Ten mandatory tags means none are accurate.
- **Controlled values:** a published list (`env` in `prod|staging|dev|sandbox`). Free text produces `Prod`, `production`, `prd`.
- **Enforce at creation, not after:**

| Mechanism | Prevents creation? | Notes |
|---|---|---|
| **Tag policies** (AWS Organizations) | Can enforce allowed values and case for specified resource types | Mostly reports non-compliance; enforcement works only for listed resource types and actions. Check the docs for coverage |
| **SCPs with `aws:RequestTag` conditions** | Yes, denies the API call | Strong, but must be scoped carefully: some services do not support tag-on-create, and you can break automation |
| **IaC defaults** | Yes, at the source | Terraform `default_tags`, CDK `Tags.of(app).add()`. The most friction-free control |
| **AWS Config rule `required-tags`** | No, detects | Good for reporting and auto-remediation |

- **Untaggable spend** (some data transfer, support, some marketplace charges) is allocated by account or by Cost Category split rules.
- **Measure tag coverage** as a KPI: percent of spend with a valid `team` tag. Target above 90-95% before showing teams their bills, or the reports will be argued with instead of acted upon.

### 1.5 CUR 2.0 and Data Exports

Cost Explorer is good for interactive questions. For detailed analysis, unit economics and chargeback you need the line-item data: the **Cost and Usage Report**. **CUR 2.0** is delivered through **AWS Data Exports**, which writes it to S3 (Parquet recommended), with a consistent schema, SQL-based column selection, and optional resource IDs. Tags are provided in a map column rather than one column per tag.

Typical pipeline:

```
 Management (payer) account
   Data Exports (CUR 2.0, daily, Parquet, resource IDs)
      |
      v
   S3 bucket (in a FinOps/billing data account via replication or direct)
      |
      v
   Glue table -> Athena (SQL) -> QuickSight / internal dashboards
```

Important columns in CUR (CUR 2.0 names): `line_item_usage_account_id`, `line_item_product_code`, `line_item_usage_type`, `line_item_line_item_type` (Usage, SavingsPlanCoveredUsage, DiscountedUsage, Tax, Credit...), `line_item_unblended_cost`, `line_item_net_unblended_cost`, `savings_plan_savings_plan_effective_cost`, `reservation_effective_cost`, `line_item_resource_id`, `resource_tags`. Check the Data Exports table dictionary for the exact current schema.

**Which cost measure:** for team showback, use **amortized** cost (upfront commitment fees spread over the term, Savings Plan effective cost applied to covered usage). Unblended cost puts the whole upfront payment on the day and account that bought it, which misleads teams.

Data Exports also offers other tables, such as FOCUS (FinOps Open Cost and Usage Specification) for multi-cloud normalization, and cost optimization recommendations from Cost Optimization Hub.

### 1.6 Rate optimization: Savings Plans and Reserved Instances

| | **Compute Savings Plans** | **EC2 Instance Savings Plans** | **Reserved Instances** (EC2 Standard/Convertible) | **RIs for databases etc.** |
|---|---|---|---|---|
| Commitment | $/hour of compute for 1 or 3 years | $/hour for one instance family in one region | Specific instance attributes | RDS, ElastiCache, OpenSearch, Redshift, DynamoDB reserved capacity |
| Applies to | EC2 (any family, size, region, OS, tenancy), Fargate, Lambda | EC2 in that family and region, any size/OS | Matching usage | Matching usage in that service |
| Discount | Lower than instance SP | Higher | Similar to instance SP (Standard) | Varies |
| Flexibility | Highest | Medium | Low (Convertible can exchange) | Low |
| Capacity reservation | No | No | Only zonal RIs | No |

There are also **SageMaker Savings Plans** and **Database Savings Plans** (newer; check current coverage and terms). Discounts vary by term and payment option (no upfront, partial, all upfront); check current values in the pricing pages and the recommendations API.

#### A defensible commitment strategy

1. **Optimize usage first.** Rightsize and remove waste, then commit. Committing to waste locks it in for 1-3 years.
2. **Find the baseline:** the floor of hourly compute spend over the last 30-60 days (not the average). Commit to cover most of the floor, not the peaks.
3. **Layer commitments:** buy in tranches (for example monthly or quarterly), so they expire on different dates and you can adjust as the architecture changes. One big purchase that expires on one day creates a cliff.
4. **Prefer Compute Savings Plans** for most organizations, because migrations to Graviton, Fargate or another region keep the discount. Use EC2 Instance SPs only for very stable fleets where the extra discount is worth the lock-in.
5. **Use RIs where SPs do not apply:** RDS, ElastiCache, OpenSearch, Redshift.
6. **Track two KPIs weekly:** **coverage** (percent of eligible usage covered by commitments) and **utilization** (percent of the commitment actually used). Healthy targets are often 70-85% coverage and above 95% utilization; the right numbers depend on how predictable your workload is.
7. **Centralize purchasing** in the management account (or a dedicated account), with sharing enabled across the organization so commitments float to wherever usage exists. Decide whether to disable sharing for specific accounts in your chargeback model.

### 1.7 Spot

Spot uses spare EC2 capacity at large discounts, with a two-minute interruption notice.

Good fits: stateless web tiers behind load balancers (mixed with On-Demand), CI runners, batch, big data (EMR, Glue-like Spark), containers (EKS with Karpenter, ECS capacity providers), rendering, ML training with checkpoints.

Bad fits: single-instance databases, stateful systems without replication, workloads that cannot tolerate a 2-minute notice.

Design rules:

- **Diversify:** many instance types and sizes across all AZs. Use attribute-based instance selection in launch templates or Auto Scaling mixed instances policies.
- **Use the `price-capacity-optimized` allocation strategy** so you land in pools with lower interruption risk at a low price.
- **Handle interruption:** listen for the interruption notice and rebalance recommendation (EventBridge, instance metadata), drain connections, checkpoint work.
- **Keep an On-Demand base** for the minimum capacity the service needs to stay up.

### 1.8 Usage optimization

In rough order of value per engineering hour for a typical organization:

| Lever | What to look for | Tool |
|---|---|---|
| **Idle and orphaned resources** | Unattached EBS volumes, old snapshots, idle load balancers, unused Elastic IPs, forgotten dev environments | Trusted Advisor, Cost Optimization Hub, Config rules |
| **Scheduling** | Dev/test running nights and weekends (~70% of hours) | Instance Scheduler, ASG scheduled actions, EventBridge Scheduler |
| **Rightsizing** | CPU and memory consistently low | **Compute Optimizer** (EC2, ASG, EBS, Lambda, ECS on Fargate, RDS); enable memory metrics via the CloudWatch agent for better EC2 recommendations |
| **Graviton** | x86 instances running portable workloads (Java, Python, Node, Go, containers) | Typically better price-performance; test and benchmark. Managed services (RDS, ElastiCache, Lambda, Fargate) often switch with a config change |
| **Storage** | gp2 volumes (move to gp3), S3 without lifecycle, infrequently accessed data in Standard | S3 Storage Lens, S3 Intelligent-Tiering, lifecycle rules, EBS gp3 migration |
| **Data transfer** | NAT Gateway processing charges, cross-AZ chatter, internet egress, inter-region replication | VPC gateway endpoints for S3/DynamoDB, interface endpoints, CloudFront in front of origins, keeping chatty services in one AZ where acceptable |
| **Logging and observability** | CloudWatch Logs ingestion of debug logs, high-cardinality custom metrics | Log levels, retention policies, Infrequent Access log class, sampling |
| **Architecture** | Always-on servers for spiky workloads | Serverless, event-driven, managed services |

#### Data transfer deserves special attention

Data transfer is the line item architects most often fail to model:

- **NAT Gateway** charges per GB processed in addition to hourly. Workloads pulling container images or S3 data through NAT can spend more on NAT than on compute. S3 and DynamoDB **gateway endpoints** are free and remove that traffic from NAT.
- **Cross-AZ traffic** is charged in both directions for many services. Multi-AZ is still right for availability, but chatty microservices spraying calls across AZs add up.
- **Internet egress** is often cheaper through CloudFront than directly from origins, and CloudFront caching removes origin requests entirely.
- **Inter-region replication** (S3 CRR, Aurora Global, DynamoDB global tables) is a DR cost (Chapter 06); include it in the strategy's cost.

### 1.9 Budgets and anomaly detection at organization level

- **AWS Budgets:** cost, usage, Savings Plans/RI coverage and utilization budgets, with alerts on actual or forecasted values. Budgets can be scoped by account, tag, Cost Category or service. **Budget actions** can apply an IAM policy or SCP, or stop EC2/RDS instances, when a threshold is crossed: useful for sandboxes, dangerous for production.
- **Cost Anomaly Detection:** machine learning models per monitor (by service, linked account, cost category or tag) that alert when spend deviates from the learned pattern, with root cause hints (service, account, region, usage type). It catches the "someone left a fleet of GPU instances running" event within a day, not at month end.

Organization pattern:

| Who | Budget / monitor | Alert to |
|---|---|---|
| Management account | Total organization forecast vs plan | FinOps, finance |
| Per business unit (Cost Category) | Monthly budget with 80% / 100% forecast alerts | BU engineering lead |
| Per account | Anomaly monitor (linked account dimension) | Account owner team channel |
| Sandboxes | Hard budget with action (deny SCP or stop instances) | Owner |
| Commitments | SP/RI utilization budget below 95% | FinOps |

### 1.10 Showback and chargeback

| | **Showback** | **Chargeback** |
|---|---|---|
| What | Teams see their costs; no money moves | Costs are billed to team budgets in the general ledger |
| Prerequisite | Reasonable allocation | Very accurate allocation, agreed shared-cost rules, finance process |
| Behavior effect | Awareness, some optimization | Strong ownership, but also disputes and gaming |
| Start with | Almost always | After showback is trusted |

Shared costs (network hub, security tooling, support plan, commitments' unused portion) need explicit rules: proportional to direct spend, fixed split, or kept central. Publish the rule; changing it silently destroys trust.

### 1.11 When cost optimization is the wrong priority

- The product is pre-product-market fit and engineering time is the scarcest resource. Set budgets and anomaly alerts, then focus on the product.
- The saving is small relative to the risk (rearchitecting a stable payment system to save 3%).
- The optimization reduces resilience below the BIA (Chapter 06), for example removing a warm standby to save money.

Express every optimization as **annual saving vs engineering cost vs risk**, and let the business choose with numbers.

---

## 2. Real-world scenario

### Design review: "Parcelpoint" and a cloud bill growing faster than revenue

**The company:** Parcelpoint, a logistics SaaS with 60 AWS accounts. Annual AWS spend $6.1M, up 48% year over year, while shipments processed grew 22%. The CFO asks for a 20% cut "without slowing product".

**Inform phase findings (first 4 weeks):**

| Finding | Detail |
|---|---|
| Tag coverage | 41% of spend had a valid `team` tag |
| Unit cost | Cost per 1,000 shipments rose from $3.10 to $3.75 |
| Commitments | Savings Plans coverage 22%, all in one 3-year purchase made 2 years ago |
| Top line items | EC2 38%, NAT Gateway data processing 9%, CloudWatch Logs 7%, RDS 14%, S3 8% |
| Non-prod | 31% of EC2 spend in dev/staging accounts running 24/7 |

**Options evaluated:**

| Initiative | Est. annual saving | Effort | Risk | Decision |
|---|---|---|---|---|
| Enforce tags via IaC defaults and SCP on `ec2:RunInstances` / RDS create | Enables everything else | 3 weeks | Low (staged rollout) | Do first |
| Schedule non-prod off nights/weekends | ~$480k | 2 weeks | Low | Do |
| S3 and DynamoDB gateway endpoints in all VPCs; ECR pull-through and interface endpoints | ~$350k (NAT processing) | 2 weeks | Low | Do |
| CloudWatch Logs: drop debug in prod, 30-day retention, IA class for audit logs | ~$250k | 3 weeks | Low | Do |
| Rightsizing per Compute Optimizer (EC2 + RDS) | ~$420k | 6 weeks across teams | Medium | Do, team-owned |
| Graviton for stateless services and RDS | ~$300k | 3 months | Medium (testing) | Do in waves |
| Compute Savings Plans in quarterly tranches to ~75% coverage of post-optimization baseline | ~$650k | Ongoing | Low | Do after rightsizing |
| Spot for CI and batch | ~$150k | 4 weeks | Low | Do |
| Rewrite tracking service to serverless | Unclear | 6+ months | High | Rejected for now |

**How it was defended:** savings were sequenced "usage first, then rate", because buying Savings Plans before rightsizing would have committed to ~$400k of waste for years. Each initiative had an owning team, a target and a unit-cost effect. Showback dashboards (CUR 2.0 + Athena + QuickSight) went live only after tag coverage passed 90%.

**Outcome after 9 months:** annual run-rate down ~$1.5M (about 24%). Cost per 1,000 shipments fell to $2.70. Anomaly detection caught a misconfigured log loop costing ~$1,100/day within 24 hours.

**Lesson:** the finance question was "cut 20%". The architectural answer was "lower the unit cost and make every team see it". Sequencing (inform, then usage, then rate) mattered as much as the individual levers.

---

## 3. Commands

Most Cost Explorer and Budgets commands run in the **management account** for organization-wide data (or any account for its own data). Cost Explorer API requests are charged per request (check current price); avoid tight loops.

### 3.1 Cost by service and by tag

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY \
  --metrics AmortizedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --query 'ResultsByTime[0].Groups[].[Keys[0],Metrics.AmortizedCost.Amount]' \
  --output text | sort -t$'\t' -k2 -rn | head -10
```

- `--metrics AmortizedCost`: commitment fees spread over usage. Alternatives: `UnblendedCost`, `NetAmortizedCost`, `UsageQuantity`.
- `--group-by`: up to two groupings; `Type=TAG,Key=team` groups by a tag.

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY --metrics AmortizedCost \
  --group-by Type=TAG,Key=team
```

Untagged spend appears under the key `team$`.

### 3.2 Activate cost allocation tags

```bash
aws ce list-cost-allocation-tags --status Inactive --query 'CostAllocationTags[].TagKey'

aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status TagKey=team,Status=Active TagKey=env,Status=Active
```

Tags only show up in the list after they have been used on resources; activation can take up to a day to appear in data and is not retroactive (backfill is a separate request; check current options).

### 3.3 Savings Plans recommendations, coverage and utilization

```bash
aws ce get-savings-plans-purchase-recommendation \
  --savings-plans-type COMPUTE_SP \
  --term-in-years ONE_YEAR \
  --payment-option NO_UPFRONT \
  --lookback-period-in-days THIRTY_DAYS \
  --query 'SavingsPlansPurchaseRecommendation.SavingsPlansPurchaseRecommendationSummary'

aws ce get-savings-plans-coverage \
  --time-period Start=2026-11-01,End=2026-12-01 --granularity MONTHLY

aws ce get-savings-plans-utilization \
  --time-period Start=2026-11-01,End=2026-12-01 --granularity MONTHLY
```

- `--savings-plans-type`: `COMPUTE_SP`, `EC2_INSTANCE_SP`, `SAGEMAKER_SP` (check the CLI help for newer types).
- `--lookback-period-in-days`: `SEVEN_DAYS`, `THIRTY_DAYS`, `SIXTY_DAYS`. A longer lookback smooths spikes.
- Recommendations assume the lookback is representative. Treat them as an upper bound if you plan rightsizing.

RI recommendations for databases:

```bash
aws ce get-reservation-purchase-recommendation \
  --service "Amazon Relational Database Service" \
  --term-in-years ONE_YEAR --payment-option NO_UPFRONT \
  --lookback-period-in-days THIRTY_DAYS
```

### 3.4 Compute Optimizer

```bash
aws compute-optimizer update-enrollment-status --status Active --include-member-accounts
aws compute-optimizer get-enrollment-status

aws compute-optimizer get-ec2-instance-recommendations \
  --query 'instanceRecommendations[].{Id:instanceArn,Finding:finding,Current:currentInstanceType,Top:recommendationOptions[0].instanceType}' \
  --output table
```

- `--include-member-accounts`: from the management (or delegated admin) account, enrolls the whole organization.
- Findings: `Overprovisioned`, `Underprovisioned`, `Optimized`. Recommendations need enough history (roughly 30 hours minimum; more is better).

### 3.5 Spot price history

```bash
aws ec2 describe-spot-price-history \
  --instance-types m7g.large m6g.large c7g.large \
  --product-descriptions "Linux/UNIX" \
  --start-time $(date -u -d '-1 day' +%Y-%m-%dT%H:%M:%SZ) \
  --query 'SpotPriceHistory[].[AvailabilityZone,InstanceType,SpotPrice]' --output table
```

Price history alone is not interruption risk; the Spot placement score (`aws ec2 get-spot-placement-scores`) and Spot Instance Advisor give that view.

### 3.6 Budgets

`budget.json`:

```json
{
  "BudgetName": "team-checkout-monthly",
  "BudgetLimit": { "Amount": "5000", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST",
  "CostFilters": { "TagKeyValue": ["user:team$checkout"] }
}
```

`notifications.json`:

```json
[
  {
    "Notification": { "NotificationType": "FORECASTED", "ComparisonOperator": "GREATER_THAN", "Threshold": 100, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "checkout-leads@example.com" } ]
  },
  {
    "Notification": { "NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN", "Threshold": 80, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "checkout-leads@example.com" } ]
  }
]
```

```bash
aws budgets create-budget \
  --account-id 111122223333 \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

- `CostFilters.TagKeyValue`: format `user:<key>$<value>` for user-defined tags.
- `FORECASTED` alerts fire before the money is spent; prefer them for planning.

### 3.7 Cost Anomaly Detection

```bash
MON=$(aws ce create-anomaly-monitor --anomaly-monitor '{
  "MonitorName": "all-services",
  "MonitorType": "DIMENSIONAL",
  "MonitorDimension": "SERVICE"
}' --query MonitorArn --output text)

aws ce create-anomaly-subscription --anomaly-subscription "{
  \"SubscriptionName\": \"daily-over-100\",
  \"MonitorArnList\": [\"$MON\"],
  \"Subscribers\": [{\"Type\": \"EMAIL\", \"Address\": \"finops@example.com\"}],
  \"Frequency\": \"DAILY\",
  \"ThresholdExpression\": {\"Dimensions\": {\"Key\": \"ANOMALY_TOTAL_IMPACT_ABSOLUTE\",
     \"Values\": [\"100\"], \"MatchOptions\": [\"GREATER_THAN_OR_EQUAL\"]}}
}"

aws ce get-anomalies --date-interval StartDate=2026-11-01,EndDate=2026-12-10
```

- `MonitorType DIMENSIONAL` with `SERVICE`: one model per service. `CUSTOM` monitors use an expression (linked accounts, tags, cost categories).
- `ThresholdExpression`: alert only for anomalies with total impact of at least $100. Percentage-based keys also exist.
- `Frequency`: `DAILY` or `WEEKLY` email summaries, or `IMMEDIATE` (requires an SNS subscriber).

### 3.8 CUR 2.0 export and an Athena query

Create the export (management account; the bucket needs a policy allowing `billingreports.amazonaws.com` and `bcm-data-exports.amazonaws.com` to write; see the Data Exports docs):

```bash
aws bcm-data-exports create-export --export '{
  "Name": "cur2-daily",
  "DataQuery": {
    "QueryStatement": "SELECT line_item_usage_account_id, line_item_product_code, line_item_usage_type, line_item_line_item_type, line_item_unblended_cost, line_item_net_unblended_cost, savings_plan_savings_plan_effective_cost, reservation_effective_cost, line_item_resource_id, resource_tags, line_item_usage_start_date FROM COST_AND_USAGE_REPORT",
    "TableConfigurations": { "COST_AND_USAGE_REPORT": {
      "TIME_GRANULARITY": "DAILY", "INCLUDE_RESOURCES": "TRUE",
      "INCLUDE_SPLIT_COST_ALLOCATION_DATA": "FALSE", "INCLUDE_MANUAL_DISCOUNT_COMPATIBILITY": "FALSE" } }
  },
  "DestinationConfigurations": { "S3Destination": {
    "S3Bucket": "parcelpoint-cur-111122223333", "S3Prefix": "cur2", "S3Region": "us-east-1",
    "S3OutputConfigurations": { "OutputType": "CUSTOM", "Format": "PARQUET", "Compression": "PARQUET", "Overwrite": "OVERWRITE_REPORT" } } },
  "RefreshCadence": { "Frequency": "SYNCHRONOUS" }
}'
```

Once a Glue table exists over the export (create it with a crawler or DDL), an amortized-cost-by-team query looks like:

```sql
SELECT resource_tags['user_team'] AS team,
       round(sum(CASE
         WHEN line_item_line_item_type = 'SavingsPlanCoveredUsage' THEN savings_plan_savings_plan_effective_cost
         WHEN line_item_line_item_type = 'DiscountedUsage' THEN reservation_effective_cost
         WHEN line_item_line_item_type IN ('SavingsPlanRecurringFee','SavingsPlanNegation','RIFee') THEN 0
         ELSE line_item_unblended_cost END), 2) AS amortized_cost
FROM cur2.cur2_daily
WHERE billing_period = '2026-11'
GROUP BY 1
ORDER BY 2 DESC;
```

The amortization logic above is simplified; AWS publishes reference CUR queries (the "CUR Query Library") that handle every line item type. Partition column names depend on how the table was created; check yours.

### 3.9 Command reference

| Command | Purpose |
|---|---|
| `aws ce get-cost-and-usage` | Cost by dimension, tag, cost category |
| `aws ce update-cost-allocation-tags-status` | Activate tags for billing |
| `aws ce get-savings-plans-purchase-recommendation` | SP sizing |
| `aws ce get-savings-plans-coverage` / `-utilization` | Commitment KPIs |
| `aws ce get-reservation-purchase-recommendation` | RI sizing (RDS, ElastiCache...) |
| `aws compute-optimizer update-enrollment-status` | Enable rightsizing org-wide |
| `aws compute-optimizer get-ec2-instance-recommendations` | Rightsizing findings |
| `aws ec2 describe-spot-price-history` | Spot price trends |
| `aws budgets create-budget` | Budgets with alerts |
| `aws ce create-anomaly-monitor` / `create-anomaly-subscription` | Anomaly detection |
| `aws bcm-data-exports create-export` | CUR 2.0 export to S3 |

---

## 4. Hands-on lab

**Goal:** build a minimal FinOps "inform" setup in your own account: tags activated, a tag-scoped budget, an anomaly monitor, and commitment and rightsizing insights. Cost: budgets (first ones free; check current terms), a handful of Cost Explorer API requests (cents). No resources that bill hourly.

1. **Check what you already spend** by service for last month (3.1). Note the top three services.
2. **Tag something:** tag an existing resource (or create a free S3 bucket) with `team=lab`:

   ```bash
   aws s3 mb s3://finops-lab-111122223333
   aws s3api put-bucket-tagging --bucket finops-lab-111122223333 \
     --tagging 'TagSet=[{Key=team,Value=lab},{Key=env,Value=sandbox}]'
   ```

3. **Activate the tags** (3.2). If they are not listed yet, come back the next day; tags appear after first use.
4. **Create a tag-scoped budget:** copy `budget.json` from 3.6, set `BudgetName` to `lab-monthly`, `Amount` to `5` and the filter to `user:team$lab`, use your own email in `notifications.json`, then run `create-budget`. Verify:

   ```bash
   aws budgets describe-budgets --account-id 111122223333 --query 'Budgets[].BudgetName'
   ```

5. **Create the anomaly monitor and subscription** exactly as in 3.7 (keep the names; use your own email). Keep the `MON` variable in your shell for cleanup.
6. **Get a Savings Plans recommendation** (3.3). If you have no steady compute, the recommendation will be empty: write one sentence on why that is the correct answer.
7. **Enroll in Compute Optimizer** (3.4, without `--include-member-accounts` if you are not in the management account). Recommendations take time to appear; check back later.
8. **Write a one-page FinOps plan** for a fictional company: three mandatory tags with allowed values, how each is enforced, the unit metric, a commitment policy (target coverage, tranche cadence, SP type) and the showback cadence.

## 5. Cleanup

```bash
aws budgets delete-budget --account-id 111122223333 --budget-name lab-monthly

SUB=$(aws ce get-anomaly-subscriptions --query 'AnomalySubscriptions[?SubscriptionName==`daily-over-100`].SubscriptionArn' --output text)
aws ce delete-anomaly-subscription --subscription-arn "$SUB"
aws ce delete-anomaly-monitor --monitor-arn "$MON"

aws s3 rb s3://finops-lab-111122223333 --force

# Optional: deactivate the lab tags
aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status TagKey=team,Status=Inactive TagKey=env,Status=Inactive

# Optional: opt out of Compute Optimizer (it is free; leaving it on is fine)
# aws compute-optimizer update-enrollment-status --status Inactive
```

If `MON` is no longer set, find the monitor with `aws ce get-anomaly-monitors`. If you created a CUR 2.0 export, delete it with `aws bcm-data-exports delete-export --export-arn <arn>` and empty its bucket, or it keeps writing data daily.

## 6. Common mistakes

- **Buying commitments before rightsizing,** locking in waste for 1-3 years.
- **One large commitment purchase** that expires on a single date.
- **Showing teams unblended cost,** so the account that bought the Savings Plan looks expensive and everyone else looks cheap.
- **Too many mandatory tags** with free-text values.
- **Enforcing tags with an SCP without testing,** breaking pipelines and services that do not support tag-on-create.
- **Ignoring data transfer and NAT processing** in design reviews.
- **Budget actions on production** that stop instances.
- **Treating FinOps as finance's job.** Engineers make the spending decisions.
- **Optimizing total spend instead of unit cost,** penalizing teams whose product is growing.

## 7. Review questions

1. Name the three FinOps phases and one AWS tool for each.
2. Why should usage optimization precede rate optimization?
3. *Scenario:* A company runs EC2 today but plans to move half its workloads to Fargate and Graviton over the next year. Which commitment type preserves the discount through that change?
4. *Scenario:* Teams complain their showback reports are wrong: one shared-services account shows a huge cost spike every January while product accounts look cheap. What is likely happening and how do you fix it?
5. *Scenario:* A VPC's NAT Gateway bill exceeds its EC2 bill. Instances mainly read and write S3 and pull container images. What do you change?
6. What is the difference between showback and chargeback, and what must be true before chargeback?
7. What do coverage and utilization measure for Savings Plans, and which failure does each reveal?
8. How do you prevent resources from being created without a `team` tag, and what is the risk of the strongest option?

<details>
<summary>Answers</summary>

1. Inform (Cost Explorer, CUR 2.0/Data Exports, cost allocation tags), Optimize (Savings Plans, Compute Optimizer, Spot), Operate (tag policies/SCPs, Budgets, Cost Anomaly Detection).
2. Commitments are sized on current usage. If you commit first and then rightsize, the commitment is underutilized and you pay for capacity you no longer use for the rest of the term.
3. Compute Savings Plans, which apply across instance families, regions, OS, and to Fargate and Lambda.
4. An all-upfront commitment purchased in the shared account is being reported as unblended cost on the purchase date. Report amortized cost so the fee is spread over the term and applied to the accounts whose usage it covers.
5. Add an S3 gateway endpoint (free) so S3 traffic bypasses NAT; use ECR interface endpoints (plus the S3 gateway endpoint for image layers) or a pull-through cache; review other high-volume destinations.
6. Showback reports costs without moving money; chargeback bills them to team budgets. Chargeback needs accurate, trusted allocation (high tag/account coverage) and agreed rules for shared and untaggable costs.
7. Coverage: share of eligible usage covered by commitments; low coverage means overpaying On-Demand rates. Utilization: share of the commitment actually used; low utilization means over-commitment (waste).
8. IaC default tags, tag policies, and an SCP denying create actions when `aws:RequestTag/team` is null. The SCP is strongest but can break services or automation that do not support tagging on create, so it must be scoped to specific actions and rolled out carefully.

</details>

## Key takeaways

- Cost is an architecture property; FinOps is the operating model (inform, optimize, operate) that makes engineers own it.
- Unit economics, not total spend, tell you whether cost is healthy.
- Allocation starts with accounts, then a small enforced set of tags, then Cost Categories; measure tag coverage.
- CUR 2.0 via Data Exports plus Athena is the source of truth for detailed analysis; report amortized cost.
- Optimize usage first, then commit in tranches, preferring Compute Savings Plans; track coverage and utilization.
- Budgets and anomaly detection at organization level turn cost surprises from month-end news into next-day alerts.

**Previous:** [Chapter 07 · Data Platforms: Data Lake, Glue, Athena, Kinesis](07-data-platforms.md) · **Next:** [Chapter 09 · Quotas, Limits and Scaling at Scale](09-quotas-limits-and-scaling.md)
