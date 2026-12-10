# Chapter 08 · Serverless Architecture and Step Functions

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Associate 07 · DynamoDB](../02-Associate/07-dynamodb.md), [Associate 11 · Lambda Fundamentals](../02-Associate/11-lambda-fundamentals.md), [Associate 12 · API Gateway](../02-Associate/12-api-gateway.md), [Associate 13 · Messaging: SQS, SNS and EventBridge](../02-Associate/13-messaging-sqs-sns-eventbridge.md), [Chapter 01 · Infrastructure as Code with CloudFormation](01-iac-with-cloudformation.md)
> **Exam relevance:** DVA-C02 (SAM, Step Functions, Lambda limits); DOP-C02 Domain 1 (SAM deployments) and Domain 3 (resilient event-driven design); SAA-C03 (decoupling and orchestration)

## Learning objectives

By the end of this chapter you can:

- Describe the main serverless architecture patterns and when each fits.
- Explain choreography vs orchestration in event-driven design.
- Choose between Step Functions **Standard** and **Express** workflows.
- Read and write Amazon States Language (ASL): Task, Choice, Parallel, Map, Wait, Pass, Succeed, Fail.
- Handle failures with `Retry` and `Catch`, and design idempotent steps.
- Call AWS services directly from a state machine without Lambda.
- Build, test locally and deploy a serverless application with AWS SAM.
- Recognize when serverless is the wrong tool.

---

## 1. Theory

### 1.1 What "serverless" really means

Serverless does not mean "no servers". It means **you don't manage servers, you don't pay for idle, and scaling is the provider's problem**. A service is serverless when it has:

- No instances to choose, patch or scale.
- Pay-per-use pricing (requests, duration, GB stored), ideally scaling to zero.
- Built-in high availability across AZs.

| Layer | Serverless AWS services |
|---|---|
| Compute | Lambda, Fargate (partly: no scale-to-zero by itself) |
| API | API Gateway, Lambda function URLs, AppSync |
| Messaging and events | SQS, SNS, EventBridge (bus, Pipes, Scheduler) |
| Orchestration | Step Functions |
| Data | DynamoDB, S3, Aurora Serverless v2 (scales down; check current minimum capacity) |
| Auth | Cognito |

The trade: you give up control (runtime limits, cold starts, vendor-specific APIs) in exchange for far less operational work and cost that tracks usage.

### 1.2 Common patterns

```
 1. Synchronous API          client ──► API Gateway ──► Lambda ──► DynamoDB
 2. Async processing         client ──► API Gateway ──► SQS ──► Lambda (batch) ──► DynamoDB
 3. Fan-out                  producer ──► SNS / EventBridge ──┬──► SQS ──► Lambda A
                                                              ├──► SQS ──► Lambda B
                                                              └──► Firehose ──► S3
 4. File processing          S3 PUT ──► EventBridge ──► Lambda (thumbnail) ──► S3
 5. Scheduled jobs           EventBridge Scheduler ──► Lambda / Step Functions
 6. Workflow orchestration   API / event ──► Step Functions ──► Lambda, DynamoDB, SNS, ECS...
 7. Change data capture      DynamoDB Streams ──► Lambda / EventBridge Pipes ──► downstream
```

**Storage-first** is a useful principle: write the incoming request to a durable service (SQS, EventBridge, DynamoDB) **before** doing any processing, often with a direct API Gateway service integration and no Lambda. If processing fails, the data is safe and can be retried.

### 1.3 Event-driven design: choreography vs orchestration

| | **Choreography** | **Orchestration** |
|---|---|---|
| How | Services publish events; others react. No central coordinator | A central workflow tells each service what to do and when |
| AWS tools | EventBridge, SNS, SQS | Step Functions |
| Coupling | Loose: publishers don't know subscribers | Workflow knows every step |
| Visibility | Hard: the "process" exists only in logs and traces | Easy: every execution has a visual history |
| Error handling | Each consumer handles its own; compensation is hard | Centralized Retry/Catch and compensation steps |
| Best for | Broadcasting facts between bounded contexts ("OrderPlaced") | Business processes with order, branching and rollback within one domain |

Most real systems mix both: **choreography between domains, orchestration within a domain.** The Orders team listens for `PaymentCaptured` events (choreography), while the payment process itself is a Step Functions workflow (orchestration).

Key event-driven realities:

- **Delivery is at least once** for SQS standard, SNS, EventBridge and Lambda async invokes. Consumers will see duplicates. Design for idempotency (1.8).
- **Ordering is not guaranteed** unless you use FIFO queues/topics or Kinesis/DynamoDB Streams per shard/key.
- **Failures go somewhere**: configure DLQs or Lambda destinations for every async path, and alarm on them.
- **Events are contracts**: version them, and use the EventBridge schema registry or similar.

### 1.4 Step Functions: Standard vs Express

Step Functions runs **state machines** defined in Amazon States Language (JSON or YAML). Each run is an **execution**.

| | **Standard** | **Express** |
|---|---|---|
| Max duration | Up to 1 year | Up to 5 minutes |
| Execution semantics | Exactly-once workflow execution | At-least-once (async) or at-most-once (sync) |
| Pricing model | Per **state transition** | Per **request** and **duration/memory** |
| Execution history | Stored and viewable in the console and API for 90 days | Sent to CloudWatch Logs (if you enable logging) |
| Start rate | Lower (check current quotas) | Very high (built for event-rate workloads) |
| `.sync` and `.waitForTaskToken` patterns | Supported | Not supported (check current docs) |
| Best for | Long-running business processes, human approval, ETL jobs, anything non-idempotent | High-volume, short event processing: IoT ingestion, streaming transforms, API backends |

**Rule of thumb:** use Standard unless you have high volume of short executions where per-transition pricing hurts. A common hybrid: a Standard workflow that calls Express child workflows for high-volume inner loops.

### 1.5 Amazon States Language: state types

```json
{
  "Comment": "Minimal order workflow",
  "StartAt": "Validate",
  "States": {
    "Validate":  { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke", "Next": "IsValid", "...": "..." },
    "IsValid":   { "Type": "Choice", "Choices": [ { "...": "..." } ], "Default": "Rejected" },
    "Rejected":  { "Type": "Fail", "Error": "OrderInvalid", "Cause": "Validation failed" }
  }
}
```

| State | Purpose |
|---|---|
| **Task** | Do work: invoke Lambda, call an AWS service, run an activity |
| **Choice** | Branch on input values (no `Next` of its own; each rule has `Next`, plus `Default`) |
| **Parallel** | Run fixed branches concurrently; waits for all; fails if any branch fails |
| **Map** | Run the same steps for each item in an array (**inline**), or for large datasets in S3 (**distributed** mode, up to thousands of parallel child executions) |
| **Wait** | Pause for seconds or until a timestamp (free waiting in Standard workflows) |
| **Pass** | Pass input to output, optionally injecting or reshaping data; useful for testing |
| **Succeed** | End successfully |
| **Fail** | End with an error name and cause |

**Data flow.** Each state receives JSON input and produces JSON output. With the classic **JSONPath** query language you shape it with `InputPath`, `Parameters`, `ResultSelector`, `ResultPath` and `OutputPath`. The newer **JSONata** query language (set `"QueryLanguage": "JSONata"`) replaces these with `Arguments`, `Output` and `Assign` (workflow variables) and expressions in `{% ... %}`. This chapter uses JSONPath because most existing workflows and exam material use it; both are valid.

The most important field to understand is **`ResultPath`**:

| `ResultPath` value | Effect |
|---|---|
| omitted (`$`) | The task result **replaces** the whole input |
| `"$.payment"` | The result is **added** to the input under `payment` |
| `null` | The result is **discarded**; input passes through unchanged |

### 1.6 Error handling: Retry and Catch

Task, Parallel and Map states can declare `Retry` (try again) and `Catch` (go somewhere else when retries are exhausted).

```json
"ChargeCard": {
  "Type": "Task",
  "Resource": "arn:aws:states:::lambda:invoke",
  "Parameters": { "FunctionName": "charge-card", "Payload.$": "$" },
  "Retry": [
    {
      "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException", "States.Timeout"],
      "IntervalSeconds": 2,
      "MaxAttempts": 4,
      "BackoffRate": 2.0,
      "MaxDelaySeconds": 30,
      "JitterStrategy": "FULL"
    }
  ],
  "Catch": [
    { "ErrorEquals": ["CardDeclined"], "ResultPath": "$.error", "Next": "NotifyDeclined" },
    { "ErrorEquals": ["States.ALL"],   "ResultPath": "$.error", "Next": "RefundAndAlert" }
  ],
  "TimeoutSeconds": 30,
  "Next": "ShipOrder"
}
```

- **`ErrorEquals`**: error names to match. Your Lambda's exception class name becomes the error name (`CardDeclined`). Predefined names include `States.ALL` (everything, must be last), `States.TaskFailed`, `States.Timeout`, `States.Permissions`.
- **Retry timing**: waits 2, 4, 8 s (capped by `MaxDelaySeconds`), with jitter to avoid synchronized retries.
- **Catch** with `ResultPath: "$.error"` keeps the original input and adds the error details, so the next state knows what failed.
- **`TimeoutSeconds`**: always set it. Without one, a Task waiting on a callback can hang until the execution's own limit (up to a year in Standard).
- Retry only **transient** errors. Retrying `CardDeclined` four times just declines four times.

**The saga pattern** uses Catch to run **compensating actions**: if `ShipOrder` fails after `ChargeCard` succeeded, the Catch goes to `RefundCard`, then `ReleaseInventory`. Step Functions makes sagas visible and testable.

### 1.7 Service integrations

Step Functions can call AWS services directly, so many "glue" Lambdas are unnecessary.

| Integration type | Resource ARN example | Notes |
|---|---|---|
| **Optimized** | `arn:aws:states:::dynamodb:putItem`, `arn:aws:states:::sns:publish`, `arn:aws:states:::sqs:sendMessage`, `arn:aws:states:::lambda:invoke`, `arn:aws:states:::ecs:runTask` | Special handling, simpler parameters |
| **AWS SDK** | `arn:aws:states:::aws-sdk:s3:listObjectsV2`, `arn:aws:states:::aws-sdk:ec2:describeInstances` | Covers most AWS APIs |
| **HTTP Task** | `arn:aws:states:::http:invoke` | Calls third-party HTTPS APIs using an EventBridge connection for auth |

Three **integration patterns**:

| Pattern | Suffix | Behavior |
|---|---|---|
| Request Response | (none) | Call the API, move on when it returns |
| Run a Job | `.sync` | Start a job (ECS task, Glue job, Batch job, child execution) and **wait for it to finish** |
| Wait for Callback | `.waitForTaskToken` | Pass a task token out (to SQS, a human approval email...), pause until something calls `SendTaskSuccess` or `SendTaskFailure` with that token |

**Fewer Lambdas means fewer cold starts, less code, and lower cost.** A Lambda that only does `dynamodb.put_item(...)` should usually be a direct integration.

### 1.8 Idempotency

An operation is **idempotent** if doing it twice has the same effect as doing it once. In serverless systems, duplicates come from at-least-once delivery, client retries, Lambda async retries, and Step Functions `Retry` after a timeout where the first attempt actually succeeded.

Techniques:

| Technique | Example |
|---|---|
| Natural idempotency | `PUT` with a fixed key overwrites with the same value |
| Idempotency key + conditional write | Store `orderId` in DynamoDB with `ConditionExpression: attribute_not_exists(pk)`; a duplicate fails the condition and is ignored |
| Idempotency library | Powertools for AWS Lambda (Python, TypeScript, Java, .NET) idempotency utility: records request hashes in DynamoDB and returns the stored result for repeats |
| Downstream idempotency keys | Pass an `Idempotency-Key` header to payment APIs that support it |
| Exactly-once workflow | Standard workflows use the execution `name` as a dedupe key: `StartExecution` with an already-used name and the same input does not start a second run |

### 1.9 AWS SAM

The **AWS Serverless Application Model (SAM)** is a CloudFormation extension plus a CLI. The line `Transform: AWS::Serverless-2016-10-31` makes CloudFormation expand short resource types into full ones.

| SAM resource | Expands into |
|---|---|
| `AWS::Serverless::Function` | Lambda function, IAM role, event source mappings, permissions |
| `AWS::Serverless::Api` / `HttpApi` | API Gateway REST / HTTP API |
| `AWS::Serverless::StateMachine` | Step Functions state machine, role, event triggers |
| `AWS::Serverless::SimpleTable` | DynamoDB table with a simple key |
| `AWS::Serverless::LayerVersion` | Lambda layer |

SAM **policy templates** (`DynamoDBCrudPolicy`, `LambdaInvokePolicy`, `SQSSendMessagePolicy`...) give scoped permissions in one line. SAM **connectors** (`AWS::Serverless::Connector` or the `Connectors` property) generate permissions between resources from a source, destination and `Read`/`Write` intent.

| Command | What it does |
|---|---|
| `sam init` | Scaffold a project from a template |
| `sam validate --lint` | Validate the template (with cfn-lint) |
| `sam build` | Install dependencies and prepare artifacts in `.aws-sam/build` |
| `sam local invoke` | Run a function locally in a Docker container with a test event |
| `sam local start-api` | Run API Gateway + functions locally |
| `sam deploy --guided` | Package, upload to S3, create/update the CloudFormation stack; saves answers to `samconfig.toml` |
| `sam sync --watch` | Fast dev loop: pushes code changes directly (dev only; bypasses CloudFormation for code) |
| `sam logs` | Tail function logs |
| `sam delete` | Delete the stack and artifacts |

SAM vs CDK vs Terraform: SAM is the shortest path for a pure serverless app and has the best local testing; CDK ([Chapter 03](03-aws-cdk.md)) suits teams wanting real programming languages; Terraform ([Chapter 02](02-terraform-on-aws.md)) suits multi-cloud shops. They can coexist.

### 1.10 Lambda limits that shape designs

| Limit | Typical value (check current) | Design consequence |
|---|---|---|
| Max timeout | 15 minutes | Longer work goes to Step Functions, ECS/Fargate or Batch |
| Memory | 128 MB to 10,240 MB (CPU scales with memory) | Heavy compute may be cheaper elsewhere |
| Sync invoke payload | 6 MB request and response | Pass S3 references for large data |
| Async invoke payload | Was 256 KB, raised in 2025 (check current) | Same |
| Deployment package | 50 MB zipped direct upload, 250 MB unzipped; container images up to 10 GB | Use container images for big dependencies |
| `/tmp` storage | 512 MB default, configurable up to 10 GB | Not durable between invocations |
| Concurrency | Default regional account quota around 1,000 (raisable) | Reserve concurrency for critical functions; protect downstream databases |
| Step Functions state payload | 256 KB per state input/output (check current) | Keep large data in S3, pass keys |

### 1.11 When serverless is the wrong choice

- **Steady, high, predictable load.** A function running at constant high concurrency 24/7 often costs more than containers or EC2 with Savings Plans. Do the math at your real volume.
- **Long-running or stateful processes**: websockets with heavy server state, game servers, video encoding longer than 15 minutes.
- **Latency-critical paths** where cold starts are unacceptable and provisioned concurrency costs more than a container.
- **Heavy, chatty database connections** from thousands of concurrent functions to a relational database without RDS Proxy.
- **Specialized hardware**: GPUs.
- **Portability requirements** that rule out provider-specific event sources.
- **Teams without observability discipline.** A distributed serverless system with no tracing and no DLQ alarms fails silently.

---

## 2. Real-world scenario

### "Brightside Insurance" rebuilds claims processing

**The company:** Brightside is a mid-size insurer processing about 12,000 claims a day. Claims flow through validation, fraud scoring, document checks, an adjuster approval for claims above $5,000, payment and notification.

**The problems:**

- The process was a chain of 9 Lambdas calling each other directly. When fraud scoring timed out, the claim silently stopped; 1.8% of claims were "lost" each month and found only by customer complaints.
- Retries were ad hoc. A payment Lambda retried on timeout and paid 37 claims twice in one quarter.
- Nobody could answer "where is claim 88412?" without searching logs across 9 functions.
- Adjuster approvals were handled by a polling Lambda that ran every minute, 1,440 times a day, mostly finding nothing.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| Lost claims | One **Standard** Step Functions workflow per claim; every claim has an execution with a visible state | Orchestration |
| Silent timeouts | `TimeoutSeconds` on every Task; `Retry` on transient errors with backoff and jitter; `Catch` to a `ManualReview` queue and alarm | Retry and Catch |
| Double payments | Payment step uses the claim ID as idempotency key with a DynamoDB conditional write, and passes it to the payment provider | Idempotency |
| Glue Lambdas | 4 of 9 Lambdas replaced with direct DynamoDB, SNS and SQS integrations | Service integrations |
| Polling for approvals | `.waitForTaskToken`: the workflow sends the token to the adjuster app; the app calls `SendTaskSuccess` when approved | Callback pattern |
| Document checks | `Map` state processes up to 20 documents per claim in parallel | Map |
| Ad hoc deployments | Whole application in one SAM template; CI runs `sam build`, unit tests, `sam deploy` per environment | SAM |

**Outcome:** lost claims dropped to zero; the 14 claims per month that now fail land in a review queue with the exact error. Duplicate payments stopped. Median claim processing time fell from 26 hours to 9 hours, mostly because approvals no longer waited on polling and stuck claims were caught. The Step Functions bill (about 30 state transitions per claim) was less than the polling Lambda and the support time it replaced.

**Lesson:** for a business process, visibility and explicit failure handling are worth more than raw speed. Put the process in a workflow, make every step idempotent, and let each failure land somewhere a human will see it.

---

## 3. Commands

Region `us-east-1`. Requires the AWS SAM CLI and Docker (for `sam local`). Replace `123456789012` with your account ID.

### 3.1 Step Functions with the CLI

Trust policy `sfn-trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "states.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

A minimal state machine `hello.asl.json` using only Pass, Wait and Choice (no permissions needed):

```json
{
  "StartAt": "Greet",
  "States": {
    "Greet": { "Type": "Pass", "Result": { "greeting": "hello" }, "ResultPath": "$.result", "Next": "Pause" },
    "Pause": { "Type": "Wait", "Seconds": 3, "Next": "IsVip" },
    "IsVip": {
      "Type": "Choice",
      "Choices": [{ "Variable": "$.vip", "BooleanEquals": true, "Next": "VipDone" }],
      "Default": "Done"
    },
    "VipDone": { "Type": "Succeed" },
    "Done": { "Type": "Succeed" }
  }
}
```

```bash
aws iam create-role --role-name sfn-lab-role --assume-role-policy-document file://sfn-trust.json

SM_ARN=$(aws stepfunctions create-state-machine --name hello-lab \
  --definition file://hello.asl.json \
  --role-arn arn:aws:iam::123456789012:role/sfn-lab-role \
  --type STANDARD --query stateMachineArn --output text)

EXEC_ARN=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --name order-1001 --input '{"vip": true}' --query executionArn --output text)

aws stepfunctions describe-execution --execution-arn $EXEC_ARN --query "[status,output]"
aws stepfunctions get-execution-history --execution-arn $EXEC_ARN \
  --query "events[].[id,type]" --output table
```

- `--type STANDARD` or `EXPRESS`: cannot be changed after creation.
- `--name order-1001`: execution names are unique per state machine (for 90 days in Standard). Starting again with the same name and same input returns the existing execution: a built-in idempotency key.
- `get-execution-history`: every state entered and exited, with inputs and outputs.

Test a single state without deploying (useful for Retry/Catch and data paths):

```bash
aws stepfunctions test-state \
  --definition '{"Type":"Pass","Result":{"x":1},"ResultPath":"$.added","End":true}' \
  --role-arn arn:aws:iam::123456789012:role/sfn-lab-role \
  --input '{"orderId":"A1"}'
```

Express workflows can be called synchronously: `aws stepfunctions start-sync-execution --state-machine-arn <express-arn> --input '{...}'`.

### 3.2 A SAM application

Project layout:

```
orders-app/
├── template.yaml
├── statemachine/order.asl.json
└── src/validate/app.py
```

`template.yaml`:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31
Description: Order workflow lab

Globals:
  Function:
    Runtime: python3.13
    Timeout: 10
    MemorySize: 256

Resources:
  OrdersTable:
    Type: AWS::Serverless::SimpleTable
    Properties:
      PrimaryKey: { Name: orderId, Type: String }

  ValidateFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/validate/
      Handler: app.handler

  OrderStateMachine:
    Type: AWS::Serverless::StateMachine
    Properties:
      Type: STANDARD
      DefinitionUri: statemachine/order.asl.json
      DefinitionSubstitutions:
        ValidateFunctionArn: !GetAtt ValidateFunction.Arn
        OrdersTableName: !Ref OrdersTable
      Policies:
        - LambdaInvokePolicy: { FunctionName: !Ref ValidateFunction }
        - DynamoDBWritePolicy: { TableName: !Ref OrdersTable }

Outputs:
  StateMachineArn:
    Value: !Ref OrderStateMachine
```

- `Globals`: defaults shared by all functions.
- `DefinitionSubstitutions`: replaces `${ValidateFunctionArn}` placeholders in the ASL file at deploy time.
- `Policies`: SAM policy templates scoped to exactly these resources.
- Pick a Lambda runtime that is currently supported (check the Lambda runtimes page).

`src/validate/app.py`:

```python
class OrderInvalid(Exception):
    pass

def handler(event, context):
    if event.get("amount", 0) <= 0:
        raise OrderInvalid("amount must be positive")
    return {"orderId": event["orderId"], "amount": event["amount"], "valid": True}
```

`statemachine/order.asl.json`:

```json
{
  "StartAt": "Validate",
  "States": {
    "Validate": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": { "FunctionName": "${ValidateFunctionArn}", "Payload.$": "$" },
      "ResultSelector": { "validated.$": "$.Payload" },
      "ResultPath": "$.validation",
      "TimeoutSeconds": 15,
      "Retry": [{
        "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException"],
        "IntervalSeconds": 1, "MaxAttempts": 3, "BackoffRate": 2.0, "JitterStrategy": "FULL"
      }],
      "Catch": [{ "ErrorEquals": ["OrderInvalid"], "ResultPath": "$.error", "Next": "Rejected" }],
      "Next": "SaveOrder"
    },
    "SaveOrder": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:putItem",
      "Parameters": {
        "TableName": "${OrdersTableName}",
        "Item": {
          "orderId": { "S.$": "$.orderId" },
          "status": { "S": "ACCEPTED" }
        },
        "ConditionExpression": "attribute_not_exists(orderId)"
      },
      "ResultPath": null,
      "Catch": [{ "ErrorEquals": ["DynamoDB.ConditionalCheckFailedException"], "ResultPath": null, "Next": "AlreadyProcessed" }],
      "Next": "Accepted"
    },
    "Accepted": { "Type": "Succeed" },
    "AlreadyProcessed": { "Type": "Succeed", "Comment": "Duplicate order: idempotent no-op" },
    "Rejected": { "Type": "Fail", "Error": "OrderInvalid", "Cause": "Validation rejected the order" }
  }
}
```

- `ResultSelector` + `ResultPath`: keep the original input and add just the Lambda payload under `$.validation`.
- `dynamodb:putItem` direct integration: no Lambda needed to save.
- `ConditionExpression` + Catch on `ConditionalCheckFailedException`: a duplicate order ends successfully without writing twice.

### 3.3 Build, test locally, deploy

```bash
cd orders-app
sam validate --lint
sam build
echo '{"orderId":"A1","amount":0}' > bad.json
sam local invoke ValidateFunction --event bad.json
sam deploy --guided
```

- `sam local invoke`: runs the function in a Docker container that mimics Lambda; you should see the `OrderInvalid` error.
- `sam deploy --guided`: asks for stack name (use `orders-lab`), region, and whether to allow SAM to create IAM roles (answer yes, which passes `CAPABILITY_IAM`). It stores answers in `samconfig.toml`; later deploys need only `sam deploy`.

### 3.4 Command reference

| Command | Purpose |
|---|---|
| `aws stepfunctions create-state-machine` / `update-state-machine` / `delete-state-machine` | Manage state machines |
| `aws stepfunctions start-execution` / `start-sync-execution` | Start Standard / synchronous Express runs |
| `aws stepfunctions describe-execution` / `get-execution-history` / `list-executions` | Inspect runs |
| `aws stepfunctions test-state` | Test one state in isolation |
| `aws stepfunctions send-task-success` / `send-task-failure` | Resume a `.waitForTaskToken` task |
| `sam init` / `validate` / `build` | Scaffold, check and build |
| `sam local invoke` / `start-api` | Local testing |
| `sam deploy` / `sync` / `logs` / `delete` | Deploy, iterate, observe, remove |

---

## 4. Hands-on lab

**Goal:** deploy the order workflow with SAM, exercise success, validation failure and duplicate paths, and observe them.

**Cost:** Lambda, Step Functions Standard and DynamoDB on-demand all have free tier allowances; this lab costs a few cents at most.

1. Install the SAM CLI and Docker. Confirm with `sam --version`.
2. Run section 3.1 to get comfortable with executions and history. Start a second execution with input `{"vip": false}` and compare histories.
3. Create the `orders-app` project from section 3.2 and run section 3.3. Note the `StateMachineArn` output.
4. Start three executions:

   ```bash
   SM=<StateMachineArn>
   aws stepfunctions start-execution --state-machine-arn $SM --input '{"orderId":"A1","amount":25}'
   aws stepfunctions start-execution --state-machine-arn $SM --input '{"orderId":"A1","amount":25}'
   aws stepfunctions start-execution --state-machine-arn $SM --input '{"orderId":"B2","amount":0}'
   ```

5. Open the Step Functions console graph view for each. The first ends in `Accepted`, the second in `AlreadyProcessed` (idempotency), the third `FAILED` via `Rejected`.
6. Confirm only one item exists for `A1`: find the table name with `aws cloudformation describe-stack-resources --stack-name orders-lab --query "StackResources[?ResourceType=='AWS::DynamoDB::Table'].PhysicalResourceId" --output text`, then run `aws dynamodb scan --table-name <name>`.
7. Change the `Retry` `MaxAttempts` to 5, run `sam build && sam deploy`, and confirm with `aws stepfunctions describe-state-machine --state-machine-arn $SM --query definition`.
8. Write a short paragraph: which steps in your own work could become direct service integrations instead of Lambdas?

## 5. Cleanup

```bash
cd orders-app
sam delete --stack-name orders-lab --no-prompts

aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name sfn-lab-role
```

- `sam delete`: deletes the CloudFormation stack (function, table, state machine, roles) and the uploaded artifacts in the SAM-managed S3 bucket.
- SAM's managed bootstrap stack (`aws-sam-cli-managed-default`) stays for future deployments. It holds an S3 bucket costing almost nothing; delete it only if you will not use SAM again (empty the bucket first, then delete the stack).
- Lambda log groups (`/aws/lambda/...`) may remain; delete them with `aws logs delete-log-group`.

## 6. Common mistakes

- **Lambdas calling Lambdas synchronously in a chain.** You pay for waiting functions and lose failure visibility. Use Step Functions or queues.
- **No `TimeoutSeconds` on Task states.** Executions hang for a very long time.
- **Retrying everything, including business errors.** Retry transient errors only; catch business errors.
- **`States.ALL` placed before specific errors in `Catch`.** It must be last; it hides specific handling.
- **Forgetting `ResultPath`**, so a task's output overwrites the entire state and later states lose the original input.
- **Passing large payloads between states.** Store data in S3 or DynamoDB and pass keys.
- **Choosing Express for workflows with non-idempotent steps**, then being surprised by duplicates.
- **Assuming exactly-once delivery** from SQS standard, SNS or EventBridge.
- **No DLQs or failure destinations** on async invocations and event sources.
- **Using `sam sync` against production.** It bypasses CloudFormation for code updates and causes drift.
- **Going serverless for a constant high-throughput workload** without comparing the cost to containers.

## 7. Review questions

1. What is the difference between choreography and orchestration? Give an AWS service for each.
2. When would you choose an Express workflow over a Standard one?
3. What does `"ResultPath": null` do?
4. *Scenario:* A workflow calls a third-party payment API through a Lambda. Occasionally the call times out after the payment succeeded, the `Retry` fires, and the customer is charged twice. What do you change?
5. *Scenario:* A Lambda function runs every minute to check whether a manager approved a request. How would you redesign it with Step Functions?
6. *Scenario:* A team needs to process 2 million CSV records stored in S3, each taking about 1 second of work. What Step Functions feature fits?
7. Name three Lambda limits that push a workload toward containers or Step Functions.
8. What do `sam build`, `sam local invoke` and `sam deploy --guided` each do?

<details>
<summary>Answers</summary>

1. Choreography: services react to events with no central coordinator (EventBridge, SNS). Orchestration: a central workflow directs each step (Step Functions).
2. For high-volume, short (under 5 minutes) executions where per-transition pricing would be expensive and at-least-once (async) semantics are acceptable, such as IoT or streaming event processing.
3. Discards the state's result and passes its input through unchanged to the next state.
4. Make the payment step idempotent: generate an idempotency key (for example the order ID) and send it to the payment provider; record the payment attempt in DynamoDB with a conditional write and check it before charging; retry only errors known to be safe; set an appropriate `TimeoutSeconds`.
5. Use a `.waitForTaskToken` Task that sends the task token to the approval system (via SQS, SNS email link or an API). The workflow pauses at no compute cost until the approval app calls `SendTaskSuccess` or `SendTaskFailure`, with a `TimeoutSeconds` (or `HeartbeatSeconds`) to handle approvals that never come.
6. A **distributed Map** state reading items from the S3 object, running many child workflow executions in parallel (Express children are typical for short per-item work), with tolerated failure thresholds and results written to S3.
7. 15-minute maximum timeout; payload limits (6 MB sync); memory up to about 10 GB and no GPUs; deployment package size; concurrency quotas; cold start latency.
8. `sam build` resolves dependencies and prepares deployable artifacts; `sam local invoke` runs a function locally in a Lambda-like Docker container with a test event; `sam deploy --guided` packages and uploads artifacts, creates or updates the CloudFormation stack interactively, and saves settings to `samconfig.toml`.

</details>

## Key takeaways

- Serverless means no servers to manage and no paying for idle, at the cost of limits and provider-specific designs.
- Use choreography between domains and orchestration (Step Functions) within a business process.
- Standard workflows for long, exactly-once processes; Express for high-volume, short, idempotent work.
- Every Task gets a timeout, targeted `Retry`, and a `Catch` that leads somewhere visible.
- Assume duplicates: design idempotent steps with keys and conditional writes.
- Replace glue Lambdas with direct service integrations, and manage the whole app as code with SAM.

**Previous:** [Chapter 07 · Kubernetes with EKS](07-kubernetes-with-eks.md)

**Next:** [Chapter 09 · Secrets and Configuration](09-secrets-and-configuration.md)
