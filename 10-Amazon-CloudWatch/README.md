# Practical 10: Amazon CloudWatch – Monitoring and Alarms

## Objective
Learn how to monitor EC2 instances using Amazon CloudWatch, create CPU utilization alarms, and receive email notifications through Amazon SNS.

## AWS Services Used
- Amazon EC2
- Amazon CloudWatch
- Amazon SNS

## Region
Asia Pacific (Mumbai) – `ap-south-1`

## 1. Launch EC2 Instance
- Launched an Ubuntu 24.04 LTS EC2 instance.
- Instance type: `t3.micro`
- Configured the instance in the public subnet of `my-vpc`.
- Used basic monitoring.
- Verified that instance status checks passed (3/3).

## 2. Monitor CPU Utilization
- Opened CloudWatch Metrics.
- Navigated to EC2 → Per-Instance Metrics.
- Selected the `CPUUtilization` metric for the test instance.
- Observed CPU utilization through the CloudWatch graph.

## 3. Create CloudWatch Alarm
Created an alarm named:

`EC2-High-CPU-Alarm`

Configuration:
- Metric: `CPUUtilization`
- Threshold type: Static
- Condition: CPU utilization greater than 50%
- Statistic: Average
- Evaluation period: 5 minutes
- Datapoints to alarm: 1 out of 1

## 4. Configure SNS Email Notification
- Created an SNS topic named `cloudwatch-cpu-alerts`.
- Added an email subscription.
- Confirmed the subscription through the email received from AWS.
- Configured the CloudWatch alarm to send a notification when the alarm enters the In alarm state.

## 5. Test CPU Utilization

Installed the stress utility:

```bash
sudo apt update
sudo apt install stress -y
```

Ran a 2-minute initial test:

```bash
stress --cpu 2 --timeout 120
```

Then ran a 5-minute test:

```bash
stress --cpu 2 --timeout 300
```

Observed CPU utilization increase and decrease in the CloudWatch graph.

## 6. Results
Successfully demonstrated:

1. CloudWatch collected EC2 CPU utilization metrics.
2. The alarm initially showed OK.
3. CPU stress caused the alarm to enter In alarm.
4. An SNS email notification was received.
5. After the stress test stopped, the alarm returned to OK.

## 7. Screenshots

Add the following important screenshots to this folder:

- `01-cloudwatch-ec2-running.png`
- `02-cloudwatch-cpu-metric.png`
- `03-cloudwatch-alarm-created.png`
- `04-cloudwatch-alarm-ok.png`
- `05-cloudwatch-alarm-in-alarm.png`
- `06-cloudwatch-alarm-recovered.png`

## 8. Cleanup

After completing the practical:
- Terminate the temporary CloudWatch test EC2 instance.
- Delete the test security group after confirming it is no longer in use.
- Delete the CloudWatch alarm.
- Delete the SNS topic if it is no longer needed.
- Preserve the VPC, subnets, route tables, and Internet Gateway.

## Conclusion

Successfully learned how to monitor EC2 CPU utilization using Amazon CloudWatch, configure threshold-based alarms, send email notifications using Amazon SNS, and observe alarm recovery after CPU utilization returns to normal.
