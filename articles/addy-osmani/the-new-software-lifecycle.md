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

**Context engineering quyết định hóa đơn.** Nếu harness là hệ thống thì context engineering là núm vặn quan trọng nhất bên trong nó. Paper chia context của agent thành 6 loại: instructions, knowledge, memory, examples, tools, guardrails. Quyết định hiện lên hóa đơn là cái gì đi vào static context và cái gì đi vào dynamic context. Static context nạp mỗi lượt: system instructions, rule file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`), global memory, core guardrail — đáng tin nhưng đắt vì trả tiền cho nó trên mỗi lần gọi. Dynamic context nạp theo nhu cầu: skill kích hoạt khi task khớp, tool result, document kéo qua RAG — chỉ trả cho phần task chạm tới. Lệch một hướng thì đốt token và chôn signal; lệch hướng còn lại thì agent quên các rule giữ nó an toàn. Lời khuyên của paper (tác giả đồng ý): coi ranh giới này là quyết định kiến trúc thực sự — review trong pull request, version như code. Thủ thuật làm dynamic context scale được là Agent Skills với progressive disclosure: agent chỉ thấy ít metadata lúc khởi động, nạp full instructions khi task khớp, và chỉ kéo tài liệu tham khảo nặng khi thực sự cần — nhờ đó một agent mang hàng chục skill mà chỉ trả tiền cho skill đang dùng.

**Verification là ranh giới giữa vibe coding và engineering.** Có thể ngồi ở bất cứ điểm nào trên phổ từ vibe coding tới agentic engineering với cùng một agent; thứ quyết định vị trí là verification. Hai cơ chế: test bao phủ phần xác định (input này, output kia); eval bao phủ phần không xác định — paper chia eval thành output evaluation (kết quả cuối cùng có đúng không) và trajectory evaluation (đường đi tới đó — tool call và reasoning — có đúng không). Cần cả hai: một đáp án trông đúng nhưng bỏ qua các bước kiểm tra còn nguy hiểm hơn đáp án rõ ràng là hỏng. Câu tác giả muốn lãnh đạo nhớ nhất: đặt bar ở eval, không đặt ở demo — demo chứng minh agent chạy được một lần, còn eval suite với rubric thật chứng minh nó chạy đáng tin cậy. Kỹ năng là biết vạch ranh giới ở đâu cho từng task, tùy stakes.

**Từng phase thay đổi ra sao — AI nén không đều, và sự không đều đó là toàn bộ câu chuyện.**
- **Requirements** không còn là document chuyển tay giữa các team; nó thành một cuộc trò chuyện tạo ra spec và prototype đầu tiên cùng lúc — agent draft user story từ brief, nêu edge case, biến mô tả thành thứ chạy được trong vài phút.
- **Architecture** là phase con người nhất, cứng đầu nhất. Trade-off như consistency vs availability phụ thuộc business context mà model không thấy hết được. Việc của developer chuyển thành đưa ra và ghi lại các quyết định cấu trúc mà agent sau đó implement.
- **Implementation** là nơi cả lợi ích và caveat cùng tồn tại. Khảo sát cho mức tăng năng suất 25–39%; một nghiên cứu của METR thấy developer giàu kinh nghiệm chậm hơn 19% ở một số task khi tính cả thời gian kiểm tra và sửa. Cả hai đều đúng. Tóm tắt trung thực: AI biến implementation từ viết thành review.
- **Testing và QA** đảo ngược: test và eval trở thành cách chính để nói cho agent biết "đúng" nghĩa là gì, nối vào một loop — chạy với benchmark, gom cụm failure, sửa prompt hoặc tool gây ra lỗi, kiểm tra với regression suite, theo dõi production để bắt lỗi mới.
- **Maintenance** là phần tác giả cho là bị đánh giá thấp nhất. Code từng "quá rủi ro để chạm vào" vì chỉ tác giả của nó hiểu, giờ agent có thể đọc, refactor và hiện đại hóa. Các migration và dọn dẹp deprecation từng không bao giờ xảy ra vì tẻ nhạt và rủi ro, giờ bắt đầu xảy ra.
- Trần của tất cả là "vấn đề 80%": agent làm nhanh 80% đầu của một feature, còn 20% cuối — edge case và đường nối giữa các hệ thống — vẫn cần context mà model thường không có.

**Kinh tế học: context và routing là đòn bẩy tài chính.** Con số lãnh đạo cần quan tâm không phải velocity mà là total cost of ownership. Vibe coding rẻ lúc đầu, đắt lúc vận hành: bắt đầu gần như không tốn gì (subscription và vài prompt), rồi trả sau — token burn vì ném file không cấu trúc vào model rồi bắt nó tự sửa lỗi của mình; maintenance tax khi ai đó phải reverse-engineer code ad-hoc vài tháng sau; dọn dẹp bảo mật vì sinh nhanh tạo vulnerability nhanh gần bằng tốc độ tạo feature. Agentic engineering đảo ngược: trả nhiều hơn lúc đầu (schema, test, structured context), ít hơn cho mỗi feature sau đó. Qua điểm crossover, vibe coding tốn gấp 3–10 lần cho mỗi feature. Tác giả nhấn mạnh: con số 3–10x này mang tính minh họa, không phải hằng số đo được — phần cần nhớ là context engineering và model routing là đòn bẩy tài chính, không chỉ kỹ thuật. Không thể truyền repo 100.000 token vào mọi prompt rồi mong scale được: điều hard reasoning cho model lớn, việc thường nhật (sinh test, code review, kiểm tra CI) cho model nhỏ rẻ — chất lượng giữ nguyên, hóa đơn giảm. Đó là mặt tiền của cái tác giả gọi là orchestration tax.

**Prototype đang trở thành production agent.** Cùng một terminal workflow từng nhả ra script dùng một lần giờ có thể tạo ra production agent, tại cùng một chỗ, thường bằng cách nói chuyện với coding agent đang dùng. Xây, đánh giá và deploy một agent thật — với persistent memory, permission có giới hạn, eval coverage và observability — từng là stack riêng và công việc riêng; giờ nó gập vào loop đang chạy. Google Agents CLI được xây quanh ý này: sau khi cài một lần, coding agent nhận skill cho toàn bộ lifecycle và bạn điều khiển bằng ngôn ngữ thường ("Build a support agent that answers questions from our docs", "Evaluate it on the FAQ dataset", "Deploy it to Agent Engine") — đằng sau một instruction đó, nó scaffold project, viết code, sinh eval set, chạy, deploy lên managed runtime và báo cáo lại; prototype hôm qua trên laptop thành production agent phục vụ user hôm nay, không cần viết lại. Điều phối giữa các agent chạy trên chuẩn mở: MCP cho tool, A2A cho bàn giao việc giữa các agent. Một thí nghiệm trong paper mà tác giả hay nhắc: một team Anthropic để một nhóm agent xây một C compiler hoàn chỉnh bằng Rust trong hai tuần, con người đặt hướng và review thay vì viết code.

**Hai mode làm việc: conductor và orchestrator.** Conductor là real-time trong IDE, từng keystroke, tốt cho khám phá và code chưa biết. Orchestrator là async: giao goal cho một hoặc nhiều agent rồi review kết quả trả về, tốt cho công việc đã spec rõ như migration hoặc sinh test. Tooling hiện làm cả hai, đôi khi trong cùng một giờ. Tác giả cho rằng chuyển từ conductor sang orchestrator là thay đổi về kỹ năng trước khi là thay đổi về tooling.

**Hình cho người khác — và số liệu adoption.** Timeline từ Autocomplete (khoảng 2021) qua Inline Code Suggestions, Chat-Based Generation, Coding Agents tới Autonomous Agents (khoảng 2025–26): mỗi thế hệ giữ lại thế hệ trước và nâng trần việc một engineer làm được. Số liệu adoption đầu 2026: 85% developer chuyên nghiệp dùng AI coding agent thường xuyên, 51% dùng hàng ngày, và khoảng 41% code mới là do AI sinh ra.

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
