# Chapter 13 · Observability: Tracing and Structured Logging

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Associate 11 · Lambda Fundamentals](../02-Associate/11-lambda-fundamentals.md), [Associate 12 · API Gateway](../02-Associate/12-api-gateway.md), [Associate 15 · CloudWatch in Depth](../02-Associate/15-cloudwatch-in-depth.md), [Chapter 06 · ECS and Fargate](06-ecs-and-fargate.md), [Chapter 08 · Serverless Architecture and Step Functions](08-serverless-and-step-functions.md)
> **Exam relevance:** DOP-C02 Domain 4 (Monitoring and Logging) and Domain 5 (Incident and Event Response); SCS-C02 Domain 2 (Security Logging and Monitoring)

## Learning objectives

By the end of this chapter you can:

- Explain the difference between monitoring and observability, and what logs, metrics and traces each contribute.
- Emit structured JSON logs with correlation IDs and query them with CloudWatch Logs Insights.
- Instrument services with AWS X-Ray and OpenTelemetry (ADOT), and read a service map and a trace.
- Describe what CloudWatch Application Signals adds on top of traces and metrics.
- Define SLIs, SLOs and error budgets, and alert on them instead of on raw resource metrics.
- Apply the four golden signals and practical rules for avoiding alert fatigue.

---

## 1. Theory

### 1.1 Monitoring vs observability

**Monitoring** answers questions you knew to ask in advance: "is CPU above 80%?", "is the 5XX count above 10?". **Observability** is the ability to answer questions you did *not* anticipate, from the outside, without shipping new code: "why are checkout requests from Android users in Brazil slow since 14:05, and only those that hit the coupon service?".

In a monolith on one server, monitoring was usually enough. In a distributed system (API Gateway → Lambda → SQS → ECS → DynamoDB → third-party API), a single user request crosses a dozen components, each with its own logs. Without a way to join them, an incident becomes an archaeology project.

### 1.2 The three pillars

| Pillar | What it is | Good at | Weak at | AWS service |
|---|---|---|---|---|
| **Metrics** | Numeric time series, aggregated | Cheap long-term trends, alarms, dashboards | Explaining *why*; high-cardinality detail | CloudWatch Metrics, Embedded Metric Format, Managed Prometheus |
| **Logs** | Timestamped records of discrete events | Rich detail about one event | Expensive at volume; hard to join across services unless structured | CloudWatch Logs, Logs Insights |
| **Traces** | The path of one request through every service, with timing per hop | Finding *where* latency or errors happen | Usually sampled; needs instrumentation | AWS X-Ray, OpenTelemetry, CloudWatch Application Signals |

The pillars are only powerful when they are **linked**: an alarm on a metric → the traces for the slow requests in that window → the logs for those exact trace IDs. The glue is shared identifiers (trace ID, correlation ID) and consistent dimensions (service, environment, version).

```
   Alarm: p99 latency > 800 ms (metric)
          │  "which requests?"
          ▼
   Traces in that minute, filtered by duration > 800 ms
          │  "which hop?" ── service map shows coupon-service segment = 700 ms
          ▼
   Logs where trace_id = 1-6750...   ──► "coupon cache miss, calling legacy API, retry 3/3"
```

### 1.3 Structured logging

An unstructured line:

```
2026-12-10 14:05:22 ERROR Payment failed for order 8812 user 551 after 3 retries
```

A structured line:

```json
{"timestamp":"2026-12-10T14:05:22.481Z","level":"ERROR","service":"payments","env":"prod",
 "version":"1.14.2","message":"payment failed","order_id":"8812","user_id":"551",
 "retries":3,"provider":"stripe","error_code":"card_declined",
 "correlation_id":"c0a8-77e1","trace_id":"1-6758a9f2-3b1c4f0e9a2d7e5b8c6f1a2d","duration_ms":2310}
```

The structured version can be **filtered, aggregated and joined** without regex: "count errors by `error_code` for `provider=stripe` in the last hour".

**Rules for good structured logs:**

- **One JSON object per line**, written to stdout/stderr (Lambda, ECS `awslogs` driver and the CloudWatch agent ship it).
- **Consistent field names across services** (`service`, `env`, `version`, `level`, `correlation_id`, `trace_id`). Agree on a schema; OpenTelemetry semantic conventions are a good starting point.
- **Log events, not narratives.** One line per meaningful event with all its context, not ten lines that must be read together.
- **Levels mean something.** `ERROR` = someone should look; `WARN` = degraded but handled; `INFO` = business events; `DEBUG` off in production, switchable at runtime.
- **Never log secrets or full PII.** Mask card numbers, tokens, passwords. CloudWatch Logs **data protection policies** can detect and mask sensitive data, but treat them as a safety net.
- **Mind volume and cost.** CloudWatch Logs charges per GB ingested and stored (check current pricing). Set retention on every log group; use the Infrequent Access log class for logs you rarely query.

**Lambda native JSON logging.** Lambda can format its own system logs and your language's standard logger output as JSON and filter by level, with no library:

```bash
aws lambda update-function-configuration --function-name fn \
  --logging-config LogFormat=JSON,ApplicationLogLevel=INFO,SystemLogLevel=WARN
```

Libraries such as **Powertools for AWS Lambda** (Python, TypeScript, Java, .NET) add structured logging with correlation IDs, tracing and EMF metrics in a few lines.

**Embedded Metric Format (EMF).** A JSON log line with an `_aws` block becomes both a log event and a CloudWatch metric, without a separate `PutMetricData` call. Good for high-cardinality business metrics from Lambda.

### 1.4 Correlation IDs and context propagation

A **correlation ID** is an identifier attached to a request at the edge and passed to every downstream call, so all logs for that request can be found together. A **trace ID** is the tracing system's version of the same idea, with parent/child span relationships.

```
Client ──► API Gateway ──► Lambda "orders" ──► SQS ──► ECS "fulfilment" ──► DynamoDB
          requestId=abc    reads header,        message attribute     reads attribute,
          X-Amzn-Trace-Id  logs correlation_id  carries IDs           logs same IDs
```

Practical rules:

- **Accept or create** at the edge: use the incoming `X-Correlation-Id` if trusted, otherwise generate one. Return it in the response so support can ask customers for it.
- **Propagate on every hop**: HTTP headers (`traceparent` for W3C Trace Context, `X-Amzn-Trace-Id` for X-Ray), SQS/SNS message attributes, EventBridge event detail, Step Functions input.
- **Async boundaries break traces** unless you carry context explicitly. Queues and event buses are where most tracing gaps appear.
- **Log both** the correlation ID and the trace ID. Traces are sampled; logs usually are not.

### 1.5 AWS X-Ray

X-Ray collects **traces** made of **segments** (work done by one service) and **subsegments** (calls it makes: DynamoDB, HTTP, SQL). Annotations are indexed key-value pairs you can filter on; metadata is unindexed extra detail.

```
Trace 1-6758a9f2-...  total 1,240 ms
├─ API Gateway  orders-api/prod                      12 ms
│  └─ Lambda orders (segment)                     1,210 ms
│     ├─ Initialization                             380 ms  (cold start)
│     ├─ DynamoDB GetItem  orders                     9 ms
│     ├─ HTTP POST  pricing.internal                640 ms  ◄── the problem
│     └─ SQS SendMessage  fulfilment                 14 ms
```

| Concept | Meaning |
|---|---|
| **Sampling rules** | Decide which requests are traced: a reservoir (first N per second) plus a fixed rate of the rest. Default: 1 per second and 5% beyond. Customize per service/URL |
| **Service map / trace map** | Graph of services built from traces, colored by error and fault rates and latency |
| **Annotations** | Indexed: `customer_tier = "gold"` → filter traces with `annotation.customer_tier = "gold"` |
| **Groups** | Saved filter expressions with their own metrics and insights |
| **Insights** | Automatic anomaly detection on fault rates |

**How to send data:**

- **Lambda:** turn on Active tracing; Lambda creates segments for invocations. Your code's downstream calls need an SDK or OpenTelemetry layer to appear as subsegments.
- **API Gateway, Step Functions, AppSync, SNS, SQS (pass-through):** enable tracing in the service; they propagate or record trace context.
- **ECS/EKS/EC2:** run the **ADOT Collector** (or the CloudWatch agent, which can receive OpenTelemetry and X-Ray data) as a sidecar/daemon; applications send spans to it.

**X-Ray SDKs vs OpenTelemetry.** AWS has steered new instrumentation to **OpenTelemetry** through the **AWS Distro for OpenTelemetry (ADOT)**, and has announced maintenance mode for the X-Ray SDKs and daemon (check the current status and dates in the X-Ray documentation). OpenTelemetry is vendor-neutral: the same instrumentation can export to X-Ray, CloudWatch, Prometheus, or a third-party backend. For new services, instrument with OpenTelemetry; keep existing X-Ray SDK code until you migrate.

### 1.6 OpenTelemetry and ADOT in one page

```
 ┌──────────── application ─────────────┐
 │ OTel SDK + auto-instrumentation       │  spans, metrics, (logs)
 │ (HTTP, AWS SDK, DB drivers patched)   │
 └───────────────┬──────────────────────┘
                 │ OTLP (gRPC 4317 / HTTP 4318)
                 ▼
 ┌──────────── ADOT / OTel Collector ────┐
 │ receivers → processors → exporters    │  batch, sample, add resource attributes
 └──────┬─────────────┬───────────┬──────┘
        ▼             ▼           ▼
     X-Ray /       CloudWatch   Amazon Managed
     CloudWatch    EMF metrics  Prometheus
     traces
```

- **Auto-instrumentation** (Java agent, Python `opentelemetry-instrument`, Node `--require`) patches common libraries without code changes.
- **Resource attributes** (`service.name`, `deployment.environment`, `service.version`) are what make the service map and Application Signals meaningful. Set them on every service.
- **Collector as sidecar** (one per ECS task), **daemon** (one per node), or **Lambda layer**.
- Sampling can be **head-based** (decide at the start) or **tail-based** (decide after the trace completes: keep all errors and slow traces, sample the rest). Tail sampling needs a collector tier.

### 1.7 CloudWatch Application Signals (introduction)

Application Signals builds on OpenTelemetry auto-instrumentation to give an **application-centric** view without you building dashboards:

- Discovers services and their dependencies automatically (EKS, ECS, EC2, Lambda; check current support).
- Standard metrics per service and operation: call volume, availability, latency (p50/p90/p99), faults and errors.
- A **service map** that connects metrics, traces and logs.
- **Service Level Objectives (SLOs)** defined in the console or API on those metrics, with attainment and error-budget tracking and burn-rate alarms.
- Integrates with **CloudWatch Synthetics** canaries and **RUM** (real user monitoring) so you see the user-facing side too.

Use it when you want SLO-driven operations on AWS without assembling the pieces yourself. Cost is based on the requests and spans it processes (check current pricing).

### 1.8 SLIs, SLOs and error budgets

| Term | Definition | Example |
|---|---|---|
| **SLI** (indicator) | A measured ratio of good events to total events | Fraction of `POST /checkout` requests that return non-5XX in under 500 ms |
| **SLO** (objective) | The target for an SLI over a window | 99.5% over a rolling 28 days |
| **SLA** (agreement) | A contract with consequences, usually looser than the SLO | 99.0% monthly or service credits |
| **Error budget** | 100% − SLO: how much failure you may "spend" | 0.5% of 28 days ≈ 3.4 hours of total outage, or proportionally more partial failure |

**Error budget policy:** when the budget is healthy, ship fast and take risks (chaos experiments, big migrations). When it is exhausted, freeze risky releases and spend engineering time on reliability. This turns "dev vs ops" arguments into a number both sides agreed to.

**Burn-rate alerting.** Instead of alerting when the error rate crosses a fixed line, alert on how fast you are consuming the budget:

| Alert | Condition (for a 28-day 99.5% SLO) | Meaning |
|---|---|---|
| Page (fast burn) | Burn rate > ~14 over 1 hour and over 5 minutes | You will spend ~2% of the monthly budget in an hour |
| Ticket (slow burn) | Burn rate > ~1-2 over 1-3 days | Steady erosion; fix this week |

Burn rate = observed error rate ÷ allowed error rate. Multi-window conditions (long and short window both true) avoid paging for a blip and stop paging soon after recovery. In CloudWatch, build this with metric math and composite alarms, or use Application Signals SLO burn-rate alarms.

**Choosing SLIs:** measure what users experience, as close to them as possible (ALB or API Gateway metrics, synthetic canaries, RUM), not CPU. A healthy CPU with a failing payment provider is still an outage.

### 1.9 The four golden signals

From Google's SRE practice, for every user-facing service:

| Signal | Question | AWS source examples |
|---|---|---|
| **Latency** | How long do requests take? Separate successful from failed latency | ALB `TargetResponseTime` p99, API Gateway `Latency`, Application Signals latency |
| **Traffic** | How much demand? | ALB `RequestCount`, Lambda `Invocations`, SQS `NumberOfMessagesSent` |
| **Errors** | What fraction fails, explicitly or implicitly (wrong content, too slow)? | `HTTPCode_Target_5XX_Count`, Lambda `Errors`, Step Functions `ExecutionsFailed` |
| **Saturation** | How full is the most constrained resource? | ECS `CPUUtilization`/`MemoryUtilization`, DynamoDB throttles, SQS `ApproximateAgeOfOldestMessage`, Lambda `ConcurrentExecutions` |

Related checklists: **RED** (Rate, Errors, Duration) for request-driven services and **USE** (Utilization, Saturation, Errors) for resources.

### 1.10 Alert fatigue

When on-call engineers receive 200 alerts a week and 190 need no action, they stop reading alerts. Then the real one is missed.

**Rules that work:**

1. **Page only on symptoms users feel** (SLO burn, availability, latency). Causes (high CPU, one task restarting) go to dashboards or tickets.
2. **Every page must be actionable**, with a linked runbook. If the response is "wait and see", it is not a page.
3. **Use composite alarms** to suppress child alarms during a known parent incident, and `M out of N` datapoints to ignore blips.
4. **Treat missing data deliberately** (`TreatMissingData`): `breaching` for heartbeat-style metrics, `notBreaching` for sparse error counts.
5. **Review alerts weekly**: delete or demote any alert that fired without action.
6. **Use anomaly detection** for metrics with daily/weekly seasonality instead of fixed thresholds.
7. **Route by severity**: page, chat channel, ticket, dashboard only.

### 1.11 Trade-offs and failure modes

| Trap | Effect | Fix |
|---|---|---|
| Logging everything at DEBUG in prod | Huge CloudWatch bill, slow queries | INFO by default, dynamic level, sampling of debug logs |
| No retention set | Logs kept forever, paid forever | Retention policy on every log group (IaC default) |
| 100% trace sampling at scale | Cost and overhead | Reservoir + rate, or tail sampling that keeps errors |
| Traces stop at the queue | Half the request invisible | Propagate context in message attributes |
| High-cardinality metric dimensions (user ID) | Metric count and cost explode | Put high-cardinality data in logs/traces, not metric dimensions |
| Dashboards nobody opens | False comfort | Start from SLOs; one service overview per team |

---

## 2. Real-world scenario

### "Parcelpath" and the 40-minute mystery

**The company:** Parcelpath, a delivery platform, runs 23 microservices on ECS and Lambda. Each team logged in its own format; some services used `print`.

**The problem:**

- A Monday incident: 7% of label-creation requests failed for 3 hours. On-call received 146 alarms (CPU, memory, task restarts, queue depth) across 9 services. Finding the cause took 2 hours 40 minutes.
- Root cause: a carrier API started returning HTTP 429 to the `carrier-gateway` service; retries backed up an SQS queue; label workers timed out.
- Searching logs required regex across 9 log groups; there was no common request ID.
- On-call engineers rated alerts "mostly noise" in a survey; median time-to-acknowledge was 19 minutes.

**The solution:**

| Problem | Change | Detail |
|---|---|---|
| No common format | Shared logging library: JSON, fixed field schema, `correlation_id`, `trace_id` | Rolled out by platform team; lint check in CI |
| No request path | OpenTelemetry auto-instrumentation, ADOT sidecar per ECS task, Lambda layer | Context carried in SQS message attributes |
| Unknown user impact | SLOs: label creation 99.5% success under 2 s, 28 days | Application Signals SLOs and burn-rate alarms |
| 146 alarms | Pages only on SLO burn; 120 resource alarms demoted to dashboards | Composite alarm per service |
| Debugging speed | Logs Insights saved queries by `correlation_id`; trace-to-logs links | Runbook per SLO |

**Outcome:** two months later the same carrier throttled again. One page fired (fast burn on the label SLO). The service map showed `carrier-gateway` red with 429 faults; one click opened its logs. Time to identify: 9 minutes. Weekly pages dropped from about 60 to 6, and time-to-acknowledge fell to 3 minutes.

**Lesson:** observability is a property you design in: shared conventions, propagated context and user-centred SLOs. Tools only display what the conventions make possible.

---

## 3. Commands

### 3.1 Lambda: JSON logs and active tracing

```bash
aws lambda update-function-configuration --function-name lab13-orders \
  --logging-config LogFormat=JSON,ApplicationLogLevel=INFO,SystemLogLevel=WARN \
  --tracing-config Mode=Active
```

- `LogFormat=JSON`: Lambda emits its platform logs and your standard logger output as JSON.
- `ApplicationLogLevel` / `SystemLogLevel`: drop lower-level lines before they are ingested (saves cost).
- `--tracing-config Mode=Active`: Lambda samples and sends traces to X-Ray. The function's role needs `xray:PutTraceSegments` and `xray:PutTelemetryRecords` (the `AWSXRayDaemonWriteAccess` managed policy).

### 3.2 Log retention and data protection

```bash
aws logs put-retention-policy --log-group-name /aws/lambda/lab13-orders --retention-in-days 14
aws logs describe-log-groups --query "logGroups[?!retentionInDays].logGroupName"   # groups kept forever
```

### 3.3 Logs Insights queries

```bash
QID=$(aws logs start-query \
  --log-group-names /aws/lambda/lab13-orders \
  --start-time $(date -u -d '-30 min' +%s) --end-time $(date -u +%s) \
  --query-string 'fields @timestamp, level, message, correlation_id, order_id
    | filter level = "ERROR"
    | sort @timestamp desc
    | limit 20' \
  --query queryId --output text)

sleep 5
aws logs get-query-results --query-id $QID
```

- `--log-group-names`: up to several log groups at once; this is how you search across services.
- `--start-time` / `--end-time`: epoch seconds.
- Insights auto-discovers JSON fields, so `level` and `correlation_id` are queryable without parsing.

More useful queries:

```
# All events for one request across services
fields @timestamp, @log, service, message | filter correlation_id = "c0a8-77e1" | sort @timestamp asc

# p50/p95/p99 duration per operation from structured logs
stats pct(duration_ms, 50), pct(duration_ms, 95), pct(duration_ms, 99) by operation

# Error rate per 5 minutes
stats sum(level = "ERROR") / count(*) * 100 as error_pct by bin(5m)
```

### 3.4 X-Ray: traces and service graph

```bash
aws xray get-trace-summaries \
  --start-time $(date -u -d '-15 min' +%s) --end-time $(date -u +%s) \
  --filter-expression 'service("lab13-orders") AND responsetime > 1' \
  --query "TraceSummaries[].[Id,ResponseTime,HasError,HasFault]" --output table
```

- `--filter-expression`: X-Ray's filter language. Other examples: `fault = true`, `http.status = 429`, `annotation.customer_tier = "gold"`.

```bash
aws xray batch-get-traces --trace-ids 1-6758a9f2-3b1c4f0e9a2d7e5b8c6f1a2d \
  --query "Traces[].Segments[].Document" --output text | head -c 2000

aws xray get-service-graph \
  --start-time $(date -u -d '-15 min' +%s) --end-time $(date -u +%s) \
  --query "Services[].[Name,Type,SummaryStatistics.TotalCount,SummaryStatistics.FaultStatistics.TotalCount]" \
  --output table
```

- `batch-get-traces`: full segment documents (JSON strings) for up to a handful of trace IDs per call.
- `get-service-graph`: the data behind the service map: nodes, edges and statistics.

```bash
aws xray create-sampling-rule --sampling-rule '{
  "RuleName": "lab13-checkout", "Priority": 100, "FixedRate": 0.5, "ReservoirSize": 5,
  "ServiceName": "*", "ServiceType": "*", "Host": "*", "HTTPMethod": "POST",
  "URLPath": "/checkout*", "ResourceARN": "*", "Version": 1}'
```

- `ReservoirSize`: traced requests per second before `FixedRate` applies. Lower `Priority` numbers are evaluated first.

### 3.5 Application Signals

```bash
aws application-signals start-discovery     # one-time: creates the service-linked role, enables discovery
aws application-signals list-services \
  --start-time $(date -u -d '-1 hour' +%s) --end-time $(date -u +%s)
```

Instrumentation itself happens in the workload (ADOT/CloudWatch agent for ECS/EKS/EC2, the Application Signals toggle or layer for Lambda). SLOs are easiest to create in the console the first time; then copy the definition into IaC.

### 3.6 An error-rate alarm with metric math

```bash
aws cloudwatch put-metric-alarm --alarm-name lab13-error-rate \
  --evaluation-periods 3 --datapoints-to-alarm 2 --threshold 5 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:lab13-alerts \
  --metrics '[
    {"Id":"e","MetricStat":{"Metric":{"Namespace":"AWS/Lambda","MetricName":"Errors",
      "Dimensions":[{"Name":"FunctionName","Value":"lab13-orders"}]},"Period":60,"Stat":"Sum"},"ReturnData":false},
    {"Id":"i","MetricStat":{"Metric":{"Namespace":"AWS/Lambda","MetricName":"Invocations",
      "Dimensions":[{"Name":"FunctionName","Value":"lab13-orders"}]},"Period":60,"Stat":"Sum"},"ReturnData":false},
    {"Id":"rate","Expression":"100 * e / i","Label":"error %","ReturnData":true}]'
```

- `--metrics`: metric math; only the expression with `ReturnData: true` is evaluated.
- `--datapoints-to-alarm 2` of `--evaluation-periods 3`: an "M out of N" rule that ignores single blips.
- `--treat-missing-data notBreaching`: no invocations means no alarm.

### 3.7 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws lambda update-function-configuration --logging-config --tracing-config` | JSON logs, log levels, active tracing |
| `aws logs put-retention-policy` | Stop paying to keep logs forever |
| `aws logs start-query` / `get-query-results` | Logs Insights from the CLI |
| `aws xray get-trace-summaries` / `batch-get-traces` | Find and read traces |
| `aws xray get-service-graph` | Service map data |
| `aws xray create-sampling-rule` | Control trace sampling |
| `aws application-signals start-discovery` / `list-services` | Application Signals |
| `aws cloudwatch put-metric-alarm --metrics` | Ratio and SLI alarms with metric math |

---

## 4. Hands-on lab

**Goal:** deploy a small Lambda that emits structured logs with a correlation ID, turn on tracing, generate traffic including failures, and debug it with Logs Insights and X-Ray.

**Cost:** within Free Tier for Lambda; X-Ray and CloudWatch Logs usage at this scale costs at most cents.

1. **Role.**

   ```bash
   export AWS_REGION=us-east-1
   ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
   aws iam create-role --role-name lab13-orders-role --assume-role-policy-document '{
     "Version":"2012-10-17","Statement":[{"Effect":"Allow",
     "Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
   aws iam attach-role-policy --role-name lab13-orders-role \
     --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
   aws iam attach-role-policy --role-name lab13-orders-role \
     --policy-arn arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess
   ```

2. **Code.** Save as `app.py`:

   ```python
   import json, logging, os, random, time, uuid

   logger = logging.getLogger()
   logger.setLevel(logging.INFO)

   def handler(event, context):
       cid = (event.get("headers") or {}).get("x-correlation-id") or str(uuid.uuid4())
       trace_id = os.environ.get("_X_AMZN_TRACE_ID", "")
       base = {"service": "orders", "version": os.environ.get("APP_VERSION", "dev"),
               "correlation_id": cid, "trace_id": trace_id,
               "order_id": event.get("order_id", "none")}
       start = time.time()
       time.sleep(random.uniform(0.05, 0.4))           # simulated work
       if event.get("order_id", "").endswith("7"):
           logger.error("payment failed", extra={**base, "error_code": "card_declined",
                                                  "duration_ms": int((time.time() - start) * 1000)})
           raise RuntimeError("payment failed")
       logger.info("order created", extra={**base, "duration_ms": int((time.time() - start) * 1000)})
       return {"statusCode": 201, "correlation_id": cid}
   ```

   With Lambda's JSON log format, keys passed in `extra` appear as top-level JSON fields.

3. **Deploy.**

   ```bash
   zip lab13.zip app.py
   aws lambda create-function --function-name lab13-orders --runtime python3.12 \
     --handler app.handler --zip-file fileb://lab13.zip \
     --role arn:aws:iam::$ACCOUNT_ID:role/lab13-orders-role \
     --environment Variables={APP_VERSION=1.0.0} \
     --logging-config LogFormat=JSON,ApplicationLogLevel=INFO,SystemLogLevel=WARN \
     --tracing-config Mode=Active
   aws logs create-log-group --log-group-name /aws/lambda/lab13-orders 2>/dev/null
   aws logs put-retention-policy --log-group-name /aws/lambda/lab13-orders --retention-in-days 1
   ```

   If `create-function` fails with "role cannot be assumed", wait 10 seconds for IAM propagation and retry.

4. **Generate traffic** (orders ending in 7 fail):

   ```bash
   for i in $(seq 100 160); do
     aws lambda invoke --function-name lab13-orders --cli-binary-format raw-in-base64-out \
       --payload "{\"order_id\":\"$i\",\"headers\":{\"x-correlation-id\":\"lab-$i\"}}" /dev/null >/dev/null
   done
   ```

5. **Find the errors** with the Logs Insights query in section 3.3. You should see six orders (107, 117, ..., 157) with `error_code=card_declined`.
6. **Follow one request.** Pick `lab-127` and query `filter correlation_id = "lab-127"`. Copy its `trace_id` value (the `Root=1-...` part).
7. **Open the trace.** In the X-Ray/CloudWatch traces console, search for that trace ID, or run `aws xray batch-get-traces` with it. Note the `Initialization` subsegment on cold starts.
8. **Latency analysis.** Run `get-trace-summaries` with `responsetime > 0.3` and compare the count with the total.
9. **Percentiles from logs.** Run `stats pct(duration_ms, 50), pct(duration_ms, 99) by bin(1m)` in Logs Insights.
10. **SLI alarm.** Create an SNS topic `lab13-alerts`, subscribe your email, and create the alarm in section 3.6. Re-run step 4 twice and watch the alarm go to `ALARM` (the failure rate is about 10%, above the 5% threshold).
11. **Reflect:** which of the four golden signals did you measure, and which one is missing?

## 5. Cleanup

```bash
aws cloudwatch delete-alarms --alarm-names lab13-error-rate
aws sns delete-topic --topic-arn arn:aws:sns:us-east-1:$ACCOUNT_ID:lab13-alerts
aws lambda delete-function --function-name lab13-orders
aws logs delete-log-group --log-group-name /aws/lambda/lab13-orders
aws xray delete-sampling-rule --rule-name lab13-checkout 2>/dev/null
aws iam detach-role-policy --role-name lab13-orders-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam detach-role-policy --role-name lab13-orders-role \
  --policy-arn arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess
aws iam delete-role --role-name lab13-orders-role
rm -f lab13.zip
```

X-Ray traces expire on their own (30 days) and need no cleanup. If you ran `start-discovery` for Application Signals it only created a service-linked role, which costs nothing.

## 6. Common mistakes

- **Free-text logs** that need regex to query. Emit JSON from day one.
- **Different field names per team** (`requestId`, `req_id`, `rid`). Agree on a schema.
- **Losing context at queues and event buses.** Propagate IDs in message attributes.
- **Alerting on causes** (CPU, memory) and paging people for them. Page on user-facing symptoms.
- **No log retention.** Every log group should have one, set by IaC.
- **High-cardinality metric dimensions** such as user ID or order ID. Put those in logs.
- **Tracing at 100% in production** without thinking about cost. Use sampling; keep errors via tail sampling if needed.
- **SLOs at 100%.** Nothing is 100% reliable; an SLO of 100% means zero error budget and frozen delivery.
- **Logging secrets and full PII.** Mask at the source.

## 7. Review questions

1. What can traces tell you that metrics cannot, and what can logs tell you that traces cannot?
2. Why should every log line contain both a correlation ID and a trace ID?
3. A service has an SLO of 99.9% over 30 days. How much error budget is that in minutes of full outage?
4. *Scenario:* on-call receives 300 alerts a week, mostly high CPU on individual ECS tasks that recover on their own. Customer complaints about slow checkout are noticed late. What do you change?
5. *Scenario:* traces for an order flow stop at the SQS queue; the ECS consumer's traces start as new, unrelated traces. Why, and how do you fix it?
6. When would you choose OpenTelemetry (ADOT) over the X-Ray SDK for a new service?
7. What does a burn rate of 10 mean, and why use two windows when alerting on it?
8. *Scenario:* CloudWatch Logs costs jumped 6x after a release. Which two settings do you check first?

<details>
<summary>Answers</summary>

1. Traces show where in a multi-service request time was spent and which hop failed; metrics only show aggregates per component. Logs carry detailed event context (error messages, business fields, every request rather than a sample) that traces usually omit.
2. Traces are sampled, so not every request has a trace; the correlation ID lets you find all logs for any request. The trace ID links logs to the trace when one exists, enabling one-click pivoting between them.
3. 0.1% of 30 days = 0.001 × 43,200 minutes = 43.2 minutes.
4. Demote per-task CPU alarms to dashboards; define SLOs for checkout latency and availability; page on SLO burn rate (multi-window); use composite alarms; add runbooks; review alerts weekly.
5. Trace context is not carried across the async boundary. Propagate it in SQS message attributes (the `AWSTraceHeader` system attribute for X-Ray, or `traceparent` with OpenTelemetry) and have the consumer extract it to continue the trace (or link spans).
6. Almost always for new services: OpenTelemetry is vendor-neutral, supports auto-instrumentation and metrics/logs as well as traces, is AWS's recommended path (X-Ray SDKs are moving to maintenance), and powers Application Signals.
7. You are consuming error budget 10 times faster than the rate that would exactly exhaust it at the end of the window. Requiring both a long and a short window to exceed the threshold avoids paging on brief spikes and stops alerting quickly once the problem is fixed.
8. The function or service log level (DEBUG left on) and the log retention/log class of the affected log groups; then look for a log-in-a-loop bug with a Logs Insights `stats count(*) by message`.

</details>

## Key takeaways

- Observability means answering new questions without shipping new code; it comes from linked metrics, logs and traces.
- Structured JSON logs with a shared schema, a correlation ID and a trace ID are the cheapest, highest-value step.
- Propagate context across every hop, especially asynchronous ones.
- Use OpenTelemetry (ADOT) for new instrumentation; X-Ray and Application Signals consume it on AWS.
- Define SLOs from the user's point of view, alert on error-budget burn, and page only on symptoms.
- Fewer, actionable alerts beat many noisy ones.

**Previous:** [Chapter 12 · Edge Security: WAF, Shield and Network Firewall](12-edge-security-waf-shield-firewall.md) · **Next:** [Chapter 14 · Fleet Operations with Systems Manager](14-fleet-operations-systems-manager.md)
