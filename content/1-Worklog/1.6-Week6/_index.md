---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Learn about the AWS Shared Responsibility Model, the "Security is Job Zero" philosophy and AWS platform security services.
* Research how to manage identities, users, groups and access permissions with AWS IAM.
* Learn about AWS Organizations, AWS Identity Center, Amazon Cognito, AWS KMS and AWS Security Hub.
* Practice configuring IAM User, IAM Group, IAM Policy, IAM Role, Permission Boundary and ABAC policies.
* Practice building a VPC network infrastructure, deploying EC2, managing resources and integrating notifications via Slack.
* Learn how to automate EC2 operations using AWS Lambda and Amazon EventBridge.
* Inspect and clean up the created AWS resources and finalize the Week 6 worklog report.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about the AWS Shared Responsibility Model, the "Security is Job Zero" philosophy and the platform security services (IAM, Cognito, KMS, Organizations, Identity Center, Security Hub).<br>- Research AWS IAM in detail: distinguish the Root Account from IAM User/Group, understand the IAM Policy (JSON) structure, IAM Role (Assume Role), Instance Profile and best practices.<br>- Learn about Amazon Cognito: distinguish the User Pool (identity management, authentication) and the Identity Pool (granting users access to AWS resources).<br>- Practice creating an IAM User and IAM Group, configuring permissions policies and setting up secure password rules.<br>- Practice creating a custom IAM Policy with the JSON Editor granting permissions to EC2 and CloudWatch Logs. | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html><br><https://docs.aws.amazon.com/cognito/> |
| 3 | - Learn about AWS Organizations: the multi-account model (Management Account, Organizational Units - OU, Member Accounts), Consolidated Billing and Service Control Policies (SCP).<br>- Learn about AWS Identity Center (AWS SSO): centralized identity management, Active Directory integration, creating Permission Sets and assigning multi-account permissions.<br>- Practice creating IAM Roles for EC2/Lambda, practice Switch Role on the AWS Management Console and configure a Permission Boundary.<br>- Practice building Tag-based Access Control (ABAC) policies, test launching EC2 with required tags and handle Access Denied errors. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html><br><https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html> |
| 4 | - Learn about AWS Key Management Service (KMS): Customer Managed Key (CMK), Data Key, Envelope Encryption and the FIPS 140-2 Level 2 standard.<br>- Research AWS Security Hub: automatic security configuration compliance checks based on industry standards (PCI DSS, AWS Foundational Security Best Practices).<br>- Practice activating AWS Security Hub, integrating with AWS Config to record resource configurations, and tracking and remediating security findings.<br>- Practice checking the IAM User Limits service quotas through AWS Service Quotas. | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html><br><https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html><br><https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html> |
| 5 | - Practice initializing a VPC, configuring multi-AZ Subnets, an Internet Gateway and a Route Table.<br>- Create a Security Group (TAO-Security-Group) with Inbound Rules opening ports HTTP (80), HTTPS (443) and SSH (22).<br>- Launch an EC2 instance, assign a static Elastic IP and manage bulk tagging with AWS Tag Editor and AWS CLI. Create a Resource Group to consolidate resources.<br>- Practice setting up Slack Incoming Webhooks to integrate notifications from the system.<br>- Create an IAM Role for Lambda, write Python functions on AWS Lambda to automatically Stop and Start EC2 instances, and schedule automatic runs with Amazon EventBridge Rules. | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html><br><https://docs.aws.amazon.com/lambda/latest/dg/welcome.html><br><https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> |
| 6 | - Comprehensively audit the security policies and evaluate the Compliance Score on the AWS Security Hub dashboard.<br>- Practice the Cleanup process for all the resources created during the week (Lambda functions, EventBridge Rules, EC2 instances, VPC, Security Groups, IAM Users, Groups, Roles, Policies, Resource Groups) to ensure cost safety.<br>- Consolidate the AWS security knowledge and finalize the Week 6 worklog report. | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html><br><https://docs.aws.amazon.com/> |

### Week 6 Achievements

* Understood the AWS Shared Responsibility Model, the "Security is Job Zero" philosophy and the role of the platform security services in AWS.
* Understood how to manage identities and access permissions with IAM; distinguished the Root Account, IAM User, IAM Group, IAM Policy, IAM Role and Instance Profile.
* Learned about Amazon Cognito and distinguished the functions of the User Pool and the Identity Pool.
* Practiced creating IAM Users, IAM Groups and custom IAM Policies with the JSON Editor and configured permissions policies.
* Understood the multi-account model of AWS Organizations, Consolidated Billing, SCP and centralized permission management with AWS Identity Center.
* Practiced IAM Role, Switch Role, Permission Boundary and ABAC policies; tested the resource tag conditions and handled Access Denied errors.
* Understood the KMS concepts including Customer Managed Key, Data Key and Envelope Encryption; learned about AWS Security Hub and the security compliance standards.
* Practiced activating Security Hub, integrating AWS Config, tracking findings and checking the IAM User quotas through AWS Service Quotas.
* Practiced deploying a VPC with multi-AZ Subnets, an Internet Gateway, a Route Table and a Security Group; launched EC2, assigned an Elastic IP and managed resources with Tag Editor, AWS CLI and Resource Groups.
* Set up Slack Incoming Webhooks and built Python AWS Lambda functions to automatically Stop/Start EC2 on an EventBridge schedule.
* Checked the Compliance Score on AWS Security Hub and performed a Cleanup of the resources created during the week to limit incurring costs.