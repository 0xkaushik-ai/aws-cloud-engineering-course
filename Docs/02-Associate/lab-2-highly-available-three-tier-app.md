# Lab 2 · A Highly Available Three-Tier Web App

> **Level:** Associate capstone · **Time:** ~4 hours (about 30 minutes of it is waiting for RDS) · **Prerequisites:** Chapters 01-15 of this level, and Lab 1
> **Exam relevance:** SAA-C03 (Design Resilient Architectures, Design Secure Architectures), SOA-C02 (Reliability and Business Continuity, Monitoring), DVA-C02 (Security: roles and secrets)

Lab 1 built one server in one Availability Zone. If that AZ or that instance failed, the site went down. This lab builds the classic answer to "how do I keep it up?": a three-tier application spread across two AZs, where every tier can lose a component and keep serving.

- **Web tier:** an internet-facing Application Load Balancer in two public subnets.
- **App tier:** an Auto Scaling group of EC2 instances in two private subnets, with no public IPs and no SSH.
- **Data tier:** an RDS PostgreSQL database with Multi-AZ in two isolated subnets that have no route to the internet at all.

Then you break it on purpose. You kill an app instance and force a database failover, and you watch the system heal while a request loop keeps running.

> **Cost warning.** This lab is **not** Free Tier. The NAT gateway, the ALB and the Multi-AZ RDS instance bill by the hour from the moment they exist, whether or not traffic flows. Do the lab in one sitting and run the teardown (section 8) the same day. Section 4 has the numbers.

---

## 1. Overview and architecture

```
                                   Internet
                                      │ HTTP :80
                                      ▼
┌──────────────────────────── VPC lab2-vpc 10.20.0.0/16 · us-east-1 ───────────────────────────┐
│                     Internet gateway                                                         │
│                                                                                              │
│        us-east-1a                                       us-east-1b                           │
│  ┌── public 10.20.0.0/24 ───────────┐         ┌── public 10.20.1.0/24 ───────────┐           │
│  │  ALB node      NAT gateway (+EIP) │         │  ALB node                        │           │
│  └──────┬─────────────▲──────────────┘         └──────┬───────────────────────────┘           │
│         │ SG lab2-alb │ outbound only                 │  (one listener: HTTP 80)              │
│         │ 80 from any │ (dnf, SSM)                    │                                       │
│  ┌── private app 10.20.10.0/24 ─────┐         ┌── private app 10.20.11.0/24 ─────┐           │
│  │  EC2 (ASG)  :8080                 │         │  EC2 (ASG)  :8080                │           │
│  │  SG lab2-app: 8080 from lab2-alb  │         │  SG lab2-app                     │           │
│  └──────┬────────────────────────────┘         └──────┬───────────────────────────┘           │
│         │ 5432                                        │ 5432                                  │
│  ┌── isolated db 10.20.20.0/24 ─────┐         ┌── isolated db 10.20.21.0/24 ─────┐           │
│  │  RDS PostgreSQL PRIMARY           │◄═sync══►│  RDS STANDBY (no traffic)        │           │
│  │  SG lab2-db: 5432 from lab2-app   │ replic. │                                  │           │
│  └───────────────────────────────────┘         └──────────────────────────────────┘           │
│                                                                                              │
│  Route tables: public → IGW · app → NAT gateway · db → local only (no default route)         │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
  CloudWatch alarms (ALB 5xx, unhealthy hosts, RDS CPU) ──► SNS "lab2-alerts" ──► your email
  Session Manager for admin access · RDS master password in Secrets Manager (managed by RDS)
```

**Key design decisions:**

- **Three subnet tiers per AZ** (Chapter 01). Only the ALB lives in public subnets. App instances reach the internet outbound through NAT; the database subnets have no route out at all.
- **Security group chaining** (Chapters 01 and 03). Each tier accepts traffic only from the security group of the tier in front of it, not from CIDR ranges. A new app instance is trusted by the database the moment it launches with the `lab2-app` group, with no rule changes.
- **The ALB health check does not touch the database.** `/health` only proves the process is alive. If it tested the database, a 30-second RDS failover would mark every instance unhealthy and the ASG would start replacing perfectly good servers.
- **One NAT gateway, on purpose.** Production uses one NAT gateway per AZ so losing an AZ doesn't cut the other AZ's outbound access. This lab uses one to halve the most expensive line on the bill. Stretch goal 1 fixes it.
- **No secrets in user data.** RDS creates and rotates the master password in Secrets Manager; the instance role can read only that one secret.

## 2. What you'll practice

| Part | Skill | Chapter |
|---|---|---|
| 1 | Custom VPC, three subnet tiers, IGW, NAT gateway, route tables | [01](01-custom-vpc-design.md) |
| 2 | Security group chaining with `--source-group` | [01](01-custom-vpc-design.md), [03](03-elastic-load-balancing.md), [06](06-rds-in-depth-and-aurora.md) |
| 3 | RDS Multi-AZ, DB subnet group, managed master password | [06](06-rds-in-depth-and-aurora.md) |
| 4 | Instance role scoped to one secret, instance profile | [14](14-iam-in-depth.md) |
| 5 | ALB, target group, health checks, listener | [03](03-elastic-load-balancing.md) |
| 6 | Launch template, IMDSv2, ASG across two AZs, ELB health checks, target tracking | [04](04-auto-scaling-and-launch-templates.md) |
| 7 | CloudWatch alarms on ALB and RDS metrics, SNS | [15](15-cloudwatch-in-depth.md) |
| 8 | Failure testing: instance loss, RDS forced failover | [04](04-auto-scaling-and-launch-templates.md), [06](06-rds-in-depth-and-aurora.md) |
| 9 (optional) | Route 53 alias record to the ALB | [05](05-route53-and-dns-routing.md) |
| Stretch | VPC endpoints instead of NAT | [02](02-vpc-connectivity-peering-and-endpoints.md) |
| Stretch | ElastiCache, CloudFront, S3, DynamoDB, SQS in front of or beside the app | [07](07-dynamodb.md), [08](08-caching-with-elasticache.md), [09](09-s3-advanced.md), [10](10-cloudfront-cdn.md), [13](13-messaging-sqs-sns-eventbridge.md) |
| Not used (by design) | Lambda and API Gateway: this lab is the server-based pattern | [11](11-lambda-fundamentals.md), [12](12-api-gateway.md) |

## 3. Prerequisites

- An account and admin CLI identity set up as in Foundation Chapter 03; `aws sts get-caller-identity` must not show `:root`.
- AWS CLI v2, the **Session Manager plugin** (`session-manager-plugin --version`), `curl` and `jq`.
- A budget alert already in place (Lab 1, Part 1). Raise it to $10 for this lab if it was $5.
- An email address you can read during the lab.
- *(Optional, Part 9)* A domain with a public hosted zone in Route 53.

```bash
mkdir -p ~/lab2 && cd ~/lab2
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
EMAIL=you@example.com            # replace with your address
AZ_A=us-east-1a
AZ_B=us-east-1b
TAGS='{Key=Project,Value=lab2}'
echo "$ACCOUNT_ID $EMAIL $AZ_A $AZ_B"
```

AZ names map to different physical zones in different accounts, and a few AZs don't offer every instance type. If a later step says `t3.micro` is unsupported in your AZ, pick another pair from `aws ec2 describe-availability-zones --query "AvailabilityZones[].ZoneName"`.

Keep this terminal open: every part uses the variables of the parts before it. Section 8 shows how to recover them if you lose them.

## 4. Estimated cost

Prices are approximate us-east-1 on-demand rates at the time of writing. **Check current prices** on the AWS pricing pages before you start.

| Resource | Approx. price | 4-hour lab | If forgotten for a month |
|---|---|---|---|
| **NAT gateway** | ~$0.045/hour + ~$0.045/GB processed | ~$0.20 | **~$33+** |
| **RDS PostgreSQL `db.t3.micro` Multi-AZ** | roughly 2x the Single-AZ rate (~$0.036/hour) + storage x2 | ~$0.15 | **~$27+** |
| **Application Load Balancer** | ~$0.0225/hour + LCU charges | ~$0.10 | **~$16+** |
| EC2 `t3.micro` x2 | ~$0.0104/hour each | ~$0.08 | ~$15 |
| Public IPv4 (NAT EIP + ALB node IPs) | ~$0.005/hour each | ~$0.06 | ~$11 |
| EBS, CloudWatch alarms, SNS, Secrets Manager secret | small / Free Tier; the secret is ~$0.40/month prorated | < $0.05 | ~$2 |
| **Total** | | **~$0.60-$1.00** | **~$100+ per month** |

The Free Tier does **not** cover Multi-AZ RDS deployments, NAT gateways, or (outside its limited allowance) the ALB. The danger is not the lab: it's leaving it running. The three bold lines bill every hour even with zero traffic.

---

## 5. Step-by-step

### Part 1 · The VPC: three tiers in two AZs (Chapter 01)

**1a. VPC with DNS hostnames** (RDS endpoints and Session Manager need DNS).

```bash
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.20.0.0/16 \
  --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=lab2-vpc},$TAGS]" \
  --query Vpc.VpcId --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames "{\"Value\":true}"
echo $VPC_ID
```

**1b. Six subnets.** A small helper keeps this readable.

```bash
mk_subnet() {   # cidr az name
  aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block $1 --availability-zone $2 \
    --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$3},$TAGS]" \
    --query Subnet.SubnetId --output text
}
PUB_A=$(mk_subnet 10.20.0.0/24  $AZ_A lab2-public-a)
PUB_B=$(mk_subnet 10.20.1.0/24  $AZ_B lab2-public-b)
APP_A=$(mk_subnet 10.20.10.0/24 $AZ_A lab2-app-a)
APP_B=$(mk_subnet 10.20.11.0/24 $AZ_B lab2-app-b)
DB_A=$(mk_subnet  10.20.20.0/24 $AZ_A lab2-db-a)
DB_B=$(mk_subnet  10.20.21.0/24 $AZ_B lab2-db-b)
echo $PUB_A $PUB_B $APP_A $APP_B $DB_A $DB_B
```

The CIDR plan leaves gaps (`.2`-`.9`, `.12`-`.19`) so a third AZ can be added later without renumbering.

**1c. Internet gateway and the public route table.**

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications "ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab2-igw},$TAGS]" \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

RT_PUB=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=lab2-rt-public},$TAGS]" \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_PUB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $PUB_A
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $PUB_B
```

**1d. NAT gateway** (billing starts now). It must sit in a public subnet and needs an Elastic IP.

```bash
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc \
  --tag-specifications "ResourceType=elastic-ip,Tags=[{Key=Name,Value=lab2-nat-eip},$TAGS]" \
  --query AllocationId --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_A --allocation-id $EIP_ALLOC \
  --tag-specifications "ResourceType=natgateway,Tags=[{Key=Name,Value=lab2-nat-a},$TAGS]" \
  --query NatGateway.NatGatewayId --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID
echo "NAT ready: $NAT_ID"
```

**1e. App route table (default route to NAT) and DB route table (no default route).**

```bash
RT_APP=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=lab2-rt-app},$TAGS]" \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_APP --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID
aws ec2 associate-route-table --route-table-id $RT_APP --subnet-id $APP_A
aws ec2 associate-route-table --route-table-id $RT_APP --subnet-id $APP_B

RT_DB=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=lab2-rt-db},$TAGS]" \
  --query RouteTable.RouteTableId --output text)
aws ec2 associate-route-table --route-table-id $RT_DB --subnet-id $DB_A
aws ec2 associate-route-table --route-table-id $RT_DB --subnet-id $DB_B
```

**Checkpoint:**

```bash
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID \
  --query "RouteTables[].{Name:Tags[?Key=='Name']|[0].Value,Routes:Routes[].[DestinationCidrBlock,GatewayId||NatGatewayId]}" \
  --output json
```

`lab2-rt-public` shows `0.0.0.0/0 → igw-...`, `lab2-rt-app` shows `0.0.0.0/0 → nat-...`, and `lab2-rt-db` shows only `10.20.0.0/16 → local`. That last line is what "isolated" means.

### Part 2 · Security group chaining (Chapters 01, 03, 06)

```bash
mk_sg() {   # name description
  aws ec2 create-security-group --group-name $1 --description "$2" --vpc-id $VPC_ID \
    --tag-specifications "ResourceType=security-group,Tags=[{Key=Name,Value=$1},$TAGS]" \
    --query GroupId --output text
}
ALB_SG=$(mk_sg lab2-alb "Lab 2 ALB: HTTP from the internet")
APP_SG=$(mk_sg lab2-app "Lab 2 app tier: 8080 from the ALB only")
DB_SG=$(mk_sg lab2-db  "Lab 2 DB tier: 5432 from the app tier only")

aws ec2 authorize-security-group-ingress --group-id $ALB_SG \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $APP_SG \
  --protocol tcp --port 8080 --source-group $ALB_SG
aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 5432 --source-group $APP_SG
```

- `--source-group`: the rule matches traffic from any network interface that has that group attached, wherever its IP is. This is the chain: internet → `lab2-alb` → `lab2-app` → `lab2-db`.
- No rule anywhere allows port 22.

**Checkpoint:**

```bash
aws ec2 describe-security-groups --group-ids $ALB_SG $APP_SG $DB_SG \
  --query "SecurityGroups[].[GroupName,IpPermissions[0].FromPort,IpPermissions[0].IpRanges[0].CidrIp,IpPermissions[0].UserIdGroupPairs[0].GroupId]" \
  --output table
```

### Part 3 · RDS PostgreSQL Multi-AZ (Chapter 06)

Start the database now: it takes 15-25 minutes, and you build the rest while it creates.

```bash
aws rds create-db-subnet-group --db-subnet-group-name lab2-db-subnets \
  --db-subnet-group-description "Lab 2 isolated DB subnets" \
  --subnet-ids $DB_A $DB_B --tags Key=Project,Value=lab2

aws rds create-db-instance \
  --db-instance-identifier lab2-db \
  --engine postgres \
  --db-instance-class db.t3.micro \
  --allocated-storage 20 --storage-type gp3 \
  --master-username appadmin \
  --manage-master-user-password \
  --multi-az \
  --db-subnet-group-name lab2-db-subnets \
  --vpc-security-group-ids $DB_SG \
  --no-publicly-accessible \
  --storage-encrypted \
  --backup-retention-period 1 \
  --tags Key=Project,Value=lab2 \
  --query "DBInstance.[DBInstanceIdentifier,DBInstanceStatus,MultiAZ]" --output text
```

- `--manage-master-user-password`: RDS generates the password and stores it in Secrets Manager. You never see it in your shell history.
- `--multi-az`: a synchronous standby in the other AZ of the subnet group. It serves no reads; it exists only to take over.
- `--no-publicly-accessible`: no public DNS answer, no public IP. Combined with the isolated subnets, the database is unreachable from outside the VPC twice over.
- `--backup-retention-period 1`: automated backups on (needed for point-in-time restore), kept short for the lab.
- No `--engine-version`: RDS picks the current default. If `db.t3.micro` is rejected for that version, add `--engine-version` with a version listed by `aws rds describe-orderable-db-instance-options --engine postgres --db-instance-class db.t3.micro --query "OrderableDBInstanceOptions[].EngineVersion"`.

Don't wait here. Continue with Part 4.

### Part 4 · Instance role scoped to one secret (Chapter 14)

```bash
cat > ec2-trust.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow",
                  "Principal": { "Service": "ec2.amazonaws.com" },
                  "Action": "sts:AssumeRole" }] }
EOF

aws iam create-role --role-name lab2-app-role \
  --assume-role-policy-document file://ec2-trust.json \
  --tags Key=Project,Value=lab2
aws iam attach-role-policy --role-name lab2-app-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name lab2-app-profile
aws iam add-role-to-instance-profile --instance-profile-name lab2-app-profile \
  --role-name lab2-app-role
```

The secret ARN only exists once RDS has created it, which happens within a minute or two of `create-db-instance`:

```bash
SECRET_ARN=$(aws rds describe-db-instances --db-instance-identifier lab2-db \
  --query "DBInstances[0].MasterUserSecret.SecretArn" --output text)
echo $SECRET_ARN    # if it prints None, wait a minute and retry

cat > read-db-secret.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow",
                  "Action": "secretsmanager:GetSecretValue",
                  "Resource": "$SECRET_ARN" }] }
EOF
aws iam put-role-policy --role-name lab2-app-role \
  --policy-name ReadLab2DbSecret --policy-document file://read-db-secret.json
```

- One action, one resource ARN. If an app instance is compromised, the attacker can read this database's password and nothing else in Secrets Manager.
- The secret is encrypted with the AWS managed key `aws/secretsmanager`, whose key policy lets any principal in the account that is allowed to call Secrets Manager use it, so no `kms:Decrypt` statement is needed. With a customer managed key you would add one (Professional level, Chapter 10).

### Part 5 · Application Load Balancer (Chapter 03)

```bash
TG_ARN=$(aws elbv2 create-target-group --name lab2-app-tg \
  --protocol HTTP --port 8080 --vpc-id $VPC_ID --target-type instance \
  --health-check-protocol HTTP --health-check-path /health \
  --health-check-interval-seconds 15 \
  --healthy-threshold-count 2 --unhealthy-threshold-count 2 \
  --tags Key=Project,Value=lab2 \
  --query "TargetGroups[0].TargetGroupArn" --output text)

aws elbv2 modify-target-group-attributes --target-group-arn $TG_ARN \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30

ALB_ARN=$(aws elbv2 create-load-balancer --name lab2-alb --type application \
  --scheme internet-facing --subnets $PUB_A $PUB_B --security-groups $ALB_SG \
  --tags Key=Project,Value=lab2 \
  --query "LoadBalancers[0].LoadBalancerArn" --output text)

aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN

aws elbv2 wait load-balancer-available --load-balancer-arns $ALB_ARN
ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN \
  --query "LoadBalancers[0].DNSName" --output text)
echo $ALB_DNS
```

- Health check every 15 s, 2 failures to go unhealthy: an instance that dies is out of rotation in about 30 seconds.
- `deregistration_delay` 30 s (default 300): faster scale-in and replacement for the lab. In production, set it to your longest normal request time.
- `curl http://$ALB_DNS/` now returns `503`: the listener works, but the target group is empty.

### Part 6 · Launch template and Auto Scaling group (Chapter 04)

**6a. Wait for the database** and capture its endpoint.

```bash
aws rds wait db-instance-available --db-instance-identifier lab2-db
DB_HOST=$(aws rds describe-db-instances --db-instance-identifier lab2-db \
  --query "DBInstances[0].Endpoint.Address" --output text)
aws rds describe-db-instances --db-instance-identifier lab2-db \
  --query "DBInstances[0].[DBInstanceStatus,MultiAZ,AvailabilityZone,SecondaryAvailabilityZone]" --output text
```

You should see `available True us-east-1a us-east-1b` (or the reverse). Write down which AZ is primary.

**6b. User data.** A tiny Python web app on port 8080. `/` reports the instance, its AZ, and whether it can open a TCP connection to the database. `/health` reports only that the process is up.

```bash
cat > userdata.sh <<'EOF'
#!/bin/bash
dnf install -y postgresql15
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
IID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)

cat > /opt/app.py <<'PY'
import http.server, json, os, socket
DB_HOST = os.environ["DB_HOST"]
class Handler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            body = b"ok\n"
        else:
            try:
                socket.create_connection((DB_HOST, 5432), timeout=2).close()
                db = "reachable " + socket.gethostbyname(DB_HOST)
            except OSError as e:
                db = "unreachable: " + str(e)
            body = (json.dumps({"instance": os.environ["IID"], "az": os.environ["AZ"], "db": db}) + "\n").encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(body)
    def log_message(self, *args):
        pass
http.server.ThreadingHTTPServer(("", 8080), Handler).serve_forever()
PY

cat > /etc/systemd/system/lab2-app.service <<UNIT
[Unit]
Description=Lab 2 app
After=network-online.target
[Service]
Environment=DB_HOST=__DB_HOST__ IID=$IID AZ=$AZ
ExecStart=/usr/bin/python3 /opt/app.py
Restart=always
User=nobody
[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now lab2-app
EOF
sed -i "s/__DB_HOST__/$DB_HOST/" userdata.sh
grep DB_HOST= userdata.sh     # shows the real endpoint
```

The endpoint is a DNS name, not an IP. That's essential: during a Multi-AZ failover RDS points the same name at the standby, and the app resolves it again on every request.

**6c. Launch template.**

```bash
AMI_ID=$(aws ssm get-parameters \
  --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-6.1-x86_64 \
  --query "Parameters[0].Value" --output text)

cat > lt-data.json <<EOF
{
  "ImageId": "$AMI_ID",
  "InstanceType": "t3.micro",
  "IamInstanceProfile": { "Name": "lab2-app-profile" },
  "SecurityGroupIds": ["$APP_SG"],
  "UserData": "$(base64 -w0 userdata.sh)",
  "MetadataOptions": { "HttpTokens": "required", "HttpEndpoint": "enabled" },
  "TagSpecifications": [
    { "ResourceType": "instance", "Tags": [ { "Key": "Name", "Value": "lab2-app" }, { "Key": "Project", "Value": "lab2" } ] },
    { "ResourceType": "volume",   "Tags": [ { "Key": "Project", "Value": "lab2" } ] }
  ]
}
EOF

aws ec2 create-launch-template --launch-template-name lab2-app \
  --version-description "v1 python app" \
  --launch-template-data file://lt-data.json \
  --query "LaunchTemplate.[LaunchTemplateId,LatestVersionNumber]" --output text
```

- No `KeyName` and no subnet: the ASG chooses the subnet; nobody gets SSH.
- `HttpTokens: required`: IMDSv2 only (Foundation Chapter 07).
- On macOS use `base64 -i userdata.sh` (no `-w0`).

**6d. The Auto Scaling group**, spread over both app subnets and registered with the target group.

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name lab2-app-asg \
  --launch-template "LaunchTemplateName=lab2-app,Version=\$Latest" \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$APP_A,$APP_B" \
  --target-group-arns $TG_ARN \
  --health-check-type ELB --health-check-grace-period 180 \
  --tags Key=Project,Value=lab2,PropagateAtLaunch=true

aws autoscaling put-scaling-policy --auto-scaling-group-name lab2-app-asg \
  --policy-name cpu-target-50 --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{"PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},"TargetValue":50.0}'
```

- `--min-size 2` with two subnets: the ASG balances one instance per AZ and keeps at least two.
- `--health-check-type ELB`: the ASG replaces an instance when the **load balancer** says it's unhealthy, not only when EC2 status checks fail. A hung app process on a running VM is now caught.
- `--health-check-grace-period 180`: give user data three minutes to install and start before health checks count.

**Checkpoint** (after 3-4 minutes):

```bash
aws elbv2 describe-target-health --target-group-arn $TG_ARN \
  --query "TargetHealthDescriptions[].[Target.Id,TargetHealth.State]" --output table
for i in 1 2 3 4 5 6; do curl -s http://$ALB_DNS/; done
```

```
{"instance": "i-0a1b...", "az": "us-east-1a", "db": "reachable 10.20.20.57"}
{"instance": "i-0c2d...", "az": "us-east-1b", "db": "reachable 10.20.20.57"}
...
```

Both targets `healthy`, responses alternate between AZs, and both instances reach the same database IP (the primary). If `db` says `unreachable: timed out`, check the `lab2-db` ingress rule from Part 2.

**6e. Prove the database path end to end** with Session Manager and the managed secret.

```bash
IID=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names lab2-app-asg \
  --query "AutoScalingGroups[0].Instances[0].InstanceId" --output text)
echo "SECRET_ARN=$SECRET_ARN DB_HOST=$DB_HOST"   # copy these two lines
aws ssm start-session --target $IID
```

Inside the session:

```bash
SECRET_ARN=...   # paste
DB_HOST=...      # paste
PW=$(aws secretsmanager get-secret-value --secret-id $SECRET_ARN --region us-east-1 \
  --query SecretString --output text | python3 -c 'import json,sys; print(json.load(sys.stdin)["password"])')
PGPASSWORD="$PW" psql -h $DB_HOST -U appadmin -d postgres \
  -c "select inet_server_addr() as server_ip, now();"
aws secretsmanager list-secrets --region us-east-1    # AccessDenied: the role can read one secret, not list
exit
```

A row with the server IP and time means the full chain works: instance role → Secrets Manager → app SG → DB SG → isolated subnet.

### Part 7 · Alarms that tell you before users do (Chapter 15)

```bash
TOPIC_ARN=$(aws sns create-topic --name lab2-alerts --tags Key=Project,Value=lab2 \
  --query TopicArn --output text)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint $EMAIL
# confirm the subscription from your inbox before continuing

ALB_DIM=${ALB_ARN#*:loadbalancer/}    # app/lab2-alb/<id>
TG_DIM=${TG_ARN##*:}                  # targetgroup/lab2-app-tg/<id>
echo $ALB_DIM $TG_DIM
```

ALB and target-group metrics use the ARN **suffix** as the dimension value, not the name and not the full ARN. Getting this wrong creates an alarm that sits in `INSUFFICIENT_DATA` forever.

```bash
# 1. The ALB itself returned 5xx (e.g. 503 when no healthy targets)
aws cloudwatch put-metric-alarm --alarm-name lab2-alb-5xx \
  --namespace AWS/ApplicationELB --metric-name HTTPCode_ELB_5XX_Count \
  --dimensions Name=LoadBalancer,Value=$ALB_DIM \
  --statistic Sum --period 60 --evaluation-periods 1 --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC_ARN --ok-actions $TOPIC_ARN --tags Key=Project,Value=lab2

# 2. Any target unhealthy for two minutes
aws cloudwatch put-metric-alarm --alarm-name lab2-unhealthy-hosts \
  --namespace AWS/ApplicationELB --metric-name UnHealthyHostCount \
  --dimensions Name=TargetGroup,Value=$TG_DIM Name=LoadBalancer,Value=$ALB_DIM \
  --statistic Maximum --period 60 --evaluation-periods 2 --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC_ARN --ok-actions $TOPIC_ARN --tags Key=Project,Value=lab2

# 3. Database CPU high for 15 minutes
aws cloudwatch put-metric-alarm --alarm-name lab2-rds-cpu \
  --namespace AWS/RDS --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value=lab2-db \
  --statistic Average --period 300 --evaluation-periods 3 --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions $TOPIC_ARN --ok-actions $TOPIC_ARN --tags Key=Project,Value=lab2

aws cloudwatch describe-alarms --alarm-name-prefix lab2- \
  --query "MetricAlarms[].[AlarmName,StateValue]" --output table
```

- `--treat-missing-data notBreaching`: no 5xx data points means no errors, not "unknown".
- `UnHealthyHostCount` needs **both** dimensions to reflect one target group behind one ALB.
- `--ok-actions`: you also get the "recovered" email, which in the next part is how you know healing finished.

After a few minutes all three should be `OK`.

### Part 8 · Break it on purpose

Open a **second terminal** with a request loop and leave it running for this whole part:

```bash
ALB_DNS=<paste your ALB DNS name>
while true; do
  printf '%s ' "$(date +%T)"; curl -s -m 3 -o /dev/stdout -w ' [%{http_code}]\n' http://$ALB_DNS/ || echo "FAILED"
  sleep 1
done
```

**8a. Lose an app instance.** Simulate a crashed server by terminating it outside the ASG's control.

```bash
VICTIM=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names lab2-app-asg \
  --query "AutoScalingGroups[0].Instances[0].[InstanceId,AvailabilityZone]" --output text)
echo $VICTIM
aws ec2 terminate-instances --instance-ids ${VICTIM%% *}
```

Watch:

```bash
aws elbv2 describe-target-health --target-group-arn $TG_ARN \
  --query "TargetHealthDescriptions[].[Target.Id,TargetHealth.State,TargetHealth.Reason]" --output table
aws autoscaling describe-scaling-activities --auto-scaling-group-name lab2-app-asg \
  --max-items 3 --query "Activities[].[StartTime,StatusCode,Description]" --output table
```

What you should see:

1. The loop keeps returning `[200]`. At most one or two requests fail while the ALB drains the dying target; the rest go to the surviving AZ.
2. The victim goes `draining`, then disappears from the target group.
3. Within a minute or two the ASG logs *"Launching a new EC2 instance... in response to an instance not being in service"* in the **same AZ** as the victim, to rebalance.
4. About three minutes later the new instance is `healthy`, and the loop shows both AZs again.
5. You may get a `lab2-unhealthy-hosts` ALARM email, then an OK email.

To scale in gracefully instead (planned maintenance), the ASG-aware command is `aws autoscaling terminate-instance-in-auto-scaling-group --instance-id <id> --no-should-decrement-desired-capacity`.

**8b. Fail over the database.**

```bash
aws rds describe-db-instances --db-instance-identifier lab2-db \
  --query "DBInstances[0].[AvailabilityZone,SecondaryAvailabilityZone]" --output text
aws rds reboot-db-instance --db-instance-identifier lab2-db --force-failover \
  --query "DBInstance.DBInstanceStatus" --output text
```

- `--force-failover`: reboot by promoting the standby in the other AZ instead of restarting the primary in place. Only valid on Multi-AZ instances.

Watch the loop in the second terminal. The `db` field changes from `reachable 10.20.20.x` to `unreachable: ...` for a short window (typically under a minute, sometimes longer for DNS to settle) and then to `reachable 10.20.21.y`: the same endpoint name, a new IP, in the other AZ. The HTTP status stays `[200]` the whole time, because the health check never depended on the database.

```bash
aws rds wait db-instance-available --db-instance-identifier lab2-db
aws rds describe-db-instances --db-instance-identifier lab2-db \
  --query "DBInstances[0].[AvailabilityZone,SecondaryAvailabilityZone]" --output text
aws rds describe-events --source-type db-instance --source-identifier lab2-db \
  --duration 60 --query "Events[].[Date,Message]" --output table
```

The primary and secondary AZs have swapped. The events show *"Multi-AZ instance failover started"* and *"... completed"*. Note the timestamps: that gap is your real-world failover time, the number you'd quote in an RTO discussion.

**8c. Lose everything in the app tier** (optional, makes the 5xx alarm fire).

```bash
aws autoscaling update-auto-scaling-group --auto-scaling-group-name lab2-app-asg \
  --min-size 0 --desired-capacity 0
# wait ~2 minutes: the loop shows [503]; lab2-alb-5xx goes to ALARM and emails you
aws autoscaling update-auto-scaling-group --auto-scaling-group-name lab2-app-asg \
  --min-size 2 --desired-capacity 2
```

Stop the loop with Ctrl+C when you're done.

### Part 9 (optional) · A friendly name with Route 53 (Chapter 05)

Only if you own a domain with a public hosted zone. Replace the two values first.

```bash
ZONE_ID=Z0123456789EXAMPLE
RECORD=app.example.com
ALB_ZONE=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN \
  --query "LoadBalancers[0].CanonicalHostedZoneId" --output text)

cat > r53-alias.json <<EOF
{ "Changes": [{ "Action": "UPSERT",
  "ResourceRecordSet": { "Name": "$RECORD", "Type": "A",
    "AliasTarget": { "HostedZoneId": "$ALB_ZONE", "DNSName": "dualstack.$ALB_DNS",
                     "EvaluateTargetHealth": true } } }] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://r53-alias.json
curl -s http://$RECORD/
```

- An **alias A record**, not a CNAME: it works at the zone apex, costs nothing per query for AWS targets, and follows the ALB's changing IPs.
- `HostedZoneId` inside `AliasTarget` is the **ALB's** canonical zone, not yours. This is the most common Route 53 alias mistake.

---

## 6. Validation checklist

- [ ] `lab2-rt-db` has no `0.0.0.0/0` route; `lab2-rt-app` routes `0.0.0.0/0` to the NAT gateway.
- [ ] App instances have no public IP: `describe-instances ... --query "Reservations[].Instances[].PublicIpAddress"` is empty.
- [ ] `lab2-app` accepts only 8080 from `lab2-alb`; `lab2-db` accepts only 5432 from `lab2-app`; no rule anywhere opens 22.
- [ ] `describe-db-instances` shows `MultiAZ: True`, `PubliclyAccessible: False` and a `MasterUserSecret`.
- [ ] Two `healthy` targets, one per AZ; `curl` through the ALB alternates AZs.
- [ ] `psql` from an app instance works; `secretsmanager list-secrets` from the same instance is denied.
- [ ] Terminating an instance caused no visible outage, and the ASG replaced it in the same AZ.
- [ ] Forced failover swapped `AvailabilityZone` and `SecondaryAvailabilityZone`, and the app kept returning `200`.
- [ ] You received at least one ALARM and one OK email from `lab2-alerts`.
- [ ] Every resource carries `Project=lab2` (check with `aws resourcegroupstaggingapi get-resources --tag-filters Key=Project,Values=lab2 --query "ResourceTagMappingList[].ResourceARN"`).

## 7. Stretch goals

1. **Remove the NAT single point of failure.** Add a second NAT gateway in `lab2-public-b`, a second app route table for `lab2-app-b` pointing at it, and explain what failure you just removed and what it costs per month.
2. **Replace NAT with VPC endpoints** (Chapter 02). Add interface endpoints for `ssm`, `ssmmessages`, `ec2messages` and `secretsmanager`, plus an S3 gateway endpoint, and bake `postgresql15` into a custom AMI so user data needs no internet. Compare endpoint hourly cost with NAT.
3. **HTTPS.** Request an ACM certificate for your Part 9 name, add a 443 listener, and change the port 80 listener to a redirect.
4. **Read scaling.** Add an RDS read replica, or migrate to Aurora PostgreSQL with a reader endpoint (Chapter 06), and compare failover times.
5. **Caching tier.** Put ElastiCache in front of a query (Chapter 08) with its own security group chained from `lab2-app`.
6. **Edge.** Put CloudFront in front of the ALB (Chapter 10) and restrict the ALB security group to the CloudFront managed prefix list.
7. **Load test the scaling policy.** Generate CPU load on the instances (for example with `stress-ng` via Session Manager) and watch target tracking add instances, then remove them.
8. **Dashboard.** Build a CloudWatch dashboard (Chapter 15) with request count, target response time, healthy hosts and RDS connections, and rerun Part 8 while watching it.

---

## 8. Full teardown

Delete in dependency order. **Do it today**: the NAT gateway, ALB and RDS instance bill every hour. If you lost your variables, recover them:

```bash
export AWS_REGION=us-east-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=lab2-vpc --query "Vpcs[0].VpcId" --output text)
ALB_ARN=$(aws elbv2 describe-load-balancers --names lab2-alb --query "LoadBalancers[0].LoadBalancerArn" --output text)
TG_ARN=$(aws elbv2 describe-target-groups --names lab2-app-tg --query "TargetGroups[0].TargetGroupArn" --output text)
NAT_ID=$(aws ec2 describe-nat-gateways --filter Name=vpc-id,Values=$VPC_ID Name=state,Values=available \
  --query "NatGateways[0].NatGatewayId" --output text)
EIP_ALLOC=$(aws ec2 describe-addresses --filters Name=tag:Name,Values=lab2-nat-eip --query "Addresses[0].AllocationId" --output text)
TOPIC_ARN=arn:aws:sns:us-east-1:$(aws sts get-caller-identity --query Account --output text):lab2-alerts
```

**Step 1: start deleting the database first** (it is the slowest). The managed master secret is deleted with it.

```bash
aws rds delete-db-instance --db-instance-identifier lab2-db \
  --skip-final-snapshot --delete-automated-backups
```

`--skip-final-snapshot` is right for a lab. In production you would take the final snapshot.

**Step 2: alarms and SNS.**

```bash
aws cloudwatch delete-alarms --alarm-names lab2-alb-5xx lab2-unhealthy-hosts lab2-rds-cpu
aws sns delete-topic --topic-arn $TOPIC_ARN
```

**Step 3: Route 53 record** (only if you did Part 9): rerun Part 9's `change-resource-record-sets` with `"Action": "DELETE"` and the same record set.

**Step 4: the Auto Scaling group and its instances.**

```bash
APP_IIDS=$(aws ec2 describe-instances --filters Name=tag:Project,Values=lab2 \
  Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query "Reservations[].Instances[].InstanceId" --output text)
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name lab2-app-asg --force-delete
[ -n "$APP_IIDS" ] && aws ec2 wait instance-terminated --instance-ids $APP_IIDS
aws ec2 delete-launch-template --launch-template-name lab2-app
```

`--force-delete` terminates the instances along with the group (and deletes the scaling policy).

**Step 5: the load balancer, then the target group.**

```bash
aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN     # also deletes its listener
aws elbv2 wait load-balancers-deleted --load-balancer-arns $ALB_ARN
aws elbv2 delete-target-group --target-group-arn $TG_ARN
```

**Step 6: NAT gateway, then its Elastic IP.**

```bash
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_ID
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT_ID
aws ec2 release-address --allocation-id $EIP_ALLOC
```

Releasing the EIP before the NAT gateway finishes deleting fails. A released-but-forgotten EIP doesn't exist; a kept, unattached one bills.

**Step 7: wait for the database, then its subnet group.**

```bash
aws rds wait db-instance-deleted --db-instance-identifier lab2-db
aws rds delete-db-subnet-group --db-subnet-group-name lab2-db-subnets
```

**Step 8: IAM.**

```bash
aws iam remove-role-from-instance-profile --instance-profile-name lab2-app-profile --role-name lab2-app-role
aws iam delete-instance-profile --instance-profile-name lab2-app-profile
aws iam detach-role-policy --role-name lab2-app-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role-policy --role-name lab2-app-role --policy-name ReadLab2DbSecret
aws iam delete-role --role-name lab2-app-role
```

**Step 9: security groups**, in reverse chain order (a group can't be deleted while another group's rule references it, or while an ENI still uses it).

```bash
for name in lab2-db lab2-app lab2-alb; do
  SG=$(aws ec2 describe-security-groups --filters Name=vpc-id,Values=$VPC_ID Name=group-name,Values=$name \
    --query "SecurityGroups[0].GroupId" --output text)
  aws ec2 delete-security-group --group-id $SG && echo "deleted $name"
done
```

If `lab2-alb` reports `DependencyViolation`, the ALB's network interfaces are still being released: wait a minute and rerun.

**Step 10: subnets, route tables, internet gateway, VPC.**

```bash
for s in $(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID --query "Subnets[].SubnetId" --output text); do
  aws ec2 delete-subnet --subnet-id $s
done
for rt in $(aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID \
    Name=tag:Name,Values=lab2-rt-public,lab2-rt-app,lab2-rt-db \
    --query "RouteTables[].RouteTableId" --output text); do
  aws ec2 delete-route-table --route-table-id $rt
done
IGW_ID=$(aws ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values=$VPC_ID \
  --query "InternetGateways[0].InternetGatewayId" --output text)
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
aws ec2 delete-vpc --vpc-id $VPC_ID
```

Deleting the subnets removes their route table associations, so the three custom route tables can then be deleted; the main route table is deleted with the VPC.

**Step 11: verify nothing is left.**

```bash
aws resourcegroupstaggingapi get-resources --tag-filters Key=Project,Values=lab2 \
  --query "ResourceTagMappingList[].ResourceARN"            # may lag; rerun later
aws ec2 describe-nat-gateways --filter Name=tag:Project,Values=lab2 \
  --query "NatGateways[?State!='deleted'].NatGatewayId"    # []
aws ec2 describe-addresses --filters Name=tag:Project,Values=lab2 --query "Addresses[].PublicIp"   # []
aws rds describe-db-instances --query "DBInstances[?DBInstanceIdentifier=='lab2-db']"             # []
aws elbv2 describe-load-balancers --names lab2-alb 2>&1 | grep -o LoadBalancerNotFound
bash find-leftovers.sh      # the all-regions script from Foundation Chapter 15, section 3.7
cd ~ && rm -rf ~/lab2
```

Check Cost Explorer tomorrow: the lab should show up as well under a dollar or two, split mostly across NAT gateway, ELB and RDS.

---

## 9. Reflection questions

1. Trace one request from the browser to the database and back. Name every security group rule and route table entry it passes, and which subnet tier each hop lives in.
2. Your health check deliberately ignores the database. Describe exactly what would have happened during Part 8b if `/health` had returned 500 whenever the database was unreachable.
3. In Part 8a the ASG launched the replacement in the same AZ as the victim. Why? What would happen to your availability if both instances ended up in one AZ and that AZ failed?
4. The lab has one NAT gateway. List what keeps working and what breaks if `us-east-1a` fails completely: ALB, app instances in `1b`, new launches in `1b`, the database, Session Manager.
5. During the RDS failover the endpoint name stayed the same but the IP changed. Name two client-side behaviors (connection pooling, DNS caching) that could make your real outage longer than the RDS event timestamps suggest.
6. Multi-AZ doubled the RDS cost. When is a Multi-AZ standby the right answer, and when would a read replica or Aurora be better? What does neither protect you from? (Hint: `DROP TABLE`.)
7. The NAT gateway was the most expensive item in the lab. Which Chapter 02 feature removes it for this workload, and what would you have to change in the user data?
8. Which of the three alarms would have woken you up for each failure in Part 8? Which failure produced no alarm at all, and should it have?

**Previous:** [Chapter 15 · CloudWatch in Depth: Logs, Dashboards and Alerting](15-cloudwatch-in-depth.md)
**Next:** [Level 3 · Professional](../03-Professional/README.md)
