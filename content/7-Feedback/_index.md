---
title: "Sharing and Feedback"
date: 2026-12-19
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### 1. Overall impressions

The **First Cloud AI Journey – AWS Workforce Bootcamp** gave me the chance to get to know AWS through hands-on activities and to apply what I learned to a concrete product, our workshop project **SpeakApp**.

Combining worklogs, blog posts, professional events, teamwork, and the final project helped me understand AWS services and develop the following abilities:

* Reading technical documentation and following labs on my own.
* Recording my learning process in weekly worklogs.
* Solving technical problems during deployment.
* Working and coordinating in a team.
* Presenting results clearly.
* Reviewing my own work and recognizing my limitations.

What I value most is that the program encourages learners to study proactively and solve problems on their own. Instead of only studying theory, I worked directly with IAM, VPC, EC2, S3, CloudFront, AWS WAF, SQS, SNS, CloudWatch, AWS Budgets, Amazon Cognito, and Amazon Bedrock. While deploying SpeakApp, I could check what I had completed and see clearly what still needed improvement.

### 2. What I am satisfied with

#### 2.1 Practical content

The first weeks moved from fundamentals (AWS account, IAM, VPC, EC2, S3) to security, backup, and serverless. This helped me understand how multiple services work together in one system, instead of learning each service separately. In the SpeakApp project, I reused that knowledge to configure a private S3 bucket with CloudFront, least-privilege IAM Roles, SQS with a DLQ, and CloudWatch Alarms.

#### 2.2 Professional sharing sessions

I attended three events:

* **Buildathon Kickoff: Code the Future with CMC Global** (September 26, 2026): an introduction to AWS Cloud, Generative AI, AI Agents, and career paths in Cloud & AI.
* **Kiro Crew and Take Ownership Build Challenge** (December 5, 2026): I competed in the 90-minute challenge with Kiro, which taught me to work against specific requirements under a time limit.
* **FCAJ x FPTU – Cloud Mastery** (December 12, 2026): four talks on CloudOps, covering safe software release, the build–break–heal mindset, VPC Peering and Transit Gateway, and advanced High Availability.

These events gave me more perspective on how technology is used in a professional environment.

#### 2.3 Team project activities

The team was split into a Design group and a Deployment group, so each person's responsibility was fairly clear. Through the project, I learned how to:

* Take on tasks and track progress.
* Agree on technical parameters with the backend member and the Design group.
* Take feedback after testing and adjust the interface and configuration.
* Cross-review service names, cost figures, and workflows before finalizing.
* Combine individual parts into one shared product.

#### 2.4 Worklogs and blog posts

Writing worklogs built a habit of recording the learning process instead of only caring about results. Worklogs helped me track weekly progress, note completed work, spot current problems, and plan the following week.

The blog section let me practice explaining technical knowledge in a structured way. My article on building a context-aware chatbot with Amazon Bedrock Knowledge Bases helped me organize my understanding of RAG and the challenges of building it yourself. I also learned from my teammates' articles on DynamoDB single-table design, a self-healing data reconciliation pipeline for serverless systems, and AWS Continuum.

#### 2.5 Final workshop project

The workshop project gave me the chance to bring my knowledge together into a complete system, from infrastructure to interface. While writing documentation, I paid more attention to the order of steps, evidence screenshots, expected results, and how to verify each step.

### 3. Difficulties I faced

#### 3.1 Large amount of knowledge

The program covers a lot about AWS, security, serverless, and AI, while the time for learning, deploying, testing, and completing the report is limited. Topics I would like to study more deeply include High Availability, Auto Scaling, Infrastructure as Code, CI/CD, secret management, and centralized logging.

#### 3.2 Troubleshooting deployment errors

Some errors only appear when services run together. I often had to check several layers in turn:

CloudFront → API Gateway → Lambda → IAM Role → SQS/DLQ → CloudWatch Logs

Finding the root cause sometimes took a long time because the error could come from configuration, permissions, or the connection between services.

#### 3.3 Collecting technical evidence

I need to capture screenshots of configurations and test results for each item, while masking AWS Account IDs and sensitive information. At times I only remembered to take screenshots after finishing a configuration, so I had to redo it or lacked before-and-after images. Next time I will decide in advance which evidence to collect and save it right after each step.

#### 3.4 Cost and service quotas

Cloud costs need to be monitored throughout hands-on practice. Unused resources can keep generating costs if they are not cleaned up. I need to watch AWS Budgets, EC2 status, data on S3, network traffic, and the quotas of AI services, and clean up resources after each lab.

#### 3.5 Time management

The workload piled up in weeks 9 and 10, when infrastructure, interface, and documentation all had to be finished at once. I need to spread the work more evenly and set aside separate time for testing and updating the report.

### 4. Suggestions for the program

#### 4.1 Provide level-based learning paths

Learners come with different backgrounds, so the program could offer separate paths, for example basic AWS for those new to cloud, DevOps for those from software development or AI, and advanced content for those with certifications or experience.

#### 4.2 Hold more hands-on workshops

I would like more hands-on sessions on:

* Infrastructure as Code (CloudFormation, CDK, Terraform).
* CI/CD.
* AWS Secrets Manager and Systems Manager Parameter Store.
* Amazon CloudWatch and centralized monitoring.
* Cloud security.
* Serverless architecture with Lambda and API Gateway.
* RAG quality evaluation.

#### 4.3 Add progress checkpoints with admins

Short mid-program checkpoints to present progress and receive admins feedback would help teams find design, cost, and testing problems earlier instead of leaving them until the end.

#### 4.4 More opportunities to present and discuss

The program could hold sessions where learners:

* Present project progress.
* Share errors they met and how they handled them.
* Receive feedback from admins.
* Learn from other teams' approaches.
* Practice technical presentations.

#### 4.5 Expand peer learning

Learners with different strengths (AWS, DevOps, backend, frontend, AI) could be grouped to support each other. Splitting our project into a Design group and a Deployment group showed that this works well, and it also helps learners practice communication and teamwork.

### 5. What I value most

The most valuable thing was completing a real project from start to finish and seeing how the components work together:

Learn core services → Design the architecture → Configure infrastructure → Set up IAM permissions → Deploy the interface → Monitor and alert → Control cost → Write documentation

The learning environment also encouraged asking questions and self-study, which made me more confident working with unfamiliar technologies.

### 6. Would I recommend the program?

I am ready to recommend the program to students interested in:

* Cloud computing.
* Artificial intelligence.
* DevOps.
* Software development.
* Deploying applications on AWS.

The program helps close the gap between school knowledge and practical industry skills, and gives learners the chance to complete a real project with a team.

### 7. Hopes for the future

I hope the program continues to combine Cloud and AI topics, and adds more content on:

* Cloud security.
* CI/CD.
* Serverless.
* Observability.
* Infrastructure as Code.
* Secret management.
* AI Agents and RAG evaluation.
* FinOps and cost optimization.

If given the chance, I would like to keep taking part in FCAJ activities, workshops, and community events to reinforce what I have learned and share it with later learners.

### 8. Acknowledgements

I would like to thank the organizers, team admins, and my teammates for supporting me throughout the program. The knowledge and experience I gained are a solid foundation for continuing to grow in Cloud and AI.

The program helped me become more proactive in learning, work with a plan, coordinate with a team, present technical information, and accept feedback to improve. I am grateful for the opportunity to take part in the **First Cloud AI Journey – AWS Workforce Bootcamp**, and I hope it continues to grow so that more students can have practical learning experiences.
