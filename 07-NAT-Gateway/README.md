# 07 – NAT Gateway Practical

## Objective
Configure an AWS NAT Gateway to allow EC2 instances in a private subnet to access the internet without assigning them a public IP address.

## AWS Services Used
- Amazon VPC
- Public and Private Subnets
- NAT Gateway
- Elastic IP
- Internet Gateway
- Amazon EC2
- AWS Systems Manager Session Manager
- Route Tables
- Security Groups
- IAM Role

## Architecture

- **VPC:** my-vpc
- **Public Subnet:** public-a
- **Private Subnet:** private-a
- **NAT Gateway:** nat-gateway-practical
- **Internet Gateway:** project-igw
- **Private Route:** `0.0.0.0/0` → NAT Gateway

## Practical Steps

### 1. Created NAT Gateway
- Created a public NAT Gateway in the public-a subnet.
- Allocated an Elastic IP address.
- Waited until the NAT Gateway status became Available.

### 2. Configured Private Route Table
- Opened the private route table.
- Added the default route:
  - Destination: `0.0.0.0/0`
  - Target: NAT Gateway
- Verified that the route status was Active.

### 3. Launched a Private EC2 Instance
- Instance
