---
title: "17 Techniques For Improving Your LLM-Powered App"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/how-to-improve-your-llm-powered-app"
date_read: 2026-12-02
topic: loop-va-dieu-phoi
source: matt-pocock
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# 17 Techniques For Improving Your LLM-Powered App

## 1. Tóm tắt

Bài viết trên AI Hero của Matt Pocock (đăng 24/03/2025, cập nhật 20/05/2026) là một danh mục 17 kỹ thuật cải thiện hệ thống dùng LLM, xếp theo thứ tự từ đơn giản và rẻ nhất tới phức tạp và đắt nhất. Tiền đề của bài: khi đã rõ tiêu chí thành công, đã chọn model và đã có evals cơ bản thì việc cải thiện hệ thống chỉ còn hai việc — cải thiện **vòng feedback** (evals) và cải thiện **hiệu năng** của chính hệ thống. Bài này lo phần thứ hai.

Khung tư duy xuyên suốt bài là **Staircase Of Complexity Hell** (cầu thang địa ngục độ phức tạp): chỉnh prompt thì rẻ, train model từ đầu thì đắt tới mức kinh ngạc, và mọi kỹ thuật khác nằm giữa hai đầu đó. Quy tắc: **bắt đầu từ bậc trên cùng của cầu thang, chỉ đi xuống khi đã dùng hết các cách đơn giản hơn** — vì kỹ thuật đơn giản thường cho cải thiện lớn với ít công sức. Danh mục đi từ prompting (prompt đầu tiên, role-based prompting, XML tags, ràng buộc format, structured outputs, reasoning, multishot, temperature), qua tool calling, chaining, RAG và chunking, tới agentic loops, parallelization, evaluator-optimizer, routing và cuối cùng là fine-tuning. Bài kết bằng lời dặn: mỗi phát triển mới phải tự chứng minh chỗ đứng của nó — nó làm hệ thống đơn giản hơn hay phức tạp hơn, có giải quyết vấn đề thật không.

![Sơ đồ Staircase Of Complexity Hell: từ Zero-Shot rẻ nhất xuống Sampling đắt nhất](assets/17-techniques-for-improving-your-llm-powered-app/fig-a-staircase-of-complexity-hell.svg)

## 2. Ý chính

**Cải thiện hệ thống là một quá trình thực nghiệm.** Bài nhắc lại điều đã nói ở phần evals: cải thiện hệ AI là thử nghiệm — thử một thứ, xem có hiệu quả không, rồi lặp lại. Hai thứ cần cải thiện là vòng feedback (evals) và hiệu năng hệ thống; bài này chỉ bàn hiệu năng, và giả định bạn đã có evals để đo (xem Giới hạn).

**Cầu thang độ phức tạp: đi từ trên xuống, đừng nhảy bậc.** Sơ đồ cầu thang của bài xếp các kỹ thuật theo chi phí tăng dần: Zero-Shot → Few-Shot → Chain of Thought → Temperature → Workflows → Evaluators → Agentic Loops → LLM Routers → Fine-Tuning → Sampling (xem Giới hạn: sơ đồ này là bản rút gọn, không khớp một-một với danh mục 17 kỹ thuật — ví dụ "Sampling" ở bậc cuối không có mục riêng trong bài). Danh sách 17 kỹ thuật trong bài cũng xếp theo đúng thứ tự này: đơn giản trước, phức tạp sau.

**Nhóm prompting — 8 kỹ thuật đầu, rẻ nhất:**

1. **Your First Prompt (prompt đầu tiên).** Bắt đầu từ những điều cơ bản: rõ ràng, trực tiếp, cụ thể. Coi LLM như một nhân viên cực kỳ thông minh nhưng hoàn toàn mới — nó không biết gì về chuẩn mực, phong cách hay hướng dẫn của bạn.
2. **Role-Based Prompting.** Cho LLM đóng một vai (persona) để nó hành xử nhất quán bất kể input — đổi giọng điệu ("You are a friendly support engineer"), đổi accent, hay đặt chủ đề thảo luận. Cực kỳ phổ biến, cực kỳ rẻ, thường đặt trong system prompt.
3. **XML Tags.** Dùng thẻ XML làm dấu phân cách khi truyền nhiều mảnh thông tin trong một prompt (ví dụ khối `<documents>` chứa nhiều `<document>`), và cũng để yêu cầu LLM trả về nhiều output khác nhau theo đúng cấu trúc thẻ (`<summary>`, `<critique>`, `<recommended_changes>`). Kỹ thuật này do Anthropic phổ biến hóa, nhưng hầu hết model đều hỗ trợ.
4. **Constraining The LLM's Response Format.** Khi cần ràng buộc chặt output (JSON, một từ duy nhất), dùng structured outputs hoặc chỉ dẫn format trong system prompt. Bài lưu ý: các phiên bản Claude cũ hỗ trợ "prefilling" (điền trước message của assistant) để lái format, nhưng từ Claude 4.6 prefill trả lỗi 400 — hai cách hiện đại tốt hơn prefill.
5. **Structured Outputs.** Cho LLM trả dữ liệu có cấu trúc (JSON) theo đúng schema, thay vì text tự do. Hầu hết provider đều hỗ trợ; bài dùng ví dụ `generateObject` / `streamObject` của Vercel AI SDK với schema Zod.
6. **Reasoning (chain-of-thought).** Khi task cần suy luận nhiều bước (code, toán), bảo LLM suy luận từng bước trước khi trả lời. Ba cấp độ từ đơn giản tới phức tạp: Basic CoT ("Think step-by-step"), Guided CoT (liệt kê các bước suy nghĩ cụ thể), Structured CoT (tách suy luận và đáp án bằng thẻ `<thinking>` / `<answer>`). Đánh đổi tốc độ lấy chất lượng — chatbot cần nhanh thì cân nhắc, code reviewer thì có thời gian.
7. **Multishot Prompting.** Cho nhiều ví dụ input/output để LLM nắm pattern, thay vì chỉ mô tả. Có thể đạt kết quả tương tự fine-tuning mà không tốn chi phí train model — không cần dữ liệu huấn luyện hay compute. Khác zero-shot (chỉ mô tả, không ví dụ).
8. **Temperature.** Chỉnh độ ngẫu nhiên của output: 0,0–0,3 cho code và dữ kiện chính xác, 0,4–0,7 cho chat và viết thông thường, 0,8–1,2 cho brainstorm và ý tưởng mới. Nhiệt độ càng cao, output càng thú vị nhưng càng dễ hallucination — bắt đầu từ mức thấp rồi tăng dần khi cần.

**Nhóm dữ liệu và công cụ — 4 kỹ thuật tiếp theo:**

9. **Tool Calling.** LLM chỉ sinh text, không tác động được vào thế giới bên ngoài — tool calling là cầu nối: LLM mô tả việc muốn làm, hệ thống thực thi tool tương ứng (gọi API, truy vấn database, thao tác file). Đây là khối xây dựng nền tảng của mọi ứng dụng AI có khả năng hành động.
10. **LLM Call Chaining.** Một prompt duy nhất làm nhiều việc chuyên biệt cùng lúc thường cho kết quả kém. Chia task thành nhiều bước nối tiếp, mỗi prompt chuyên một việc, output của bước trước làm input bước sau — ví dụ phân tích code rồi mới sinh bản sửa, đọc cấu trúc tài liệu rồi mới tóm tắt.

![Sơ đồ Workflows: ba bước nối tiếp, output bước trước làm input bước sau](assets/17-techniques-for-improving-your-llm-powered-app/fig-b-workflows.svg)

11. **RAG (Retrieval Augmented Generation).** Khi LLM bịa dữ kiện vì không có thông tin cần thiết, cho nó truy cập dữ liệu thật: web search cho thông tin công khai, database và tài liệu nội bộ cho thông tin riêng của công ty. Nhưng bài cảnh báo rõ: **RAG không nên là lựa chọn đầu tiên** — nó thêm đáng kể độ phức tạp (quản lý nguồn dữ liệu, retrieval, giữ context window trong giới hạn).

![Sơ đồ RAG: dữ liệu từ database được đưa vào ngữ cảnh của LLM](assets/17-techniques-for-improving-your-llm-powered-app/fig-c-rag.svg)

12. **Chunking.** Thông tin cần retrieve thường quá lớn cho context window, nên phải cắt nhỏ thành chunk vừa có ý nghĩa ngữ nghĩa vừa đủ nhỏ. Các cách cắt: theo token, theo ký tự, theo câu, theo đoạn, theo ranh giới ngữ nghĩa (dùng embeddings), theo cấu trúc tài liệu. Sau khi chunk, tìm chunk liên quan bằng BM25 (khớp từ chính xác, tốt cho thuật ngữ và mã lỗi), embeddings (tìm tương đồng ngữ nghĩa), hybrid search (kết hợp cả hai), hoặc LLM reranking (dùng một LLM khác đọc và xếp hạng chunk).

**Nhóm điều phối — 5 kỹ thuật cuối, phức tạp nhất:**

13. **Agentic Loops.** Chaining dùng bước và điểm dừng định trước nên quá cứng cho task mở — số bước không đoán trước được. Agentic loop giao quyền kiểm soát cho LLM: tự lên kế hoạch, thực thi, thích ứng theo feedback từ môi trường và tự quyết khi nào dừng. Mạnh hơn chaining cho task phức tạp, nhưng chậm hơn vì mỗi bước đều tốn một lượt quyết định của LLM.

![Sơ đồ Agentic Loop: LLM tương tác với API, sinh nội dung và lặp lại cho tới khi dừng](assets/17-techniques-for-improving-your-llm-powered-app/fig-d-agentic-loop.svg)

14. **Parallelizing LLM Calls.** Chỉ có hai cách làm hệ thống nhanh hơn: làm ít việc đi, hoặc làm nhiều việc cùng lúc. Khi các task độc lập (phân tích nhiều tài liệu, sinh nhiều biến thể, xử lý nhiều query), chạy song song giảm mạnh tổng thời gian — ví dụ của bài: xử lý tuần tự 10 tài liệu mất 10 giây, song song chỉ còn 2–3 giây. Không parallelize được khi bước sau phụ thuộc output bước trước hoặc khi thứ tự là bắt buộc.
15. **Evaluator-Optimizer.** Một LLM sinh response, một LLM khác đánh giá theo tiêu chí cụ thể và đưa feedback để cải thiện — lặp thành vòng tự cải thiện. Hợp khi có tiêu chí đánh giá rõ ràng và khi feedback của LLM tương đương chất lượng feedback của con người. Ví dụ: dịch văn học (evaluator bắt được sắc thái mà bản dịch đầu bỏ sót), tìm kiếm phức tạp nhiều vòng (evaluator quyết định có cần tìm thêm không).
16. **LLM Routers.** Dùng một LLM làm bộ điều phối: phân tích query rồi chuyển cho handler chuyên biệt phù hợp nhất. Lợi ích kép: mỗi handler chuyên sâu nên chính xác hơn, và nó giải quyết giới hạn số tool của model (thường tối đa ~30 tool) — mỗi handler chỉ cần tập con tool của nó, nên tổng số tool của hệ thống là không giới hạn. Cái giá: thêm một bước tuần tự (phân tích query trước) nên tăng latency.
17. **Fine-Tuning.** Khi các kỹ thuật đơn giản đã không đủ, train thêm một model có sẵn trên dữ liệu riêng: bắt đầu từ tập ví dụ nhỏ nhưng chất lượng cao thể hiện đúng output muốn có (giọng thương hiệu, thuật ngữ chuyên ngành, format nhất quán). Một model nhỏ fine-tune tốt thường vượt model lớn đắt tiền trên đúng task đó. Về chi phí, fine-tuning nằm giữa pre-training và prompt engineering — rẻ hơn train từ đầu cả một bậc, nhưng mỗi lần chạy vẫn tốn tiền, và có rủi ro overfit vào một phiên bản model khiến việc chuyển sang model mới khó hơn. Thời điểm đúng để fine-tune: khi hệ thống đã chạy tốt bằng kỹ thuật đơn giản, đã có dữ liệu thực tế và đã xác định được điểm cụ thể cần cải thiện.

**Kết bài — "The Next Big Thing".** Lĩnh vực AI engineering thay đổi chóng mặt, mỗi tuần đều có model, kỹ thuật và công cụ mới hứa hẹn cách mạng hóa mọi thứ. Bài dặn: không cần đuổi theo tất cả — mỗi phát triển mới phải tự chứng minh chỗ đứng: nó làm mọi thứ đơn giản hơn hay phức tạp hơn, có giải quyết vấn đề thật không? Cái có giá trị nhất là thứ giảm chi phí, cải thiện hiệu năng, hoặc làm hệ thống dễ bảo trì hơn. Và luôn test kỹ thuật mới bằng chính evals của mình.

Nhận xét thêm: quy tắc "đi từ trên cầu thang xuống" ở đây là cùng một bản năng với flow grill → spec → implement trong note "Skills for Real Engineers" — đừng nhảy vào thứ phức tạp khi thứ đơn giản chưa thử hết. Nhận xét thêm: cảnh báo "RAG không nên là lựa chọn đầu tiên" đáng để ý vì nó đi ngược thói quen mặc định của nhiều team — RAG thường là thứ người ta gắn vào đầu tiên khi LLM thiếu dữ kiện, trong khi bài xếp nó ở bậc 11/17, sau cả multishot và temperature.

## 3. Áp dụng thế nào

- [ ] **Bước 0 — Có evals trước đã:** bài giả định bạn đã rõ tiêu chí thành công và có evals cơ bản (phần evals nằm ở bài đồng hành của cùng series). Không có evals thì không đo được kỹ thuật mới có cải thiện thật hay không — đừng bắt đầu từ danh mục này.
- [ ] **Bước 1 — Đi theo thứ tự cầu thang:** liệt kê 17 kỹ thuật theo thứ tự bài viết, thử từ trên xuống. Mỗi bậc chỉ chuyển xuống bậc dưới khi đã dùng hết các cách đơn giản hơn và evals cho thấy vẫn chưa đủ.
- [ ] **Bước 2 — Nhóm prompting trước (1–8):** viết prompt rõ ràng, cụ thể; đặt persona trong system prompt; dùng XML tags để tách các phần input và cấu trúc output; ràng buộc format bằng structured outputs thay vì prefill; thử CoT có hướng dẫn cho task suy luận nhiều bước; cho ví dụ multishot trước khi nghĩ tới fine-tuning; chỉnh temperature theo độ chính xác cần có.
- [ ] **Bước 3 — Chỉ thêm dữ liệu và công cụ khi prompting đã hết cỡ (9–12):** gắn tool calling khi LLM cần tác động ra ngoài; tách task phức tạp thành chuỗi các bước chuyên biệt; chỉ dùng RAG khi LLM thực sự thiếu dữ kiện — và khi dùng thì đầu tư vào chunking + retrieval (thử hybrid BM25 + embeddings trước khi dùng LLM reranking đắt tiền).
- [ ] **Bước 4 — Điều phối khi hệ thống đã chạy (13–17):** dùng agentic loop cho task mở mà chaining cứng không xử lý được; song song hóa mọi task độc lập; gắn evaluator-optimizer khi có tiêu chí rõ và feedback LLM đủ tốt; dùng router khi số tool vượt giới hạn của một model; fine-tune chỉ khi đã có hệ thống chạy tốt, dữ liệu thực tế và điểm yếu cụ thể cần cải thiện.
- [ ] **Bước 5 — Mỗi kỹ thuật mới đều phải qua evals:** test kỹ thuật mới trên chính use case và tiêu chí thành công của mình, thay vì tin theo lời hứa của tác giả hay của vendor.

## 4. Giới hạn

- Sơ đồ cầu thang và danh mục 17 kỹ thuật không khớp một-một: sơ đồ chỉ có 10 bậc (Zero-Shot, Few-Shot, Chain of Thought, Temperature, Workflows, Evaluators, Agentic Loops, LLM Routers, Fine-Tuning, Sampling) và đặt "Sampling" ở bậc cuối đắt nhất, nhưng bài không có mục nào về sampling; sơ đồ cũng bỏ qua RAG, chunking, structured outputs, XML tags, role prompting, tool calling và parallelization. Sơ đồ là bản rút gọn để minh họa thứ tự chi phí, không phải bản đồ đầy đủ của 17 kỹ thuật.
- Kỹ thuật 6 có tiêu đề trong bài là "Reasoning" (nội dung là chain-of-thought) — note giữ đúng tên mục của bài gốc.
- Một số khẳng định gắn với thời điểm bài cập nhật (20/05/2026): prefill trên Claude 4.6 trả lỗi 400; giới hạn "thường tối đa ~30 tool" của model; các khoảng temperature là gợi ý của tác giả, không phải chuẩn đo được; ví dụ "10 tài liệu tuần tự 10 giây, song song 2–3 giây" là minh họa, không phải số đo thực tế.
- Chính bài viết ghi hai UPDATE: OpenAI đã gỡ hướng dẫn dùng inner-monologue và tài liệu về intent classification — các link đó trong bài đã chết, đừng trông chờ vào chúng.
- Bài giả định bạn đã đọc bài đồng hành về evals ("We've already looked at how to improve your evals") — note này không bao gồm nội dung evals; muốn áp dụng đúng thì cần đọc thêm bài đó.
- Bài đăng gốc 24/03/2025, cập nhật 20/05/2026; tên model, tính năng (Vercel AI SDK `generateObject`, Claude 4.6) và link tài liệu gắn với trạng thái tháng 05/2026, có thể đã đổi.
- 4 hình trong bài là bản light-theme của file SVG gốc (bản dark-theme cũng tồn tại trên trang gốc); ba sơ đồ Workflows, RAG và Agentic Loop là minh họa tối giản (gần như không có chữ — chỉ có nhãn "DB", "API's" và dấu X kết thúc), nên nội dung của chúng đã được mô tả đầy đủ trong note.
- Các link tài nguyên ngoài (docs Anthropic, OpenAI, Vercel, Pinecone, paper về chunking) được liệt kê trong bài nhưng không được kiểm chứng từng link trong note này.

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/how-to-improve-your-llm-powered-app — đăng 24/03/2025, cập nhật 20/05/2026. Đọc toàn văn ngày 02/12/2026 (551 dòng, gồm text, code block và danh sách tài nguyên; tiêu đề các mục đã đối chiếu với HTML gốc vì bản fetch text làm mất một số heading).
- 4 hình trong bài đã đọc trực tiếp nội dung (file SVG gốc từ CDN của tác giả, bản light-theme) và nhúng vào note: (a) sơ đồ Staircase Of Complexity Hell, (b) sơ đồ Workflows/chaining, (c) sơ đồ RAG, (d) sơ đồ Agentic Loop. Ảnh chân dung tác giả trong bài là ảnh trang trí, không nhúng.
- Bài liên quan cùng tác giả trong kho: "An Introduction To Plan Mode" (thống nhất với agent trước khi viết code — cùng tinh thần "đơn giản trước, phức tạp sau"), "Skills for Real Engineers" (flow grill → spec → tickets → implement → code-review → retro — cùng nguyên tắc thử cách đơn giản trước khi leo cầu thang phức tạp), "A Complete Guide To AGENTS.md" (instruction budget — cùng ý giữ hệ thống gọn nhẹ).
