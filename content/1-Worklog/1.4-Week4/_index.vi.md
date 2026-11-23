---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Tìm hiểu kiến trúc, cấu hình, khả năng mở rộng và các mô hình thanh toán của Amazon EC2.
* Nắm được vai trò của các dịch vụ lưu trữ AWS, đặc biệt là Amazon EBS, Instance Store, Amazon EFS, Amazon FSx và Amazon S3.
* Thực hành triển khai và quản lý dịch vụ sao lưu, khôi phục dữ liệu bằng AWS Backup.
* Thực hành tạo và cấu hình S3 Bucket, tải dữ liệu, lưu trữ website tĩnh và quản lý quyền truy cập.
* Tìm hiểu cách sử dụng Amazon CloudFront để phân phối nội dung từ S3 và kiểm tra cơ chế caching.
* Thực hành quản lý phiên bản đối tượng, di chuyển dữ liệu và sao chép liên vùng trên Amazon S3.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về dịch vụ máy chủ ảo Amazon EC2 và hạ tầng Compute trên AWS.<br>- Phân biệt các dòng EC2 Instance Types dựa trên vi xử lý Intel, AMD và ARM Graviton; tìm hiểu cách lựa chọn cấu hình nhằm tối ưu chi phí.<br>- Nghiên cứu kiến trúc EC2, bao gồm Hardware Node, Placement Options, Hypervisor (PV, HVM, KVM/Nitro) và Availability Zone.<br>- Tìm hiểu cấu trúc Amazon Machine Image (AMI), Golden Image, cơ chế sao lưu Snapshot (Full và Incremental), cũng như phương thức đăng nhập SSH trên Linux và RDP trên Windows.<br>- So sánh Amazon EBS và Instance Store về đặc điểm lưu trữ, hiệu năng và tính lâu bền dữ liệu.<br>- Tìm hiểu EC2 User Data, EC2 Instance Metadata, EC2 Auto Scaling và các mô hình thanh toán EC2.<br>- Tìm hiểu thêm Amazon Lightsail, Amazon EFS, Amazon FSx và AWS Application Migration Service (MGN). | 26/10/2026 | 26/10/2026 | <https://youtu.be/e7XeKdOVq40?si=vAf_OCwdKYVA4BNU><br><https://youtu.be/hKr_TfGP7NY?si=nrL7QLlqPxfx1EIi><br><https://youtu.be/hFVYG8WqfU0?si=I1YopPwNeohAGXEB> |
| 3 | - Triển khai tự động hóa hạ tầng AWS Backup bằng tệp mẫu AWS CloudFormation: tạo Stack, cấu hình Backup Plan, thiết lập Lambda và nhận email xác nhận.<br>- Cấu hình Backup Plan và Backup Vault trong AWS Backup, bao gồm tần suất sao lưu, thời gian lưu giữ (Retention period), mã hóa kho và gán thẻ tài nguyên.<br>- Thực hiện quy trình khôi phục thử nghiệm dữ liệu (Test Restore): lựa chọn recovery point, theo dõi tác vụ, kiểm tra log qua CloudWatch Logs và xác nhận email thông báo.<br>- Dọn dẹp tài nguyên phòng thực hành: SNS subscriptions, recovery points, backup plan, CloudWatch log groups và S3 bucket. | 27/10/2026 | 27/10/2026 | <https://000013.awsfcaj.com/> |
| 4 | - Thực hành tạo mới Amazon S3 Bucket trên AWS Management Console, thiết lập Block Public Access, bật Versioning và Server-side Encryption.<br>- Tải các tệp dữ liệu mẫu lên S3 Bucket theo nội dung Module 03-Lab57.<br>- Kích hoạt Static Website Hosting trong tab Properties và cấu hình tệp `index.html` làm trang chủ.<br>- Thực hành quản lý Block Public Access trong tab Permissions và cấu hình quyền truy cập công khai cho các đối tượng S3 thông qua Object Ownership/ACLs.<br>- Kiểm tra website du lịch mẫu “First Cloud Journey” thông qua Bucket Endpoint URL và sử dụng DevTools (F12) để kiểm tra các yêu cầu HTTP. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html><br><https://000057.awsfcaj.com/> |
| 5 | - Thực hành bật Block All Public Access cho S3 Bucket và kiểm tra việc truy cập tệp bị từ chối khi không có quyền phù hợp.<br>- Cấu hình Amazon CloudFront Distribution kết nối với S3 Bucket.<br>- Thiết lập S3 làm Origin, cấu hình Viewer Protocol Policy cho HTTP/HTTPS và các tùy chọn Caching.<br>- Truy cập website thông qua CloudFront Domain Name; sử dụng DevTools (F12) để phân tích HTTP response headers và kiểm tra trạng thái Cache hit/miss. | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html><br><https://000057.awsfcaj.com/> |
| 6 | - Thực hành quản lý Bucket Versioning: tải đè một đối tượng nhiều lần, kiểm tra danh sách phiên bản (Show Versions) và tìm hiểu Delete Marker khi xóa đối tượng.<br>- Thực hành di chuyển đối tượng (Move Objects) giữa các S3 Buckets, tạo bucket đích và lựa chọn Storage Class phù hợp.<br>- Cấu hình Cross-Region Replication (CRR): tạo hai bucket ở hai AWS Region khác nhau, thiết lập Replication Rule và kiểm tra khả năng tự động đồng bộ đối tượng.<br>- Dọn dẹp tài nguyên thực hành S3: xóa dữ liệu, xóa các S3 Buckets và cấu hình/thông báo liên quan để tránh phát sinh chi phí ngoài ý muốn.<br>- Tổng hợp kiến thức đã học và hoàn thiện báo cáo Worklog Tuần 4. | 30/10/2026 | 30/10/2026 | <https://000057.awsfcaj.com/> |

### Kết quả đạt được tuần 4

* Nắm được tổng quan về Amazon EC2 và các thành phần quan trọng trong hạ tầng Compute của AWS.
* Phân biệt được các dòng EC2 Instance Types sử dụng bộ xử lý Intel, AMD và ARM Graviton; hiểu các yếu tố cần cân nhắc khi lựa chọn instance để tối ưu chi phí.
* Hiểu các khái niệm về AMI, Snapshot, Placement Options, Hypervisor, Availability Zone, EC2 User Data và EC2 Instance Metadata.
* Phân biệt được Amazon EBS và Instance Store về cách thức lưu trữ, hiệu năng và đặc tính tồn tại của dữ liệu; đồng thời tìm hiểu các dịch vụ Amazon EFS, Amazon FSx, Lightsail và AWS MGN.
* Hiểu nguyên lý hoạt động của EC2 Auto Scaling và các mô hình thanh toán On-Demand, Reserved Instances, Savings Plans và Spot Instances.
* Thực hành triển khai AWS Backup bằng CloudFormation; cấu hình Backup Plan, Backup Vault và thực hiện khôi phục thử nghiệm dữ liệu.
* Biết cách theo dõi trạng thái tác vụ khôi phục, kiểm tra log trên CloudWatch Logs và xác nhận thông báo qua email.
* Thực hành tạo và cấu hình S3 Bucket, tải đối tượng, bật Versioning, thiết lập mã hóa và quản lý quyền truy cập công khai.
* Triển khai thử nghiệm website tĩnh trên Amazon S3 và kiểm tra hoạt động thông qua Bucket Endpoint URL.
* Cấu hình Amazon CloudFront phân phối nội dung từ S3; biết cách kiểm tra HTTP response headers và trạng thái cache bằng DevTools.
* Thực hành quản lý các phiên bản đối tượng, Delete Marker, di chuyển đối tượng giữa các bucket và cấu hình Cross-Region Replication.
* Tổng hợp được kiến thức về Compute, Backup, Object Storage và Content Delivery trên AWS thông qua các nội dung học tập và thực hành trong tuần.

