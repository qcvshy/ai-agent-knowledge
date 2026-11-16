---
title: "Agent Skills"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/agent-skills/"
date_read: 2026-11-16
topic: agent-skills
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [claude-code, cursor, gemini-cli, codex]
status: distilled
---

# Agent Skills

## 1. Tóm tắt

Hành vi mặc định của AI coding agent là đi đường ngắn nhất tới "xong": nhờ viết feature thì viết feature, không hỏi có spec chưa, không viết test trước, không xét tới trust boundary, không kiểm tra PR sẽ trông ra sao với reviewer. Đó chính là phần việc của senior engineer mà agent nào cũng bỏ qua — vì những phần đó không hiện trong diff. Agent Skills là dự án của tác giả (repo đã vượt 27.000 star) nhằm gắn lại phần khung senior đó vào agent: 20 skill tổ chức quanh 6 giai đoạn SDLC, với 7 slash command phía trên, để agent bị ép đi qua đúng các bước mà senior engineer tự ép mình phải đi qua.

## 2. Ý chính

**Skill là gì — workflow, không phải tài liệu tham khảo.** Một skill là file markdown có frontmatter, được nạp vào context của agent khi tình huống cần tới — nằm giữa system-prompt fragment và runbook. Điểm phân biệt cốt lõi: skill **không** phải tài liệu tham khảo ("mọi thứ nên biết về testing"), mà là một workflow — chuỗi bước agent phải làm theo, có checkpoint tạo ra bằng chứng, kết thúc bằng tiêu chí thoát xác định. Ví dụ: thay vì nhồi 2.000 từ luận văn về testing best practice (agent đọc xong vẫn bỏ qua việc test thật), đưa vào workflow "viết test đang fail trước, chạy, xem nó fail, viết code tối thiểu để pass, xem nó pass, refactor" — agent có việc để làm, con người có thứ để kiểm chứng. **Process over prose. Workflows over reference. Steps with exit criteria over essays without them.**

**SDLC mà các skill mã hóa.** 20 skill xoay quanh 6 giai đoạn, với 7 slash command: Define (`/spec`) — quyết định xây cái gì; Plan (`/plan`) — chia nhỏ công việc; Build (`/build`) — implement theo lát dọc; Verify (`/test`) — chứng minh là chạy được; Review (`/review`) — bắt lỗi lọt qua; Ship (`/ship`) — đưa tới người dùng an toàn; `/code-simplify` nằm xuyên suốt. Đây là cùng một SDLC mà mọi tổ chức kỹ thuật lành mạnh đều chạy, chỉ khác từ ngữ (Google gọi là design doc → review → implementation → readability review → launch checklist). Điểm mới: agent mặc định bỏ qua hầu hết các giai đoạn này. Một feature phức tạp có thể kích hoạt 11 skill liên tiếp; một bug fix nhỏ có thể chỉ cần 3 skill — router (meta-skill `using-agent-skills`) quyết định skill nào áp dụng, workflow co giãn theo scope thật chứ không theo scope giả định.

**5 nguyên tắc làm nên hệ thống:**
1. **Process over prose** — workflow thì agent thực thi được, luận văn thì không. Điều này đúng cả với team người: handbook 200 trang không ai đọc dưới áp lực thời gian, nhưng một tập nhỏ workflow có checkpoint thì người ta thực sự chạy.
2. **Anti-rationalization tables** — mỗi skill kèm bảng liệt kê các lý do agent (hoặc engineer mệt mỏi) thường viện ra để bỏ qua workflow, kèm câu phản bác viết sẵn. Ví dụ: "Task này quá đơn giản, không cần spec" → tiêu chí chấp nhận vẫn áp dụng, 5 dòng cũng được, 0 dòng thì không; "Để sau viết test" → không có "sau" đâu, viết test đang fail trước đã; "Test pass rồi, ship đi" → test pass là bằng chứng, không phải chứng minh — đã kiểm tra runtime chưa, đã verify hành vi người dùng thấy chưa, đã có người đọc diff chưa? LLM rất giỏi hợp lý hóa, nên bảng này là câu phản bác viết trước cho những lời dối agent chưa kịp nói. Mẫu này cũng dùng được cho team người.
3. **Verification is non-negotiable** — mọi skill kết thúc bằng bằng chứng cụ thể: test pass, build output sạch, runtime trace cho thấy hành vi mong đợi, reviewer ký duyệt. "Có vẻ đúng" (seems right) không bao giờ đủ. Agent là bộ tạo nội dung, cần một tín hiệu riêng để xác nhận công việc đã xong.
4. **Progressive disclosure** — không nạp cả 20 skill vào context lúc bắt đầu session. Kích hoạt theo giai đoạn; meta-skill nhỏ đóng vai trò router quyết định skill nào phù hợp với task hiện tại. Mỗi token nạp vào context đều làm giảm hiệu năng ở đâu đó, nên chỉ nạp cái liên quan, còn lại để trên đĩa. Đây là cách đưa thư viện 20 skill vào slot 5K token mà không làm ô nhiễm context.
5. **Scope discipline** — meta-skill mã hóa một nguyên tắc không thể thương lượng: "chỉ chạm vào thứ được yêu cầu chạm vào" ("touch only what you're asked to touch"). Không refactor hệ thống kề bên, không xóa code chưa hiểu rõ, không tiện tay viết lại cả file vì thấy một TODO. Đây là yếu tố quyết định lớn nhất xem PR của agent có merge được hay phải gỡ bỏ.

**Google DNA — các thực hành được mã hóa trong skill.** Các skill thấm đẫm thực hành từ sách *Software Engineering at Google* và văn hóa kỹ thuật công khai của Google — chính là phần agent dễ bỏ qua nhất:
- Hyrum's Law trong `api-and-interface-design`: mọi hành vi quan sát được của API rồi sẽ có người dựa vào, nên thiết kế với ý thức đó.
- Test pyramid (~80/15/5) và Beyoncé Rule trong `test-driven-development`: "If you liked it, you should have put a test on it." Thay đổi hạ tầng không bắt được bug; test mới bắt được.
- DAMP over DRY trong test: code test nên đọc như một đặc tả, dù phải chấp nhận trùng lặp; test trừu tượng quá mức là anti-pattern đã biết.
- PR khoảng ~100 dòng, kèm nhãn mức độ Critical / Nit / Optional / FYI trong `code-review-and-quality`: PR lớn không được review mà bị đóng dấu cho qua.
- Chesterton's Fence trong `code-simplification`: đừng xóa thứ gì khi chưa hiểu vì sao nó có ở đó.
- Trunk-based development và atomic commit trong `git-workflow-and-versioning`.
- Shift Left và feature flag trong `ci-cd-and-automation`: bắt lỗi càng sớm càng tốt, tách deploy khỏi release.
- Code-as-liability trong `deprecation-and-migration`: mỗi dòng giữ lại là một dòng phải bảo trì mãi mãi, nên ưu tiên bề mặt nhỏ hơn.

**3 cách dùng (theo mức cam kết tăng dần).** Mode 1: cài qua marketplace (Claude Code: `/plugin marketplace add addyosmani/agent-skills` rồi `/plugin install agent-skills@addy-agent-skills`) để có slash command và agent tự kích hoạt skill theo context — tác giả khuyên hầu hết mọi người bắt đầu từ đây. Mode 2: thả file markdown vào tool đang dùng (Cursor: `.cursor/rules/`; Gemini CLI có đường cài riêng; Codex, Aider, Windsurf, OpenCode — tool nào nhận system prompt cũng đọc được). Mode 3: đọc skill như một đặc tả về "làm kỹ thuật tốt với AI agent trông như thế nào" mà không cài gì cả — tác giả cho rằng nên bắt đầu từ đây: chọn 4-5 skill gần nỗi đau hiện tại nhất, quyết định workflow nào muốn ép buộc, rồi mới cài runtime hoặc tự triển khai cơ chế ép buộc.

**5 điều không thể thương lượng (trích từ meta-skill, tác giả khuyên đưa vào bất kỳ AGENTS.md nào):** 1. Nêu rõ giả định trước khi build. 2. Dừng lại và hỏi khi yêu cầu mâu thuẫn, đừng đoán. 3. Phản đối khi cần — agent không phải cái máy gật đầu. 4. Ưu tiên giải pháp nhàm chán, hiển nhiên — thông minh quá thì đắt. 5. Chỉ chạm vào thứ được yêu cầu chạm vào.

**Vị trí của skill trong harness.** Skill là một lớp trong agent harness engineering (model cộng với mọi thứ xây quanh nó: prompts, tools, context policies, hooks, sandbox, feedback loop). Skill nằm cạnh AGENTS.md (rulebook luân chuyển), hooks (lớp ép buộc xác định), tools (hành động agent làm được) và session log (bộ nhớ bền). Skill càng quan trọng với long-running agent vì chạy càng dài thì mọi đường tắt càng bị khuếch đại: agent bỏ test trong session 10 phút tạo ra một bug; bỏ test trong session 30 giờ tạo ra một dự án khảo cổ debug ở cuối chạy. Format markdown có frontmatter giúp skill portable: cùng một file SKILL.md chạy được ở Claude Code, Cursor, Gemini CLI, Codex và bất kỳ harness nào nhận nội dung system prompt — viết workflow một lần, runtime nào cũng ép buộc được.

Nhận xét thêm: bài viết này là giới thiệu cho dự án của chính tác giả (repo agent-skills), nên phần mô tả lợi ích có thiên vị tự nhiên — nhưng 5 nguyên tắc và 5 điều không thể thương lượng vẫn dùng được độc lập với việc có cài repo hay không. Nhận xét thêm: nguyên tắc "process over prose" cũng là tiêu chí để đánh giá chính kho kiến thức này — mỗi ghi chú nên là workflow có tiêu chí thoát, không phải bài luận.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Đọc trước, cài sau:** đọc 4-5 skill gần nỗi đau hiện tại nhất (`code-review-and-quality`, `test-driven-development`, meta-skill `using-agent-skills`) và quyết định workflow nào muốn ép buộc, trước khi cài bất kỳ runtime nào.
- [ ] **Bước 2 — Cài đặt:** với Claude Code, chạy `/plugin marketplace add addyosmani/agent-skills` rồi `/plugin install agent-skills@addy-agent-skills`; với tool khác, copy file markdown vào vị trí rules của tool đó (ví dụ Cursor: `.cursor/rules/`).
- [ ] **Bước 3 — Đưa 5 điều không thể thương lượng vào AGENTS.md:** nêu giả định trước khi build; dừng và hỏi khi yêu cầu mâu thuẫn; phản đối khi cần; ưu tiên giải pháp nhàm chán; chỉ chạm vào thứ được yêu cầu.
- [ ] **Bước 4 — Viết anti-rationalization table cho team:** liệt kê các câu bào chữa thường gặp ("để sau viết test", "change này nhỏ không cần design doc", "không sao, đã có monitoring") kèm câu phản bác; đặt trong AGENTS.md hoặc wiki kỹ thuật.
- [ ] **Bước 5 — Chuyển mọi quy tắc dạng luận văn thành workflow:** bất kỳ doc nội bộ nào dài 2.000 từ về "cách chúng ta làm X" cũng viết lại thành workflow có checkpoint và tiêu chí thoát; doc sẽ gọn còn ~400 từ và người ta thực sự chạy.
- [ ] **Bước 6 — Đặt verification làm tiêu chí thoát cho mọi task:** mỗi task chỉ coi là xong khi có bằng chứng (test xanh, log, screenshot, duyệt review) — "có vẻ đúng" không bao giờ đủ để đóng task.
- [ ] **Bước 7 — Áp dụng progressive disclosure cho rulebook:** đừng viết handbook 50 trang; viết một router nhỏ trỏ tới đúng chương nhỏ cho từng tình huống (đúng cả với AGENTS.md, runbook, incident playbook).
- [ ] **Bước 8 — Siết scope của PR:** giữ PR khoảng ~100 dòng, gắn nhãn mức độ Critical / Nit / Optional / FYI; PR làm nhiều hơn một việc thì yêu cầu tách ra.

## 4. Giới hạn

- Skill không thay thế phán đoán của con người: skill ép agent đi qua quy trình, nhưng chất lượng của spec, test và review vẫn phụ thuộc vào người viết và người soát.
- Bộ skill của tác giả phản ánh thực hành của Google và quy mô lớn — team nhỏ hoặc project solo có thể thấy một số skill nặng nề; tác giả khuyên chọn 4-5 skill gần nỗi đau nhất thay vì áp toàn bộ 20 skill.
- Cài đặt qua marketplace gắn với Claude Code; dùng ở tool khác cần tự copy file và điều chỉnh, và một số tính năng (slash command tự kích hoạt theo context) có thể không hoạt động giống hệt.
- Bài viết là giới thiệu dự án của chính tác giả, nên các khẳng định về hiệu quả (ví dụ "skill làm được X") là phát biểu của tác giả, chưa có số liệu thử nghiệm đối chứng đi kèm trong bài.
- Các thực hành được mã hóa (Hyrum's Law, test pyramid, Chesterton's Fence...) đều là kiến thức đã công bố từ lâu — giá trị mới của dự án nằm ở việc đóng gói chúng thành workflow ép buộc được, không phải ở bản thân các ý tưởng.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/agent-skills/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-05-03
- Repo dự án (MIT): https://github.com/addyosmani/agent-skills — hơn 27.000 star tại thời điểm bài viết.
