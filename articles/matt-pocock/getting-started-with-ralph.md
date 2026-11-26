---
title: "Getting Started With Ralph"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/getting-started-with-ralph"
date_read: 2026-11-26
topic: loop-va-dieu-phoi
source: matt-pocock
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code, Docker]
status: distilled
---

# Getting Started With Ralph

## 1. Tóm tắt

Bài hướng dẫn trên AI Hero của Matt Pocock (đăng 08/01/2026) về **Ralph** — kỹ thuật chạy AI coding agent trong một vòng lặp, do Geoffrey Huntley nghĩ ra (đặt tên theo Ralph Wiggum trong The Simpsons). Thay vì ra lệnh một lần rồi ngồi canh, bạn chạy cùng một prompt lặp đi lặp lại: agent tự chọn task tiếp theo từ một PRD (Product Requirements Document), làm xong thì commit, rồi vòng lặp lại chạy từ đầu — bạn quay lại sau thì đã có code chạy được. Bài viết đi theo đúng trình tự xây vòng lặp đầu tiên của bạn: cài Claude Code, chạy trong Docker sandbox, viết PRD bằng plan mode, chạy thử một lần có người giám sát (human-in-the-loop), rồi mới bọc thành vòng lặp AFK (away from keyboard) với giới hạn số lần lặp và một tín hiệu hoàn thành `<promise>COMPLETE</promise>`. Thông điệp cuối: Ralph chỉ là một vòng lặp — sự đơn giản đó làm nó tùy biến được vô hạn: đổi nguồn task, đổi đầu ra, đổi cả loại vòng lặp.

## 2. Ý chính

**1. Ralph là gì: cùng một prompt, chạy lặp lại, agent tự chọn việc.** Ralph là kỹ thuật chạy AI coding agent trong một loop: bạn chạy cùng một prompt nhiều lần; AI tự chọn task của nó từ một PRD; nó commit sau mỗi feature; bạn quay lại sau thì có code đang chạy. Điểm khác với chat một lần: công việc không dừng khi agent trả lời xong một lượt — vòng lặp tiếp tục cho tới khi PRD hoàn thành hoặc hết số lần lặp cho phép. Tên gọi lấy từ Ralph Wiggum vì agent cứ thử đi thử lại cho tới khi xong việc.

**2. Hai mảnh ghép cần cài: Claude Code và Docker Desktop.** Bài viết dùng Claude Code (CLI agentic coding của Anthropic) và Docker Desktop. Cài Claude Code bằng native binary (`curl -fsSL https://claude.ai/install.sh | bash`, nếu báo `command not found: claude` thì thêm `$HOME/.local/bin` vào PATH) hoặc qua npm (`npm i -g @anthropic-ai/claude-code`), rồi chạy `claude` để đăng nhập tài khoản Anthropic. Docker Desktop cho phép chạy Claude Code trong một sandbox biệt lập: AI có thể chạy lệnh, cài package, sửa file mà không chạm vào máy local của bạn. Cần Docker Desktop 4.50+, chạy `docker sandbox run claude`; lần đầu chạy sẽ đăng nhập Anthropic và credentials được lưu trong một Docker volume. Ba lợi ích của sandbox mà bài viết nêu: thư mục làm việc được mount ở cùng đường dẫn trong container; git config được inject tự động để commit ghi đúng tác giả; một sandbox cho mỗi workspace, state được giữ lại giữa các lần chạy.

**3. PRD định nghĩa đích đến, progress.txt ghi lại những gì đã xong.** Ralph cần một PRD để chọn task. Bạn có thể viết tay, nhưng nhanh hơn là dùng plan mode của Claude: chạy `claude`, bấm `shift-tab` để vào plan mode, lặp lại với plan cho tới khi hài lòng, rồi bảo Claude lưu nó thành `PRD.md`. Tạo thêm một file tiến độ trống: `touch progress.txt`. PRD định nghĩa end state; progress file theo dõi những gì đã làm. Mỗi lần lặp, Claude đọc cả hai file, tìm item chưa check tiếp theo, implement nó, rồi cập nhật progress. PRD có thể ở bất kỳ định dạng nào — markdown checklist, JSON, plain prose — điều quan trọng là scope rõ ràng và agent tách được từng task riêng lẻ. Bài viết chỉ sang bài "11 tips for AI coding with Ralph" cho các mẹo viết PRD tốt hơn.

**4. Chạy thử một lần có người giám sát trước khi đi AFK.** Trước khi chạy fully AFK, hãy bắt đầu với human-in-the-loop Ralph: bạn chạy script, xem nó làm gì, rồi chạy lại. Việc này xây trực giác về cách vòng lặp vận hành. Tạo `ralph-once.sh`:

```bash
#!/bin/bash
claude --permission-mode acceptEdits "@PRD.md @progress.txt \
1. Read the PRD and progress file. \
2. Find the next incomplete task and implement it. \
3. Commit your changes. \
4. Update progress.txt with what you did. \
ONLY DO ONE TASK AT A TIME."
```

Các thành phần chính: `--permission-mode acceptEdits` tự chấp nhận sửa file để vòng lặp không bị kẹt; `@PRD.md` chỉ Claude tới file yêu cầu; `@progress.txt` theo dõi công việc đã hoàn thành giữa các lần chạy; `ONLY DO ONE TASK` ép commit nhỏ, tăng dần. Cho quyền thực thi (`chmod +x ralph-once.sh`), chạy `./ralph-once.sh`, xem Claude làm gì, kiểm tra commit, rồi chạy lại.

**5. Vòng lặp AFK: giới hạn số lần lặp và tín hiệu hoàn thành.** Khi đã quen với human-in-the-loop Ralph, bọc nó trong một vòng lặp: script `afk-ralph.sh` nhận số lần lặp làm tham số (`$1`), dùng `set -e` để thoát khi gặp lỗi, và mỗi lần lặp chạy `docker sandbox run claude --permission-mode acceptEdits -p "@PRD.md @progress.txt ..."` với 5 bước: tìm task ưu tiên cao nhất và implement; chạy test và type check; cập nhật PRD với những gì đã làm; append tiến độ vào progress.txt; commit thay đổi. Chỉ làm một task duy nhất mỗi lần; nếu PRD hoàn thành thì output `<promise>COMPLETE</promise>`. Cờ `-p` chạy Claude ở print mode — không tương tác, output ra stdout — để script bắt được kết quả và kiểm tra tín hiệu hoàn thành; nếu thấy `<promise>COMPLETE</promise>` thì in "PRD complete after $i iterations" và thoát. Chạy `./afk-ralph.sh 20` rồi đi pha cà phê, quay lại thì đã có các commit.

**6. Ralph chỉ là một vòng lặp — tùy biến được vô hạn.** Tác giả nhấn mạnh sự đơn giản này làm Ralph tùy biến vô hạn. Bạn có thể đổi nguồn task: thay vì PRD local, kéo task từ GitHub Issues, Linear, hoặc beads — agent vẫn tự chọn việc làm, bạn chỉ đổi nơi danh sách nằm. Bạn có thể đổi đầu ra: thay vì commit thẳng vào main, mỗi lần lặp tạo một branch và mở PR — hữu ích khi triage một backlog issue. Bạn có thể chạy những loại vòng lặp hoàn toàn khác: Test Coverage (tìm dòng chưa được cover, viết test tới khi đạt target), Linting (sửa từng lỗi lint một), Duplication (hook vào jscpd, refactor các đoạn clone thành shared utility), Entropy (quét code smell, dọn sạch). Bất kỳ task nào vừa với khuôn "nhìn vào repo, cải thiện thứ gì đó, commit" đều chạy được với Ralph.

**7. "Ralph is the loop. Skills are what's inside."** Bài viết chèn một quảng bá cho AI Hero Skill System của tác giả: các slash command và hook mà ông chạy trong mọi vòng lặp Ralph — vòng lặp là khung, skill là thứ chạy bên trong nó. Đây là quảng bá sản phẩm của tác giả, không phải một bước kỹ thuật trong bài; note ghi lại đúng như vậy để không nhầm nó thành một phần của quy trình.

Nhận xét thêm: Ralph là một hiện thân cụ thể của khung "loop trong node, graph giữa các node" trong bài "Loops and Graphs" của Hanako trong kho — nhưng có một khác biệt đáng chú ý: mỗi lần lặp của Ralph khởi động lại agent với context mới (đọc lại PRD + progress.txt), thay vì giữ một context dài xuyên suốt; chính PRD và progress.txt là bộ nhớ bền giữa các lần lặp, còn commit sau mỗi task là checkpoint để quay lại được. Nhận xét thêm: bước tạo PRD bằng plan mode ở mục 3 dùng đúng plan mode của bài "An Introduction To Plan Mode" trong kho — và tác giả sau đó đã bỏ plan mode để chuyển sang grilling bằng skill /grill-with-docs; cách tạo PRD vẫn dùng được, nhưng cách ông lấy yêu cầu giờ đã khác. Nhận xét thêm: tín hiệu `<promise>COMPLETE</promise>` và giới hạn số lần lặp là cùng một họ giải pháp với "completion sigil" và "max iterations" trong các bài loop engineering của Osmani — vòng lặp chỉ an toàn khi có điều kiện dừng mà agent tự phát ra và một trần cứng bên ngoài.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Cài Claude Code và Docker Desktop 4.50+ (mục 2):** cài Claude Code bằng native binary hoặc npm, chạy `claude` để đăng nhập; cài Docker Desktop rồi kiểm tra `docker sandbox run claude` chạy được và credentials đã lưu trong Docker volume.
- [ ] **Bước 2 — Viết PRD bằng plan mode (mục 3):** chạy `claude`, bấm `shift-tab` vào plan mode, lặp lại plan cho tới khi hài lòng, lưu thành `PRD.md`; tạo `progress.txt` trống. Kiểm tra PRD tách được thành từng task riêng lẻ, scope rõ ràng.
- [ ] **Bước 3 — Chạy thử human-in-the-loop trước (mục 4):** tạo `ralph-once.sh` với `--permission-mode acceptEdits`, `@PRD.md @progress.txt` và `ONLY DO ONE TASK AT A TIME`; `chmod +x` rồi chạy `./ralph-once.sh`, xem agent làm gì, kiểm tra commit, chạy lại vài lần cho tới khi tin được vòng lặp.
- [ ] **Bước 4 — Bọc thành vòng lặp AFK có trần (mục 5):** tạo `afk-ralph.sh` với `set -e`, cờ `-p`, 5 bước (task ưu tiên cao nhất, test + type check, cập nhật PRD, append progress, commit) và tín hiệu `<promise>COMPLETE</promise>`; chạy với số lần lặp hữu hạn, ví dụ `./afk-ralph.sh 20`.
- [ ] **Bước 5 — Đọc lại commit sau mỗi đợt AFK (mục 4–5):** đừng tin blind vào "đã có commit" — mở từng commit xem diff có đúng một task không, test và type check có thực sự chạy không.
- [ ] **Bước 6 — Đổi nguồn task hoặc đầu ra khi cần (mục 6):** backlog đã nằm sẵn ở GitHub Issues/Linear/beads thì kéo task từ đó thay vì PRD local; muốn review trước khi merge thì cho mỗi lần lặp tạo branch + mở PR thay vì commit thẳng vào main.
- [ ] **Bước 7 — Thử một loại vòng lặp khác trên cùng khung (mục 6):** coverage, linting, duplication (jscpd), entropy — bất kỳ task nào vừa khuôn "nhìn repo, cải thiện, commit" đều chạy được, không cần viết lại vòng lặp.
- [ ] **Bước 8 — Đọc bài "11 tips for AI coding with Ralph" trước khi scale (mục 3, 6):** bài này chỉ là bước khởi đầu; các mẹo về viết PRD, feedback loop, cỡ task và ưu tiên nằm ở bài tiếp theo.

## 4. Giới hạn

- Bài viết giả định Linux ("I'm assuming Linux"), và gợi ý tự dùng AI để dịch hướng dẫn sang OS hoặc AI Coding CLI khác — các lệnh trong note chưa được kiểm chứng trên macOS/Windows hay với CLI khác ngoài Claude Code.
- Docker Desktop 4.50+ là yêu cầu của bài viết (tháng 01/2026); phiên bản hiện tại và cú pháp `docker sandbox` có thể đã thay đổi — kiểm tra docs Docker Sandboxes trước khi chạy.
- `--permission-mode acceptEdits` tự chấp nhận mọi sửa file: vòng lặp chỉ an toàn vì chạy trong sandbox; chạy cùng script ngoài sandbox sẽ cho agent quyền sửa file không giới hạn trên máy của bạn.
- Bài viết không bàn chi phí: mỗi lần lặp là một lần chạy agent đầy đủ, và số lần lặp là trần duy nhất chống runaway cost — đặt số lần lặp thấp khi thử lần đầu, và theo dõi usage.
- Không có hình/diagram trong bài viết dưới dạng đọc được qua trang gốc (bản đọc ngày 26/11/2026 không có ảnh mang nội dung); phần quảng bá AI Hero Skill System là quảng bá sản phẩm của tác giả, không phải bước kỹ thuật.
- Hướng dẫn sâu hơn về feedback loop, cỡ task, ưu tiên và viết PRD nằm ở bài "11 tips for AI coding with Ralph" mà tác giả trỏ tới nhiều lần — bài đó chưa được chắt lọc, note này không thay thế nó.

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/getting-started-with-ralph
- Tác giả: Matt Pocock
- Ngày đăng bài gốc: 2026-01-08
- Ngày đọc: 2026-11-26
- Kỹ thuật Ralph do Geoffrey Huntley nghĩ ra: https://ghuntley.com (link trong bài gốc); tên Ralph lấy từ Ralph Wiggum trong The Simpsons.
- Bài viết trỏ tới nhiều lần: "11 tips for AI coding with Ralph" (cùng tác giả, aihero.dev) — chưa chắt lọc.
- Bài liên quan cùng tác giả trong kho: "An Introduction To Plan Mode" (plan mode dùng để tạo PRD ở mục 3), "A Complete Guide To AGENTS.md", "Skills for Real Engineers", "Cursor Rules for Better AI Development".
- Bài liên quan cùng chủ đề trong kho: "Loops and Graphs" (Hanako — loop trong node, graph giữa các node), "Loop Engineering" và "Practical Loop Engineering" (Addy Osmani).
