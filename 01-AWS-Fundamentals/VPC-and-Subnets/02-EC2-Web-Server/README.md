# EC2 Web Server Hosting using Apache

## Objective
Host a website on an AWS EC2 Ubuntu instance using the Apache web server.

## Services and Technologies Used
- AWS EC2
- Ubuntu 24.04
- Apache2
- AWS Security Groups
- HTTP (Port 80)

## Implementation Steps

### 1. Launch EC2 Instance
Created and connected to an Ubuntu EC2 instance.

### 2. Update Ubuntu
```bash
sudo apt update
```

### 3. Install Apache
```bash
sudo apt install apache2 -y
```

### 4. Verify Apache Service
```bash
sudo systemctl status apache2
```

Confirmed that Apache was active and running.

### 5. Configure Security Group
Allowed inbound HTTP traffic:
- Protocol: TCP
- Port: 80
- Source: 0.0.0.0/0

### 6. Access the Web Server
Opened the EC2 Public IPv4 address in a browser using HTTP.

Successfully displayed the Apache2 Ubuntu Default Page.

## Learning Outcomes
- Understood basic EC2 web hosting.
- Learned how to install and manage Apache.
- Understood HTTP and port 80.
- Learned how AWS Security Groups control inbound traffic.
- Successfully hosted and accessed a web server through the internet.

## Project Status
Completed successfully.
