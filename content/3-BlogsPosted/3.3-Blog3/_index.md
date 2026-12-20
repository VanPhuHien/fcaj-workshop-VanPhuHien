---
title: "Blog 3"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Beyond Retry: Building a Self-Healing Data Reconciliation Pipeline for AWS Serverless Systems

**Author:** Tấn Thành (Nguyễn Tấn Thành - teammate)  
**Post link:** [https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371631426935149](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371631426935149)

---

The audio file was clearly uploaded to Amazon S3 successfully, so why is the application still stuck in the "processing" state?

This is a situation that can happen in Serverless systems using multiple AWS services. An operation may succeed in one service but fail in another, leaving the data state inconsistent across components.

For example, an application allows users to upload audio files to Amazon S3, while session information and processing status are stored in Amazon DynamoDB. After the file is successfully uploaded, an AWS Lambda function responsible for updating the session status in DynamoDB fails.

The system can retry via Amazon SQS, but if all attempts fail, the message is eventually moved to a Dead-Letter Queue (DLQ). At that point, the file still exists in S3, while the metadata in DynamoDB has not been updated.

Retry can help handle transient errors, but is it enough to guarantee that data across multiple services always stays consistent?

The Self-Healing Data Reconciliation Pipeline architecture is designed to detect, classify, and recover inconsistent data states in Serverless applications on AWS.

## Why Is Retry Not Enough?

In an Event-Driven architecture, services typically communicate through events or messages rather than executing all operations within a single transaction. While this provides scalability and loose coupling between components, it also introduces scenarios that need careful handling.

### Failure Scenario

1. The user successfully uploads an audio file to Amazon S3.
2. S3 emits an event notifying that a new object was created.
3. Lambda receives the event and attempts to update metadata in DynamoDB.
4. Lambda encounters an error when updating DynamoDB.
5. SQS retries the message according to its configuration.
6. After exceeding the maximum receive count, the message is moved to the DLQ.

Result:

- Amazon S3: The audio file still exists.
- Amazon DynamoDB: The session still has the UPLOADING status.
- Application: Displays a status that does not reflect the actual state.

The issue is that Retry mainly handles re-executing a failed operation. It does not automatically inspect and repair data that has already drifted out of sync between services. Therefore, the system needs an additional **Data Reconciliation** mechanism.

## Solution Architecture

- **Amazon S3** stores audio files
- **Amazon DynamoDB** stores metadata and session states
- **Amazon EventBridge** receives and routes events
- **Amazon SQS** + **DLQ** buffers messages, retries, and isolates failed messages
- **AWS Lambda** processes events, detects discrepancies, and recovers data
- **EventBridge Scheduler** triggers reconciliation periodically
- **Amazon CloudWatch** monitors logs, metrics, and alarms
- **S3 Inventory** provides object listings for auditing
- **AWS Glue** processes and normalizes reconciliation data
- **Amazon Athena** queries data for analysis

![Self-Healing Data Reconciliation Pipeline architecture diagram](/images/3-BlogsPosted/3.3-Blog3/kien-truc-self-healing-reconciliation.jpeg)

*Figure 1. Self-Healing Data Reconciliation Pipeline architecture diagram*

The reconciliation workflow is divided into four steps.

### 1. Detection – Detecting Data Discrepancies

A Lambda function is triggered periodically via EventBridge Scheduler.

The function performs:

- Querying DynamoDB to find sessions that have been in the UPLOADING state longer than a defined threshold.
- Using a DynamoDB GSI to find candidate records.
- Reading back from the base table to verify the current state.
- Using Amazon S3 HeadObject to check whether the corresponding object exists.

Note: DynamoDB GSIs use eventual consistency, so query results should only be used to identify candidate records to inspect. Before recovering, always verify the data from the base table.

### 2. Classification – Classifying Discrepancies

After checking, the system can classify the discrepancies into scenarios:

- The object exists in S3, but the DynamoDB session is still in UPLOADING state.
- The object does not exist in S3, but DynamoDB metadata still records the object.
- The object exists in S3, but no corresponding metadata is found in DynamoDB.

Classification allows the system to choose the appropriate remediation strategy instead of applying a single recovery action to every case.

### 3. Recovery – Recovering Data

Records identified with discrepancies are sent to the Recovery Queue.

The Recovery Worker (Lambda) consumes the message and performs:

- Re-reading the current state of the session.
- Checking the existence of the object on S3.
- Determining the appropriate recovery action.
- Updating DynamoDB using a Conditional Write.

When the object still exists but metadata has not been updated, the worker can transition the session to the appropriate state for the next processing step. Using ConditionExpression helps prevent overwriting data if the state has already changed after reconciliation detected the discrepancy.

### 4. Idempotency & Exception Handling

A critical challenge in distributed systems is that the same message may be processed multiple times. Therefore, the Recovery Worker must ensure Idempotency:

- Verify the state before performing an update.
- Only execute the action when conditions match.
- Avoid side effects when receiving the same message again.
- Route cases that cannot be automatically resolved to a DLQ or manual review process.

Additionally, a Grace Period should be configured to avoid running reconciliation too early while the initial processing flow is still in progress.

Beyond scheduled discrepancy detection, the system can extend its capabilities to batch data auditing. Proposed components:

- Amazon S3 Inventory generates periodic reports of objects in S3.
- Amazon DynamoDB Export to S3 exports DynamoDB data to S3 for analysis. This feature requires DynamoDB Point-in-Time Recovery (PITR).
- AWS Glue catalogs and processes data from the exported sources.
- Amazon Athena queries the data to find inconsistent records.

Processing flow:

S3 Inventory + DynamoDB Export → S3 → AWS Glue → Amazon Athena

For example, you can run queries to find:

- Objects that exist in S3 without corresponding metadata.
- Metadata referencing an object that cannot be found in S3.
- Sessions whose status has remained unchanged for a long time.

**Key distinction:** S3 Inventory serves periodic auditing, not real-time detection. Therefore, it complements the reconciliation workflow rather than replacing Event-Driven Processing.

## CONCLUSION

From designing this architecture, three key takeaways stand out:

1. Retry helps re-run failed operations, but it does not guarantee data consistency across multiple services.
2. In Event-Driven systems, duplicate events and duplicate messages are scenarios that must be accounted for. Processing operations must be designed to be safely repeatable.
3. Event-driven processing enables fast reactions to events, while reconciliation checks and catches discrepancies that normal processing flows might miss.

## REFERENCES

- Amazon S3 Event Notifications
<https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html>
- Using Lambda with Amazon SQS
<https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html>
- DynamoDB Condition Expressions
<https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html>
- Amazon EventBridge Scheduler
<https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html>
- Amazon S3 Inventory
<https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html>
- Exporting DynamoDB table data to S3
<https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html>
