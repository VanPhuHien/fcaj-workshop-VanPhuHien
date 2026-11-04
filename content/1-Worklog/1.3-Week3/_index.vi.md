---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Triển khai NAT Gateway và giải pháp EC2 Instance Connect Endpoint (EICE) để quản lý kết nối an toàn cho máy chủ ở Private Subnet.
* Tìm hiểu và xây dựng kiến trúc Hybrid DNS kết hợp giữa On-Premises và Amazon Route 53 Resolver với AWS Managed Microsoft Active Directory.
* Nghiên cứu tính chất, cơ chế hoạt động và giới hạn của VPC Peering Connection trong mô hình mạng AWS.
* Thực hành thiết lập VPC Peering, định tuyến giữa hai VPC riêng biệt và cấu hình tính năng Cross-Peer DNS resolution.
* Thực hành sử dụng CloudFormation Template để tự động hóa khởi tạo hạ tầng bài lab và thực hiện dọn dẹp tài nguyên sau khi kết thúc.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cách cấp phát Elastic IP (EIP) và tạo NAT Gateway trong Public Subnet.<br>- Cấu hình Route Table cho Private Subnet trỏ đến NAT Gateway để máy chủ bên trong kết nối outbound ra Internet an toàn.<br>- Tìm hiểu giải pháp EC2 Instance Connect Endpoint (EICE) giúp kết nối SSH/RDP vào máy chủ Private không cần Public IP hay Bastion Host.<br>- Cấu hình Security Group cho EICE và kết nối thử nghiệm thành công tới máy chủ EC2 trong Private Subnet. | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-using-eice.html> |
| 3 | - Nghiên cứu tổng quan về kiến trúc Hybrid DNS giữa On-Premises và Amazon Route 53 Resolver.<br>- Tạo Key Pair để lấy mật khẩu administrator kết nối Remote Desktop vào máy chủ Windows.<br>- Khởi tạo hạ tầng mạng, Remote Desktop Gateway (RDGW) và AWS Managed Microsoft Active Directory bằng CloudFormation Template.<br>- Kết nối Remote Desktop vào RDGW Windows Host. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-routing-explanation.html><br><https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_getting_started.html> |
| 4 | - Tìm hiểu vai trò của Outbound Endpoint, Inbound Endpoint và Route 53 Resolver Rules trong mô hình Hybrid DNS.<br>- Tạo Route 53 Outbound Endpoint trên 2 Availability Zones và cấu hình Resolver Rule (Forwarding) để chuyển tiếp truy vấn tên miền về AWS Managed AD.<br>- Tạo Route 53 Inbound Endpoint cho phép hệ thống On-Premises gửi truy vấn phân giải các hosted zone trên Route 53.<br>- Đăng nhập RDGW Host, kiểm tra kết quả phân giải DNS (nslookup) và thử nghiệm kết nối ping tới tên miền On-Premises giả lập.<br>- Xóa dọn dẹp các tài nguyên bài Lab Hybrid DNS (Inbound/Outbound Endpoints, Resolver Rules, AWS Managed AD và CloudFormation Stack). | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-getting-started.html> |
| 5 | - Nghiên cứu khái niệm VPC Peering Connection, tính chất kết nối trực tiếp riêng tư và giới hạn không bắc cầu (non-transitive).<br>- Sử dụng CloudFormation Stacks khởi tạo 2 VPC riêng biệt gồm My VPC và HG VPC đảm bảo không trùng lặp dải IP.<br>- Tạo Security Group và khởi chạy 2 máy chủ EC2 Instance trên 2 VPC, kiểm tra kết nối SSH qua MobaXterm và khả năng ping Internet.<br>- Cấu hình Network ACL trên HG VPC để siết chặt bảo mật, chỉ cho phép dải IP của My VPC kết nối. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html> |
| 6 | - Khởi tạo kết nối VPC Peering từ My VPC đến HG VPC và chấp nhận yêu cầu kết nối.<br>- Cấu hình bảng định tuyến (Route Tables) ở cả 2 VPC trỏ CIDR của VPC đối phương đi qua Peering Connection target.<br>- Bật tính năng Cross-Peer DNS resolution ở cả hai chiều để chuyển đổi truy vấn Public DNS thành Private IP chạy qua mạng nội bộ AWS.<br>- Kiểm tra kết nối ping qua Private IP và kiểm tra phân giải tên miền giữa 2 EC2 Instance ở 2 VPC.<br>- Dọn dẹp toàn bộ tài nguyên bài Lab VPC Peering (Terminate EC2, xóa Peering Connection, Security Groups và CloudFormation Stacks).<br>- Tổng hợp báo cáo Worklog Tuần 3. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html> |

### Kết quả đạt được tuần 3

* Cấp phát thành công Elastic IP và thiết lập NAT Gateway để cho phép EC2 trong Private Subnet truy cập outbound Internet an toàn.
* Thử nghiệm giải pháp EC2 Instance Connect Endpoint (EICE), hỗ trợ truy cập SSH/RDP vào Private EC2 trực tiếp mà không cần Public IP hay Bastion Host.
* Hiểu rõ mô hình Hybrid DNS và cơ chế hoạt động của Amazon Route 53 Resolver với Inbound/Outbound Endpoints và Resolver Rules.
* Triển khai CloudFormation Template để khởi tạo tự động hạ tầng mạng, RDGW Host và AWS Managed Microsoft Active Directory.
* Kiểm tra phân giải tên miền thành công bằng `nslookup` và thử nghiệm ping giả lập giữa AWS và môi trường On-Premises.
* Nắm vững nguyên lý hoạt động của VPC Peering Connection, bao gồm tính riêng tư, hiệu năng cao và giới hạn không bắc cầu (non-transitive routing).
* Tạo kết nối VPC Peering giữa hai VPC khác nhau, cấu hình Route Table hai chiều và áp dụng Network ACL để siết chặt truy cập theo dải IP.
* Kích hoạt thành công tính năng Cross-Peer DNS resolution, cho phép phân giải tên miền thành Private IP nội bộ qua Peering Connection.
* Thành thạo quy trình tự động hóa bằng CloudFormation và dọn dẹp sạch sẽ toàn bộ tài nguyên bài lab sau khi thực hành xong để tránh phát sinh chi phí.