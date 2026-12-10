# Practical 15 – AWS Config

## Overview

AWS Config is a service that continuously monitors and records AWS resource configurations. It helps identify configuration changes and evaluate resources against security and compliance rules.

## Objectives

- Understand AWS Config and configuration recording.
- Configure an AWS Config recorder.
- Record EC2 instances and security groups.
- Explore AWS resource inventory.
- Create and evaluate a managed compliance rule.
- Identify security group misconfigurations.
- Understand AWS Config cleanup and cost management.

## AWS Environment

- **Cloud Provider:** Amazon Web Services (AWS)
- **Region:** Asia Pacific (Mumbai) – `ap-south-1`
- **Recorded Resource Types:**
  - `AWS::EC2::Instance`
  - `AWS::EC2::SecurityGroup`
- **Initial Recording Frequency:** Daily
- **Test Recording Frequency:** Continuous for security groups
- **Delivery Channel:** Amazon S3
- **S3 Bucket:** `config-bucket-761774875629`
- **Managed Rule:** `restricted-ssh`

## Practical Implementation

### 1. Configure AWS Config

1. Open the AWS Config console.
2. Start the AWS Config setup process.
3. Select specific resource types for recording.
4. Add EC2 instances and EC2 security groups.
5. Configure daily recording initially.
6. Create the AWS Config service-linked IAM role.
7. Create an S3 bucket for configuration delivery.
8. Add the AWS managed rule `restricted-ssh`.
9. Review and confirm the configuration.

### 2. Verify Configuration Recording

- Verified that the configuration recorder status was Recording.
- Verified the S3 delivery channel.
- Checked the AWS Config resource inventory.
- Initially, resources were still being discovered.

### 3. Configure the Compliance Rule

Created the AWS managed rule:

**Rule name:** `restricted-ssh`

**Purpose:** Checks whether security groups allow unrestricted incoming SSH access.

The rule evaluates security groups to identify unrestricted SSH connectivity on port 22.

### 4. Test Resource Discovery

Created a temporary security group:

- **Name:** `config-test-sg`
- **VPC:** `my-vpc`
- **Inbound Rules:** None

Changed the security group recording frequency from Daily to Continuous to verify resource discovery.

AWS Config successfully discovered the security group.

### 5. Verify Compliance Results

AWS Config identified the following results:

| Security Group | Compliance |
|---|---|
| `config-test-sg` | Compliant |
| `websg` | Noncompliant |
| Other listed security groups | Compliant |

### 6. Investigate Noncompliance

Investigated the existing security group `websg`.

**Security Group ID:** `sg-0377b013b96fe2cec`

Inbound rules:

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | `0.0.0.0/0` |
| SSH | 22 | `0.0.0.0/0` |

**Reason for noncompliance:**

The SSH rule allows connections from any IPv4 address because its source is `0.0.0.0/0`.

The `restricted-ssh` rule successfully identified this security configuration as noncompliant.

The existing security group was inspected but not modified.

## Important Concepts Learned

- **Configuration Recorder:** Records configuration changes to supported AWS resources.
- **Configuration Item:** A snapshot of a resource's configuration at a particular time.
- **Delivery Channel:** Delivers configuration data to Amazon S3 and optionally SNS.
- **Resource Inventory:** Displays resources discovered and recorded by AWS Config.
- **Managed Rules:** Predefined AWS rules used to evaluate resource configurations.
- **Compliance Status:** Indicates whether a resource satisfies a rule.
- **Continuous Recording:** Records supported configuration changes as they occur.
- **Periodic Recording:** Records resource configurations at scheduled intervals.

## Screenshots

### 1. AWS Config Recorder Setup

![AWS Config Recorder Setup](screenshots/01-aws-config-recorder-setup.png)

### 2. AWS Config Resource Inventory

![AWS Config Resource Inventory](screenshots/02-aws-config-resource-inventory.png)

### 3. AWS Config Rule Evaluation

![AWS Config Rule Evaluation](screenshots/03-aws-config-rule-evaluation.png)

### 4. Resource Compliance Results

![AWS Config Resource Compliance](screenshots/04-aws-config-resource-compliance.png)

## Cleanup

To avoid unnecessary AWS charges, the following cleanup was performed:

- Deleted the temporary security group `config-test-sg`.
- Deleted the `restricted-ssh` configuration rule.
- Stopped AWS Config recording.
- Emptied and deleted the S3 bucket `config-bucket-761774875629`.
- Preserved existing VPCs and security groups.
- Preserved the existing stopped EC2 instance.
- Left the AWS Config service-linked role in place.

**Final verification:** AWS Config recording status was confirmed as OFF.

## Result

Successfully configured and tested AWS Config in the Mumbai region.

Verified resource discovery, configuration recording, security group compliance evaluation, and detection of unrestricted SSH access.

This practical demonstrated how AWS Config helps monitor AWS resource configurations and identify security misconfigurations.
