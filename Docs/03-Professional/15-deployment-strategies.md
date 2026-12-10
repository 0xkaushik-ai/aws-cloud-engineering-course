# Chapter 15 · Deployment Strategies: Blue/Green, Canary and Rollback

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Chapter 04 · CI/CD Pipelines](04-ci-cd-pipelines.md), [Chapter 06 · ECS and Fargate](06-ecs-and-fargate.md), [Chapter 13 · Observability: Tracing and Structured Logging](13-observability-tracing-and-logging.md), [Associate 03 · Elastic Load Balancing](../02-Associate/03-elastic-load-balancing.md), [Associate 11 · Lambda Fundamentals](../02-Associate/11-lambda-fundamentals.md), [Associate 15 · CloudWatch in Depth](../02-Associate/15-cloudwatch-in-depth.md)
> **Exam relevance:** DOP-C02 Domain 1 (SDLC Automation: deployment strategies, CodeDeploy) and Domain 3 (Resilient Cloud Solutions); DOP-C02 Domain 5 (Incident and Event Response: automated rollback); also tested on DVA-C02

## Learning objectives

By the end of this chapter you can:

- Compare all-at-once, rolling, rolling with an additional batch, immutable, blue/green, canary and linear deployments on downtime, cost, rollback speed and risk.
- Explain why feature flags separate *deploy* from *release*, and when to use them instead of traffic shifting.
- Configure CodeDeploy for EC2, ECS and Lambda, and write the `appspec` file for each, including lifecycle hooks.
- Shift Lambda traffic with weighted aliases, and ALB traffic with weighted target groups.
- Describe ECS blue/green options: CodeDeploy-driven and ECS native.
- Wire CloudWatch alarms to deployments so that bad releases roll back without a human.
- Change database schemas safely during zero-downtime deployments with the expand/contract pattern.

---

## 1. Theory

### 1.1 Deploy is not release

Most outages are caused by change. A deployment strategy is how you make change **small, observable and reversible**. Two ideas run through this chapter:

- **Deploy** means putting new code on infrastructure. **Release** means letting users hit it. The more you separate the two, the safer you are.
- **Blast radius × time to detect × time to recover** is the cost of a bad release. Every strategy below reduces one or more of these factors, and costs something in return (capacity, complexity or time).

```
 risk of a bad release
   ▲
   │ all-at-once  ●
   │                  rolling ●
   │                              immutable ●   blue/green ●
   │                                                 linear ●   canary + alarms ●
   │                                                                  feature flags ●
   └──────────────────────────────────────────────────────────────────────────────► cost and complexity
```

### 1.2 The strategies

| Strategy | How it works | Downtime | Extra capacity | Rollback | Mixed versions live? |
|---|---|---|---|---|---|
| **All-at-once (in place)** | Update every instance at the same time | Yes, during the update | None | Redeploy the old version (slow) | No |
| **Rolling** | Update N instances (a batch) at a time; others keep serving | None, but reduced capacity | None | Roll forward/back batch by batch (slow) | Yes |
| **Rolling with additional batch** | Launch an extra batch first, then roll, so capacity never drops | None | One batch, temporarily | Slow | Yes |
| **Immutable** | Launch a full new set of instances (new ASG), add to the load balancer, then terminate the old set | None | 100% temporarily | Terminate the new set (fast) | Briefly |
| **Blue/green** | Run two complete environments; switch traffic from blue (old) to green (new) at the router (DNS, load balancer, alias) | None | 100% during the switch | Switch back (seconds) | No (all-or-nothing switch) |
| **Canary** | Send a small percentage (e.g. 10%) to the new version, wait and watch, then shift the rest | None | Depends on platform | Shift the canary back (seconds) | Yes, deliberately |
| **Linear** | Shift traffic in equal increments at fixed intervals (e.g. 10% every minute) | None | Depends on platform | Shift back (seconds) | Yes |
| **Feature flags** | Deploy dark code; turn behaviour on per user/percentage at runtime | None | None | Flip the flag (seconds), no deploy | Code paths yes |

Where each name comes from on AWS:

| Platform | Strategies offered |
|---|---|
| **Elastic Beanstalk** | All at once, Rolling, Rolling with additional batch, Immutable, Traffic splitting (canary); blue/green by swapping environment CNAMEs |
| **CodeDeploy, EC2/on-prem** | In-place (AllAtOnce, HalfAtATime, OneAtATime, custom minimum healthy hosts) or blue/green (new instances or new ASG behind a load balancer) |
| **CodeDeploy, ECS** | Blue/green with canary, linear or all-at-once traffic shifting between two target groups |
| **CodeDeploy, Lambda** | Canary, linear or all-at-once shifting between versions on an alias |
| **ECS service (native)** | Rolling update with circuit breaker and alarms; native blue/green (added 2025; linear and canary variants followed, check current docs) |
| **Auto Scaling groups** | Instance refresh (rolling with min healthy percentage, checkpoints, and skip matching) |
| **Route 53** | Weighted records for coarse blue/green or canary across stacks or Regions (subject to DNS caching) |

### 1.3 Choosing a strategy

| If... | Prefer |
|---|---|
| A dev environment, downtime is fine | All-at-once |
| Stateful hosts, limited capacity, can tolerate mixed versions | Rolling (or rolling with additional batch if capacity must not drop) |
| You want a known-good fleet and no in-place mutation | Immutable, or blue/green |
| Rollback must take seconds, and the new version must be fully tested before any user traffic | Blue/green with a test listener |
| You want real user traffic to validate the new version with limited blast radius | Canary with alarm-based rollback |
| Load-sensitive change (caches warming, new database queries) | Linear |
| Business wants to choose who sees a feature and when, independent of deployments | Feature flags |

**Mixed versions are the hidden cost** of rolling, canary and linear deployments: for minutes or hours, v1 and v2 serve users simultaneously and share the same database, queues and caches. Every change must therefore be **backward and forward compatible** (section 1.9).

**When NOT to use canary:** low-traffic services. A 10% canary on 20 requests per hour sees two requests in ten minutes, which proves nothing. Use synthetic traffic (CloudWatch Synthetics, a `BeforeAllowTraffic` test hook) or a longer bake time instead.

### 1.4 CodeDeploy building blocks

```
 Application (compute platform: Server | ECS | Lambda)
   └── Deployment group  (what to deploy to + how)
         ├── targets: EC2 tags / ASG names / ECS service / (Lambda via appspec)
         ├── deployment configuration (CodeDeployDefault.* or custom)
         ├── load balancer info (target groups, listeners)
         ├── alarms (up to a limit; any in ALARM stops the deployment)
         ├── auto rollback: on DEPLOYMENT_FAILURE, DEPLOYMENT_STOP_ON_ALARM
         └── service role (CodeDeploy assumes it)
   └── Deployment = revision (appspec + artifacts) → deployment group
```

Predefined deployment configurations you will see in exam answers:

| Platform | Configurations |
|---|---|
| EC2/on-prem | `CodeDeployDefault.AllAtOnce`, `CodeDeployDefault.HalfAtATime`, `CodeDeployDefault.OneAtATime` |
| Lambda | `CodeDeployDefault.LambdaAllAtOnce`, `CodeDeployDefault.LambdaCanary10Percent5Minutes` (also 10, 15, 30 minute variants), `CodeDeployDefault.LambdaLinear10PercentEvery1Minute` (also 2, 3, 10 minute variants) |
| ECS | `CodeDeployDefault.ECSAllAtOnce`, `CodeDeployDefault.ECSCanary10Percent5Minutes`, `CodeDeployDefault.ECSCanary10Percent15Minutes`, `CodeDeployDefault.ECSLinear10PercentEvery1Minutes`, `CodeDeployDefault.ECSLinear10PercentEvery3Minutes` |

Custom configurations: `TimeBasedCanary` (percentage, interval) and `TimeBasedLinear` (percentage, interval) for Lambda and ECS; minimum healthy hosts for EC2.

### 1.5 The appspec file per platform

**EC2/on-prem** (`appspec.yml` at the root of the revision bundle, run by the CodeDeploy agent on each instance):

```yaml
version: 0.0
os: linux
files:
  - source: /app
    destination: /opt/myapp
hooks:
  ApplicationStop:
    - location: scripts/stop.sh
      timeout: 60
  BeforeInstall:
    - location: scripts/install_deps.sh
  AfterInstall:
    - location: scripts/configure.sh
  ApplicationStart:
    - location: scripts/start.sh
  ValidateService:
    - location: scripts/smoke_test.sh
      timeout: 120
      runas: root
```

```
 In-place hook order (with a load balancer):
 BeforeBlockTraffic → BlockTraffic → AfterBlockTraffic
   → ApplicationStop → DownloadBundle → BeforeInstall → Install → AfterInstall
   → ApplicationStart → ValidateService
 → BeforeAllowTraffic → AllowTraffic → AfterAllowTraffic
 DownloadBundle, Install, BlockTraffic and AllowTraffic are run by CodeDeploy itself;
 you script the others.
```

`ApplicationStop` runs the script from the **previous** revision, which is why a broken stop script in an old release can fail the next deployment (fix: `--ignore-application-stop-failures` on that deployment).

**ECS** (passed in the deployment, often generated by the pipeline):

```yaml
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: "arn:aws:ecs:us-east-1:123456789012:task-definition/web:42"
        LoadBalancerInfo:
          ContainerName: "web"
          ContainerPort: 8080
Hooks:
  - BeforeInstall: "arn:aws:lambda:us-east-1:123456789012:function:pre-checks"
  - AfterAllowTestTraffic: "arn:aws:lambda:us-east-1:123456789012:function:smoke-test"
  - BeforeAllowTraffic: "arn:aws:lambda:us-east-1:123456789012:function:final-checks"
```

ECS hook order: `BeforeInstall → Install → AfterInstall → AllowTestTraffic → AfterAllowTestTraffic → BeforeAllowTraffic → AllowTraffic → AfterAllowTraffic`. The **test listener** (for example port 8443) sends traffic to the green target group before production traffic moves, so `AfterAllowTestTraffic` can hit green for real.

**Lambda:**

```yaml
version: 0.0
Resources:
  - orders:
      Type: AWS::Lambda::Function
      Properties:
        Name: "orders"
        Alias: "live"
        CurrentVersion: "7"
        TargetVersion: "8"
Hooks:
  - BeforeAllowTraffic: "orders-pre-traffic-check"
  - AfterAllowTraffic: "orders-post-traffic-check"
```

Hook functions for ECS and Lambda must report back by calling `codedeploy:PutLifecycleEventHookExecutionStatus` with `Succeeded` or `Failed`; if they do not, the hook times out and the deployment fails.

### 1.6 Lambda: weighted aliases

An alias is a pointer to a version. With a **routing configuration** it points to two versions with weights:

```
 alias "live"  ──90%──► version 7
               └─10%──► version 8
```

You can do this by hand (`update-alias --routing-config`), but CodeDeploy (directly, or via SAM's `DeploymentPreference`) automates it: it moves the weight on a schedule, runs hooks, watches alarms, and puts 100% back on the old version on failure. Invocation metrics carry an `ExecutedVersion` dimension, so you can alarm on errors of the new version specifically. Check the current Lambda docs before combining weighted aliases with provisioned concurrency or event source mappings; there are caveats.

### 1.7 ECS and ALB traffic shifting

**ALB weighted target groups** let one listener rule forward to several target groups by weight. This is the primitive under every ECS blue/green:

```
            ALB listener :443 (production)        listener :8443 (test)
                 │                                    │
       weight 90 │ weight 10                          │ 100
           ┌─────┴─────┐                              ▼
           ▼           ▼                         TG-green
       TG-blue      TG-green
       (v1 tasks)   (v2 tasks)
```

ECS blue/green options:

| | CodeDeploy controller (`CODE_DEPLOY`) | ECS native blue/green |
|---|---|---|
| Where configured | Service with `deploymentController=CODE_DEPLOY`, a CodeDeploy application and deployment group, two target groups, production and optional test listener | Service `deploymentConfiguration` strategy, alternate target group, listener rules, an IAM role for ECS to modify the load balancer |
| Traffic patterns | All-at-once, canary, linear | Blue/green with bake time (linear and canary variants added later; check current docs) |
| Hooks | Lambda hooks in appspec | Lambda lifecycle hooks in the service configuration |
| Rollback | CodeDeploy auto rollback on failure or alarm | Automatic on hook failure or alarm, during deployment and bake time |
| Notes | Mature, widely used, exam-heavy; changing the service sometimes requires CodeDeploy rather than `update-service` | Newer, fewer moving parts; check feature parity before migrating |

**Rolling ECS deployments** (Chapter 06) still have a safety net: the **deployment circuit breaker** catches tasks that fail to start or fail health checks, and **deployment alarms** catch versions that are healthy but wrong (5xx, latency, business metrics).

### 1.8 Automatic rollback on alarms

Health checks answer "is the process alive?". Alarms answer "is it doing its job?". A release that returns HTTP 200 with an empty basket passes every health check. Good rollback alarms:

| Alarm | Metric | Why |
|---|---|---|
| Target 5xx | ALB `HTTPCode_Target_5XX_Count` per target group | Catches server errors |
| Latency | ALB `TargetResponseTime` p99 | Catches slow code paths and N+1 queries |
| Lambda errors on the new version | `Errors` with `ExecutedVersion` dimension | Isolates the canary |
| Business KPI | Custom metric, e.g. `OrdersPlaced` per minute, anomaly detection band | Catches "200 OK but broken" |
| Composite | Any of the above | One alarm to attach; reduces noise |

Rules that make alarm-based rollback work:

- **Alarms must be able to fire within the bake/interval window.** A 5-minute canary with an alarm needing 3 × 5-minute periods never trips in time. Use 1-minute periods and 1-2 datapoints.
- **Use `treat-missing-data notBreaching`** for count metrics that are absent when there are no errors.
- **Scope to the new version** where possible, otherwise old-version noise rolls back good releases (or hides bad ones).
- **Rollback is a new deployment** in CodeDeploy (it redeploys the last good revision); in ECS it is a new deployment of the previous task definition. Both need capacity and time; measure it.
- Code rollback does not undo **data changes**. That is what the next section is for.

### 1.9 Database migrations: expand and contract

Traffic shifting makes code reversible in seconds. A database migration that drops a column is not reversible at all, and during a canary both versions run against the same schema. The **expand/contract** (parallel change) pattern splits a breaking change into safe, backward-compatible steps:

```
 Goal: rename column customers.phone → customers.phone_e164

 1 EXPAND     add column phone_e164 (nullable)                     schema v2, code v1 still works
 2 DUAL WRITE deploy code v2: writes both columns, reads phone      (safe to roll back to v1)
 3 BACKFILL   batch job copies old rows phone → phone_e164          (throttled, idempotent)
 4 SWITCH     deploy code v3: reads phone_e164, still writes both   (safe to roll back to v2)
 5 STOP OLD   deploy code v4: writes only phone_e164                (roll back to v3 still safe)
 6 CONTRACT   drop column phone (days later, after v4 is proven)    irreversible step, isolated
```

Rules:

- **Every deployment must work with both the previous and the next schema.** Then any single code deployment can roll back.
- **Schema changes ship separately from code changes**, usually as a pipeline stage (or an ECS one-off task) before the code deployment.
- **Additive changes are safe; destructive changes wait.** Add columns, tables and indexes freely (build big indexes concurrently / online); drop and rename only in the contract phase.
- **Large backfills are throttled** and run outside the deployment.
- Take a snapshot (or rely on point-in-time recovery) before the contract step.

### 1.10 Feature flags

A feature flag is a runtime switch: `if flags.enabled("new-checkout", user): ...`. Code ships dark, then is released gradually to internal users, then 1%, 10%, 100%, independent of deployments.

| | Traffic shifting (canary) | Feature flags |
|---|---|---|
| Unit of change | Whole version | Individual feature |
| Targeting | Random share of requests | Specific users, tenants, regions, percentages |
| Rollback | Shift traffic back, redeploy | Flip a flag, no deploy |
| Cost | Platform feature | Flag service, code complexity, flag debt |

On AWS, **AWS AppConfig** provides feature flags with validators and its own deployment strategies (linear, exponential, bake time) and **automatic rollback on CloudWatch alarms**: the same safety pattern applied to configuration. Remove flags once fully released; stale flags become untested code paths.

---

## 2. Real-world scenario

### "Tixora" stops breaking checkout on Fridays

**The company:** Tixora sells event tickets: 60 engineers, about 25 deployments per week, peaks of 4,000 requests per second when big shows go on sale. Checkout runs on ECS Fargate behind an ALB; pricing logic runs in Lambda; PostgreSQL on Aurora.

**The problem (last quarter):**

- 7 production incidents were caused by deployments; median time to detect 14 minutes, median time to recover 38 minutes (a manual redeploy of the previous image).
- One incident: a migration dropped a column that the still-running old tasks were reading, during a rolling deployment. 22 minutes of checkout errors, roughly $90,000 in lost sales.
- A pricing Lambda bug returned prices of 0 for one currency. Health checks were green for 2 hours.
- Engineers stopped deploying on Fridays, so Monday deploys were huge and riskier.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| Slow manual rollback | Checkout moved to ECS blue/green via CodeDeploy, `ECSCanary10Percent5Minutes`, test listener on 8443 with an `AfterAllowTestTraffic` smoke test | Blue/green, canary, hooks |
| Detection by customers | Deployment alarms: target 5xx > 1% for 2 of 2 one-minute periods, p99 latency, and an anomaly-detection alarm on `CheckoutCompleted` per minute, combined in a composite alarm | Alarm-based rollback |
| Breaking migrations | Migrations run as a separate pipeline stage and must be additive; drops happen in a weekly contract job after review | Expand/contract |
| Silent pricing bug | Pricing Lambda deployed with `LambdaCanary10Percent5Minutes`; alarm on a custom `ZeroPriceQuotes` metric for the new `ExecutedVersion` | Weighted aliases, business metric |
| Big risky releases | New checkout features ship behind AppConfig flags, enabled for staff, then 5%, 25%, 100% | Feature flags |

**Outcome:** over the next quarter, 4 bad releases were rolled back automatically, all within 7 minutes, with at most 10% of traffic affected for 5 minutes. Deployment-caused incident minutes fell by 85%. Friday deploys resumed, and average change size dropped by half because shipping became boring.

**Lesson:** the strategy itself is the easy part. The wins came from **alarms that measure what users care about**, schema changes that are always backward compatible, and separating release (flags) from deploy.

---

## 3. Commands

Region `us-east-1`. Replace `123456789012` with your account ID.

### 3.1 Lambda weighted alias by hand

```bash
aws lambda publish-version --function-name ch15-fn --description "v2"
aws lambda update-alias --function-name ch15-fn --name live \
  --function-version 1 \
  --routing-config 'AdditionalVersionWeights={"2"=0.1}'
aws lambda get-alias --function-name ch15-fn --name live
# promote fully, and clear the extra weight
aws lambda update-alias --function-name ch15-fn --name live \
  --function-version 2 --routing-config 'AdditionalVersionWeights={}'
```

- `--function-version` is the primary version; `AdditionalVersionWeights` gives the secondary version its share (0.1 = 10%).

### 3.2 ALB weighted target groups

```bash
aws elbv2 modify-listener --listener-arn $LISTENER_ARN \
  --default-actions '[{"Type":"forward","ForwardConfig":{
     "TargetGroups":[{"TargetGroupArn":"'$TG_BLUE'","Weight":90},
                     {"TargetGroupArn":"'$TG_GREEN'","Weight":10}],
     "TargetGroupStickinessConfig":{"Enabled":false}}}]'
```

- Weights are relative. Enable stickiness (with a duration) if a user must stay on one version during the shift.

### 3.3 CodeDeploy for Lambda

```bash
aws deploy create-application --application-name ch15-app --compute-platform Lambda

aws deploy create-deployment-group \
  --application-name ch15-app \
  --deployment-group-name ch15-dg \
  --service-role-arn arn:aws:iam::123456789012:role/ch15-codedeploy \
  --deployment-config-name CodeDeployDefault.LambdaCanary10Percent5Minutes \
  --deployment-style deploymentType=BLUE_GREEN,deploymentOption=WITH_TRAFFIC_CONTROL \
  --alarm-configuration 'enabled=true,alarms=[{name=ch15-new-version-errors}]' \
  --auto-rollback-configuration enabled=true,events=DEPLOYMENT_FAILURE,DEPLOYMENT_STOP_ON_ALARM
```

- `--compute-platform` is `Server` (EC2/on-prem), `ECS` or `Lambda`.
- `--alarm-configuration` lists alarms; any in `ALARM` stops the deployment.
- `--auto-rollback-configuration` events: `DEPLOYMENT_FAILURE`, `DEPLOYMENT_STOP_ON_ALARM`, `DEPLOYMENT_STOP_ON_REQUEST`.

Start a deployment with inline appspec content:

```bash
cat > appspec.json <<'EOF'
{"version":0.0,"Resources":[{"ch15-fn":{"Type":"AWS::Lambda::Function",
 "Properties":{"Name":"ch15-fn","Alias":"live","CurrentVersion":"1","TargetVersion":"2"}}}]}
EOF

aws deploy create-deployment \
  --application-name ch15-app \
  --deployment-group-name ch15-dg \
  --revision "{\"revisionType\":\"AppSpecContent\",\"appSpecContent\":{\"content\":$(jq -Rs . < appspec.json)}}" \
  --query deploymentId --output text
```

Watch and control it:

```bash
aws deploy get-deployment --deployment-id d-ABCDEF123 \
  --query "deploymentInfo.[status,errorInformation.message,rollbackInfo]"
aws deploy wait deployment-successful --deployment-id d-ABCDEF123
aws deploy stop-deployment --deployment-id d-ABCDEF123 --auto-rollback-enabled
```

### 3.4 Custom deployment configuration

```bash
aws deploy create-deployment-config \
  --deployment-config-name Canary20Percent10Minutes \
  --compute-platform Lambda \
  --traffic-routing-config 'type=TimeBasedCanary,timeBasedCanary={canaryPercentage=20,canaryInterval=10}'

aws deploy create-deployment-config \
  --deployment-config-name Linear25PercentEvery2Minutes \
  --compute-platform ECS \
  --traffic-routing-config 'type=TimeBasedLinear,timeBasedLinear={linearPercentage=25,linearInterval=2}'
```

### 3.5 CodeDeploy for EC2 in place

```bash
aws deploy create-application --application-name ch15-ec2 --compute-platform Server
aws deploy create-deployment-group \
  --application-name ch15-ec2 --deployment-group-name prod \
  --service-role-arn arn:aws:iam::123456789012:role/ch15-codedeploy-ec2 \
  --ec2-tag-filters Key=App,Value=web,Type=KEY_AND_VALUE \
  --deployment-config-name CodeDeployDefault.HalfAtATime \
  --auto-rollback-configuration enabled=true,events=DEPLOYMENT_FAILURE

aws deploy push --application-name ch15-ec2 --s3-location s3://ch15-artifacts/web.zip --source ./web
aws deploy create-deployment --application-name ch15-ec2 --deployment-group-name prod \
  --s3-location bucket=ch15-artifacts,key=web.zip,bundleType=zip
```

- Instances need the CodeDeploy agent and an instance profile that can read the artifact bucket.
- `deploy push` zips the directory (which must contain `appspec.yml`), uploads it and registers the revision.

### 3.6 ECS rolling with circuit breaker and alarms

```bash
aws ecs update-service --cluster prod --service web \
  --task-definition web:43 \
  --deployment-configuration "maximumPercent=200,minimumHealthyPercent=100,\
deploymentCircuitBreaker={enable=true,rollback=true},\
alarms={alarmNames=[web-5xx,web-p99],enable=true,rollback=true}"

aws ecs describe-services --cluster prod --services web \
  --query "services[0].deployments[].[status,taskDefinition,rolloutState,rolloutStateReason]"
```

### 3.7 Elastic Beanstalk blue/green swap

```bash
aws elasticbeanstalk swap-environment-cnames \
  --source-environment-name shop-blue --destination-environment-name shop-green
```

### 3.8 Command reference

| Command | Purpose |
|---|---|
| `aws lambda update-alias --routing-config` | Weighted alias (manual canary) |
| `aws elbv2 modify-listener` / `modify-rule` with `ForwardConfig` | Weighted target groups |
| `aws deploy create-application` | CodeDeploy application per compute platform |
| `aws deploy create-deployment-group` | Targets, config, alarms, auto rollback, load balancer |
| `aws deploy create-deployment-config` | Custom canary/linear/minimum healthy hosts |
| `aws deploy create-deployment` | Start a deployment (S3 bundle or AppSpec content) |
| `aws deploy get-deployment` / `wait deployment-successful` | Track status |
| `aws deploy stop-deployment --auto-rollback-enabled` | Stop and roll back |
| `aws deploy push` | Bundle and upload an EC2 revision |
| `aws ecs update-service --deployment-configuration` | Circuit breaker, deployment alarms |
| `aws elasticbeanstalk swap-environment-cnames` | Beanstalk blue/green |
| `aws autoscaling start-instance-refresh` | Rolling replacement of an ASG |

---

## 4. Hands-on lab

Goal: a Lambda canary through CodeDeploy that rolls back automatically on an alarm. Everything here is Free Tier friendly (one CloudWatch alarm may cost a little).

1. **Execution role for Lambda:** create role `ch15-lambda` trusted by `lambda.amazonaws.com` with `AWSLambdaBasicExecutionRole` attached.
2. **Version 1:** create `index.py`:
   ```python
   def handler(event, context):
       return {"version": 1, "ok": True}
   ```
   Zip it, `aws lambda create-function --function-name ch15-fn --runtime python3.12 --handler index.handler --role <role-arn> --zip-file fileb://fn.zip`, then `aws lambda publish-version --function-name ch15-fn` (version 1) and `aws lambda create-alias --function-name ch15-fn --name live --function-version 1`.
3. **CodeDeploy service role:** create role `ch15-codedeploy` trusted by `codedeploy.amazonaws.com`, attach `arn:aws:iam::aws:policy/service-role/AWSCodeDeployRoleForLambda`.
4. **Alarm on the alias:**
   ```bash
   aws cloudwatch put-metric-alarm --alarm-name ch15-new-version-errors \
     --namespace AWS/Lambda --metric-name Errors \
     --dimensions Name=FunctionName,Value=ch15-fn Name=Resource,Value=ch15-fn:live \
     --statistic Sum --period 60 --evaluation-periods 1 --threshold 1 \
     --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching
   ```
5. **Application and deployment group:** run 3.3 (`create-application`, `create-deployment-group`).
6. **Good release:** change the handler to return `"version": 2`, `update-function-code`, wait (`aws lambda wait function-updated --function-name ch15-fn`), `publish-version` (version 2). Deploy with 3.3 using `CurrentVersion 1`, `TargetVersion 2`.
7. **Generate traffic** in a second terminal: `while true; do aws lambda invoke --function-name ch15-fn:live out.json >/dev/null; cat out.json; echo; sleep 1; done`. Watch about 10% of responses show version 2, then after 5 minutes all of them. `get-alias` shows the routing config during the canary.
8. **Bad release:** change the handler to `raise Exception("boom")`, update and publish (version 3). Deploy with `CurrentVersion 2`, `TargetVersion 3`. Keep traffic running.
9. **Watch the rollback:** within a couple of minutes the alarm fires, the deployment status becomes `Stopped` or `Failed` with a rollback, and `get-alias` shows `live` back on version 2 with no additional weights. Check `aws deploy get-deployment` for `rollbackInfo`.
10. **Reflect:** how many failed invocations did users see? What would change with `LambdaLinear10PercentEvery1Minute`, or with a `BeforeAllowTraffic` hook that invokes version 3 directly?

---

## 5. Cleanup

```bash
aws deploy delete-deployment-group --application-name ch15-app --deployment-group-name ch15-dg
aws deploy delete-application --application-name ch15-app
aws cloudwatch delete-alarms --alarm-names ch15-new-version-errors
aws lambda delete-alias --function-name ch15-fn --name live
aws lambda delete-function --function-name ch15-fn          # deletes all versions
aws logs delete-log-group --log-group-name /aws/lambda/ch15-fn
aws iam detach-role-policy --role-name ch15-codedeploy \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSCodeDeployRoleForLambda
aws iam delete-role --role-name ch15-codedeploy
aws iam detach-role-policy --role-name ch15-lambda \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name ch15-lambda
```

If you tried 3.2, 3.5 or 3.6 against real resources, delete those load balancers, target groups, ECS services and EC2 instances too: ALBs and instances bill by the hour.

---

## 6. Common mistakes

- **Alarms slower than the canary.** Evaluation periods × period must be shorter than the canary interval, or rollback never triggers.
- **Alarm on the whole function or service only.** The canary's errors are diluted by 90% healthy traffic; alarm on the new version or use rates instead of counts.
- **Relying on health checks alone.** "200 OK but wrong" releases pass; add business and latency alarms.
- **Destructive migrations in the same deployment as code.** Old and new versions overlap; use expand/contract.
- **Forgetting the CodeDeploy hook callback.** Hooks that never call `PutLifecycleEventHookExecutionStatus` time out and fail the deployment.
- **Canary on low traffic.** Too few requests to learn anything; use synthetic tests or longer bake times.
- **Rolling deployments without spare capacity** at peak, causing overload of the remaining instances.
- **Broken `ApplicationStop` script in an old revision** blocking every new EC2 deployment.
- **Blue/green with DNS only** and long TTLs: clients keep hitting blue for hours. Prefer load balancer or alias switching.
- **Flag debt.** Feature flags that are never removed turn into permanent, untested branches.

---

## 7. Review questions

1. Compare rolling, rolling with additional batch and immutable deployments on capacity during deployment and rollback speed.
2. What is the difference between canary and linear traffic shifting? Give a workload that suits each.
3. *Scenario:* A company deploys a Lambda function with CodeDeploy. It wants 10% of traffic on the new version for 10 minutes, then 100%, with automatic rollback if errors increase. What do you configure?
4. *Scenario:* An ECS service uses CodeDeploy blue/green. The team wants to run integration tests against the new task set before any production traffic reaches it. How?
5. *Scenario:* A new release returns HTTP 200 but stores empty orders. Health checks are green. Which mechanism would have rolled it back automatically, and what metric would you use?
6. Why does `ApplicationStop` failing sometimes block a new deployment, and how do you get past it?
7. Describe the steps to rename a database column with zero downtime while using rolling deployments.
8. *Scenario:* Product wants to enable a new pricing feature for 5% of customers in one country next week, independent of the release schedule, with instant rollback. Which approach?

<details>
<summary>Answers</summary>

1. Rolling updates batches in place: capacity drops by one batch, rollback means rolling back batch by batch (slow). Rolling with additional batch launches an extra batch first, so capacity stays at 100%; rollback is still slow. Immutable launches a complete new set of instances: needs double capacity temporarily, and rollback is fast (terminate the new set) because the old instances were never touched.
2. Canary shifts a small share once, waits, then shifts the rest (good when you want a quick, real-traffic sanity check, e.g. API changes). Linear shifts equal increments at intervals (good for load-sensitive changes such as cache warming or new database queries, where load should ramp gradually).
3. A deployment group using `CodeDeployDefault.LambdaCanary10Percent10Minutes`, a CloudWatch alarm on errors for the new version (or alias) attached in the alarm configuration, and auto rollback on `DEPLOYMENT_FAILURE` and `DEPLOYMENT_STOP_ON_ALARM`. Typically defined through SAM `DeploymentPreference`.
4. Configure a test listener on the ALB in the deployment group; CodeDeploy routes test traffic to the green target group first. Put the tests in a Lambda function registered as the `AfterAllowTestTraffic` hook; it reports `Failed` to stop and roll back before production traffic shifts.
5. Alarm-based rollback using a business metric, for example a custom metric for completed orders with non-empty items, or an anomaly-detection alarm on orders per minute, attached to the CodeDeploy deployment group or the ECS deployment alarms.
6. CodeDeploy runs `ApplicationStop` from the previously deployed revision; if that script is broken, every new deployment fails at the first step. Deploy once with `--ignore-application-stop-failures` (or fix/remove the old script on the instances).
7. Expand: add the new column. Deploy code that writes both and reads old. Backfill. Deploy code that reads new and writes both. Deploy code that writes only new. Contract: drop the old column later. Every step is compatible with the versions running immediately before and after.
8. A feature flag (for example AWS AppConfig feature flags) with targeting rules by country and percentage, and alarm-based rollback in the AppConfig deployment. Code ships dark through the normal pipeline.

</details>

## Key takeaways

- Every strategy trades capacity and complexity for blast radius and rollback speed; pick per service.
- Mixed versions are normal in rolling, canary and linear deployments: design for backward and forward compatibility.
- CodeDeploy covers EC2 (in place or blue/green), ECS (blue/green with canary/linear) and Lambda (weighted aliases); the appspec and hooks differ per platform.
- ALB weighted target groups and Lambda alias weights are the traffic-shifting primitives underneath.
- Automatic rollback is only as good as the alarms: fast, scoped to the new version, and measuring what users care about.
- Database changes follow expand/contract; the irreversible step is isolated and delayed.
- Feature flags separate release from deploy and give the fastest rollback of all.

**Previous:** [Chapter 14 · Fleet Operations with Systems Manager](14-fleet-operations-systems-manager.md) · **Next:** [Lab 3 · A Containerized App with CI/CD](lab-3-containerized-app-cicd.md)
