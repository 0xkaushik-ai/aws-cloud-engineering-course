# AWS CLI Cheat Sheet

A compact reference for the AWS CLI v2 commands used throughout the course, grouped by service. Each block is meant to be copied, adjusted and run. Placeholders are in `<angle-brackets>` or are obviously fake IDs such as `i-0123456789abcdef0`.

Conventions used here:

- Region `us-east-1` unless a command needs another one.
- Read-only commands (`describe-*`, `list-*`, `get-*`) are safe to run anywhere. Commands that create, modify or delete are marked with a comment when they cost money or are destructive.
- Full details for any command: `aws <service> <command> help`, or the AWS CLI Command Reference online.

The chapter where each service is taught is given in brackets, for example [F04] = Foundation chapter 04, [A07] = Associate chapter 07, [P10] = Professional chapter 10, [S02] = Senior chapter 02.

---

## 1. Configuration, profiles and output [F04]

```bash
aws --version                                  # confirm CLI v2
aws configure                                  # interactive: key, secret, region, output (default profile)
aws configure --profile dev                    # same, for a named profile
aws configure sso                              # set up an IAM Identity Center (SSO) profile [S03]
aws sso login --profile dev                    # refresh SSO credentials in the browser
aws configure list                             # where each setting comes from (env, file, ...)
aws configure list-profiles                    # all profiles in ~/.aws/config
aws configure get region --profile dev         # read one setting
aws configure set region us-west-2 --profile dev
```

Choosing profile, region and output per command or per shell:

```bash
aws s3 ls --profile dev --region us-east-1 --output table
export AWS_PROFILE=dev                         # applies to every later command in this shell
export AWS_REGION=us-east-1                    # AWS_DEFAULT_REGION also works
export AWS_PAGER=""                            # disable the pager (useful in scripts)
aws ec2 describe-instances --no-cli-pager      # disable the pager for one command
```

Assuming a role through a profile (in `~/.aws/config`):

```ini
[profile prod-admin]
role_arn = arn:aws:iam::111122223333:role/Admin
source_profile = default
mfa_serial = arn:aws:iam::444455556666:mfa/alice
region = us-east-1
```

Output formats: `json` (default, for scripts), `text` (tab-separated, for `while read` loops), `table` (for humans), `yaml`, `yaml-stream`.

Useful global options:

| Option | Effect |
|---|---|
| `--profile` / `--region` / `--output` | Override config for one command |
| `--query '<JMESPath>'` | Filter output client-side (section 22) |
| `--dry-run` | EC2 only: check permissions without making the change |
| `--no-cli-pager` | Don't send output through `less` |
| `--debug` | Print the HTTP requests and credential resolution (troubleshooting) |
| `--cli-input-json file://x.json` | Take all parameters from a JSON file |
| `--generate-cli-skeleton` | Print a JSON template of all parameters |
| `--no-paginate` | Return only the first page |
| `--max-items N` / `--page-size N` | Control CLI pagination |

---

## 2. STS: who am I, and assuming roles [F04, A14]

```bash
aws sts get-caller-identity                    # account, ARN and user ID of the current credentials
aws sts get-caller-identity --query Account --output text

# Assume a role and export the temporary credentials
CREDS=$(aws sts assume-role \
  --role-arn arn:aws:iam::111122223333:role/ReadOnly \
  --role-session-name alice-audit \
  --duration-seconds 3600 \
  --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)
export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | cut -f1)
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | cut -f2)
export AWS_SESSION_TOKEN=$(echo "$CREDS" | cut -f3)

aws sts get-session-token --serial-number arn:aws:iam::111122223333:mfa/alice --token-code 123456
aws sts decode-authorization-message --encoded-message <msg>   # decode an EC2 "encoded authorization failure"
```

---

## 3. IAM [F05, A14]

```bash
# Users, groups, keys
aws iam list-users --query 'Users[].UserName'
aws iam create-user --user-name alice
aws iam add-user-to-group --user-name alice --group-name Developers
aws iam list-access-keys --user-name alice
aws iam get-access-key-last-used --access-key-id AKIAIOSFODNN7EXAMPLE
aws iam update-access-key --user-name alice --access-key-id AKIA... --status Inactive
aws iam delete-access-key --user-name alice --access-key-id AKIA...

# Policies
aws iam create-policy --policy-name S3ReadReports --policy-document file://policy.json
aws iam attach-user-policy  --user-name alice --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam attach-role-policy  --role-name app-role --policy-arn <arn>
aws iam list-attached-role-policies --role-name app-role
aws iam get-policy-version --policy-arn <arn> --version-id v1

# Roles and instance profiles
aws iam create-role --role-name app-role --assume-role-policy-document file://trust.json
aws iam create-instance-profile --instance-profile-name app-profile
aws iam add-role-to-instance-profile --instance-profile-name app-profile --role-name app-role

# Audit
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 -d > report.csv
aws iam get-account-summary
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:user/alice \
  --action-names s3:GetObject --resource-arns arn:aws:s3:::reports/q1.csv
aws accessanalyzer list-findings --analyzer-arn <analyzer-arn>
```

---

## 4. EC2 [F07, F08, F09]

```bash
# Find an AMI: latest Amazon Linux 2023 via the public SSM parameter
aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text

# Launch (costs money once outside Free Tier)
aws ec2 run-instances \
  --image-id ami-0123456789abcdef0 --instance-type t3.micro \
  --subnet-id subnet-0123 --security-group-ids sg-0123 \
  --iam-instance-profile Name=app-profile \
  --user-data file://user-data.sh \
  --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-1}]'

aws ec2 describe-instances --instance-ids i-0123456789abcdef0
aws ec2 start-instances     --instance-ids i-0123456789abcdef0
aws ec2 stop-instances      --instance-ids i-0123456789abcdef0
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0      # destructive
aws ec2 wait instance-running --instance-ids i-0123456789abcdef0
aws ec2 get-console-output --instance-id i-0123456789abcdef0 --latest --output text

# Key pairs and security groups
aws ec2 create-key-pair --key-name lab --query KeyMaterial --output text > lab.pem
aws ec2 create-security-group --group-name web-sg --description "web" --vpc-id vpc-0123
aws ec2 authorize-security-group-ingress --group-id sg-0123 --protocol tcp --port 443 --cidr 0.0.0.0/0
aws ec2 revoke-security-group-ingress    --group-id sg-0123 --protocol tcp --port 22  --cidr 0.0.0.0/0

# EBS volumes and snapshots
aws ec2 create-volume --availability-zone us-east-1a --size 10 --volume-type gp3
aws ec2 attach-volume --volume-id vol-0123 --instance-id i-0123 --device /dev/sdf
aws ec2 modify-volume --volume-id vol-0123 --size 20
aws ec2 create-snapshot --volume-id vol-0123 --description "before upgrade"
aws ec2 describe-snapshots --owner-ids self
aws ec2 delete-snapshot --snapshot-id snap-0123                     # destructive
aws ec2 create-image --instance-id i-0123 --name web-golden-2026-01 --no-reboot

# Elastic IPs (an EIP not attached to a running instance is billed; public IPv4 is billed too, check current)
aws ec2 allocate-address --domain vpc
aws ec2 associate-address --instance-id i-0123 --allocation-id eipalloc-0123
aws ec2 release-address --allocation-id eipalloc-0123

# Instance types and pricing helpers
aws ec2 describe-instance-types --instance-types t3.micro m7g.large \
  --query 'InstanceTypes[].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB]' --output table
aws ec2 describe-spot-price-history --instance-types m5.large \
  --product-descriptions "Linux/UNIX" --max-items 5
```

---

## 5. S3 (high-level `s3`) and S3 API (`s3api`) [F10, F11, A09]

High-level commands (work on files and prefixes):

```bash
aws s3 ls                                          # list buckets
aws s3 ls s3://my-bucket/logs/ --recursive --human-readable --summarize
aws s3 mb s3://my-bucket-unique-name --region us-east-1
aws s3 cp file.txt s3://my-bucket/path/
aws s3 cp s3://my-bucket/path/file.txt .
aws s3 cp ./site s3://my-bucket/ --recursive
aws s3 sync ./site s3://my-bucket/ --delete        # mirror; --delete removes extra remote objects
aws s3 sync ./site s3://my-bucket/ --exclude "*.tmp" --dryrun
aws s3 mv s3://my-bucket/a.txt s3://my-bucket/archive/a.txt
aws s3 rm s3://my-bucket/path/ --recursive         # destructive
aws s3 rb s3://my-bucket --force                   # empties then deletes (not versioned objects)
aws s3 presign s3://my-bucket/report.pdf --expires-in 3600
aws s3 website s3://my-bucket/ --index-document index.html --error-document error.html
```

API-level commands (bucket configuration and object metadata):

```bash
aws s3api head-object --bucket my-bucket --key report.pdf
aws s3api put-public-access-block --bucket my-bucket \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api get-bucket-policy --bucket my-bucket --query Policy --output text
aws s3api put-bucket-policy --bucket my-bucket --policy file://bucket-policy.json
aws s3api put-bucket-versioning --bucket my-bucket --versioning-configuration Status=Enabled
aws s3api list-object-versions --bucket my-bucket --prefix report.pdf
aws s3api put-bucket-encryption --bucket my-bucket --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms","KMSMasterKeyID":"alias/app"},"BucketKeyEnabled":true}]}'
aws s3api put-bucket-lifecycle-configuration --bucket my-bucket --lifecycle-configuration file://lifecycle.json
aws s3api put-bucket-replication --bucket my-bucket --replication-configuration file://replication.json
aws s3api get-bucket-location --bucket my-bucket
aws s3api list-objects-v2 --bucket my-bucket --prefix logs/ --query 'Contents[].{Key:Key,Size:Size}'
```

Emptying a versioned bucket before deleting it (object versions first, then delete markers; skip a `delete-objects` call if its list is empty):

```bash
aws s3api list-object-versions --bucket my-bucket \
  --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json > versions.json
aws s3api delete-objects --bucket my-bucket --delete file://versions.json      # max 1000 keys per call
aws s3api list-object-versions --bucket my-bucket \
  --query '{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}' --output json > markers.json
aws s3api delete-objects --bucket my-bucket --delete file://markers.json
aws s3 rb s3://my-bucket
```

For large buckets, a lifecycle rule that expires all versions is cheaper and simpler than scripted deletes.

---

## 6. VPC networking [F12, A01, A02, S04]

```bash
aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=main}]'
aws ec2 modify-vpc-attribute --vpc-id vpc-0123 --enable-dns-hostnames '{"Value":true}'
aws ec2 create-subnet --vpc-id vpc-0123 --cidr-block 10.0.1.0/24 --availability-zone us-east-1a
aws ec2 modify-subnet-attribute --subnet-id subnet-0123 --map-public-ip-on-launch

aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --internet-gateway-id igw-0123 --vpc-id vpc-0123
aws ec2 create-route-table --vpc-id vpc-0123
aws ec2 create-route --route-table-id rtb-0123 --destination-cidr-block 0.0.0.0/0 --gateway-id igw-0123
aws ec2 associate-route-table --route-table-id rtb-0123 --subnet-id subnet-0123

# NAT gateway: billed per hour and per GB processed, delete when done
aws ec2 create-nat-gateway --subnet-id subnet-public --allocation-id eipalloc-0123
aws ec2 create-route --route-table-id rtb-private --destination-cidr-block 0.0.0.0/0 --nat-gateway-id nat-0123
aws ec2 delete-nat-gateway --nat-gateway-id nat-0123

# Endpoints, peering, flow logs
aws ec2 create-vpc-endpoint --vpc-id vpc-0123 --service-name com.amazonaws.us-east-1.s3 \
  --vpc-endpoint-type Gateway --route-table-ids rtb-private
aws ec2 create-vpc-endpoint --vpc-id vpc-0123 --service-name com.amazonaws.us-east-1.ssm \
  --vpc-endpoint-type Interface --subnet-ids subnet-a subnet-b --security-group-ids sg-0123 \
  --private-dns-enabled                                  # interface endpoints are billed hourly
aws ec2 create-vpc-peering-connection --vpc-id vpc-a --peer-vpc-id vpc-b
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id pcx-0123
aws ec2 create-flow-logs --resource-type VPC --resource-ids vpc-0123 --traffic-type ALL \
  --log-destination-type cloud-watch-logs --log-group-name /vpc/flow \
  --deliver-logs-permission-arn arn:aws:iam::111122223333:role/flow-logs-role

# Network ACLs
aws ec2 create-network-acl-entry --network-acl-id acl-0123 --ingress --rule-number 100 \
  --protocol tcp --port-range From=443,To=443 --cidr-block 0.0.0.0/0 --rule-action allow

# Transit Gateway [S04] (billed per attachment-hour and per GB)
aws ec2 create-transit-gateway --description "hub"
aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id tgw-0123 \
  --vpc-id vpc-0123 --subnet-ids subnet-a subnet-b
aws ec2 describe-transit-gateway-attachments
```

---

## 7. Elastic Load Balancing (`elbv2`) [A03]

```bash
# ALBs and NLBs are billed per hour plus capacity units
aws elbv2 create-load-balancer --name web-alb --type application \
  --subnets subnet-a subnet-b --security-groups sg-alb
aws elbv2 create-target-group --name web-tg --protocol HTTP --port 80 --vpc-id vpc-0123 \
  --target-type instance --health-check-path /health
aws elbv2 register-targets --target-group-arn <tg-arn> --targets Id=i-0123 Id=i-0456
aws elbv2 create-listener --load-balancer-arn <alb-arn> --protocol HTTPS --port 443 \
  --certificates CertificateArn=<acm-arn> \
  --default-actions Type=forward,TargetGroupArn=<tg-arn>
aws elbv2 describe-target-health --target-group-arn <tg-arn> \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State,TargetHealth.Reason]' --output table
aws elbv2 describe-load-balancers --query 'LoadBalancers[].[LoadBalancerName,DNSName,State.Code]' --output table
aws elbv2 delete-listener --listener-arn <listener-arn>
aws elbv2 delete-load-balancer --load-balancer-arn <alb-arn>
aws elbv2 delete-target-group --target-group-arn <tg-arn>
```

---

## 8. Auto Scaling [A04]

```bash
aws ec2 create-launch-template --launch-template-name web-lt \
  --launch-template-data file://lt-data.json
aws ec2 create-launch-template-version --launch-template-name web-lt \
  --source-version 1 --launch-template-data '{"ImageId":"ami-0123456789abcdef0"}'

aws autoscaling create-auto-scaling-group --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-lt,Version='$Latest' \
  --min-size 2 --max-size 6 --desired-capacity 2 \
  --vpc-zone-identifier "subnet-a,subnet-b" \
  --target-group-arns <tg-arn> --health-check-type ELB --health-check-grace-period 120

aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name cpu50 --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{"PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},"TargetValue":50.0}'

aws autoscaling set-desired-capacity --auto-scaling-group-name web-asg --desired-capacity 4
aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-items 10
aws autoscaling start-instance-refresh --auto-scaling-group-name web-asg \
  --preferences '{"MinHealthyPercentage":90}'
aws autoscaling update-auto-scaling-group --auto-scaling-group-name web-asg --min-size 0 --desired-capacity 0
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name web-asg --force-delete
```

---

## 9. Route 53 [A05]

```bash
aws route53 list-hosted-zones
aws route53 list-resource-record-sets --hosted-zone-id Z0123456789ABC
aws route53 change-resource-record-sets --hosted-zone-id Z0123456789ABC --change-batch file://change.json
aws route53 get-change --id C0123456789ABC
aws route53 create-health-check --caller-reference $(date +%s) \
  --health-check-config Type=HTTPS,FullyQualifiedDomainName=app.example.com,Port=443,ResourcePath=/health
```

`change.json` (UPSERT an alias to an ALB):

```json
{"Changes":[{"Action":"UPSERT","ResourceRecordSet":{
  "Name":"app.example.com","Type":"A",
  "AliasTarget":{"HostedZoneId":"<alb-canonical-zone-id>","DNSName":"<alb-dns-name>","EvaluateTargetHealth":true}}}]}
```

---

## 10. RDS and Aurora [F13, A06]

```bash
# Billed per hour while running (and storage while stopped)
aws rds create-db-subnet-group --db-subnet-group-name db-private \
  --db-subnet-group-description "private" --subnet-ids subnet-a subnet-b
aws rds create-db-instance --db-instance-identifier app-db \
  --engine postgres --db-instance-class db.t3.micro --allocated-storage 20 \
  --master-username dbadmin --manage-master-user-password \
  --db-subnet-group-name db-private --vpc-security-group-ids sg-db \
  --no-publicly-accessible --backup-retention-period 7 --storage-encrypted
aws rds wait db-instance-available --db-instance-identifier app-db
aws rds describe-db-instances \
  --query 'DBInstances[].[DBInstanceIdentifier,Engine,DBInstanceStatus,Endpoint.Address,MultiAZ]' --output table
aws rds modify-db-instance --db-instance-identifier app-db --multi-az --apply-immediately
aws rds create-db-snapshot --db-instance-identifier app-db --db-snapshot-identifier app-db-pre-upgrade
aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier app-db \
  --target-db-instance-identifier app-db-restored --restore-time 2026-01-15T10:00:00Z
aws rds create-db-instance-read-replica --db-instance-identifier app-db-replica \
  --source-db-instance-identifier app-db
aws rds reboot-db-instance --db-instance-identifier app-db --force-failover   # test Multi-AZ failover
aws rds stop-db-instance  --db-instance-identifier app-db                    # auto-restarts after 7 days
aws rds delete-db-instance --db-instance-identifier app-db \
  --skip-final-snapshot --delete-automated-backups                           # destructive

# Aurora
aws rds describe-db-clusters --query 'DBClusters[].[DBClusterIdentifier,Engine,Status,Endpoint,ReaderEndpoint]'
aws rds failover-db-cluster --db-cluster-identifier app-aurora
```

---

## 11. DynamoDB [A07]

```bash
aws dynamodb create-table --table-name Orders \
  --attribute-definitions AttributeName=pk,AttributeType=S AttributeName=sk,AttributeType=S \
  --key-schema AttributeName=pk,KeyType=HASH AttributeName=sk,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST
aws dynamodb wait table-exists --table-name Orders
aws dynamodb put-item --table-name Orders \
  --item '{"pk":{"S":"CUST#42"},"sk":{"S":"ORDER#2026-01-15"},"total":{"N":"99.50"}}'
aws dynamodb get-item --table-name Orders \
  --key '{"pk":{"S":"CUST#42"},"sk":{"S":"ORDER#2026-01-15"}}' --consistent-read
aws dynamodb query --table-name Orders \
  --key-condition-expression 'pk = :p AND begins_with(sk, :s)' \
  --expression-attribute-values '{":p":{"S":"CUST#42"},":s":{"S":"ORDER#2026"}}'
aws dynamodb update-item --table-name Orders \
  --key '{"pk":{"S":"CUST#42"},"sk":{"S":"ORDER#2026-01-15"}}' \
  --update-expression 'SET #st = :s' --condition-expression 'attribute_exists(pk)' \
  --expression-attribute-names '{"#st":"status"}' --expression-attribute-values '{":s":{"S":"SHIPPED"}}'
aws dynamodb scan --table-name Orders --select COUNT          # scans read the whole table: avoid in production
aws dynamodb update-continuous-backups --table-name Orders \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true
aws dynamodb update-time-to-live --table-name Orders \
  --time-to-live-specification Enabled=true,AttributeName=expiresAt
aws dynamodb delete-table --table-name Orders                 # destructive
```

---

## 12. Lambda [A11, P08]

```bash
zip function.zip app.py
aws lambda create-function --function-name hello \
  --runtime python3.12 --handler app.handler --zip-file fileb://function.zip \
  --role arn:aws:iam::111122223333:role/lambda-exec --timeout 10 --memory-size 256
aws lambda update-function-code --function-name hello --zip-file fileb://function.zip
aws lambda update-function-configuration --function-name hello \
  --environment 'Variables={LOG_LEVEL=info}'
aws lambda invoke --function-name hello \
  --cli-binary-format raw-in-base64-out --payload '{"name":"world"}' out.json && cat out.json
aws lambda publish-version --function-name hello
aws lambda create-alias --function-name hello --name live --function-version 3
aws lambda update-alias --function-name hello --name live --function-version 4 \
  --routing-config 'AdditionalVersionWeights={"3"=0.9}'      # weighted alias for a canary [P15]
aws lambda put-function-concurrency --function-name hello --reserved-concurrent-executions 50
aws lambda create-event-source-mapping --function-name hello \
  --event-source-arn arn:aws:sqs:us-east-1:111122223333:jobs --batch-size 10
aws lambda add-permission --function-name hello --statement-id s3invoke \
  --action lambda:InvokeFunction --principal s3.amazonaws.com --source-arn arn:aws:s3:::my-bucket
aws lambda get-account-settings
aws lambda delete-function --function-name hello
```

Choose a runtime that is currently supported; check the Lambda runtimes page.

---

## 13. API Gateway, SQS, SNS, EventBridge, Step Functions [A12, A13, P08]

```bash
# API Gateway (HTTP API, v2)
aws apigatewayv2 create-api --name hello-api --protocol-type HTTP \
  --target arn:aws:lambda:us-east-1:111122223333:function:hello
aws apigatewayv2 get-apis --query 'Items[].[Name,ApiId,ApiEndpoint]' --output table

# SQS
aws sqs create-queue --queue-name jobs --attributes VisibilityTimeout=60
aws sqs get-queue-url --queue-name jobs
aws sqs send-message --queue-url <url> --message-body '{"id":1}'
aws sqs receive-message --queue-url <url> --max-number-of-messages 10 --wait-time-seconds 20
aws sqs delete-message --queue-url <url> --receipt-handle <handle>
aws sqs get-queue-attributes --queue-url <url> --attribute-names ApproximateNumberOfMessages
aws sqs purge-queue --queue-url <url>                         # destructive

# SNS
aws sns create-topic --name alerts
aws sns subscribe --topic-arn <topic-arn> --protocol email --notification-endpoint ops@example.com
aws sns publish --topic-arn <topic-arn> --subject "test" --message "hello"

# EventBridge
aws events put-rule --name nightly --schedule-expression 'cron(0 3 * * ? *)'
aws events put-targets --rule nightly --targets Id=1,Arn=arn:aws:lambda:us-east-1:111122223333:function:hello
aws events put-events --entries '[{"Source":"app.orders","DetailType":"OrderPlaced","Detail":"{\"id\":1}"}]'

# Step Functions
aws stepfunctions create-state-machine --name order-flow \
  --definition file://flow.asl.json --role-arn <role-arn>
aws stepfunctions start-execution --state-machine-arn <sm-arn> --input '{"orderId":1}'
aws stepfunctions describe-execution --execution-arn <exec-arn>
```

---

## 14. CloudWatch metrics, alarms and Logs [F14, A15, P13]

```bash
# Metrics
aws cloudwatch list-metrics --namespace AWS/EC2 --dimensions Name=InstanceId,Value=i-0123
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0123 --statistics Average --period 300 \
  --start-time 2026-01-15T00:00:00Z --end-time 2026-01-15T06:00:00Z
aws cloudwatch put-metric-data --namespace MyApp --metric-name OrdersPlaced --value 1 --unit Count

# Alarms
aws cloudwatch put-metric-alarm --alarm-name web-cpu-high \
  --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-0123 \
  --statistic Average --period 300 --evaluation-periods 2 --threshold 80 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions <sns-topic-arn>
aws cloudwatch describe-alarms --state-value ALARM --query 'MetricAlarms[].AlarmName'
aws cloudwatch set-alarm-state --alarm-name web-cpu-high --state-value ALARM --state-reason "test"
aws cloudwatch delete-alarms --alarm-names web-cpu-high

# Logs
aws logs create-log-group --log-group-name /app/web
aws logs put-retention-policy --log-group-name /app/web --retention-in-days 30
aws logs describe-log-groups --query 'logGroups[].[logGroupName,retentionInDays,storedBytes]' --output table
aws logs tail /app/web --follow --since 10m                   # live tail
aws logs tail /app/web --since 1h --filter-pattern ERROR
aws logs filter-log-events --log-group-name /app/web --filter-pattern '"timeout"' --max-items 20
aws logs put-metric-filter --log-group-name /app/web --filter-name errors \
  --filter-pattern ERROR \
  --metric-transformations metricName=AppErrors,metricNamespace=MyApp,metricValue=1

# Logs Insights (asynchronous: start, then fetch results)
QID=$(aws logs start-query --log-group-name /app/web \
  --start-time $(date -d '-1 hour' +%s) --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 20' \
  --query queryId --output text)
aws logs get-query-results --query-id "$QID"
```

Note: `date -d` is GNU date (Linux). On macOS use `date -v-1H +%s`.

---

## 15. CloudTrail [F14, S10]

```bash
aws cloudtrail lookup-events --max-results 20 \
  --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances
aws cloudtrail lookup-events --start-time 2026-01-15T00:00:00Z \
  --lookup-attributes AttributeKey=Username,AttributeValue=alice \
  --query 'Events[].[EventTime,EventName,Username]' --output table
aws cloudtrail create-trail --name org-trail --s3-bucket-name my-trail-bucket \
  --is-multi-region-trail --enable-log-file-validation
aws cloudtrail start-logging --trail-name org-trail
aws cloudtrail describe-trails
aws cloudtrail get-trail-status --name org-trail
aws cloudtrail validate-logs --trail-arn <trail-arn> --start-time 2026-01-01T00:00:00Z
```

`lookup-events` covers only management events from the last 90 days in the current Region. For longer history or data events, use a trail (S3 plus Athena) or CloudTrail Lake.

---

## 16. CloudFormation [P01]

```bash
aws cloudformation validate-template --template-body file://stack.yaml
aws cloudformation deploy --stack-name web --template-file stack.yaml \
  --parameter-overrides Env=dev InstanceType=t3.micro \
  --capabilities CAPABILITY_NAMED_IAM --tags Project=course
aws cloudformation create-change-set --stack-name web --change-set-name v2 \
  --template-body file://stack.yaml --capabilities CAPABILITY_NAMED_IAM
aws cloudformation describe-change-set --stack-name web --change-set-name v2
aws cloudformation execute-change-set --stack-name web --change-set-name v2
aws cloudformation describe-stacks --stack-name web --query 'Stacks[0].Outputs'
aws cloudformation describe-stack-events --stack-name web --max-items 20 \
  --query 'StackEvents[].[Timestamp,LogicalResourceId,ResourceStatus,ResourceStatusReason]' --output table
aws cloudformation detect-stack-drift --stack-name web
aws cloudformation describe-stack-resource-drifts --stack-name web
aws cloudformation package --template-file stack.yaml --s3-bucket my-artifacts --output-template-file packaged.yaml
aws cloudformation delete-stack --stack-name web
aws cloudformation wait stack-delete-complete --stack-name web
```

Terraform and CDK equivalents [P02, P03]: `terraform init / plan / apply / destroy`, `cdk bootstrap / synth / diff / deploy / destroy`.

---

## 17. Containers: ECR, ECS, EKS [P05, P06, P07]

```bash
# ECR
aws ecr create-repository --repository-name web --image-scanning-configuration scanOnPush=true \
  --image-tag-mutability IMMUTABLE
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 111122223333.dkr.ecr.us-east-1.amazonaws.com
docker tag web:1.0 111122223333.dkr.ecr.us-east-1.amazonaws.com/web:1.0
docker push 111122223333.dkr.ecr.us-east-1.amazonaws.com/web:1.0
aws ecr describe-images --repository-name web --query 'imageDetails[].[imageTags[0],imagePushedAt]'
aws ecr put-lifecycle-policy --repository-name web --lifecycle-policy-text file://ecr-lifecycle.json
aws ecr delete-repository --repository-name web --force

# ECS (Fargate tasks are billed per vCPU and GB per second)
aws ecs create-cluster --cluster-name app
aws ecs register-task-definition --cli-input-json file://taskdef.json
aws ecs create-service --cluster app --service-name web --task-definition web:1 \
  --desired-count 2 --launch-type FARGATE \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-a,subnet-b],securityGroups=[sg-web],assignPublicIp=DISABLED}'
aws ecs update-service --cluster app --service web --task-definition web:2 --force-new-deployment
aws ecs describe-services --cluster app --services web \
  --query 'services[0].[status,runningCount,desiredCount,deployments[0].rolloutState]'
aws ecs list-tasks --cluster app --service-name web
aws ecs execute-command --cluster app --task <task-id> --container web --interactive --command "/bin/sh"
aws ecs update-service --cluster app --service web --desired-count 0
aws ecs delete-service --cluster app --service web
aws ecs delete-cluster --cluster app

# EKS (control plane billed per hour, plus nodes; check current price)
aws eks list-clusters
aws eks describe-cluster --name prod --query 'cluster.[status,version,endpoint]'
aws eks update-kubeconfig --name prod --region us-east-1
aws eks list-nodegroups --cluster-name prod
aws eks list-addons --cluster-name prod
kubectl get nodes -o wide
kubectl get pods -A
```

---

## 18. Systems Manager (SSM) [F08, P09, P14]

```bash
aws ssm describe-instance-information \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,PlatformName,AgentVersion]' --output table
aws ssm start-session --target i-0123456789abcdef0        # needs the Session Manager plugin locally
aws ssm start-session --target i-0123 --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["5432"],"localPortNumber":["5432"]}'
aws ssm send-command --document-name AWS-RunShellScript \
  --targets Key=tag:Role,Values=web --parameters 'commands=["uptime","df -h"]'
aws ssm list-command-invocations --command-id <cmd-id> --details

# Parameter Store
aws ssm put-parameter --name /app/prod/db_host --value db.internal --type String
aws ssm put-parameter --name /app/prod/api_key --value 's3cr3t' --type SecureString --key-id alias/app
aws ssm get-parameter --name /app/prod/api_key --with-decryption --query Parameter.Value --output text
aws ssm get-parameters-by-path --path /app/prod --recursive --with-decryption
aws ssm delete-parameter --name /app/prod/api_key

# Patching and inventory
aws ssm describe-instance-patch-states --instance-ids i-0123
aws ssm start-automation-execution --document-name AWS-RestartEC2Instance --parameters InstanceId=i-0123
```

---

## 19. Secrets Manager and KMS [P09, P10]

```bash
# Secrets Manager (billed per secret per month and per API call)
aws secretsmanager create-secret --name prod/app/db \
  --secret-string '{"username":"app","password":"change-me"}' --kms-key-id alias/app
aws secretsmanager get-secret-value --secret-id prod/app/db --query SecretString --output text
aws secretsmanager put-secret-value --secret-id prod/app/db --secret-string file://new.json
aws secretsmanager rotate-secret --secret-id prod/app/db \
  --rotation-lambda-arn <lambda-arn> --rotation-rules AutomaticallyAfterDays=30
aws secretsmanager list-secrets --query 'SecretList[].[Name,LastRotatedDate]'
aws secretsmanager delete-secret --secret-id prod/app/db --recovery-window-in-days 7

# KMS (customer managed keys are billed per key per month; deletion has a 7-30 day waiting period)
aws kms create-key --description "app data key"
aws kms create-alias --alias-name alias/app --target-key-id <key-id>
aws kms enable-key-rotation --key-id <key-id>
aws kms get-key-rotation-status --key-id <key-id>
aws kms encrypt --key-id alias/app --plaintext fileb://secret.txt \
  --query CiphertextBlob --output text | base64 -d > secret.enc
aws kms decrypt --ciphertext-blob fileb://secret.enc --query Plaintext --output text | base64 -d
aws kms generate-data-key --key-id alias/app --key-spec AES_256
aws kms get-key-policy --key-id <key-id> --policy-name default
aws kms list-grants --key-id <key-id>
aws kms schedule-key-deletion --key-id <key-id> --pending-window-in-days 7
aws kms cancel-key-deletion --key-id <key-id>
```

---

## 20. Security services [P11, P12, S10]

```bash
aws guardduty list-detectors
aws guardduty list-findings --detector-id <id> \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}'
aws securityhub get-findings --max-items 20 \
  --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}],"RecordState":[{"Value":"ACTIVE","Comparison":"EQUALS"}]}'
aws configservice describe-compliance-by-config-rule --compliance-types NON_COMPLIANT
aws inspector2 list-findings --max-results 20
aws wafv2 list-web-acls --scope REGIONAL
aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1
```

---

## 21. Organizations, Identity Center, cost and budgets [F15, S02, S03, S08]

```bash
# Organizations (run from the management account or a delegated admin)
aws organizations describe-organization
aws organizations list-accounts --query 'Accounts[].[Id,Name,Status]' --output table
aws organizations list-roots
aws organizations list-organizational-units-for-parent --parent-id r-abcd
aws organizations create-organizational-unit --parent-id r-abcd --name Workloads
aws organizations move-account --account-id 111122223333 --source-parent-id r-abcd --destination-parent-id ou-abcd-12345678
aws organizations create-policy --name DenyLeaveOrg --type SERVICE_CONTROL_POLICY \
  --description "deny leaving" --content file://scp.json
aws organizations attach-policy --policy-id p-12345678 --target-id ou-abcd-12345678
aws organizations list-policies-for-target --target-id 111122223333 --filter SERVICE_CONTROL_POLICY

# IAM Identity Center
aws sso-admin list-instances
aws sso-admin list-permission-sets --instance-arn <instance-arn>

# Cost Explorer (each API request is billed; check current price)
aws ce get-cost-and-usage --time-period Start=2026-01-01,End=2026-02-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --query 'ResultsByTime[0].Groups[].[Keys[0],Metrics.UnblendedCost.Amount]' --output table
aws ce get-cost-forecast --time-period Start=2026-01-20,End=2026-02-01 \
  --granularity MONTHLY --metric UNBLENDED_COST
aws ce get-rightsizing-recommendation --service AmazonEC2
aws ce get-anomalies --date-interval StartDate=2026-01-01,EndDate=2026-01-31

# Budgets
aws budgets create-budget --account-id 111122223333 \
  --budget '{"BudgetName":"monthly-20","BudgetLimit":{"Amount":"20","Unit":"USD"},"TimeUnit":"MONTHLY","BudgetType":"COST"}' \
  --notifications-with-subscribers file://budget-notifications.json
aws budgets describe-budgets --account-id 111122223333

# Service Quotas [S09]
aws service-quotas list-service-quotas --service-code ec2 \
  --query 'Quotas[].[QuotaName,Value]' --output table
aws service-quotas request-service-quota-increase --service-code ec2 \
  --quota-code L-1216C47A --desired-value 64
```

Note: the quota code above is the one for "Running On-Demand Standard instances" at the time of writing; look the code up with `list-service-quotas` before requesting.

---

## 22. `--query` (JMESPath) patterns

`--query` runs on the client after the response arrives. It changes what you see, not what AWS returns or bills.

| Pattern | Meaning | Example |
|---|---|---|
| `Key` | Select a field | `--query Account` |
| `List[]` | Flatten a list | `Reservations[].Instances[]` |
| `List[0]` / `List[-1]` | First / last element | `Stacks[0].Outputs` |
| `List[].Field` | Project one field from every element | `Users[].UserName` |
| `List[].[A,B]` | Project several fields as a row | `Instances[].[InstanceId,State.Name]` |
| `List[].{X:A,Y:B}` | Project into named fields | `Vpcs[].{Id:VpcId,Cidr:CidrBlock}` |
| `List[?Field=='v']` | Filter by equality | `Volumes[?State=='available']` |
| `List[?Field>\`10\`]` | Compare numbers (backticks for literals) | `Volumes[?Size>\`100\`]` |
| `List[?contains(F,'x')]` | Substring or list membership | `Buckets[?contains(Name,'logs')]` |
| `List[?starts_with(F,'x')]` | Prefix match | `[?starts_with(Name,'prod-')]` |
| `List[?!F]` / `[?F==null]` | Field missing or empty | `Volumes[?!Attachments]` |
| `&&` / `\|\|` | Combine filters | `[?State=='available' && Size>\`50\`]` |
| `Tags[?Key=='Name'].Value \| [0]` | Read one tag | name of an instance |
| `length(List)` | Count | `length(Reservations[].Instances[])` |
| `sort_by(List,&Field)` | Sort | `sort_by(Images,&CreationDate)[-1].ImageId` |
| `max_by` / `min_by` | Pick the max/min element | `max_by(Images,&CreationDate).ImageId` |
| `sum(List)` | Add numbers | `sum(Volumes[].Size)` |

Examples:

```bash
# Instance ID, type, state and Name tag as a table
aws ec2 describe-instances --query \
  'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,Tags[?Key==`Name`].Value|[0]]' --output table

# Newest AMI you own
aws ec2 describe-images --owners self --query 'sort_by(Images,&CreationDate)[-1].[ImageId,Name]' --output text

# Total GB of EBS in the region
aws ec2 describe-volumes --query 'sum(Volumes[].Size)'
```

Quoting tip: wrap the whole query in single quotes in bash and use backticks for literals inside it, or use single-quoted strings inside a double-quoted query. In PowerShell the rules differ.

## 23. `--filters` patterns (server-side)

`--filters` is applied by AWS before the response is returned, so it is faster on large accounts. Available filter names differ per command: check `aws ec2 describe-instances help`.

```bash
--filters Name=instance-state-name,Values=running
--filters Name=instance-state-name,Values=running,stopped           # OR within one filter
--filters Name=tag:Env,Values=prod Name=instance-type,Values=t3.*   # AND across filters, wildcards allowed
--filters Name=tag-key,Values=Owner                                 # has the tag, any value
--filters Name=vpc-id,Values=vpc-0123
--filters Name=status,Values=available                              # describe-volumes
--filters "Name=name,Values=al2023-ami-*"                           # describe-images
```

Combine both: `--filters` to cut the data AWS sends, `--query` to shape what you print.

Other server-side filters you will meet: `--prefix` (S3), `--lookup-attributes` (CloudTrail), `--filter-pattern` (CloudWatch Logs), `--key-condition-expression` (DynamoDB), `--finding-criteria` (GuardDuty).

---

## 24. Useful one-liners

```bash
# List running instances in every enabled Region
for r in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  aws ec2 describe-instances --region "$r" \
    --filters Name=instance-state-name,Values=running \
    --query "Reservations[].Instances[].[InstanceId,InstanceType,Tags[?Key=='Name'].Value|[0]]" \
    --output text | sed "s/^/$r\t/"
done

# Find unattached (unused) EBS volumes, and their total size
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[].[VolumeId,Size,VolumeType,CreateTime]' --output table
aws ec2 describe-volumes --filters Name=status,Values=available --query 'sum(Volumes[].Size)'

# Unassociated Elastic IPs (billed)
aws ec2 describe-addresses --query 'Addresses[?AssociationId==null].[PublicIp,AllocationId]' --output table

# Snapshots older than a date
aws ec2 describe-snapshots --owner-ids self \
  --query "Snapshots[?StartTime<='2025-06-01'].[SnapshotId,VolumeSize,StartTime]" --output table

# NAT gateways and load balancers in every Region (common forgotten costs)
for r in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  echo "== $r"
  aws ec2 describe-nat-gateways --region "$r" --filter Name=state,Values=available \
    --query 'NatGateways[].NatGatewayId' --output text
  aws elbv2 describe-load-balancers --region "$r" --query 'LoadBalancers[].LoadBalancerName' --output text
done

# Security groups that allow SSH from anywhere
aws ec2 describe-security-groups \
  --filters Name=ip-permission.from-port,Values=22 Name=ip-permission.cidr,Values=0.0.0.0/0 \
  --query 'SecurityGroups[].[GroupId,GroupName,VpcId]' --output table

# Log groups with no retention (they keep data forever)
aws logs describe-log-groups --query 'logGroups[?retentionInDays==null].logGroupName' --output text

# Buckets and their Region
for b in $(aws s3api list-buckets --query 'Buckets[].Name' --output text); do
  echo "$b $(aws s3api get-bucket-location --bucket "$b" --query LocationConstraint --output text)"
done        # "None" means us-east-1

# IAM users with access keys older than 90 days (GNU date)
aws iam list-users --query 'Users[].UserName' --output text | tr '\t' '\n' | while read u; do
  aws iam list-access-keys --user-name "$u" \
    --query "AccessKeyMetadata[?CreateDate<='$(date -d '-90 days' +%Y-%m-%d)'].[UserName,AccessKeyId,CreateDate]" \
    --output text
done

# Stop every running instance with tag Env=dev (destructive to uptime; check the list first)
ids=$(aws ec2 describe-instances \
  --filters Name=tag:Env,Values=dev Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].InstanceId' --output text)
[ -n "$ids" ] && aws ec2 stop-instances --instance-ids $ids

# This month's cost so far, by service
aws ce get-cost-and-usage \
  --time-period Start=$(date +%Y-%m-01),End=$(date -d tomorrow +%Y-%m-%d) \
  --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE \
  --query 'ResultsByTime[0].Groups[].[Keys[0],Metrics.UnblendedCost.Amount]' \
  --output text | sort -t$'\t' -k2 -rn | head -15

# Which Availability Zones and their IDs (zone names map to different physical zones per account)
aws ec2 describe-availability-zones --query 'AvailabilityZones[].[ZoneName,ZoneId,State]' --output table
```

---

## 25. Troubleshooting the CLI itself

| Symptom | Likely cause | Check |
|---|---|---|
| `Unable to locate credentials` | No profile, expired SSO session, wrong `AWS_PROFILE` | `aws configure list`, `aws sso login` |
| `ExpiredToken` | Temporary credentials expired | Re-assume the role or re-login |
| `AccessDenied` / `UnauthorizedOperation` | IAM, SCP, permission boundary, resource policy or KMS key policy | `aws sts get-caller-identity`, CloudTrail `errorCode`, `decode-authorization-message` |
| Empty result but resources exist | Wrong Region or wrong account | `--region`, `get-caller-identity` |
| `An error occurred (InvalidClientTokenId)` | Key deleted/deactivated, or the Region is not enabled for the account | IAM console, `describe-regions --all-regions` |
| `Throttling` / `Rate exceeded` | Too many calls in a loop | Add sleeps; set `retry_mode = adaptive` in `~/.aws/config` |
| Output stuck in a pager | CLI v2 pager | `export AWS_PAGER=""` |
| JSON parameter errors | Shell quoting | Put JSON in a file and use `file://`; use `fileb://` for binary |

---

**Back to:** [Appendix](README.md) · **Course home:** [README](../README.md)
