# Chapter 04 · The AWS Console and CLI

> **Level:** Foundation · **Time:** ~2.5 hours · **Prerequisites:** Chapters 01-03 (a working `admin-sso` profile)
> **Exam relevance:** Cloud Practitioner, Domain 3 (methods of deploying and operating in the AWS Cloud); groundwork for every Associate exam

## Learning objectives

By the end of this chapter you can:

- Find your way around the AWS Management Console and use CloudShell.
- Explain how the CLI turns a command into a signed API call, and control it with global options.
- Choose an output format and extract exactly the fields you need with `--query` (JMESPath).
- Tell server-side `--filters` from client-side `--query`, and use both together.
- Handle pagination, `--dry-run`, waiters, auto-prompt and shell completion.
- Write a small, safe Bash script around the CLI, and make the same calls from Python with boto3.

---

## 1. Theory

### 1.1 One API, many front doors

Everything you do in AWS is an HTTPS request to a service endpoint, signed with your credentials (Signature Version 4). The console, the CLI, the SDKs and IaC tools are just different ways of building those requests.

```
 Console (browser) ─┐
 AWS CLI ───────────┤
 boto3 / SDKs ──────┼──► HTTPS + SigV4 ──► https://ec2.us-east-1.amazonaws.com ──► EC2 service
 Terraform / CDK ───┘          │
                               └── logged by CloudTrail, authorized by IAM
```

This is why something you can click, you can script. And why a permission error looks the same everywhere: IAM evaluated the request and said no.

### 1.2 Console tour

| Area | Where | What it's for |
|---|---|---|
| **Service search** | Top bar, or `Alt+S` / `Option+S` | Jump to a service, feature, doc page or even a resource type ("security groups") |
| **Region selector** | Top right | Sets the Region for regional services. The single most common source of "my resource is missing" |
| **Account menu** | Top right, your name | Account ID, Security credentials, Billing, switch role, sign out |
| **CloudShell icon** | Top bar (terminal icon) | Opens a browser shell already authenticated as you |
| **Console Home** | AWS logo | Widgets: recently visited, cost and usage, health, Trusted Advisor |
| **Favorites** | Star next to a service in search | Pins services to the top bar |
| **Notifications (bell)** | Top bar | AWS Health events affecting your account |
| **Unified settings** | Gear icon | Default Region, language, visual mode (light/dark) |
| **Resource Groups and Tag Editor** | Search "Tag Editor" | Find resources across Regions by tag |
| **Multi-session** | Account menu > Turn on multi-session support | Be signed in to up to 5 identities/accounts in one browser |

**Console strengths:** discovering services, visual dashboards, one-off investigation, reading resource details. **Console weaknesses:** not repeatable, not reviewable, easy to click the wrong Region, impossible to apply to 50 resources quickly. Use the console to explore and to look; use the CLI and IaC to change things.

### 1.3 AWS CloudShell

CloudShell is a free Amazon Linux 2023 environment in your browser, launched from the console.

| Property | Detail |
|---|---|
| Credentials | Inherits your console identity automatically; no `aws configure` needed |
| Preinstalled | AWS CLI v2, Python 3 with boto3, Node.js, git, jq, make, zip, and more |
| Storage | 1 GB persistent `$HOME` **per Region**; deleted after 120 days without use |
| Session | Idle sessions end after about 20-30 minutes of inactivity; files in `$HOME` persist |
| Cost | Free; you pay only for resources you create from it |
| Networking | Public internet by default; can also run inside a VPC (VPC environment) |
| Files | Actions > Upload file / Download file |

Use it when you're on a machine without the CLI, when you need a clean environment to rule out local config problems, or while you're still locking down your account (Chapter 03).

### 1.4 Anatomy of a CLI command

```
aws [global options] <service> <operation> [operation options]

aws --profile admin-sso --region eu-west-1 ec2 describe-instances --instance-ids i-0abc --output table
     └─────────── global options ────────┘ └svc┘ └── operation ──┘ └─ operation option ┘ └ global ┘
```

Global options can go anywhere on the line. The ones you'll use constantly:

| Option | Purpose |
|---|---|
| `--profile NAME` | Which named profile (credentials + settings) to use |
| `--region CODE` | Override the Region for this command |
| `--output json\|text\|table\|yaml\|yaml-stream` | Output format |
| `--query EXPR` | JMESPath expression to filter/reshape the output (client side) |
| `--no-paginate` | Return only the first page of results |
| `--no-cli-pager` | Print directly instead of piping into `less` |
| `--debug` | Print the full request/response and credential resolution (great for troubleshooting) |
| `--cli-input-json file://x.json` / `--cli-input-yaml` | Supply all parameters from a file |
| `--generate-cli-skeleton` | Print a template of every parameter the operation accepts |
| `--cli-auto-prompt` | Interactive prompt for this command |
| `--endpoint-url URL` | Send the request to a different endpoint (VPC endpoints, LocalStack) |

**Naming convention:** operations are the API action name in kebab-case. `DescribeInstances` becomes `describe-instances`, `CreateBucket` becomes `create-bucket`. If you know the API, you know the CLI.

**Two kinds of S3 commands:** `aws s3` (high-level: `ls`, `cp`, `sync`, `rb`) and `aws s3api` (one command per API call). Most services have only the API-style form.

### 1.5 Output formats

| Format | Looks like | Best for |
|---|---|---|
| `json` (default) | Full nested JSON | Piping to `jq`, saving, reading everything |
| `text` | Tab-separated values, one record per line | Shell scripts: `for id in $(...)`, `cut`, `awk` |
| `table` | Boxed ASCII table | Humans at a terminal |
| `yaml` | YAML | Readability, feeding into YAML tools |
| `yaml-stream` | YAML, streamed page by page | Very large results |

Set the default with `aws configure set output table --profile admin-sso`, or override per command with `--output`.

### 1.6 JMESPath and `--query`

`--query` runs a JMESPath expression on the response **after** it arrives. The essentials:

| Expression | Meaning | Example |
|---|---|---|
| `a.b` | Field access | `Parameter.Value` |
| `list[]` | Flatten / project a list | `Reservations[].Instances[]` |
| `list[0]`, `list[-1]` | Index | `Instances[0].InstanceId` |
| `[a, b]` | Multi-select list (one row per item in `text`/`table`) | `[InstanceId, State.Name]` |
| `{X: a, Y: b}` | Multi-select hash (named columns) | `{ID: InstanceId, Type: InstanceType}` |
| `[?cond]` | Filter | `[?State.Name=='running']` |
| `` `literal` `` | JSON literal in backticks | `` [?Size > `100`] `` |
| `&&`, `\|\|`, `!` | Boolean logic | `[?State.Name=='running' && InstanceType=='t3.micro']` |
| `\|` | Pipe: stop projecting, apply to whole result | `Reservations[].Instances[] \| [0]` |
| Functions | `length()`, `sort_by()`, `max_by()`, `contains()`, `starts_with()`, `join()` | `sort_by(Images, &CreationDate)[-1]` |

**Tag lookup** (a pattern you'll use forever): tags are a list of `{Key, Value}` pairs, so:

```
Tags[?Key=='Name'].Value | [0]
```

**Quoting tip:** wrap the whole query in double quotes and string literals in single quotes: `"[?State.Name=='running']"`. Number literals need backticks, which Bash would interpret inside double quotes, so use single quotes around queries that contain backticks.

### 1.7 `--filters` vs `--query`

| | `--filters` | `--query` |
|---|---|---|
| Where it runs | Server side (AWS) | Client side (your CLI) |
| Effect | Less data returned, faster, fewer pages | Reshapes whatever was returned |
| Availability | Only on some operations (mostly EC2 `describe-*`), with fixed filter names | Every command |
| Syntax | `Name=instance-state-name,Values=running,stopped` | JMESPath |

Best practice: **filter on the server, shape on the client**.

```bash
aws ec2 describe-instances \
  --filters Name=instance-state-name,Values=running Name=tag:Env,Values=dev \
  --query "Reservations[].Instances[].InstanceId"
```

Multiple `Values` in one filter are OR; multiple filters are AND. Tag filters use `Name=tag:<Key>`; `Name=tag-key,Values=Env` matches any instance that has the key.

### 1.8 Pagination

API responses are returned in pages (e.g. 1,000 S3 objects per `ListObjectsV2` call). By default the **CLI follows every page automatically** and merges the results.

| Option | What it does |
|---|---|
| (default) | Fetch all pages, merge, then apply `--query` |
| `--page-size N` | Ask the service for N items per API call. Same total, more (smaller) calls. Helps avoid timeouts on huge listings |
| `--max-items N` | Stop after N items total; prints a `NextToken` you can resume from |
| `--starting-token TOKEN` | Resume from a previous `NextToken` |
| `--no-paginate` | Make a single API call and return just the first page |

### 1.9 Dry runs and waiters

**`--dry-run`** (EC2 and a few other services): AWS checks permissions and parameters without doing anything.

- `DryRunOperation` error = "this would have succeeded". Good.
- `UnauthorizedOperation` error = "you lack permission".

**Waiters** block until a resource reaches a state, polling for you (for EC2, every 15 seconds up to 40 times, i.e. 10 minutes). They replace fragile `sleep` loops:

```
run-instances ──► wait instance-running ──► wait instance-status-ok ──► (ready for SSH)
terminate-instances ──► wait instance-terminated ──► (safe to delete the security group)
```

List a service's waiters with `aws ec2 wait help`. If a waiter times out it exits with code 255.

### 1.10 Productivity features

- **Auto-prompt:** `aws --cli-auto-prompt` or set `cli_auto_prompt = on-partial` in a profile. It gives fuzzy completion for services, operations, parameters and even resource values, plus inline docs (F3 toggles the doc panel).
- **Shell completion:** `aws_completer` completes services and options when you press Tab.
- **Pager:** CLI v2 pipes output into `less` by default. In scripts, disable it with `--no-cli-pager`, `export AWS_PAGER=""`, or `cli_pager =` in the config.
- **Aliases:** `~/.aws/cli/alias` lets you define shortcuts such as `whoami = sts get-caller-identity`.

### 1.11 Exit codes (for scripts)

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | `aws s3` commands: one or more transfers failed |
| 2 | Command line could not be parsed, or `aws s3` skipped files |
| 130 | Interrupted (Ctrl+C) |
| 252 | Invalid command syntax or unknown parameter |
| 253 | Invalid environment or configuration (e.g. missing credentials) |
| 254 | The service returned an error (e.g. AccessDenied, NotFound) |
| 255 | General catch-all error (including waiter timeouts) |

### 1.12 Introducing boto3

boto3 is the AWS SDK for Python. It reads the same `~/.aws/config` and `~/.aws/credentials` files and follows the same precedence rules as the CLI (which is itself built on botocore, boto3's foundation).

| Concept | CLI equivalent |
|---|---|
| `boto3.Session(profile_name="admin-sso")` | `--profile admin-sso` |
| `session.client("ec2", region_name="us-east-1")` | `aws ec2 ... --region us-east-1` |
| `ec2.describe_instances(Filters=[...])` | `aws ec2 describe-instances --filters ...` (snake_case method, PascalCase params) |
| `ec2.get_paginator("describe_instances")` | Automatic pagination |
| `ec2.get_waiter("instance_running")` | `aws ec2 wait instance-running` |
| `botocore.exceptions.ClientError` | Exit code 254 |

Use the CLI for interactive work and simple scripts; switch to boto3 when you need real logic (loops with conditions, error handling, data transformation, Lambda functions).

---

## 2. Real-world scenario

### "Greenleaf Logistics" and the Friday-afternoon audit

**The company:** Greenleaf Logistics has 3 AWS accounts and ~240 EC2 instances across 4 Regions. The two-person ops team does everything in the console.

**The problem:**

- Finance asks every month for "all running instances, their type, owner tag and Region". It takes one engineer about 6 hours of clicking through Regions and copying into a spreadsheet, and the result usually has errors.
- A teammate terminated the wrong instance last quarter: the console was set to `eu-west-1`, not `us-east-1`, and two instances had the same Name tag.
- New instances are launched by clicking through a wizard; settings drift between environments (missing tags, wrong instance types).

**The CLI solution:**

| Problem | CLI technique | Result |
|---|---|---|
| Monthly inventory | Loop over `describe-regions`, `describe-instances` with `--filters` and `--query` into `--output text` > CSV | 6 hours becomes a 40-second script |
| Wrong-Region mistakes | Explicit `--region` and `--profile` in every scripted command | Region is visible in the command, reviewable in Git |
| Wrong instance terminated | Select by instance ID from a filtered query; `--dry-run` first | No more name-based guessing |
| Inconsistent launches | `--cli-input-json` files stored in Git, one per environment | Identical launches, reviewable changes |
| Scripts racing ahead | `aws ec2 wait instance-running` instead of `sleep 60` | Reliable automation |
| Missing owner tags | Nightly boto3 script reports untagged instances to Slack | Tag coverage from 61% to 98% in a month |

**Outcome:** about 70 engineer-hours a year saved on inventory alone, zero wrong-Region incidents since, and the launch JSON files became the team's first step toward Infrastructure as Code.

**Lesson:** the console is for looking; the CLI is for doing. Anything you do twice should be a command, and anything you do weekly should be a script.

---

## 3. Commands

Assume `export AWS_PROFILE=admin-sso` and Region `us-east-1`.

### 3.1 CloudShell and the CLI environment

```bash
aws --version
aws configure list
cat ~/.aws/config        # in CloudShell, this may not exist: credentials come from the console session
df -h ~                  # your persistent 1 GB home
```

### 3.2 Output formats side by side

```bash
aws ec2 describe-availability-zones --query "AvailabilityZones[].[ZoneName,ZoneId]" --output json
aws ec2 describe-availability-zones --query "AvailabilityZones[].[ZoneName,ZoneId]" --output text
aws ec2 describe-availability-zones --query "AvailabilityZones[].[ZoneName,ZoneId]" --output table
aws ec2 describe-availability-zones --query "AvailabilityZones[].[ZoneName,ZoneId]" --output yaml
```

Same data, four shapes. `text` gives `us-east-1a<TAB>use1-az6`, one line per zone.

### 3.3 `--query` recipes

```bash
# Named columns for each instance
aws ec2 describe-instances --query \
  "Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,State:State.Name,AZ:Placement.AvailabilityZone,Name:Tags[?Key=='Name'].Value|[0]}" \
  --output table

# Only running instances (client-side filter expression)
aws ec2 describe-instances \
  --query "Reservations[].Instances[?State.Name=='running'].InstanceId[]" --output text

# Newest Amazon Linux 2023 AMI owned by Amazon
aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023*-x86_64" "Name=state,Values=available" \
  --query "sort_by(Images, &CreationDate)[-1].[ImageId,Name]" --output text

# Count your S3 buckets
aws s3api list-buckets --query "length(Buckets)"

# Volumes larger than 100 GiB (note single quotes because of the backtick literal)
aws ec2 describe-volumes --query 'Volumes[?Size > `100`].[VolumeId,Size]' --output table
```

- `Tags[?Key=='Name'].Value|[0]`: filter the tag list to the Name tag, then take the first value (or null).
- `sort_by(Images, &CreationDate)[-1]`: `&` passes the field as a sort key; `[-1]` is the newest.
- `length()`: counts elements.

An easier way to get the latest AL2023 AMI is the public SSM parameter:

```bash
aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query "Parameter.Value" --output text
```

### 3.4 Server-side `--filters`

```bash
aws ec2 describe-instances \
  --filters Name=instance-type,Values=t2.micro,t3.micro \
            Name=instance-state-name,Values=running,stopped \
  --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name]" \
  --output table
```

- First filter: type is t2.micro **or** t3.micro.
- Second filter: **and** state is running or stopped.
- Filter names are listed under `--filters` in `aws ec2 describe-instances help`.

### 3.5 Pagination

```bash
aws s3api list-objects-v2 --bucket my-big-bucket --max-items 5 \
  --query "{Keys: Contents[].Key, Next: NextToken}"
```

```json
{
    "Keys": ["a.txt", "b.txt", "c.txt", "d.txt", "e.txt"],
    "Next": "eyJDb250aW51YXRpb25Ub2tlbiI6IG51bGwsICJib3RvX3RydW5jYXRlX2Ftb3VudCI6IDV9"
}
```

```bash
aws s3api list-objects-v2 --bucket my-big-bucket --max-items 5 \
  --starting-token eyJDb250aW51YXRpb25Ub2tlbiI6IG51bGwsICJib3RvX3RydW5jYXRlX2Ftb3VudCI6IDV9

aws ec2 describe-instances --page-size 50     # all results, fetched 50 per API call
aws ec2 describe-instances --no-paginate      # only the first API page
```

### 3.6 `--dry-run`

```bash
aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --dry-run
```

```
An error occurred (DryRunOperation) when calling the RunInstances operation:
Request would have succeeded, but DryRun flag is set.
```

- `--image-id resolve:ssm:...`: EC2 resolves the public SSM parameter to the current AMI ID at launch.
- `--dry-run`: validate only. The command "fails" with exit code 254 even on success; that's expected.

### 3.7 Launch, wait, inspect, terminate

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --count 1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=cli-lab},{Key=Env,Value=lab}]' \
  --query "Instances[0].InstanceId" --output text)
echo "$INSTANCE_ID"

aws ec2 wait instance-running --instance-ids "$INSTANCE_ID"
echo "running"

aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query "Reservations[0].Instances[0].{State:State.Name,AZ:Placement.AvailabilityZone,PublicIP:PublicIpAddress}"
```

- `--count 1`: number of instances.
- `--tag-specifications`: tag the instance at creation (shorthand syntax; note the single quotes).
- No `--subnet-id` or `--security-group-ids`: the default VPC, a default subnet and the default security group are used.
- `wait instance-running`: returns when the state is `running`, or exits 255 after 10 minutes.

### 3.8 Skeletons and input files

```bash
aws ec2 run-instances --generate-cli-skeleton input > launch.json
# edit launch.json: keep ImageId, InstanceType, MinCount, MaxCount, TagSpecifications; delete the rest
aws ec2 run-instances --cli-input-json file://launch.json --dry-run
```

`--generate-cli-skeleton yaml-input` and `--cli-input-yaml` do the same with YAML.

### 3.9 Auto-prompt, completion, pager, aliases, debug

```bash
aws --cli-auto-prompt                                   # full interactive prompt
aws configure set cli_auto_prompt on-partial            # prompt only when a command is incomplete

# Bash tab completion (add to ~/.bashrc)
complete -C "$(which aws_completer)" aws
# Zsh (add to ~/.zshrc)
autoload bashcompinit && bashcompinit
autoload -Uz compinit && compinit
complete -C "$(which aws_completer)" aws

aws configure set cli_pager ""                          # disable the pager for the profile
export AWS_PAGER=""                                     # or for this shell only

mkdir -p ~/.aws/cli && printf '[toplevel]\nwhoami = sts get-caller-identity\n' > ~/.aws/cli/alias
aws whoami

aws s3 ls --debug 2>&1 | grep -i -E "credential|endpoint" | head
```

- `aws_completer` is installed next to `aws` (e.g. `/usr/local/bin/aws_completer`).
- `--debug` logs go to stderr, hence `2>&1`.

### 3.10 A safe Bash script: multi-Region inventory

```bash
#!/usr/bin/env bash
set -euo pipefail
export AWS_PAGER=""
PROFILE="${1:-admin-sso}"

echo "region,instance_id,type,state,name"
for region in $(aws ec2 describe-regions --profile "$PROFILE" \
                  --query "Regions[].RegionName" --output text); do
  aws ec2 describe-instances --profile "$PROFILE" --region "$region" \
    --filters Name=instance-state-name,Values=running,stopped \
    --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name,Tags[?Key=='Name'].Value|[0]]" \
    --output text |
  while read -r id type state name; do
    echo "$region,$id,$type,$state,$name"
  done
done
```

- `set -euo pipefail`: stop on any error, unset variable or failed pipe stage.
- `--output text` + `while read`: one instance per line, fields split by tabs.
- Save as `inventory.sh`, run `bash inventory.sh admin-sso > inventory.csv`.

### 3.11 The same thing in boto3

```python
import boto3

session = boto3.Session(profile_name="admin-sso")
regions = [r["RegionName"] for r in session.client("ec2", region_name="us-east-1").describe_regions()["Regions"]]

for region in regions:
    ec2 = session.client("ec2", region_name=region)
    paginator = ec2.get_paginator("describe_instances")
    pages = paginator.paginate(Filters=[{"Name": "instance-state-name", "Values": ["running", "stopped"]}])
    for page in pages:
        for res in page["Reservations"]:
            for inst in res["Instances"]:
                name = next((t["Value"] for t in inst.get("Tags", []) if t["Key"] == "Name"), "")
                print(f'{region},{inst["InstanceId"]},{inst["InstanceType"]},{inst["State"]["Name"]},{name}')
```

```bash
python3 -m pip install --user boto3     # already installed in CloudShell
python3 inventory.py
```

### 3.12 Command reference for this chapter

| Command / option | Purpose |
|---|---|
| `--output json\|text\|table\|yaml` | Choose output format |
| `--query "<JMESPath>"` | Shape/filter output client side |
| `--filters Name=...,Values=...` | Filter server side (EC2 and others) |
| `--max-items` / `--starting-token` / `--page-size` / `--no-paginate` | Control pagination |
| `--dry-run` | Check permissions and parameters without acting |
| `aws <svc> wait <condition>` | Block until a resource reaches a state |
| `--generate-cli-skeleton` / `--cli-input-json` | Parameter templates and input files |
| `--cli-auto-prompt` / `cli_auto_prompt` | Interactive command builder |
| `complete -C aws_completer aws` | Shell tab completion |
| `--no-cli-pager` / `AWS_PAGER=""` | Disable the pager |
| `--debug` | Trace requests and credential resolution |
| `aws ec2 run-instances` / `terminate-instances` | Launch and remove instances |

---

## 4. Hands-on lab

**Goal:** launch, inspect and terminate a Free Tier instance entirely from the CLI, then reproduce an inventory in Bash and Python.

1. Open **CloudShell** from the console. Run `aws sts get-caller-identity` and `df -h ~`. Upload a small file with *Actions > Upload file*, then close and reopen CloudShell to confirm it persisted.
2. On your own machine, enable tab completion (section 3.9) and set `cli_auto_prompt on-partial`. Type `aws ec2 describe-ins` and press Tab; then run `aws ec2` with no operation and explore the prompt.
3. Run the four output formats in section 3.2. Which would you use in a `for` loop?
4. Find the latest AL2023 AMI both ways (section 3.3): with `describe-images` + `sort_by`, and with the SSM parameter. Do the IDs match?
5. Run the `--dry-run` launch (section 3.6). Confirm you see `DryRunOperation`, and check `echo $?`.
6. Launch the instance for real (section 3.7), wait for it, and print its State, AZ and public IP.
7. Write a `--filters` + `--query` command that returns only instances tagged `Env=lab`, as a table with ID, type and state.
8. Run `aws ec2 describe-instances --max-items 1` and look for the `NextToken`.
9. Save and run the Bash inventory script (section 3.10). Then save and run the Python version (section 3.11). Compare outputs.
10. Terminate the instance (section 5) and use a waiter to confirm.

## 5. Cleanup

Terminate the lab instance and wait until it's gone:

```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
```

If you lost the variable, find it by tag:

```bash
aws ec2 describe-instances \
  --filters Name=tag:Name,Values=cli-lab Name=instance-state-name,Values=pending,running,stopped \
  --query "Reservations[].Instances[].InstanceId" --output text
```

Pass the returned IDs to `terminate-instances`. Local files (`launch.json`, `inventory.sh`, `inventory.py`, `inventory.csv`) can be removed with `rm`; files uploaded to CloudShell can be removed with `rm` inside CloudShell, or by *Actions > Delete* to wipe the whole home directory for that Region.

## 6. Common mistakes

- **Wrong Region.** Scripts should always pass `--region` explicitly or set it at the top. In the console, check the Region selector before creating anything.
- **Using `--query` when `--filters` exists.** Client-side filtering downloads everything first; on large accounts it's slow and can hit API throttling.
- **Forgetting that the CLI paginates for you.** You don't need to write your own `NextToken` loop in the CLI. You do in raw API calls (use boto3 paginators).
- **Bash eating backticks.** Queries containing JMESPath number literals need single quotes around them.
- **`sleep 60` instead of waiters.** Sometimes 60 seconds is too short, sometimes wasteful. Waiters poll the real state.
- **Scripts that hang in a pager.** Set `AWS_PAGER=""` in every script.
- **Treating the `DryRunOperation` error as a failure.** It's the success signal for a dry run.
- **Pasting credentials into CloudShell.** It already has your identity; adding keys there creates one more place for them to leak.

## 7. Review questions

1. What is the difference between `--filters` and `--query`? Which runs on the server?
2. Write a `--query` expression that returns the value of the `Owner` tag for every instance.
3. A `describe-instances` call returns 3,000 instances. What does the CLI do by default, and how would you fetch only the first 100?
4. You run `aws ec2 run-instances ... --dry-run` and get `UnauthorizedOperation`. What does it mean?
5. Why use `aws ec2 wait instance-terminated` before deleting a security group in a script?
6. Which output format is best for a Bash `for` loop, and why?
7. In boto3, what replaces the CLI's `--profile` option and automatic pagination?

<details>
<summary>Answers</summary>

1. `--filters` is applied by the AWS service (server side) and reduces what is returned; it exists only on some operations. `--query` is JMESPath applied by the CLI to whatever was returned (client side) and works on every command.
2. `"Reservations[].Instances[].Tags[?Key=='Owner'].Value | []"` (or per instance: `"Reservations[].Instances[].[InstanceId, Tags[?Key=='Owner'].Value|[0]]"`).
3. It follows every page automatically and returns all 3,000. Use `--max-items 100` (and `--starting-token` with the returned `NextToken` to continue).
4. Your identity doesn't have permission for `ec2:RunInstances` (or a related action/resource). Nothing was launched.
5. A security group can't be deleted while an instance (even a shutting-down one) still uses it; the waiter blocks until the instance is fully terminated, so the delete succeeds.
6. `text`: values are tab- and newline-separated with no quotes or brackets, so the shell splits them cleanly.
7. `boto3.Session(profile_name="...")` replaces `--profile`; `client.get_paginator("operation")` replaces automatic pagination.

</details>

## Key takeaways

- Console, CLI and SDKs all make the same signed API calls; IAM and CloudTrail see them identically.
- Use the console to explore and CloudShell for a ready-made, authenticated terminal.
- **Filter on the server (`--filters`), shape on the client (`--query`)**, and pick the output format for the consumer: `table` for humans, `text` for shells, `json` for tools.
- The CLI paginates for you; `--dry-run` checks permissions safely; waiters replace sleeps.
- When logic grows beyond a few lines of Bash, move to boto3: same credentials, same API, real programming language.

**Previous:** [Chapter 03 · Setting Up Your Account Safely](03-setting-up-your-account-safely.md)

**Next:** [Chapter 05 · IAM Fundamentals](05-iam-fundamentals.md)
