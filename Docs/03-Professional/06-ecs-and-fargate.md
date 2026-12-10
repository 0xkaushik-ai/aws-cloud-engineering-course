# Chapter 06 · ECS and Fargate

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Chapter 05 · Containers, Docker and ECR](05-containers-docker-and-ecr.md), [Associate 03 · Elastic Load Balancing](../02-Associate/03-elastic-load-balancing.md), [Associate 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md), [Associate 15 · CloudWatch in Depth](../02-Associate/15-cloudwatch-in-depth.md)
> **Exam relevance:** DOP-C02 Domain 1 (SDLC automation: container deployments) and Domain 3 (resilient cloud solutions); SCS-C02 Domain 4 (IAM: task roles); also tested on SAA-C03 and DVA-C02

## Learning objectives

By the end of this chapter you can:

- Explain the ECS building blocks: clusters, task definitions, tasks, services and capacity providers.
- Choose between the EC2 and Fargate launch types, and justify Fargate Spot for the right workloads.
- Explain `awsvpc` networking and why every task gets its own ENI and security group.
- Tell the **task execution role** apart from the **task role**, and grant each the minimum it needs.
- Put an ECS service behind an Application Load Balancer and scale it with Application Auto Scaling.
- Configure rolling deployments with the deployment circuit breaker and automatic rollback.
- Open a shell in a running container with ECS Exec, send logs to CloudWatch, and describe Service Connect.

---

## 1. Theory

### 1.1 What ECS is, and where it sits

Chapter 05 gave you an image in ECR. An image on its own does nothing: something must decide **where** containers run, **how many** run, **restart** them when they die, **wire** them to load balancers and **replace** them during a deployment. That something is a container orchestrator.

**Amazon Elastic Container Service (ECS)** is AWS's own orchestrator. It is AWS-native, has no control plane fee, and is tightly wired into IAM, ELB, CloudWatch, Cloud Map and CodeDeploy. Its counterpart is EKS (Chapter 07), which runs upstream Kubernetes.

| Question | ECS | EKS |
|---|---|---|
| Control plane cost | None | Per cluster per hour (check current price) |
| API | AWS API (`aws ecs ...`) | Kubernetes API (`kubectl`) |
| Learning curve | Low to moderate | High |
| Portability | AWS only | Any Kubernetes |
| Ecosystem | AWS services | Huge open-source ecosystem (Helm, operators) |
| Best fit | Teams that want to ship containers on AWS with minimum platform work | Teams already invested in Kubernetes, or needing its ecosystem |

**Analogy:** ECS is a restaurant kitchen run by AWS's own head chef: fewer choices, everything works together. EKS is a franchise kitchen that follows an industry standard recipe book: portable, powerful, more to manage.

### 1.2 The building blocks

```
 Cluster  (logical grouping, one per environment is common)
 │
 ├── Service "web"  ── desired count 3 ── keeps 3 tasks running, registers them in a target group
 │     ├── Task (running copy of task definition web:7)
 │     │     ├── container "app"     (image from ECR)
 │     │     └── container "log-router" (optional sidecar)
 │     ├── Task
 │     └── Task
 │
 ├── Service "worker" ── desired count 2 ── reads from SQS, no load balancer
 │
 └── Standalone task "db-migrate" ── runs once (aws ecs run-task), then exits
```

| Concept | What it is | Analogy |
|---|---|---|
| **Cluster** | A logical boundary that groups services, tasks and capacity | The kitchen |
| **Task definition** | A versioned JSON blueprint: images, CPU, memory, ports, env vars, secrets, roles, logging | The recipe (each edit creates a new revision: `web:1`, `web:2`...) |
| **Task** | A running instance of a task definition (one or more containers sharing network and lifecycle) | One plate being cooked |
| **Service** | A long-running controller that keeps N tasks healthy, replaces failed ones, integrates with ELB and handles deployments | The head chef who makes sure 3 plates are always ready |
| **Container instance** | An EC2 instance running the ECS agent (EC2 launch type only) | A stove you own |
| **Capacity provider** | Where tasks get compute: `FARGATE`, `FARGATE_SPOT`, or an Auto Scaling group | The supplier of stoves |

Task definitions are **immutable revisions**. You never edit `web:7`; you register `web:8` and update the service to point to it. That makes rollbacks trivial: point the service back at `web:7`.

### 1.3 Launch types: EC2 vs Fargate

| | **EC2 launch type** | **Fargate** |
|---|---|---|
| Who manages hosts | You: AMI, patching, scaling the ASG, agent updates | AWS. No hosts visible to you |
| Billing | Per EC2 instance, whether tasks fill it or not | Per task, per second, for the vCPU and memory you request |
| Bin-packing | You can pack many small tasks onto large instances | Each task is isolated in its own micro-VM |
| GPUs | Yes | No (check current) |
| Privileged containers, host mounts, daemon tasks | Yes | No |
| Isolation | Containers on a host share a kernel | Each task has its own kernel boundary |
| Cost at steady high utilization | Usually cheaper (and Savings Plans, Spot, RIs apply) | Usually more expensive per vCPU-hour |
| Cost for spiky or small workloads | Idle instances waste money | Pay only while tasks run |
| Operational effort | Moderate to high | Low |

**Rule of thumb:** start with Fargate. Move a workload to EC2 when you need GPUs, special kernels or privileged access, or when the Fargate bill for a steady, large fleet is clearly higher than well-packed EC2 (Compute Savings Plans cover Fargate too, so do the math).

Fargate tasks must use one of the supported CPU/memory combinations, for example 0.25 vCPU with 0.5, 1 or 2 GB, or 1 vCPU with 2 to 8 GB. The valid pairs and upper limits change over time: check the current table in the ECS documentation.

### 1.4 Networking: `awsvpc` mode

ECS supports network modes `awsvpc`, `bridge`, `host` and `none`. **Fargate supports only `awsvpc`**, and it is the recommended mode on EC2 too.

```
 VPC 10.0.0.0/16
 ┌──────────── private subnet 10.0.1.0/24 ────────────┐
 │                                                    │
 │  Task A  ── ENI 10.0.1.23 ── SG: sg-web            │
 │  Task B  ── ENI 10.0.1.57 ── SG: sg-web            │
 │  Task C  ── ENI 10.0.1.91 ── SG: sg-worker         │
 │                                                    │
 └────────────────────────────────────────────────────┘
        ▲
        │ ALB target group, target type "ip"
```

In `awsvpc` mode **each task gets its own elastic network interface (ENI)** with a private IP from your subnet and its own security groups. Consequences:

- **Security groups per task**, not per host. The `worker` service can be denied access the `web` service has. This is a big security win over `bridge` mode.
- **ALB target groups must use target type `ip`**, because targets are task IPs, not instances.
- **Subnet IP exhaustion** is a real failure mode: 200 tasks need 200 IPs. Size subnets generously (a `/24` has 251 usable addresses).
- **On EC2, ENI limits per instance type** cap how many tasks fit. ENI trunking (`awsvpcTrunking` account setting) raises that limit on supported instances.
- **Outbound internet** (to pull images, call APIs) needs either a public IP (`assignPublicIp=ENABLED` in a public subnet) or a NAT gateway, or **VPC endpoints** for ECR (`ecr.api`, `ecr.dkr`), S3 (gateway endpoint, because image layers live in S3), CloudWatch Logs and Secrets Manager. Production tasks sit in private subnets.

### 1.5 Two roles you must not confuse

This is the single most tested ECS security fact.

| | **Task execution role** | **Task role** |
|---|---|---|
| Who uses it | The ECS agent / Fargate platform, **before and around** your container | **Your application code** inside the container |
| Typical permissions | Pull image from ECR, write logs to CloudWatch, fetch secrets from Secrets Manager / SSM to inject as env vars | Read from S3, write to DynamoDB, publish to SNS: whatever the app does |
| Managed policy | `AmazonECSTaskExecutionRolePolicy` (ECR pull + logs) | None: write your own least-privilege policy |
| Task definition field | `executionRoleArn` | `taskRoleArn` |
| Trust principal | `ecs-tasks.amazonaws.com` | `ecs-tasks.amazonaws.com` |

```
                 ┌───────────── Task ─────────────┐
 execution role  │  pull image  ◄── ECR           │
 (platform)      │  send logs   ──► CloudWatch    │
                 │  fetch secret ◄── Secrets Mgr  │
                 │                                │
 task role       │  app code ── s3:GetObject ──►  │ S3
 (your app)      │           ── dynamodb:PutItem ►│ DynamoDB
                 └────────────────────────────────┘
```

Containers get task role credentials through a local endpoint exposed by the agent (`AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`); every AWS SDK finds them automatically. Never bake access keys into images.

**Exam pattern:** "Task fails to start with `CannotPullContainerError` or `ResourceInitializationError: unable to pull secrets`" → fix the **execution role** (or networking to ECR). "App gets `AccessDenied` calling S3" → fix the **task role**.

On EC2 launch type, also block containers from reaching the instance metadata service (and thus the **instance** role) by setting `ECS_AWSVPC_BLOCK_IMDS=true` in the agent config, or using IMDSv2 with hop limit 1.

### 1.6 Load balancer integration

A service can register its tasks with one or more target groups. The flow:

```
 Internet ──► ALB :443 (ACM cert) ──► listener rule /api/* ──► target group tg-api (type ip, port 8080)
                                                                   ▲      ▲      ▲
                                                ECS registers ─────┘      │      │
                                                task IPs as they start   task   task
```

- ECS registers each new task in the target group and **deregisters** it before stopping it, waiting for the target group's **deregistration delay** (connection draining, default 300 seconds; lower it to 30-60 for fast deploys).
- The service's `healthCheckGracePeriodSeconds` tells ECS to ignore ELB health check failures while a slow-starting app warms up. Too short and ECS kills tasks that would have become healthy, in an endless loop.
- Security group pattern: the ALB SG allows 443 from the internet; the task SG allows the app port **only from the ALB SG**.
- One ALB can front many services using path or host-based rules, which is cheaper than one ALB per service.

### 1.7 Service auto scaling

ECS services scale through **Application Auto Scaling** (not EC2 Auto Scaling). You register the service's `DesiredCount` as a scalable target, then attach policies:

| Policy type | Example | Use when |
|---|---|---|
| **Target tracking** | Keep average CPU at 60%, or `ALBRequestCountPerTarget` at 500 | Default choice |
| **Step scaling** | Add 2 tasks when SQS backlog alarm > 1000, add 5 when > 5000 | Custom metrics with uneven response |
| **Scheduled** | Min 10 tasks on weekdays 08:00-18:00 | Predictable peaks |
| **Predictive** | Forecast-based scaling from history | Recurring daily/weekly patterns (check current support for ECS) |

On the **EC2 launch type**, scaling tasks is only half the job: the instances must scale too. An ECS **capacity provider with managed scaling** links the cluster to an Auto Scaling group and adds instances when tasks cannot be placed. On Fargate there is nothing to scale but tasks.

### 1.8 Deployments: rolling, circuit breaker, blue/green

The default deployment controller is `ECS` (rolling update). Two numbers control it:

| Parameter | Meaning | Example with desired count 4 |
|---|---|---|
| `minimumHealthyPercent` | Floor of running healthy tasks during deployment | 100% → never drop below 4 |
| `maximumPercent` | Ceiling of total tasks during deployment | 200% → up to 8 tasks at once |

`100 / 200` means "start 4 new, wait for healthy, stop 4 old": safe but needs spare capacity. `50 / 100` means "stop 2 old, start 2 new, repeat": no extra capacity, reduced headroom.

**The failure mode:** a bad image that crashes on start. Without protection, ECS keeps launching replacement tasks forever while the old version stays partially up. The **deployment circuit breaker** fixes this:

```json
"deploymentConfiguration": {
  "deploymentCircuitBreaker": { "enable": true, "rollback": true },
  "maximumPercent": 200,
  "minimumHealthyPercent": 100
}
```

When enabled, ECS counts failed task launches. Past a threshold (derived from desired count, with a floor and cap) it marks the deployment `FAILED` and, with `rollback: true`, returns to the last completed deployment. You can also attach **CloudWatch alarms** to the deployment (`alarms` in `deploymentConfiguration`) so a spike in 5xx errors triggers a rollback even when tasks are technically healthy.

| Controller / strategy | How it works | Rollback |
|---|---|---|
| `ECS` rolling | Replace tasks in place, governed by min/max percent | Circuit breaker or alarms |
| `ECS` blue/green | Newer native option: a full green set behind the same ALB, traffic shifted, then old set retired | Automatic, fast (check current docs: added in 2025) |
| `CODE_DEPLOY` | CodeDeploy shifts ALB traffic between two target groups: all-at-once, linear or canary | CodeDeploy alarms; covered in [Chapter 15](15-deployment-strategies.md) |
| `EXTERNAL` | A third-party tool manages task sets | Tool-specific |

### 1.9 ECS Exec

ECS Exec lets you open a shell in, or run one command in, a running container, **without SSH and without opening any port**. It uses SSM Session Manager channels under the hood.

Requirements:

1. The service or task launched with `--enable-execute-command`.
2. The **task role** (not the execution role) allows `ssmmessages:CreateControlChannel`, `ssmmessages:CreateDataChannel`, `ssmmessages:OpenControlChannel`, `ssmmessages:OpenDataChannel`.
3. Outbound network path to SSM Messages (internet/NAT or the `ssmmessages` VPC endpoint).
4. The **Session Manager plugin** installed on your machine.
5. The calling user has `ecs:ExecuteCommand`. Restrict it with conditions on cluster and container name: exec into production is a privileged action. Sessions can be logged to CloudWatch Logs or S3 via the cluster's `executeCommandConfiguration`, and every call appears in CloudTrail.

### 1.10 Service discovery and Service Connect

Services need to find each other (`orders` calls `payments`). Options:

| Option | How | Notes |
|---|---|---|
| Internal ALB | `payments` behind an internal ALB, called by DNS name | Simple, costs an ALB, extra hop |
| Cloud Map service discovery | ECS registers task IPs as DNS records (`payments.internal`) | DNS caching and no retries or metrics |
| **Service Connect** | ECS injects a managed Envoy proxy into each task; clients call `http://payments:8080` | Retries, outlier detection, per-service traffic metrics in CloudWatch, no load balancer |
| App Mesh | Older service mesh | Being retired (AWS announced end of support; check current date). Migrate to Service Connect |

Service Connect uses a **Cloud Map namespace** for the cluster. A service can be a **client** only (it calls others) or a **client-server** (it also exposes a named port with a discovery name and DNS alias that other services call). It is the recommended default for service-to-service traffic inside ECS.

### 1.11 Logging to CloudWatch

The simplest path is the `awslogs` log driver: whatever the app writes to stdout/stderr goes to a CloudWatch log group.

```json
"logConfiguration": {
  "logDriver": "awslogs",
  "options": {
    "awslogs-group": "/ecs/web",
    "awslogs-region": "us-east-1",
    "awslogs-stream-prefix": "web",
    "awslogs-create-group": "true"
  }
}
```

- Streams are named `prefix/container-name/task-id`, so you can map a log line to a task.
- `awslogs-create-group` needs `logs:CreateLogGroup` on the execution role, which the managed policy does **not** include. Creating the group in IaC (with a retention period) is better anyway.
- **Always set retention.** The default is "never expire", which quietly costs money.
- For routing to multiple destinations (OpenSearch, S3, third-party), use **FireLens**: a Fluent Bit sidecar with the `awsfirelens` log driver.
- **Container Insights** (cluster setting) adds task- and service-level CPU, memory and network metrics. It costs extra in CloudWatch: check current pricing.

### 1.12 Capacity providers and Fargate Spot

A **capacity provider strategy** says how to spread tasks across capacity:

```
 strategy:  FARGATE       base=2  weight=1
            FARGATE_SPOT          weight=3

 desired 10 tasks →  first 2 on FARGATE (base)
                     remaining 8 split 1:3 → 2 FARGATE, 6 FARGATE_SPOT
                     total: 4 on-demand, 6 Spot
```

- **base**: the minimum number of tasks on that provider (only one provider in a strategy may have a base).
- **weight**: the relative share of tasks after base is satisfied.

**Fargate Spot** runs tasks on spare capacity at a large discount (check current discount). AWS can reclaim them with a **two-minute warning**: the task receives `SIGTERM`, and an EventBridge "ECS Task State Change" event is emitted. Your app must handle `SIGTERM` gracefully (finish the request, checkpoint, exit) within `stopTimeout`.

| Good for Fargate Spot | Bad for Fargate Spot |
|---|---|
| Stateless web tiers with a FARGATE base | The only copy of a stateful process |
| Queue workers (message returns to SQS if interrupted) | Long batch jobs with no checkpointing |
| CI runners, dev/test environments | Anything where a 2-minute interruption breaks an SLA |

For the EC2 launch type, an **Auto Scaling group capacity provider** with managed scaling and managed termination protection prevents ASG scale-in from killing instances that still run tasks.

### 1.13 When NOT to use ECS

- You need multi-cloud or on-premises portability with the same tooling: use Kubernetes.
- Your workload is a short event handler: Lambda (Chapter 08) is simpler and cheaper at low volume.
- You need a simple web app from source or image with zero infrastructure decisions: **AWS App Runner** may be enough (check current availability and feature set).
- You need GPUs with Fargate: use the EC2 launch type, or EKS.

---

## 2. Real-world scenario

### "Parcelwise" moves from hand-managed Docker hosts to Fargate

**The company:** Parcelwise is a shipping-label SaaS with 14 engineers. It ran 6 microservices with `docker compose` on 9 EC2 instances, deployed by SSHing in and running a script.

**The problems:**

- Deployments took 40 minutes and caused 2-3 minutes of downtime each.
- One bad release in March crashed in a loop for 25 minutes before someone noticed.
- All containers on a host shared the instance role, which had `s3:*` and `dynamodb:*` on everything.
- The 9 instances averaged 18% CPU; the bill for them was about $2,100 per month.
- Black Friday traffic is 6x normal; they over-provisioned for it all year.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| Manual SSH deploys | Each service is an ECS service on Fargate; CI registers a new task definition revision and calls `update-service` | Task definitions, services |
| Downtime on deploy | Rolling deployments 100/200 behind one shared ALB with path rules, deregistration delay 30 s | ALB integration |
| Crash loops | Circuit breaker with rollback, plus a 5xx CloudWatch alarm on the deployment | Circuit breaker |
| Shared instance role | One task role per service with least privilege; separate execution role | Task role vs execution role |
| Idle capacity | Target tracking on `ALBRequestCountPerTarget`, min 2, max 30 per service | Service auto scaling |
| Worker cost | Label-rendering workers on `FARGATE_SPOT` with base 1 on `FARGATE`; SQS absorbs interruptions | Capacity providers |
| Debugging needed SSH | ECS Exec, restricted to an on-call role, sessions logged to S3 | ECS Exec |

**Outcome:** deployment time dropped to 8 minutes with zero downtime. In the first quarter, the circuit breaker rolled back two bad releases automatically, each within 6 minutes. The monthly compute bill fell to about $1,250 despite handling Black Friday at 6x without manual action. An access review showed each service could now reach only its own table and bucket.

**Lesson:** an orchestrator turns deployments, healing and scaling into configuration. The biggest wins came from boring settings: circuit breaker on, per-service task roles, short deregistration delay, Spot for interruptible work.

---

## 3. Commands

Region `us-east-1`. Replace `123456789012` with your account ID. These commands use the default VPC so you can follow without building one. Production tasks belong in private subnets.

### 3.1 Roles

Trust policy for both roles, saved as `ecs-tasks-trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ecs-tasks.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

```bash
aws iam create-role --role-name ecsLabExecutionRole \
  --assume-role-policy-document file://ecs-tasks-trust.json
aws iam attach-role-policy --role-name ecsLabExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

aws iam create-role --role-name ecsLabTaskRole \
  --assume-role-policy-document file://ecs-tasks-trust.json
```

- `ecsLabExecutionRole`: gets the AWS managed policy for ECR pulls and log writes.
- `ecsLabTaskRole`: starts empty. We add only the ECS Exec permissions below.

Save as `ecs-exec.json` and attach inline to the task role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "ssmmessages:CreateControlChannel",
      "ssmmessages:CreateDataChannel",
      "ssmmessages:OpenControlChannel",
      "ssmmessages:OpenDataChannel"
    ],
    "Resource": "*"
  }]
}
```

```bash
aws iam put-role-policy --role-name ecsLabTaskRole \
  --policy-name ecs-exec --policy-document file://ecs-exec.json
```

### 3.2 Cluster and log group

```bash
aws ecs create-cluster --cluster-name lab-cluster \
  --capacity-providers FARGATE FARGATE_SPOT \
  --default-capacity-provider-strategy capacityProvider=FARGATE,weight=1

aws logs create-log-group --log-group-name /ecs/lab-web
aws logs put-retention-policy --log-group-name /ecs/lab-web --retention-in-days 7
```

- `--capacity-providers FARGATE FARGATE_SPOT`: makes both Fargate providers available in this cluster.
- `--default-capacity-provider-strategy`: used by services that don't specify a launch type or strategy.
- `put-retention-policy`: logs expire after 7 days instead of never.

### 3.3 Register a task definition

Save as `taskdef.json`:

```json
{
  "family": "lab-web",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsLabExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/ecsLabTaskRole",
  "runtimePlatform": { "cpuArchitecture": "X86_64", "operatingSystemFamily": "LINUX" },
  "containerDefinitions": [{
    "name": "web",
    "image": "public.ecr.aws/nginx/nginx:latest",
    "essential": true,
    "portMappings": [{ "containerPort": 80, "protocol": "tcp" }],
    "environment": [{ "name": "APP_ENV", "value": "lab" }],
    "healthCheck": {
      "command": ["CMD-SHELL", "curl -f http://localhost/ || exit 1"],
      "interval": 30, "timeout": 5, "retries": 3, "startPeriod": 10
    },
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/lab-web",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "web"
      }
    }
  }]
}
```

```bash
aws ecs register-task-definition --cli-input-json file://taskdef.json \
  --query "taskDefinition.[family,revision,status]" --output text
```

```
lab-web	1	ACTIVE
```

- `--cli-input-json`: passes the whole request as JSON; the easiest way to manage task definitions in version control.
- `cpu` / `memory`: task-level size, as strings, in a valid Fargate combination.
- `essential: true`: if this container stops, the whole task stops.
- `healthCheck`: a container-level health check (separate from the ALB health check). The command must exist in the image; the nginx image includes `curl` today, but verify for your own images.

### 3.4 Networking lookups and security groups

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query "Vpcs[0].VpcId" --output text)
SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
  Name=default-for-az,Values=true --query "Subnets[0:2].SubnetId" --output text | tr '\t' ',')

ALB_SG=$(aws ec2 create-security-group --group-name lab-alb-sg \
  --description "ALB for ECS lab" --vpc-id $VPC_ID --query GroupId --output text)
TASK_SG=$(aws ec2 create-security-group --group-name lab-task-sg \
  --description "Tasks for ECS lab" --vpc-id $VPC_ID --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $ALB_SG \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $TASK_SG \
  --protocol tcp --port 80 --source-group $ALB_SG
```

- `--source-group $ALB_SG`: tasks accept port 80 only from the load balancer, never directly from the internet.

### 3.5 ALB and target group (costs money)

```bash
ALB_ARN=$(aws elbv2 create-load-balancer --name lab-ecs-alb --type application \
  --subnets ${SUBNETS//,/ } --security-groups $ALB_SG \
  --query "LoadBalancers[0].LoadBalancerArn" --output text)

TG_ARN=$(aws elbv2 create-target-group --name lab-ecs-tg --protocol HTTP --port 80 \
  --vpc-id $VPC_ID --target-type ip --health-check-path / \
  --query "TargetGroups[0].TargetGroupArn" --output text)

aws elbv2 modify-target-group-attributes --target-group-arn $TG_ARN \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30

aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN
```

- `--target-type ip`: mandatory for `awsvpc` tasks.
- `deregistration_delay.timeout_seconds=30`: faster draining during deployments than the 300 s default.

### 3.6 Create the service

```bash
aws ecs create-service --cluster lab-cluster --service-name lab-web \
  --task-definition lab-web:1 --desired-count 2 \
  --capacity-provider-strategy capacityProvider=FARGATE,base=1,weight=1 capacityProvider=FARGATE_SPOT,weight=1 \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNETS],securityGroups=[$TASK_SG],assignPublicIp=ENABLED}" \
  --load-balancers targetGroupArn=$TG_ARN,containerName=web,containerPort=80 \
  --health-check-grace-period-seconds 30 \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},maximumPercent=200,minimumHealthyPercent=100" \
  --enable-execute-command

aws ecs wait services-stable --cluster lab-cluster --services lab-web
```

- `--capacity-provider-strategy`: one task guaranteed on regular Fargate (`base=1`), the rest split evenly with Spot. Do not combine with `--launch-type`.
- `--network-configuration`: subnets, task security group, and a public IP so the task can pull from the public registry without a NAT gateway (lab shortcut).
- `--load-balancers`: which container and port ECS registers in the target group.
- `--deployment-configuration`: rolling 100/200 with circuit breaker and automatic rollback.
- `--enable-execute-command`: allows ECS Exec on tasks of this service.
- `wait services-stable`: blocks until the deployment reaches steady state (polls up to about 10 minutes, then fails).

### 3.7 Inspect, deploy, exec

```bash
aws ecs describe-services --cluster lab-cluster --services lab-web \
  --query "services[0].{running:runningCount,desired:desiredCount,deployments:deployments[].[status,rolloutState,taskDefinition]}"

aws ecs list-tasks --cluster lab-cluster --service-name lab-web
aws ecs describe-tasks --cluster lab-cluster --tasks <task-arn> \
  --query "tasks[0].[lastStatus,healthStatus,capacityProviderName,stoppedReason]"

aws ecs update-service --cluster lab-cluster --service lab-web --task-definition lab-web:2
aws ecs update-service --cluster lab-cluster --service lab-web --force-new-deployment

aws ecs execute-command --cluster lab-cluster --task <task-arn> \
  --container web --interactive --command "/bin/sh"
```

- `rolloutState`: `IN_PROGRESS`, `COMPLETED` or `FAILED` (set by the circuit breaker).
- `stoppedReason`: the first place to look when tasks die (`Essential container in task exited`, `CannotPullContainerError`...).
- `--force-new-deployment`: replaces tasks with the same task definition, for example to pick up a new image pushed to the same tag (prefer immutable tags).
- `execute-command --interactive`: requires the Session Manager plugin locally.

### 3.8 Service auto scaling

```bash
aws application-autoscaling register-scalable-target \
  --service-namespace ecs \
  --resource-id service/lab-cluster/lab-web \
  --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 2 --max-capacity 6
```

Save as `cpu60.json`:

```json
{
  "TargetValue": 60.0,
  "PredefinedMetricSpecification": { "PredefinedMetricType": "ECSServiceAverageCPUUtilization" },
  "ScaleOutCooldown": 60,
  "ScaleInCooldown": 120
}
```

```bash
aws application-autoscaling put-scaling-policy \
  --service-namespace ecs \
  --resource-id service/lab-cluster/lab-web \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu60 --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration file://cpu60.json
```

- `--resource-id service/<cluster>/<service>`: the exact format Application Auto Scaling expects.
- Target tracking creates and manages its own CloudWatch alarms; do not edit them.

### 3.9 Command reference

| Command | Purpose |
|---|---|
| `aws ecs create-cluster` | Create a cluster, optionally with capacity providers |
| `aws ecs put-cluster-capacity-providers` | Change a cluster's providers and default strategy |
| `aws ecs register-task-definition` | Register a new task definition revision |
| `aws ecs deregister-task-definition` | Mark a revision inactive |
| `aws ecs create-service` / `update-service` / `delete-service` | Manage services and deployments |
| `aws ecs run-task` | Run a one-off task (migrations, batch) |
| `aws ecs describe-services` / `describe-tasks` / `list-tasks` | Inspect state and failure reasons |
| `aws ecs wait services-stable` | Block until a deployment finishes |
| `aws ecs execute-command` | ECS Exec into a container |
| `aws application-autoscaling register-scalable-target` / `put-scaling-policy` | Service auto scaling |
| `aws elbv2 create-target-group --target-type ip` | Target group for `awsvpc` tasks |

---

## 4. Hands-on lab

**Goal:** run nginx on Fargate behind an ALB, break a deployment on purpose, watch the circuit breaker roll it back, exec into a task and scale the service.

**Cost:** the ALB bills per hour plus LCUs, and Fargate bills per task-second. A 2-hour lab costs well under $1 if you clean up. Do not leave it running overnight.

1. Run sections 3.1 to 3.6. Find the ALB DNS name and open it in a browser:

   ```bash
   aws elbv2 describe-load-balancers --names lab-ecs-alb --query "LoadBalancers[0].DNSName" --output text
   ```

   You should see the nginx welcome page.

2. Check which capacity provider each task landed on with `describe-tasks` (3.7). One should be `FARGATE`.
3. View logs: `aws logs tail /ecs/lab-web --follow`. Refresh the page and watch access log lines arrive.
4. **Break a deployment.** Copy `taskdef.json` to `taskdef-bad.json` and change the image to `public.ecr.aws/nginx/nginx:does-not-exist`. Register it (revision 2) and run `aws ecs update-service --cluster lab-cluster --service lab-web --task-definition lab-web:2`.
5. Every minute, run the `describe-services` query from 3.7. Within several minutes the new deployment's `rolloutState` becomes `FAILED` and the service returns to revision 1. The website stays up the whole time because `minimumHealthyPercent` is 100. Check the events: `aws ecs describe-services --cluster lab-cluster --services lab-web --query "services[0].events[0:5].message"`.
6. **ECS Exec.** Install the Session Manager plugin, take a running task ARN and run the `execute-command` from 3.7. Inside, run `cat /etc/nginx/conf.d/default.conf` and `exit`. If it fails, run `aws ecs describe-tasks ... --query "tasks[0].enableExecuteCommand"` and check the task role.
7. **Scale.** Run section 3.8. Then set the desired count manually to 4 with `aws ecs update-service --cluster lab-cluster --service lab-web --desired-count 4` and watch the target group register new targets: `aws elbv2 describe-target-health --target-group-arn $TG_ARN`.
8. Write down, in two sentences each, what the execution role and task role did during this lab.

## 5. Cleanup

Run in this order. The ALB is the main cost; delete it first if you are short on time.

```bash
aws application-autoscaling deregister-scalable-target --service-namespace ecs \
  --resource-id service/lab-cluster/lab-web --scalable-dimension ecs:service:DesiredCount

aws ecs update-service --cluster lab-cluster --service lab-web --desired-count 0
aws ecs delete-service --cluster lab-cluster --service lab-web --force
aws ecs wait services-inactive --cluster lab-cluster --services lab-web

aws elbv2 delete-listener --listener-arn $(aws elbv2 describe-listeners \
  --load-balancer-arn $ALB_ARN --query "Listeners[0].ListenerArn" --output text)
aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN
aws elbv2 wait load-balancers-deleted --load-balancer-arns $ALB_ARN
aws elbv2 delete-target-group --target-group-arn $TG_ARN

aws ecs deregister-task-definition --task-definition lab-web:1
aws ecs deregister-task-definition --task-definition lab-web:2
aws ecs delete-cluster --cluster lab-cluster

# Security groups: wait a minute or two for task ENIs to be released
aws ec2 delete-security-group --group-id $TASK_SG
aws ec2 delete-security-group --group-id $ALB_SG

aws logs delete-log-group --log-group-name /ecs/lab-web
aws iam delete-role-policy --role-name ecsLabTaskRole --policy-name ecs-exec
aws iam delete-role --role-name ecsLabTaskRole
aws iam detach-role-policy --role-name ecsLabExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam delete-role --role-name ecsLabExecutionRole
```

If a security group deletion fails with `DependencyViolation`, a task ENI still exists; wait and retry. Inactive task definition revisions can also be deleted permanently with `aws ecs delete-task-definitions` once deregistered.

## 6. Common mistakes

- **Mixing up execution role and task role.** Image pull and secret injection failures are execution role problems; `AccessDenied` from app code is a task role problem.
- **Target group with target type `instance` for Fargate.** Must be `ip`.
- **Health check grace period too short.** Slow-starting apps (JVM, large models) get killed before they are ready, forever.
- **Leaving the circuit breaker off.** A crash-looping image burns money and hides behind "deployment in progress" for hours.
- **Using `latest` tags in production.** You cannot tell what is running, and `--force-new-deployment` may pull something different on each task. Use immutable tags or digests.
- **Private subnets with no route to ECR.** Tasks fail with `CannotPullContainerError`. Add a NAT gateway or the ECR API, ECR DKR, S3 gateway and Logs endpoints.
- **No log retention.** Log groups grow forever.
- **Fargate Spot for workloads that cannot tolerate interruption, with no on-demand base.**
- **Subnets too small for `awsvpc`.** Scaling stops with "insufficient free addresses".
- **Not handling `SIGTERM`.** Requests are cut off on every deployment and every Spot reclaim.

## 7. Review questions

1. What is the difference between a task definition, a task and a service?
2. A Fargate task fails to start with `ResourceInitializationError: unable to pull secrets or registry auth`. The app code has never run. Which role or network path do you check first?
3. Why must target groups for Fargate tasks use target type `ip`?
4. A service has desired count 6, `minimumHealthyPercent` 50 and `maximumPercent` 100. Describe what happens during a rolling deployment.
5. *Scenario:* A team deploys a new image that passes container health checks but returns HTTP 500 for every checkout request. The circuit breaker did not roll back. What should they add so the deployment rolls back automatically?
6. *Scenario:* A queue-processing service on Fargate costs too much. Messages can be retried safely. The team needs at least 2 workers always available. Design a capacity provider strategy.
7. List the requirements for ECS Exec to work on a Fargate task in a private subnet.
8. When would you choose the EC2 launch type over Fargate?

<details>
<summary>Answers</summary>

1. A task definition is the versioned blueprint (images, CPU, memory, roles, ports). A task is a running instance of it. A service keeps a desired number of tasks running, replaces failed ones, registers them with load balancers and manages deployments.
2. The **task execution role** (it needs `secretsmanager:GetSecretValue` or `ssm:GetParameters`, `kms:Decrypt` for customer managed keys, and ECR pull permissions) and the network path from the subnet to Secrets Manager/SSM and ECR (NAT or VPC endpoints).
3. In `awsvpc` mode each task has its own ENI and IP; there is no instance to register, and multiple tasks could share a host on EC2 anyway.
4. ECS may drop to 3 healthy tasks and never exceed 6 total: it stops up to 3 old tasks, starts 3 new ones, waits for them to be healthy, then replaces the remaining 3. No extra capacity is needed, but the service runs at half capacity during the deployment.
5. CloudWatch alarms in the deployment configuration (for example ALB `HTTPCode_Target_5XX_Count` or an error-rate metric) with rollback enabled; or move to blue/green with CodeDeploy (or ECS native blue/green) and alarm-based rollback.
6. `FARGATE` with `base=2, weight=1` and `FARGATE_SPOT` with `weight=3` (or higher). Handle `SIGTERM` to stop pulling new messages and let in-flight messages return to the queue via the visibility timeout.
7. Service/task launched with `--enable-execute-command`; task role with the four `ssmmessages` actions; a network path to SSM Messages (VPC endpoint `ssmmessages` or NAT); Session Manager plugin on the client; IAM permission `ecs:ExecuteCommand` for the caller; plus KMS permissions if session encryption with a customer managed key is configured.
8. When you need GPUs, privileged containers or host access, daemon-style tasks, specific instance types, or when a large steady fleet packs efficiently enough on EC2 (with Savings Plans or Spot) to be clearly cheaper.

</details>

## Key takeaways

- ECS turns "run, heal, scale and deploy containers" into declarative configuration with no control plane fee.
- Fargate removes host management; choose EC2 only for a concrete reason.
- `awsvpc` gives every task its own ENI and security group: target type `ip`, and plan subnet sizes.
- **Execution role = platform (pull, logs, secrets). Task role = your code.**
- Turn on the deployment circuit breaker with rollback, and add alarms for failures health checks cannot see.
- Use capacity provider strategies to mix Fargate and Fargate Spot, keeping an on-demand base.

**Previous:** [Chapter 05 · Containers, Docker and ECR](05-containers-docker-and-ecr.md)

**Next:** [Chapter 07 · Kubernetes with EKS](07-kubernetes-with-eks.md)
