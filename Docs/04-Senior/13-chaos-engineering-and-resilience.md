# Chapter 13 · Chaos Engineering and Resilience Testing

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Chapter 05 · Multi-Region Architecture](05-multi-region-architecture.md), [Chapter 06 · Disaster Recovery](06-disaster-recovery.md), [Associate Chapter 04 · Auto Scaling and Launch Templates](../02-Associate/04-auto-scaling-and-launch-templates.md), [Associate Chapter 15 · CloudWatch in Depth](../02-Associate/15-cloudwatch-in-depth.md)
> **Exam relevance:** SAP-C02, Domain 2 (Design for New Solutions: reliability) and Domain 3 (Continuous Improvement for Existing Solutions)

## Learning objectives

By the end of this chapter you can:

- Explain what chaos engineering is, and what it is not, in terms a risk-averse executive accepts.
- Write a steady-state hypothesis with measurable signals.
- Control blast radius with targeting, stop conditions and progressive rollout of experiments.
- Build, run and stop AWS Fault Injection Service (FIS) experiments from templates.
- Choose experiments that match your architecture's real failure modes.
- Plan and facilitate a game day, and turn findings into engineering work.
- Use AWS Resilience Hub to score an application against RTO and RPO targets.

---

## 1. Theory

### 1.1 Why break things on purpose

Every architecture diagram in this course contains claims: "Multi-AZ, so an AZ failure is transparent", "the ASG replaces failed instances", "the cache can fail and the database absorbs the load", "we can fail over to us-west-2 in 15 minutes". **Until those claims have been tested, they are hypotheses.**

**Chaos engineering is the discipline of experimenting on a system to build confidence in its ability to withstand turbulent conditions in production.** The emphasis is on *experimenting* and *confidence*: it is the scientific method applied to resilience, not random destruction.

| Chaos engineering is | Chaos engineering is not |
|---|---|
| Controlled experiments with a hypothesis | Randomly breaking production to see what happens |
| Starting small and expanding blast radius gradually | Starting with "terminate the database" |
| Run with stop conditions and an abort plan | Running without monitoring |
| A way to find weaknesses before customers do | A replacement for testing, code review or DR plans |
| Valuable in pre-production first, production when mature | Only valid in production |

**Why tests are not enough.** Unit and integration tests check behavior you expected. Distributed systems fail in ways nobody expected: retry storms, connection pool exhaustion, DNS caching that ignores a failover, a health check that passes while the app is broken, a timeout set to 60 seconds in a library nobody configured. These are emergent properties; you only find them by injecting real faults into the real system.

### 1.2 The principles

The widely cited principles of chaos engineering (from the *Principles of Chaos Engineering*) are:

1. **Build a hypothesis around steady-state behavior.** Measure output the business cares about, not internal mechanics.
2. **Vary real-world events.** Inject faults that actually happen: instance loss, AZ impairment, latency, dependency errors, throttling, clock skew, full disks.
3. **Run experiments in production** (eventually). Staging never has the same traffic, data or configuration.
4. **Automate experiments to run continuously.** Systems drift; last quarter's result is stale.
5. **Minimize blast radius.** Contain the impact so a failed experiment teaches without harming.

### 1.3 The steady-state hypothesis

A good hypothesis is falsifiable and uses customer-facing signals:

> **"When one of the three web instances is terminated, the p99 latency of `/checkout` stays below 800 ms and the 5xx rate stays below 0.5%, measured at the load balancer, and the Auto Scaling group restores capacity to 3 within 5 minutes."**

| Part | Example | Why it matters |
|---|---|---|
| Fault | Terminate 1 of 3 instances | Specific, reproducible |
| Steady-state signals | p99 latency, 5xx rate, orders per minute | Business-relevant, already monitored |
| Thresholds | < 800 ms, < 0.5% | Make the result pass or fail, not "looks OK" |
| Recovery expectation | Capacity back to 3 in 5 minutes | Tests the self-healing claim |
| Measurement point | Load balancer metrics | Close to the customer |

**Failure mode: measuring the wrong thing.** "CPU stayed normal" is not a steady state. Customers do not experience CPU. If you have no business-level SLI (Associate Chapter 15, Professional Chapter 13), build that first: you cannot run meaningful chaos experiments on a system you cannot observe.

### 1.4 Blast radius and safety

Blast radius is how much can go wrong if the experiment goes worse than expected. Control it on four axes:

| Axis | Smallest | Larger | Largest |
|---|---|---|---|
| **Environment** | Dev | Staging / pre-prod | Production |
| **Scope** | One instance, one pod | One AZ, one service | A region, all dependencies |
| **Traffic** | Synthetic only | A percentage of real traffic (cell, canary) | All users |
| **Duration** | Seconds | Minutes | Hours |

Expand one axis at a time. Safety mechanisms, in order of importance:

1. **Stop conditions:** CloudWatch alarms that automatically stop the experiment when a guardrail metric breaches (for example 5xx rate > 2%).
2. **Bounded targets:** select by tags and a count or percentage, never "all instances".
3. **Automatic rollback of the fault:** many actions have a duration and undo themselves (stop instances and start them again after N minutes, network disruption for N minutes).
4. **A human with a stop button** watching dashboards during early runs.
5. **Communication:** on-call and support know an experiment is running. An unannounced experiment that pages the on-call team at 3 a.m. destroys trust in the program.
6. **Timing:** business hours, when people are around to respond; not during peak sales or a deploy freeze.

### 1.5 AWS Fault Injection Service (FIS)

**AWS FIS** is a managed service for running fault injection experiments against AWS resources, with built-in safety controls.

```
 Experiment template
 ├── Targets:  which resources (by ARN, tags, filters) + selection mode
 │             e.g. aws:ec2:instance, tag chaos=allowed, COUNT(1) or PERCENT(25)
 ├── Actions:  what to do, with parameters and ordering (startAfter)
 │             e.g. aws:ec2:terminate-instances, aws:fis:wait, aws:ssm:send-command
 ├── Stop conditions: CloudWatch alarm ARNs (or none)
 ├── IAM role: what FIS may do (assumed by fis.amazonaws.com)
 └── Logging: CloudWatch Logs or S3
          │
          ▼ start-experiment
 Experiment: pending ──► initiating ──► running ──► completed / stopped / failed
```

**Common actions** (the full list is available with `aws fis list-actions`; check it, it grows):

| Category | Action examples | Tests |
|---|---|---|
| EC2 | `aws:ec2:terminate-instances`, `aws:ec2:stop-instances`, `aws:ec2:reboot-instances`, `aws:ec2:send-spot-instance-interruptions` | Self-healing, ASG replacement, Spot handling |
| Capacity | `aws:ec2:asg-insufficient-instance-capacity-error` | Behavior when scaling cannot get capacity |
| OS-level via SSM | `aws:ssm:send-command` with AWS FIS documents (CPU stress, memory stress, network latency, kill process, disk fill) | Saturation, noisy neighbors, slow dependencies |
| Network | `aws:network:disrupt-connectivity` (subnet-level), cross-region connectivity disruption | AZ isolation, dependency loss |
| Databases | `aws:rds:failover-db-cluster`, `aws:rds:reboot-db-instances` | Failover time, connection handling, DNS caching |
| Containers | `aws:ecs:stop-task`, ECS task-level stress actions, `aws:eks:pod-*` actions, `aws:eks:terminate-nodegroup-instances` | Orchestrator recovery |
| AWS API errors | `aws:fis:inject-api-internal-error`, `aws:fis:inject-api-throttle-error`, `aws:fis:inject-api-unavailable-error` (for supported services, scoped to a role) | Retry and backoff logic in your code |
| Flow | `aws:fis:wait` | Pauses between steps |

**Scenarios:** FIS provides a **scenario library** of prebuilt multi-action templates, such as an **AZ power interruption** scenario (stops instances, makes subnets unreachable, fails over databases in one AZ at once) and cross-region connectivity scenarios. These model real large-scale events far better than single actions.

**Selection modes:** `ALL`, `COUNT(n)`, `PERCENT(n)`. Use `COUNT` or `PERCENT` with tag filters; `ALL` with a broad filter is how experiments become incidents.

**IAM:** the experiment role is trusted by `fis.amazonaws.com` and needs permissions for the actions. AWS provides managed policies such as `AWSFaultInjectionSimulatorEC2Access`, `AWSFaultInjectionSimulatorNetworkAccess`, `AWSFaultInjectionSimulatorRDSAccess`, `AWSFaultInjectionSimulatorSSMAccess`, `AWSFaultInjectionSimulatorECSAccess` and `AWSFaultInjectionSimulatorEKSAccess`. Scope who may *start* experiments separately (only a chaos-operator role in production), and consider an SCP that restricts FIS to tagged resources in production accounts.

**Multi-account:** FIS supports multi-account experiments from an orchestrator account using target account configurations, which matters for landing zones where one application spans accounts.

**Cost:** FIS bills per action-minute (check current price). The real cost is the resources you inject faults into.

### 1.6 Choosing experiments: start from failure modes

Do not pick experiments from the action list. Pick them from your architecture's claims and its history of incidents:

| Claim in the design | Experiment | Typical finding |
|---|---|---|
| "ASG self-heals" | Terminate 1 instance | Health check grace period too long; capacity drops below need during replacement |
| "Multi-AZ survives an AZ loss" | AZ power interruption scenario, or disrupt connectivity for one subnet set | Remaining AZs lack capacity (static stability not designed in); NAT gateway was in the failed AZ |
| "Aurora fails over in under a minute" | `aws:rds:failover-db-cluster` | App caches DNS for minutes; connection pools hold dead connections |
| "The cache is optional" | Stop or isolate the cache cluster | Database overwhelmed: cache stampede |
| "We retry dependency errors" | Inject API throttling or latency | Retries without jitter cause a retry storm |
| "Spot interruptions are handled" | Send Spot interruption notices | Work lost because the 2-minute notice is ignored |
| "Region failover in 15 min" | Disrupt cross-region connectivity, run the DR runbook | Runbook steps out of date, missing permissions in DR region |
| "We alert on X" | Any fault | Alarm did not fire, or paged the wrong team |

The last row is underrated: **every experiment is also a test of your observability and on-call process.**

### 1.7 Game days

A **game day** is a scheduled exercise where a team runs one or more experiments (or a simulated incident) and practices the human response: detection, escalation, diagnosis, communication and recovery.

**Roles:**

| Role | Responsibility |
|---|---|
| Facilitator ("game master") | Runs the plan, injects faults, holds the stop button, keeps time |
| Responders | The on-call team, ideally not told the exact fault in advance |
| Observers / scribe | Record the timeline: when was it detected, by what, what was tried |
| Stakeholder liaison | Practices status communication if the scenario calls for it |

**Structure:**

1. **Before:** objectives, hypothesis, scope, stop conditions, rollback, approvals, announcement to support and adjacent teams.
2. **During:** inject, observe, respond as if real; the facilitator stops if guardrails breach.
3. **After:** a blameless review (Chapter 15) within days: what we expected, what happened, what surprised us, action items with owners and dates.

**Measure the program by action items closed**, not by experiments run. A game day that finds five issues and fixes none was an expensive meeting.

### 1.8 Maturity: from game days to continuous chaos

```
Level 1  Ad hoc         : manual experiments in dev, a first game day
Level 2  Repeatable     : FIS templates in version control, regular game days in staging
Level 3  Production     : small-blast-radius experiments in production, business hours, stop conditions
Level 4  Continuous     : experiments in CI/CD pipelines (e.g. after each deploy to staging)
                          and scheduled in production; results tracked as resilience SLOs
```

Running experiments from a pipeline is a natural next step: deploy to staging, run an FIS template, fail the pipeline if a stop condition fired or the hypothesis failed.

**When NOT to do chaos engineering (yet):** when there is no monitoring of customer-facing signals; when known resilience gaps already exist (fix them first; an experiment that confirms what you know wastes time and goodwill); when the team has no capacity to fix findings; or during a period of instability.

### 1.9 AWS Resilience Hub

**AWS Resilience Hub** assesses an application's architecture against resilience targets and recommends improvements. It is analysis, not fault injection: they complement each other.

```
 Define app  (from CloudFormation stacks, Terraform state files, resource groups,
              AppRegistry applications, or EKS clusters)
     │
 Attach resiliency policy: target RTO and RPO for each disruption type
     │   Software / application, Hardware (single instance), AZ, Region
     ▼
 Assessment ──► estimated RTO/RPO per disruption vs target ──► policy met / breached
     │          resilience score
     ▼
 Recommendations: architecture changes (e.g. enable Multi-AZ), alarms,
                  SOPs (SSM documents), and FIS experiment templates to validate
```

**Policy tiers** are predefined templates (from mission-critical to non-critical) that set suggested targets; you can define your own values.

**How to use it well:** run assessments in the pipeline after infrastructure changes so drift away from the policy is caught; treat the generated FIS templates as a starting point for your experiment library; and remember that its RTO estimates are based on the architecture it can see, not your runbooks or your team. Only experiments and game days validate the human side.

### 1.10 Defending a chaos program to leadership

Executives hear "we want to break production on purpose". Reframe in risk and cost terms:

- **"We are already running these experiments; we just don't schedule them."** Instances fail, AZs degrade, dependencies throttle. The choice is whether we discover our weaknesses at 2 p.m. with the team ready, or at 2 a.m. with customers watching.
- **Quantify:** last year's incidents, their duration and cost; which of them a specific experiment would have caught.
- **Show the safety:** small blast radius, stop conditions, business hours, staged expansion, approvals.
- **Promise measurable outcomes:** number of resilience gaps found and fixed, improvement in mean time to detect, RTO verified rather than assumed.

---

## 2. Real-world scenario

### "Corvid Ticketing" before the stadium tour on-sale

**The company:** an event ticketing platform. A major stadium tour goes on sale in 8 weeks; last year's biggest on-sale had a 22-minute partial outage when one AZ had elevated network errors. The architecture: ALB, ECS on Fargate across 3 AZs, Aurora PostgreSQL with one replica, ElastiCache for Redis for seat holds, SQS for order processing.

**The design review: how to gain confidence before the on-sale.**

| Option | What | Pros | Cons |
|---|---|---|---|
| A · Load test only | Large synthetic load test in staging | Validates capacity | Says nothing about failure behavior |
| B · Architecture review only | Resilience Hub assessment + expert review | Cheap, fast | Validates the design on paper, not the code or the people |
| **C · Assess, then experiment, then game day** | Resilience Hub to find gaps; FIS experiments in staging under load; one production game day with small blast radius | Validates design, code and response | 3 weeks of focused effort from two teams |

**Decision:** Option C. Argument to the VP of Engineering: one on-sale outage of 20 minutes would cost far more in refunds, fees and reputation than three weeks of two teams' time.

**Experiments and findings:**

| Hypothesis | Experiment | Result | Fix |
|---|---|---|---|
| Losing 1 of 3 AZs keeps checkout p99 < 1 s | FIS AZ power interruption scenario in staging under 60% of expected peak load | **Failed:** remaining tasks hit 95% CPU; ECS Service Auto Scaling took 6 minutes | Static stability: run with enough capacity to lose one AZ (each AZ sized for 50% of peak); pre-scale before on-sale |
| Aurora failover is transparent | `aws:rds:failover-db-cluster` | **Failed:** 70 seconds of errors; the app's connection pool kept dead connections | Pool validation on borrow, lower DNS TTL in the driver, retry with jitter on writes |
| Redis failure degrades gracefully | Isolate the Redis subnet | **Failed:** seat holds failed and checkout errored | Fallback seat-hold path in Aurora with a feature flag |
| Throttled SQS sends are retried | Inject API throttle errors on SQS for the app role | Passed | None |
| On-call detects an AZ issue within 5 min | Production game day: stop 1 of 9 tasks per AZ, then disrupt one AZ's subnet for 3 minutes at 10% traffic | Detected in 4 minutes, but the alert went to the wrong team | Alert routing fixed; runbook updated |

**Outcome:** after fixes, the AZ experiment was re-run: p99 stayed below 700 ms. Resilience Hub's assessment moved from "policy breached" for AZ disruption to "policy met". On the day of the on-sale, an unrelated Fargate task failure spike in one AZ was absorbed with no customer impact.

**Lesson:** three of four design claims were false. None would have been found by a load test or a diagram review. Experiments turn claims into evidence.

---

## 3. Commands

### 3.1 Explore FIS actions and scenario templates

```bash
aws fis list-actions \
  --query "actions[].[id,description]" --output table | head -40

aws fis get-action --id aws:ec2:terminate-instances
```

- `list-actions`: every fault FIS supports in this region.
- `get-action`: parameters and target types for one action.

### 3.2 IAM role for FIS

```bash
cat > fis-trust.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow",
    "Principal": { "Service": "fis.amazonaws.com" },
    "Action": "sts:AssumeRole" }] }
EOF

aws iam create-role --role-name fis-lab-role \
  --assume-role-policy-document file://fis-trust.json

aws iam attach-role-policy --role-name fis-lab-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSFaultInjectionSimulatorEC2Access
```

For production, write a narrower policy limited to tagged resources instead of the broad managed policy.

### 3.3 A stop-condition alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name chaos-lab-capacity-guardrail \
  --namespace AWS/AutoScaling --metric-name GroupInServiceInstances \
  --dimensions Name=AutoScalingGroupName,Value=chaos-lab-asg \
  --statistic Minimum --period 60 --evaluation-periods 1 \
  --threshold 1 --comparison-operator LessThanThreshold \
  --treat-missing-data breaching
```

- The alarm fires if fewer than 1 instance is in service: the experiment should never take the group to zero.
- ASG group metrics must be enabled (section 4) for this metric to exist.
- `--treat-missing-data breaching`: if the metric disappears, assume the worst and stop.

### 3.4 Experiment template

Save as `terminate-one.json`:

```json
{
  "description": "Terminate one tagged instance in chaos-lab-asg; expect ASG to replace it",
  "targets": {
    "labInstances": {
      "resourceType": "aws:ec2:instance",
      "resourceTags": { "chaos": "allowed" },
      "filters": [{ "path": "State.Name", "values": ["running"] }],
      "selectionMode": "COUNT(1)"
    }
  },
  "actions": {
    "terminateOne": {
      "actionId": "aws:ec2:terminate-instances",
      "targets": { "Instances": "labInstances" }
    }
  },
  "stopConditions": [{
    "source": "aws:cloudwatch:alarm",
    "value": "arn:aws:cloudwatch:us-east-1:123456789012:alarm:chaos-lab-capacity-guardrail"
  }],
  "roleArn": "arn:aws:iam::123456789012:role/fis-lab-role",
  "tags": { "Name": "chaos-lab-terminate-one" }
}
```

- `resourceTags` + `filters`: only running instances tagged `chaos=allowed`.
- `selectionMode: COUNT(1)`: exactly one target, chosen at random.
- `stopConditions`: if the alarm is in `ALARM` at start or during the run, FIS stops the experiment. Use `{"source": "none"}` only in sandboxes.

```bash
aws fis create-experiment-template --cli-input-json file://terminate-one.json \
  --query "experimentTemplate.id" --output text
```

### 3.5 Run, watch and stop

```bash
aws fis start-experiment --experiment-template-id EXT1a2b3c4d5e6f7 \
  --tags Purpose=chaos-lab --query "experiment.id" --output text

aws fis get-experiment --id EXP1a2b3c4d5e6f7 \
  --query "experiment.{state:state.status,reason:state.reason,actions:actions}"

# Emergency stop
aws fis stop-experiment --id EXP1a2b3c4d5e6f7

aws fis list-experiments \
  --query "experiments[].[id,state.status,creationTime]" --output table
```

Example `get-experiment` output after completion:

```json
{
  "state": "completed",
  "reason": "Experiment completed.",
  "actions": { "terminateOne": { "actionId": "aws:ec2:terminate-instances",
                                 "state": { "status": "completed" } } }
}
```

A status of `stopped` with reason mentioning a stop condition means your guardrail fired: that is a result, not a failure of the tool.

### 3.6 OS-level fault with SSM (example action block)

```json
"cpuStress": {
  "actionId": "aws:ssm:send-command",
  "parameters": {
    "documentArn": "arn:aws:ssm:us-east-1::document/AWSFIS-Run-CPU-Stress",
    "documentParameters": "{\"DurationSeconds\":\"120\"}",
    "duration": "PT3M"
  },
  "targets": { "Instances": "labInstances" }
}
```

Requires the SSM agent and an instance profile allowing Systems Manager (Professional Chapter 14), and the `AWSFaultInjectionSimulatorSSMAccess` policy on the FIS role.

### 3.7 Resilience Hub

```bash
aws resiliencehub create-resiliency-policy \
  --policy-name tier1-web \
  --tier Critical \
  --policy '{"Software":{"rtoInSecs":300,"rpoInSecs":60},"Hardware":{"rtoInSecs":300,"rpoInSecs":60},"AZ":{"rtoInSecs":300,"rpoInSecs":60},"Region":{"rtoInSecs":3600,"rpoInSecs":900}}'

aws resiliencehub create-app --name checkout \
  --policy-arn <policy-arn>

aws resiliencehub import-resources-to-draft-app-version \
  --app-arn <app-arn> \
  --source-arns arn:aws:cloudformation:us-east-1:123456789012:stack/checkout/abc123

aws resiliencehub publish-app-version --app-arn <app-arn>

aws resiliencehub start-app-assessment \
  --app-arn <app-arn> --app-version release --assessment-name checkout-2026-12

aws resiliencehub describe-app-assessment --assessment-arn <assessment-arn> \
  --query "assessment.{status:assessmentStatus,compliance:complianceStatus,score:resiliencyScore.score}"
```

- `--policy`: target RTO/RPO in seconds per disruption type (`Software`, `Hardware`, `AZ`, `Region`).
- `import-resources-to-draft-app-version`: brings in resources from a CloudFormation stack (Terraform state files and other sources are also supported).
- `--app-version release`: assess the published version.

### 3.8 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws fis list-actions` / `get-action` | Discover available faults and their parameters |
| `aws fis create-experiment-template` | Define targets, actions, stop conditions, role |
| `aws fis start-experiment` / `get-experiment` | Run and watch an experiment |
| `aws fis stop-experiment` | Emergency stop |
| `aws fis delete-experiment-template` | Remove a template |
| `aws cloudwatch put-metric-alarm` | Guardrail alarms used as stop conditions |
| `aws resiliencehub create-resiliency-policy` / `create-app` | Define targets and the application |
| `aws resiliencehub start-app-assessment` | Score the app against its policy |

---

## 4. Hands-on lab

**Goal:** prove (or disprove) that an Auto Scaling group self-heals within 5 minutes, with a stop condition guarding the experiment.

**Cost:** two `t3.micro` instances for about an hour (Free Tier eligible for new accounts) plus a few cents of FIS action-minutes. No load balancer, to keep cost low.

1. **Write the hypothesis first** in a file `hypothesis.md`: "When 1 of 2 instances in `chaos-lab-asg` is terminated, the group returns to 2 InService instances within 5 minutes, and never drops below 1."
2. **Launch template and ASG** (Associate Chapter 04), using the latest Amazon Linux 2023 AMI and default subnets in two AZs, tagging instances with `chaos=allowed`:

   ```bash
   AMI=$(aws ssm get-parameter \
     --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --query Parameter.Value --output text)
   aws ec2 create-launch-template --launch-template-name chaos-lab-lt \
     --launch-template-data "{\"ImageId\":\"$AMI\",\"InstanceType\":\"t3.micro\",\"TagSpecifications\":[{\"ResourceType\":\"instance\",\"Tags\":[{\"Key\":\"chaos\",\"Value\":\"allowed\"}]}]}"
   aws autoscaling create-auto-scaling-group --auto-scaling-group-name chaos-lab-asg \
     --launch-template LaunchTemplateName=chaos-lab-lt,Version='$Latest' \
     --min-size 2 --max-size 3 --desired-capacity 2 \
     --vpc-zone-identifier "subnet-aaaa1111,subnet-bbbb2222"
   aws autoscaling enable-metrics-collection --auto-scaling-group-name chaos-lab-asg \
     --granularity "1Minute"
   ```

3. **Guardrail alarm** (section 3.3). Wait until it shows `OK` (a few minutes after metrics collection starts).
4. **FIS role and template** (sections 3.2 and 3.4).
5. **Record the steady state:** `aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names chaos-lab-asg --query "AutoScalingGroups[0].Instances[].[InstanceId,AvailabilityZone,LifecycleState]"`.
6. **Run the experiment** (section 3.5). Note the start time.
7. **Observe:** every 30 seconds, re-run the command from step 5 and `aws autoscaling describe-scaling-activities --auto-scaling-group-name chaos-lab-asg --max-items 3`. Note when the replacement reaches `InService`.
8. **Conclude:** did the hypothesis hold? Record the time to recovery. Then lower the alarm threshold to 2 (so it is already in `ALARM` as soon as one instance is gone) and re-run: observe the experiment being stopped by the guardrail.
9. **Write a two-paragraph experiment report:** hypothesis, method, result, what you would test next (e.g. the same experiment under load behind an ALB).

## 5. Cleanup

```bash
aws fis delete-experiment-template --id <template-id>

aws autoscaling delete-auto-scaling-group --auto-scaling-group-name chaos-lab-asg --force-delete
aws ec2 delete-launch-template --launch-template-name chaos-lab-lt
aws cloudwatch delete-alarms --alarm-names chaos-lab-capacity-guardrail

aws iam detach-role-policy --role-name fis-lab-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSFaultInjectionSimulatorEC2Access
aws iam delete-role --role-name fis-lab-role
```

- `--force-delete` terminates the instances in the group. Confirm with `aws ec2 describe-instances --filters Name=tag:chaos,Values=allowed Name=instance-state-name,Values=running`.
- If you tried Resilience Hub: `aws resiliencehub delete-app --app-arn <arn>` and `aws resiliencehub delete-resiliency-policy --policy-arn <arn>`.

## 6. Common mistakes

- **No steady-state hypothesis.** Without thresholds, every experiment "looks fine".
- **Starting in production with a big blast radius.** Expand environment, scope, traffic and duration one at a time.
- **No stop conditions, or alarms that are already noisy.** A guardrail alarm that flaps either stops every experiment or is ignored.
- **Unannounced experiments.** Surprise pages make enemies of the people whose cooperation you need.
- **Selecting targets with `ALL` and broad tags.** Use `COUNT` or `PERCENT` and dedicated tags.
- **Running experiments you already know will fail.** Fix known gaps first.
- **Not fixing findings.** Track action items like incident action items; measure closure.
- **Treating Resilience Hub's score as proof.** It assesses the design; only experiments validate behavior and people.

## 7. Review questions

1. What is a steady-state hypothesis? Write one for a queue-based order processor.
2. Name four ways to limit blast radius.
3. What happens if an FIS stop-condition alarm is already in `ALARM` when you start an experiment?
4. *Scenario:* An architecture claims to survive the loss of one AZ. It runs 4 instances across 2 AZs at 70% CPU at peak. What experiment would you run, what do you predict, and what is the design fix?
5. *Scenario:* An Aurora failover test shows 90 seconds of application errors although Aurora reports failover completed in about 30 seconds. List likely causes.
6. *Scenario:* Your VP says chaos engineering is too risky for a payments system. Make the case in three sentences.
7. What is the difference between AWS Resilience Hub and AWS FIS, and how do they work together?
8. What should a game day produce, and how do you measure whether the program is working?

<details>
<summary>Answers</summary>

1. A falsifiable statement about business-level signals under a specific fault. Example: "When one consumer instance is terminated, the age of the oldest message in the orders queue stays below 60 seconds and no messages go to the DLQ, and capacity recovers within 5 minutes."
2. Environment (dev before prod), scope (one instance before one AZ), traffic (synthetic or a small percentage), duration (short), plus bounded target selection (`COUNT`/`PERCENT`, tags) and stop conditions.
3. The experiment does not proceed: FIS checks stop conditions at start and stops the experiment.
4. Run an AZ power interruption scenario (or subnet connectivity disruption for one AZ) at peak-like load. Prediction: the remaining 2 instances need ~140% CPU, so latency and errors spike until scaling catches up (if it can). Fix: static stability, sizing each AZ to carry the full peak alone (or use 3 AZs so each must carry 50%), and/or pre-scaling.
5. Client DNS caching of the old writer endpoint, connection pools holding dead connections without validation, no retry on transient write errors, long TCP or driver timeouts, application health checks failing and causing task restarts.
6. Failures will happen regardless; we choose to find weaknesses during business hours with a small, controlled blast radius and automatic stop conditions, instead of during peak with customers affected. Each experiment targets a specific past incident class and verifies the RTO we already promise to regulators and customers. We start in staging and expand only with evidence.
7. Resilience Hub assesses the architecture against RTO/RPO targets and recommends changes, alarms, SOPs and FIS templates. FIS injects real faults to validate behavior. Use Resilience Hub to find gaps and generate experiments; use FIS to prove the fixes.
8. A timeline, a comparison of expected versus actual behavior, and action items with owners and dates, through a blameless review. Measure the program by findings closed, improvements in detection and recovery times, and verified RTOs, not by the number of experiments run.

</details>

## Key takeaways

- Every resilience claim is a hypothesis until it has been tested by an experiment.
- Write steady-state hypotheses on customer-facing signals with numeric thresholds.
- Contain blast radius on four axes, and always use stop conditions and bounded targeting.
- FIS provides actions, scenarios (such as AZ power interruption), stop conditions and IAM controls; Resilience Hub scores design against RTO/RPO and suggests experiments.
- Game days test people and process as well as systems; the value is in the fixes.

**Previous:** [Chapter 12 · Migration Strategy: the 7 Rs, MGN and DMS](12-migration-strategy.md) · **Next:** [Chapter 14 · Platform Engineering and Landing Zones](14-platform-engineering-and-landing-zones.md)
