---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Hỗ trợ nhóm Thiết kế kiểm thử giao diện web như người dùng thật, tiếp nhận phản hồi và tinh chỉnh giao diện, cấu hình.
* Hoàn thiện lớp bảo mật và giám sát theo thiết kế: WAF (CloudFront và API Gateway), CloudWatch Alarm.
* Hoàn thiện báo cáo cấu hình trên Hugo, rà soát chéo cùng nhóm Thiết kế về tên dịch vụ, số liệu chi phí và luồng hoạt động.
* Rà soát chi phí theo dự toán chốt của nhóm (76,50 USD/tháng) và dọn dẹp tài nguyên.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Hỗ trợ nhóm Thiết kế kiểm thử luồng chính trên giao diện web đã triển khai (HTTPS, đăng ký/đăng nhập Cognito, danh sách chủ đề, quyền micro, hội thoại giọng nói); theo dõi CloudWatch Logs để xử lý kịp thời khi có sự cố.<br>- Phối hợp Người 1: nhận thông số Cognito và địa chỉ API, kiểm tra các API đi qua CloudFront. | 07/12/2026 | 07/12/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/) |
| 3 | - Tiếp nhận phản hồi từ các kịch bản biên của nhóm Thiết kế (bộ đếm maxSeconds, giới hạn 1 phiên mỗi người dùng, bản ghi chữ, lưu bản ghi âm, lịch sử lỗi sai).<br>- Chỉnh sửa giao diện web theo kết quả kiểm tra; build lại và triển khai lại bằng script deploy.ps1, tạo invalidation cho CloudFront. | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html> |
| 4 | - Sau khi nhóm Thiết kế hoàn tất kiểm thử trên giao diện, hoàn thiện lớp bảo mật và giám sát theo thiết kế.<br>- Thêm rule giới hạn tần suất rate-limit-voice-sessions vào Web ACL của CloudFront (20 request mỗi 5 phút cho mỗi IP, trả mã 429).<br>- Tạo Web ACL speakapp-api-waf cho API Gateway (IP reputation list và rate limit) và gắn vào stage prod.<br>- Tạo các alarm speakapp-api-errors, speakapp-worker-errors, speakapp-api-5xx gửi SNS. | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html><br><https://docs.aws.amazon.com/waf/latest/developerguide/waf-rules.html><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html> |
| 5 | - Tổng hợp báo cáo cấu hình phần DevOps, chuyển sang Hugo markdown và sắp xếp ảnh minh chứng vào thư mục static/images.<br>- Rà soát dự toán chốt của nhóm Thiết kế (76,50 USD/tháng, trong đó Bedrock chiếm phần lớn). | 10/12/2026 | 10/12/2026 | <https://calculator.aws/#/estimate?id=77dce1f3537fc0b300520069348b2ce48b5f00ff> |
| 6 | - Phối hợp nhóm Thiết kế rà soát chéo: đối chiếu tên dịch vụ, số liệu chi phí và luồng hoạt động giữa Proposal, Workshop Overview và báo cáo cấu hình.<br>- Kiểm thử toàn hệ thống cùng nhóm: đăng nhập, xin phiên thoại, hội thoại, lưu bản ghi chữ và lịch sử lỗi.<br>- Dọn dẹp tài nguyên theo thứ tự phụ thuộc: alarm, CloudFront (distribution, function, OAC), WAF, S3, SQS, SNS và Budgets, IAM roles, access key; chụp ảnh minh chứng từng bước.<br>- Rà soát báo cáo, đối chiếu ảnh minh chứng và hoàn thiện worklog. | 11/12/2026 | 11/12/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/) |

### Kết quả đạt được tuần 10

* Hỗ trợ nhóm Thiết kế kiểm thử thành công luồng chính (đăng nhập, hội thoại giọng nói, giới hạn phiên, lịch sử lỗi sai) trên giao diện đã triển khai; tinh chỉnh và triển khai lại theo phản hồi.
* Hoàn thiện bảo mật và giám sát theo thiết kế: hai Web ACL (giới hạn tần suất trả mã 429) và 4 alarm (DLQ, lỗi Lambda API, lỗi Lambda Worker, lỗi 5xx của API).
* Hoàn thiện báo cáo cấu hình DevOps trên Hugo kèm ảnh minh chứng và đồng bộ số liệu với nhóm Thiết kế.
* Rà soát chi phí theo dự toán chốt (76,50 USD/tháng) và thực hiện quy trình dọn dẹp tài nguyên.
