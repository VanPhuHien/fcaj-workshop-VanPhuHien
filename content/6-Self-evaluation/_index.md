---
title: "Self-Evaluation"
date: 2026-12-19
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During the **First Cloud AI Journey (FCAJ) – AWS Workforce Bootcamp**, from **October 5, 2026** to the end of week 10 (December 2026), I had the opportunity to consolidate my knowledge of cloud computing, practice hands-on on AWS, and apply it to our team workshop project, **SpeakApp** – an English speaking practice app with AI, built on a serverless architecture.

In the project, the team was split into a Design group and a Deployment group. I belonged to the Deployment group, responsible for the **DevOps infrastructure** (S3, CloudFront, WAF, IAM Roles, SQS, SNS, CloudWatch, Budgets) and also took part in **developing the web interface** (Vite, TypeScript, Cognito and API integration).

Through weekly worklogs, lab practice, professional events, and teamwork, I gradually built a more structured way of learning and working. I did not only aim to make the system run, but also paid attention to least-privilege access, layered security, monitoring, alerting, and cost control.

To assess this period objectively, I evaluate myself based on the contents below.

### 1. Knowledge and skills gained

#### 1.1 Professional knowledge

* Understood AWS fundamentals: cloud computing, global infrastructure (Region, Availability Zone, Edge Location), the AWS Shared Responsibility Model, pricing models, and cost management tools (AWS Budgets, Cost Allocation Tags).
* Understood AWS networking: Amazon VPC, Public/Private Subnets, Route Tables, Internet Gateway, NAT Gateway, Security Groups, Network ACLs, VPC Peering, VPC Endpoints, and Hybrid DNS with Route 53 Resolver.
* Understood compute and storage services: Amazon EC2, AMI, EBS, Instance Store, Amazon S3 (storage classes, Versioning, Lifecycle, Cross-Region Replication), Storage Gateway, Amazon FSx, AWS Backup, and Disaster Recovery strategies (RTO, RPO).
* Understood security and identity services: IAM (User, Group, Policy, Role, Permission Boundary, ABAC), Amazon Cognito (User Pool and Identity Pool), AWS Organizations, Identity Center, AWS KMS, AWS Security Hub, CloudTrail, and Athena.
* Understood the 6-layer serverless architecture of SpeakApp (edge and frontend, authentication and API, voice AI, asynchronous processing, data, monitoring) and the Voice Broker session flow.
* Understood the roles of a private S3 bucket with CloudFront Origin Access Control (OAC), AWS WAF (rate-based rules, IP reputation), SQS with a dead-letter queue, and CloudWatch Alarms with SNS.
* Gained an overview of Amazon Bedrock and the voice models used in SpeakApp.
* Learned the CloudOps mindset (build, break, heal), safe release practices, the difference between VPC Peering and Transit Gateway, and advanced High Availability concepts at the FCAJ x FPTU – Cloud Mastery event.

#### 1.2 Practical skills

* Created and managed IAM Users, Groups, custom JSON Policies, and Roles for EC2 and Lambda; configured the AWS CLI; used Instance Profiles instead of static Access Keys.
* Built a multi-AZ Custom VPC, configured NAT Gateway, EC2 Instance Connect Endpoint, VPC Peering, and Cross-Peer DNS.
* Used CloudFormation templates to provision lab infrastructure; used Lambda and EventBridge to Stop/Start EC2 on a schedule.
* Configured AWS Backup (Backup Plan, Backup Vault, test restores), S3 (static website hosting, SSE-KMS encryption, pre-signed URLs), CloudFront, and Cross-Region Replication.
* Set up CloudTrail and analyzed logs with Amazon Athena using SQL.
* For SpeakApp, I configured the following infrastructure:
  * A private S3 Web UI bucket behind CloudFront (HTTPS, OAC), with SPA routing handled (403/404 returned as /index.html).
  * A private, encrypted S3 Audio bucket with CORS and a 30-day lifecycle rule for recordings.
  * Three least-privilege IAM Roles: Lambda API, Lambda Worker, and the Sonic role for the Voice Broker.
  * SQS with a DLQ (max 3 receives), an SNS alert topic, and AWS Budgets.
  * Two Web ACLs (CloudFront and API Gateway) with rate-limit rules, plus 4 CloudWatch Alarms (DLQ, Lambda API errors, Lambda Worker errors, API 5xx errors).
* Developed the SpeakApp web interface: Cognito sign-in, JWT token stored and sent in the Authorization header, topic selection, and the voice conversation room; built and deployed with the deploy.ps1 script plus CloudFront invalidation.
* Wrote documentation with Hugo and Markdown, kept weekly worklogs, and organized screenshots as configuration evidence.
* Took part in the Take Ownership Build Challenge (90 minutes with Kiro), practicing delivery under fixed requirements and a time limit.

#### 1.3 Working skills

* Proactively read official AWS documentation and completed labs before applying them to the project.
* Deployed infrastructure in dependency order and according to the design finalized by the Design group.
* Coordinated with the backend member to agree on connection parameters (Cognito, API address) and with the Design group for testing, feedback, and adjustments to the interface and configuration.
* Cross-reviewed with the Design group on service names, cost figures, and workflows before finalizing the report.
* Tracked costs: reviewed the team's estimate of USD 76.50/month and raised the budget to USD 80.
* Cleaned up resources after each lab and after finishing the workshop to limit unnecessary costs.

### 2. Self-assessment table

| No. | Criteria                              | Comments                                                                                                                        | Good | Fair | Average |
| --- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---- | ---- | ------- |
| 1   | **Professional knowledge and skills** | Understand the main AWS service groups and applied them to SpeakApp's infrastructure; need to learn more about HA, Auto Scaling, and IaC | ☐    | ✅    | ☐       |
| 2   | **Ability to learn**                  | Read documentation, practice labs, and apply them quickly to a real project                                                      | ✅    | ☐    | ☐       |
| 3   | **Proactiveness**                     | Planned configuration in dependency order and handled issues with CloudWatch Logs; sometimes waited for the final design before doing dependent work | ✅    | ☐    | ☐       |
| 4   | **Sense of responsibility**           | Completed infrastructure and interface tasks on schedule and verified alerts by email                                            | ✅    | ☐    | ☐       |
| 5   | **Discipline**                        | Kept weekly worklogs; initially fell behind on updating the remaining report sections before catching up at the end | ☐    | ✅    | ☐       |
| 6   | **Progressive mindset**               | Willing to receive feedback from the Design group and adjust the interface and configuration                                     | ✅    | ☐    | ☐       |
| 7   | **Communication**                     | Communicate clearly with the team; need to present more concisely and confidently                                                | ☐    | ✅    | ☐       |
| 8   | **Teamwork**                          | Worked well across the Design, backend, and Deployment groups; cross-reviewed to keep content consistent                         | ✅    | ☐    | ☐       |
| 9   | **Professional conduct**              | Respectful and courteous toward teammates and mentors                                                                            | ✅    | ☐    | ☐       |
| 10  | **Problem-solving**                   | Check issues layer by layer (CloudFront, API, IAM permissions, logs); need more practice with complex incidents                  | ☐    | ✅    | ☐       |
| 11  | **Contribution to project/team**      | Completed SpeakApp's DevOps infrastructure and web interface, and aligned costs and configuration reports with the Design group  | ✅    | ☐    | ☐       |
| 12  | **Overall**                           | Completed assigned work, improved clearly in AWS knowledge, and finalized the internship report                                 | ☐    | ✅    | ☐       |

### 3. Strengths

* **Ability to learn:** I read official documentation and work through labs step by step before applying them to the project. This approach helped me move from fundamentals (IAM, VPC, S3) to security and serverless in a short time.
* **Sense of responsibility:** I complete assigned items and verify the results, for example sending test SNS notifications, confirming the DLQ alarm by email, and cleaning up resources after each lab.
* **Proactiveness:** I plan configuration in dependency order, check CloudWatch Logs when issues appear, and proposed adjusting the budget when the team's estimate changed.
* **Teamwork:** I coordinate well with the Design group and the backend member, agree on connection parameters, take in feedback after testing, and cross-review so both groups' figures match.

### 4. Areas for improvement

* **Cloud and DevOps knowledge:** I need to learn more about High Availability, Auto Scaling, Load Balancers, Infrastructure as Code, CI/CD, and centralized logging. Most SpeakApp configuration was done manually in the Console and not yet automated.
* **Testing:** Testing so far has mostly meant trying the main flows by hand with the Design group. I need to build clear test cases with expected results and evidence for each item.
* **Time management:** The infrastructure and interface workload piled up in weeks 9 and 10. I need to estimate time better and set aside separate time for testing and documentation.
* **Documentation cadence:** Some report sections (proposal, blogs, workshop) were left until the end of the term to finalize. I need to put documentation updates into each week's plan instead of leaving them to the end.
* **Communication and presentation:** I need to present more concisely, focus on the key points, and report difficulties early with logs and the steps already checked.
* **Information security:** I need to keep the habit of masking AWS Account IDs, Access Keys, and credentials in screenshots, and prefer IAM Roles over long-term Access Keys.

### 5. Improvement plan

* Learn Infrastructure as Code (CloudFormation, AWS CDK) to automate the configuration I did manually in SpeakApp.
* Study CI/CD to replace the deploy.ps1 script with an automated deployment pipeline.
* Study AWS security in more depth, including Secrets Manager and Systems Manager Parameter Store.
* Learn about High Availability, Auto Scaling, and scalable architectures.
* Build test cases for SpeakApp's web interface and processing flow, with testing evidence.
* Keep writing weekly worklogs and updating project documentation consistently from the start in future projects.
* Practice presentation skills and report difficulties early.

### 6. Conclusion

I believe I have made clear progress in AWS knowledge, infrastructure deployment skills, and system operations thinking. Starting from creating an account, setting up MFA, and launching an EC2 instance, I went on to complete the DevOps infrastructure and web interface for a serverless application with authentication, access control, monitoring, and cost control.

Through the project, I learned that a system that runs is not necessarily ready for real operation. It also needs layered security, monitoring, alerting, testing, cost management, and a clear deployment process.

The **First Cloud AI Journey – AWS Workforce Bootcamp** helped me connect theory with hands-on practice and teamwork. I will keep building my knowledge of Infrastructure as Code, CI/CD, cloud security, and testing, and improve my communication skills to keep growing in the cloud field.
