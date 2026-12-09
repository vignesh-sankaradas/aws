# Practical 13 – AWS Systems Manager (SSM)

## Objective
Learn how to remotely manage an Amazon EC2 Linux instance using AWS Systems Manager without SSH access, a key pair, or inbound port 22.

## AWS Services Used
- Amazon EC2
- AWS Systems Manager
- Session Manager
- Run Command
- AWS IAM

## Region
Asia Pacific (Mumbai) – `ap-south-1`

## 1. Create an EC2 Instance
- Name: `ssm-practical-13`
- AMI: Amazon Linux 2023
- Instance type: `t3.micro`
- Key pair: Proceed without a key pair
- VPC: Default VPC
- Auto-assign public IP: Enabled
- Security group: `ssm-practical-13-sg`
- Inbound rules: None
- Outbound rules: Default allow all traffic
- Root storage: 8 GiB gp3

## 2. Configure IAM Role
Created an IAM role named `EC2-SSM-Practical-Role`.

Attached the AWS managed policy:

`AmazonSSMManagedInstanceCore`

This policy allows the EC2 instance to communicate with AWS Systems Manager.

## 3. Verify Managed Node
Opened AWS Systems Manager → Fleet Manager → Managed nodes.

Verified that `ssm-practical-13` appeared as a managed node.

## 4. Connect Using Session Manager
Opened Systems Manager → Session Manager → Start session.

Selected the EC2 instance and opened a browser-based terminal.

No SSH key pair or inbound SSH rule was required.

## 5. Execute Linux Commands

Executed the following commands through Session Manager:

```bash
whoami
hostname
cat /etc/os-release
id
sudo whoami
uptime
df -h
free -h
ip addr
```

Verified the Linux username, hostname, operating system, user permissions, uptime, disk storage, memory, and network interface.

## 6. Execute Commands Using Run Command

Opened Systems Manager → Run Command.

Selected the command document:

`AWS-RunShellScript`

Executed:

```bash
whoami
hostname
uptime
```

Selected the EC2 instance manually and ran the command.

**Result:** Command status – Success.

Verified the command output in the Systems Manager console.

## 7. Key Concepts Learned
- AWS Systems Manager (SSM)
- Managed nodes
- Session Manager
- Run Command
- IAM roles and instance profiles
- `AmazonSSMManagedInstanceCore`
- Remote EC2 management without SSH
- Linux system inspection commands

## 8. Cleanup
To avoid unnecessary AWS charges, deleted the temporary resources after completing the practical.

- EC2 instance: Terminated
- Security group `ssm-practical-13-sg`: Deleted
- IAM role `EC2-SSM-Practical-Role`: Deleted
- Default VPC and subnets: Preserved

## 9. Screenshots
The following screenshots document the practical:

1. `01-ssm-ec2-running.png`
2. `02-ssm-managed-node-registered.png`
3. `03-ssm-session-manager-linux-commands.png`
4. `04-ssm-run-command-success.png`

## Conclusion
Successfully learned how to manage an EC2 Linux instance remotely using AWS Systems Manager Session Manager and Run Command without configuring SSH access. Also learned how IAM roles provide the permissions required for Systems Manager connectivity.
