---
title: "Các bài blogs đã đăng"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Nhóm gồm 4 thành viên, mỗi thành viên đăng một bài blog lên group Facebook AWS Study Group (FCJ). Dưới đây là tổng hợp cả 4 bài của nhóm.

###  [Blog 1 - DYNAMODB SINGLE-TABLE DESIGN: tư duy NoSQL khác gì RDS?](3.1-Blog1/)
**Tác giả:** Trần Triều Dương (cùng team)  
**Link bài viết:** [https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369664573798501](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369664573798501)

Bài so sánh tư duy thiết kế của RDS và DynamoDB, hướng dẫn thiết kế single-table theo danh sách access pattern: cách chọn Partition Key, Sort Key và GSI (GSI overloading, sparse GSI), kèm kiến trúc ứng dụng đặt hàng serverless.

###  [Blog 2 - Xây dựng chatbot có ngữ cảnh với Amazon Bedrock Knowledge Bases](3.2-Blog2/)
**Tác giả:** Hien Van (Văn Phú Hiền)  
**Link bài viết:** [https://web.facebook.com/groups/awsstudygroupfcj/posts/2370335717064720](https://web.facebook.com/groups/awsstudygroupfcj/posts/2370335717064720)

Bài giới thiệu giải pháp chatbot trả lời dựa trên dữ liệu nội bộ bằng RAG và Amazon Bedrock Knowledge Bases: kiến trúc S3, Lambda, OpenSearch Serverless và API Gateway, các bước triển khai bằng AWS CDK và kết quả thử nghiệm có trích dẫn nguồn.

###  [Blog 3 - Không chỉ dừng lại ở Retry: Self-Healing Data Reconciliation Pipeline cho hệ thống AWS Serverless](3.3-Blog3/)
**Tác giả:** Tấn Thành (Nguyễn Tấn Thành - cùng team)  
**Link bài viết:** [https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371631426935149](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371631426935149)

Bài giải thích vì sao Retry chưa đủ để giữ dữ liệu nhất quán giữa S3 và DynamoDB, và đề xuất pipeline reconciliation gồm bốn bước (Detection, Classification, Recovery, chống xử lý trùng lặp), cùng cách audit theo lô bằng S3 Inventory, Glue và Athena.

###  [Blog 4 - AWS Continuum: khi AI tham gia bảo mật code](3.4-Blog4/)
**Tác giả:** Khánh Duy (Võ Lê Khánh Duy - cùng team)  
**Link bài viết:** [https://www.facebook.com/share/p/1EDBABYSQi/](https://www.facebook.com/share/p/1EDBABYSQi/)

Bài giới thiệu AWS Continuum, dịch vụ bảo mật tự động ứng dụng AI xuyên suốt vòng đời phần mềm (code, kiểm thử xâm nhập, chuỗi cung ứng, AI agent, mối đe dọa), cách tiếp cận theo rủi ro thực tế thay vì chỉ theo điểm severity và mô hình giá.
