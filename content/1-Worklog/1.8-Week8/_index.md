---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Hold the kickoff meeting with the Design team, agree on the SpeakApp workshop topic (an AI English speaking practice app), the problem scope and the split into two teams: Design and Deployment.
* Understand the SpeakApp serverless architecture and the flow from the web UI to the voice AI.
* Learn the AWS services to be used: S3, CloudFront, WAF, IAM/STS, SQS, CloudWatch, SNS and Budgets.
* Prepare IAM accounts and plan the infrastructure configuration in dependency order.
* Learn the frontend project structure (Vite, TypeScript) and agree on connection settings with the backend.
* Receive the Design team's research results and 6-layer architecture as input for the configuration phase.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Kickoff meeting with the Design team: agree on the SpeakApp topic, the problem scope and what is out of scope for the workshop; split into the Design team (architecture, processing flow, security, cost estimation) and the Deployment team (building infrastructure and configuring AWS services). Person 1 on backend, Person 2 on DevOps infrastructure and also working on the web UI.<br>- Read the workshop overview.<br>- Create IAM users for the members (nguoi1-backend, nguoi2-devops), enable Console access and store the credentials safely. | 23/11/2026 | 23/11/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/)<br><https://000028.awsfcaj.com/2-createiamuser/> |
| 3 | - Learn the voice session flow (Voice Broker): quota checks, assuming an IAM role through STS with a session policy and issuing short-lived credentials to the browser.<br>- Learn API Gateway with Lambda and the Cognito Authorizer that validates JWTs.<br>- Learn Amazon Bedrock with the two models Nova 2.5 Sonic - speech and Nova 2.5 Sonic - mistake analysis. | 24/11/2026 | 24/11/2026 | <https://youtu.be/pZ2fgEFK3Vs?si=ImZ92teFNgyC4zHw><br><https://aws.amazon.com/bedrock/> |
| 4 | - Learn private S3 combined with CloudFront using Origin Access Control (OAC) for static web hosting.<br>- Learn CloudFront behaviors, cache policies and origin request policies, and how to handle a SPA.<br>- Learn AWS WAF: managed rule groups and rate-based rules for rate limiting. | 25/11/2026 | 25/11/2026 | <https://youtu.be/_yunukwcAwc?si=md6Zht7O0iyq6Lb5><br><https://youtu.be/mPBjB6Ltl_Q?si=Jj7vX-17fbTpG3VP> |
| 5 | - Learn SQS and Dead-letter queues (maxReceiveCount, visibility timeout).<br>- Learn CloudWatch Alarms that notify through SNS and AWS Budgets for cost alerts.<br>- Learn how to write least-privilege IAM policies for the API Lambda and the Worker Lambda. | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html><br><https://youtu.be/_a09nLVw6Sg?si=8HkGhk4rm1uEhVgf> |
| 6 | - Learn the frontend project structure: Vite, TypeScript and per-environment build variables.<br>- Analyze the required screens: sign-in, topic selection, voice conversation and mistake history.<br>- Agree with Person 1 on the required connection settings (Cognito User Pool, App Client, API address) and plan Week 9 in detail.<br>- Join the wrap-up session with the Design team to agree on the 6-layer architecture and the technical constraints (HTTPS for the microphone, STS credentials combined with maxSeconds and heartbeat, two separate S3 buckets, the 20 concurrent session limit); this is the input for the Week 9 configuration. | 27/11/2026 | 27/11/2026 | <https://vite.dev/guide/><br><https://youtu.be/pZ2fgEFK3Vs?si=ImZ92teFNgyC4zHw> |

### Week 8 Achievements

* Agreed on the SpeakApp topic, the problem scope and clearly split the roles between the Design team and the Deployment team.
* Created the IAM users for the members.
* Understood the 6-layer serverless architecture and the Voice Broker session flow.
* Understood how to use S3 with CloudFront (OAC), WAF, SQS with a DLQ, CloudWatch Alarms with SNS and Budgets.
* Understood the frontend project structure and the list of settings to agree with the backend.
* Prepared an infrastructure configuration plan in dependency order and agreed on the 6-layer architecture with the Design team, ready to receive the detailed design in Week 9.
