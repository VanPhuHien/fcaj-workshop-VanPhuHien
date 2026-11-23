---
title: "Worklog Tuần 7"
date: 2026-11-10
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Nâng cao kỹ năng quản trị danh tính và phân quyền truy cập trên AWS IAM, bao gồm IAM User, IAM Group, IAM Policy, IAM Role và AWS CLI.
* Tìm hiểu và thực hành mã hóa dữ liệu bằng AWS Key Management Service (KMS), quản lý quyền sử dụng khóa và tự động xoay vòng khóa.
* Thực hành bảo vệ dữ liệu lưu trữ trên Amazon S3 bằng cơ chế Server-side Encryption với AWS KMS và chia sẻ dữ liệu an toàn thông qua Pre-signed URL.
* Tìm hiểu cách ghi nhận, lưu trữ và phân tích hoạt động hệ thống bằng AWS CloudTrail và Amazon Athena.
* Thực hành cấu hình Trust Relationship cho IAM Role với các điều kiện giới hạn địa chỉ IP nguồn và thời gian giả định vai trò.
* Tìm hiểu cách gán IAM Role (Instance Profile) cho EC2 để truy cập CloudWatch và S3 mà không cần lưu Access Key tĩnh.
* Đánh giá hệ thống giám sát, mã hóa và phân quyền; thực hiện Cleanup các tài nguyên đã tạo để đảm bảo an toàn chi phí.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Quản trị phân quyền nâng cao với AWS IAM: Tạo IAM Group (LabGroup), IAM User, gán chính sách (AmazonEC2FullAccess) và cấu hình quy tắc mật khẩu (bắt buộc đổi mật khẩu khi đăng nhập lần đầu).<br>- Thực hành tạo chính sách bảo mật tùy chỉnh bằng JSON Editor và khởi tạo IAM Role cho dịch vụ AWS (AWS Service / EC2 Trusted Entity).<br>- Khởi tạo Access Key ID & Secret Access Key cho người dùng IAM, cấu hình AWS CLI qua lệnh aws configure và thực thi kiểm thử truy cập tài nguyên AWS từ máy cục bộ. | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html><br><https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html> |
| 3 | - Nghiên cứu cơ chế mã hóa dữ liệu nâng cao với AWS Key Management Service (KMS): Khởi tạo khóa đối xứng (Symmetric Key - LabKey), phân quyền Key Administrators và Key Usage Permissions.<br>- Cấu hình quản lý vòng đời khóa với tính năng tự động xoay vòng khóa (Key Rotation).<br>- Thực hành tạo S3 Bucket kích hoạt mã hóa phía máy chủ (Server-side Encryption) sử dụng khóa quản lý AWS KMS.<br>- Thực hành chia sẻ dữ liệu đã mã hóa an toàn trên Amazon S3 bằng đường dẫn truy cập có thời hạn (Pre-signed URL). | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html><br><https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html><br><https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html> |
| 4 | - Giám sát và ghi nhật ký hoạt động hệ thống với AWS CloudTrail: Khởi tạo CloudTrail (Management Events & Data Events), lưu trữ nhật ký an toàn tại S3 Bucket và bật mã hóa nhật ký bằng khóa AWS KMS.<br>- Nghiên cứu và thực hành phân tích log với Amazon Athena: Tạo cơ sở dữ liệu và định nghĩa bảng bằng DDL SQL dựa trên dữ liệu lưu trữ S3.<br>- Thực thi các truy vấn SQL (SELECT, điều kiện lọc) trên Amazon Athena để phân tích ELB logs và CloudTrail logs trực tiếp từ S3. | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html><br><https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| 5 | - Nghiên cứu tính năng chuyển đổi vai trò (Switch Role) nâng cao trong IAM: Tạo IAM Role cấp quyền quản trị (AdministratorAccess) hoặc chính sách tùy chỉnh.<br>- Cấu hình Trust Relationship với các điều kiện bảo mật nâng cao: Giới hạn địa chỉ IP nguồn (Source IP Condition) và giới hạn khung thời gian giả định vai trò (DateLessThan/DateGreaterThan Condition).<br>- Thực hành kiểm thử Switch Role trên AWS Console, xác minh cơ chế từ chối truy cập (Access Denied) khi thao tác ngoài dải IP hoặc ngoài khung giờ cho phép.<br>- Gán IAM Role (Instance Profile) cho máy chủ EC2 (CloudWatch-Role / S3 Access Role) để tương tác an toàn với CloudWatch và S3 mà không cần lưu Access Key tĩnh. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html><br><https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html> |
| 6 | - Đánh giá tổng thể hệ thống giám sát, mã hóa dữ liệu và cơ chế phân quyền bảo mật trên AWS.<br>- Thực hành quy trình dọn dẹp (Cleanup) triệt để các tài nguyên đã khởi tạo: Lập lịch xóa khóa KMS (Schedule Key Deletion), vô hiệu hóa và xóa CloudTrail, làm trống và xóa các S3 Buckets, dọn dẹp IAM Users/Groups/Roles/Policies, xóa các phiên bản EC2 và cơ sở dữ liệu RDS để đảm bảo an toàn chi phí.<br>- Tổng hợp kiến thức và hoàn thiện báo cáo worklog tuần 7. | 20/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html><br><https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trail.html><br><https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html> |

### Kết quả đạt được tuần 7

* Thực hành quản trị phân quyền AWS IAM thông qua việc tạo IAM User, IAM Group (LabGroup), gán chính sách AmazonEC2FullAccess và thiết lập quy tắc mật khẩu bảo mật.
* Biết cách tạo IAM Policy tùy chỉnh bằng JSON Editor, khởi tạo IAM Role cho dịch vụ AWS và tạo Access Key ID, Secret Access Key cho IAM User.
* Cấu hình AWS CLI bằng lệnh aws configure và kiểm thử khả năng truy cập tài nguyên AWS từ máy cục bộ.
* Nắm được các bước quản lý khóa mã hóa trên AWS KMS: tạo Symmetric Key (LabKey), phân quyền Key Administrators, Key Usage Permissions và cấu hình Key Rotation.
* Thực hành cấu hình Server-side Encryption cho S3 Bucket bằng AWS KMS và chia sẻ đối tượng đã mã hóa thông qua Pre-signed URL có thời hạn.
* Hiểu cách AWS CloudTrail ghi nhận Management Events và Data Events, lưu trữ log trên S3 Bucket và mã hóa nhật ký bằng AWS KMS.
* Thực hành sử dụng Amazon Athena để tạo database, định nghĩa bảng bằng DDL SQL và truy vấn ELB logs, CloudTrail logs được lưu trữ trên S3.
* Nâng cao kỹ năng cấu hình IAM Role với Trust Relationship, điều kiện giới hạn Source IP và thời gian giả định vai trò; kiểm thử Switch Role và cơ chế Access Denied.
* Biết cách gán Instance Profile cho EC2 để truy cập CloudWatch và S3 an toàn mà không cần lưu trữ Access Key tĩnh trên máy chủ.
* Đánh giá hệ thống giám sát, mã hóa và phân quyền; thực hiện Cleanup các tài nguyên AWS đã tạo trong tuần nhằm hạn chế chi phí phát sinh.
