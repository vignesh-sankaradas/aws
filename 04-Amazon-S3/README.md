# Amazon S3 – Storage and Static Website Hosting

## Objective
Learn Amazon S3, object storage, storage classes, versioning, lifecycle management, Glacier restoration, and static website hosting.

## 1. S3 Bucket Creation
- Created an S3 bucket in AWS Mumbai (`ap-south-1`).
- Explored bucket settings and permissions.
- Uploaded sample objects.

## 2. Object Management
- Uploaded files to S3.
- Downloaded uploaded objects.
- Verified object contents.

## 3. S3 Storage Classes
Explored:
- S3 Standard
- S3 Standard-IA
- S3 Glacier Flexible Retrieval
- S3 Intelligent-Tiering

Changed a test object to S3 Glacier Flexible Retrieval.

## 4. Glacier Restoration
- Initiated a restore request using Standard retrieval.
- Selected a temporary restoration period of 1 day.
- Verified that restoration status changed to **Completed**.
- Confirmed that the object remained in Glacier Flexible Retrieval.

## 5. S3 Versioning
- Enabled bucket versioning.
- Uploaded Version 1 and Version 2 of a test file.
- Viewed and downloaded previous versions.
- Tested deletion using a delete marker.
- Verified that previous versions remained available.

## 6. Static Website Hosting
- Enabled static website hosting.
- Uploaded an `index.html` file.
- Configured the index document.
- Temporarily configured public access and a bucket policy allowing `s3:GetObject`.
- Successfully accessed the hosted website.
- Removed the public bucket policy and restored Block Public Access.

## 7. Lifecycle Management
- Created a lifecycle rule named `test-file-cleanup`.
- Applied the rule to the `lifecycle-test/` prefix.
- Configured expiration of current object versions after 1 day.
- Disabled the lifecycle rule after testing.

## 8. Cleanup and Security
- Removed the public bucket policy.
- Re-enabled all Block Public Access settings.
- Disabled the lifecycle rule.
- Emptied the bucket, including object versions and delete markers.
- Permanently deleted the S3 bucket after completing the practical.

## Key Learnings
- Understanding object storage in AWS.
- Difference between S3 storage classes.
- How Glacier restoration works.
- How S3 versioning protects previous object versions.
- How lifecycle rules automate object management
