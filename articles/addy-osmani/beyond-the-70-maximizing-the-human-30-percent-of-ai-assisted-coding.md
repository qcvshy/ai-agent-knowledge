---
title: "Beyond the 70%: Maximizing the human 30% of AI-assisted coding"
author: "Addy Osmani"
source_url: "https://addyo.substack.com/p/beyond-the-70-maximizing-the-human"
date_read: 2026-12-04
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Beyond the 70%: Maximizing the human 30% of AI-assisted coding

## 1. Tóm tắt

Bài tiếp nối trực tiếp của "The 70% problem" (Substack, 13/03/2025): AI coding assistant (Cursor, Cline, Copilot, WindSurf) gánh phần lớn grunt work và boilerplate — khoảng 70% đầu tiên — nhưng 30% còn lại mới là thứ phân biệt toy solution với production-ready system: hiểu yêu cầu phức tạp, thiết kế architecture maintainable, xử lý edge case, đảm bảo code correctness. Nói gọn: AI sinh được *code*, nhưng nó vật lộn với *engineering*.

Bài viết trả lời câu hỏi "30% của con người là gì?" bằng 7 kỹ năng bền vững (durable skills), rồi chia thành hai playbook riêng — senior khuếch đại impact bằng kinh nghiệm, junior đầu tư vào fundamentals để không bị thay thế — và chốt bằng 5 actionable takeaways. Khung tư duy xuyên suốt: AI là **force multiplier**, không phải silver bullet; như một câu trong bài, *"LLMs are power tools meant for power users"* — công cụ mạnh chỉ phát huy trong tay người dùng mạnh.

## 2. Ý chính

**Chia 70/30 theo accidental vs essential complexity.** Mượn khung của Fred Brooks: AI xử lý xuất sắc **accidental complexity** — phần lặp lại, mechanical — còn **essential complexity** (hiểu và quản lý độ phức tạp nội tại của bài toán) vẫn nằm trên vai con người. AI đưa ra solution plausible cho scenario cơ bản, nhưng không tự động tính tới input bất thường, race condition, performance constraint hay requirement tương lai trừ khi được bảo rõ. Khoảng "last mile" này — edge case, architecture, maintainability — "needs serious human expertise".

**Output của AI thuyết phục nhưng không đáng tin.** AI có xu hướng sinh output **convincing but incorrect**: bug tinh vi, hallucinate function và library không tồn tại. Steve Yegge ví LLM như *"wildly productive junior developers"* — cực nhanh, cực hăng, nhưng *"potentially whacked out on mind-altering drugs"*, dễ nghĩ ra cách làm điên rồ hoặc không khả thi. Bài học: **AI's confidence far exceeds its reliability**. Thêm hai giới hạn nền tảng: AI không tạo ra abstraction hay strategy thực sự mới ngoài training data (chỉ remix cái đã biết), và nó không chịu trách nhiệm cho quyết định nào. Quyết định *build cái gì, cấu trúc ra sao, vì sao* vẫn là domain của con người.

**7 kỹ năng bền vững (durable skills).** Tác giả cho rằng đây là những kỹ năng không hết hạn theo framework hay tooling mới — AI càng lên thì chúng càng nổi bật:

- **System design & architectural thinking:** thiết kế hệ thống gắn kết đòi hỏi hiểu trade-off, constraint và "big picture" vượt ra ngoài vài function. AI sinh code nhưng không tự chọn architecture tốt nhất cho bài toán phức tạp. Pattern và principle (separation of concerns, modularity) là thứ dẫn dắt solution do AI sinh về phía maintainable. *"Solid architecture doesn't emerge by accident."*
- **Handling edge cases & ambiguity:** software thực tế đầy scenario kỳ quặc và requirement đổi liên tục; AI mặc định giải general case. Kỹ năng bền là **critical thinking và foresight** — liệt kê edge case, lường trước failure. Domain knowledge cũng đóng vai trò: hiểu business context mới thấy edge case mà AI generic không biết.
- **Code review & quality assurance:** càng nhiều code do AI viết, review và test càng quan trọng. Steve Yegge: *"Everyone will need to get a lot more serious about testing and reviewing code."* Coi output của AI như output của junior developer — bạn là reviewer chịu trách nhiệm bắt bug, lỗi bảo mật, implementation cẩu thả. Giả định mặc định: **nothing works until proven otherwise**. AI hay cho ra *"functional but horribly optimized code"* cho tới khi bạn dẫn nó cải thiện qua nhiều vòng.
- **Debugging & problem-solving skills:** AI gợi ý nguyên nhân có thể, nhưng không hiểu context cụ thể của application bạn đang chạy. Diagnose cần reproduce, isolate nguyên nhân, hiểu hệ thống bên dưới (OS, database, library) và first principles. Debug code do AI viết còn dạy bạn prompt tốt hơn lần sau — một feedback loop.
- **Maintaining context & big-picture understanding:** AI không có cảm nhận về lịch sử project hay rationale đằng sau quyết định (trừ khi bạn feed hết vào prompt, thường là không thực tế). Con người phải mang context đó. **Systems thinking** — một thay đổi ở chỗ này ảnh hưởng chỗ khác ra sao, software phục vụ business objective thế nào — giúp bạn dùng output của AI đúng chỗ, ví dụ bắt được shortcut mâu thuẫn với quy định hay convention của công ty.
- **Communication & collaboration:** AI không họp — con người vẫn phải nói chuyện với con người để làm rõ requirement, bàn trade-off, phối hợp công việc. Prompting AI thực ra cũng là một dạng communication: diễn đạt chính xác điều mình muốn, tức là đã suy nghĩ kỹ về vấn đề — trùng với kỹ năng cốt lõi **requirements analysis**. Xu hướng mới: developer tập trung vào high-level design discussion và điều phối, đảm nhận vai trò gần như conductor.
- **Adaptability & continuous learning:** meta-skill — học tool mới và thích nghi với thay đổi. O'Reilly: developer *"eager to learn new skills"* sẽ thấy productivity boost lớn nhất. Junior nên đầu tư sâu vào fundamentals **và** tò mò với kỹ thuật mới; một số developer làm "AI detox" định kỳ để giữ kỹ năng code thô sắc bén.

**Playbook cho senior: khuếch đại impact, đừng để AI chạy lung tung.** Senior có domain knowledge sâu, trực giác về thứ có thể sai, và khả năng quyết định kỹ thuật cấp cao — đó là phần 30% AI không tự xử lý được:

- **Be the architect and the Editor-in-Chief:** để AI viết bản nháp đầu tiên, bạn tập trung architect solution rồi **refine** output. Mô hình đang xuất hiện: team chỉ cần "senior associates" làm hai việc — (a) mô tả task (tạo prompt/spec) và (b) review kết quả về accuracy và correctness. Bạn pair-programming với AI — nó gõ nhanh, bạn là bộ não. Lưu ý: nếu junior chỉ quăng raw AI output qua tường cho bạn review, hãy đẩy lại — bắt họ tự verify trước, đừng để bạn thành safety net duy nhất.
- **Use AI as a force multiplier for big initiatives:** CHOP — **Chat-Oriented Programming** (thuật ngữ của Steve Yegge) — "coding via iterative prompt refinement" với AI làm collaborator. Simon Willison: có AI hỗ trợ thì *"lowers the bar for when a project is worth investing time in at all"* — thứ từng mất nhiều ngày giờ làm trong vài giờ, nên senior có thể nhận những project "wouldn't it be nice if…?" vốn ngoài tầm với. Điều kiện: bạn vẫn là guiding mind — quyết định tool/approach nào, tích hợp các mảnh thành tổng thể gắn kết.
- **Mentor and set standards in the AI Era:** dạy junior self-review và test code do AI sinh; làm gương bằng cách test kỹ contribution của AI; champion chuẩn mực kiểu "dùng AI thì phải disclose và tự verify kết quả" — một số tổ chức (thậm chí law firm) đã áp dụng quy tắc này.
- **Continue to cultivate domain mastery and foresight:** kinh nghiệm domain giúp bạn bắt lỗi AI mà newcomer không thấy. Tin vào trực giác đã mài qua nhiều năm — nếu đoạn code "looks off" hay quá tốt để tin được, hãy đào sâu; 9/10 lần trực giác của bạn đã thấy thứ AI không tính tới. Nhìn được second- và third-order effects của code là dấu ấn của senior — đừng để sự tiện lợi của AI làm mòn thói quen đó.
- **Leverage soft skills and leadership:** khi AI gánh phần coding, senior dồn năng lượng cho phía con người — giao tiếp với stakeholder, dẫn design meeting, quyết định cái gì build và orchestrate hệ thống phức tạp ra sao. Viết architecture roadmap, đánh giá tool nên adopt, định nghĩa coding guideline cho việc dùng AI trong org — AI không làm được những việc này, vì chúng cần kinh nghiệm, discretion và consensus-building xuyên team.

**Playbook cho junior: đầu tư vào thứ AI không làm thay được.** Bài viết thừa nhận junior vừa háo hức vừa lo lắng — headline "death of the junior developer" — nhưng khẳng định junior *không obsolete*, chỉ cần chủ động phát triển kỹ năng tạo giá trị vượt ra ngoài thứ AI churn ra được:

- **Learn the fundamentals – don't skip the "why":** dùng AI như tutor, không phải answer vending machine. Khi AI đưa code, hỏi *tại sao* nó chọn cách đó, hoặc bắt nó giải thích từng dòng. Nắm data structure, algorithm, memory management, concurrency — khi output của AI sai hay thiếu, bạn cần mental model của riêng mình để nhận ra và sửa.
- **Practice problem solving & debugging without the AI safety net:** làm "AI-free day" định kỳ để giữ khả năng giải quyết vấn đề bằng chính kỹ năng của mình — vừa chống skill atrophy, vừa giúp bạn direct AI thông minh hơn. Khi gặp bug trong code do AI sinh, tự debug trước (step qua debugger, thêm print) rồi mới hỏi AI; coi suggestion của AI là hint, không phải đáp án cuối.
- **Focus on testing and verification:** thói quen tốt nhất cho junior là viết test — càng đúng gấp đôi khi dùng AI sinh code. Đừng assume code đúng: challenge nó, viết unit test xem nó có thực sự handle requirement và edge case không. Bạn định nghĩa *cái gì cần test*, AI có thể giúp viết test. Bắt được bug do AI đưa vào nghĩa là **bạn vừa làm thứ AI không làm được** — đó là added value.
- **Build an eye for maintainability:** junior thường chỉ tập trung "cho nó chạy được", nhưng trong kỷ nguyên AI thì bản chạy được cơ bản là thứ dễ nhất. Phần khó là code **readable, maintainable, clean**. Giả vờ mình là human code reviewer và cải thiện code của AI như thể peer viết: tách function 50 dòng làm nhiều việc thành function nhỏ, rename biến mơ hồ. Lâu dần bạn sẽ prompt ra code sạch ngay từ đầu (vì bạn specify style mình muốn).
- **Develop your prompting and tooling skills (wisely):** học cách đặt câu hỏi, cho context đúng, iterate prompt — nhưng nhớ prompting tốt thường chỉ là proxy cho việc hiểu vấn đề tốt. Nếu không bắt AI làm được thứ mình muốn, có thể chính *bạn* cần làm rõ hiểu biết của mình trước — outline solution bằng plain English trước khi nhờ AI implement. Coi AI như "super-charged Stack Overflow": aid, not authority.
- **Seek feedback and mentorship:** hỏi senior *tại sao* họ thích solution này hơn solution AI đề xuất; thảo luận design decision và trade-off; trong code review, đón nhận comment về code do AI viết ("function này không thread-safe", "approach này có vấn đề scale") và dành thời gian hiểu root issue. Pair program với senior dùng AI — quan sát họ prompt và sửa AI ra sao.

**Mindset shift: từ consume solution sang create understanding.** Junior ngày xưa vật lộn với documentation rồi tự viết feature; giờ AI đưa solution trên đĩa bạc. Copy-paste rồi đi tiếp thì bạn không lớn lên được. Thay vào đó, coi mỗi solution AI đưa là **learning case**: dissect nó, thử nghiệm, tự hỏi mình có thể tự đi tới đó bằng cách nào. Như vậy AI không thay thế quá trình trưởng thành của bạn mà tăng tốc nó. Chuẩn mực cho junior đang nâng lên: người biết làm việc hiệu quả với AI và leo nhanh lên value chain — mang insight, reliability và continuous improvement, thứ mà bất kỳ công ty nào cũng có thể mua qua subscription nếu chỉ cần code.

**Kết luận.** Software engineering luôn là lĩnh vực thay đổi liên tục — từ assembly tới high-level language, từ on-prem tới cloud, giờ là từ manual coding tới AI-assisted development. Mỗi bước leap đều automate một khía cạnh của programming, nhưng O'Reilly lưu ý các đổi mới *"almost always resulted in more work, more growth, more opportunities"* cho developer. 70% mundane đang dễ dần; 30% challenging trở thành phần lớn hơn trong giá trị của bạn. Consensus đang hình thành: **AI is a tool for the skilled** — programmer có kinh nghiệm hưởng lợi nhiều hơn vì họ biết guide nó và biết làm gì khi nó vấp. Và craft của software engineering không chỉ là viết code chạy được, mà là viết code *chạy tốt* — trong môi trường thực, theo thời gian, dưới requirement thay đổi. Đó vẫn là việc của developer.

Nhận xét thêm: đọc bài này cùng hai note đã có trong kho — "The 70% problem" (12/2024) và "The 80% Problem in Agentic Coding" (01/2026) — sẽ thấy một bộ ba ăn khớp: bài gốc đặt ra tỷ lệ 70/30, bài này điền nội dung cho "30% của con người", bài 80% cập nhật tỷ lệ khi agent trưởng thành. Tỷ lệ dịch chuyển, nhưng luận điểm cốt lõi không đổi: phần khó vẫn là judgment, verification và maintainability.

Nhận xét thêm: lời khuyên "AI-free day" cho junior ở đây và "No-AI Days" trong bài "Avoiding Skill Atrophy in the Age of AI" (ứng viên #27 đợt quét 01/12, chưa chắt lọc) là cùng một practice được hai bài độc lập đề xuất — đáng xem như một pattern đã lặp lại, không phải ý tưởng một lần.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Xác định 30% của bạn đang ở đâu:** liệt kê những chỗ bạn đang chấp nhận output của AI mà không review (code review, test, edge case, architecture). Đó là danh sách việc cần lấy lại quyền kiểm soát trước tiên.
- [ ] **Bước 2 — Senior: chuyển sang mô hình architect + Editor-in-Chief:** spec/prompt rõ ràng trước, rồi review mọi diff như review code của teammate người; đặt quy tắc team — ai dùng AI thì disclose và tự verify trước khi đưa qua review.
- [ ] **Bước 3 — Junior: đặt lịch "AI-free day" định kỳ:** một buổi không dùng AI để giải quyết vấn đề bằng kỹ năng của mình; khi gặp bug trong code do AI sinh, tự debug trước rồi mới hỏi AI.
- [ ] **Bước 4 — Test trước khi tin:** với bất kỳ chunk code nào AI đưa, viết test (hoặc test thủ công) để chứng minh nó handle đúng requirement và edge case — bạn định nghĩa cái gì cần test, AI chỉ giúp viết test.
- [ ] **Bước 5 — Maintainability pass cho mọi output của AI:** refactor như thể review PR của peer — tách function dài, rename biến mơ hồ, siết type; nếu code không đạt chuẩn của bạn thì viết lại, đừng giữ.
- [ ] **Bước 6 — Prompt bằng plain English trước:** outline solution bằng ngôn ngữ thường trước khi nhờ AI implement; nếu không bắt AI làm được thứ mình muốn, đó là signal bạn cần làm rõ hiểu biết của mình trước.
- [ ] **Bước 7 — Dùng thời gian AI tiết kiệm được cho việc khó hơn:** nhận project lớn/refactor khó (CHOP), mentor người khác, viết architecture roadmap — đừng dùng thời gian đó để sinh thêm code.

## 4. Giới hạn

- Bài viết tháng 03/2025, trước khi agentic coding trưởng thành — khung "AI assistant" trong bài là thời Cursor/Cline/Copilot; tỷ lệ 70/30 đã được bài tiếp nối "The 80% Problem in Agentic Coding" (01/2026, trong kho) cập nhật lên 80%+ với greenfield project.
- 70/30 là quan sát của tác giả từ việc theo dõi các team, không phải số liệu đo được — đừng trích nó như một benchmark.
- Các trích dẫn trong bài (Yegge, Willison, O'Reilly, comment Hacker News/Reddit) là anecdote và quan sát của người khác, không kèm methodology — dùng làm tín hiệu, không phải bằng chứng định lượng.
- "AI-free day" / "AI detox" là practice cộng đồng đề xuất, không phải kết quả nghiên cứu có đối chứng.
- Ảnh bìa duy nhất của bài là title graphic (thanh progress 70% và sơ đồ Idea → Execution) — nội dung trang trí, cùng concept với fig-a trong note "The 70% problem" nên không nhúng vào note này.
- Bài viết link ra nhiều nguồn ngoài (bài "The 70% problem", O'Reilly, Yegge, Willison, thread Hacker News/Reddit) — các nguồn đó không được đọc lại toàn văn cho note này.

## 5. Nguồn

- Bài gốc: https://addyo.substack.com/p/beyond-the-70-maximizing-the-human — đăng 13/03/2025. Đọc toàn văn ngày 04/12/2026 (306 dòng; ảnh bìa duy nhất đã đọc trực tiếp và xác định là trang trí).
- Bài liên quan cùng tác giả trong kho: "The 70% problem: Hard truths about AI-assisted coding" (bài gốc đặt ra tỷ lệ, 12/2024), "The 80% Problem in Agentic Coding" (phần tiếp nối cập nhật tỷ lệ, 01/2026).
- Ứng viên liên quan trong đợt quét 01/12: "Avoiding Skill Atrophy in the Age of AI" (Substack, 25/04/2025) — cùng đề xuất "No-AI Days", chưa chắt lọc.
