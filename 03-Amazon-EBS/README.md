# Amazon EBS – Elastic Block Store

## Project Overview

This practical demonstrates how to create, attach, configure and use an Amazon Elastic Block Store (EBS) volume with an Ubuntu EC2 instance.

## AWS Configuration

| Configuration | Value |
|---|---|
| AWS Region | Asia Pacific (Mumbai) |
| Availability Zone | ap-south-1a |
| Volume Type | General Purpose SSD (gp3) |
| Volume Size | 5 GiB |
| EC2 Operating System | Ubuntu |
| Filesystem | ext4 |
| Device Name in Ubuntu | /dev/nvme1n1 |
| Mount Point | /mnt/ebs-storage |

## Practical Steps

### 1. Create EBS Volume

Created a new 5 GiB gp3 EBS volume in the same Availability Zone as the EC2 instance.

### 2. Attach EBS Volume

Attached the newly created volume to the Ubuntu EC2 instance through the AWS Management Console.

### 3. Identify the New Disk

Command:
```bash
lsblk
```

Identified the additional storage device as `/dev/nvme1n1`.

### 4. Check Disk Information

Command:
```bash
sudo file -s /dev/nvme1n1
```

Verified that the new disk was unformatted.

### 5. Create Filesystem

Command:
```bash
sudo mkfs -t ext4 /dev/nvme1n1
```

Created an ext4 filesystem on the new EBS volume.

### 6. Create Mount Point

Command:
```bash
sudo mkdir /mnt/ebs-storage
```

### 7. Mount EBS Volume

Command:
```bash
sudo mount /dev/nvme1n1 /mnt/ebs-storage
```

### 8. Verify Storage

Command:
```bash
df -h
```

Verified that the EBS volume was mounted successfully.

### 9. Create and Test a File

Commands:
```bash
sudo touch /mnt/ebs-storage/test.txt

echo "My first EBS storage practical!" | sudo tee /mnt/ebs-storage/test.txt

cat /mnt/ebs-storage/test.txt

ls -l /mnt/ebs-storage
```

Successfully created and accessed a test file inside the EBS volume.

### 10. Test Data Persistence

Stopped and restarted the EC2 instance.

Verified that the EBS volume and stored test file remained available after restarting the instance.

## What I Learned

- Understanding Amazon EBS and block storage.
- Creating and attaching EBS volumes to EC2.
- Identifying storage devices in Linux.
- Creating an ext4 filesystem.
- Mounting and verifying additional storage.
- Using Linux disk management commands.
- Understanding EBS data persistence.

## Conclusion

Successfully configured an additional EBS storage volume and attached it to an Ubuntu EC2 instance. Formatted the volume with ext4, mounted it and verified file storage and data persistence after an EC2 stop/start cycle.
