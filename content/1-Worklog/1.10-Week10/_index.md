---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Support the Design team in testing the web UI as a real user, take their feedback and fine-tune the UI and configuration.
* Complete the security and monitoring layers according to the design: WAF (CloudFront and API Gateway) and CloudWatch Alarms.
* Finish the configuration report on Hugo and cross-review with the Design team the service names, cost figures and flows.
* Review costs against the team's final estimate (76.50 USD per month) and clean up resources.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Support the Design team in testing the main flow on the deployed web UI (HTTPS, Cognito sign-up/sign-in, topic list, microphone permission, voice conversation); watch CloudWatch Logs to handle problems quickly.<br>- Work with Person 1: receive the Cognito settings and the API address, and check the APIs through CloudFront. | 07/12/2026 | 07/12/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/) |
| 3 | - Receive feedback from the Design team's edge-case scenarios (maxSeconds countdown, 1 session per user limit, transcript, saving recordings, mistake history).<br>- Adjust the web UI based on the test results; rebuild and redeploy with the deploy.ps1 script and create a CloudFront invalidation. | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html> |
| 4 | - After the Design team finishes testing on the UI, complete the security and monitoring layers according to the design.<br>- Add the rate-limit-voice-sessions rule to the CloudFront Web ACL (20 requests per 5 minutes per IP, returning 429).<br>- Create the Web ACL speakapp-api-waf for API Gateway (IP reputation list and rate limit) and attach it to the prod stage.<br>- Create the alarms speakapp-api-errors, speakapp-worker-errors and speakapp-api-5xx that notify SNS. | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html><br><https://docs.aws.amazon.com/waf/latest/developerguide/waf-rules.html><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html> |
| 5 | - Consolidate the DevOps configuration report, convert it to Hugo markdown and organize the evidence images under static/images.<br>- Review the Design team's final cost estimate (76.50 USD per month, most of it Bedrock). | 10/12/2026 | 10/12/2026 | <https://calculator.aws/#/estimate?id=77dce1f3537fc0b300520069348b2ce48b5f00ff> |
| 6 | - Cross-review with the Design team: check the service names, cost figures and flows across the Proposal, the Workshop Overview and the configuration report.<br>- Test the whole system with the team: sign-in, requesting a voice session, conversation, saving the transcript and the mistake history.<br>- Clean up resources in dependency order: alarms, CloudFront (distribution, function, OAC), WAF, S3, SQS, SNS and Budgets, IAM roles, access key; capture evidence for each step.<br>- Review the report, cross-check the evidence images and finalize the worklog. | 11/12/2026 | 11/12/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/) |

### Week 10 Achievements

* Supported the Design team in testing the main flow (sign-in, voice conversation, session limit, mistake history) on the deployed UI; fine-tuned and redeployed based on feedback.
* Completed security and monitoring according to the design: two Web ACLs (rate limiting returns 429) and 4 alarms (DLQ, API Lambda errors, Worker Lambda errors, API 5xx errors).
* Completed the DevOps configuration report on Hugo with evidence images and aligned the figures with the Design team.
* Reviewed costs against the final estimate (76.50 USD per month) and carried out the resource cleanup procedure.
