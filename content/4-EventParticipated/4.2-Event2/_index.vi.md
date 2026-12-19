---
title: "Event 2"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “Kiro Crew và Take Ownership Build Challenge”

**Thời gian:** ngày 05/12/2026, 09:15  
**Địa điểm:** Bitexco Financial Tower, tầng 26, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh  
**Vai trò trong sự kiện:** Người tham dự và thí sinh thi đấu  

Sự kiện là một buổi **Watch & Build Party** tại TP. Hồ Chí Minh, gồm hai phần: đầu tiên là phần giới thiệu **Kiro Crew**, sau đó là cuộc thi thực hành **Take Ownership Build Challenge – 90 phút với Kiro**, trong đó các đội dùng Kiro và quy trình AgentWorks để xây một web shop hoàn chỉnh.

![Take Ownership Build Challenge – 90 phút với Kiro](/images/4-EventParticipated/4.2-Event2/challenge-cover.jpg)

### Mục Đích Của Sự Kiện

- Giới thiệu **Kiro Crew**, workspace agent giúp người không biết lập trình vẫn tạo được sản phẩm như website bằng cách trò chuyện với bot
- Cho thấy một đội có thể xây sản phẩm thật nhanh chóng bằng công cụ AI (**Kiro**) kết hợp quy trình có cấu trúc (**AgentWorks**)
- Luyện cách làm việc trong giới hạn thời gian cố định (90 phút) dựa trên yêu cầu và tiêu chí thành công được viết sẵn

### Danh Sách Diễn Giả

- **Thịnh Nguyễn** - AWS Community Builder
- **Nghị Danh** - AWS Community Builder

*(Hai diễn giả trình bày phần giới thiệu Kiro, Kiro Crew và hướng dẫn cuộc thi Take Ownership Build Challenge.)*

---

### Nội Dung Nổi Bật

#### Phần 1 – Giới thiệu Kiro và Kiro Crew

**Thiết lập ban đầu**
- Người tham gia được hướng dẫn cài đặt và đăng nhập vào ứng dụng Kiro. Đăng nhập bằng tài khoản **Gmail** sẽ nhận **50 credit miễn phí** để làm các bài thực hành trong buổi sự kiện.
- Trước cuộc thi, mỗi thành viên cài Kiro Crew, đăng nhập đúng tài khoản Kiro và thử một yêu cầu nhỏ trên thư mục dự án để chắc chắn mọi thứ hoạt động.

**Tổng quan về Kiro**
- Kiro được giới thiệu như một công cụ hỗ trợ lập trình thông minh, được so sánh với Claude hay ChatGPT nhưng có lợi thế là **tích hợp nhiều model**: model của Claude, ChatGPT và các model riêng của Amazon, nên người dùng có nhiều lựa chọn hơn cho từng nhu cầu.

**Kiro Crew**
- Là workspace agent của Kiro, có **app desktop** (đã kèm sẵn Kiro CLI) và **web dashboard**, dùng chung credit của gói Kiro đang đăng nhập.
- Ý chính: **người không biết lập trình vẫn có thể tạo website chỉ bằng cách chat với bot**; demo còn giới thiệu cách **kết nối các session** và **chuyển đổi qua lại giữa các tài khoản**.
- **Thay đổi tư duy SDLC:** Kiro là một phần cốt lõi của khái niệm **AI-driven SDLC (AIDLC)**. Thay vì quy trình phát triển phần mềm truyền thống cần nhiều nhân sự và thời gian, công cụ giúp giảm đáng kể công sức và thời gian bằng cách tự động hóa các tác vụ lặp đi lặp lại.
- **Quản lý session thông minh:** chatbot thông thường bị giới hạn bởi *context window* nên dễ mất thông tin khi trò chuyện quá dài; Kiro Crew tự tạo **session mới cho từng nhiệm vụ riêng**, giúp tiết kiệm token, giữ đúng ngữ cảnh và tránh tràn bộ nhớ.
- **Memory và tự học:** Kiro có tính năng ghi nhớ, học từ các tương tác trước. Lúc đầu bộ nhớ trống, nhưng càng dùng hệ thống càng tự cập nhật kiến thức, giúp các project sau hiệu quả và đáng tin cậy hơn.

#### Phần 2 – Take Ownership Build Challenge (90 phút với Kiro)

**Đề bài:** *Take Ownership* là shop bán laptop, điện thoại và máy tính bảng tân trang. Hiện shop bán qua tin nhắn, còn tình trạng và độ chai pin của từng thiết bị nằm trong bảng tính, nên khách không tự biết máy đã dùng nhiều đến đâu, pin còn khỏe không, còn hàng không; chủ shop cũng không có cái nhìn rõ về đơn hàng. Mỗi đội phải xây **web shop trong tối đa 90 phút**, chạy trên máy của chủ shop, gồm hai phần:

| Phần | Nội dung |
|------|----------|
| **Store** (khách hàng) | • Trang chủ dạng lưới sản phẩm (ảnh, tên, giá, huy hiệu hạng tình trạng và % pin hiển thị bằng số), tìm theo tên (không phân biệt hoa/thường), lọc theo loại và theo hạng, nhãn “Sold out” <br> • Trang sản phẩm (mô tả, ý nghĩa của hạng, thanh pin, tồn kho, chọn số lượng) <br> • Giỏ hàng (số lượng món luôn hiện ở header, đổi/xóa dòng, tạm tính, phí ship, tổng) <br> • Thanh toán (tên, số điện thoại, email, địa chỉ đều bắt buộc, không thanh toán online, trang xác nhận có mã đơn và tổng tiền) |
| **Admin** (chủ shop) | • Bảng sản phẩm kèm hạng và pin, thêm và sửa sản phẩm (ảnh có thể để trống hoặc dùng ảnh trong seed) <br> • Bảng đơn hàng, mới nhất trước, gồm mã đơn, khách, tổng tiền và trạng thái |

**Quy tắc nghiệp vụ**

- **Hạng tình trạng:** A (Like new), B (Light wear), C (Visible wear), Parts (For parts), mỗi hạng có màu huy hiệu riêng.
- **Pin:** số nguyên từ 0 đến 100, bắt buộc với laptop, điện thoại, máy tính bảng; phụ kiện không có.
- **Tiền tệ:** VND, hiển thị dạng 190.000 ₫. Phí ship **miễn phí từ tạm tính 500.000 ₫**, dưới mức đó là **30.000 ₫**; tổng = tạm tính + phí ship.
- **Tồn kho:** thiết bị hết hàng hoặc số lượng vượt tồn kho không mua được; đặt đơn sẽ trừ tồn kho.
- **Trạng thái đơn:** New, Shipping, Completed hoặc Cancelled; đơn mới luôn bắt đầu là New.
- **Dữ liệu mẫu:** 10 thiết bị nạp từ seed/seed-products.json (ví dụ MacBook Air M1, ThinkPad T14, iPhone 13 Pro, Pixel 6, iPad 9, AirPods Pro), giữ nguyên như đề.

**Tech stack và lệnh bắt buộc**

| Tầng | Công nghệ |
|------|-----------|
| Frontend | Node.js 22.12+, TypeScript, React và Vite (frontend/) |
| Backend | Python 3.12 với uv, FastAPI (backend/) |
| Dữ liệu | Một file SQLite qua SQLAlchemy Core (không viết raw SQL), tự nạp dữ liệu mẫu |
| Test | Vitest (frontend), pytest (backend, gồm test cho phí ship và tồn kho), một test end-to-end đặt hàng bằng Playwright |

Bốn lệnh npm phải chạy được: npm install, npm run dev, npm run seed và npm test.

**Quy định brand.** Font: Instrument Sans (tiêu đề và nội dung), Instrument Serif (điểm nhấn), JetBrains Mono (code và số). Màu: Sea Green #06D6A0, Marigold #FFC145, Coral #F78C6B, Cerulean #118AB2, Raspberry #EF476F, chữ Midnight #073B4C; nền sáng #F0F4F5. Panel bo góc không viền, không lạm dụng gradient, giọng văn đơn giản kiểu doanh nghiệp và không dùng dấu chấm than.

**Phần làm thêm để lấy điểm thưởng (nếu còn giờ):** sắp xếp theo giá hoặc pin; giỏ hàng còn sau khi refresh; kiểm tra số điện thoại (đúng 10 chữ số, bắt đầu bằng 0) và email; xóa sản phẩm có hỏi xác nhận; đổi trạng thái đơn (chuyển sang Cancelled thì hoàn hàng về kho); tra cứu đơn theo số điện thoại; trang tổng quan admin (doanh thu, số đơn, thiết bị sắp hết hàng); và một tính năng tự chọn của đội.

**8 tiêu chí thành công:** app chạy bằng npm install + npm run dev và hiển thị đúng 10 thiết bị; tìm kiếm và bộ lọc đúng; khách mua hàng trọn vẹn và đơn hiện trong admin; phí ship, tổng tiền và tồn kho đúng quy tắc; chủ shop thêm/sửa được sản phẩm và store cập nhật ngay; dữ liệu còn sau khi khởi động lại và npm run seed khôi phục dữ liệu mẫu; npm test pass và không có lỗi trong console trình duyệt; giao diện đúng brand. Nếu hết giờ, đề khuyên ưu tiên tiêu chí 1, 3, 4 và 5.

**Thể lệ cuộc thi**

1. Thi theo đội **ít nhất 2 người**, dùng chung một repo, một thành viên nộp form cho cả đội.
2. Chỉ tính commit trong khoảng giờ bắt đầu và kết thúc do ban tổ chức ghi; **không sửa docs/ và seed/**.
3. Dùng **Kiro với AgentWorks**, commit cả .kiro/ và agentworks-docs/ (tối thiểu có requirements.md, execution-plan.md và audit.md).
4. Ít nhất **5 commit trải ra ít nhất 45 phút**, không squash.
5. Viết SUBMISSION.md (URL app, phần làm thêm, phần chưa xong, bước cài thêm), push lên **repo GitHub public** và nộp form gồm họ tên, email, link repo và link bài đăng LinkedIn về thử thách.

#### AgentWorks hoạt động như thế nào

AgentWorks là một thư mục .kiro/ gồm steering và quy tắc giúp Kiro làm việc như một đội phát triển: **hỏi, viết yêu cầu, lập kế hoạch, thiết kế rồi mới code**, và lưu mọi tài liệu trong agentworks-docs/. Quy trình có hai pha chính và luôn chờ đội duyệt sau mỗi bước:

- **Define:** Workspace Scan → (Codebase Analysis, chỉ khi đã có code) → Requirements Analysis → (User Stories) → Delivery Planning → (Solution Design, Work Breakdown).
- **Deliver:** (Functional Design, Non-Functional Requirements, Infrastructure Design) → Implementation → Build and Verify.
- Pha thứ ba, **Operate**, mới chỉ là chỗ dành sẵn. Các bước *conditional* do AI tự quyết định tùy độ rõ và độ lớn của yêu cầu; câu hỏi được trả lời bằng một chữ cái (A–E, E là “Other”); và các addon tùy chọn (như security essentials, property testing) có thể bật hoặc tắt.

**Kế hoạch gợi ý cho 90 phút**

| Phút | Bước AgentWorks | Đội làm gì | Commit |
|------|-----------------|------------|--------|
| 0–15 | Workspace Scan, Requirements Analysis, Delivery Planning | Trả lời câu hỏi bằng một chữ cái, chọn **Lean**, tắt addon, bỏ bước tùy chọn | Define: requirements and plan |
| 15–25 | Solution / Functional Design (nếu được đề xuất) | Kiểm tra mô hình dữ liệu và API khớp tech stack | Define: design |
| 25–70 | Implementation | Duyệt kế hoạch rồi để Kiro build: store, giỏ hàng, thanh toán, sau đó admin | Build: <phần vừa xong> sau mỗi phần chạy được |
| 70–82 | Build and Verify | Chạy npm test, dùng thử app theo tiêu chí thành công | Test: <phần vừa sửa> |
| 82–90 | – | Làm thêm nếu còn giờ, SUBMISSION.md, push | Deploy: submission |

Đề cũng gợi ý sẵn prompt cho từng bước, ví dụ yêu cầu Kiro dùng mức chi tiết Lean, bỏ User Stories / Non-Functional Requirements / Infrastructure Design vì stack đã cố định, build theo thứ tự (khung dự án với đủ bốn lệnh npm, trang chủ, trang chi tiết, giỏ hàng, thanh toán, quản trị sản phẩm, quản trị đơn hàng), viết test cho phí ship và tồn kho cùng lúc với code, và cuối cùng duyệt từng tiêu chí thành công để báo tiêu chí nào đạt.

---

### Những Gì Học Được

#### Làm việc với AI agent

- **Spec trước, code sau:** yêu cầu, quy tắc và tiêu chí thành công rõ ràng giúp AI agent xây được rất nhiều trong thời gian ngắn.
- **Cắt quy trình cho vừa sức:** chỉ có 90 phút nên chọn mức *Lean*, bỏ các bước không cần (stack đã cố định) và build theo thứ tự ưu tiên – phần bắt buộc trước, phần làm thêm sau.
- **Con người luôn ở trong vòng lặp:** đội trả lời câu hỏi và duyệt từng bước, còn audit.md ghi lại các quyết định.

#### Thực hành kỹ thuật

- Viết **test cùng lúc với code** cho những quy tắc dễ sai âm thầm (phí ship, tồn kho).
- **Commit thường xuyên** theo từng bước có ý nghĩa (Define → Build → Test → Deploy); lịch sử commit cho thấy tiến độ công việc.
- Giữ **một nguồn sự thật** (docs/, seed/) mà agent không được sửa, để kết quả giữa các đội so sánh được.

#### Công cụ

- **Kiro Crew** hạ rào cản tạo phần mềm: người không biết lập trình vẫn xây được bằng cách chat, có hỗ trợ kết nối session và chuyển đổi tài khoản.
- **Kiro + AgentWorks** hướng tới lập trình viên cần một quy trình có cấu trúc và có tài liệu.

### Ứng Dụng Vào Công Việc

- Thử AgentWorks (Define → Deliver) cho một tính năng nhỏ trong dự án cá nhân hoặc của nhóm, và giữ agentworks-docs/ làm tài liệu dự án.
- Viết yêu cầu kèm **tiêu chí thành công** và quy tắc rõ ràng trước khi nhờ bất kỳ công cụ AI nào viết code.
- Dùng cách đặt tên commit Define / Build / Test / Deploy để lịch sử dễ đọc.

### Trải nghiệm trong event

#### Học điều mới
- Thấy Kiro Crew dựng website từ những câu trò chuyện bình thường giúp tôi nhận ra các công cụ AI đã tiến xa thế nào với người không có nền tảng lập trình.

#### Thực hành trực tiếp
- Cuộc thi biến lý thuyết thành một nhiệm vụ cụ thể có đồng hồ đếm giờ: đọc yêu cầu, chuẩn bị Kiro và AgentWorks, rồi commit đều đặn theo tiến độ.

#### Bài học rút ra
- Sự chuẩn bị kỹ lưỡng về công cụ, môi trường và quy trình làm việc là nền tảng giúp tận dụng hiệu quả thời gian thực hiện thử thách.
- Biết lập kế hoạch, xác định thứ tự ưu tiên và tập trung vào những tính năng cốt lõi quan trọng hơn việc cố gắng hoàn thành tất cả mọi thứ.

#### Một số hình ảnh khi tham gia sự kiện
![Tham gia sự kiện](/images/4-EventParticipated/4.2-Event2/attendees-photo.jpg)
![Các diễn giả giới thiệu Kiro](/images/4-EventParticipated/4.2-Event2/speakers-kiro-intro.jpg)
![Demo trực tiếp Kiro Crew](/images/4-EventParticipated/4.2-Event2/speakers-kiro-demo.jpg)
![Phần trình bày “Kiro & AI-DLC”](/images/4-EventParticipated/4.2-Event2/kiro-ai-dlc-talk.jpg)
![Ban tổ chức trao đổi với người tham gia trong lúc thi](/images/4-EventParticipated/4.2-Event2/organizers-with-participants.jpg)
![Ảnh chụp chung](/images/4-EventParticipated/4.2-Event2/group-photo.jpg)

> Tổng thể, sự kiện cho tôi thấy hai mặt của phát triển phần mềm có AI hỗ trợ: một lối vào dễ dàng cho người không biết lập trình (Kiro Crew) và một quy trình có kỷ luật, dựa trên tài liệu cho lập trình viên (Kiro với AgentWorks).
