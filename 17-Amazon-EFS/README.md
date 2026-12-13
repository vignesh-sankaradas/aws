# Practical 17: Amazon Elastic File System (EFS)

## Objective
Create an Amazon EFS file system and connect two EC2 instances to demonstrate shared file storage.

## AWS Services Used
- Amazon EFS
- Amazon EC2
- AWS Systems Manager (Session Manager)
- Amazon VPC
- IAM

## Implementation Steps

1. Created an Amazon EFS file system named `efs-practical-17`.
2. Configured mount targets in two Availability Zones.
3. Created a security group allowing NFS traffic (TCP 2049).
4. Launched two Amazon Linux 2023 EC2 instances:
   - `efs-client-1`
   - `efs-client-2`
5. Attached an IAM role with `AmazonSSMManagedInstanceCore` to both instances.
6. Connected to the instances using AWS Systems Manager Session Manager.
7. Installed Amazon EFS utilities on both instances.
8. Mounted the EFS file system on both EC2 instances.
9. Created `hello.txt` from EC2 Client 1.
10. Accessed the same file from EC2 Client 2.

## Verification

The following message was created on EC2 Client 1 and successfully read from EC2 Client 2:

```text
Hello from EC2 Client 1 - Amazon EFS Practical 17
```

This confirms that both EC2 instances successfully accessed the same shared EFS storage.

## Screenshots

| Screenshot | Description |
|---|---|
| `01-efs-file-system-created.png` | EFS file system successfully created |
| `02-efs-mount-targets-available.png` | Mount targets available in two AZs |
| `03-efs-shared-file-created.png` | Shared file created from EC2 Client 1 |
| `04-efs-shared-file-accessed-from-second-ec2.png` | Same file accessed from EC2 Client 2 |

## Outcome

Successfully configured Amazon EFS and mounted it on two EC2 instances. Verified that a file created on one instance was accessible from the other instance.

## Cleanup

Temporary EC2 instances, the EFS file system, its dedicated security group, and the IAM role should be removed after the practical to avoid ongoing AWS charges.
