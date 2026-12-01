---
title: "The 70% problem: Hard truths about AI-assisted coding"
author: "Addy Osmani"
source_url: "https://addyo.substack.com/p/the-70-problem-hard-truths-about"
date_read: 2026-12-01
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# The 70% problem: Hard truths about AI-assisted coding

## 1. Tóm tắt

Bài viết nền tảng của Addy Osmani (Substack, 04/12/2024) đặt ra **"70% problem"**: AI đưa bạn tới 70% hoàn thành rất nhanh, nhưng 30% cuối — phần làm cho phần mềm production-ready, maintainable và robust — lại là bài toán diminishing returns, đặc biệt với người không chuyên. Tác giả phân biệt hai kiểu dùng AI: **bootstrappers** (dùng Bolt, v0, screenshot-to-code để dựng MVP trong vài giờ) và **iterators** (dùng Cursor, Cline, Copilot, WindSurf trong workflow hằng ngày). Luận điểm trung tâm: AI giúp người giỏi hơn người mới — **"knowledge paradox"** — vì giá trị thật nằm ở judgment, kiến thức nền và kỷ luật engineering, không phải tốc độ viết code. Bài này là bài gốc mà note "The 80% Problem in Agentic Coding" trong kho là phần tiếp nối (tỷ lệ 70% đã dịch lên 80%+ với greenfield project cuối 2025).

![Sơ đồ thu hẹp khoảng cách từ ý tưởng tới thực thi](assets/the-70-problem/fig-a-idea-to-execution-gap.png)

## 2. Ý chính

**Bootstrappers và iterators.** Bootstrappers bắt đầu từ design hoặc concept thô, dùng AI sinh toàn bộ codebase ban đầu và có prototype chạy được trong vài giờ thay vì vài tuần — tác giả kể một solo developer dùng Bolt biến Figma design thành web app chạy được gần như ngay lập tức; chưa production-ready, nhưng đủ để lấy feedback ban đầu. Iterators dùng Cursor, Cline, Copilot, WindSurf cho code completion, refactoring phức tạp, sinh test và documentation, và như pair programmer — ít hào nhoáng hơn nhưng có thể transformative hơn.

**Senior và junior dùng AI khác nhau hoàn toàn.** Xem một senior làm việc với Cursor hay Copilot trông như phép màu — scaffold cả feature trong vài phút kèm test và documentation. Nhưng nhìn kỹ sẽ thấy họ không chấp nhận nguyên văn output của AI: họ refactor code sinh ra thành module nhỏ, tập trung; thêm xử lý edge case AI bỏ sót; siết chặt type definitions và interfaces; chất vấn quyết định kiến trúc; thêm error handling toàn diện. Nói cách khác, họ dùng nhiều năm kinh nghiệm để định hình và ràng buộc output của AI. Junior thường bỏ qua các bước này và chấp nhận output dễ dàng hơn — dẫn tới thứ tác giả gọi là **"house of cards code"**: nhìn thì hoàn chỉnh nhưng sụp đổ dưới áp lực thực tế.

**Knowledge paradox: AI giúp người giỏi hơn người mới.** Nghe thì ngược đời — AI đáng ra phải dân chủ hoá coding. Nhưng thực tế AI giống như có một junior developer rất hăng hái trong team: viết code nhanh nhưng cần giám sát và sửa liên tục. Càng biết nhiều, càng hướng dẫn được nó tốt. Senior dùng AI để tăng tốc thứ họ đã biết làm; junior cố dùng AI để học thứ phải làm — kết quả khác nhau rõ rệt. Junior thường chấp nhận giải pháp sai hoặc lỗi thời, bỏ sót cân nhắc bảo mật và hiệu năng, vật lộn khi debug code do AI sinh ra, và xây hệ thống fragile mà chính họ không hiểu hết.

**70% problem và chu trình sửa một hỏng hai.** Một tweet của Peter Yang (@petergyang) mà tác giả trích dẫn nắm đúng hiện tượng: người không chuyên dùng AI để code có thể đi được 70% rất nhanh, nhưng 30% cuối thì frustrating — sửa một bước tiến, lùi hai bước vì bug mới. "If I knew how the code worked I could probably fix it myself. But since I don't, I question if I'm actually learning that much."

![Tweet của Peter Yang về 70% problem](assets/the-70-problem/fig-b-peter-yang-70-percent-tweet.png)

Chu trình quen thuộc sau đó: sửa một bug nhỏ → AI gợi ý một thay đổi có vẻ hợp lý → thay đổi đó phá thứ khác → nhờ AI sửa vấn đề mới → sinh ra hai vấn đề nữa. Chu trình này đặc biệt đau với người không chuyên vì họ thiếu mental model để hiểu thực sự chuyện gì đang sai: developer có kinh nghiệm gặp bug thì suy luận nguyên nhân từ pattern recognition nhiều năm; không có nền đó thì chẳng khác nào chơi whack-a-mole với code mình không hiểu.

**AI có thể cản trở việc học.** Chính thứ làm AI coding accessible cho người không chuyên — nó xử lý complexity thay bạn — lại có thể cản học: code cứ "xuất hiện" mà bạn không hiểu nguyên lý bên dưới thì bạn không phát triển kỹ năng debug, bỏ lỡ pattern nền tảng, không suy luận được về quyết định kiến trúc, và khó maintain hay evolve code. Kết quả là dependency: cứ phải quay lại nhờ AI sửa, thay vì tự xử lý được.

**Cách hybrid hiệu quả nhất cho người không chuyên** (theo quan sát của tác giả): (1) dùng AI để prototype nhanh; (2) dành thời gian hiểu code sinh ra hoạt động ra sao; (3) học khái niệm lập trình cơ bản song song; (4) xây nền kiến thức dần dần; (5) dùng AI như learning tool, không chỉ là code generator. Nhưng điều này đòi hỏi kiên nhẫn và dedication — đúng thứ ngược lại với điều nhiều người hy vọng khi dùng AI.

**Danh sách những gì đã thấy hiệu quả nhất** (sau khi quan sát hàng chục team): để AI sinh implementation cơ bản; review và refactor thủ công cho modular; thêm error handling toàn diện; viết test kỹ; document quyết định quan trọng; mở chat AI mới cho mỗi task riêng biệt; giữ context tập trung và tối thiểu; review và commit thường xuyên; duy trì feedback loop chặt; dùng AI cho code generation ban đầu; review thủ công mọi critical path; test tự động cho edge case; audit bảo mật định kỳ.

**Ba thứ AI thực sự giỏi.** (1) **Accelerating the known** — triển khai pattern đã hiểu, như một pair programmer kiên nhẫn vô hạn và gõ rất nhanh. (2) **Exploring the possible** — prototype nhanh ý tưởng, thử nhiều hướng khác nhau, như một sandbox để test concept. (3) **Automating the routine** — giảm mạnh thời gian cho boilerplate để tập trung vào vấn đề thú vị.

**Lời khuyên cho người mới bắt đầu:** start small (dùng AI cho task biệt lập, rõ ràng; review từng dòng code sinh ra; mở rộng dần); stay modular (chia nhỏ file tập trung, interface rõ ràng, document module boundary); trust your experience (dùng AI để tăng tốc, không thay thế judgment; chất vấn code nào thấy sai; giữ chuẩn engineering của mình).

**Sự chuyển dịch sang agentic.** Tác giả dự báo khi bước vào 2025: thay vì chỉ phản hồi prompt, hệ thống mới có thể plan, thực thi và iterate giải pháp với autonomy ngày càng tăng. Định nghĩa của ông (slide trong talk JSNation 2024): "A program that autonomously completes tasks or makes decisions based on data" — với 4 năng lực: Understand task intent, Plan steps to solve, Decide & execute actions, Adapt to the environment.

![Định nghĩa AI agent trong slide talk JSNation 2024](assets/the-70-problem/fig-c-what-is-an-ai-agent.png)

Dấu hiệu sớm: Anthropic computer use trong Claude, Cline tự mở browser và chạy test. Về debugging, agent tương lai có thể: chủ động phát hiện vấn đề tiềm ẩn, chạy test suite, inspect UI và chụp screenshot, đề xuất và implement fix, rồi validate giải pháp. Thế hệ tiếp theo còn tích hợp hiểu biết visual (screenshot, mockup, diagram), hội thoại bằng ngôn ngữ nói, và tương tác môi trường (browser, terminal, API) — hiểu software một cách holistic như con người. Slide về agent design patterns trong cùng talk liệt kê 4 pattern để tạo output chất lượng cao hơn: Reflection (sinh code rồi kiểm tra functionality và performance qua testing), Tools (chạy code, tìm issue, chạy diagnostics và troubleshooting), Planning (thảo luận cộng tác giữa các expert từ nhiều lĩnh vực, định nghĩa role, cấu trúc team linh hoạt), Multi-agent (phối hợp cross-functional giữa requirements, coding và troubleshooting).

![Bốn agent design patterns trong slide talk JSNation 2024](assets/the-70-problem/fig-d-agent-design-patterns.png)

**Kỹ năng cần tiến hoá:** tư duy system design và kiến trúc mạnh hơn; đặc tả yêu cầu và giao tiếp tốt hơn; tập trung nhiều hơn vào QA và validation; cộng tác tốt hơn giữa con người và AI. Như Karpathy nhận xét: "English is becoming the hottest new programming language" — khả năng suy nghĩ rõ ràng và giao tiếp chính xác bằng ngôn ngữ tự nhiên đang trở nên quan trọng ngang kỹ năng code truyền thống.

**Phần mềm self-serve và sự trở lại của personal software.** Một tweet của Garry Tan (@garrytan) mà tác giả trích: "A lot of software can be built quickly now but it is becoming a lost art to actually make it self-serve and consumer-quality. You must sand down all the edges and fix the P2 bugs, instead of only focus on the demo paths. This year, personal software will force its return."

![Tweet của Garry Tan về phần mềm self-serve](assets/the-70-problem/fig-e-garry-tan-self-serve-tweet.png)

Mẫu số chung: team dùng AI dựng demo ấn tượng rất nhanh — happy path chạy đẹp, nhà đầu tư và mạng xã hội trầm trồ — nhưng khi user thật bắt đầu click lung tung thì mọi thứ sụp đổ: error message vô nghĩa với người bình thường, edge case làm crash app, UI state rối chưa dọn, accessibility bị bỏ qua hoàn toàn, performance tệ trên thiết bị chậm. Đây không phải P2 bug — đây là khác biệt giữa phần mềm người ta chịu đựng và phần mềm người ta yêu. Làm phần mềm truly self-serve — loại user không bao giờ cần liên hệ support — đòi hỏi mindset khác: ám ảnh với error message, test trên kết nối chậm, xử lý mọi edge case một cách graceful, làm feature discoverable, test với user thật, thường là non-technical.

**Kết luận.** AI không làm software của chúng ta tốt lên rõ rệt vì chất lượng software (có lẽ) chưa bao giờ bị giới hạn chủ yếu bởi tốc độ viết code. Phần khó — hiểu yêu cầu, thiết kế hệ thống maintainable, xử lý edge case, đảm bảo bảo mật và hiệu năng — vẫn cần judgment của con người. AI giúp iterate và thử nghiệm nhanh hơn, có thể dẫn tới giải pháp tốt hơn qua exploration nhanh hơn — nhưng chỉ khi duy trì kỷ luật engineering và dùng AI như một tool, không phải thay thế cho practice tốt. Mục tiêu không phải viết nhiều code hơn nhanh hơn, mà là xây software tốt hơn. Và khi thị trường ngập MVP do AI sinh ra, sản phẩm nổi bật sẽ là của developer tự hào về craft, quan tâm tới chi tiết nhỏ, tập trung vào full user experience, build cho edge case và tạo trải nghiệm truly self-serve — một renaissance của personal software mà chính AI có thể giúp hiện thực hoá bằng cách gánh phần routine để con người tập trung vào thứ quan trọng nhất.

Nhận xét thêm: bài này là bài gốc của "70% problem" — đọc nó cùng note "The 80% Problem in Agentic Coding" trong kho sẽ thấy rõ sự dịch chuyển: từ 70% lên 80%+, từ lỗi cú pháp sang lỗi khái niệm, và từ comprehension của cá nhân sang verification bottleneck của cả team.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Phân loại cách dùng của bạn:** bạn đang bootstrapper (dựng MVP/prototype) hay iterator (workflow hằng ngày)? Đặt kỳ vọng đúng: prototype thì 70% là đủ để validate; code đi production thì 30% cuối là việc của bạn, không phải của AI.
- [ ] **Bước 2 — Review mọi thay đổi do AI sinh ra trước khi commit:** refactor thành module nhỏ, thêm edge case và error handling, siết type — đừng chấp nhận nguyên văn output, nhất là ở critical path.
- [ ] **Bước 3 — Khi rơi vào vòng sửa một hỏng hai:** dừng lại, mở chat AI mới với context tối thiểu và tập trung, và tự đọc code trước khi hỏi tiếp — đó là dấu hiệu bạn đang thiếu mental model về đoạn code đó.
- [ ] **Bước 4 — Giữ một "30% checklist" cho bất cứ thứ gì tới tay user:** error message có hiểu được không, edge case có crash không, accessibility, thiết bị chậm, UI state rối — đây là phần phân biệt phần mềm được yêu với phần mềm bị chịu đựng.
- [ ] **Bước 5 — Nếu bạn là người không chuyên:** làm theo cách hybrid — prototype bằng AI, rồi dành thời gian hiểu code sinh ra trước khi mở rộng; học khái niệm cơ bản song song thay vì chỉ nhờ AI sửa hộ.
- [ ] **Bước 6 — Đầu tư thời gian AI tiết kiệm được vào "30% của con người":** system design, spec, test và verification — không phải để sinh thêm code.
- [ ] **Bước 7 — Coi output của AI như bản nháp:** không ship code do AI viết mà bạn không hiểu trên critical path; nếu không hiểu, đó là signal để đào sâu, không phải để bỏ qua.

## 4. Giới hạn

- Bài viết tháng 12/2024, trước khi kỷ nguyên agentic coding trưởng thành (Claude Code và các agent có autonomy thực sự) — phần "agentic" trong bài là dự báo, và bài tiếp nối "The 80% Problem in Agentic Coding" (01/2026, trong kho) đã cập nhật tỷ lệ 70% lên 80%+ với greenfield project.
- 70/30 là quan sát của tác giả từ việc theo dõi các team, không phải số liệu đo được — đừng trích nó như một benchmark.
- Hai tweet được trích (Peter Yang, Garry Tan) chỉ tồn tại dưới dạng screenshot trong bài; toàn văn của chúng đã được ghi lại qua 2 hình nhúng trong note này.
- Slide về agent design patterns (fig-d) chỉ tồn tại dưới dạng ảnh slide trong talk JSNation 2024 của tác giả; bài viết không liệt kê 4 pattern đó bằng text.
- Ảnh chụp giao diện 4 tool (v0, Bolt, Cursor, Cline) và ảnh bìa của bài là minh hoạ, không nhúng vào note — text trong bài đã nêu tên đầy đủ các tool.
- Talk JSNation 2024 ("The Ai-Assisted Developer Workflow", YouTube SpKtpW9TGF0) là ứng viên riêng trong đợt quét 01/12 (mục Addy #42) — note này chỉ đọc các slide của talk được trích trong bài, không chắt lọc toàn bộ talk.

## 5. Nguồn

- Bài gốc: https://addyo.substack.com/p/the-70-problem-hard-truths-about — đăng 04/12/2024. Đọc toàn văn ngày 01/12/2026 (366 dòng; cả 7 hình trong bài đều đã đọc trực tiếp).
- Bài liên quan cùng tác giả trong kho: "The 80% Problem in Agentic Coding" (phần tiếp nối, 01/2026), "Coding for the Future Agentic World", "Beyond the 70%: Maximizing the human 30% of AI-assisted coding" (chưa chắt lọc — ứng viên #19 trong đợt quét 01/12).
- Hình nhúng trong note: 5 hình trong `articles/addy-osmani/assets/the-70-problem/` — sơ đồ thu hẹp khoảng cách idea-to-execution, tweet Peter Yang, định nghĩa AI agent, 4 agent design patterns, tweet Garry Tan. Ảnh chụp giao diện tool và ảnh bìa không nhúng (minh hoạ).
