---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

* Tìm hiểu và thực hành quản lý danh tính, người dùng, nhóm và Access Key bằng AWS IAM.
* Nắm được cách sử dụng AWS Support và các công cụ lập ngân sách, theo dõi chi phí.
* Tìm hiểu kiến trúc mạng trên AWS với Amazon VPC, Subnet, Route Table và các thành phần kết nối mạng.
* Phân biệt các cơ chế bảo mật mạng và các phương án kết nối giữa VPC, mạng nội bộ và Internet.
* Thực hành xây dựng Custom VPC, triển khai Public/Private Subnets và kết nối SSH giữa các EC2 Instances.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành tạo User Group dành cho quản trị viên và gán quyền `AdministratorAccess`.<br>- Tạo IAM User và thêm vào nhóm đã tạo.<br>- Cấu hình mật khẩu, yêu cầu đổi mật khẩu ở lần đăng nhập đầu tiên; tạo Access Key và Secret Access Key phục vụ thao tác qua CLI/SDK.<br>- Thực hành vô hiệu hóa (Deactivate) và xóa (Delete) Access Key an toàn.<br>- Tìm hiểu cách xử lý sự cố xác thực tài khoản và lỗi phương thức thanh toán; thực hành gửi yêu cầu kích hoạt.<br>- Tạo Support Case và trải nghiệm kênh hỗ trợ Chat trực tiếp. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| 3 | - Thiết lập Cost Budget theo tháng/quý và cấu hình cảnh báo email khi chi phí đạt 80% ngân sách.<br>- Tìm hiểu Reservation Instances (RI) / Savings Plans Budget để theo dõi utilization và coverage.<br>- Thực hành dọn dẹp, xóa các Budgets không còn cần thiết.<br>- Tìm hiểu bốn gói AWS Support: Basic, Developer, Business và Enterprise.<br>- Phân biệt các loại Support Request: Account & Billing, Service Limit Increase và Technical Support.<br>- Tìm hiểu quy trình thay đổi gói Support trong AWS Support Console. | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html><br><https://aws.amazon.com/premiumsupport/plans/> |
| 4 | - Tìm hiểu Amazon VPC và mô hình mạng ảo trên AWS Cloud.<br>- Nghiên cứu dải địa chỉ CIDR từ `/16` đến `/28` và cách VPC hoạt động trên nhiều Availability Zones.<br>- Phân biệt Public Subnet và Private Subnet; tìm hiểu năm địa chỉ IP AWS giữ lại trong mỗi subnet.<br>- Tìm hiểu Route Table, Local Route, Elastic Network Interface, Private IP, Public IP và Elastic IP.<br>- Nghiên cứu vai trò của Internet Gateway, NAT Gateway/NAT Instance và VPC Endpoints. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |
| 5 | - Tìm hiểu Security Group và Network ACL (NACL), so sánh cơ chế Stateful/Stateless, phạm vi áp dụng và quy tắc lọc lưu lượng.<br>- Tìm hiểu VPC Flow Logs để ghi nhận lưu lượng IP và xuất log sang CloudWatch Logs hoặc S3.<br>- Nghiên cứu VPC Peering và AWS Transit Gateway trong kết nối nhiều VPC.<br>- Tìm hiểu các giải pháp kết nối Hybrid Network: Site-to-Site VPN, Client VPN và Direct Connect.<br>- Tìm hiểu Elastic Load Balancing gồm ALB, NLB, CLB và Gateway Load Balancer. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html><br><https://docs.aws.amazon.com/elasticloadbalancing/> |
| 6 | - Tạo Custom VPC với dải IP `10.10.0.0/16` và quan sát VPC Resource Map.<br>- Tạo bốn Subnets gồm hai Public Subnets và hai Private Subnets trên hai Availability Zones `us-east-1a` và `us-east-1b`.<br>- Bật Auto-assign Public IPv4 Address cho Public Subnets.<br>- Tạo Internet Gateway, gắn vào VPC và cấu hình Route Table công khai với route `0.0.0.0/0` trỏ đến IGW.<br>- Tạo Public Security Group và Private Security Group với các quy tắc SSH/ICMP phù hợp.<br>- Khởi chạy một Public EC2 có Public IP và một Private EC2 chỉ có Private IP.<br>- Kết nối SSH từ máy cục bộ đến Public EC2, sau đó SSH nối chuyến vào Private EC2.<br>- Kiểm tra kết nối Internet từ Public EC2 và kết nối đến Private EC2; xác nhận Private EC2 chưa truy cập Internet do chưa có NAT Gateway.<br>- Tổng hợp và hoàn thiện báo cáo Worklog tuần 2. | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/working-with-vpcs.html><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/> |

### Kết quả đạt được tuần 2

* Thực hành tạo IAM User Group, gán quyền quản trị và tạo IAM User thuộc nhóm.
* Biết cách cấu hình mật khẩu người dùng, tạo Access Key và quản lý vòng đời Access Key bằng cách vô hiệu hóa hoặc xóa khi không còn sử dụng.
* Làm quen với quy trình tạo Support Case và các loại yêu cầu hỗ trợ của AWS.
* Biết cách thiết lập Cost Budget, cấu hình cảnh báo email và tìm hiểu ngân sách theo dõi Reservation Instances/Savings Plans.
* Nắm được các thành phần cơ bản của Amazon VPC như CIDR Block, Availability Zone, Public/Private Subnet, Route Table, ENI và các loại địa chỉ IP.
* Hiểu vai trò của Internet Gateway, NAT Gateway/NAT Instance và VPC Endpoints trong kết nối mạng.
* Phân biệt Security Group với Network ACL, đồng thời tìm hiểu VPC Flow Logs, VPC Peering, Transit Gateway, các giải pháp Hybrid Network và Elastic Load Balancing.
* Thực hành tạo Custom VPC `10.10.0.0/16`, chia bốn Subnets trên hai Availability Zones và cấu hình Internet Gateway cùng Route Table cho Public Subnets.
* Triển khai Public EC2 và Private EC2 với Security Groups tương ứng.
* Kết nối SSH từ máy cục bộ đến Public EC2 và thực hành SSH nối chuyến từ Public EC2 vào Private EC2.
* Kiểm tra kết nối mạng giữa các máy chủ và xác nhận Private EC2 chưa thể truy cập Internet khi chưa cấu hình NAT Gateway.
