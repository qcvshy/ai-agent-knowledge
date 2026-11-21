---
title: "Karpathy-inspired Claude Code Guidelines"
author: "multica-ai (dựa trên Andrej Karpathy)"
source_url: "https://github.com/multica-ai/andrej-karpathy-skills"
date_read: 2026-11-21
topic: agent-skills
source: andrej-karpathy
type: checklist
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code, Cursor]
status: distilled
---

# Karpathy-inspired Claude Code Guidelines

## 1. Tóm tắt

Một file `CLAUDE.md` duy nhất (~2,4 KB) của repo multica-ai/andrej-karpathy-skills (234.761 stars tính tới 21/11/2026) đúc kết các quan sát của Andrej Karpathy về lỗi thường gặp khi viết code bằng LLM thành 4 nguyên tắc hành vi cho coding agent: nghĩ trước khi code, đơn giản trước tiên, sửa đúng chỗ cần sửa, và làm việc theo mục tiêu kiểm chứng được. Kèm theo file là README giải thích nguồn gốc, EXAMPLES.md với ví dụ đúng/sai cho từng nguyên tắc, và phiên bản đóng gói thành Claude Agent Skill (`skills/karpathy-guidelines`) cùng rule cho Cursor. Lưu ý xuất xứ: Karpathy không viết file này; tác giả repo (multica-ai, trước đây là forrestchang) viết dựa trên một bài đăng trên X của Karpathy.

## 2. Ý chính

**Gốc rễ: 3 nhóm lỗi Karpathy quan sát thấy ở LLM khi viết code.** Model tự ý giả định rồi chạy theo giả định đó mà không kiểm tra; không quản lý sự mơ hồ của mình, không hỏi làm rõ, không nêu mâu thuẫn hay trade-off, không phản biện khi đáng ra phải phản biện. Model thích làm code và API phức tạp, phình abstraction, không dọn dead code — viết 1.000 dòng trong khi 100 dòng là đủ. Model đôi khi sửa/xóa comment và code mà nó chưa hiểu đủ, dù không liên quan tới task.

**4 nguyên tắc, mỗi nguyên tắc khắc phục một nhóm lỗi:**

1. **Think Before Coding — đừng giả định, đừng giấu sự mơ hồ, hãy nêu trade-off.** Trước khi code: nêu rõ giả định, không chắc thì hỏi; có nhiều cách hiểu thì trình bày các cách hiểu ra, đừng tự chọn trong im lặng; có cách đơn giản hơn thì nói ra và phản biện khi cần; chỗ nào chưa rõ thì dừng lại, gọi tên điểm mơ hồ rồi hỏi. *Ví dụ trong EXAMPLES.md:* yêu cầu "thêm tính năng export dữ liệu user" — bản sai tự ý export toàn bộ user ra file với định dạng và field tự chọn; bản đúng hỏi trước về phạm vi (toàn bộ hay lọc?), hình thức (file tải về, job nền hay API?), field nào (có field nhạy cảm?), khối lượng bao nhiêu.

2. **Simplicity First — code tối thiểu giải quyết đúng vấn đề, không làm gì mang tính suy đoán.** Không thêm tính năng ngoài yêu cầu; không tạo abstraction cho code chỉ dùng một lần; không thêm "linh hoạt" hay "cấu hình được" khi không ai yêu cầu; không xử lý lỗi cho trường hợp không thể xảy ra; viết 200 dòng trong khi 50 dòng là đủ thì viết lại. *Câu hỏi kiểm tra:* "một senior engineer có nói chỗ này phức tạp quá không?" — nếu có thì đơn giản hóa. *Ví dụ:* tính giảm giá chỉ cần một hàm `amount * percent / 100`, không cần Strategy pattern với abstract class, config dataclass và 30 dòng setup.

3. **Surgical Changes — chỉ đụng vào thứ bắt buộc, chỉ dọn rác do chính mình tạo ra.** Khi sửa code có sẵn: đừng "cải thiện" code, comment hay format ở cạnh; đừng refactor thứ không hỏng; giữ nguyên style hiện có dù mình thích kiểu khác; thấy dead code không liên quan thì nhắc, đừng xóa. Nếu thay đổi của mình tạo ra phần thừa (import, biến, hàm không còn dùng) thì xóa phần thừa đó; dead code đã có từ trước thì để yên trừ khi được yêu cầu. *Tiêu chí thoát:* mọi dòng thay đổi đều truy được trực tiếp về yêu cầu của user. *Ví dụ:* sửa bug "email rỗng làm crash validator" thì chỉ sửa đúng nhánh xử lý email rỗng, không thêm validation username, không đổi quote style, không gắn type hint.

4. **Goal-Driven Execution — định nghĩa tiêu chí thành công, lặp cho tới khi kiểm chứng được.** Biến yêu cầu mệnh lệnh thành mục tiêu kiểm chứng được: "thêm validation" thành "viết test cho input không hợp lệ rồi làm cho test pass"; "sửa bug" thành "viết test tái hiện bug rồi làm cho test pass"; "refactor X" thành "đảm bảo test pass trước và sau". Với task nhiều bước, nêu kế hoạch ngắn, mỗi bước kèm cách kiểm chứng (`[Bước] → verify: [cách kiểm tra]`). Tiêu chí thành công rõ giúp agent tự lặp độc lập; tiêu chí mơ hồ ("làm cho nó chạy được") thì cứ phải hỏi lại liên tục. *Ví dụ:* thêm rate limiting thì làm từng bước, mỗi bước kiểm chứng được và deploy được riêng — giới hạn in-memory một endpoint trước (test 100 request, 10 đầu pass còn lại 429), rồi mới tách middleware, rồi mới thêm Redis, rồi mới thêm cấu hình.

**Đánh đổi nêu rõ ngay trong file:** các nguyên tắc thiên về thận trọng hơn tốc độ; với task đơn giản thì dùng phán đoán, không áp máy móc.

**Dấu hiệu các nguyên tắc đang hiệu quả:** ít thay đổi thừa trong diff, ít phải viết lại vì phức tạp hóa, và câu hỏi làm rõ đến trước khi code thay vì sau khi đã sai.

Nhận xét thêm: nguyên tắc 4 nối thẳng với khung verifiability trong bài "Verifiability" của Karpathy (cùng kho) — tiêu chí thành công càng kiểm chứng được (resettable, efficient, rewardable) thì agent càng tự lặp được mà không cần người can thiệp. Nhận xét thêm: bản chất của file này là "skill" dạng hướng dẫn hành vi, khác với 3 bài Karpathy đã chắt lọc trước đó (đều là bài viết phân tích); giá trị của nó nằm ở tính áp dụng ngay — copy một file vào repo là dùng được.

## 3. Áp dụng thế nào

- [ ] **Cài đặt (chọn một cách):** cài làm Claude Code plugin (`/plugin marketplace add` rồi `/plugin install`, xem README để lấy lệnh đúng), hoặc copy `CLAUDE.md` vào gốc project (project mới tải trực tiếp, project cũ append vào file hiện có), hoặc dùng rule Cursor đi kèm trong `.cursor/rules/`.
- [ ] **Gộp với hướng dẫn riêng của project:** file ghi rõ "merge with project-specific instructions as needed" — giữ nguyên 4 nguyên tắc chung, thêm phần riêng (stack, quy ước, lệnh test) của project mình vào cùng file.
- [ ] **Dùng 4 nguyên tắc làm checklist review diff của agent:** trước khi chấp nhận một diff, kiểm tra — có dòng nào không truy được về yêu cầu không (nguyên tắc 3)? Có abstraction hay tính năng thừa không (nguyên tắc 2)? Agent có tự chọn một cách hiểu mơ hồ mà không hỏi không (nguyên tắc 1)? Task có tiêu chí kiểm chứng rõ không (nguyên tắc 4)?
- [ ] **Khi giao task cho agent, viết yêu cầu theo nguyên tắc 4:** thay vì "sửa hệ thống đăng nhập", nêu vấn đề cụ thể + tiêu chí pass ("đổi mật khẩu thì session cũ phải hết hiệu lực — viết test tái hiện trước").
- [ ] **Với task đơn giản thì nới lỏng:** file tự nêu trade-off thận trọng > tốc độ; đừng bắt agent hỏi làm rõ cho những việc hiển nhiên.

## 4. Giới hạn

- Karpathy không phải tác giả của file này; ông chỉ là nguồn quan sát. Bài đăng X gốc không mở trực tiếp được (x.com chặn), nội dung bài đăng trong note này lấy theo trích dẫn trong README của repo — chưa đối chiếu từng câu với bài gốc.
- Các ví dụ trong EXAMPLES.md là minh họa do tác giả repo viết, không phải ví dụ của Karpathy; chúng đúng cho Python và workflow phổ biến, chưa chắc khớp mọi ngôn ngữ hay codebase.
- Lệnh cài đặt trong README vẫn dùng tên owner cũ `forrestchang` (repo đã đổi tên thành `multica-ai`); chưa kiểm chứng lệnh marketplace/curl với tên mới có chạy không — khi cài nên kiểm tra lại tên repo hiện tại.
- Thiên về thận trọng nên có thể làm chậm task nhỏ nếu áp cứng nhắc; file tự thừa nhận trade-off này.
- Số star (234.761) và nội dung repo là tại ngày 21/11/2026; repo không cập nhật từ 20/04/2026 (commit gần nhất "Sync Chinese README with English version", 2c60614, kiểm tra qua trang commits ngày 21/11/2026) nên nội dung có thể đã cũ so với thực hành hiện tại.
- Giấy phép: README ghi MIT và frontmatter của SKILL.md cũng ghi MIT, nhưng danh sách file gốc đọc ngày 21/11/2026 không có file LICENSE — muốn dùng lại trong project thương mại thì kiểm tra lại giấy phép trước.

## 5. Nguồn

- Repo (nguồn chắt lọc chính): https://github.com/multica-ai/andrej-karpathy-skills — tên cũ forrestchang/andrej-karpathy-skills; 234.761 stars, 23.302 forks, tạo 27/01/2026, commit gần nhất 20/04/2026 (2c60614); README ghi MIT (không có file LICENSE trong danh sách file gốc).
- Bài đăng gốc của Karpathy (nguồn của các quan sát): https://x.com/karpathy/status/2015883857489522876 — không mở trực tiếp được; trích dẫn lấy từ README của repo.
- Các file đã đọc toàn văn ngày 21/11/2026: CLAUDE.md, README.md, EXAMPLES.md, skills/karpathy-guidelines/SKILL.md (cùng 4 nguyên tắc, đóng gói thành Claude Agent Skill).
