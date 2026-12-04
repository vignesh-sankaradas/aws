# Amazon S3 – Practical

## 1. Objective
Learn how to use Amazon S3 (Simple Storage Service) for cloud object storage, file management, versioning, static website hosting, and lifecycle management.

## 2. Bucket Creation
- Created an S3 bucket in the AWS Mumbai region (`ap-south-1`).
- Learned that a bucket is a container used to store objects.
- Understood the difference between buckets, objects, and object keys.

## 3. Uploading and Downloading Objects
- Uploaded a sample file to the S3 bucket.
- Downloaded the uploaded file successfully.
- Verified that the downloaded file was accessible.

## 4. S3 Storage Classes
Explored the following storage classes:
- S3 Standard
- S3 Standard-Infrequent Access
- S3 Glacier Flexible Retrieval
- S3 Intelligent-Tiering

Moved a test object to S3 Glacier Flexible Retrieval and initiated a Standard retrieval restore.

**Restore status:** In Progress at the time of documentation. The restore was not yet confirmed as completed.

## 5. S3 Versioning
- Enabled bucket versioning.
- Uploaded `version-test.txt` with Version 1 content.
- Uploaded the same file again with Version 2 content.
- Viewed both object versions using Show versions.
- Downloaded the older version and verified its content.
- Deleted the object normally and observed the delete marker.

**Learning:** Versioning helps recover previous versions of objects. A normal delete creates a delete marker rather than permanently removing all versions.

## 6. Static Website Hosting
- Created an `index.html` file.
- Uploaded the file to the bucket.
- Enabled static website hosting.
- Configured `index.html` as the index document.
- Initially encountered a 403 Forbidden error.
- Temporarily disabled Block Public Access and configured a bucket policy granting public read access.
- Opened the S3 website endpoint and verified that the website loaded successfully.

**Security note:** After testing, removed the public bucket policy and enabled Block all public access again.

## 7. Lifecycle Management
- Created a lifecycle rule named `test-file-cleanup`.
- Configured the rule with the prefix `lifecycle-test/`.
- Selected Expire current versions of objects.
- Set expiration to 1 day after object creation.
- Enabled the lifecycle rule and later disabled it after the practical.

**Learning:** Lifecycle rules automate object expiration and storage management. With versioning enabled, expiring a current version can create a delete marker while older versions remain stored.

## 8. Security and Cleanup
- Removed the public bucket policy after testing static website hosting.
- Re-enabled all Block Public Access settings.
- Disabled the test lifecycle rule.
- Checked the Glacier restore status, which was still In Progress at the time of documentation.

## 9. Key Learnings
- Amazon S3 is an object storage service.
- Buckets store objects in AWS.
- Storage classes help manage storage costs and access requirements.
- Versioning protects against accidental overwrites and deletions.
- Static website hosting can serve HTML content.
- Bucket policies control access to S3 objects.
- Lifecycle rules automate object expiration and storage management.
- Block Public Access helps protect private bucket data.

## 10. Conclusion
Successfully completed an Amazon S3 practical covering bucket creation, object management, storage classes, versioning, static website hosting, lifecycle rules, and bucket security.
