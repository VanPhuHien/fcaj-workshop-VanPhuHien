---
title: "Week 4 Worklog"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

* Learn about the architecture, configuration, scalability and pricing models of Amazon EC2.
* Understand the role of AWS storage services, especially Amazon EBS, Instance Store, Amazon EFS, Amazon FSx and Amazon S3.
* Practice deploying and managing the data backup and recovery service with AWS Backup.
* Practice creating and configuring an S3 Bucket, uploading data, hosting a static website and managing access permissions.
* Learn how to use Amazon CloudFront to distribute content from S3 and test the caching mechanism.
* Practice managing object versions, moving data and cross-region replication on Amazon S3.
* Consolidate the knowledge and finalize the Week 4 worklog report.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn an overview of the Amazon EC2 virtual server service and the AWS Compute infrastructure.<br>- Distinguish the EC2 Instance Type families based on Intel, AMD and ARM Graviton processors; learn how to select configurations to optimize cost.<br>- Research the EC2 architecture, including Hardware Node, Placement Options, Hypervisor (PV, HVM, KVM/Nitro) and Availability Zone.<br>- Learn the structure of Amazon Machine Images (AMI), Golden Images, the Snapshot backup mechanism (Full and Incremental), as well as SSH login on Linux and RDP on Windows.<br>- Compare Amazon EBS and Instance Store in terms of storage characteristics, performance and data durability.<br>- Learn about EC2 User Data, EC2 Instance Metadata, EC2 Auto Scaling and the EC2 pricing models.<br>- Additionally explore Amazon Lightsail, Amazon EFS, Amazon FSx and AWS Application Migration Service (MGN). | 26/10/2026 | 26/10/2026 | <https://youtu.be/e7XeKdOVq40?si=vAf_OCwdKYVA4BNU><br><https://youtu.be/hKr_TfGP7NY?si=nrL7QLlqPxfx1EIi><br><https://youtu.be/hFVYG8WqfU0?si=I1YopPwNeohAGXEB> |
| 3 | - Automate the AWS Backup infrastructure with an AWS CloudFormation template: create a Stack, configure the Backup Plan, set up Lambda and receive a confirmation email.<br>- Configure the Backup Plan and Backup Vault in AWS Backup, including backup frequency, retention period, vault encryption and resource tag assignment.<br>- Perform the Test Restore process: select a recovery point, monitor the task, check the logs via CloudWatch Logs and confirm the notification email.<br>- Clean up the lab resources: SNS subscriptions, recovery points, backup plan, CloudWatch log groups and S3 bucket. | 27/10/2026 | 27/10/2026 | <https://000013.awsfcaj.com/> |
| 4 | - Practice creating a new Amazon S3 Bucket on the AWS Management Console, setting up Block Public Access, enabling Versioning and Server-side Encryption.<br>- Upload the sample data files to the S3 Bucket according to the Module 03-Lab57 content.<br>- Enable Static Website Hosting in the Properties tab and configure index.html as the home page.<br>- Practice managing Block Public Access in the Permissions tab and configure public access permissions for the S3 objects through Object Ownership/ACLs.<br>- Test the sample travel website "First Cloud Journey" via the Bucket Endpoint URL and use DevTools (F12) to inspect the HTTP requests. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html><br><https://000057.awsfcaj.com/> |
| 5 | - Practice enabling Block All Public Access for the S3 Bucket and verify that accessing files is denied without the proper permissions.<br>- Configure an Amazon CloudFront Distribution connected to the S3 Bucket according to the Module 03-Lab57 content.<br>- Set up S3 as the Origin, configure the Viewer Protocol Policy for HTTP/HTTPS and the Caching options.<br>- Access the website through the CloudFront Domain Name; use DevTools (F12) to analyze the HTTP response headers and check the Cache hit/miss status. | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html><br><https://000057.awsfcaj.com/> |
| 6 | - Practice managing Bucket Versioning: upload and overwrite an object multiple times, check the version list (Show Versions) and learn about the Delete Marker when deleting an object.<br>- Practice Moving Objects between S3 Buckets, create a destination bucket and select the appropriate Storage Class.<br>- Configure Cross-Region Replication (CRR): create two buckets in two different AWS Regions, set up a Replication Rule and verify automatic object synchronization.<br>- Clean up the S3 lab resources: empty the data, delete the S3 Buckets and related configurations/notifications to avoid unexpected costs.<br>- Consolidate the learned knowledge and finalize the Week 4 worklog report. | 30/10/2026 | 30/10/2026 | <https://000057.awsfcaj.com/> |

### Week 4 Achievements

* Gained an overview of Amazon EC2 and the important components of the AWS Compute infrastructure.
* Distinguished the EC2 Instance Type families using Intel, AMD and ARM Graviton processors; understood the factors to consider when selecting an instance to optimize cost.
* Understood the concepts of AMI, Snapshot, Placement Options, Hypervisor, Availability Zone, EC2 User Data and EC2 Instance Metadata.
* Distinguished Amazon EBS from Instance Store in terms of storage method, performance and data durability; also explored Amazon EFS, Amazon FSx, Lightsail and AWS MGN.
* Understood the working principles of EC2 Auto Scaling and the On-Demand, Reserved Instances, Savings Plans and Spot Instances pricing models.
* Practiced deploying AWS Backup with CloudFormation; configured a Backup Plan and Backup Vault and performed a Test Restore.
* Learned how to track the restore job status, check the logs on CloudWatch Logs and confirm email notifications.
* Practiced creating and configuring an S3 Bucket, uploading objects, enabling Versioning, setting up encryption and managing public access permissions.
* Deployed and tested a static website on Amazon S3 and verified it through the Bucket Endpoint URL.
* Configured Amazon CloudFront to distribute content from S3; learned how to inspect HTTP response headers and cache status with DevTools.
* Practiced managing object versions, Delete Marker, moving objects between buckets and configuring Cross-Region Replication.
* Synthesized knowledge about Compute, Backup, Object Storage and Content Delivery on AWS through the week's learning content and practice.