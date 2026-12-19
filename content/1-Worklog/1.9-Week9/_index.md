---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Work with the Design team to receive the detailed design (13-step processing flow, DynamoDB/S3 structure, layered security) as the basis for building the infrastructure.
* Build the web UI (frontend) for SpeakApp: sign-in, topic selection, voice conversation and sending the transcript.
* After the handover, configure the infrastructure according to the design: S3 (Web UI and Audio), CloudFront, IAM Roles, SQS with a DLQ and CloudWatch alarms.
* Deploy the web UI and hand it over to the Design team for user experience testing in Week 10.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Frontend: set up the project skeleton, routing, the common layout and how environment variables for Cognito and the API are read.<br>- Follow the Design team as it finalizes the 13-step flow and the DynamoDB/S3 storage structure; only do the foundation items that do not depend on the detailed design.<br>- Enable Billing access for the IAM user; create the SNS topic speakapp-alerts, subscribe the two members' emails and send a test notification.<br>- Create the speakapp-monthly-budget budget with email cost alerts. | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 3 | - Receive the design handover from the Design team (13-step flow, 4 DynamoDB tables and two S3 buckets, layered security including CloudFront HTTPS with OAC, two Web ACLs, least privilege for the Lambdas); cross-check it so the configuration follows the design.<br>- Frontend: sign-in screen through Cognito, storing the JWT and sending it in the Authorization header when calling /api/\*.<br>- Create the Web UI S3 bucket (block public access, SSE-S3 encryption) and upload a test index.html.<br>- Create the CloudFront distribution speakapp-webui with OAC, enable WAF, set the Default root object to index.html and make 403/404 errors return /index.html. | 01/12/2026 | 01/12/2026 | <https://letrananhduc-fcj-workshop-template.netlify.app/vi/5-workshop/5.3-frontend-edge> |
| 4 | - Frontend: topic selection screen (calling the topic list API) and the voice conversation room UI.<br>- Create the private Audio S3 bucket, configure CORS to allow PUT/GET from the CloudFront domain and a lifecycle rule that deletes recordings after 30 days.<br>- Create the IAM roles for the API Lambda and the Worker Lambda (least privilege). | 02/12/2026 | 02/12/2026 | <https://000057.awsfcaj.com/><br><https://000022.awsfcaj.com/4-createroleforlambda/> |
| 5 | - Frontend: handle the two-way audio stream with the Nova 2.5 Sonic model, the countdown to maxSeconds, heartbeats and sending the transcript after a session.<br>- Create the Sonic role for the Voice Broker (trust policy lets only the API Lambda assume it); update the API Lambda policy.<br>- Create the SQS queue speakapp-tasks and the DLQ speakapp-tasks-dlq (3 receives max), then send and receive a test message. | 03/12/2026 | 03/12/2026 | <https://youtu.be/asMebNbyISQ?si=A6P6rgGnXDGCxb3H><br><https://000044.awsfcaj.com/><br><https://000048.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-managing-a-queue.html> |
| 6 | - Create the CloudWatch alarm speakapp-dlq-has-messages that notifies SNS; test it with a fake message and receive the alert email.<br>- Add the API Gateway origin (origin path /prod) and the /api/\* behavior to CloudFront with CachingDisabled and AllViewerExceptHostHeader; test with curl and get a 401 when no token is sent.<br>- Finalize the frontend, create the .env.production file, create the CloudFront Function speakapp-spa-rewrite and attach it to the default behavior, build (npm ci, npm run build), configure the AWS CLI and run the deploy.ps1 script to sync files to S3 and create a CloudFront invalidation.<br>- Hand the deployed UI over to the Design team for testing in Week 10; answer questions about the VoiceSessions flow, how secondsUsed is counted through heartbeats and budget alerts. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html><br><https://docs.aws.amazon.com/sns/latest/dg/sns-publishing.html><br><https://000057.awsfcaj.com/vi/7-cloudfront/> |

### Week 9 Achievements

* Received the detailed design from the Design team and configured the infrastructure according to the agreed design.
* Completed the main screens of the web UI: sign-in, topic selection and the voice conversation room.
* Created the SNS alert channel and the initial cost budget, and tested email delivery.
* Deployed a private Web UI bucket served through CloudFront (HTTPS, OAC) with SPA paths handled.
* Created a private, encrypted Audio bucket with CORS and a 30-day lifecycle rule.
* Created the 3 IAM roles following the least-privilege principle.
* Created SQS with a DLQ and verified the DLQ alarm through an email alert.
* Connected CloudFront to API Gateway through /api/\* and deployed the web UI to S3 and CloudFront, ready for the Design team to test.
