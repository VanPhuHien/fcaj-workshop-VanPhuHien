---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “FCAJ x FPTU – Cloud Mastery”

**Thời gian:** ngày 12/12/2026, 09:15  
**Địa điểm:** Bitexco Financial Tower, tầng 26, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh  
**Vai trò trong sự kiện:** Người tham dự  

Sự kiện do AWS Study Group (First Cloud Journey) phối hợp cùng Trường Đại học FPT tổ chức, gồm **bốn phần trình bày** xoay quanh chủ đề **CloudOps**. Bốn phần nối với nhau thành một mạch: làm sao **build, ship, phá thử (break), tự chữa lành (heal), kết nối mạng và giữ cho hệ thống AWS luôn sống** ở quy mô một tổ chức lớn (ví dụ xuyên suốt là một ngân hàng với hàng trăm team).

| # | Chủ đề | Diễn giả |
|---|--------|----------|
| 1 | From secure code to safe release – *CloudOps: Enterprise in Action* | Duy Khánh (NAB) |
| 2 | Build, Break, Heal – *Beyond Traditional CloudOps on AWS* | Phúc Khang (FCAJ Member) |
| 3 | VPC Peering & Transit Gateway – *Connecting the Sky* | Duy Khiêm (DevSecOps Engineer, STYL Solutions) và Lê Lực (Cloud Native Engineer, LPC Corporation) |
| 4 | Multi-AZ trên giấy vẫn sập – *High Availability nâng cao trên AWS* | Đỗ Hoàng Hiếu (LPC Co., Ltd) |

### Mục Đích Của Sự Kiện

- Giải thích CloudOps là gì và 6 mảng vận hành mà mọi team trên một nền tảng chung phải tuân theo
- Cách phát hành phần mềm an toàn: quét bảo mật sớm, deploy từ từ, tách **deploy** khỏi **release**
- Giới thiệu tư duy “Build – Break – Heal”: self-service platform, chaos testing và self-healing
- So sánh **VPC Peering** và **Transit Gateway** khi cần kết nối nhiều account và VPC
- Cho thấy vì sao “hai AZ trên sơ đồ” chưa chắc là high availability, và cách chứng minh điều đó

---

### Nội Dung Nổi Bật

#### Phần 1 – From secure code to safe release (CloudOps: Enterprise in Action)

Phần này mở đầu bằng câu hỏi *“Hàng trăm team vận hành cloud an toàn ở quy mô lớn bằng cách nào?”* cùng một tình huống lúc 5 giờ chiều thứ Sáu, trong đó **một bản cập nhật có thể hỏng ở ba chỗ**:

1. Một thư viện có lỗ hổng lọt vào bản build (không có bước quét) → **Build?**
2. Phiên bản mới đến tay 100% người dùng cùng lúc, không có đường quay lại → **Deploy?**
3. Một tính năng lỗi không tắt được, muốn tắt phải build và deploy lại toàn bộ → **Release?**

Phiên được chia thành **bốn chặng**: A) Cloud Ops – 6 mảng vận hành, B) Build an toàn với Snyk, C) Deploy an toàn (Rolling, Blue/green, Canary), D) Release an toàn với LaunchDarkly.

![Bốn chặng, chín quiz](/images/4-EventParticipated/4.3-Event3/s1-four-stages.jpg)

**A. Sáu mảng của Cloud Ops** – CloudOps là *vận hành cloud liên tục, tự động và trong tầm kiểm soát*. Ở quy mô doanh nghiệp, nhiều team dùng chung một nền tảng nên mọi team phải theo cùng quy tắc và công cụ.

| Mảng | Ý nghĩa | Ví dụ trên AWS |
|------|---------|----------------|
| Provisioning | Tạo và cấp phát hạ tầng bằng code | Terraform dựng cùng một VPC, database và cluster (VPC, RDS, EKS) cho mọi team trong vài phút |
| Security | Bảo vệ hạ tầng, ứng dụng và dữ liệu | IAM role least-privilege, secret không nằm trong code (Secrets Manager), GuardDuty cảnh báo truy cập bất thường |
| Governance | Chính sách, phân quyền và tuân thủ | SCP chặn region không được duyệt; AWS Config đánh dấu tài nguyên thiếu owner tag |
| Cost management | Theo dõi ai chi bao nhiêu và tối ưu | Cost Explorer chia hóa đơn theo owner tag; Budgets cảnh báo team khi chạm 80% |
| Monitoring | Quan sát hệ thống qua metrics, logs, alerts | CloudWatch alarm kích hoạt khi lỗi 5xx vượt 1% trong 5 phút |
| Incident response | Phát hiện, xử lý sự cố và rút kinh nghiệm | On-call được gọi, làm theo runbook (rollback / tắt flag), sau đó viết blameless postmortem |

![Sáu mảng trên AWS](/images/4-EventParticipated/4.3-Event3/s1-six-areas-on-aws.jpg)

**B. Build an toàn với Snyk** – Snyk quét **bốn thứ trước khi ship**:

- **Code** (SAST): lỗi trong code mình viết, ví dụ SQL injection
- **Dependencies**: lỗ hổng đã biết (CVE) trong thư viện mã nguồn mở
- **Container**: base image và OS package trong Docker image
- **IaC**: cấu hình sai trong Terraform và Kubernetes (ví dụ S3 bucket public)

![Snyk quét bốn thứ](/images/4-EventParticipated/4.3-Event3/s1-snyk-four-scans.jpg)

**Shift-left security** nghĩa là kiểm tra bảo mật càng sớm càng tốt. Phát hiện càng sớm thì sửa càng rẻ: *IDE* (cảnh báo ngay khi viết code) → *Pull request* (chặn merge khi có lỗ hổng nghiêm trọng) → *CI build* (quét image và IaC) → *Production* (nơi đắt nhất để tìm ra bug).

![Shift-left security](/images/4-EventParticipated/4.3-Event3/s1-shift-left.jpg)

**C. Deploy an toàn – ba chiến lược**

![Ba cách ship](/images/4-EventParticipated/4.3-Event3/s1-three-deploy-ways.jpg)

| Chiến lược | Rollback | Hạ tầng phát sinh | Phù hợp khi |
|------------|----------|-------------------|-------------|
| Rolling | Chậm: deploy lại bản cũ | Ít | Thay đổi nhỏ, nhiều instance |
| Blue/green | Tức thì: chuyển traffic về blue | Gấp đôi trong lúc chuyển | Cần rollback trong vài giây |
| Canary | Nhanh: rút traffic khỏi canary | Ít | Thay đổi rủi ro, có monitoring tốt |

- **Rolling**: thay từng instance cũ bằng instance mới.
- **Blue/green**: chạy song song môi trường cũ (blue) và mới (green), rồi chuyển toàn bộ traffic.
- **Canary**: gửi một phần nhỏ traffic sang bản mới trước (ví dụ 10% → 40% → 100%), số liệu tốt thì tăng dần.
- Rủi ro lớn nhất của **Big Bang deploy** (thay mọi thứ cùng lúc): lỗi đến tay mọi người dùng cùng lúc, và quay lại nghĩa là phải deploy lại.
- Cả ba chiến lược đều dựa vào **Monitoring**: không có dữ liệu thì không biết khi nào cần rollback.

![Chọn chiến lược theo rủi ro và chi phí](/images/4-EventParticipated/4.3-Event3/s1-strategy-comparison.jpg)

**D. Release an toàn với LaunchDarkly – Deploy ≠ Release**

- **Deploy** = đưa code lên production. Đây là việc của kỹ thuật, có thể diễn ra nhiều lần mỗi ngày.
- **Release** = cho người dùng nhìn thấy tính năng. Đây là quyết định của sản phẩm, bật/tắt bằng **feature flag**.

![Deploy không phải Release](/images/4-EventParticipated/4.3-Event3/s1-deploy-not-release.jpg)

Bốn cách dùng feature flag: **progressive rollout** (mở dần, theo dõi số liệu), **kill switch** (tắt tính năng lỗi trong vài giây, không cần deploy), **targeting** (beta tester, nhân viên nội bộ, một khu vực như VN) và **experiment** (A/B test bằng dữ liệu thật).

![Bốn cách dùng feature flag](/images/4-EventParticipated/4.3-Event3/s1-feature-flags.jpg)

**Tổng kết – ba câu hỏi, ba lớp an toàn:** Có **build** an toàn không? (Snyk, 4 loại quét, shift-left) · Có **deploy** an toàn không? (Rolling, Blue/green, Canary) · Có **release** an toàn không? (LaunchDarkly, kill switch, Deploy ≠ Release) – với 6 mảng Cloud Ops làm nền cho cả ba lớp.

![Tổng kết phần 1](/images/4-EventParticipated/4.3-Event3/s1-summary.jpg)

---

#### Phần 2 – Build, Break, Heal: Beyond Traditional CloudOps on AWS

**Vì sao vận hành thủ công không scale:** team ví dụ có 50 developer, 10 tester, 5 CloudOps và khoảng 20 microservice. Vận hành cần tiến hóa từ *Manual → Automated* (con người làm) sang *Self-Service → Self-Healing → Autonomous* (máy làm).

![Manual ops không scale](/images/4-EventParticipated/4.3-Event3/s2-manual-ops.jpg)

Agenda gồm bốn phần: **Build, Break, Heal và góc nhìn toàn cảnh (Big Picture)**.

**01 – Build: self-service platform và môi trường theo yêu cầu**

- **Platform engineering**: developer dùng một portal (Backstage) và một *golden path* dẫn tới runtime chuẩn (ECS Fargate). *“Hạ tầng là một sản phẩm, không phải một cái ticket.”*
- **Ephemeral environments**: mỗi pull request (PR #01, #02, #03…) có một môi trường riêng, tự dọn khi merge hoặc đóng. *“Dùng xong bỏ, không giữ vĩnh viễn.”*

![Build](/images/4-EventParticipated/4.3-Event3/s2-build.jpg)

**02 – Break: hạ tầng của bạn có sống sót khi chính nó hỏng không?**

- *Khả năng chịu lỗi không được mặc định, mà phải được chứng minh.* Ví dụ: **AWS Fault Injection Service (FIS)** dừng một task của ECS service phía sau ALB; load balancer tự tránh task đó và một task thay thế được khởi chạy.
- Vòng lặp chaos testing: **Steady state → Hypothesis → Inject fault → Observe**.

![Break](/images/4-EventParticipated/4.3-Event3/s2-break.jpg)

**03 – Heal: từ monitoring đến self-healing**

Vòng khép kín bốn bước: **Detect** (CloudWatch Alarm) → **Decide** (EventBridge, Step Functions) → **Act** (Lambda, SSM Automation) → **Verify** (health check + SLO). Biểu đồ demo cho thấy tỉ lệ lỗi của một payment service (dữ liệu mô phỏng) tăng lên rồi giảm xuống sau khi hệ thống tự xử lý.

![Self-healing](/images/4-EventParticipated/4.3-Event3/s2-self-healing.jpg)

**04 – Big Picture: một kiến trúc và những gì tiếp theo**

- **Một kiến trúc**: *Build* (Backstage, GitHub Actions, Terraform, ECR, ALB, Fargate) → *Break* (steady state, hypothesis, thí nghiệm có kiểm soát bằng FIS) → *Heal* (CloudWatch, EventBridge, Step Functions, Lambda, SSM Automation), tất cả nằm trong **guardrails**: least privilege, human approval và audit trail.

![Một kiến trúc](/images/4-EventParticipated/4.3-Event3/s2-one-architecture.jpg)

- **Bounded autonomy (tự chủ có giới hạn)**: *Automation* (làm theo luật) → *AIOps* (phân tích tín hiệu) → *Agentic Ops* (hành động trong giới hạn) – luôn bị ràng buộc bởi **policy · IAM · human approval · audit**.

![Bounded autonomy](/images/4-EventParticipated/4.3-Event3/s2-bounded-autonomy.jpg)

**Ba ý chính của phần này:** **1. Standardize** (self-service, golden path) · **2. Prove** (chủ động phá thử, nhưng an toàn) · **3. Automate** (quan sát rồi tự chữa lành).

![Key takeaways](/images/4-EventParticipated/4.3-Event3/s2-takeaways.jpg)

---

#### Phần 3 – VPC Peering & Transit Gateway: Connecting the Sky

Câu chuyện được kể qua một ngân hàng giả định (*SkyBank*). Khi làm lab, mọi thứ nằm trong **một account và một VPC** – điều này bình thường lúc học. Ngân hàng thật thì cấp **mỗi team một AWS account riêng** (Mobile App, Payments, Fraud, Lending, Data) – dùng chung một account sẽ gây xung đột – nên các account cần cách giao tiếp an toàn với nhau.

**1. Kiến thức nền về VPC**

- VPC là mạng riêng trong một Region, chia thành public/private subnet trải trên nhiều AZ. **Số sau dấu gạch chéo** của CIDR cho biết có bao nhiêu địa chỉ: /16 = 65.536 · /20 = 4.096 · /24 = 256 · /28 = 16. VPC dùng được từ /16 đến /28, và AWS giữ lại **5 địa chỉ** trong mỗi subnet (bốn địa chỉ đầu và một địa chỉ cuối).
- **Route table** quyết định gói tin rời subnet đi đâu (10.0.0.0/16 → local, 0.0.0.0/0 → igw), và **route cụ thể nhất sẽ thắng**.
- VPC **mặc định riêng tư và cô lập** – *không có route thì không nói chuyện được*.

![Prefix CIDR](/images/4-EventParticipated/4.3-Event3/s3-cidr-prefix.jpg)

**2. VPC Peering**

- Hai VPC ở hai account khác nhau mặc định không thể liên lạc. **Peering nối hai VPC như một mạng**: dùng private IP, cùng hoặc khác account, cùng hoặc khác Region, và traffic đi trong **AWS backbone**.
- Đi qua internet cũng được nhưng làm lộ Payments: cần public IP, mở cửa ra thế giới, tốn 0,005 USD cho mỗi public IPv4 mỗi giờ và 0,01 USD mỗi GB mỗi chiều (Singapore). Peering dùng private IP và không bao giờ đi ra internet.

![Internet và peering](/images/4-EventParticipated/4.3-Event3/s3-internet-vs-peering.jpg)

- **Bên trong hệ thống:** “cây cầu” này không phải sợi cáp. Mạng VPC chạy trên **Nitro card**, không dùng CPU của host. Nitro card mã hóa traffic giữa các VPC đã peer, nhưng **không** mã hóa traffic đi qua transit gateway.

![Nitro card](/images/4-EventParticipated/4.3-Event3/s3-nitro-card.jpg)

- **Ba bước:** *Request → Accept → Route*. Peering chỉ hoạt động khi **cả hai phía đều thêm route** (ví dụ 10.1.0.0/16 → pcx-…).

![Cả hai phía thêm route](/images/4-EventParticipated/4.3-Event3/s3-route-both-sides.jpg)

- **Cạm bẫy:** hostname của Payments vẫn trỏ ra internet nếu chưa bật *DNS resolution on the peering* (mặc định tắt); **CIDR chồng lấn khiến không thể peering**, nên phải quy hoạch CIDR trước (Mobile App 10.0.0.0/16, Payments 10.1.0.0/16, Fraud 10.2.0.0/16, Lending 10.3.0.0/16, Data 10.4.0.0/16).

![CIDR chồng lấn](/images/4-EventParticipated/4.3-Event3/s3-overlapping-cidr.jpg)

- **Chi phí:** dữ liệu peering cùng AZ miễn phí; khác AZ tính 0,01 USD/GB chiều ra + 0,01 USD/GB chiều vào (10.000 GB mỗi tháng giữa các AZ ≈ 200 USD). Tên AZ khác nhau theo từng account nên phải **đối chiếu bằng AZ ID**. Khi cuộc gọi vẫn lỗi, **Reachability Analyzer** chỉ ra chặng đang chặn (route table, security group, DNS, network ACL).

![Chi phí cross-AZ](/images/4-EventParticipated/4.3-Event3/s3-cross-az-cost.jpg)

**3. Giới hạn của peering**

- **Không bắc cầu (not transitive):** App ↔ Payments và Payments ↔ Fraud không có nghĩa là App ↔ Fraud.
- **Không định tuyến edge-to-edge:** peer không thể “mượn” NAT gateway, internet gateway, VPN hay Direct Connect của bạn.
- **Khó mở rộng:** số kết nối tăng theo **n(n−1)/2** – 4 VPC cần 6, 10 VPC cần 45, 20 VPC cần 190. AWS Well-Architected (REL02-BP04) gọi việc peering hơn hai VPC là **anti-pattern**; giới hạn là 50 peering mỗi VPC (tối đa 125).

![Peering không bắc cầu](/images/4-EventParticipated/4.3-Event3/s3-not-transitive.jpg)
![45 peering cho 10 VPC](/images/4-EventParticipated/4.3-Event3/s3-45-peerings.jpg)

**4. Transit Gateway (TGW)**

- **Một hub, mỗi VPC một attachment:** 10 VPC chỉ cần 10 attachment (tối đa 5.000 mỗi Region). Định tuyến trở thành **transitive** – app tới Fraud qua hub, và mọi route nằm ở một nơi.

![TGW attachments](/images/4-EventParticipated/4.3-Event3/s3-tgw-attachments.jpg)

- **Chia sẻ hub:** network team dựng một hub và chia sẻ cho mọi team qua **AWS RAM** (share cho cả organization); network team chấp nhận từng attachment.

![RAM share](/images/4-EventParticipated/4.3-Event3/s3-ram-share.jpg)

- **Route table giúp tách dev và prod trên cùng một hub:** *association* chọn bảng cho attachment, *propagation* đổ route vào bảng; gói tin chỉ đọc bảng của **attachment đi vào** (ví dụ dev ↔ shared services được phép, dev ↔ prod thì không).

![Association và propagation](/images/4-EventParticipated/4.3-Event3/s3-association-propagation.jpg)

- **Lối ra dùng chung:** một **egress VPC** (nằm trong Network account) có firewall, hai NAT gateway (mỗi AZ một cái) và internet gateway phục vụ mọi team; VPC của mỗi team đẩy 0.0.0.0/0 về hub.
- **Kết nối hybrid:** một đường nối tại hub (Site-to-Site VPN hoặc Direct Connect) đưa core banking on-premises (172.16.0.0/16) tới mọi team. **VPN** mã hóa qua internet, thiết lập trong vài giờ, 1,25 Gbps mỗi tunnel; **Direct Connect** là đường riêng qua colocation, 1/10/100 Gbps, độ trễ ổn định nhưng mất nhiều tuần để triển khai.

![VPN và Direct Connect](/images/4-EventParticipated/4.3-Event3/s3-vpn-vs-dx.jpg)

- **Tách account:** mỗi đường vào/ra (khách hàng, đối tác, data center, mạng văn phòng) có account riêng, và mọi luồng đều đi qua **inspection VPC của Security account**. *Network team lo định tuyến; security team quyết định cái gì được đi qua* – quyền riêng, log riêng và blast radius nhỏ.

![Network và security account](/images/4-EventParticipated/4.3-Event3/s3-network-security-accounts.jpg)

- **Kiểm tra traffic (inspection):** **Gateway Load Balancer (GWLB)** phân phối các luồng cho nhiều firewall và mỗi luồng luôn ở trên một firewall. Nếu không bật **appliance mode**, gói phản hồi có thể đến một firewall chưa từng thấy request và bị drop; appliance mode giữ cả hai chiều trên cùng một firewall.

![Appliance mode](/images/4-EventParticipated/4.3-Event3/s3-appliance-mode.jpg)

**5. Chi phí và cách chọn**

- Hub thêm một hop và tính phí **0,07 USD cho mỗi attachment mỗi giờ + 0,02 USD cho mỗi GB xử lý** (Singapore). Trong ví dụ, 3 VPC tốn khoảng 10 USD với peering so với 183 USD với hub; 10 VPC tốn 10 USD so với 541 USD. *Peering rẻ hơn về tiền, nhưng hub “hoàn vốn” bằng công sức khi số VPC tăng.*

![So sánh chi phí](/images/4-EventParticipated/4.3-Event3/s3-cost-compare.jpg)

| Tình huống | Chọn |
|------------|------|
| 2 hoặc 3 VPC, không cần transit | VPC Peering |
| Nhiều VPC, hoặc traffic phải đi xuyên qua | Transit Gateway |
| Tách dev và prod | Route table của Transit Gateway |
| Lối ra dùng chung, hoặc data center riêng | Transit Gateway |
| Ngân hàng: mọi luồng đều phải được kiểm tra | Transit Gateway trước |

![Bảng quyết định](/images/4-EventParticipated/4.3-Event3/s3-decision-table.jpg)

---

#### Phần 4 – “Multi-AZ trên giấy vẫn sập” (High Availability nâng cao trên AWS)

Mở đầu bằng mini game **“Sập hay Sống?”** – đoán xem hệ thống có qua được khi mất một AZ – và nhấn mạnh rằng **có đủ thành phần HA chưa có nghĩa là chịu được mất một AZ**.

- **Nền tảng:** VPC 2 AZ, ALB, Auto Scaling, RDS Multi-AZ, Parameter Store và Route 53 failover là cần nhưng chưa đủ. Sự cố có ba mức, từ dễ đến khó: *tắt 1 instance* (health check thấy ngay), *mất cả 1 AZ* (nhiều thứ hỏng cùng lúc) và *lỗi xám – gray failure* (vẫn qua health check).
- **Toán của HA:** với chuỗi **nối tiếp**, cả 5 phụ thuộc (ALB, App, DB, Cache, NAT, mỗi cái 99,9%) phải cùng chạy nên độ sẵn sàng tụt xuống khoảng **99,5%** (≈ 43,7 giờ downtime mỗi năm). Hai AZ **song song**, mỗi AZ 99,5%, cho 1 − 0,005² = **99,9975%**, nhưng chỉ đúng khi các lỗi *độc lập* – NAT, control plane hoặc cấu hình dùng chung sẽ phá giả định này.

![Nối tiếp và song song](/images/4-EventParticipated/4.3-Event3/s4-serial-parallel.jpg)

- **Chốt các con số trước:** **RTO** (thời gian khôi phục tối đa), **RPO** (lượng dữ liệu mất tối đa, tính theo thời gian), **SLO** (mục tiêu nội bộ về độ sẵn sàng) và **error budget** (1 − SLO; 99,9% ≈ 43,2 phút / 30 ngày). *Availability = MTBF / (MTBF + MTTR)* – lỗi chủ yếu đến từ phần mềm và vận hành, nên phát hiện và khôi phục nhanh hơn (giảm **MTTR**) thường là đòn bẩy rẻ nhất.
- **Static stability – dự phòng sẵn N/(N−1), đừng chờ scale:** tải đỉnh 600 req/s chia cho 3 AZ, mỗi AZ chạy 200 nhưng có sức chứa sẵn 300, nên mất một AZ không cần launch thêm. Năng lực cần có: 2 AZ = 200% tải đỉnh, 3 AZ = 150%, 4 AZ ≈ 133%.

![Static stability](/images/4-EventParticipated/4.3-Event3/s4-static-stability.jpg)
![Bảng N/(N-1)](/images/4-EventParticipated/4.3-Event3/s4-n-minus-1-table.jpg)

- **Khôi phục dựa vào data plane, không dựa vào control plane.** Nên tránh: RunInstances/ASG scale-out, sửa bản ghi hoặc health check Route 53 (us-east-1), tạo/sửa IAM, tạo ELB mới. Nên dựa vào: định tuyến và health check của ALB, trả lời DNS và health check của Route 53, IAM AuthN/AuthZ và STS regional, cùng ARC (zonal shift, routing control).

![Control plane và data plane](/images/4-EventParticipated/4.3-Event3/s4-control-data-plane.jpg)

- **Health check phải “nông”:** nếu /health gọi xuống DB thì khi DB chậm 20 phút, mọi EC2 đều bị coi là lỗi và ASG thay cả fleet. Health check chỉ kiểm tra chính EC2 thì giữ nguyên máy, và app chạy lại ngay khi DB hồi. **Mặc định của ALB:** khoảng 60 s để loại target (interval 30 s × unhealthy 2) và 150 s để target hồi lại (30 s × healthy 5); matcher 200–499 cho qua cả lỗi 4xx; grace period là 300 s trên console nhưng 0 s qua CLI/SDK; deregistration delay là 300 s.

![Health check nông](/images/4-EventParticipated/4.3-Event3/s4-health-check.jpg)

- **Lỗi xám (gray failure):** tỉ lệ lỗi toàn hệ thống 0,37% trông vẫn “xanh”, nhưng theo từng AZ là 0,1%, 0,1% và **0,9%** – nên phải đo **theo từng AZ**. Công cụ: ALB *Automatic Target Weights*, metric theo AZ ID gộp bằng *composite alarm*, và ngưỡng % healthy của target group để failover sớm.

![Lỗi xám](/images/4-EventParticipated/4.3-Event3/s4-gray-failure.jpg)

- **Vận hành và kiểm chứng:** sơ tán AZ bằng **ARC zonal shift** (ALB, NLB, ASG, EKS; bật cho từng tài nguyên, theo AZ ID, tối đa 72 giờ, vô tác dụng khi ALB đang fail open) và **kiểm chứng bằng AWS FIS** (*AZ Power Interruption*: dừng EC2, chặn launch, cắt mạng subnet, failover RDS, pause EBS, tự thêm stop condition) cùng bài test “Availability Zone: recovery” của **Resilience Hub**.

![Zonal shift và FIS](/images/4-EventParticipated/4.3-Event3/s4-zonal-shift-fis.jpg)

- **Tổng kết một trang – “Đã kiểm chứng”:** HA là hành vi khi một AZ thật sự mất, không phải sơ đồ hai AZ. Cần nhớ: 99,5% cho 5 phụ thuộc nối tiếp, MTTR, 200% năng lực với 2 AZ, data plane thay vì control plane, health check nông, 60 s mặc định của ALB, 40 TPS mặc định của Parameter Store cho cả account, và zonal shift được kiểm chứng bằng FIS.

![Tổng kết phần 4](/images/4-EventParticipated/4.3-Event3/s4-summary.jpg)

---

#### Phần game cuối chương trình – “Đồng lòng diệt boss”

Sự kiện khép lại bằng một trò chơi tương tác trên nền tảng do chính đội ngũ nội bộ FCAJ phát triển. Thay vì bài kiểm tra khô khan, gần **200 sinh viên** cùng hợp sức trả lời các câu hỏi khó để hạ boss, cổ vũ nhau chọn đáp án đúng. **Top 5** người chơi xuất sắc nhất nhận quà từ chương trình.

---

### Những Gì Học Được

#### Tư Duy Thiết Kế

- **An toàn được xây theo từng lớp**: bảo mật ở bước build, deploy từ từ, release sau feature flag – và giám sát xuyên suốt.
- **Chuẩn hóa trước**: golden path và self-service platform giúp hàng trăm team đi nhanh nhưng vẫn cùng một luật.
- **Chứng minh, đừng giả định**: khả năng chịu lỗi, multi-AZ và khôi phục đều phải được kiểm thử (chaos experiment, FIS, zonal shift).

#### Kiến Trúc Kỹ Thuật

- Dùng **quét bảo mật kiểu Snyk với shift-left**, **Blue/green hoặc Canary** cho thay đổi rủi ro, và **feature flag** để tách deploy khỏi release.
- Về mạng: **peering cho 2–3 VPC, Transit Gateway khi số VPC tăng**, cần kiểm tra traffic, hoặc cần lối ra / đường về on-premises dùng chung; quy hoạch CIDR không chồng lấn ngay từ đầu.
- Về HA: **tính toán availability, dự phòng sẵn N/(N−1), dựa vào data plane và giữ health check nông**.

#### Chiến Lược Vận Hành

- Đi từng bước: **Manual → Automated → Self-service → Self-healing → Autonomous**, luôn có guardrails (least privilege, human approval, audit trail).
- Đo **theo từng AZ** để bắt lỗi xám và giảm **MTTR**.
- So sánh **chi phí và công sức** (peering và Transit Gateway) trước khi chọn.

### Ứng Dụng Vào Công Việc

- Thêm bước quét bảo mật (dependencies, container, IaC) vào CI pipeline và xem pull request như một cổng kiểm soát.
- Thử **canary hoặc blue/green** cho thay đổi rủi ro tiếp theo và dùng **feature flag** làm kill switch.
- Rà lại kế hoạch CIDR của project hiện tại, xem peering còn đủ hay cần Transit Gateway.
- Rà lại endpoint health check, cấu hình ALB và năng lực mỗi AZ của hệ thống hiện tại, sau đó thử mô phỏng mất AZ bằng FIS trong account lab.

### Trải nghiệm trong event

Tham gia **Cloud Mastery** giúp tôi có cái nhìn liền mạch về CloudOps – từ viết code an toàn, ship và chủ động phá thử, tới kết nối nhiều account và sống sót khi mất một AZ.

#### Học hỏi từ những người làm thực tế
- Mỗi diễn giả đều dùng một câu chuyện cụ thể (ngân hàng nhiều team, SkyBank, bản release lúc 5 giờ chiều thứ Sáu) nên các khái niệm trừu tượng rất dễ nhớ.
- Các câu quiz ở phần 1 và mini game “Sập hay Sống?” ở phần 4 giữ khán giả luôn tham gia và giúp tôi tự kiểm tra mức hiểu của mình.

#### Trải nghiệm kỹ thuật thực tế
- Việc thấy các con số đằng sau khái niệm (số lượng peering, so sánh chi phí, toán availability, thời gian mặc định của ALB) cho thấy lựa chọn kiến trúc có thể tính toán được chứ không chỉ đoán.

#### Bài học rút ra
- Automation không có guardrails thì rủi ro; guardrails không có automation thì không scale.
- “Multi-AZ” là một lời khẳng định cần được kiểm chứng, và cải tiến rẻ nhất thường là phát hiện và khôi phục nhanh hơn.

#### Một số hình ảnh khi tham gia sự kiện

![Tham gia sự kiện](/images/4-EventParticipated/4.3-Event3/attendees-photo.jpg)
![Ảnh chụp chung](/images/4-EventParticipated/4.3-Event3/group-photo.jpg)

> Tổng thể, sự kiện giúp tôi nối các chủ đề AWS rời rạc – bảo mật, deployment, khả năng chịu lỗi, mạng và high availability – thành một cách tư duy thống nhất về vận hành cloud ở quy mô lớn.
