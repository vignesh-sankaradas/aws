# AWS Final Project – Highly Available Web Application

## Project Overview

This project demonstrates how to build and deploy a scalable web application on AWS using core cloud infrastructure services.

The application is hosted on Amazon EC2 instances in private subnets and made publicly accessible through an internet-facing Application Load Balancer. An Auto Scaling Group manages the EC2 instances across two Availability Zones.

## Architecture

**Request flow:**

User → Internet Gateway → Application Load Balancer → EC2 Instances → Web Application

Additional components:
- NAT Gateway provides outbound internet access to private resources.
- Amazon S3 stores private project assets.
- S3 Gateway Endpoint provides private connectivity to S3.
- Amazon CloudWatch monitors infrastructure metrics.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Isolated project network |
| Public and Private Subnets | Network segmentation across two AZs |
| Internet Gateway | Public internet connectivity |
| NAT Gateway | Outbound internet access for private resources |
| Security Groups | Network traffic control |
| IAM | EC2 permissions and Session Manager access |
| Amazon EC2 | Web server hosting |
| Launch Template | Standardized EC2 configuration |
| Auto Scaling Group | Instance management and scaling |
| Application Load Balancer | Distributes incoming HTTP requests |
| Amazon S3 | Private object storage |
| S3 Gateway Endpoint | Private access to S3 |
| Amazon CloudWatch | Infrastructure monitoring |

## Implementation

1. Created a dedicated VPC with CIDR `10.20.0.0/16`.
2. Created two public and two private subnets across two Availability Zones.
3. Attached an Internet Gateway and configured public routing.
4. Created one NAT Gateway for private subnet outbound connectivity.
5. Created an S3 Gateway Endpoint.
6. Configured security groups for the ALB and EC2 instances.
7. Created an IAM role with `AmazonSSMManagedInstanceCore`.
8. Created a private S3 bucket and uploaded a project information file.
9. Created an EC2 Launch Template using Amazon Linux 2023 and Apache HTTP Server.
10. Created a Target Group with HTTP health checks.
11. Deployed an internet-facing Application Load Balancer across both public subnets.
12. Created an Auto Scaling Group across both private subnets with two desired instances.
13. Configured the website using EC2 User Data.
14. Verified target health and accessed the website through the ALB DNS name.
15. Verified EC2 and ALB metrics in Amazon CloudWatch.

## Application Validation

The website was successfully accessed through the public Application Load Balancer DNS name.

**Website URL:** `http://final-project-alb-64998858.ap-south-1.elb.amazonaws.com`

Validation performed:
- EC2 instances launched successfully.
- Apache web server installed and running.
- Both target instances became healthy.
- Website accessible through the ALB.
- CloudWatch ALB metrics displayed successful HTTP responses.

## Security

- EC2 instances deployed in private subnets.
- ALB accepts public HTTP traffic on port 80.
- EC2 security group allows HTTP traffic only from the ALB security group.
- S3 bucket has Block Public Access enabled.
- EC2 uses an IAM role for Systems Manager access.
- No SSH key pair was required for instance administration.

## Availability and Design Considerations

The Application Load Balancer and EC2 Auto Scaling Group span two Availability Zones, improving application availability.

A single NAT Gateway was used to reduce project costs. This creates a single-AZ dependency for private subnet outbound internet connectivity; therefore, the architecture is not fully multi-AZ highly available for all network paths.

## Monitoring

Amazon CloudWatch was used to inspect:
- EC2 CPU utilization and network metrics.
- ALB request count.
- Successful HTTP responses.
- Target response time.
- Processed bytes.

## Screenshots

Project screenshots are available in the `screenshots/` directory.

## Learning Outcomes

- Built a multi-AZ AWS network architecture.
- Configured public and private subnet routing.
- Deployed a web application using EC2 User Data.
- Implemented an Application Load Balancer.
- Configured EC2 Auto Scaling.
- Applied IAM roles and security group restrictions.
- Used Amazon S3 and an S3 Gateway Endpoint.
- Monitored AWS infrastructure using CloudWatch.

## Cleanup

After completing the demonstration and documentation, project-specific resources will be reviewed and removed to avoid unnecessary AWS charges.

---

**Project:** AWS Final Project – Highly Available Web Application  
**Region:** Asia Pacific (Mumbai) – `ap-south-1`
