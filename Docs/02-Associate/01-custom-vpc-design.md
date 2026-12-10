# Chapter 01 · Custom VPC Design

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Foundation 06 · Networking Basics](../01-Foundation/06-networking-basics.md), [Foundation 12 · VPC Basics, Security Groups and NACLs](../01-Foundation/12-vpc-security-groups-and-nacls.md), [Foundation 15 · Pricing, Billing and Cost Control](../01-Foundation/15-pricing-billing-and-cost-control.md)
> **Exam relevance:** SAA-C03 Domain 1 (Secure Architectures), Domain 2 (Resilient Architectures) and Domain 4 (Cost-Optimized Architectures); SOA-C02 Domain 5 (Networking and Content Delivery)

## Learning objectives

By the end of this chapter you can:

- Plan a VPC CIDR and a subnet layout that will not have to be redone in two years.
- Explain the difference between public, private and isolated subnets, and decide which tier goes where.
- Spread a VPC across two or more Availability Zones and explain what fails when you don't.
- Choose between one NAT gateway per AZ and a single shared NAT gateway, and put a number on the cost of each.
- Design route tables so that each subnet tier has exactly the paths it needs and no more.
- Add IPv6 to a VPC and give private subnets outbound-only IPv6 with an egress-only internet gateway.
- Explain DHCP options sets and the two VPC DNS attributes.
- Build the whole thing from the AWS CLI, and tear it down again in the right order.

---

## 1. Theory

In Foundation chapter 12 you built a VPC with one public subnet. That's enough to run a website, but not enough to keep one running. A production VPC has to survive the loss of an Availability Zone, keep databases unreachable from the internet, let private servers download patches, leave room for growth, and avoid colliding with every other network the company will ever connect to. This chapter is about designing for all of that up front, because a VPC's primary CIDR cannot be changed after creation.

### 1.1 Design goals for a production VPC

| Goal | What it means in practice |
|---|---|
| **High availability** | Every tier has a subnet in at least two AZs; nothing depends on a single AZ |
| **Least exposure** | Only load balancers and NAT gateways live in public subnets; databases have no route to the internet at all |
| **Room to grow** | Address space reserved for future AZs, tiers and services (EKS pods eat IPs fast) |
| **Non-overlapping** | The CIDR does not clash with on-premises, other VPCs, partner networks or Docker defaults |
| **Predictable cost** | You know what the NAT gateways, public IPv4 addresses and cross-AZ traffic will cost before you build |
| **Readable** | Someone else can look at a CIDR and know which AZ and tier it belongs to |

### 1.2 CIDR planning

A VPC gets a primary IPv4 block between **/16** (65,536 addresses) and **/28** (16 addresses). You can add secondary CIDR blocks later (the number allowed is a quota; check the current value), but you can never change or shrink the primary one. Most teams use a /16 per VPC unless they are carving up a large shared address plan, in which case a /19 or /20 per VPC is common.

**Use private (RFC 1918) ranges:**

| Range | Size | Notes |
|---|---|---|
| `10.0.0.0/8` | 16.7 million addresses | The usual choice; room for 256 non-overlapping /16 VPCs |
| `172.16.0.0/12` | 1 million addresses | Avoid `172.17.0.0/16`: it is Docker's default bridge network, and instances running Docker can't reach anything in that range |
| `192.168.0.0/16` | 65,536 addresses | Common on home and office networks, so VPN users collide with it |

`100.64.0.0/10` (carrier-grade NAT space) is also allowed and is often added as a secondary CIDR for container pod networking.

**Rules that save you later:**

1. **Never reuse `10.0.0.0/16` everywhere.** Every tutorial uses it, so every account has one. Two VPCs with overlapping CIDRs can never be peered or routed together (chapter 02).
2. **Keep an IP address plan** (a spreadsheet, or Amazon VPC IP Address Manager in larger organizations) with one row per VPC: account, region, environment, CIDR.
3. **Size subnets for the busiest tier.** Web servers behind a load balancer need few IPs; Lambda in a VPC, EKS pods and interface endpoints need many.
4. **Leave gaps.** Allocate for three AZs even if you use two today.

#### Five reserved addresses per subnet

AWS reserves five addresses in every subnet. In `10.20.1.0/24`:

| Address | Reserved for |
|---|---|
| `10.20.1.0` | Network address |
| `10.20.1.1` | The VPC router |
| `10.20.1.2` | The Amazon-provided DNS server (always VPC base + 2) |
| `10.20.1.3` | Reserved for future use |
| `10.20.1.255` | Broadcast (VPCs don't support broadcast, but the address is still reserved) |

So a /24 gives 251 usable addresses, a /20 gives 4,091 and a /28 only 11.

#### A worked subnet plan

For a VPC `10.20.0.0/16` in us-east-1, three tiers, room for three AZs:

| Tier | us-east-1a | us-east-1b | us-east-1c (reserved) | Size | Why that size |
|---|---|---|---|---|---|
| Public | `10.20.0.0/24` | `10.20.1.0/24` | `10.20.2.0/24` | 251 usable | Only load balancers and NAT gateways |
| Private (app) | `10.20.16.0/20` | `10.20.32.0/20` | `10.20.48.0/20` | 4,091 usable | App servers, containers, Lambda ENIs |
| Isolated (data) | `10.20.64.0/24` | `10.20.65.0/24` | `10.20.66.0/24` | 251 usable | Databases and caches |
| Spare | `10.20.128.0/17` | | | 32,768 | Future tiers, endpoints, a fourth AZ |

The pattern is readable at a glance: the third octet tells you the tier (0-15 public, 16-63 private, 64-127 data) and the AZ.

### 1.3 Three kinds of subnet

Foundation chapter 12 taught that **a subnet's route table decides whether it is public**. At Associate level you need a third category.

| Subnet type | Default route (`0.0.0.0/0`) | Reachable from the internet? | Can reach the internet? | Typical residents |
|---|---|---|---|---|
| **Public** | Internet gateway | Yes, if the resource has a public IP and the SG allows it | Yes | ALB, NLB, NAT gateway, bastion (if you must) |
| **Private** | NAT gateway | No | Outbound only, via NAT | App servers, ECS tasks, Lambda in a VPC |
| **Isolated** | None | No | No | RDS, ElastiCache, anything that only talks inside the VPC |

Isolated subnets still reach AWS services such as S3 and DynamoDB through VPC endpoints (chapter 02). An isolated database subnet is a strong control: even a compromised database host has no path to exfiltrate data to the internet.

```
                              Internet
                                  │
                          ┌───────┴────────┐
                          │ Internet GW    │
                          └───────┬────────┘
 VPC 10.20.0.0/16                 │
 ┌────────────────────────────────┼─────────────────────────────────────┐
 │        us-east-1a              │              us-east-1b             │
 │  ┌──────────────────────┐      │      ┌──────────────────────┐       │
 │  │ Public 10.20.0.0/24  │◄─────┴─────►│ Public 10.20.1.0/24  │       │
 │  │  ALB node   NAT-GW-a │             │  ALB node   NAT-GW-b │       │
 │  └──────────┬───────────┘             └──────────┬───────────┘       │
 │             │ 0.0.0.0/0 → NAT-a                  │ 0.0.0.0/0 → NAT-b │
 │  ┌──────────▼───────────┐             ┌──────────▼───────────┐       │
 │  │ Private 10.20.16.0/20│             │ Private 10.20.32.0/20│       │
 │  │  app servers         │             │  app servers         │       │
 │  └──────────┬───────────┘             └──────────┬───────────┘       │
 │             │ local only                         │ local only        │
 │  ┌──────────▼───────────┐             ┌──────────▼───────────┐       │
 │  │ Isolated 10.20.64/24 │             │ Isolated 10.20.65/24 │       │
 │  │  RDS primary         │◄───────────►│  RDS standby         │       │
 │  └──────────────────────┘             └──────────────────────┘       │
 └──────────────────────────────────────────────────────────────────────┘
```

### 1.4 Multi-AZ: why two is the minimum

An Availability Zone is one or more data centers with independent power and networking (Foundation chapter 02). AZ-wide outages are rare but real, and partial impairments (a network device, a power feed) happen more often. A design that lives in one AZ goes down with it.

- **Subnets are AZ-scoped.** A subnet can never span AZs, so "multi-AZ" means "a subnet per tier per AZ".
- **Load balancers need subnets in at least two AZs** (an ALB requires it).
- **RDS Multi-AZ needs a DB subnet group** with subnets in at least two AZs (chapter 06).
- **Auto Scaling groups** spread instances across the subnets you give them (chapter 04).

**Two AZs or three?** Two is the minimum and the cheapest. Three means that losing one AZ removes a third of your capacity instead of half, so you need less headroom. It also gives quorum-based systems (etcd, Kafka, some databases) a majority after one AZ fails. A common compromise: plan the CIDRs for three, deploy two, add the third when the business justifies it.

**AZ names vs AZ IDs.** `us-east-1a` in your account may be a different physical AZ than `us-east-1a` in another account. AWS maps names randomly per account to spread load. The stable identifier is the **AZ ID** (`use1-az1`, `use1-az2`, ...). When you coordinate across accounts (shared VPCs, PrivateLink, latency-sensitive peering), compare AZ IDs.

### 1.5 The internet gateway

The internet gateway (IGW) is a horizontally scaled, redundant, highly available VPC component. It has no bandwidth limit you can hit, no AZ, and no cost of its own. It does two things:

1. Provides a target for internet-bound routes in route tables.
2. Performs one-to-one NAT between an instance's private IPv4 and its public IPv4 or Elastic IP. (For IPv6 there is no translation; the addresses are already public.)

One IGW per VPC. You pay only for data transfer out to the internet and for public IPv4 addresses (AWS charges for every public IPv4 address, in use or idle; check the current hourly rate).

### 1.6 NAT gateways

A private-subnet instance has no public IP, so the IGW can't translate for it. A **NAT gateway** sits in a public subnet, owns an Elastic IP, and translates outbound connections from many private instances to its one public address. Responses come back; unsolicited inbound connections cannot.

```
 Private instance 10.20.17.5 ──► NAT GW (10.20.0.12 / EIP 3.91.x.x) ──► IGW ──► internet
     route: 0.0.0.0/0 → nat-...       route: 0.0.0.0/0 → igw-...
```

Key facts:

| Property | Value |
|---|---|
| Scope | **Zonal.** A NAT gateway lives in one subnet in one AZ |
| Availability | Redundant within its AZ; fails if its AZ fails |
| Bandwidth | Scales automatically to tens of Gbps (check current limits) |
| Security groups | None; control traffic with NACLs and the instances' own SGs |
| Connectivity types | `public` (needs an EIP, used for internet access) and `private` (no EIP, used to NAT between overlapping private networks via Transit Gateway or a virtual private gateway) |
| Billing | Per hour **and** per GB processed, plus normal data transfer |

**NAT instance vs NAT gateway.** Before NAT gateways existed, people ran a NAT on an EC2 instance (with source/destination check disabled). You'll still see it on exams as the "cheap but you manage it" option: you patch it, it's a single point of failure, and its bandwidth depends on the instance type. Choose the managed gateway unless cost is the overriding constraint for a tiny non-production environment.

#### One NAT gateway per AZ vs one shared NAT gateway

This is a classic design trade-off and a favorite exam scenario.

```
 Option A: one NAT per AZ (resilient)        Option B: one shared NAT (cheap)

  AZ a: private ─► NAT-a ─► IGW               AZ a: private ─► NAT-a ─► IGW
  AZ b: private ─► NAT-b ─► IGW               AZ b: private ──┘ (crosses AZ)
```

| | One NAT per AZ | Single NAT |
|---|---|---|
| Survives an AZ failure | Yes: each AZ uses its own NAT | No: if AZ a fails, AZ b loses all outbound internet |
| Hourly cost | N times the hourly rate | 1 times the hourly rate |
| Cross-AZ data charges | None (traffic stays in its AZ) | Every GB from AZ b to NAT-a pays inter-AZ transfer |
| Route tables | One private route table per AZ | One private route table can serve all AZs |
| Good for | Production | Dev, test, sandboxes |

**Putting numbers on it.** At the time of writing, a NAT gateway in us-east-1 costs roughly $0.045 per hour and $0.045 per GB processed, and inter-AZ transfer is about $0.01 per GB in each direction. These change: **check the current values on the VPC pricing page.** With those rates:

- Hours: 730 hours a month × $0.045 ≈ **$33 per NAT gateway per month**, before any data. Three AZs ≈ $99; two ≈ $66.
- Data: 2 TB a month through NAT ≈ 2,048 GB × $0.045 ≈ **$92**. That is the same whichever option you pick.
- Cross-AZ penalty for the single-NAT design: if half that traffic comes from AZ b, about 1,024 GB × $0.02 (both directions) ≈ $20.

So a second NAT gateway costs about $33 a month and saves about $20 of cross-AZ charges in this example. For production the resilience alone justifies it. For dev, a single NAT (or no NAT at all, using VPC endpoints) is the sensible choice.

**The bigger lever is NAT data processing.** Traffic to S3 and DynamoDB through a NAT gateway pays the per-GB processing fee. A free gateway endpoint (chapter 02) removes it. Teams routinely find that most of their NAT bill is S3 traffic.

AWS has also introduced a regional availability mode for NAT gateways that spans AZs automatically. It changes the "one per AZ" bookkeeping, so check the current NAT gateway documentation before you design around either model.

### 1.7 Route tables in a multi-tier VPC

Every subnet is associated with exactly one route table. If you don't associate one, the subnet uses the VPC's **main route table**. The safest pattern is: **leave the main route table with only the `local` route** (so a forgotten subnet is isolated, not public), and create explicit route tables for each tier.

The router picks the **most specific matching route** (longest prefix). The `local` route for the VPC CIDR always exists and can't be deleted, so traffic inside the VPC never goes to a NAT or IGW.

| Route table | Associated with | Routes |
|---|---|---|
| `rt-public` | Both public subnets | `10.20.0.0/16 → local`, `0.0.0.0/0 → igw`, `::/0 → igw` |
| `rt-private-a` | Private subnet in AZ a | `10.20.0.0/16 → local`, `0.0.0.0/0 → nat-a`, `::/0 → eigw` |
| `rt-private-b` | Private subnet in AZ b | `10.20.0.0/16 → local`, `0.0.0.0/0 → nat-b`, `::/0 → eigw` |
| `rt-isolated` | Both isolated subnets | `10.20.0.0/16 → local` (plus S3/DynamoDB endpoint prefix lists) |
| main (untouched) | Nothing explicitly | `10.20.0.0/16 → local` |

Note there are **two private route tables**, one per AZ, because each points at its own AZ's NAT gateway. With a single NAT, one private table is enough.

Other route targets you'll meet later: VPC peering connections and VPC endpoints (chapter 02), Transit Gateway, virtual private gateways (Senior chapter 04), network interfaces and Gateway Load Balancer endpoints (chapter 03). A route table can also be associated with an IGW itself (an **edge association**) to force inbound traffic through a firewall appliance; that's a Professional-level pattern.

### 1.8 IPv6 and the egress-only internet gateway

AWS can give your VPC an **Amazon-provided /56 IPv6 block** (you can also bring your own or use IPAM). Each subnet then gets a **/64** from it, which is 18 quintillion addresses; you will never run out. You can create dual-stack subnets (IPv4 + IPv6) or IPv6-only subnets.

Differences from IPv4 that matter for design:

| IPv4 | IPv6 |
|---|---|
| Private addresses, NAT for outbound | All addresses are globally unique; **no NAT needed** |
| Public subnet = route to IGW + public IP | Any instance with an IPv6 address and a `::/0 → igw` route is reachable from the internet (if SG/NACL allow) |
| NAT gateway for "outbound only" | **Egress-only internet gateway** for "outbound only" |
| Public IPv4 addresses are charged | IPv6 addresses carry no address charge |

The **egress-only internet gateway (EIGW)** is the IPv6 equivalent of "private subnet behind NAT", but it does no translation. It is stateful: it lets connections out and their responses back in, and blocks connections initiated from the internet. It is free (you pay only normal data transfer), highly available, and not zonal, so one per VPC serves every AZ.

```
 Private subnet (dual-stack)
   0.0.0.0/0 → nat-a     IPv4 out via NAT (per-hour and per-GB cost)
   ::/0      → eigw      IPv6 out via egress-only IGW (no NAT cost)
```

Security groups and NACLs need IPv6 rules of their own: a rule for `0.0.0.0/0` does not cover `::/0`. NAT64 and DNS64 let IPv6-only workloads reach IPv4-only services through a NAT gateway; know they exist.

### 1.9 DHCP options sets and VPC DNS attributes

When an instance boots, it gets its network settings via DHCP. A **DHCP options set** controls what it is told:

| Option | Default | Typical custom value |
|---|---|---|
| `domain-name` | `ec2.internal` in us-east-1, `<region>.compute.internal` elsewhere | `corp.example.internal` |
| `domain-name-servers` | `AmazonProvidedDNS` (the Route 53 Resolver at VPC base + 2) | Your own DNS servers, e.g. Active Directory domain controllers |
| `ntp-servers` | None (instances use the Amazon Time Sync Service at `169.254.169.123`) | Corporate NTP servers |
| `netbios-name-servers` / `netbios-node-type` | None | Legacy Windows environments |

Rules: a VPC has exactly one options set at a time; options sets are **immutable** (to change one, create a new set and associate it); existing instances pick up the new settings when their DHCP lease renews. If you replace `AmazonProvidedDNS` with your own servers, instances lose Route 53 private hosted zones and VPC endpoint private DNS unless your servers forward to the Resolver. In modern designs, keep `AmazonProvidedDNS` and use Route 53 Resolver endpoints and rules for hybrid DNS (Senior chapter 04).

Two VPC attributes control DNS:

| Attribute | Default (custom VPC) | Effect |
|---|---|---|
| `enableDnsSupport` | true | The Amazon DNS server at base + 2 answers queries |
| `enableDnsHostnames` | **false** | Instances with public IPs get public DNS names; **required** for private hosted zones and interface endpoint private DNS |

Turn both on in every custom VPC. Forgetting `enableDnsHostnames` is the most common reason an interface endpoint "doesn't work".

### 1.10 Design checklist

- [ ] CIDR registered in the IP plan and non-overlapping
- [ ] Subnets per tier in at least two AZs, sized with room to grow
- [ ] Main route table left with only `local`
- [ ] One private route table per AZ if NAT per AZ
- [ ] Isolated tier has no default route
- [ ] DNS support and DNS hostnames enabled
- [ ] Gateway endpoints for S3 and DynamoDB (chapter 02)
- [ ] Flow logs on (Foundation chapter 12)
- [ ] Tags: `Name`, `Tier`, `Environment`
- [ ] NAT strategy written down with its monthly cost

---

## 2. Real-world scenario

### "Larkspur Health" outgrows its first VPC

**The company:** Larkspur Health runs a patient booking platform. Its first VPC was built in an afternoon from a tutorial: `10.0.0.0/16`, two public subnets in one AZ, every server (web, app, PostgreSQL) with a public IP.

**The problems:**

- An AZ impairment in us-east-1 took the whole platform down for 2 hours 40 minutes.
- A security audit flagged that the database had a public IP and a route to the internet. The security group was tight, but one misconfiguration away from exposure.
- The company acquired a smaller clinic network that also used `10.0.0.0/16`. The two networks could not be connected.
- Finance asked why a new staging VPC had a $210 monthly NAT bill when staging ran only during office hours.

**The redesign:**

| Problem | Decision | Detail |
|---|---|---|
| Single-AZ outage | 3-tier layout in two AZs, CIDRs planned for three | ALB in public subnets in 1a and 1b; app ASG across both private subnets; RDS Multi-AZ across both isolated subnets |
| Database reachable in principle | Isolated data subnets | No `0.0.0.0/0` route at all; RDS has no public IP; S3 backups through a gateway endpoint |
| CIDR collision | New CIDR `10.42.0.0/16` from an IP plan | The acquired network keeps `10.0.0.0/16`; plan reserves `10.40.0.0/14` for Larkspur production |
| Production NAT resilience | One NAT gateway per AZ | About $66 per month for hours; no cross-AZ NAT traffic |
| Staging NAT bill | Single NAT gateway, S3 gateway endpoint | NAT data processing fell by 70% because most traffic was S3 artifact downloads |
| Future IPv6 clients | Dual-stack VPC, EIGW for private subnets | App servers fetch IPv6-capable updates without using the NAT |

**Outcome:** the next AZ impairment (four months later) caused a 40-second blip while the ALB stopped sending traffic to the impaired AZ. The staging NAT bill dropped from $210 to about $55 a month. The acquired clinic network was connected two weeks after the acquisition closed, through peering (chapter 02).

**Lesson:** a VPC design is cheap to get right on day one and expensive to fix later, because the primary CIDR is permanent and everything you build inherits the subnet layout.

---

## 3. Commands

All commands use `us-east-1`:

```bash
export AWS_REGION=us-east-1
```

### 3.1 Create the VPC with IPv6 and DNS enabled

```bash
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.20.0.0/16 \
  --amazon-provided-ipv6-cidr-block \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=assoc01-vpc}]' \
  --query Vpc.VpcId --output text)

aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support '{"Value":true}'
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}'
```

- `--cidr-block`: the primary IPv4 range. Permanent.
- `--amazon-provided-ipv6-cidr-block`: request a /56 from Amazon's pool.
- `modify-vpc-attribute`: accepts only **one** attribute per call, which is why there are two calls.

Read back the IPv6 block (it may take a few seconds to associate):

```bash
VPC_V6=$(aws ec2 describe-vpcs --vpc-ids $VPC_ID \
  --query "Vpcs[0].Ipv6CidrBlockAssociationSet[0].Ipv6CidrBlock" --output text)
echo $VPC_V6
```

```
2600:1f18:4a2b:7c00::/56
```

Derive /64 subnet prefixes from it. A /56 always ends in `00::/56`, so strip that and append two hex digits:

```bash
V6_BASE=${VPC_V6%00::/56}      # 2600:1f18:4a2b:7c
echo "${V6_BASE}00::/64 ${V6_BASE}01::/64"
```

(If the fourth group of your block is all zeros, AWS prints it compressed, such as `2600:1f18:4a2b::/56`, and this trick doesn't work. Write the /64s out by hand instead.)

### 3.2 Create subnets in two AZs

```bash
mk_subnet () {   # name cidr az ipv6cidr
  aws ec2 create-subnet --vpc-id $VPC_ID \
    --cidr-block $2 --availability-zone $3 ${4:+--ipv6-cidr-block $4} \
    --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$1}]" \
    --query Subnet.SubnetId --output text
}

PUB_A=$(mk_subnet assoc01-public-a   10.20.0.0/24  us-east-1a "${V6_BASE}00::/64")
PUB_B=$(mk_subnet assoc01-public-b   10.20.1.0/24  us-east-1b "${V6_BASE}01::/64")
PRIV_A=$(mk_subnet assoc01-private-a 10.20.16.0/20 us-east-1a "${V6_BASE}10::/64")
PRIV_B=$(mk_subnet assoc01-private-b 10.20.32.0/20 us-east-1b "${V6_BASE}11::/64")
DATA_A=$(mk_subnet assoc01-data-a    10.20.64.0/24 us-east-1a)
DATA_B=$(mk_subnet assoc01-data-b    10.20.65.0/24 us-east-1b)
```

- `--availability-zone`: subnets are AZ-scoped. Use `--availability-zone-id use1-az1` instead when you need the physical AZ to match another account.
- `--ipv6-cidr-block`: a /64 from the VPC's /56. The `${4:+...}` shell syntax adds the flag only when an IPv6 CIDR is passed, so the data subnets are IPv4-only.

Make new instances in public subnets get public IPv4 addresses, and dual-stack subnets assign IPv6 automatically:

```bash
for s in $PUB_A $PUB_B; do
  aws ec2 modify-subnet-attribute --subnet-id $s --map-public-ip-on-launch
done
for s in $PUB_A $PUB_B $PRIV_A $PRIV_B; do
  aws ec2 modify-subnet-attribute --subnet-id $s --assign-ipv6-address-on-creation
done
```

Check the layout:

```bash
aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
  --query "Subnets[].{Name:Tags[?Key=='Name']|[0].Value,AZ:AvailabilityZone,AZId:AvailabilityZoneId,Cidr:CidrBlock,Free:AvailableIpAddressCount}" \
  --output table
```

`AvailableIpAddressCount` shows 251 for a /24 and 4091 for a /20: the five reserved addresses are already subtracted.

### 3.3 Internet gateway and the public route table

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=assoc01-igw}]' \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

RT_PUB=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=assoc01-rt-public}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_PUB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 create-route --route-table-id $RT_PUB --destination-ipv6-cidr-block ::/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $PUB_A
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $PUB_B
```

- `--destination-ipv6-cidr-block ::/0`: the IPv6 default route. IPv4 and IPv6 routes are separate entries.

### 3.4 NAT gateways (cost money from the moment they exist)

```bash
EIP_A=$(aws ec2 allocate-address --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=assoc01-nat-a}]' \
  --query AllocationId --output text)

NAT_A=$(aws ec2 create-nat-gateway \
  --subnet-id $PUB_A \
  --allocation-id $EIP_A \
  --connectivity-type public \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=assoc01-nat-a}]' \
  --query NatGateway.NatGatewayId --output text)

aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_A
```

- `allocate-address --domain vpc`: reserve an Elastic IP for the NAT gateway.
- `--subnet-id`: must be a **public** subnet. A NAT gateway in a private subnet has no route to the IGW and silently does nothing useful.
- `--connectivity-type public`: the default; `private` creates a NAT gateway without an EIP.
- `aws ec2 wait nat-gateway-available`: blocks until the state is `available` (usually one to two minutes).

For one NAT per AZ, repeat with `$PUB_B` to create `$EIP_B` and `$NAT_B`.

### 3.5 Egress-only internet gateway and private route tables

```bash
EIGW_ID=$(aws ec2 create-egress-only-internet-gateway --vpc-id $VPC_ID \
  --query EgressOnlyInternetGateway.EgressOnlyInternetGatewayId --output text)

for AZ in a b; do
  RT=$(aws ec2 create-route-table --vpc-id $VPC_ID \
    --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=assoc01-rt-private-$AZ}]" \
    --query RouteTable.RouteTableId --output text)
  eval RT_PRIV_$AZ=$RT
done

aws ec2 create-route --route-table-id $RT_PRIV_a --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_A
aws ec2 create-route --route-table-id $RT_PRIV_b --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_A   # use $NAT_B for one NAT per AZ
for RT in $RT_PRIV_a $RT_PRIV_b; do
  aws ec2 create-route --route-table-id $RT --destination-ipv6-cidr-block ::/0 \
    --egress-only-internet-gateway-id $EIGW_ID
done

aws ec2 associate-route-table --route-table-id $RT_PRIV_a --subnet-id $PRIV_A
aws ec2 associate-route-table --route-table-id $RT_PRIV_b --subnet-id $PRIV_B
```

- `--nat-gateway-id`: target a NAT gateway (not `--gateway-id`, which is for IGWs and gateway endpoints).
- `--egress-only-internet-gateway-id`: IPv6 outbound only.

### 3.6 The isolated route table

```bash
RT_DATA=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=assoc01-rt-isolated}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 associate-route-table --route-table-id $RT_DATA --subnet-id $DATA_A
aws ec2 associate-route-table --route-table-id $RT_DATA --subnet-id $DATA_B
```

No routes are added. It holds only `local`. You could leave the data subnets on the main route table instead, but an explicit, named table makes intent obvious and lets you add endpoint routes to this tier only.

### 3.7 Inspect every route table

```bash
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID \
  --query "RouteTables[].{Name:Tags[?Key=='Name']|[0].Value,Main:Associations[?Main]|[0].Main,Routes:Routes[].[DestinationCidrBlock||DestinationIpv6CidrBlock,GatewayId||NatGatewayId||EgressOnlyInternetGatewayId]}" \
  --output json
```

The `||` in JMESPath picks the first non-null field, so IPv4 and IPv6 routes and different target types all show in one list.

### 3.8 DHCP options sets

```bash
DHCP_ID=$(aws ec2 create-dhcp-options \
  --dhcp-configurations \
    "Key=domain-name,Values=larkspur.internal" \
    "Key=domain-name-servers,Values=AmazonProvidedDNS" \
  --query DhcpOptions.DhcpOptionsId --output text)

aws ec2 associate-dhcp-options --dhcp-options-id $DHCP_ID --vpc-id $VPC_ID
```

- `--dhcp-configurations`: one `Key=...,Values=...` per option. `Values` can be a comma list, e.g. `Values=10.20.64.10,10.20.65.10` for two custom DNS servers.

To return a VPC to the AWS-provided defaults:

```bash
aws ec2 associate-dhcp-options --dhcp-options-id default --vpc-id $VPC_ID
```

### 3.9 Add a secondary CIDR

```bash
aws ec2 associate-vpc-cidr-block --vpc-id $VPC_ID --cidr-block 100.64.0.0/16
```

Use it for new subnets (for example, container pods). It can't overlap anything already routed in the VPC, and some ranges are restricted depending on the primary CIDR; the API rejects invalid combinations.

### 3.10 Command reference

| Command | Purpose |
|---|---|
| `aws ec2 create-vpc --cidr-block ... --amazon-provided-ipv6-cidr-block` | Create a dual-stack VPC |
| `aws ec2 modify-vpc-attribute --enable-dns-hostnames` | Turn on DNS hostnames (one attribute per call) |
| `aws ec2 associate-vpc-cidr-block` | Add a secondary IPv4 or IPv6 block |
| `aws ec2 create-subnet --availability-zone ... --ipv6-cidr-block ...` | Create a subnet in one AZ |
| `aws ec2 modify-subnet-attribute --map-public-ip-on-launch` | Auto-assign public IPv4 |
| `aws ec2 modify-subnet-attribute --assign-ipv6-address-on-creation` | Auto-assign IPv6 |
| `aws ec2 create-internet-gateway` / `attach-internet-gateway` | IGW |
| `aws ec2 allocate-address --domain vpc` | Elastic IP for a NAT gateway |
| `aws ec2 create-nat-gateway` | NAT gateway in a public subnet |
| `aws ec2 wait nat-gateway-available` / `nat-gateway-deleted` | Wait for state changes |
| `aws ec2 create-egress-only-internet-gateway` | IPv6 outbound-only gateway |
| `aws ec2 create-route-table` / `associate-route-table` | Per-tier route tables |
| `aws ec2 create-route --gateway-id / --nat-gateway-id / --egress-only-internet-gateway-id` | Add routes |
| `aws ec2 create-dhcp-options` / `associate-dhcp-options` | Custom DHCP settings |
| `aws ec2 describe-subnets` / `describe-route-tables` | Inspect the design |

---

## 4. Hands-on lab

**Goal:** build the three-tier, two-AZ, dual-stack VPC from section 3, prove each tier behaves as designed, and tear it down.

**Cost:** VPCs, subnets, route tables, the IGW and the EIGW are free. **The NAT gateway and its Elastic IP cost money every hour** (roughly $1.10 a day for one NAT at the time of writing; check current pricing). The lab uses **one** NAT gateway. Do it in one sitting and run the cleanup.

1. Run sections 3.1 to 3.3. Confirm with `aws ec2 describe-subnets` (section 3.2) that you have six subnets, three in each AZ, and note each subnet's `AZId`.
2. Run section 3.4 for AZ a only. Record `$NAT_A` and `$EIP_A`.
3. Run section 3.5 using `$NAT_A` for both private route tables (single-NAT design). Then run section 3.6.
4. Run section 3.7. For each route table, write one sentence saying which tier it serves and why it has the routes it has. Confirm the main route table has only the `local` route and no subnet associations.
5. Thought experiment: AZ a fails. Which subnets lose outbound IPv4 internet access? Which keep outbound IPv6? (Answer: both private subnets lose IPv4, because both depend on NAT-a; both keep IPv6, because the EIGW is not zonal.)
6. Run section 3.8 to create and associate a DHCP options set, then reset to `default` and delete your custom set with `aws ec2 delete-dhcp-options --dhcp-options-id $DHCP_ID`.
7. *(Optional, small EC2 cost)* Launch a `t3.micro` Amazon Linux 2023 instance in `$PRIV_A` with an instance profile allowing Session Manager (Foundation chapter 08). Connect with `aws ssm start-session`, then run `curl -4 -s https://checkip.amazonaws.com`: the address printed is your NAT gateway's Elastic IP. Run `curl -6 -s https://ipv6.google.com -o /dev/null -w "%{http_code}\n"` to prove IPv6 egress via the EIGW. Save its instance ID as `$INSTANCE_ID`; the cleanup section terminates it.
8. Write down the monthly cost of your lab design if it ran permanently, and the cost if you switched to one NAT per AZ. Use the current prices from the VPC pricing page.

## 5. Cleanup

**Delete the NAT gateway first. It is the only thing here that costs real money, and it also holds the Elastic IP.** Then work inwards: routes and associations, gateways, subnets, the VPC.

```bash
# 0. The optional lab instance (skip if you didn't do step 7)
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID

# 1. NAT gateway(s), then their Elastic IPs (the EIP keeps billing until released)
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_A
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT_A
aws ec2 release-address --allocation-id $EIP_A
# repeat for $NAT_B / $EIP_B if you created them

# 2. Subnets (removes their route table associations)
for s in $PUB_A $PUB_B $PRIV_A $PRIV_B $DATA_A $DATA_B; do
  aws ec2 delete-subnet --subnet-id $s
done

# 3. Custom route tables
for rt in $RT_PUB $RT_PRIV_a $RT_PRIV_b $RT_DATA; do
  aws ec2 delete-route-table --route-table-id $rt
done

# 4. Gateways
aws ec2 delete-egress-only-internet-gateway --egress-only-internet-gateway-id $EIGW_ID
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# 5. DHCP options (if not already deleted in step 6 of the lab)
aws ec2 associate-dhcp-options --dhcp-options-id default --vpc-id $VPC_ID
aws ec2 delete-dhcp-options --dhcp-options-id $DHCP_ID

# 6. The VPC
aws ec2 delete-vpc --vpc-id $VPC_ID
```

Verify nothing billable is left:

```bash
aws ec2 describe-nat-gateways --filter Name=vpc-id,Values=$VPC_ID \
  --query "NatGateways[].{Id:NatGatewayId,State:State}" --output table
aws ec2 describe-addresses --query "Addresses[].{Ip:PublicIp,Alloc:AllocationId,Assoc:AssociationId}" --output table
```

A NAT gateway in state `deleted` is fine (it stays visible for a while). Any Elastic IP without an association is still billing: release it.

## 6. Common mistakes

- **Putting the NAT gateway in a private subnet.** It has no route to the IGW, so private instances get timeouts. NAT gateways go in public subnets.
- **One private route table pointing at one NAT for all AZs, in production.** The design looks multi-AZ but has a single-AZ dependency for outbound traffic.
- **Using `10.0.0.0/16` for every VPC.** Fine until the day you need to connect two of them.
- **Making the main route table public.** Every new subnet that nobody associates becomes internet-facing. Keep the main table local-only.
- **Forgetting `enableDnsHostnames`.** Private hosted zones and interface endpoint DNS quietly fail.
- **Undersized subnets.** A /28 per AZ for an EKS or Lambda tier runs out of IPs at the worst moment. Subnets can't be resized; you have to create new ones and migrate.
- **Deleting the NAT gateway but not releasing the Elastic IP.** The EIP keeps costing money.
- **Forgetting IPv6 in security groups and NACLs.** An IPv4 rule doesn't cover IPv6, and an `::/0 → igw` route on a subnet makes IPv6-enabled instances publicly reachable if the SG allows `::/0`.
- **Assuming `us-east-1a` is the same AZ in every account.** Use AZ IDs when it matters.

## 7. Review questions

1. How many usable IPv4 addresses does a /22 subnet have, and why?
2. What single property distinguishes a public, a private and an isolated subnet?
3. A company runs production in two AZs with one NAT gateway in AZ a. AZ a has an outage. What breaks, and what is the fix?
4. *Scenario:* a development VPC's NAT gateway bill is dominated by data processing charges. CloudWatch shows most traffic goes to Amazon S3 in the same region. What is the lowest-cost fix?
5. *Scenario:* private-subnet instances in a dual-stack VPC must download updates from IPv6-enabled repositories but must never accept inbound IPv6 connections from the internet. Which component do you add, and what route?
6. Why should you leave the main route table with only the local route?
7. You change a VPC's DHCP options set to point at your Active Directory DNS servers. Interface endpoint DNS names now resolve to public IPs. Why?
8. *Scenario:* you need a second VPC that will be connected to the first via peering. The first uses `10.20.0.0/16`. Which of these CIDRs can you use: `10.20.128.0/17`, `10.21.0.0/16`, `172.17.0.0/16`? Which is the best choice?

<details>
<summary>Answers</summary>

1. 1,019. A /22 has 1,024 addresses and AWS reserves five (network, router, DNS, future use, broadcast).
2. The default route in its route table: to an internet gateway (public), to a NAT gateway (private), or none (isolated).
3. Instances in AZ b lose outbound IPv4 internet access because their route points at a NAT gateway in the failed AZ. Fix: a NAT gateway in each AZ and a private route table per AZ that points at its own AZ's NAT.
4. Add an S3 gateway endpoint and associate it with the private route tables. Gateway endpoints are free and S3 traffic stops passing through the NAT.
5. An egress-only internet gateway, with a `::/0 → eigw-...` route in the private route tables.
6. Subnets without an explicit association use the main route table. If it is local-only, a forgotten subnet is isolated by default instead of being exposed.
7. Private DNS for interface endpoints is served by the Amazon-provided resolver. Your AD servers don't know those private records unless they forward queries for AWS service domains to the Route 53 Resolver.
8. `10.20.128.0/17` overlaps the first VPC, so peering is impossible. `172.17.0.0/16` doesn't overlap but collides with Docker's default bridge. `10.21.0.0/16` is the best choice.

</details>

## Key takeaways

- **Plan CIDRs before you build.** The primary CIDR is permanent, and overlapping ranges can never be routed together.
- A production VPC has **three tiers** (public, private, isolated) across **at least two AZs**, and the route table defines each tier.
- **NAT gateways are zonal and billed per hour and per GB.** One per AZ for production resilience; one shared, or none, for dev.
- Keep the **main route table local-only** and give each tier (and each AZ's private tier) its own route table.
- IPv6 has no NAT: the **egress-only internet gateway** gives outbound-only IPv6 for free.
- Turn on **DNS support and DNS hostnames**, and keep `AmazonProvidedDNS` unless you forward to it.

**Previous:** [Lab 1 · A Secure Website on EC2 and S3](../01-Foundation/lab-1-secure-website.md) · **Next:** [Chapter 02 · VPC Connectivity: Peering and Endpoints](02-vpc-connectivity-peering-and-endpoints.md)
