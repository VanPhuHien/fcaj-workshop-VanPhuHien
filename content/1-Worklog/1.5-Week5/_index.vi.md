---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Tìm hiểu chuyên sâu các tính năng của Amazon S3, cách quản lý vòng đời dữ liệu và kiểm soát quyền truy cập.
* Nắm được các giải pháp Hybrid Storage và di chuyển dữ liệu giữa môi trường tại chỗ (On-premises) với AWS.
* Thực hành sử dụng AWS Storage Gateway để kết nối hệ thống tệp tại chỗ với Amazon S3.
* Tìm hiểu và thực hành quy trình di chuyển máy ảo lên AWS bằng VM Import/Export.
* Tìm hiểu, triển khai và quản lý hệ thống tệp doanh nghiệp với Amazon FSx.
* Nghiên cứu các chiến lược Disaster Recovery và thực hành sao lưu, khôi phục dữ liệu bằng AWS Backup.
* Thực hành các tính năng S3 nâng cao và phân phối nội dung qua Amazon CloudFront.
* Tổng hợp kiến thức và hoàn thiện báo cáo Worklog Tuần 5.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan dịch vụ Amazon S3 và các Storage Classes: Standard, Standard-IA, Intelligent-Tiering, One Zone-IA và Glacier.<br>- Nghiên cứu Lifecycle Management, S3 Access Points và VPC Endpoints.<br>- Tìm hiểu các tính năng S3 gồm Static Website Hosting, CORS, Versioning, S3 Glacier và Object Lock.<br>- Thực hành tạo S3 Bucket bằng AWS CloudFormation và AWS Management Console; cấu hình Block Public Access và Bucket Policy.<br>- Bật Static Website Hosting, cấu hình Public Object Access và kiểm thử hoạt động của website. | 02/11/2026 | 02/11/2026 | <https://aws.amazon.com/s3/><br><https://youtu.be/_yunukwcAwc?si=i0N6NIpBbncAbjYb><br><https://youtu.be/mPBjB6Ltl_Q?si=cKWfRrzVGIO7Ctcc><br><https://000013.awsfcaj.com/> |
| 3 | - Tìm hiểu các giải pháp Hybrid Storage và chuyển dữ liệu thuộc AWS Snow Family: Snowball, Snowball Edge và Snowmobile.<br>- Tìm hiểu AWS Storage Gateway cùng ba hình thức triển khai: File Gateway (S3 qua NFS/SMB), Volume Gateway (Block iSCSI) và Tape Gateway (VTL).<br>- Thực hành khởi tạo AWS Storage Gateway trên máy chủ EC2 host và cấu hình CloudWatch monitoring.<br>- Tạo File Share kết nối với S3 Bucket và mount File Share lên máy trạm Windows tại chỗ (On-premises) thông qua giao thức SMB. | 03/11/2026 | 03/11/2026 | <https://youtu.be/YXn8Q_Hpsu4?si=y0CswVL0uGjAPUvO><br><https://000024.awsfcaj.com/> |
| 4 | - Nghiên cứu giải pháp di chuyển máy ảo (VM Migration) và công cụ AWS VM Import/Export.<br>- Thực hành cài đặt máy ảo Ubuntu trên VMware Workstation Pro.<br>- Xuất máy ảo từ môi trường cục bộ thành định dạng OVA/OVF và tải lên Amazon S3 Bucket.<br>- Thiết lập IAM Role, JSON config và sử dụng AWS CloudShell để thực thi lệnh import máy ảo thành Amazon Machine Image (AMI).<br>- Khởi chạy máy chủ EC2 từ AMI đã import, kết nối qua EC2 Instance Connect và thực hành export EC2 instance trở lại thành máy ảo. | 04/11/2026 | 04/11/2026 | <https://youtu.be/bsbQQZ3wDzY?si=NM4ndTRZ0_Ju22BD><br><https://000014.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-connect.html> |
| 5 | - Nghiên cứu hệ thống tệp lưu trữ doanh nghiệp Amazon FSx, bao gồm FSx for Windows File Server (SSD/HDD, Multi-AZ) và FSx for Lustre.<br>- Thực hành khởi tạo Amazon FSx for Windows File Server, tích hợp Microsoft Active Directory và quản lý các File Share.<br>- Kiểm tra, đánh giá hiệu năng ổ đĩa bằng DiskSpd; theo dõi thông số qua Task Manager và CloudWatch Alarms.<br>- Bật và cấu hình Data Deduplication, Volume Shadow Copies (VSS), quản lý SMB sessions/open files và Storage Quotas trên Windows Server.<br>- Thực hành điều chỉnh Throughput và mở rộng Capacity cho hệ thống tệp Amazon FSx for Lustre. | 05/11/2026 | 05/11/2026 | <https://000025.awsfcaj.com/><br><https://youtu.be/I62tZyFpBB8?si=Mfln3AbTqgvP92Ig><br><https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html> |
| 6 | - Nghiên cứu chiến lược Disaster Recovery, các chỉ số RTO, RPO và các mô hình Backup & Restore, Pilot Light, Active/Active.<br>- Thực hành cấu hình AWS Backup Plan, Backup Vault, gán tài nguyên bằng Tags và thiết lập cảnh báo thông qua Amazon SNS.<br>- Thực hiện kiểm thử khôi phục dữ liệu (Test Restore) và xác minh kết quả qua CloudWatch Logs.<br>- Thực hành các tính năng S3 nâng cao: Versioning (Delete Marker, Restore), Cross-Region Replication (CRR) và S3 Batch Operations.<br>- Cấu hình phân phối nội dung S3 qua Amazon CloudFront Distribution và thiết lập chứng chỉ SSL/TLS.<br>- Dọn dẹp toàn bộ tài nguyên đã tạo trong tuần, gồm S3 buckets, EC2, Storage Gateway, FSx, CloudFormation stacks, SNS topics và CloudWatch logs để tránh phát sinh chi phí.<br>- Tổng hợp kiến thức và hoàn thiện báo cáo Worklog Tuần 5. | 06/11/2026 | 06/11/2026 | <https://000057.awsfcaj.com/><br><https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html> |

### Kết quả đạt được tuần 5

* Nắm được các lớp lưu trữ của Amazon S3 và hiểu mục đích sử dụng của từng Storage Class trong các nhu cầu lưu trữ khác nhau.
* Hiểu cách quản lý vòng đời dữ liệu bằng Lifecycle Management, kiểm soát truy cập thông qua Bucket Policy, S3 Access Points và VPC Endpoints.
* Thực hành tạo S3 Bucket bằng CloudFormation và AWS Management Console; cấu hình Block Public Access, Bucket Policy và Static Website Hosting.
* Tìm hiểu các giải pháp Hybrid Storage và vai trò của AWS Snow Family trong việc chuyển dữ liệu với quy mô lớn.
* Phân biệt được ba hình thức triển khai của AWS Storage Gateway: File Gateway, Volume Gateway và Tape Gateway.
* Thực hành triển khai Storage Gateway trên EC2, cấu hình giám sát CloudWatch, tạo File Share kết nối S3 và mount chia sẻ tệp qua SMB trên Windows.
* Nắm được quy trình cơ bản để chuyển máy ảo từ môi trường VMware lên AWS bằng VM Import/Export, tạo AMI và khởi chạy EC2 từ AMI đã import.
* Thực hành triển khai Amazon FSx for Windows File Server, tích hợp Active Directory và quản lý File Share.
* Tìm hiểu các công cụ và tính năng quản lý hệ thống tệp như DiskSpd, Data Deduplication, Volume Shadow Copies, SMB sessions, Open Files và Storage Quotas.
* Thực hành điều chỉnh Throughput và Capacity cho Amazon FSx for Lustre.
* Hiểu các khái niệm RTO, RPO và những chiến lược Disaster Recovery gồm Backup & Restore, Pilot Light và Active/Active.
* Thực hành AWS Backup Plan, Backup Vault, gán tài nguyên bằng Tags, cấu hình cảnh báo SNS và kiểm thử khôi phục dữ liệu.
* Thực hành các tính năng S3 nâng cao gồm Versioning, Delete Marker, Restore, Cross-Region Replication và S3 Batch Operations.
* Cấu hình Amazon CloudFront phân phối nội dung từ S3 và tìm hiểu việc thiết lập chứng chỉ SSL/TLS.
* Hoàn thành việc dọn dẹp các tài nguyên thực hành trên AWS nhằm hạn chế chi phí phát sinh ngoài dự kiến.

