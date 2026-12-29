# Practical 19: Amazon EC2 User Data

## Objective
To automate EC2 instance configuration using a User Data script that installs Apache Web Server and deploys a custom HTML webpage during the first boot.

## AWS Configuration

- **Service:** Amazon EC2
- **AMI:** Amazon Linux 2023
- **Instance Type:** t3.micro
- **Region:** ap-south-1 (Mumbai)
- **VPC:** my-vpc
- **Subnet:** public-a
- **Security Group:** userdata-practical-19-sg
- **Storage:** 8 GiB gp3

## User Data Script

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl enable httpd
systemctl start httpd

cat <<EOF > /var/www/html/index.html
<!DOCTYPE html>
<html>
<head>
    <title>EC2 User Data Practical 19</title>
</head>
<body>
    <h1>Welcome to AWS EC2 User Data!</h1>
    <h2>Practical 19 - Automated Web Server Setup</h2>
    <p>Apache was installed automatically using EC2 User Data.</p>
    <p>Instance: ec2-userdata-practical-19</p>
    <p>Region: ap-south-1 (Mumbai)</p>
</body>
</html>
EOF
```

## Verification

- Launched the EC2 instance successfully.
- User Data automatically installed and started Apache.
- Accessed the public IPv4 address through a web browser using HTTP.
- Verified that the custom webpage loaded successfully.

## Screenshot

![EC2 User Data Website](01-ec2-userdata-website.png)

## Outcome

Successfully automated EC2 web server configuration and website deployment using an EC2 User Data script.

## Cleanup

After documentation, the EC2 instance was terminated and the security group created for this practical was deleted to avoid unnecessary charges.
