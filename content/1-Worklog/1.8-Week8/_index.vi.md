---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Họp nhóm cùng nhóm Thiết kế, thống nhất đề tài workshop SpeakApp (ứng dụng luyện nói tiếng Anh với AI), phạm vi bài toán và phân chia hai nhóm: Thiết kế và Triển khai.
* Nắm kiến trúc serverless của SpeakApp và luồng xử lý từ giao diện web đến AI hội thoại giọng nói.
* Tìm hiểu các dịch vụ AWS sẽ dùng: S3, CloudFront, WAF, IAM/STS, SQS, CloudWatch, SNS, Budgets.
* Chuẩn bị tài khoản IAM và lập kế hoạch cấu hình hạ tầng theo thứ tự phụ thuộc.
* Tìm hiểu cấu trúc dự án frontend (Vite, TypeScript) và thống nhất thông số kết nối với backend.
* Tiếp nhận kết quả nghiên cứu và khung kiến trúc 6 lớp của nhóm Thiết kế làm đầu vào cho giai đoạn cấu hình.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Họp nhóm cùng nhóm Thiết kế: thống nhất đề tài SpeakApp, phạm vi bài toán và các phần nằm ngoài phạm vi workshop; phân chia hai nhóm Thiết kế (kiến trúc, luồng xử lý, bảo mật, ước tính chi phí) và Triển khai (dựng hạ tầng, cấu hình dịch vụ trên AWS). Người 1 phụ trách backend, Người 2 phụ trách hạ tầng DevOps và tham gia lập trình giao diện web.<br>- Đọc tài liệu tổng quan workshop.<br>- Tạo IAM user cho thành viên (nguoi1-backend, nguoi2-devops), bật Console access và lưu thông tin đăng nhập an toàn. | 23/11/2026 | 23/11/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/)<br><https://000028.awsfcaj.com/2-createiamuser/> |
| 3 | - Tìm hiểu luồng xin phiên thoại (Voice Broker): kiểm tra hạn mức, assume IAM role qua STS với session policy, cấp credentials ngắn hạn cho trình duyệt.<br>- Tìm hiểu API Gateway kết hợp Lambda và Cognito Authorizer xác thực JWT.<br>- Tìm hiểu Amazon Bedrock với hai model Nova 2.5 Sonic - giọng nói và Nova 2.5 Sonic - phân tích lỗi. | 24/11/2026 | 24/11/2026 | <https://youtu.be/pZ2fgEFK3Vs?si=ImZ92teFNgyC4zHw><br><https://aws.amazon.com/bedrock/> |
| 4 | - Tìm hiểu S3 riêng tư kết hợp CloudFront dùng Origin Access Control (OAC) để lưu trữ web tĩnh.<br>- Tìm hiểu behavior, cache policy, origin request policy của CloudFront và cách xử lý ứng dụng SPA.<br>- Tìm hiểu AWS WAF: managed rule group và rate-based rule để giới hạn tần suất. | 25/11/2026 | 25/11/2026 | <https://youtu.be/_yunukwcAwc?si=md6Zht7O0iyq6Lb5><br><https://youtu.be/mPBjB6Ltl_Q?si=Jj7vX-17fbTpG3VP> |
| 5 | - Tìm hiểu SQS và Dead-letter queue (maxReceiveCount, visibility timeout).<br>- Tìm hiểu CloudWatch Alarm gửi thông báo qua SNS và AWS Budgets cảnh báo chi phí.<br>- Tìm hiểu cách viết IAM policy theo nguyên tắc quyền tối thiểu cho Lambda API và Lambda Worker. | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html><br><https://youtu.be/_a09nLVw6Sg?si=8HkGhk4rm1uEhVgf> |
| 6 | - Tìm hiểu cấu trúc dự án frontend: Vite, TypeScript, biến môi trường theo từng môi trường build.<br>- Phân tích các màn hình cần có: đăng nhập, chọn chủ đề, hội thoại giọng nói, lịch sử lỗi sai.<br>- Thống nhất với Người 1 các thông số kết nối cần có (Cognito User Pool, App Client, địa chỉ API) và lên kế hoạch chi tiết cho tuần 9.<br>- Tham gia buổi tổng hợp cùng nhóm Thiết kế để thống nhất khung kiến trúc 6 lớp và các ràng buộc kỹ thuật (HTTPS để mở micro, credentials STS kết hợp maxSeconds và heartbeat, tách hai bucket S3, giới hạn 20 phiên đồng thời); đây là đầu vào cho cấu hình ở tuần 9. | 27/11/2026 | 27/11/2026 | <https://vite.dev/guide/><br><https://youtu.be/pZ2fgEFK3Vs?si=ImZ92teFNgyC4zHw> |

### Kết quả đạt được tuần 8

* Chốt được đề tài SpeakApp, phạm vi bài toán và phân chia vai trò rõ ràng giữa nhóm Thiết kế và nhóm Triển khai.
* Tạo xong IAM user cho các thành viên.
* Nắm được kiến trúc serverless 6 lớp và luồng xin phiên thoại của Voice Broker.
* Hiểu cách dùng S3 kết hợp CloudFront (OAC), WAF, SQS kèm DLQ, CloudWatch Alarm kèm SNS và Budgets.
* Nắm được cấu trúc dự án frontend và danh sách thông số cần thống nhất với backend.
* Có kế hoạch cấu hình hạ tầng theo thứ tự phụ thuộc và đã thống nhất khung kiến trúc 6 lớp cùng nhóm Thiết kế, sẵn sàng nhận bản thiết kế chi tiết ở tuần 9.
