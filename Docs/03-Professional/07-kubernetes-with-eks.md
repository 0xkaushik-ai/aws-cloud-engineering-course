# Chapter 07 · Kubernetes with EKS

> **Level:** Professional · **Time:** ~5 hours · **Prerequisites:** [Chapter 05 · Containers, Docker and ECR](05-containers-docker-and-ecr.md), [Chapter 06 · ECS and Fargate](06-ecs-and-fargate.md), [Associate 01 · Custom VPC Design](../02-Associate/01-custom-vpc-design.md), [Associate 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md)
> **Exam relevance:** DOP-C02 Domains 1 and 3 (container deployment and resilience); SCS-C02 Domain 4 (workload identity: IRSA and Pod Identity); SAA-C03 (choosing ECS vs EKS)

## Learning objectives

By the end of this chapter you can:

- Explain the core Kubernetes objects: pods, ReplicaSets, Deployments, Services, Ingress, namespaces, ConfigMaps and ServiceAccounts.
- Describe what EKS manages for you and what remains your job.
- Compare node options: managed node groups, self-managed nodes, Fargate, Karpenter and EKS Auto Mode.
- Create a cluster with `eksctl`, configure `kubeconfig` and grant access with **access entries**.
- Give pods AWS permissions with **IRSA** or **EKS Pod Identity**, and explain the difference.
- Expose apps with the AWS Load Balancer Controller, manage add-ons, and plan version upgrades.
- Estimate and control EKS cost, and tear a cluster down completely.

---

## 1. Theory

### 1.1 Kubernetes in five minutes

Kubernetes (k8s) is an open-source container orchestrator. Like ECS, it keeps a desired state running. Unlike ECS, it is a **declarative API with a reconciliation loop**: you submit YAML describing what you want, and controllers keep working until reality matches.

```
 you ── kubectl apply -f app.yaml ──► API server ──► etcd (stores desired state)
                                          │
                     ┌────────────────────┼────────────────────┐
                     ▼                    ▼                    ▼
                scheduler          controller-manager     cloud controllers
            (picks a node        (Deployment → ReplicaSet  (load balancers,
             for each pod)        → Pods; heals, scales)    volumes)
                     │
                     ▼
     Node:  kubelet ── container runtime (containerd) ── pods
            kube-proxy (Service routing)  ·  CNI plugin (pod networking)
```

| Object | What it is | ECS rough equivalent |
|---|---|---|
| **Pod** | Smallest unit: one or more containers sharing network namespace and volumes | Task |
| **ReplicaSet** | Keeps N identical pods running | (internal to a service) |
| **Deployment** | Manages ReplicaSets for rolling updates and rollbacks | Service + task definition revisions |
| **Service** | Stable virtual IP and DNS name in front of a set of pods (selected by labels) | Service Connect / Cloud Map |
| **Ingress** | HTTP routing rules from outside into Services | ALB listener rules |
| **Namespace** | Logical partition for names, quotas and RBAC | (separate clusters or services) |
| **ConfigMap / Secret** | Configuration and (base64-encoded, not encrypted by default) sensitive values | Environment / `secrets` |
| **ServiceAccount** | Identity for pods inside the cluster | Task role (once mapped to IAM) |
| **DaemonSet** | One pod per node (log agents, CNI) | Daemon scheduling strategy |
| **StatefulSet** | Pods with stable identity and storage | (no direct equivalent) |
| **HorizontalPodAutoscaler** | Scales replicas on metrics | Service auto scaling |

**Service types:**

| Type | Reachable from | On EKS |
|---|---|---|
| `ClusterIP` | Inside the cluster only | Default |
| `NodePort` | Each node's IP on a high port | Rarely used directly |
| `LoadBalancer` | Outside, via a cloud load balancer | NLB via the AWS Load Balancer Controller |
| Ingress (not a Service type) | Outside, HTTP/HTTPS | ALB via the AWS Load Balancer Controller |

Labels and selectors are the glue: a Deployment stamps pods with `app: web`; the Service selects `app: web`. Mismatched labels are the classic "Service has no endpoints" bug.

### 1.2 What EKS manages, and what you manage

**Amazon EKS** runs the Kubernetes control plane for you: API servers and etcd spread across three Availability Zones in an AWS-owned account, patched, backed up and scaled by AWS. You get an API endpoint.

```
 ┌─────────── AWS-managed account ───────────┐      ┌──────────── your VPC ─────────────┐
 │  API server x N  ·  etcd x 3 AZs          │◄────►│  ENIs for control plane traffic   │
 │  (you never see these machines)           │      │  Nodes (EC2 / Fargate)            │
 └───────────────────────────────────────────┘      │  Pods with VPC IPs (VPC CNI)      │
          ▲ public and/or private endpoint          └───────────────────────────────────┘
          │
      kubectl
```

| AWS manages | You manage |
|---|---|
| Control plane availability, etcd backups, API server scaling | Kubernetes version upgrades (you trigger them) |
| Control plane patching within a version | Nodes (unless Fargate or Auto Mode), node AMI updates |
| Integration with IAM for authentication | RBAC, access entries, pod permissions |
| | Add-ons versions, networking, ingress, observability, policies |
| | Everything you deploy |

**Cost warning.** Every EKS cluster bills a control plane fee per hour (historically about $0.10/hour, roughly $73/month), **plus** nodes, load balancers, NAT gateways and EBS volumes. Clusters on a Kubernetes version past standard support move to **extended support** at a much higher hourly rate. These figures change: **check the current EKS pricing page.** A forgotten lab cluster is one of the most common surprise bills.

**Endpoint access:** public, private, or both. Production clusters often use private-only (or public restricted to specific CIDRs) so the API is reachable only from the VPC, VPN or a bastion.

### 1.3 Networking: the VPC CNI

EKS uses the **Amazon VPC CNI** plugin by default: **every pod gets a real VPC IP address** from your subnet, the same idea as ECS `awsvpc`.

- Pods are directly routable from the VPC; ALBs can target pod IPs (`target-type: ip`).
- **IP exhaustion** is the main failure mode. Each node pre-allocates IPs from its ENIs. Mitigations: big subnets, **prefix delegation** (assign /28 prefixes to ENIs for more pods per node), or secondary CIDR ranges (for example 100.64.0.0/16) for pods.
- Max pods per node depends on instance type ENI/IP limits (much higher with prefix delegation).
- **Security groups for pods** lets you attach specific security groups to specific pods (supported on many Nitro instance types).
- **NetworkPolicy** (pod-level firewall rules in Kubernetes terms) is supported by the VPC CNI when enabled.

### 1.4 Node options

| Option | Who manages nodes | Strengths | Weaknesses |
|---|---|---|---|
| **Managed node groups** | AWS creates an ASG with EKS-optimized AMIs; you trigger updates, AWS drains nodes gracefully | Simple, well understood | You still pick instance types, sizes and update AMIs |
| **Self-managed nodes** | You build the ASG and AMI | Full control (custom AMIs, OS) | Most work |
| **Fargate** | AWS: one micro-VM per pod, selected by a Fargate profile (namespace + labels) | No nodes at all, strong isolation | No DaemonSets, no GPUs, no EBS-backed persistent volumes (EFS works), slower pod start, per-pod pricing |
| **Karpenter** | Open-source autoscaler you install; it launches right-sized EC2 instances directly (no ASG) based on pending pods | Fast, bin-packs well, mixes Spot and On-Demand, consolidates underused nodes | Another component to install and upgrade |
| **EKS Auto Mode** | AWS runs Karpenter-style compute, plus the VPC CNI, load balancer controller, EBS CSI driver and more, as managed components | Least operational work while still using EC2 | Extra management fee per instance (check current), less low-level control |

```
 Pending pod (needs 2 vCPU, 4 GiB, arm64 OK, spot OK)
        │
        ▼
 Cluster Autoscaler:  "increase ASG ng-general from 3 to 4"     (fixed instance types per group)
 Karpenter:           "launch one c7g.large Spot now"            (picks from NodePool constraints)
 Auto Mode:           same idea as Karpenter, run by AWS
```

**Karpenter concepts:** a `NodePool` declares constraints (instance families, capacity types `spot`/`on-demand`, architectures, limits, disruption/consolidation policy). An `EC2NodeClass` declares AWS details (AMI family, subnets and security groups by tag selectors, node IAM role).

**Decision guide:**

- Small team, want Kubernetes with minimum ops: **Auto Mode**.
- Want control and cost efficiency, can run one more component: **Karpenter** (plus a small managed node group to host Karpenter itself, or Fargate for it).
- Steady workloads, simple sizing: **managed node groups**.
- Tiny or isolated workloads, batch jobs: **Fargate** profiles.

### 1.5 Authentication and authorization: access entries

Two steps for any human or CI system calling the cluster:

1. **Authentication (who are you?):** `kubectl` gets a token from your AWS credentials (`aws eks get-token`); EKS maps your IAM principal to a Kubernetes identity.
2. **Authorization (what can you do?):** Kubernetes RBAC, or EKS **access policies**.

The old mechanism was the `aws-auth` ConfigMap in `kube-system`: a YAML map from IAM ARNs to Kubernetes groups. One typo could lock everyone out. The current mechanism is **access entries**, managed through the EKS API:

| Cluster authentication mode | Meaning |
|---|---|
| `CONFIG_MAP` | Only `aws-auth` (legacy) |
| `API_AND_CONFIG_MAP` | Both; use during migration |
| `API` | Only access entries (recommended for new clusters) |

An access entry links an IAM principal to the cluster; then you either associate an **EKS access policy** (for example `AmazonEKSClusterAdminPolicy`, `AmazonEKSAdminPolicy`, `AmazonEKSEditPolicy`, `AmazonEKSViewPolicy`), scoped to the cluster or to namespaces, or you assign Kubernetes groups and write your own RBAC.

**Watch out:** the IAM identity that creates a cluster gets admin access. Access entries let you see and revoke this (the creator's access is an entry you can delete), which `aws-auth` never did. Use IAM **roles**, not users, in entries; people assume the role.

### 1.6 Pod permissions: IRSA vs EKS Pod Identity

Pods must never use node instance role credentials for app permissions (every pod on the node would share them). Two ways to give a **ServiceAccount** its own IAM role:

| | **IRSA** (IAM Roles for Service Accounts) | **EKS Pod Identity** |
|---|---|---|
| Released | 2019 | 2023 |
| Mechanism | Cluster's OIDC issuer registered as an IAM identity provider; pod gets a projected web identity token; SDK calls `sts:AssumeRoleWithWebIdentity` | `eks-pod-identity-agent` add-on on each node; EKS API association (cluster + namespace + service account → role); SDK fetches credentials from the agent |
| Setup per cluster | Create an IAM OIDC provider for the cluster | Install the Pod Identity Agent add-on |
| Role trust policy | Names the specific OIDC provider and `sub` condition (`system:serviceaccount:ns:sa`); **different for every cluster** | Trusts service principal `pods.eks.amazonaws.com`; **same role reusable across clusters** |
| Mapping | Annotation `eks.amazonaws.com/role-arn` on the ServiceAccount | `aws eks create-pod-identity-association` (no annotation) |
| Session tags (ABAC) | No | Yes: cluster, namespace, service account tags |
| Works on Fargate / outside EKS | Yes; also works on self-managed Kubernetes | EKS on EC2 nodes; check current support for Fargate |
| Recommendation | Existing setups, Fargate, non-EKS | **Default for new EKS workloads** |

Pod Identity role trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

Also block pod access to the node's IMDS (IMDSv2 with hop limit 1 on nodes), so a compromised pod cannot borrow the node role.

### 1.7 AWS Load Balancer Controller

The **AWS Load Balancer Controller** watches Ingress and Service objects and creates AWS load balancers:

- `Ingress` with `ingressClassName: alb` → an **ALB** with listener rules per host/path.
- `Service` of type `LoadBalancer` (with `loadBalancerClass: service.k8s.aws/nlb` or the NLB annotations) → an **NLB**.
- **Target type `ip`** sends traffic straight to pod IPs; `instance` goes via NodePorts.
- **IngressGroup** (`alb.ingress.kubernetes.io/group.name`) shares one ALB across many Ingresses, saving money.
- It needs IAM permissions (via Pod Identity or IRSA) and subnet tags so it knows where to place load balancers: `kubernetes.io/role/elb=1` on public subnets, `kubernetes.io/role/internal-elb=1` on private subnets.

Without it, a `type: LoadBalancer` Service falls back to the legacy in-tree controller (Classic Load Balancer or basic NLB). In Auto Mode the load balancing capability is built in.

**Danger:** load balancers created by the controller are **not** part of your eksctl/Terraform state. If you delete the cluster before deleting those Ingresses and Services, the ALBs and NLBs are orphaned and keep billing.

### 1.8 Add-ons

EKS **add-ons** are AWS-packaged, versioned cluster components you manage through the EKS API:

| Add-on | Purpose |
|---|---|
| `vpc-cni` | Pod networking |
| `coredns` | In-cluster DNS |
| `kube-proxy` | Service routing on nodes |
| `aws-ebs-csi-driver` | EBS persistent volumes (needs IAM permissions) |
| `aws-efs-csi-driver` | EFS shared volumes |
| `eks-pod-identity-agent` | Pod Identity credentials |
| `amazon-cloudwatch-observability` | Container Insights and logs |

Add-on versions must be compatible with the cluster's Kubernetes version; list them with `aws eks describe-addon-versions`. When updating, `--resolve-conflicts` decides what happens if someone edited the add-on's resources by hand (`OVERWRITE`, `PRESERVE`, `NONE`).

### 1.9 Upgrades

Kubernetes releases a minor version roughly three times a year. EKS supports each for a period of **standard support** (about 14 months) followed by **extended support** (about 12 more months, at a higher price). After that, AWS upgrades the control plane automatically. Check current dates for your version.

Upgrade order:

```
 1. Read the release notes: removed APIs (check manifests and Helm charts)
 2. Upgrade control plane:  one minor version at a time (1.31 → 1.32, never 1.30 → 1.32)
 3. Upgrade add-ons:        vpc-cni, coredns, kube-proxy, others to compatible versions
 4. Upgrade nodes:          managed node groups (rolling), Karpenter drift, or Auto Mode does it
 5. Verify, then repeat for the next version
```

- Control plane upgrades cannot be rolled back. Test on a non-production cluster first.
- Nodes may lag the control plane by a few minor versions (check the current skew policy), but not run ahead of it.
- **EKS upgrade insights** flags deprecated API usage before you upgrade.
- **PodDisruptionBudgets** keep enough replicas running while nodes drain; a PDB that allows zero disruptions blocks node upgrades.
- Many teams prefer **blue/green clusters** for major changes: build a new cluster, shift traffic, delete the old one.

### 1.10 When NOT to use EKS

- One team, a handful of services, no Kubernetes experience: ECS on Fargate does the job with far less to learn and run.
- Event-driven glue code: Lambda.
- You cannot staff ongoing upgrades every few months: an unmaintained cluster drifts into extended support costs and security risk.

Choose EKS when you need Kubernetes itself: its ecosystem (operators, Helm, service meshes, GitOps with Argo CD or Flux), portability, or an existing platform team and skills.

---

## 2. Real-world scenario

### "Trailhead Analytics" consolidates three clusters

**The company:** Trailhead sells a data analytics product. A platform team of 5 runs Kubernetes for 60 engineers. They had three self-managed clusters (built with kops) on EC2: dev, staging, prod.

**The problems:**

- Control plane nodes and etcd backups were managed by hand; an etcd disk filled up in staging and took the cluster down for 6 hours.
- Clusters were 4 minor versions behind; upgrades were "next quarter" for a year.
- Pods used node instance roles. The node role in prod had read access to every S3 bucket, including customer exports.
- Nodes were fixed ASGs of `m5.2xlarge`, averaging 22% utilization. EC2 spend was about $31,000/month.
- Developer access was via a shared kubeconfig with a static admin certificate.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| Self-managed control plane | Migrated to EKS, blue/green per environment with traffic shifted at DNS | EKS control plane |
| Version drift | Quarterly upgrade runbook; upgrade insights checked in CI; add-ons via EKS API | Upgrades, add-ons |
| Node roles with broad S3 access | One IAM role per service via **Pod Identity**; node role keeps only node-level permissions; IMDS hop limit 1 | Pod Identity |
| 22% utilization | **Karpenter** with NodePools allowing many instance families, Graviton and Spot for stateless workloads, consolidation enabled | Karpenter |
| Shared admin certificate | Authentication mode `API`; access entries for SSO roles: `platform-admin` (cluster admin), `developer` (edit in their namespaces), `readonly` | Access entries |
| One load balancer per service | AWS Load Balancer Controller with IngressGroups; 3 ALBs instead of 27 | Load Balancer Controller |

**Outcome:** EC2 spend dropped to about $17,500/month (Karpenter consolidation, Graviton and 55% Spot for stateless pods), more than covering the three control plane fees. Clusters are now within one minor version of the latest supported. A security review confirmed that a compromise of the `reporting` pod could read only the `reporting-exports` bucket.

**Lesson:** EKS removes the control plane burden, not the platform burden. The real wins came from workload identity, right-sized compute, a disciplined upgrade cadence and API-based access control.

---

## 3. Commands

Region `us-east-1`. You need: AWS CLI v2, `kubectl` (within one minor version of the cluster), `eksctl` and, for the controller, `helm`. Replace `123456789012` with your account ID.

### 3.1 Create a cluster with eksctl

Save as `cluster.yaml`:

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: lab-eks
  region: us-east-1
  version: "1.33"          # pick a version currently in standard support
accessConfig:
  authenticationMode: API
addons:
  - name: vpc-cni
  - name: coredns
  - name: kube-proxy
  - name: eks-pod-identity-agent
managedNodeGroups:
  - name: ng-general
    instanceType: t3.medium
    desiredCapacity: 2
    minSize: 1
    maxSize: 3
    volumeSize: 20
```

```bash
eksctl create cluster -f cluster.yaml
```

- eksctl creates CloudFormation stacks: a new VPC (public and private subnets across AZs, **with a NAT gateway**), the control plane, the add-ons and the managed node group. It takes about 15-20 minutes.
- `authenticationMode: API`: access entries only, no `aws-auth`.
- `version`: check `aws eks describe-cluster-versions` or the docs for currently supported versions; the value above is an example.

Alternatives: `eksctl create cluster --name lab-eks --region us-east-1 --enable-auto-mode` creates an Auto Mode cluster; `eksctl create cluster --name lab-eks --fargate` creates one with a Fargate profile for the default and kube-system namespaces.

### 3.2 kubeconfig and inspection

```bash
aws eks update-kubeconfig --region us-east-1 --name lab-eks
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A

aws eks describe-cluster --name lab-eks \
  --query "cluster.{status:status,version:version,endpoint:endpoint,auth:accessConfig.authenticationMode}"
aws eks list-nodegroups --cluster-name lab-eks
```

- `update-kubeconfig`: adds a cluster, user and context to `~/.kube/config`. The user entry runs `aws eks get-token`, so whatever AWS credentials are active decide who you are. Add `--alias` for a friendly context name, `--role-arn` to assume a role for cluster access.
- `get pods -A`: all namespaces; you should see `aws-node` (VPC CNI), `coredns`, `kube-proxy` and `eks-pod-identity-agent`.

### 3.3 Access entries

```bash
aws eks list-access-entries --cluster-name lab-eks

aws eks create-access-entry --cluster-name lab-eks \
  --principal-arn arn:aws:iam::123456789012:role/DevTeamRole

aws eks associate-access-policy --cluster-name lab-eks \
  --principal-arn arn:aws:iam::123456789012:role/DevTeamRole \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy \
  --access-scope type=namespace,namespaces=team-a

aws eks list-associated-access-policies --cluster-name lab-eks \
  --principal-arn arn:aws:iam::123456789012:role/DevTeamRole
```

- `create-access-entry`: lets the role authenticate. Without a policy or Kubernetes groups it can authenticate but do nothing.
- `--access-scope type=namespace,namespaces=team-a`: edit rights only in `team-a`. Use `type=cluster` for cluster-wide scope.
- Revoke with `aws eks delete-access-entry`.

### 3.4 Deploy an app

Save as `web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: { app: web }
spec:
  replicas: 2
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: web
          image: public.ecr.aws/nginx/nginx:latest
          ports: [{ containerPort: 80 }]
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 256Mi }
          readinessProbe:
            httpGet: { path: /, port: 80 }
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: { app: web }
  ports: [{ port: 80, targetPort: 80 }]
  type: ClusterIP
```

```bash
kubectl apply -f web.yaml
kubectl rollout status deployment/web
kubectl get deploy,rs,pods,svc -l app=web
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl port-forward svc/web 8080:80
```

- `resources.requests`: what the scheduler (and Karpenter) reserves; without them, bin-packing and autoscaling make poor decisions.
- `readinessProbe`: a pod receives Service traffic only when ready.
- `port-forward`: test the Service from your laptop at `http://localhost:8080` without creating a load balancer.

Roll out and roll back:

```bash
kubectl set image deployment/web web=public.ecr.aws/nginx/nginx:1.27
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl scale deployment/web --replicas=4
```

### 3.5 Pod Identity

```bash
aws iam create-role --role-name lab-eks-s3-reader \
  --assume-role-policy-document file://pod-identity-trust.json   # JSON from section 1.6
aws iam attach-role-policy --role-name lab-eks-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

kubectl create serviceaccount s3-reader

aws eks create-pod-identity-association --cluster-name lab-eks \
  --namespace default --service-account s3-reader \
  --role-arn arn:aws:iam::123456789012:role/lab-eks-s3-reader

aws eks list-pod-identity-associations --cluster-name lab-eks
```

- `AmazonS3ReadOnlyAccess` is broad: fine for a lab, never for production.
- Pods using `serviceAccountName: s3-reader` that start **after** the association get the role's credentials.

For comparison, IRSA with eksctl:

```bash
eksctl utils associate-iam-oidc-provider --cluster lab-eks --approve
eksctl create iamserviceaccount --cluster lab-eks --namespace default \
  --name s3-reader-irsa --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
  --approve
```

### 3.6 AWS Load Balancer Controller (outline)

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=lab-eks \
  --set serviceAccount.create=true \
  --set serviceAccount.name=aws-load-balancer-controller
```

Before installing, create an IAM role with the controller's IAM policy (published in the controller's GitHub repository for each release; download the version matching your chart) and associate it with `kube-system/aws-load-balancer-controller` via Pod Identity. An Ingress then looks like:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: web, port: { number: 80 } }
```

### 3.7 Add-ons and upgrades

```bash
aws eks list-addons --cluster-name lab-eks
aws eks describe-addon-versions --addon-name vpc-cni --kubernetes-version 1.33 \
  --query "addons[0].addonVersions[0:3].addonVersion"
aws eks update-addon --cluster-name lab-eks --addon-name vpc-cni \
  --addon-version <version> --resolve-conflicts PRESERVE

aws eks list-insights --cluster-name lab-eks
aws eks update-cluster-version --name lab-eks --kubernetes-version 1.34
aws eks describe-update --name lab-eks --update-id <update-id>
eksctl upgrade nodegroup --cluster lab-eks --name ng-general --kubernetes-version 1.34
```

- `list-insights`: upgrade readiness findings such as deprecated API usage.
- `update-cluster-version`: control plane only, one minor version at a time; returns an update ID to track.
- Version numbers above are examples. Do **not** upgrade during the lab unless you want to practice; it takes time.

### 3.8 Command reference

| Command | Purpose |
|---|---|
| `eksctl create cluster -f cluster.yaml` | Create VPC, cluster, add-ons and nodes |
| `eksctl delete cluster --name ... --wait` | Delete everything eksctl created |
| `aws eks update-kubeconfig` | Configure `kubectl` for a cluster |
| `aws eks describe-cluster` / `list-clusters` | Inspect clusters |
| `aws eks create-access-entry` / `associate-access-policy` | Grant IAM principals cluster access |
| `aws eks create-pod-identity-association` | Map a ServiceAccount to an IAM role |
| `eksctl utils associate-iam-oidc-provider` | Enable IRSA |
| `aws eks create-addon` / `update-addon` / `describe-addon-versions` | Manage add-ons |
| `aws eks update-cluster-version` / `list-insights` | Upgrade the control plane |
| `kubectl apply` / `get` / `describe` / `logs` / `rollout` | Day-to-day Kubernetes work |

---

## 4. Hands-on lab

**Goal:** create an EKS cluster, deploy an app, grant a pod S3 read access through Pod Identity, and delete everything.

**Cost warning:** this lab costs real money every hour it runs: the control plane fee, two `t3.medium` nodes, a **NAT gateway** and EBS volumes. Expect a few dollars for a 3-hour session (check current prices). Do the whole lab in one sitting and run the cleanup.

1. Install `kubectl`, `eksctl` and `helm`. Confirm with `kubectl version --client`, `eksctl version`.
2. Create the cluster (3.1) and configure kubeconfig (3.2). Confirm 2 nodes are `Ready`.
3. Run `aws eks list-access-entries --cluster-name lab-eks`. Identify the entry for your own identity: this is the creator's admin access.
4. Deploy `web.yaml` (3.4). Port-forward and load `http://localhost:8080`.
5. Delete one pod with `kubectl delete pod <name>` and immediately run `kubectl get pods -w`. Watch the ReplicaSet replace it.
6. Do a rolling update with `kubectl set image` and then `kubectl rollout undo`. Note the ReplicaSets with `kubectl get rs`.
7. Set up Pod Identity (3.5). Then run a test pod:

   ```bash
   kubectl run awscli --rm -it --restart=Never \
     --image=public.ecr.aws/aws-cli/aws-cli:latest \
     --overrides='{"spec":{"serviceAccountName":"s3-reader"}}' \
     -- sts get-caller-identity
   ```

   The ARN should show the assumed role `lab-eks-s3-reader`. Repeat without the override: it shows the **node** role instead (or fails to find credentials, if IMDS is blocked for pods), which is exactly what you want to stop apps relying on.
8. *(Optional, extra cost)* Install the Load Balancer Controller (3.6), apply the Ingress, and open the ALB DNS name from `kubectl get ingress web`. Delete the Ingress before cleanup.

## 5. Cleanup

Delete anything that created AWS resources **outside** eksctl's stacks first, or they will be orphaned and keep billing.

```bash
kubectl delete ingress --all -A          # removes ALBs created by the controller
kubectl get svc -A | grep LoadBalancer   # delete any LoadBalancer Services
kubectl delete -f web.yaml

aws eks delete-pod-identity-association --cluster-name lab-eks \
  --association-id $(aws eks list-pod-identity-associations --cluster-name lab-eks \
  --query "associations[0].associationId" --output text)

eksctl delete cluster --name lab-eks --region us-east-1 --wait

aws iam detach-role-policy --role-name lab-eks-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name lab-eks-s3-reader
```

Then verify nothing is left:

```bash
aws eks list-clusters
aws cloudformation list-stacks --stack-status-filter DELETE_FAILED \
  --query "StackSummaries[?contains(StackName,'lab-eks')].StackName"
aws ec2 describe-nat-gateways --filter Name=state,Values=available --query "NatGateways[].NatGatewayId"
aws elbv2 describe-load-balancers --query "LoadBalancers[].LoadBalancerName"
aws ec2 describe-volumes --filters Name=status,Values=available --query "Volumes[].VolumeId"
```

If you created the IRSA service account, `eksctl delete cluster` removes its stack too. If a stack is in `DELETE_FAILED`, it is usually a leftover load balancer or ENI blocking VPC deletion: delete it and retry `eksctl delete cluster`.

## 6. Common mistakes

- **Leaving a cluster running.** The control plane, nodes and NAT gateway bill every hour, used or not.
- **Deleting the cluster before Ingresses and LoadBalancer Services.** Orphaned ALBs/NLBs keep billing.
- **Relying on node roles for app permissions.** Every pod on the node gets them. Use Pod Identity or IRSA, and restrict IMDS.
- **Editing `aws-auth` by hand on a production cluster.** One mistake locks out everyone. Use access entries.
- **Skipping upgrades.** Falling into extended support raises cost; falling out of it forces an upgrade on AWS's schedule.
- **Jumping two versions at once** or upgrading nodes before the control plane.
- **No resource requests.** The scheduler overpacks nodes, autoscalers misjudge capacity, and pods are OOM-killed.
- **Small subnets with the VPC CNI.** Pods stay `Pending` with IP allocation errors.
- **Treating Kubernetes Secrets as encrypted.** They are base64-encoded. Enable envelope encryption with KMS on the cluster and prefer external secret stores (Chapter 09).
- **Choosing EKS for a two-service app with no Kubernetes skills.** ECS would be cheaper and simpler.

## 7. Review questions

1. What is the relationship between a Deployment, a ReplicaSet and a Pod?
2. What does EKS manage, and what remains your responsibility?
3. Compare IRSA and EKS Pod Identity in three points.
4. *Scenario:* An engineer who created a production cluster has left the company. The cluster uses authentication mode `API_AND_CONFIG_MAP`. How do you audit and remove their access, and what should you change long-term?
5. *Scenario:* A cluster's pods are stuck in `Pending`. `kubectl describe pod` shows "failed to assign an IP address to container". What is happening and what are two fixes?
6. *Scenario:* A company runs a 40-service platform on EKS with fixed managed node groups at 25% average utilization. Many services are stateless and tolerate restarts. What would you change?
7. List the steps, in order, to upgrade an EKS cluster from 1.32 to 1.34.
8. Why must you delete Ingress objects before deleting the cluster?

<details>
<summary>Answers</summary>

1. A Deployment manages ReplicaSets (one per pod template version, enabling rollouts and rollbacks); each ReplicaSet keeps N identical Pods running.
2. EKS manages the control plane (API servers, etcd, availability across AZs, patching within a version). You manage version upgrades, nodes (unless Fargate or Auto Mode), add-ons, networking choices, access control, workload identity and your workloads.
3. IRSA uses a per-cluster OIDC provider and `AssumeRoleWithWebIdentity`, with a trust policy tied to that cluster; Pod Identity uses an agent add-on and EKS API associations with a trust policy on `pods.eks.amazonaws.com` reusable across clusters. Pod Identity needs no ServiceAccount annotation and supports session tags for ABAC; IRSA also works on Fargate and non-EKS Kubernetes.
4. Run `aws eks list-access-entries` and check the `aws-auth` ConfigMap for their IAM principal; delete the access entry (`delete-access-entry`) and remove any `aws-auth` mapping. Long-term: switch to mode `API`, grant access only to IAM roles assumed via SSO (not individual users), and manage entries in IaC.
5. The VPC CNI cannot get IPs: the subnets are exhausted or the node's ENI/IP limit is reached. Fixes: enable prefix delegation, add a secondary CIDR for pods (custom networking), use larger subnets, or use instance types with more ENIs.
6. Replace fixed node groups with Karpenter (or Auto Mode): flexible instance types, Graviton, Spot for stateless workloads, consolidation enabled; set accurate resource requests; add PodDisruptionBudgets so consolidation is safe.
7. Check upgrade insights and release notes for removed APIs; upgrade control plane to 1.33; update add-ons; upgrade nodes to 1.33; verify; then repeat for 1.34. Test on a non-production cluster first.
8. The AWS Load Balancer Controller creates ALBs and NLBs outside eksctl/CloudFormation/Terraform state. Only the controller deletes them, and it can only do so while the cluster is running. Otherwise they are orphaned, keep billing and can block VPC deletion.

</details>

## Key takeaways

- Kubernetes is a declarative API with reconciliation loops; EKS runs its control plane for you, for an hourly fee per cluster (check current price).
- Pods get VPC IPs through the VPC CNI: plan subnet size and consider prefix delegation.
- For nodes: Auto Mode for least ops, Karpenter for control and efficiency, managed node groups for simplicity, Fargate for isolated pods.
- Use **access entries** (mode `API`) for human access and **Pod Identity** (or IRSA) for workload access. Never rely on node roles.
- Upgrade one minor version at a time, regularly, and delete load balancers before clusters.

**Previous:** [Chapter 06 · ECS and Fargate](06-ecs-and-fargate.md)

**Next:** [Chapter 08 · Serverless Architecture and Step Functions](08-serverless-and-step-functions.md)
