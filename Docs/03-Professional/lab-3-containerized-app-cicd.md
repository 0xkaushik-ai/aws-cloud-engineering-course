# Lab 3 · A Containerized App with CI/CD

> **Level:** Professional capstone · **Time:** ~5 hours · **Prerequisites:** Chapters 01-15 of this level (especially 02, 04, 05, 06, 09, 13 and 15), Lab 2, a GitHub account, Docker, Terraform 1.5 or newer, AWS CLI v2
> **Exam relevance:** DOP-C02 (SDLC Automation, Configuration Management and IaC, Resilient Cloud Solutions, Monitoring and Logging), SCS-C02 (IAM: OIDC federation and least privilege; Data Protection: secrets)

Lab 2 built a highly available app by hand, command by command. This lab builds the same kind of system the way professional teams do: **everything is code, nobody holds long-lived AWS keys, and a bad release rolls itself back.**

- **Infrastructure:** Terraform defines an ECR repository, an ECS cluster, a Fargate service behind an Application Load Balancer, IAM roles, a Secrets Manager secret, CloudWatch alarms, and a GitHub OIDC trust.
- **Application:** a tiny Python web app in a container that reads a secret injected by ECS.
- **Pipeline:** GitHub Actions authenticates to AWS with **OIDC** (no access keys), builds the image, pushes it to ECR, gates on the ECR vulnerability scan, and deploys a new task definition revision.
- **Safety net:** the ECS **deployment circuit breaker** and **deployment alarms** roll back automatically. You will ship two broken releases on purpose and watch them undo themselves.

> **Cost warning.** This lab is **not** Free Tier. The ALB and the Fargate tasks bill by the hour from the moment they exist; the secret and the alarms bill monthly (prorated). To keep cost down the lab uses the default VPC with public subnets and **no NAT gateway**. Do it in one sitting and run the teardown (section 8) the same day.

---

## 1. Overview and architecture

```
 developer ── git push main ──► GitHub Actions
                                   │ 1. OIDC token ──► sts:AssumeRoleWithWebIdentity ──► role lab3-github-deploy
                                   │ 2. docker build, push :<git-sha> ──► ECR lab3-web (scan on push, immutable tags)
                                   │ 3. wait for scan; fail on CRITICAL findings
                                   │ 4. render task definition with new image ──► ecs:RegisterTaskDefinition
                                   │ 5. ecs:UpdateService, wait for stability, verify no rollback
                                   ▼
 ┌──────────────────────────── AWS us-east-1, default VPC ──────────────────────────────┐
 │                                                                                      │
 │   Internet ──► ALB lab3-alb :80 (sg-alb)                                             │
 │                    │ target group lab3-tg (target type ip, health /health)           │
 │          ┌─────────┴──────────┐                                                      │
 │          ▼                    ▼                                                      │
 │   Fargate task (AZ a)   Fargate task (AZ b)     sg-task: 8080 only from sg-alb        │
 │   container "web"       container "web"                                              │
 │     env APP_SECRET ◄──── Secrets Manager lab3/app-secret (injected by execution role)│
 │     logs ──► CloudWatch Logs /ecs/lab3-web                                           │
 │                                                                                      │
 │   ECS service lab3-web: rolling 100/200, circuit breaker + rollback,                 │
 │                         deployment alarm lab3-target-5xx + rollback                  │
 └──────────────────────────────────────────────────────────────────────────────────────┘
```

Repository layout you will create:

```
lab3/
├── app/
│   ├── app.py
│   └── Dockerfile
├── infra/
│   ├── providers.tf
│   ├── variables.tf
│   ├── network.tf
│   ├── ecr.tf
│   ├── secrets.tf
│   ├── iam.tf
│   ├── alb.tf
│   ├── ecs.tf
│   ├── alarms.tf
│   ├── github_oidc.tf
│   └── outputs.tf
└── .github/workflows/deploy.yml
```

---

## 2. What you'll practice

| Part | Skill | Chapters |
|---|---|---|
| 1 | Containerize an app with a health endpoint and graceful shutdown | 05 |
| 2 | Terraform project structure, state, `-target` for bootstrap | 02 |
| 3 | ECR with scan on push and immutable tags | 05 |
| 4 | Secrets Manager secret injected through the task execution role | 09, 10 |
| 5 | ECS Fargate service behind an ALB, execution role vs task role | 06, Associate 03 |
| 6 | Deployment circuit breaker and CloudWatch deployment alarms | 06, 15, Associate 15 |
| 7 | GitHub OIDC federation with a least-privilege deploy role | 04, Associate 14 |
| 8 | Pipeline: build, scan gate, deploy, verify | 04, 05, 15 |
| 9 | Break it twice and watch automatic rollback | 13, 15 |

---

## 3. Prerequisites

- An AWS account with admin access from your workstation, in `us-east-1`, and the budget alarm from Foundation Chapter 15.
- The default VPC still exists in `us-east-1` (`aws ec2 describe-vpcs --filters Name=is-default,Values=true`). If you deleted it, `aws ec2 create-default-vpc` recreates it.
- Docker (with `buildx`), Terraform 1.5+, AWS CLI v2, `jq`, `git`, and a GitHub account.
- A new **empty GitHub repository**, for example `<your-user>/lab3`. Write down `OWNER/REPO`.
- Check whether your account already has a GitHub OIDC provider:
  ```bash
  aws iam list-open-id-connect-providers
  ```
  If one for `token.actions.githubusercontent.com` already exists, you will import it instead of creating it (Part 6 explains how). An account can have only one provider per URL.

---

## 4. Estimated cost

| Resource | Billing | Rough cost for a 5-hour lab |
|---|---|---|
| Application Load Balancer | Per hour plus LCU | The main cost; well under $1 for the lab, about $16+/month if left running (check current price) |
| Fargate, 2 tasks × 0.25 vCPU / 0.5 GB | Per second (1-minute minimum) | Cents for the lab; more during deployments when 4 tasks run |
| Public IPv4 addresses (tasks, ALB) | Per address per hour | Cents for the lab (check current price) |
| Secrets Manager secret | Per secret per month, prorated, plus API calls | Cents |
| ECR storage | Per GB-month | Cents for a few small images |
| CloudWatch alarms and logs | Per alarm per month; logs per GB | Cents |
| GitHub Actions | Free minutes for public repos and a monthly allowance for private ones | Usually $0 |

What would be expensive in a production version, and why it is skipped here: a NAT gateway (or VPC endpoints) for private subnets, a second environment, HTTPS with a domain. They are listed as stretch goals.

---

## 5. Step-by-step

Set these once in your shell:

```bash
export AWS_REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export GH_REPO="your-user/lab3"     # OWNER/REPO
mkdir -p lab3/app lab3/infra lab3/.github/workflows && cd lab3
git init -b main
```

### Part 1 · The application (Chapter 05)

`app/app.py` uses only the Python standard library:

```python
import hashlib, json, os, signal, sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

VERSION = os.environ.get("APP_VERSION", "dev")
SECRET = os.environ.get("APP_SECRET", "")
FAIL_HEALTH = os.environ.get("FAIL_HEALTH") == "1"   # used to break a release on purpose
FAIL_HOME = os.environ.get("FAIL_HOME") == "1"

class Handler(BaseHTTPRequestHandler):
    def _send(self, code, body):
        data = json.dumps(body).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def do_GET(self):
        if self.path == "/health":
            return self._send(500 if FAIL_HEALTH else 200, {"status": "fail" if FAIL_HEALTH else "ok"})
        if FAIL_HOME:
            return self._send(500, {"error": "simulated bug", "version": VERSION})
        # never return the secret itself; prove it arrived with a short fingerprint
        fp = hashlib.sha256(SECRET.encode()).hexdigest()[:8] if SECRET else None
        self._send(200, {"app": "lab3-web", "version": VERSION, "secret_fingerprint": fp})

    def log_message(self, fmt, *args):
        print(json.dumps({"msg": fmt % args, "version": VERSION}), flush=True)

def shutdown(signum, frame):
    print(json.dumps({"msg": "SIGTERM received, exiting"}), flush=True)
    sys.exit(0)

signal.signal(signal.SIGTERM, shutdown)
ThreadingHTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
```

`app/Dockerfile`:

```dockerfile
FROM python:3.12-slim
RUN useradd --create-home --uid 10001 app
WORKDIR /app
COPY app.py .
USER 10001
EXPOSE 8080
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION} PYTHONUNBUFFERED=1
CMD ["python", "app.py"]
```

Test it locally:

```bash
docker build -t lab3-web:local --build-arg APP_VERSION=local app/
docker run --rm -d -p 8080:8080 -e APP_SECRET=hello --name lab3 lab3-web:local
curl -s localhost:8080/ ; echo; curl -s localhost:8080/health; echo
docker stop lab3
```

The container runs as a non-root user, logs JSON to stdout, and exits cleanly on `SIGTERM` (Chapter 06: ECS sends `SIGTERM` before stopping a task).

### Part 2 · Terraform foundations (Chapter 02)

`infra/providers.tf`:

```hcl
terraform {
  required_version = ">= 1.5"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  # For a team, use an S3 backend with locking (Chapter 02). Local state is fine for this lab.
}

provider "aws" {
  region = var.region
  default_tags { tags = { Project = "lab3", ManagedBy = "terraform" } }
}
```

`infra/variables.tf`:

```hcl
variable "region"       { default = "us-east-1" }
variable "name"         { default = "lab3-web" }
variable "github_repo"  { description = "OWNER/REPO allowed to deploy" }
variable "image_tag"    { default = "bootstrap" }
variable "desired_count" { default = 2 }
```

`infra/network.tf` uses the default VPC to avoid NAT costs:

```hcl
data "aws_vpc" "default" { default = true }

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
  filter {
    name   = "default-for-az"
    values = ["true"]
  }
}

resource "aws_security_group" "alb" {
  name   = "lab3-alb"
  vpc_id = data.aws_vpc.default.id
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_security_group" "task" {
  name   = "lab3-task"
  vpc_id = data.aws_vpc.default.id
  ingress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]   # only the ALB can reach tasks
  }
  egress {                                           # ECR, Secrets Manager, Logs over the internet
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### Part 3 · ECR repository (Chapter 05)

`infra/ecr.tf`:

```hcl
resource "aws_ecr_repository" "app" {
  name                 = var.name
  image_tag_mutability = "IMMUTABLE"     # a tag always means the same image
  force_delete         = true            # lab only: lets terraform destroy delete images
  image_scanning_configuration { scan_on_push = true }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "keep last 10 images"
      selection    = { tagStatus = "any", countType = "imageCountMoreThan", countNumber = 10 }
      action       = { type = "expire" }
    }]
  })
}
```

### Part 4 · The secret (Chapters 09 and 10)

`infra/secrets.tf` creates the secret **container** only. The value is set outside Terraform so it never lands in Terraform state:

```hcl
resource "aws_secretsmanager_secret" "app" {
  name                    = "lab3/app-secret"
  recovery_window_in_days = 0    # lab only: delete immediately on destroy
}
```

### Part 5 · IAM, ALB, ECS service and alarms (Chapters 06, 15)

`infra/iam.tf`:

```hcl
data "aws_iam_policy_document" "ecs_tasks_trust" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
  }
}

# Execution role: the platform (pull image, write logs, read the secret)
resource "aws_iam_role" "execution" {
  name               = "lab3-execution"
  assume_role_policy = data.aws_iam_policy_document.ecs_tasks_trust.json
}

resource "aws_iam_role_policy_attachment" "execution_managed" {
  role       = aws_iam_role.execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

resource "aws_iam_role_policy" "execution_secret" {
  name = "read-app-secret"
  role = aws_iam_role.execution.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["secretsmanager:GetSecretValue"]
      Resource = aws_secretsmanager_secret.app.arn
    }]
  })
}

# Task role: what the app code may call. This app calls nothing, so it has no policies.
resource "aws_iam_role" "task" {
  name               = "lab3-task"
  assume_role_policy = data.aws_iam_policy_document.ecs_tasks_trust.json
}
```

`infra/alb.tf`:

```hcl
resource "aws_lb" "app" {
  name               = "lab3-alb"
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = data.aws_subnets.default.ids
}

resource "aws_lb_target_group" "app" {
  name                 = "lab3-tg"
  port                 = 8080
  protocol             = "HTTP"
  target_type          = "ip"            # required for Fargate (awsvpc)
  vpc_id               = data.aws_vpc.default.id
  deregistration_delay = 15
  health_check {
    path                = "/health"
    interval            = 10
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 2
    matcher             = "200"
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

`infra/alarms.tf`: the alarm ECS watches during deployments. It must be able to fire within a few minutes, so it uses 1-minute periods:

```hcl
resource "aws_cloudwatch_metric_alarm" "target_5xx" {
  alarm_name          = "lab3-target-5xx"
  namespace           = "AWS/ApplicationELB"
  metric_name         = "HTTPCode_Target_5XX_Count"
  dimensions = {
    LoadBalancer = aws_lb.app.arn_suffix
    TargetGroup  = aws_lb_target_group.app.arn_suffix
  }
  statistic           = "Sum"
  period              = 60
  evaluation_periods  = 2
  datapoints_to_alarm = 2
  threshold           = 5
  comparison_operator = "GreaterThanOrEqualToThreshold"
  treat_missing_data  = "notBreaching"
}
```

`infra/ecs.tf`:

```hcl
resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/${var.name}"
  retention_in_days = 7
}

resource "aws_ecs_cluster" "this" {
  name = "lab3"
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

resource "aws_ecs_task_definition" "app" {
  family                   = var.name
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.execution.arn
  task_role_arn            = aws_iam_role.task.arn
  runtime_platform {
    operating_system_family = "LINUX"
    cpu_architecture        = "X86_64"
  }
  container_definitions = jsonencode([{
    name         = "web"
    image        = "${aws_ecr_repository.app.repository_url}:${var.image_tag}"
    essential    = true
    portMappings = [{ containerPort = 8080, protocol = "tcp" }]
    secrets      = [{ name = "APP_SECRET", valueFrom = aws_secretsmanager_secret.app.arn }]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.app.name
        "awslogs-region"        = var.region
        "awslogs-stream-prefix" = "web"
      }
    }
  }])
}

resource "aws_ecs_service" "app" {
  name            = var.name
  cluster         = aws_ecs_cluster.this.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = var.desired_count
  launch_type     = "FARGATE"

  deployment_minimum_healthy_percent = 100
  deployment_maximum_percent         = 200
  health_check_grace_period_seconds  = 30

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  alarms {
    enable      = true
    rollback    = true
    alarm_names = [aws_cloudwatch_metric_alarm.target_5xx.alarm_name]
  }

  network_configuration {
    subnets          = data.aws_subnets.default.ids
    security_groups  = [aws_security_group.task.id]
    assign_public_ip = true        # no NAT in this lab; production uses private subnets
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = "web"
    container_port   = 8080
  }

  # After bootstrap, the pipeline owns the running task definition revision.
  lifecycle { ignore_changes = [task_definition] }

  depends_on = [aws_lb_listener.http]
}
```

`ignore_changes = [task_definition]` is the handover point between Terraform and the pipeline: Terraform owns the service's shape (network, load balancer, safety settings), the pipeline owns which image runs.

### Part 6 · GitHub OIDC trust and the deploy role (Chapters 04, Associate 14)

`infra/github_oidc.tf`:

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  # AWS validates GitHub's certificate itself; the thumbprint is required by older provider versions only
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

data "aws_iam_policy_document" "github_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {                       # only pushes to main of this one repository
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:${var.github_repo}:ref:refs/heads/main"]
    }
  }
}

resource "aws_iam_role" "github_deploy" {
  name                 = "lab3-github-deploy"
  assume_role_policy   = data.aws_iam_policy_document.github_trust.json
  max_session_duration = 3600
}

resource "aws_iam_role_policy" "github_deploy" {
  name = "deploy-lab3"
  role = aws_iam_role.github_deploy.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      { Sid = "EcrLogin", Effect = "Allow", Action = ["ecr:GetAuthorizationToken"], Resource = "*" },
      { Sid = "EcrPushAndScan", Effect = "Allow",
        Action = ["ecr:BatchCheckLayerAvailability", "ecr:InitiateLayerUpload", "ecr:UploadLayerPart",
                  "ecr:CompleteLayerUpload", "ecr:PutImage", "ecr:BatchGetImage",
                  "ecr:DescribeImages", "ecr:DescribeImageScanFindings"],
        Resource = aws_ecr_repository.app.arn },
      { Sid = "TaskDefinitions", Effect = "Allow",
        Action = ["ecs:DescribeTaskDefinition", "ecs:RegisterTaskDefinition"], Resource = "*" },
      { Sid = "Service", Effect = "Allow",
        Action = ["ecs:UpdateService", "ecs:DescribeServices"], Resource = aws_ecs_service.app.id },
      { Sid = "PassOnlyLab3Roles", Effect = "Allow", Action = "iam:PassRole",
        Resource = [aws_iam_role.execution.arn, aws_iam_role.task.arn],
        Condition = { StringEquals = { "iam:PassedToService" = "ecs-tasks.amazonaws.com" } } }
    ]
  })
}
```

Notes:

- `sub` is pinned to one repository **and** one branch. A pull request from a fork, or a push to another branch, cannot assume this role. Using `StringLike` with `repo:*` is the classic mistake that lets any GitHub repository in the world deploy to your account.
- `ecs:RegisterTaskDefinition` and `ecs:DescribeTaskDefinition` do not support resource-level restriction to one family, hence `*` (check current IAM docs).
- `iam:PassRole` is limited to the two lab roles; without it the pipeline could hand an admin role to a task.
- If the account already has a GitHub OIDC provider, import it before applying: `terraform import aws_iam_openid_connect_provider.github arn:aws:iam::<account-id>:oidc-provider/token.actions.githubusercontent.com`. Then remember that `terraform destroy` will delete it (see section 8).

`infra/outputs.tf`:

```hcl
output "alb_url"          { value = "http://${aws_lb.app.dns_name}" }
output "ecr_repository"   { value = aws_ecr_repository.app.repository_url }
output "deploy_role_arn"  { value = aws_iam_role.github_deploy.arn }
output "secret_arn"       { value = aws_secretsmanager_secret.app.arn }
```

### Part 7 · Bootstrap: apply in two phases

The ECS service needs an image that exists. Create the repository and secret first, push a bootstrap image, set the secret value, then apply everything:

```bash
cd infra
terraform init
terraform apply -var github_repo=$GH_REPO \
  -target=aws_ecr_repository.app -target=aws_secretsmanager_secret.app

# set the secret value outside Terraform (never in .tf files or state)
aws secretsmanager put-secret-value --secret-id lab3/app-secret \
  --secret-string "$(openssl rand -hex 24)"

# push the bootstrap image
REPO=$(terraform output -raw ecr_repository)
aws ecr get-login-password | docker login --username AWS --password-stdin ${REPO%%/*}
docker buildx build --platform linux/amd64 --build-arg APP_VERSION=bootstrap \
  -t $REPO:bootstrap --push ../app

# everything else
terraform apply -var github_repo=$GH_REPO
cd ..
```

`-target` is meant for exceptional cases like this bootstrap; normal applies should never need it. `--platform linux/amd64` matters if you build on an Apple Silicon or other ARM machine, because the task definition says `X86_64`.

Verify (the first deployment takes a few minutes while targets become healthy):

```bash
aws ecs wait services-stable --cluster lab3 --services lab3-web
ALB=$(terraform -chdir=infra output -raw alb_url)
curl -s $ALB/ ; echo
```

```json
{"app": "lab3-web", "version": "bootstrap", "secret_fingerprint": "3fa94c1e"}
```

### Part 8 · The pipeline (Chapters 04, 05, 15)

In GitHub, open the repository **Settings → Secrets and variables → Actions → Variables** and add repository variables:

| Variable | Value |
|---|---|
| `AWS_ROLE_ARN` | output `deploy_role_arn` |
| `AWS_REGION` | `us-east-1` |
| `ECR_REPOSITORY` | `lab3-web` |
| `ECS_CLUSTER` | `lab3` |
| `ECS_SERVICE` | `lab3-web` |

These are not secrets: the role ARN is useless without a valid OIDC token from this repository.

`.github/workflows/deploy.yml`:

```yaml
name: deploy
on:
  push:
    branches: [main]
    paths: ["app/**", ".github/workflows/deploy.yml"]
  workflow_dispatch: {}

permissions:
  id-token: write      # required to request the OIDC token
  contents: read

concurrency:
  group: deploy-prod
  cancel-in-progress: false   # never cancel a deployment halfway

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      AWS_REGION: ${{ vars.AWS_REGION }}
      IMAGE_TAG: ${{ github.sha }}
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC, no stored keys)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Log in to ECR
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push
        env:
          REGISTRY: ${{ steps.ecr.outputs.registry }}
        run: |
          IMAGE=$REGISTRY/${{ vars.ECR_REPOSITORY }}:$IMAGE_TAG
          docker build --build-arg APP_VERSION=${IMAGE_TAG::7} -t $IMAGE app/
          docker push $IMAGE
          echo "IMAGE=$IMAGE" >> $GITHUB_ENV

      - name: Scan gate (ECR basic scan, fail on CRITICAL)
        run: |
          aws ecr wait image-scan-complete --repository-name ${{ vars.ECR_REPOSITORY }} \
            --image-id imageTag=$IMAGE_TAG
          CRIT=$(aws ecr describe-image-scan-findings --repository-name ${{ vars.ECR_REPOSITORY }} \
            --image-id imageTag=$IMAGE_TAG \
            --query 'imageScanFindings.findingSeverityCounts.CRITICAL' --output text)
          echo "critical findings: $CRIT"
          if [ "$CRIT" != "None" ] && [ "$CRIT" -gt 0 ]; then
            echo "::error::$CRIT critical vulnerabilities; not deploying"; exit 1
          fi

      - name: Download current task definition
        run: |
          aws ecs describe-task-definition --task-definition ${{ vars.ECR_REPOSITORY }} \
            --query taskDefinition > taskdef.json

      - name: Render new image into task definition
        id: render
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: taskdef.json
          container-name: web
          image: ${{ env.IMAGE }}

      - name: Deploy to ECS
        id: deploy
        uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.render.outputs.task-definition }}
          cluster: ${{ vars.ECS_CLUSTER }}
          service: ${{ vars.ECS_SERVICE }}
          wait-for-service-stability: true

      - name: Verify the new revision is the one running (no rollback)
        run: |
          RUNNING=$(aws ecs describe-services --cluster ${{ vars.ECS_CLUSTER }} \
            --services ${{ vars.ECS_SERVICE }} --query 'services[0].taskDefinition' --output text)
          echo "expected ${{ steps.deploy.outputs.task-definition-arn }}"
          echo "running  $RUNNING"
          if [ "$RUNNING" != "${{ steps.deploy.outputs.task-definition-arn }}" ]; then
            echo "::error::ECS rolled back the deployment"; exit 1
          fi
```

Why each piece is there:

- `permissions: id-token: write` lets the job request a GitHub OIDC token; `configure-aws-credentials` exchanges it for temporary credentials of `lab3-github-deploy` (about an hour).
- The image tag is the **git SHA**: immutable, traceable from a running task back to a commit.
- The **scan gate** uses ECR basic scanning so the whole lab stays AWS-native. A base image can occasionally carry a critical CVE outside your control; rebuild on a newer base or, consciously, raise the threshold. For stronger supply-chain controls, pin third-party actions to commit SHAs instead of tags.
- The **verify step** matters: when the circuit breaker or an alarm rolls back, the service becomes stable again on the *old* revision. "Stable" is not "succeeded".
- Infrastructure changes (`infra/`) are not applied by this workflow. A second workflow with `terraform plan` on pull requests and `apply` on merge is a stretch goal.

Commit and push:

```bash
cat > .gitignore <<'EOF'
infra/.terraform/
infra/terraform.tfstate*
infra/*.tfvars
EOF
git add . && git commit -m "lab3: app, infra and pipeline"
git remote add origin git@github.com:$GH_REPO.git
git push -u origin main
```

Watch the **Actions** tab. When it is green, `curl -s $ALB/` shows the first 7 characters of the commit as `version`.

### Part 9 · Break it on purpose (Chapters 13, 15)

Keep a traffic loop running in a second terminal for the rest of this part:

```bash
while true; do printf "%s " "$(date +%T)"; curl -s -o /dev/null -w "%{http_code} " $ALB/; curl -s $ALB/ | jq -r .version; sleep 1; done
```

**Break 1: a release that never becomes healthy (circuit breaker).** In `app/Dockerfile`, add `ENV FAIL_HEALTH=1` below the other `ENV` line. Commit and push.

What happens:

1. ECS starts 2 new tasks (max 200%), the ALB health checks on `/health` fail, ECS stops and replaces them.
2. After repeated failures the **circuit breaker** marks the deployment `FAILED` and rolls back to the previous revision.
3. The traffic loop shows **only 200s on the old version** throughout: the old tasks were never stopped (min healthy 100%).
4. The pipeline's deploy step fails or the verify step catches the rollback; the run is red.

```bash
aws ecs describe-services --cluster lab3 --services lab3-web \
  --query "services[0].deployments[].[status,rolloutState,rolloutStateReason]" --output table
aws ecs describe-services --cluster lab3 --services lab3-web \
  --query "services[0].events[:8].[createdAt,message]" --output text
```

Look for an event mentioning the deployment circuit breaker and the rollback.

**Break 2: a release that is healthy but wrong (deployment alarm).** Remove `FAIL_HEALTH`, add `ENV FAIL_HOME=1` instead. Commit and push. `/health` passes, so the circuit breaker is satisfied, but `/` returns 500.

1. New tasks pass health checks and receive traffic; the loop shows a growing share of `500`.
2. Within about 2-3 minutes `lab3-target-5xx` goes to `ALARM`.
3. ECS sees the alarm on the in-progress deployment and rolls back; old tasks take over; 500s stop.
4. The verify step fails the pipeline.

```bash
aws cloudwatch describe-alarm-history --alarm-name lab3-target-5xx \
  --history-item-type StateUpdate --max-records 5 \
  --query "AlarmHistoryItems[].[Timestamp,HistorySummary]" --output text
```

Count how many 500s your loop saw and for how long. That number is your **blast radius** with rolling 100/200 and alarm-based rollback. Chapter 15's canary with a test listener would have made it smaller.

**Fix it:** remove `FAIL_HOME`, push, and confirm a green pipeline and only 200s.

Finally, read the logs with Logs Insights (Chapter 13):

```bash
QID=$(aws logs start-query --log-group-name /ecs/lab3-web \
  --start-time $(date -d '-1 hour' +%s) --end-time $(date +%s) \
  --query-string 'fields @timestamp, version, msg | filter msg like /GET \// | stats count() by version' \
  --query queryId --output text)
sleep 5; aws logs get-query-results --query-id $QID
```

(On macOS, use `date -v-1H +%s` instead of `date -d '-1 hour' +%s`.)

---

## 6. Validation checklist

- [ ] `terraform plan -var github_repo=$GH_REPO` in `infra/` shows **no changes** after the pipeline has deployed several revisions (thanks to `ignore_changes`).
- [ ] There are no AWS access keys anywhere in GitHub (Settings → Secrets is empty); the workflow log shows an assumed-role session for `lab3-github-deploy`.
- [ ] Tasks are reachable only through the ALB: the task security group allows 8080 only from `lab3-alb`.
- [ ] `curl $ALB/` returns a `secret_fingerprint`, and the secret value appears nowhere in Terraform state (`grep -c "$(aws secretsmanager get-secret-value --secret-id lab3/app-secret --query SecretString --output text)" infra/terraform.tfstate` prints 0).
- [ ] ECR shows images tagged with commit SHAs; pushing the same tag twice fails (immutable).
- [ ] Break 1 was rolled back by the circuit breaker with zero failed user requests.
- [ ] Break 2 was rolled back by the `lab3-target-5xx` alarm, and you know how many requests failed.
- [ ] Every pipeline run that was rolled back is red in GitHub.
- [ ] A push from a different branch cannot assume the role (try `workflow_dispatch` on another branch: `AssumeRoleWithWebIdentity` is denied).

---

## 7. Stretch goals

1. **Private subnets:** build a VPC with Terraform (Associate Chapter 01), run tasks in private subnets with VPC endpoints for ECR API, ECR DKR, S3 (gateway), Logs and Secrets Manager instead of a NAT gateway. Compare hourly cost.
2. **HTTPS:** add an ACM certificate (Chapter 10) and an HTTPS listener with an HTTP-to-HTTPS redirect, and a Route 53 alias.
3. **Blue/green with canary:** switch the service to ECS native blue/green or the `CODE_DEPLOY` controller with `ECSCanary10Percent5Minutes`, a test listener and an `AfterAllowTestTraffic` smoke-test Lambda (Chapter 15). Repeat Break 2 and compare the number of failed requests.
4. **Infrastructure pipeline:** an S3 backend with locking, a second OIDC role restricted to `pull_request` (`sub` = `repo:OWNER/REPO:pull_request`) with read-only permissions for `terraform plan`, and an apply job with a GitHub environment requiring approval.
5. **Supply chain:** sign images (for example with a KMS asymmetric key, Chapter 10) and enable ECR enhanced scanning with Inspector (Chapter 11).
6. **Autoscaling:** add target tracking on `ALBRequestCountPerTarget` (Chapter 06) and load test it.
7. **Secret rotation:** rotate the secret and force a new deployment so tasks pick up the new value; explain why running tasks do not see it automatically.

---

## 8. Full teardown

The ALB and Fargate tasks bill by the hour. Tear down the same day.

```bash
# 1. Stop the pipeline from redeploying during teardown: disable the workflow in GitHub
#    (Actions → deploy → ... → Disable workflow), or delete the repository variables.

# 2. If you imported a pre-existing GitHub OIDC provider that other projects use,
#    remove it from state first so destroy does not delete it:
#    terraform -chdir=infra state rm aws_iam_openid_connect_provider.github

# 3. Destroy everything Terraform manages. Order is handled by the dependency graph:
#    service -> listener -> ALB/target group -> task definition -> roles -> ECR (force_delete) -> secret
terraform -chdir=infra destroy -var github_repo=$GH_REPO
```

Terraform deregisters only the task definition revision it created. Revisions registered by the pipeline remain as `ACTIVE` records (free, but untidy). Remove them:

```bash
for td in $(aws ecs list-task-definitions --family-prefix lab3-web --query 'taskDefinitionArns[]' --output text); do
  aws ecs deregister-task-definition --task-definition $td >/dev/null
done
aws ecs delete-task-definitions --task-definitions $(aws ecs list-task-definitions \
  --family-prefix lab3-web --status INACTIVE --query 'taskDefinitionArns[]' --output text)
```

Verify nothing is left:

```bash
aws elbv2 describe-load-balancers --names lab3-alb 2>&1 | head -1        # LoadBalancerNotFound
aws ecs describe-clusters --clusters lab3 --query 'clusters[].status'   # INACTIVE or empty
aws ecr describe-repositories --repository-names lab3-web 2>&1 | head -1 # RepositoryNotFoundException
aws secretsmanager describe-secret --secret-id lab3/app-secret 2>&1 | head -1  # not found
aws iam list-roles --query "Roles[?starts_with(RoleName,'lab3')].RoleName"     # []
aws logs describe-log-groups --log-group-name-prefix /ecs/lab3              # []
```

Finally, delete local images (`docker image rm` for `lab3-web:*`) and, if you want, the GitHub repository. Run the all-regions leftovers script from Foundation Chapter 15.

If `destroy` fails on a security group with `DependencyViolation`, a task ENI is still being released: wait a minute and run `destroy` again.

---

## 9. Reflection questions

1. Which identity performed each AWS action in this lab: you, the GitHub deploy role, the task execution role, the task role, the ECS service-linked role? Which one would an attacker most want, and what limits its damage?
2. Why does the deploy role trust `repo:OWNER/REPO:ref:refs/heads/main` with `StringEquals` rather than `repo:OWNER/*` with `StringLike`? What would a fork of your repository be able to do in each case?
3. Break 1 caused no user-visible errors and Break 2 did. Explain why in terms of health checks vs alarms, and propose two changes that would shrink Break 2's blast radius.
4. Terraform ignores `task_definition` on the service. What are the risks of this split ownership, and how would you detect drift between what Terraform declares and what runs?
5. The secret value never entered Terraform state. What else in a Terraform state file is sensitive, and how should state be stored for a team?
6. The scan gate runs after the image is already in ECR. What are the consequences, and how would you scan before pushing?
7. If this service needed a database schema change in the next release, where in this pipeline would the migration run, and what rule from Chapter 15 must it follow?
8. What would you have to change to run this in private subnets with no internet access at all, and what does each change cost?

**Previous:** [Chapter 15 · Deployment Strategies: Blue/Green, Canary and Rollback](15-deployment-strategies.md) · **Next:** [Level 4 · Senior](../04-Senior/README.md)
