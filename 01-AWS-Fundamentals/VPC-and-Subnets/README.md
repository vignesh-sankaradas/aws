# AWS VPC and EC2 Fundamentals

## 1. Introduction
This repository documents my hands-on learning of AWS Cloud Computing and networking fundamentals.

## 2. VPC Configuration
- Created an AWS Virtual Private Cloud (VPC).
- VPC CIDR: `192.168.10.0/24`

## 3. Subnet Configuration

Created four subnets inside the VPC.

| Subnet | CIDR Block | Type |
|---|---|---|
| Private A | 192.168.10.0/26 | Private |
| Private B | 192.168.10.64/26 | Private |
| Public A | 192.168.10.128/26 | Public |
| Public B | 192.168.10.192/26 | Public |

## 4. Route Tables
Created route tables to manage network traffic between subnets and other networks.

## 5. EC2 Instance
- Launched an Amazon EC2 instance.
- Connected to the instance.
- Tested network connectivity using ping.
- Updated system packages.

## 6. AWS Services Practised
- Amazon VPC
- Subnets
- CIDR addressing
- Route Tables
- Amazon EC2

## 7. Learning Outcome
Learned how to create a virtual network, divide it into subnets, configure routing and launch a virtual server using AWS.
