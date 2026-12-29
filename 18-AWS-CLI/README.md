# Practical 18: AWS Command Line Interface (AWS CLI)

## Objective
Install and configure AWS CLI on Windows 11 and use terminal commands to interact with AWS services.

## Tools and Services Used
- AWS CLI Version 2
- Windows PowerShell
- AWS Identity and Access Management (IAM)
- AWS Security Token Service (STS)
- Amazon EC2
- Amazon S3
- Amazon VPC

## Implementation Steps

### 1. AWS CLI Installation
- Installed AWS CLI Version 2 on Windows 11 using the official AWS installation script.
- Verified the installation using the version command.
- Used the installed executable directly because the AWS CLI installation directory was not initially available in the Windows PATH.

### 2. AWS Authentication
- Authenticated using the AWS CLI browser-based login.
- Verified the authenticated identity using AWS STS.
- Confirmed the configured AWS region as `ap-south-1` (Mumbai).

### 3. AWS Resource Inspection
Used AWS CLI commands to retrieve information about:
- EC2 instances
- S3 buckets
- IAM user
- VPCs
- Security groups
- Subnets
- Route tables

### 4. S3 Bucket Creation
Created a temporary S3 bucket named:

`vignesh-aws-cli-practical-18-2026`

Used the AWS CLI `s3api create-bucket` command in the Mumbai region.

### 5. File Upload and Download
- Created a local text file named `test.txt`.
- Uploaded the file to the S3 bucket using `aws s3 cp`.
- Verified the uploaded file using `aws s3 ls`.
- Downloaded the file back to the Windows Documents folder.
- Verified the downloaded content.

### 6. Resource Cleanup
- Deleted the uploaded test file from S3.
- Deleted the temporary S3 bucket.
- Verified the S3 bucket listing after cleanup.

## Verification

The downloaded file contained:

```text
Hello from AWS CLI - Practical 18
```

This confirmed successful file upload and download using AWS CLI.

## Screenshot

| Screenshot | Description |
|---|---|
| `01-aws-cli-s3-upload-download.png` | Successful S3 file upload and download using PowerShell |

## Outcome

Successfully installed and authenticated AWS CLI on Windows 11. Retrieved AWS resource information and performed S3 bucket creation, file upload, download, verification, and cleanup using command-line operations.

## Cleanup

The temporary S3 test file and bucket were deleted after the practical to avoid unnecessary AWS storage charges.
