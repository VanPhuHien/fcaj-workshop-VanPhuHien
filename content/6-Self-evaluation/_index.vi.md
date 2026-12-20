---
title: "Tự đánh giá"
date: 2026-12-19
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong quá trình tham gia chương trình **First Cloud AI Journey (FCAJ) – AWS Workforce Bootcamp** từ ngày **05/10/2026** đến hết tuần 10 (tháng 12/2026), em đã có cơ hội hệ thống lại kiến thức về điện toán đám mây, thực hành trực tiếp trên AWS và áp dụng vào dự án workshop nhóm **SpeakApp** – ứng dụng luyện nói tiếng Anh với AI trên kiến trúc serverless.

Trong dự án, nhóm chia thành hai nhóm Thiết kế và Triển khai. Em thuộc nhóm Triển khai, phụ trách **hạ tầng DevOps** (S3, CloudFront, WAF, IAM Role, SQS, SNS, CloudWatch, Budgets) và tham gia **lập trình giao diện web** (Vite, TypeScript, tích hợp Cognito và API).

Thông qua việc viết worklog hằng tuần, thực hành các bài lab, tham dự sự kiện chuyên môn và phối hợp cùng nhóm, em dần hình thành phương pháp học tập và làm việc có kế hoạch hơn. Em không chỉ tập trung làm cho hệ thống chạy được mà còn chú ý đến phân quyền theo nguyên tắc quyền tối thiểu, bảo mật nhiều lớp, giám sát, cảnh báo và kiểm soát chi phí.

Để nhìn nhận khách quan quá trình tham gia chương trình, em xin tự đánh giá dựa trên các nội dung dưới đây.

### 1. Kiến thức và kỹ năng đạt được

#### 1.1 Kiến thức chuyên môn

* Nắm được nền tảng AWS: Cloud Computing, hạ tầng toàn cầu (Region, Availability Zone, Edge Location), AWS Shared Responsibility Model, các mô hình thanh toán và công cụ quản lý chi phí (AWS Budgets, Cost Allocation Tags).
* Hiểu kiến trúc mạng trên AWS: Amazon VPC, Public/Private Subnet, Route Table, Internet Gateway, NAT Gateway, Security Group, Network ACL, VPC Peering, VPC Endpoint và Hybrid DNS với Route 53 Resolver.
* Hiểu các dịch vụ tính toán và lưu trữ: Amazon EC2, AMI, EBS, Instance Store, Amazon S3 (Storage Class, Versioning, Lifecycle, Cross-Region Replication), Storage Gateway, Amazon FSx, AWS Backup và các chiến lược Disaster Recovery (RTO, RPO).
* Hiểu các dịch vụ bảo mật và danh tính: IAM (User, Group, Policy, Role, Permission Boundary, ABAC), Amazon Cognito (User Pool và Identity Pool), AWS Organizations, Identity Center, AWS KMS, AWS Security Hub, CloudTrail và Athena.
* Hiểu kiến trúc serverless 6 lớp của SpeakApp (biên và frontend, xác thực và API, AI giọng nói, xử lý bất đồng bộ, dữ liệu, giám sát) và luồng xin phiên thoại của Voice Broker.
* Hiểu vai trò của S3 riêng tư kết hợp CloudFront dùng Origin Access Control (OAC), AWS WAF (rate-based rule, IP reputation), SQS kèm Dead-letter queue, CloudWatch Alarm kèm SNS.
* Có kiến thức tổng quan về Amazon Bedrock và các model giọng nói được sử dụng trong SpeakApp.
* Nắm được tư duy CloudOps (build, break, heal), cách phát hành phần mềm an toàn, sự khác nhau giữa VPC Peering và Transit Gateway, cũng như khái niệm High Availability nâng cao thông qua sự kiện FCAJ x FPTU – Cloud Mastery.

#### 1.2 Kỹ năng thực hành

* Tạo và quản lý IAM User, IAM Group, IAM Policy tùy chỉnh bằng JSON, IAM Role cho EC2 và Lambda; cấu hình AWS CLI; dùng Instance Profile thay cho Access Key tĩnh.
* Xây dựng Custom VPC nhiều Availability Zone, cấu hình NAT Gateway, EC2 Instance Connect Endpoint, VPC Peering và Cross-Peer DNS.
* Sử dụng CloudFormation Template để khởi tạo hạ tầng bài lab; sử dụng Lambda và EventBridge để tự động Stop/Start EC2 theo lịch.
* Cấu hình AWS Backup (Backup Plan, Backup Vault, khôi phục thử nghiệm), S3 (Static Website Hosting, mã hóa SSE-KMS, Pre-signed URL), CloudFront và Cross-Region Replication.
* Cấu hình CloudTrail và phân tích log bằng Amazon Athena bằng câu lệnh SQL.
* Với SpeakApp, em đã cấu hình các hạng mục hạ tầng sau:
  * Bucket S3 Web UI riêng tư kèm CloudFront (HTTPS, OAC) và xử lý đường dẫn SPA (trả 403/404 về /index.html).
  * Bucket S3 Audio riêng tư có mã hóa, CORS và lifecycle xóa bản ghi âm sau 30 ngày.
  * Ba IAM Role theo nguyên tắc quyền tối thiểu, gồm role cho Lambda API, Lambda Worker và role Sonic cho Voice Broker.
  * SQS kèm DLQ (nhận tối đa 3 lần), SNS topic cảnh báo và AWS Budgets.
  * Hai Web ACL (CloudFront và API Gateway) với rule giới hạn tần suất, kết hợp 4 CloudWatch Alarm (DLQ, lỗi Lambda API, lỗi Lambda Worker, lỗi 5xx của API).
* Lập trình giao diện web SpeakApp: màn hình đăng nhập qua Cognito, lưu và gửi token JWT trong header Authorization, màn hình chọn chủ đề và phòng hội thoại giọng nói; build và triển khai bằng script deploy.ps1 kèm tạo invalidation cho CloudFront.
* Viết tài liệu bằng Hugo và Markdown, soạn worklog theo tuần, sắp xếp ảnh minh chứng cấu hình.
* Tham gia cuộc thi Take Ownership Build Challenge (90 phút với Kiro), qua đó luyện cách làm việc theo yêu cầu và giới hạn thời gian.

#### 1.3 Kỹ năng làm việc

* Chủ động đọc tài liệu chính thức của AWS và làm theo các lab trước khi áp dụng vào dự án.
* Triển khai hạ tầng theo đúng thứ tự phụ thuộc và đúng bản thiết kế đã được nhóm Thiết kế chốt.
* Phối hợp với thành viên phụ trách backend để thống nhất thông số kết nối (Cognito, địa chỉ API) và với nhóm Thiết kế để kiểm thử, tiếp nhận phản hồi, điều chỉnh giao diện và cấu hình.
* Rà soát chéo cùng nhóm Thiết kế về tên dịch vụ, số liệu chi phí và luồng hoạt động trước khi chốt báo cáo.
* Theo dõi chi phí: rà soát dự toán 76,50 USD/tháng của nhóm và điều chỉnh ngân sách lên 80 USD.
* Dọn dẹp tài nguyên sau mỗi bài lab và sau khi hoàn tất workshop để hạn chế chi phí phát sinh.

### 2. Bảng tự đánh giá

| STT | Tiêu chí                            | Nhận xét                                                                                                                      | Tốt | Khá | Trung bình |
| --- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --- | --- | ---------- |
| 1   | **Kiến thức và kỹ năng chuyên môn** | Nắm được các nhóm dịch vụ AWS chính và đã áp dụng vào hạ tầng SpeakApp; cần học thêm về HA, Auto Scaling và IaC               | ☐   | ✅   | ☐          |
| 2   | **Khả năng học hỏi**                | Tự đọc tài liệu, làm lab và áp dụng nhanh vào dự án thực tế                                                                    | ✅   | ☐   | ☐          |
| 3   | **Chủ động**                        | Chủ động lập kế hoạch cấu hình theo thứ tự phụ thuộc, tự xử lý sự cố bằng CloudWatch Logs; còn chờ bản thiết kế chốt mới làm phần phụ thuộc | ✅   | ☐   | ☐          |
| 4   | **Tinh thần trách nhiệm**           | Hoàn thành các hạng mục hạ tầng và giao diện đúng tiến độ, có kiểm chứng cảnh báo bằng email                                   | ✅   | ☐   | ☐          |
| 5   | **Kỷ luật**                         | Duy trì worklog theo tuần; giai đoạn đầu còn dồn việc cập nhật các mục tài liệu khác sang cuối kỳ                               | ☐   | ✅   | ☐          |
| 6   | **Tính cầu tiến**                   | Sẵn sàng tiếp nhận phản hồi từ nhóm Thiết kế và điều chỉnh giao diện, cấu hình                                                 | ✅   | ☐   | ☐          |
| 7   | **Giao tiếp**                       | Trao đổi rõ ràng với nhóm; cần trình bày ngắn gọn và tự tin hơn khi thuyết trình                                               | ☐   | ✅   | ☐          |
| 8   | **Hợp tác nhóm**                    | Phối hợp tốt giữa nhóm Thiết kế, backend và triển khai; rà soát chéo để đồng bộ nội dung                                       | ✅   | ☐   | ☐          |
| 9   | **Ứng xử chuyên nghiệp**            | Tôn trọng các thành viên và người hướng dẫn, trao đổi lịch sự                                                                  | ✅   | ☐   | ☐          |
| 10  | **Tư duy giải quyết vấn đề**        | Biết kiểm tra theo từng lớp (CloudFront, API, quyền IAM, log); cần rèn luyện thêm với sự cố phức tạp                            | ☐   | ✅   | ☐          |
| 11  | **Đóng góp vào dự án/tổ chức**      | Hoàn thiện phần hạ tầng DevOps và giao diện web của SpeakApp, đồng bộ chi phí và báo cáo cấu hình với nhóm                       | ✅   | ☐   | ☐          |
| 12  | **Tổng thể**                        | Hoàn thành phần việc được giao, tiến bộ rõ về kiến thức AWS và hoàn thiện đầy đủ báo cáo thực tập                              | ☐   | ✅   | ☐          |

### 3. Điểm mạnh

* **Khả năng học hỏi:** Em quen đọc tài liệu chính thức, làm lab từng bước rồi mới áp dụng vào dự án. Cách học này giúp em đi từ nền tảng (IAM, VPC, S3) đến bảo mật và serverless trong thời gian ngắn.
* **Tinh thần trách nhiệm:** Em hoàn thành các hạng mục được giao và kiểm chứng kết quả, ví dụ gửi thử thông báo SNS, kiểm tra alarm DLQ bằng email, dọn dẹp tài nguyên sau mỗi bài lab.
* **Tính chủ động:** Em tự lập kế hoạch cấu hình theo thứ tự phụ thuộc, theo dõi CloudWatch Logs khi có sự cố và đề xuất điều chỉnh ngân sách khi dự toán của nhóm thay đổi.
* **Làm việc nhóm:** Em phối hợp tốt với nhóm Thiết kế và thành viên backend, thống nhất thông số kết nối, tiếp nhận phản hồi sau kiểm thử và rà soát chéo để số liệu của hai nhóm khớp nhau.

### 4. Điểm cần cải thiện

* **Kiến thức Cloud và DevOps:** Em cần học thêm về High Availability, Auto Scaling, Load Balancer, Infrastructure as Code, CI/CD và centralized logging. Phần lớn cấu hình trong SpeakApp em thực hiện thủ công trên Console, chưa tự động hóa.
* **Kiểm thử:** Việc kiểm thử hiện chủ yếu là thử luồng chính bằng tay cùng nhóm Thiết kế. Em cần xây dựng bộ test case rõ ràng, có kết quả mong đợi và bằng chứng cho từng hạng mục.
* **Quản lý thời gian:** Khối lượng hạ tầng và giao diện dồn vào tuần 9 và tuần 10. Em cần ước lượng thời gian tốt hơn và dành thời gian riêng cho kiểm thử và hoàn thiện tài liệu.
* **Tiến độ cập nhật tài liệu:** Một số mục của báo cáo (đề xuất, blog, workshop) còn bị dồn sang cuối kỳ mới hoàn thiện. Em cần đưa việc cập nhật tài liệu vào kế hoạch từng tuần thay vì để cuối kỳ.
* **Giao tiếp và trình bày:** Em cần trình bày ngắn gọn, tập trung vào ý chính và chủ động báo sớm khi gặp khó khăn, kèm log và các bước đã kiểm tra.
* **Bảo mật thông tin:** Em cần giữ thói quen che AWS Account ID, Access Key, thông tin đăng nhập trong ảnh minh chứng và ưu tiên dùng IAM Role thay cho Access Key dài hạn.

### 5. Kế hoạch cải thiện

* Học Infrastructure as Code (CloudFormation, AWS CDK) để tự động hóa các cấu hình đã làm thủ công trong SpeakApp.
* Tìm hiểu CI/CD để thay script deploy.ps1 bằng quy trình triển khai tự động.
* Nghiên cứu sâu hơn về bảo mật trên AWS, trong đó có Secrets Manager và Systems Manager Parameter Store.
* Tìm hiểu High Availability, Auto Scaling và các kiến trúc có khả năng mở rộng.
* Xây dựng bộ test case cho giao diện web và luồng xử lý của SpeakApp, kèm bằng chứng kiểm thử.
* Duy trì thói quen ghi worklog và cập nhật tài liệu dự án đều đặn ngay từ đầu trong các dự án tiếp theo.
* Luyện kỹ năng thuyết trình và chủ động phản hồi sớm khi gặp khó khăn.

### 6. Kết luận tự đánh giá

Em đánh giá bản thân đã tiến bộ rõ rệt về kiến thức AWS, kỹ năng triển khai hạ tầng và tư duy vận hành hệ thống. Từ những bước đầu tạo tài khoản, cấu hình MFA và khởi chạy EC2, em đã hoàn thành phần hạ tầng DevOps và giao diện web cho một ứng dụng serverless có xác thực, phân quyền, giám sát và kiểm soát chi phí.

Qua dự án, em hiểu rằng một hệ thống chạy được chưa đồng nghĩa với việc đã sẵn sàng vận hành thật. Hệ thống còn cần bảo mật nhiều lớp, giám sát, cảnh báo, kiểm thử, quản lý chi phí và quy trình triển khai rõ ràng.

Chương trình **First Cloud AI Journey – AWS Workforce Bootcamp** đã giúp em kết nối kiến thức lý thuyết với thực hành thực tế và làm việc cùng nhóm. Em sẽ tiếp tục bổ sung kiến thức về Infrastructure as Code, CI/CD, bảo mật Cloud và kiểm thử, đồng thời cải thiện kỹ năng giao tiếp để phát triển thêm trong lĩnh vực Cloud.
