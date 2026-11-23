---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Learn about Amazon S3 features in depth, including data lifecycle management and access control.
* Understand the Hybrid Storage solutions and data migration between on-premises environments and AWS.
* Practice using AWS Storage Gateway to connect on-premises file systems with Amazon S3.
* Learn about and practice the virtual machine migration process to AWS using VM Import/Export.
* Learn about, deploy and manage enterprise file systems with Amazon FSx.
* Research Disaster Recovery strategies and practice data backup and recovery with AWS Backup.
* Practice the advanced S3 features and content delivery via Amazon CloudFront.
* Consolidate the knowledge and finalize the Week 5 worklog report.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn an overview of Amazon S3 and its Storage Classes: Standard, Standard-IA, Intelligent-Tiering, One Zone-IA and Glacier.<br>- Research Lifecycle Management, S3 Access Points and VPC Endpoints.<br>- Learn about the S3 features including Static Website Hosting, CORS, Versioning, S3 Glacier and Object Lock.<br>- Practice creating an S3 Bucket with AWS CloudFormation and the AWS Management Console; configure Block Public Access and a Bucket Policy.<br>- Enable Static Website Hosting, configure Public Object Access and test the website. | 02/11/2026 | 02/11/2026 | <https://aws.amazon.com/s3/><br><https://youtu.be/_yunukwcAwc?si=i0N6NIpBbncAbjYb><br><https://youtu.be/mPBjB6Ltl_Q?si=cKWfRrzVGIO7Ctcc><br><https://000013.awsfcaj.com/> |
| 3 | - Learn about the Hybrid Storage solutions and the AWS Snow Family data transfer: Snowball, Snowball Edge and Snowmobile.<br>- Learn about AWS Storage Gateway and its three deployment forms: File Gateway (S3 via NFS/SMB), Volume Gateway (Block iSCSI) and Tape Gateway (VTL).<br>- Practice initializing AWS Storage Gateway on an EC2 host and configure CloudWatch monitoring.<br>- Create a File Share connected to an S3 Bucket and mount the File Share on an on-premises Windows workstation via the SMB protocol. | 03/11/2026 | 03/11/2026 | <https://youtu.be/YXn8Q_Hpsu4?si=y0CswVL0uGjAPUvO><br><https://000024.awsfcaj.com/> |
| 4 | - Research the virtual machine migration solutions and the AWS VM Import/Export tool.<br>- Practice installing an Ubuntu virtual machine on VMware Workstation Pro.<br>- Export the VM from the local environment to the OVA/OVF format and upload it to an S3 Bucket.<br>- Set up an IAM Role, JSON config and use AWS CloudShell to execute the VM import command to create an Amazon Machine Image (AMI).<br>- Launch an EC2 instance from the imported AMI, connect via EC2 Instance Connect and practice exporting the EC2 instance back into a VM. | 04/11/2026 | 04/11/2026 | <https://youtu.be/bsbQQZ3wDzY?si=NM4ndTRZ0_Ju22BD><br><https://000014.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-connect.html> |
| 5 | - Research the Amazon FSx enterprise storage file systems, including FSx for Windows File Server (SSD/HDD, Multi-AZ) and FSx for Lustre.<br>- Practice initializing Amazon FSx for Windows File Server, integrating Microsoft Active Directory and managing the File Shares.<br>- Test and evaluate the disk performance with DiskSpd; monitor the metrics via Task Manager and CloudWatch Alarms.<br>- Enable and configure Data Deduplication, Volume Shadow Copies (VSS), manage SMB sessions/open files and Storage Quotas on Windows Server.<br>- Practice adjusting the Throughput and expanding the Capacity for Amazon FSx for Lustre. | 05/11/2026 | 05/11/2026 | <https://000025.awsfcaj.com/><br><https://youtu.be/I62tZyFpBB8?si=Mfln3AbTqgvP92Ig><br><https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html> |
| 6 | - Research the Disaster Recovery strategies, the RTO and RPO metrics and the Backup & Restore, Pilot Light and Active/Active models.<br>- Practice configuring an AWS Backup Plan, Backup Vault, assigning resources with Tags and setting up alerts through Amazon SNS.<br>- Perform the Test Restore and verify the results through CloudWatch Logs.<br>- Practice the advanced S3 features: Versioning (Delete Marker, Restore), Cross-Region Replication (CRR) and S3 Batch Operations.<br>- Configure S3 content delivery via an Amazon CloudFront Distribution and set up an SSL/TLS certificate.<br>- Clean up all the resources created during the week, including S3 buckets, EC2, Storage Gateway, FSx, CloudFormation stacks, SNS topics and CloudWatch logs, to avoid incurring costs.<br>- Consolidate the knowledge and finalize the Week 5 worklog report. | 06/11/2026 | 06/11/2026 | <https://000057.awsfcaj.com/><br><https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html> |

### Week 5 Achievements

* Understood the Amazon S3 storage tiers and the purpose of each Storage Class for different storage needs.
* Understood how to manage the data lifecycle with Lifecycle Management and control access through a Bucket Policy, S3 Access Points and VPC Endpoints.
* Practiced creating an S3 Bucket with CloudFormation and the AWS Management Console; configured Block Public Access, Bucket Policy and Static Website Hosting.
* Learned about the Hybrid Storage solutions and the role of the AWS Snow Family in large-scale data transfer.
* Distinguished the three deployment forms of AWS Storage Gateway: File Gateway, Volume Gateway and Tape Gateway.
* Practiced deploying Storage Gateway on EC2, configuring CloudWatch monitoring, creating a File Share connected to S3 and mounting the file share via SMB on Windows.
* Understood the basic process of migrating a virtual machine from a VMware environment to AWS with VM Import/Export, creating an AMI and launching EC2 from the imported AMI.
* Practiced deploying Amazon FSx for Windows File Server, integrating Active Directory and managing File Shares.
* Learned about file system management tools and features such as DiskSpd, Data Deduplication, Volume Shadow Copies, SMB sessions, Open Files and Storage Quotas.
* Practiced adjusting the Throughput and Capacity for Amazon FSx for Lustre.
* Understood the RTO and RPO concepts and the Disaster Recovery strategies including Backup & Restore, Pilot Light and Active/Active.
* Practiced the AWS Backup Plan, Backup Vault, resource tag assignment, SNS alert configuration and data restore testing.
* Practiced the advanced S3 features including Versioning, Delete Marker, Restore, Cross-Region Replication and S3 Batch Operations.
* Configured Amazon CloudFront to distribute content from S3 and learned about setting up an SSL/TLS certificate.
* Completed the cleanup of the AWS lab resources to limit unexpected incurred costs.