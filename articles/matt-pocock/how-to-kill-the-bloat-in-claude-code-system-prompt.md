---
title: "How To Kill The Bloat In Claude Code's System Prompt"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/how-to-kill-the-bloat-in-claude-codes-system-prompt"
date_read: 2026-11-30
topic: loop-va-dieu-phoi
source: matt-pocock
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# How To Kill The Bloat In Claude Code's System Prompt

## 1. Tóm tắt

Mỗi message bạn gửi Claude Code mang theo một payload mà bạn không bao giờ thấy: không phải prompt của bạn, mà là bộ máy xung quanh nó — tool definitions, skills catalogue, system instructions cho những tính năng bạn có thể không bao giờ chạm tới. Nó gửi đi mỗi request, và bạn bị tính tiền cho nó mỗi turn.

Bài viết trên AI Hero của Matt Pocock (đăng 07/07/2026) cho quy trình 6 bước: đo payload thực tế bằng `/context`, soi từng tool bằng một proxy tự chạy, rồi cắt bằng hai nhóm setting Claude Code đã có sẵn. Kết quả của tác giả: giảm hàng chục nghìn token mỗi turn.

## 2. Ý chính

**Payload ẩn là gì và vì sao nó tốn tiền.** Mỗi request gửi lên model chứa, ngoài prompt và lịch sử hội thoại của bạn, cả định nghĩa của mọi tool, catalogue skills và system instructions cho các tính năng kèm theo Claude Code. Bạn không thấy chúng, nhưng chúng chiếm chỗ trong context window và bị tính phí mỗi turn.

**Bước 1 — Đo bằng `/context`.** Gõ `/context` trong session Claude Code bất kỳ: nó chia context window theo category — system prompt, system tools, MCP tools, memory files, messages — mỗi loại kèm token count và tỉ lệ của nó trong window. Ghi lại các con số này trước khi thay đổi gì, để so sánh ở bước cuối.

**Bước 2 — Soi từng tool bằng proxy.** `/context` chỉ gom tools thành một con số chung, không cho biết tool nào lớn nhất. Cách khắc phục: Claude Code nói chuyện với Anthropic API qua HTTP, nên có thể đặt một proxy ở giữa — proxy forward request nguyên vẹn, stream reply trả thẳng lại, CLI không nhận ra, và ghi lại mọi thứ đi qua. Tác giả cung cấp `proxy.mjs` (một file, không dependency, chỉ dùng Node built-ins, yêu cầu Node 18+): chạy `node proxy.mjs`, rồi ở terminal khác chạy `ANTHROPIC_BASE_URL=http://localhost:8787 claude`. Mỗi request được ghi ra `./logs/` dưới dạng Markdown đọc được, và một bảng xếp hạng in ra terminal. Ví dụ của tác giả: 69 tools · 154.946 tool bytes · 65.538 real input tokens; lớn nhất là Workflow 21.229 B (~5.307 tok), rồi DesignSync 8.978 B (~2.245 tok), Monitor 7.767 B (~1.942 tok). Mở file Markdown để đọc toàn bộ request đúng như model nhận được — system prompt, schema từng tool, lịch sử message — và bảng xếp hạng ở đầu file chính là danh sách cần cắt, để gỡ đúng tool không dùng thay vì đoán.

**Bước 3 — Cắt theo feature bằng flag.** Cả hai nhóm setting đều nằm trong settings file — `~/.claude/settings.json` cho mọi project, hoặc `.claude/settings.json` cho một project. Một số feature mang theo cả cụm tool và instructions; một flag tắt cả feature lẫn mọi thứ nó kéo theo: `disableBundledSkills` gỡ toàn bộ bundled skills của Anthropic (catalogue `dataviz`, `review`, `init`) trong khi slash commands của chúng vẫn gõ được; `disableWorkflows` gỡ multi-agent `Workflow` tool — dòng lớn nhất trong bảng xếp hạng. Dùng một flag mỗi khi cả feature không xứng đáng với chỗ nó chiếm.

**Bước 4 — Cắt từng tool bằng `permissions.deny`.** Một rule `permissions.deny` với tên trần sẽ gỡ luôn definition của tool đó khỏi payload — Claude không bao giờ thấy nó:

```json
{
  "permissions": {
    "deny": ["NotebookEdit", "CronCreate"]
  }
}
```

Điểm cần nhớ: tên trần (`"NotebookEdit"`) thì gỡ tool; rule có scope (`"Bash(rm *)"`, `"Skill(dataviz)"`) chỉ chặn call khớp với nó, còn definition vẫn nằm trong payload. Muốn thu nhỏ request thì dùng tên trần. Các flag ở bước 3 là lượt cắt rộng đầu tiên; các deny rule này xử lý nốt từng tool lẻ mà flag không bao phủ.

**Bước 5 — Tinh chỉnh từng skill bằng `skillOverrides`.** `disableBundledSkills` là all-or-nothing. Muốn giữ một số skill mà bỏ một số, dùng `skillOverrides`: set một skill thành `"off"` (gỡ khỏi payload) hoặc `"user-invocable-only"` (vẫn gõ được bằng tay, nhưng Claude không thấy nó).

**Bước 6 — Config mẫu và đo lại.** Bài đưa một block config hoàn chỉnh, sẵn để thả vào `~/.claude/settings.json`: deny list 13 tool (EnterPlanMode, ExitPlanMode, DesignSync, NotebookEdit, SendMessage, PushNotification, RemoteTrigger, ReportFindings, ScheduleWakeup, AskUserQuestion, CronCreate, CronDelete, CronList) cộng `disableBundledSkills`, `disableWorkflows`, `disableRemoteControl`, `disableClaudeAiConnectors` và `disableArtifact` đều bằng `true`. Coi nó là menu, không phải prescription — lý do phải xem payload của mình trước là để cắt đúng thứ mình không dùng: làm việc trong plan mode thì giữ lại; viết notebook thì giữ `NotebookEdit`. Một caveat: có thứ trông như bloat nhưng là bộ máy mà background jobs và multi-agent runs dựa vào — task tools, `Workflow`, worktree tools — dùng chúng thì giữ lại. Cuối cùng restart Claude Code để reload settings rồi chạy lại `/context`: số tool và tổng token phải thấp hơn. Hiệu số đó chính là số token trước đây gửi mỗi turn và giờ không gửi nữa — request rẻ hơn, và model đọc ít thứ thừa hơn trước khi chạm tới vấn đề của bạn.

Nhận xét thêm: bài này là phía người dùng của cùng một câu chuyện mà Boris Cherny kể ở phía Anthropic trong note "We Cut 80% of Claude Code's Prompt" (YC, 27/07/2026) trong kho: team Claude Code xoá hơn 80% system prompt bằng ablation, còn Pocock cho người dùng công cụ để đo và cắt payload của chính họ. Hai bài bổ sung nhau: Boris nói vì sao prompt thừa tồn tại và khi nào nên xoá; Pocock nói cách thấy nó và cắt nó. Nhận xét thêm: nguyên tắc "đo trước, cắt theo dữ liệu, đo lại" ở đây là cùng một tư duy thực nghiệm mà Boris gọi là ablation — chỉ khác là ablation của team đo impact của từng dòng prompt, còn proxy của Pocock đo kích thước của từng tool.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Lấy baseline bằng `/context`:** trong một session đang làm việc thật, ghi lại token count theo từng category (system prompt, system tools, MCP tools, memory files, messages) trước khi thay đổi gì.
- [ ] **Bước 2 — Chạy proxy một session và đọc bảng xếp hạng:** chạy `node proxy.mjs` (file `proxy.mjs` trong gist kèm bài, Node 18+), trỏ Claude Code qua `ANTHROPIC_BASE_URL=http://localhost:8787 claude`, gửi vài message thật, rồi mở file Markdown trong `./logs/` — bảng xếp hạng tool theo kích thước ở đầu file là danh sách cắt.
- [ ] **Bước 3 — Tắt feature không dùng bằng flag:** thêm `disableBundledSkills: true` và/hoặc `disableWorkflows: true` vào `~/.claude/settings.json` (toàn cục) hoặc `.claude/settings.json` (một project), nếu cả feature đó không xứng đáng với chỗ nó chiếm.
- [ ] **Bước 4 — Gỡ từng tool lẻ bằng tên trần:** thêm `permissions.deny` với tên trần của từng tool không dùng (ví dụ `"NotebookEdit"`, `"CronCreate"`); đừng dùng rule có scope (`"Bash(rm *)"`) cho mục đích này vì definition vẫn nằm trong payload.
- [ ] **Bước 5 — Giữ skill cần thiết bằng `skillOverrides`:** với skill muốn giữ lại để gõ tay nhưng không muốn Claude thấy, set `"user-invocable-only"`; với skill không cần, set `"off"`.
- [ ] **Bước 6 — Restart, đo lại, giữ lại thứ mình dùng:** restart Claude Code để reload settings, chạy lại `/context` và so sánh với baseline; hiệu số là số token tiết kiệm được mỗi turn. Kiểm tra lại: đang dùng plan mode thì bỏ `EnterPlanMode`/`ExitPlanMode` khỏi deny list; viết notebook thì giữ `NotebookEdit`; chạy background jobs hay multi-agent thì giữ task tools, `Workflow` và worktree tools.
- [ ] **Bước 7 — Rà lại sau mỗi lần Claude Code cập nhật:** mỗi lần update có thể thêm feature và tool mới làm payload phình lại — lặp lại bước 1–2 để bắt bloat mới.

## 4. Giới hạn

- Bài không có hình/diagram mang kiến thức — chỉ text, code block và một ví dụ output terminal; không có gì để nhúng hay mô tả.
- Các con số là tự báo cáo của tác giả trên setup của chính ông: 69 tools, 154.946 tool bytes, 65.538 real input tokens; Workflow 21.229 B (~5.307 tok), DesignSync 8.978 B (~2.245 tok), Monitor 7.767 B (~1.942 tok); "giảm hàng chục nghìn token mỗi turn" là kết quả của ông, không phải cam kết chung — mức tiết kiệm tùy setup (số MCP tools, skills đã cài, tính năng đang bật).
- Proxy chạy giữa CLI và API trên máy local: request đi qua máy của bạn trước khi tới Anthropic. File `proxy.mjs` trong gist đã đọc toàn văn (một file, Node built-ins, không dependency, yêu cầu Node 18+; header authorization/x-api-key được redact trong log, request forward nguyên vẹn). Proxy chưa được chạy thử trong note này — các bước chạy và kết quả lấy từ bài gốc.
- Các flag và tên setting gắn với Claude Code ở thời điểm bài đăng (07/07/2026): tên flag, hành vi của `disableBundledSkills`/`disableWorkflows` và `skillOverrides` có thể đổi ở bản mới — kiểm tra docs hoặc settings schema hiện tại trước khi áp dụng nguyên văn config mẫu.
- Config mẫu là của riêng tác giả: deny list gồm cả `EnterPlanMode`/`ExitPlanMode` — nếu dùng plan mode thì phải bỏ hai dòng đó ra, đúng như bài dặn; tương tự với `NotebookEdit` nếu viết notebook.
- Bài chỉ nói về payload gửi lên API (input tokens mỗi turn); không nói về output tokens hay cache — tiết kiệm đo được ở `/context` là input tokens.
- Bài viết tháng 07/2026, trước buổi nói YC của Boris Cherny (27/07/2026) mà note trong kho chắt lọc — thứ tự thời gian: Pocock viết về cắt payload trước, Boris nói về việc team xoá 80% prompt sau đó ba tuần.

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/how-to-kill-the-bloat-in-claude-codes-system-prompt — đăng 07/07/2026. Đọc toàn văn ngày 30/11/2026 (156 dòng, gồm text, code block và ví dụ output terminal; không có hình/diagram trong bài).
- Proxy kèm bài: https://gist.github.com/mattpocock/5b3d76ea21f5f698aefded47a9cea3b1 — `proxy.mjs`, đọc toàn văn ngày 30/11/2026 (một file, không dependency, Node built-ins, Node 18+; forward request nguyên vẹn, stream reply, ghi log Markdown vào `./logs/`, bảng xếp hạng tool theo kích thước, redact header authorization/x-api-key).
- Bài liên quan cùng tác giả trong kho: "An Introduction To Plan Mode" (plan mode là một trong những thứ config mẫu ở đây gỡ bỏ — giữ lại nếu dùng plan mode), "A Complete Guide To AGENTS.md" (memory files, trong đó có AGENTS.md, là một category trong `/context`).
- Bài liên quan cùng chủ đề trong kho: "Boris Cherny: We Cut 80% of Claude Code's Prompt" (phía Anthropic: team xoá 80% system prompt bằng ablation; simple mode; xoá CLAUDE.md và skills mỗi 6 tháng), "Claude Code: Best practices for agentic coding" (khung deterministic/non-deterministic, managed settings).
