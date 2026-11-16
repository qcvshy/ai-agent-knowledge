---
title: "Software Factories, Light and Dark"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/software-factories/"
date_read: 2026-11-16
topic: loop-va-dieu-phoi
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Software Factories, Light and Dark

## 1. Tóm tắt

Software factory là giấc mơ cũ từ năm 1968 (bài báo "The economics of program production" của Bob Bemer): biến viết phần mềm thành quy trình sản xuất lặp lại được như dây chuyền nhà máy. Hai năm gần đây giấc mơ này trở nên khả thi nhờ agent, nhưng nó có hai dạng: light factory — con người vẫn ở trong loop, đánh đổi phán đoán lấy tốc độ; dark factory — code ship mà không ai đọc, chỉ máy kiểm chứng máy. Bài viết lập luận rằng nút thắt không bao giờ là tốc độ sinh code mà là tốc độ kiểm chứng, và công việc khó nhất của engineer giờ là quyết định đặt công tắc sáng/tối ở đâu cho từng loop.

## 2. Ý chính

**Ba tầng: loop — harness — factory.** Loop là đơn vị nhỏ nhất của agentic work: một agent làm một việc lặp đi lặp lại — thu thập context, hành động, kiểm tra kết quả, lặp lại cho tới khi đạt điều kiện nào đó. Harness là bức tường quanh loop: sandbox, tool agent được chạm tới, bộ nhớ sống sót qua các lần chạy, và gate quyết định "done" nghĩa là gì. Không có harness, model sẽ quay mãi không dừng. Factory là nhiều harnessed loop chạy cùng lúc, được nuôi bởi một hàng đợi công việc và thoát qua review gate vào production, với con người sở hữu toàn bộ từ phía trên. Tác giả nhấn mạnh: factory không phải một agent thông minh hơn, mà là một org chart làm bằng loop. Bước chuyển paradigm là từ viết code sang xây và vận hành cái factory viết code đó.

![Sơ đồ ba tầng loop, harness và factory](assets/software-factories-light-and-dark/loop-harness-factory.svg)
*Hình gốc từ bài viết của Addy Osmani.*

**Sơ đồ loop → harness → factory (hình trong bài gốc).** Sơ đồ vẽ ba cột nối nhau bằng mũi tên "wrap it" rồi "run many": cột THE LOOP là một vòng tròn ghi "one agent" với ba nhãn context → act → verify, chú thích dưới "gather → act → verify → repeat"; cột THE HARNESS là một hộp chứa vòng loop nhỏ cùng ba ô sandbox, tools, memory và một ô tô vàng "gates: what 'done' means", chú thích "a loop, given walls"; cột THE FACTORY có ba hộp "harness" cùng hội tụ qua mũi tên vào một hộp vàng "review / merge", rồi mũi tên sang ô xanh "prod", phía trên là biểu tượng người ghi "you — the outer loop", chú thích "many loops, at scale, drained through one gate".

**Vòng kín của factory.** Intent (từ tầm nhìn của engineering leadership và trực tiếp từ engineer) và tín hiệu production (incident, yêu cầu user) chảy vào một queue. Harness lấy một item khỏi queue và build ra thay đổi. Các automated check (CI, test, static analysis, scanning) chạy song song, gần như không tốn chi phí. Điểm quyết định duy nhất là review gate. Sau khi duyệt, thay đổi được deploy và monitor, dữ liệu monitoring lại chảy ngược thành tín hiệu cho loop. Hầu như mọi box trong sơ đồ đều gần như miễn phí — chỉ có review gate là đắt và không mở rộng được, vì đó chính là judgment của con người.

**Chi tiết sơ đồ factory vòng kín (hình trong bài gốc).** Sơ đồ có tiêu đề "THE AGENTIC SOFTWARE FACTORY" và phụ đề "one big loop: intent and signals in, shipped software out, back to signals". Các node ghi rõ thành phần: intent — "vision · product", "managers · engineers"; the queue — "what to build"; the harness — "orchestrate · sandbox", "model · build the change"; automated checks — "ci/cd · unit tests", "static + security scans"; review — "agentic code review + human reviews the change", kèm dòng "◐ this is the light switch"; deploy — "rollout to prod"; monitor — "prod telemetry"; signals — "complaints · feature requests · incidents". Mũi tên khép vòng từ signals quay lại queue là đường nét đứt ghi "route incidents in". Hai dòng kết ở cuối sơ đồ: "Everything left of the gate is generation. The gate is verification. Everything is a loop." và "A 'dark' factory removes the amber box. A 'lit' factory keeps a human on it — and adds one more, upstream."

![Sơ đồ factory vòng kín: intent và tín hiệu vào, phần mềm ship ra](assets/software-factories-light-and-dark/agentic-software-factory.svg)
*Hình gốc từ bài viết của Addy Osmani.*

**Dark factory là gì.** Thuật ngữ mượn từ sản xuất: nhà máy "tối" là nhà máy tắt đèn vì trên sàn chỉ còn máy móc — FANUC ở Nhật vận hành factory lights-out từ năm 2001, Xiaomi mở dark factory của riêng mình năm 2024. Trong phần mềm, "sàn nhà máy" là diff: dark factory là code ship mà không một con người nào đọc, chỉ được verify bởi máy khác. Tác giả nhấn mạnh "dark" ở đây không phải lời chê mà là một khẳng định vật lý: hành động đọc đã bị lấy khỏi quy trình. Việc này ban đầu rất dễ và tạo cảm giác throughput tăng vọt như "phá vỡ rào cản âm thanh", vì bước review vốn cản trở mọi thứ đã biến mất — nhưng chi phí bị chôn giấu sẽ hiện ra muộn và lặng lẽ.

**Comprehension debt — lý do harness engineering không đủ.** Comprehension debt là khoảng cách ngày càng rộng giữa lượng code tồn tại và lượng code còn có người hiểu. Dark factory không trả món nợ này mà tích lũy nó nhanh nhất có thể, trong khi test vẫn xanh. Dex Horthy (đồng sáng lập HumanLayer) kể lại từ kinh nghiệm: chạy một code factory hoàn toàn tự động khoảng 4 tháng không ai nhìn code, và phải debug thủ công rất vất vả mới tìm ra vấn đề. Mâu thuẫn cốt lõi là hai metric xung đột: tối đa hóa token utilization (thứ ta đang coi là tiến bộ) và tối thiểu hóa lượng hệ thống còn có người hiểu. Với weekend toy hay side project, vài tháng là đủ để chạy được; với hệ thống enterprise phát triển cả thập kỷ, chỉ 3–6 tháng là đã chìm trong code chưa ai đọc. Model chỉ giỏi một số task; với thay đổi không còn là thay đổi nhỏ, cục bộ trong codebase brownfield phức tạp, model-only coding gặp trở ngại lớn.

**Back pressure là luật giới hạn của factory.** "Back pressure is the rule that you can only hand a loop as much autonomy as you can cheaply and reliably verify, and not one inch more." Nút thắt cơ bản không phải sinh được bao nhiêu code mà là verify nhanh tới mức nào. Generation là cái miệng rộng, verification là cái cổ hẹp — tăng tốc cái miệng chỉ làm đống việc ùn ở cổ sâu thêm. Vấn đề không chỉ là volume: khi volume cao mà gate không đáng tin, defect được "sản xuất" là không tránh khỏi. Cải thiện model cũng không tự động đóng khoảng cách này, vì chi phí đo lường excellence kiến trúc tính bằng tháng và năm, không phải giây hay phút — gradient gọn gàng gần như không thể tính được, nên hệ thống không thể được train trên ví dụ tốt về quyết định thiết kế phức tạp.

**Sơ đồ funnel (hình trong bài gốc).** Sơ đồ "THE FUNNEL": bên trái là câu hỏi "how much can you stuff in the queue?" với nhãn "unbounded · cheap" và một chồng 5 ô PR đổ vào phễu; phễu thu hẹp dần về hộp vàng "review / verification" được ghi chú phía trên là "the real limit"; sau đó mũi tên sang ô xanh "shipped", kèm dòng "bounded by human attention". Dòng trích dẫn cuối sơ đồ: "You don't have too many PRs. You have too many bad PRs." — Dex Horthy.

![Sơ đồ phễu: review/verification là giới hạn thật](assets/software-factories-light-and-dark/the-funnel.svg)
*Hình gốc từ bài viết của Addy Osmani.*

**Lit factory: dời phán đoán con người lên phía trước (upstream).** Lit factory là cùng pipeline đó nhưng để đèn sáng ở nơi phán đoán sống: agent vẫn làm phần lớn việc build, nhưng con người đọc output trước khi ship, và đèn sáng ở mọi nơi mà một quyết định sai là đắt. Điểm khác biệt không phải gắn review vào cuối mà là dời phán đoán lên trước — vào product, design, architecture — trước khi agent bắt đầu loop. Một giờ làm việc upfront dẫn tới ít giờ implement hơn: review một plan 200 dòng nhanh hơn nhiều so với lần mò 2.000 dòng code đã sinh ra để tìm ra quyết định là gì. Lưới an toàn là những thực hành kiến trúc quen thuộc nhưng hay bị bỏ qua: type và method signature tốt để compiler bắt lỗi thay vì production; test seam để pin hành vi; bố cục code để người đọc (người hay model) biết tìm thứ cần tìm ở đâu; call stack ngắn, dễ đọc; ranh giới component rõ ràng để thay đổi không lan rộng; dependency injection để thay thế từng phần. Lưới an toàn này phải sống ngoài model, vì model sẽ không tự cung cấp nó — các coding agent mạnh như Claude Code và Codex được reinforcement-train theo harness và tool của chính chúng, thành thạo tool và idiom nhưng không thành thạo maintainability dài hạn.

**Sơ đồ dark-vs-lit (hình trong bài gốc).** Hai pipeline vẽ đối chiếu trên cùng một khung. DARK — "lights off · no human reads the code": queue → build → auto-checks (tests · scans) → agentic review ("machine grades machine") → prod, kèm chú thích bên phải "fast, then rots". LIT — "human judgment upstream and at the gate": queue → design + architecture (◐ human) → build → auto-checks (tests · scans) → review (agentic + human, ◐ human) → prod, kèm chú thích "slower per PR, compounds". Hai dòng kết: "Same factory. The only difference is where the lights are on." và "Dark buys throughput and pays in comprehension. Lit spends attention at the two spots where a wrong answer is expensive."

![So sánh pipeline dark factory và lit factory](assets/software-factories-light-and-dark/dark-vs-lit.svg)
*Hình gốc từ bài viết của Addy Osmani.*

**Khi nào một loop "xứng đáng" được dark (tự động hoàn toàn).** Một loop chỉ được tự động hoàn toàn nếu check rẻ, chạy tần suất cao, và dựa trên thứ khó bị đánh lừa: green-or-red oracle, type gate, property test, review agent kèm rubric thật đều phù hợp. Oracle phải trả lời ngay lập tức và không drift theo thời gian. Khi "done" có thể chứng minh được không chỉ bởi bạn mà bởi máy, lúc đó mới đạt automation. Tiêu chí thoát: check rẻ + tần suất cao + khó fake + trả lời ngay + không drift. Loop ngắn dễ verify hơn loop dài — quy tắc ngón tay cái của Dex: agent giữ được mạch trong 3–10 bước, rồi bắt đầu lạc hướng sau 20 bước; context càng tích lũy càng dễ đi chệch. Loop sprawling giấu lỗi ở các góc, nghĩa là nó chưa bao giờ xứng đáng lights-out.

**Khi nào phải giữ đèn sáng.** Một loop cần được review nếu đáp án sai là đắt và chỉ con người mới bắt được: bug production tinh vi mà test không bắt được, blast radius lớn, quyết định sẽ định hình công việc cả năm trở lên. Nguy hiểm là quên gạt từng công tắc và đặt tất cả về cùng một chế độ: tất cả dark thì 4 tháng sau phải đập đi xây lại; tất cả lit thì không ai review kịp và tắc nghẽn khổng lồ. Công việc khó, đòi hỏi kỹ năng, là quyết định đặt từng công tắc ở đâu.

**Loop, graph hay state machine?** Khi giao task cho agent, thực ra ta đang xây một graph quanh nó — finite state machine hay tập hợp các service call liên kết có điều kiện — mỗi node là một bước rõ ràng, mỗi edge là một điều kiện rõ ràng. Điều mới mẻ gần đây là vứt sơ đồ đi, dựa vào loop nơi model tự chọn đường đi theo từng tool call cho tới khi tự tuyên bố xong; cảm giác đó như giải phóng, cho tới khi gặp codebase 10 năm tuổi. Kỷ luật mọi người đang khám phá lại — sở hữu control flow của mình — thực chất là vẽ graph trở lại quanh loop. Ví dụ fix bug: dạng loop thuần thì tự quyết mọi thứ trong lúc làm (chase vấn đề nào, đổi code nào, chạy test nào, có thử lại không); dạng graph thì map trước: reproduce bug hoặc hỏi thêm thông tin → tìm nguyên nhân → thử fix → chạy test, fail thì quay lại fix, pass thì sang review, chỉ approval mới tới done. Agent vẫn thông minh bên trong từng box, chỉ không được đi chệch khỏi các đường đã phê duyệt. Điều này khớp với câu nói của Dex rằng hầu hết "agent" thực ra "mostly deterministic code, with LLM steps sprinkled in at just the right points" — và pattern này thấy ở LangGraph, LlamaIndex Workflows, workflow-graph-over-agents của Jerry Liu, và state machine/actor model mà David Khourshid nhắc lại. Tác giả làm rõ: "graph" ở đây không phải knowledge graph mà là directed graph định sẵn về cách công việc nên chảy, với conditional edge.

**Con người đi đâu trong factory.** Con người không rời factory mà di chuyển: agent làm inner loop (investigate bug, viết diagnosis, implement fix, chạy test, viết report), con người sở hữu outer loop — quyết định đó có phải cách đúng để giải quyết vấn đề không, verify diagnosis và implementation có đúng không, approve thay đổi, và gánh hậu quả khi sai. Ranh giới giữa hai loop là evidence: diff, test, log và lời giải thích ngắn nối chúng lại. Types, seam và rubric giúp giám sát tất cả mà không phải làm nhiều việc cho từng thay đổi. Tác giả kết luận: robot thì ổn khi làm việc trong bóng tối, nhưng con người cần thấy mình đang làm gì; nếu mọi thứ trên sàn đều tối và không tìm được công tắc đèn thì đó mới là nguy hiểm.

Nhận xét thêm: bài viết dựa nhiều vào talk và kinh nghiệm của Dex Horthy (HumanLayer) — câu chuyện "4 tháng dark factory" là một anecdote, không phải nghiên cứu có đối chứng; nhưng nó khớp với luận điểm chung của bài về comprehension debt. Nhận xét thêm: các con số "3–10 bước, lạc hướng sau 20 bước" là rule of thumb của Dex, không phải kết quả đo lường công bố trong bài.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Vẽ factory hiện tại của team:** queue (intent + tín hiệu production) → harness build → automated check → review gate → deploy → monitoring quay lại thành tín hiệu; xác định review gate đang là nút thắt ở đâu.
- [ ] **Bước 2 — Với mỗi loop, gạt công tắc sáng/tối có chủ đích:** chỉ cho dark khi check rẻ, tần suất cao, khó fake, trả lời ngay, không drift (green-or-red oracle, type gate, property test, review agent + rubric thật).
- [ ] **Bước 3 — Giữ đèn sáng ở nơi sai lầm đắt:** bug tinh vi test không bắt được, blast radius lớn, quyết định định hình cả năm trở lên — những chỗ này bắt buộc có người review.
- [ ] **Bước 4 — Dời phán đoán lên upstream:** trước khi agent chạy loop, review plan (~200 dòng) thay vì review 2.000 dòng code đã sinh; quyết định về product, design, architecture phải có người tham gia sớm.
- [ ] **Bước 5 — Xây lưới an toàn kiến trúc ngoài model:** type/signature tốt, test seam, call stack ngắn, ranh giới component rõ, dependency injection — để kiến trúc tự bắt lỗi agent thay vì trông chờ model.
- [ ] **Bước 6 — Giữ loop ngắn:** mục tiêu 3–10 bước; loop dài hơn 20 bước thì tách nhỏ hoặc chuyển sang graph có node và edge rõ ràng, với điểm fail chỉ định được.
- [ ] **Bước 7 — Chạy thử một loop dark rủi ro thấp:** ví dụ cron nightly trên GitHub Actions sửa đúng một anti-pattern (lint violation hoặc optional prop thừa), commit và mở một PR nhỏ để team thức dậy thấy codebase tốt hơn một chút và diff đủ ngắn để đọc.
- [ ] **Bước 8 — Đo comprehension debt định kỳ:** hỏi team còn hiểu bao nhiêu phần hệ thống; nếu lượng code chưa ai đọc tăng nhanh trong khi test vẫn xanh, đó là tín hiệu factory đang tối dần.

## 4. Giới hạn

- Bài viết không đưa ra cách đo comprehension debt một cách định lượng — chỉ mô tả khái niệm và hệ quả, team phải tự nghĩ cách theo dõi.
- Câu chuyện "4 tháng dark factory" của Dex Horthy là một anecdote từ kinh nghiệm cá nhân, không phải nghiên cứu có đối chứng; mức độ phổ quát của nó chưa được chứng minh trong bài.
- Quy tắc "3–10 bước, lạc hướng sau 20 bước" là rule of thumb, không phải số liệu đo lường công bố.
- Bài viết tập trung vào codebase lớn, brownfield, enterprise; với weekend toy, side project hay greenfield nhỏ, dark factory có thể hoàn toàn chấp nhận được và bài viết cũng thừa nhận điều đó.
- Bốn sơ đồ trong bài gốc (loop → harness → factory, factory vòng kín, dark-vs-lit, funnel) đã được đọc đầy đủ từ file SVG gốc và chi tiết đã bổ sung vào mục 2; không còn nội dung nào trong hình chưa được trích.
- Thuật ngữ "graph" trong bài dễ gây nhầm với knowledge graph; tác giả đã làm rõ nhưng người đọc cần lưu ý khi áp dụng vào tooling (LangGraph, LlamaIndex Workflows) vốn dùng từ này theo nghĩa khác nhau.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/software-factories/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-07-20
- Tham khảo trong bài: Dex Horthy (HumanLayer), talk "Harness Engineering is not Enough: Why Software Factories Fail" tại AI Engineer World's Fair; Bob Bemer, "The economics of program production" (1968); FANUC vận hành factory lights-out từ 2001; Xiaomi mở dark factory năm 2024.
