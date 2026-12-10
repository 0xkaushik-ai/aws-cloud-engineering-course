# Chapter 06 · Networking Basics for the Cloud

> **Level:** Foundation · **Time:** ~3 hours · **Prerequisites:** Chapters 01-05, a Linux or macOS terminal (or CloudShell)
> **Exam relevance:** Cloud Practitioner, Domain 3 (network services: VPC, security groups, NACLs, Route 53); the foundation for Associate VPC design

## Learning objectives

By the end of this chapter you can:

- Explain IPv4 addresses, the difference between public and private (RFC 1918) ranges, and why IPv6 exists.
- Read CIDR notation and do subnet math by hand: network address, host count, splitting a block.
- Name the common ports, and explain when TCP or UDP is used.
- Walk through a DNS lookup from browser to authoritative server.
- Explain routing, default gateways and NAT.
- Compare stateful and stateless firewalls.
- Map all of the above to AWS: VPC, subnets, route tables, internet gateway, NAT gateway, security groups, NACLs.
- Inspect your machine's network and your AWS default VPC from the command line.

---

## 1. Theory

### 1.1 Why a cloud engineer needs networking

Most "my app doesn't work on AWS" problems are networking problems: a port not open, a subnet with no route to the internet, a DNS name that doesn't resolve, two networks with overlapping IP ranges. AWS gives you a virtual network (the VPC) that behaves like a physical one. If you understand the physical concepts, VPC is easy.

### 1.2 IP addresses

An **IPv4 address** is 32 bits, written as four decimal octets: `192.168.1.10`. Each octet is 0-255.

```
192      .168      .1        .10
11000000  10101000  00000001  00001010
```

That gives about 4.3 billion addresses, which the world ran out of years ago. Two workarounds keep IPv4 alive: **private addresses** plus **NAT**. The long-term fix is **IPv6**: 128 bits, written in hex (`2600:1f18:abcd:1200::25`), enough to give every device a public address.

### 1.3 Public vs private addresses

**RFC 1918** reserves three ranges for private networks. They are not routed on the public internet, so every home and company can reuse them.

| Range | CIDR | Addresses | Common use |
|---|---|---|---|
| 10.0.0.0 - 10.255.255.255 | `10.0.0.0/8` | 16,777,216 | Large corporate networks, most VPC designs |
| 172.16.0.0 - 172.31.255.255 | `172.16.0.0/12` | 1,048,576 | AWS **default VPC** uses `172.31.0.0/16` |
| 192.168.0.0 - 192.168.255.255 | `192.168.0.0/16` | 65,536 | Home routers |

Other special ranges you'll meet:

| Range | Meaning |
|---|---|
| `127.0.0.0/8` | Loopback (your own machine, `localhost`) |
| `169.254.0.0/16` | Link-local. On EC2, `169.254.169.254` is the instance metadata service, `169.254.169.253` the DNS resolver |
| `100.64.0.0/10` | Carrier-grade NAT (shared address space); also usable as extra VPC space |
| `0.0.0.0/0` | "Every IPv4 address": the default route, or "anyone" in a firewall rule |

**Public IPs** are globally unique and reachable from the internet. On AWS, an EC2 instance gets a private IP always, and optionally a public IP (changes on stop/start) or an **Elastic IP** (static, yours until you release it). Since February 2024 AWS charges for every public IPv4 address, about $0.005 per hour (~$3.60/month).

### 1.4 CIDR notation and subnet math

**CIDR** (Classless Inter-Domain Routing) writes a network as `address/prefix`. The prefix says how many leading bits are the **network** part; the rest are **host** bits.

```
10.0.0.0/16
└ first 16 bits fixed (10.0) ─ last 16 bits free ─► 2^16 = 65,536 addresses: 10.0.0.0 - 10.0.255.255
```

**The two formulas:**

- Number of addresses = `2^(32 - prefix)`
- Each +1 on the prefix halves the block; each -1 doubles it.

| Prefix | Addresses | Subnet mask | Usable in AWS (minus 5) | Typical use |
|---|---|---|---|---|
| /16 | 65,536 | 255.255.0.0 | 65,531 | A whole VPC (AWS max) |
| /20 | 4,096 | 255.255.240.0 | 4,091 | Default VPC subnets |
| /24 | 256 | 255.255.255.0 | 251 | Common subnet size |
| /26 | 64 | 255.255.255.192 | 59 | Small subnet |
| /28 | 16 | 255.255.255.240 | 11 | Smallest AWS subnet |
| /32 | 1 | 255.255.255.255 | n/a | A single host, e.g. "my IP" in a firewall rule |

**AWS reserves 5 addresses in every subnet.** For `10.0.1.0/24`:

| Address | Reserved for |
|---|---|
| 10.0.1.0 | Network address |
| 10.0.1.1 | VPC router |
| 10.0.1.2 | Amazon DNS resolver (VPC base + 2) |
| 10.0.1.3 | Reserved for future use |
| 10.0.1.255 | Network broadcast (AWS doesn't support broadcast, but reserves it) |

#### Worked example 1: what range is `172.31.32.0/20`?

1. Host bits = 32 - 20 = 12, so the block has 2^12 = 4,096 addresses.
2. 4,096 addresses = 16 blocks of 256, so the third octet spans 16 values.
3. Third octet 32 is a multiple of 16, so it's a valid start. Range: `172.31.32.0` to `172.31.47.255`.
4. Usable in AWS: 4,096 - 5 = 4,091.

#### Worked example 2: split `10.0.0.0/16` into subnets for 2 AZs, public and private

You want 4 subnets of equal size with room to grow. A /24 is plenty (251 hosts each):

| Subnet | CIDR | Range | AZ |
|---|---|---|---|
| public-a | `10.0.0.0/24` | 10.0.0.0 - 10.0.0.255 | us-east-1a |
| public-b | `10.0.1.0/24` | 10.0.1.0 - 10.0.1.255 | us-east-1b |
| private-a | `10.0.10.0/24` | 10.0.10.0 - 10.0.10.255 | us-east-1a |
| private-b | `10.0.11.0/24` | 10.0.11.0 - 10.0.11.255 | us-east-1b |

A /16 holds 256 /24s, so 252 remain for future tiers (databases, a third AZ).

#### Worked example 3: does `10.0.5.77` belong to `10.0.4.0/23`?

1. /23 = 512 addresses = 2 blocks of 256 in the third octet.
2. Blocks start at even third octets: 10.0.4.0/23 covers `10.0.4.0` - `10.0.5.255`.
3. `10.0.5.77` is inside. Yes.

#### Worked example 4: do `10.0.0.0/16` and `10.0.128.0/17` overlap?

`10.0.0.0/16` covers `10.0.0.0` - `10.0.255.255`; `10.0.128.0/17` covers `10.0.128.0` - `10.0.255.255`. The second is **inside** the first, so they overlap. Two VPCs with these ranges could never be peered. **Plan non-overlapping ranges for every network you might ever connect**, including your office.

### 1.5 Ports and protocols

An IP address identifies a machine; a **port** (0-65535) identifies a service on it. A connection is defined by source IP, source port, destination IP, destination port and protocol.

| Port | Protocol | Service | You'll open it for |
|---|---|---|---|
| 22 | TCP | SSH | Logging in to Linux instances (restrict to your IP) |
| 80 | TCP | HTTP | Web servers |
| 443 | TCP | HTTPS | Web servers, every AWS API |
| 53 | UDP and TCP | DNS | Name resolution |
| 3389 | TCP | RDP | Windows instances |
| 3306 | TCP | MySQL / Aurora MySQL | Databases (from app servers only) |
| 5432 | TCP | PostgreSQL | Databases (from app servers only) |
| 6379 | TCP | Redis | Caches |
| 123 | UDP | NTP | Time sync (EC2 uses 169.254.169.123) |
| 1024-65535 | TCP/UDP | Ephemeral ports | The client side of connections; matters for NACLs |

When your laptop connects to a web server, it uses a random **ephemeral** source port (e.g. 51344) and the destination port 443. The reply goes back to port 51344. Stateless firewalls must allow that return traffic explicitly.

### 1.6 TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Connection | Yes: three-way handshake (SYN, SYN-ACK, ACK) | No: just send datagrams |
| Reliability | Guaranteed delivery, ordering, retransmission | Best effort; packets may be lost or reordered |
| Overhead | Higher | Lower |
| Used by | HTTP(S), SSH, databases, most APIs | DNS queries, video/voice streaming, gaming, NTP, QUIC (HTTP/3) |
| AWS load balancer | ALB (HTTP/S on TCP), NLB (TCP) | NLB (UDP) |

**Analogy:** TCP is a phone call (you connect, confirm the other side hears you, and talk in order). UDP is shouting messages across a room (fast, but nobody confirms receipt).

### 1.7 DNS: names to addresses

**DNS** turns `www.example.com` into an IP address. A full lookup:

```
Browser ─► OS stub resolver ─► Recursive resolver (ISP, 1.1.1.1, or AmazonProvidedDNS in a VPC)
                                   │ cache miss
                                   ├─► Root server (.)         "ask the .com servers"
                                   ├─► TLD server (.com)       "ask ns-123.awsdns-45.com"
                                   └─► Authoritative server    "www.example.com A 93.184.215.14, TTL 300"
                               ◄── answer cached for TTL seconds
```

| Record type | Maps | Example |
|---|---|---|
| `A` | Name to IPv4 | `www  A  203.0.113.10` |
| `AAAA` | Name to IPv6 | `www  AAAA  2001:db8::10` |
| `CNAME` | Name to another name | `blog  CNAME  myblog.example.net` |
| `MX` | Mail servers | `@  MX  10 mail.example.com` |
| `TXT` | Text (verification, SPF) | `@  TXT  "v=spf1 include:amazonses.com ~all"` |
| `NS` | Authoritative name servers | `@  NS  ns-123.awsdns-45.com` |
| Alias (Route 53 only) | Name to an AWS resource (ELB, CloudFront, S3 website), works at the zone apex | `example.com  ALIAS  d111.cloudfront.net` |

**TTL** (time to live) controls caching: a low TTL means changes propagate quickly but more queries; a high TTL means fewer queries but slow changes. In AWS: **Route 53** is the DNS service, and every VPC has the **Amazon-provided resolver** at base + 2 (and `169.254.169.253`).

### 1.8 Routing and default gateways

A **router** forwards packets between networks using a **route table**. Each route is "for destination CIDR X, send to target Y". The **most specific** (longest prefix) match wins.

```
Destination      Target
10.0.0.0/16      local          ← traffic inside the network stays inside
0.0.0.0/0        192.168.1.1    ← everything else: the default gateway
```

Your laptop has exactly this: a route for the local LAN and a default route to your home router. An AWS subnet's route table looks the same, with targets like `local`, `igw-...` (internet gateway) or `nat-...`.

### 1.9 NAT (Network Address Translation)

NAT rewrites addresses as packets cross a boundary, so many private hosts can share one public IP.

```
Laptop 192.168.1.20:51344 ─► Home router (NAT) ─► 198.51.100.7:40001 ─► Website
                               rewrites the source; remembers the mapping
                               so replies to :40001 go back to 192.168.1.20:51344
```

- **Outbound-only:** the internet can't start a connection to `192.168.1.20`, because the router has no mapping until the inside host initiates. That's a useful security property.
- In AWS: a **NAT gateway** lets instances in **private** subnets reach the internet (for updates, APIs) while staying unreachable from it. The **internet gateway** does 1:1 NAT between an instance's private IP and its public IP.

### 1.10 Firewalls: stateful vs stateless

| | Stateful | Stateless |
|---|---|---|
| Tracks connections? | Yes | No |
| Return traffic | Automatically allowed if the request was allowed | Must be allowed by a separate rule (ephemeral ports) |
| Rule types | Usually allow-only | Allow and deny |
| Evaluation | All rules considered | Rules in numbered order; first match wins |
| AWS example | **Security group** (attached to an instance/ENI) | **Network ACL** (attached to a subnet) |

```
                          Subnet boundary: NACL (stateless, allow + deny, ordered)
Internet ─► IGW ─► Route table ─► │ ─► Security group (stateful, allow only) ─► EC2 instance
```

### 1.11 How it all maps to a VPC

| Networking concept | AWS equivalent | Scope |
|---|---|---|
| Your private network | **VPC** (one CIDR block, e.g. `10.0.0.0/16`, from /16 to /28) | Regional |
| A LAN segment | **Subnet** (a CIDR slice of the VPC) | Zonal: lives in one AZ |
| Router and its table | **Route table** (implicit VPC router at base + 1) | Associated with subnets |
| Connection to the internet | **Internet gateway (IGW)** | Attached to a VPC |
| Home router NAT | **NAT gateway** | Zonal (or regional mode) |
| Host firewall | **Security group** | Attached to network interfaces |
| Subnet firewall / router ACL | **Network ACL** | Attached to subnets |
| DNS | **Route 53** and the VPC resolver | Global / VPC |
| Network interface card | **Elastic network interface (ENI)** | Zonal |

**Public subnet** = a subnet whose route table has `0.0.0.0/0 → igw-...`. **Private subnet** = no route to an IGW (maybe `0.0.0.0/0 → nat-...`). There's no checkbox called "public"; it's purely the route.

**The default VPC.** Every Region in your account comes with one: `172.31.0.0/16`, one `/20` default subnet per AZ, an internet gateway, a main route table with `0.0.0.0/0 → igw`, a default security group and a default NACL that allows everything. It's convenient for learning; production uses custom VPCs (Chapter 12, Associate 01).

---

## 2. Real-world scenario

### "Northwind Clinics" connects its office to AWS

**The company:** Northwind runs 12 clinics. Its head office network uses `10.0.0.0/16`. A contractor built the first AWS environment in a new VPC.

**The problems:**

- The contractor also chose `10.0.0.0/16` for the VPC. When Northwind ordered a site-to-site VPN, it couldn't route between two identical ranges. Re-addressing the office (400 devices) would cost ~3 weeks of IT time.
- The patient-records database had a security group rule `0.0.0.0/0` on port 5432. An internet scanner logged ~11,000 login attempts in one week.
- App servers in a private subnet couldn't download OS patches: no NAT gateway, and someone kept "fixing" it by giving them public IPs.
- Staff used `db.internal.northwind.local`, which resolved on-prem only; the app on AWS couldn't find it.
- A NACL change blocked all outbound replies because it only allowed ports 80 and 443 outbound, not ephemeral ports.

**The solution:**

| Problem | Fix | Concept |
|---|---|---|
| Overlapping CIDR | New VPC `10.20.0.0/16`; workloads migrated over a weekend | CIDR planning, non-overlapping ranges |
| Database open to the world | Security group allows 5432 only **from the app servers' security group**; database moved to a private subnet | Stateful firewall, least privilege |
| No patching path | NAT gateway in each public subnet; private route tables `0.0.0.0/0 → nat-...` | NAT, routing |
| Public IPs on app servers | Removed; reachable only through the load balancer | Public vs private |
| Internal DNS | Route 53 Resolver forwarding rule for `northwind.local` to on-prem DNS over the VPN | DNS |
| Blocked replies | NACL outbound rule for TCP 1024-65535 | Stateless firewall, ephemeral ports |

Subnet plan for the new VPC (`10.20.0.0/16`):

| Tier | us-east-1a | us-east-1b |
|---|---|---|
| Public (load balancer, NAT) | 10.20.0.0/24 | 10.20.1.0/24 |
| Private app | 10.20.10.0/24 | 10.20.11.0/24 |
| Private data | 10.20.20.0/24 | 10.20.21.0/24 |

**Outcome:** the VPN came up the day after migration. Login attempts against the database dropped to zero because it was no longer reachable. NAT gateways added ~$70 a month, far cheaper than the risk they removed.

**Lesson:** IP planning is the cheapest thing to get right and the most expensive to fix. Decide ranges before you build, keep databases private, and remember which firewalls are stateful.

---

## 3. Commands

### 3.1 Your machine's network (Linux)

```bash
ip -br addr          # brief list of interfaces and their IPs
ip route             # route table; look for "default via ..."
cat /etc/resolv.conf # which DNS resolver you use
```

- `ip -br addr`: `-br` = brief, one line per interface.
- In `ip route`, `default via 192.168.1.1 dev wlan0` is the default gateway.
- On macOS use `ifconfig`, `netstat -rn` and `scutil --dns`.

Example:

```
lo        UNKNOWN  127.0.0.1/8 ::1/128
wlan0     UP       192.168.1.20/24 fe80::a00:27ff:fe4e:66a1/64

default via 192.168.1.1 dev wlan0 proto dhcp metric 600
192.168.1.0/24 dev wlan0 proto kernel scope link src 192.168.1.20
```

Your private IP is `192.168.1.20` (RFC 1918). What does the internet see?

```bash
curl -s https://checkip.amazonaws.com
```

This returns your **public** IP, the address your router NATs you to. You'll use it as `<your-ip>/32` in security group rules.

### 3.2 DNS with `dig`

```bash
dig aws.amazon.com +short          # just the answer
dig aws.amazon.com A               # full answer with TTL
dig amazon.com MX +short           # mail servers
dig amazon.com NS +short           # authoritative name servers
dig @1.1.1.1 aws.amazon.com +short # ask a specific resolver
dig +trace aws.amazon.com          # walk root -> TLD -> authoritative yourself
dig -x 8.8.8.8 +short              # reverse lookup (IP to name)
```

- `+short`: only the answer values.
- `@server`: query that resolver instead of the one in `/etc/resolv.conf`.
- `+trace`: do the iterative lookup from the root, showing each step from section 1.7.
- In the full output, the number in the ANSWER section (e.g. `60`) is the remaining TTL in seconds.

If `dig` isn't installed: `sudo dnf install bind-utils` (Amazon Linux, Fedora) or `sudo apt install dnsutils` (Debian, Ubuntu).

### 3.3 Connectivity: `curl`, `nc`, `traceroute`, `ss`

```bash
curl -I https://aws.amazon.com                    # HTTP response headers only
curl -v https://s3.us-east-1.amazonaws.com 2>&1 | grep -E "Connected to|SSL connection"
nc -zv -w 3 ec2.us-east-1.amazonaws.com 443        # is TCP port 443 reachable?
nc -zv -w 3 ec2.us-east-1.amazonaws.com 22         # expect a timeout: nothing listens there
traceroute -n aws.amazon.com                       # the routers along the path
ss -tulpn                                          # what's listening on this machine
```

- `curl -I`: send a HEAD request; `-v` shows DNS resolution, TCP connect and TLS handshake.
- `nc -zv -w 3`: `-z` scan without sending data, `-v` verbose, `-w 3` three-second timeout. "succeeded"/"open" means TCP handshake completed; "timed out" usually means a firewall silently dropped it; "refused" means the host answered but nothing listens on that port.
- `traceroute -n`: `-n` skips reverse DNS for speed. Use `traceroute -T -p 443` (TCP, needs root) if UDP probes are blocked. `* * *` hops are routers not replying, which is normal.
- `ss -tulpn`: `-t` TCP, `-u` UDP, `-l` listening, `-p` process (needs sudo for others' processes), `-n` numeric ports.

### 3.4 Subnet math helpers

```bash
ipcalc 172.31.32.0/20
python3 -c "import ipaddress as i; n=i.ip_network('10.0.0.0/16'); print(n.num_addresses, n.netmask)"
python3 -c "import ipaddress as i; print([str(s) for s in i.ip_network('10.0.0.0/22').subnets(new_prefix=24)])"
python3 -c "import ipaddress as i; print(i.ip_address('10.0.5.77') in i.ip_network('10.0.4.0/23'))"
python3 -c "import ipaddress as i; print(i.ip_network('10.0.0.0/16').overlaps(i.ip_network('10.0.128.0/17')))"
```

- `ipcalc`: prints network, broadcast, host range and mask (install with your package manager; output format differs between distributions).
- Python's `ipaddress` module is always available and reproduces worked examples 1-4 from section 1.4.

### 3.5 Your default VPC from the AWS CLI

```bash
aws ec2 describe-vpcs \
  --filters Name=is-default,Values=true \
  --query "Vpcs[].[VpcId,CidrBlock,IsDefault]" --output table
```

- `--filters Name=is-default,Values=true`: only the default VPC in this Region.

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query "Vpcs[0].VpcId" --output text)

aws ec2 describe-subnets \
  --filters Name=vpc-id,Values="$VPC_ID" \
  --query "Subnets[].[SubnetId,AvailabilityZone,CidrBlock,AvailableIpAddressCount,MapPublicIpOnLaunch]" \
  --output table
```

Example output:

```
--------------------------------------------------------------------------------------
|                                  DescribeSubnets                                   |
+---------------------------+-------------+-----------------+-------+---------------+
|  subnet-0a1b2c3d4e5f60718 |  us-east-1a |  172.31.0.0/20  |  4091 |  True         |
|  subnet-0b2c3d4e5f6071829 |  us-east-1b |  172.31.16.0/20 |  4091 |  True         |
|  subnet-0c3d4e5f607182930 |  us-east-1c |  172.31.32.0/20 |  4091 |  True         |
|  ...                      |             |                 |       |               |
+---------------------------+-------------+-----------------+-------+---------------+
```

- `AvailableIpAddressCount` 4091 = 4,096 - 5 reserved. Section 1.4, confirmed.
- `MapPublicIpOnLaunch` True: instances launched here get a public IP automatically.

### 3.6 Routes, gateway, firewalls

```bash
# Route tables of the VPC: look for 0.0.0.0/0 -> igw-...
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values="$VPC_ID" \
  --query "RouteTables[].Routes[].[DestinationCidrBlock,GatewayId,State]" --output table

# The internet gateway attached to it
aws ec2 describe-internet-gateways \
  --filters Name=attachment.vpc-id,Values="$VPC_ID" \
  --query "InternetGateways[].InternetGatewayId" --output text

# The default security group's inbound rules (stateful)
aws ec2 describe-security-groups \
  --filters Name=vpc-id,Values="$VPC_ID" Name=group-name,Values=default \
  --query "SecurityGroups[0].IpPermissions"

# The default NACL's ordered rules (stateless)
aws ec2 describe-network-acls \
  --filters Name=vpc-id,Values="$VPC_ID" Name=default,Values=true \
  --query "NetworkAcls[0].Entries[].[RuleNumber,Egress,Protocol,RuleAction,CidrBlock]" --output table
```

- Routes with `GatewayId` `local` handle traffic inside `172.31.0.0/16`; `igw-...` handles `0.0.0.0/0`.
- The default security group allows inbound only from members of the same group (`UserIdGroupPairs`), and all outbound.
- The default NACL has rule `100 allow` and rule `*` (shown as `32767`) `deny`, for both directions. `Protocol` `-1` means all protocols.

### 3.7 Create and remove a security group rule (lab)

```bash
MY_IP=$(curl -s https://checkip.amazonaws.com)

SG_ID=$(aws ec2 create-security-group \
  --group-name net-lab-sg \
  --description "Chapter 06 lab: SSH from my IP only" \
  --vpc-id "$VPC_ID" \
  --query GroupId --output text)

aws ec2 authorize-security-group-ingress \
  --group-id "$SG_ID" --protocol tcp --port 22 --cidr "${MY_IP}/32"

aws ec2 describe-security-groups --group-ids "$SG_ID" \
  --query "SecurityGroups[0].IpPermissions[].[IpProtocol,FromPort,ToPort,IpRanges[0].CidrIp]" --output table
```

- `create-security-group`: name and description are required; `--vpc-id` picks the VPC.
- `authorize-security-group-ingress --protocol tcp --port 22 --cidr x.x.x.x/32`: allow SSH from exactly one address. No outbound rule is needed for replies, because security groups are stateful.

### 3.8 Command reference for this chapter

| Command | Purpose |
|---|---|
| `ip -br addr` / `ip route` | Local interfaces, IPs and routes |
| `curl -s https://checkip.amazonaws.com` | Your public IP |
| `dig name [type] [+short\|+trace] [@server]` | DNS lookups |
| `curl -I` / `curl -v` | HTTP headers, connection and TLS details |
| `nc -zv -w 3 host port` | Test whether a TCP port is reachable |
| `traceroute -n host` | Path through routers |
| `ss -tulpn` | Listening ports on this machine |
| `ipcalc` / Python `ipaddress` | Subnet math |
| `aws ec2 describe-vpcs --filters Name=is-default,Values=true` | Find the default VPC |
| `aws ec2 describe-subnets` / `describe-route-tables` / `describe-internet-gateways` | Inspect subnets, routes, IGW |
| `aws ec2 describe-security-groups` / `describe-network-acls` | Inspect firewalls |
| `aws ec2 create-security-group` / `authorize-security-group-ingress` | Create a stateful firewall rule |

---

## 4. Hands-on lab

**Goal:** connect each theory concept to something you can observe on your machine and in your default VPC.

1. Run `ip -br addr` and `ip route`. Write down your private IP, prefix length and default gateway. Is your IP in an RFC 1918 range? Which one?
2. Run `curl -s https://checkip.amazonaws.com`. Explain why it differs from step 1 (NAT).
3. By hand, then with Python (section 3.4), answer: how many addresses in `10.50.0.0/18`, and what is its last address? Split `10.50.0.0/22` into four /24s.
4. Run `dig aws.amazon.com` and find the TTL. Run it again and watch the TTL count down (cached by your resolver). Then run `dig +trace aws.amazon.com` and identify the root, `.com` and authoritative steps.
5. Run `nc -zv -w 3` against port 443 and port 22 of `ec2.us-east-1.amazonaws.com`. Explain the difference between "succeeded" and "timed out".
6. Run `traceroute -n aws.amazon.com`. How many hops before you reach Amazon's network?
7. Describe your default VPC, subnets, route tables, IGW, default security group and default NACL (sections 3.5-3.6). Draw a diagram: VPC CIDR, one box per subnet with its AZ and CIDR, the IGW, and the `0.0.0.0/0` route.
8. Check: does each default subnet's `AvailableIpAddressCount` equal `2^(32-20) - 5`?
9. Create `net-lab-sg` with SSH from your IP only (section 3.7). Why is no outbound rule needed for the SSH replies? Would a NACL need one?
10. Design (on paper) a VPC for a three-tier app across 3 AZs in `10.30.0.0/16` that won't overlap with an office on `10.0.0.0/16`. Use /24 subnets and list all nine CIDRs.

## 5. Cleanup

Only the security group was created. Delete it:

```bash
aws ec2 delete-security-group --group-id "$SG_ID"
```

If you lost the variable:

```bash
aws ec2 describe-security-groups --filters Name=group-name,Values=net-lab-sg \
  --query "SecurityGroups[].GroupId" --output text
aws ec2 delete-security-group --group-id sg-0123456789abcdef0
```

**Do not delete the default VPC.** You can recreate it with `aws ec2 create-default-vpc`, but many labs in this course assume it exists.

## 6. Common mistakes

- **Overlapping CIDR ranges.** VPCs (and your office) that overlap can't be peered or connected by VPN without painful workarounds. Plan ranges before building.
- **Making VPCs or subnets too small.** You can add secondary CIDRs to a VPC, but you can't resize a subnet. A /28 fills up fast once load balancers and Lambda ENIs take addresses.
- **Forgetting the 5 reserved addresses.** A /28 has 11 usable addresses, not 16.
- **`0.0.0.0/0` on SSH or database ports.** Bots scan the whole IPv4 space continuously. Use `<your-ip>/32` for SSH, and security-group references for databases.
- **Thinking a subnet is "public" because of a setting.** It's public only if its route table sends `0.0.0.0/0` to an internet gateway.
- **Forgetting ephemeral ports in NACLs.** NACLs are stateless; return traffic on 1024-65535 must be allowed.
- **Reading "connection timed out" as "service down".** A timeout usually means a firewall (security group, NACL, OS firewall) dropped the packets; "connection refused" means you reached the host but nothing listens there.
- **Low TTL forgotten after a migration.** Lower TTLs before a DNS change, raise them after.

## 7. Review questions

1. Which of these are private (RFC 1918) addresses: `10.4.2.1`, `172.32.0.5`, `192.168.100.7`, `100.64.0.1`?
2. How many addresses are in a /22, and how many can you use in an AWS subnet of that size?
3. What range does `10.0.96.0/19` cover?
4. A web server responds on port 443 and its security group allows inbound 443 from `0.0.0.0/0`. Does the security group need an outbound rule for the responses? Would a NACL?
5. Give one protocol that typically uses UDP and explain why UDP suits it.
6. What makes a subnet "public" in AWS?
7. Your app in a private subnet must download OS updates but must not be reachable from the internet. Which AWS component enables this, and what route does the private subnet need?

<details>
<summary>Answers</summary>

1. `10.4.2.1` and `192.168.100.7`. `172.32.0.5` is just outside `172.16.0.0/12` (which ends at 172.31.255.255). `100.64.0.1` is carrier-grade NAT shared space (RFC 6598), not RFC 1918.
2. 2^(32-22) = 1,024 addresses; 1,019 usable in AWS.
3. A /19 is 8,192 addresses = 32 blocks of 256 in the third octet. 96 is a multiple of 32, so the range is `10.0.96.0` - `10.0.127.255`.
4. No: security groups are stateful, so responses to allowed inbound traffic are allowed automatically. A NACL would need an outbound rule allowing TCP to the ephemeral ports (1024-65535).
5. DNS (or video streaming, VoIP, gaming, NTP): small, time-sensitive messages where a lost packet is cheaper to retry or skip than to wait for TCP's handshake and retransmission.
6. Its route table has a route for `0.0.0.0/0` (or `::/0`) pointing to an internet gateway.
7. A NAT gateway in a public subnet; the private subnet's route table needs `0.0.0.0/0 → nat-xxxxxxxx`.

</details>

## Key takeaways

- Private RFC 1918 ranges (`10/8`, `172.16/12`, `192.168/16`) plus NAT let many hosts share few public IPs; AWS's default VPC is `172.31.0.0/16`.
- CIDR: addresses = 2^(32 - prefix). AWS reserves 5 per subnet. **Plan non-overlapping ranges before you build.**
- TCP is reliable and connection-based; UDP is fast and connectionless. Know ports 22, 80, 443, 53, 3306, 5432, 3389.
- DNS resolves names through root, TLD and authoritative servers, cached by TTL. Route 53 is AWS's DNS.
- Routes decide where packets go; the longest prefix wins. A "public subnet" is just one with a route to an internet gateway.
- Security groups are stateful and allow-only; NACLs are stateless, ordered and support deny.

**Previous:** [Chapter 05 · IAM Fundamentals](05-iam-fundamentals.md)

**Next:** [Chapter 07 · EC2 Fundamentals](07-ec2-fundamentals.md)
