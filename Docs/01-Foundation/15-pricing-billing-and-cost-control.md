# Chapter 15 · Pricing, Billing and Cost Control

> **Level:** Foundation · **Time:** ~2 hours · **Prerequisites:** Chapters 03, 07, 10 and 14
> **Exam relevance:** Cloud Practitioner, Domain 4 (Billing, Pricing and Support), about 12% of the exam

## Learning objectives

By the end of this chapter you can:

- Explain the three fundamental cost drivers: compute, storage and data transfer.
- Spot the data transfer charges that surprise most new AWS users.
- Describe the AWS Free Tier and its different offer types.
- Use the Pricing Calculator, Cost Explorer and AWS Budgets, and know what each is for.
- Activate cost allocation tags and set up Cost Anomaly Detection.
- Explain what Trusted Advisor does and compare the AWS Support plans.
- Run a script that finds forgotten resources in every region.

---

## 1. Theory

### 1.1 How AWS pricing works

AWS pricing follows three principles:

1. **Pay as you go:** no up-front commitment, no termination fees.
2. **Pay less when you commit:** Savings Plans and Reserved Instances trade a 1- or 3-year commitment for discounts of up to ~72%.
3. **Pay less per unit as you use more:** tiered pricing (S3 storage and data transfer get cheaper per GB at higher volumes).

Almost every bill comes down to three things:

| Driver | Billed by | Examples |
|---|---|---|
| **Compute** | Time (per second, per hour) or per request/duration | EC2 per second (Linux, 60-second minimum), RDS per hour, Lambda per request and per GB-second |
| **Storage** | GB-month, plus requests | S3 Standard ~$0.023/GB-month, EBS gp3 ~$0.08/GB-month, snapshots ~$0.05/GB-month |
| **Data transfer** | GB moved, depending on where to | Out to the internet, between regions, between AZs |

Prices differ **by region**: the same `t3.micro` costs more in São Paulo than in `us-east-1`. Prices in this chapter are approximate `us-east-1` on-demand list prices; always check the pricing pages for current figures.

### 1.2 EC2 purchase options (recap)

| Option | Discount vs on-demand | Commitment | Best for |
|---|---|---|---|
| **On-Demand** | 0% | None | Short, unpredictable, new workloads |
| **Savings Plans** | Up to ~72% | $/hour for 1 or 3 years | Steady baseline usage; flexible across instance families (Compute Savings Plans) |
| **Reserved Instances** | Up to ~72% | Specific instance type/region for 1 or 3 years | Steady, predictable, unchanging workloads (also RDS) |
| **Spot Instances** | Up to ~90% | None, but AWS can reclaim with a 2-minute warning | Batch jobs, CI, fault-tolerant workloads |
| **Dedicated Hosts** | Pricier | Optional | Licensing tied to physical cores, compliance |

Deeper optimization (rightsizing, commitment strategy, FinOps) is Senior level, Chapter 08.

### 1.3 Data transfer: the hidden part of the bill

```
                       Internet
                   ▲ $0.09/GB    │ free
                   │ (first 100  │ inbound
                   │  GB/month   ▼ is free)
 ┌─────────────────────── us-east-1 ────────────────────────┐
 │  ┌──── AZ a ────┐  $0.01/GB each way ┌──── AZ b ────┐     │
 │  │  EC2  ◄──────┼────────────────────┼──► RDS       │     │
 │  │   │ free     │                    │              │     │
 │  │   ▼ (same AZ,│                    └──────────────┘     │
 │  │  EC2 private │                                         │
 │  │      IP)     │      EC2 ──► S3 same region: free       │
 │  └──────────────┘      EC2 ──► NAT gateway: $0.045/GB     │
 └────────────────────────────┬──────────────────────────────┘
                              │ ~$0.02/GB
                              ▼
                         us-west-2
```

| Path | Approximate cost |
|---|---|
| Internet → AWS (inbound) | **Free** |
| AWS → internet (outbound) | First **100 GB/month free** (across all services), then ~$0.09/GB, cheaper at higher tiers |
| Between AZs in the same region | ~$0.01/GB **in each direction** |
| Same AZ, using private IPs | Free |
| Between regions | ~$0.02/GB (varies by region pair) |
| EC2 → S3 or DynamoDB in the same region | Free |
| Through a NAT gateway | $0.045/GB processed, on top of $0.045/hour for the gateway |
| CloudFront → internet | Own pricing, first 1 TB/month free |

**Common gotchas:**

- **NAT gateway processing.** Private instances downloading large files from S3 through a NAT gateway pay $0.045/GB. A free **S3 gateway endpoint** removes that (Associate level, Chapter 02).
- **Chatty cross-AZ traffic.** An app server in AZ a talking to a database in AZ b pays both directions on every query result.
- **Using public IPs between instances.** Traffic between instances via public or Elastic IPs is billed as if it left the AZ, even in the same AZ.
- **Public IPv4 addresses.** $0.005/hour each (~$3.60/month), attached or idle.
- **Cross-region replication and backups.** Every GB copied is billed as inter-region transfer.

### 1.4 The AWS Free Tier

AWS changed the Free Tier on **15 July 2025**. Which rules apply depends on when your account was created.

**Accounts created on or after 15 July 2025:**

- At sign-up you choose a **Free plan** or a **Paid plan**.
- You get **$100 in credits** at sign-up and can earn up to **$100 more** by completing onboarding activities (launching an EC2 instance, setting up a budget, and so on).
- The Free plan lasts **6 months** or until credits run out, whichever comes first. Some expensive services aren't available on it. At the end you must upgrade to a Paid plan or the account is closed (with a grace period to recover data).
- Credits apply to most usage; **always free** offers continue on top of them.

**Accounts created before 15 July 2025** keep the legacy model until their 12-month period ends.

| Offer type | Meaning | Examples |
|---|---|---|
| **Always free** | Never expires, for every account | Lambda 1M requests/month; DynamoDB 25 GB; CloudWatch 10 custom metrics and 10 alarms; SNS 1,000 emails; Cost Anomaly Detection; Budgets (no actions) |
| **12 months free** (legacy accounts) | Free up to a limit for 12 months from sign-up | EC2 750 hours/month of `t2.micro`/`t3.micro`; RDS 750 hours of `db.t3`/`db.t4g.micro`; S3 5 GB; EBS 30 GB |
| **Short-term trials** | Free for a period after you first use the service | Secrets Manager 30 days; GuardDuty 30 days; Inspector 15 days |

The Free Tier is **per account, not per resource**: two `t3.micro` instances running all month use 1,500 hours against a 750-hour allowance. Usage beyond the allowance is billed at normal rates.

### 1.5 Tools for planning, watching and controlling cost

| Tool | Question it answers | Cost |
|---|---|---|
| **AWS Pricing Calculator** (`calculator.aws`) | "What *will* this cost?" before you build | Free |
| **Billing and Cost Management console / Bills** | "What *did* I pay, line by line?" | Free |
| **Cost Explorer** | "Where is my money going, and what's the trend?" Graphs by service, region, tag, with a 12-month forecast | Console free; **API calls $0.01 each** |
| **AWS Budgets** | "Tell me *before* I overspend." Alerts on actual or forecasted cost, usage, RI/Savings Plans coverage | Budgets free; the first 2 action-enabled budgets free, then $0.10/day each |
| **Cost Anomaly Detection** | "Tell me when spending is *unusual*." Machine-learning on spend patterns | Free |
| **Cost and Usage Report (CUR / Data Exports)** | "Give me every line item to analyze myself." Delivered to S3 | S3 storage only |
| **Trusted Advisor** | "What am I doing wrong?" Cost, security, fault tolerance, performance, service limits checks | Core checks free; full checks with Business support or higher |
| **Compute Optimizer** | "Is this instance the right size?" | Free (basic) |

#### Pricing Calculator

Build an estimate by adding services (e.g. 2 × `t3.small` Linux, 50 GB gp3, 100 GB/month internet transfer), group them, then export or share a link. Use it for proposals and for comparing regions or purchase options. It estimates; it doesn't watch your real spending.

#### Cost Explorer

Enable it once in the Billing console (data takes up to 24 hours to appear). It shows up to 13 months of history plus a forecast. Filter and group by service, linked account, region, usage type or **cost allocation tag**. Typical views: "monthly cost by service", "daily cost for EC2 last 30 days", "cost by `Project` tag".

#### AWS Budgets

A budget has an amount, a period (monthly, quarterly, annually) and up to 5 notifications per budget, each with:

- **Type:** `ACTUAL` (you already spent it) or `FORECASTED` (you're on track to spend it).
- **Threshold:** e.g. 80% of the budget.
- **Subscribers:** email addresses and/or an SNS topic.

**Budget actions** can go further: apply an IAM policy or SCP that blocks launching resources, or stop specific EC2/RDS instances when a threshold is crossed.

Budgets are checked up to three times a day, so they are an early warning, not a real-time circuit breaker.

### 1.6 Cost allocation tags

Tags (`Key=Value`, Chapter 04) let you split the bill by project, team or environment.

- **User-defined tags** such as `Project`, `Team`, `Environment` must be **activated** as cost allocation tags in the Billing console (or via the API) before they appear in Cost Explorer and reports.
- **AWS-generated tags** such as `aws:createdBy` can also be activated.
- Activation can take up to 24 hours and is **not retroactive**: costs are tagged from activation onward.
- Only the management (payer) account can activate tags in an AWS Organization.
- Untagged resources show up as "No tag". A tagging policy, enforced with tag policies or IaC (Professional and Senior levels), keeps that bucket small.

### 1.7 Cost Anomaly Detection

You create a **monitor** (what to watch) and a **subscription** (who to tell, and when):

| Monitor type | Watches |
|---|---|
| **AWS services** (`DIMENSIONAL`, `SERVICE`) | Each service separately; one per account. New accounts often get this one created automatically. |
| **Linked account**, **cost category**, **cost allocation tag** (`CUSTOM`) | Specific accounts, categories or tag values |

Subscriptions send individual alerts (to SNS, immediately) or daily/weekly summaries (to email), filtered by impact, e.g. "only anomalies with total impact ≥ $20". Detection typically runs about three times a day.

Budgets catch "we crossed a fixed line". Anomaly Detection catches "this is weird for us", for example a forgotten load test that doubles Lambda spend while still staying under budget.

### 1.8 Trusted Advisor

Trusted Advisor inspects your account against best practices in five categories: **cost optimization, performance, security, fault tolerance, service limits** (plus operational excellence).

| Support plan | Trusted Advisor access |
|---|---|
| Basic, Developer | Core checks: service limits, S3 bucket permissions, security groups with unrestricted ports, IAM use, root MFA, public EBS/RDS snapshots |
| Business and above | All checks, including cost checks such as idle load balancers, underutilized EC2 instances, unassociated Elastic IPs; API access |

### 1.9 AWS Support plans

| Plan | Price (approx.) | Technical support | Fastest response | Notable extras |
|---|---|---|---|---|
| **Basic** | Free | None (account and billing only) | n/a | Docs, re:Post, Health Dashboard, core Trusted Advisor |
| **Developer** | From $29/month or 3% of spend | Business-hours email, one contact | < 12 business hours (system impaired) | General guidance |
| **Business** | From $100/month or a % of spend | 24/7 phone, chat, email, unlimited contacts | < 1 hour (production down) | Full Trusted Advisor, AWS Health API |
| **Enterprise On-Ramp** | From $5,500/month | 24/7 | < 30 minutes (business-critical down) | Pool of Technical Account Managers |
| **Enterprise** | From $15,000/month | 24/7 | < 15 minutes (business-critical down) | Designated TAM, Concierge billing support, Infrastructure Event Management |

AWS revises plan names and prices from time to time; check the AWS Support plans page for current details. For the Cloud Practitioner exam, remember: **Basic has no technical support, Business is the cheapest plan with 24/7 phone support and full Trusted Advisor, and only Enterprise plans include a TAM.**

### 1.10 Where surprise bills come from

| Culprit | Why it's missed |
|---|---|
| Resources in **another region** | The console only shows the current region |
| **NAT gateways** | ~$33/month each, plus data processing, even with no traffic |
| **Unattached EBS volumes** and **old snapshots** | Survive instance termination (unless delete-on-termination) |
| **Idle Elastic IPs / public IPv4** | Billed hourly |
| **Stopped RDS instances** | Restart automatically after 7 days; storage always billed |
| **Load balancers** | ~$16+/month each, even with no targets |
| **CloudWatch Logs with no retention** | Grow forever |
| **Leaked access keys** | Attackers launch crypto miners in every region |

The defence is layered: a budget alert (catch it fast), anomaly detection (catch the unusual), tags (know who owns it), and a regular sweep of all regions (find what you forgot).

---

## 2. Real-world scenario

### "BrightPixel Studio" and the $4,700 surprise

**The company:** BrightPixel is an 8-person design agency. It uses AWS for client staging sites and a render farm experiment. The usual bill is about $350 a month.

**The problem:** the March bill was **$4,710**. Breakdown, once someone looked:

| Item | Cost | Cause |
|---|---|---|
| 6 × `g5.xlarge` in `eu-west-1` | $3,620 | Render experiment "finished" in January; instances never stopped. Nobody looks at Ireland. |
| NAT gateway processing | $410 | Staging servers pulling 9 TB of assets from S3 through a NAT gateway |
| Data transfer out | $280 | Uncompressed 40 MB hero videos on a client site, served directly from EC2 |
| 1.8 TB of EBS snapshots | $90 | Daily snapshots, never deleted |
| Normal usage | $310 | |

**The solution:**

| Action | Tool |
|---|---|
| Monthly budget of $500, alerts at 80% actual and 100% forecasted, to the founders and an SNS topic | AWS Budgets |
| AWS services anomaly monitor, daily email for anomalies ≥ $25 | Cost Anomaly Detection |
| Mandatory `Project` and `Owner` tags, activated as cost allocation tags | Cost allocation tags, Cost Explorer |
| Weekly all-regions sweep script in CI that posts leftovers to Slack | CLI script (section 3.7) |
| S3 gateway endpoint; videos moved to S3 + CloudFront | Architecture fix |
| Snapshot retention of 14 days | Data Lifecycle Manager |

**Outcome:** April's bill was $360. In May the anomaly monitor flagged a $40/day Lambda spike (a retry loop) within a day, which a monthly invoice would have shown four weeks later.

**Lesson:** nobody watches cost unless something tells them to. Set a budget alert on day one; it takes five minutes.

---

## 3. Commands

Billing and cost APIs are global but are called through `us-east-1`. Cost Explorer API calls cost **$0.01 each**, so don't put them in tight loops.

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

### 3.1 Look up a price with the Price List API

```bash
aws pricing get-products --region us-east-1 --service-code AmazonEC2 \
  --filters \
    Type=TERM_MATCH,Field=instanceType,Value=t3.micro \
    Type=TERM_MATCH,Field=regionCode,Value=us-east-1 \
    Type=TERM_MATCH,Field=operatingSystem,Value=Linux \
    Type=TERM_MATCH,Field=tenancy,Value=Shared \
    Type=TERM_MATCH,Field=preInstalledSw,Value=NA \
    Type=TERM_MATCH,Field=capacitystatus,Value=Used \
  --max-results 1 --query "PriceList[0]" --output text \
  | jq -r '.terms.OnDemand[].priceDimensions[] | "\(.pricePerUnit.USD) USD per \(.unit)"'
```

- `--service-code`: e.g. `AmazonEC2`, `AmazonS3`, `AmazonRDS` (`aws pricing describe-services` lists them).
- `--filters Type=TERM_MATCH,Field=...,Value=...`: narrow to one product.
- Each result is a JSON string; `jq` pulls out the on-demand price.

### 3.2 Cost Explorer: where is the money going?

```bash
aws ce get-cost-and-usage \
  --time-period Start=$(date +%Y-%m-01),End=$(date -d tomorrow +%Y-%m-%d) \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --query "ResultsByTime[0].Groups[].[Keys[0],Metrics.UnblendedCost.Amount]" \
  --output table
```

- `--time-period`: `End` is exclusive.
- `--granularity`: `DAILY`, `MONTHLY` or `HOURLY` (hourly needs opt-in).
- `--group-by Type=DIMENSION,Key=SERVICE`: also `REGION`, `USAGE_TYPE`, `LINKED_ACCOUNT`; or `Type=TAG,Key=Project`.

**Cost by region** (finds resources in forgotten regions):

```bash
aws ce get-cost-and-usage \
  --time-period Start=$(date +%Y-%m-01),End=$(date -d tomorrow +%Y-%m-%d) \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=REGION --output table
```

**Forecast for the rest of the month:**

```bash
aws ce get-cost-forecast \
  --time-period Start=$(date -d tomorrow +%Y-%m-%d),End=$(date -d "$(date +%Y-%m-01) +1 month" +%Y-%m-%d) \
  --metric UNBLENDED_COST --granularity MONTHLY
```

Note the forecast fails on the last day of a month (start and end would be equal) and needs some cost history; new accounts may get a "not enough data" error.

### 3.3 Free Tier usage

```bash
aws freetier get-free-tier-usage \
  --query "freeTierUsages[].[service,description,actualUsageAmount,limit]" --output table
```

Shows how much of each Free Tier allowance you've used this month (available to accounts with Free Tier offers).

### 3.4 AWS Budgets

```bash
cat > budget.json <<'EOF'
{
  "BudgetName": "monthly-10-usd",
  "BudgetLimit": { "Amount": "10", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
EOF

cat > notifications.json <<'EOF'
[
  {
    "Notification": { "NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN",
                      "Threshold": 80, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "you@example.com" } ]
  },
  {
    "Notification": { "NotificationType": "FORECASTED", "ComparisonOperator": "GREATER_THAN",
                      "Threshold": 100, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "you@example.com" } ]
  }
]
EOF

aws budgets create-budget --account-id $ACCOUNT_ID \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

- `--account-id`: required by every Budgets command.
- `BudgetType`: `COST`, `USAGE`, `RI_UTILIZATION`, `RI_COVERAGE`, `SAVINGS_PLANS_UTILIZATION`, `SAVINGS_PLANS_COVERAGE`.
- `NotificationType`: `ACTUAL` or `FORECASTED`; `Threshold` 80 with `PERCENTAGE` means 80% of the limit ($8).

```bash
aws budgets describe-budgets --account-id $ACCOUNT_ID \
  --query "Budgets[].{Name:BudgetName,Limit:BudgetLimit.Amount,Actual:CalculatedSpend.ActualSpend.Amount,Forecast:CalculatedSpend.ForecastedSpend.Amount}" \
  --output table
```

### 3.5 Cost allocation tags

```bash
aws ce list-cost-allocation-tags --status Inactive \
  --query "CostAllocationTags[].[TagKey,Type,Status]" --output table

aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status TagKey=Project,Status=Active
```

- A tag key only appears in this list after it has been applied to at least one billed resource (it can take up to 24 hours).

### 3.6 Cost Anomaly Detection

**Check for an existing monitor first** (only one AWS services monitor is allowed per account):

```bash
aws ce get-anomaly-monitors \
  --query "AnomalyMonitors[].[MonitorName,MonitorType,MonitorArn]" --output table
```

If none exists, create one:

```bash
MONITOR_ARN=$(aws ce create-anomaly-monitor \
  --anomaly-monitor '{"MonitorName":"all-services","MonitorType":"DIMENSIONAL","MonitorDimension":"SERVICE"}' \
  --query MonitorArn --output text)
```

Otherwise set `MONITOR_ARN` to the existing ARN. Then subscribe:

```bash
cat > anomaly-sub.json <<EOF
{
  "SubscriptionName": "daily-anomalies",
  "MonitorArnList": ["$MONITOR_ARN"],
  "Subscribers": [ { "Type": "EMAIL", "Address": "you@example.com" } ],
  "Frequency": "DAILY",
  "ThresholdExpression": {
    "Dimensions": { "Key": "ANOMALY_TOTAL_IMPACT_ABSOLUTE",
                    "Values": ["10"], "MatchOptions": ["GREATER_THAN_OR_EQUAL"] }
  }
}
EOF
SUB_ARN=$(aws ce create-anomaly-subscription --anomaly-subscription file://anomaly-sub.json \
  --query SubscriptionArn --output text)
```

- `Frequency`: `DAILY` or `WEEKLY` for email; `IMMEDIATE` requires an SNS subscriber.
- `ThresholdExpression`: alert only when the anomaly's total impact is at least $10.

```bash
aws ce get-anomalies \
  --date-interval StartDate=$(date -d '-30 days' +%Y-%m-%d),EndDate=$(date +%Y-%m-%d) \
  --query "Anomalies[].{Start:AnomalyStartDate,Impact:Impact.TotalImpact,Service:RootCauses[0].Service}"
```

### 3.7 Find forgotten resources in every region

Save as `find-leftovers.sh` and run with `bash find-leftovers.sh`. It only reads; it deletes nothing.

```bash
#!/usr/bin/env bash
# List common billable resources in every enabled region.
set -uo pipefail

for region in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
  echo "=== $region ==="

  aws ec2 describe-instances --region "$region" \
    --filters Name=instance-state-name,Values=pending,running,stopping,stopped \
    --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name]" --output text \
    | sed 's/^/  EC2 instance: /'

  aws ec2 describe-volumes --region "$region" --filters Name=status,Values=available \
    --query "Volumes[].[VolumeId,Size]" --output text | sed 's/^/  Unattached EBS (GiB): /'

  aws ec2 describe-snapshots --region "$region" --owner-ids self \
    --query "Snapshots[].[SnapshotId,VolumeSize,StartTime]" --output text | sed 's/^/  EBS snapshot: /'

  aws ec2 describe-addresses --region "$region" \
    --query "Addresses[].[PublicIp,AssociationId || 'UNATTACHED']" --output text | sed 's/^/  Elastic IP: /'

  aws ec2 describe-nat-gateways --region "$region" --filter Name=state,Values=available \
    --query "NatGateways[].NatGatewayId" --output text | tr '\t' '\n' | sed '/^$/d; s/^/  NAT gateway: /'

  aws elbv2 describe-load-balancers --region "$region" \
    --query "LoadBalancers[].[LoadBalancerName,Type]" --output text | sed 's/^/  Load balancer: /'

  aws rds describe-db-instances --region "$region" \
    --query "DBInstances[].[DBInstanceIdentifier,DBInstanceClass,DBInstanceStatus]" --output text \
    | sed 's/^/  RDS instance: /'

  aws rds describe-db-snapshots --region "$region" --snapshot-type manual \
    --query "DBSnapshots[].DBSnapshotIdentifier" --output text | tr '\t' '\n' | sed '/^$/d; s/^/  RDS snapshot: /'
done

echo "=== S3 buckets (global) ==="
aws s3api list-buckets --query "Buckets[].Name" --output text | tr '\t' '\n' | sed 's/^/  /'
```

- `aws ec2 describe-regions`: returns only the regions enabled for your account.
- `--region "$region"`: overrides the default region for each call.
- `--owner-ids self`: without it, `describe-snapshots` lists every public snapshot in AWS.
- `sed 's/^/  .../'`: prefixes each line so the output is readable; empty sections print nothing.

```
=== us-east-1 ===
  EC2 instance: i-0abc1234567890def  t3.micro  stopped
  Unattached EBS (GiB): vol-0123456789abcdef0  8
=== eu-west-1 ===
  EC2 instance: i-0fed0987654321cba  g5.xlarge running
...
```

### 3.8 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws pricing get-products` | Look up list prices |
| `aws ce get-cost-and-usage` | Actual cost by service, region, tag ($0.01 per call) |
| `aws ce get-cost-forecast` | Forecast spend |
| `aws freetier get-free-tier-usage` | Free Tier consumption |
| `aws budgets create-budget` / `describe-budgets` / `delete-budget` | Budgets and alerts |
| `aws ce list-cost-allocation-tags` / `update-cost-allocation-tags-status` | Activate tags for billing |
| `aws ce create-anomaly-monitor` / `create-anomaly-subscription` / `get-anomalies` | Anomaly detection |
| `aws ce delete-anomaly-subscription` / `delete-anomaly-monitor` | Remove anomaly detection |
| `aws ec2 describe-regions` + per-region `describe-*` | Sweep for forgotten resources |

---

## 4. Hands-on lab

**Goal:** put permanent cost guardrails on your account and sweep it for leftovers. Everything here is free except a few $0.01 Cost Explorer API calls.

1. In the console, open **Billing and Cost Management → Cost Explorer** and enable it if it isn't already. Open **Billing preferences** and turn on **Free Tier usage alerts**.
2. Open `calculator.aws` and estimate: 1 × `t3.micro` Linux running 24/7, 20 GB gp3, and 10 GB/month data out, in `us-east-1`. Then change the region to `sa-east-1` and note the difference.
3. Run section 3.1 for `t3.micro`, then change `Value=t3.micro` to `t4g.micro`. Which is cheaper?
4. Create the budget in section 3.4 with your email (if you already created one in Chapter 03, create this one as `monthly-10-usd` anyway and compare). Run `describe-budgets`.
5. Run section 3.6. Note whether a monitor already existed.
6. Tag any resource you still have (or create an empty S3 bucket) with `Project=lab15`, wait a day, then run section 3.5 to activate the `Project` key. (You can finish the rest of the lab now and do this tomorrow.)
7. Run section 3.2 by service and by region. Is any cost coming from a region you don't use?
8. Run the script in section 3.7. For every item it finds, decide: still needed (tag it with `Owner`) or delete it using the cleanup commands from the chapter that created it.

## 5. Cleanup

The budget and the anomaly monitor are **meant to stay**; they are free and protect you for the rest of this course. If you really want to remove what this lab created:

```bash
aws budgets delete-budget --account-id $ACCOUNT_ID --budget-name monthly-10-usd
aws ce delete-anomaly-subscription --subscription-arn $SUB_ARN
aws ce delete-anomaly-monitor --monitor-arn $MONITOR_ARN    # only if you created it in this lab
aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status TagKey=Project,Status=Inactive
rm -f budget.json notifications.json anomaly-sub.json
```

Delete any test S3 bucket you created for step 6 with `aws s3 rb s3://<bucket-name> --force`. Keep `find-leftovers.sh`: run it at the end of every level.

## 6. Common mistakes

- **No budget on a new account.** Set one on day one; it's free.
- **Only looking at one region.** Leftovers hide in regions you never select in the console.
- **Assuming the Free Tier covers anything that says "micro".** It's per account and capped (750 hours total), and new accounts use credits that run out.
- **Forgetting data transfer.** NAT gateways, cross-AZ chatter and internet egress add up quietly.
- **Running Cost Explorer API calls in a loop.** Each costs $0.01.
- **Expecting tags to apply retroactively.** Cost allocation tags work from activation onward.
- **Treating budgets as a hard cap.** By default they only alert; spending continues unless you configure budget actions.
- **Buying Business support "for Trusted Advisor".** Fine for production, but run the free core checks and the leftovers script first.

## 7. Review questions

1. Name the three fundamental drivers of AWS cost.
2. Which of these are free: inbound data from the internet, traffic between two AZs, EC2 to S3 in the same region, traffic through a NAT gateway?
3. What is the difference between the Pricing Calculator, Cost Explorer and AWS Budgets?
4. You tagged resources with `Team` last month, but Cost Explorer can't group by it. Why?
5. What does Cost Anomaly Detection catch that a fixed budget might miss?
6. Which is the least expensive support plan that offers 24/7 phone support and the full set of Trusted Advisor checks?
7. Why does the leftovers script loop over regions, and why does it use `--owner-ids self` for snapshots?

<details>
<summary>Answers</summary>

1. Compute, storage and data transfer (outbound).
2. Inbound from the internet and EC2 to S3 in the same region are free. Cross-AZ traffic (~$0.01/GB each way) and NAT gateway processing ($0.045/GB) are billed.
3. The Pricing Calculator estimates future costs before you build. Cost Explorer analyzes actual past costs and forecasts. Budgets alert you (or act) when actual or forecasted costs cross a threshold.
4. The tag must be activated as a cost allocation tag; activation takes up to 24 hours and isn't retroactive.
5. Unusual changes in spending patterns that stay under the budget amount, such as a sudden daily spike in one service.
6. Business.
7. Most resources are regional and the console shows one region at a time, so leftovers hide in other regions. Without `--owner-ids self`, `describe-snapshots` also returns every public snapshot shared by anyone.

</details>

## Key takeaways

- Cost = compute + storage + data transfer; **data out and cross-AZ/NAT traffic** are the usual surprises.
- The Free Tier is per account and limited; new accounts (since July 2025) run on credits and a 6-month free plan.
- Calculator to **plan**, Cost Explorer to **analyze**, Budgets to **alert**, Anomaly Detection to **catch the unusual**.
- Activate cost allocation tags so every dollar has an owner.
- Sweep **all regions** regularly; forgotten resources are the most common source of surprise bills.

**Previous:** [Chapter 14 · Monitoring with CloudWatch and CloudTrail](14-monitoring-cloudwatch-and-cloudtrail.md)
**Next:** [Lab 1 · A Secure Website on EC2 and S3](lab-1-secure-website.md)
