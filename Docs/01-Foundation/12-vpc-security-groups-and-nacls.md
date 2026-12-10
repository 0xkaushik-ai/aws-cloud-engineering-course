# Chapter 12 · VPC Basics, Security Groups and NACLs

> **Level:** Foundation · **Time:** ~2.5 hours · **Prerequisites:** Chapters 06 (Networking basics) and 07 (EC2 fundamentals)
> **Exam relevance:** Cloud Practitioner, Domain 2 (Security and Compliance) and Domain 3 (Cloud Technology and Services)

## Learning objectives

By the end of this chapter you can:

- Explain what a VPC is and describe everything AWS puts in the default VPC.
- Tell a public subnet from a private subnet by reading its route table.
- Explain the roles of the internet gateway and route tables.
- Write security group rules, including rules that reference another security group.
- Write NACL rules with rule numbers, and explain why NACLs need ephemeral port rules.
- Choose between a security group and a NACL for a given requirement.
- Turn on VPC Flow Logs and read a flow log record.

---

## 1. Theory

### 1.1 What a VPC is

**A Virtual Private Cloud (VPC) is your own logically isolated private network inside an AWS region.** You choose its IP address range, divide it into subnets, decide how traffic is routed and which firewalls apply.

Key properties:

| Property | Detail |
|---|---|
| **Scope** | One region. A VPC spans all Availability Zones in that region. |
| **CIDR block** | An IPv4 range between `/16` (65,536 addresses) and `/28` (16 addresses), e.g. `10.0.0.0/16`. You can add secondary blocks later. |
| **Isolation** | Traffic from other customers' VPCs never reaches yours unless you explicitly connect them (peering, Transit Gateway; Associate level). |
| **Cost** | The VPC, subnets, route tables, internet gateway, security groups and NACLs are free. You pay for things like NAT gateways, public IPv4 addresses and data transfer. |

Use private address ranges from RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), and pick ranges that don't overlap with your office network or other VPCs, because overlapping ranges can never be connected later.

**Analogy:** the region is a city, the VPC is your fenced office campus, subnets are buildings, route tables are the signposts at every crossroads, the internet gateway is the main gate, security groups are the locks on each office door, and NACLs are the guards at each building entrance.

### 1.2 The default VPC

Every region in your account comes with a **default VPC**, so you can launch an EC2 instance without any networking knowledge. That's why your instances in Chapter 07 "just worked".

| Component | What AWS created |
|---|---|
| VPC | CIDR `172.31.0.0/16` |
| Subnets | One `/20` subnet (4,096 addresses) per Availability Zone |
| Internet gateway | Created and attached |
| Main route table | Route `0.0.0.0/0 → internet gateway`, so every default subnet is **public** |
| Auto-assign public IP | On, for every default subnet |
| Default security group | Allows all outbound; allows inbound only from members of the same group |
| Default NACL | Allows all inbound and all outbound traffic |

The default VPC is fine for learning and for this level's labs. Production workloads normally use custom VPCs with private subnets (Associate level, Chapter 01). If you delete the default VPC by accident, recreate it with `aws ec2 create-default-vpc`.

### 1.3 Subnets: public vs private

A **subnet** is a slice of the VPC's CIDR range that lives in **exactly one Availability Zone**. AWS reserves **5 addresses** in every subnet: the network address, the VPC router (`.1`), the DNS server (`.2`), one reserved for future use (`.3`) and the broadcast address (last). A `/24` subnet therefore gives you 251 usable addresses, not 256.

There is no "public" checkbox on a subnet. The difference is entirely in routing:

| | Public subnet | Private subnet |
|---|---|---|
| Route table has `0.0.0.0/0 → igw-...` | Yes | No |
| Instances can have public IPs | Yes, and they're reachable (if security rules allow) | A public IP would be useless: no route to the internet |
| Typical contents | Load balancers, bastion hosts, NAT gateways, small single-server web apps | Application servers, databases, caches, internal services |
| Outbound internet access | Direct, via the internet gateway | Only through a NAT gateway in a public subnet (paid; Associate level) |

**Rule of thumb:** a subnet is public if, and only if, its route table sends internet-bound traffic to an internet gateway.

### 1.4 The internet gateway

An **internet gateway (IGW)** is a horizontally scaled, highly available VPC component that connects the VPC to the internet. It has no bandwidth limit you need to plan for and no cost of its own. It does two jobs:

1. It is the **target** in route tables for internet-bound traffic.
2. It performs **one-to-one NAT** between an instance's private IP and its public IP (or Elastic IP).

For an instance to be reachable from the internet, **all four** must be true:

```
1. The VPC has an internet gateway attached
2. The subnet's route table has 0.0.0.0/0 -> igw-xxxx
3. The instance has a public IPv4 address or Elastic IP
4. The security group and the NACL both allow the traffic
```

Forget any one of them and the connection silently times out. This checklist solves most "I can't reach my instance" problems.

Since February 2024 AWS charges **$0.005 per hour for every public IPv4 address** (about $3.60 a month), whether in use or not. The Free Tier covers 750 hours a month of public IPv4 for EC2 in the first year on legacy accounts.

### 1.5 Route tables

A **route table** is a list of rules that tells the VPC router where to send packets, based on destination.

```
Destination     Target         Meaning
10.0.0.0/16     local          Traffic inside the VPC stays inside (always present, can't be deleted)
0.0.0.0/0       igw-0abc123    Everything else goes to the internet gateway
```

How route tables work:

- **Longest prefix match:** the most specific route wins. A packet for `10.0.2.15` matches `10.0.0.0/16` (local) rather than `0.0.0.0/0`.
- Every VPC has one **main route table**. Subnets without an explicit association use it.
- Each subnet is associated with **exactly one** route table; one route table can serve many subnets.
- **Best practice:** leave the main route table private (only the `local` route) and create a separate "public" route table that you associate explicitly. Then any new subnet is private by default, which is the safe failure mode.

### 1.6 Security groups: the stateful instance firewall

A **security group (SG)** is a virtual firewall attached to an **elastic network interface (ENI)**, so in practice to an instance, RDS database, load balancer or Lambda function in a VPC.

| Behaviour | Detail |
|---|---|
| **Allow rules only** | You can't write a deny rule. Anything not allowed is denied. |
| **Stateful** | If inbound traffic is allowed, the response goes back out automatically, regardless of outbound rules (and vice versa). |
| **Evaluated together** | All rules are evaluated; order doesn't matter. If any rule allows, the traffic passes. |
| **Defaults for a new SG** | No inbound rules (deny everything in), one outbound rule allowing all traffic. |
| **Scope** | Belongs to one VPC. Up to 5 SGs per network interface by default; up to 60 inbound and 60 outbound rules per SG. |
| **Changes** | Take effect immediately on existing connections' new packets. No reboot. |

A rule has: **protocol** (TCP, UDP, ICMP or all), **port range**, and **source** (for inbound) or **destination** (for outbound). The source can be:

- An IPv4 CIDR, e.g. `203.0.113.10/32` (one address) or `0.0.0.0/0` (anyone).
- An IPv6 CIDR, e.g. `::/0`.
- A **managed prefix list**, e.g. AWS's list of CloudFront IP ranges.
- **Another security group**. This is the most powerful feature.

#### Security group references

Instead of allowing an IP range, a rule can say "allow traffic from any network interface that has security group X attached".

```
     Internet
        │  TCP 443 from 0.0.0.0/0
        ▼
  ┌──────────────┐
  │   sg-web     │  web servers (any number, any IP)
  └──────┬───────┘
         │  TCP 3306 from sg-web   (a reference, not an IP)
         ▼
  ┌──────────────┐
  │   sg-db      │  MySQL database
  └──────────────┘
```

Why this matters: web servers come and go with Auto Scaling, and their IPs change. A rule that references `sg-web` keeps working for every current and future web server without edits, and it can never accidentally allow some other machine that happens to sit in the same IP range. This **SG chaining** pattern is the standard way to build tiers, and you'll use it for RDS in Chapter 13.

### 1.7 Network ACLs: the stateless subnet firewall

A **network access control list (NACL)** is a firewall at the **subnet boundary**. Every subnet is associated with exactly one NACL.

| Behaviour | Detail |
|---|---|
| **Allow and deny rules** | You can explicitly block an IP range, which SGs can't do. |
| **Stateless** | Return traffic is not automatically allowed. You must write rules for both directions. |
| **Numbered rules, in order** | Rules are evaluated from the lowest number up. The **first match wins** and evaluation stops. |
| **Final rule `*`** | An implicit deny-all at the end of each direction that you can't remove. |
| **Default NACL** | Allows all inbound and outbound traffic (rule 100 allow, then `*` deny). |
| **New custom NACL** | Denies everything in both directions until you add rules. |
| **Limits** | 20 inbound and 20 outbound rules by default (adjustable to 40). |

Leave gaps between rule numbers (100, 110, 120...) so you can insert a rule later.

#### Ephemeral ports: why stateless is tricky

When a browser connects to your web server on port 80, the *client* side of the connection uses a random high port called an **ephemeral port**. The server's response goes back to that port.

```
Client 198.51.100.7:52814  ──── TCP to port 80 ────►  Server 10.0.1.20:80
Client 198.51.100.7:52814  ◄─── response from 80 ───  Server 10.0.1.20:80
```

A security group remembers the connection and lets the response out. A NACL doesn't remember anything, so you need an **outbound** rule allowing traffic to ports **1024-65535** (the range that covers Linux, Windows, NAT gateways and ELB clients). The same applies in reverse: if your instance runs `dnf update`, the NACL must allow **inbound** 1024-65535 for the replies.

A working NACL for a public web subnet:

| Direction | Rule # | Protocol | Port range | Source / Destination | Action |
|---|---|---|---|---|---|
| Inbound | 100 | TCP | 80 | 0.0.0.0/0 | ALLOW |
| Inbound | 110 | TCP | 443 | 0.0.0.0/0 | ALLOW |
| Inbound | 120 | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW (replies to outbound requests) |
| Inbound | * | All | All | 0.0.0.0/0 | DENY |
| Outbound | 100 | TCP | 80 | 0.0.0.0/0 | ALLOW (package downloads) |
| Outbound | 110 | TCP | 443 | 0.0.0.0/0 | ALLOW |
| Outbound | 120 | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW (replies to web clients) |
| Outbound | * | All | All | 0.0.0.0/0 | DENY |

To block an attacker at `192.0.2.0/24`, add inbound rule **90** DENY for that range. Its number is lower than 100, so it's evaluated first.

### 1.8 Security groups vs NACLs

| | Security group | Network ACL |
|---|---|---|
| Operates at | Network interface (instance level) | Subnet boundary |
| State | **Stateful** | **Stateless** |
| Rule types | Allow only | Allow and deny |
| Rule evaluation | All rules, any match allows | In number order, first match wins |
| Can reference other SGs | Yes | No, CIDRs only |
| Default for new one | Deny all in, allow all out | Deny all in and out |
| Applies to | Only resources you attach it to | Every resource in the subnet, automatically |
| Typical use | Primary firewall for every workload | Coarse guardrails, blocking specific IP ranges |

```
Packet from the internet to an instance:

 Internet ─► IGW ─► Route table ─► [ NACL inbound ] ─► Subnet ─► [ SG inbound ] ─► Instance
                                    stateless,          stateful,
                                    rules in order      all rules
```

**In practice:** do your real filtering with security groups. Leave NACLs at their defaults unless you have a specific need such as blocking an IP range or a compliance rule for subnet-level controls. Most people who customize NACLs at the start break their own traffic by forgetting ephemeral ports.

### 1.9 VPC Flow Logs

**VPC Flow Logs** capture metadata about IP traffic going to and from network interfaces: who talked to whom, on which port, and whether it was accepted or rejected. They don't capture packet contents.

- Can be enabled on a **VPC**, a **subnet** or a single **network interface**.
- Traffic type: `ACCEPT`, `REJECT` or `ALL`.
- Destinations: **CloudWatch Logs**, **S3** or **Amazon Data Firehose**.
- Records are aggregated over an interval (10 minutes by default, or 1 minute) and appear several minutes after the traffic.
- Cost: you pay for log ingestion and storage at the destination (vended log rates), not for the flow log itself.

A record in the default format:

```
2 123456789012 eni-0a1b2c3d4e5f67890 198.51.100.7 10.0.1.20 52814 22 6 3 180 1733846400 1733846460 REJECT OK
│ │            │                     │            │         │     │  │ │ │   │          │          │      └ log status
│ │            │                     │            │         │     │  │ │ │   │          │          └ action
│ │            │                     │            │         │     │  │ │ │   start      end (Unix time)
│ │            │                     │            │         │     │  │ │ └ bytes
│ │            │                     │            │         │     │  │ └ packets
│ │            │                     │            │         │     │  └ protocol (6 = TCP)
│ │            │                     │            │         │     └ destination port
│ │            │                     │            │         └ source port
│ │            │                     │            └ destination address
│ │            │                     └ source address
│ │            └ network interface
│ └ account
└ version
```

This line shows someone at `198.51.100.7` trying to SSH (port 22) to your instance and being **rejected** by a security group or NACL. Flow logs answer "is my traffic even arriving, and which firewall is dropping it?"

---

## 2. Real-world scenario

### "PetPortal" and the database on the internet

**The company:** PetPortal is a veterinary appointment-booking startup with 6 engineers. Its app runs on 3 EC2 instances and a self-managed MySQL server on a fourth instance, all in the default VPC.

**The problem:**

- A security scan found the MySQL instance's security group allowed `3306` from `0.0.0.0/0` "temporarily, for debugging", eight months ago.
- Its logs showed ~40,000 failed MySQL login attempts per day from the internet.
- The SSH port 22 was also open to `0.0.0.0/0` on all 4 instances.
- When the team tried to lock things down by IP, Auto Scaling replaced a web server, its IP changed, and the app lost its database connection for 25 minutes.
- A single IP range from a botnet was hammering the login page with ~200 requests per second.

**The solution:**

| Problem | Fix | Feature used |
|---|---|---|
| DB open to the internet | `sg-db` allows `3306` only from `sg-web` | SG-to-SG reference |
| Changing web server IPs | References follow SG membership, not IPs | SG-to-SG reference |
| SSH open to the world | Removed all port 22 rules; admins use Session Manager (Chapter 08) | Least-privilege SG rules |
| Botnet range | NACL inbound rule 90 DENY `192.0.2.0/24` on the public subnets | NACL explicit deny |
| No visibility | VPC Flow Logs (REJECT only) sent to S3 | Flow Logs |
| DB in a public subnet | Moved the DB to a subnet with no IGW route | Private subnet |

**Outcome:** failed MySQL logins dropped from 40,000 a day to zero, because the packets never reach the database. The next Auto Scaling event caused no outage. Flow logs showed the botnet's traffic being rejected at the subnet edge before it consumed any server CPU.

**Lesson:** identify traffic by *role* (security group) instead of by *address* wherever you can. Use NACLs as a coarse block list, not as your main firewall.

---

## 3. Commands

All commands use `us-east-1`. Set it once for your shell:

```bash
export AWS_REGION=us-east-1
```

### 3.1 Inspect the default VPC

```bash
aws ec2 describe-vpcs \
  --filters Name=is-default,Values=true \
  --query "Vpcs[0].{VpcId:VpcId,Cidr:CidrBlock}" \
  --output table
```

- `--filters Name=is-default,Values=true`: return only the default VPC.
- `--query`: keep only the ID and CIDR.

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query "Vpcs[0].VpcId" --output text)

aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=$VPC_ID \
  --query "Subnets[].{Id:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,PublicIP:MapPublicIpOnLaunch}" \
  --output table
```

```
------------------------------------------------------------------------
|                            DescribeSubnets                           |
+------------+--------------------+-----------+------------------------+
|     AZ     |       Cidr         | PublicIP  |          Id            |
+------------+--------------------+-----------+------------------------+
|  us-east-1a|  172.31.0.0/20     |  True     |  subnet-0a1b2c3d4e5f6a7b8|
|  us-east-1b|  172.31.80.0/20    |  True     |  subnet-0b2c3d4e5f6a7b8c9|
...
```

### 3.2 Inspect route tables and the internet gateway

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=$VPC_ID \
  --query "RouteTables[].Routes[]" --output table

aws ec2 describe-internet-gateways \
  --filters Name=attachment.vpc-id,Values=$VPC_ID \
  --query "InternetGateways[].InternetGatewayId" --output text
```

- `Name=attachment.vpc-id`: find IGWs attached to that VPC.

### 3.3 Build a VPC with a public subnet

```bash
NEW_VPC=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab12-vpc}]' \
  --query Vpc.VpcId --output text)
```

- `--cidr-block`: the VPC's IPv4 range.
- `--tag-specifications`: tag at creation so you can find it later.

```bash
PUB_SUBNET=$(aws ec2 create-subnet --vpc-id $NEW_VPC \
  --cidr-block 10.0.1.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab12-public}]' \
  --query Subnet.SubnetId --output text)

IGW_ID=$(aws ec2 create-internet-gateway \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $NEW_VPC

RT_ID=$(aws ec2 create-route-table --vpc-id $NEW_VPC \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_ID \
  --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RT_ID --subnet-id $PUB_SUBNET

aws ec2 modify-subnet-attribute --subnet-id $PUB_SUBNET --map-public-ip-on-launch
```

- `create-route --gateway-id`: send `0.0.0.0/0` to the IGW. This is what makes the subnet public.
- `associate-route-table`: attach the route table to the subnet (returns an `AssociationId` you need for cleanup).
- `--map-public-ip-on-launch`: instances launched here get a public IP automatically.

### 3.4 Security groups

```bash
WEB_SG=$(aws ec2 create-security-group --group-name lab12-web \
  --description "Web tier" --vpc-id $NEW_VPC --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
```

- `--protocol tcp --port 80 --cidr 0.0.0.0/0`: allow HTTP from anyone. `--port` also accepts a range like `8000-8100`.

**SG-to-SG reference:**

```bash
DB_SG=$(aws ec2 create-security-group --group-name lab12-db \
  --description "Database tier" --vpc-id $NEW_VPC --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 3306 --source-group $WEB_SG
```

- `--source-group`: allow traffic from anything carrying `$WEB_SG`, instead of a CIDR.

**Rules with descriptions** need the longer `--ip-permissions` form:

```bash
aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --ip-permissions 'IpProtocol=tcp,FromPort=443,ToPort=443,IpRanges=[{CidrIp=0.0.0.0/0,Description="HTTPS from anywhere"}]'
```

**List and remove rules:**

```bash
aws ec2 describe-security-group-rules \
  --filters Name=group-id,Values=$WEB_SG \
  --query "SecurityGroupRules[].{Id:SecurityGroupRuleId,Egress:IsEgress,Proto:IpProtocol,From:FromPort,To:ToPort,Cidr:CidrIpv4,SrcSG:ReferencedGroupInfo.GroupId}" \
  --output table

aws ec2 revoke-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 443 --cidr 0.0.0.0/0
```

**Find any security group in the region open to the world on SSH:**

```bash
aws ec2 describe-security-groups \
  --filters Name=ip-permission.from-port,Values=22 Name=ip-permission.cidr,Values=0.0.0.0/0 \
  --query "SecurityGroups[].{Id:GroupId,Name:GroupName}" --output table
```

### 3.5 Network ACLs

```bash
NACL_ID=$(aws ec2 create-network-acl --vpc-id $NEW_VPC \
  --query NetworkAcl.NetworkAclId --output text)

aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --ingress \
  --rule-number 100 --protocol tcp --port-range From=80,To=80 \
  --cidr-block 0.0.0.0/0 --rule-action allow

aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --egress \
  --rule-number 100 --protocol tcp --port-range From=1024,To=65535 \
  --cidr-block 0.0.0.0/0 --rule-action allow

aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --ingress \
  --rule-number 90 --protocol -1 \
  --cidr-block 192.0.2.0/24 --rule-action deny
```

- `--ingress` / `--egress`: direction of the rule.
- `--rule-number`: evaluation order; lowest first.
- `--protocol`: `tcp`, `udp`, `icmp`, a protocol number, or `-1` for all (no port range then).
- `--port-range From=,To=`: required for TCP and UDP.
- `--rule-action`: `allow` or `deny`.

A subnet is always associated with exactly one NACL, so you *replace* the association rather than add one:

```bash
ASSOC_ID=$(aws ec2 describe-network-acls \
  --filters Name=association.subnet-id,Values=$PUB_SUBNET \
  --query "NetworkAcls[0].Associations[?SubnetId=='$PUB_SUBNET'].NetworkAclAssociationId" \
  --output text)

aws ec2 replace-network-acl-association --association-id $ASSOC_ID --network-acl-id $NACL_ID
```

### 3.6 VPC Flow Logs to S3

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
FLOW_BUCKET=lab12-flowlogs-$ACCOUNT_ID
aws s3 mb s3://$FLOW_BUCKET

aws ec2 create-flow-logs --resource-type VPC --resource-ids $NEW_VPC \
  --traffic-type ALL \
  --log-destination-type s3 \
  --log-destination arn:aws:s3:::$FLOW_BUCKET \
  --max-aggregation-interval 60
```

- `--resource-type VPC --resource-ids`: what to monitor (`Subnet` and `NetworkInterface` also work).
- `--traffic-type`: `ACCEPT`, `REJECT` or `ALL`.
- `--log-destination-type s3 --log-destination`: the bucket ARN. AWS adds the needed bucket policy for you; no IAM role required for S3.
- `--max-aggregation-interval 60`: 1-minute records (default is 600).

### 3.7 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws ec2 describe-vpcs` / `create-vpc` / `delete-vpc` | Inspect, create, delete VPCs |
| `aws ec2 create-default-vpc` | Recreate a deleted default VPC |
| `aws ec2 describe-subnets` / `create-subnet` / `delete-subnet` | Manage subnets |
| `aws ec2 modify-subnet-attribute --map-public-ip-on-launch` | Auto-assign public IPs |
| `aws ec2 create-internet-gateway` / `attach-` / `detach-` / `delete-internet-gateway` | Manage the IGW |
| `aws ec2 create-route-table` / `create-route` / `associate-route-table` | Routing |
| `aws ec2 create-security-group` / `delete-security-group` | Manage SGs |
| `aws ec2 authorize-security-group-ingress` / `revoke-security-group-ingress` | Add/remove inbound rules |
| `aws ec2 describe-security-group-rules` | List rules with their IDs |
| `aws ec2 create-network-acl` / `create-network-acl-entry` / `replace-network-acl-association` | Manage NACLs |
| `aws ec2 create-flow-logs` / `describe-flow-logs` / `delete-flow-logs` | VPC Flow Logs |

---

## 4. Hands-on lab

**Goal:** build a small VPC by hand, protect it with a security group chain and a custom NACL, and turn on flow logs. Everything here is free except a few cents of S3 storage.

1. Run section 3.1 and 3.2 against your default VPC. Write down its CIDR, the number of subnets, and the IGW ID. Confirm every subnet shows `PublicIP: True`.
2. Run section 3.3 to create `lab12-vpc` with one public subnet. Then create a second subnet `10.0.2.0/24` in `us-east-1b` **without** associating it with your route table, and save its ID as `PRIV_SUBNET`.
3. Run `aws ec2 describe-route-tables --filters Name=vpc-id,Values=$NEW_VPC --output table`. Explain why `PRIV_SUBNET` is private (it uses the main route table, which has only the `local` route).
4. Run section 3.4 to create `lab12-web` and `lab12-db`. List the DB group's rules and confirm the source is `sg-...`, not a CIDR.
5. Run section 3.5 to create the custom NACL, add the three entries, and associate it with the public subnet. Then answer: an instance in this subnet runs `curl https://example.com`. Would it work? (Hint: check outbound 443 and inbound ephemeral ports.) Add the rules needed to make it work.
6. Run section 3.6 to enable flow logs, then `aws ec2 describe-flow-logs --filter Name=resource-id,Values=$NEW_VPC` and confirm `FlowLogStatus` is `ACTIVE`. Save the flow log ID as `FLOW_ID`.
7. *(Optional, small EC2 cost)* Launch a `t3.micro` into the public subnet with `lab12-web`, try to SSH to it (it will time out), wait 10 minutes, then download a log file with `aws s3 cp s3://$FLOW_BUCKET/ . --recursive` and find your `REJECT` record for port 22. Terminate the instance afterwards.

## 5. Cleanup

Delete in dependency order. Run in the same shell (or re-set the variables first).

```bash
# Flow logs and their bucket
aws ec2 delete-flow-logs --flow-log-ids $FLOW_ID
aws s3 rb s3://$FLOW_BUCKET --force

# Security groups (DB first, because it references WEB)
aws ec2 delete-security-group --group-id $DB_SG
aws ec2 delete-security-group --group-id $WEB_SG

# Subnets (this also removes their route table and NACL associations)
aws ec2 delete-subnet --subnet-id $PUB_SUBNET
aws ec2 delete-subnet --subnet-id $PRIV_SUBNET

# Custom NACL and route table
aws ec2 delete-network-acl --network-acl-id $NACL_ID
aws ec2 delete-route-table --route-table-id $RT_ID

# Internet gateway
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $NEW_VPC
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# The VPC itself (removes its main route table, default NACL and default SG)
aws ec2 delete-vpc --vpc-id $NEW_VPC
```

If `delete-vpc` fails with `DependencyViolation`, something is still inside: check for leftover instances or network interfaces with `aws ec2 describe-network-interfaces --filters Name=vpc-id,Values=$NEW_VPC`. Do **not** delete your default VPC.

## 6. Common mistakes

- **Opening `0.0.0.0/0` on SSH, RDP or database ports.** Use Session Manager for shell access and SG references for databases.
- **Forgetting ephemeral ports on NACLs.** Inbound 80 is allowed, the response is dropped on the way out, and the site "hangs".
- **Expecting a deny rule in a security group.** SGs only allow. To block a specific IP, use a NACL.
- **Wrong NACL rule order.** A rule 100 ALLOW `0.0.0.0/0` before a rule 200 DENY means the deny never fires. Lower numbers win.
- **Calling a subnet "public" because instances have public IPs.** Without a `0.0.0.0/0 → igw` route, the public IP is useless.
- **Overlapping CIDRs.** Two VPCs both using `10.0.0.0/16` can never be peered. Plan ranges early.
- **Editing the default security group.** Many tools attach it automatically. Create purpose-specific SGs instead.

## 7. Review questions

1. Which four conditions must all be true for an EC2 instance to be reachable from the internet?
2. What makes a subnet public?
3. A security group allows inbound TCP 80 and has no outbound rules at all. Will HTTP responses reach the client? Why?
4. A NACL has inbound rule 100 ALLOW TCP 80 from `0.0.0.0/0` and rule 200 DENY all from `203.0.113.0/24`. Can `203.0.113.50` reach port 80? How do you fix it?
5. Why is referencing a security group better than allowing the web servers' IP addresses in the database's security group?
6. Name two things you can do with a NACL that you can't do with a security group.
7. A flow log record ends with `REJECT OK` and shows destination port 3306. What does it tell you?

<details>
<summary>Answers</summary>

1. The VPC has an internet gateway attached; the subnet's route table sends `0.0.0.0/0` to it; the instance has a public IPv4 or Elastic IP; and both the security group and the NACL allow the traffic.
2. Its associated route table has a route to an internet gateway.
3. Yes. Security groups are stateful: responses to allowed inbound traffic are allowed out automatically.
4. Yes, because rule 100 matches first and evaluation stops. Renumber the deny to a number lower than 100 (for example 90).
5. IPs change when instances are replaced; an SG reference automatically covers every current and future instance in that group and nothing else.
6. Write explicit deny rules (e.g. block an IP range), and apply rules to every resource in a subnet without attaching anything to each resource.
7. Something tried to connect to MySQL on that interface and the connection was blocked by a security group or NACL. The record itself was logged successfully (`OK`).

</details>

## Key takeaways

- A VPC is your private network in one region; subnets live in one AZ each.
- **Public vs private is decided by the route table**, not by a setting on the subnet.
- Security groups are **stateful, allow-only** and attach to interfaces; they're your main firewall.
- NACLs are **stateless, ordered, allow-and-deny** and attach to subnets; remember ephemeral ports.
- Reference security groups instead of IP addresses wherever you can.
- Flow logs show which traffic was accepted or rejected, so you can tell whether a firewall is the problem.

**Previous:** [Chapter 11 · S3 Security and Static Website Hosting](11-s3-security-and-static-websites.md)
**Next:** [Chapter 13 · Databases with RDS](13-databases-with-rds.md)
