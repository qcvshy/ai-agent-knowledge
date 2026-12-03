---
title: "Claude Code Swarms"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/claude-code-agent-teams/"
date_read: 2026-12-03
topic: loop-va-dieu-phoi
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# Claude Code Swarms

## 1. Tóm tắt

Bài viết của Addy Osmani (blog, 05/02/2026) giới thiệu **agent teams** của Claude Code — tính năng mà cộng đồng gọi là **swarms**: thay vì một agent làm tuần tự một task, một **team lead** delegate cho nhiều **teammate** làm song song — research, debug và build trong khi phối hợp với nhau. Thứ từng là khả năng ẩn trong binary mà developer tự khám phá qua feature flag, subagent và bash script, nay thành tính năng chính thức: TeammateTool, inbox-based communication, tmux split panes — tất cả đều có sẵn.

Luận điểm trung tâm: swarms là một kiến trúc khác hẳn mô hình single-agent, vì **LLM suy luận kém đi khi context phình ra** — không chỉ vì chạm token limit, mà vì càng nhiều thông tin trong context window, model càng khó tập trung vào thứ đang làm. Chia nhỏ scope cho từng agent với context sạch cho ra suy luận tốt hơn trong từng domain, quality check độc lập, checkpoint tự nhiên giữa các phase, và graceful degradation khi một agent lỗi. Nhưng điều này chỉ đúng khi task được scope đúng: "Build me an app" đốt token trong khi agent loay hoay; "Implement these five clearly-defined API endpoints according to this specification" mới cho ra thứ tốt.

![Claude Code v2.1.32 — hỏi "Do you support agent teams?" và câu trả lời xác nhận agent teams: nhiều Claude Code instance làm việc song song trên một shared task list](assets/claude-code-swarms/fig-a-agent-teams-diagram.webp)

## 2. Ý chính

**Kiến trúc team: lead, teammate, task list chung, mailbox.** Một Claude Code session trở thành **team lead** — tạo team, spawn teammate, điều phối công việc. Mỗi **teammate** là một Claude Code instance đầy đủ, độc lập, với context window lớn của riêng nó. Có **shared task list** với dependency tracking và auto-unblocking, **inbox-based messaging** để agent nhắn trực tiếp cho nhau, và teammate có thể **tự claim** việc khi xong task.

**Agent teams khác subagent ở chỗ teammate nói chuyện được với nhau.** Subagent là worker tập trung, báo cáo kết quả về cho một parent duy nhất — chúng không nói chuyện với nhau được. Agent teams là collaboration thật: teammate chia sẻ phát hiện, thách thức cách tiếp cận của nhau, tự phối hợp độc lập. Đổi lại là chi phí token — mỗi teammate là một Claude instance riêng.

|  | Subagent | Agent teams |
|---|---|---|
| **Context** | Window riêng; kết quả trả về caller | Window riêng; hoàn toàn độc lập |
| **Communication** | Chỉ báo cáo về main agent | Teammate nhắn trực tiếp cho nhau |
| **Coordination** | Main agent quản lý tất cả | Task list chung với self-coordination |
| **Phù hợp** | Task tập trung, chỉ cần kết quả | Việc phức tạp cần thảo luận và phối hợp |
| **Chi phí token** | Thấp hơn | Cao hơn — mỗi teammate là một instance riêng |

Quy tắc chọn: dùng subagent khi cần worker nhanh, tập trung; dùng agent teams khi teammate cần chia sẻ phát hiện, thách thức nhau và tự phối hợp.

**Bật tính năng và dùng bằng ngôn ngữ tự nhiên.** Agent teams là research preview, bật bằng flag thử nghiệm trong `settings.json` (`"CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"` trong `env`). Sau đó chỉ cần nói bằng ngôn ngữ tự nhiên team mình muốn — Claude tự lo spawn và điều phối. Ví dụ trong bài: thiết kế CLI tool track TODO comment, tạo team khám phá từ nhiều góc — một teammate về UX, một về technical architecture, một đóng vai devil's advocate; lead tổng hợp phát hiện. Cũng có thể chỉ định rõ cấu trúc: team 4 teammate refactor các module song song, dùng Opus cho mỗi teammate.

**Bốn pattern tỏa sáng.** (1) **Competing hypotheses khi debug:** spawn 5 teammate, mỗi người điều tra một giả thuyết khác nhau về vì sao app thoát sau một message, rồi để chúng tranh luận để bác bỏ lẫn nhau như một scientific debate — tốt hơn điều tra tuần tự, vốn bị anchoring: một khi đã khám phá một giả thuyết, điều tra sau đó bị thiên lệch theo nó. (2) **Parallel code review với lens khác nhau:** một teammate về security, một về performance, một kiểm tra test coverage — một reviewer đơn lẻ thường chỉ chú ý một loại vấn đề tại một thời điểm. (3) **Cross-layer feature work:** frontend, backend và test mỗi thứ một teammate sở hữu, thay vì một agent context-switch giữa các layer. (4) **Research và exploration:** nhiều teammate điều tra nhiều hướng cùng lúc, chia sẻ phát hiện và hội tụ về hướng tốt nhất — kết quả research chảy thẳng vào implementation context, không qua "telephone game".

![Team TODO CLI Tool UX/DX với ba teammate song song: ux-specialist, architect và devils-advocate](assets/claude-code-swarms/fig-b-terminal-team-lead.webp)

**Điều khiển team qua terminal của lead.** Hai **display mode**: **in-process** (mặc định) — mọi teammate chạy trong terminal chính, `Shift+Up/Down` chọn teammate và nhắn trực tiếp, `Enter` xem session của teammate, `Escape` interrupt lượt của họ, `Ctrl+T` bật/tắt task list; chạy được ở mọi terminal. **Split panes** — mỗi teammate một pane qua tmux hoặc iTerm2, nhìn thấy output của tất cả cùng lúc (`"teammateMode": "tmux"` trong settings, hoặc `claude --teammate-mode in-process` cho một session). **Plan approval** cho việc rủi ro: teammate làm ở read-only mode cho tới khi lead approve approach; nếu bị reject thì sửa lại và nộp lại — bạn có thể tác động judgment của lead bằng tiêu chí ("chỉ approve plan có test coverage", "reject plan sửa database schema"). **Delegate mode** (`Shift+Tab`): giới hạn lead chỉ làm coordination — spawn, nhắn, shutdown teammate, quản lý task; không chạm code — chặn lỗi thường gặp là lead tự implement thay vì chờ teammate. **Tương tác trực tiếp với teammate:** mỗi teammate là một Claude Code session đầy đủ, bạn có thể nhắn trực tiếp để hướng dẫn thêm, hỏi follow-up hoặc đổi hướng — không cần qua lead.

**Task list chung là bộ máy điều phối.** Task có 3 trạng thái: pending, in progress, completed. Task có thể depend vào task khác — task pending với dependency chưa xong thì không claim được cho tới khi dependency hoàn thành; auto-unblocking khi task chặn xong. Lead có thể assign rõ ràng, hoặc teammate tự claim task unassigned, unblocked tiếp theo khi xong việc — claiming dùng file locking để tránh race condition. Team và task lưu local: `~/.claude/teams/{team-name}/config.json` (metadata + members) và `~/.claude/tasks/{team-name}/` (task list); teammate đọc config file để biết các member khác. **Shutdown:** nhờ lead shutdown từng teammate cụ thể — họ có thể approve hoặc reject kèm giải thích; dọn cả team bằng lệnh "Clean up the team" — luôn dùng lead, vì context team của teammate có thể không resolve đúng và để lại resource ở trạng thái không nhất quán; lead kiểm tra teammate còn active và fail nếu còn ai đang chạy, nên shutdown hết trước.

**Kỹ năng quản lý engineering dịch thẳng sang orchestration.** **Task sizing:** quá nhỏ thì coordination overhead nuốt chửng; quá lớn thì teammate làm quá lâu không check-in, rủi ro lãng phí effort. Điểm ngọt là unit tự chứa, cho ra deliverable rõ ràng; 5–6 task mỗi teammate giữ mọi người năng suất và để lead reassign nếu ai kẹt. **File ownership:** hai teammate sửa cùng một file sẽ ghi đè lên nhau — chia việc sao cho mỗi teammate sở hữu một tập file khác nhau, đúng cách set boundary với human team để tránh merge conflict. **Context loading:** teammate tự động nhận `CLAUDE.md`, MCP server và skill của project, nhưng **không kế thừa conversation history của lead** — nên đưa chi tiết task-specific vào spawn prompt (ví dụ prompt cho security reviewer: review module `src/auth/`, tập trung token handling, session management, input validation; app dùng JWT trong httpOnly cookie; báo cáo kèm severity rating). Brief càng cụ thể, output càng tốt — nhưng giờ bạn viết brief cho cả một team, không phải một agent.

**Coi chừng.** Lead đôi khi tự implement thay vì delegate ("Wait for your teammates to complete their tasks before proceeding", hoặc delegate mode). **Không resume được in-process teammate** — `/resume` và `/rewind` không khôi phục chúng; sau khi resume, lead có thể nhắn cho teammate không còn tồn tại — spawn mới. **Task status có thể lag** — teammate đôi khi không mark task là completed, chặn task phụ thuộc — kiểm tra xem việc đã thực sự xong chưa rồi nudge lead hoặc cập nhật tay. **Một team mỗi session, không team lồng nhau** — teammate không spawn team hay teammate của riêng mình; chỉ lead quản lý team. Đây là cố ý — ngăn infinite recursion, token cost chạy mất kiểm soát và mất human oversight. **Chi phí token scale theo số teammate** — mỗi teammate là một instance riêng với context window riêng; task thường thì một session rẻ hơn. **Split panes cần tmux hoặc iTerm2** — không hỗ trợ VS Code integrated terminal, Windows Terminal hay Ghostty; in-process mode mặc định chạy mọi nơi. **Permission lan từ lead** — mọi teammate bắt đầu với permission setting của lead; nếu lead chạy với `--dangerously-skip-permissions`, tất cả teammate cũng vậy; có thể đổi mode từng teammate sau khi spawn, nhưng không set per-teammate mode lúc spawn. **Shutdown có thể chậm** — teammate hoàn thành request hoặc tool call hiện tại trước khi tắt.

**Lời cảnh báo: activity không phải value.** Xem agent làm việc song song rất quyến rũ — commits per hour, parallel task completion, lines of code touched đều ấn tượng. Nhưng activity không luôn chuyển thành value. Rủi ro của multi-agent system là nó giúp sản xuất lượng lớn code rất nhanh — code đó vẫn phải đúng, maintainable và thực sự giải quyết vấn đề. Tác giả đã thấy developer mất phương hướng, dành nhiều thời gian cấu hình orchestration pattern hơn là nghĩ về thứ mình đang build. **"Let the problem guide the tooling, not the other way around."** Agent teams thêm coordination overhead và dùng nhiều token hơn hẳn một session — hiệu quả nhất khi teammate làm việc độc lập được. Với task tuần tự, sửa cùng file, hoặc nhiều dependency, một session hoặc subagent hiệu quả hơn.

**Compound Engineering plugin — workflow có cấu trúc quanh agent teams.** Plugin của Every thêm review agent chuyên biệt và chu trình plan → work → review → compound, với triết lý mỗi unit công việc phải làm unit sau dễ hơn. Cài bằng `/plugin marketplace add https://github.com/EveryInc/compound-engineering-plugin` rồi `/plugin install compound-engineering`. Liên quan nhất tới agent teams: `/workflows:plan` biến ý tưởng feature thành implementation plan chi tiết (đúng loại spec upfront khiến delegation hiệu quả), `/workflows:review` chạy multi-agent code review trước merge (security, performance, architecture, complexity — mỗi thứ một reviewer riêng), `/workflows:compound` ghi lại learnings để agent sau hưởng lợi từ công việc trước. Triết lý của plugin — 80% planning và review, 20% execution — khớp với điều làm agent teams hiệu quả: spec càng tốt, output agent càng tốt; codify càng nhiều learning, agent sau càng ít loay hoay. Nó cũng là cùng dynamic compounding mà tác giả mô tả với AGENTS.md và persistent context, chỉ đóng gói thành workflow lặp lại được. Plugin cũng chạy với OpenCode và Codex (thử nghiệm).

**Lộ trình bắt đầu: research/review → cross-layer → refactor lớn.** Nếu mới với multi-agent coordination, bắt đầu nhỏ: **research và review trước** — review một PR từ ba góc, research một library, điều tra bug với competing theories; thấy được giá trị của parallel exploration mà không có complexity của parallel code change. **Rồi thử cross-layer feature** — frontend, backend và test mỗi thứ một teammate; boundary sạch, deliverable rõ. **Rồi scale lên refactor lớn** — nhiều service, implement song song sau một design phase chung; đây là nơi time compression rõ nhất: việc sequential mất nhiều ngày nén thành vài giờ parallel execution cộng review. Kỹ năng cốt lõi không phải viết ít code hơn, mà là **phân rã problem thành cấu trúc mà agent teams có thể thực thi** — biết build cái gì, correctness nghĩa là gì, và verify kết quả thế nào. Implementation ngày càng trở thành vấn đề của specification đủ chính xác.

Nhận xét thêm: bài này là phần "làm sao chạy" của cùng chuyển đổi mà note "The Factory Model" mô tả ở tầng tổ chức và note "Is the IDE dead?" mô tả ở tầng giao diện — factory cần team chạy được, và agent teams là đơn vị tổ chức tối thiểu của factory đó. Điểm "5–6 task mỗi teammate" và "mỗi teammate sở hữu một tập file riêng" cũng là phiên bản agent của hai nguyên tắc quản lý cũ: WIP limit và ownership boundary — và cả hai đều là cách chống lại đúng failure mode mà note "The Code Agent Orchestra" và "Your AI coding agents need a manager" đã nêu: lead (người hay agent) bị kéo xuống làm việc của teammate.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Bật agent teams và thử một lần hỏi đáp:** thêm `"CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"` vào `settings.json`, hỏi "Do you support agent teams?" để thấy lead giải thích cấu trúc team trước khi giao việc thật.
- [ ] **Bước 2 — Bắt đầu bằng research/review, không phải code:** review một PR từ ba góc (security, performance, test coverage) hoặc điều tra một bug bằng 5 giả thuyết cạnh tranh — đo giá trị bằng tốc độ hội tụ về root cause, không phải lượng code sinh ra.
- [ ] **Bước 3 — Viết brief như viết cho một team:** mỗi spawn prompt ghi rõ scope, file sở hữu, tiêu chí hoàn thành và định dạng báo cáo — nhớ rằng teammate không có conversation history của lead, nên mọi context cần thiết phải nằm trong prompt.
- [ ] **Bước 4 — Chia file trước khi chia việc:** mỗi teammate sở hữu một tập file khác nhau; nếu hai teammate phải chạm cùng file, tách task hoặc gộp thành một teammate.
- [ ] **Bước 5 — Đặt 5–6 task mỗi teammate, mỗi task một deliverable rõ ràng:** đủ nhỏ để check-in thường xuyên, đủ lớn để coordination overhead không nuốt chửng.
- [ ] **Bước 6 — Bật plan approval cho việc rủi ro:** teammate làm read-only cho tới khi lead approve approach, kèm tiêu chí rõ ràng ("chỉ approve plan có test coverage").
- [ ] **Bước 7 — Khóa lead ở delegate mode (`Shift+Tab`) khi lead hay tự làm:** nếu lead liên tục implement thay vì chờ teammate, giới hạn nó chỉ làm coordination.
- [ ] **Bước 8 — Dọn team qua lead, theo đúng thứ tự:** shutdown từng teammate trước, rồi mới cleanup cả team; kiểm tra task status lag trước khi tin rằng dependency đã xong.

## 4. Giới hạn

- Bài viết 02/2026 về một tính năng **research preview** — flag, tên lệnh, đường dẫn lưu trữ local (`~/.claude/teams/`, `~/.claude/tasks/`) và hành vi có thể đã đổi kể từ lúc bài đăng; đối chiếu với [tài liệu agent teams chính thức](https://code.claude.com/docs/en/agent-teams.md) trước khi dựa vào chi tiết cấu hình.
- Bài là hướng dẫn thực hành từ kinh nghiệm dùng của tác giả, không có benchmark hay số liệu đo được — "converge on root causes faster", "time compression gets dramatic" là nhận định định tính, không có con số so sánh với single-agent.
- Các con số trong hình là snapshot tài khoản của tác giả lúc chụp (ví dụ fig-a: câu trả lời dùng 3 tool uses, 20.9k tokens, 21s; fig-b: đề xuất dùng Rust cho CLI) — đừng trích chúng như số liệu chung; riêng đề xuất "Rust" trong fig-b là output của một teammate trong demo, không phải kết luận benchmark của bài.
- Alt text của hình đầu trong bài gốc mô tả sai nội dung hình ("diagram showing a lead agent delegating tasks") — thực tế là screenshot Q&A trong terminal; mô tả hình trong note này dựa trên việc đọc trực tiếp file ảnh, không theo alt text.
- Bài không đánh giá chi phí thực tế của agent teams (token, thời gian review, license) và không so sánh năng suất định lượng với subagent hay single session; "đắt hơn" ở đây là nhận định định tính.
- Plugin Compound Engineering được giới thiệu như gợi ý từ tác giả, chưa được kiểm chứng độc lập trong note này — cài đặt và hành vi thực tế của plugin cần tự xác minh.
- Bài không bàn tới trường hợp team cần làm việc với repo không có test suite đủ tốt để agent tự verify, hay codebase mà file ownership không tách được sạch — hai trường hợp agent teams khó áp dụng.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/claude-code-agent-teams/ — đăng 05/02/2026. Đọc toàn văn ngày 03/12/2026 (352 dòng, gồm text, 1 X post nhúng của Lydia Hallie (05/02/2026) trích nguyên văn, và 2 screenshot).
- 2 hình trong bài đã đọc trực tiếp và nhúng vào note (file gốc WebP, tải từ addyosmani.com ngày 03/12/2026):
  - fig-a (112.286 byte): screenshot terminal Claude Code v2.1.32 — "Welcome back Addy!", Opus 4.6 · Claude Max, `~/projects/addy/ai-coding`; câu hỏi "Do you support agent teams?" và câu trả lời của claude-code-guide (3 tool uses, 20.9k tokens, 21s): "Yes, Claude Code fully supports agent teams – multiple Claude Code instances working together in parallel on a shared task list."; mục "How it works" liệt kê 4 thành phần: Team lead, Teammates, Shared task list, Direct messaging.
  - fig-b (127.148 byte): screenshot terminal team "TODO CLI Tool UX/DX" với 3 teammate song song — ux-specialist (UX/DX analysis: Command design, output formatting, workflow integration), architect (Technical architecture: Language choice, parsing, data model, performance), devils-advocate (Critical examination: Adoption barriers, existing tools, scope risks, MVP); tin nhắn @architect và @devils-advocate đã báo cáo, lead đang tổng hợp; phần "Reports In So Far" ghi architect đề xuất Rust cho CLI (startup time, ripgrep's `ignore` crate, native tree-sitter FFI).
- Tài liệu chính thức (bài có link tới): https://code.claude.com/docs/en/agent-teams.md — chưa đối chiếu chi tiết trong note này.
- Bài liên quan cùng tác giả trong kho: "The Factory Model" (mô hình tổ chức của cùng chuyển đổi), "Is the IDE dead?" (control plane của cùng chuyển đổi), "The Code Agent Orchestra", "Your AI coding agents need a manager", "Your coding agents made you a manager", "Agentic Engineering" (blog 04/02/2026, ứng viên trong đợt quét 01/12).
