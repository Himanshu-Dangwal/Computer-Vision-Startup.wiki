# Special Issues

## Issue 1: Backup and Restore EC2 Instance

### Problem: Data Loss on EC2 Stop
If your EC2 instance stops, data can be lost. To prevent this, create an **Amazon Machine Image (AMI)** backup.

### Solution: Create an AMI
1. Go to the EC2 dashboard.
2. Select your instance, and under **Actions**, choose **Create Image**.
3. Store the AMI in Amazon S3. The AMI can be launched to restore the instance in case of data loss.

### Fees:
- Fees apply for the **S3 storage** of the AMI.

## Issue 2: IP Address Changes on Reboot
When the EC2 instance reboots, its IP address changes. This can cause issues if you've shared the website URL.

### Solution: Use Elastic IP
An **Elastic IP** keeps the public IP address constant even after reboots, ensuring uninterrupted access to your website.

### Elastic IP Fees:
- Elastic IP is free when associated with a running instance but incurs charges if unused.
