---
title: "Agentic Engineering"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/agentic-engineering/"
date_read: 2026-12-03
topic: loop-va-dieu-phoi
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: draft
---

# Agentic Engineering

## 1. Tóm tắt

Bài viết của Addy Osmani (blog, 04/02/2026) đặt tên cho cách làm việc chuyên nghiệp với AI coding agent — **"agentic engineering"** — để tách nó khỏi **"vibe coding"**. Andrej Karpathy đặt ra thuật ngữ vibe coding khoảng một năm trước (02/2025) để mô tả cách lập trình liều lĩnh: prompt, giao bàn phím cho AI, chấp nhận mọi thứ nó nhả ra, không đọc diff, lặp lại bằng cách paste lỗi vào. Vibe coding hợp cho prototype nhanh trên autopilot — nhưng rồi nó thành "suitcase term": người ta dùng nó cho mọi thứ, từ hack cuối tuần tới workflow kỷ luật mà agent làm implementation dưới sự giám sát của con người. Hai hoạt động này khác nhau về bản chất, và gộp chúng lại gây nhầm lẫn — và thiệt hại thật.

Luận điểm trung tâm: **vibe coding = YOLO; agentic engineering = AI làm implementation, con người giữ architecture, quality và correctness.** Bài viết đi qua: vibe coding thực sự là gì và khi nào nó hợp lệ, vì sao cần một thuật ngữ mới cho bản chuyên nghiệp, agentic engineering trông như thế nào trong thực hành, khoảng cách kỹ năng nó tạo ra, và ba thứ cần làm tiếp theo.

![Spectrum 8 ô gradient xanh lá nhạt → đậm: đầu trái "VIBE CODING", đầu phải "AGENTIC ENGINEERING"](assets/agentic-engineering/fig-a-vibe-to-agentic-spectrum.jpg)

## 2. Ý chính

**Vibe coding được định nghĩa bởi hai đặc điểm: đi theo cảm tính (going with the vibes) và không review code.** Bạn prompt, bạn chấp nhận, bạn chạy thử xem có chạy không. Không chạy thì paste lỗi vào và thử lại. Con người lúc này là "prompt DJ", không phải engineer.

**Vibe coding có chỗ đứng hợp lệ — bốn trường hợp.** Greenfield MVP, prototype và demo hackathon (cần thứ chạy được trước Chủ nhật, code quality không quan trọng); personal script và tool dùng một lần (bạn là user duy nhất, hỏng thì regenerate); học tập và khám phá (người mới xây được thứ mà không có AI thì không xây được, học bằng ví dụ từ output của AI); creative brainstorming (cố tình over-generate để xem AI gợi ý hướng nào, rồi vứt đi và xây lại cho đúng). Nếu vibe coding cho hàng triệu người khả năng tạo phần mềm tùy chỉnh mà nếu không thì họ không tạo được, đó là chiến thắng thật.

**Failure mode của vibe coding thì đã được ghi nhận rõ.** Pattern lúc nào cũng vậy: demo thì hay, rồi thực tế tới. Bạn thử sửa, scale hoặc secure nó, và phát hiện không ai hiểu code thực sự đang làm gì. Như một engineer nói: "This isn't engineering, it's hoping."

**Engineer giàu kinh nghiệm đang đạt productivity gain 2x, 5x, đôi khi hơn, trong khi vẫn giữ code quality — nhưng cách làm của họ không giống vibe coding chút nào.** Họ viết spec trước khi prompt. Họ review mọi diff. Họ chạy test suite. Họ đối xử với AI như một junior developer nhanh nhưng không đáng tin, cần giám sát liên tục.

**Ba ứng viên tên gọi cho bản chuyên nghiệp, và vì sao Addy chọn "agentic engineering".** "AI-assisted engineering" là tên Addy từng thích — mô tả đầu phổ mà con người vẫn in the loop. "Vibe engineering" là đề xuất của Simon Willison — lấy lại chữ "vibe" nhưng thêm "engineering" để báo hiệu kỷ luật; nhưng sau nhiều tháng theo dõi tranh luận, Addy cho rằng chữ "vibe" mang quá nhiều baggage, báo hiệu sự casual — nói với CTO là bạn đang "vibe engineering" hệ thống thanh toán của họ thì thấy ngay vẻ lo lắng trên mặt họ. "Agentic engineering" là đề xuất của Andrej Karpathy trong tuần đó, và Addy chọn nó vì ba lý do: nó mô tả đúng việc đang xảy ra (bạn orchestrate các agent — coding assistant có thể execute, test và refine code — trong khi bạn làm architect, reviewer và decision-maker; phần còn lại đến từ agent làm việc dưới sự chỉ đạo của bạn); nó professionally legible (nói được với VP of Engineering mà không ngượng, đưa vào job description, xây team practice quanh nó); và nó vạch ranh giới sạch (bản thân thuật ngữ đã enforce sự phân biệt).

**Agentic engineering trong thực hành — bốn kỷ luật.** **Bắt đầu bằng plan:** trước khi prompt bất cứ thứ gì, viết design doc hoặc spec — đôi khi có AI hỗ trợ; chia việc thành task được định nghĩa rõ; quyết định architecture. Đây là phần vibe coder bỏ qua, và cũng chính là chỗ project trật bánh. **Direct rồi review:** giao cho agent một task scope rõ từ plan; agent sinh code; bạn review code đó với cùng độ nghiêm như review PR của teammate người — nếu bạn không giải thích được một module làm gì thì nó không được vào. **Test không ngừng:** differentiator lớn nhất giữa agentic engineering và vibe coding. Với test suite vững, agent có thể lặp trong vòng lặp tới khi test pass, cho bạn độ tin cậy cao vào kết quả. Không có test, agent sẽ vui vẻ tuyên bố "done" trên code hỏng. Test là cách biến agent không đáng tin thành hệ thống đáng tin. **Own the codebase:** giữ documentation, dùng version control và CI, monitor production. AI tăng tốc công việc, nhưng bạn chịu trách nhiệm cho hệ thống.

**Nghịch lý: AI-assisted development thưởng cho engineering practice tốt còn hơn coding truyền thống.** Spec càng tốt thì output của AI càng tốt. Test càng toàn diện thì delegate càng tự tin. Architecture càng sạch thì AI càng ít hallucinate abstraction kỳ lạ. Như một phân tích được trích: "AI didn't cause the problem; skipping the design thinking did."

**Skill gap: agentic engineering lợi cho senior engineer một cách không cân xứng.** Nếu bạn có fundamentals sâu — hiểu system design, security pattern, performance tradeoff — bạn leverage AI thành force multiplier lớn, vì bạn biết code tốt trông như thế nào nên review và sửa output của AI hiệu quả. Nhưng nếu bạn còn junior mà dựa vào AI trước khi xây fundamentals, bạn rủi ro **skill atrophy** nguy hiểm: tạo code mà không hiểu nó, ship feature mà không học vì sao pattern tồn tại. Nhiều engineering leader đã cảnh báo đây là khủng hoảng mới nổi: một thế hệ developer prompt được nhưng debug không được, generate được nhưng không reason được về thứ mình tạo ra.

**Agentic engineering không dễ hơn engineering truyền thống — khó theo kiểu khác.** Bạn đổi typing time lấy review time, implementation effort lấy orchestration skill, viết code lấy đọc và đánh giá code. Fundamentals quan trọng hơn, không kém đi.

**Ba thứ cần làm tiếp theo.** **Honest terminology:** gọi là agentic engineering khi ý bạn là phát triển kỷ luật có agent hỗ trợ và con người giám sát; gọi là vibe coding khi ý bạn là bản vui vẻ, liều lĩnh, chỉ dùng cho prototype. Ngừng dùng một thuật ngữ cho cả hai. **Better evaluation framework:** cần cách đo hệ thống xem workflow AI-assisted có thực sự tạo ra phần mềm đáng tin cậy không, chứ không chỉ phần mềm nhanh hơn. **Investment in fundamentals:** khi AI đảm nhận implementation, premium cho architectural thinking, security awareness và systems design tăng lên chứ không giảm; chương trình đào tạo cần thích ứng.

**Kết luận:** AI coding không thay thế craft của software engineering — nó nâng bar lên. Developer sẽ thrive không phải người prompt nhanh nhất, mà người nghĩ rõ nhất về thứ mình xây và vì sao, rồi dùng mọi tool có sẵn — gồm cả AI agent — để xây cho tốt. Vibe coding cho thấy điều gì khả thi khi bỏ hết convention; giờ là lúc mang engineering trở lại.

Nhận xét thêm: điểm mạnh nhất của bài không phải định nghĩa mới, mà là cái spectrum ở hình — nó biến một tranh cãi về từ ngữ thành một câu hỏi chẩn đoán: task này đang nằm ở đâu trên phổ, và mức kỷ luật tương ứng là gì. Dùng spectrum đó làm checklist trước mỗi task (có spec chưa? có test chưa? ai review diff?) thực tế hơn là tranh luận xem gọi tên nó là gì. Ngược lại, bài gần như không nói gì về chi phí của kỷ luật này — review mọi diff và viết spec tốn thời gian thật, và bài không cho khung nào để quyết định khi nào kỷ luật đó đáng giá so với tốc độ của vibe coding; trong thực hành, ranh giới thường được quyết định bởi mức rủi ro của task (production payment system vs. throwaway demo) chứ không phải bởi tên gọi.

## 3. Áp dụng thế nào

1. **Đặt tên cho mode trước khi bắt đầu task.** Nói rõ với team (và với chính mình): task này là vibe coding (prototype, vứt được) hay agentic engineering (production, phải giữ). Dùng đúng tên để đặt đúng kỳ vọng về review và test.
2. **Viết spec trước khi prompt.** Design doc hoặc spec ngắn — có thể nhờ AI hỗ trợ viết — chia việc thành task định nghĩa rõ, quyết định architecture trước. Đây là bước vibe coder bỏ qua và cũng là bước quyết định chất lượng output.
3. **Scope task hẹp, giao một task một lần.** Lấy task từ plan, giao cho agent, rồi review diff với cùng độ nghiêm như PR của teammate người. Quy tắc: nếu bạn không giải thích được một module làm gì, đừng merge nó.
4. **Xây test suite trước hoặc song song, rồi để agent lặp tới khi test pass.** Test là differentiator lớn nhất: không có test, agent sẽ tuyên bố "done" trên code hỏng. Coi test như cơ chế biến agent không đáng tin thành hệ thống đáng tin.
5. **Own the codebase.** Giữ documentation cập nhật, dùng version control và CI, monitor production. AI tăng tốc việc, nhưng bạn chịu trách nhiệm cho hệ thống.
6. **Chỉ dùng vibe coding trong bốn trường hợp hợp lệ:** MVP/prototype/demo hackathon, script cá nhân dùng một lần, học tập/khám phá, brainstorming rồi vứt đi xây lại. Ngoài bốn trường hợp đó, mặc định dùng agentic engineering.
7. **Đầu tư vào fundamentals một cách chủ động.** Dùng việc review output của AI như bài tập học: mỗi lần sửa một lỗi của agent, ghi lại vì sao nó sai. Với junior, đừng để prompting thay thế việc hiểu — yêu cầu giải thích được code trước khi merge.
8. **Đo reliability, không chỉ tốc độ.** Khi đánh giá workflow AI-assisted, hỏi: phần mềm tạo ra có đáng tin không, hay chỉ nhanh hơn? Nếu team chưa có cách đo, đó là việc cần xây (evaluation framework) trước khi scale việc dùng agent.

## 4. Giới hạn

- **Con số "2x, 5x, sometimes more" là claim giai thoại trong bài, không có nguồn hay nghiên cứu dẫn chứng.** Bài viết "a lot of experienced engineers are now getting massive productivity gains" nhưng không nêu ai đo, đo bằng gì. Đừng trích như số liệu đã đo.
- **Hình spectrum: alt text của bài gốc mô tả sai nội dung hình.** Alt text nói hình có "AI-assisted engineering in the middle", nhưng file ảnh đọc trực tiếp (2528×1696 JPEG) chỉ có hai nhãn ở hai đầu — "VIBE CODING" bên trái và "AGENTIC ENGINEERING" bên phải — và một thanh ngang 8 ô gradient xanh lá nhạt → đậm, không có nhãn nào ở giữa. Mô tả hình trong note này dựa trên việc đọc trực tiếp file ảnh, không dựa trên alt text.
- **Câu "You might write only a % of the code by hand" trong bài gốc chứa ký tự "%" đứng một mình** — có vẻ một con số đã bị rớt khi render trang (bản fetch qua browser.open ngày 03/12/2026 cho đúng chuỗi này). Không rõ con số gốc là bao nhiêu nên note không điền số thay.
- **"Several engineering leaders have flagged this as an emerging crisis" — bài không nêu tên leader nào hay nguồn nào.** Cảnh báo về skill atrophy chưa được cross-check với nguồn độc lập.
- **Bài là essay quan điểm, không có benchmark hay nghiên cứu thực nghiệm.** Các khẳng định về skill atrophy, về việc AI thưởng cho practice tốt, và về trajectory "agentic engineering workflow is becoming default" đều là nhận định của tác giả, chưa có dữ liệu đo đi kèm.
- **Phần cuối bài quảng bá sách "Beyond Vibe Coding" của chính tác giả (O'Reilly).** Đây là tự quảng bá, không phải nội dung kỹ thuật; sách này cũng đang nằm trong nhóm scope decision mở của đợt quét 01/12 (book-length).
- **Chưa đối chiếu chéo độc lập.** Các claim trong note chỉ lấy từ bài gốc; ngoại trừ việc xác nhận Karpathy là người đặt ra "vibe coding" (02/2025) và post X "Agentic engineering" của Karpathy ngày 04/02/2026, chưa kiểm chứng thêm nguồn ngoài.
- **Đừng nhầm với note khác cùng tên.** Note này là bài **blog của Addy Osmani** (04/02/2026). Andrej Karpathy có một **X post cùng tên "Agentic engineering" cùng ngày 04/02/2026**, đã được chắt lọc riêng tại `articles/andrej-karpathy/agentic-engineering.md` (chưa push). Hai note khác tác giả, khác nguồn, không gộp. Bài của Addy có link tới post của Karpathy.

## 5. Nguồn

- Addy Osmani, "Agentic Engineering", blog, 04/02/2026: https://addyosmani.com/blog/agentic-engineering/
- Hình spectrum trong bài: https://addyosmani.com/assets/images/agentic.jpg — đọc trực tiếp, JPEG 2528×1696, 103,208 bytes; lưu tại `assets/agentic-engineering/fig-a-vibe-to-agentic-spectrum.jpg`
- Andrej Karpathy, "Agentic engineering", X post, 04/02/2026 — được Addy link trong bài; đã chắt lọc riêng tại `articles/andrej-karpathy/agentic-engineering.md`
- Simon Willison, "vibe engineering" — được Addy nhắc tới trong bài; chưa đọc trực tiếp
- Addy Osmani, "Beyond Vibe Coding" (O'Reilly) — sách của tác giả, được nhắc ở cuối bài; chưa đọc, nằm trong nhóm scope decision mở của đợt quét 01/12
