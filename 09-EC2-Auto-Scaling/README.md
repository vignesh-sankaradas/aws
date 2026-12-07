# Practical 09: EC2 Auto Scaling with Application Load Balancer

## Objective
To configure an EC2 Auto Scaling Group with an Application Load Balancer (ALB) to maintain application availability and automatically adjust EC2 capacity based on demand.

## AWS Services Used
- Amazon EC2
- EC2 Launch Templates
- EC2 Auto Scaling
- Application Load Balancer
- Target Groups
- Amazon CloudWatch
- Amazon VPC
- Security Groups

## Configuration

| Setting | Value |
|---|---|
| AWS Region | Asia Pacific (Mumbai) – ap-south-1 |
| AMI | Ubuntu Server 24.04 LTS |
| Instance Type | t3.micro |
| Launch Template | autoscaling-web-template |
| Auto Scaling Group | autoscaling-web-asg |
| Minimum Capacity | 1 |
| Desired Capacity | 1 |
| Maximum Capacity | 3 |
| Scaling Policy | Target Tracking |
| CPU Utilization Target | 50% |
| Load Balancer | autoscaling-web-alb |
| Load Balancer Type | Application Load Balancer |
| Scheme | Internet-facing |
| Target Group | autoscaling-web-public-tg |
| Listener | HTTP – Port 80 |

## Implementation Steps

### 1. Create an EC2 Launch Template
- Selected Ubuntu Server 24.04 LTS.
- Selected t3.micro instance type.
- Configured the EC2 security group.
- Added user data to install and start Apache.

### 2. Configure User Data

```bash
#!/bin/bash
apt-get update -y
apt-get install -y apache2
systemctl enable apache2
systemctl start apache2

echo "<h1>Welcome to EC2 Auto Scaling!</h1>" > /var/www/html/index.html
```

### 3. Create an Auto Scaling Group
- Selected the launch template.
- Selected public-a and public-b subnets in two Availability Zones.
- Configured minimum, desired, and maximum capacity.
- Enabled EC2 and ELB health checks.
- Configured target tracking scaling based on average CPU utilization.

### 4. Configure the Application Load Balancer
- Created an internet-facing Application Load Balancer.
- Configured HTTP listener on port 80.
- Created and attached the target group.
- Selected public subnets across two Availability Zones.

### 5. Configure Security Groups
- Allowed HTTP traffic on port 80 from the ALB security group to the EC2 security group.
- Restricted direct web access to the EC2 instances.

### 6. Verify the Application
- Confirmed EC2 instance health checks passed.
- Verified the target group reported Healthy.
- Accessed the application using the public ALB DNS name.
- Confirmed the webpage displayed successfully.

### 7. Observe Auto Scaling
- Observed the Auto Scaling Group scale in from two instances to one based on low CPU utilization.
- Confirmed that the target tracking scaling policy was enabled.

## Results
- Successfully created an EC2 Auto Scaling Group.
- Successfully configured an internet-facing Application Load Balancer.
- Verified healthy target registration.
- Successfully accessed the web application through the ALB DNS name.
- Observed automatic scale-in based on CPU utilization.

## Troubleshooting
- Corrected the ALB scheme from Internal to Internet-facing by creating a new ALB.
- Corrected security group rules to allow HTTP traffic from the ALB security group.
- Verified target group health checks after updating the security group.
- Removed the accidentally created internal ALB and its old target group.

## Cleanup
- Removed the accidentally created internal Application Load Balancer.
- Deleted its unused target group.
- The working public ALB and Auto Scaling resources should be deleted after the practical to avoid ongoing AWS charges.
- Preserved the existing VPC and other unrelated study resources.

## Screenshots
1. `01-launch-template.png`
2. `02-autoscaling-instances.png`
3. `03-autoscaling-alb-test.png`

## Conclusion
Successfully implemented an EC2 Auto Scaling solution integrated with an internet-facing Application Load Balancer. This practical demonstrated automated instance management, health checks, load balancing, and scaling policies in AWS.
