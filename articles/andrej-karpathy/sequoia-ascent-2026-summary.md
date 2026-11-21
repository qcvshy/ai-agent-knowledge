---
title: "Sequoia Ascent 2026 summary"
author: "Andrej Karpathy"
source_url: "https://karpathy.bearblog.dev/sequoia-ascent-2026/"
date_read: 2026-11-21
topic: loop-va-dieu-phoi
source: andrej-karpathy
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Sequoia Ascent 2026 summary

## 1. Tóm tắt

Bài đăng trên blog cá nhân của Karpathy (30/04/2026) là bản tóm tắt — kèm transcript đã làm sạch — của buổi fireside chat với Stephanie Zhan tại Sequoia Ascent 2026, về bước ngoặt của AI agent cuối năm 2025 và điều nó có nghĩa với software, founder và nghề lập trình. Luận điểm trung tâm: LLM đã vượt qua chatbot/autocomplete để trở thành một lớp lập trình mới cho công việc số — **Software 3.0**, trong đó context window là chương trình, và người lập trình trở thành người điều phối agent (**agentic engineering**). Bài này tổng hợp lại nhiều ý đã có trong các bài Karpathy khác trong kho — Verifiability, Vibe coding MenuGen, 2025 LLM Year in Review — và thêm trục thứ hai cho công thức capability (training attention), khung tuyển dụng mới, và khái niệm hạ tầng agent-native. **Lưu ý về nguồn (quan trọng):** phần tóm tắt do LLM tạo ra — Karpathy đưa toàn bộ bài viết và tweet gần đây của mình cùng transcript video cho Codex 5.5, nhờ nó viết tóm tắt và transcript sạch — rồi ông đọc lại và thấy "không có lỗi nghiêm trọng". Nghĩa là note này chắt lọc từ một bản tóm tắt do AI viết (đã được tác giả duyệt), không phải từ bài viết trực tiếp của tác giả.

## 2. Ý chính

**Tháng 12/2025 là bước ngoặt agentic.** Trong phần lớn 2025, Claude Code, Codex và các agent tương tự hữu ích nhưng vẫn cần sửa thường xuyên. Khoảng tháng 12/2025, Karpathy cảm thấy một bước nhảy: các đoạn code sinh ra lớn hơn, mạch lạc hơn, đáng tin hơn — ông ngừng sửa, bắt đầu giao nhiều việc hơn, và "chưa bao giờ cảm thấy tụt hậu đến vậy với tư cách lập trình viên". Đơn vị lập trình đổi từ gõ từng dòng code sang giao các "macro action": implement tính năng, refactor subsystem, nghiên cứu thư viện, dựng service, viết test rồi chạy và sửa lỗi, so sánh phương án và đề xuất kế hoạch.

**Software 3.0: context window là chương trình mới.** Chuỗi 3 paradigm: Software 1.0 — con người viết code tường minh; Software 2.0 — con người tạo dataset, objective và neural network, chương trình được học vào weights; Software 3.0 — con người lập trình LLM bằng prompt, context, tool, ví dụ, memory và instruction. Trong Software 3.0, context window là đòn bẩy chính; LLM là interpreter chạy trên context đó. Ví dụ: thay vì script shell giòn để cài OpenClaw trên nhiều môi trường, chỉ cần một khối instruction copy-paste cho agent — agent tự đọc môi trường, debug lỗi, thích ứng với máy và hoàn tất cài đặt. Chương trình kiểu này kém chính xác hơn nhưng thích ứng hơn.

**MenuGen và khoảnh khắc software biến mất.** MenuGen ban đầu là web app truyền thống: chụp ảnh menu, OCR tên món, sinh ảnh món ăn, render UI — cần frontend, API, sinh ảnh, deploy, auth, payment, secrets, hạ tầng. Phiên bản Software 3.0: đưa ảnh menu cho model đa phương thức, nhờ nó render trực tiếp ảnh món ăn lên ảnh menu (Karpathy nhắc tới Gemini với Nano Banana). Phần lớn app biến mất — neural network biến đổi trực tiếp input media thành output media. Hệ quả cho founder: AI không chỉ là cách nhanh hơn để xây app cũ; một số app nên ngừng tồn tại dưới dạng app.

**Cơ hội không chỉ là lập trình nhanh hơn.** LLM tự động hóa những dạng xử lý thông tin trước đây không lập trình được. Ví dụ "LLM Wiki" của Karpathy: thay vì RAG trả lời câu hỏi từ tài liệu thô mỗi lần, agent biên dịch dần các nguồn thô thành một wiki Markdown bền vững — tóm tắt, trang thực thể, trang khái niệm, mâu thuẫn, cross-link, log, tổng hợp tiến hóa. Không chương trình cổ điển nào duy trì được knowledge base kiểu đó trên tài liệu lộn xộn của con người. Câu hỏi nên đặt: không chỉ "workflow nào AI làm nhanh hơn?" mà "phép biến đổi thông tin nào trước đây không thể, giờ trở nên tự nhiên?"

**Verifiability giải thích nơi AI tiến nhanh nhất.** Khung cốt lõi: software truyền thống tự động hóa cái gì **mô tả (specify)** được; LLM và reinforcement learning tự động hóa cái gì **kiểm chứng (verify)** được. Task có reward/signal thành công tự động thì model luyện tập được — đó là lý do toán, code, test, benchmark, game và nhiều task kỹ thuật tiến rất nhanh: chúng resettable, repeatable, rewardable. Coding agent tốt hơn chatbot thường cũng vì code cho model feedback: test pass/fail, chương trình chạy hay crash, diff kiểm tra được, benchmark đo được.

**Jagged intelligence có hai trục: verifiability và training attention.** Bổ sung quan trọng so với bài Verifiability: capability không chỉ phụ thuộc task có kiểm chứng được không, mà còn phụ thuộc task đó có được lab nhấn mạnh trong training, post-training, synthetic data và RL hay không. Công thức thô trong bài:
- `capability spike ~= verifiability x training attention x data coverage x economic value`
- Ví dụ cờ vua: GPT-4 giỏi cờ hơn GPT-3.5 không hẳn vì trí tuệ chung tăng đều — có thể vì có nhiều dữ liệu cờ hơn trong training mix. Frontier model không kèm manual: chúng là sản phẩm của pretraining mixture, RL environment, benchmark pressure, ưu tiên sản phẩm và động lực kinh tế — nên giỏi vọt ở chỗ này, lạ lùng ở chỗ khác. Câu hỏi thực tế cho founder: task của bạn có nằm "trên rails" của model không? Nếu không, cần context tốt hơn, tool, fine-tune, eval riêng, hoặc môi trường RL riêng. Ví dụ jagged trong bài: model có thể refactor codebase 100.000 dòng hoặc tìm zero-day, nhưng lại bảo nên đi bộ tới tiệm rửa xe cách 50 m thay vì lái xe — và ví dụ cũ "strawberry có bao nhiêu chữ r" thì nay đã được vá.

**Vibe coding vs. agentic engineering.** Vibe coding nâng sàn — gần như ai cũng tạo được software bằng cách mô tả điều mình muốn. Agentic engineering nâng trần — kỷ luật chuyên nghiệp điều phối các agent hay sai sót mà vẫn giữ correctness, security, taste và maintainability. Vibe coding đủ cho prototype và tool cá nhân; team nghiêm túc cần agentic engineering. Agentic engineer không nhận code sinh ra một cách mù quáng: thiết kế spec, giám sát plan, kiểm tra diff, viết test, tạo vòng eval, quản lý permission, tách worktree, giữ chất lượng. Ví dụ lỗi MenuGen: agent ghép Stripe purchase với Google account bằng email — hợp lý trên bề mặt nhưng thiết kế hệ thống sai, vì email Stripe và email Google login có thể khác nhau; cần persistent user ID. Kỹ năng frontier không phải nhớ từng chi tiết API (agent nhớ giúp `dim` vs `axis`, `keepdim`, `reshape`, `permute`) mà là hiểu khái niệm nền: storage, view, memory copy, invariant, identity, security boundary, hình dạng hệ thống.

**Tuyển dụng nên đổi theo.** Puzzle code truyền thống ngày càng lệch với kỹ năng cần đo. Phỏng vấn tốt hơn: giao ứng viên xây một dự án lớn bằng agent, deploy, làm cho secure, rồi cho agent đối kháng thử phá — ví dụ trong bài: xây Twitter clone cho agent, làm tốt và an toàn, rồi dùng mười Codex agent thử phá website đã deploy mà không phá được. Bài test này đo: phân rã việc cho agent, viết spec hữu ích, giữ chất lượng khi đi nhanh, review việc sinh ra, harden hệ thống, dùng agent làm đòn bẩy thay vì tạo slop. Ý "10x engineer" có thể trở nên cực đoan hơn nhiều: người giỏi agentic workflow có thể vượt người khác xa hơn 10x.

**Founder nên tìm môi trường verifiable có giá trị mà lab chưa khai thác.** Nếu tạo được domain-specific environment nơi model thử hành động và nhận reward tin cậy, có thể cải thiện hiệu năng bằng fine-tuning hoặc RL ngay cả khi base model chưa giỏi ở đó. Domain hiển nhiên như code và toán đã bị lab nhắm tới; nhiều domain quan trọng về kinh tế có thể vẫn còn cấu trúc verifiable tiềm ẩn chưa được khai thác — đó là wedge cho startup.

**Hạ tầng agent-native: xây cho agent, không chỉ cho con người.** Hầu hết software vẫn xây cho người click qua màn hình; docs vẫn viết "vào URL này, bấm nút kia, mở panel settings". Nhưng user ngày càng là agent của con người. Sản phẩm cần surface agent-native: Markdown docs, CLI, API, MCP server, structured log, machine-readable schema, instruction copy-paste được cho agent, permission an toàn, action audit được, setup headless. Karpathy khung hoá bằng **sensor** (biến trạng thái thế giới thành thông tin số) và **actuator** (cho agent thay đổi thứ gì đó). Benchmark trong bài vẫn là MenuGen: viết code thì dễ, phần khó là deploy Vercel, auth, payment, DNS, secrets, setting production — trong thế giới agent-native trưởng thành, chỉ cần nói "build MenuGen" là agent deploy hết không cần click tay. Xa hơn: người và tổ chức sẽ có agent đại diện, agent nói chuyện với agent để xếp lịch họp và làm việc.

**Ghosts, not animals.** LLM không phải động vật: không có drive sinh học, áp lực sinh tồn, tò mò, chơi đùa hay động lực nội tại theo nghĩa động vật. Chúng là mô phỏng thống kê của artefact con người, định hình bởi pretraining, post-training, RL, product feedback và động lực kinh tế. Kỳ vọng nhân hoá gây hiểu lầm: hệ thống có thể xuất sắc một lúc rồi ngớ ngẩn lạ lùng lúc khác — jagged, alien tool. Tư thế đúng: không phủ nhận, không tin mù — mà làm quen bằng thực nghiệm: học chỗ nào nó làm được, chỗ nào hỏng, nó được train cho cái gì, và xây guardrail quanh nó.

**Giáo dục: outsource được thinking, không outsource được understanding.** Câu Karpathy nhắc đi nhắc lại (ông nói đó là một tweet khiến ông suy nghĩ): "You can outsource your thinking, but you can't outsource your understanding." Dù agent làm nhiều việc hơn, con người vẫn cần understanding để định hướng: biết cái gì đáng xây, câu hỏi nào quan trọng, kết quả nào đáng ngờ, tradeoff nào chấp nhận được. Vì vậy ông quan tâm tới LLM knowledge base — công cụ biến thông tin thành understanding — và dự án `microGPT`: toàn bộ training và inference GPT trong một file Python duy nhất không dependency, đủ nhỏ để cả người và agent cùng kiểm tra. Bức tranh lớn của buổi nói chuyện: việc đang được tổ chức lại quanh agent theo mẫu — define the context, define the tools, define the feedback loop, define the guardrails, let agents work, preserve human understanding. Thứ khan hiếm đang dịch chuyển: code generation, API recall, boilerplate, bản nháp, setup lặp lại, biến đổi đơn giản ngày càng rẻ; còn understanding, taste, thiết kế eval, security, ranh giới hệ thống, điều phối agent và biết khi nào model "lạc rails" ngày càng quý.

Nhận xét thêm: bài này là bản tổng hợp, nên giá trị của nó nằm ở chỗ gom các khung đã rải rác (Software 3.0, verifiability, vibe coding, ghosts) thành một worldview duy nhất — nếu đã đọc 3 bài Karpathy trước trong kho, phần lớn ý ở đây sẽ quen thuộc, phần thực sự mới là công thức capability 4 thừa số, khung tuyển dụng bằng agent đối kháng, và danh sách surface agent-native (sensor/actuator). Nhận xét thêm: phần "AI-generated content" trong bài gốc gồm cả tóm tắt (12 mục) và transcript đã làm sạch; note này chắt lọc chủ yếu từ phần tóm tắt và đối chiếu với transcript ở các điểm số liệu và ví dụ.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Trước khi giao việc cho agent, kiểm tra task có nằm "trên rails" của model không:** task có verifiable (resettable, thử nhiều lần, có reward/check tự động) và có thuộc domain lab đã train kỹ (code, toán) không? Nếu cả hai đều có thì giao với kỳ vọng cao; nếu thiếu một trong hai thì hạ kỳ vọng, tăng giám sát, hoặc chuẩn bị fine-tune/eval riêng.
- [ ] **Bước 2 — Thiết kế theo mẫu Software 3.0:** với mỗi workflow, viết rõ 6 thành phần trong bài — context, tools, feedback loop, guardrails, rồi mới để agent làm, và giữ human understanding ở cuối. Nếu một bước nào đó chỉ tồn tại dưới dạng "người click vào đâu", viết lại thành instruction copy-paste được cho agent hoặc surface machine-readable (Markdown doc, CLI, API, MCP).
- [ ] **Bước 3 — Đặt câu hỏi "cái gì nên biến mất?":** rà soát một app/workflow hiện có và hỏi như MenuGen — phần nào của stack chỉ là scaffolding quanh một phép biến đổi mà model giờ làm trực tiếp được (ảnh→ảnh, tài liệu thô→wiki, form→dữ liệu có cấu trúc)? Cân nhắc bỏ luôn phần đó thay vì tự động hoá nó.
- [ ] **Bước 4 — Làm agentic engineering, không chỉ vibe coding, cho code production:** với mỗi thay đổi do agent tạo, giữ checklist — spec rõ trước khi làm, review diff, viết test và chạy, tách worktree, kiểm tra identity (dùng persistent user ID, không ghép tài khoản bằng email như lỗi MenuGen), kiểm tra security boundary.
- [ ] **Bước 5 — Khi tuyển hoặc đánh giá kỹ năng agent:** thay puzzle nhỏ bằng bài tập lớn — xây và deploy một dự án bằng agent, làm secure, rồi cho agent đối kháng thử phá; đánh giá theo khả năng phân rã việc, viết spec, giữ chất lượng và review việc sinh ra.
- [ ] **Bước 6 — Khi chọn domain để xây sản phẩm:** ưu tiên domain vừa có giá trị kinh tế, vừa verifiable (tạo được môi trường RL/eval tin cậy), vừa chưa được lab khai thác mạnh — đó là wedge, thay vì chen vào code/toán nơi lab đã ở escape velocity.

## 4. Giới hạn

- Phần tóm tắt trong bài gốc do Codex 5.5 viết từ transcript (Karpathy cung cấp bài viết và tweet của mình làm context), tác giả đọc lại và nói "không có lỗi nghiêm trọng" — nhưng đó vẫn là nội dung AI-generated đã qua duyệt, không phải bài viết trực tiếp của tác giả; các con số và ví dụ trong note này đã đối chiếu với transcript sạch kèm theo trong cùng bài, song transcript đó cũng là bản đã làm sạch bằng LLM.
- Bài gốc không có hình/diagram nào — toàn bộ 616 dòng trang đã đọc là text (tóm tắt + transcript); không có nội dung hình cần nhúng.
- Nhiều khẳng định là quan sát cá nhân và dự báo, không phải đo đạc: bước ngoặt tháng 12/2025 là cảm nhận của tác giả; "vượt xa 10x" là kỳ vọng, không có số liệu; công thức capability là "rough formula" với 4 thừa số chưa có trọng số hay cách đo.
- Khung verifiability + training attention giải thích jaggedness nhưng không cho cách đo trực tiếp "task của tôi nằm trên rails nào" — trong thực tế vẫn phải thử nghiệm (empirical familiarity) mới biết.
- Talk hướng tới founder và engineer làm việc với agent; các khuyến nghị tuyển dụng và hạ tầng agent-native chưa phải chuẩn mực đã được kiểm chứng rộng rãi.

## 5. Nguồn

- Bài gốc: https://karpathy.bearblog.dev/sequoia-ascent-2026/
- Tác giả: Andrej Karpathy
- Ngày đọc: 2026-11-21
- Ngày đăng bài gốc: 2026-04-30
- Fireside chat tại Sequoia Ascent 2026 với Stephanie Zhan; video YouTube được link trong bài gốc (chưa xem video, chỉ đọc tóm tắt và transcript trong bài). Phần tóm tắt do Codex 5.5 tạo từ transcript, tác giả đã đọc và duyệt. Bài liên quan cùng tác giả trong kho: "Verifiability" (khung verifiability gốc), "Vibe coding MenuGen" (ví dụ MenuGen chi tiết), "2025 LLM Year in Review" (bối cảnh 2025 và jagged intelligence).
