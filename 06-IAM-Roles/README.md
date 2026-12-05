# AWS IAM Roles Practical

## 1. Introduction

An IAM Role is an AWS identity that provides temporary permissions to trusted users, applications, or AWS services.

Unlike IAM users, roles do not have permanent passwords or access keys.

## 2. Practical: Create an IAM Role for EC2

### Step 1: Select Trusted Entity
- Trusted entity type: AWS Service
- Use case: EC2

### Step 2: Attach Permissions
- Policy: `AmazonS3ReadOnlyAccess`
- Allows EC2 to view and download objects from Amazon S3.
- Does not allow uploading, modifying, or deleting objects.

### Step 3: Create Role
- Role name: `EC2-S3-ReadOnly-Role`
- Description: Allows EC2 instances to read objects from Amazon S3.

## 3. Trust Policy

- Trusted service: `ec2.amazonaws.com`
- Action: `sts:AssumeRole`

This allows EC2 instances to assume the role and receive temporary credentials.

## 4. Permissions Policy vs Trust Policy

| Policy | Purpose |
|---|---|
| Trust Policy | Defines who can assume the role |
| Permissions Policy | Defines what actions the role can perform |

## 5. Key Concepts Learned

- IAM Roles
- Trusted Entities
- Trust Policies
- Permissions Policies
- Temporary Security Credentials
- EC2 and S3 integration

## 6. Important Note

The role was created and its permissions and trust relationship were verified.

It was not attached to an EC2 instance or tested with an actual S3 request.

## 7. Cleanup

- Deleted the temporary role `EC2-S3-ReadOnly-Role` after completing the practical.
- Verified the role was not attached to an EC2 instance.
- Uploaded screenshots of the role permissions and trust policy to GitHub.

## 8. Conclusion

Successfully created an IAM Role that trusts the EC2 service and grants S3 read-only permissions. Learned how trust policies and permissions policies work together to provide secure access between AWS services.
