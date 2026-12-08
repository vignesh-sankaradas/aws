# Practical 12 – AWS CloudFormation

## Objective
Learn Infrastructure as Code (IaC) by using AWS CloudFormation to automatically create an EC2 web server and its security group using a YAML template.

## AWS Services Used
- AWS CloudFormation
- Amazon EC2
- Amazon VPC – Default VPC
- Security Groups

## Region
Asia Pacific (Mumbai) – `ap-south-1`

## What is AWS CloudFormation?
AWS CloudFormation is an Infrastructure as Code (IaC) service that allows us to create and manage AWS resources using JSON or YAML templates.

A CloudFormation stack is a collection of AWS resources managed together.

## Practical Implementation

### 1. Created YAML Template
Created a file named `cloudformation-webserver.yaml`.

The template defined:
- An EC2 security group allowing HTTP traffic on port 80.
- A `t3.micro` EC2 instance.
- Amazon Linux 2023 AMI using an AWS Systems Manager public parameter.
- Apache web server installation using EC2 UserData.
- A CloudFormation output containing the website URL.

### 2. Uploaded the Template
Uploaded the YAML template through the AWS CloudFormation console.

### 3. Created the Stack
Stack name: `cloudformation-webserver-stack`

CloudFormation created the resources automatically.

Stack status: `CREATE_COMPLETE`

### 4. Verified Resources
Checked the CloudFormation Resources tab and confirmed that the EC2 instance and security group were created.

### 5. Tested the Web Server
Opened the WebsiteURL available under the CloudFormation Outputs tab.

Successfully accessed the webpage displaying:

`Hello! This web server was created using AWS CloudFormation.`

## Important Concepts Learned

- Infrastructure as Code (IaC)
- CloudFormation templates
- YAML syntax
- Stacks and resources
- EC2 UserData
- Security groups
- CloudFormation Outputs
- Automated infrastructure deployment
- Stack deletion and cleanup

## Screenshots

1. `01-cloudformation-template-uploaded.png`
2. `02-cloudformation-stack-review.png`
3. `03-cloudformation-stack-resources.png`
4. `04-cloudformation-webpage-working.png`
5. `05-cloudformation-stack-output.png`

## Cleanup

Deleted the CloudFormation stack after testing.

- CloudFormation stack deleted successfully.
- EC2 instance termination verified.
- Security group created by the stack was removed through stack deletion.

## Result

Successfully deployed and tested an EC2 web server using AWS CloudFormation.

Learned how Infrastructure as Code can automate AWS resource creation and management.

## Conclusion

AWS CloudFormation simplifies infrastructure management by allowing cloud resources to be created, configured, and deleted using reusable templates.
