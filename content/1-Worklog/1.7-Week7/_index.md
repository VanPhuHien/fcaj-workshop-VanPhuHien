---
title: "Week 7 Worklog"
date: 2026-11-10
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Advance the identity administration and access management skills on AWS IAM, including IAM User, IAM Group, IAM Policy, IAM Role and AWS CLI.
* Learn about and practice data encryption with AWS Key Management Service (KMS), managing key usage permissions and automatic key rotation.
* Practice protecting the data stored on Amazon S3 with Server-side Encryption using AWS KMS and securely sharing data through Pre-signed URLs.
* Learn how to record, store and analyze system activity with AWS CloudTrail and Amazon Athena.
* Practice configuring Trust Relationships for IAM Roles with source IP address and role assumption time constraints.
* Learn how to assign an IAM Role (Instance Profile) to EC2 to access CloudWatch and S3 without storing static Access Keys.
* Evaluate the monitoring, encryption and permission systems; perform a Cleanup of the created resources to ensure cost safety.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Advanced access administration with AWS IAM: create an IAM Group (LabGroup), an IAM User, assign a policy (AmazonEC2FullAccess) and configure password rules (require a password change at the first login).<br>- Practice creating a custom security policy with the JSON Editor and initialize an IAM Role for AWS services (AWS Service / EC2 Trusted Entity).<br>- Initialize an Access Key ID & Secret Access Key for the IAM user, configure AWS CLI with the aws configure command and run tests to access AWS resources from the local machine. | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html><br><https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html> |
| 3 | - Research the advanced data encryption mechanism with AWS Key Management Service (KMS): initialize a Symmetric Key (LabKey), assign the Key Administrators and Key Usage Permissions.<br>- Configure the key lifecycle management with automatic Key Rotation.<br>- Practice creating an S3 Bucket with Server-side Encryption enabled using an AWS KMS managed key.<br>- Practice securely sharing the encrypted data on Amazon S3 through a time-limited access path (Pre-signed URL). | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html><br><https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html><br><https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html> |
| 4 | - Monitor and log system activity with AWS CloudTrail: initialize CloudTrail (Management Events & Data Events), store the logs securely in an S3 Bucket and enable log encryption with an AWS KMS key.<br>- Research and practice log analysis with Amazon Athena: create a database and define tables with SQL DDL based on the data stored in S3.<br>- Run SQL queries (SELECT, filtering conditions) on Amazon Athena to analyze ELB logs and CloudTrail logs directly from S3. | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html><br><https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| 5 | - Research the advanced Switch Role feature in IAM: create an IAM Role granting administrator permissions (AdministratorAccess) or a custom policy.<br>- Configure the Trust Relationship with advanced security conditions: the Source IP Condition and the role assumption time constraints (DateLessThan/DateGreaterThan Condition).<br>- Practice testing Switch Role on the AWS Console and verify the Access Denied mechanism when operating outside the allowed IP range or time window.<br>- Assign an IAM Role (Instance Profile) to the EC2 instance (CloudWatch-Role / S3 Access Role) to interact securely with CloudWatch and S3 without storing a static Access Key. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html><br><https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html> |
| 6 | - Comprehensively evaluate the AWS monitoring, data encryption and security permission systems.<br>- Practice a thorough Cleanup process for the created resources: schedule KMS key deletion, disable and delete CloudTrail, empty and delete the S3 Buckets, clean up the IAM Users/Groups/Roles/Policies, delete the EC2 instances and RDS databases to ensure cost safety.<br>- Consolidate the knowledge and finalize the Week 7 worklog report. | 20/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html><br><https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trail.html><br><https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html> |

### Week 7 Achievements

* Practiced the AWS IAM access administration by creating an IAM User, an IAM Group (LabGroup), assigning the AmazonEC2FullAccess policy and setting up secure password rules.
* Learned how to create custom IAM Policies with the JSON Editor, initialize IAM Roles for AWS services and create an Access Key ID and Secret Access Key for the IAM User.
* Configured the AWS CLI with the aws configure command and tested accessing AWS resources from the local machine.
* Understood the steps to manage encryption keys on AWS KMS: create a Symmetric Key (LabKey), assign Key Administrators, Key Usage Permissions and configure Key Rotation.
* Practiced configuring Server-side Encryption for an S3 Bucket with AWS KMS and sharing encrypted objects through time-limited Pre-signed URLs.
* Understood how AWS CloudTrail records Management Events and Data Events, stores the logs on an S3 Bucket and encrypts the logs with AWS KMS.
* Practiced using Amazon Athena to create a database, define tables with SQL DDL and query the ELB logs and CloudTrail logs stored on S3.
* Advanced the IAM Role configuration skills with Trust Relationships, Source IP and role assumption time conditions; tested Switch Role and the Access Denied mechanism.
* Learned how to assign an Instance Profile to EC2 to access CloudWatch and S3 securely without storing a static Access Key on the server.
* Evaluated the monitoring, encryption and permission systems; performed a Cleanup of the AWS resources created during the week to limit incurring costs.