---
title: "The New Software Lifecycle"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/new-sdlc-vibe-coding/"
date_read: 2026-11-16
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# The New Software Lifecycle

## 1. Tóm tắt

Bài viết tóm lược những ý tác giả cho là quan trọng nhất trong whitepaper Google "The New SDLC With Vibe Coding" (đồng tác giả với Shubham Saboo và Sokratis Kartakis) — không tóm tắt toàn bộ paper, chỉ lấy các ý thực sự có giá trị. Thông điệp trung tâm: AI nén vòng đời phần mềm nhưng không đều — implementation rơi từ vài tuần xuống vài giờ, trong khi requirements, architecture và verification vẫn chậm vì đó là công việc phán đoán; vì vậy chất lượng spec trở thành bottleneck mới, verification dịch chuyển vào giữa quy trình, và phần việc còn lại của con người là specification, verification và các hệ thống giữ hai thứ đó lại với nhau.

## 2. Ý chính

**Agent là model cộng với harness — tỉ lệ khoảng 10% model, 90% harness.** Model chỉ là một đầu vào. Mọi thứ còn lại là harness: instructions và rule file, tools và MCP server, sandbox, orchestration logic sinh sub-agent và điều phối giữa các model, hook chạy code xác định tại các điểm cố định, và observability báo khi agent drift. Tỉ lệ 10/90 nghe cao cho tới khi bạn dành một tuần debug một harness. Hai con số công khai làm rõ: trên Terminal Bench 2.0, một team đưa coding agent từ ngoài top 30 lên top 5 chỉ bằng cách thay harness, giữ nguyên model; một thí nghiệm riêng tại LangChain cộng thêm 13,7 điểm trên cùng benchmark chỉ bằng cách thay system prompt, tool và middleware quanh một model cố định — cả hai đều không chạm vào model. Hệ quả thực hành: khi agent làm điều ngu ngốc, debug harness trước — thường là thiếu tool, rule viết quá lỏng, guardrail bị quên, hoặc context window đầy rác. Hầu hết lỗi của agent là lỗi cấu hình, và cấu hình là phần sửa được ngay hôm nay mà không cần chờ model tốt hơn; đằng nào model cũng sẽ bị thay dưới harness. Điều kiện thoát của việc debug agent: xác định được thành phần harness nào gây lỗi (tool thiếu, rule lỏng, guardrail thiếu, context rác) và sửa được nó, thay vì đổ lỗi cho model.

**Hình trong bài gốc — giải phẫu harness: 3 lớp vòng đồng tâm quanh LLM.** Ở tâm là LLM; bao quanh là 3 lớp, từ trong ra ngoài:
- **Framework Layer — "where intelligence is shaped" (nơi trí tuệ được định hình):** Instructions / Rule Files, Tools & MCP Servers, Orchestration Logic, Guardrails & Hooks.
- **Developer Interface — "operational tooling":** CLI / IDE Integration, Session / Memory Store, Eval & Testing, Observability & Tracing, Deployment Config.
- **Cloud Infrastructure — "production services":** Managed Runtimes, Service & Scaling.
- Góc trên-trái của hình có thang tỉ lệ: Model ~10%, Harness ~90%. Chú thích dưới hình: "The model is the engine. The harness is the car, the road, and the traffic laws." (Model là động cơ; harness là xe, đường và luật giao thông.)
![Giải phẫu harness: 3 lớp vòng đồng tâm quanh LLM](assets/the-new-software-lifecycle/0-harness-anatomy.jpg)

*Hình gốc từ bài viết của Addy Osmani.*

**Context engineering quyết định hóa đơn.** Nếu harness là hệ thống thì context engineering là núm vặn quan trọng nhất bên trong nó. Paper chia context của agent thành 6 loại: instructions, knowledge, memory, examples, tools, guardrails. Quyết định hiện lên hóa đơn là cái gì đi vào static context và cái gì đi vào dynamic context. Static context nạp mỗi lượt: system instructions, rule file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`), global memory, core guardrail — đáng tin nhưng đắt vì trả tiền cho nó trên mỗi lần gọi. Dynamic context nạp theo nhu cầu: skill kích hoạt khi task khớp, tool result, document kéo qua RAG — chỉ trả cho phần task chạm tới. Lệch một hướng thì đốt token và chôn signal; lệch hướng còn lại thì agent quên các rule giữ nó an toàn. Lời khuyên của paper (tác giả đồng ý): coi ranh giới này là quyết định kiến trúc thực sự — review trong pull request, version như code. Thủ thuật làm dynamic context scale được là Agent Skills với progressive disclosure: agent chỉ thấy ít metadata lúc khởi động, nạp full instructions khi task khớp, và chỉ kéo tài liệu tham khảo nặng khi thực sự cần — nhờ đó một agent mang hàng chục skill mà chỉ trả tiền cho skill đang dùng.

**Hình trong bài gốc — 6 loại context và 2 bucket.** Hình định nghĩa ngắn gọn từng loại context bên trái: Instructions (roles, goals, boundaries — vai trò, mục tiêu, ranh giới), Knowledge (documents, diagrams, domain data — tài liệu, sơ đồ, dữ liệu miền), Memory (session logs, persistent state — log phiên, trạng thái bền vững), Examples (few-shot demos, reference patterns — demo mẫu, pattern tham chiếu), Tools (APIs, scripts, external services), Guardrails (hard constraints, safety rules — ràng buộc cứng, quy tắc an toàn). Mũi tên liền nét phân bổ mặc định: Instructions, Knowledge, Memory → Static Context; Examples, Tools, Guardrails → Dynamic Context — nhưng có thêm mũi tên nét đứt chéo sang bucket còn lại, với ghi chú ở giữa "Design decision: what goes where?" (quyết định thiết kế: cái gì để đâu?) — tức mỗi loại về nguyên tắc đều có thể đặt ở cả hai phía, và việc chọn phía nào là quyết định kiến trúc. Hai bucket kèm nhãn chi phí và câu chốt riêng: Static Context — "Token cost: high", "Expensive but reliable. The agent never forgets these." (Đắt nhưng đáng tin; agent không bao giờ quên những thứ này.); Dynamic Context — "Token cost: low per turn", "Efficient and scalable. Pay only for what you use." (Hiệu quả và scale được; chỉ trả cho thứ bạn dùng.)
![6 loại context và 2 bucket static/dynamic](assets/the-new-software-lifecycle/1-context-engineering.jpg)

*Hình gốc từ bài viết của Addy Osmani.*

**Verification là ranh giới giữa vibe coding và engineering.** Có thể ngồi ở bất cứ điểm nào trên phổ từ vibe coding tới agentic engineering với cùng một agent; thứ quyết định vị trí là verification. Hai cơ chế: test bao phủ phần xác định (input này, output kia); eval bao phủ phần không xác định — paper chia eval thành output evaluation (kết quả cuối cùng có đúng không) và trajectory evaluation (đường đi tới đó — tool call và reasoning — có đúng không). Cần cả hai: một đáp án trông đúng nhưng bỏ qua các bước kiểm tra còn nguy hiểm hơn đáp án rõ ràng là hỏng. Câu tác giả muốn lãnh đạo nhớ nhất: đặt bar ở eval, không đặt ở demo — demo chứng minh agent chạy được một lần, còn eval suite với rubric thật chứng minh nó chạy đáng tin cậy. Kỹ năng là biết vạch ranh giới ở đâu cho từng task, tùy stakes.

**Hình trong bài gốc — phổ verification có 3 nấc (không chỉ 2 đầu).** Tiêu đề hình: "The differentiator is not whether you use AI — it's how outputs get verified." (Điểm khác biệt không phải bạn có dùng AI không — mà là output được verify ra sao.) Trục ngang đi từ "Less structure, more speed" (ít cấu trúc, nhanh hơn) sang "More structure, more reliability" (nhiều cấu trúc, đáng tin hơn):
- **Vibe Coding (đỏ):** casual prompts; "Does it seem to work?"; disposable code (code dùng một lần rồi bỏ).
- **Structured AI-Assisted (giữa):** detailed prompts + constraints; manual testing + spot checks; features in established codebases.
- **Agentic Engineering (xanh):** formal specs + architecture docs; automated evals + CI/CD gates; production systems at scale.
- Dòng chốt dưới hình: "The right position depends on the stakes. The skill is knowing where to draw the line for each task." (Vị trí đúng tùy thuộc stakes; kỹ năng là biết vạch ranh giới ở đâu cho từng task.)
![Phổ verification: từ vibe coding tới agentic engineering](assets/the-new-software-lifecycle/2-vibe-to-agentic-spectrum.jpg)

*Hình gốc từ bài viết của Addy Osmani.*

**Từng phase thay đổi ra sao — AI nén không đều, và sự không đều đó là toàn bộ câu chuyện.**
- **Requirements** không còn là document chuyển tay giữa các team; nó thành một cuộc trò chuyện tạo ra spec và prototype đầu tiên cùng lúc — agent draft user story từ brief, nêu edge case, biến mô tả thành thứ chạy được trong vài phút.
- **Architecture** là phase con người nhất, cứng đầu nhất. Trade-off như consistency vs availability phụ thuộc business context mà model không thấy hết được. Việc của developer chuyển thành đưa ra và ghi lại các quyết định cấu trúc mà agent sau đó implement.
- **Implementation** là nơi cả lợi ích và caveat cùng tồn tại. Khảo sát cho mức tăng năng suất 25–39%; một nghiên cứu của METR thấy developer giàu kinh nghiệm chậm hơn 19% ở một số task khi tính cả thời gian kiểm tra và sửa. Cả hai đều đúng. Tóm tắt trung thực: AI biến implementation từ viết thành review.
- **Testing và QA** đảo ngược: test và eval trở thành cách chính để nói cho agent biết "đúng" nghĩa là gì, nối vào một loop — chạy với benchmark, gom cụm failure, sửa prompt hoặc tool gây ra lỗi, kiểm tra với regression suite, theo dõi production để bắt lỗi mới.
- **Maintenance** là phần tác giả cho là bị đánh giá thấp nhất. Code từng "quá rủi ro để chạm vào" vì chỉ tác giả của nó hiểu, giờ agent có thể đọc, refactor và hiện đại hóa. Các migration và dọn dẹp deprecation từng không bao giờ xảy ra vì tẻ nhạt và rủi ro, giờ bắt đầu xảy ra.
- Trần của tất cả là "vấn đề 80%": agent làm nhanh 80% đầu của một feature, còn 20% cuối — edge case và đường nối giữa các hệ thống — vẫn cần context mà model thường không có.

**Hình trong bài gốc — SDLC truyền thống vs AI-driven (cùng 6 phase, tỉ lệ và bottleneck khác nhau).** Dòng phân cách giữa hai nửa hình: "Same phases, different bottlenecks, different proportions." (Cùng các phase, bottleneck khác nhau, tỉ lệ khác nhau.)
- **Traditional Iterative SDLC — sprint cycle: weeks (vài tuần):** Requirements 2–3 days; Design 1–2 days; Implementation 1–3 weeks; Testing 3–5 days; Review & Deploy 2–3 days; Maintenance ongoing.
- **AI-Driven SDLC — iteration cycle: minutes to hours (phút tới giờ):** Requirements — "Specification quality is the new bottleneck" (chất lượng spec là bottleneck mới); Design — "Architecture decisions amplified at scale" (quyết định kiến trúc được khuếch đại ở quy mô lớn); Implementation (ô có dấu ✦) — minutes to hours; tiếp theo là bước Output Eval + Trajectory Eval — "Verify what it built AND how it got there" (verify cả thứ nó build và cách nó tới đó); Review & Deploy; Maintenance — "Continuous automation" (tự động hóa liên tục).
- Hai vòng feedback được vẽ bằng mũi tên cong trong nửa AI-driven: "Specs become eval criteria" (spec trở thành tiêu chí eval, vòng từ eval/design quay lại Requirements) và "Agent self-corrects" (agent tự sửa, vòng từ bước eval quay lại Implementation).
![SDLC truyền thống vs AI-driven](assets/the-new-software-lifecycle/3-traditional-vs-ai-sdlc.jpg)

*Hình gốc từ bài viết của Addy Osmani.*

**Kinh tế học: context và routing là đòn bẩy tài chính.** Con số lãnh đạo cần quan tâm không phải velocity mà là total cost of ownership. Vibe coding rẻ lúc đầu, đắt lúc vận hành: bắt đầu gần như không tốn gì (subscription và vài prompt), rồi trả sau — token burn vì ném file không cấu trúc vào model rồi bắt nó tự sửa lỗi của mình; maintenance tax khi ai đó phải reverse-engineer code ad-hoc vài tháng sau; dọn dẹp bảo mật vì sinh nhanh tạo vulnerability nhanh gần bằng tốc độ tạo feature. Agentic engineering đảo ngược: trả nhiều hơn lúc đầu (schema, test, structured context), ít hơn cho mỗi feature sau đó. Qua điểm crossover, vibe coding tốn gấp 3–10 lần cho mỗi feature. Tác giả nhấn mạnh: con số 3–10x này mang tính minh họa, không phải hằng số đo được — phần cần nhớ là context engineering và model routing là đòn bẩy tài chính, không chỉ kỹ thuật. Không thể truyền repo 100.000 token vào mọi prompt rồi mong scale được: điều hard reasoning cho model lớn, việc thường nhật (sinh test, code review, kiểm tra CI) cho model nhỏ rẻ — chất lượng giữ nguyên, hóa đơn giảm. Đó là mặt tiền của cái tác giả gọi là orchestration tax.

**Hình trong bài gốc — đường cong TCO (trục dọc: Cumulative Total Cost of Ownership; trục ngang: Time / Features Shipped).** Đường Vibe Coding (đỏ) bắt đầu thấp với "Low CapEx", rồi dốc đứng lên qua các chi phí được gắn nhãn dọc theo đường cong, theo thứ tự: Token Burn → Prompting Tax → Maintenance Tax → Security Risk → Context Collapse. Đường Agentic Engineering (xanh) bắt đầu cao với "High CapEx — Platform", rồi dốc thoải dần, với 3 điểm "Regressions Caught" (hồi quy bị bắt lại) dọc đường cong. Hai đường cắt nhau tại "Crossover Point — At this point, the vibe coding costs 3-10x more per feature". Hai ghi chú lợi thế: "Vibe coding advantage: speed to first output." (lợi thế của vibe coding: nhanh tới output đầu tiên) và "Agentic engineering advantage: sustainable scale." (lợi thế của agentic engineering: scale bền vững). Hai hộp so sánh bên phải hình:
- **Vibe Coding:** CapEx — Min Investment; OpEx — High Running Costs. Rapid prototyping, slow scaling; High friction for long-term maintenance; Economic dead-end for complex systems.
- **Agentic Engineering:** CapEx — Upfront Platform Design; OpEx — Low Marginal Running Costs. Controlled iteration, fast scaling; Low friction for automatic updates; Economically sustainable for mature codebases.
- Lưu ý: mỗi hộp có một thanh kèm nhãn "12%" nhưng hình không ghi rõ 12% này là của chỉ số nào, nên không diễn giải thêm.
![Đường cong TCO: vibe coding vs agentic engineering](assets/the-new-software-lifecycle/4-economics-capex-opex.jpg)

*Hình gốc từ bài viết của Addy Osmani.*

**Prototype đang trở thành production agent.** Cùng một terminal workflow từng nhả ra script dùng một lần giờ có thể tạo ra production agent, tại cùng một chỗ, thường bằng cách nói chuyện với coding agent đang dùng. Xây, đánh giá và deploy một agent thật — với persistent memory, permission có giới hạn, eval coverage và observability — từng là stack riêng và công việc riêng; giờ nó gập vào loop đang chạy. Google Agents CLI được xây quanh ý này: sau khi cài một lần, coding agent nhận skill cho toàn bộ lifecycle và bạn điều khiển bằng ngôn ngữ thường ("Build a support agent that answers questions from our docs", "Evaluate it on the FAQ dataset", "Deploy it to Agent Engine") — đằng sau một instruction đó, nó scaffold project, viết code, sinh eval set, chạy, deploy lên managed runtime và báo cáo lại; prototype hôm qua trên laptop thành production agent phục vụ user hôm nay, không cần viết lại. Điều phối giữa các agent chạy trên chuẩn mở: MCP cho tool, A2A cho bàn giao việc giữa các agent. Một thí nghiệm trong paper mà tác giả hay nhắc: một team Anthropic để một nhóm agent xây một C compiler hoàn chỉnh bằng Rust trong hai tuần, con người đặt hướng và review thay vì viết code.

**Hai mode làm việc: conductor và orchestrator.** Conductor là real-time trong IDE, từng keystroke, tốt cho khám phá và code chưa biết. Orchestrator là async: giao goal cho một hoặc nhiều agent rồi review kết quả trả về, tốt cho công việc đã spec rõ như migration hoặc sinh test. Tooling hiện làm cả hai, đôi khi trong cùng một giờ. Tác giả cho rằng chuyển từ conductor sang orchestrator là thay đổi về kỹ năng trước khi là thay đổi về tooling.

**Hình cho người khác — và số liệu adoption.** Timeline từ Autocomplete (khoảng 2021) qua Inline Code Suggestions, Chat-Based Generation, Coding Agents tới Autonomous Agents (khoảng 2025–26): mỗi thế hệ giữ lại thế hệ trước và nâng trần việc một engineer làm được. Số liệu adoption đầu 2026: 85% developer chuyên nghiệp dùng AI coding agent thường xuyên, 51% dùng hàng ngày, và khoảng 41% code mới là do AI sinh ra.

**Hình trong bài gốc — timeline 5 thế hệ, mỗi thế hệ giữ lại thế hệ trước.** Tiêu đề hình: "Each generation preserved what came before while raising the ceiling on what one engineer could accomplish." Trục ngang đi từ "Syntax — More human effort" (cú pháp, con người làm nhiều hơn) sang "Intent — More machine autonomy" (ý định, máy tự chủ nhiều hơn):
- **Autocomplete (~2021):** Simple token predictions. The editor guesses your next few characters. (Dự đoán token đơn giản; editor đoán vài ký tự tiếp theo của bạn.)
- **Inline Code Suggestions (~2022):** Complete entire functions from a signature. The model understands patterns, not just tokens. (Hoàn thành cả function từ một signature; model hiểu pattern, không chỉ token.)
- **Chat-Based Generation (~2023):** Describe a feature in natural language, receive a working implementation. The conversation becomes the interface. (Mô tả feature bằng ngôn ngữ thường, nhận về implementation chạy được; cuộc trò chuyện trở thành giao diện.)
- **Coding Agents (~2024–25):** Multi-file edits, tool calling, test execution, iterative self-correction. The agent runs its own loop. (Sửa nhiều file, gọi tool, chạy test, tự sửa lặp lại; agent chạy vòng lặp của chính nó.)
- **Autonomous Agents (~2025–26):** Clone repositories, plan architecture, execute in sandboxes, run full test suites, submit pull requests — no human keystrokes required. (Clone repo, lên kế hoạch kiến trúc, chạy trong sandbox, chạy toàn bộ test suite, nộp pull request — không cần một phím bấm nào của con người.)
- Ghi chú dưới góc phải hình: "85% of developers now use AI coding tools regularly. 41% of new code is AI-generated. — 2026 industry data".
![Timeline 5 thế hệ từ autocomplete tới autonomous agents](assets/the-new-software-lifecycle/5-autocomplete-to-autonomy.jpg)

*Hình gốc từ bài viết của Addy Osmani.*

**Kết luận của paper.** AI khuếch đại bất cứ engineering culture nào nó rơi vào — cả phần tốt lẫn phần xấu. Generation về cơ bản đã được giải quyết; phần việc còn lại là specification và verification, cùng các hệ thống giữ chúng lại với nhau — đó là phần nên giỏi lên.

Nhận xét thêm: bài này là bản tóm lược có chọn lọc của chính đồng tác giả whitepaper, nên phần "ý nào quan trọng" mang quan điểm cá nhân của tác giả, không phải tóm tắt trung lập toàn bộ paper — muốn đầy đủ phải đọc whitepaper gốc. Nhận xét thêm: topic được chọn là phan-doan-con-nguoi thay vì spec-va-ke-hoach vì trọng tâm bài không phải "viết spec như thế nào" mà là "phần việc của con người dịch chuyển đi đâu" trong vòng đời mới — spec chỉ là một trong các điểm đến của sự dịch chuyển đó.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Debug harness trước, model sau:** khi agent làm sai, kiểm tra theo thứ tự — thiếu tool? rule viết quá lỏng? guardrail bị quên? context window đầy rác? — và sửa thành phần harness đó trước khi kết luận model yếu.
- [ ] **Bước 2 — Rà soát ranh giới static/dynamic context:** liệt kê những gì đang nạp mỗi lượt (system instructions, AGENTS.md, global memory, guardrail) và những gì có thể chuyển sang nạp theo nhu cầu (skill, RAG, tool result); mọi thay đổi ranh giới đều review qua PR và version như code.
- [ ] **Bước 3 — Dùng Agent Skills với progressive disclosure:** thay vì nhồi toàn bộ quy tắc vào system prompt, viết skill có metadata ngắn để agent nạp full instructions chỉ khi task khớp.
- [ ] **Bước 4 — Đặt bar ở eval, không ở demo:** trước khi coi một agent workflow là "xong", xây eval suite với rubric thật, gồm cả output evaluation (kết quả đúng không) và trajectory evaluation (đường đi có đúng không); demo chạy một lần không đủ để kết luận.
- [ ] **Bước 5 — Đầu tư vào spec vì đó là bottleneck mới:** requirements làm thành cuộc trò chuyện tạo ra spec + prototype cùng lúc; architecture thì con người đưa và ghi lại quyết định cấu trúc, để agent implement.
- [ ] **Bước 6 — Nối test/eval thành loop:** chạy với benchmark → gom cụm failure → sửa prompt hoặc tool gây lỗi → kiểm tra regression suite → theo dõi production để bắt lỗi mới.
- [ ] **Bước 7 — Route model theo độ khó:** hard reasoning cho model lớn, việc thường nhật (sinh test, review, kiểm tra CI) cho model nhỏ rẻ; theo dõi total cost of ownership theo feature, không chỉ velocity.
- [ ] **Bước 8 — Chọn mode theo tính chất việc:** khám phá/code chưa biết thì dùng mode conductor (real-time trong IDE); việc đã spec rõ (migration, sinh test) thì dùng mode orchestrator (giao goal, review kết quả).

## 4. Giới hạn

- Bài viết là tóm lược chọn lọc của đồng tác giả, không phải bản tóm tắt đầy đủ hay trung lập của whitepaper — nhiều khuyến nghị cho cá nhân, lãnh đạo và tổ chức ở cuối paper không được nhắc tới.
- Con số "vibe coding tốn gấp 3–10 lần mỗi feature" là minh họa, không phải hằng số đo được — tác giả tự nói rõ điều này trong bài.
- Tỉ lệ "10% model, 90% harness" là ước lượng thô của paper, không phải số đo; giá trị của nó nằm ở hướng ưu tiên (đầu tư vào harness) chứ không ở độ chính xác của tỉ lệ.
- Số liệu adoption (85% dùng thường xuyên, 51% dùng hàng ngày, ~41% code mới do AI sinh) là số liệu đầu 2026, không ghi rõ nguồn khảo sát trong bài blog — đọc như bối cảnh, không phải bằng chứng cứng.
- Các ví dụ tooling (Google Agents CLI, MCP, A2A) gắn với hệ sinh thái Google tại thời điểm giữa 2026; team dùng stack khác cần tự map sang công cụ tương đương.
- Khảo sát năng suất 25–39% và nghiên cứu METR (chậm hơn 19%) đo ở bối cảnh khác nhau — không cộng/trừ trực tiếp hai con số này với nhau.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/new-sdlc-vibe-coding/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-06-16
- Whitepaper được tóm lược: "The New SDLC With Vibe Coding" (Google, đồng tác giả: Addy Osmani, Shubham Saboo, Sokratis Kartakis), xuất bản trên Kaggle — bài blog dẫn link tới bản đầy đủ của paper.
