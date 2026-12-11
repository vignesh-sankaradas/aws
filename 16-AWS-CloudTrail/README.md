# Practical 16: AWS CloudTrail

## Objective
Learn how to monitor AWS account activity, record management events, and store CloudTrail logs in Amazon S3.

## Services Used
- AWS CloudTrail
- Amazon S3
- Amazon EC2
- Amazon VPC

## Region
Asia Pacific (Mumbai) – `ap-south-1`

## Practical Steps

### 1. Explore CloudTrail Event History
- Opened AWS CloudTrail.
- Explored Event History to view recent management events.
- Inspected event details, including event name, event source, username, and AWS region.

### 2. Generate a Management Event
- Created a temporary security group named `cloudtrail-test-sg`.
- Used the Event History filter to find the `CreateSecurityGroup` event.
- Inspected the event record.

### 3. Create a CloudTrail Trail
- Created a trail named `cloudtrail-practical-16`.
- Configured an S3 bucket for log delivery.
- Enabled log file validation.
- Enabled management events for both Read and Write operations.
- Left optional data events and CloudWatch Logs integration disabled.

### 4. Verify S3 Log Delivery
- Created another temporary security group named `cloudtrail-log-test-sg`.
- Opened the CloudTrail S3 bucket.
- Navigated through `AWSLogs/Account-ID/CloudTrail/ap-south-1/Year/Month/Day`.
- Verified that a compressed `.json.gz` log file was delivered.

### 5. Cleanup
- Stopped CloudTrail logging.
- Emptied and deleted the S3 bucket.
- Deleted the CloudTrail trail.
- Deleted both temporary security groups.

## Screenshots

### 1. CloudTrail Event History
![Event History](01-cloudtrail-event-history.png)

### 2. CreateSecurityGroup Event Details
![Management Event](02-cloudtrail-create-security-group.png)

### 3. CloudTrail Trail Created
![Trail Created](03-cloudtrail-trail-created.png)

### 4. CloudTrail S3 Log Delivery
![S3 Log Delivery](04-cloudtrail-s3-log-delivery.png)

## Key Learnings
- CloudTrail records AWS account activity through events.
- Management events track control-plane operations such as creating and deleting resources.
- Event History provides a searchable history of recent management events.
- CloudTrail trails can deliver event logs to Amazon S3.
- CloudTrail log files are compressed JSON files.
- Log file validation helps verify the integrity of delivered log files.

## Result
Successfully explored AWS CloudTrail, generated and inspected management events, configured a trail, verified log delivery to Amazon S3, and completed resource cleanup.
