---
title: "Audit your Agent files"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/audit-your-agent-files/"
date_read: 2026-11-16
topic: review-va-chat-luong
source: addy-osmani
type: checklist
applies_to: [greenfield, brownfield, solo, team]
tool: [claude-code]
status: distilled
---

# Audit your Agent files

## 1. Tóm tắt

Cấu hình của coding agent có half-life: model cải thiện, harness thêm khả năng, codebase thay đổi, nhưng instruction viết cho phiên bản cũ vẫn ở lại — và càng thêm rule thì file càng phình, adherence càng giảm, chất lượng có thể tệ đi. Bài viết tổng hợp nghiên cứu thực nghiệm gần đây về giá trị (không đồng nhất) của skill cá nhân hóa và context file, rồi đưa ra quy trình audit thực tế: chạy `/doctor` của Claude Code mỗi vài tuần, review memory riêng bằng `/memory`, archive trước khi xóa, và kiểm chứng việc gỡ bỏ bằng cách chạy thử một task thật với raw model.

## 2. Ý chính

**Cấu hình agent có half-life — và nỗi đau giữ file gọn là thật.** Nhiều developer than phiền giữ skill và CLAUDE.md/AGENTS.md dưới 200 dòng (mục tiêu chính thức) rất khó; file phình lên làm tăng token cost và có thể làm agent tệ đi. Lời khuyên chính thức là xóa định kỳ CLAUDE.md, skill và hook mỗi vài tháng rồi build lại chỉ phần quan trọng — nhưng nhiều người sợ chất lượng sẽ rơi mạnh và không có cách khôi phục nhanh để thử. Tác giả đồng ý một phần: model và harness thực sự tốt lên nhiều, nên instruction cũ có giá trị hết hạn; nhưng việc thử nghiệm lời khuyên đó không dễ như lời khuyên nghe có vẻ.

**Toàn cảnh "agent environment" — mọi thứ lặng lẽ tích tụ giữa người dùng và model.** Tám thành phần: context files (CLAUDE.md, AGENTS.md — vượt 200 dòng, mỗi lần một rule); Agent Skills (cài một lần, giữ mãi — có người từ 250 skill xuống còn 25); Plugins (bundle lặng lẽ mang theo skill riêng); MCP servers (vẫn kết nối, hiếm khi gọi, luôn tốn chi phí); Hooks (latency trên mọi session, mãi mãi); Memory (preference cũ sống sót qua repo gọn gàng — audit bằng `/memory`); Commands, subagents (thường lặp lại thứ context file đã nói); Permissions, settings — quy tắc duy nhất ở đây thực sự ràng buộc agent. Mỗi thứ đều được thêm vào vì một lý do; audit chỉ là câu hỏi lý do đó còn đúng không. Cài một skill hữu ích và giữ nó mãi mãi là hai quyết định riêng biệt.

![Sơ đồ 8 thành phần của agent environment — context files, Agent Skills, Plugins, MCP servers, Hooks, Memory, Commands/subagents, Permissions/settings](assets/audit-your-agent-files/01.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Tác giả vẫn tin vào skill, nhưng các critique là chính đáng.** Ông duy trì Agent Skills (pack tập trung SDLC); bạn ông Paul Bakaus duy trì Impeccable (pack tập trung design). Skill được xem là abstraction tốt để biến generalist thành specialist, chạy tốt trên nhiều agent và harness. Nhưng: không có playbook chuẩn cho cách viết skill, nhiều skill pack có description mỏng hoặc workflow mơ hồ; skill hygiene ngày càng quan trọng. Thử skill cộng đồng cho nhiều project song song thì sau vài tháng skill local tích tụ, và thực tế chỉ dùng một phần nhỏ. Trên Hacker News, tranh luận chia phe: người thấy có giá trị, người gọi là net negative, người cho rằng thiếu bằng chứng, người phàn nàn token cost nặng và không đáng tin. Tác giả thừa nhận khó đưa ra bằng chứng rằng skill là net positive cho mọi workflow.

**Vì sao cấu hình agent thối rữa (ratchet).** Chu trình bốn bước: agent sai một lần (theo cách gây đau) → thêm một rule (hợp lý nếu xét riêng lẻ) → file phình ra (làm loãng thứ quan trọng) → adherence giảm (chất lượng tệ đi) → vòng lặp lại. Các dạng thường gặp trong chính file của tác giả: ví dụ dài hơn nhiều so với rule nó minh họa; nội dung mà README, manifest hoặc skill file đã có; thêm rule mỗi khi agent lỗi và không bao giờ gỡ; rule quá cụ thể nhưng vẫn trượt outcome thực sự muốn. Kết quả: muốn một decision guide ngắn, cuối cùng build một knowledge base. Số liệu: nghiên cứu tháng 6 trên 100 repo phổ biến tìm thấy lint leakage ở 62%, context bloat ở 42%, skill leakage ở 35%; hầu hết file được audit có ít nhất một vấn đề; file thường vượt ngưỡng 200 dòng của Anthropic, có file tới hàng trăm hoặc hàng nghìn dòng, tốn token mỗi session.

![Chu trình ratchet khiến cấu hình agent thối rữa: agent sai → thêm rule → file phình → adherence giảm](assets/audit-your-agent-files/02.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Nghiên cứu nói gì — sáu kết quả đáng biết trước khi bảo vệ hay xóa bất cứ thứ gì:**
1. **Configuration smells trong AGENTS.md (100 repo):** 62% lint leak, 42% bloat, 35% skill leak; các smell thường đi cùng nhau.
2. **Context file có giúp coding agent? (288 runs, 17 task):** không tăng rõ rệt về correctness — chúng thay đổi *cách* agent làm việc, không thay đổi tần suất thành công. Ví dụ: một guide cảnh báo full test suite chậm nên Claude chạy test có mục tiêu hơn, đỡ tốn thời gian; nhưng không implement feature giỏi hơn.
3. **Personalized skill có giúp? (206 session, 13 developer):** skill generic thắng skill cá nhân. Skill của một developer cho kết quả tương đương skill mượn của người khác; skill generic xây từ nhiều developer hữu ích hơn tổng thể. Lưu ý: thí nghiệm dùng LLM developer simulator, nên coi là hứa hẹn chứ không phải kết luận cuối cùng.
4. **Agent cần bao nhiêu context để hành động?** Source trả lời 27/45 câu hỏi hành vi, summary chỉ 4/45 — vì summary làm mịn đúng những chi tiết nhỏ quan trọng. Thêm nữa, khoảng 9% lần chạy lại byte-identical vẫn đổi outcome.
5. **handbook.md (policy handbook 20–124 trang):** 36,2% strict pass ở cấu hình model tốt nhất trong 30 cấu hình; agent đôi khi tìm được rule liên quan rồi hành động ngược lại.
6. **Anthropic, "The new rules of context engineering":** cắt hơn 80% system prompt của Claude Code cho thế hệ model Claude 5 mà không mất mát đo được trên internal coding evaluation. Tác giả nhấn mạnh: đây không phải mục tiêu để copy — evaluation không công khai, chỉ đúng với model và harness cụ thể. Bài học: giá trị của instruction có thể hết hạn; archive trước, và nếu một rule bắt buộc phải luôn đúng thì mã hóa nó vào test, hook hoặc permission thay vì để làm prose mà model có thể làm mất.

![Sáu kết quả nghiên cứu về context file, skill cá nhân hóa và cắt system prompt](assets/audit-your-agent-files/03.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Skill cá nhân hóa: bắt đầu từ generic, thêm personal rule dần dần.** Một skill dựa trên lịch sử của một developer cho hiệu quả tương đương skill mượn của người khác; skill generic từ nhiều developer hữu ích hơn. Cá nhân hóa hứa hẹn hơn khi cùng một preference lặp lại qua nhiều task tương tự. Giá trị thực của skill nằm ở ví dụ cụ thể cho task đặc thù (ví dụ: nhiều cách tiếp cận scheduling với đủ quirk), chứ không phải chi tiết sở thích chung chung như "tôi thích format scheduling primitive trông thế này". Kết luận thực hành: bắt đầu với skill generic mạnh, thêm rule cá nhân dần; đừng promote một preference thành permanent agent memory chỉ vì đã nhắc tới một lần. Ở cấp team/org, skill có giá trị compounding: engineering culture, compliance rule, brand, tooling quirk nội bộ, cách tiếp cận review và provisioning được capture trong đó.

**Context file dùng để làm gì — chỉ ghi thứ model không suy ra được.** Nghiên cứu 288 runs / 17 task: context file không cải thiện correctness rõ rệt, nhưng thay đổi cách agent làm việc (chạy test mục tiêu hơn khi biết suite chậm). Nó dạy agent được: chạy check nào cho đúng, operation nào đắt, thứ gì không được chạm, file nào là generated, convention bất thường của project ở đâu. Nó không dạy được: phán đoán thiết kế tinh tế — các near miss thường là vấn đề implementation judgment, thêm prose về repo không giải quyết được. Và đừng tóm tắt code: prose summary trả lời 4/45 câu hỏi hành vi trong khi source trả lời 27/45. **Trỏ agent tới code thật, không phải mô tả về code.** Đừng nhồi generic advice về "viết clean code" vào context file.

![Context file nên ghi gì và không nên ghi gì: thứ model không suy ra được vs thứ prose không dạy được](assets/audit-your-agent-files/04.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Audit setup của chính tác giả bằng `/doctor`.** Lệnh `/doctor` của Claude Code là hygiene command: kiểm tra skill, MCP server và plugin không dùng so với context cost của chúng, CLAUDE.md over-specified, hook chậm, cruft. Khi chạy trên setup của mình, tác giả "sốc" vì những thứ còn lẩn quẩn mà ông đã quên hẳn — ví dụ: vài tháng trước ông thử một loạt writing skill / anti-slop skill của cộng đồng, hoàn toàn quên mình đã cài bao nhiêu, không biết chúng trigger cùng nhau hay cái nào ưu tiên, hay tất cả đều bị ignore. Có người đi từ 250 skill xuống còn 25. Cần phân biệt hai thứ cùng tên doctor: `/doctor` trong interactive session là configuration audit (báo cáo finding trước khi thay đổi gì; CLAUDE.md trimming cần Claude Code 2.1.206 trở lên); còn `claude doctor` trong shell chỉ là installation diagnostics, không nhìn một skill, hook hay context file nào — đây là lý do nhiều người báo cáo doctor "chỉ hiện status check". Và `/doctor` là triage, không phải judgment: nó không biết rule "không bao giờ đổi protocol field này" đang bảo vệ một integration khách hàng live hay chỉ mô tả một hệ thống đã xóa từ quý trước.

![So sánh hai lệnh doctor: /doctor trong session (audit cấu hình) vs claude doctor ngoài shell (diagnostics cài đặt)](assets/audit-your-agent-files/05.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Audit chất lượng, không chỉ số lượng.** Anthropic's Skill Creator giờ có evals và benchmark mode để kiểm tra chất lượng skill. Có tool cộng đồng kiểm tra SKILL.md (description tốt không, trigger rõ không, step và ví dụ rõ không) và auditor tập trung vào security. Một chi tiết quan trọng về chi phí thực: skill đã cài không dump toàn bộ body vào mọi prompt — tên và description load để discovery trong listing budget mặc định 1% context window (description bị rút ngắn trước khi vượt budget), body chỉ load khi được invoke rồi ở lại hết session. Vì vậy lý do thật để prune là: discoverability (model chọn từ list; list dài thì chọn tệ hơn), accidental triggering (6 anti-slop skill — cái nào thắng, có xung đột không?), maintenance (mọi thứ đã cài là thứ mình đang sở hữu), và sự rõ ràng của chính mình (không thể suy luận về một setup mà mình đã quên). Chi phí của skill không dùng là confusion, không phải hàng nghìn token mỗi prompt — và đó vẫn là lý do đủ tốt để gỡ.

![Chi phí thực của một skill đã cài: tên và description luôn load để discovery, body chỉ load khi invoke](assets/audit-your-agent-files/06.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Audit theo cadence, rồi test việc gỡ bỏ.** Quy trình 5 bước: (1) **Archive** — snapshot setup trước để khôi phục chỉ tốn một phút, bước làm cho phần còn lại an toàn; (2) **Chạy `/doctor`** trên skill, plugin, MCP server, hook chậm, guidance trùng lặp, rồi `/memory` vì memory thối rữa theo lịch riêng; (3) **Gỡ** thứ bị flag và thứ không còn nhớ đã cài; (4) **Test không có chúng** — chạy một task thật và bảo agent không dùng skill local nào, chỉ dùng raw model và harness; (5) **Quyết định** — giữ việc xóa hoặc khôi phục bằng một lệnh. Lưu ý: coi bước 4 là smoke test, không phải proof — outcome của agent thay đổi ngay cả ở low temperature, nên lặp lại run nếu quyết định quan trọng; và fail đúng theo cách mà skill được viết ra để ngăn cũng là bằng chứng hữu ích — skill đó đã kiếm lại vị trí của mình. Cadence gợi ý: mỗi vài tuần hoặc mỗi tháng một lần. Động lực tâm lý đằng sau việc giữ mọi thứ: gỡ bỏ cảm giác không an toàn, thường là một cược rằng model và harness chưa cải thiện kể từ khi viết rule. Giữ setup càng lean càng tốt, và cụ thể đúng mức cần thiết.

![Quy trình audit 5 bước: Archive → Run /doctor → Remove → Test without them → Decide](assets/audit-your-agent-files/07.webp)
*Hình gốc từ bài viết của Addy Osmani.*


## 3. Áp dụng thế nào

- [ ] **Bước 1 — Archive trước khi đụng vào gì:** snapshot toàn bộ setup (CLAUDE.md/AGENTS.md, skill, plugin, MCP, hook, memory) vào git hoặc thư mục backup có ngày. Tiêu chí thoát: khôi phục được bằng một lệnh trong một phút.
- [ ] **Bước 2 — Chạy `/doctor` trong Claude Code session** (không phải `claude doctor` ngoài shell — hai lệnh khác nhau). Ghi lại findings: skill/plugin/MCP không dùng so với context cost, hook chậm, CLAUDE.md over-specified, guidance trùng lặp. Tiêu chí thoát: có danh sách findings viết xuống, chưa xóa gì.
- [ ] **Bước 3 — Review memory riêng bằng `/memory`:** memory thối rữa theo lịch riêng, preference cũ có thể sống sót dù file project đã gọn. Xóa hoặc sửa preference không còn đúng.
- [ ] **Bước 4 — Gỡ thứ bị flag và thứ không còn nhớ đã cài:** đặc biệt là skill thử nghiệm cộng đồng (ví dụ: nhiều anti-slop skill chồng nhau — chỉ giữ tối đa một, hoặc gỡ hết rồi test lại). Với mỗi thứ gỡ, ghi lý do một dòng.
- [ ] **Bước 5 — Test không có chúng (smoke test):** chạy một task thật, dặn agent không dùng skill local nào, chỉ raw model + harness. Tiêu chí thoát: task hoàn thành ở mức chấp nhận được, hoặc fail đúng theo cách skill từng ngăn (đó là bằng chứng skill xứng đáng ở lại). Lặp lại run nếu quyết định quan trọng, vì outcome thay đổi ngay cả ở low temperature.
- [ ] **Bước 6 — Quyết định giữ hay khôi phục:** giữ việc xóa, hoặc khôi phục từ archive bước 1. Không để trạng thái "tạm gỡ nhưng chưa quyết" kéo dài.
- [ ] **Bước 7 — Viết lại context file theo nguyên tắc "chỉ thứ không suy ra được":** giữ cách chạy check đúng, operation đắt, thứ không được chạm, file generated, convention bất thường. Cắt: ví dụ dài hơn rule, nội dung README/manifest/skill đã có, generic advice về clean code, summary của code đã tồn tại. Mục tiêu: dưới 200 dòng theo guidance của Anthropic.
- [ ] **Bước 8 — Audit chất lượng skill còn lại:** description có rõ không, trigger có rõ không, step và ví dụ có rõ không; kiểm tra bằng evals/benchmark mode của Skill Creator hoặc tool cộng đồng; rà soát security. Skill generic mạnh làm nền; chỉ thêm personal rule khi cùng preference lặp lại qua nhiều task tương tự.
- [ ] **Bước 9 — Lặp lại theo cadence:** mỗi vài tuần hoặc mỗi tháng một lần chạy lại `/doctor` + `/memory`. Ghi ngày audit gần nhất vào file để lần sau không quên.
- [ ] **Bước 10 — Khi rule bắt buộc phải luôn đúng: mã hóa nó vào test, hook hoặc permission** thay vì để làm prose trong CLAUDE.md — prose là thứ model có thể làm mất; chỉ prose mới là nơi cho ràng buộc không enforce được bằng máy.

## 4. Giới hạn

- Các nghiên cứu được trích dẫn có giới hạn riêng mà tác giả tự nêu: nghiên cứu personalized skill (206 session, 13 dev) dùng LLM developer simulator, nên kết quả là "hứa hẹn chứ không phải cuối cùng"; nghiên cứu context file (288 runs, 17 task) chỉ đo trên Claude Code và Codex; kết quả cắt 80% system prompt của Anthropic dựa trên internal evaluation không công khai, chỉ đúng với model và harness cụ thể — không phải mục tiêu để copy.
- Nghiên cứu tháng 6 về configuration smells (100 repo) đo "smell" chứ không đo tác động nhân quả tới chất lượng output; 62% lint leak không đồng nghĩa 62% trường hợp agent làm việc tệ hơn.
- Lời khuyên "xóa định kỳ rồi build lại" vẫn gây tranh cãi: chính tác giả thừa nhận nỗi sợ chất lượng rơi là có cơ sở, và quy trình test-gỡ-bỏ trong bài chỉ là smoke test (outcome thay đổi ngay cả ở low temperature), không phải proof.
- `/doctor` là công cụ của Claude Code (cần Claude Code 2.1.206+ cho CLAUDE.md trimming); người dùng harness khác (Codex, Cursor, Gemini CLI) không có lệnh tương đương trực tiếp — phải tự làm audit thủ công theo cùng checklist.
- Bài viết không đưa ngưỡng định lượng nào cho "bao nhiêu skill là quá nhiều" — ví dụ 250 → 25 là anecdote từ một tweet, không phải khuyến nghị.
- Bài tập trung vào hygiene của setup cá nhân/local; giá trị compounding của skill ở cấp team/org chỉ được nhắc qua, không có hướng dẫn audit cho skill dùng chung.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/audit-your-agent-files/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-08-27
- Nghiên cứu trích dẫn trong bài: nghiên cứu tháng 6 về configuration smells trong AGENTS.md (100 repo: 62% lint leak, 42% bloat, 35% skill leak); nghiên cứu "Do context files help coding agents?" (288 runs, 17 task); nghiên cứu personalized skill (206 session, 13 dev, dùng LLM developer simulator); nghiên cứu "What context does an agent need to act?" (source 27/45, summary 4/45); nghiên cứu handbook.md (36,2% strict pass, tốt nhất trong 30 cấu hình); Anthropic, "The new rules of context engineering" (cắt hơn 80% system prompt cho Claude 5, internal evaluation không công khai).
- Công cụ nhắc trong bài: `/doctor` (Claude Code, trong session), `claude doctor` (shell, chỉ diagnostics cài đặt), `/memory`, Anthropic Skill Creator (evals và benchmark mode).
