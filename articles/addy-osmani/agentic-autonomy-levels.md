---
title: "Agentic Autonomy Levels"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/agentic-autonomy-levels/"
date_read: 2026-11-16
topic: loop-va-dieu-phoi
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [claude-code, codex]
status: distilled
---

# Agentic Autonomy Levels

## 1. Tóm tắt

Trong agentic engineering, hành động đã chuyển từ prompting sang operating: câu hỏi trung tâm không còn là "viết prompt thế nào" mà là "task này xứng đáng với mức tự chủ nào, và verification nào khiến mức đó đứng vững được". Tác giả bác bỏ thang đo một trục (như ladder của Steve Yegge) và đề xuất hai trục riêng biệt — agency (một agent đi xa tới đâu) và orchestration (điều phối bao nhiêu agent) — gộp thành 6 mức tự chủ qua 3 thời kỳ, với nguyên tắc chốt: mức tự chủ phải đi theo rủi ro, khả năng đảo ngược (reversibility) và verification, không đi theo tên task.

## 2. Ý chính

**Hai trục thay cho một thang.** Hầu hết tranh luận về autonomy đều lẫn lộn hai câu hỏi phải tách riêng: một agent đơn lẻ được phép đi xa khỏi bạn tới đâu, và bạn giỏi điều phối nhiều agent tới mức nào. Trục agency: thấp là gợi ý hành động rồi chờ quyết định; giữa là làm một task có giới hạn, báo cáo liên tục kèm bằng chứng để bạn còn lái được; cao là làm việc hướng tới goal — thử nghiệm, học, test, bị kẹt thì hỏi, đổi cách làm, trả về toàn bộ bằng chứng. Trục orchestration: thấp là một agent, một thread; giữa là nhiều agent, mỗi agent một worktree, làm các goal khác nhau nhưng tách biệt; cao là một orchestrator nhận backlog/issue tracker/lịch làm đầu vào và biến thành công việc liên tục, bạn chỉ can thiệp khi có lỗi — "management by exception".

**Thang một trục của Steve Yegge (hình trong bài gốc, "Welcome to Gas Town").** Thang có 8 nấc L1–L8 theo trục "AI autonomy + trust", chia thành 3 thời kỳ: **IDE era** — L1 No AI (workflow truyền thống, không có AI trong vòng lặp), L2 Agent in IDE, permissions on (agent trong editor, hỏi trước mỗi lần sửa file), L3 YOLO mode (tắt permission, agent chạy tự do trong IDE, trust tăng dần); **Agent-first** — L4 Diffs fade, conversation leads (ngừng review từng diff, chuyển sang lái hướng đi của agent), L5 Agent-first, IDE later (làm việc trong conversation với agent, editor chỉ là nơi đọc lại code sau đó); **Orchestration** — L6 Agent multiplexing (chạy nhiều agent cùng lúc, nhảy qua lại giữa các stream để không rảnh), L7 10+ agents, managed by hand (nhiều agent song song hơn một người theo dõi nổi — "this is where the mess starts"), L8 Build your own orchestrator (tự viết lớp điều phối: spawning, routing, quản lý agent bằng code).

![Thang tự chủ 8 nấc L1–L8 của Steve Yegge qua 3 thời kỳ](assets/agentic-autonomy-levels/0-yegge-ladder.webp)
*Hình gốc từ bài viết của Addy Osmani.*

**Hình hai trục trong bài gốc** vẽ 6 mức L0–L5 thành một đường cong ("the frontier") từ góc dưới-trái (agency thấp, orchestration thấp) lên góc trên-phải — nhưng hình cũng đánh dấu hai vị trí ngoài đường cong, chứng tỏ hai trục độc lập với nhau: **"Supervised fleet"** (orchestration cao, agency thấp — nhiều agent nhưng mỗi agent ít tự chủ) và **"Full YOLO, one agent"** (agency cao, orchestration thấp — một agent duy nhất chạy tự do).

![Biểu đồ hai trục agency và orchestration với 6 mức tự chủ](assets/agentic-autonomy-levels/1-two-axis.webp)
*Hình gốc từ bài viết của Addy Osmani.*

**6 mức tự chủ qua 3 thời kỳ.** Đọc thang từ dưới lên là đi qua 3 thời kỳ: (1) assisted — bạn cầm lái, agent hỗ trợ; (2) agent-led — agent làm chủ một task/goal có giới hạn, bạn vẫn ở gần để lái và verify; (3) orchestration — hệ thống tự chạy show, điều phối nhiều agent, bạn chỉ vào khi có sự cố. Một ngày làm việc tốt thường chạm nhiều mức, đổi qua lại giữa các thời kỳ vài lần trong một task — đó là bình thường, không phải lỗi.

![6 mức tự chủ xếp chồng qua 3 thời kỳ](assets/agentic-autonomy-levels/2-six-levels.webp)
*Hình gốc từ bài viết của Addy Osmani.*

- **Level 0: Assist** — agent gợi ý (autocomplete, inline edit, thảo luận trong chat), bạn luôn là người quyết định có làm theo hay không. Dùng cho lỗi đắt đỏ, thay đổi nhỏ, hoặc khi bạn đang hình thành phán đoán của mình. Verification chủ yếu diễn ra local. Điều kiện thoát: bạn chấp nhận hoặc từ chối từng gợi ý.
- **Level 1: Supervised action** — agent sửa code hoặc chạy lệnh thay bạn, hỏi trước khi làm bất cứ gì có hệ quả. Đây là tư thế mặc định của đa số người dùng. Chạy trong sandbox local với approval trước khi áp dụng — mỗi approval là một lần verification độc lập. Failure mode là approval fatigue: mọi approval trông giống nhau dù nội dung khác nhau. Cách xử lý: soi diff, dùng heuristic, hỏi thêm người khác, hoặc ủy quyền phê duyệt cho một reviewer agent riêng (Codex Auto-review làm vậy). Điều kiện thoát: từng thay đổi được phê duyệt rõ ràng trước khi áp dụng.
- **Level 2: Scoped task delegation** — giao một task có giới hạn với goal rõ ràng, constraints rõ ràng và định nghĩa "done" cụ thể. Bạn ở gần, có thể ngắt, nhưng phần lớn không can thiệp. Đây là trọng tâm (center of gravity) của software engineering hiện nay. Verification chuyển dần từ bạn sang bằng chứng agent tạo ra: test tự động pass, type đúng, lint sạch, screenshot, repro steps, provenance. Điều kiện thoát: đạt định nghĩa done đã viết trước, kèm bằng chứng kiểm chứng được.
- **Level 3: Goal-driven autonomy** — agent làm mọi cách để đạt goal, chỉ dừng khi một điều kiện được thỏa mãn. Prompt tự nó trở thành goal (ví dụ: "giảm time-to-interactive của trang này xuống dưới 1 giây"). Trong Codex là Goal mode (chu trình plan → act → test → review tới khi đạt success criteria); trong Claude Code là `/goal`, `/loop`, `/schedule`. Điều kiện tiên quyết: stopping condition phải đo được bằng cách tự động hóa. Không giao goal mơ hồ kiểu "cải thiện trải nghiệm người dùng nói chung" hay "làm codebase dễ test hơn" — phải cụ thể, đo được, tự động kiểm tra được (tìm bug production mà static analysis bỏ sót, giảm load time, giữ strict TypeScript build không có `any` explicit, triage dependency...). Để tìm bug production, agent cần chạy trong môi trường giống production.
- **Level 4: Parallel delegation** — nhiều agent chạy song song, mỗi agent làm một lát (slice) tách biệt của task. Nút thắt lớn nhất là decomposition: chia lát đúng. Hỗ trợ: subagent, background session, `/batch`, worktree, agent team. Failure mode là false parallelism: nhiều agent chạy trên các lát chồng chéo, kết quả là merge conflict và quyết định trùng lặp. Yêu cầu: agent tách biệt nhau, mỗi agent sở hữu file và status riêng, có review queue riêng; mỗi agent tốn token tỉ lệ với số agent chạy cùng lúc; phía con người, orchestration tax khiến chi phí biên của việc thêm agent tăng lên sau vài agent. Điều kiện thoát: từng lát hoàn thành độc lập và hợp nhất được mà không xung đột.
- **Level 5: Managed-by-exception orchestration** — bạn định nghĩa success trông như thế nào và policy nào áp dụng; một manager agent thức dậy theo trigger (issue mới, task mới, đồng hồ), điều phối worker agent, giám sát tiến độ, verify output, retry khi lỗi, escalate lên agent giỏi hơn hoặc con người khi đủ điều kiện, tổng hợp kết quả và trả về work product (ví dụ PR) kèm bằng chứng. Hình dung như factory: issue tracker/backlog là đầu vào, sản phẩm là nhiều issue/bug đã sửa. Agent làm việc trong môi trường tách biệt với nhiều lớp tường chắn; chỉ có operating system do manager agent định nghĩa mới quyết định factory phải làm gì. OpenAI đề xuất spec cho Symphony với Linear board ở trung tâm: mỗi issue có workspace agent riêng, agent liên tục đảm bảo tiến độ theo spec file trong workspace của nó. Ở mức này, independent verification càng quan trọng: implementer tách khỏi reviewer, test runner tách khỏi QA, security check tách riêng, process gate riêng cho acceptance. Điều kiện thoát: manager agent trả về work product + bằng chứng, và con người chỉ phải xử lý các ngoại lệ được escalate.

**Rủi ro và reversibility đặt trần cho mức tự chủ.** Ba câu hỏi để đánh giá một hệ thống AI có đang vận hành với autonomy cao thật không: (1) Bao nhanh thì biết mình đang sai về những gì nó làm? (2) Đảo ngược những gì nó làm sạch tới mức nào? (3) Cái gì chứng minh mình đang đúng về những gì nó làm? Nếu đáp án là: không nhanh, đảo ngược rất khó, và chỉ tin vào bản tóm tắt — thì đó không phải high autonomy. Số liệu từ Anthropic (phân tích ~400.000 session của ~235.000 người dùng Claude Code, tháng 10/2025–04/2026): con người đưa ~70% quyết định planning, Claude thực hiện ~80% execution — autonomy cao không phải loại con người khỏi vòng lặp, mà chuyển họ từ làm từng bước sang quyết định hướng đi tiếp theo. Trong một nghiên cứu khác của Anthropic, Claude Code hỏi làm rõ nhiều hơn gấp đôi số lần người dùng ngắt nó; người dùng giàu kinh nghiệm (~750 session so với dưới 50) có xu hướng auto-approve và ngắt để theo dõi tiến độ nhiều hơn.

**Contract trước mỗi lần chạy.** Mọi lần chạy agent nên bắt đầu bằng một contract định nghĩa: goal (outcome muốn đạt, không phải hoạt động hay kỹ thuật); scope (domain làm việc và kỹ thuật được phép); non-goals (cái gì không thuộc mục tiêu); tools và permissions; stopping condition (khi nào dừng — tốt nhất là một biến đo được); evidence (test, screenshot, log, database record cụ thể, độc lập với agent); escalation (ai can thiệp trong trường hợp nào, kể cả ai vận hành agent); budget (giới hạn thời gian, effort, token — token là budget của model lớn — và có thể giới hạn số lần thử và mức độ song song).

**Metrics khiến autonomy đáng tin hơn.** Quyết định metric sau khi chạy xong có lẽ không đủ; đặt metric trước, trong một doc ngắn gọn. Các metric gợi ý theo dõi theo từng mức: mean time between interventions; longest successful unattended run với work được chấp nhận; tỉ lệ action chạy trong sandbox so với escalated; tỉ lệ action auto-approved so với rejected; mean số action của agent trên mỗi instruction của con người; clarification request rate và interrupt request rate; review time trên mỗi change được chấp nhận; rework rate theo từng mức confidence; defect escape rate theo từng mức confidence; token cost trên mỗi accepted change. Các metric này kể một câu chuyện: một agent bận rộn vì handoff của con người là Level 4 có dashboard; một agent thận trọng, không tiến lên nếu thiếu automated intake, retry và bằng chứng tốt, là Level 5 có gate thật.

**Leo thang an toàn: mỗi lần một trục.** Bắt đầu với một supervised agent làm một scoped task tạo ra bằng chứng thành công có thể bảo vệ được (Level 1, nếu gọn gàng). Rồi mở rộng dần theo ba hướng trực giao: parallelize task khám phá nặng về đọc (Level 4); thêm write agent trên worktree riêng với quy tắc sở hữu file chặt (Level 4); thêm recurring automation, rồi agent-led orchestration dựa trên issue, voice... Mỗi bước lên đều cần một bộ cơ chế an toàn mới cho failure mode mới: chạy dài đơn lẻ dẫn tới drift, context rot, mất liên lạc, lạc mục tiêu; background work dẫn tới giả định lỗi thời và handoff yếu; quá nhiều song song dẫn tới merge conflict hoặc quyết định trùng; quá nhiều recurring work dẫn tới token spend âm thầm hoặc prompt lỗi thời; managed-by-exception dẫn tới review queue dài và alert fatigue. Cách sửa không phải "tin mạnh hơn" mà là thu hẹp scope, bằng chứng tốt hơn, rollback rẻ hơn, gate cứng hơn, ownership rõ hơn. Phân loại công việc theo rủi ro và độ dễ đảo ngược; áp dụng autonomy thận trọng, chỉ tăng khi bằng chứng ủng hộ mức cao hơn tích lũy dần. Một payment engine refactor được bảo vệ bởi test mạnh và reviewer agent với rollback path sạch có thể chịu autonomy cao hơn nhiều so với task documentation automation không có canonical truth nào. Mức autonomy nên đi theo quy trình verification, không đi theo tên task.

**4 anti-pattern:**
1. **Autonomy as status** — mức autonomy thành huy hiệu địa vị vô nghĩa; autonomy cao bị coi là bằng chứng năng lực thay vì an toàn, agent bị chạy nóng hơn mức verification chống đỡ được. Cách sửa: khen thưởng người chọn đúng mức autonomy và kiên quyết không vượt quá.
2. **Permission laundering** — approval fatigue dẫn tới việc cấp cho agent và tool quyền rộng hơn mức cần thiết rất nhiều. Cách sửa: boundary tốt hơn — sandbox profile, scoped writable root, allowlisted command, hook, Auto-review.
3. **Summary substitution** — bản tóm tắt công việc của agent thay thế cho review, giả định tóm tắt là đủ. Cách sửa: đóng gói cùng evidence packet như review thủ công hoàn toàn (diff, test, log, screenshot, reviewer finding, risk, gap...), tránh cognitive surrender.
4. **Fleet cosplay** — hàng chục agent chạy song song nhưng con người vẫn điều phối từng dependency bằng tay. Cách sửa: shared state, ownership rule, dependency tracking tốt hơn; giới hạn WIP nhỏ buộc phải mã hóa và ghi lại các bước điều phối cho tới khi orchestration tự động hóa được.

**Bài tập calibration.** Xem lại 10 task gần nhất làm cùng agent. Với mỗi task, ghi lại: mức autonomy đã dùng, rủi ro, độ dễ đảo ngược, bằng chứng đã tạo để đáp ứng verification, thời gian review, có phải rework không, và mức autonomy đã chọn có còn phù hợp lần sau không.

**Hình cuối bài gốc — "New work is real work" (hình trong bài gốc).** Hình này không vẽ lại thang 6 mức mà diễn đạt hệ quả của nó: "Automation moves the floor" — lớp task tự động (typing, boilerplate, first drafts, routine fixes, repeated checks) chìm xuống dưới, còn engineering "moves up a level": ít keystroke hơn nhưng "more surface area" (bề mặt trách nhiệm rộng hơn). Công việc mới của engineer gồm ba mảng: **loop design** (cái gì chạy, khi nào, vì sao), **evidence design** (cái gì chứng minh là nó đã chạy đúng), **brownfield care** (giữ hệ thống thật khỏe mạnh). Kết luận của hình: "Not less engineering" — không phải ít engineering hơn, và các nút thắt mới là coordination, verification, maintenance, product judgment và incident learning.

![New work is real work — automation moves the floor, engineering moves up a level](assets/agentic-autonomy-levels/3-calibrated-autonomy.webp)
*Hình gốc từ bài viết của Addy Osmani.*

Nhận xét thêm: khung 6 mức này chồng chéo với bài "Loop Engineering" (cùng tác giả) ở Level 3–5 — hai bài nên đọc cùng nhau: bài này cho biết *chọn mức nào*, bài kia cho biết *xây loop ra sao*. Nhận xét thêm: các con số Anthropic là dữ liệu telemetry của chính nhà cung cấp Claude Code, nên đọc như bằng chứng về hành vi người dùng của một tool cụ thể, không phải chân lý phổ quát về mọi agent.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Phân loại task trước khi giao:** với mỗi task, ghi rủi ro (hỏng thì sao) và độ dễ đảo ngược (undo mất bao lâu, có rollback path không) — hai yếu tố này quyết định trần autonomy, không phải độ "hay" của task.
- [ ] **Bước 2 — Chọn mức và viết contract:** chọn một trong 6 mức; viết contract ngắn gồm goal, scope, non-goals, tools/permissions, stopping condition đo được, evidence cần có, escalation, budget (token, số lần thử, độ song song). Không chạy agent khi chưa có stopping condition đo được — đặc biệt ở Level 3 trở lên.
- [ ] **Bước 3 — Bắt đầu thấp, leo một trục mỗi lần:** khởi động ở Level 1–2 với task có giới hạn và bằng chứng rõ ràng; chỉ parallelize (Level 4) task khám phá nặng về đọc trước, rồi mới thêm write agent trên worktree riêng với ownership file chặt.
- [ ] **Bước 4 — Thiết lập verification tương ứng mức đã chọn:** Level 0–1 dùng approval từng thay đổi; Level 2 trở lên yêu cầu evidence packet (test pass, lint sạch, screenshot/log); Level 5 yêu cầu independent verification — implementer tách reviewer, test runner tách QA.
- [ ] **Bước 5 — Đặt metric trước khi chạy:** chọn 3–5 metric trong danh sách của tác giả (ví dụ: mean time between interventions, rework rate, defect escape rate, token cost per accepted change) và ghi vào doc ngắn; review metric sau mỗi đợt chạy để quyết định có tăng mức hay không.
- [ ] **Bước 6 — Chống 4 anti-pattern:** kiểm tra permission có đang rộng hơn mức cần không (permission laundering); yêu cầu evidence packet thay vì chỉ đọc summary (summary substitution); không chạy fleet song song khi vẫn điều phối dependency bằng tay (fleet cosplay); không khen autonomy cao vì bản thân nó (autonomy as status).
- [ ] **Bước 7 — Calibration định kỳ:** mỗi tuần hoặc mỗi 10 task, làm bài tập calibration — ghi mức đã dùng, rủi ro, reversibility, evidence, review time, rework — và điều chỉnh mức cho lần sau.

## 4. Giới hạn

- Khung 6 mức là mô hình của tác giả, gộp hai trục thành một thang leo duy nhất với giả định orchestration chỉ xuất hiện gần đỉnh — trong thực tế một team có thể có orchestration cao mà agency từng agent thấp, và mô hình một thang sẽ không mô tả đúng trường hợp đó.
- Các ví dụ tính năng gắn chặt với Claude Code và Codex tại thời điểm giữa 2026 (ví dụ `/goal`, `/loop`, Auto-review, Symphony spec của OpenAI) — tên lệnh và tính năng có thể đổi, và tool khác có thể không có tính năng tương đương.
- Số liệu Anthropic (70% planning / 80% execution, ~400.000 session) là telemetry của một nhà cung cấp duy nhất, trên người dùng Claude Code, giai đoạn 10/2025–04/2026 — không suy ra cho mọi agent hay mọi team.
- Bài viết không đưa ngưỡng số cụ thể cho các metric (ví dụ rework rate bao nhiêu thì phải hạ mức) — người áp dụng phải tự đặt ngưỡng theo bối cảnh của mình.
- Level 5 (managed-by-exception) được mô tả chủ yếu qua ví dụ và spec đề xuất (Symphony), chưa phải thực hành đã phổ biến — áp dụng nguyên xi cho team nhỏ có thể thừa thãi và tốn kém.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/agentic-autonomy-levels/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-07-02
- Thang đo một trục được tham chiếu: Steve Yegge, "Welcome to Gas Town".
- Số liệu hành vi người dùng: Anthropic, phân tích ~400.000 session Claude Code của ~235.000 người (10/2025–04/2026).
