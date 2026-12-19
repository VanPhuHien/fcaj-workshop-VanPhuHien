---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-12-19
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### 1. Cảm nhận chung

Chương trình **First Cloud AI Journey – AWS Workforce Bootcamp** mang đến cho em cơ hội tiếp cận AWS qua các hoạt động thực hành và áp dụng kiến thức vào một sản phẩm cụ thể là dự án workshop **SpeakApp**.

Việc kết hợp worklog, bài blog, sự kiện chuyên môn, hoạt động nhóm và dự án cuối kỳ giúp em hiểu các dịch vụ AWS và phát triển các khả năng sau:

* Tự đọc tài liệu kỹ thuật và làm theo lab.
* Ghi lại quá trình học tập bằng worklog hằng tuần.
* Giải quyết vấn đề kỹ thuật khi triển khai.
* Làm việc và phối hợp theo nhóm.
* Trình bày kết quả rõ ràng.
* Nhìn lại công việc đã làm và nhận ra hạn chế của bản thân.

Điều em đánh giá cao là chương trình khuyến khích học viên chủ động học và tự giải quyết vấn đề. Thay vì chỉ học lý thuyết, em được làm việc trực tiếp với IAM, VPC, EC2, S3, CloudFront, AWS WAF, SQS, SNS, CloudWatch, AWS Budgets, Amazon Cognito và Amazon Bedrock. Khi triển khai SpeakApp, em kiểm tra được những phần đã hoàn thành và thấy rõ những phần còn phải cải thiện.

### 2. Những điều em hài lòng

#### 2.1 Nội dung có tính thực tiễn

Các tuần đầu đi từ nền tảng (tài khoản AWS, IAM, VPC, EC2, S3) đến bảo mật, sao lưu và serverless. Nhờ vậy em hiểu cách nhiều dịch vụ phối hợp trong một hệ thống, thay vì chỉ học từng dịch vụ riêng lẻ. Khi vào dự án SpeakApp, em dùng lại chính những kiến thức đó để cấu hình S3 riêng tư kết hợp CloudFront, các IAM Role theo quyền tối thiểu, SQS kèm DLQ và CloudWatch Alarm.

#### 2.2 Các buổi chia sẻ chuyên môn

Em đã tham dự ba sự kiện:

* **Buildathon Kickoff: Code the Future with CMC Global** (26/09/2026): giới thiệu AWS Cloud, Generative AI, AI Agent và định hướng nghề nghiệp trong Cloud & AI.
* **Kiro Crew và Take Ownership Build Challenge** (05/12/2026): em tham gia thi đấu trong 90 phút với Kiro, qua đó biết cách làm việc theo yêu cầu cụ thể và giới hạn thời gian.
* **FCAJ x FPTU – Cloud Mastery** (12/12/2026): bốn phần trình bày về CloudOps, gồm phát hành phần mềm an toàn, tư duy build–break–heal, VPC Peering và Transit Gateway, và High Availability nâng cao.

Các sự kiện này cho em thêm góc nhìn về cách công nghệ được dùng trong môi trường chuyên nghiệp.

#### 2.3 Hoạt động dự án nhóm

Nhóm chia thành nhóm Thiết kế và nhóm Triển khai nên trách nhiệm của từng người khá rõ. Qua dự án, em học được cách:

* Nhận phần việc và theo dõi tiến độ.
* Thống nhất thông số kỹ thuật với thành viên backend và nhóm Thiết kế.
* Tiếp nhận phản hồi sau kiểm thử và điều chỉnh giao diện, cấu hình.
* Rà soát chéo tên dịch vụ, số liệu chi phí và luồng hoạt động trước khi chốt.
* Ghép các phần việc riêng thành một sản phẩm chung.

#### 2.4 Worklog và bài blog

Yêu cầu viết worklog giúp em có thói quen ghi lại quá trình học thay vì chỉ chú ý đến kết quả. Worklog giúp em theo dõi tiến độ từng tuần, ghi lại công việc đã xong, nhận ra vấn đề đang gặp và lập kế hoạch cho tuần sau.

Phần blog cho em luyện cách giải thích kiến thức kỹ thuật có cấu trúc. Bài của em về xây dựng chatbot có ngữ cảnh với Amazon Bedrock Knowledge Bases giúp em hệ thống lại RAG và những khó khăn khi tự xây. Em cũng học thêm từ các bài của các bạn cùng nhóm về thiết kế single-table với DynamoDB, pipeline đối soát dữ liệu tự phục hồi cho hệ thống serverless và AWS Continuum.

#### 2.5 Dự án workshop cuối kỳ

Dự án workshop cho em cơ hội gom kiến thức thành một hệ thống hoàn chỉnh, từ hạ tầng đến giao diện. Khi viết tài liệu, em chú ý hơn đến thứ tự các bước, ảnh minh chứng, kết quả mong đợi và cách kiểm tra sau mỗi bước.

### 3. Những khó khăn em gặp phải

#### 3.1 Khối lượng kiến thức lớn

Chương trình có nhiều nội dung về AWS, bảo mật, serverless và AI, trong khi thời gian học, triển khai, kiểm thử và hoàn thiện báo cáo có hạn. Một số chủ đề em muốn tìm hiểu sâu hơn là High Availability, Auto Scaling, Infrastructure as Code, CI/CD, quản lý secret và giám sát tập trung.

#### 3.2 Xử lý lỗi triển khai

Có những lỗi chỉ xuất hiện khi các dịch vụ chạy cùng nhau. Em thường phải kiểm tra lần lượt nhiều lớp:

CloudFront → API Gateway → Lambda → IAM Role → SQS/DLQ → CloudWatch Logs

Việc tìm nguyên nhân gốc đôi khi mất nhiều thời gian vì lỗi có thể đến từ cấu hình, quyền truy cập hoặc kết nối giữa các dịch vụ.

#### 3.3 Thu thập bằng chứng kỹ thuật

Em cần chụp ảnh cấu hình và kết quả kiểm thử cho từng hạng mục, đồng thời che AWS Account ID và thông tin nhạy cảm. Có lúc em chỉ nhớ chụp ảnh sau khi đã cấu hình xong, nên phải làm lại hoặc thiếu ảnh trước và sau. Lần sau em sẽ xác định trước cần thu thập bằng chứng nào và lưu ngay sau mỗi bước.

#### 3.4 Chi phí và hạn mức dịch vụ

Chi phí cloud cần được theo dõi trong cả quá trình thực hành. Tài nguyên không còn dùng vẫn có thể tiếp tục phát sinh chi phí nếu không dọn dẹp. Em cần theo dõi AWS Budgets, trạng thái EC2, dữ liệu trên S3, lưu lượng mạng và hạn mức của các dịch vụ AI, đồng thời dọn dẹp tài nguyên sau mỗi bài lab.

#### 3.5 Quản lý thời gian

Khối lượng công việc dồn vào tuần 9 và tuần 10, khi cần hoàn thiện hạ tầng, giao diện và tài liệu cùng lúc. Em cần chia việc đều hơn và dành thời gian riêng cho kiểm thử và cập nhật báo cáo.

### 4. Đề xuất cho chương trình

#### 4.1 Cung cấp lộ trình theo trình độ

Học viên có nền tảng khác nhau, nên chương trình có thể chia lộ trình, ví dụ AWS cơ bản cho người chưa có kinh nghiệm Cloud, DevOps cho người đến từ mảng phát triển phần mềm hoặc AI, và nội dung nâng cao cho người đã có chứng chỉ hoặc kinh nghiệm.

#### 4.2 Tổ chức thêm workshop thực hành

Em mong có thêm các buổi thực hành về:

* Infrastructure as Code (CloudFormation, CDK, Terraform).
* CI/CD.
* AWS Secrets Manager và Systems Manager Parameter Store.
* Amazon CloudWatch và giám sát tập trung.
* Bảo mật cloud.
* Kiến trúc serverless với Lambda và API Gateway.
* Đánh giá chất lượng RAG.

#### 4.3 Có mốc kiểm tra tiến độ với các admin

Nếu có các mốc ngắn giữa kỳ để trình bày tiến độ và nhận góp ý từ các admin thì nhóm sẽ phát hiện sớm hơn các vấn đề về thiết kế, chi phí và kiểm thử, thay vì dồn đến cuối kỳ.

#### 4.4 Tăng cơ hội trình bày và thảo luận

Chương trình có thể tổ chức các buổi để học viên:

* Trình bày tiến độ dự án.
* Chia sẻ những lỗi đã gặp và cách xử lý.
* Nhận phản hồi từ các admin.
* Học cách làm của các nhóm khác.
* Luyện thuyết trình kỹ thuật.

#### 4.5 Mở rộng học tập đồng đẳng

Học viên có thế mạnh khác nhau (AWS, DevOps, backend, frontend, AI) có thể được ghép nhóm để hỗ trợ nhau. Cách chia nhóm Thiết kế và Triển khai trong dự án của em đã cho thấy cách này hiệu quả, và nó cũng giúp học viên luyện giao tiếp và làm việc nhóm.

### 5. Điều em đánh giá cao nhất

Điều có giá trị nhất là em được làm một dự án thực tế từ đầu đến cuối và quan sát cách các thành phần phối hợp với nhau:

Học dịch vụ nền tảng → Thiết kế kiến trúc → Cấu hình hạ tầng → Phân quyền IAM → Triển khai giao diện → Giám sát và cảnh báo → Kiểm soát chi phí → Viết tài liệu

Môi trường học cũng khuyến khích đặt câu hỏi và tự nghiên cứu, nên em tự tin hơn khi làm việc với những công nghệ chưa quen.

### 6. Em có giới thiệu chương trình không?

Em sẵn sàng giới thiệu chương trình cho những bạn quan tâm đến:

* Điện toán đám mây.
* Trí tuệ nhân tạo.
* DevOps.
* Phát triển phần mềm.
* Triển khai ứng dụng trên AWS.

Chương trình giúp rút ngắn khoảng cách giữa kiến thức ở trường và kỹ năng thực hành trong ngành, đồng thời cho người học cơ hội hoàn thành một dự án thực tế cùng nhóm.

### 7. Mong muốn trong tương lai

Em mong chương trình tiếp tục kết hợp các chủ đề Cloud và AI, và bổ sung thêm nội dung về:

* Bảo mật cloud.
* CI/CD.
* Serverless.
* Observability.
* Infrastructure as Code.
* Quản lý secret.
* AI Agent và đánh giá RAG.
* FinOps và tối ưu chi phí.

Nếu có cơ hội, em muốn tiếp tục tham gia các hoạt động, workshop và sự kiện cộng đồng của FCAJ để củng cố kiến thức và chia sẻ lại cho các học viên sau.

### 8. Lời cảm ơn

Em xin cảm ơn ban tổ chức, team admin và các bạn trong nhóm đã hỗ trợ em trong suốt chương trình. Những kiến thức và trải nghiệm có được là nền tảng để em tiếp tục phát triển theo hướng Cloud và AI.

Chương trình giúp em chủ động học tập hơn, làm việc có kế hoạch, phối hợp với nhóm, trình bày thông tin kỹ thuật và tiếp nhận phản hồi để cải thiện. Em trân trọng cơ hội được tham gia **First Cloud AI Journey – AWS Workforce Bootcamp** và hy vọng chương trình tiếp tục phát triển để nhiều bạn sinh viên hơn có cơ hội học tập thực tế.
