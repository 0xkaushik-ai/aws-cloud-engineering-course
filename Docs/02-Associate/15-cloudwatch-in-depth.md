# Chapter 15 · CloudWatch in Depth: Logs, Dashboards and Alerting

> **Level:** Associate · **Time:** ~3 hours · **Prerequisites:** [Foundation Chapter 14 · Monitoring with CloudWatch and CloudTrail](../01-Foundation/14-monitoring-cloudwatch-and-cloudtrail.md), [Chapter 03 · Elastic Load Balancing](03-elastic-load-balancing.md), [Chapter 04 · Auto Scaling and Launch Templates](04-auto-scaling-and-launch-templates.md), [Chapter 11 · Lambda Fundamentals](11-lambda-fundamentals.md)
> **Exam relevance:** SOA-C02 Domain 1 (Monitoring, Logging and Remediation) is built on this chapter; DVA-C02 Domain 4 (Troubleshooting and Optimization); SAA-C03 design questions on decoupled monitoring and cost

## Learning objectives

By the end of this chapter you can:

- Publish custom metrics, including high-resolution metrics, and explain how dimensions drive cost.
- Combine metrics with metric math, and alarm on a calculated value such as an error rate.
- Query logs with CloudWatch Logs Insights, and turn log lines into metrics with metric filters.
- Stream logs to Lambda, Kinesis or Firehose with subscription filters.
- Control log cost with retention policies and log classes.
- Reduce alarm noise with composite alarms and anomaly detection.
- Build a dashboard from a JSON file with the CLI, so it can live in version control.
- Install and configure the CloudWatch agent for memory, disk and log collection.
- Explain what Synthetics canaries do and when to use one.

---

## 1. Theory

### 1.1 Where Foundation left off

In Foundation Chapter 14 you used CloudWatch for the basics: default EC2 metrics, a CPU alarm that emailed you through SNS, and a glance at log groups. That is enough to know a server is on fire. It is not enough to run a production system, where the questions are sharper:

| Question on call | Foundation answer | Associate answer (this chapter) |
|---|---|---|
| "Is the checkout slow for customers?" | Look at CPU | Custom latency metric, p99, alarm on it |
| "What fraction of requests fail?" | Count errors by hand | Metric math: `100 * errors / requests` |
| "Which customer IDs hit the 500s?" | Scroll through logs | Logs Insights query in seconds |
| "Why did I get 40 pages for one outage?" | Many independent alarms | One composite alarm |
| "Is 2,000 requests a minute normal at 3 a.m. on Sunday?" | Static threshold guess | Anomaly detection band |
| "Why is the log bill $4,000?" | No idea | Retention policies, log classes, stored bytes per group |
| "How much memory is the instance using?" | Not visible | CloudWatch agent |

CloudWatch is really four products sharing a name:

```
 ┌──────────────────────────── Amazon CloudWatch ─────────────────────────────┐
 │                                                                            │
 │  METRICS                LOGS                 ALARMS             DASHBOARDS │
 │  time series of         text/JSON events     state machines      widgets   │
 │  numbers                in log groups        on metrics          over all  │
 │   ▲   ▲                  ▲   │   │             │                 of these  │
 │   │   │ metric filter ───┘   │   └─ subscription filter ─► Lambda/Kinesis/ │
 │   │   └──────────────────────┘                                Firehose     │
 │   │ put-metric-data, agent, EMF                │                           │
 │   │                                            ▼                           │
 │  AWS services publish automatically      SNS, Auto Scaling, EC2 actions,   │
 │  (EC2, ALB, RDS, Lambda, SQS ...)        Systems Manager, Lambda           │
 └────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Metrics: namespaces, dimensions and the cardinality trap

A **metric** is identified by three things: a **namespace** (`AWS/EC2`, `AWS/ApplicationELB`, or your own like `Shop/Checkout`), a **metric name** (`Latency`) and up to 30 **dimensions** (name/value pairs such as `Environment=prod`). Change any one of them and you have a *different* metric.

That matters for cost. Custom metrics are billed per metric per month (prorated by the hour; check current value). Every unique combination of dimension values is a separate metric:

| Dimensions you publish | Distinct values | Metrics billed |
|---|---|---|
| `Environment` | 2 (prod, staging) | 2 |
| `Environment`, `Endpoint` | 2 × 20 | 40 |
| `Environment`, `Endpoint`, `CustomerId` | 2 × 20 × 50,000 | 2,000,000 |

The last row is the classic cardinality mistake. Put **high-cardinality** values (user IDs, request IDs, order IDs) in **logs**, where you can search them, not in **metric dimensions**.

**Statistics.** CloudWatch stores aggregates per period: `SampleCount`, `Sum`, `Average`, `Minimum`, `Maximum`, and percentiles such as `p50`, `p90`, `p99`. For latency, always look at a high percentile. An average of 120 ms can hide 1% of customers waiting 8 seconds.

**Units** (`Milliseconds`, `Count`, `Percent`, `Bytes` ...) are labels; CloudWatch does not convert between them. Publish consistently.

### 1.3 Resolution and retention of metric data

| Resolution | How to get it | Alarm periods allowed |
|---|---|---|
| Standard (60 seconds) | Default for custom metrics; EC2 *detailed* monitoring | 60 s and multiples |
| Basic (5 minutes) | Default EC2 monitoring | 300 s and multiples |
| High resolution (1 second) | `--storage-resolution 1` on `put-metric-data` | 10 s, 30 s, or multiples of 60 s |

CloudWatch keeps data at decreasing granularity as it ages (roll-up):

```
 age:   0 ──── 3 h ──────── 15 days ──────── 63 days ──────── 455 days (15 months)
 kept:  1-second   →   1-minute    →    5-minute     →    1-hour     →  gone
```

High-resolution metrics and high-resolution alarms cost more than standard ones. Use them when seconds matter (a trading API, a game server), not by default.

### 1.4 Getting custom metrics in

Three ways to publish:

1. **`PutMetricData` API** (`aws cloudwatch put-metric-data`): simple, synchronous, one API call per batch. Good for scripts and cron jobs.
2. **Embedded Metric Format (EMF):** your code writes a structured JSON log line with a `_aws` metadata block; CloudWatch Logs extracts metrics from it asynchronously. No extra API calls from the hot path, and the raw log line is kept for searching. The best choice for Lambda.
3. **CloudWatch agent:** collects OS-level metrics (memory, disk, processes) and log files from EC2 and on-premises servers (section 1.11).

An EMF log line looks like this (Lambda writes it to stdout; CloudWatch does the rest):

```json
{
  "_aws": {
    "Timestamp": 1765400000000,
    "CloudWatchMetrics": [{
      "Namespace": "Shop/Checkout",
      "Dimensions": [["Environment"]],
      "Metrics": [{ "Name": "Latency", "Unit": "Milliseconds" }]
    }]
  },
  "Environment": "prod",
  "Latency": 182,
  "orderId": "o-88412"
}
```

`orderId` is not a dimension, so it costs nothing as a metric, but it is searchable in Logs Insights. That is the pattern: few dimensions, rich log context.

### 1.5 Metric math

Metric math computes new time series from existing ones, at query time, in dashboards and in alarms. Each input metric gets an `Id` (`m1`, `m2`) and expressions reference them.

| Expression | Meaning |
|---|---|
| `100 * m1 / m2` | Error rate as a percentage (errors / requests) |
| `FILL(m1, 0)` | Replace missing data points with 0 |
| `SUM(METRICS())` | Sum of all metrics in the query (e.g. 5xx from several target groups) |
| `RATE(m1)` | Change per second |
| `IF(m2 > 0, m1 / m2, 0)` | Avoid dividing by zero |
| `ANOMALY_DETECTION_BAND(m1, 2)` | Expected band, 2 standard deviations wide |
| `SEARCH('{AWS/EC2,InstanceId} MetricName="CPUUtilization"', 'Average', 300)` | All matching metrics, discovered dynamically (dashboards and queries; check current alarm support) |

Why it matters for alarms: "more than 50 errors in 5 minutes" fires falsely on a busy day and misses failures on a quiet night. **"More than 2% of requests failed"** is the same at any traffic level.

### 1.6 Alarms, revisited

An alarm evaluates one metric (or one metric math expression) and has three states: `OK`, `ALARM`, `INSUFFICIENT_DATA`. The settings that decide how noisy it is:

| Setting | CLI flag | Effect |
|---|---|---|
| Period | `--period` | Length of each data point |
| Evaluation periods (N) | `--evaluation-periods` | How many recent periods are looked at |
| Datapoints to alarm (M) | `--datapoints-to-alarm` | How many of those N must breach ("M out of N") |
| Missing data | `--treat-missing-data` | `missing`, `notBreaching`, `breaching`, `ignore` |
| Percentile with few samples | `--evaluate-low-sample-count-percentile` | `evaluate` or `ignore` |

"3 out of 5 one-minute periods" tolerates a single spike but still fires within minutes. For a metric that only exists when something goes wrong (an error count from a metric filter), set `--treat-missing-data notBreaching`, or the alarm sits in `INSUFFICIENT_DATA` all day.

**Alarm actions** go beyond SNS: EC2 actions (stop, terminate, reboot, recover), Auto Scaling policies, Systems Manager OpsItems and incidents, and (check current support) Lambda functions directly.

### 1.7 Composite alarms: fewer, better pages

A **composite alarm** has no metric. Its state comes from a **rule** over other alarms:

```
ALARM("checkout-5xx-rate") AND (ALARM("checkout-p99-latency") OR ALARM("rds-cpu-high"))
```

Rule functions: `ALARM()`, `OK()`, `INSUFFICIENT_DATA()`, the constants `TRUE` and `FALSE`, and the operators `AND`, `OR`, `NOT` with parentheses.

```
   metric alarms (no actions)                 composite alarm (has actions)
   ┌────────────────────────┐
   │ checkout-5xx-rate      │──┐
   └────────────────────────┘  │  AND
   ┌────────────────────────┐  ├──────────►  checkout-degraded ──► SNS ──► pager
   │ checkout-p99-latency   │──┤  OR
   └────────────────────────┘  │
   ┌────────────────────────┐  │
   │ rds-cpu-high           │──┘
   └────────────────────────┘
```

The pattern: give the child alarms **no actions** (or only a low-priority chat notification), and put the pager on the composite. One incident, one page.

**Action suppression** (`--actions-suppressor`): a composite can be silenced while another alarm is in `ALARM`, for example a "maintenance-window" alarm, or a "whole-region-degraded" alarm that makes per-service pages pointless.

### 1.8 Anomaly detection

Static thresholds are wrong for metrics with daily and weekly patterns. 2,000 requests a minute is normal at noon on Monday and a sign of a bot attack at 4 a.m. on Sunday.

**Anomaly detection** trains a model on up to two weeks of a metric's history (it needs some history before the band is useful) and produces an expected **band**. You alarm when the metric leaves the band:

```
 requests/min
   │            ╭──╮                    ╭──╮        ← upper band
   │          ╭─╯  ╰─╮                ╭─╯  ╰─╮
   │  ───────╯   ●    ╰──────────────╯      ╰───── ← actual metric
   │                                   ▲
   │         ╰──╯                      │ ●  spike outside the band → ALARM
   └──────────────────────────────────────────────── time
       Mon day        Mon night       Tue day
```

- Alarm comparison operators: `GreaterThanUpperThreshold`, `LessThanLowerThreshold`, `LessThanLowerOrGreaterThanUpperThreshold`.
- The band width is the second argument of `ANOMALY_DETECTION_BAND(m1, 2)`: bigger number, wider band, fewer alarms.
- You can exclude known abnormal periods (a past outage, a sale) from training.

**When NOT to use it:** metrics with hard limits (disk 95% full is bad regardless of history), very spiky or sparse metrics, and brand-new services with no history.

### 1.9 CloudWatch Logs: structure, retention and cost

```
 log group  /shop/checkout          ← retention, KMS key, class, metric & subscription filters
   ├── log stream  i-0abc.../2026-12-10   ← one per source (instance, container, Lambda instance)
   │     ├── event {timestamp, message}
   │     └── event ...
   └── log stream  i-0def...
```

**Retention.** New log groups default to **Never expire**. Logs are billed on **ingestion** (per GB) and on **storage** (per GB-month); check current values. An unbounded log group grows forever. Set retention on every group (1 day to 10 years). For long-term compliance, export or stream to S3, which is far cheaper per GB.

**Log classes:**

| Class | Use for | Trade-off |
|---|---|---|
| Standard | Logs you alarm on, stream, and query often | Full feature set |
| Infrequent Access | Logs kept "just in case": audit, debug | Lower ingestion price, fewer features (for example no metric or subscription filters; check current list). Chosen at creation, cannot be changed |

**Finding the expensive groups:** `describe-log-groups` returns `storedBytes` per group (section 3.4). Usually two or three chatty groups (debug logging left on, health-check access logs) are most of the bill.

**Searching quickly:** `aws logs tail --follow` streams live events in your terminal; `filter-log-events` searches with a filter pattern; Logs Insights (next section) does analytics.

### 1.10 Logs Insights, metric filters and subscription filters

Three ways to get value out of logs, often confused on the exam:

| Feature | What it does | When it runs | Output |
|---|---|---|---|
| **Logs Insights** | Ad-hoc query language over one or more log groups | When you run a query | Table or chart; billed per GB scanned |
| **Metric filter** | Matches a pattern in incoming events and increments a metric | Continuously, on ingestion, going forward only | A CloudWatch metric you can alarm on |
| **Subscription filter** | Sends matching events in near real time to another service | Continuously, on ingestion | Lambda, Kinesis Data Streams, Amazon Data Firehose, OpenSearch (via the console) |

**Logs Insights syntax** is a pipeline of commands:

```
fields @timestamp, @message, @logStream
| filter @message like /ERROR/
| parse @message "order=* status=*" as orderId, status
| stats count(*) as errors by status, bin(5m)
| sort errors desc
| limit 20
```

| Command | Purpose |
|---|---|
| `fields` | Choose columns; `@timestamp`, `@message`, `@logStream` are built in. JSON keys are discovered automatically (`level`, `user.id`) |
| `filter` | Keep matching events: `=`, `!=`, `like /regex/`, `in [...]` |
| `parse` | Extract fields from unstructured text using `*` globs or a regex |
| `stats` | Aggregate: `count()`, `avg()`, `max()`, `pct(field, 99)`, grouped with `by` and `bin(5m)` |
| `sort`, `limit` | Order and trim results |
| `dedup` | Drop duplicate rows by field |

Lambda writes a `REPORT` line per invocation, so this classic query finds memory headroom (Chapter 11):

```
filter @type = "REPORT"
| stats max(@maxMemoryUsed / 1000 / 1000) as maxMB,
        avg(@duration) as avgMs, pct(@duration, 99) as p99Ms by bin(1h)
```

**Metric filter patterns:**

| Pattern | Matches |
|---|---|
| `ERROR` | Events containing the term ERROR |
| `"payment failed"` | The exact phrase |
| `?ERROR ?FATAL` | ERROR or FATAL |
| `{ $.level = "ERROR" }` | JSON events whose `level` field is ERROR |
| `{ $.latencyMs > 1000 }` | JSON events with a numeric comparison |
| `[ip, id, user, ts, request, status=5*, bytes]` | Space-delimited lines (e.g. web access logs) with a 5xx status |

A metric filter only counts events that arrive **after** it is created; it does not backfill. Set `defaultValue=0` so the metric reports 0 instead of nothing when there are no matches.

**Subscription filters** deliver events base64-encoded and gzip-compressed, in batches. The destination needs permission: a Lambda resource policy allowing `logs.amazonaws.com`, or an IAM role CloudWatch Logs can assume for Kinesis or Firehose. Each log group allows a small number of subscription filters (check current quota). Cross-account delivery uses a **destination** in the receiving account (`put-destination`), the standard pattern for a central logging account (Senior level).

### 1.11 The CloudWatch agent

The hypervisor can see an EC2 instance's CPU, network and disk I/O, but not inside the OS. **Memory and disk-space utilization are not default metrics.** The **CloudWatch agent** runs on the instance and publishes them, plus log files.

```
 EC2 instance                                            CloudWatch
 ┌──────────────────────────────────────┐
 │ amazon-cloudwatch-agent              │  metrics  ──► CWAgent namespace
 │   reads config from SSM Parameter    │               mem_used_percent, disk used_percent
 │   Store (or a local file)            │
 │   tails /var/log/nginx/access.log    │  logs     ──► /shop/nginx/access
 │ instance profile:                    │
 │   CloudWatchAgentServerPolicy        │
 └──────────────────────────────────────┘
```

Store the config in **SSM Parameter Store** so every instance in an Auto Scaling group pulls the same file at boot (Chapter 04 user data). `append_dimensions` adds `InstanceId` or `AutoScalingGroupName`, and `aggregation_dimensions` publishes an extra roll-up (for example, memory per ASG), which is what you want to alarm on in an ASG where instance IDs change. Each metric × dimension set is a billed custom metric.

The older "CloudWatch Logs agent" and the Perl monitoring scripts are deprecated; the unified agent replaces both.

### 1.12 Dashboards as code

A dashboard is a JSON document of widgets: `metric`, `log` (a Logs Insights query), `alarm`, `text` (Markdown) and others. Building it in the console is fine for exploring, but the JSON body can be exported with `get-dashboard` and applied with `put-dashboard`, so it can sit in Git next to the application and be reviewed like code. Dashboards can also span regions and, with cross-account observability, accounts.

Good dashboards answer one question each: "Is checkout healthy?" Put the user-facing signals at the top (request rate, error rate, p99 latency: the "golden signals"), and resources (CPU, connections, queue depth) below.

### 1.13 Synthetics canaries (introduction)

Every metric so far is measured from the inside. If DNS breaks, a certificate expires or a CDN misroutes, your servers may report perfect health while no customer can reach you. **CloudWatch Synthetics canaries** are scheduled scripts (Node.js or Python, running on Lambda under the hood) that act like a user from outside: load a URL, call an API, click through a login flow, take screenshots.

- Blueprints: heartbeat (is the page up), API canary, broken link checker, visual monitoring, GUI workflow.
- Results go to S3 (screenshots, HAR files) and to CloudWatch metrics (`SuccessPercent`, `Duration`) you can alarm on.
- Billed per canary run, plus the underlying Lambda, S3 and metrics; a canary every minute adds up, so check current pricing.
- Runtime versions are deprecated over time; keep canaries on a supported runtime.

Related outside-in tools: Route 53 health checks (Chapter 05) and, for real user data, CloudWatch RUM. Deep observability (X-Ray tracing, structured logging at scale) is in Professional Chapter 13.

---

## 2. Real-world scenario

### "Parcelly" and the 60-pages-a-week on-call

**The company:** Parcelly runs a parcel-tracking platform: an ALB, an Auto Scaling group of 6-20 EC2 instances, RDS PostgreSQL, and 15 Lambda functions for webhooks. Six engineers share on-call.

**The problem:**

- 140 alarms, almost all static thresholds copied from a blog post. On-call was paged about 60 times a week; engineers had started muting the pager.
- A real outage (a bad deploy returning 500s for 4% of requests) went unnoticed for 50 minutes because the "5xx count > 100" alarm never fired at night traffic levels.
- Instances died twice from full disks. Disk space was not a metric at all.
- The CloudWatch Logs line on the bill had doubled in six months. Every log group was set to *Never expire*, and debug logging was on in production.
- Finding "which merchants were affected" meant SSH and `grep` across instances that Auto Scaling had already terminated.

**The solution:**

| Problem | Fix | Section |
|---|---|---|
| Error alarm blind at low traffic | Metric math alarm on `100 * 5xx / requests > 2` for 3 of 5 minutes | 1.5, 1.6 |
| 60 pages a week | Child alarms with no actions; three composite alarms (checkout, tracking API, webhooks) page instead | 1.7 |
| Traffic alarms wrong by time of day | Anomaly detection on request count, band width 3 | 1.8 |
| Full disks | CloudWatch agent with `disk used_percent`, aggregated by ASG; alarm at 85% | 1.11 |
| Log bill | Retention: 14 days for app logs, 3 days for ALB health-check noise, audit logs to Infrequent Access and exported to S3; debug logging off | 1.9 |
| "Who was affected?" | Agent ships logs centrally; `merchantId` in JSON logs; saved Logs Insights queries | 1.10 |
| Dashboards drift | One dashboard JSON per service, stored in Git, applied by CI with `put-dashboard` | 1.12 |
| Certificate expiry outage last year | Heartbeat canary on the public tracking page every 5 minutes | 1.13 |

**Outcome:** after a month, pages fell from about 60 to 5 a week, and each one was real. The next bad deploy was caught in 4 minutes by the error-rate composite alarm and rolled back. Log storage costs fell by more than half, mostly from retention alone.

**Lesson:** good alerting is not more alarms. It is alarms on what customers feel, expressed as rates and percentiles, grouped so that one problem means one page.

---

## 3. Commands

All commands use `us-east-1`. Replace `123456789012` with your account ID. Set it once:

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

### 3.1 Publish custom metrics

```bash
aws cloudwatch put-metric-data \
  --namespace Lab/Checkout \
  --metric-name Latency \
  --unit Milliseconds \
  --value 182 \
  --dimensions Environment=lab
```

- `--namespace`: your own namespace. Must not start with `AWS/`.
- `--metric-name`, `--value`, `--unit`: the data point.
- `--dimensions Name=Value[,Name=Value]`: each unique combination is a separate metric (section 1.2).

Publish a pre-aggregated batch (many requests summarized client-side, which saves API calls):

```bash
aws cloudwatch put-metric-data --namespace Lab/Checkout --metric-name Latency \
  --unit Milliseconds --dimensions Environment=lab \
  --statistic-values SampleCount=120,Sum=21600,Minimum=40,Maximum=950
```

High-resolution (1-second) data point:

```bash
aws cloudwatch put-metric-data --namespace Lab/Checkout --metric-name QueueLag \
  --unit Seconds --value 3 --dimensions Environment=lab --storage-resolution 1
```

- `--storage-resolution 1`: store at 1-second granularity (default is 60).

List what exists (new metrics can take a few minutes to appear):

```bash
aws cloudwatch list-metrics --namespace Lab/Checkout
```

### 3.2 Read metrics and metric math

Save as `error-rate-query.json`:

```json
[
  { "Id": "m1", "ReturnData": false,
    "MetricStat": { "Metric": { "Namespace": "Lab/Checkout", "MetricName": "Errors",
      "Dimensions": [{ "Name": "Environment", "Value": "lab" }] },
      "Period": 60, "Stat": "Sum" } },
  { "Id": "m2", "ReturnData": false,
    "MetricStat": { "Metric": { "Namespace": "Lab/Checkout", "MetricName": "Requests",
      "Dimensions": [{ "Name": "Environment", "Value": "lab" }] },
      "Period": 60, "Stat": "Sum" } },
  { "Id": "e1", "Label": "ErrorRatePercent", "ReturnData": true,
    "Expression": "IF(m2 > 0, 100 * m1 / m2, 0)" }
]
```

```bash
aws cloudwatch get-metric-data \
  --metric-data-queries file://error-rate-query.json \
  --start-time $(date -u -d '-1 hour' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ)
```

- `ReturnData: false` hides the inputs; only `e1` is returned.
- `--start-time`, `--end-time`: ISO 8601 UTC. On macOS use `date -u -v-1H ...`.

```json
{
  "MetricDataResults": [{
    "Id": "e1", "Label": "ErrorRatePercent",
    "Timestamps": ["2026-12-10T14:05:00+00:00", "2026-12-10T14:04:00+00:00"],
    "Values": [6.25, 1.0], "StatusCode": "Complete"
  }]
}
```

### 3.3 Alarm on metric math

Alarms accept the same query format, as long as exactly one entry has `ReturnData: true` (here `e1`):

```bash
cp error-rate-query.json error-rate-alarm.json

aws cloudwatch put-metric-alarm \
  --alarm-name lab-checkout-error-rate \
  --alarm-description "More than 5% of checkout requests failed" \
  --metrics file://error-rate-alarm.json \
  --comparison-operator GreaterThanThreshold \
  --threshold 5 \
  --evaluation-periods 5 \
  --datapoints-to-alarm 3 \
  --treat-missing-data notBreaching
```

- `--metrics`: replaces `--namespace/--metric-name/--statistic/--period` when using metric math.
- `--evaluation-periods 5 --datapoints-to-alarm 3`: "3 out of 5" (section 1.6).
- No `--alarm-actions`: this is a child alarm for the composite in 3.6.

### 3.4 Logs: groups, retention, writing, tailing

```bash
aws logs create-log-group --log-group-name /lab/checkout
aws logs put-retention-policy --log-group-name /lab/checkout --retention-in-days 7
aws logs create-log-stream --log-group-name /lab/checkout --log-stream-name app-1
```

- `--retention-in-days`: allowed values are fixed (1, 3, 5, 7, 14, 30, 60, 90, ... 3653).
- `create-log-group --log-group-class INFREQUENT_ACCESS`: choose the cheaper class at creation (section 1.9).

Write events (timestamps in epoch milliseconds):

```bash
NOW=$(date +%s000)
cat > events.json <<EOF
[
 {"timestamp": $NOW, "message": "{\"level\":\"INFO\",\"orderId\":\"o-1\",\"latencyMs\":120}"},
 {"timestamp": $NOW, "message": "{\"level\":\"ERROR\",\"orderId\":\"o-2\",\"latencyMs\":2300,\"error\":\"payment timeout\"}"},
 {"timestamp": $NOW, "message": "{\"level\":\"ERROR\",\"orderId\":\"o-3\",\"latencyMs\":2100,\"error\":\"payment timeout\"}"}
]
EOF

aws logs put-log-events --log-group-name /lab/checkout \
  --log-stream-name app-1 --log-events file://events.json
```

Read them back:

```bash
aws logs tail /lab/checkout --since 15m --format short
aws logs tail /lab/checkout --follow                     # live, Ctrl+C to stop
aws logs filter-log-events --log-group-name /lab/checkout \
  --filter-pattern '{ $.level = "ERROR" }' --query "events[].message"
```

Find the groups that cost the most to store, and the ones with no retention:

```bash
aws logs describe-log-groups \
  --query "reverse(sort_by(logGroups,&storedBytes))[:10].[logGroupName,storedBytes,retentionInDays]" \
  --output table

aws logs describe-log-groups \
  --query "logGroups[?retentionInDays==null].logGroupName" --output text
```

`retentionInDays` is absent (null) for groups set to *Never expire*.

### 3.5 Logs Insights queries

```bash
QUERY_ID=$(aws logs start-query \
  --log-group-name /lab/checkout \
  --start-time $(date -d '-1 hour' +%s) \
  --end-time $(date +%s) \
  --query-string 'fields @timestamp, orderId, error
    | filter level = "ERROR"
    | stats count(*) as failures, avg(latencyMs) as avgLatency by error' \
  --query queryId --output text)

aws logs get-query-results --query-id $QUERY_ID
```

- `--start-time`, `--end-time`: epoch **seconds** here (unlike `put-log-events`).
- `--log-group-names a b`: query several groups at once.
- `start-query` is asynchronous: call `get-query-results` until `"status": "Complete"`.
- The global `--query queryId` (JMESPath) is different from `--query-string` (Insights language). Easy to mix up.

```json
{
  "results": [[
    { "field": "error", "value": "payment timeout" },
    { "field": "failures", "value": "2" },
    { "field": "avgLatency", "value": "2200" }
  ]],
  "statistics": { "recordsMatched": 2.0, "recordsScanned": 3.0, "bytesScanned": 291.0 },
  "status": "Complete"
}
```

### 3.6 Metric filter and composite alarm

Test the pattern before creating it:

```bash
aws logs test-metric-filter \
  --filter-pattern '{ $.level = "ERROR" }' \
  --log-event-messages '{"level":"ERROR","orderId":"o-9"}' '{"level":"INFO"}'
```

Create the metric filter:

```bash
aws logs put-metric-filter \
  --log-group-name /lab/checkout \
  --filter-name checkout-errors \
  --filter-pattern '{ $.level = "ERROR" }' \
  --metric-transformations \
    metricName=CheckoutLogErrors,metricNamespace=Lab/Checkout,metricValue=1,defaultValue=0
```

- `metricValue=1`: add 1 per matching event. Use `metricValue=$.latencyMs` to publish a field's value instead.
- `defaultValue=0`: report 0 when nothing matches.

Alarm on it (child, no actions):

```bash
aws cloudwatch put-metric-alarm --alarm-name lab-checkout-log-errors \
  --namespace Lab/Checkout --metric-name CheckoutLogErrors \
  --statistic Sum --period 60 --evaluation-periods 1 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching
```

Composite alarm with the pager action:

```bash
TOPIC_ARN=$(aws sns create-topic --name lab-cw-alerts --query TopicArn --output text)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint you@example.com

aws cloudwatch put-composite-alarm \
  --alarm-name lab-checkout-degraded \
  --alarm-rule 'ALARM("lab-checkout-error-rate") AND ALARM("lab-checkout-log-errors")' \
  --alarm-actions $TOPIC_ARN \
  --ok-actions $TOPIC_ARN
```

- `--alarm-rule`: alarm names in double quotes inside the expression.
- `--actions-suppressor <alarm>` (with `--actions-suppressor-wait-period` and `--actions-suppressor-extension-period`): optionally silence actions while another alarm is firing.

Test notifications without breaking anything:

```bash
aws cloudwatch set-alarm-state --alarm-name lab-checkout-error-rate \
  --state-value ALARM --state-reason "manual test"
aws cloudwatch describe-alarm-history --alarm-name lab-checkout-degraded \
  --history-item-type StateUpdate --max-items 5
```

`set-alarm-state` is temporary: the alarm returns to its real state at the next evaluation.

### 3.7 Anomaly detection alarm

Save as `ad-alarm.json`:

```json
[
  { "Id": "m1", "ReturnData": true,
    "MetricStat": { "Metric": { "Namespace": "Lab/Checkout", "MetricName": "Requests",
      "Dimensions": [{ "Name": "Environment", "Value": "lab" }] },
      "Period": 300, "Stat": "Sum" } },
  { "Id": "ad1", "Label": "Requests (expected)", "ReturnData": true,
    "Expression": "ANOMALY_DETECTION_BAND(m1, 2)" }
]
```

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name lab-requests-anomaly \
  --metrics file://ad-alarm.json \
  --threshold-metric-id ad1 \
  --comparison-operator LessThanLowerOrGreaterThanUpperThreshold \
  --evaluation-periods 3 --datapoints-to-alarm 2 \
  --treat-missing-data ignore
```

- `--threshold-metric-id ad1`: the band is the threshold, so there is no `--threshold`.
- Creating the alarm also creates the anomaly detector model. List them with `aws cloudwatch describe-anomaly-detectors`.

### 3.8 Subscription filter to Lambda

Assuming a function `log-processor` exists (Chapter 11):

```bash
aws lambda add-permission --function-name log-processor \
  --statement-id cwlogs-checkout \
  --action lambda:InvokeFunction \
  --principal logs.amazonaws.com \
  --source-arn "arn:aws:logs:us-east-1:${ACCOUNT_ID}:log-group:/lab/checkout:*" \
  --source-account $ACCOUNT_ID

aws logs put-subscription-filter \
  --log-group-name /lab/checkout \
  --filter-name errors-to-lambda \
  --filter-pattern '{ $.level = "ERROR" }' \
  --destination-arn arn:aws:lambda:us-east-1:${ACCOUNT_ID}:function:log-processor
```

- `add-permission`: a resource-based policy letting CloudWatch Logs invoke the function, only from this log group (Chapter 14 covers resource policies).
- For Kinesis or Firehose destinations, add `--role-arn` with a role trusted by `logs.amazonaws.com`.
- `--filter-pattern ""`: forward everything.

### 3.9 Dashboard from JSON

Save as `dashboard.json`:

```json
{
  "widgets": [
    { "type": "text", "x": 0, "y": 0, "width": 24, "height": 2,
      "properties": { "markdown": "## Checkout (lab)\nRunbook: see wiki/checkout" } },
    { "type": "metric", "x": 0, "y": 2, "width": 12, "height": 6,
      "properties": {
        "title": "Error rate %", "region": "us-east-1", "view": "timeSeries", "period": 60,
        "metrics": [
          [ "Lab/Checkout", "Errors", "Environment", "lab", { "id": "m1", "stat": "Sum", "visible": false } ],
          [ "Lab/Checkout", "Requests", "Environment", "lab", { "id": "m2", "stat": "Sum", "visible": false } ],
          [ { "expression": "IF(m2 > 0, 100 * m1 / m2, 0)", "label": "Error %", "id": "e1" } ]
        ] } },
    { "type": "metric", "x": 12, "y": 2, "width": 12, "height": 6,
      "properties": {
        "title": "Latency p99", "region": "us-east-1", "view": "timeSeries", "period": 60,
        "metrics": [ [ "Lab/Checkout", "Latency", "Environment", "lab", { "stat": "p99" } ] ] } },
    { "type": "log", "x": 0, "y": 8, "width": 24, "height": 6,
      "properties": {
        "title": "Recent errors", "region": "us-east-1", "view": "table",
        "query": "SOURCE '/lab/checkout' | fields @timestamp, orderId, error | filter level = \"ERROR\" | sort @timestamp desc | limit 20" } },
    { "type": "alarm", "x": 0, "y": 14, "width": 24, "height": 3,
      "properties": { "title": "Alarms",
        "alarms": [ "arn:aws:cloudwatch:us-east-1:123456789012:alarm:lab-checkout-degraded" ] } }
  ]
}
```

```bash
sed -i "s/123456789012/${ACCOUNT_ID}/" dashboard.json
aws cloudwatch put-dashboard --dashboard-name lab-checkout --dashboard-body file://dashboard.json
aws cloudwatch list-dashboards
aws cloudwatch get-dashboard --dashboard-name lab-checkout --query DashboardBody --output text
```

- The grid is 24 units wide; `x`, `y`, `width`, `height` place each widget.
- `put-dashboard` replaces the whole body. If the JSON is invalid it fails with `DashboardValidationMessages`.

### 3.10 CloudWatch agent configuration

`cw-agent.json`:

```json
{
  "agent": { "metrics_collection_interval": 60, "run_as_user": "cwagent" },
  "metrics": {
    "namespace": "CWAgent",
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}",
      "AutoScalingGroupName": "${aws:AutoScalingGroupName}"
    },
    "aggregation_dimensions": [ ["AutoScalingGroupName"] ],
    "metrics_collected": {
      "mem":  { "measurement": ["mem_used_percent"] },
      "disk": { "measurement": ["used_percent"], "resources": ["/"] }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [{
          "file_path": "/var/log/nginx/access.log",
          "log_group_name": "/lab/nginx/access",
          "log_stream_name": "{instance_id}",
          "retention_in_days": 14
        }]
      }
    }
  }
}
```

Store it centrally and apply it on an instance (the instance profile needs `CloudWatchAgentServerPolicy`; reading the parameter is included in that policy for parameters named `AmazonCloudWatch-*`):

```bash
aws ssm put-parameter --name AmazonCloudWatch-linux --type String \
  --value file://cw-agent.json --overwrite

# on the instance (Amazon Linux 2023), e.g. in user data:
sudo dnf install -y amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s -c ssm:AmazonCloudWatch-linux
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

- `-a fetch-config`: load configuration; `-m ec2`: running on EC2; `-s`: restart the agent afterwards; `-c ssm:<name>` or `-c file:<path>`: where the config lives.
- You can also push the agent to a fleet with the Systems Manager document `AWS-ConfigureAWSPackage` (Professional Chapter 14).

### 3.11 Synthetics: look, don't build (yet)

```bash
aws synthetics describe-canaries --query "Canaries[].[Name,Status.State]" --output table
aws synthetics describe-runtime-versions --query "RuntimeVersions[].VersionName" --output text
```

Creating a canary (`aws synthetics create-canary`) needs a script in S3, an S3 artifacts location, an execution role and a runtime version; it is easier the first time in the console with a heartbeat blueprint. It is a stretch goal in Lab 2.

### 3.12 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws cloudwatch put-metric-data` | Publish custom metrics (`--storage-resolution 1` for high-res) |
| `aws cloudwatch list-metrics` | Discover metrics in a namespace |
| `aws cloudwatch get-metric-data` | Read metrics and metric math expressions |
| `aws cloudwatch put-metric-alarm` | Create a metric, metric math or anomaly detection alarm |
| `aws cloudwatch put-composite-alarm` | Create an alarm from a rule over other alarms |
| `aws cloudwatch set-alarm-state` | Force a state temporarily to test actions |
| `aws cloudwatch describe-alarm-history` | See state changes and action results |
| `aws cloudwatch describe-anomaly-detectors` | List anomaly detection models |
| `aws cloudwatch put-dashboard` / `get-dashboard` | Dashboards as JSON |
| `aws logs create-log-group` / `put-retention-policy` | Create a group and cap its retention |
| `aws logs put-log-events` | Write events |
| `aws logs tail` / `filter-log-events` | Stream or search events |
| `aws logs describe-log-groups` | Stored bytes and retention per group |
| `aws logs start-query` / `get-query-results` | Run a Logs Insights query |
| `aws logs test-metric-filter` / `put-metric-filter` | Test and create log-to-metric filters |
| `aws logs put-subscription-filter` | Stream events to Lambda, Kinesis or Firehose |
| `amazon-cloudwatch-agent-ctl -a fetch-config` | Configure and start the CloudWatch agent |
| `aws synthetics describe-canaries` | List canaries and their state |

---

## 4. Hands-on lab

**Goal:** instrument a pretend checkout service with custom metrics and logs, alarm on its error rate, combine alarms, and build a dashboard. No EC2 instance is needed.

1. Set `AWS_REGION` and `ACCOUNT_ID` (section 3).
2. Create the SNS topic and confirm the subscription email (section 3.6, first two lines).
3. Simulate 15 minutes of traffic. Run this loop and leave it running in a second terminal:

   ```bash
   for i in $(seq 1 15); do
     REQ=$((100 + RANDOM % 50)); ERR=$(( i > 10 ? 12 : RANDOM % 3 ))
     aws cloudwatch put-metric-data --namespace Lab/Checkout --metric-name Requests \
       --unit Count --value $REQ --dimensions Environment=lab
     aws cloudwatch put-metric-data --namespace Lab/Checkout --metric-name Errors \
       --unit Count --value $ERR --dimensions Environment=lab
     aws cloudwatch put-metric-data --namespace Lab/Checkout --metric-name Latency \
       --unit Milliseconds --value $((80 + RANDOM % 400)) --dimensions Environment=lab
     sleep 60
   done
   ```

   After minute 10 the error rate jumps to about 10%.
4. Create the log group with 7-day retention, write the events from section 3.4, and run `aws logs tail /lab/checkout --since 15m`.
5. Run the Logs Insights query from section 3.5. Then write your own that counts events by `level`.
6. Create the error-rate alarm (3.3), the metric filter and its alarm, and the composite alarm (3.6).
7. Write three more ERROR events (repeat step 4's `put-log-events` with a new `NOW`). Within a few minutes, `lab-checkout-log-errors` should enter `ALARM`.
8. When the loop passes minute 10, watch `lab-checkout-error-rate`:

   ```bash
   aws cloudwatch describe-alarms --alarm-name-prefix lab- \
     --query "MetricAlarms[].[AlarmName,StateValue]" --output table
   aws cloudwatch describe-alarms --alarm-types CompositeAlarm \
     --query "CompositeAlarms[].[AlarmName,StateValue]" --output table
   ```

   When both children are in `ALARM`, the composite fires and you get one email.
9. Create the dashboard (3.9) and open it in the console under CloudWatch > Dashboards. Check that the error-rate widget shows the jump.
10. Find the log groups in your account with no retention (section 3.4). Note them; set retention on any you own and don't need forever.

## 5. Cleanup

Delete the composite alarm before the alarms it references.

```bash
aws cloudwatch delete-alarms --alarm-names lab-checkout-degraded
aws cloudwatch delete-alarms --alarm-names lab-checkout-error-rate lab-checkout-log-errors lab-requests-anomaly
aws cloudwatch delete-anomaly-detector --single-metric-anomaly-detector \
  'Namespace=Lab/Checkout,MetricName=Requests,Stat=Sum,Dimensions=[{Name=Environment,Value=lab}]' 2>/dev/null
aws cloudwatch delete-dashboards --dashboard-names lab-checkout
aws logs delete-subscription-filter --log-group-name /lab/checkout --filter-name errors-to-lambda 2>/dev/null
aws logs delete-metric-filter --log-group-name /lab/checkout --filter-name checkout-errors
aws logs delete-log-group --log-group-name /lab/checkout
aws sns delete-topic --topic-arn $TOPIC_ARN
aws ssm delete-parameter --name AmazonCloudWatch-linux 2>/dev/null
rm -f error-rate-query.json error-rate-alarm.json ad-alarm.json events.json dashboard.json cw-agent.json
```

- The `2>/dev/null` lines are for optional parts you may not have created.
- **Custom metrics cannot be deleted.** They stop costing money once you stop publishing (billing is per metric-hour with data) and expire after 15 months.
- Costs in this lab are small but not always zero: a handful of custom metrics, a few alarms (beyond the free tier allowance) and one dashboard (beyond the free allowance). Check current Free Tier values. The anomaly detection alarm is billed like several standard alarms.

## 6. Common mistakes

- **Leaving log groups at *Never expire*.** The single most common cause of a growing CloudWatch bill.
- **User IDs or request IDs as metric dimensions.** Millions of custom metrics. Put them in logs.
- **Alarming on averages for latency.** Use p90/p99; averages hide the customers who suffer.
- **Alarming on error counts instead of error rates.** Too noisy at peak, blind at night.
- **Metric filter alarms stuck in `INSUFFICIENT_DATA`.** Set `defaultValue=0` on the filter and `--treat-missing-data notBreaching` on the alarm.
- **Expecting a metric filter to count old logs.** It only sees events ingested after it is created; use Logs Insights for history.
- **Putting actions on every child alarm of a composite.** You get the noise back. Actions go on the composite.
- **Expecting memory and disk-space metrics from EC2 by default.** They need the CloudWatch agent.
- **Alarming on per-instance agent metrics in an ASG.** Instance IDs change; alarm on the `AutoScalingGroupName` aggregation.
- **Confusing `--query` (JMESPath, client side) with `--query-string` (Logs Insights) in `start-query`.**
- **Assuming `set-alarm-state` sticks.** It is overwritten at the next evaluation; it is only for testing actions.

## 7. Review questions

1. Your team publishes a `Latency` metric with dimensions `Service`, `Endpoint` and `UserId`. The CloudWatch bill jumps. What happened and how do you fix it without losing per-user troubleshooting?
2. An alarm "5xx count > 100 in 5 minutes" pages every Black Friday afternoon but missed a real outage at 2 a.m. What alarm should replace it? Write the metric math expression.
3. *(Scenario)* A company must alert when EC2 instances in an Auto Scaling group run low on memory. The instances are replaced frequently. Which solution meets the requirement with the least operational effort? (A) Enable detailed monitoring. (B) Install the CloudWatch agent with a config in SSM Parameter Store, aggregate `mem_used_percent` by `AutoScalingGroupName`, and alarm on that. (C) Write a cron script that calls `put-metric-data` with the instance ID. (D) Use the default `MemoryUtilization` metric in the `AWS/EC2` namespace.
4. *(Scenario)* Security needs every log event containing `"AccessDenied"` from 40 application log groups delivered within seconds to a central analytics system. Which feature: Logs Insights, metric filter, or subscription filter? Why not the others?
5. Name the three states of an alarm, and explain what `--datapoints-to-alarm 3 --evaluation-periods 5` means.
6. *(Scenario)* On-call receives 12 pages every time the database fails over, one per dependent service. How do you redesign the alerting so they receive one page?
7. Why might anomaly detection be a poor choice for a disk-space alarm?
8. A log group shows 3 TB stored and `retentionInDays` is missing from `describe-log-groups`. What does that mean and what two actions reduce the cost?

<details>
<summary>Answers</summary>

1. `UserId` made every user a separate metric (cardinality explosion). Remove `UserId` from dimensions; log it instead (for example with EMF as a non-dimension property) and query it with Logs Insights.
2. An error-rate alarm with metric math, e.g. `IF(m2 > 0, 100 * m1 / m2, 0)` where `m1` is `HTTPCode_Target_5XX_Count` (Sum) and `m2` is `RequestCount` (Sum) from the ALB, threshold such as 2%, "3 out of 5" datapoints.
3. B. Memory is not a default EC2 metric (so A and D fail); C works but is more effort and per-instance. Aggregating by ASG survives instance replacement.
4. Subscription filter: it streams matching events in near real time to Kinesis, Firehose or Lambda. Logs Insights is ad-hoc and manual; a metric filter only produces a count, not the events.
5. `OK`, `ALARM`, `INSUFFICIENT_DATA`. It looks at the last 5 periods and goes to `ALARM` if at least 3 of them breach the threshold.
6. Remove actions from the per-service alarms and create a composite alarm (for example, database failover alarm OR any service alarm) that pages, or use an actions suppressor so service alarms are silenced while the database alarm is in `ALARM`. One page per incident.
7. A disk filling up slowly can look "normal" to the model, and a full disk is bad regardless of history. A static threshold (e.g. 85%) is correct for hard limits.
8. Missing retention means *Never expire*: all data since the group was created is kept. Set a retention policy (`put-retention-policy`), and export or stream older data needed for compliance to S3; also reduce ingestion (debug logs off) and consider the Infrequent Access class for new groups.

</details>

## Key takeaways

- Alarm on what customers feel: error **rates** and latency **percentiles**, not raw counts and averages.
- Dimensions multiply cost. High-cardinality data belongs in logs, not metrics.
- Logs Insights for questions, metric filters for alarms, subscription filters for streaming.
- Set retention on every log group; *Never expire* is the default and the budget killer.
- Composite alarms and anomaly detection turn a noisy pager into a trusted one.
- Memory and disk space need the CloudWatch agent; configure it once in SSM Parameter Store.
- Dashboards are JSON: keep them in Git and apply them with `put-dashboard`.
- Canaries measure from the outside what your servers cannot see from the inside.

**Previous:** [Chapter 14 · IAM in Depth: Roles, STS and Policy Evaluation](14-iam-in-depth.md) · **Next:** [Lab 2 · A Highly Available Three-Tier Web App](lab-2-highly-available-three-tier-app.md)
