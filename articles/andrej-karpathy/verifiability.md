---
title: "Verifiability"
author: "Andrej Karpathy"
source_url: "https://karpathy.bearblog.dev/verifiability/"
date_read: 2026-11-20
topic: review-va-chat-luong
source: andrej-karpathy
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Verifiability

## 1. Tóm tắt

Bài viết ngắn trên blog của Karpathy (17/11/2025) đưa ra khung dự đoán tác động của AI: nếu như với máy tính thập niên 1980, đặc trưng dự đoán tốt nhất một công việc có bị tự động hóa hay không là **specifiability** (mức độ mô tả được công việc bằng thuật toán rành mạch), thì với AI, đặc trưng đó là **verifiability** (mức độ kiểm chứng được kết quả). Nhiệm vụ nào kiểm chứng được thì huấn luyện được trực tiếp hoặc qua reinforcement learning, và tiến bộ rất nhanh — kể cả vượt chuyên gia hàng đầu; nhiệm vụ nào không kiểm chứng được thì tiến bộ chậm và lởm chởm. Đây là khung tư duy nền để quyết định nên giao gì cho agent, nên đầu tư verification ở đâu, và nên kỳ vọng gì ở từng loại task.

## 2. Ý chính

**AI là một computing paradigm mới, không chỉ là một công cụ mới.** Karpathy so sánh AI với điện hay cách mạng công nghiệp, nhưng cho rằng phép so sánh mạnh nhất là AI như một paradigm tính toán mới, vì cả hai về bản chất đều là tự động hóa xử lý thông tin số.

**Software 1.0 tự động hóa cái gì mô tả được.** Muốn dự đoán máy tính sẽ thay thế công việc nào vào thập niên 1980, hãy nhìn vào specifiability: công việc có phải chỉ là biến đổi thông tin một cách máy móc theo thuật toán rành mạch, dễ mô tả (đánh máy, ghi sổ sách, tính toán bằng tay) hay không. Đó là lớp chương trình mà khả năng tính toán thời đó cho phép viết bằng tay. Karpathy gọi chương trình viết tay là "Software 1.0".

**Software 2.0 tự động hóa cái gì kiểm chứng được.** Với AI, ta viết được chương trình mà không bao giờ viết tay nổi: bằng cách mô tả mục tiêu (ví dụ độ chính xác phân loại, reward function) rồi tìm kiếm trong không gian chương trình bằng gradient descent để ra neural network làm tốt theo mục tiêu đó — đây là bài "Software 2.0" của ông từ trước. Trong paradigm mới này, đặc trưng dự đoán tốt nhất chuyển thành **verifiability**: nhiệm vụ có kiểm chứng được hay không. Nếu kiểm chứng được thì tối ưu được trực tiếp hoặc qua reinforcement learning, và neural network có thể được huấn luyện để làm cực kỳ tốt. *Tiêu chí thoát:* một task được coi là verifiable khi môi trường của nó thỏa cả 3 điều kiện:
- **resettable** — có thể bắt đầu một lần thử mới;
- **efficient** — có thể thử rất nhiều lần;
- **rewardable** — có quy trình tự động chấm điểm/reward cho từng lần thử cụ thể.

**Verifiability giải thích "jagged frontier" của LLM.** Nhiệm vụ càng verifiable thì càng dễ tự động hóa. Nhiệm vụ không verifiable thì chỉ còn trông chờ vào "neural net magic" của khả năng khái quát hóa — fingers crossed — hoặc các cách yếu hơn như imitation. Đó là lý do biên tiến bộ của LLM lởm chởm: các task verifiable tiến rất nhanh, có khi vượt cả chuyên gia hàng đầu (toán, code, lượng thời gian xem video, bất cứ thứ gì giống puzzle có đáp án đúng), trong khi các task khác tụt lại phía sau (sáng tạo, chiến lược, task kết hợp kiến thức thế giới thực, state, context và common sense).

**Hai câu tóm tắt của bài:**
- Software 1.0 easily automates what you can specify.
- Software 2.0 easily automates what you can verify.

Nhận xét thêm: khung này là "bản đồ" để đọc toàn bộ các bài Karpathy khác trong kho — bài "2025 LLM Year in Review" dùng chính verifiability để giải thích vì sao RLVR bùng nổ và vì sao benchmark mất độ tin cậy, còn bài "Sequoia Ascent 2026 summary" bổ sung thêm trục thứ hai (training attention) cho công thức capability. Nhận xét thêm: bài gốc rất ngắn và không đưa ví dụ chi tiết về cách xây môi trường verifiable cho một task cụ thể — phần Áp dụng dưới đây là suy ra từ khung của bài, không phải hướng dẫn của tác giả.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Trước khi giao một task cho agent, chấm verifiability của nó:** task có đáp án đúng/sai kiểm chứng tự động được không (test pass, output khớp expected, số liệu đo được)? Có reset được để thử lại không? Có chạy thử nhiều lần với chi phí chấp nhận được không? Nếu cả 3 đều "có" thì giao cho agent với kỳ vọng cao; nếu thiếu 1 trong 3 thì hạ kỳ vọng và tăng giám sát.
- [ ] **Bước 2 — Với task verifiable, đầu tư vào reward/check thay vì vào prompt dài:** viết test, checker, hoặc rubric chấm tự động trước khi cho agent làm — vì chính cái check đó là thứ giúp agent "luyện tập" và tự cải thiện qua nhiều vòng.
- [ ] **Bước 3 — Với task không verifiable (sáng tạo, chiến lược, quyết định cần context và common sense), đừng kỳ vọng agent tự làm đúng:** giữ con người làm người chấm — duyệt output theo taste và judgment, chia task lớn thành các bước con verifiable được rồi mới giao từng bước.
- [ ] **Bước 4 — Khi agent làm tốt một việc nhưng dở một việc tương tự, đừng kết luận "nó thông minh" hay "nó dốt" chung chung:** kiểm tra xem hai việc khác nhau ở verifiability — việc nào có môi trường resettable/efficient/rewardable thì agent sẽ giỏi hơn hẳn.
- [ ] **Bước 5 — Khi chọn domain để đầu tư (xây tool, xây eval, fine-tune), ưu tiên domain vừa có giá trị vừa verifiable:** đó là nơi agent cải thiện nhanh nhất theo thời gian, thay vì domain chỉ "trông giống" việc AI làm được.

## 4. Giới hạn

- Bài viết là một khung khái niệm ngắn, không phải nghiên cứu thực nghiệm — không có số liệu đo mức độ verifiability tương quan với hiệu quả tự động hóa ra sao, và ranh giới "verifiable" trong thực tế thường là một thang liên tục chứ không phải có/không.
- Verifiability là điều kiện cần cho việc huấn luyện tốt, không phải điều kiện đủ: task verifiable nhưng dữ liệu huấn luyện ít, reward bị game được, hoặc môi trường quá đắt để chạy nhiều lần thì agent vẫn làm dở — bản thân Karpathy sau này bổ sung thêm các trục khác (training attention, data coverage, economic value) trong bài "Sequoia Ascent 2026 summary".
- Khung này dự đoán *xu hướng* tự động hóa, không dự đoán *thời điểm*: một task verifiable vẫn có thể chưa tự động hóa được hôm nay vì hạ tầng, chi phí, hoặc vì chưa ai xây môi trường reward cho nó.

## 5. Nguồn

- Bài gốc: https://karpathy.bearblog.dev/verifiability/
- Tác giả: Andrej Karpathy
- Ngày đọc: 2026-11-20
- Ngày đăng bài gốc: 2025-11-17
- Bài đăng trên blog cá nhân của tác giả (Bear Blog). Bài liên quan cùng tác giả: "Software 2.0" (Medium, 2017) về Software 1.0/2.0; "2025 LLM Year in Review" và "Sequoia Ascent 2026 summary" dùng lại và mở rộng khung verifiability.
