---
title: "Loop Engineering"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/loop-engineering/"
date_read: 2026-11-16
topic: loop-va-dieu-phoi
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [claude-code, codex]
status: distilled
---

# Loop Engineering

## 1. Tóm tắt

Bạn không còn cần giỏi prompt nữa — thứ cần giỏi là loop tự prompt agent thay bạn. Loop engineering là thiết kế hệ thống gồm 5 khối xây dựng (automation, worktree, skill, plugin/connector, sub-agent) cộng một nơi ghi nhớ ngoài conversation, để hệ thống tự tìm việc, giao việc, kiểm tra, ghi lại và quyết định việc tiếp theo. Bài viết map từng khối sang cả Codex và Claude Code để chứng minh hình dạng loop là như nhau bất kể tool, đồng thời cảnh báo: loop không xóa bạn khỏi công việc — verification, hiểu biết và phán đoán của bạn càng trở nên quan trọng hơn khi loop chạy mà bạn không nhìn.

## 2. Ý chính

**Loop thay bạn làm người prompt.** Trong khoảng hai năm, cách lấy được thứ gì đó từ coding agent là bạn viết một prompt tốt, chia sẻ đủ context, gõ một thứ, đọc kết quả, gõ thứ tiếp theo — agent là tool và bạn cầm nó suốt, turn này nối turn kia. Phần đó coi như đã qua, hoặc ít nhất một số người nghĩ nó sẽ qua. Giờ bạn xây một hệ thống nhỏ tự tìm việc, giao việc, kiểm tra, ghi lại việc đã xong rồi quyết định việc tiếp theo, và để hệ thống đó chọc agent thay vì bạn tự chọc. Peter Steinberger nói: "You shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents." Boris Cherny, head of Claude Code tại Anthropic, nói: "I don't prompt Claude anymore. I have loops running that prompt Claude and figuring out what to do. My job is to write loops". Loop engineering nằm một tầng trên agent harness engineering (môi trường một agent chạy bên trong) và factory model (hệ thống xây software): harness cộng thêm chạy theo timer, sinh helper nhỏ, và tự nuôi chính nó.

**Không còn là chuyện tool nữa.** Một năm trước, muốn có loop thì viết một đống bash và duy trì đống đó mãi, của riêng bạn. Giờ các mảnh đó ship sẵn trong sản phẩm: danh sách của Steinberger map gần như chính xác lên Codex, rồi gần như tương tự lên Claude Code. Khi nhận ra hình dạng là một, bạn ngừng tranh cãi tool nào mà chỉ thiết kế loop vẫn chạy được bất kể đang ngồi trong tool nào.

**5 khối xây dựng + 1 nơi ghi nhớ.** Một loop cần 5 thứ, rồi một chỗ để nhớ:
1. **Automations** — chạy theo lịch, tự discovery và triage.
2. **Worktrees** — để hai agent chạy song song không giẫm lên nhau.
3. **Skills** — viết xuống kiến thức project mà agent nếu không sẽ chỉ đoán.
4. **Plugins và connectors** — cắm agent vào tool bạn đang dùng.
5. **Sub-agents** — một agent nghĩ ra ý, một agent khác kiểm tra.
6. **State (memory)** — một file markdown, hoặc Linear board, bất cứ thứ gì sống ngoài một conversation đơn lẻ và giữ lại việc đã xong và việc tiếp theo. Nghe quá đơn giản để quan trọng, nhưng đó là cùng một thủ thuật mọi long-running agent đều dựa vào: model quên mọi thứ giữa các lần chạy, nên memory phải nằm trên đĩa chứ không trong context — agent quên, repo thì không.

**Map sang Codex và Claude Code (tên khác nhau, khả năng như nhau):**
- **Automations** — Codex: tab Automations, chọn project, prompt, cadence, môi trường; kết quả vào Triage inbox, run không tìm thấy gì thì tự archive; OpenAI dùng nội bộ cho việc nhàm chán như daily issue triage, tóm tắt CI failure, viết commit briefing, săn bug ai đó thêm tuần trước; một automation có thể gọi skill (bắn `$skill-name`) thay vì dán cả bức tường instruction vào schedule mà không ai cập nhật. Claude Code: scheduling và hook — chạy prompt/command theo interval bằng `/loop`, schedule cron task, bắn shell command tại các điểm trong agent lifecycle bằng hook, hoặc đẩy toàn bộ lên GitHub Actions để chạy tiếp sau khi đóng laptop. Cùng một ý: định nghĩa task tự chủ, cho nó cadence, và finding tự tìm đến bạn thay vì bạn đi kiểm tra.
- **Worktrees** — ngay khi chạy hơn một agent, file bắt đầu va chạm — hai agent viết cùng một file giống hệt hai engineer commit cùng dòng mà không nói chuyện. Git worktree sửa việc đó: một working directory riêng trên branch riêng, chia sẻ cùng repo history, nên edit của agent này không thể chạm tới checkout của agent kia. Codex build sẵn worktree support cho nhiều thread cùng chạm một repo; Claude Code cho isolation tương tự bằng `git worktree`, flag `--worktree`, và setting `isolation: worktree` trên subagent để mỗi helper có checkout mới tự dọn dẹp sau khi xong. Worktree gỡ va chạm cơ học, nhưng bạn vẫn là trần: review bandwidth của bạn quyết định thực sự chạy được bao nhiêu agent, không phải tool (ý này tác giả viết trong bài về orchestration tax).
- **Skills** — skill là cách ngừng giải thích lại context project mỗi session như cá vàng. Cả hai tool dùng cùng format: folder chứa `SKILL.md` với instruction và metadata, cộng thêm script, reference, asset tùy chọn. Codex chạy skill khi gọi bằng `$` hoặc `/skills`, hoặc tự chạy khi task khớp mô tả skill — vì vậy mô tả ngắn gọn, nhàm chán thắng mô tả thông minh. Claude Code làm tương tự. Skill cũng là nơi intent ngừng tốn tiền lặp đi lặp lại: tác giả lập luận trong bài về intent debt rằng agent bắt đầu mỗi session lạnh và sẽ lấp mọi lỗ hổng intent bằng phỏng đoán tự tin — skill là intent đó được viết xuống bên ngoài: convention, build step, "chúng ta không làm kiểu này vì vụ incident đó", viết một lần để agent đọc mỗi lần chạy. Không có skill, loop suy ra toàn bộ project từ số 0 mỗi chu kỳ; có skill, nó tích lũy dần. Phân biệt rõ: skill là format để viết (authoring format), plugin là cách ship nó — muốn share skill qua nhiều repo hoặc bundle vài cái lại thì đóng gói thành plugin; đúng với cả Codex lẫn Claude Code.
- **Plugins và connectors** — loop chỉ thấy được filesystem là loop nhỏ. Connector, xây trên MCP, cho agent đọc issue tracker, query database, gọi staging API, nhắn Slack. Codex và Claude Code đều nói MCP nên connector viết cho tool này thường chạy luôn ở tool kia; plugin bundle connector và skill lại để teammate cài setup của bạn một lần thay vì dựng lại từ trí nhớ. Đây là khác biệt giữa agent nói "đây là bản fix" và loop tự mở PR, link Linear ticket và ping channel khi CI xanh — connector là lý do loop hành động được trong môi trường thật thay vì chỉ nói nó sẽ làm gì nếu có thể.
- **Sub-agents** — thứ cấu trúc hữu ích nhất trong loop, vượt trội, là tách người viết khỏi người kiểm tra: model viết code quá tử tế khi chấm bài của chính nó. Một agent thứ hai với instruction khác, đôi khi model khác, bắt được thứ agent đầu tự thuyết phục mình. Codex chỉ spawn subagent khi bạn yêu cầu, chạy chúng đồng thời rồi gộp kết quả lại thành một đáp án; định nghĩa agent riêng bằng file TOML trong `.codex/agents/` — mỗi agent có tên, mô tả, instruction, model và reasoning effort tùy chọn, nên security reviewer có thể là model mạnh ở effort cao trong khi explorer là thứ read-only nhanh. Claude Code làm tương tự với subagent trong `.claude/agents/` và agent team chuyền việc cho nhau. Cách chia thường gặp ở cả hai: một agent explore, một implement, một verify theo spec. Lý do nó quan trọng đặc biệt trong loop: loop chạy trong khi bạn không nhìn, nên một verifier bạn thực sự tin là lý do duy nhất bạn có thể bỏ đi. Subagent tốn thêm token vì mỗi agent làm model và tool work riêng, nên chi tiền ở nơi second opinion đáng giá. Đây cũng là cách `/goal` của Claude Code hoạt động dưới nắp capo: một model mới quyết định loop đã xong chưa thay vì model đã làm việc — tách maker khỏi checker áp dụng ngay lên chính điều kiện dừng.

**Hai primitive trong session: `/loop` và `/goal`.** `/loop` chạy lại theo cadence. `/goal` tiếp tục cho tới khi điều kiện bạn viết thực sự đúng, và sau mỗi turn một model nhỏ riêng kiểm tra xem đã xong chưa, nên agent viết code không phải là agent chấm điểm. Bạn giao thứ như "all tests in test/auth pass and lint is clean" rồi bỏ đi. Codex có thứ tương tự, cũng gọi là `/goal`: tiếp tục làm việc qua nhiều turn cho tới khi stopping condition có thể verify được thỏa mãn, với pause, resume và clear. Cùng một primitive, cả hai tool — đó là pattern của toàn bài.

**Một loop trông như thế nào.** Ghép lại, một thread trở thành một control panel nhỏ. Dạng tác giả hay dùng: một automation chạy mỗi sáng trên repo; prompt của nó gọi một triage skill đọc CI failure hôm qua, open issue, commit gần đây, và viết finding vào file markdown hoặc Linear board. Với mỗi finding đáng làm, thread mở một worktree tách biệt và gửi một sub-agent draft fix, rồi một sub-agent thứ hai review bản draft đó theo project skill và test hiện có. Connector cho loop mở PR và cập nhật ticket. Bất cứ thứ gì loop không xử lý được thì rơi vào triage inbox cho tác giả. State file là xương sống của toàn bộ: nó nhớ cái gì đã thử, cái gì pass, cái gì còn mở, để sáng mai run tiếp nối chỗ hôm nay dừng. Và nhìn xem bạn thực sự đã làm gì: bạn thiết kế nó một lần, bạn không prompt bất cứ bước nào trong đó — đó là toàn bộ ý của Steinberger trở thành hiện thực, và cùng một loop đó chạy trong Codex hay Claude Code vì các mảnh là cùng các mảnh.

**Ba vấn đề trở nên sắc hơn khi loop tốt lên, không dễ đi.**
1. **Verification vẫn là của bạn.** Loop chạy unattended cũng là loop mắc lỗi unattended. Toàn bộ lý do tách verifier sub-agent khỏi maker là để câu "xong rồi" của loop có ý nghĩa, và ngay cả vậy "xong" vẫn là một claim, không phải proof. Câu tác giả lặp lại từ bài code review trong kỷ nguyên AI: công việc của bạn là ship code mà bạn đã xác nhận là chạy được.
2. **Hiểu biết của bạn vẫn mục rữa nếu bạn để nó mục.** Loop ship code bạn không viết càng nhanh, khoảng cách giữa thứ tồn tại và thứ bạn thực sự nắm được càng lớn — đó là comprehension debt, và một loop trơn tru chỉ làm nó lớn nhanh hơn trừ khi bạn đọc thứ loop tạo ra.
3. **Tư thế thoải mái là tư thế nguy hiểm.** Khi loop tự chạy, rất cám dỗ việc ngừng có ý kiến và chỉ nhận bất cứ thứ gì nó trả về — tác giả gọi đó là cognitive surrender. Thiết kế loop là liều chữa khi làm với phán đoán, và là chất xúc tác khi làm để tránh suy nghĩ — cùng một hành động, kết quả ngược nhau.

**Kết luận: build loop, nhưng giữ vai trò engineer.** Tác giả cho rằng đây là bản xem trước cách công việc sẽ tiến hóa, nhưng nói rõ: nếu ông không tự review code hoặc dựa hoàn toàn vào loop tự động để sửa, chất lượng sản phẩm sẽ suffer — ông có thể rơi vào vòng xoáy đi xuống, đào mình vào hố sâu hơn. Cứ set up loop, nhưng đừng quên prompt trực tiếp agent cũng hiệu quả — tất cả là tìm cân bằng. Hai người có thể xây cùng một loop và nhận kết quả hoàn toàn ngược nhau: một người dùng nó để đi nhanh hơn trên công việc họ hiểu sâu; người kia dùng nó để tránh hiểu công việc. Loop không biết khác biệt đó — bạn thì biết. Đó là điều khiến thiết kế loop khó hơn prompt engineering, không dễ hơn: Cherny nói leverage point đã dịch chuyển, không phải công việc đã dễ đi. Hãy build loop, nhưng build như người có ý định ở lại làm engineer, chứ không chỉ là người bấm nút go.

Nhận xét thêm: bài này và bài "Practical Loop Engineering" (14/08/2026, cũng của Addy Osmani) là hai bài khác nhau — bài tháng 8 là bản thực hành đi sau, không phải bản đăng lại của bài này; không được gộp hai bài thành một ghi chú. Nhận xét thêm: bảng map Codex/Claude Code phản ánh tính năng giữa 2026 — tên lệnh như `/goal`, `/loop` có thể đổi, nhưng cấu trúc 5 khối + state mới là phần bền vững để áp dụng sang tool khác.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Chọn một việc lặp lại, nhàm chán, có thể phát hiện tự động:** ví dụ triage CI failure hàng ngày, tóm tắt issue mới, săn bug mới xuất hiện — đừng bắt đầu loop bằng công việc mơ hồ, khó đo.
- [ ] **Bước 2 — Viết state file trước:** tạo một file markdown (hoặc Linear board) ghi việc đã xong, đã thử, còn mở — đây là xương sống để run ngày mai tiếp nối run hôm nay; kiểm chứng bằng cách chạy loop hai ngày liên tiếp và xem ngày thứ hai có lặp lại việc ngày thứ nhất đã làm không.
- [ ] **Bước 3 — Viết skill cho triage:** đóng gói tiêu chí "finding nào đáng làm" thành một skill (`SKILL.md`) với mô tả ngắn gọn, thay vì dán instruction dài vào schedule.
- [ ] **Bước 4 — Đặt automation theo lịch:** Codex dùng tab Automations (project, prompt, cadence, môi trường); Claude Code dùng `/loop`, cron task, hook hoặc GitHub Actions — run không tìm thấy gì thì tự archive, run tìm thấy gì thì vào Triage inbox.
- [ ] **Bước 5 — Cô lập bằng worktree:** mỗi fix chạy trong worktree riêng (Codex build sẵn; Claude Code dùng `--worktree` hoặc `isolation: worktree` trên subagent) để hai agent không viết cùng file.
- [ ] **Bước 6 — Tách maker khỏi checker:** một sub-agent draft fix, một sub-agent khác review theo project skill và test hiện có; đặt stopping condition có thể verify được cho `/goal` (ví dụ "all tests in test/auth pass and lint is clean") và để một model riêng kiểm tra điều kiện dừng, không phải model đã viết code.
- [ ] **Bước 7 — Nối connector để loop hành động thật:** cắm MCP connector tới issue tracker và chat (Linear, Slack...) để loop tự mở PR, cập nhật ticket, ping channel khi CI xanh — thay vì chỉ báo cáo.
- [ ] **Bước 8 — Giữ triage inbox cho ngoại lệ:** bất cứ thứ gì loop không xử lý được phải rơi vào inbox cho con người, không được tự ý bỏ qua hay tự ý quyết định.
- [ ] **Bước 9 — Đọc output của loop và theo dõi token:** đọc code loop tạo ra để chống comprehension debt; theo dõi token spend vì subagent và automation chạy ngầm có thể đốt token âm thầm — chi second opinion ở nơi đáng giá, không phải ở khắp nơi.

## 4. Giới hạn

- Loop không xóa con người khỏi công việc: verification, hiểu biết và phán đoán vẫn là của bạn — loop chạy unattended cũng là loop mắc lỗi unattended, và "xong" của loop là claim chứ không phải proof.
- Chi phí token có thể biến động mạnh: tác giả cảnh báo rõ phải cẩn thận với token cost, và pattern dùng nhiều subagent + automation chạy ngầm nhân chi phí lên — người token-poor và token-rich sẽ có trải nghiệm rất khác.
- Bảng map tính năng gắn với Codex và Claude Code giữa 2026 (Automations tab, `/loop`, `/goal`, `$skill-name`, `.codex/agents/`, `.claude/agents/`); tool khác hoặc phiên bản sau có thể không có tính năng tương đương, và tên lệnh có thể đổi.
- Bài viết không đưa số liệu đo lường hiệu quả loop (không có benchmark hay nghiên cứu nào về việc loop tiết kiệm bao nhiêu thời gian hay tạo bao nhiêu lỗi) — các khẳng định về lợi ích là kinh nghiệm và quan điểm của tác giả.
- Loop chỉ tốt bằng skill và state file bên trong nó: nếu triage skill viết lỏng lẻo hoặc state file không được duy trì, loop sẽ lặp lại việc cũ, bỏ sót việc mới, hoặc tự tin làm sai mà không ai phát hiện.
- Review bandwidth của con người là trần thực sự của số agent chạy song song — worktree gỡ va chạm file nhưng không gỡ được giới hạn này.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/loop-engineering/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-06-07
- Bài cũng đăng trên Substack (Elevate).
- Trích dẫn trong bài: Peter Steinberger; Boris Cherny (head of Claude Code, Anthropic).
