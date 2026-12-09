# Practical 14 – AWS Backup

## Objective
Learn how to configure AWS Backup, create an on-demand EBS backup, verify recovery points, and restore an EBS volume.

## AWS Services Used
- AWS Backup
- Amazon EBS
- AWS IAM

## Region
Asia Pacific (Mumbai) – `ap-south-1`

## Practical Implementation

### 1. Create a Backup Plan
- Created backup plan: `EC2-Practical14-Backup-Plan`
- Backup rule: `Daily-EC2-Backup`
- Backup vault: `Default`
- Frequency: Daily
- Retention period: 7 days
- Cold storage: Disabled

**Note:** The backup plan was not assigned to any resources. Therefore, no recurring backups were scheduled.

### 2. Create an EBS Volume
- Created a temporary 1 GiB General Purpose SSD (gp3) EBS volume.
- Availability Zone: `ap-south-1a`
- Encryption: Disabled

### 3. Configure On-Demand Backup
- Resource type: EBS
- Selected the temporary EBS volume.
- Backup vault: `Default`
- Retention period: 7 days
- Backup window: Create backup now
- IAM role: `AWSBackupDefaultServiceRole`

The first attempt encountered an IAM permissions error. Verified the role's attached AWS-managed backup and restore policies and its trust relationship, then retried successfully.

### 4. Verify Backup
- Backup job status: Completed
- Recovery point successfully appeared in the Default backup vault.
- Captured the backup job and recovery point details.

### 5. Restore Testing
- Selected the recovery point and initiated an EBS restore.
- Restored volume type: gp2
- Restored volume size: 1 GiB
- Verified the restore job status: Completed.
- Confirmed that the restored EBS volume was Available in `ap-south-1a`.

### 6. Cleanup
To avoid unnecessary AWS charges:
- Deleted the restored EBS volume.
- Deleted the original temporary EBS volume.
- Deleted the recovery point from the Default backup vault.
- Deleted the unused backup plan.
- Kept the Default backup vault and AWS Backup IAM service role.

## Important Concepts Learned
- AWS Backup centralizes backup management across AWS services.
- Backup plans define backup schedules, rules, and retention.
- Backup vaults organize and store recovery points.
- On-demand backups allow backups to be created immediately.
- Recovery points can be used to restore protected resources.
- IAM roles provide AWS Backup with permissions to perform backup and restore operations.

## Screenshots

1. `01-aws-backup-plan-created.png` – Backup plan configuration.
2. `02-aws-backup-ebs-volume.png` – Temporary EBS volume.
3. `03-aws-backup-job-completed.png` – Successful backup job.
4. `04-aws-backup-recovery-point.png` – Recovery point in Default vault.
5. `05-aws-backup-restore-success.png` – Successfully restored EBS volume.

## Result
Successfully created an AWS Backup plan, performed an on-demand EBS backup, verified the recovery point, restored the backup into a new EBS volume, and cleaned up temporary resources.
