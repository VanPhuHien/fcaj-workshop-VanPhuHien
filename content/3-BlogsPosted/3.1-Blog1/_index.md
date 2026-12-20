---
title: "Blog 1"
date: 2026-12-16
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# DYNAMODB SINGLE-TABLE DESIGN | How Does NoSQL Thinking Differ from RDS? Choosing Partition Key, Sort Key, and GSI

**Author:** Trần Triều Dương (teammate)  
**Post link:** [https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369664573798501](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369664573798501)

---

## The Problem

Many people migrate from RDS to DynamoDB by "bringing the exact ERD over": 3 tables (customers, orders, order_items) and then joining them in application code. As a result, viewing 1 order requires 3 requests, adding a new feature forces a full table Scan, and the bill grows accordingly.

The root cause is mindset. DynamoDB does not have JOINs—it forces you to decide upfront "how you will query the data," and then organize the data so that each query only costs 1 request.

## RDS vs DYNAMODB: WHAT IS THE DIFFERENCE?

- Starting point: RDS starts from an ERD, while DynamoDB starts from a list of access patterns.
- Relationships: RDS performs JOINs at read time; DynamoDB "JOINs" at write time (by placing items frequently read together into the same item collection).
- Querying: Free-form SQL vs. GetItem/Query only by key or index (Scan is expensive and slow).
- Scaling: Scaling up instance specs vs. automatic partitioning (each partition is up to 10 GB).
- Pricing: Per instance vs. per bytes read/written (1 WCU writes 1 KB/s, 1 RCU reads 4 KB/s).
- When requirements change: Adding columns/indexes in RDS is relatively easy; in DynamoDB, you often need to change keys or add a GSI.

The first step is not drawing an ERD, but listing your access patterns.

## SINGLE-TABLE: STORE TOGETHER WHAT IS READ TOGETHER

Multiple entity types live in a single table (applied within the scope of 1 service; each service should have its own table).

Example Shop table (PK | SK):

| PK | SK |
| --- | --- |
| CUSTOMER#c001 | PROFILE |
| ORDER#o1001 | HEADER |
| ORDER#o1001 | ITEM#sku-9 |
| ORDER#o1001 | ITEM#sku-12 |

Viewing order details + line items (where RDS would need a JOIN) is just 1 Query with PK = ORDER#o1001. HEADER always comes before ITEM# thanks to Sort Key ordering.

## CHOOSING A PARTITION KEY

- High cardinality and uniform access. Each partition supports up to 3,000 read units/s and 1,000 write units/s.
- Avoid low-cardinality PKs such as status, country, or date, because all requests will hit a few hot keys.
- Use entity prefixes (CUSTOMER#, ORDER#) to avoid collisions.
- If a single key receives more than 1,000 writes/second, use write sharding (suffixes 0–9). The trade-off is that reads must Query each shard and merge the results.

## CHOOSING A SORT KEY

- Use hierarchical design, e.g., ORDER#<createdAt>#<orderId>, so you can use begins_with, between, and retrieve the latest items first (ScanIndexForward=false).
- Use ISO 8601 (UTC) or ULID for chronological sorting.
- Do not replace key design with FilterExpression: it filters after reading, so you still pay for the read capacity.
- Limits: PK ≤ 2,048 bytes, SK ≤ 1,024 bytes, item ≤ 400 KB.

## GSI (GLOBAL SECONDARY INDEX)

Examples in the post:

- GSI1: Orders of a customer (latest first) and looking up a customer by email, sharing 1 index (GSI overloading).
- GSI2 (sparse): Contains only open orders. When an order is completed, REMOVE the key attribute so the order automatically leaves the index. Use OPEN#0..3 for sharding.

Keep in mind:

- GSI is only eventually consistent and can only read projected attributes.
- Every write that includes GSI attributes consumes additional write capacity, so only create a GSI when you have a real access pattern (default limit: 20 GSIs/table).
- GSI does not enforce uniqueness. To keep emails unique, use a separate lock item + ConditionExpression.
- Since November 2025, GSIs support multi-attribute keys: up to 4 attributes for PK and 4 for SK, eliminating manual string concatenation at no extra cost (the base table still has 1 PK + 1 SK).
- LSIs must be declared at table creation and limit each item collection to 10 GB, so I prefer GSIs.

![Serverless order application architecture with DynamoDB Single-Table](/images/3-BlogsPosted/3.1-Blog1/kien-truc-dynamodb-single-table.jpeg)

*Figure 1. Serverless order application architecture with DynamoDB Single-Table*

## CONCLUSION

Single-table is not the goal itself, but the result of query-driven design: group what is read together, choose PK to distribute load evenly, use SK so a single Query fetches exactly what you need, and add GSIs for the remaining access patterns. If your DynamoDB table looks identical to your old ERD, try starting over from your access pattern list.

## REFERENCES

- Data Modeling foundations in DynamoDB
<https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-foundations.html>
- Best practices for designing and using partition keys effectively in DynamoDB
<https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html>
- Using Global Secondary Indexes in DynamoDB
<https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html>
- Single-table vs. multi-table design in Amazon DynamoDB
<https://aws.amazon.com/blogs/database/single-table-vs-multi-table-design-in-amazon-dynamodb/>
- Choosing the Right DynamoDB Partition Key
<https://aws.amazon.com/blogs/database/choosing-the-right-dynamodb-partition-key/>
