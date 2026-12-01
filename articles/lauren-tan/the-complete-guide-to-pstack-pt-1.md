---
title: "The Complete Guide to pstack, Pt. 1"
author: "Lauren Tan"
source_url: "https://x.com/i/article/2094151284949688320"
date_read: 2026-12-01
topic: review-va-chat-luong
source: lauren-tan
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Cursor, Grok Bot]
status: distilled
---

# The Complete Guide to pstack, Pt. 1

## 1. Tóm tắt

Bài đầu tiên trong loạt hướng dẫn pstack của Lauren Tan (@poteto, X Article, 31/08/2026): kỹ năng quan trọng nhất trong hộp công cụ của bạn không phải viết code nhanh, mà là một verification skill chất lượng cao — dạy agent tự kiểm chứng công việc của mình trên app thật. Verification là hạ tầng quan trọng (critical infrastructure), không phải "chỉ là một skill": agent kiểm chứng được thì mới tự chạy tới khi xong việc mà không cần bạn làm nút thắt cổ chai, và cả team — kể cả người không viết code — đều hưởng lợi.

Bài hướng dẫn xây skill đó cùng tác giả: cài pstack, chạy `/create-verification-skill` để agent tự viết một CLI điều khiển app của bạn cộng một Feature Map, rồi dùng cloud agent để chạy song song và duy trì skill hàng ngày bằng `/maintain-verification-skill`. Đây là phần tiếp nối trực tiếp của "Loops You Can Trust" trong kho — bài đó kể câu chuyện skill verification đầu tiên ra đời thế nào, bài này dạy làm một skill như vậy cho app của chính bạn.

![Biểu đồ commits của tài khoản poteto: tổng 4.420 commits; riêng tháng 08/2026 là 2.011 commits, cột bắt đầu tăng từ giữa 2026](assets/the-complete-guide-to-pstack-pt-1/fig-a-commits-august-2026.jpg)

*Hình duy nhất nhúng trong note: biểu đồ commits của tác giả — 2.011 commits trong tháng 08/2026, tổng 4.420 commits. Lưu ý: hình đếm commits, còn bài viết nói về PRs ("ship 2,000 PRs a month") — hai đơn vị khác nhau, xem Giới hạn. 5 hình còn lại trong bài đã đọc trực tiếp, xem Giới hạn.*

## 2. Ý chính

**Volume chỉ có nghĩa khi chất lượng không rơi.** Tác giả chưa từng coi trọng số dòng code hay số PR — trước thời agent, đó là vanity metric. Nhưng xây pstack xong cô đổi ý: volume có ý nghĩa khi bạn giữ được, thậm chí tăng được, chất lượng sản phẩm trong lúc agent làm việc. Ví dụ: vào Grok Bot được khoảng 2 tháng, codebase còn mới nhưng đang lớn nhanh, team land hàng trăm PR mỗi ngày, pstack giúp cô giữ chất lượng code cao cho mọi người trong lúc liên tục monitor, refactor, thêm lint và check, và làm feature. Cô tự nhận vai "gardener" của Grok Bot: lặng lẽ xem dòng PR chảy vào codebase, ngửi mùi — cái `isRecord` thứ ba trong tuần, lint suppression lan như dây thường xuân — nhổ cỏ trước khi nó nhấn chìm khu vườn. "Every weed you pull becomes a rule, so it can't grow back."

**Verification là hạ tầng quan trọng, không phải một skill lẻ.** Định nghĩa của tác giả: verification nghĩa là agent có thể tự kiểm chứng công việc của mình — nó cứ chạy cho tới khi xong task vì giờ nó tự khép vòng lặp mà không cần bạn làm bottleneck. Một verification skill tốt khuếch đại output của cả team, kể cả non-engineers; làm tốt thì "100-1000x your whole team's output" (con số của tác giả, xem Giới hạn). Vì vậy cô coi nó như critical infrastructure và khuyên đầu tư như hạ tầng — thậm chí đặt oncall rotation cho nó.

**Xây skill cùng tác giả: cài pstack, chạy `/create-verification-skill`.** Bắt đầu bằng cách cài pstack rồi chạy `/create-verification-skill`. Tác giả cũng khuyên thêm Dr Eggbot vào roster — bot của cô giúp tạo bot chất lượng cao, ships kèm pstack; nó dạy coding bot cách dùng pstack và cũng tạo được non-coding bot với cùng độ nghiêm ngặt. Nhờ Dr Eggbot tạo một engineer bot rồi bảo bot đó chạy `/create-verification-skill` và lập routine hàng ngày chạy `/maintain-verification-skill`. Trong lúc đó, bài đi qua những gì skill làm và cách nó tạo ra một verification skill chất lượng cao cho app của bạn. Tác giả đã chắt toàn bộ verification skill dùng để build Grok Bot và Cursor thành một meta-skill: nó dạy agent cách tạo một skill chất lượng cao cho chính app của bạn.

**Chọn tech stack để agent kiểm chứng được.** Đây là điểm tác giả nhấn mạnh nhất về stack: app Electron hay web thì tận dụng được tooling debug phong phú của hệ sinh thái JS — ví dụ Chrome DevTools Protocol (CDP) cho phép dùng đúng tooling của browser devtools; app iOS thì dùng simulator. Lý tưởng nhất là agent tương tác được với app, debug được, lấy được perf trace và mọi tooling dev mà bạn vẫn dùng khi code tay. Không có runtime giàu có thì nhờ agent tự tạo tool (lldb, hoặc package chạy dạng sidecar trong dev environment), hoặc dùng những gì mình có. Tác giả nói thẳng: verification quan trọng tới mức cô "unironically" khuyên tự xây tooling debug phong phú, thậm chí chọn tech stack khác, để có lợi thế bất công và năng suất cực cao khi build phần mềm. Stack càng khó debug và điều khiển thì dùng agent càng khó có hiệu quả.

**Build the Lever: cho agent tool, không chỉ markdown.** Nguyên tắc "Build the Lever" của pstack: khi tạo skill, ưu tiên đưa cho agent tool thay vì chỉ markdown. Với verification skill, đó là một CLI nhỏ script hoá việc tương tác và debug app của bạn thành một utility thân thiện với agent. Lợi ích kép: agent tốn ít token hơn (chạy một lệnh CLI thay vì viết throwaway script để click vào thứ gì đó), và skill trở nên reproducible và testable hơn. Ví dụ giả định trong bài — một CLI cho app Electron tên Atlas:

```bash
# health
node .cursor/skills/verify-atlas/control-atlas.mjs doctor
# open a blank thread and send
node .cursor/skills/verify-atlas/control-atlas.mjs new-session
node .cursor/skills/verify-atlas/control-atlas.mjs send "list open tasks in this project"
# keyboard path
node .cursor/skills/verify-atlas/control-atlas.mjs press "Meta+KeyN"
# accessibility snapshot of the live UI
node .cursor/skills/verify-atlas/control-atlas.mjs snapshot
# screenshot for evidence
node .cursor/skills/verify-atlas/control-atlas.mjs screenshot /tmp/atlas-proof.png
# wait for streaming / layout to settle
node .cursor/skills/verify-atlas/control-atlas.mjs wait-settle
# flip a feature flag for the session
node .cursor/skills/verify-atlas/control-atlas.mjs feature-flag rooms_v2 on
```

Các nhóm lệnh khác nên cân nhắc: Inspection (`info`, `snapshot`, `screenshot`, `components`), Navigation (`home`, `new-session`, `select-project`, `select-runtime`, `scroll`), Interaction (`send`, `click`, `click-xy`, `aria-click`, `type`, `press`, `eval`, `upload-image`, `add-context`, `feature-flag`), Performance (`trace`, `profile`, `record`, `perf-metrics`, `wait-settle`), Streaming (`console`, `network-log`, `network-summary`), Health & cleanup (`doctor`, `cleanup`, `watch --restart`).

**Thiết kế CLI thân thiện với agent.** Tác giả khuyên dành thời gian làm CLI tốt và không lỗi trước khi làm gì cao cấp hơn, và nhờ agent thiết kế theo các tính chất: API dễ compose — triết lý deep modules của John Ousterhout; mọi lệnh có side effect phá hoại tiềm ẩn phải có option `--dry-run`; dùng subcommand để dần dần hé lộ chức năng thay vì dồn hết một lúc; error message phải rất mô tả và nói cho agent biết nên làm gì thay vào; `--help` text phong phú; output trả về dạng machine-readable (ví dụ JSON). Song song đó là trải nghiệm dev của app: seed dev database, xử lý auth/test user, API gọi sang test/staging environment, cách dựng dev environment nhất quán. Tất cả những thứ này đằng nào bạn cũng phải nghĩ khi tự viết code — hãy coi CLI là utility chính để agent làm dev work trên app của bạn, giữ nó được maintain tốt và test kỹ.

**Song song hoá: cloud agent thay vì worktree.** Khi verification skill đã giúp land vài PR, câu hỏi tiếp theo là chạy song song nhiều agent hơn. Bản năng đầu tiên là thêm worktree support — mỗi agent một bản copy có theo dõi của repo để sửa trong isolation. Tác giả khuyên KHÔNG làm vậy: worktree tốn nhiều storage và tài nguyên máy, tối đa khoảng 10 agent song song tuỳ repo lớn cỡ nào và máy mạnh cỡ nào. Cách tốt hơn nhiều: Cursor cloud agent — agent chạy trên cloud, trên hạ tầng của Cursor, có máy tính thật: cài dependency, chạy app, quay video, chụp screenshot, tương tác với app như người dùng thật. Nếu đã đầu tư làm dev experience tốt ở bước trước thì setup cloud agent không phải việc lớn; lần build đầu xong thì snapshot lại để các lần chạy sau khởi động nhanh. Tác giả khuyên bỏ thời gian setup cloud agent vì nó mở ra bước nhảy vọt về năng suất song song — bài sau sẽ cho thấy cách cô chạy hàng trăm subagent song song trên cloud.

**Feature Map: bộ nhớ vật chất hoá của app.** App càng phức tạp, agent càng cần hướng dẫn để tìm feature và tương tác với chúng. Giải pháp của tác giả là Feature Map: một bản đồ dễ tìm kiếm của mọi feature trong app — feature làm gì, và đi tới nó thế nào từ góc nhìn người dùng. Bài đưa ví dụ Feature Map cho app hư cấu Atlas: vài file markdown được nhắc trong SKILL.md của verification skill, đặt trong thư mục `references/features` cùng README.md làm bản đồ tổng; mỗi feature có 4 phần: sub-features, cách đi tới (user POV), cách điều khiển bằng control-atlas, và gotchas. Ví dụ Preferences: overlay full-screen mở bằng gear hoặc Cmd/Ctrl+,, nav trái các tab (General, Appearance, Models, Plan & Usage...), search trong overlay bằng Cmd/Ctrl+K, theme-picker ở Appearance; gotchas như đóng settings giữa chừng làm focus rơi vào chỗ vô dụng (dùng `new-session` hoặc `home` để hồi), một số tab bị entitlement-gated. Tác giả gọi Feature Map là "materialized memory": nếu đã dùng agent lâu thì bạn quen với memory — markdown file, Obsidian vault, hay vector database. Theo cô, codebase mới là dạng memory tối thượng — code là hình chiếu của mọi quyết định bạn và team đã làm, là source of truth cho chuyện gì đã xảy ra và mọi thứ thực sự hoạt động ra sao. Feature Map chỉ là dạng compact hơn của nó, thiết kế để tiết kiệm token; và vì nó chỉ là markdown trong một skill, mọi người đóng góp vào codebase đều hưởng lợi từ shared memory này. Bạn không cần tự viết: chạy `/create-verification-skill`, agent sẽ tự đi qua app, catalog mọi thứ và tạo reference cho bạn.

**Duy trì skill: chạy `/maintain-verification-skill` mỗi ngày.** Vì Feature Map kết hợp CLI là lý do verification skill của pstack tốt tới vậy, duy trì skill trở nên rất quan trọng. Tác giả khuyên chạy `/maintain-verification-skill` ít nhất một lần mỗi ngày để agent luôn có chi tiết mới nhất về cách điều khiển app. Khi dùng verification skill nhiều, agent cũng tự cập nhật chúng trong lúc làm việc trên app — `/maintain-verification-skill` bắt những gì còn sót.

**Cách dùng verification skill hàng ngày.** Bài đưa ví dụ repo skill cho app hư cấu: github.com/poteto/verification-skill-example. Cách dùng điển hình: bắt đầu prompt bằng `/poteto-mode`; trên Cursor có thể bấm Opt + Enter thay vì Enter khi autocomplete `/poteto-mode` — nó ghim skill thành Custom Mode để agent được nhắc dùng skill mỗi turn mới. Trên Grok Bot: cài plugin rồi gõ `/poteto-mode`. Ví dụ build feature: "`/poteto-mode` build <mô tả feature, context hữu ích>. use /control-app to verify your changes and show me a video and screenshots as proof" — với `/control-app` là kết quả của `/create-verification-skill`. Trên Grok Bot thì prompt tương tự nhưng bảo bot spawn một cloud agent thay vì tự làm — bot rảnh làm việc khác và context window sạch; cô coi bot như coordinator quản lý và giám sát cloud agent, và cloud agent có máy riêng nên tận dụng được đủ model của Cursor. Ví dụ perf work: spawn cloud agent dùng `/poteto-mode` cải thiện initial loading time — đầu tiên dùng `/control-app` lấy trace của status quo, xác định cơ hội cải thiện, rồi fix có mục tiêu và dùng `/control-app` + `/swarm` để xác nhận win. `/swarm` là một trong những skill kết hợp tốt nhất với verification skill: nó fan-out bao nhiêu cloud agent tuỳ ý chạy verification skill, để xác nhận perf win với sample đủ lớn hoặc fuzz app để chắc không break/regress gì. Ví dụ tự động reproduce báo cáo người dùng: khi hài lòng với verification skill, nhét nó vào Grok Bot routine hoặc Cursor Automation để chạy theo lịch hoặc trigger theo event — ví dụ pipe user feedback vào Slack, bot nghe mọi báo cáo và tự reproduce bằng cloud agent; nếu verification skill và Feature Map đủ tốt thì có thể quyết định auto-fix luôn.

**Đầu tư vào skill như đầu tư hạ tầng.** Kết bài: một khi đã tạo verification skill, giữ nó sắc bén bằng `/maintain-verification-skill`, tiếp tục cải thiện CLI, đầu tư vào skill như đầu tư critical infra — thậm chí đặt oncall rotation cho nó, vì nó mở khoá năng suất 100-1000x cho team. Skill này là nền tảng cho nhiều skill khác sẽ nói trong guide pstack, và compose rất đẹp với tất cả.

Nhận xét thêm: bài này là "làm thế nào" cho nguyên tắc "dạy agent verify trước khi loop" trong "Loops You Can Trust" — bài đó kể skill `/control-glass` ra đời từ một ca cháy hiệu năng và loop triage → repro → fix → verify; bài này tách phần "tạo verification skill" thành một meta-skill có thể chạy lại cho bất kỳ app nào, và thêm hai mảnh mà bài trước chỉ nhắc qua: Feature Map (bộ nhớ vật chất hoá) và cloud agent (song song hoá không cần worktree).

Nhận xét thêm: "mỗi weed nhổ được thành một rule" ở đây là cùng một tinh thần "encode the fix" với correction ladder của chính tác giả (sửa được bằng code thì sửa bằng code, bắt được bằng check thì bắt bằng check) và với ablation của team Claude Code trong note Boris "We Cut 80% of Claude Code's Prompt" — chỉ khác là ở đây rule sinh ra từ việc làm vườn hàng ngày trên codebase thật, không phải từ một đợt dọn prompt.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Cài pstack và chạy `/create-verification-skill`:** cài plugin pstack (Cursor: `/add-plugin pstack`; Claude Code: `/plugin marketplace add cursor/plugins` rồi `/plugin install pstack@cursor-plugins`), chạy `/setup-pstack` một lần, rồi chạy `/create-verification-skill` trong repo của bạn. Thêm Dr Eggbot vào roster nếu muốn một bot chuyên tạo bot.
- [ ] **Bước 2 — Kiểm tra CLI mà skill sinh ra:** chạy `doctor` trước để biết instance có đáng điều khiển không; thử `snapshot`, `screenshot`, `send` trên một feature thật. CLI phải chạy được end-to-end trước khi tin nó — giống như skill tự chứng minh chính nó trước khi bàn giao.
- [ ] **Bước 3 — Làm CLI tốt và không lỗi trước khi làm gì cao cấp hơn:** bổ sung lệnh còn thiếu cho các surface của app (đặc biệt là flow hay break); kiểm tra `--dry-run` cho lệnh phá hoại, error message có nói agent nên làm gì thay vào không, output có dạng JSON không. Coi CLI là utility chính của agent trên app của bạn.
- [ ] **Bước 4 — Kiểm tra Feature Map:** mở `references/features/README.md` xem agent đã catalog đủ feature chưa; thử đi theo một feature file từ góc nhìn người dùng (mở feature bằng cách người dùng mở, không phải bằng code path). Feature thiếu hoặc sai thì sửa trước khi scale.
- [ ] **Bước 5 — Chạy `/maintain-verification-skill` mỗi ngày:** đặt routine/lịch chạy hàng ngày; mỗi lần app đổi (thêm feature, đổi flow, đổi entitlement) thì chạy lại. Skill drift khỏi app là cách verification âm thầm chết.
- [ ] **Bước 6 — Prefix mọi task nghiêm túc bằng `/poteto-mode`:** gõ `/poteto-mode` đầu prompt, kèm điều kiện xong và bằng chứng cần (video, screenshot, trace). Trên Cursor, bấm Opt + Enter để ghim thành Custom Mode cho đỡ quên.
- [ ] **Bước 7 — Chỉ song song hoá sau khi verification chạy tốt:** land vài PR bằng verification skill trước; rồi mới setup cloud agent (build đầu xong thì snapshot để lần sau khởi động nhanh). Đừng bắt đầu bằng worktree — tốn tài nguyên và chỉ chạy được khoảng 10 agent.
- [ ] **Bước 8 — Dùng `/swarm` để xác nhận win có đo đếm:** với perf work, lấy trace baseline trước, fix có mục tiêu, rồi fan-out swarm chạy verification skill để xác nhận win với sample đủ lớn hoặc fuzz để chắc không regress.
- [ ] **Bước 9 — Pipe user feedback vào routine để auto-repro:** khi verification skill đủ tốt, cho bot nghe kênh feedback (Slack...) và tự reproduce bằng cloud agent; chỉ bật auto-fix khi repro đã đáng tin qua nhiều lần chạy.

## 4. Giới hạn

- 6 hình trong bài đã đọc trực tiếp ngày 01/12/2026: chỉ 1 hình nhúng vào note — biểu đồ commits (fig-a-commits-august-2026.jpg, 68.268 byte). 5 hình còn lại là ảnh minh họa/screenshot (cover, Activity Monitor của Grok Bot, thẻ Dr Eggbot, ô nhập Cursor với chip poteto-mode, ô nhập Grok Bot với chip Poteto Mode) — nội dung mô tả đầy đủ trong tài liệu nguồn biên soạn (`sources/the-complete-guide-to-pstack-pt-1-lauren-tan-2026-08-31-source-material.txt`, mục 2), không nhúng vì không có diagram dữ liệu.
- "Ship 2,000 PRs a month" và "100-1000x your whole team's output" là con số tự báo cáo của tác giả, chưa kiểm chứng độc lập; các nguồn thứ cấp cũng chỉ trích lại như claim của tác giả. Biểu đồ commits trong bài đếm commits (2.011 commits tháng 08/2026, tổng 4.420), không phải PRs — đừng đồng nhất hai đơn vị.
- Ngày bài viết: các nguồn thứ cấp ghi 31/08/2026; snowflake của article ID cho 30/08/2026 19:52 UTC = 31/08/2026 02:52 giờ Việt Nam, khớp khi tính theo giờ địa phương; promo post đăng 31/08 16:09 UTC. Mirror ghi "Published: 2026-10-01" là ngày mirror đăng lại, không phải ngày bài gốc.
- 3 code block trong bài: khảo sát pilot ghi 3 block lỗi import ("Some content could not be imported") trên một mirror khác; kiểm chứng lại ngày 01/12/2026 trên mirror pstack.ganhai.cloud thì cả 3 block đều đầy đủ (ví dụ CLI control-atlas.mjs, danh sách lệnh gợi ý, ví dụ Feature Map Preferences) và khớp với skill verify-atlas thật trong repo poteto/verification-skill-example. Ghi chú này giữ lại để đối chiếu nếu mirror đổi.
- Ví dụ CLI trong bài là ví dụ giả định (bài nói rõ "hypothetical example") cho app hư cấu Atlas; repo ví dụ poteto/verification-skill-example ghi rõ driver scripts không kèm theo — chỉ tài liệu hướng dẫn dùng, không chạy được ngay.
- pstack đã đổi nhiều từ 08/2026 (đối chiếu 0.15.46 ngày 21/11/2026): `/control-glass` nay nằm trong verification skill, `/architect` thu gọn từ 16/11/2026; số playbooks các nguồn ghi khác nhau (22 ở bản cũ, 23 ở 0.15.x) nên note không ghi số playbooks. Kiểm tra repo cursor/plugins hiện tại trước khi áp dụng nguyên văn tên skill, lệnh và đường dẫn.
- Grok Bot, Cloud Agents, Custom Mode (Opt+Enter) là tính năng riêng của Cursor; Dr Eggbot là bot của tác giả chạy trên nền tảng Grok Bot — thẻ của nó ghi "created by a third-party user, not by SpaceXAI".
- Bài chỉ nói về verification skill cho app có UI/runtime điều khiển được (Electron/web/iOS); app không có runtime giàu có thì phải tự xây tool (lldb, sidecar) — bài không đi sâu trường hợp này ngoài một câu nhắc.

## 5. Nguồn

- Bài gốc: https://x.com/i/article/2094151284949688320 — Lauren Tan (@poteto), X Article "The Complete Guide to pstack, Pt. 1", đăng 31/08/2026 (snowflake article ID → 30/08/2026 19:52:28 UTC = 31/08/2026 02:52 +07). Toàn văn lấy qua mirror pstack.ganhai.cloud ngày 01/12/2026 (x.com bị chặn trực tiếp); mirror ghi "Published: 2026-10-01" là ngày mirror đăng lại.
- Promo post: https://x.com/poteto/status/2094457600259842065 — "I'm writing a guide to pstack! Here's part one.", đăng 31/08/2026 16:09:39 UTC (đọc nguyên văn qua fxtwitter API).
- Repo ví dụ: https://github.com/poteto/verification-skill-example — `.cursor/skills/verify-atlas` (SKILL.md đọc toàn văn, 5.461 byte) khớp ví dụ CLI và Feature Map trong bài; driver scripts không kèm theo.
- Skill gốc: https://github.com/cursor/plugins/tree/main/pstack/skills/create-verification-skill — SKILL.md đọc toàn văn (6.533 byte): 5 mục Interview the repo → Generate the skill → Seed the feature map → Prove the skill → Offer the maintenance loop, khớp mô tả trong bài.
- Đối chiếu: ryanxcharles.com "Verification Is the New Programming" (15/11/2026); fakenerd.ai/pstack-poteto (thứ tự đọc, đối chiếu 0.15.46 ngày 21/11/2026); agmazon.com pstack guide (timeline, "~2,000 PRs/month"); blog.duyet.net/note/pstack (bảng 8 bước áp dụng, ghi rõ số PR là self-reported); codekuli.com pstack guide (22 playbooks, bản cũ).
- Bài liên quan cùng tác giả trong kho: "Loops You Can Trust" (câu chuyện skill verification đầu tiên, `/control-glass`, loop triage → repro → fix → verify).
- Bài liên quan cùng chủ đề trong kho: "How the Claude Code team thinks about verification" của Addy Osmani, "LLM Knowledge Bases" của Karpathy (ghi kiến thức ra file để đọc lại), "Boris Cherny: We Cut 80% of Claude Code's Prompt" (ablation, encode the fix).
- Tài liệu nguồn biên soạn: `sources/the-complete-guide-to-pstack-pt-1-lauren-tan-2026-08-31-source-material.txt` (29.864 byte — toàn văn bài gốc, mô tả 6 hình đã đọc trực tiếp, đối chiếu thứ cấp, điểm chưa xác minh, ghi chú 3 code block, danh sách ứng viên Lauren Tan).
