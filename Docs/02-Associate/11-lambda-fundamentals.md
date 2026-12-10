# Chapter 11 · Lambda Fundamentals

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Chapter 05 · IAM Fundamentals](../01-Foundation/05-iam-fundamentals.md), [Chapter 14 · Monitoring with CloudWatch and CloudTrail](../01-Foundation/14-monitoring-cloudwatch-and-cloudtrail.md), [Chapter 01 · Custom VPC Design](01-custom-vpc-design.md), [Chapter 09 · S3 Advanced](09-s3-advanced.md)
> **Exam relevance:** SAA-C03 (Domain 2: resilient architectures, Domain 3: high-performing architectures), DVA-C02 (Domain 1: development with AWS services, Domain 4: troubleshooting), SOA-C02 (monitoring and performance tuning)

## Learning objectives

By the end of this chapter you can:

- Explain the Lambda execution model: execution environments, the Init/Invoke/Shutdown lifecycle, and why cold starts happen.
- Write a handler and know what the `event` and `context` objects contain.
- Tell synchronous, asynchronous and poll-based (event source mapping) invocations apart, and know how each one retries.
- Build a least-privilege execution role and a resource-based policy that lets another service invoke your function.
- Tune memory, CPU, timeout and ephemeral storage, and explain how they drive cost.
- Use reserved and provisioned concurrency, and know when SnapStart is the better tool.
- Package shared code as layers, configure environment variables, and release safely with versions and weighted aliases.
- Route async failures with destinations and dead-letter queues.
- Deploy a function from a zip with the CLI and read its logs.

---

## 1. Theory

### 1.1 What Lambda is

**AWS Lambda runs your code in response to events, without you managing servers.** You upload a function, say what memory it needs, and connect it to an event source. AWS finds capacity, starts an isolated environment, runs your handler, scales out when more events arrive, and bills you per request plus per millisecond of compute.

What you still own (shared responsibility, Foundation Chapter 01):

| AWS manages | You manage |
|---|---|
| Servers, OS patching, the runtime patch level (for managed runtimes) | Your code and its dependencies |
| Scaling, placement across AZs, health of the fleet | The execution role and who may invoke the function |
| The Firecracker microVM isolation between customers | Memory, timeout, concurrency settings |
| Log delivery plumbing to CloudWatch | What you log, and how long logs are kept |

Lambda is **regional and multi-AZ by default**. You don't pick AZs unless you attach the function to a VPC, in which case it uses the subnets you give it (give it at least two AZs).

### 1.2 The execution model

Each invocation runs inside an **execution environment**: a Firecracker microVM with your runtime, your code, a writable `/tmp`, and the memory you configured. Environments are reused between invocations but never shared between concurrent requests: **one environment handles one request at a time**.

```
         Init phase (cold start)              Invoke phase           Shutdown
 ┌───────────────────────────────────┐ ┌──────────────────────┐ ┌─────────────┐
 │ download code/layers              │ │ handler(event, ctx)  │ │ runtime and │
 │ start extensions                  │ │ handler(event, ctx)  │ │ extensions  │
 │ start runtime (Python, Node...)   │ │ handler(event, ctx)  │ │ get a stop  │
 │ run code OUTSIDE the handler      │ │   ... reused (warm)  │ │ signal      │
 │ (imports, SDK clients, DB conns)  │ │                      │ │             │
 └───────────────────────────────────┘ └──────────────────────┘ └─────────────┘
   happens once per environment          happens per request      after idle time
```

Consequences you must design for:

- **Code outside the handler runs once per environment.** Create SDK clients and database connections there, and they are reused by every warm invocation.
- **`/tmp` and global variables survive between invocations in the same environment**, but you can never rely on it. Use them as a cache, never as state.
- **Environments are frozen between invocations.** Background threads stop. Anything you didn't flush before returning (logs, metrics, HTTP calls) may never be sent.
- **Environments are recycled without warning**, typically after minutes of idleness, and at least every few hours.

### 1.3 Runtimes and the handler

A **runtime** is the language environment: managed runtimes for Node.js, Python, Java, .NET and Ruby, plus OS-only runtimes (`provided.al2023`) for Go, Rust or any custom runtime. Managed runtimes are deprecated on a published schedule when the language version reaches end of life; after deprecation you can't create new functions on them, and later you can't update them. Check the current runtime list before choosing.

You also choose an **architecture**: `x86_64` or `arm64` (Graviton). arm64 is cheaper per GB-second and often faster; use it unless a native dependency only ships for x86.

The **handler** is the entry point, given as `file.function` for interpreted languages:

```python
# app.py  ->  handler setting: app.handler
import json, os, boto3

s3 = boto3.client("s3")            # init phase: runs once per environment
TABLE = os.environ["TABLE_NAME"]   # read config once

def handler(event, context):       # invoke phase: runs per request
    print(json.dumps({"request_id": context.aws_request_id,
                      "remaining_ms": context.get_remaining_time_in_millis()}))
    return {"statusCode": 200, "body": json.dumps({"table": TABLE})}
```

| Object | What it is |
|---|---|
| `event` | The input. Its shape depends entirely on the source: an S3 notification, an API Gateway request, an SQS batch, your own JSON |
| `context` | Runtime info: `aws_request_id`, `function_name`, `function_version`, `memory_limit_in_mb`, `get_remaining_time_in_millis()`, `log_group_name` |
| Return value | For synchronous callers it becomes the response. For async and poll-based sources it is mostly ignored (but async destinations receive it) |

An unhandled exception means the invocation **failed**. What happens next depends on who invoked it (section 1.4).

### 1.4 Event sources: three invocation models

This is the most-tested Lambda topic on all three Associate exams.

```
 SYNCHRONOUS (RequestResponse)          ASYNCHRONOUS (Event)                 POLL-BASED (event source mapping)
 caller waits for the result            caller gets 202 immediately          Lambda polls the source for you

 API Gateway ──► Lambda ──► response    S3 ──► [internal queue] ──► Lambda   SQS / Kinesis / DynamoDB Streams
 ALB ────────►                          SNS ──►      │  retries 2x            ▲         │
 CLI invoke ─►                          EventBridge ─┘  then destination/DLQ  └─ poller ┴─► Lambda (batches)
 Cognito, Function URL                  CloudWatch Logs, SES, CodeCommit ...
```

| Model | Examples | Who retries | On final failure |
|---|---|---|---|
| **Synchronous** | API Gateway, ALB, Function URLs, `aws lambda invoke`, Cognito triggers, SDK `Invoke` | **The caller.** Lambda does not retry. The error goes back to the client | Client sees the error |
| **Asynchronous** | S3 events, SNS, EventBridge, CloudWatch Logs subscriptions, SES, `--invocation-type Event` | **Lambda**, from an internal queue: by default 2 retries with backoff, events kept up to 6 hours | Sent to an on-failure **destination** or **DLQ** if configured, otherwise dropped |
| **Poll-based** | SQS, Kinesis Data Streams, DynamoDB Streams, Amazon MQ, MSK and self-managed Kafka, DocumentDB | **Lambda's poller**, per source rules (below) | SQS: message returns after visibility timeout, then the queue's own DLQ. Streams: retry until success or record expiry, unless you set limits |

Poll-based details:

- **SQS:** Lambda receives batches (up to 10,000 messages with a batching window; check current limits). A failed batch becomes visible again after the queue's visibility timeout. Set the queue's visibility timeout to **at least 6 times the function timeout** (AWS's guidance). Return `batchItemFailures` and enable `ReportBatchItemFailures` so only failed messages are retried, not the whole batch. Messaging is covered in [Chapter 13](13-messaging-sqs-sns-eventbridge.md).
- **Kinesis and DynamoDB Streams:** records are processed in order per shard. A failing record **blocks its shard** until it succeeds or expires. Use `--maximum-retry-attempts`, `--bisect-batch-on-function-error` and an on-failure destination to avoid a "poison pill" stalling the stream.

Because of retries, **every Lambda function that isn't purely synchronous must be idempotent**: processing the same event twice must be safe. Use a unique ID from the event (S3 `sequencer`, SQS `messageId`, your own order ID) and a conditional write to DynamoDB to drop duplicates.

### 1.5 Permissions: two policies, two directions

```
            resource-based policy                      execution role
  who may CALL the function ─────► [ Lambda function ] ─────► what the function may DO
  (s3.amazonaws.com, API GW,                                   (s3:GetObject, dynamodb:PutItem,
   another account)                                             logs:PutLogEvents ...)
```

- **Execution role:** an IAM role trusted by `lambda.amazonaws.com`. Lambda assumes it and gives the temporary credentials to your code via environment variables. At minimum attach `AWSLambdaBasicExecutionRole` (create log groups and write logs). Add only what the code needs. For SQS, Kinesis and DynamoDB Streams, the **execution role** also needs permission to read the source, because the poller uses it.
- **Resource-based policy:** says who may invoke. Push sources (S3, SNS, EventBridge, API Gateway) need an entry, added with `aws lambda add-permission`. Always include `--source-arn` (and `--source-account` for S3) so only *your* bucket or API can invoke it, not anyone's. This prevents the confused-deputy problem covered in [Chapter 14](14-iam-in-depth.md).

### 1.6 Memory, CPU, timeout and storage

You set one number, **memory**, from 128 MB to 10,240 MB. CPU and network bandwidth scale **proportionally** with it. At roughly 1,769 MB a function gets the equivalent of one full vCPU; at the maximum it gets up to 6 vCPUs.

| Setting | Range | Default | Notes |
|---|---|---|---|
| Memory | 128 MB - 10,240 MB | 128 MB | Also buys CPU. Too little memory often means *slower and more expensive* |
| Timeout | 1 s - 900 s (15 min) | 3 s | Behind API Gateway the integration timeout is shorter (check current value, historically 29 s) |
| Ephemeral storage (`/tmp`) | 512 MB - 10,240 MB | 512 MB | Extra above 512 MB is billed |
| Package size | 50 MB zipped direct upload, 250 MB unzipped including layers | | Container images up to 10 GB |
| Environment variables | 4 KB total | | |

**Cost model:** requests + duration (GB-seconds = memory in GB x billed seconds, billed per 1 ms). Doubling memory doubles the per-ms price, but if it halves the duration the cost is the same and users wait half as long. CPU-bound functions often get *cheaper* with more memory. Measure; the open-source **AWS Lambda Power Tuning** tool automates this. There is an always-free tier of requests and GB-seconds per month; check current values.

**When NOT to use Lambda:** jobs longer than 15 minutes, workloads needing a GPU, steady high-throughput services where a container or instance at 70% utilisation costs less, and software that needs a persistent local disk or long-lived TCP sessions it controls.

### 1.7 Cold starts

A **cold start** is an invocation that has to go through the Init phase because no warm environment is free. It adds from tens of milliseconds (small Python/Node function) to seconds (large Java/.NET function inside a heavy framework).

Cold starts happen when: the function is first invoked, traffic rises faster than warm environments exist, you deploy new code or configuration, or idle environments were recycled.

How to reduce them:

| Technique | Effect |
|---|---|
| Smaller package, fewer and lazier imports | Shorter Init |
| More memory | More CPU during Init too |
| Initialise clients outside the handler | Paid once, not every request |
| arm64 and a lightweight runtime | Usually faster startup |
| **SnapStart** (Java, Python, .NET; check current list) | Snapshots the initialised environment at publish time and resumes from it |
| **Provisioned concurrency** | Keeps N environments initialised all the time. Costs money whether used or not |

Attaching a function to a VPC no longer causes long cold starts: since 2019 Lambda uses shared Hyperplane ENIs created when you configure the function, not per invocation. But a VPC function has **no internet access** unless its subnets route through a NAT gateway (or you use VPC endpoints, [Chapter 02](02-vpc-connectivity-peering-and-endpoints.md)).

### 1.8 Concurrency

**Concurrency = number of requests being processed at the same moment.** Rough estimate: requests per second x average duration in seconds. 200 req/s x 0.5 s = 100 concurrent environments.

Every account has a **regional concurrency limit** shared by all functions (default 1,000; can be raised; check current value). Functions also have a scaling rate limit for how fast they can add environments (check current value). When you exceed concurrency, invocations are **throttled**: synchronous callers get HTTP 429 `TooManyRequestsException`; async events are retried from the internal queue for up to 6 hours; SQS messages simply wait.

```
 Account limit in us-east-1: 1,000
 ┌──────────────────────────────────────────────────────────────────────────┐
 │ payments-fn: reserved 200 │ reports-fn: reserved 50 │ unreserved pool 750 │
 │ (guaranteed AND capped)   │ (protects the DB)       │ (everyone else)     │
 └──────────────────────────────────────────────────────────────────────────┘
       provisioned 50 inside payments-fn: 50 environments always warm
```

| Control | What it does | Costs extra? | Use when |
|---|---|---|---|
| **Reserved concurrency** | Guarantees AND caps a function's concurrency. Setting it to 0 stops all invocations | No | Protect a downstream DB from too many connections; stop a noisy function starving others; emergency "off switch" |
| **Provisioned concurrency** | Keeps N environments pre-initialised on a version or alias | Yes, per hour configured | Latency-sensitive APIs that can't tolerate cold starts; predictable peaks (schedule it with Application Auto Scaling) |

Provisioned concurrency can only be set on a **published version or alias**, never on `$LATEST`.

### 1.9 Layers and environment variables

A **layer** is a zip of shared code or data (libraries, a custom runtime, a binary) published once and attached to many functions. Its contents are extracted under `/opt` (Python looks in `/opt/python`, Node in `/opt/nodejs/node_modules`). A function can use up to 5 layers, and the 250 MB unzipped limit includes them. Layers are versioned and immutable; updating a layer means publishing a new version and pointing functions at it.

Layers are good for big shared dependencies and organisation-wide tooling (e.g. the Lambda Powertools layer). They are bad as a substitute for proper dependency management: a function's real dependencies become invisible in its own repository. Many teams prefer to bundle dependencies into the function package and use layers only for large, slow-changing pieces.

**Environment variables** hold configuration (table names, feature flags, log levels). They are encrypted at rest with a KMS key (AWS managed by default). They are **not** a place for secrets you need to rotate: anyone with `lambda:GetFunctionConfiguration` can read them. Put secrets in Secrets Manager or Parameter Store and fetch them during Init ([Professional Chapter 09](../03-Professional/09-secrets-and-configuration.md)).

### 1.10 Versions and aliases

```
 $LATEST (mutable, what you edit)
    │ publish-version
    ▼
 Version 1 (immutable: code + config frozen)    Version 2    Version 3
                    ▲                              ▲  ▲
 alias "prod" ──────┘ 90%           10% ───────────┘  │
 alias "staging" ─────────────────────────────────────┘
```

- **`$LATEST`** is the editable working copy.
- A **version** is an immutable snapshot of code and configuration, with its own ARN (`...:function:orders:3`).
- An **alias** is a named pointer to a version (`...:function:orders:prod`). Event sources and API Gateway point at the alias, so a release is just moving the alias.
- An alias can split traffic between two versions with **weighted routing**: a manual canary. CodeDeploy automates this with linear or canary shifting and automatic rollback on alarms ([Professional Chapter 15](../03-Professional/15-deployment-strategies.md)).

Rollback is instant: point the alias back at the old version.

### 1.11 Destinations and dead-letter queues

For **asynchronous** invocations (and for stream event source mappings, on failure), you decide where results go:

| Feature | Triggers on | Targets | Payload |
|---|---|---|---|
| **Dead-letter queue (DLQ)** | Failure only, after retries | SQS queue or SNS topic | The original event only |
| **Destinations** | On success and/or on failure | SQS, SNS, another Lambda function, EventBridge bus (S3 for failures; check current list) | The event **plus** the response or error, stack trace and request context |

Destinations are the newer and richer option; prefer them for new work. Also tune `MaximumRetryAttempts` (0-2) and `MaximumEventAgeInSeconds` (60-21,600) per function.

Note the trap: an **SQS event source mapping does not use the function's destination or DLQ**. For SQS sources you configure a redrive policy (DLQ) on the **source queue** itself.

### 1.12 Logs and metrics

Everything a function writes to stdout/stderr goes to the log group `/aws/lambda/<function-name>` (one log stream per execution environment). Each invocation ends with a `REPORT` line:

```
REPORT RequestId: 8f5c...  Duration: 112.43 ms  Billed Duration: 113 ms
Memory Size: 256 MB  Max Memory Used: 81 MB  Init Duration: 402.17 ms
```

`Init Duration` appears only on cold starts. `Max Memory Used` close to `Memory Size` means raise memory before you see out-of-memory errors.

Key CloudWatch metrics (namespace `AWS/Lambda`): `Invocations`, `Errors`, `Throttles`, `Duration`, `ConcurrentExecutions`, `IteratorAge` (streams falling behind), `AsyncEventAge`, `DeadLetterErrors`. Lambda log groups are created with **no expiry**: set a retention period or pay forever ([Chapter 15](15-cloudwatch-in-depth.md)).

---

## 2. Real-world scenario

### "PixelPost" and the image thumbnail backlog

**The company:** PixelPost is a photo-sharing app with 300,000 users. Uploaded images go to S3, and a fleet of 4 `m5.large` EC2 instances polls a database table for new images and generates thumbnails.

**The problem:**

- Normal load is ~5 uploads per second, and the fleet runs at 8% CPU most of the day.
- After a celebrity post, uploads spiked to 400 per second. The backlog reached 2 hours; users saw grey squares.
- The fleet costs roughly the same every month whether busy or idle.
- A bad deploy in June broke thumbnails for 40 minutes before anyone noticed, and rollback took 25 minutes.

**The solution:**

| Problem | Lambda answer | Section |
|---|---|---|
| Spiky load | S3 event notification invokes a Lambda function per upload; it scales out to hundreds of environments within seconds | 1.4, 1.8 |
| Paying for idle | Per-ms billing at 1,024 MB arm64; ~0.3 s per image | 1.6 |
| Thumbnails failing silently | Async on-failure destination to an SQS queue, plus an alarm on `Errors` and on the queue depth | 1.11, 1.12 |
| Duplicate S3 events | Idempotency check: conditional `PutItem` on the object key + version in DynamoDB | 1.4 |
| Burst would exhaust the account's concurrency and starve the checkout API | Reserved concurrency of 300 on the thumbnail function | 1.8 |
| Slow rollback | S3 invokes the `live` alias; new versions go out at 10% for 15 minutes, rollback is one `update-alias` call | 1.10 |
| Image library (Pillow) shared by 3 functions | Published as a layer | 1.9 |

**Outcome:** the next spike (520 uploads/s) cleared in under 4 minutes with no backlog visible to users. The compute bill for thumbnails dropped by around 80%. A later broken release was caught in the 10% canary and rolled back in under a minute.

**Lesson:** Lambda shines for spiky, event-driven, short tasks. The engineering work moves from "keep servers alive" to "design for retries, idempotency and concurrency limits".

---

## 3. Commands

All commands use `us-east-1`. Set your account ID once:

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

### 3.1 Create the execution role

`lambda-trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

```bash
aws iam create-role --role-name lab-lambda-role \
  --assume-role-policy-document file://lambda-trust.json

aws iam attach-role-policy --role-name lab-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

- `--assume-role-policy-document`: the **trust policy**: only the Lambda service may assume this role.
- `AWSLambdaBasicExecutionRole`: allows `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`. Nothing else.

New roles take a few seconds to propagate. If `create-function` fails with "The role defined for the function cannot be assumed by Lambda", wait 10 seconds and retry.

### 3.2 Package and create the function

```bash
mkdir -p lambda-lab && cd lambda-lab
cat > app.py <<'EOF'
import json, os

GREETING = os.environ.get("GREETING", "hello")

def handler(event, context):
    name = event.get("name", "world")
    if name == "fail":
        raise ValueError("asked to fail")
    print(json.dumps({"level": "INFO", "msg": "greeted", "name": name,
                      "request_id": context.aws_request_id}))
    return {"message": f"{GREETING}, {name}", "version": context.function_version}
EOF
zip function.zip app.py

aws lambda create-function \
  --function-name lab-hello \
  --runtime python3.12 \
  --architectures arm64 \
  --handler app.handler \
  --role arn:aws:iam::${ACCOUNT_ID}:role/lab-lambda-role \
  --zip-file fileb://function.zip \
  --memory-size 256 \
  --timeout 10 \
  --environment "Variables={GREETING=hi}" \
  --tags Project=lambda-lab
```

- `--runtime python3.12`: a managed runtime (check the current list; newer versions are fine).
- `--architectures arm64`: Graviton, cheaper per GB-second.
- `--handler app.handler`: file `app.py`, function `handler`.
- `--zip-file fileb://`: `fileb` means read the file as binary. `file://` would corrupt the zip.
- `--memory-size` (MB) and `--timeout` (seconds): section 1.6.
- `--environment "Variables={K=V}"`: shorthand syntax for env vars.

```bash
aws lambda wait function-active-v2 --function-name lab-hello
```

Waits until the function's `State` is `Active` (creation is asynchronous).

### 3.3 Invoke synchronously and asynchronously

```bash
aws lambda invoke --function-name lab-hello \
  --cli-binary-format raw-in-base64-out \
  --payload '{"name":"Ana"}' \
  --log-type Tail \
  --query LogResult --output text out.json | base64 -d
cat out.json
```

```
{"message": "hi, Ana", "version": "$LATEST"}
```

- `--cli-binary-format raw-in-base64-out`: lets you pass raw JSON to `--payload` in CLI v2 (otherwise it expects base64).
- `--log-type Tail`: returns the last 4 KB of the log, base64-encoded, in `LogResult`.
- `out.json`: the response body is written to this file (required positional argument).

Asynchronous:

```bash
aws lambda invoke --function-name lab-hello \
  --invocation-type Event \
  --cli-binary-format raw-in-base64-out \
  --payload '{"name":"fail"}' out-async.json
```

```json
{ "StatusCode": 202 }
```

`202 Accepted` means queued, not succeeded. The failure will be retried twice by Lambda; you'll see three attempts in the logs.

### 3.4 Update code and configuration

```bash
zip function.zip app.py
aws lambda update-function-code --function-name lab-hello \
  --zip-file fileb://function.zip
aws lambda wait function-updated --function-name lab-hello

aws lambda update-function-configuration --function-name lab-hello \
  --memory-size 512 --environment "Variables={GREETING=hello}"
```

`update-function-configuration` **replaces** the whole `Variables` map: include every variable, not just the changed one. Wait for `function-updated` between a code update and a config update, or the second call fails with `ResourceConflictException`.

### 3.5 Versions and aliases

```bash
aws lambda publish-version --function-name lab-hello \
  --description "v1 hello" --query Version --output text      # -> 1

aws lambda create-alias --function-name lab-hello \
  --name live --function-version 1

# change code, publish version 2, then send 10% to it
aws lambda update-function-configuration --function-name lab-hello \
  --environment "Variables={GREETING=hey}"
aws lambda wait function-updated --function-name lab-hello
aws lambda publish-version --function-name lab-hello --query Version --output text   # -> 2

aws lambda update-alias --function-name lab-hello --name live \
  --function-version 1 \
  --routing-config 'AdditionalVersionWeights={"2"=0.1}'
```

- `publish-version`: freezes `$LATEST` into an immutable numbered version.
- `--routing-config AdditionalVersionWeights={"2"=0.1}`: 10% of alias traffic goes to version 2, 90% to the primary version 1.

Promote and roll back:

```bash
aws lambda update-alias --function-name lab-hello --name live \
  --function-version 2 --routing-config 'AdditionalVersionWeights={}'   # promote
aws lambda update-alias --function-name lab-hello --name live \
  --function-version 1                                                 # roll back
```

### 3.6 Concurrency

```bash
aws lambda put-function-concurrency --function-name lab-hello \
  --reserved-concurrent-executions 5

aws lambda put-provisioned-concurrency-config --function-name lab-hello \
  --qualifier live --provisioned-concurrent-executions 2

aws lambda get-provisioned-concurrency-config --function-name lab-hello \
  --qualifier live --query "[Status,AllocatedProvisionedConcurrentExecutions]"

aws lambda get-account-settings --query AccountLimit
```

- `--reserved-concurrent-executions 0` would block every invocation: a kill switch.
- `--qualifier live`: provisioned concurrency must target an alias or version. **Billed per hour while configured.**
- `get-account-settings`: shows your regional `ConcurrentExecutions` and `UnreservedConcurrentExecutions`.

### 3.7 Async failure handling: destination

```bash
aws sqs create-queue --queue-name lab-hello-failures
FAIL_Q_ARN=arn:aws:sqs:us-east-1:${ACCOUNT_ID}:lab-hello-failures

aws iam attach-role-policy --role-name lab-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSQSFullAccess   # lab only; scope to sqs:SendMessage on one queue in real use

aws lambda put-function-event-invoke-config --function-name lab-hello \
  --maximum-retry-attempts 1 \
  --maximum-event-age-in-seconds 3600 \
  --destination-config "{\"OnFailure\":{\"Destination\":\"${FAIL_Q_ARN}\"}}"
```

- `--maximum-retry-attempts`: 0, 1 or 2.
- `--maximum-event-age-in-seconds`: drop events older than this (60 to 21,600).
- `--destination-config`: JSON with `OnSuccess` and/or `OnFailure`. The **execution role** sends to the destination, so it needs permission.

### 3.8 Allow S3 to invoke the function

```bash
aws lambda add-permission --function-name lab-hello \
  --statement-id s3-invoke \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::my-upload-bucket \
  --source-account ${ACCOUNT_ID}

aws lambda get-policy --function-name lab-hello --query Policy --output text
```

- `--principal`: the service allowed to invoke.
- `--source-arn` and `--source-account`: restrict to *your* bucket in *your* account.

### 3.9 Poll-based source: SQS event source mapping

```bash
aws lambda create-event-source-mapping --function-name lab-hello \
  --event-source-arn arn:aws:sqs:us-east-1:${ACCOUNT_ID}:orders \
  --batch-size 10 \
  --maximum-batching-window-in-seconds 5 \
  --function-response-types ReportBatchItemFailures
```

- `--batch-size`: max messages per invocation.
- `--maximum-batching-window-in-seconds`: wait up to this long to fill a batch.
- `ReportBatchItemFailures`: your handler returns `{"batchItemFailures":[{"itemIdentifier":"<messageId>"}]}` and only those messages are retried.
- The execution role needs `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` (managed policy `AWSLambdaSQSQueueExecutionRole`).

### 3.10 Layers

```bash
mkdir -p layer/python && pip install requests -t layer/python
(cd layer && zip -r ../requests-layer.zip python)

aws lambda publish-layer-version --layer-name lab-requests \
  --zip-file fileb://requests-layer.zip \
  --compatible-runtimes python3.12 \
  --compatible-architectures arm64

aws lambda update-function-configuration --function-name lab-hello \
  --layers arn:aws:lambda:us-east-1:${ACCOUNT_ID}:layer:lab-requests:1
```

- The `python/` folder inside the zip is required so the files land in `/opt/python`, which is on the Python path.
- `--layers` replaces the whole list; give every layer you want, in order.

### 3.11 Logs

```bash
aws logs tail /aws/lambda/lab-hello --since 15m --follow
aws logs tail /aws/lambda/lab-hello --since 1h --filter-pattern "REPORT"
aws logs put-retention-policy --log-group-name /aws/lambda/lab-hello --retention-in-days 7
```

- `--follow`: stream new events as they arrive (Ctrl-C to stop).
- `--filter-pattern "REPORT"`: only the per-invocation summary lines.

### 3.12 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws lambda create-function` | Create a function from a zip (or image with `--package-type Image`) |
| `aws lambda invoke` | Invoke sync (default) or async (`--invocation-type Event`) |
| `aws lambda update-function-code` / `update-function-configuration` | Deploy new code / change settings |
| `aws lambda wait function-active-v2` / `function-updated` | Wait for asynchronous state changes |
| `aws lambda publish-version` | Freeze `$LATEST` as an immutable version |
| `aws lambda create-alias` / `update-alias --routing-config` | Named pointer, weighted traffic shifting |
| `aws lambda put-function-concurrency` | Reserved concurrency (cap and guarantee) |
| `aws lambda put-provisioned-concurrency-config` | Pre-warmed environments (billed) |
| `aws lambda put-function-event-invoke-config` | Async retries, max age, destinations |
| `aws lambda add-permission` / `get-policy` | Resource-based policy: who may invoke |
| `aws lambda create-event-source-mapping` | Poll SQS, Kinesis, DynamoDB Streams |
| `aws lambda publish-layer-version` | Publish shared code as a layer |
| `aws lambda get-account-settings` | Regional concurrency limits |
| `aws logs tail /aws/lambda/<fn>` | Read function logs |

---

## 4. Hands-on lab

**Goal:** deploy a function, release it safely through an alias, observe cold starts, throttling and async failure handling. Everything here is within the Lambda Free Tier except provisioned concurrency (step 7, a few cents if you delete it within the hour).

1. Create the role (3.1) and the function `lab-hello` (3.2). Invoke it synchronously with your name (3.3) and confirm the response.
2. Invoke it 5 times in a row. In `aws logs tail`, find the `REPORT` lines. Which one has `Init Duration`? Why only that one?
3. Change memory to 1024 MB and invoke again. Note the new cold start's `Init Duration`, then compare `Billed Duration` across warm invocations at 256 and 1024 MB.
4. Publish version 1, create the `live` alias, change `GREETING`, publish version 2, and route 10% to it (3.5). Run this loop and count the two greetings:

   ```bash
   for i in $(seq 1 30); do
     aws lambda invoke --function-name lab-hello:live --cli-binary-format raw-in-base64-out \
       --payload '{"name":"canary"}' resp.json >/dev/null
     grep -o '"version": "[0-9]*"' resp.json
   done | sort | uniq -c
   ```

   You should see roughly 27 for version 1 and 3 for version 2. Then promote version 2.
5. Set reserved concurrency to 0 and invoke. Read the error (`TooManyRequestsException`, rate exceeded). Delete the reserved concurrency with `aws lambda delete-function-concurrency --function-name lab-hello`.
6. Configure the on-failure destination (3.7) and invoke asynchronously with `{"name":"fail"}`. After a couple of minutes, read the queue:

   ```bash
   aws sqs receive-message --queue-url $(aws sqs get-queue-url --queue-name lab-hello-failures --query QueueUrl --output text) \
     --wait-time-seconds 10 --query "Messages[0].Body" --output text | python3 -m json.tool | head -30
   ```

   Find `requestContext.condition` (`RetriesExhausted`) and the error message in `responsePayload`.
7. *(Optional, costs cents)* Add 2 provisioned concurrency on `live` (3.6), wait until `READY`, invoke the alias and confirm the `REPORT` line has no `Init Duration`. Delete it right after: `aws lambda delete-provisioned-concurrency-config --function-name lab-hello --qualifier live`.
8. Set log retention to 7 days (3.11).

## 5. Cleanup

Delete in this order (provisioned concurrency first, because it bills hourly):

```bash
aws lambda delete-provisioned-concurrency-config --function-name lab-hello --qualifier live 2>/dev/null
aws lambda delete-function-event-invoke-config --function-name lab-hello 2>/dev/null
for uuid in $(aws lambda list-event-source-mappings --function-name lab-hello \
      --query "EventSourceMappings[].UUID" --output text); do
  aws lambda delete-event-source-mapping --uuid "$uuid"
done
aws lambda delete-function --function-name lab-hello          # also deletes versions and aliases

for v in $(aws lambda list-layer-versions --layer-name lab-requests \
      --query "LayerVersions[].Version" --output text); do
  aws lambda delete-layer-version --layer-name lab-requests --version-number "$v"
done

aws sqs delete-queue --queue-url $(aws sqs get-queue-url --queue-name lab-hello-failures --query QueueUrl --output text)

aws iam detach-role-policy --role-name lab-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam detach-role-policy --role-name lab-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSQSFullAccess
aws iam delete-role --role-name lab-lambda-role

aws logs delete-log-group --log-group-name /aws/lambda/lab-hello
cd .. && rm -rf lambda-lab
```

`delete-function` does not delete the log group: Lambda created it, but it is not part of the function. Remove it explicitly.

## 6. Common mistakes

- **Creating clients and connections inside the handler.** Every invocation pays the setup cost and a database can run out of connections. Create them at module level.
- **Not making async and poll-based handlers idempotent.** S3, SNS, EventBridge and SQS all deliver at least once; retries add duplicates on top.
- **SQS visibility timeout shorter than the function timeout.** Messages reappear while still being processed and get handled twice. Use at least 6x the function timeout.
- **Configuring a Lambda DLQ for an SQS-triggered function** and wondering why nothing arrives. SQS sources need the DLQ on the queue.
- **Leaving memory at 128 MB.** Often slower *and* more expensive for CPU-bound work. Measure.
- **Using `file://` instead of `fileb://`** for zips: the upload succeeds but the code is corrupt.
- **Putting secrets in environment variables.** They are visible to anyone with read access to the configuration.
- **Pointing triggers at `$LATEST`.** Every edit goes straight to production. Point triggers at an alias.
- **Ignoring the account concurrency limit.** One runaway function can throttle every other function in the region. Use reserved concurrency for isolation.
- **Putting a function in a VPC "for security" without a NAT gateway or endpoints**, then timing out on every AWS API call.
- **Never setting log retention.** Lambda log groups keep data forever by default.

## 7. Review questions

1. A function triggered by S3 fails on a malformed file. How many times will Lambda try it by default, and where can the failed event end up?
2. An API behind API Gateway shows p99 latency spikes of 3 seconds every few minutes, and the `REPORT` lines of those requests contain `Init Duration`. Name two ways to fix it and the cost trade-off of each.
3. *Scenario (SAA):* An order-processing function writes to an RDS database that supports at most 100 connections. During sales events, the database fails with "too many connections". What is the simplest Lambda-side fix?
4. *Scenario (DVA):* A team wants to send 5% of production traffic to a new function version and roll back instantly if errors rise. Which Lambda features do they use, and which service can automate the rollback?
5. A function consumes an SQS queue with batch size 10. One bad message in each batch causes the whole batch to be retried repeatedly. What two settings fix this?
6. Why should the SQS queue's visibility timeout be larger than the function timeout?
7. *Scenario (SOA):* After moving a function into private subnets, every call to DynamoDB times out. The function's code and role are unchanged. What is missing?
8. A function at 128 MB takes 2,000 ms. At 1,024 MB it takes 220 ms. Which is cheaper per invocation, ignoring the request charge?

<details>
<summary>Answers</summary>

1. S3 invokes asynchronously: one attempt plus 2 retries by default (3 total). After that the event goes to an on-failure destination or a DLQ (SQS or SNS) if one is configured; otherwise it is discarded.
2. Provisioned concurrency on the alias (no cold starts for N concurrent requests, but billed every hour whether used or not), or SnapStart if the runtime supports it (no hourly charge, faster Init via snapshot restore). Reducing package size and imports, or adding memory, also shortens Init at little or no extra cost.
3. Set **reserved concurrency** on the function below the connection limit (e.g. 80). Excess requests are throttled or queued instead of overwhelming the DB. RDS Proxy is the next step for connection pooling.
4. Publish versions and use an **alias with weighted routing** (`AdditionalVersionWeights`). **CodeDeploy** can automate canary or linear shifting and roll back on a CloudWatch alarm.
5. Enable `ReportBatchItemFailures` on the event source mapping and have the handler return the failed `messageId`s in `batchItemFailures`. Add a redrive policy (DLQ with `maxReceiveCount`) on the queue so the poison message stops being retried.
6. While Lambda processes a batch the messages are invisible. If the visibility timeout expires before the function finishes, the messages become visible again and another invocation processes them too: duplicates and wasted work.
7. A route to DynamoDB: either a NAT gateway in the subnets' route table or (cheaper and better) a **gateway VPC endpoint for DynamoDB**. VPC-attached functions have no internet access by default.
8. 128 MB x 2.0 s = 0.25 GB-s. 1,024 MB x 0.22 s = 0.22 GB-s. The 1,024 MB setting is slightly cheaper **and** nine times faster.

</details>

## Key takeaways

- Lambda runs one request per execution environment; reuse comes from warm environments, and cold starts are the Init phase.
- **Sync: the caller retries. Async: Lambda retries twice, then destination/DLQ. Poll-based: the poller retries per source rules.** Make handlers idempotent.
- The execution role says what the function can do; the resource-based policy says who can invoke it.
- Memory buys CPU. Measure the cost/speed curve instead of defaulting to 128 MB.
- Reserved concurrency isolates and caps; provisioned concurrency removes cold starts and costs money.
- Release through versions and aliases, never by editing `$LATEST` behind a live trigger.
- Set log retention on every `/aws/lambda/` log group.

**Previous:** [Chapter 10 · CloudFront CDN](10-cloudfront-cdn.md) · **Next:** [Chapter 12 · API Gateway](12-api-gateway.md)
