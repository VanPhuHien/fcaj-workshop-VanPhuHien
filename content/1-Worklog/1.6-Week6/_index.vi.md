---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Tìm hiểu AWS Shared Responsibility Model, triết lý "Security is Job Zero" và các dịch vụ bảo mật nền tảng của AWS.
* Nghiên cứu cách quản lý danh tính, người dùng, nhóm và quyền truy cập bằng AWS IAM.
* Tìm hiểu các dịch vụ AWS Organizations, AWS Identity Center, Amazon Cognito, AWS KMS và AWS Security Hub.
* Thực hành cấu hình IAM User, IAM Group, IAM Policy, IAM Role, Permission Boundary và chính sách ABAC.
* Thực hành xây dựng hạ tầng mạng VPC, triển khai EC2, quản lý tài nguyên và tích hợp thông báo qua Slack.
* Tìm hiểu cách tự động hóa việc vận hành EC2 bằng AWS Lambda và Amazon EventBridge.
* Kiểm tra, dọn dẹp tài nguyên AWS đã tạo và hoàn thiện báo cáo Worklog tuần 6.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS Shared Responsibility Model, triết lý "Security is Job Zero" và các dịch vụ bảo mật nền tảng (IAM, Cognito, KMS, Organizations, Identity Center, Security Hub).<br>- Nghiên cứu chi tiết AWS IAM: phân biệt Root Account với IAM User/Group, cấu trúc IAM Policy (JSON), IAM Role (Assume Role), Instance Profile và các best practices.<br>- Tìm hiểu Amazon Cognito: phân biệt User Pool (quản lý danh tính, xác thực) và Identity Pool (phân quyền truy cập tài nguyên AWS cho người dùng).<br>- Thực hành tạo IAM User, IAM Group, cấu hình chính sách quyền hạn (Permissions Policies) và thiết lập quy tắc mật khẩu bảo mật.<br>- Thực hành tạo IAM Policy tùy chỉnh bằng JSON Editor cấp quyền cho EC2 và CloudWatch Logs. | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html><br><https://docs.aws.amazon.com/cognito/> |
| 3 | - Tìm hiểu AWS Organizations: mô hình đa tài khoản (Management Account, Organizational Units - OU, Member Accounts), Consolidated Billing và Service Control Policies (SCP).<br>- Tìm hiểu AWS Identity Center (AWS SSO): quản lý định danh tập trung, tích hợp Active Directory, tạo Permission Sets và gán quyền đa tài khoản.<br>- Thực hành tạo IAM Role cho EC2/Lambda, thực hành chuyển đổi vai trò (Switch Role) trên AWS Management Console và cấu hình Permission Boundary.<br>- Thực hành xây dựng chính sách kiểm soát truy cập dựa trên thẻ (Tag-based Access Control - ABAC), thử nghiệm khởi chạy EC2 với thẻ bắt buộc và xử lý lỗi Access Denied. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html><br><https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html> |
| 4 | - Tìm hiểu AWS Key Management Service (KMS): Customer Managed Key (CMK), Data Key, cơ chế mã hóa phong bì (Envelope Encryption) và tiêu chuẩn FIPS 140-2 Level 2.<br>- Nghiên cứu AWS Security Hub: tự động kiểm tra tuân thủ cấu hình bảo mật theo tiêu chuẩn ngành (PCI DSS, AWS Foundational Security Best Practices).<br>- Thực hành kích hoạt AWS Security Hub, tích hợp với AWS Config để ghi lại cấu hình tài nguyên và theo dõi, khắc phục các sự cố bảo mật (findings).<br>- Thực hành kiểm tra hạn ngạch dịch vụ người dùng (IAM User Limits) thông qua AWS Service Quotas. | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html><br><https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html><br><https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html> |
| 5 | - Thực hành khởi tạo VPC, cấu hình các Subnet đa AZ, Internet Gateway và Route Table.<br>- Tạo Security Group (TAO-Security-Group) cấu hình Inbound Rules mở các cổng HTTP (80), HTTPS (443) và SSH (22).<br>- Khởi chạy máy chủ EC2, gán Elastic IP tĩnh và quản lý gắn thẻ (Tagging) hàng loạt bằng AWS Tag Editor và AWS CLI. Tạo Resource Group gom nhóm tài nguyên.<br>- Thực hành thiết lập Incoming Webhooks trên Slack để tích hợp nhận thông báo từ hệ thống.<br>- Tạo IAM Role cho Lambda, viết các hàm Python trên AWS Lambda để tự động dừng (Stop) và khởi động (Start) máy chủ EC2, lập lịch chạy tự động bằng Amazon EventBridge Rules. | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html><br><https://docs.aws.amazon.com/lambda/latest/dg/welcome.html><br><https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> |
| 6 | - Kiểm tra tổng thể các chính sách bảo mật, đánh giá điểm tuân thủ (Compliance Score) trên bảng điều khiển AWS Security Hub.<br>- Thực hành quy trình dọn dẹp (Cleanup) toàn bộ tài nguyên đã tạo trong tuần (hàm Lambda, EventBridge Rules, EC2 instances, VPC, Security Groups, IAM Users, Groups, Roles, Policies, Resource Groups) để đảm bảo an toàn chi phí.<br>- Tổng hợp kiến thức bảo mật AWS và hoàn thiện báo cáo worklog tuần 6. | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html><br><https://docs.aws.amazon.com/> |

### Kết quả đạt được tuần 6

* Nắm được AWS Shared Responsibility Model, triết lý "Security is Job Zero" và vai trò của các dịch vụ bảo mật nền tảng trong AWS.
* Hiểu cách quản lý danh tính và quyền truy cập bằng IAM; phân biệt Root Account, IAM User, IAM Group, IAM Policy, IAM Role và Instance Profile.
* Tìm hiểu Amazon Cognito và phân biệt được chức năng của User Pool và Identity Pool.
* Thực hành tạo IAM User, IAM Group, IAM Policy tùy chỉnh bằng JSON Editor và cấu hình các chính sách quyền hạn.
* Nắm được mô hình đa tài khoản của AWS Organizations, Consolidated Billing, SCP và cách quản lý quyền tập trung bằng AWS Identity Center.
* Thực hành IAM Role, Switch Role, Permission Boundary và chính sách ABAC; thử nghiệm điều kiện gắn thẻ tài nguyên và xử lý lỗi Access Denied.
* Hiểu các khái niệm KMS gồm Customer Managed Key, Data Key và Envelope Encryption; tìm hiểu AWS Security Hub và các tiêu chuẩn tuân thủ bảo mật.
* Thực hành kích hoạt Security Hub, tích hợp AWS Config, theo dõi findings và kiểm tra hạn ngạch IAM User thông qua AWS Service Quotas.
* Thực hành triển khai VPC với Subnet đa AZ, Internet Gateway, Route Table và Security Group; khởi chạy EC2, gán Elastic IP và quản lý tài nguyên bằng Tag Editor, AWS CLI và Resource Groups.
* Thiết lập Incoming Webhooks trên Slack và xây dựng các hàm AWS Lambda bằng Python để tự động Stop/Start EC2 theo lịch EventBridge.
* Kiểm tra Compliance Score trên AWS Security Hub và thực hiện Cleanup các tài nguyên đã tạo trong tuần nhằm hạn chế chi phí phát sinh.
