---
name: ec2-ssm-access-no-internet-ports
description: Launch and manage EC2 instances (Windows/Linux) for developer/tester access using AWS Systems Manager Session Manager without opening inbound security group ports to the internet.
allowed-tools: Read, Bash, PowerShell
---

# EC2 Access via SSM (No Open Internet Ports)

Use this skill when a developer/tester needs to:
- Spin up a temporary EC2 instance (Windows or Linux)
- Connect securely from local machine
- Avoid opening inbound ports (SSH/RDP) to the internet

This skill enforces Session Manager-based access through SSM Agent and VPC endpoints.

## Minimal mode (fast path)

Use this when user says “quick”, “minimal”, or “MVP”:
- Ask only required inputs: account, region, action, OS, instance type, keypair mode/name, RDP need (Windows), instance name.
- Auto-discover VPC/subnet and propose one private subnet.
- Reuse existing SSM endpoints if available; otherwise ask once for endpoint creation.
- Return only: instance ID, connect command(s), username/password block (Windows + RDP).

## Keypair Checklist (quick start)

- Decide key pair mode: `create_new` or `use_existing`.
- If `create_new`: save `.pem` immediately in a user-selected secure folder.
- If `use_existing`: verify the matching `.pem` file exists on local laptop.
- For Windows RDP: launch instance with `--key-name`, then decrypt password using matching `.pem`.
- If `.pem` is lost: Windows password decryption may not be possible for that instance.

## Mandatory onboarding questions (ask user explicitly)

Before running any AWS command, ask these questions in order and wait for answers:

**Hard gate:** do not execute any AWS CLI command until all mandatory questions are answered (or defaults are explicitly accepted by user).

1. **AWS Account**
  - Prompt: `What is the AWS account number?`
  - Default: `519677643490`
  - Prompt follow-up: `Press Enter to use default, or provide a different account.`

2. **Region**
  - Prompt: `What is the AWS region?`
  - Default: `us-east-1`
  - Prompt follow-up: `Press Enter to use default, or provide a different region.`

3. **Action**
  - Prompt: `What do you want to do? (launch | connect | shutdown)`

4. **OS and instance type (for launch)**
  - Prompt: `Which OS? (linux | windows)`
  - Prompt: `Which EC2 instance type? (example: t3.micro / t3.medium)`

5. **VPC and Subnet**
  - Prompt: `Provide VPC ID (optional).`
  - Prompt: `Provide Subnet ID (optional).`
  - If blank, agent must discover VPC/subnet candidates and ask user to choose.

6. **Key pair**
  - Prompt: `Use existing key pair or create new key pair? (use_existing | create_new)`
  - If `use_existing`: prompt for `key_pair_name`.
  - If `create_new`: prompt for `key_pair_name` and `keypair_save_dir`.
  - Normalize input:
    - If user enters `key_pair_name` with `.pem` suffix, remove `.pem` for AWS key pair name lookup.
    - If user gives only a directory for `private_key_path`, infer `<directory>/<key_pair_name>.pem` and ask for confirmation.

7. **Windows-only prompts**
  - Prompt: `Do you need GUI RDP access? (yes | no)`
  - If yes: prompt for `private_key_path` (required to decrypt Administrator password).
  - Prompt: `Should I return decrypted password in chat output? (yes | no)` (default: `yes` for interactive Dev/Test).

8. **Naming and ownership**
  - Prompt: `Instance name?`
  - Prompt: `Owner tag value?`

Agent confirmation format before execution:
- `I will proceed with: account=<...>, region=<...>, action=<...>, os=<...>, instance_type=<...>, vpc=<...>, subnet=<...>, keypair_mode=<...>, keypair_name=<...>, windows_rdp=<...>`

## Execution reliability notes (from recent test)

- Set pager off before AWS CLI workflows to avoid interactive `--More--` interruptions:
  - PowerShell: `$env:AWS_PAGER=''`
  - Bash: `export AWS_PAGER=""`
- Prefer short, step-by-step commands over one very long command chain.
- For automation parsing, prefer `--output text` or `--output json` with precise `--query`.
- Avoid `--output table` for large result sets (VPC/subnet/keypair listings) because table output frequently triggers paging.

## AWS guidance: mandatory vs recommended

- **Private subnet**: not strictly mandatory for Session Manager, but strongly recommended for secure design.
- **Public IP disabled**: not strictly mandatory, but recommended when using Session Manager-only access.
- **No inbound SSH/RDP**: recommended best practice for this access model.
- **Must-have for Session Manager**:
  - SSM Agent on the EC2 instance
  - IAM role with `AmazonSSMManagedInstanceCore`
  - Outbound connectivity from instance to SSM endpoints (`ssm`, `ssmmessages`, `ec2messages`) via VPC endpoints or NAT/egress

For this skill's secure objective (no internet-exposed admin ports), default to: private subnet + no public IP + no inbound SSH/RDP.

## Inputs to collect from user

Always collect and confirm these values before making changes:
1. `account_id`
2. `region`
3. `os_type` (`linux` or `windows`)
4. `instance_type` (example: `t3.medium`)
5. `vpc_id` (optional)
6. `subnet_id` (optional, private subnet preferred)
7. `instance_name`
8. `action` (`launch`, `connect`, `shutdown`)
9. `key_pair_mode` (`create_new` or `use_existing`) for launch
10. `key_pair_name`
11. `owner`
12. `needs_rdp` (`yes` or `no`, Windows only)
13. `return_password_in_chat` (`yes` or `no`, Windows + RDP)

Optional but recommended:
- `iam_instance_profile_name` (must include `AmazonSSMManagedInstanceCore`)
- `retain_vpc_endpoints_on_shutdown` (`yes` or `no`)
- `private_key_path` (required for Windows password decryption when RDP is needed)
- `keypair_save_dir` (required when `key_pair_mode=create_new`)

Windows-specific rule:
- If user wants **RDP to Windows**, `key_pair_name` at launch is required and matching `private_key_path` on laptop is required.

Keypair safety rule:
- If `.pem` private key is lost, Windows password decryption is not possible for that instance, and user may lose RDP access.

## Known environment context

For account `519677643490` in region `us-east-1`, these VPC endpoints already exist:
- `vpce-0a4074034653a5594` in `data-migration-vpc-1`
- `vpce-001a2cd13961e65ae` in `data-migration-vpc-2`
- `vpce-00694208d191a9eac` in `data-migration-vpc-3`

Recent validation found these three endpoints active in VPC `vpc-03316df96ac23585f` (`us-east-1`).
Always verify current mapping by ID (endpoint/VPC IDs) before acting; names/tags may change.

When user targets this account/region and one of these VPCs, prefer reusing existing endpoints.

## Operational rules

1. Never open inbound internet ports for SSH/RDP in security groups.
2. Always ensure SSM prerequisites are satisfied before connect attempt.
3. If `vpc_id`/`subnet_id` are not provided, discover existing VPCs and ask user to select one.
4. If no VPC exists in target region/account, inform user and create a new VPC/subnets using secure defaults.
5. If required VPC endpoints are missing, tell user and propose creation.
6. For shutdown/terminate, always ask whether to delete or retain VPC endpoints.
7. Tag resources clearly for cleanup (`Owner`, `Purpose`, `ExpiresOn`, `CreatedBy`).
8. For launch, always ask: create new key pair or use existing key pair.
9. If creating key pair, require a user-provided local folder path and save `.pem` there.

## Restrictive rules (hard deny)

- Do not add inbound `0.0.0.0/0` or `::/0` for SSH (`22`) or RDP (`3389`) on any security group in this workflow.
- Do not switch to internet-exposed RDP/SSH as a fallback when SSM path has issues.
- If user asks to expose inbound SSH/RDP, require explicit exception approval and document business justification before any change.

## Required SSM prerequisites

### Instance requirements
- SSM Agent installed (Amazon Linux and modern Windows AMIs include it)
- IAM instance profile attached with `AmazonSSMManagedInstanceCore`
- Outbound path to SSM services (through interface endpoints or NAT)

### Developer laptop requirements
- AWS CLI v2 installed
- Session Manager plugin installed (required for `aws ssm start-session`)
- AWS credentials configured for target account/role
- IAM permissions to use SSM sessions and describe EC2/SSM resources
- RDP client installed (Windows `mstsc`, or compatible RDP client on macOS/Linux for localhost forwarding)

Validation commands:
```bash
aws --version
session-manager-plugin --version
aws sts get-caller-identity
```

### Private VPC endpoint requirements (recommended)
Create/verify these interface endpoints in target VPC:
- `com.amazonaws.<region>.ssm`
- `com.amazonaws.<region>.ssmmessages`
- `com.amazonaws.<region>.ec2messages`

Endpoint SG should allow inbound TCP `443` from EC2 instance security group (or subnet CIDR).

## Launch workflow (agent behavior)

### Step 1: Validate caller context
Use AWS CLI:
```bash
aws sts get-caller-identity
```
Confirm account and region match user input.

If user did not provide account/region, apply defaults:
- `account_id=519677643490`
- `region=us-east-1`

Always echo final resolved values back to user before proceeding.

### Step 1a: Key pair decision (mandatory for launch)

Ask user:
- Do you want to `create_new` key pair or `use_existing` key pair?

If `use_existing`:
```bash
aws ec2 describe-key-pairs \
  --region <region> \
  --query "KeyPairs[].KeyName" --output text
```
Use selected `key_pair_name` in `run-instances`.

Validation rule:
- Ensure `key_pair_name` exists in `describe-key-pairs` output before launch.

If `create_new`:
1. Ask user for `keypair_save_dir` (example: `C:\Users\<user>\Downloads\ec2-keys`).
2. Create key pair and save private key to that folder.

PowerShell example:
```powershell
$keyName = "<new_key_pair_name>"
$saveDir = "<keypair_save_dir>"
New-Item -ItemType Directory -Force -Path $saveDir | Out-Null
aws ec2 create-key-pair --region <region> --key-name $keyName --query "KeyMaterial" --output text | Out-File -FilePath "$saveDir\\$keyName.pem" -Encoding ascii -NoNewline
```

Bash example:
```bash
key_name="<new_key_pair_name>"
save_dir="<keypair_save_dir>"
mkdir -p "$save_dir"
aws ec2 create-key-pair --region <region> --key-name "$key_name" --query "KeyMaterial" --output text > "$save_dir/$key_name.pem"
chmod 400 "$save_dir/$key_name.pem"
```

Important warning to user:
- Store the `.pem` securely. If this private key file is lost, RDP password decryption for instances launched with this key is not possible.

### Step 2: Resolve network target (existing VPC/subnet or create new)

If user provided `vpc_id` and `subnet_id`, validate they exist and continue.

If not provided, discover candidate VPCs:
```bash
aws ec2 describe-vpcs \
  --region <region> \
  --query "Vpcs[].{VpcId:VpcId,Cidr:CidrBlock,IsDefault:IsDefault,Name:Tags[?Key=='Name']|[0].Value}" \
  --output json
```

Then list private subnet candidates in selected VPC:
```bash
aws ec2 describe-subnets \
  --region <region> \
  --filters "Name=vpc-id,Values=<vpc_id>" \
  --query "Subnets[].{SubnetId:SubnetId,Az:AvailabilityZone,Cidr:CidrBlock,MapPublicIpOnLaunch:MapPublicIpOnLaunch,Name:Tags[?Key=='Name']|[0].Value}" \
  --output json
```

Selection rules:
- Prefer user-selected VPC.
- If user does not choose and exactly one suitable VPC exists, use it.
- Prefer subnet with `MapPublicIpOnLaunch=false`.
- Validate selected subnet is private by checking effective route table does not route `0.0.0.0/0` to an Internet Gateway (`igw-*`).
- If no private subnet exists, ask user approval before creating one.

Private-subnet route validation example:
```bash
aws ec2 describe-route-tables \
  --region <region> \
  --filters "Name=association.subnet-id,Values=<subnet_id>" \
  --query "RouteTables[].Routes[?DestinationCidrBlock=='0.0.0.0/0'].GatewayId" \
  --output text
```
If result contains `igw-...`, treat subnet as public and ask user to choose a private subnet.

If no VPC exists in the target region/account, inform user and create one with secure defaults (aligned with AWS best practices for this use case):
- Create dedicated VPC CIDR (example: `10.50.0.0/16`)
- Enable DNS support and DNS hostnames
- Create at least two private subnets across two AZs (example `/24` each)
- Keep `MapPublicIpOnLaunch=false`
- Create route tables for private subnets
- Create required SSM interface endpoints in that VPC

Example commands:
```bash
# Create VPC
aws ec2 create-vpc --region <region> --cidr-block 10.50.0.0/16

# Enable DNS settings
aws ec2 modify-vpc-attribute --region <region> --vpc-id <new_vpc_id> --enable-dns-support '{"Value":true}'
aws ec2 modify-vpc-attribute --region <region> --vpc-id <new_vpc_id> --enable-dns-hostnames '{"Value":true}'

# Create private subnets (example AZs)
aws ec2 create-subnet --region <region> --vpc-id <new_vpc_id> --cidr-block 10.50.1.0/24 --availability-zone <region>a
aws ec2 create-subnet --region <region> --vpc-id <new_vpc_id> --cidr-block 10.50.2.0/24 --availability-zone <region>b

# Ensure no auto public IP assignment
aws ec2 modify-subnet-attribute --region <region> --subnet-id <subnet_a_id> --map-public-ip-on-launch '{"Value":false}'
aws ec2 modify-subnet-attribute --region <region> --subnet-id <subnet_b_id> --map-public-ip-on-launch '{"Value":false}'
```

### Step 3: Check SSM VPC endpoints
```bash
aws ec2 describe-vpc-endpoints \
  --region <region> \
  --filters "Name=vpc-id,Values=<vpc_id>" "Name=service-name,Values=com.amazonaws.<region>.ssm,com.amazonaws.<region>.ssmmessages,com.amazonaws.<region>.ec2messages" \
  --query "VpcEndpoints[].{Id:VpcEndpointId,Service:ServiceName,State:State}"
```

If endpoints are missing:
- Inform user clearly: SSM private connectivity is incomplete.
- Ask confirmation to create endpoints now.
- If approved, create all three endpoints.

Example create command (repeat for each service):
```bash
aws ec2 create-vpc-endpoint \
  --region <region> \
  --vpc-id <vpc_id> \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.<region>.ssm \
  --subnet-ids <subnet_id> \
  --security-group-ids <endpoint_sg_id> \
  --private-dns-enabled
```

### Step 4: Resolve OS-specific AMI
Linux (Amazon Linux 2023):
```bash
aws ssm get-parameter \
  --region <region> \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query 'Parameter.Value' --output text
```

Windows (Server 2022 Base):
```bash
aws ssm get-parameter \
  --region <region> \
  --name /aws/service/ami-windows-latest/Windows_Server-2022-English-Full-Base \
  --query 'Parameter.Value' --output text
```

### Step 5: Ensure locked-down security group
Create/use SG with:
- Inbound: none
- Outbound: allow HTTPS (`443`) to VPC endpoint ENIs or VPC CIDR as per org policy

Note: many environments keep default egress `0.0.0.0/0` for operational simplicity. If your policy requires strict egress, replace default egress with explicit TCP `443` rules only.

### Step 6: Launch instance
```bash
aws ec2 run-instances \
  --region <region> \
  --image-id <ami_id> \
  --instance-type <instance_type> \
  --iam-instance-profile Name=<iam_instance_profile_name> \
  --subnet-id <subnet_id> \
  --security-group-ids <instance_sg_id> \
  --key-name <key_pair_name> \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=<instance_name>},{Key=Owner,Value=<owner>},{Key=Purpose,Value=DevTest-SSM},{Key=CreatedBy,Value=ClaudeSkill}]" \
  --query 'Instances[0].InstanceId' --output text
```

If `os_type=windows` and user needs RDP password decryption, include key pair at launch:
```bash
aws ec2 run-instances \
  --region <region> \
  --image-id <windows_ami_id> \
  --instance-type <instance_type> \
  --iam-instance-profile Name=<iam_instance_profile_name> \
  --subnet-id <subnet_id> \
  --security-group-ids <instance_sg_id> \
  --key-name <key_pair_name> \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=<instance_name>},{Key=Owner,Value=<owner>},{Key=Purpose,Value=DevTest-SSM},{Key=CreatedBy,Value=ClaudeSkill}]" \
  --query 'Instances[0].InstanceId' --output text
```

For secure default behavior in this skill, ensure public IP is disabled for the launched instance/subnet.

Post-launch validation (recommended):
```bash
aws ec2 describe-instances \
  --region <region> \
  --instance-ids <instance_id> \
  --query "Reservations[0].Instances[0].{State:State.Name,PublicIp:PublicIpAddress,SubnetId:SubnetId,VpcId:VpcId}" \
  --output table
```
Expected: `PublicIp` is empty/`None`.

### Step 7: Wait for SSM registration
```bash
aws ssm describe-instance-information \
  --region <region> \
  --filters "Key=InstanceIds,Values=<instance_id>" \
  --query 'InstanceInformationList[0].PingStatus' --output text
```
Proceed only when status is `Online`.

Recommended polling loop:
```bash
# Bash
for i in {1..20}; do
  status=$(aws ssm describe-instance-information --region <region> --filters "Key=InstanceIds,Values=<instance_id>" --query 'InstanceInformationList[0].PingStatus' --output text)
  [ "$status" = "Online" ] && break
  sleep 15
done
```

```powershell
# PowerShell
$status = ''
for ($i=0; $i -lt 20; $i++) {
  $status = aws ssm describe-instance-information --region <region> --filters "Key=InstanceIds,Values=<instance_id>" --query "InstanceInformationList[0].PingStatus" --output text
  if ($status -eq 'Online') { break }
  Start-Sleep -Seconds 15
}
```

## Connect workflow (agent behavior)

### Pre-connect checks on developer machine
```bash
aws sts get-caller-identity
session-manager-plugin --version
```

### Linux shell access
```bash
aws ssm start-session --region <region> --target <instance_id>
```

### Windows PowerShell access
Use Session Manager shell:
```bash
aws ssm start-session --region <region> --target <instance_id>
```
Then run PowerShell commands in session.

If GUI RDP is required, suggest Session Manager port forwarding instead of opening SG to internet.

### Windows GUI RDP over Session Manager (no inbound 3389)

1. Start local port forward to instance RDP port:
```bash
aws ssm start-session \
  --region <region> \
  --target <instance_id> \
  --document-name AWS-StartPortForwardingSession \
  --parameters "portNumber=3389,localPortNumber=13389"
```

Recommended pre-check for local port conflicts:
```powershell
Get-NetTCPConnection -LocalPort 13389 -ErrorAction SilentlyContinue
```
If port is in use, choose another local port (example `23389`) in both commands.

2. Keep this terminal open (`Waiting for connections...`).
3. On laptop, open RDP client to `127.0.0.1:13389`.
4. Username: `Administrator`.
5. Retrieve/decrypt password using matching private key (below) and log in.
6. If username fails, try `.\Administrator` depending on RDP client behavior.

If `mstsc` to `127.0.0.1:13389` fails:
1. Ensure port-forward session terminal is still open and shows `Waiting for connections...`.
2. Validate local listener exists:
  ```powershell
  Get-NetTCPConnection -LocalPort 13389 -State Listen
  ```
3. Retry with explicit command:
  ```powershell
  mstsc /v:127.0.0.1:13389
  ```
4. Ensure instance is `running` and SSM `PingStatus=Online`.
5. If port 13389 is busy, restart forwarding with another local port (for example `23389`) and use that in `mstsc`.

### Windows password generation/decryption

Password data is generated by EC2 after first boot (can take several minutes).

Check if encrypted password data is available:
```bash
aws ec2 get-password-data \
  --region <region> \
  --instance-id <instance_id> \
  --query "PasswordData" --output text
```

Decrypt using the **matching private key** from the key pair used at launch:
```bash
aws ec2 get-password-data \
  --region <region> \
  --instance-id <instance_id> \
  --priv-launch-key <private_key_path> \
  --query "PasswordData" --output text
```

Agent behavior for Windows RDP:
- Run decryption command with user-provided `private_key_path`.
- Provide decrypted password to user in the response for immediate RDP login.
- Share decrypted password only in direct user response (not in logs/files), and encourage immediate password reset after first login when policy requires.
- Respect `return_password_in_chat`:
  - `yes`: include decrypted password in response.
  - `no`: do not print password; instead confirm retrieval succeeded and instruct user how to fetch locally.
- Provide explicit login details and commands in this format:
  - `Username: Administrator`
  - `Password: <decrypted_password>`
  - `aws ssm start-session --region <region> --target <instance_id> --document-name AWS-StartPortForwardingSession --parameters "portNumber=3389,localPortNumber=13389"`
  - `mstsc /v:127.0.0.1:13389`

If decryption fails (`Unable to decrypt password data using provided private key file`):
- Verify instance was launched with `--key-name`.
- Verify private key file matches that exact key pair.
- Retry after a few minutes if password data is not yet ready.
- If key file is unavailable/lost, inform user they must use alternate access/recovery options and should relaunch with a managed key lifecycle process.

### If session fails
Check in this order:
1. Instance appears in SSM as `Online`.
2. EC2 instance role contains `AmazonSSMManagedInstanceCore`.
3. Required endpoints exist and are `Available`:
  - `com.amazonaws.<region>.ssm`
  - `com.amazonaws.<region>.ssmmessages`
  - `com.amazonaws.<region>.ec2messages`
4. Endpoint SG allows inbound TCP `443` from instance SG/subnet.
5. Instance SG/network ACLs/route tables allow egress to endpoint ENIs or NAT path.

## Shutdown / pull-down workflow (agent behavior)

1. Confirm intent: `stop` (retain) vs `terminate` (delete compute).
2. Execute selected action:
```bash
aws ec2 stop-instances --region <region> --instance-ids <instance_id>
# or
aws ec2 terminate-instances --region <region> --instance-ids <instance_id>
```
3. Ask user explicitly whether VPC endpoints should be retained or deleted.
4. If delete requested, list and delete only endpoints created for this purpose.

Delete command:
```bash
aws ec2 delete-vpc-endpoints --region <region> --vpc-endpoint-ids <vpce_id_1> <vpce_id_2> <vpce_id_3>
```

## Agent response template

Use this concise format when interacting with user:

1. **Inputs confirmed**: account, region, OS, instance type, VPC/subnet.
2. **Prompt answers**: keypair mode, keypair name, (Windows) RDP needed + private key path.
3. **Pre-check result**: existing endpoints found/missing.
4. **Action taken**: launched/connected/stopped/terminated (+ IDs).
5. **Connection command**: exact `aws ssm start-session` command.
6. **Cleanup choice required**: retain or delete VPC endpoints.

For Windows + `needs_rdp=yes`, include this additional block:
- **RDP Username**: `Administrator`
- **RDP Password**: `<decrypted_password>` (only when `return_password_in_chat=yes`)
- **Port-forward command**: `aws ssm start-session --region <region> --target <instance_id> --document-name AWS-StartPortForwardingSession --parameters "portNumber=3389,localPortNumber=13389"`
- **RDP command**: `mstsc /v:127.0.0.1:13389`

## Test-validated example (us-east-1)

Recent successful run validated this pattern in account `519677643490`:
- VPC: `vpc-03316df96ac23585f`
- Subnet used: `subnet-034fd2ecbb4253163`
- SG (no inbound): `sg-038283085c6c69759`
- Test instance: `i-0116d27a5b4b2250e`
- SSM status: `Online`

Connect command format:
```bash
aws ssm start-session --region us-east-1 --target <instance_id>
```

## Safety checks

- Refuse to add `0.0.0.0/0` inbound SSH/RDP rules unless user gives explicit exception and business justification.
- If IAM profile is missing SSM permissions, stop and request proper profile/role.
- If SSM registration fails after launch, check:
  - endpoint presence and endpoint SG 443
  - instance SG egress
  - route tables / DNS hostnames / DNS support

## Quick decision matrix

- **Same account/region as known setup (`519677643490`, `us-east-1`)**:
  - Reuse listed endpoints when VPC matches.
- **Different account/region or missing endpoints**:
  - Inform user endpoints are required.
  - Offer to create endpoints first.
- **Shutdown request**:
  - Ask: keep endpoints for reuse or delete to save cost.
