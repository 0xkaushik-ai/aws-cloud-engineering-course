# Chapter 08 · Connecting to and Managing EC2

> **Level:** Foundation · **Time:** ~2.5 hours · **Prerequisites:** Chapters 05 (IAM) and 07 (EC2 fundamentals)
> **Exam relevance:** Cloud Practitioner, Domain 2 (Security and Compliance) and Domain 3 (Cloud Technology and Services); SAA-C03 and SysOps questions on access, IMDS and roles

## Learning objectives

By the end of this chapter you can:

- Create a key pair and SSH into a Linux instance, and explain what the key actually proves.
- Use EC2 Instance Connect and Session Manager, and explain why Session Manager needs no open ports.
- Bootstrap an instance with a user data script that installs and starts a web server.
- Query the instance metadata service with IMDSv2 and explain why IMDSv1 is dangerous.
- Give an instance AWS permissions with an IAM role and instance profile, never with access keys.
- Stop, start, reboot and terminate safely, and use termination protection.
- Allocate, associate and release an Elastic IP address, and know what it costs.

---

## 1. Theory

### 1.1 Four ways in

An instance is useless until you can get to it. There are four main options for Linux instances:

| Method | Needs inbound port? | Needs key file? | Needs public IP? | Identity checked by | Audit trail |
|---|---|---|---|---|---|
| **SSH with a key pair** | TCP 22 | Yes | Yes (or a VPN/bastion) | The private key | Only the instance's own logs |
| **EC2 Instance Connect** | TCP 22 (from AWS's IP range or your IP) | No (temporary key pushed by API) | Yes, or via an Instance Connect Endpoint | IAM | CloudTrail records each key push |
| **Session Manager (SSM)** | **None** | No | **No** | IAM | CloudTrail, plus optional full session logs to S3/CloudWatch |
| **EC2 Serial Console** | None | No (OS password needed) | No | IAM | CloudTrail; for emergency boot/network debugging |

For Windows instances the equivalent of SSH is **RDP** on TCP 3389, with the Administrator password decrypted using your key pair. Session Manager works for Windows too.

**The modern default is Session Manager:** no port 22 open to the internet, no keys to lose, every session tied to an IAM identity. SSH is still worth knowing because you will meet it everywhere.

### 1.2 Key pairs and SSH

A **key pair** is an asymmetric key: a **public key** that AWS stores and places on the instance, and a **private key** that only you hold.

```
  Your laptop                                   EC2 instance
 ┌───────────────────┐                      ┌──────────────────────────────┐
 │ ch08-key.pem      │  1. "I'm ec2-user"   │ ~ec2-user/.ssh/authorized_keys│
 │ (PRIVATE key)     │ ───────────────────► │ contains the PUBLIC key       │
 │                   │  2. challenge        │                              │
 │ signs challenge   │ ◄─────────────────── │                              │
 │                   │  3. signature        │ verifies with public key     │
 │                   │ ───────────────────► │ → access granted             │
 └───────────────────┘                      └──────────────────────────────┘
```

- AWS puts the public key into `authorized_keys` **at first boot** via cloud-init. Changing the key pair on the console later does nothing to a running instance.
- AWS keeps **only the public key**. If you lose the private key, AWS cannot give it back. (Recovery options: Session Manager, or detach the root volume and edit `authorized_keys` from another instance.)
- Key types: `rsa` (2048-bit) and `ed25519` (shorter, modern; Linux only).
- The default username depends on the AMI: `ec2-user` for Amazon Linux, `ubuntu` for Ubuntu, `admin` for Debian.
- SSH refuses a private key that other users can read. Set `chmod 400` on it.

**Analogy:** the public key is a padlock you give to AWS to fit on the door; the private key is the only key that opens it. AWS never had a copy of the key.

### 1.3 EC2 Instance Connect

Instance Connect replaces long-lived keys with **short-lived ones**:

1. You (or the console) generate a throwaway key pair.
2. You call the `SendSSHPublicKey` API; IAM checks you're allowed to (`ec2-instance-connect:SendSSHPublicKey`).
3. AWS pushes the public key into the instance metadata for **60 seconds**.
4. You SSH in with the matching private key within that window.

It needs the `ec2-instance-connect` package on the instance (preinstalled on Amazon Linux 2023) and port 22 open to wherever the connection comes from. For the browser-based console client, that is AWS's published `EC2_INSTANCE_CONNECT` IP range for the region. An **EC2 Instance Connect Endpoint** lets you reach instances in private subnets with no public IP.

### 1.4 Session Manager: shell access with no open ports

Session Manager is part of **AWS Systems Manager**. The trick is that the connection goes **outward** from the instance:

```
 You ──HTTPS──► Systems Manager service ◄──HTTPS (outbound only)── SSM Agent on instance
     aws ssm start-session                                          (instance has NO inbound rules)
```

Requirements:

1. The **SSM Agent** running on the instance (preinstalled on Amazon Linux 2023, recent Ubuntu and Windows AMIs).
2. An **IAM instance profile** granting the managed policy `AmazonSSMManagedInstanceCore`.
3. **Outbound HTTPS** to the Systems Manager endpoints (via the internet, a NAT gateway, or VPC endpoints for private subnets).
4. On your laptop, the **Session Manager plugin** for the AWS CLI.

The security group can have **zero inbound rules**. Who may connect is controlled by IAM (`ssm:StartSession`), and every session is recorded in CloudTrail. This is why many companies ban port 22 entirely.

### 1.5 User data: bootstrapping at launch

**User data** is a script (or cloud-init config) you pass at launch. **cloud-init** runs it **as root, once, on the first boot**.

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Hello from $(hostname -f)</h1>" > /var/www/html/index.html
```

| Fact | Detail |
|---|---|
| When it runs | First boot only (by default). Editing it later doesn't re-run it. |
| Who runs it | `root`, so no `sudo` needed |
| Size limit | 16 KB (raw, before base64 encoding) |
| Encoding | Must be base64 for the API; the AWS CLI encodes it for you when you pass `file://` |
| Logs | `/var/log/cloud-init-output.log` on the instance |
| Visibility | Anyone with `ec2:DescribeInstanceAttribute` can read it; **never put secrets in user data** |

User data is the simplest form of automation: every instance launched from it comes up the same way. Larger setups bake a custom AMI (Chapter 07) or use configuration tools, but user data remains the glue.

### 1.6 The instance metadata service (IMDS) and IMDSv2

Every instance can query a link-local address, **`169.254.169.254`**, to learn about itself:

| Path under `/latest/meta-data/` | Returns |
|---|---|
| `instance-id` | `i-0123456789abcdef0` |
| `instance-type` | `t3.micro` |
| `placement/availability-zone` | `us-east-1a` |
| `local-ipv4`, `public-ipv4` | IP addresses |
| `iam/security-credentials/<role-name>` | **Temporary AWS credentials for the instance's role** |
| `/latest/user-data` | The user data script |

That last credentials path is why IMDS matters for security. There are two versions:

- **IMDSv1:** a plain `GET`. Any process that can make the instance send an HTTP request, including a vulnerable web app tricked by **SSRF (server-side request forgery)**, can read the role's credentials.
- **IMDSv2:** session-oriented. You first `PUT` to get a token, then send the token as a header on every `GET`. SSRF attacks usually can't send a `PUT` with custom headers, and the token response has a **hop limit** (default 1 on most instances, 2 recommended for containers) so it can't be forwarded off the instance.

```bash
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

**Always require IMDSv2** (`HttpTokens=required`). Amazon Linux 2023 AMIs already default to it, and you can set an account-wide default with `modify-instance-metadata-defaults`. A well-known 2019 bank breach combined an SSRF bug, IMDSv1 and an over-privileged role to steal data on about 100 million customers; IMDSv2 was AWS's response.

### 1.7 Instance profiles and roles: credentials without keys

An application on EC2 that needs to call AWS (read S3, write to DynamoDB) needs credentials. **Never copy access keys onto an instance.** Instead:

```
 IAM role "ch08-web-role"                 Instance profile "ch08-web-profile"
 ┌──────────────────────────────┐         ┌─────────────────────────┐
 │ Trust policy: ec2.amazonaws. │◄────────│ contains exactly 1 role │
 │ com may assume this role     │         └───────────┬─────────────┘
 │ Permissions: AmazonSSM...    │                     │ attached at launch
 └──────────────────────────────┘                     ▼     (or later)
                                              EC2 instance → IMDS serves
                                              rotating temporary credentials
```

- The **role** holds permissions and a **trust policy** saying the EC2 service may assume it.
- The **instance profile** is a container that carries the role into an instance. The console creates one with the same name automatically; the CLI requires you to create it and add the role yourself.
- The AWS CLI and SDKs on the instance find the credentials automatically through IMDS. They rotate every few hours; nothing to store, nothing to leak in Git.
- You can attach, replace or detach an instance profile on a running instance.

### 1.8 Managing state: stop, start, reboot, terminate, protection

| Action | What happens | Data on EBS | Instance store data | Public IPv4 (auto-assigned) | Billing |
|---|---|---|---|---|---|
| **Reboot** | OS restarts on the same host | Kept | Kept | Kept | Continues |
| **Stop** | Shut down; released from host | Kept | **Lost** | **Released** | Compute stops; EBS continues |
| **Start** | Placed on a (usually new) host | Kept | Empty | **New** address | Compute resumes |
| **Terminate** | Deleted | Root deleted if `DeleteOnTermination=true` | Lost | Released | Stops |

Two safety switches:

- **Termination protection** (`DisableApiTermination`): `terminate-instances` fails until you turn it off. It does not stop the OS from shutting itself down, and Auto Scaling ignores it.
- **Stop protection** (`DisableApiStop`): the same idea for stop.
- **Shutdown behavior** (`InstanceInitiatedShutdownBehavior`): whether `sudo shutdown` inside the OS **stops** (default) or **terminates** the instance.

### 1.9 Elastic IP addresses

An auto-assigned public IPv4 changes every time the instance stops and starts. An **Elastic IP (EIP)** is a static public IPv4 address that belongs to your account until you release it.

- Allocate it, then associate it with an instance (or a network interface). You can move it to another instance in seconds, a simple failover technique.
- Since February 2024 AWS charges **$0.005 per hour for every public IPv4 address**, attached or not, Elastic or auto-assigned (about $3.60 a month each). The Free Tier covers 750 hours a month of public IPv4 for the first 12 months for accounts in the legacy Free Tier.
- An EIP stays billed after its instance is terminated. **Release** EIPs you don't need.
- Default quota: 5 EIPs per region. Most production designs use a load balancer or DNS instead of EIPs (Associate level).

---

## 2. Real-world scenario

### "Ledgerly" and the shared .pem file

**The company:** Ledgerly is a 25-person fintech startup with 40 EC2 instances.

**The problem:**

- One private key, `prod.pem`, used for all 40 instances, shared over Slack with 14 engineers, 3 of whom have left. Nobody can tell who logged into what.
- Security groups allow TCP 22 from `0.0.0.0/0`. Auth logs show ~9,000 failed SSH login attempts a day from bots.
- The reporting app reads S3 using an IAM user's access key written in `/etc/app/config.ini`. The same key was found in a public GitHub repo during an audit.
- Instances still allow IMDSv1. A penetration test found an SSRF bug in the PDF export feature that could reach `169.254.169.254`.
- New servers are configured by hand from a 30-step wiki page; two "identical" servers had different PHP versions.
- An engineer terminated the wrong instance (the payments queue worker) while cleaning up test machines.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| Shared key, no audit trail | Session Manager for all shell access; IAM groups decide who may connect; sessions logged to S3 | Session Manager, IAM |
| Port 22 open to the world | All inbound 22 rules removed | No-open-ports access |
| Access key on disk and in Git | Key deactivated and deleted; app uses an instance profile role scoped to one bucket | Instance profiles |
| SSRF can reach IMDS | `HttpTokens=required` on every instance and as the account default | IMDSv2 |
| Hand-built servers | A user data script installs and configures the stack at launch | User data |
| Wrong instance terminated | Termination protection on every production instance | `DisableApiTermination` |

**Outcome:** the next audit found zero long-lived credentials on servers, zero internet-facing SSH, and a complete record of who opened a shell where. Onboarding a new engineer went from "send them the .pem" to "add them to an IAM group".

**Lesson:** access to servers is an identity problem, not a key-management problem. Tie every connection and every credential to IAM, and the hardest security questions ("who did this?", "what if a key leaks?") get easy answers.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

### 3.1 Create a key pair

```bash
aws ec2 create-key-pair \
  --key-name ch08-key \
  --key-type ed25519 \
  --key-format pem \
  --query KeyMaterial --output text > ch08-key.pem
chmod 400 ch08-key.pem
```

- `--key-name`: the name AWS stores it under (per region).
- `--key-type`: `rsa` or `ed25519`.
- `--key-format`: `pem` (OpenSSH) or `ppk` (PuTTY).
- `--query KeyMaterial --output text`: the private key; this is your **only** chance to save it.
- `chmod 400`: owner read-only, or SSH will refuse it.

To use your existing key instead: `aws ec2 import-key-pair --key-name mykey --public-key-material fileb://~/.ssh/id_ed25519.pub`.

### 3.2 A security group for SSH and HTTP

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query "Vpcs[0].VpcId" --output text)
MY_IP=$(curl -s https://checkip.amazonaws.com)

SG_ID=$(aws ec2 create-security-group \
  --group-name ch08-web-sg \
  --description "Chapter 08 web server" \
  --vpc-id "$VPC_ID" \
  --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 22 --cidr "$MY_IP/32"
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0
```

- `checkip.amazonaws.com`: returns your public IP so SSH is open to **you only** (`/32`).
- Port 80 is open to everyone because it's a public web server. Security groups are covered fully in Chapter 12.

### 3.3 An IAM role and instance profile for Session Manager

```bash
cat > ec2-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name ch08-web-role \
  --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name ch08-web-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name ch08-web-profile
aws iam add-role-to-instance-profile --instance-profile-name ch08-web-profile --role-name ch08-web-role
```

- `--assume-role-policy-document`: the trust policy; only EC2 may assume this role.
- `attach-role-policy`: the AWS-managed policy SSM Agent needs.
- IAM is eventually consistent: wait ~10 seconds before launching with a brand-new profile, or the launch may fail with "Invalid IAM Instance Profile".

### 3.4 Launch with user data, a profile and IMDSv2

```bash
cat > user-data.sh <<'EOF'
#!/bin/bash
dnf install -y httpd
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
IID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
echo "<h1>Chapter 08</h1><p>Instance $IID in $AZ</p>" > /var/www/html/index.html
systemctl enable --now httpd
EOF

INSTANCE_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --key-name ch08-key \
  --security-group-ids "$SG_ID" \
  --iam-instance-profile Name=ch08-web-profile \
  --user-data file://user-data.sh \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled,HttpPutResponseHopLimit=1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ch08-web},{Key=Project,Value=aws-course}]' \
  --query "Instances[0].InstanceId" --output text)
```

- `--key-name`: the key pair whose public key goes into `authorized_keys`.
- `--security-group-ids`: attach the group from 3.2.
- `--iam-instance-profile Name=...`: attach the role via its profile.
- `--user-data file://...`: the CLI reads and base64-encodes the script.
- `--metadata-options`: require IMDSv2 tokens, keep IMDS on, hop limit 1.

```bash
aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query "Reservations[0].Instances[0].PublicIpAddress" --output text)
curl "http://$PUBLIC_IP"
```

```
<h1>Chapter 08</h1><p>Instance i-0123456789abcdef0 in us-east-1a</p>
```

### 3.5 Connect three ways

**SSH:**

```bash
ssh -i ch08-key.pem ec2-user@"$PUBLIC_IP"
```

- `-i`: the private key file. On first connect, SSH asks you to confirm the host fingerprint.

**EC2 Instance Connect (CLI v2):**

```bash
aws ec2-instance-connect ssh --instance-id "$INSTANCE_ID" --os-user ec2-user
```

This generates a temporary key, calls `SendSSHPublicKey`, and opens SSH in one step. The lower-level equivalent is `aws ec2-instance-connect send-ssh-public-key --instance-id ... --instance-os-user ec2-user --ssh-public-key file://key.pub`, followed by a normal `ssh` within 60 seconds.

**Session Manager** (install the Session Manager plugin first, see the AWS docs "Install the Session Manager plugin for the AWS CLI"):

```bash
aws ssm describe-instance-information \
  --query "InstanceInformationList[].{ID:InstanceId,Ping:PingStatus,Agent:AgentVersion}" --output table
aws ssm start-session --target "$INSTANCE_ID"
```

- `describe-instance-information`: instances whose SSM Agent has registered. `PingStatus` must be `Online`.
- `start-session --target`: opens an interactive shell as `ssm-user`. Type `exit` to leave.

### 3.6 Query IMDSv2 from inside the instance

```bash
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/ch08-web-role
curl -s http://169.254.169.254/latest/meta-data/instance-id   # IMDSv1 style: returns 401 Unauthorized
aws sts get-caller-identity                                     # shows the assumed role
```

The credentials output contains `AccessKeyId`, `SecretAccessKey`, `Token` and `Expiration`: short-lived, rotated automatically.

Change metadata options on a running instance:

```bash
aws ec2 modify-instance-metadata-options --instance-id "$INSTANCE_ID" \
  --http-tokens required --http-endpoint enabled --http-put-response-hop-limit 2
```

Set the account default for new instances in this region:

```bash
aws ec2 modify-instance-metadata-defaults --http-tokens required
```

### 3.7 Lifecycle and protection

```bash
aws ec2 reboot-instances --instance-ids "$INSTANCE_ID"

aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --disable-api-termination
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
# An error occurred (OperationNotPermitted) ... may not be terminated. Modify its 'disableApiTermination' instance attribute and try again.
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --no-disable-api-termination

aws ec2 describe-instance-attribute --instance-id "$INSTANCE_ID" --attribute disableApiTermination
aws ec2 describe-instance-attribute --instance-id "$INSTANCE_ID" --attribute userData \
  --query "UserData.Value" --output text | base64 -d
```

- `--disable-api-termination` / `--no-disable-api-termination`: turn termination protection on and off.
- `describe-instance-attribute --attribute userData`: returns the base64 user data; `base64 -d` decodes it (and shows why secrets don't belong there).

### 3.8 Elastic IPs

```bash
ALLOC_ID=$(aws ec2 allocate-address --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Project,Value=aws-course}]' \
  --query AllocationId --output text)
ASSOC_ID=$(aws ec2 associate-address --instance-id "$INSTANCE_ID" --allocation-id "$ALLOC_ID" \
  --query AssociationId --output text)
aws ec2 describe-addresses --allocation-ids "$ALLOC_ID"

aws ec2 disassociate-address --association-id "$ASSOC_ID"
aws ec2 release-address --allocation-id "$ALLOC_ID"
```

- `--domain vpc`: an EIP for use in a VPC (the only kind now).
- Associating an EIP replaces the instance's auto-assigned public IP.
- `release-address` gives it back to AWS and stops the charge.

### 3.9 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws ec2 create-key-pair` / `import-key-pair` / `delete-key-pair` | Manage SSH key pairs |
| `aws ec2 create-security-group` / `authorize-security-group-ingress` | Firewall for the instance |
| `aws iam create-role` / `attach-role-policy` | Role with permissions for EC2 |
| `aws iam create-instance-profile` / `add-role-to-instance-profile` | Wrap the role for EC2 |
| `aws ec2 run-instances --user-data --iam-instance-profile --metadata-options` | Launch with bootstrap, role and IMDSv2 |
| `aws ec2 associate-iam-instance-profile` | Attach a profile to a running instance |
| `ssh -i key.pem ec2-user@IP` | Classic SSH |
| `aws ec2-instance-connect ssh` / `send-ssh-public-key` | Instance Connect |
| `aws ssm describe-instance-information` / `start-session` | Session Manager |
| `aws ec2 modify-instance-metadata-options` / `modify-instance-metadata-defaults` | Enforce IMDSv2 |
| `aws ec2 reboot-instances` / `stop-instances` / `start-instances` / `terminate-instances` | Lifecycle |
| `aws ec2 modify-instance-attribute --disable-api-termination` | Termination protection |
| `aws ec2 allocate-address` / `associate-address` / `disassociate-address` / `release-address` | Elastic IPs |

---

## 4. Hands-on lab

**Goal:** launch a self-configuring web server, reach it three ways, explore IMDSv2 and its role, practise protection and Elastic IPs, then tear it all down. Expected cost: under $0.10 (mostly the public IPv4 hours if outside the Free Tier).

1. Run section 3.1 to create `ch08-key` and save `ch08-key.pem`.
2. Run section 3.2 to create the security group. Note `SG_ID`.
3. Run section 3.3 to create the role and instance profile. Wait 10–15 seconds.
4. Run section 3.4 to launch the instance with user data. Open `http://<PUBLIC_IP>` in a browser and confirm the page shows the instance ID and AZ.
5. SSH in with the key pair. Run `sudo tail -n 20 /var/log/cloud-init-output.log` and find the `dnf install` output.
6. Exit, then connect with `aws ec2-instance-connect ssh`. Notice you didn't use your `.pem` file.
7. Exit, then (after installing the Session Manager plugin) connect with `aws ssm start-session`. Run `whoami` (it prints `ssm-user`).
8. Inside any session, run the commands in section 3.6. Confirm that the plain IMDSv1 request returns `401` and that `aws sts get-caller-identity` shows the `ch08-web-role` assumed role.
9. Back on your laptop, remove the SSH rule and prove Session Manager still works:

   ```bash
   aws ec2 revoke-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 22 --cidr "$MY_IP/32"
   aws ssm start-session --target "$INSTANCE_ID"
   ```

10. Turn on termination protection, try to terminate (it fails), then turn it off again (section 3.7).
11. Read back the user data with `describe-instance-attribute` and decode it.
12. Stop and start the instance. Compare the public IP before and after. Then allocate and associate an Elastic IP, stop and start again, and confirm the EIP stayed the same. Keep `ALLOC_ID` and `ASSOC_ID` for cleanup.

## 5. Cleanup

Run in the same shell so the variables are set.

```bash
# Elastic IP (it keeps billing until released)
aws ec2 disassociate-address --association-id "$ASSOC_ID"
aws ec2 release-address --allocation-id "$ALLOC_ID"

# Instance (turn protection off first if you left it on)
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --no-disable-api-termination
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"

# Security group (only deletable after the instance is gone)
aws ec2 delete-security-group --group-id "$SG_ID"

# Key pair
aws ec2 delete-key-pair --key-name ch08-key
rm -f ch08-key.pem

# IAM role and instance profile (order matters)
aws iam remove-role-from-instance-profile --instance-profile-name ch08-web-profile --role-name ch08-web-role
aws iam delete-instance-profile --instance-profile-name ch08-web-profile
aws iam detach-role-policy --role-name ch08-web-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name ch08-web-role

rm -f ec2-trust.json user-data.sh
```

Verify: `aws ec2 describe-addresses --query "Addresses[].AllocationId"` should print `[]`.

## 6. Common mistakes

- **Opening SSH to `0.0.0.0/0`.** Use your own `/32`, or better, Session Manager with no inbound rules.
- **Losing the private key.** AWS can't recover it. Keep it safe, or rely on Session Manager.
- **Putting access keys on an instance.** Use an instance profile; the credentials rotate automatically.
- **Putting secrets in user data.** It's readable by anyone with describe permissions and from IMDS. Use Secrets Manager or Parameter Store (Professional level).
- **Expecting user data to re-run after editing it.** It runs on first boot only.
- **Leaving IMDSv1 enabled.** Require IMDSv2 per instance and as the account default.
- **Session Manager shows the instance as offline.** Usually the instance profile is missing, the role lacks `AmazonSSMManagedInstanceCore`, or there's no outbound HTTPS path.
- **Forgetting Elastic IPs.** They bill hourly, attached or not, until released.
- **Trying to delete a security group still used by an instance.** Terminate the instance first.

## 7. Review questions

1. You lost the `.pem` file for a running Amazon Linux instance that has the SSM Agent and the right instance profile. How do you get back in?
2. Why can Session Manager work with a security group that has no inbound rules?
3. What two things make IMDSv2 resistant to SSRF attacks that worked against IMDSv1?
4. What is the difference between an IAM role and an instance profile?
5. You edited the user data of a stopped instance and started it. The new commands didn't run. Why?
6. An instance is stopped and started. Which of these change: private IP, auto-assigned public IP, Elastic IP, EBS data, instance store data?
7. Termination protection is on. Can the instance still be terminated by running `sudo shutdown -h now` inside it?

<details>
<summary>Answers</summary>

1. Connect with `aws ssm start-session`, then add a new public key to `~ec2-user/.ssh/authorized_keys` (or just keep using Session Manager).
2. The SSM Agent makes outbound HTTPS connections to the Systems Manager service, and your session is relayed over that. Nothing has to connect inbound.
3. It requires a `PUT` request with a custom header to get a session token (most SSRF can only issue simple `GET`s), and the token response has an IP hop limit so it can't travel beyond the instance.
4. The role holds permissions and a trust policy. The instance profile is the container that delivers a role to an EC2 instance; an instance profile holds one role.
5. User data runs only on the first boot by default.
6. Private IP: unchanged. Auto-assigned public IP: changes. Elastic IP: unchanged. EBS data: kept. Instance store data: lost.
7. Only if its shutdown behavior is set to `terminate`. Termination protection blocks the API call, not an OS-initiated shutdown. With the default shutdown behavior (`stop`) the instance just stops.

</details>

## Key takeaways

- Prefer **Session Manager**: no open ports, no keys, every session tied to IAM and logged.
- **User data** turns a blank instance into a working server on first boot; never put secrets in it.
- **Require IMDSv2** everywhere; the metadata service hands out the role's credentials.
- Give instances AWS access through **roles and instance profiles**, never stored access keys.
- Use **termination protection** on anything important, and **release Elastic IPs** you don't use.

**Previous:** [Chapter 07 · EC2 Fundamentals](07-ec2-fundamentals.md)
**Next:** [Chapter 09 · EBS Storage and Snapshots](09-ebs-storage-and-snapshots.md)
