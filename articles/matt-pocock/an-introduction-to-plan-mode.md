---
title: "An Introduction To Plan Mode"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/plan-mode-introduction"
date_read: 2026-11-26
topic: loop-va-dieu-phoi
source: matt-pocock
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# An Introduction To Plan Mode

## 1. Tóm tắt

Bài viết trên AI Hero của Matt Pocock (đăng 09/01/2026) giới thiệu **plan mode** — chế độ làm việc với AI coding agent trong đó bạn lặp lại với agent về yêu cầu **trước khi viết bất kỳ dòng code nào**: agent khám phá codebase, hỏi làm rõ, xây context, rồi mới xuất một plan từng bước; khi bạn hài lòng với plan thì thoát plan mode và cho agent thực thi. Luận điểm trung tâm: plan mode hiệu quả không phải chỉ nhờ bản plan, mà nhờ **context window được nạp sẵn** trong lúc lập kế hoạch — khi bắt đầu code, agent đã đọc đúng file cần sửa và hiểu cấu trúc project, nên ít đoán mò và ít lỗi hơn.

**Lưu ý quan trọng — tác giả đã đổi ý sau khi viết bài:** ở đầu bài có một bản update: Pocock viết bài vào tháng 01/2026, nhưng sau đó **không còn dùng plan mode nữa** — vì plan mode ít hỏi làm rõ, vội kết luận, và vội tạo ra một plan quá lớn mà hầu hết mọi người không đọc. Giờ ông chỉ trò chuyện với agent như với đồng nghiệp, bằng skill **/grill-with-docs**: skill phỏng vấn bạn về thứ muốn xây và ghi lại các quyết định trong lúc trò chuyện. Ý cốt lõi của bài vẫn giữ nguyên — **thống nhất với agent trước khi viết code** — nhưng cách làm của ông giờ là grilling, không phải plan mode. Note này giữ cả hai lớp: nội dung bài gốc (tháng 01/2026) và bản update của chính tác giả, để không đọc lệch lời khuyên.

## 2. Ý chính

**Plan mode là gì và bật như thế nào.** Trong Claude Code, bắt đầu bằng `--permission-mode plan` hoặc gõ `/plan` trong session để vào chế độ hạn chế. Bảng quyền hạn trong plan mode: đọc file, khám phá codebase, phân tích code — được; sửa file, chạy lệnh, chạy test — không được. Agent khám phá repo, hỏi câu hỏi làm rõ, rồi xuất một plan từng bước. Khi bạn hài lòng với plan thì thoát plan mode và để agent thực thi. Bài dùng ví dụ Claude Code xuyên suốt (đây là nơi tác giả phát hiện plan mode), nhưng cho biết plan mode đã có ở các AI coding agent khác — kiểm tra docs của tool mình dùng.

**Vòng lặp 4 bước.** (1) Đọc yêu cầu cho agent — có thể ở mức cao ("add user auth") hoặc cụ thể ("refactor `handleSubmit` trong `LoginForm.tsx`"). (2) Vào plan mode. (3) Lặp lại cho tới khi có plan làm bạn hài lòng. (4) Thoát plan mode và cho agent thực thi. Với feature lớn, có thể mất tới **một giờ trong plan mode** trước khi viết code.

**Vì sao plan mode hiệu quả: context được nạp trước, không phải chỉ nhờ bản plan.** Thường thì bạn không xóa context window giữa lúc lập kế hoạch và lúc thực thi — nghĩa là khi agent bắt đầu code, nó đã có sẵn mọi file và context liên quan từ giai đoạn lập kế hoạch. Đây mới là lý do plan mode hoạt động: không chỉ là bản plan, mà là **priming context của agent**. Ngoại lệ là plan nhiều phase (multi-phase), khi feature lớn được tách thành từng chu kỳ lập kế hoạch/thực thi riêng — bài không đi sâu, chỉ gợi ý khám phá khi đã quen vòng lặp cơ bản.

**Dùng dictation (đọc thành tiếng) thay vì gõ.** Tác giả khuyên dùng dictation vì nó cho phép tuôn ý tưởng nhanh hơn mọi cách nhập khác. Ông dùng **Wispr Flow** trên Windows và **Superwhisper** trên Mac. Điểm mấu chốt: AI không cần input đúng ngữ pháp — nhất là trong plan mode, agent sẽ viết lại prompt của bạn; dictation lộn xộn, kiểu dòng ý thức (stream-of-consciousness) vẫn ổn, vì những input sai ngữ pháp ở đầu lịch sử hội thoại không còn quan trọng một khi agent đã tinh chỉnh chúng thành plan.

**Plan mode là forcing function cho yêu cầu cụ thể.** Agent chỉ làm việc được với thứ có trong context window: chưa đọc file thì không sửa tốt được, chưa hiểu cấu trúc project thì sẽ đoán sai vị trí đặt code. Plan mode **xây context window đó trước khi viết code**: agent khám phá codebase, đọc các file sẽ cần sửa, phát hiện các phần kết nối với nhau ra sao. Bản plan cũng quan trọng: nó cho agent một bộ chỉ dẫn rõ ràng để làm theo trong lúc thực thi, thay vì vừa làm vừa tự nghĩ — giữa file đã load và các bước rõ ràng, nhiều failure mode đã bị loại bỏ. Chất lượng code tăng rõ rệt khi agent biết chính xác nó đang làm việc với cái gì.

**Bạn không biết mình muốn gì cho tới khi nhìn thấy nó.** Điều này đúng với khách hàng, và đúng với chính bạn — đừng tự lừa rằng mình đã rõ ràng hoàn toàn trước khi bắt đầu. **Plan mode cho bạn prototype trước khi chạm vào code**: lặp lại với agent về thứ đang xây — thảo luận tradeoff, kiểm chứng giả định, bắt edge case — tất cả trước khi một dòng code tồn tại. Đây là quy trình bạn vẫn làm với đồng nghiệp, chỉ nhanh hơn. Plan mode cũng ép bạn diễn đạt điều mình muốn đủ rõ để người khác có thể implement — và thường thì, trong lúc giải thích, bạn phát hiện ra mình thực ra muốn thứ hơi khác.

**Tùy chỉnh plan mode qua AGENTS.md.** Bạn có thể tùy chỉnh cách Claude Code hành xử bằng file `AGENTS.md` ở root project, và bài đưa 3 mẹo làm plan mode hiệu quả hơn: (1) **Plan không nên dài như tiểu thuyết** — bảo agent hy sinh ngữ pháp vì súc tích: "When writing plans, be extremely concise. Sacrifice grammar for the sake of concision." — để plan dễ quét mắt và giữ tập trung vào thứ quan trọng. (2) **Cuối mỗi plan, liệt kê các câu hỏi chưa giải quyết** — bảo agent hỏi về edge case, error handling và yêu cầu chưa rõ trước khi tiếp tục. (3) **Kết thúc mọi plan bằng danh sách đánh số các bước cụ thể** — đặt ở cuối cùng để khi đọc terminal từ dưới lên, bạn thấy ngay thứ cần làm.

**Khi nào không cần plan mode.** Đôi khi câu trả lời là có: nếu bạn biết repo như lòng bàn tay và thấy ngay giải pháp, có lẽ code trực tiếp sẽ nhanh hơn. Nhưng plan mode không chỉ là tốc độ trên địa hình quen thuộc — nó **mở rộng tầm với**: khi vào codebase lạ, hoặc khi cần suy nghĩ về yêu cầu trước khi lao vào, plan mode là thiết yếu, giúp bạn đóng góp ở những nơi trước đây không làm được.

**Ba lý do tác giả dùng plan mode cho mọi thứ (theo bài gốc).** (1) **Tool ngày càng tốt** — tốc độ là một trong những mặt tool cải thiện nhanh nhất; mỗi lần dùng plan mode, bạn xây trực giác về AI làm được gì và cách truyền đạt yêu cầu cho nó, và kỹ năng đó tích lũy dần. (2) **Ít mệt mỏi tinh thần** — tập trung vào quyết định cấp cao tốn ít não hơn sửa lỗi cú pháp và đuổi theo type mismatch; làm được nhiều hơn với ít kiệt sức hơn. (3) **AI là rubber duck tốt nhất** — hiểu codebase ngay lập tức và có mặt 24/7; plan mode ép bạn diễn đạt điều mình muốn, và điều đó làm bạn giỏi xây phần mềm hơn — cả chất lượng code lẫn sản lượng của tác giả đều tăng từ khi dùng plan mode. Câu hỏi không phải "làm thế này có chậm hơn ngay lúc này không?" mà là "bạn đang tối ưu cho cái gì?" — nếu tối ưu cho học hỏi, giảm mệt mỏi và hiệu quả dài hạn thì plan mode thắng, ngay cả khi về mặt kỹ thuật bạn code nhanh hơn một mình.

**Bản update của tác giả: bỏ plan mode, chuyển sang grilling.** Sau khi viết bài, Pocock đổi cách làm: không dùng plan mode nữa vì nó ít hỏi làm rõ, vội kết luận, và vội tạo ra một asset — một plan quá lớn mà hầu hết mọi người không đọc. Thay vào đó ông trò chuyện với agent như với đồng nghiệp, dùng skill **/grill-with-docs**: skill phỏng vấn bạn về thứ muốn xây và ghi lại các quyết định trong lúc trò chuyện. Ý cốt lõi của bài vẫn giữ nguyên — thống nhất với agent trước khi viết code — nhưng grilling mới là cách ông làm việc đó bây giờ.

Nhận xét thêm: bản update này làm bài viết trở nên đáng tin hơn, không kém đi — tác giả công khai rút lại lời khuyên "dùng plan mode cho mọi thứ" của chính mình. Nhận xét thêm: 3 mẹo AGENTS.md trong bài (plan súc tích, liệt kê câu hỏi chưa giải quyết, kết thúc bằng danh sách bước cụ thể) vẫn áp dụng được cho grilling, vì chúng đều phục vụ cùng một mục tiêu: quyết định được ghi lại rõ ràng trước khi code. Nhận xét thêm: "grill" ở đây là cùng một skill mở đầu flow trong note "Skills for Real Engineers" (grill → spec → tickets → implement → code-review → retro) — bài này giải thích vì sao bước grill tồn tại: thống nhất trước khi viết code, thay vì để agent tự đoán.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Task tiếp theo, thử vòng lặp plan trước khi code:** đọc yêu cầu cho agent (nói to bằng dictation cũng được, không cần đúng ngữ pháp), vào plan mode bằng `/plan` hoặc `--permission-mode plan`, rồi lặp lại cho tới khi plan làm bạn hài lòng.
- [ ] **Bước 2 — Kiểm tra context trước khi thoát plan mode:** agent đã đọc đúng các file sẽ sửa chưa, đã hỏi làm rõ edge case và error handling chưa — nếu chưa, hỏi thêm trước khi cho thực thi, đừng xóa context giữa hai giai đoạn.
- [ ] **Bước 3 — Thêm 3 quy tắc vào AGENTS.md của repo:** plan cực kỳ súc tích, hy sinh ngữ pháp vì súc tích; cuối mỗi plan liệt kê câu hỏi chưa giải quyết (edge case, error handling, yêu cầu chưa rõ); kết thúc plan bằng danh sách đánh số các bước cụ thể, đặt ở cuối cùng.
- [ ] **Bước 4 — Với feature lớn, chia multi-phase:** mỗi phase một vòng plan → execute riêng, thay vì một plan khổng lồ cho toàn bộ feature.
- [ ] **Bước 5 — Thử cách mới của tác giả và so sánh:** thay vì plan mode, trò chuyện với agent như đồng nghiệp (grill) — dùng skill /grill-with-docs nếu có — rồi xem cách nào cho ra quyết định mà bạn thực sự đọc và dùng; giữ cách thắng, bất kể bài gốc khuyên gì.
- [ ] **Bước 6 — Biết khi nào bỏ qua plan mode:** nếu biết repo rõ và thấy ngay giải pháp, cứ code trực tiếp; dành plan mode (hoặc grill) cho codebase lạ hoặc yêu cầu chưa rõ.
- [ ] **Bước 7 — Dùng dictation cho bước đọc yêu cầu:** thử Wispr Flow (Windows) hoặc Superwhisper (Mac) để tuôn ý tưởng nhanh hơn gõ; đừng sửa ngữ pháp trước khi nói, agent sẽ viết lại prompt.

## 4. Giới hạn

- Lời khuyên "dùng plan mode cho mọi thứ, kể cả bug fix nhỏ" đã bị chính tác giả rút lại trong bản update đầu bài — note này giữ cả hai lớp (bài gốc tháng 01/2026 + update sau đó) để không đọc lệch; đừng trích câu "dùng cho mọi thứ" mà bỏ qua phần tác giả đã đổi ý.
- Bài dùng ví dụ Claude Code xuyên suốt; plan mode ở tool khác có thể khác tên gọi và cách bật — kiểm tra docs của tool mình dùng trước khi áp dụng lệnh `/plan` hay `--permission-mode plan`.
- Con số "một giờ trong plan mode cho feature lớn" là kinh nghiệm cá nhân của tác giả, không phải chuẩn đo được; thời gian hợp lý tùy độ lớn feature và độ quen thuộc với codebase.
- Bài viết không có hình/diagram: toàn bộ nội dung là text, một bảng quyền hạn (đọc/khám phá/phân tích được; sửa file/chạy lệnh/chạy test không được) và code block — không có hình nào để nhúng hay mô tả.
- Hai tool dictation (Wispr Flow, Superwhisper) là gợi ý của tác giả, chưa được kiểm chứng độc lập trong note này; giá và tính năng có thể đã đổi từ khi bài đăng.
- Skill /grill-with-docs được nhắc trong bản update nhưng bài không mô tả chi tiết cách dùng — xem note "Skills for Real Engineers" trong kho để biết flow grill → spec → tickets → implement → code-review → retro.
- Bài đăng 09/01/2026; plan mode và các skill liên quan vẫn đang biến động nhanh — cách làm hiện tại của tác giả (grilling) có thể lại đổi nữa, nên coi đây là một điểm trong hành trình, không phải kết luận cuối cùng.

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/plan-mode-introduction — đăng 09/01/2026. Đọc toàn văn ngày 26/11/2026 (154 dòng, gồm text, bảng quyền hạn và code block; không có hình/diagram trong bài).
- Bản update ở đầu bài gốc (tác giả viết tháng 01/2026, sau đó không còn dùng plan mode, chuyển sang skill /grill-with-docs) đã được đưa vào note — xem mục 1 và mục 2.
- Bài liên quan cùng tác giả trong kho: "A Complete Guide To AGENTS.md" (các mẹo AGENTS.md trong bài này là ứng dụng trực tiếp của nguyên tắc instruction budget trong bài đó), "Skills for Real Engineers" (skill /grill-with-docs là bước mở đầu của flow grill → spec → tickets → implement → code-review → retro).
