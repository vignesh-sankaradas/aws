# Application Load Balancer (ALB)

## Objective
To configure an AWS Application Load Balancer to distribute incoming HTTP traffic across two EC2 web servers deployed in different Availability Zones.

## AWS Services Used
- Amazon EC2
- Application Load Balancer
- Target Groups
- Security Groups
- VPC and Subnets

## Architecture
- Region: Asia Pacific (Mumbai) – ap-south-1
- VPC: my-vpc
- Availability Zone 1: ap-south-1a
- Availability Zone 2: ap-south-1b

## EC2 Instances

| Instance | Availability Zone | Web Server |
|---|---|---|
| alb-web-1 | ap-south-1a | Apache |
| alb-web-2 | ap-south-1b | Apache |

Both instances use Ubuntu Server 24.04 LTS and t3.micro.

Apache was installed automatically using EC2 User Data.

## Target Group Configuration

- Target Group: alb-web-targets
- Target type: Instances
- Protocol: HTTP
- Port: 80
- Health check path: /

Both EC2 instances were registered successfully and reached Healthy status.

## Load Balancer Configuration

- Name: alb-web-load-balancer
- Type: Application Load Balancer
- Scheme: Internet-facing
- IP address type: IPv4
- Listener: HTTP (Port 80)
- VPC: my-vpc
- Subnets: public-a and public-b
- Target Group: alb-web-targets

## Security Groups

- alb-web-sg: Allows HTTP traffic to the web servers.
- alb-lb-sg: Allows incoming HTTP traffic on port 80 from anywhere.

## Testing and Results

1. Verified both Apache web servers using their public IPv4 addresses.
2. Confirmed both registered targets became Healthy.
3. Confirmed the Application Load Balancer reached Active state.
4. Accessed the application using the ALB DNS name.
5. Verified that responses from both Web Server 1 and Web Server 2 were received.

## Screenshots

1. 01-alb-web-server-1.png
2. 02-alb-web-servers-running.png
3. 03-alb-active.png
4. 04-alb-browser-test.png

## Conclusion

Successfully configured an Application Load Balancer to distribute incoming HTTP requests across two EC2 web servers in different Availability Zones. Verified target health and tested traffic distribution through the ALB DNS endpoint.
