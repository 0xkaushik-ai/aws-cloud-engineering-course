# Chapter 05 · Containers, Docker and ECR

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Chapter 04 · CI/CD Pipelines](04-ci-cd-pipelines.md), [Foundation 07 · EC2 Fundamentals](../01-Foundation/07-ec2-fundamentals.md), [Associate 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md); Docker Engine (or Docker Desktop) with the buildx plugin installed locally
> **Exam relevance:** DOP-C02 Domain 1 (SDLC automation: building and storing artifacts) and Domain 6 (vulnerability scanning); SCS-C02 Domain 3 (infrastructure security: image scanning with Inspector); DVA-C02 Domain 3 (deployment: container images); SAA-C03 (containers vs VMs)

## Learning objectives

By the end of this chapter you can:

- Explain how a container differs from a virtual machine and what isolation it does and does not give you.
- Describe images, layers, tags and digests, and why layer order matters for build speed and size.
- Write a production Dockerfile with a multi-stage build, a minimal base image and a non-root user.
- Build, run, tag and push images with the Docker CLI.
- Create and secure Amazon ECR repositories: authentication, immutable tags, encryption and repository policies.
- Control storage cost with ECR lifecycle policies.
- Choose between ECR basic and enhanced (Amazon Inspector) scanning and read the findings.
- Build multi-architecture images with `docker buildx` so the same tag runs on x86 and Graviton (Arm64).

---

## 1. Theory

### 1.1 Containers vs virtual machines

A **virtual machine** virtualizes hardware: each VM has its own kernel and full operating system on top of a hypervisor (Nitro on EC2). A **container** virtualizes the operating system: it is a normal Linux process that the host kernel isolates with **namespaces** (what the process can see: PIDs, network, mounts, users, hostname) and limits with **cgroups** (what it can use: CPU, memory, I/O).

```
  Virtual machines                         Containers
  ┌───────┐ ┌───────┐ ┌───────┐            ┌───────┐ ┌───────┐ ┌───────┐
  │ App A │ │ App B │ │ App C │            │ App A │ │ App B │ │ App C │
  │ libs  │ │ libs  │ │ libs  │            │ libs  │ │ libs  │ │ libs  │
  │ Guest │ │ Guest │ │ Guest │            └───┬───┘ └───┬───┘ └───┬───┘
  │ OS +  │ │ OS +  │ │ OS +  │                └────── container runtime ─┐
  │kernel │ │kernel │ │kernel │            ┌───────────────────────────────┴┐
  └───┬───┘ └───┬───┘ └───┬───┘            │  Host OS + ONE shared kernel   │
  ┌───┴─────────┴─────────┴───┐            └────────────────────────────────┘
  │        Hypervisor         │            │          Hardware / VM          │
  └───────────────────────────┘
```

| Property | Virtual machine | Container |
|---|---|---|
| Boot time | Tens of seconds to minutes | Milliseconds to seconds |
| Size | GBs (full OS) | MBs to a few hundred MB |
| Isolation boundary | Hypervisor (hardware-level) | Shared kernel (namespaces, cgroups, seccomp) |
| Density | Tens per host | Hundreds per host |
| Kernel choice | Any per VM | Same kernel as the host |
| Typical unit of deploy | Server | Process / service |

An analogy: VMs are detached houses, each with its own foundations and plumbing. Containers are flats in one building: separate front doors and locks, but one foundation and one water main. If the foundation (kernel) has a hole, every flat is exposed.

**Security consequence:** a container escape through a kernel bug reaches the host and its neighbours. That is why AWS runs each Fargate task and each Lambda function inside its own Firecracker microVM, and why multi-tenant workloads that do not trust each other should not share an EC2 host. It is also why **running as root inside a container** matters: root in the container is root on the host kernel unless user namespaces remap it.

**When NOT to use containers:** a single legacy app that needs a specific kernel module or OS; workloads that need full hardware isolation for compliance; or a small event-driven function where Lambda with a zip is simpler. Containers solve packaging and density, not architecture.

### 1.2 Images, layers, tags and digests

An **image** is a read-only stack of **layers** plus a JSON config (entrypoint, environment, user, exposed ports). Each filesystem-changing Dockerfile instruction (`RUN`, `COPY`, `ADD`) creates a layer. At run time, a thin writable layer is added on top (copy-on-write); it disappears when the container is removed.

```
  container ──▶ [ writable layer (lost on removal) ]
  image     ──▶ [ COPY app/        ]  layer 4   changes every commit
                [ RUN pip install  ]  layer 3   changes when requirements change
                [ COPY requirements]  layer 2
                [ python:3.12-slim ]  base layers (shared across all images using it)
```

- Layers are **content-addressed** (SHA-256) and **cached**. If a layer's inputs are unchanged, the build reuses it; a change invalidates that layer *and every layer after it*. So put things that change rarely (OS packages, dependencies) first and your source code last.
- Layers are **shared**: ten images on the same base store the base once, on disk and in ECR.
- Deleting a file in a later layer does **not** shrink the image; the bytes still exist in the earlier layer. A secret copied in and deleted later is still in the image.

**Tags vs digests:**

| Reference | Example | Mutable? | Use |
|---|---|---|---|
| Tag | `web:1.4.2`, `web:latest`, `web:3f9c2ab` | Yes, unless the repository has immutable tags | Human-friendly name |
| Digest | `web@sha256:9b1d...` | No: it is the hash of the image manifest | What production should deploy |

`latest` is just a default tag name, not "the newest image". Tag images with the Git commit SHA (and optionally a semantic version), and deploy by digest or by an immutable tag.

A **multi-architecture image** is a **manifest list** (OCI image index): one tag that points to several per-platform images (`linux/amd64`, `linux/arm64`). The runtime pulls the one matching its CPU.

### 1.3 Writing a good Dockerfile

Goals: small, reproducible, fast to rebuild, and least privilege.

| Practice | Why |
|---|---|
| **Multi-stage builds** | Compilers, build tools and dev dependencies stay in the builder stage; the final image only has what runs |
| **Minimal base** (`-slim`, `alpine`, distroless, or `public.ecr.aws/amazonlinux`) | Fewer packages, fewer CVEs, faster pulls |
| **Pin base versions** (`python:3.12-slim`, or by digest) | Reproducible builds; no surprise upgrades |
| **Order for cache** | Copy dependency manifests and install before copying source |
| **Non-root `USER`** | Limits damage from a compromised process; some platforms enforce it |
| **`.dockerignore`** | Keeps `.git`, `node_modules`, `.env` and secrets out of the build context |
| **One process per container, exec-form `CMD`** | Signals (SIGTERM) reach your app, so graceful shutdown works |
| **No secrets in `ENV`, `ARG` or layers** | They are visible with `docker history` / `docker inspect`; use build secrets (`RUN --mount=type=secret`) or runtime injection (Chapter 09) |
| **`HEALTHCHECK` or orchestrator health checks** | Lets the platform replace unhealthy containers |

### 1.4 Amazon ECR

**Amazon Elastic Container Registry** is a managed OCI registry. Each account has one **private registry** per region (`ACCOUNT.dkr.ecr.REGION.amazonaws.com`) containing **repositories**. There is also **ECR Public** (`public.ecr.aws`) for publishing images to anyone, and the **ECR Public Gallery** where AWS publishes official base images (a good way to avoid Docker Hub rate limits).

| Feature | What it does |
|---|---|
| IAM authentication | `docker login` with a token from `aws ecr get-login-password`; the token is valid for 12 hours |
| Repository policies | Resource-based policies for cross-account pull/push (for example, a central image account) |
| Tag immutability | `IMMUTABLE` makes pushing an existing tag fail, so `web:1.4.2` always means the same image (check the console for newer exclusion options) |
| Encryption | AES-256 by default; `KMS` with an AWS managed or customer managed key, chosen at repository creation and not changeable later |
| Lifecycle policies | Rules to expire old or untagged images automatically |
| Image scanning | Basic (free, on push or manual) or enhanced (Amazon Inspector, continuous) |
| Replication | Cross-region and cross-account replication of the registry |
| Pull through cache | Caches images from upstream registries (ECR Public, Docker Hub, Quay, GitHub, and others) in your registry |
| VPC endpoints | `com.amazonaws.REGION.ecr.api`, `ecr.dkr`, plus the S3 gateway endpoint (layers are stored in S3) for private subnets without NAT |

Pricing is per GB-month of storage plus data transfer out of the region; pulls within the same region to AWS compute are free of transfer charges (check current pricing).

### 1.5 Lifecycle policies

Without a lifecycle policy, a pipeline pushing ten images a day accumulates thousands of images and you pay for all of them. A lifecycle policy is a list of rules evaluated by priority (lowest number first); each image is expired by at most one rule.

| Selection field | Values | Meaning |
|---|---|---|
| `tagStatus` | `untagged`, `tagged`, `any` | Which images the rule considers |
| `tagPrefixList` / `tagPatternList` | `["release-"]` / `["prod*"]` | Required with `tagged` |
| `countType` | `imageCountMoreThan` | Keep the newest N, expire the rest |
| `countType` | `sinceImagePushed` (+ `countUnit: days`) | Expire images older than N days |

Typical policy: expire untagged images after 7 days; keep the last 20 `release-` images; keep the last 50 of everything else. Test rules first with a **lifecycle policy preview**. A rule with `tagStatus: any` must have the highest `rulePriority` number.

Be careful: an image still referenced by a running ECS task or Kubernetes pod is not protected by ECR. If it is expired and the task restarts, the pull fails.

### 1.6 Image scanning: basic vs enhanced

| | Basic scanning | Enhanced scanning |
|---|---|---|
| Engine | ECR's built-in scanner (AWS native) | Amazon Inspector |
| What it finds | OS package CVEs | OS package CVEs **and** programming language package CVEs (pip, npm, Maven, Go modules, and others) |
| When | On push, or manual (`start-image-scan`, limited to once per image per 24 hours) | On push **and continuously**: images are rescanned when new CVEs are published, for a configurable duration |
| Configuration | Per repository or registry rules | Registry-level rules with repository filters |
| Results | `describe-image-scan-findings`, EventBridge | Inspector console, Security Hub, EventBridge, `describe-image-scan-findings` |
| Cost | Free | Inspector pricing per image scanned and rescanned (check current price) |

The key exam distinction: **basic scans once; enhanced scans continuously and covers application dependencies**. An image that was clean on push can become vulnerable next week when a CVE is published; only continuous scanning tells you. Chapter 11 covers Inspector in depth.

Scanning is detection, not prevention. To block a deployment, check findings in the pipeline (for example fail the build when `findingSeverityCounts.CRITICAL > 0`) or use an admission control / policy step before deploy.

### 1.7 Multi-architecture builds for Graviton

Graviton (Arm64) instances and Fargate/Lambda on Arm typically give better price-performance than x86 for the same workload (check the current comparison for your instance family). But an image built on an x86 laptop is `linux/amd64` and fails on Arm with `exec format error`. Apple Silicon laptops have the opposite problem.

`docker buildx` (BuildKit) builds for several platforms in one command and pushes a manifest list:

```
  docker buildx build --platform linux/amd64,linux/arm64 --push
          │
          ├── amd64 build (native)
          ├── arm64 build (QEMU emulation, or a native Arm builder)
          ▼
  ECR: web:3f9c2ab ──▶ manifest list ──┬──▶ linux/amd64 image
                                       └──▶ linux/arm64 image
```

| Approach | Speed | Notes |
|---|---|---|
| QEMU emulation on one builder | Slow for compile-heavy builds | Easiest; install binfmt handlers once |
| Cross-compilation in the Dockerfile (`--platform=$BUILDPLATFORM`, `TARGETARCH`) | Fast | Works well for Go, Rust, Java; harder for native Python/Node modules |
| Native builders per architecture (CodeBuild Arm + x86, then `docker manifest create`) | Fastest | Two builds plus a manifest step in the pipeline |

---

## 2. Real-world scenario

**Company:** Quillstone Logistics, a freight tracking platform with 40 microservices on ECS.

**Problem:** The AWS bill shows 3.1 TB of ECR storage, growing 200 GB a month. Images average 1.2 GB because they are built from a full Ubuntu image with compilers included. A security audit finds that 85% of images run as root, and that an incident last quarter was caused by someone re-pushing `orders:prod` with an untested image. The platform team also wants to move to Graviton to cut compute cost, but every image is amd64-only.

**Solution:**

| Issue | Fix | Effect |
|---|---|---|
| 1.2 GB images | Multi-stage builds on `-slim` / distroless bases | Average image 140 MB; deploys pull 8x less data |
| Unbounded storage | Lifecycle policy: untagged after 7 days, keep last 30 tagged per repo | Storage down from 3.1 TB to about 90 GB |
| Mutable tags | `IMMUTABLE` repositories; services deploy by commit-SHA tag | `orders:prod` incident class eliminated |
| Root containers | `USER 10001` in every Dockerfile, enforced by a pipeline check | Audit finding closed |
| Only basic scanning | Enhanced scanning with continuous rescans; Critical findings fail the pipeline | Language-level CVEs (e.g. in npm packages) now visible |
| amd64 only | `buildx` multi-arch images, then ECS services moved to Arm64 | Compute cost reduced (their measurement: about 20%) |

**Lesson:** image hygiene (size, user, tags, retention) is cheap to fix in the Dockerfile and the registry, and it pays back in cost, deploy speed and security at the same time.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
export REPO=ch05-web
```

### 3.1 A small app and a production Dockerfile

`app.py`:

```python
from flask import Flask
import os, platform

app = Flask(__name__)

@app.get("/")
def index():
    return {"message": "hello from ch05", "arch": platform.machine(), "user": os.getuid()}

@app.get("/health")
def health():
    return "ok"
```

`requirements.txt`:

```
flask==3.0.3
gunicorn==22.0.0
```

`.dockerignore`:

```
.git
.env
__pycache__/
*.pyc
Dockerfile
```

`Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1

# ---------- Stage 1: build dependencies ----------
FROM python:3.12-slim AS builder
WORKDIR /build
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ---------- Stage 2: runtime ----------
FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid app --no-create-home app

WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY --chown=app:app app.py .

USER 10001
EXPOSE 8080
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "app:app"]
```

- `AS builder` / `COPY --from=builder`: only the virtual environment crosses into the final image; pip caches and build tooling do not.
- `COPY requirements.txt` before `COPY app.py`: changing code does not reinstall dependencies.
- `useradd --uid 10001` and `USER 10001`: a numeric UID lets platforms verify the user is non-root without reading `/etc/passwd`.
- Port 8080: a non-root user cannot bind ports below 1024 by default.
- Exec-form `CMD` (JSON array): gunicorn is PID 1 and receives SIGTERM directly.

### 3.2 Build, run, inspect

```bash
docker build -t $REPO:dev .
docker images $REPO
docker history $REPO:dev                  # layers and their sizes
docker run -d --name ch05 -p 8080:8080 $REPO:dev
curl -s localhost:8080/                   # {"arch":"x86_64","message":"hello from ch05","user":10001}
docker logs ch05
docker exec ch05 id                       # uid=10001(app) gid=10001(app)
docker stop ch05 && docker rm ch05
```

- `-t name:tag`: names the image. `-d`: detached. `-p host:container`: publishes the port.
- `docker history` shows which instruction produced the biggest layers.

### 3.3 Create and configure the ECR repository

```bash
aws ecr create-repository \
  --repository-name $REPO \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true \
  --encryption-configuration encryptionType=AES256 \
  --tags Key=Project,Value=ch05
```

- `--image-tag-mutability IMMUTABLE`: pushing an existing tag fails with `ImageTagAlreadyExistsException`.
- `--image-scanning-configuration scanOnPush=true`: basic scan on every push (registry-level scanning configuration overrides this when set).
- `--encryption-configuration encryptionType=KMS,kmsKey=<arn>`: use a customer managed key instead; it cannot be changed after creation.

Output (abridged):

```json
{
  "repository": {
    "repositoryArn": "arn:aws:ecr:us-east-1:111122223333:repository/ch05-web",
    "repositoryUri": "111122223333.dkr.ecr.us-east-1.amazonaws.com/ch05-web",
    "imageTagMutability": "IMMUTABLE",
    "imageScanningConfiguration": { "scanOnPush": true }
  }
}
```

### 3.4 Log in, tag, push

```bash
aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin $REGISTRY
```

- `get-login-password` returns a token valid for 12 hours; the username is always `AWS`.
- `--password-stdin` keeps the token out of shell history and process lists.
- The caller needs `ecr:GetAuthorizationToken` (account-wide) plus push/pull actions on the repository.

```bash
TAG=$(git rev-parse --short HEAD 2>/dev/null || date +%Y%m%d%H%M%S)
docker tag $REPO:dev $REGISTRY/$REPO:$TAG
docker push $REGISTRY/$REPO:$TAG

aws ecr describe-images --repository-name $REPO \
  --query 'imageDetails[].{tags:imageTags,digest:imageDigest,sizeMB:imageSizeInBytes,pushed:imagePushedAt}'
```

Push the same tag again and see immutability in action:

```bash
docker push $REGISTRY/$REPO:$TAG
# tag invalid: The image tag '...' already exists in the '...' repository and cannot be overwritten because the repository is immutable.
```

### 3.5 Scanning

Basic scan results:

```bash
aws ecr wait image-scan-complete --repository-name $REPO --image-id imageTag=$TAG
aws ecr describe-image-scan-findings --repository-name $REPO --image-id imageTag=$TAG \
  --query 'imageScanFindings.findingSeverityCounts'
```

Example output:

```json
{ "HIGH": 2, "MEDIUM": 9, "LOW": 14, "INFORMATIONAL": 21 }
```

A pipeline gate (fails the build if any CRITICAL finding exists):

```bash
CRIT=$(aws ecr describe-image-scan-findings --repository-name $REPO --image-id imageTag=$TAG \
  --query 'imageScanFindings.findingSeverityCounts.CRITICAL' --output text)
[ "$CRIT" = "None" ] || [ "$CRIT" -eq 0 ] || { echo "Critical CVEs: $CRIT"; exit 1; }
```

Switch the registry to enhanced scanning (activates Amazon Inspector for ECR and incurs Inspector charges):

```bash
aws ecr put-registry-scanning-configuration \
  --scan-type ENHANCED \
  --rules '[{"scanFrequency":"CONTINUOUS_SCAN","repositoryFilters":[{"filter":"ch05-*","filterType":"WILDCARD"}]}]'

aws ecr get-registry-scanning-configuration
```

- `--scan-type ENHANCED|BASIC`: registry-wide engine.
- `scanFrequency`: `SCAN_ON_PUSH`, `CONTINUOUS_SCAN` (enhanced) or `MANUAL` (basic).
- `repositoryFilters`: which repositories the rule covers; here only `ch05-*` to limit cost.

Revert to basic:

```bash
aws ecr put-registry-scanning-configuration --scan-type BASIC --rules '[]'
```

### 3.6 Lifecycle policy

`lifecycle.json`:

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Expire untagged images after 7 days",
      "selection": { "tagStatus": "untagged", "countType": "sinceImagePushed", "countUnit": "days", "countNumber": 7 },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Keep the last 20 release images",
      "selection": { "tagStatus": "tagged", "tagPrefixList": ["release-"], "countType": "imageCountMoreThan", "countNumber": 20 },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 10,
      "description": "Keep the last 50 images of any kind",
      "selection": { "tagStatus": "any", "countType": "imageCountMoreThan", "countNumber": 50 },
      "action": { "type": "expire" }
    }
  ]
}
```

```bash
aws ecr start-lifecycle-policy-preview --repository-name $REPO --lifecycle-policy-text file://lifecycle.json
aws ecr get-lifecycle-policy-preview --repository-name $REPO --query 'previewResults'
aws ecr put-lifecycle-policy --repository-name $REPO --lifecycle-policy-text file://lifecycle.json
```

The preview shows which images *would* expire without deleting anything. Expiry runs asynchronously, typically within a day.

### 3.7 Multi-architecture build with buildx

```bash
# One-time: register QEMU emulators for foreign architectures (Linux hosts; Docker Desktop has them built in)
docker run --privileged --rm tonistiigi/binfmt --install arm64,amd64

# Create and select a BuildKit builder that supports multi-platform output
docker buildx create --name multi --driver docker-container --use
docker buildx inspect --bootstrap        # lists supported platforms

MTAG=multi-$TAG
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag $REGISTRY/$REPO:$MTAG \
  --push .
```

- `--platform`: comma-separated target platforms; one image is built for each.
- `--push`: multi-platform results cannot be loaded into the local image store by the classic driver, so push straight to the registry.
- `--driver docker-container`: runs BuildKit in a container, which supports multi-platform builds.

Inspect the manifest list:

```bash
docker buildx imagetools inspect $REGISTRY/$REPO:$MTAG
```

```
Name:      111122223333.dkr.ecr.us-east-1.amazonaws.com/ch05-web:multi-3f9c2ab
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:4be1...

Manifests:
  Name:      ...@sha256:a1c3...
  Platform:  linux/amd64
  Name:      ...@sha256:77de...
  Platform:  linux/arm64
```

Run the Arm image locally under emulation to prove it works:

```bash
docker run --rm --platform linux/arm64 -p 8081:8080 $REGISTRY/$REPO:$MTAG &
sleep 5; curl -s localhost:8081/     # "arch": "aarch64"
```

### 3.8 Command reference

| Command | Purpose |
|---|---|
| `docker build -t name:tag .` | Build an image from the Dockerfile in `.` |
| `docker run -d -p 8080:8080 name:tag` | Run a container |
| `docker history` / `docker inspect` | Layers / config and metadata |
| `docker tag SRC DEST` | Add a registry-qualified name |
| `docker push` / `docker pull` | Upload / download images |
| `docker buildx create --use` | Create a multi-platform builder |
| `docker buildx build --platform a,b --push` | Multi-arch build and push |
| `docker buildx imagetools inspect` | Show a manifest list |
| `aws ecr create-repository` | New repository (mutability, scanning, encryption) |
| `aws ecr get-login-password \| docker login` | Authenticate Docker to ECR |
| `aws ecr describe-images` / `list-images` | Images in a repository |
| `aws ecr put-image-tag-mutability` | Change mutability later |
| `aws ecr describe-image-scan-findings` | Scan results |
| `aws ecr start-image-scan` | Manual basic scan |
| `aws ecr put-registry-scanning-configuration` | Basic vs enhanced, frequency, filters |
| `aws ecr put-lifecycle-policy` / `start-lifecycle-policy-preview` | Retention rules / dry run |
| `aws ecr set-repository-policy` | Cross-account access |
| `aws ecr batch-delete-image` | Delete specific images |
| `aws ecr delete-repository --force` | Delete repository and all images |

---

## 4. Hands-on lab

**Goal:** build a hardened image, push it to an immutable, scanned, lifecycle-managed ECR repository, and publish a multi-arch version. **Cost:** ECR storage for a few hundred MB costs cents per month (check free tier eligibility). Enhanced scanning (step 9) incurs Amazon Inspector charges; skip it or revert promptly. Everything else is local.

1. Create a folder with `app.py`, `requirements.txt`, `.dockerignore` and the `Dockerfile` from section 3.1.
2. **Single-stage comparison:** write `Dockerfile.fat` using `FROM python:3.12` (not slim), `COPY . .`, `RUN pip install -r requirements.txt`, and no `USER`. Build both:
   ```bash
   docker build -t ch05-fat -f Dockerfile.fat .
   docker build -t ch05-web:dev .
   docker images | grep ch05
   ```
   Record the size difference (expect the fat image to be several times bigger).
3. Run both and compare `curl localhost:8080/` output: the fat image reports `"user": 0` (root).
4. Change one line in `app.py` and rebuild the multi-stage image. In the build output, note which steps show `CACHED`.
5. Create the repository (3.3), log in, tag and push (3.4).
6. Try to re-push the same tag and confirm it is rejected.
7. Wait for the basic scan and read the severity counts (3.5). Then build `ch05-fat`, tag it, push it, and compare its counts. The bigger base has many more findings.
8. Add the lifecycle policy, run a preview, then apply it (3.6).
9. *(Optional, costs money)* Switch to enhanced scanning for `ch05-*`, push a new tag, and after a few minutes run `aws inspector2 list-findings --filter-criteria '{"ecrImageRepositoryName":[{"comparison":"EQUALS","value":"ch05-web"}]}' --max-results 5`. Note language-package findings that basic scanning did not report. Revert to basic.
10. Build and push the multi-arch image with buildx (3.7) and inspect the manifest list. Run the arm64 variant under emulation and confirm `"arch": "aarch64"`.

## 5. Cleanup

```bash
# Revert registry scanning if you enabled enhanced (stops Inspector ECR charges)
aws ecr put-registry-scanning-configuration --scan-type BASIC --rules '[]'
# If Inspector was activated only for this lab, disable ECR scanning in it:
aws inspector2 disable --resource-types ECR

# Delete the repository and every image in it
aws ecr delete-repository --repository-name $REPO --force

# Local cleanup
docker rm -f ch05 2>/dev/null
docker buildx rm multi
docker rmi ch05-fat ch05-web:dev $(docker images --filter=reference="$REGISTRY/$REPO" -q) 2>/dev/null
docker logout $REGISTRY
```

`--force` deletes the repository even if it contains images. Only run `aws inspector2 disable` if you did not already use Inspector in this account (Chapter 11 enables it deliberately).

## 6. Common mistakes

- **Deploying `latest` or other mutable tags.** Two hosts can run different code under the same tag. Use immutable tags and deploy by commit SHA or digest.
- **Secrets in the image** (`COPY .env`, `ENV DB_PASSWORD=...`, `ARG TOKEN`). They are readable by anyone who can pull the image, even if deleted in a later layer.
- **Running as root** because the base image defaults to it.
- **Copying source before installing dependencies**, so every code change reinstalls everything.
- **No lifecycle policy.** ECR storage grows forever.
- **Lifecycle rules that expire images still in use** by a service that may restart or scale out.
- **Assuming a scan on push is enough.** New CVEs appear after push; use continuous (enhanced) scanning and act on findings.
- **Building on an Apple Silicon laptop and deploying to x86 Fargate** (or the reverse), producing `exec format error`. Set `--platform` explicitly in CI.
- **Shell-form `CMD`** (`CMD gunicorn ...`), which runs under `/bin/sh -c` so the app does not receive SIGTERM and gets killed after the stop timeout.
- **Pulling base images from Docker Hub in CI without authentication**, hitting rate limits. Use ECR Public or a pull through cache.

## 7. Review questions

1. What isolation mechanism does a container rely on, and why does that matter for multi-tenant security?
2. Why does deleting a file in a later Dockerfile layer not reduce image size?
3. What is the difference between `web:1.4.2` and `web@sha256:...`?
4. *Scenario:* A company must ensure that once a production image tag is pushed to ECR it can never point to different content, and that images are checked for newly published CVEs every day after they are pushed. What two ECR settings meet this?
5. *Scenario:* An ECR repository has 9,000 images and storage costs keep rising. Most images are untagged leftovers from CI builds. What is the most operationally efficient fix?
6. *Scenario:* A team migrates ECS services to Graviton. Tasks fail immediately with `exec format error`. What is the cause and the fix?
7. ECS tasks in private subnets with no NAT gateway cannot pull images from ECR. Which VPC endpoints are required?
8. Which ECR scanning type can detect a vulnerable version of a Python library installed with pip?

<details>
<summary>Answers</summary>

1. Linux namespaces and cgroups on a shared host kernel. A kernel vulnerability can let one container escape to the host and affect others, so untrusted tenants need stronger isolation (separate VMs or microVMs such as Fargate/Firecracker).
2. Layers are immutable and additive; the file still exists in the earlier layer and is downloaded with the image. Avoid creating it in the first place (multi-stage builds, `.dockerignore`, build secrets).
3. A tag is a mutable pointer (unless the repository is immutable); a digest is the content hash of the manifest and always identifies exactly the same image.
4. Set the repository's tag mutability to `IMMUTABLE`, and enable enhanced scanning with `CONTINUOUS_SCAN` (Amazon Inspector), which rescans images when new CVEs are published.
5. An ECR lifecycle policy that expires untagged images (for example after 1-7 days) and caps the count of tagged images. No custom scripts needed.
6. The images were built only for `linux/amd64`. Build multi-architecture images with `docker buildx build --platform linux/amd64,linux/arm64` (or build arm64 images) and push the manifest list, then set the task definition's runtime platform to ARM64.
7. Interface endpoints for `com.amazonaws.REGION.ecr.api` and `com.amazonaws.REGION.ecr.dkr`, and an S3 gateway endpoint (layers are served from S3). For awslogs, also a CloudWatch Logs endpoint.
8. Enhanced scanning (Amazon Inspector). Basic scanning covers operating system packages only.

</details>

## Key takeaways

- Containers are isolated processes on a shared kernel: fast and dense, but a weaker boundary than VMs.
- Images are content-addressed layers; order Dockerfile instructions for caching and never bake in secrets.
- Multi-stage builds, slim bases and a numeric non-root `USER` give small, safer images.
- ECR: authenticate with `get-login-password`, make tags immutable, deploy by SHA or digest, and always attach a lifecycle policy.
- Basic scanning checks OS packages once; enhanced scanning (Inspector) adds language packages and continuous rescans. Gate deployments on findings.
- `docker buildx` multi-arch manifest lists let one tag run on x86 and Graviton.

**Previous:** [Chapter 04 · CI/CD Pipelines](04-ci-cd-pipelines.md) · **Next:** [Chapter 06 · ECS and Fargate](06-ecs-and-fargate.md)
