---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Phối hợp nhóm Thiết kế tiếp nhận bản thiết kế chi tiết (luồng xử lý 13 bước, cấu trúc DynamoDB/S3, bảo mật nhiều lớp) làm cơ sở dựng hạ tầng.
* Lập trình giao diện web (FE) cho SpeakApp: đăng nhập, chọn chủ đề, hội thoại giọng nói và gửi bản ghi chữ.
* Sau khi nhận bàn giao, cấu hình hạ tầng theo thiết kế: S3 (Web UI và Audio), CloudFront, IAM Role, SQS kèm DLQ và cảnh báo CloudWatch.
* Triển khai giao diện web và bàn giao cho nhóm Thiết kế kiểm thử trải nghiệm người dùng ở tuần 10.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lập trình FE: dựng khung dự án, cấu hình routing, bố cục chung và cách đọc biến môi trường cho Cognito và API.<br>- Theo dõi nhóm Thiết kế hoàn thiện luồng xử lý 13 bước và cấu trúc lưu trữ DynamoDB/S3; chỉ làm trước các hạng mục nền tảng không phụ thuộc thiết kế chi tiết.<br>- Bật quyền xem thông tin Billing cho IAM user; tạo SNS topic speakapp-alerts, đăng ký email cho hai thành viên và gửi thông báo thử.<br>- Tạo ngân sách speakapp-monthly-budget cảnh báo chi phí qua email. | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 3 | - Nhận bản thiết kế bàn giao từ nhóm Thiết kế (luồng 13 bước, cấu trúc 4 bảng DynamoDB và hai bucket S3, bảo mật nhiều lớp gồm CloudFront HTTPS với OAC, hai Web ACL, quyền tối thiểu cho Lambda); đối chiếu để cấu hình đúng theo thiết kế.<br>- Lập trình FE: màn hình đăng nhập qua Cognito, lưu và gửi token JWT trong header Authorization khi gọi /api/\*.<br>- Tạo bucket S3 Web UI (chặn truy cập công khai, mã hóa SSE-S3) và tải trang index.html thử.<br>- Tạo CloudFront distribution speakapp-webui với OAC, bật WAF, đặt Default root object là index.html và trang lỗi 403/404 trả về /index.html. | 01/12/2026 | 01/12/2026 | <https://letrananhduc-fcj-workshop-template.netlify.app/vi/5-workshop/5.3-frontend-edge> |
| 4 | - Lập trình FE: màn hình chọn chủ đề hội thoại (gọi API danh sách chủ đề) và giao diện phòng hội thoại giọng nói.<br>- Tạo bucket S3 Audio riêng tư, cấu hình CORS cho phép PUT/GET từ tên miền CloudFront và lifecycle xóa bản ghi âm sau 30 ngày.<br>- Tạo IAM role cho Lambda API và Lambda Worker (quyền tối thiểu). | 02/12/2026 | 02/12/2026 | <https://000057.awsfcaj.com/><br><https://000022.awsfcaj.com/4-createroleforlambda/> |
| 5 | - Lập trình FE: xử lý luồng âm thanh hai chiều với model Nova 2.5 Sonic, đếm ngược theo maxSeconds, gửi heartbeat và gửi bản ghi chữ sau buổi nói.<br>- Tạo role Sonic cho Voice Broker (trust policy chỉ cho Lambda API assume); cập nhật policy của Lambda API.<br>- Tạo SQS queue speakapp-tasks và DLQ speakapp-tasks-dlq (nhận tối đa 3 lần), gửi và nhận message thử. | 03/12/2026 | 03/12/2026 | <https://youtu.be/asMebNbyISQ?si=A6P6rgGnXDGCxb3H><br><https://000044.awsfcaj.com/><br><https://000048.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-managing-a-queue.html> |
| 6 | - Tạo alarm CloudWatch speakapp-dlq-has-messages gửi SNS; kiểm thử bằng message giả và nhận email cảnh báo.<br>- Thêm origin API Gateway (origin path /prod) và behavior /api/\* vào CloudFront với CachingDisabled và AllViewerExceptHostHeader; kiểm thử bằng curl nhận mã 401 khi chưa có token.<br>- Hoàn thiện FE, tạo file .env.production, tạo CloudFront Function speakapp-spa-rewrite gắn vào behavior mặc định, build (npm ci, npm run build), cấu hình AWS CLI và chạy script deploy.ps1 để đồng bộ file lên S3 và tạo invalidation cho CloudFront.<br>- Bàn giao giao diện đã triển khai cho nhóm Thiết kế kiểm thử ở tuần 10; giải đáp vướng mắc về luồng VoiceSessions, cách tính secondsUsed qua heartbeat và cảnh báo ngân sách. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html><br><https://docs.aws.amazon.com/sns/latest/dg/sns-publishing.html><br><https://000057.awsfcaj.com/vi/7-cloudfront/> |

### Kết quả đạt được tuần 9

* Tiếp nhận bản thiết kế chi tiết từ nhóm Thiết kế và cấu hình hạ tầng đúng theo thiết kế đã chốt.
* Hoàn thành các màn hình chính của giao diện web: đăng nhập, chọn chủ đề, phòng hội thoại giọng nói.
* Tạo xong kênh cảnh báo SNS và ngân sách chi phí ban đầu, đã kiểm thử nhận email.
* Triển khai bucket Web UI riêng tư, truy cập qua CloudFront (HTTPS, OAC) và xử lý được đường dẫn SPA.
* Tạo bucket Audio riêng tư có mã hóa, CORS và lifecycle 30 ngày.
* Tạo xong 3 IAM role theo nguyên tắc quyền tối thiểu.
* Tạo xong SQS kèm DLQ và alarm DLQ đã được kiểm chứng bằng email.
* Kết nối CloudFront đến API Gateway qua /api/\* và triển khai giao diện web lên S3, CloudFront, sẵn sàng cho nhóm Thiết kế kiểm thử.
