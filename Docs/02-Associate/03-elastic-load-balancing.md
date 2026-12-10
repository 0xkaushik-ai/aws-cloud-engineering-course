# Chapter 03 · Elastic Load Balancing

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Chapter 01 · Custom VPC Design](01-custom-vpc-design.md), [Foundation 07 · EC2 Fundamentals](../01-Foundation/07-ec2-fundamentals.md), [Foundation 08 · Connecting to and Managing EC2](../01-Foundation/08-connecting-and-managing-ec2.md), [Foundation 12 · VPC Basics, Security Groups and NACLs](../01-Foundation/12-vpc-security-groups-and-nacls.md)
> **Exam relevance:** SAA-C03 Domain 2 (Resilient Architectures) and Domain 3 (High-Performing Architectures); SOA-C02 Domain 2 (Reliability and Business Continuity) and Domain 5 (Networking); DVA-C02 Domain 4 (Troubleshooting)

## Learning objectives

By the end of this chapter you can:

- Choose between an Application, Network and Gateway Load Balancer for a given workload, and explain why.
- Explain listeners, rules, target groups and targets, and how a request flows through them.
- Configure health checks that detect real failures without flapping.
- Route requests by path and host name to different target groups on one ALB.
- Terminate TLS on a load balancer with a free ACM certificate and redirect HTTP to HTTPS.
- Decide when to use session stickiness, and what it costs you.
- Explain cross-zone load balancing and deregistration delay (connection draining) and set them correctly.
- Build an ALB with two target groups from the CLI.

---

## 1. Theory

One server is a single point of failure. Two servers need something in front of them that spreads requests, notices when one is sick and stops sending it traffic. That is a load balancer. **Elastic Load Balancing (ELB)** is AWS's managed family of load balancers: you never patch them, they scale with traffic, and they run in every AZ you enable.

### 1.1 Where a load balancer sits

```
                    Clients
                       │  DNS: my-alb-123.us-east-1.elb.amazonaws.com
                       ▼
 ┌──────────────── VPC ─────────────────────────────────────────────┐
 │   Public subnet 1a              Public subnet 1b                  │
 │   ┌──────────────┐              ┌──────────────┐                  │
 │   │ ALB node     │              │ ALB node     │   ← one or more  │
 │   └──────┬───────┘              └──────┬───────┘     nodes per AZ │
 │          │  listener :443 → rules → target group                   │
 │   Private subnet 1a             Private subnet 1b                 │
 │   ┌──────────────┐              ┌──────────────┐                  │
 │   │ web-1 :80    │              │ web-2 :80    │   ← targets      │
 │   └──────────────┘              └──────────────┘                  │
 └───────────────────────────────────────────────────────────────────┘
```

- An **internet-facing** load balancer has nodes in public subnets and a public DNS name. An **internal** one has nodes with private IPs only, for traffic between tiers.
- The load balancer's DNS name resolves to the IPs of its nodes in each enabled AZ. **Always use the DNS name, never the IPs** (ALB node IPs change as it scales).
- Targets can sit in private subnets. Only the load balancer needs to be reachable from clients.

### 1.2 The ELB family

| | Application Load Balancer (ALB) | Network Load Balancer (NLB) | Gateway Load Balancer (GWLB) | Classic (CLB) |
|---|---|---|---|---|
| OSI layer | 7 (HTTP/HTTPS, gRPC, WebSocket) | 4 (TCP, UDP, TLS) | 3 (IP packets, GENEVE) | 4/7, legacy |
| Routing on | Path, host, headers, method, query string, source IP | Port and protocol | All traffic to appliances | Basic |
| Target types | Instance, IP, **Lambda** | Instance, IP, ALB | Instance, IP | Instance |
| Static IPs | No (use Global Accelerator or an NLB in front) | **Yes, one per AZ; can be Elastic IPs** | No | No |
| Client source IP seen by target | In `X-Forwarded-For` header | Preserved (instance targets), or via Proxy Protocol v2 | Preserved (transparent) | `X-Forwarded-For` |
| Security groups | Yes | Yes (must be chosen at creation) | No | Yes |
| TLS termination | Yes, with SNI | Yes (TLS listener) or pass-through (TCP) | No | Yes |
| Latency / scale | Milliseconds; scales automatically | Ultra-low; millions of requests per second; handles sudden spikes | Appliance-bound | Legacy |
| Cross-zone default | On | Off | Off | Varies |
| Typical use | Web apps, APIs, microservices, containers | Non-HTTP protocols, gaming, IoT, static IP needs, PrivateLink services | Firewalls, IDS/IPS, deep packet inspection fleets | Don't use for new work |

**Decision shortcut:**

1. Is it HTTP or HTTPS and do you want content-based routing? **ALB.**
2. Do you need TCP/UDP, a static IP, extreme throughput, or a PrivateLink endpoint service? **NLB.**
3. Do you need to send all traffic through a fleet of third-party virtual appliances? **GWLB.**

A common combination: **NLB in front of an ALB** (the ALB is an NLB target type) when you need static IPs and layer-7 routing together.

### 1.3 Listeners, rules, target groups and targets

```
 Load balancer
   └── Listener  (protocol + port, e.g. HTTPS:443, with certificate)
         ├── Rule priority 10:  IF host = api.example.com      THEN forward → tg-api
         ├── Rule priority 20:  IF path = /images/*           THEN forward → tg-static
         ├── Rule priority 30:  IF header X-Canary = true     THEN forward → tg-v2
         └── Default rule:                                    THEN forward → tg-web
                                                                     │
                                           Target group tg-web  ◄────┘
                                             protocol HTTP, port 80, health check /health
                                             targets: i-aaa (1a), i-bbb (1b)
```

- **Listener:** a process that accepts connections on a protocol and port. An ALB typically has HTTP:80 (redirecting) and HTTPS:443.
- **Rules (ALB only):** evaluated in **priority order, lowest number first**; the first match wins. Each listener has a **default rule** that runs when nothing else matches.
- **Actions:** `forward` (to one target group, or weighted across several), `redirect` (e.g. HTTP to HTTPS, old host to new), `fixed-response` (maintenance page, 404), and `authenticate-oidc` / `authenticate-cognito` (log users in before forwarding).
- **Target group:** a set of targets plus a protocol, port and health check. One target group can be used by several listeners or load balancers; an Auto Scaling group registers its instances into a target group automatically (chapter 04).
- **Targets:** instances, IP addresses (including on-premises IPs reachable over VPN/Direct Connect, and container tasks), Lambda functions (ALB), or an ALB (NLB).

**Weighted forwarding** sends a percentage of traffic to each of several target groups: 90% to `tg-blue`, 10% to `tg-green`. That is how you do canary releases with nothing but an ALB (Professional chapter 15).

### 1.4 Routing conditions on an ALB

| Condition | Example | Typical use |
|---|---|---|
| `host-header` | `api.example.com`, `*.example.com` | Many sites or services on one ALB |
| `path-pattern` | `/api/*`, `/images/*.png` | Microservices behind one domain |
| `http-header` | `User-Agent` contains `Mobile` | Device-specific backends, canary headers |
| `http-request-method` | `POST` | Send writes to a different fleet |
| `query-string` | `version=2` | Feature flags |
| `source-ip` | `203.0.113.0/24` | Office-only admin paths |

A rule can combine several conditions (all must match). Path patterns are case-sensitive and match the path only, not the query string. Each listener allows a limited number of rules and conditions; check the current quotas.

### 1.5 Health checks

The load balancer probes every registered target on a schedule. A target moves between states:

```
 initial ──► healthy ◄──────────────► unhealthy
               │   (N successes / M failures in a row)
               ▼
           draining  (after deregistration, for the deregistration delay)
```

| Setting | Meaning | ALB default (check current) | Tuning advice |
|---|---|---|---|
| Protocol / port | How and where to probe | Same as target group (`traffic-port`) | Use the real serving port |
| Path | URL to request (HTTP/HTTPS) | `/` | Use a dedicated `/health` that checks the app's dependencies lightly |
| Interval | Seconds between checks | 30 | 10-15 for faster detection |
| Timeout | Seconds to wait for a response | 5 | Less than the interval |
| Healthy threshold | Consecutive successes to become healthy | 5 | 2-3 so new instances join quickly |
| Unhealthy threshold | Consecutive failures to become unhealthy | 2 | 2-3 |
| Matcher | Success codes | `200` | `200-299` if your health endpoint may redirect or return 204 |

Time to detect a dead target is roughly `interval × unhealthy threshold`: 30 s × 2 = 60 s by default, 10 s × 2 = 20 s when tuned.

**What should `/health` check?** Enough to prove the instance can serve (the process is up, it can reach its config). Be careful about checking shared dependencies such as the database: if the database blips, **every** target fails at once. When all targets in a group are unhealthy, the ALB **fails open** and routes to all of them anyway, which is better than serving nothing, but your alarms will be confusing. A good pattern is a shallow `/health` for the load balancer and a deeper `/ready` for your monitoring.

**Common health check failure reasons** (shown by `describe-target-health`): `Target.Timeout` (security group doesn't allow the load balancer), `Target.ResponseCodeMismatch` (app returns 301 or 404 on the health path), `Target.FailedHealthChecks` (app not listening), `Elb.InitialHealthChecking` (just registered).

### 1.6 TLS termination with ACM

Clients connect over HTTPS to the load balancer, which decrypts (terminates) TLS, applies routing rules on the decrypted HTTP, and forwards to targets over HTTP or a new HTTPS connection.

```
 Client ══TLS══► ALB (cert from ACM) ──HTTP or TLS──► target
                  │
                  └─ needs decrypted traffic to read paths and headers
```

- **AWS Certificate Manager (ACM)** issues public certificates **at no charge** for use with integrated services (ELB, CloudFront, API Gateway) and **renews them automatically**, as long as validation still works.
- **DNS validation** (a CNAME record in your zone) is preferred over email: renewal is automatic as long as the record stays. With Route 53 (chapter 05) the console can create the record for you.
- **The certificate must be in the same region as the load balancer.** (CloudFront is the exception: it needs certificates in us-east-1; chapter 10.)
- **SNI:** one HTTPS listener can hold several certificates; the ALB picks the right one from the hostname the client sends. One ALB can serve dozens of domains.
- **Security policy:** chooses allowed TLS versions and ciphers. Use a current TLS 1.3-capable policy such as `ELBSecurityPolicy-TLS13-1-2-2021-06`; check the documentation for the latest recommended name.
- **HTTP to HTTPS:** an HTTP:80 listener whose default action is a `redirect` to HTTPS:443 with status `HTTP_301`.
- **End-to-end encryption:** if compliance requires encryption to the target, use an HTTPS target group. Targets can use self-signed certificates; the ALB doesn't validate them.
- **NLB:** a TLS listener terminates TLS at the NLB; a TCP listener on 443 passes encrypted traffic straight through to targets, which then hold the certificate.
- ALBs also support **mutual TLS** (client certificates) when clients must authenticate with certificates.

### 1.7 Session stickiness

By default an ALB spreads each request independently. Some applications keep session state in server memory (a shopping cart in a PHP session, say), so a user's requests must keep hitting the same target. **Stickiness** does that with a cookie.

| Type | Cookie | Duration | Notes |
|---|---|---|---|
| Duration-based (`lb_cookie`) | `AWSALB` set by the load balancer | 1 second to 7 days | No app changes |
| Application-based (`app_cookie`) | Your app's cookie name; ALB adds `AWSALBAPP` | You control it | Stickiness follows your app's session lifetime |
| NLB | Source IP | n/a | Clients behind one NAT all land on one target |

**Why stickiness is usually a smell:** it causes uneven load (a few heavy users pinned to one instance), it breaks when the instance is replaced (session lost anyway), and it fights scale-in. The better fix is to make servers stateless and store sessions in ElastiCache or DynamoDB (chapters 07 and 08). Use stickiness as a bridge while migrating a legacy app.

### 1.8 Cross-zone load balancing

Each load balancer node only knows about targets through the load balancer's routing. With cross-zone **off**, each node sends traffic only to targets in its own AZ. Clients are spread roughly evenly across nodes by DNS, so uneven target counts cause uneven load:

```
 Cross-zone OFF                                Cross-zone ON
 DNS: 50% → node 1a, 50% → node 1b             DNS: 50% → node 1a, 50% → node 1b
 1a: 2 targets → each gets 25%                 all 6 targets → each gets ~16.7%
 1b: 4 targets → each gets 12.5%
```

| | ALB | NLB | GWLB |
|---|---|---|---|
| Default | **On** (can be turned off per target group) | **Off** | **Off** |
| Inter-AZ data charge when on | None | **Yes**, normal inter-AZ rates | Yes |

For NLB, turning cross-zone on evens out load but adds inter-AZ transfer cost and cross-AZ latency. If you keep it off, keep target counts balanced per AZ (Auto Scaling does this by default).

### 1.9 Deregistration delay (connection draining) and slow start

When a target is deregistered (scale-in, deployment, manual removal), the load balancer stops sending it **new** requests but lets **in-flight** requests finish for up to the **deregistration delay**, then closes remaining connections.

- Default **300 seconds** (check current). That's why scale-in and deployments can feel slow.
- Set it just above your longest normal request: 30 seconds for a typical API; longer for file uploads or long polling.
- **Slow start mode** (ALB): a newly healthy target receives a linearly increasing share of traffic over 30 to 900 seconds, giving caches and JIT compilers time to warm up.

Other attributes worth knowing: **idle timeout** (ALB, default 60 seconds; raise it for long-running requests or WebSocket idle periods), **access logs** to S3 (off by default; enable for production), **deletion protection**, and **HTTP desync mitigation mode**.

### 1.10 Gateway Load Balancer in one paragraph

A GWLB lets you insert a fleet of third-party appliances (firewalls, IDS) transparently into traffic paths. It listens for all IP traffic, encapsulates packets in **GENEVE on port 6081**, and sends them to appliance targets, keeping flows sticky so the same appliance sees both directions. Consumers send traffic to a **Gateway Load Balancer endpoint** by pointing route table entries at it. You'll meet it again with Network Firewall in Professional chapter 12.

### 1.11 Pricing model

ELB charges **per hour** the load balancer exists, plus a usage dimension: **LCUs** (Load Balancer Capacity Units) for ALB, **NLCUs** for NLB, **GLCUs** for GWLB. An LCU is measured on the highest of new connections, active connections, processed bytes and (ALB) rule evaluations. An idle ALB still costs its hourly rate (on the order of $16-20 a month; check current pricing). Delete lab load balancers promptly.

---

## 2. Real-world scenario

### "Brightwater Learning" consolidates eight load balancers

**The company:** Brightwater Learning runs an online course platform with four services: the web front end, the course API, the video-token service and an admin console. Each service had its own Classic Load Balancer, in two environments: eight load balancers.

**The problems:**

- Eight load balancers' hourly fees, plus eight separate certificates bought from a commercial CA and renewed by hand. One expired last year and took the admin console offline for a morning.
- The CLBs' health checks were TCP-only, so an app returning HTTP 500 stayed "healthy" and kept receiving traffic.
- Logged-in users were randomly logged out during deployments, because sessions lived in server memory and stickiness was on with a short cookie.
- Deployments took 6 minutes per instance, mostly waiting for the default 300-second connection draining, although no request took longer than 10 seconds.
- A partner integration needed to allow-list Brightwater's API by fixed IP address.

**The solution:**

| Problem | Decision |
|---|---|
| Eight load balancers | One ALB per environment, with host rules: `www.`, `api.`, `admin.` → separate target groups; `video-token` on `/token/*` |
| Manual certificates | ACM certificates with DNS validation, one SAN certificate per environment, auto-renewed |
| HTTP 500 counted as healthy | HTTP health checks on `/health` with matcher `200`, interval 10 s, unhealthy threshold 2 |
| Lost sessions | Sessions moved to ElastiCache; stickiness turned off |
| Slow deployments | Deregistration delay 30 s, slow start 60 s on the API target group |
| Admin console exposed | Rule with `source-ip` condition for the office range plus `authenticate-oidc` with the company IdP; everything else gets a `fixed-response` 403 |
| Partner needs static IPs | An NLB with two Elastic IPs in front of the ALB, for the partner-facing hostname only |

**Outcome:** load balancer count fell from 8 to 3 (two ALBs and one NLB). Certificate renewals stopped being anyone's job. Deployments finished in under 2 minutes per batch. A bad release that returned 500s was taken out of rotation in about 20 seconds instead of staying live.

**Lesson:** one ALB with good rules and real HTTP health checks replaces a pile of load balancers, and most "sticky session" problems are really "state on the server" problems.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

These commands use the default VPC for simplicity (two public subnets in different AZs). In production, the ALB goes in public subnets and the targets in private subnets of a custom VPC (chapter 01).

### 3.1 Prepare the network pieces

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query "Vpcs[0].VpcId" --output text)

SUBNET_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
  Name=availability-zone,Values=us-east-1a --query "Subnets[0].SubnetId" --output text)
SUBNET_B=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
  Name=availability-zone,Values=us-east-1b --query "Subnets[0].SubnetId" --output text)

ALB_SG=$(aws ec2 create-security-group --group-name assoc03-alb \
  --description "ALB: HTTP from anywhere" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0

WEB_SG=$(aws ec2 create-security-group --group-name assoc03-web \
  --description "Web: HTTP from ALB only" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $WEB_SG --protocol tcp --port 80 --source-group $ALB_SG
```

The web security group allows port 80 **only from the ALB's security group**. Nobody can bypass the load balancer.

### 3.2 Launch two targets

`userdata.sh`:

```bash
#!/bin/bash
dnf install -y httpd
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
echo "<h1>web from $ID in $AZ</h1>" > /var/www/html/index.html
echo ok > /var/www/html/health
mkdir -p /var/www/html/api
echo "{\"service\":\"api\",\"instance\":\"$ID\"}" > /var/www/html/api/index.html
systemctl enable --now httpd
```

```bash
for S in $SUBNET_A $SUBNET_B; do
  aws ec2 run-instances \
    --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
    --instance-type t3.micro \
    --subnet-id $S \
    --security-group-ids $WEB_SG \
    --user-data file://userdata.sh \
    --metadata-options HttpTokens=required \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=assoc03-web}]' \
    --query "Instances[0].InstanceId" --output text
done
```

Save the two IDs as `$I1` (1a) and `$I2` (1b).

### 3.3 Create target groups

```bash
TG_WEB=$(aws elbv2 create-target-group \
  --name assoc03-web \
  --protocol HTTP --port 80 \
  --vpc-id $VPC_ID \
  --target-type instance \
  --health-check-protocol HTTP \
  --health-check-path /health \
  --health-check-interval-seconds 10 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 2 \
  --matcher HttpCode=200 \
  --query "TargetGroups[0].TargetGroupArn" --output text)
```

- `--protocol HTTP --port 80`: how the ALB talks to targets.
- `--target-type instance`: register by instance ID (alternatives: `ip`, `lambda`, `alb`).
- `--health-check-*`: the settings from section 1.5.
- `--matcher HttpCode=200`: also accepts ranges like `200-299`.

A second target group for the API path, containing only the second instance, so the routing is visible:

```bash
TG_API=$(aws elbv2 create-target-group --name assoc03-api \
  --protocol HTTP --port 80 --vpc-id $VPC_ID --target-type instance \
  --health-check-path /health --health-check-interval-seconds 10 \
  --healthy-threshold-count 2 --unhealthy-threshold-count 2 \
  --query "TargetGroups[0].TargetGroupArn" --output text)

aws elbv2 register-targets --target-group-arn $TG_WEB --targets Id=$I1 Id=$I2
aws elbv2 register-targets --target-group-arn $TG_API --targets Id=$I2
```

- `--targets Id=...`: for `ip` targets you'd write `Id=10.0.1.15,Port=8080`; for instance targets you can override the port the same way.

### 3.4 Create the ALB and listener

```bash
ALB_ARN=$(aws elbv2 create-load-balancer \
  --name assoc03-alb \
  --type application \
  --scheme internet-facing \
  --ip-address-type ipv4 \
  --subnets $SUBNET_A $SUBNET_B \
  --security-groups $ALB_SG \
  --query "LoadBalancers[0].LoadBalancerArn" --output text)

aws elbv2 wait load-balancer-available --load-balancer-arns $ALB_ARN

ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN \
  --query "LoadBalancers[0].DNSName" --output text)
```

- `--type application`: ALB (`network` and `gateway` for the others).
- `--scheme internet-facing`: public; use `internal` for private load balancers.
- `--subnets`: at least two AZs for an ALB.
- `--ip-address-type`: `dualstack` serves IPv6 clients too, if the subnets have IPv6.

```bash
LISTENER_ARN=$(aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_WEB \
  --query "Listeners[0].ListenerArn" --output text)
```

- `--default-actions`: what happens when no rule matches.

### 3.5 Path and host rules

```bash
aws elbv2 create-rule \
  --listener-arn $LISTENER_ARN \
  --priority 10 \
  --conditions Field=path-pattern,Values='/api/*' \
  --actions Type=forward,TargetGroupArn=$TG_API
```

- `--priority`: 1 to 50,000; lower runs first; must be unique per listener.
- `--conditions Field=path-pattern`: other fields are `host-header`, `http-header`, `http-request-method`, `query-string`, `source-ip`.

Host-based example and a fixed response:

```bash
aws elbv2 create-rule --listener-arn $LISTENER_ARN --priority 20 \
  --conditions Field=host-header,Values='admin.example.com' \
  --actions 'Type=fixed-response,FixedResponseConfig={StatusCode=403,ContentType=text/plain,MessageBody=forbidden}'
```

Weighted forwarding (canary):

```bash
aws elbv2 modify-listener --listener-arn $LISTENER_ARN --default-actions \
  '[{"Type":"forward","ForwardConfig":{"TargetGroups":[{"TargetGroupArn":"'$TG_WEB'","Weight":90},{"TargetGroupArn":"'$TG_API'","Weight":10}]}}]'
```

List the rules:

```bash
aws elbv2 describe-rules --listener-arn $LISTENER_ARN \
  --query "Rules[].{P:Priority,Cond:Conditions[0].Values,Action:Actions[0].Type}" --output table
```

### 3.6 Check target health

```bash
aws elbv2 describe-target-health --target-group-arn $TG_WEB \
  --query "TargetHealthDescriptions[].{Id:Target.Id,State:TargetHealth.State,Reason:TargetHealth.Reason}" \
  --output table
```

```
-------------------------------------------------
|             DescribeTargetHealth              |
+----------------------+----------+-------------+
|          Id          | Reason   |   State     |
+----------------------+----------+-------------+
|  i-0a1b2c3d4e5f60718 |  None    |  healthy    |
|  i-0b2c3d4e5f6071829 |  None    |  healthy    |
+----------------------+----------+-------------+
```

```bash
aws elbv2 wait target-in-service --target-group-arn $TG_WEB --targets Id=$I1 Id=$I2
for i in 1 2 3 4; do curl -s http://$ALB_DNS/; done
curl -s http://$ALB_DNS/api/
```

### 3.7 Target group attributes: draining, stickiness, slow start, cross-zone

```bash
aws elbv2 modify-target-group-attributes --target-group-arn $TG_WEB --attributes \
  Key=deregistration_delay.timeout_seconds,Value=30 \
  Key=slow_start.duration_seconds,Value=60 \
  Key=stickiness.enabled,Value=true \
  Key=stickiness.type,Value=lb_cookie \
  Key=stickiness.lb_cookie.duration_seconds,Value=600

aws elbv2 describe-target-group-attributes --target-group-arn $TG_WEB --output table
```

- `deregistration_delay.timeout_seconds`: connection draining time.
- `slow_start.duration_seconds`: 30-900, or 0 to disable. (Slow start can't be combined with some algorithms; the API tells you.)
- `stickiness.*`: duration-based cookie stickiness for 10 minutes.

Cross-zone on an NLB is a **load balancer** attribute:

```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn $NLB_ARN \
  --attributes Key=load_balancing.cross_zone.enabled,Value=true
```

Useful ALB attributes:

```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn $ALB_ARN --attributes \
  Key=idle_timeout.timeout_seconds,Value=120 \
  Key=deletion_protection.enabled,Value=false
```

### 3.8 HTTPS with ACM (needs a domain you control)

```bash
CERT_ARN=$(aws acm request-certificate \
  --domain-name app.example.com \
  --subject-alternative-names api.example.com \
  --validation-method DNS \
  --query CertificateArn --output text)

aws acm describe-certificate --certificate-arn $CERT_ARN \
  --query "Certificate.DomainValidationOptions[].ResourceRecord"
```

- `--validation-method DNS`: ACM gives you a CNAME to create; the certificate is issued once ACM sees it (chapter 05 shows how to create it in Route 53).

Once the status is `ISSUED` (`aws acm wait certificate-validated --certificate-arn $CERT_ARN`), add an HTTPS listener (the ALB SG must also allow 443) and turn HTTP into a redirect:

```bash
aws elbv2 create-listener --load-balancer-arn $ALB_ARN \
  --protocol HTTPS --port 443 \
  --certificates CertificateArn=$CERT_ARN \
  --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 \
  --default-actions Type=forward,TargetGroupArn=$TG_WEB

aws elbv2 modify-listener --listener-arn $LISTENER_ARN \
  --default-actions 'Type=redirect,RedirectConfig={Protocol=HTTPS,Port=443,StatusCode=HTTP_301}'
```

Add a second certificate for SNI with `aws elbv2 add-listener-certificates --listener-arn ... --certificates CertificateArn=...`.

### 3.9 Network Load Balancer with static Elastic IPs (reference)

```bash
aws elbv2 create-load-balancer --name assoc03-nlb --type network --scheme internet-facing \
  --subnet-mappings SubnetId=$SUBNET_A,AllocationId=$EIP_A SubnetId=$SUBNET_B,AllocationId=$EIP_B \
  --security-groups $NLB_SG
```

- `--subnet-mappings ... AllocationId=`: pin an Elastic IP to each AZ's node. This is the "static IP for allow-listing" answer.
- `--security-groups`: attach SGs at creation; an NLB created without SGs can't have them added later.

### 3.10 Command reference

| Command | Purpose |
|---|---|
| `aws elbv2 create-load-balancer --type application\|network\|gateway` | Create a load balancer |
| `aws elbv2 create-target-group` | Create a target group with health check settings |
| `aws elbv2 register-targets` / `deregister-targets` | Add/remove targets |
| `aws elbv2 create-listener` / `modify-listener` | Listener with default action (forward, redirect, fixed-response) |
| `aws elbv2 create-rule` / `describe-rules` | Path, host, header rules |
| `aws elbv2 describe-target-health` | See healthy/unhealthy and why |
| `aws elbv2 modify-target-group-attributes` | Draining, stickiness, slow start |
| `aws elbv2 modify-load-balancer-attributes` | Idle timeout, cross-zone (NLB), access logs, deletion protection |
| `aws elbv2 add-listener-certificates` | Extra SNI certificates |
| `aws elbv2 wait load-balancer-available` / `target-in-service` / `load-balancers-deleted` | Waiters |
| `aws acm request-certificate --validation-method DNS` | Free public TLS certificate |
| `aws acm describe-certificate` / `wait certificate-validated` | Validation records and status |

---

## 4. Hands-on lab

**Goal:** build an ALB with two target groups, watch health checks react to a failure, and see path routing and draining in action.

**Cost:** two `t3.micro` instances (Free Tier eligible for new accounts) and **one ALB, which bills by the hour from creation, whether or not it receives traffic.** Allow about an hour and run the cleanup immediately afterwards.

1. Run sections 3.1 to 3.4. Open `http://$ALB_DNS/` in a browser and refresh several times; the instance ID and AZ should alternate.
2. Run section 3.5 (only the path rule). Confirm `curl http://$ALB_DNS/api/` always returns the second instance.
3. Run section 3.6 and confirm both targets are `healthy`.
4. **Break a target.** Connect to the first instance with Session Manager or Instance Connect (Foundation chapter 08) and run `sudo rm /var/www/html/health`. Re-run `describe-target-health` every 10 seconds. Note how long it takes to become `unhealthy` and the `Reason` shown. Confirm the browser now only shows the second instance.
5. Restore it with `echo ok | sudo tee /var/www/html/health` and time how long it takes to return to `healthy`.
6. **Break the security group.** Revoke the web SG's rule from the ALB SG (`aws ec2 revoke-security-group-ingress --group-id $WEB_SG --protocol tcp --port 80 --source-group $ALB_SG`). What reason does `describe-target-health` give now? What does the browser show when both are unhealthy? Re-authorize the rule.
7. Run section 3.7 to set the deregistration delay to 30 seconds and turn on stickiness. Use `curl -c jar -b jar http://$ALB_DNS/` several times and confirm you stay on one instance. Then deregister `$I1` and watch it sit in `draining` for about 30 seconds before disappearing.
8. *(Optional, needs a domain in Route 53)* Do section 3.8 after chapter 05.

## 5. Cleanup

**The ALB bills every hour until deleted.** Delete it first, then everything it depended on.

```bash
# 1. Load balancer (its listeners and rules are deleted with it)
aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN
aws elbv2 wait load-balancers-deleted --load-balancer-arns $ALB_ARN

# 2. Target groups (can't be deleted while a load balancer still uses them)
aws elbv2 delete-target-group --target-group-arn $TG_API
aws elbv2 delete-target-group --target-group-arn $TG_WEB

# 3. Instances
aws ec2 terminate-instances --instance-ids $I1 $I2
aws ec2 wait instance-terminated --instance-ids $I1 $I2

# 4. Security groups (web references ALB, so delete web first)
aws ec2 delete-security-group --group-id $WEB_SG
aws ec2 delete-security-group --group-id $ALB_SG

# 5. ACM certificate, if you requested one (free, but tidy up)
aws acm delete-certificate --certificate-arn $CERT_ARN
```

If a security group delete fails with `DependencyViolation`, the ALB's network interfaces may take a minute or two to disappear after deletion. Wait and retry. Check for any NLB or Elastic IPs you created from section 3.9 and delete/release them too.

## 6. Common mistakes

- **Target SG doesn't allow the load balancer.** Health checks time out (`Target.Timeout`). Allow the ALB's SG, not `0.0.0.0/0`.
- **Health check path returns 301 or 404.** E.g. `/` redirects to `/login`. Use a dedicated `/health` path or widen the matcher.
- **Deep health checks on a shared dependency.** The database blips, every target fails together, and the ALB fails open with confusing alarms.
- **Using the ALB's IP addresses.** They change. Use the DNS name (or an alias record, chapter 05). For fixed IPs, use an NLB or Global Accelerator.
- **Requesting the ACM certificate in the wrong region.** ALB certificates must be in the ALB's region.
- **Leaving the default 300-second deregistration delay** for an API whose requests take 200 ms. Deployments and scale-in crawl.
- **Relying on stickiness for state.** Sessions are lost when instances are replaced. Externalize state.
- **Rule priority confusion.** A broad rule at priority 1 (`/*`) shadows every specific rule after it.
- **Choosing an ALB for UDP or for a static IP requirement.** Those are NLB jobs.
- **Forgetting that NLB security groups must be set at creation.**

## 7. Review questions

1. List three things an ALB can do that an NLB can't, and three things an NLB can do that an ALB can't.
2. A target group has interval 30 s, timeout 5 s, unhealthy threshold 3. Roughly how long until a crashed instance stops receiving traffic? How would you halve it?
3. *Scenario:* a partner must allow-list your API by IP address. Your API needs path-based routing to three microservices. What do you deploy?
4. *Scenario:* users report being logged out randomly. The app stores sessions in memory, and stickiness is off. What are the short-term and long-term fixes?
5. *Scenario:* all targets in a target group show `unhealthy` with reason `Target.Timeout`, but the app responds when you `curl localhost` on the instance. What's the most likely cause?
6. Why is the default cross-zone setting different for ALB and NLB, and what's the cost implication of enabling it on an NLB?
7. *Scenario:* a company wants to send all inbound and outbound VPC traffic through a fleet of third-party firewall appliances, with automatic scaling and health checking of the appliances. Which load balancer type?
8. What happens to in-flight requests when an Auto Scaling group terminates an instance behind an ALB?

<details>
<summary>Answers</summary>

1. ALB: path/host/header routing, Lambda targets, redirects and fixed responses, OIDC/Cognito authentication. NLB: static/Elastic IPs per AZ, UDP, preserving client IPs at layer 4, acting as a PrivateLink endpoint service, very high throughput with low latency.
2. About 90 seconds (30 × 3). Halve it with interval 15 s (or 10 s) and/or unhealthy threshold 2.
3. An NLB with Elastic IPs (static) forwarding to an ALB target (the ALB target type), with the ALB doing path routing to three target groups. (Global Accelerator in front of the ALB is the other valid answer.)
4. Short term: enable stickiness (duration- or application-based cookie). Long term: make the app stateless by storing sessions in ElastiCache or DynamoDB.
5. The instance's security group (or NACL) doesn't allow traffic from the load balancer on the target port.
6. ALB traffic is layer 7 and AWS doesn't charge inter-AZ data for ALB cross-zone, so it's on by default. NLB is designed for AZ isolation and low latency, so it's off; enabling it adds inter-AZ data transfer charges.
7. Gateway Load Balancer (with Gateway Load Balancer endpoints in the route tables).
8. The instance is deregistered; the ALB stops sending new requests to it and lets in-flight requests complete for up to the deregistration delay before connections are closed. (A lifecycle hook, chapter 04, can extend the time before termination.)

</details>

## Key takeaways

- **ALB for HTTP routing, NLB for TCP/UDP, static IPs and extreme scale, GWLB for appliance fleets.** CLB is legacy.
- Listener → rules (lowest priority first) → target group → targets. The default rule catches everything else.
- **Health checks decide where traffic goes.** Use a real HTTP path, tune interval and thresholds, and let targets' SGs allow the load balancer.
- ACM gives free, auto-renewing certificates in the load balancer's region; redirect HTTP to HTTPS.
- Stickiness is a bridge, not a design. Keep servers stateless.
- Cross-zone is on (free) for ALB, off (charged when on) for NLB; set deregistration delay to match real request times.

**Previous:** [Chapter 02 · VPC Connectivity: Peering and Endpoints](02-vpc-connectivity-peering-and-endpoints.md) · **Next:** [Chapter 04 · Auto Scaling and Launch Templates](04-auto-scaling-and-launch-templates.md)
