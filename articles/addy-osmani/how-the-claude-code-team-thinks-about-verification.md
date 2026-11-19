---
title: "How the Claude Code team thinks about verification"
author: "Addy Osmani"
source_url: "https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/"
date_read: 2026-11-19
topic: review-va-chat-luong
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [claude-code]
status: distilled
---

# How the Claude Code team thinks about verification

## 1. Tóm tắt

Bài viết trên blog Claude developer (16/11/2026) mô tả cách team Claude Code nghĩ về verification — lớp kiểm chứng xem change có thật sự làm đúng việc nó nói là làm hay không. Khoảng 90% code của Claude Code được viết và review bởi Claude. Verification loop là building block để delegate nhiều hơn: không có nó, bạn chỉ chạy được một hai Claude song song; có nó, bạn chạy được hàng chục, hàng trăm Claude cùng lúc. Bài viết đi qua 3 loại test đáng đầu tư (E2E, property, differential), các failure mode cần tránh, và cách team vận hành verification như một hệ thống — từ skill `verify`, checklist 39 mục trigger theo diff, tới commit gate và eval đo recall của reviewer. Đáng đọc cho ai đang để agent viết code và thấy review tay không theo kịp volume, và là phần tiếp theo trực tiếp của bài "How the Claude Code team does code review" (cùng kho).

## 2. Ý chính

**Verification loop là điều kiện để delegate ở quy mô lớn.** Khi agent làm việc mà không có vòng kiểm chứng, mỗi task cần bạn đứng cạnh xem nó có làm đúng không. Khi có vòng kiểm chứng, agent tự chứng minh được công việc của mình và bạn chỉ xem evidence. Một grader riêng chấm output theo rubric đã cải thiện task success tới 10 điểm trên structured file generation. Verification từng đắt (cần người viết test, chạy benchmark), giờ rẻ hơn nhiều để yêu cầu — và test/benchmark chạy được như software, thường xuyên, không tốn thêm nhiều token. **Đóng vòng lặp:** dùng kết quả verification để cải thiện agent — ví dụ một failing log-privacy test dẫn tới một hook mới hoặc một rule trong `CLAUDE.md`.

**3 loại test đáng đầu tư (theo thứ tự ưu tiên).**

- **E2E — nếu chỉ chọn một loại, chọn E2E.** Khó bị lừa nhất, cho tiêu chí "done" dứt khoát, và khi fail thì nói rõ cái gì hỏng ở đâu thay vì chỉ nói có gì đó sai. Cho agent tay và mắt để chạy E2E: CDP (Chrome DevTools Protocol), simulator, API harness. Feature map dùng làm guide/rubric cho E2E — nó nói change phải làm được gì, agent check theo đó.

  ![So sánh unit test failure và E2E test failure: unit test chỉ cho timeout, E2E cho trace, screenshot và bước nào fail](assets/how-the-claude-code-team-thinks-about-verification/fig-a-e2e-vs-unit.png)

  *Hình gốc từ bài viết trên blog Claude developer.* Hình minh họa: bên trái, unit test fail chỉ cho `FAIL checkout.test.ts` và `Error: Timeout after 30s` — "Shooting blind. No step, no trace." Bên phải, E2E test fail cho trace (Register ✓, Add item to cart ✓, Checkout ✗, See confirmation page ○), screenshot trang checkout (Cart → Payment → Done, 1 item $24.00, "Payment form failed to load", nút "Place order" bị disable) và kết luận "WHAT STEP FAILED: Checkout: 'Place order' stayed disabled because the payment form never loaded" — "Screenshots, trace, and a description of what step failed."

- **Property test — bắt invariant mà unit test bỏ sót.** Test tính chất thay vì test ví dụ cụ thể: round-trip encoding, invariant kiểu "account balance can never become negative", idempotency, equivalence. Tool: fast-check cho JS/TS, Hypothesis cho Python, proptest cho Rust. Giá trị riêng: property test tạo edge case mà không mang bias của code gốc — nên hữu ích khi rewrite code mà spec đã drift khỏi implementation cũ. *Tiêu chí thoát:* invariant giữ đúng trên mọi input mà generator sinh ra; một counterexample là fail, không phải "test nhạy quá".
- **Differential test — dùng hệ thống cũ làm oracle.** Chạy cùng input qua hệ thống cũ và hệ thống mới, so output. Input lấy ngẫu nhiên hoặc sample từ production traffic. Normalize whitespace trước khi so, và giữ approved-change list cho những khác biệt đã được chấp nhận. *Tiêu chí thoát:* output khớp oracle, hoặc mọi khác biệt đều nằm trong approved-change list.

**Failure mode cần tránh.** Test flaky dạy agent thói quen chạy lại thay vì fix — và agent không được skip, retry hay sleep test flaky: phải tìm root cause, hoặc xóa test và ghi lại lý do. Test chậm làm mỗi batch ít test hơn và khó pinpoint lỗi hơn. Test nặng (E2E dài) nên chạy tốt nhất trước khi commit, không phải sau mỗi lần sửa nhỏ.

**Verification nghĩa là chạy change thật.** Không phải đọc diff và gật đầu. Team dùng Claude Chrome extension, iOS/Android MCP, computer use, hoặc chạy service local. Họ tạo một skill `verify` trong `.claude/skills/` mà Claude dùng trước khi commit — và đầu tư làm cho việc verify nhanh và đáng tin. Tác giả nói: "This is how we test nearly all changes at Anthropic."

**Test fail thì cần con người.** Claude tự fix, nhưng dừng sau 3 round và đưa cho human — không fix vòng vo mãi.

**Code owner tự viết check của mình.** Owner tinh chỉnh check tới khi nó flag đúng thứ owner sẽ flag; khi check kéo reviewer vào, nó phải nói được *tại sao*. Team có một checklist 39 mục về reliability, mỗi mục có trigger đọc được từ diff, một check, và incident/PR đứng sau nó — ví dụ mục "--resume loads old transcripts". Claude chỉ check các mục match diff, thường là 3–10 mục, không phải cả 39.

**Một reviewer, nhiều round — đừng stack reviewer.** Không xếp nhiều reviewer lên cùng một PR; tune reviewer chính cho tốt. `REVIEW.md` nói reviewer phải chú ý vào đâu. Mỗi pass xây trên context của các round trước và lỗi đã gặp — không review lại từ đầu như thể chưa biết gì.

**Change không được sửa check của chính nó.** Code Review đọc `REVIEW.md` từ base/default branch, không bao giờ từ PR đang review. Rule nào gate change phải nằm trên branch mà change không sửa được. Review là review cho commit cụ thể — một review pass trên commit cũ không có ý nghĩa gì khi code đã đổi. Check rẻ chạy trước. Claude chạy test/build/linter trước khi mở PR — có thể enforce bằng hook hoặc bằng `/goal` là "passing suite".

**Gate mới bắt đầu ở observe mode.** Commit được đóng dấu đã verify bằng cách nào, kể cả "none". Commit gate chặn commit chưa qua `/code-review` hoặc `/verify`, với 3 mode off/observe/enforce. Nếu bị block hai lần, lần tiếp theo được cho qua — để Claude không kẹt cứng.

**Test check của bạn trên thứ thật sự quan trọng.** Track 3 thứ: change đã merge rồi bị revert, change maintainer đã reject, và một tập clean cùng kích cỡ làm control chống over-flagging. Incident/revert eval: recreate trạng thái repo lúc incident, answer key là một câu mô tả bug, chỉ finding nào mô tả đúng bug mới được điểm. Tách tuning set khỏi fixed test set — tune trên tập này, đo trên tập kia để không overfit. Đo recall riêng cho 3 tầng: raw findings, sau verification, và final review. Thêm chiều importance: must-fix / should-fix / nit; Code Review tag Important/Nit/Pre-existing. Tune recall lên tới điểm mà cải thiện thêm sẽ overfit eval.

**Biến miss thành rule.** Từ comment review của con người và PR bị revert, trích pattern — nhưng chỉ khi pattern xuất hiện ở ≥2 PR và nhận diện được từ diff. Ba agent khác nhau cố gắng bác bỏ pattern đó; con người approve bằng một PR. Replay ba bug finder lên một incident PR: nếu ≥2 finder tìm ra bug thì bug đó detectable; nếu miss trên một diff nhỏ thì đó là gap đáng viết thành rule trong `REVIEW.md`. Và prune rule định kỳ — rule nào không còn bắt gì thì bỏ.

**Kết luận.** Coi verification layer như bất kỳ hệ thống nào khác: giữ nó ngoài tầm với của change mà nó phán xét, chấm điểm nó bằng những bug thật sự quan trọng, ghi lại bài học mỗi khi nó miss để không miss lần thứ hai, và prune để nó vẫn đáng chạy. Công việc của con người dịch chuyển: từ đọc mọi diff sang định nghĩa "done" là gì và review evidence.

Nhận xét thêm: bài này là phần tiếp theo của bài code review cùng team (cùng kho) — hai bài chia sẻ cùng một hệ thống (REVIEW.md, round cap 3, tag Important/Nit/Pre-existing) nhưng bài này đi sâu vào verification layer còn bài kia đi sâu vào review layer. Nhận xét thêm: con số "cải thiện tới 10 điểm" là kết quả nội bộ của Anthropic trên structured file generation, không phải benchmark độc lập; checklist 39 mục và skill `verify` là ví dụ cụ thể của team, team khác cần tự xây checklist của mình từ incident của chính mình.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Tạo skill `verify` trong `.claude/skills/`:** mô tả cách chạy change thật trong project của bạn (test, build, chạy service local, hoặc mở app qua browser/simulator); yêu cầu Claude dùng skill này trước khi commit, và show output thay vì nói "xong rồi".
- [ ] **Bước 2 — Nếu chỉ đầu tư một loại test, đầu tư E2E:** viết E2E cho flow chính (đăng nhập, checkout, flow quan trọng nhất của app); cho agent tay và mắt (CDP, simulator, API harness) để chạy được; dùng feature map làm rubric — E2E fail phải nói rõ bước nào fail, không chỉ "timeout".
- [ ] **Bước 3 — Thêm property test cho invariant:** liệt kê invariant của domain (số dư không âm, round-trip không mất dữ liệu, idempotency) và viết property test bằng fast-check / Hypothesis / proptest; dùng cho rewrite khi spec đã drift khỏi code cũ.
- [ ] **Bước 4 — Thêm differential test khi thay hệ thống cũ:** chạy cùng input qua cũ và mới, normalize whitespace, giữ approved-change list cho khác biệt đã chấp nhận.
- [ ] **Bước 5 — Cấm agent skip/retry/sleep test flaky:** rule rõ trong `CLAUDE.md` — test flaky phải tìm root cause, hoặc xóa test và ghi lại lý do; test chậm thì tách batch nhỏ hơn, test nặng chạy trước commit.
- [ ] **Bước 6 — Viết checklist reliability trigger theo diff:** bắt đầu từ incident và revert của chính team — mỗi mục có trigger đọc được từ diff, một check, và incident/PR đứng sau; Claude chỉ check mục match diff.
- [ ] **Bước 7 — Một reviewer, nhiều round:** không stack nhiều reviewer lên cùng PR; tune reviewer chính; `REVIEW.md` nói rõ chú ý vào đâu; mỗi pass xây trên round trước; failing test sau 3 round thì đưa cho human.
- [ ] **Bước 8 — Tách check khỏi change nó phán xét:** `REVIEW.md` và rule gate phải đọc từ base/default branch, không từ PR; review chỉ có giá trị cho đúng commit đã review; check rẻ chạy trước; enforce bằng hook hoặc `/goal` là passing suite trước khi mở PR.
- [ ] **Bước 9 — Gate mới bắt đầu ở observe mode:** đóng dấu commit đã verify bằng cách nào (kể cả "none"); khi enforce, cho phép lần thứ ba qua nếu đã bị block hai lần để agent không kẹt.
- [ ] **Bước 10 — Biến incident thành eval và miss thành rule:** recreate trạng thái repo lúc incident, answer key một câu; tách tuning set khỏi fixed test set; đo recall riêng cho raw findings, sau verification, và final review; pattern từ review/revert phải xuất hiện ≥2 PR và nhận diện được từ diff mới thành rule; prune rule định kỳ.
- [ ] **Bước 11 — Đóng vòng lặp:** mỗi lần verification fail thật, hỏi agent phải học gì — thêm hook, rule `CLAUDE.md`, hoặc check mới; và định nghĩa "done" bằng evidence (test pass, screenshot, trace) thay vì bằng lời agent nói.

## 4. Giới hạn

- Bài viết là mô tả nội bộ của team Claude Code tại Anthropic — số liệu (90% code do Claude viết/review, grader cải thiện tới 10 điểm) là tự báo cáo, không có phương pháp đo chi tiết và không phải benchmark độc lập.
- Bài gắn chặt với hệ sinh thái Claude Code (`verify` skill trong `.claude/skills/`, `/code-review`, `/verify`, `/goal`, `REVIEW.md`, Claude Chrome extension, iOS/Android MCP); dùng stack khác cần map lại từng mảnh ghép thay vì áp nguyên tên tool.
- E2E là loại test đắt nhất để viết và bảo trì — bài khuyên "nếu chỉ chọn một thì chọn E2E" trong bối cảnh team có hạ tầng chạy E2E nhanh và đáng tin; project nhỏ không có hạ tầng đó cần cân nhắc chi phí bảo trì E2E so với lợi ích.
- Bài không đề cập chi phí token/time của việc chạy verification loop liên tục (đặc biệt E2E và differential test trên production traffic sample) — khi scale lên hàng trăm agent song song, chi phí này cần được đo riêng.
- Checklist 39 mục và các con số về round (dừng sau 3 round, block hai lần thì cho qua lần ba) là cấu hình cụ thể của team; team khác cần tune theo incident và volume của mình.

## 5. Nguồn

- Bài gốc: https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-19
- Ngày đăng bài gốc: 2026-11-16
- Bài đăng trên Claude developer blog (claude.dev). Bài tóm tắt tham khảo: https://clauding.de/blog/how-the-claude-code-team-thinks-about-verification/ và https://tools.techbytes.app/posts/how-the-claude-code-team-thinks-about-verification/
- Bài liên quan cùng tác giả: "How the Claude Code team does code review" (trong cùng kho) — bài này là phần tiếp theo, đi sâu vào verification layer trong khi bài kia đi sâu vào review layer.
