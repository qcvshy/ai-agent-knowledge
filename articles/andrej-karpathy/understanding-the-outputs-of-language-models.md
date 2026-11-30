---
title: "Understanding the Outputs of Language Models"
author: "Andrej Karpathy"
source_url: "https://x.com/karpathy/status/2105819303471976479"
date_read: 2026-11-30
topic: agent-skills
source: andrej-karpathy
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Understanding the Outputs of Language Models

## 1. Tóm tắt

Một post dài trên X (02/10/2026) của Andrej Karpathy, được lan truyền mạnh (57.061 likes, 82.985 bookmarks, hơn 8,2 triệu lượt xem tính đến 30/11/2026). Luận điểm: khi LLM ngày càng giỏi, chúng sẽ tự làm phần lớn công việc (legwork), và phần việc của con người sẽ dâng lên tầng abstraction cao hơn — oversight và understanding. Vấn đề mới không phải là bắt model tạo ra nhiều hơn, mà là hiểu được những gì nó tạo ra. Anh đưa ra một thang 4 nấc định dạng output, mỗi nấc "even better" hơn nấc trước: viết bằng ASD-STE100, diagram, trang web HTML, và video giải thích tùy chỉnh kiểu 3Blue1Brown — nấc mà anh bullish nhất. Kèm theo post là một hình tổng quan về ASD-STE100 (đã đọc toàn bộ nội dung và nhúng vào note). Đây là note thứ mười sáu trong 16 ứng viên mới — và là ứng viên Karpathy cuối cùng được chắt lọc; danh sách ứng viên mới đã hết.

## 2. Ý chính

**Luận điểm mở đầu: bottleneck đã chuyển từ tạo ra sang hiểu.** Câu đầu của post: "We'll be spending a lot more time trying to understand the outputs of language models." Model viết nhanh hơn con người đọc rất nhiều, nên điểm nghẽn không còn là tạo ra nội dung mà là hiểu nội dung đó. Đây là cùng một câu chuyện với các note khác trong kho về oversight — "Agentic engineering" (agent workflow thành default của professional kèm oversight và scrutiny) và "The bottleneck has moved" của Addy Osmani (từ viết code sang biết code đúng) — nhưng ở đây Karpathy chỉ ra đòn bẩy cụ thể: định dạng của output.

**Nấc 1 — Writing bằng ASD-STE100.** Cách anh đã thử và thấy hiệu quả: yêu cầu LLM giải thích bằng ASD-STE100, một controlled language specification ban đầu phát triển cho tài liệu bảo trì hàng không vũ trụ. LLM rất rành ngôn ngữ này, và nó đi kèm những ràng buộc nặng về phong cách viết sạch — kết quả anh thấy dễ đọc hơn hẳn. Vì spec khá stringent, đôi khi anh làm mềm đi: yêu cầu "80% of the way to ASD-STE100".

![Sheet tổng quan ASD-STE100: cấu trúc tài liệu (Part 1 Writing rules 9 sections, Part 2 Dictionary, khoảng 900 từ được duyệt), giải phẫu câu STE (câu gốc dài dòng viết lại thành câu thủ tục 13 từ, câu mô tả 12 từ, phân biệt WARNING và CAUTION), các dạng động từ được duyệt và không được duyệt, các mục từ điển mẫu (commence → START, ensure → MAKE SURE, replenish → FILL), các giới hạn (câu thủ tục tối đa 20 từ, câu mô tả tối đa 25 từ, đoạn tối đa 6 câu, cụm danh từ tối đa 3 từ) và lịch sử (1979 AECMA bắt đầu, 1986 guide đầu tiên, 2005 thành ASD-STE100)](assets/understanding-the-outputs-of-language-models/fig-a-asd-ste100-overview.png)

*Hình gốc đính kèm trong post trên X của tác giả (https://pbs.twimg.com/media/HTlaHqgbwAAS1lv.png, 3200×1600). Hình là một sheet tổng quan một trang về ASD-STE100 (nguồn ghi asd-ste100.org) gồm 6 panel (A–F): cấu trúc tài liệu, giải phẫu câu STE, các dạng động từ, các mục từ điển, các giới hạn về số từ/câu, và lịch sử của spec. File ảnh đã tải về `assets/understanding-the-outputs-of-language-models/fig-a-asd-ste100-overview.png` (482.803 byte) và nhúng ở trên; nội dung hình đã đọc trực tiếp toàn bộ ngày 30/11/2026. Chi tiết từng panel xem tài liệu nguồn biên soạn tại `sources/understanding-the-outputs-of-language-models-karpathy-2026-10-02-source-material.txt`.*

**Những gì hình ASD-STE100 cho thấy (và vì sao nó làm output dễ hiểu hơn).** ASD-STE100 khống chế cả từ vựng lẫn cú pháp: mỗi từ được duyệt chỉ có một từ loại và một nghĩa duy nhất (ví dụ "Close" chỉ là động từ, không bao giờ mang nghĩa tính từ "near"); từ không được duyệt phải thay bằng từ được duyệt (commence → START, ensure → MAKE SURE, prior to → BEFORE, replenish → FILL, utilize → USE, approximately → ABOUT). Câu thủ tục tối đa 20 từ, câu mô tả tối đa 25 từ, đoạn mô tả tối đa 6 câu, cụm danh từ tối đa 3 từ, tối đa 1 chỉ dẫn mỗi câu; dùng đúng một từ cho cùng một thứ mọi lúc, không bỏ các từ như "the", "a", "this", dùng chủ động trong thủ tục. Các dạng động từ được duyệt: mệnh lệnh, hiện tại đơn, quá khứ đơn, tương lai đơn, nguyên thể, quá khứ phân từ làm tính từ; không được duyệt: dạng tiếp diễn (-ing), hoàn thành, và bị động trong thủ tục. Ví dụ trong hình: câu "It is imperative that the operator ensures the hydraulic reservoir is replenished prior to commencing operation." viết lại thành "Make sure that the hydraulic reservoir is full before you start the operation." (13 từ). Lịch sử: AECMA bắt đầu làm controlled English năm 1979, guide đầu tiên năm 1986, thành ASD-STE100 năm 2005, hiện do ASD STEMG rà soát và tải miễn phí; lĩnh vực gốc là bảo trì máy bay, nay còn dùng trong quốc phòng, đường sắt, công nghiệp.

**Nấc 2 — Diagrams / images.** Thay vì viết, yêu cầu LLM tạo một diagram. Theo post, diagram "a lot easier to process, parse, and understand" hơn chữ viết. Nhận xét thêm: mắt người quét toàn cảnh diagram thay vì đọc tuyến tính từ đầu đến cuối, nên nắm cấu trúc nhanh hơn.

**Nấc 3 — Web pages.** Yêu cầu output "in HTML" để có một trang web đẹp, tương tác được. LLM ngày càng giỏi frontend và có thể tạo trải nghiệm đẹp, animation, v.v. Nhận xét thêm: đây là nấc duy nhất trong bốn nấc cho phép người đọc tự tay kiểm chứng bằng tương tác, thay vì chỉ đọc.

**Nấc 4 — Explainer videos (nấc anh bullish nhất).** Định dạng output mà anh bullish nhất là video giải thích hoàn toàn tùy chỉnh (fully custom / bespoke), tạo theo yêu cầu cho bất kỳ chủ đề nào. Ví dụ prompt anh đưa: "Create a 3b1b style video explainer on X. Use my ElevenLabs API key for audio narration" — cần API key cho phần narration, hoặc có thể nhờ LLM tìm alternative miễn phí chạy trên local compute. Nhận định của anh: "This is actually starting to work!"

**Tóm tắt của chính tác giả (2 ý).** (1) Khi LLM giỏi hơn, chúng sẽ tự làm ngày càng nhiều legwork, và phần lớn công việc của con người sẽ dâng lên tầng abstraction cao hơn: oversight và understanding. (2) May mắn là LLM cũng giúp được ngay tại đây: vì intelligence và code ngày càng dồi dào, bạn có thể yêu cầu những software artifact lớn, tùy chỉnh, dùng một lần rồi bỏ (discardable) — ví dụ web app hay video explainer — những thứ trước đây không bao giờ đáng công tạo ra. "Push the boundaries here and you'll be surprised."

Nhận xét thêm: thang 4 nấc này thực chất là thang đo "verification bandwidth" — mỗi nấc tăng tốc độ một con người kiểm tra được công việc của model, chứ không chỉ làm nó đẹp hơn. Nhận xét thêm: ý "discardable" là điểm nối với cả kho — artifact rẻ đến mức tạo rồi bỏ cũng đáng, giá trị nằm ở sự hiểu chứ không nằm ở artifact; cùng logic với note "LLM Knowledge Bases" (wiki biên dịch tăng dần, hỏi trên wiki đã biên dịch thay vì rediscover) và note "Agentic engineering" (leverage của agent chỉ có giá trị khi đi kèm oversight).

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Thử ASD-STE100 cho lần giải thích khó tiếp theo:** khi cần LLM giải thích một khái niệm khó, yêu cầu "Explain it in ASD-STE100, 80% of the way" rồi so sánh độ dễ đọc với bản giải thích thường; giữ cách nào đọc nhanh hơn.
- [ ] **Bước 2 — Đổi text dài thành diagram:** khi output dạng text quá dài hoặc khó nắm, đừng yêu cầu viết tiếp — yêu cầu model vẽ diagram cho cùng nội dung đó.
- [ ] **Bước 3 — Đổi báo cáo thành trang HTML:** khi cần xem xét một kết quả phức tạp (phân tích, so sánh, kế hoạch), yêu cầu output "in HTML" để có trang tương tác mở trực tiếp trên trình duyệt, thay vì đọc một khối markdown dài.
- [ ] **Bước 4 — Thử video explainer cho chủ đề cần hiểu sâu:** yêu cầu video kiểu 3Blue1Brown cho một chủ đề cụ thể, kèm ElevenLabs API key cho narration — hoặc nhờ model tìm alternative miễn phí chạy local nếu chưa có key.
- [ ] **Bước 5 — Áp dụng cho chính việc review agent:** thay vì đọc diff thô hay log dài, yêu cầu agent xuất tóm tắt dạng diagram hoặc HTML để kiểm tra nhanh hơn — đây chính là oversight mà post nói tới.
- [ ] **Bước 6 — Nhớ nguyên tắc "discardable":** các artifact này rẻ nên cứ tạo rồi bỏ, đừng tiếc công làm ra chúng; giá trị nằm ở sự hiểu, không nằm ở artifact — và đừng lưu trữ những artifact chỉ dùng một lần như thể chúng là tài liệu lâu dài.

## 4. Giới hạn

- Post gốc là một post đơn trên X (1.816 ký tự), không phải bài dài — thang 4 nấc chỉ được nêu ở mức gợi ý kèm ví dụ, không có benchmark hay so sánh đo lường nào giữa các nấc; thứ hạng các nấc là đánh giá chủ quan của tác giả.
- X (x.com) bị chặn nên không đọc trực tiếp post gốc. Toàn văn lấy nguyên văn qua fxtwitter API (khớp với đoạn trích nguyên văn trên blumify và ba bản viết lại chi tiết explainx/longbridge/zhichai). Ngày post xác minh bằng hai cách độc lập: status ID giải mã snowflake ra 02/10/2026 00:37 UTC và fxtwitter created_at khớp. Trang tổng hợp AATF (mục Social Media ngày 2026-10-02 và 2026-10-03) đã kiểm tra bằng tìm cụm mở đầu và "ASD-STE100" nhưng không thấy post này trong danh sách, nên toàn văn không lấy qua AATF như các note X trước.
- Hình đính kèm là sheet tổng quan ASD-STE100 (nguồn ghi asd-ste100.org); các chi tiết như "Issue 9" hay số trang của spec chỉ có ở nguồn thứ cấp (zhichai), không nằm trong post hay hình, nên không đưa vào note này — chỉ dùng những gì hình thể hiện (khoảng 900 từ được duyệt, các giới hạn số từ/câu, lịch sử 1979/1986/2005).
- Số lượt xem/likes/bookmarks thay đổi theo thời điểm đo (ghi theo thời điểm đọc 30/11/2026); con số "469K lượt xem trong vài giờ đầu" lấy từ explainx, chưa kiểm chứng độc lập.
- ASD-STE100 là spec cho tài liệu kỹ thuật bảo trì — cách làm mềm "80% of the way" là của chính tác giả, không phải chuẩn chính thức; với nội dung không kỹ thuật, các ràng buộc có thể quá chặt và làm mất sắc thái.
- Video explainer tùy chỉnh "starting to work" theo cảm nhận của tác giả (10/2026), không phải chuẩn đo được; chất lượng còn tùy tool và API key (ElevenLabs) — alternative miễn phí chạy local chưa được kiểm chứng trong note này.
- "3b1b" là 3Blue1Brown (kênh YouTube giải thích bằng animation) — post không giải thích, người đọc cần biết sẵn.

## 5. Nguồn

- Post gốc: https://x.com/karpathy/status/2105819303471976479 — "We'll be spending a lot more time trying to understand the outputs of language models", Andrej Karpathy, X, 02/10/2026 00:37 UTC. X bị chặn; toàn văn lấy nguyên văn qua fxtwitter API (https://api.fxtwitter.com/karpathy/status/2105819303471976479, đọc 30/11/2026). Tài liệu nguồn biên soạn lưu tại `sources/understanding-the-outputs-of-language-models-karpathy-2026-10-02-source-material.txt`.
- Hình đính kèm trong post: sheet tổng quan ASD-STE100 "Simplified Technical English: overview" (nguồn ghi asd-ste100.org, 3200×1600), đã đọc trực tiếp toàn bộ 6 panel và nhúng vào note.
- Đối chiếu: đoạn trích nguyên văn trên blumify.io (khớp từng chữ với fxtwitter); các bản viết lại chi tiết explainx.ai, longbridge.com, zhichai.net (thang 4 nấc và 2 ý tóm tắt khớp nhau ở mọi nguồn).
- Bài liên quan cùng tác giả trong kho: "Agentic engineering" (oversight là default của professional khi dùng agent), "LLM Knowledge Bases" (wiki biên dịch tăng dần thay RAG — cùng logic: comprehension artifact bền vững), "I've never felt this much behind as a programmer" (tầng abstraction lập trình được mới với 17 thành phần), "A few random notes from claude coding" (threshold of coherence tháng 12/2025).
