# Chapter 14 · Monitoring with CloudWatch and CloudTrail

> **Level:** Foundation · **Time:** ~2.5 hours · **Prerequisites:** Chapters 05, 07 and 10
> **Exam relevance:** Cloud Practitioner, Domain 2 (Security and Compliance: auditing) and Domain 3 (Cloud Technology and Services: management and governance)

## Learning objectives

By the end of this chapter you can:

- Explain what CloudWatch and CloudTrail each answer, and why you need both.
- Describe metrics, namespaces, dimensions, statistics and periods.
- List the EC2 metrics you get by default and explain why memory and disk usage need the CloudWatch agent.
- Create a CloudWatch alarm that emails you through SNS, and explain its three states.
- Create log groups, set retention and search logs from the CLI.
- Explain CloudTrail event history, management vs data events, and create a trail to S3.
- Answer "who did this?" with `aws cloudtrail lookup-events`.

---

## 1. Theory

### 1.1 Two questions, two services

| | Amazon CloudWatch | AWS CloudTrail |
|---|---|---|
| Answers | "**How** are my resources and applications doing?" | "**Who** did **what**, **when**, from **where**?" |
| Data | Metrics (numbers over time), logs, alarms, dashboards | A record of API calls (events) |
| Example | CPU of `i-0abc` was 97% at 14:05 | User `bob` called `TerminateInstances` on `i-0abc` at 14:07 from `203.0.113.5` |
| Typical user | Operations, developers, on-call | Security, auditors, incident responders |

**Analogy:** CloudWatch is the dashboard and warning lights in a car: speed, fuel, engine temperature. CloudTrail is the car's logbook of who drove it, when and where.

### 1.2 Metrics, namespaces and dimensions

A **metric** is a time-ordered set of data points, such as CPU utilization every 5 minutes.

| Concept | Meaning | Example |
|---|---|---|
| **Namespace** | A container that groups metrics by source | `AWS/EC2`, `AWS/RDS`, `AWS/S3`, `CWAgent`, `MyApp/Orders` |
| **Metric name** | What's measured | `CPUUtilization`, `FreeStorageSpace` |
| **Dimension** | A name/value pair that identifies *which* resource | `InstanceId=i-0abc123`, `DBInstanceIdentifier=prod-db` |
| **Data point** | A value with a timestamp and unit | `42.5 Percent at 14:05:00Z` |
| **Statistic** | How data points in a period are aggregated | `Average`, `Sum`, `Minimum`, `Maximum`, `SampleCount`, percentiles like `p99` |
| **Period** | The time window for one aggregated value | 60 s, 300 s, 3600 s |

A metric is uniquely identified by **namespace + name + all its dimensions**. `CPUUtilization` with `InstanceId=i-1` and with `InstanceId=i-2` are two different metrics.

**Resolution and retention:** standard metrics have 1-minute resolution; custom metrics can be **high resolution** (1 second). CloudWatch keeps data automatically and rolls it up: 1-minute data for 15 days, 5-minute data for 63 days, 1-hour data for 455 days (15 months). You can't delete metrics; they expire.

### 1.3 Default EC2 metrics and what's missing

EC2 sends these to `AWS/EC2` for free. **Basic monitoring** sends them every 5 minutes; **detailed monitoring** (paid) every minute.

| Metric | What it measures |
|---|---|
| `CPUUtilization` | Percent of allocated CPU used |
| `NetworkIn` / `NetworkOut` | Bytes in/out on all interfaces |
| `NetworkPacketsIn` / `NetworkPacketsOut` | Packets in/out |
| `DiskReadOps`, `DiskWriteBytes`... | Instance store volumes only (EBS has its own metrics in `AWS/EBS`) |
| `StatusCheckFailed_System` | AWS-side problem: host hardware, network, power |
| `StatusCheckFailed_Instance` | Your-side problem: OS won't boot, kernel panic, exhausted memory |
| `StatusCheckFailed_AttachedEBS` | An attached EBS volume is impaired |
| `CPUCreditBalance` / `CPUCreditUsage` | Burstable (`t`) instances only |

**Not included: memory usage, disk space used, process counts.** Why? The hypervisor can see how much CPU and network a VM uses from outside, but how much RAM the OS is using, or how full the filesystem is, is only visible *inside* the guest OS. That's your side of the shared responsibility line.

To get them, install the **CloudWatch agent** on the instance (via Systems Manager or `dnf install amazon-cloudwatch-agent`). It publishes metrics such as `mem_used_percent` and `disk_used_percent` to the `CWAgent` namespace, and can also ship log files to CloudWatch Logs. The instance role needs the `CloudWatchAgentServerPolicy` managed policy. These count as custom metrics.

### 1.4 Custom metrics

Your application can publish its own numbers (orders per minute, queue depth, failed logins) with `PutMetricData`. Use your own namespace, never one starting with `AWS/`. Free Tier includes **10 custom metrics** (including agent metrics) and 1 million API requests per month; after that, about $0.30 per metric per month.

### 1.5 Alarms

A **CloudWatch alarm** watches one metric (or a math expression) and changes state when it crosses a threshold.

```
     CPU %
 100 ┤
  80 ┤─────────────────────────────── threshold (80%)
     │            ██   ██   ██
  60 ┤       ██   ██   ██   ██
  40 ┤  ██   ██   ██   ██   ██   ██
     └──┬────┬────┬────┬────┬────┬── 5-minute periods
        OK   OK   ▲    ▲    ▲    OK
                  3 of 3 periods > 80% → ALARM
```

| State | Meaning |
|---|---|
| `OK` | The metric is within the threshold |
| `ALARM` | The metric breached the threshold for the required number of periods |
| `INSUFFICIENT_DATA` | Just created, or not enough data (instance stopped, metric not published) |

Key settings:

- **Period** and **statistic**: e.g. Average over 300 seconds.
- **Evaluation periods** and **datapoints to alarm**: "3 out of 3" (all must breach) or "2 out of 3" (M of N, tolerates a single blip).
- **Comparison operator**: `GreaterThanThreshold`, `LessThanOrEqualToThreshold`, etc.
- **Treat missing data**: `missing` (default), `notBreaching`, `breaching` or `ignore`.
- **Actions** per state: send to an **SNS topic**, stop/terminate/reboot/recover an EC2 instance, or trigger Auto Scaling.

Free Tier includes **10 standard-resolution alarm metrics** per month.

### 1.6 SNS for notifications

**Amazon SNS (Simple Notification Service)** is a publish/subscribe service. An alarm publishes to a **topic**; every **subscription** on that topic receives the message: email, SMS, HTTPS webhook, Lambda, SQS and more.

```
 CloudWatch alarm ──publish──► SNS topic "ops-alerts" ──► email: oncall@example.com
                                                      ├─► SMS: +1 555 0100
                                                      └─► Lambda: post to Slack
```

Email subscriptions must be **confirmed**: SNS sends a confirmation link, and until someone clicks it the subscription shows `PendingConfirmation` and receives nothing. The first 1,000 email notifications per month are free.

### 1.7 CloudWatch Logs basics

| Concept | Meaning |
|---|---|
| **Log event** | One record: a timestamp and a message |
| **Log stream** | A sequence of events from one source (one instance, one Lambda container) |
| **Log group** | A collection of streams with shared settings: retention, encryption, access |
| **Retention** | 1 day to 10 years, or **never expire** (the default; this is how log bills grow silently) |
| **Metric filter** | Turns matching log lines into a metric (e.g. count of `ERROR`), which you can alarm on |
| **Logs Insights** | A query language for searching and aggregating logs |

Sources: Lambda and many AWS services log automatically; EC2 needs the CloudWatch agent; VPC Flow Logs and CloudTrail can deliver here too. Free Tier: 5 GB of ingestion and storage per month. Beyond that, ingestion is about $0.50 per GB, so **always set a retention period**.

### 1.8 CloudTrail: the audit log of your account

Every AWS action is an API call (Chapter 01), and CloudTrail records them: console clicks, CLI commands, SDK calls and actions AWS services take on your behalf.

An event contains, among other fields:

```json
{
  "eventTime": "2026-12-10T14:07:31Z",
  "eventSource": "ec2.amazonaws.com",
  "eventName": "TerminateInstances",
  "awsRegion": "us-east-1",
  "sourceIPAddress": "203.0.113.5",
  "userAgent": "aws-cli/2.x.x ...",
  "userIdentity": { "type": "IAMUser", "userName": "bob", "arn": "arn:aws:iam::123456789012:user/bob" },
  "requestParameters": { "instancesSet": { "items": [ { "instanceId": "i-0abc123" } ] } },
  "errorCode": null
}
```

### 1.9 Event history vs trails

| | Event history | A trail |
|---|---|---|
| Set-up | None; always on | You create it |
| Contents | Management events only | Management events, and optionally data events and Insights events |
| Retention | **90 days** | As long as you keep the files in S3 |
| Scope | One region per view | One region or **all regions** (recommended) |
| Cost | Free | First copy of management events free; S3 storage; data events extra |
| Use | Quick "who did this last week" | Compliance, long-term forensics, feeding SIEM tools |

### 1.10 Management vs data events

| | Management events | Data events |
|---|---|---|
| What | Control-plane operations on resources | Operations **on the data inside** resources |
| Examples | `RunInstances`, `CreateBucket`, `PutBucketPolicy`, `AttachRolePolicy`, `ConsoleLogin` | S3 `GetObject` / `PutObject` / `DeleteObject`, Lambda `Invoke`, DynamoDB item reads/writes |
| Volume | Low | Can be enormous |
| Logged by default | Yes | **No**, opt in per trail |
| Cost on a trail | First copy free | About $0.10 per 100,000 events |

Management events can be split into **read** (`Describe*`, `List*`, `Get*`) and **write** events. **CloudTrail Insights** (paid) detects unusual API activity, such as a sudden burst of `TerminateInstances` calls.

Events usually appear in CloudTrail within about 5 minutes of the API call. Enable **log file validation** on trails so you can prove the files weren't modified after delivery.

### 1.11 Monitoring vs auditing in practice

```
Incident: website down at 14:10

CloudWatch:  StatusCheckFailed? no.  CPUUtilization? drops to 0 at 14:07.
             → the instance stopped existing at 14:07
CloudTrail:  lookup-events ResourceName=i-0abc123
             → 14:07:31 TerminateInstances by user "bob" from 203.0.113.5
```

CloudWatch tells you **what happened**; CloudTrail tells you **why** (who caused it). In real incidents you use both.

---

## 2. Real-world scenario

### "TrailMix Travel" and the vanishing server

**The company:** TrailMix Travel, a 40-person tour operator, runs its booking site on 2 EC2 instances and an RDS database. It has no alerting; customers report outages by phone.

**The problem:**

- On a Tuesday the site was down for 3 hours before anyone noticed. One instance's disk had filled with application logs, and the other couldn't handle the load alone.
- Two weeks later a production instance simply disappeared. Nobody admitted to terminating it, and the team argued for a day about whether "AWS lost it".
- Their CloudWatch Logs bill was $180 a month because debug logs from 2 years earlier were still stored with "never expire".

**The solution:**

| Problem | Solution | Service |
|---|---|---|
| Nobody knows the site is down | Alarm on `StatusCheckFailed` and a load balancer health metric, emailing `ops@` through SNS | CloudWatch alarms, SNS |
| Disk full not visible | CloudWatch agent publishing `disk_used_percent`; alarm at 80% | CloudWatch agent |
| CPU saturation | Alarm on `CPUUtilization` > 80% for 3 of 3 five-minute periods | CloudWatch alarms |
| "Who terminated it?" | `lookup-events` by resource name: a contractor's IAM user, running a cleanup script in the wrong region profile | CloudTrail event history |
| No long-term audit | Multi-region trail to a dedicated S3 bucket with log file validation | CloudTrail trail |
| Log bill | 30-day retention on application log groups | CloudWatch Logs |

**Outcome:** the next disk-full situation was caught at 80% and fixed before users noticed. The termination mystery took 2 minutes to solve once someone ran one command. The logs bill fell from $180 to about $12 a month. The contractor's permissions were scoped down (Chapter 05).

**Lesson:** turn on alarms and a trail *before* you need them. CloudTrail event history covers only the last 90 days, and alarms can't warn you about something that already happened.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
INSTANCE_ID=i-0abc1234567890def     # replace with one of your instances
```

### 3.1 Explore metrics

```bash
aws cloudwatch list-metrics --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --query "Metrics[].MetricName" --output text
```

- `--namespace`: which service's metrics.
- `--dimensions`: filter to one resource.

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --start-time $(date -u -d '-3 hours' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 --statistics Average Maximum \
  --query "sort_by(Datapoints,&Timestamp)[].[Timestamp,Average,Maximum]" --output table
```

- `--start-time` / `--end-time`: ISO 8601 in UTC (on macOS use `date -u -v-3H ...`).
- `--period 300`: 5-minute buckets.
- `--statistics`: one or more of `Average Sum Minimum Maximum SampleCount`.

### 3.2 Publish a custom metric

```bash
aws cloudwatch put-metric-data --namespace Lab14/App \
  --metric-name OrdersPlaced --value 3 --unit Count \
  --dimensions Environment=dev
```

- `--namespace`: your own; must not start with `AWS/`.
- `--dimensions`: `Name=Value` pairs in this command's shorthand.

### 3.3 SNS topic and email subscription

```bash
TOPIC_ARN=$(aws sns create-topic --name lab14-alerts --query TopicArn --output text)

aws sns subscribe --topic-arn $TOPIC_ARN \
  --protocol email --notification-endpoint you@example.com
```

- Check your inbox and click **Confirm subscription**. Then:

```bash
aws sns list-subscriptions-by-topic --topic-arn $TOPIC_ARN \
  --query "Subscriptions[].[Endpoint,SubscriptionArn]" --output table
```

A confirmed subscription shows a full ARN instead of `PendingConfirmation`.

### 3.4 Create an alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name lab14-high-cpu \
  --alarm-description "CPU above 80% for 10 minutes" \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --statistic Average --period 300 \
  --evaluation-periods 2 --datapoints-to-alarm 2 \
  --threshold 80 --comparison-operator GreaterThanThreshold \
  --treat-missing-data missing \
  --alarm-actions $TOPIC_ARN --ok-actions $TOPIC_ARN
```

| Flag | Meaning |
|---|---|
| `--namespace` / `--metric-name` / `--dimensions` | Which metric to watch |
| `--statistic Average --period 300` | Average per 5-minute period |
| `--evaluation-periods 2 --datapoints-to-alarm 2` | 2 of the last 2 periods must breach |
| `--threshold 80 --comparison-operator GreaterThanThreshold` | Breach means > 80 |
| `--treat-missing-data` | What a gap in data means |
| `--alarm-actions` / `--ok-actions` | Notify on entering ALARM and on returning to OK |

**Test it without stressing the CPU:**

```bash
aws cloudwatch set-alarm-state --alarm-name lab14-high-cpu \
  --state-value ALARM --state-reason "Testing notification"
```

You'll get an email within a minute. The alarm returns to its real state at the next evaluation.

```bash
aws cloudwatch describe-alarms --alarm-names lab14-high-cpu \
  --query "MetricAlarms[].[AlarmName,StateValue,StateReason]" --output table

aws cloudwatch describe-alarm-history --alarm-name lab14-high-cpu \
  --history-item-type StateUpdate --query "AlarmHistoryItems[].[Timestamp,HistorySummary]" --output table
```

### 3.5 CloudWatch Logs

```bash
aws logs create-log-group --log-group-name /lab14/app
aws logs put-retention-policy --log-group-name /lab14/app --retention-in-days 7
aws logs create-log-stream --log-group-name /lab14/app --log-stream-name web-1

TS=$(date +%s000)
aws logs put-log-events --log-group-name /lab14/app --log-stream-name web-1 \
  --log-events "timestamp=$TS,message=ERROR payment gateway timeout" \
               "timestamp=$TS,message=INFO order 1042 placed"
```

- `--retention-in-days`: allowed values include 1, 3, 5, 7, 14, 30, 60, 90, 180, 365 and more.
- `timestamp`: milliseconds since the epoch (`date +%s000` approximates it; on macOS use `$(($(date +%s)*1000))`).

```bash
aws logs filter-log-events --log-group-name /lab14/app --filter-pattern ERROR \
  --query "events[].message" --output text

aws logs tail /lab14/app --since 1h
aws logs tail /lab14/app --follow          # live, like tail -f; Ctrl+C to stop
```

**Find log groups that never expire** (a cost check):

```bash
aws logs describe-log-groups \
  --query "logGroups[?retentionInDays==null].[logGroupName,storedBytes]" --output table
```

### 3.6 CloudTrail event history: "who did this?"

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances \
  --start-time $(date -u -d '-7 days' +%Y-%m-%dT%H:%M:%SZ) \
  --max-results 10 \
  --query "Events[].{Time:EventTime,User:Username,Event:EventName,Resource:Resources[0].ResourceName}" \
  --output table
```

- `--lookup-attributes`: **one** attribute per call. Keys: `EventName`, `Username`, `ResourceName`, `ResourceType`, `EventSource`, `EventId`, `ReadOnly`, `AccessKeyId`.
- `--start-time` / `--end-time`: limit the window (max 90 days back).
- `--max-results`: page size (up to 50).

```
-----------------------------------------------------------------------------
|                               LookupEvents                                |
+---------------------+---------------------+-----------------------+-------+
|        Event        |      Resource       |         Time          | User  |
+---------------------+---------------------+-----------------------+-------+
|  TerminateInstances |  i-0abc1234567890def|  2026-12-10T14:07:31Z |  bob  |
+---------------------+---------------------+-----------------------+-------+
```

**Everything that touched one resource:**

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=$INSTANCE_ID \
  --query "Events[].[EventTime,EventName,Username]" --output table
```

**Everything one user did, with source IP** (the full event is a JSON string in `CloudTrailEvent`):

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=bob --max-results 20 \
  --query "Events[].CloudTrailEvent" --output text \
  | jq -r '[.eventTime, .eventName, .sourceIPAddress] | @tsv'
```

**Console logins** are recorded in `us-east-1` for most accounts:

```bash
aws cloudtrail lookup-events --region us-east-1 \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin --max-results 5
```

### 3.7 Create a multi-region trail to S3

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
TRAIL_BUCKET=lab14-trail-$ACCOUNT_ID
aws s3 mb s3://$TRAIL_BUCKET

cat > trail-bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AWSCloudTrailAclCheck",
      "Effect": "Allow",
      "Principal": {"Service": "cloudtrail.amazonaws.com"},
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::$TRAIL_BUCKET",
      "Condition": {"StringEquals": {"aws:SourceArn": "arn:aws:cloudtrail:us-east-1:$ACCOUNT_ID:trail/lab14-trail"}}
    },
    {
      "Sid": "AWSCloudTrailWrite",
      "Effect": "Allow",
      "Principal": {"Service": "cloudtrail.amazonaws.com"},
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::$TRAIL_BUCKET/AWSLogs/$ACCOUNT_ID/*",
      "Condition": {"StringEquals": {
        "s3:x-amz-acl": "bucket-owner-full-control",
        "aws:SourceArn": "arn:aws:cloudtrail:us-east-1:$ACCOUNT_ID:trail/lab14-trail"}}
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $TRAIL_BUCKET --policy file://trail-bucket-policy.json

aws cloudtrail create-trail --name lab14-trail --s3-bucket-name $TRAIL_BUCKET \
  --is-multi-region-trail --enable-log-file-validation
aws cloudtrail start-logging --name lab14-trail
```

- The bucket policy lets only the CloudTrail service, and only for this trail (`aws:SourceArn`), write into `AWSLogs/<account>/`.
- `--is-multi-region-trail`: capture events from every region.
- `--enable-log-file-validation`: write signed digest files to prove integrity.
- `start-logging`: a new trail does not log until you start it.

```bash
aws cloudtrail get-trail-status --name lab14-trail \
  --query "{Logging:IsLogging,LastDelivery:LatestDeliveryTime,LastError:LatestDeliveryError}"
```

**Add S3 data events for one bucket** (optional, billed per event):

```bash
aws cloudtrail put-event-selectors --trail-name lab14-trail \
  --event-selectors '[{"ReadWriteType":"All","IncludeManagementEvents":true,"DataResources":[{"Type":"AWS::S3::Object","Values":["arn:aws:s3:::my-important-bucket/"]}]}]'
```

### 3.8 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws cloudwatch list-metrics` | Discover metrics and dimensions |
| `aws cloudwatch get-metric-statistics` | Read metric values |
| `aws cloudwatch put-metric-data` | Publish a custom metric |
| `aws cloudwatch put-metric-alarm` / `describe-alarms` / `delete-alarms` | Manage alarms |
| `aws cloudwatch set-alarm-state` | Force a state to test notifications |
| `aws cloudwatch describe-alarm-history` | When an alarm changed state |
| `aws sns create-topic` / `subscribe` / `delete-topic` | Notifications |
| `aws logs create-log-group` / `put-retention-policy` / `delete-log-group` | Log groups |
| `aws logs put-log-events` / `filter-log-events` / `tail` | Write and read logs |
| `aws cloudtrail lookup-events` | Search the last 90 days of management events |
| `aws cloudtrail create-trail` / `start-logging` / `get-trail-status` / `delete-trail` | Trails |
| `aws cloudtrail put-event-selectors` | Add data events to a trail |

---

## 4. Hands-on lab

**Goal:** email alerting on an EC2 instance, a log group with retention, a trail, and a "who did this" investigation.

**Cost:** everything stays within Free Tier limits if you clean up the same day (one `t3.micro`, one alarm, a few KB of logs and trail files).

1. Launch a `t3.micro` Amazon Linux 2023 instance (Chapter 07) with tag `Name=lab14-web` and set `INSTANCE_ID`. Wait for `instance-status-ok`.
2. Run section 3.1. CPU data may take 5-10 minutes to appear for a new instance. Note that there's no memory metric in the list.
3. Run section 3.3 with your real email and confirm the subscription.
4. Run section 3.4 to create the alarm, then `set-alarm-state` to `ALARM`. Check your email. Run `describe-alarm-history` and find both transitions.
5. Run section 3.5. Put three more events with `ERROR` and two with `INFO`, then filter on `ERROR` and confirm you get four.
6. Run section 3.7. After 5-15 minutes, run `aws s3 ls s3://$TRAIL_BUCKET/AWSLogs/$ACCOUNT_ID/CloudTrail/ --recursive | head` to see delivered `.json.gz` files.
7. **Investigation:** stop and start your instance (`aws ec2 stop-instances` / `start-instances`). Wait 5 minutes, then use `lookup-events` with `ResourceName` to produce a table showing who stopped and started it and when. Then use `EventName=PutMetricAlarm` to find who created your alarm.
8. Write one sentence for each: what CloudWatch told you in this lab, and what CloudTrail told you.

## 5. Cleanup

```bash
aws cloudwatch delete-alarms --alarm-names lab14-high-cpu
aws sns delete-topic --topic-arn $TOPIC_ARN         # also removes its subscriptions
aws logs delete-log-group --log-group-name /lab14/app

aws cloudtrail stop-logging --name lab14-trail
aws cloudtrail delete-trail --name lab14-trail
aws s3 rb s3://$TRAIL_BUCKET --force
rm -f trail-bucket-policy.json

aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID
```

Custom metrics (`Lab14/App`) can't be deleted; they stop appearing after 15 months without data and cost nothing when no new data is published. Event history needs no cleanup.

Many teams keep one multi-region trail permanently. If you want that, keep the trail and bucket, and add an S3 lifecycle rule (Associate level, Chapter 09) to expire old files.

## 6. Common mistakes

- **Expecting memory or disk metrics by default.** They need the CloudWatch agent.
- **Never confirming the SNS email.** The alarm fires, the topic publishes, nobody receives anything.
- **Leaving logs on "never expire".** Set retention on every log group.
- **Alarming on a single 1-minute data point.** Leads to noisy alerts. Use M-of-N datapoints.
- **Assuming event history is forever.** It's 90 days. Create a trail for anything longer.
- **Assuming CloudTrail logs S3 object reads by default.** Those are data events; you must opt in.
- **Creating a trail but forgetting `start-logging`.** `get-trail-status` shows `IsLogging: false`.
- **Looking in the wrong region.** Event history and alarms are regional; global services like IAM log to `us-east-1`.

## 7. Review questions

1. What question does CloudWatch answer, and what question does CloudTrail answer?
2. Why does EC2 not report memory usage by default, and how do you get it?
3. An alarm has period 60, evaluation periods 5, datapoints to alarm 3. What has to happen for it to go to `ALARM`?
4. Your alarm fired but nobody got an email. Name two likely causes.
5. Is `GetObject` on an S3 bucket a management event or a data event? Is it logged by default?
6. A security group was opened to `0.0.0.0/0` yesterday. Write the `lookup-events` command to find who did it.
7. Why should you set a retention period on CloudWatch log groups?

<details>
<summary>Answers</summary>

1. CloudWatch: how are my resources and applications performing (metrics, logs, alarms)? CloudTrail: who did what, when and from where (API activity)?
2. Memory use is only visible inside the guest OS, which is the customer's side of the shared responsibility model. Install the CloudWatch agent, which publishes `mem_used_percent` to the `CWAgent` namespace.
3. At least 3 of the last 5 one-minute data points must breach the threshold.
4. The email subscription was never confirmed; the alarm action points to a different topic (or has no action); the email went to spam.
5. A data event. It is not logged by default; you must add a data event selector to a trail.
6. `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress --start-time <yesterday>`, then read `Username` and the `CloudTrailEvent` details.
7. The default is to keep logs forever, and storage cost grows every month. Retention deletes old data automatically.

</details>

## Key takeaways

- **CloudWatch = performance and health. CloudTrail = who did what.** You need both.
- A metric is namespace + name + dimensions; alarms watch metrics and notify through SNS.
- Memory and disk usage need the CloudWatch agent; it's your side of the shared responsibility line.
- Set log retention, confirm SNS subscriptions, and test alarms with `set-alarm-state`.
- Event history gives 90 days of management events for free; a multi-region trail to S3 keeps them as long as you want.
- `lookup-events` answers "who did this?" in seconds.

**Previous:** [Chapter 13 · Databases with RDS](13-databases-with-rds.md)
**Next:** [Chapter 15 · Pricing, Billing and Cost Control](15-pricing-billing-and-cost-control.md)
