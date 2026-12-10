# Chapter 04 · Auto Scaling and Launch Templates

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Chapter 03 · Elastic Load Balancing](03-elastic-load-balancing.md), [Foundation 07 · EC2 Fundamentals](../01-Foundation/07-ec2-fundamentals.md), [Foundation 08 · Connecting to and Managing EC2](../01-Foundation/08-connecting-and-managing-ec2.md), [Foundation 14 · Monitoring with CloudWatch and CloudTrail](../01-Foundation/14-monitoring-cloudwatch-and-cloudtrail.md)
> **Exam relevance:** SAA-C03 Domain 2 (Resilient Architectures), Domain 3 (High-Performing) and Domain 4 (Cost-Optimized); SOA-C02 Domain 2 (Reliability) and Domain 3 (Deployment and Automation); DVA-C02 Domain 3 (Deployment)

## Learning objectives

By the end of this chapter you can:

- Write a launch template, version it, and choose between `$Default`, `$Latest` and a pinned version.
- Explain an Auto Scaling group's minimum, maximum and desired capacity, and how it spreads across AZs.
- Choose between target tracking, step, simple, scheduled and predictive scaling for a workload.
- Explain the difference between EC2 and ELB health checks in an Auto Scaling group, and set the grace period correctly.
- Roll out a new AMI or configuration with an instance refresh, with checkpoints and rollback.
- Use lifecycle hooks to run work when instances launch or terminate.
- Use warm pools to cut scale-out time for slow-booting applications.
- Build, scale, heal and refresh an Auto Scaling group from the CLI.

---

## 1. Theory

Chapter 03 put a load balancer in front of two hand-launched instances. But who replaces an instance that dies at 3 a.m.? Who adds ten more when a marketing email goes out, and removes them when the rush is over? **EC2 Auto Scaling** does. It keeps a group of instances at the right size and replaces any that fail. Together with a load balancer, it is the core of "build it to stay up".

### 1.1 The three building blocks

```
 Launch template (WHAT to launch)       Auto Scaling group (WHERE and HOW MANY)     Scaling policies (WHEN to change)
 ┌──────────────────────────────┐       ┌──────────────────────────────────┐       ┌─────────────────────────────┐
 │ AMI, instance type, SGs,     │──────►│ subnets in AZ a, b, c            │◄──────│ target tracking: CPU 50%    │
 │ IAM profile, user data, IMDS │       │ min 2  desired 4  max 10         │       │ scheduled: 08:00 weekdays   │
 │ versions 1, 2, 3 ...         │       │ health checks: EC2 + ELB         │       │ predictive: daily pattern   │
 └──────────────────────────────┘       │ target group: tg-web             │       └─────────────────────────────┘
                                        └──────────────────────────────────┘
```

### 1.2 Launch templates

A **launch template** stores every parameter you would pass to `run-instances`: AMI, instance type, key pair, security groups, IAM instance profile, user data, EBS volumes, metadata options, tags, network interfaces, and more.

- **Versioned.** Every change creates a new numbered version. Versions are immutable.
- **`$Default`** is the version you mark as default (initially version 1). **`$Latest`** is always the newest. Or pin a number.
- **Partial.** Any parameter can be left out and supplied at launch time.
- **Used everywhere:** Auto Scaling groups, EC2 Fleet, Spot Fleet, `run-instances --launch-template`, EKS managed node groups, Batch.
- **AMI by SSM parameter.** The `ImageId` can be `resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`, resolved at launch, so new instances get the latest AMI without a new template version. (Convenient, but it means two launches a week apart may use different AMIs. For strict reproducibility, pin an AMI ID.)

**Which version should an Auto Scaling group use?**

| ASG points at | Effect | Good for |
|---|---|---|
| A pinned number (`3`) | Nothing changes until you update the ASG | Production, with changes rolled out via instance refresh |
| `$Default` | Changes when someone runs `modify-launch-template --default-version` | Teams that "promote" versions explicitly |
| `$Latest` | Every new version takes effect for the **next** launches | Dev; risky in production (a bad version affects the next scale-out) |

Changing the version an ASG uses **does not replace running instances**. Existing instances keep running the old configuration until they're replaced (by scale-in, failure or an instance refresh).

**Launch configurations** are the older, non-versioned predecessor. AWS has deprecated them: they don't support newer instance types and features, and new accounts can't create them. Use launch templates for everything.

### 1.3 The Auto Scaling group

An **Auto Scaling group (ASG)** is a logical group of instances with three numbers:

| Setting | Meaning |
|---|---|
| **Minimum** | Never fewer than this. Set it to what you need to survive an AZ loss at baseline load |
| **Desired** | How many it should have right now. Scaling policies change this number |
| **Maximum** | Never more than this. Your cost ceiling and blast-radius limit |

Other key settings:

- **VPC subnets** (`VPCZoneIdentifier`): one or more subnets, ideally private and in different AZs. The ASG keeps instances **balanced across AZs**. If one AZ becomes unavailable, it launches replacements in the others; when the AZ recovers, **AZ rebalancing** moves capacity back.
- **Target groups / load balancers:** the ASG registers new instances and deregisters terminating ones automatically.
- **Health check type and grace period** (section 1.5).
- **Default instance warmup:** how long a new instance takes before its metrics are meaningful. Scaling policies and instance refresh use it, so a booting instance's 100% CPU doesn't trigger another scale-out. Set it explicitly.
- **Termination policy:** which instance goes first on scale-in. The default picks the AZ with the most instances, then prefers instances on the oldest launch template or configuration, then the one closest to the next billing hour, then random. **Scale-in protection** exempts specific instances.
- **Maximum instance lifetime:** replaces instances older than N days, useful for forcing regular patching.
- **Mixed instances policy:** several instance types and a mix of On-Demand and Spot in one group (Senior chapter 08 for the cost side).

### 1.4 Scaling policies

| Policy | How it works | Use when | Watch out for |
|---|---|---|---|
| **Target tracking** | You pick a metric and a target ("keep average CPU at 50%"); Auto Scaling creates and manages the CloudWatch alarms | Most workloads. **Start here** | The metric must move proportionally with capacity |
| **Step scaling** | You create CloudWatch alarms; the policy adds/removes amounts that depend on how far the metric breached | You need different reactions to small and large breaches | You manage alarms and thresholds yourself |
| **Simple scaling** | One alarm, one adjustment, then a cooldown | Legacy; avoid | Waits for the cooldown (default 300 s) before reacting again |
| **Scheduled** | Set min/max/desired at a time or on a cron schedule | Known patterns: business hours, batch windows, launch events | Times are UTC unless you set a time zone |
| **Predictive** | Machine learning forecasts load from history and scales **ahead** of it | Regular daily or weekly cycles, slow-booting apps | Needs at least 24 hours of history (more is better); start in forecast-only mode |

**Target tracking metrics:** the predefined ones are `ASGAverageCPUUtilization`, `ASGAverageNetworkIn`, `ASGAverageNetworkOut` and `ALBRequestCountPerTarget`. You can also use a custom metric (for example SQS queue backlog per instance, chapter 13). `ALBRequestCountPerTarget` is often better than CPU for web apps because it measures demand directly.

**Combining policies.** You can attach several policies to one ASG. When they disagree, Auto Scaling picks the one that results in **the most capacity** for scale-out, and scales in only when all policies agree. A common production combo: target tracking for everyday variation, scheduled actions to raise the minimum before known peaks, and predictive scaling for the daily curve.

**How a step policy reads its steps.** Step bounds are relative to the alarm threshold. With an alarm at CPU ≥ 60%:

```
 metric value     0%──────60%─────────80%──────────────►100%
 step bounds          (threshold) +0 ... +20     +20 ... ∞
 adjustment                       add 1          add 2
```

### 1.5 Health checks: EC2 vs ELB

The ASG replaces instances it considers unhealthy. What counts as unhealthy depends on the **health check type**:

| Type | Instance is unhealthy when | Catches |
|---|---|---|
| **EC2** (default, always on) | The instance is not `running`, or fails EC2 status checks (system or instance) | Hardware failure, kernel panic, stopped instances |
| **ELB** (add it) | Also: the load balancer's target group health check marks it unhealthy | The app crashed, returns 500s, or hangs, while the OS is fine |

```
 App process dies, OS fine:
   EC2 health check → healthy   (instance stays, ALB stops sending traffic: capacity silently lost)
   ELB health check → unhealthy (ASG terminates and replaces it)
```

**Always use ELB health checks when the group is behind a load balancer.** Otherwise a broken app sits in the group forever, counted as capacity but serving nothing.

**Health check grace period:** how long after launch the ASG ignores health check results. If it's shorter than your boot time (OS + user data + app start + ALB healthy threshold), the ASG kills instances before they finish booting, launches new ones, kills those too: a **launch-terminate loop**. The console suggests 300 seconds; the API defaults to 0 if you don't set it. Measure your boot time and set it explicitly.

You can also mark an instance unhealthy yourself (`set-instance-health`), for example from a monitoring script.

### 1.6 Instance refresh

Changing the launch template doesn't touch running instances. An **instance refresh** replaces them in rolling batches:

```
 desired 4, MinHealthyPercentage 75 → replace 1 at a time
 [old][old][old][old]  →  [new][old][old][old]  →  wait warmup  →  [new][new][old][old] ...
```

| Preference | Meaning |
|---|---|
| `MinHealthyPercentage` | Capacity that must stay healthy during the refresh (e.g. 90% → replace 10% at a time) |
| `MaxHealthyPercentage` | Allow temporarily exceeding desired capacity (e.g. 110-200%) to launch before terminating |
| `InstanceWarmup` | Wait this long after a new instance is healthy before the next batch |
| `SkipMatching` | Don't replace instances that already match the desired configuration |
| `CheckpointPercentages` / `CheckpointDelay` | Pause at 25%, 50% ... to let you watch metrics |
| `AutoRollback` | Roll back to the previous configuration if the refresh fails |
| `AlarmSpecification` | CloudWatch alarms that, if they fire, fail the refresh (and roll back) |

Combined with `--desired-configuration` (the new template version), instance refresh is a simple, built-in rolling deployment. Blue/green and canary deployments come in Professional chapter 15.

### 1.7 Lifecycle hooks

By default an instance goes straight from `Pending` to `InService`, and from `Terminating` to `Terminated`. A **lifecycle hook** pauses it in a wait state so you can do work first:

```
 Scale-out: Pending ──► Pending:Wait ──(your script/Lambda)──► Pending:Proceed ──► InService
 Scale-in:  Terminating ──► Terminating:Wait ──(drain, upload logs)──► Terminating:Proceed ──► Terminated
```

- **Launch hook uses:** pull configuration, register with a service discovery or license server, warm a cache, run tests before taking traffic.
- **Terminate hook uses:** copy logs off the instance, finish in-flight batch jobs, deregister from external systems, take a final snapshot.
- **Heartbeat timeout:** how long the instance waits (default one hour; check current). Extend it with `record-lifecycle-action-heartbeat`.
- **Default result:** what happens on timeout: `CONTINUE` or `ABANDON`. For a launch hook, `ABANDON` terminates the instance.
- **Completion:** your code calls `complete-lifecycle-action`. Notifications go to EventBridge (or SNS/SQS), so a Lambda function can react.

### 1.8 Warm pools

Some applications take minutes to boot (large Java apps, software that downloads gigabytes at start). Scaling out then takes too long to help a spike. A **warm pool** keeps pre-initialized instances on the side:

| Pool state | Cost while waiting | Time to join |
|---|---|---|
| `Stopped` | EBS storage only | Seconds to a minute (start + app warm-up) |
| `Hibernated` | EBS storage (memory saved to disk) | Fast, with in-memory state restored |
| `Running` | Full instance cost | Fastest |

Instances in the warm pool run their user data and launch lifecycle hooks once, then stop. On scale-out, the ASG takes from the warm pool first. Warm pools trade a little storage cost for much faster scaling. They aren't a substitute for fixing slow boot times where you can (bake an AMI with dependencies preinstalled).

### 1.9 Putting it together

```
               Route 53 (ch05)
                    │
              ALB (ch03), public subnets, 2 AZs
                    │  target group tg-web, health check /health
        ┌───────────┴───────────┐
   private subnet 1a       private subnet 1b
   [i][i]                  [i][i]          ← ASG: min 2, desired 4, max 12
                                             health check ELB, grace 180 s
   Scaling: target tracking ALBRequestCountPerTarget = 1000
            scheduled min 6 at 08:00 Mon-Fri
   Deploys: new LT version → instance refresh 90% healthy, auto-rollback on 5xx alarm
```

---

## 2. Real-world scenario

### "Kettle & Crumb" and the recipe-launch spikes

**The company:** Kettle & Crumb is a recipe and meal-kit site. Traffic follows a daily curve (peak 6-8 p.m. US Eastern, about 5 times the night-time level) and spikes when a celebrity chef launches a recipe on TV (10-15 times normal within 5 minutes).

**The problems:**

- The site ran 12 fixed `m5.large` instances around the clock: enough for the evening peak, wasted overnight. TV spikes still overloaded it.
- When the app hung, instances stayed "healthy" (EC2 status checks only) and the ALB showed 3 of 12 targets unhealthy for hours.
- A new app version took 3 minutes 40 seconds to boot (JVM start, plus a 2 GB catalog download), so scale-out arrived after spikes had peaked.
- Deployments were done by hand, one instance at a time, over an hour.

**The solution:**

| Problem | Design |
|---|---|
| Fixed fleet | ASG across 3 AZs: min 3, max 40. Target tracking on `ALBRequestCountPerTarget` = 800 (measured capacity per instance at acceptable latency) |
| Evening peak | Predictive scaling (forecast and scale) learned the daily curve after two weeks; instances are in service before 6 p.m. |
| TV launches | Marketing books launches in a calendar; a scheduled action raises min to 20 fifteen minutes before air time and back to 3 two hours later |
| Hung apps | ELB health check type, grace period 300 s (measured boot is 220 s plus margin) |
| Slow boot | Catalog baked into the AMI (boot fell to 95 s) plus a warm pool of 5 stopped instances |
| Manual deploys | New launch template version per release; instance refresh with min healthy 90%, checkpoints at 10% and 50%, auto-rollback on a 5xx-rate alarm |
| Clean scale-in | Terminate lifecycle hook (120 s) ships the last application logs to S3 |

**Outcome:** the average fleet fell from 12 to 6.5 instances, cutting EC2 cost by about 45%. The last TV launch peaked at 14 times normal traffic with p95 latency under 400 ms. One bad release was rolled back automatically at the 10% checkpoint, before most users saw it.

**Lesson:** match the scaling tool to the traffic shape. Target tracking for the everyday, scheduled for known events, predictive for repeating curves, and fast boot times make all of them work better.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

These examples use the default VPC (`$VPC_ID`, `$SUBNET_A`, `$SUBNET_B` as in chapter 03, section 3.1).

### 3.1 An instance role for Session Manager

So you can connect to instances and run commands without SSH:

```bash
aws iam create-role --role-name assoc04-ec2 \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
aws iam attach-role-policy --role-name assoc04-ec2 \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name assoc04-ec2
aws iam add-role-to-instance-profile --instance-profile-name assoc04-ec2 --role-name assoc04-ec2

SG_ID=$(aws ec2 create-security-group --group-name assoc04-asg \
  --description "ASG instances, no inbound" --vpc-id $VPC_ID --query GroupId --output text)
```

### 3.2 Create a launch template

`userdata.sh`:

```bash
#!/bin/bash
dnf install -y httpd
echo "<h1>version 1 on $(hostname)</h1>" > /var/www/html/index.html
echo ok > /var/www/html/health
systemctl enable --now httpd
```

```bash
cat > lt-data.json <<EOF
{
  "ImageId": "resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64",
  "InstanceType": "t3.micro",
  "SecurityGroupIds": ["$SG_ID"],
  "IamInstanceProfile": { "Name": "assoc04-ec2" },
  "MetadataOptions": { "HttpTokens": "required" },
  "UserData": "$(base64 -w0 userdata.sh)",
  "TagSpecifications": [
    { "ResourceType": "instance", "Tags": [ { "Key": "Name", "Value": "assoc04-asg" } ] }
  ]
}
EOF

aws ec2 create-launch-template \
  --launch-template-name assoc04-lt \
  --version-description "v1 httpd" \
  --launch-template-data file://lt-data.json
```

- `--launch-template-data`: the same structure as `run-instances` parameters.
- `UserData`: must be **base64-encoded** in a launch template (`base64 -w0` on Linux; `base64 -i userdata.sh` on macOS).
- `MetadataOptions HttpTokens=required`: IMDSv2 only (Foundation chapter 08).

### 3.3 Create a new version and set the default

```bash
sed -i 's/version 1/version 2/' userdata.sh

aws ec2 create-launch-template-version \
  --launch-template-name assoc04-lt \
  --source-version 1 \
  --version-description "v2 new page" \
  --launch-template-data "{\"UserData\":\"$(base64 -w0 userdata.sh)\"}"

aws ec2 describe-launch-template-versions --launch-template-name assoc04-lt \
  --query "LaunchTemplateVersions[].{V:VersionNumber,Default:DefaultVersion,Desc:VersionDescription}" \
  --output table

aws ec2 modify-launch-template --launch-template-name assoc04-lt --default-version 2
```

- `--source-version 1`: copy everything from version 1, then override only what's in `--launch-template-data`.
- `modify-launch-template --default-version`: changes what `$Default` means.

### 3.4 Create the Auto Scaling group

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name assoc04-asg \
  --launch-template 'LaunchTemplateName=assoc04-lt,Version=1' \
  --min-size 1 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$SUBNET_A,$SUBNET_B" \
  --health-check-type EC2 \
  --health-check-grace-period 180 \
  --default-instance-warmup 120 \
  --tags Key=Project,Value=assoc04,PropagateAtLaunch=true
```

- `--launch-template ... Version=1`: pin a version; also accepts `'$Latest'` or `'$Default'` (quote them so the shell doesn't expand `$`).
- `--vpc-zone-identifier`: **comma-separated** subnet IDs in one string.
- `--health-check-type`: `EC2` here; use `ELB` together with `--target-group-arns arn1 arn2` when behind a load balancer.
- `--health-check-grace-period`: seconds to ignore health checks after launch.
- `--default-instance-warmup`: seconds before a new instance's metrics count toward scaling.
- `--tags ... PropagateAtLaunch=true`: copy the tag to every instance.

Attach to a load balancer later:

```bash
aws autoscaling attach-load-balancer-target-groups \
  --auto-scaling-group-name assoc04-asg --target-group-arns $TG_WEB
aws autoscaling update-auto-scaling-group --auto-scaling-group-name assoc04-asg \
  --health-check-type ELB
```

Inspect:

```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names assoc04-asg \
  --query "AutoScalingGroups[0].Instances[].{Id:InstanceId,AZ:AvailabilityZone,State:LifecycleState,Health:HealthStatus,LT:LaunchTemplate.Version}" \
  --output table

aws autoscaling describe-scaling-activities --auto-scaling-group-name assoc04-asg \
  --max-items 5 --query "Activities[].{Time:StartTime,Status:StatusCode,Why:Cause}" --output table
```

`describe-scaling-activities` is the first place to look when "the ASG isn't launching": it shows errors such as an invalid AMI, insufficient capacity or a missing IAM permission.

### 3.5 Target tracking

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name assoc04-asg \
  --policy-name cpu-50 \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": { "PredefinedMetricType": "ASGAverageCPUUtilization" },
    "TargetValue": 50.0
  }'
```

Behind an ALB, request count per target is usually better:

```json
{
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ALBRequestCountPerTarget",
    "ResourceLabel": "app/assoc03-alb/0123456789abcdef/targetgroup/assoc03-web/fedcba9876543210"
  },
  "TargetValue": 800.0
}
```

`ResourceLabel` is the end of the ALB ARN (from `app/`) joined with `/` to the end of the target group ARN (from `targetgroup/`).

Target tracking creates two CloudWatch alarms (one high, one low) named `TargetTracking-assoc04-asg-...`. Don't edit them.

### 3.6 Step scaling with your own alarm

```bash
STEP_ARN=$(aws autoscaling put-scaling-policy \
  --auto-scaling-group-name assoc04-asg \
  --policy-name cpu-step-out \
  --policy-type StepScaling \
  --adjustment-type ChangeInCapacity \
  --metric-aggregation-type Average \
  --step-adjustments \
     MetricIntervalLowerBound=0,MetricIntervalUpperBound=20,ScalingAdjustment=1 \
     MetricIntervalLowerBound=20,ScalingAdjustment=2 \
  --query PolicyARN --output text)

aws cloudwatch put-metric-alarm \
  --alarm-name assoc04-cpu-high \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=AutoScalingGroupName,Value=assoc04-asg \
  --statistic Average --period 60 --evaluation-periods 2 \
  --threshold 60 --comparison-operator GreaterThanOrEqualToThreshold \
  --alarm-actions $STEP_ARN
```

- `--adjustment-type`: `ChangeInCapacity` (add N), `PercentChangeInCapacity` or `ExactCapacity`.
- `--step-adjustments`: bounds relative to the alarm threshold: 60-80% adds 1, above 80% adds 2.
- `--alarm-actions`: the alarm invokes the policy.

### 3.7 Scheduled actions

```bash
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name assoc04-asg \
  --scheduled-action-name weekday-morning \
  --recurrence "0 8 * * MON-FRI" \
  --time-zone "America/New_York" \
  --min-size 2 --max-size 4 --desired-capacity 2

aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name assoc04-asg \
  --scheduled-action-name weekday-evening \
  --recurrence "0 19 * * MON-FRI" \
  --time-zone "America/New_York" \
  --min-size 1 --desired-capacity 1
```

- `--recurrence`: standard cron (minute hour day month weekday).
- `--time-zone`: an IANA zone name; without it, times are UTC.
- One-off actions use `--start-time 2026-12-24T07:00:00Z` instead of `--recurrence`.

### 3.8 Predictive scaling (forecast only)

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name assoc04-asg \
  --policy-name predictive-cpu \
  --policy-type PredictiveScaling \
  --predictive-scaling-configuration '{
    "MetricSpecifications": [{
      "TargetValue": 50,
      "PredefinedMetricPairSpecification": { "PredefinedMetricType": "ASGCPUUtilization" }
    }],
    "Mode": "ForecastOnly"
  }'

aws autoscaling get-predictive-scaling-forecast \
  --auto-scaling-group-name assoc04-asg --policy-name predictive-cpu \
  --start-time $(date -u +%Y-%m-%dT%H:00:00Z) \
  --end-time $(date -u -d '+1 day' +%Y-%m-%dT%H:00:00Z)
```

- `"Mode": "ForecastOnly"`: produce forecasts without acting. Compare them with reality for a week or two, then switch to `ForecastAndScale`.

### 3.9 Manual capacity, healing and protection

```bash
aws autoscaling set-desired-capacity --auto-scaling-group-name assoc04-asg --desired-capacity 3

aws autoscaling set-instance-health --instance-id i-0abc... --health-status Unhealthy

aws autoscaling terminate-instance-in-auto-scaling-group --instance-id i-0abc... \
  --no-should-decrement-desired-capacity

aws autoscaling set-instance-protection --auto-scaling-group-name assoc04-asg \
  --instance-ids i-0abc... --protected-from-scale-in

aws autoscaling suspend-processes --auto-scaling-group-name assoc04-asg \
  --scaling-processes ReplaceUnhealthy
aws autoscaling resume-processes --auto-scaling-group-name assoc04-asg \
  --scaling-processes ReplaceUnhealthy
```

- `--no-should-decrement-desired-capacity`: terminate and replace (desired stays the same).
- `suspend-processes ReplaceUnhealthy`: stop the ASG from killing an instance while you debug it. Always resume afterwards.

### 3.10 Instance refresh

```bash
aws autoscaling start-instance-refresh \
  --auto-scaling-group-name assoc04-asg \
  --desired-configuration '{"LaunchTemplate":{"LaunchTemplateName":"assoc04-lt","Version":"2"}}' \
  --preferences '{"MinHealthyPercentage":50,"InstanceWarmup":60,"SkipMatching":true,"AutoRollback":true}'

aws autoscaling describe-instance-refreshes --auto-scaling-group-name assoc04-asg \
  --query "InstanceRefreshes[0].{Status:Status,Pct:PercentageComplete,Left:InstancesToUpdate}"
```

- `--desired-configuration`: the launch template version to move to. The ASG is updated to it when the refresh succeeds.
- `MinHealthyPercentage 50`: with 2 instances, replace 1 at a time.
- `AutoRollback`: on failure, return to the previous configuration.
- `aws autoscaling cancel-instance-refresh` stops it; `aws autoscaling rollback-instance-refresh` reverts it.

### 3.11 Lifecycle hooks

```bash
aws autoscaling put-lifecycle-hook \
  --auto-scaling-group-name assoc04-asg \
  --lifecycle-hook-name drain-logs \
  --lifecycle-transition autoscaling:EC2_INSTANCE_TERMINATING \
  --heartbeat-timeout 120 \
  --default-result CONTINUE
```

- `--lifecycle-transition`: `autoscaling:EC2_INSTANCE_LAUNCHING` or `autoscaling:EC2_INSTANCE_TERMINATING`.
- `--heartbeat-timeout`: seconds to wait in the `:Wait` state.
- `--default-result`: what happens on timeout.

Your automation finishes the hook:

```bash
aws autoscaling complete-lifecycle-action \
  --auto-scaling-group-name assoc04-asg \
  --lifecycle-hook-name drain-logs \
  --instance-id i-0abc... \
  --lifecycle-action-result CONTINUE
```

### 3.12 Warm pool

```bash
aws autoscaling put-warm-pool --auto-scaling-group-name assoc04-asg \
  --pool-state Stopped --min-size 1

aws autoscaling describe-warm-pool --auto-scaling-group-name assoc04-asg \
  --query "Instances[].{Id:InstanceId,State:LifecycleState}"

aws autoscaling delete-warm-pool --auto-scaling-group-name assoc04-asg --force-delete
```

- `--pool-state`: `Stopped`, `Running` or `Hibernated`.
- `--min-size`: instances to keep in the pool.

### 3.13 Command reference

| Command | Purpose |
|---|---|
| `aws ec2 create-launch-template` / `create-launch-template-version` | Template and versions |
| `aws ec2 modify-launch-template --default-version` | Promote a version to `$Default` |
| `aws autoscaling create-auto-scaling-group` / `update-auto-scaling-group` | Create/modify the group |
| `aws autoscaling attach-load-balancer-target-groups` | Register with a target group |
| `aws autoscaling describe-auto-scaling-groups` / `describe-scaling-activities` | State and history (first stop when debugging) |
| `aws autoscaling put-scaling-policy --policy-type TargetTrackingScaling\|StepScaling\|PredictiveScaling` | Dynamic and predictive policies |
| `aws autoscaling put-scheduled-update-group-action` | Scheduled scaling |
| `aws autoscaling set-desired-capacity` / `set-instance-health` | Manual control |
| `aws autoscaling suspend-processes` / `resume-processes` | Pause healing or scaling for debugging |
| `aws autoscaling start-instance-refresh` / `describe-instance-refreshes` | Rolling replacement |
| `aws autoscaling put-lifecycle-hook` / `complete-lifecycle-action` | Launch/terminate hooks |
| `aws autoscaling put-warm-pool` / `delete-warm-pool` | Pre-initialized capacity |
| `aws autoscaling delete-auto-scaling-group --force-delete` | Delete group and its instances |

---

## 4. Hands-on lab

**Goal:** build an ASG, watch it heal itself, scale it with load, roll out a new version, and see a lifecycle hook pause a termination.

**Cost:** up to four `t3.micro` instances for about an hour (Free Tier covers 750 hours a month of `t3.micro` for eligible accounts, shared across all instances). No load balancer is required. If you attach the ALB from chapter 03, it bills hourly.

1. Run sections 3.1 to 3.4 (create version 2 in section 3.3, but keep the ASG pinned to version 1). Wait until `describe-auto-scaling-groups` shows two `InService` instances in different AZs.
2. **Self-healing.** Terminate one instance directly with `aws ec2 terminate-instances --instance-ids <id>`. Within a minute or two, `describe-scaling-activities` shows a replacement launching. Note the `Cause` text.
3. **Target tracking.** Run section 3.5. Then generate CPU load on all instances for 15 minutes through Systems Manager:

   ```bash
   aws ssm send-command --document-name AWS-RunShellScript \
     --targets Key=tag:aws:autoscaling:groupName,Values=assoc04-asg \
     --parameters 'commands=["timeout 900 sh -c \"yes > /dev/null & yes > /dev/null & wait\""]'
   ```

   Watch `describe-scaling-activities` and the alarms (`aws cloudwatch describe-alarms --alarm-name-prefix TargetTracking-assoc04 --query "MetricAlarms[].{N:AlarmName,S:StateValue}" --output table`). The group should grow toward 4. After the load stops, it scales back in more slowly than it scaled out (by design).
4. **Lifecycle hook.** Run section 3.11. Then `aws autoscaling set-desired-capacity --auto-scaling-group-name assoc04-asg --desired-capacity 1`. One instance enters `Terminating:Wait`. Complete it with `complete-lifecycle-action` (or let the 120-second timeout expire) and watch it terminate.
5. **Instance refresh.** Set desired back to 2, wait for `InService`, then run section 3.10 to move to version 2. When it reaches `Successful`, connect to an instance with `aws ssm start-session --target <id>` and run `curl -s localhost` to see `version 2`.
6. **Scheduled action.** Create the two scheduled actions in section 3.7 and list them with `aws autoscaling describe-scheduled-actions --auto-scaling-group-name assoc04-asg`. Explain what the group's capacity will be at 10:00 and 21:00 New York time on a weekday.
7. *(Optional)* Run section 3.12, scale out by one and compare the time to `InService` with and without the warm pool.

## 5. Cleanup

Delete the group first (it terminates its instances), then everything it used.

```bash
# 1. ASG with its instances, warm pool, hooks, policies and scheduled actions
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name assoc04-asg --force-delete

# Wait until it's gone (no output means deleted)
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names assoc04-asg \
  --query "AutoScalingGroups[].Status" --output text

# 2. Alarms you created yourself (target tracking alarms are deleted with their policy)
aws cloudwatch delete-alarms --alarm-names assoc04-cpu-high

# 3. Launch template (all versions)
aws ec2 delete-launch-template --launch-template-name assoc04-lt

# 4. Security group (after instances are gone)
aws ec2 delete-security-group --group-id $SG_ID

# 5. IAM role and instance profile
aws iam remove-role-from-instance-profile --instance-profile-name assoc04-ec2 --role-name assoc04-ec2
aws iam delete-instance-profile --instance-profile-name assoc04-ec2
aws iam detach-role-policy --role-name assoc04-ec2 \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name assoc04-ec2
```

`--force-delete` terminates instances without waiting for scale-in. If you skip it, you must first set min, max and desired to 0 and wait. Confirm no instances remain with `aws ec2 describe-instances --filters Name=tag:Project,Values=assoc04 Name=instance-state-name,Values=pending,running,stopped --query "Reservations[].Instances[].InstanceId"`. **Stopped instances in a warm pool still incur EBS charges** until the group is deleted.

## 6. Common mistakes

- **EC2 health checks behind a load balancer.** The app dies, the instance stays, capacity silently shrinks. Use `ELB`.
- **Grace period shorter than boot time.** Instances are killed while booting: a launch-terminate loop that `describe-scaling-activities` makes obvious.
- **`$Latest` in production.** Someone saves a test version and the next scale-out launches it.
- **Expecting a new template version to update running instances.** It doesn't. Use instance refresh.
- **Min = 1.** One AZ failure (or one instance failure) means an outage until the replacement boots. Production min is usually at least 2, one per AZ.
- **Max too low** to absorb a real spike, or too high to protect the bill. Set it deliberately and alarm when desired reaches max.
- **Scaling on a metric that doesn't track load.** CPU on an I/O-bound app never rises; use request count or queue depth.
- **Several simple scaling policies fighting each other.** Use one target tracking policy plus scheduled actions.
- **Scheduled actions in UTC by accident.** Set `--time-zone`.
- **Leaving processes suspended after debugging.** The group stops healing itself.
- **Stateful instances.** If losing an instance loses data, the ASG can't help you. Keep state in RDS, DynamoDB, S3 or EFS.

## 7. Review questions

1. What's the difference between `$Default` and `$Latest`, and which is safer for a production ASG?
2. An ASG has min 2, desired 4, max 6. A target tracking policy wants 8 instances. How many run? What if a scheduled action sets min to 5 while the policy wants 3?
3. *Scenario:* an application behind an ALB occasionally deadlocks. The OS keeps running, the ALB marks the target unhealthy, but the instance is never replaced. What's wrong?
4. *Scenario:* new instances are terminated about 60 seconds after launch, over and over. The app takes 4 minutes to start. What's the cause and fix?
5. *Scenario:* traffic grows every weekday at 9 a.m. and drops at 6 p.m.; the app takes 5 minutes to boot and users see slowness every morning. Name two features that fix this.
6. *Scenario:* before an instance is terminated during scale-in, it must upload its local logs to S3. What do you use?
7. You updated the launch template to a new AMI. How do you get all running instances onto it with no downtime, and automatically roll back if errors spike?
8. When would you choose step scaling over target tracking?

<details>
<summary>Answers</summary>

1. `$Default` is the version explicitly marked as default; `$Latest` is always the newest version. A pinned version number (or `$Default` with a controlled promotion process) is safer; `$Latest` lets any new version affect the next launch.
2. 6: desired can never exceed max. In the second case, 5: desired can never go below min.
3. The ASG uses EC2 health checks only. Set the health check type to `ELB` so target group health failures cause replacement.
4. The health check grace period (or the ALB health check timing) is shorter than boot time, so the instance is marked unhealthy and replaced before it finishes starting. Set the grace period above the real boot time (for example 300 s), and make the app boot faster if you can.
5. Scheduled scaling (raise capacity at 8:45 a.m.) and/or predictive scaling (learns the weekday pattern and scales ahead). A warm pool reduces the boot delay further.
6. A lifecycle hook on `autoscaling:EC2_INSTANCE_TERMINATING`, with automation (for example EventBridge triggering SSM Run Command or Lambda) that uploads the logs and then calls `complete-lifecycle-action`.
7. Start an instance refresh with the new template version as the desired configuration, a high `MinHealthyPercentage`, `AutoRollback` enabled and a CloudWatch alarm specification on the error rate.
8. When you need different responses to different breach sizes (add 1 for a small breach, add 5 for a large one), or you need to scale on a metric and alarm logic that target tracking can't express.

</details>

## Key takeaways

- **Launch template = what, ASG = where and how many, scaling policies = when.**
- Launch templates are versioned and immutable; pin versions in production and roll out with **instance refresh**.
- **Min protects availability, max protects the bill, desired is what policies move.**
- **Target tracking first**, scheduled for known events, predictive for repeating patterns, step when you need graduated responses.
- **Use ELB health checks behind a load balancer** and set the grace period longer than boot time.
- Lifecycle hooks run work at launch and termination; warm pools make slow-booting apps scale fast.

**Previous:** [Chapter 03 · Elastic Load Balancing](03-elastic-load-balancing.md) · **Next:** [Chapter 05 · Route 53 and DNS Routing](05-route53-and-dns-routing.md)
