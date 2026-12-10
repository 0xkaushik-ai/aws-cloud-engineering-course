# Chapter 13 · Messaging: SQS, SNS and EventBridge

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Chapter 05 · IAM Fundamentals](../01-Foundation/05-iam-fundamentals.md), [Chapter 14 · Monitoring with CloudWatch and CloudTrail](../01-Foundation/14-monitoring-cloudwatch-and-cloudtrail.md), [Chapter 11 · Lambda Fundamentals](11-lambda-fundamentals.md), [Chapter 12 · API Gateway](12-api-gateway.md)
> **Exam relevance:** SAA-C03 (Domain 1 and 2: decoupling, resilient architectures), DVA-C02 (Domain 1: event-driven development, SQS/SNS APIs), SOA-C02 (monitoring queues, DLQs)

## Learning objectives

By the end of this chapter you can:

- Explain why asynchronous messaging makes systems more resilient and easier to scale.
- Choose between SQS standard and FIFO queues, and explain ordering, deduplication and throughput trade-offs.
- Tune visibility timeout, long polling, retention and delay, and explain what each does to the consumer.
- Configure a dead-letter queue, read from it and redrive messages back to the source.
- Build an SNS fan-out to several SQS queues and filter messages per subscriber.
- Create EventBridge buses, rules and event patterns, and schedule work with EventBridge Scheduler.
- Pick the right service (SQS, SNS, EventBridge, or a combination) for a given scenario.

---

## 1. Theory

### 1.1 Why decouple?

In a **tightly coupled** system, service A calls service B directly and waits for the answer. If B is slow, A is slow. If B is down, A fails. If A suddenly gets ten times the traffic, so does B, whether B can take it or not.

In a **decoupled** system, A writes a message to a middleman and moves on. B reads messages when it is ready.

```
Tightly coupled (synchronous)          Decoupled (asynchronous)

  Web ──HTTP──► Order service            Web ──► [ queue ] ──► Order service
   │                 │                    │       buffers        reads at its
   └── waits ────────┘                    └── returns 202        own pace
   B down = A fails                       B down = messages wait
```

Decoupling gives you four things:

| Benefit | What it means in practice |
|---|---|
| **Failure isolation** | A consumer crash doesn't lose work: messages stay in the queue until processed |
| **Load leveling** | A burst of 50,000 orders is absorbed by the queue; consumers drain it at a steady rate |
| **Independent scaling** | Producers and consumers scale separately (e.g. an Auto Scaling group on queue depth, Chapter 04) |
| **Extensibility** | New consumers subscribe to events without changing the producer |

The price: **eventual consistency** (the work happens "soon", not "now"), more moving parts to monitor, and the need for **idempotent** consumers, because most messaging services deliver **at least once**.

**Analogy:** a restaurant kitchen. Waiters (producers) pin order tickets on a rail (the queue). Cooks (consumers) take tickets when they have a free hand. A rush fills the rail, but no waiter stands at the stove waiting. SNS is the PA system that announces "table 12 is ready" to everyone who cares. EventBridge is the head waiter who reads every ticket and routes it by rules: desserts to pastry, drinks to the bar.

### 1.2 The three services at a glance

| | **SQS** | **SNS** | **EventBridge** |
|---|---|---|---|
| Model | Queue (pull) | Pub/sub topic (push) | Event bus with rules (push) |
| Consumers per message | One (whoever receives and deletes it) | Every subscriber | Every matching rule's targets (up to 5 targets per rule) |
| Persistence | Yes, up to 14 days | No (delivers and forgets; retries on failure) | No by default; optional **archive and replay** |
| Routing | None | Subscription **filter policies** | Rich **event patterns** on any field |
| Typical targets | Your code polls it; Lambda event source mapping | SQS, Lambda, HTTP(S), email, SMS, Firehose, mobile push | Lambda, SQS, SNS, Step Functions, API destinations (HTTP), other buses, many AWS services |
| Sources | Your code | Your code, many AWS services | Your code, 100+ AWS services (default bus), SaaS partners |
| Ordering | FIFO queues | FIFO topics | No ordering guarantee |

### 1.3 SQS fundamentals: the message lifecycle

SQS is the oldest AWS service (2004 beta, GA 2006). A queue is a regional, fully managed buffer that stores messages redundantly across multiple AZs.

```
 Producer          Queue                               Consumer
    │  SendMessage   │                                    │
    ├───────────────►│ message visible                    │
    │                │◄────────── ReceiveMessage ─────────┤
    │                │ message INVISIBLE for              │  process...
    │                │ VisibilityTimeout seconds          │
    │                │◄────────── DeleteMessage ──────────┤  (receipt handle)
    │                │ gone                               │
    │                │                                    │
    │                │  If no delete before the timeout:  │
    │                │  message becomes visible again,    │
    │                │  ApproximateReceiveCount + 1       │
```

Key points:

- **Receiving does not delete.** The consumer must call `DeleteMessage` with the **receipt handle** from that receive. Forgetting to delete is the classic "my messages are processed over and over" bug.
- **Receipt handles change on every receive.** Always delete with the newest one.
- **Max message size** was 256 KiB for a long time and AWS has since raised it (check the current value). For bigger payloads, store the body in S3 and send a pointer (the "claim check" pattern; the SQS Extended Client Library does this for Java and Python).
- **Retention** is configurable from 1 minute to 14 days (default 4 days). After that, messages are deleted silently.
- **Delay queues** (`DelaySeconds`, 0 to 900 seconds) hide new messages for a while after they're sent.

### 1.4 Standard vs FIFO queues

| | **Standard** | **FIFO** |
|---|---|---|
| Delivery | **At least once**: occasionally a message is delivered twice | **Exactly-once processing** within the deduplication interval |
| Ordering | **Best effort**: messages can arrive out of order | **Strict order** within a **message group** |
| Throughput | Nearly unlimited | Limited per queue (higher with batching and **high-throughput mode**; check current values) |
| Name | Any | Must end in `.fifo` |
| Deduplication | None | 5-minute window, by `MessageDeduplicationId` or content-based SHA-256 of the body |
| Use when | Throughput matters, consumers are idempotent | Order matters (bank ledger entries, stock updates per SKU), duplicates are harmful |

**Message groups** are the key to FIFO scaling. Ordering is guaranteed only *within* a `MessageGroupId`. While a message from group `customer-42` is in flight, no other message from that group is handed out, but messages from `customer-43` can be processed in parallel. One group ID for everything means one consumer at a time: a queue that is ordered but slow.

```
FIFO queue "orders.fifo"
  group customer-42:  [o1] [o2] [o3]   → processed in order, one at a time
  group customer-43:  [o7] [o8]        → in parallel with customer-42
  group customer-44:  [o9]             → in parallel too
```

**Exam tip:** "messages must be processed in order and exactly once" → FIFO. "Order per customer" → FIFO with `MessageGroupId = customerId`. "Unlimited throughput, duplicates acceptable" → standard.

### 1.5 Visibility timeout

The **visibility timeout** (default 30 s, max 12 hours) is how long a received message stays hidden from other consumers.

| Timeout too short | Timeout too long |
|---|---|
| Message reappears while still being processed; a second consumer processes it again (duplicates) | If the consumer crashes, the message is stuck invisible until the timeout expires (slow retries) |

Rules of thumb:

- Set it to comfortably more than your worst-case processing time.
- For long or variable jobs, have the consumer extend it with `ChangeMessageVisibility` as a "heartbeat".
- With Lambda as the consumer, AWS recommends a queue visibility timeout of at least **six times the function timeout** (Chapter 11), so retries after throttling don't create duplicates.
- Setting visibility to `0` on a message you can't handle releases it immediately for another consumer.

### 1.6 Short polling vs long polling

| | Short polling (`WaitTimeSeconds=0`) | Long polling (`WaitTimeSeconds` 1-20) |
|---|---|---|
| Behaviour | Queries a subset of SQS servers and returns immediately, often empty | Waits up to N seconds for a message to arrive; queries all servers |
| Empty responses | Many | Few |
| Cost | Higher (every empty receive is a billed request) | Lower |
| Latency | Immediate return | A message is returned as soon as it arrives |

Enable long polling on the queue (`ReceiveMessageWaitTimeSeconds=20`) or per call (`--wait-time-seconds 20`). There is almost never a reason to use short polling. Lambda's event source mapping long-polls for you.

### 1.7 Dead-letter queues and redrive

A **poison message** is one that always fails: malformed JSON, a deleted customer ID, a bug. Without protection it is received, fails, reappears, fails again, until retention expires, burning compute and hiding real work.

A **dead-letter queue (DLQ)** is a normal queue that the source queue's **redrive policy** points to:

```
                     maxReceiveCount = 3
 source queue ──receive #1 fail──► visible again
              ──receive #2 fail──► visible again
              ──receive #3 fail──► moved to ──► DLQ  ──► alarm on
                                                         ApproximateNumberOfMessagesVisible > 0
```

- `RedrivePolicy` on the **source**: `deadLetterTargetArn` and `maxReceiveCount`.
- `RedriveAllowPolicy` on the **DLQ** (optional): which source queues may use it.
- The DLQ must be the same type as the source (FIFO source → FIFO DLQ) and in the same account and region.
- Set the DLQ's retention to the maximum (14 days). A message's age is counted from its **original** enqueue time on standard queues, so a short DLQ retention can expire messages almost immediately.
- **Always alarm on the DLQ.** A DLQ nobody watches is a silent data-loss bucket.

**Redrive** moves messages from the DLQ back to the source queue (or another queue) once you've fixed the bug: in the console, or with `start-message-move-task`.

SNS subscriptions and EventBridge targets can also have their own DLQs (an SQS queue) for deliveries that fail after all retries. Lambda async invocations have DLQs and **destinations** (Chapter 11).

### 1.8 SNS: publish once, deliver to many

An **SNS topic** is a named channel. Publishers call `Publish`; SNS pushes a copy to every **subscription**. Protocols include `sqs`, `lambda`, `http`/`https`, `email`, `email-json`, `sms`, `firehose` and `application` (mobile push).

SNS stores nothing for later. If a subscriber endpoint is down, SNS retries according to a delivery policy (HTTP endpoints can be tuned; AWS-managed endpoints like SQS and Lambda get many retries), then drops the message or sends it to the subscription's DLQ.

### 1.9 The fan-out pattern: SNS to SQS

The most common messaging pattern on the exam:

```
                               ┌──► SQS "billing"   ──► billing workers
 Order service ──► SNS topic ──┼──► SQS "shipping"  ──► shipping workers   (filter: type = physical)
    Publish       "orders"     ├──► SQS "analytics" ──► batch job
                               └──► Lambda "notify-customer"
```

Why put a queue behind each subscriber instead of subscribing the workers directly?

- **Durability:** if shipping workers are down for an hour, their messages wait in their queue.
- **Independent pace and retry:** each consumer has its own visibility timeout, DLQ and scaling.
- **No coupling:** adding "fraud" is one new queue and one subscription; the order service doesn't change.

Two things must be configured for SNS → SQS:

1. The **queue policy** must allow `sns.amazonaws.com` to `sqs:SendMessage`, conditioned on `aws:SourceArn` = the topic ARN.
2. If the queue is encrypted with a **customer managed KMS key**, the key policy must let SNS use it. (The SQS-managed SSE key, SSE-SQS, needs no extra work.)

Turn on **raw message delivery** on SQS subscriptions if consumers want the original body rather than the SNS JSON envelope.

**SNS FIFO topics** (`.fifo`) preserve order and deduplicate, and fan out to SQS queues, so you can have ordered fan-out.

### 1.10 Message filtering

By default every subscriber gets every message. A **filter policy** on the subscription makes SNS drop messages the subscriber doesn't want, before delivery (you don't pay for SQS requests you'd otherwise discard).

```json
{
  "order_type": ["physical"],
  "amount": [{ "numeric": [">=", 100] }],
  "country": [{ "anything-but": ["US"] }]
}
```

- Keys are ANDed; values in one array are ORed.
- `FilterPolicyScope` is `MessageAttributes` (the default: filter on message attributes sent with `Publish`) or `MessageBody` (filter on fields in a JSON body).
- Operators include exact match, `prefix`, `suffix`, `anything-but`, `numeric` ranges, `exists`, and `equals-ignore-case`.
- Filter policy changes can take several minutes to take effect (eventual consistency). Wait before testing.

### 1.11 EventBridge: buses, rules and patterns

**Amazon EventBridge** (formerly CloudWatch Events) is a serverless **event router**. Its parts:

| Concept | What it is |
|---|---|
| **Event** | A JSON document with a standard envelope: `source`, `detail-type`, `detail`, `account`, `region`, `time`, `resources` |
| **Event bus** | Receives events. **Default bus**: AWS service events land here automatically. **Custom bus**: your applications' events. **Partner bus**: SaaS events (Zendesk, Datadog, etc.) |
| **Rule** | An event pattern (or schedule) plus up to 5 targets |
| **Target** | Where matching events go: Lambda, SQS, SNS, Step Functions, Kinesis, ECS tasks, API destinations, another bus (also cross-account or cross-region) |
| **Input transformer** | Reshapes the event before it reaches a target |
| **Archive / replay** | Stores events and replays them later (for recovery or testing) |
| **Schema registry** | Discovers and documents event structures, generates code bindings |

An event your app might put on a custom bus:

```json
{
  "source": "com.shopfast.orders",
  "detail-type": "OrderPlaced",
  "detail": { "orderId": "o-123", "total": 249.5, "country": "DE", "type": "physical" }
}
```

A rule's **event pattern** matches it:

```json
{
  "source": ["com.shopfast.orders"],
  "detail-type": ["OrderPlaced"],
  "detail": {
    "total": [{ "numeric": [">", 200] }],
    "country": [{ "anything-but": ["US"] }]
  }
}
```

Fields not mentioned are ignored; every mentioned field must match. Operators are similar to SNS filters (`prefix`, `suffix`, `anything-but`, `numeric`, `exists`, `wildcard`, `equals-ignore-case`, `$or`).

AWS events arrive on the default bus for free. For example, "EC2 instance state changed to stopped" has `source: aws.ec2`, `detail-type: EC2 Instance State-change Notification`. That makes EventBridge the standard way to react to things happening in your account (an IAM change detected via CloudTrail, a GuardDuty finding, an ECS task stopping).

**Targets need permission.** For Lambda, a resource-based policy allowing `events.amazonaws.com`; for SQS and SNS, a queue or topic policy; for most other targets, an IAM role EventBridge assumes. The console adds these for you; the CLI doesn't.

**EventBridge Pipes** (brief mention) connect one source (SQS, Kinesis, DynamoDB Streams...) to one target with optional filtering and enrichment, replacing glue Lambdas. Covered further in the Professional level.

### 1.12 Scheduling: EventBridge Scheduler

Two ways to run things on a schedule:

| | Scheduled **rules** (older) | **EventBridge Scheduler** (newer, recommended) |
|---|---|---|
| Expressions | `rate(5 minutes)`, `cron(0 12 * * ? *)` | `rate()`, `cron()`, plus one-time `at(2026-12-24T09:00:00)` |
| Time zones | UTC only | Any IANA time zone, with daylight saving handled |
| Scale | Limited number of rules per bus | Millions of schedules per account |
| Targets | Rule targets | Templated targets (Lambda, SQS, SNS, Step Functions...) plus "universal targets" for 6,000+ API actions |
| Extras | | Flexible time windows, retry policy, DLQ, auto-delete after a one-time run |

Scheduler always needs an **execution role** that trusts `scheduler.amazonaws.com` and is allowed to call the target. Use it for "send a reminder in 24 hours", "nightly report at 02:00 Europe/Berlin" and replacing cron on EC2.

AWS cron has six fields: `minutes hours day-of-month month day-of-week year`, and one of day-of-month / day-of-week must be `?`.

### 1.13 Choosing between them

```
Need a buffer so one consumer can process work at its own pace?  ──► SQS
Need the SAME message delivered to several independent consumers? ──► SNS (+ SQS per consumer)
Need routing on event CONTENT, AWS service events, SaaS events,
  cross-account buses, archive/replay or schema discovery?         ──► EventBridge
Need strict order?                                                 ──► SQS FIFO / SNS FIFO (not EventBridge)
Need very high fan-out throughput with low latency?                ──► SNS (EventBridge has per-account PutEvents quotas; check current)
Need to run something at a time or interval?                       ──► EventBridge Scheduler
Need ordered, replayable streams with multiple readers?            ──► Kinesis (Senior chapter 07)
```

Common combinations: **SNS → SQS** fan-out; **EventBridge → SQS** (rule routes, queue buffers for a slow consumer); **SQS → Lambda** worker; **S3 event → EventBridge → several targets**.

When NOT to use messaging: when the user needs the answer now (a login, a price check). Don't put a queue between a web page and a lookup that must return synchronously; you just add latency and complexity.

### 1.14 Monitoring and cost

Key CloudWatch metrics (namespace `AWS/SQS`, 1-minute resolution, Chapter 15):

| Metric | Watch for |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Backlog growing: scale consumers. On a DLQ: anything above 0 |
| `ApproximateAgeOfOldestMessage` | Messages waiting too long: consumers stuck or too slow |
| `NumberOfEmptyReceives` | High value = short polling wasting money |
| `NumberOfMessagesSent` / `NumberOfMessagesDeleted` | Throughput in vs out |

SNS: `NumberOfNotificationsFailed`, `NumberOfNotificationsFilteredOut`. EventBridge: `Invocations`, `FailedInvocations`, `MatchedEvents`.

Pricing model (check current values): SQS and SNS charge per request (with a free tier of roughly a million requests a month each); each 64 KiB chunk of a payload counts as one request. EventBridge charges per custom event published; AWS service events on the default bus are free. Scheduler charges per invocation with a monthly free allowance. Everything in this chapter's lab costs a few cents at most.

---

## 2. Real-world scenario

### "ParcelPilot" stops losing orders on sale day

**The company:** ParcelPilot is a logistics marketplace. Its checkout API (API Gateway + Lambda) called four services synchronously for every order: payment capture, warehouse reservation, email confirmation and an analytics write.

**The problem:**

- Normal load: ~40 orders a minute. Flash sale: ~3,000 a minute.
- The warehouse service, an old system on two EC2 instances, handles at most ~200 requests a minute. On sale day it timed out, the checkout Lambda timed out after 29 seconds behind API Gateway, and ~18% of orders failed.
- The email provider had a 2-hour outage once; checkouts failed during it even though email is not critical.
- Marketing wanted a "big order" alert for orders over 500 EUR outside Germany, which meant yet another synchronous call.

**The solution:**

| Problem | Solution | Concept |
|---|---|---|
| Checkout waits on four services | Checkout captures payment, then publishes `OrderPlaced` to an EventBridge custom bus and returns `202` | Decoupling |
| Warehouse can't absorb bursts | Rule → SQS queue `warehouse` with long polling; workers drain it at 200/min; backlog alarms | Load leveling |
| Email outage breaks checkout | Rule → SQS `email` → Lambda; outage just grows the backlog | Failure isolation |
| Malformed orders retried forever | DLQs with `maxReceiveCount=5`, alarm on DLQ depth, redrive after fixes | DLQ and redrive |
| "Big foreign order" alert | Rule pattern `total > 500` and `country anything-but DE` → SNS → Slack webhook / email | Content-based routing |
| Per-customer stock updates must stay ordered | SQS FIFO with `MessageGroupId = sku` for inventory adjustments | FIFO groups |
| Abandoned-cart reminders | Scheduler one-time `at()` schedule per cart, auto-deleted after running | Scheduler |

**Outcome:** the next flash sale peaked at 3,400 orders a minute with zero failed checkouts. The warehouse queue peaked at ~95,000 messages and drained in about eight hours, well within the shipping SLA. The new messaging cost was under 20 USD for the month.

**Lesson:** the slowest dependency should never set the speed of your front door. Put a queue in front of anything that can be done later, and make every consumer idempotent.

---

## 3. Commands

All commands use `us-east-1` from your default profile. Replace `123456789012` with your account ID (`aws sts get-caller-identity`).

```bash
export AWS_REGION=us-east-1
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
```

### 3.1 Create a queue with a DLQ

```bash
# 1. The DLQ first, with maximum retention (14 days = 1209600 s)
DLQ_URL=$(aws sqs create-queue --queue-name orders-dlq \
  --attributes MessageRetentionPeriod=1209600 \
  --query QueueUrl --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url $DLQ_URL \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
```

- `--attributes`: a map of queue attributes. All values are strings.
- `get-queue-attributes --attribute-names QueueArn`: most other APIs want the ARN, not the URL.

The redrive policy is a JSON string *inside* the attributes map, so build it in a file:

```bash
cat > orders-attrs.json <<EOF
{
  "VisibilityTimeout": "60",
  "ReceiveMessageWaitTimeSeconds": "20",
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"$DLQ_ARN\",\"maxReceiveCount\":\"3\"}"
}
EOF

QUEUE_URL=$(aws sqs create-queue --queue-name orders \
  --attributes file://orders-attrs.json --query QueueUrl --output text)
echo $QUEUE_URL
```

```
https://sqs.us-east-1.amazonaws.com/123456789012/orders
```

- `VisibilityTimeout=60`: messages stay hidden 60 s after each receive.
- `ReceiveMessageWaitTimeSeconds=20`: long polling by default for every receive.
- `RedrivePolicy`: after 3 receives without a delete, the message moves to `orders-dlq`.

### 3.2 Send, receive, delete

```bash
aws sqs send-message --queue-url $QUEUE_URL \
  --message-body '{"orderId":"o-1","total":42}' \
  --message-attributes 'type={DataType=String,StringValue=physical}'
```

- `--message-attributes`: typed metadata (String, Number, Binary) separate from the body; consumers can read it without parsing the body.
- Optional `--delay-seconds 0-900` delays this one message.

```bash
aws sqs receive-message --queue-url $QUEUE_URL \
  --max-number-of-messages 10 --wait-time-seconds 20 \
  --attribute-names ApproximateReceiveCount --message-attribute-names All
```

```json
{
  "Messages": [{
    "MessageId": "8b1f...",
    "ReceiptHandle": "AQEB...long...",
    "MD5OfBody": "...",
    "Body": "{\"orderId\":\"o-1\",\"total\":42}",
    "Attributes": { "ApproximateReceiveCount": "1" },
    "MessageAttributes": { "type": { "StringValue": "physical", "DataType": "String" } }
  }]
}
```

- `--max-number-of-messages`: 1 to 10 per call.
- `--wait-time-seconds`: long polling for this call (overrides the queue default).
- `--attribute-names ApproximateReceiveCount`: how many times it's been received; useful to spot poison messages.

Process it, then delete with the receipt handle:

```bash
aws sqs delete-message --queue-url $QUEUE_URL --receipt-handle "AQEB...long..."
```

Extend the timeout while a long job runs (heartbeat), or set `0` to release it now:

```bash
aws sqs change-message-visibility --queue-url $QUEUE_URL \
  --receipt-handle "AQEB...long..." --visibility-timeout 300
```

### 3.3 FIFO queue

```bash
FIFO_URL=$(aws sqs create-queue --queue-name stock.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true \
  --query QueueUrl --output text)

aws sqs send-message --queue-url $FIFO_URL \
  --message-body '{"sku":"A-100","delta":-1}' \
  --message-group-id A-100
```

- `FifoQueue=true`: only settable at creation; the name must end in `.fifo`.
- `ContentBasedDeduplication=true`: SQS derives the deduplication ID from a SHA-256 of the body, so an identical body sent twice within 5 minutes is accepted but delivered once. Without it you must pass `--message-deduplication-id`.
- `--message-group-id`: required on FIFO; order is kept per group.

### 3.4 Inspect queue health

```bash
aws sqs get-queue-attributes --queue-url $QUEUE_URL \
  --attribute-names ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible RedrivePolicy
```

- `ApproximateNumberOfMessages`: visible backlog.
- `ApproximateNumberOfMessagesNotVisible`: in flight (received, not yet deleted).

Alarm on the DLQ (CloudWatch alarms as in Foundation Chapter 14):

```bash
aws cloudwatch put-metric-alarm --alarm-name orders-dlq-not-empty \
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-dlq \
  --statistic Maximum --period 60 --evaluation-periods 1 \
  --threshold 0 --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching
```

Add `--alarm-actions <sns-topic-arn>` to get notified.

### 3.5 Redrive from the DLQ

```bash
aws sqs start-message-move-task --source-arn $DLQ_ARN
aws sqs list-message-move-tasks --source-arn $DLQ_ARN
```

- `--source-arn`: the DLQ. Without `--destination-arn`, messages go back to the queue(s) they came from.
- `--max-number-of-messages-per-second`: optional rate limit so you don't flood a just-fixed consumer.
- `cancel-message-move-task --task-handle ...` stops a running move.

### 3.6 SNS topic and SQS subscription with a filter

```bash
TOPIC_ARN=$(aws sns create-topic --name orders-topic --query TopicArn --output text)
```

Allow the topic to write to the queue. Queue policy `sns-to-sqs.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "sns.amazonaws.com" },
    "Action": "sqs:SendMessage",
    "Resource": "arn:aws:sqs:us-east-1:123456789012:orders",
    "Condition": { "ArnEquals": { "aws:SourceArn": "arn:aws:sns:us-east-1:123456789012:orders-topic" } }
  }]
}
```

The `Policy` attribute is also a string inside JSON. `jq` does the escaping:

```bash
jq -n --arg p "$(cat sns-to-sqs.json)" '{Policy: $p}' > policy-attr.json
aws sqs set-queue-attributes --queue-url $QUEUE_URL --attributes file://policy-attr.json
```

- `set-queue-attributes` **replaces** the whole `Policy`. To allow several topics, put several statements in one document.

Subscribe with raw delivery and a filter policy:

```bash
QUEUE_ARN=arn:aws:sqs:us-east-1:$ACCOUNT:orders
aws sns subscribe --topic-arn $TOPIC_ARN --protocol sqs \
  --notification-endpoint $QUEUE_ARN \
  --attributes '{"RawMessageDelivery":"true","FilterPolicy":"{\"type\":[\"physical\"]}"}' \
  --return-subscription-arn
```

- `--protocol sqs` with `--notification-endpoint` = the **queue ARN** (not the URL).
- `RawMessageDelivery`: deliver the original body without the SNS envelope.
- `FilterPolicy`: only messages whose `type` attribute is `physical`.
- `--return-subscription-arn`: print the ARN even though SQS subscriptions confirm immediately.

Publish:

```bash
aws sns publish --topic-arn $TOPIC_ARN \
  --message '{"orderId":"o-2"}' \
  --message-attributes '{"type":{"DataType":"String","StringValue":"physical"}}'

aws sns publish --topic-arn $TOPIC_ARN \
  --message '{"orderId":"o-3"}' \
  --message-attributes '{"type":{"DataType":"String","StringValue":"digital"}}'
```

Only `o-2` reaches the queue. Change the filter later:

```bash
aws sns set-subscription-attributes --subscription-arn <sub-arn> \
  --attribute-name FilterPolicy --attribute-value '{"type":["physical","gift"]}'
```

Filter on the body instead of attributes:

```bash
aws sns set-subscription-attributes --subscription-arn <sub-arn> \
  --attribute-name FilterPolicyScope --attribute-value MessageBody
```

### 3.7 EventBridge: custom bus, rule, target

```bash
aws events create-event-bus --name shop-bus
```

Test a pattern locally before you deploy it:

```bash
aws events test-event-pattern \
  --event-pattern '{"source":["com.shop.orders"],"detail":{"total":[{"numeric":[">",200]}]}}' \
  --event '{"id":"1","account":"123456789012","source":"com.shop.orders","time":"2026-12-10T10:00:00Z","region":"us-east-1","resources":[],"detail-type":"OrderPlaced","detail":{"total":250}}'
```

```json
{ "Result": true }
```

- `test-event-pattern` needs a complete event envelope (`id`, `account`, `source`, `time`, `region`, `resources`, `detail-type`).

Create the rule and send matches to the queue:

```bash
aws events put-rule --name big-orders --event-bus-name shop-bus \
  --event-pattern '{"source":["com.shop.orders"],"detail-type":["OrderPlaced"],"detail":{"total":[{"numeric":[">",200]}]}}' \
  --state ENABLED

aws events put-targets --rule big-orders --event-bus-name shop-bus \
  --targets "Id=big-orders-queue,Arn=$QUEUE_ARN"
```

- `--event-bus-name`: omit for the default bus.
- `--targets Id=...,Arn=...`: `Id` is your label for the target (unique per rule). Add `RoleArn=` for targets that need a role, `DeadLetterConfig={Arn=...}` and `RetryPolicy={...}` for failed deliveries.

The queue policy must also allow `events.amazonaws.com` with `aws:SourceArn` = the rule ARN (`arn:aws:events:us-east-1:<account>:rule/shop-bus/big-orders`). Add it as a second statement in the policy from 3.6.

Publish an event:

```bash
aws events put-events --entries '[{
  "Source": "com.shop.orders",
  "DetailType": "OrderPlaced",
  "Detail": "{\"orderId\":\"o-9\",\"total\":250}",
  "EventBusName": "shop-bus"
}]'
```

```json
{ "FailedEntryCount": 0, "Entries": [{ "EventId": "4f1c..." }] }
```

- `Detail` is a JSON **string**. Always check `FailedEntryCount`: `put-events` can partly fail and still return success.

Archive everything on the bus for 7 days, for replay later:

```bash
aws events create-archive --archive-name shop-archive \
  --event-source-arn arn:aws:events:us-east-1:$ACCOUNT:event-bus/shop-bus \
  --retention-days 7
```

### 3.8 EventBridge Scheduler

Scheduler role trust policy, `scheduler-trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "scheduler.amazonaws.com" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "aws:SourceAccount": "123456789012" } }
  }]
}
```

```bash
aws iam create-role --role-name lab13-scheduler-role \
  --assume-role-policy-document file://scheduler-trust.json
aws iam put-role-policy --role-name lab13-scheduler-role --policy-name send-to-orders \
  --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"sqs:SendMessage\",\"Resource\":\"$QUEUE_ARN\"}]}"
```

A one-time schedule 10 minutes from now that deletes itself after running:

```bash
AT=$(date -u -d '+10 minutes' +%Y-%m-%dT%H:%M:%S)      # macOS: date -u -v+10M +%Y-%m-%dT%H:%M:%S
aws scheduler create-schedule --name cart-reminder-o9 \
  --schedule-expression "at($AT)" \
  --schedule-expression-timezone UTC \
  --flexible-time-window Mode=OFF \
  --target "{\"Arn\":\"$QUEUE_ARN\",\"RoleArn\":\"arn:aws:iam::$ACCOUNT:role/lab13-scheduler-role\",\"Input\":\"{\\\"remind\\\":\\\"o-9\\\"}\"}" \
  --action-after-completion DELETE
```

- `--schedule-expression`: `at(yyyy-mm-ddThh:mm:ss)`, `rate(1 hour)` or `cron(0 2 * * ? *)`.
- `--schedule-expression-timezone`: IANA name, e.g. `Europe/Berlin`.
- `--flexible-time-window Mode=OFF`: run at the exact time. `Mode=FLEXIBLE,MaximumWindowInMinutes=15` spreads load.
- `--target`: target ARN, role and the input payload.
- `--action-after-completion DELETE`: clean up one-time schedules automatically.

A recurring one:

```bash
aws scheduler create-schedule --name nightly-report \
  --schedule-expression "cron(0 2 * * ? *)" \
  --schedule-expression-timezone Europe/Berlin \
  --flexible-time-window Mode=FLEXIBLE,MaximumWindowInMinutes=15 \
  --target "{\"Arn\":\"$QUEUE_ARN\",\"RoleArn\":\"arn:aws:iam::$ACCOUNT:role/lab13-scheduler-role\",\"Input\":\"{\\\"job\\\":\\\"report\\\"}\"}"
```

### 3.9 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws sqs create-queue --queue-name --attributes` | Create a standard or FIFO queue |
| `aws sqs get-queue-url` / `get-queue-attributes` | Look up URL, ARN, depth, settings |
| `aws sqs set-queue-attributes` | Change timeout, polling, redrive, policy |
| `aws sqs send-message` / `send-message-batch` | Produce messages |
| `aws sqs receive-message --wait-time-seconds 20` | Consume with long polling |
| `aws sqs delete-message --receipt-handle` | Acknowledge a processed message |
| `aws sqs change-message-visibility` | Extend or release a message |
| `aws sqs start-message-move-task` | Redrive a DLQ |
| `aws sqs purge-queue` / `delete-queue` | Empty or remove a queue |
| `aws sns create-topic` / `delete-topic` | Manage topics |
| `aws sns subscribe` / `unsubscribe` | Manage subscriptions |
| `aws sns set-subscription-attributes` | Filter policy, raw delivery, DLQ |
| `aws sns publish` | Send a message to all subscribers |
| `aws events create-event-bus` / `delete-event-bus` | Custom buses |
| `aws events put-rule` / `put-targets` | Route events |
| `aws events test-event-pattern` | Check a pattern against a sample event |
| `aws events put-events` | Publish custom events |
| `aws events create-archive` / `start-replay` | Archive and replay events |
| `aws scheduler create-schedule` / `delete-schedule` | One-time and recurring schedules |

---

## 4. Hands-on lab

**Goal:** build an order pipeline with SNS fan-out, filtering, a DLQ you deliberately fill and redrive, an EventBridge rule and a one-time schedule. Cost: a few cents at most, mostly inside the free tier.

1. **Variables.** Run the `export AWS_REGION` and `ACCOUNT=` lines from section 3.
2. **Queues.** Create `orders-dlq` and `orders` exactly as in 3.1. Then create a second plain queue `analytics` (`aws sqs create-queue --queue-name analytics`) and save its URL and ARN.
3. **Topic and policies.** Create `orders-topic` (3.6). Write one queue policy per queue allowing `sns.amazonaws.com` from the topic; for `orders`, add a second statement allowing `events.amazonaws.com` from the rule ARN `arn:aws:events:us-east-1:<account>:rule/shop-bus/big-orders`. Apply with `jq` + `set-queue-attributes`.
4. **Fan-out.** Subscribe `orders` with the filter `{"type":["physical"]}` and raw delivery; subscribe `analytics` with no filter.
5. **Publish and verify filtering.** Publish one `physical` and one `digital` message (3.6). Wait a few seconds, then `receive-message` on each queue. Expected: `analytics` has both, `orders` has only the physical one. Delete what you received.
6. **Poison message and DLQ.** Send `{"orderId":"bad"}` to `orders`. Receive it **three times without deleting**, waiting just over 60 s between receives (the visibility timeout). On the next receive attempt it is gone from `orders`. Check `aws sqs get-queue-attributes --queue-url $DLQ_URL --attribute-names ApproximateNumberOfMessages`: it shows `1`.
7. **Alarm.** Create the `orders-dlq-not-empty` alarm (3.4). After a few minutes, `aws cloudwatch describe-alarms --alarm-names orders-dlq-not-empty --query "MetricAlarms[].StateValue"` returns `ALARM`.
8. **Redrive.** `start-message-move-task --source-arn $DLQ_ARN`, then `list-message-move-tasks` until `Status` is `COMPLETED`. Receive from `orders` and this time delete the message.
9. **EventBridge.** Create `shop-bus`, test the pattern with `test-event-pattern`, create rule `big-orders` and its target (3.7). Put one event with `total: 250` and one with `total: 50`. Only the 250 one arrives in `orders`. Look at the body: it's the full EventBridge envelope.
10. **Scheduler.** Create the role and the one-time schedule (3.8). After 10 minutes, receive from `orders` and find `{"remind":"o-9"}`. Run `aws scheduler list-schedules` and confirm the schedule deleted itself.
11. **Reflect.** Which of your consumers would need to be idempotent in production, and how would you make them so (hint: store processed `orderId`s with a conditional write in DynamoDB, Chapter 07)?

## 5. Cleanup

Delete in dependency order: schedules and rules first (they send to the queues), then subscriptions and topics, then queues, then IAM.

```bash
# Scheduler (the one-time schedule may already be gone)
aws scheduler delete-schedule --name cart-reminder-o9 2>/dev/null
aws scheduler delete-schedule --name nightly-report 2>/dev/null
aws iam delete-role-policy --role-name lab13-scheduler-role --policy-name send-to-orders
aws iam delete-role --role-name lab13-scheduler-role

# EventBridge: targets, rule, archive, bus
aws events remove-targets --rule big-orders --event-bus-name shop-bus --ids big-orders-queue
aws events delete-rule --name big-orders --event-bus-name shop-bus
aws events delete-archive --archive-name shop-archive 2>/dev/null
aws events delete-event-bus --name shop-bus

# SNS: deleting the topic also deletes its subscriptions
aws sns delete-topic --topic-arn $TOPIC_ARN

# Alarm
aws cloudwatch delete-alarms --alarm-names orders-dlq-not-empty

# SQS (source queue before its DLQ)
aws sqs delete-queue --queue-url $QUEUE_URL
aws sqs delete-queue --queue-url $(aws sqs get-queue-url --queue-name analytics --query QueueUrl --output text)
aws sqs delete-queue --queue-url $(aws sqs get-queue-url --queue-name stock.fifo --query QueueUrl --output text) 2>/dev/null
aws sqs delete-queue --queue-url $DLQ_URL

# Local files
rm -f orders-attrs.json sns-to-sqs.json policy-attr.json scheduler-trust.json
```

Verify:

```bash
aws sqs list-queues
aws sns list-topics
aws events list-event-buses --query "EventBuses[].Name"     # only "default"
aws scheduler list-schedules --query "Schedules[].Name"
```

Nothing in this chapter bills by the hour; idle queues, topics and buses cost nothing. But a forgotten recurring schedule or a producer loop keeps generating billed requests, so delete them.

## 6. Common mistakes

- **Not deleting messages after processing.** They reappear after the visibility timeout and get processed again, then land in the DLQ.
- **Visibility timeout shorter than processing time.** Two consumers process the same message. With Lambda, use at least six times the function timeout.
- **Short polling in a tight loop.** Thousands of empty, billed receives. Set `ReceiveMessageWaitTimeSeconds=20`.
- **Assuming exactly-once on a standard queue.** It's at least once. Make consumers idempotent.
- **One `MessageGroupId` for the whole FIFO queue.** Strict order, but no parallelism at all.
- **A DLQ with default 4-day retention, or no alarm on it.** Failed messages expire unseen.
- **Forgetting the queue policy for SNS or EventBridge.** The subscription or rule looks fine, but nothing arrives. EventBridge shows it as `FailedInvocations`.
- **Encrypting the queue with a customer managed KMS key without granting SNS/EventBridge use of the key.** Same symptom: silent non-delivery.
- **Ignoring `FailedEntryCount` from `put-events`.** Partial failures return HTTP 200.
- **Expecting EventBridge to preserve order.** It doesn't. Use FIFO SQS/SNS for ordering.
- **Testing a new SNS filter policy immediately.** Changes take minutes to propagate.

## 7. Review questions

1. What is the difference between SQS visibility timeout and message retention period?
2. A consumer occasionally takes 4 minutes to process a message, but the queue's visibility timeout is 30 seconds. What symptom will you see, and what are two fixes?
3. *Scenario:* An e-commerce site must process payment events for each customer in the order they occurred, but different customers can be processed in parallel. Which SQS configuration meets this?
4. *Scenario:* When an order is placed, the billing, shipping and analytics teams each need a copy, and each team's service may be offline for maintenance for up to an hour. Which architecture is most resilient?
5. *Scenario:* A company wants to trigger a Lambda function whenever any EC2 instance in the account is stopped, and also route its own application events by the value of a `priority` field. Which service fits both, and why?
6. *Scenario:* An application's SQS costs are high and CloudWatch shows `NumberOfEmptyReceives` far above `NumberOfMessagesReceived`. What is the cheapest fix?
7. Messages that fail repeatedly are blocking a queue's consumers. What should you configure, and what must you also set up so the problem doesn't go unnoticed?
8. You need to send each user a reminder exactly 24 hours after signup, for millions of users, in their local time zone. Which service, and which expression type?

<details>
<summary>Answers</summary>

1. Visibility timeout is how long a *received* message stays hidden from other consumers (default 30 s, max 12 h). Retention is how long an *unprocessed* message is kept in the queue before SQS deletes it (1 min to 14 days, default 4 days).
2. The message becomes visible again during processing and is processed twice (duplicates, and eventually it may hit `maxReceiveCount` and land in the DLQ). Fixes: raise the queue's visibility timeout above the worst-case processing time, or have the consumer call `ChangeMessageVisibility` as a heartbeat. Also make the consumer idempotent.
3. A FIFO queue with `MessageGroupId` set to the customer ID. Order is kept per customer; different groups are processed in parallel.
4. SNS topic fan-out to one SQS queue per team (SNS → SQS). Each queue buffers its team's messages while their service is down, with its own DLQ.
5. EventBridge. EC2 state changes arrive on the default bus automatically, and event patterns can match on any field in the event detail, such as `priority`.
6. Enable long polling: set `ReceiveMessageWaitTimeSeconds` to 20 on the queue (or `WaitTimeSeconds` per receive).
7. A dead-letter queue via a redrive policy with an appropriate `maxReceiveCount`. Also set a long retention on the DLQ and a CloudWatch alarm on its `ApproximateNumberOfMessagesVisible > 0`; redrive after the fix.
8. EventBridge Scheduler, with a one-time `at()` schedule per user, `--schedule-expression-timezone` set to the user's zone and `--action-after-completion DELETE`. Scheduler scales to millions of schedules, unlike scheduled rules.

</details>

## Key takeaways

- Decoupling with messaging isolates failures, levels load and lets each part scale on its own, at the price of eventual consistency and idempotent consumers.
- **SQS** buffers work for one consumer group; **SNS** copies a message to many; **EventBridge** routes events by content and is where AWS service events arrive.
- Standard queues are at-least-once and unordered; FIFO queues give order per message group and deduplication with limited throughput.
- Tune visibility timeout to processing time, always long-poll, always add a DLQ with an alarm, and redrive after fixing.
- SNS → SQS fan-out is the default pattern for "several independent consumers"; filter policies keep each queue to what it needs.
- Every push into a queue or topic needs a resource policy (and KMS key permissions if you use a customer managed key).
- Use EventBridge Scheduler, not cron on a server, for timed and one-time work.

**Previous:** [Chapter 12 · API Gateway](12-api-gateway.md) · **Next:** [Chapter 14 · IAM in Depth: Roles, STS and Policy Evaluation](14-iam-in-depth.md)
