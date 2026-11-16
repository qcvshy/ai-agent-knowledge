---
title: "The Agent Stack Bet"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/the-agent-stack-bet/"
date_read: 2026-11-16
topic: agent-skills
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, team]
tool: []
status: distilled
---

# The Agent Stack Bet

## 1. Tóm tắt

Hầu hết "production agent" ngày nay chạy được nhờ plumbing tự chế, session logic mong manh, tài khoản dịch vụ dùng chung và mô hình bảo mật dựa vào hy vọng — trong khi model và tool đã tốt lên rất nhiều. Tác giả cho rằng ngành đang chạm "stack ceiling": một khoảng trống về governance và reliability mà thế hệ hệ thống agentic tiếp theo không thể vượt qua nếu cứ prompt giỏi hơn. Bài viết đặt 4 cược kiến trúc mà mọi team nghiêm túc phải thực hiện trong 12 tháng tới: identity của agent, universal context, durable execution, và agent platform.

## 2. Ý chính

**Vấn đề gốc: excessive agency và governance debt.** Agent được trao quyền rộng để "làm cho xong", rồi tự phát hiện lúc runtime — trong production — rằng schema đã drift, API đã đổi, hoặc downstream trả về PII không được phép. Agent đánh dấu task "complete" trong khi để lại state bị hỏng; con người phát hiện vào thứ Hai. Tác giả gọi phần rủi ro bảo mật và audit âm thầm tích lũy này là *governance debt*: nó buộc team phải viết lại toàn bộ, thường ngay sau incident đầu tiên tới tai CISO. Đây không phải lỗi của người xây agent, mà lỗi của stack họ xây trên đó.

**Cược 1 — Agent identity phải đi từ application layer xuống platform layer.** Hầu hết agent ngày nay là "bóng ma": không có identity riêng, mượn service account, kế thừa OAuth token của con người, và "hứa" — trong code, trong prompt — là sẽ ở trong giới hạn. Trong môi trường enterprise thực sự, lời hứa trong prompt không phải là policy. Phân biệt cốt lõi: bolted-on security (middleware trước mỗi tool call, lịch sự yêu cầu agent ngoan — dễ bypass, tốn latency, vô hình với IAM hiện có) vs embedded security (identity riêng, không thể giả mạo, được nhận diện ở tầng network và platform; policy được enforce tại nguồn — agent chạm vào database không được phép thì connection không bao giờ mở). Làm đúng, đội agent từ "một hạm đội liability" trở thành workforce có quản lý: mọi hành động đều quy được trách nhiệm, mọi quyền đều audit được, mọi agent đều thu hồi được bằng một lệnh. **Tiêu chí thoát:** mỗi agent có identity riêng biệt; một agent thử truy cập resource ngoài quyền thì bị chặn ở tầng platform (không phải bị nhắc trong prompt); toàn bộ hành động truy vết được tới đúng agent.

**Cược 2 — Agent cần universal context, không phải scraped windows.** Context management hiện là một thứ thuế: team đốt phần lớn giờ kỹ thuật (và token) vào plumbing không tạo khác biệt — serialization tự chế, session store tự viết, memory layer tự làm — chỉ để agent không quên nhiệm vụ giữa chừng. Tệ hơn, context agent lấy được thường bị silo: agent trình duyệt chỉ thấy tab đang mở, desktop wrapper chỉ thấy file người dùng kéo vào; không bên nào suy luận được đồng thời trên CRM, ERP, data warehouse, ticketing system, transcript và project plan — nơi business thực sự sống. **Agent cần universal context tích hợp ở tầng platform.** Nếu không sửa điều này, tác giả cho rằng nên thành thật rằng trần của agentic AI chỉ là "spreadsheet autocomplete tốt hơn một chút". **Tiêu chí thoát:** agent truy cập được đồng thời nhiều hệ thống business mà không cần plumbing tự chế cho từng nguồn; context không bị mất giữa các bước của task nhiều bước.

**Cược 3 — Agent cần sống sót khi laptop đóng lại.** Tác giả phân biệt rõ: môi trường như Claude Code, OpenClaw đã có persistent task state, scheduled execution, multi-agent coordination, session dài sống sót sau disconnect — đó không còn là đồ chơi. Câu hỏi đã chuyển sang: agent có chạy được một tuần thay vì một giờ không? Có vượt qua 3 lần handoff, 2 lần credential rotation và một approval gate mà không cần người babysit session không? Công việc thứ Ba làm có audit được vào thứ Sáu bởi người không có mặt trong phòng không? Session sống sót sau WebSocket rớt chỉ là table stakes; mission sống sót cả quý mới là chuẩn enterprise cần. Thực tế: procurement workflow kéo dài nhiều tuần với hàng chục handoff, compliance audit chạy cả tháng, incident investigation sống lâu hơn 3 ca on-call. Hầu hết agent hiện nay chạm trần cứng — theo thời gian, theo token, hoặc theo governance — và khi chạm trần, mission thất bại, con người nhặt lại từ chỗ transcript dừng. Enterprise-grade autonomy cần durable, cloud-native execution với sàn cao hơn "session vẫn mở", cụ thể: state và checkpointing sống sót qua restart, disconnect, redeploy và đổi model version theo mặc định (không phải Redis local cộng lời cầu nguyện); context sống lâu hơn window (long-horizon memory, summarization, handoff giữa các agent instance); mission sống lâu hơn session (vẫn làm việc qua nhiều ngày, handoff, credential rotation, kèm audit trail); human-in-the-loop primitives hạng nhất để agent dừng lại xin phép làm điều mới thay vì lặng lẽ tự cho mình quyền. **Tiêu chí thoát:** task nhiều tuần hoàn thành mà không cần người can thiệp giữa chừng; mọi bước đều có audit trail xem lại được sau đó; agent tự dừng xin phép trước hành động mới thay vì tự quyết.

**Cược 4 — Agent cần platform.** Pattern buồn nhất tác giả thấy ở team mạnh: kỹ sư xuất sắc đốt bandwidth vào vấn đề stack không tạo khác biệt cho sản phẩm — custom memory, eval harness tự làm, observability tự viết, retry logic viết tay, tracing system gần như chạy được. Giá trị thật nằm ở domain reasoning và business logic — những phán đoán chỉ công ty đó, khách hàng đó, môi trường pháp lý đó mới có. Mọi thứ bên dưới nên là platform để *xây trên*, không phải plumbing để *tự xây*. Vì vậy sự trưởng thành của open primitives quan trọng ngay lúc này: open-source orchestration framework tồn tại để scaffolding không bị khóa sau roadmap của một vendor. Mô hình đã đúng với cloud compute, container và CI/CD — bắt đầu local trên open primitives, tốt nghiệp lên managed platform khi sẵn sàng scale — là mô hình agent platform cần sao chép. **Team phải prototype trên laptop bằng đúng building block sẽ chạy production, và vượt qua ranh giới đó mà không cần viết lại.** **Tiêu chí thoát:** chuyển từ prototype local sang production không cần rewrite; team không còn viết lại memory, eval hay observability cho mỗi dự án.

**Chân trời 5 năm.** Team vượt lên trong 5 năm tới không phải vì viết boilerplate giỏi hơn, mà vì chọn đúng agent foundation và dành giờ kỹ thuật cho vấn đề *chỉ họ mới giải được*. Mỗi tháng xây lại stack chung (identity, context, persistence, orchestration) là một tháng không dành cho logic làm agent đáng triển khai. Agent stack phải trở thành bài toán đã giải; câu hỏi duy nhất là muốn tự giải lại hay xây trên nền tảng được thiết kế cho agent từ đầu. Tác giả cược vào vế sau.

Nhận xét thêm: 4 cược này là dự báo chiến lược của tác giả, không phải kết quả thử nghiệm có số liệu — giá trị của chúng nằm ở việc dùng làm checklist đánh giá stack hiện tại, không phải bằng chứng rằng một platform cụ thể nào đã đạt được tất cả.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Audit identity:** liệt kê mọi agent đang chạy production và trả lời: mỗi agent có identity riêng không, hay đang mượn service account / OAuth token của người? Nếu là mượn chung, ghi vào backlog governance debt.
- [ ] **Bước 2 — Kiểm tra enforce tại nguồn:** thử cho agent chạm vào một resource ngoài quyền — nếu chỉ bị chặn bởi lời nhắc trong prompt hoặc middleware, đó là bolted-on; mục tiêu là policy enforce ở tầng platform (connection không mở).
- [ ] **Bước 3 — Đo thuế context:** ước lượng % giờ kỹ thuật và token team đang đốt cho serialization, session store, memory layer tự chế; nếu lớn, đó là tín hiệu cần universal context ở tầng platform thay vì thêm plumbing.
- [ ] **Bước 4 — Kiểm tra độ bền mission:** chọn một workflow thật kéo dài nhiều ngày (ví dụ procurement, audit) và kiểm tra agent có sống sót qua restart, disconnect, credential rotation và handoff không; ghi lại điểm gãy đầu tiên.
- [ ] **Bước 5 — Đặt approval gate:** với mọi hành động mới ngoài phạm vi đã duyệt, agent phải dừng lại xin phép thay vì tự quyết — kiểm tra bằng một task cố tình vượt phạm vi.
- [ ] **Bước 6 — Phân biệt product vs plumbing:** liệt kê các hệ thống tự xây (memory, eval, observability, retry, tracing) và hỏi từng cái: đây có phải thứ user trả tiền không? Nếu không, tìm open primitive hoặc managed platform thay thế trước khi viết thêm.
- [ ] **Bước 7 — Kiểm tra prototype-to-production:** lấy một prototype đang chạy local và thử đưa lên production — nếu cần rewrite, ghi lại ranh giới nào gây ra rewrite đó và lên kế hoạch loại bỏ nó.

## 4. Giới hạn

- Bài viết là luận điểm chiến lược, không kèm benchmark hay case study đo lường — các cược chưa được chứng minh bằng số liệu trong bài, chỉ bằng lập luận từ kinh nghiệm triển khai.
- 4 cược nhắm tới team enterprise chạy agent production; team nhỏ hoặc project solo chưa chạm trần governance có thể thấy phần identity và platform là quá sớm — ưu tiên nên theo mức độ đau thực tế.
- Tác giả nhắc tên Claude Code và OpenClaw như ví dụ về frontier đã tiến bộ, nhưng không đánh giá cụ thể platform nào đáp ứng đủ 4 cược; việc chọn platform vẫn cần đánh giá riêng.
- Bài viết không đề cập chi phí chuyển đổi: di dời sang platform mới hoặc tách identity ra khỏi application layer là công việc lớn, cần cân nhắc với governance debt hiện tại thay vì làm ngay vì sợ hãi.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/the-agent-stack-bet/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-04-18
