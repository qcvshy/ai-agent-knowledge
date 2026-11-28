---
title: "What Is An LLM?"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/what-is-an-llm"
date_read: 2026-11-28
topic: phan-doan-con-nguoi
source: matt-pocock
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# What Is An LLM?

## 1. Tóm tắt

Bài giới thiệu cơ bản về large language model (LLM) trên aihero.dev (17/03/2025), viết cho người bắt đầu làm AI Engineer — cố tình không đi sâu vào toán, chỉ đưa các khái niệm cần thiết để "đi xây tiếp". Luận điểm xuyên suốt: LLM về bản chất là một file tham số khổng lồ — kiến thức của cả internet được nén thành số — và mọi thứ model làm được đều bắt nguồn từ một cơ chế duy nhất: dự đoán token tiếp theo. Bài đi qua bốn khái niệm nền: parameter và pre-training, inference, sampling strategy, tokenization; rồi hai phase của training (pre-training cho kiến thức, post-training cho hành vi) và một đoạn ngắn về interpretability — việc "mổ" parameter để hiểu model đang nghĩ gì. Đây là note nền tảng nhất của Pocock trong kho: không phải kỹ thuật làm việc với agent, mà là mô hình tư duy về chính thứ mình đang làm việc cùng.

## 2. Ý chính

**1. LLM là một file nén khổng lồ chứa các parameter.** Một large language model, về bản chất, là một file nén lớn — tác giả ví như một file zip 1TB — chứa rất nhiều số, mã hoá dưới dạng float 16-bit. Các số này là **parameter** của model, và chúng là "bộ não" của model.

**2. Parameter là kết quả của pre-training: kiến thức được nén thành số.** Pre-training là quá trình lấy một lượng text khổng lồ và "nén" nó thành các parameter. Các parameter này thể hiện hiểu biết của model về thế giới, cho nó khả năng nhớ fact và ra quyết định. Số lượng parameter thể hiện kích thước của "bộ não": model càng lớn thường làm tốt hơn, nhưng chạy chậm hơn.

**3. Tradeoff kích thước — tốc độ là chủ đề xuyên suốt khi chọn model.** Ví dụ của tác giả: model 70B parameter chạy chậm hơn khoảng 10 lần so với model 7B parameter. Đây là tradeoff đầu tiên cần nhớ khi chọn LLM: não lớn hơn thì giỏi hơn nhưng chậm hơn.

**4. Inference: đưa text vào, nhận text ra — rẻ hơn pre-training rất nhiều.** Để model làm được việc hữu ích, cần chạy **inference**: gửi text cho model và nhận lại response, thông qua một **inference function** — phần mềm lấy parameter của model và chạy thuật toán để tìm từ tiếp theo. Inference rẻ hơn pre-training rất nhiều, có thể chạy trên laptop.

**5. Sampling strategy quyết định model chọn từ tiếp theo như thế nào.** Để tìm từ tiếp theo, model xem tất cả các token có thể chọn rồi pick một token theo **sampling strategy** do developer chọn. Bốn chiến lược phổ biến: **Greedy Sampling** (luôn chọn từ có khả năng cao nhất), **Top-K Sampling** (chọn trong top K từ khả dĩ nhất), **Top-P Sampling** (chọn trong các từ chiếm P% khối lượng xác suất), **Temperature Sampling** (đưa randomness vào để output đa dạng hơn). Thường thì người dùng không đổi được sampling strategy của model đang dùng, nhưng có thể chỉnh các biến như temperature để có kết quả khác nhau.

**6. Tokenization: text phải thành số trước khi vào model.** Khi gửi text cho model, text trước hết được **tokenize**: tách thành từng từ rồi chuyển thành số. Các số này là **input token**, được đưa vào inference engine. Mỗi model có tokenizer riêng của nó — Tiktokenizer là playground để khám phá các tokenizer khác nhau.

**7. Training tốn kém ở quy mô khó tưởng: ví dụ 10TB dữ liệu, 6.000 GPU, 12 ngày, khoảng $2M.** Để có được các parameter, phải train model — quá trình cực kỳ phức tạp, tốn nhiều thời gian, chuyên môn và tiền. Con số tham khảo của tác giả: lấy một chunk internet khoảng 10TB dữ liệu, dùng 6.000 GPU trong 12 ngày, chi phí khoảng $2M, và kết quả là một file ~140GB chứa toàn bộ parameter của model.

**8. Training có hai phase: pre-training cho kiến thức, post-training cho hành vi.** **Pre-training** cho model kiến thức bằng cách nén lượng lớn dữ liệu internet thành parameter. **Post-training** định hình tính cách và hành vi của model qua hướng dẫn và ví dụ cẩn thận. Không có post-training, model chỉ là một khối kiến thức trơ — nó không biết phải cư xử như một assistant hữu ích.

**9. Interpretability: có thể "mổ" parameter để hiểu model nghĩ gì — nhưng nghiên cứu còn rất sớm.** Có thể (dù rất khó) đào sâu vào parameter để xem parameter nào ứng với khái niệm thực nào. Anthropic phát hiện model có thể: chia sẻ khái niệm xuyên ngôn ngữ (gợi ý một dạng "ngôn ngữ tư duy" chung); lên kế hoạch trước khi viết (như lên kế hoạch gieo vần trong thơ); dùng nhiều pathway song song cho một task (như tính nhẩm); và đôi khi bịa ra reasoning nghe hợp lý thay vì thể hiện quá trình suy nghĩ thật. Hiểu cách model nghĩ giúp dự đoán hành vi của nó tốt hơn và có thể dẫn tới các hệ thống AI kiểm soát được, deterministic hơn trong tương lai — nhưng nghiên cứu này vẫn còn ở giai đoạn đầu.

Nhận xét thêm: điểm 5 (sampling/temperature) nối thẳng sang khung deterministic/non-deterministic trong note "Claude Code: Best practices for agentic coding" của Boris Cherny — temperature cao nghĩa là output ít deterministic hơn, nên khi cần kết quả ổn định, có thể kiểm chứng được (code, test, review), hãy hạ temperature và dùng greedy; khi cần đa dạng ý tưởng (brainstorm, nhiều phương án thiết kế), hãy tăng temperature. Đây cũng là lý do cùng một prompt có thể cho ra kết quả khác nhau giữa các lần chạy — không phải model "lỗi", mà là sampling đang làm đúng việc của nó.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Chọn model bằng tradeoff kích thước — tốc độ, không chỉ bằng độ giỏi (mục 2, 3):** khi một task không cần model lớn nhất, thử model nhỏ hơn trước — 7B chạy nhanh hơn 70B khoảng 10 lần; chỉ leo lên model lớn khi task thực sự cần.
- [ ] **Bước 2 — Hạ temperature khi cần kết quả ổn định, tăng khi cần đa dạng (mục 5):** code, test, refactor, review → temperature thấp (gần greedy) để output nhất quán và dễ kiểm chứng; brainstorm, nhiều phương án, viết sáng tạo → temperature cao hơn.
- [ ] **Bước 3 — Nhớ rằng cùng một prompt có thể cho kết quả khác nhau (mục 5):** đừng kết luận "model không làm được" chỉ sau một lần chạy; chạy lại vài lần hoặc hạ temperature trước khi đổi prompt hay đổi cách tiếp cận.
- [ ] **Bước 4 — Đếm token trước khi gửi context dài (mục 6):** mỗi model có tokenizer riêng nên cùng một đoạn text có số token khác nhau; dùng Tiktokenizer hoặc công cụ tương đương để ước lượng chi phí và kiểm tra xem prompt có vừa context window không.
- [ ] **Bước 5 — Phân biệt pre-training và post-training khi model "không biết cư xử" (mục 8):** nếu model trả lời đúng fact nhưng sai format, thiếu cấu trúc hoặc không làm theo hướng dẫn, vấn đề thường nằm ở phía post-training/hướng dẫn — sửa bằng prompt rõ ràng, ví dụ mẫu, hoặc system prompt, thay vì kết luận model không biết.
- [ ] **Bước 6 — Dùng mô hình "nén kiến thức thành số" để đoán giới hạn của model (mục 1, 2, 9):** model nhớ pattern từ dữ liệu training, không tra cứu fact — nên nó có thể tự tin nói sai (hallucination) và có thể bịa reasoning nghe hợp lý; với fact quan trọng, luôn kiểm chứng độc lập thay vì tin vì "model nói vậy".
- [ ] **Bước 7 — Đọc cùng note "How I use LLMs" của Karpathy để đi từ nền tảng sang thực hành (mục 9):** bài này cho mô hình tư duy về LLM; note Karpathy cho cách dùng LLM hằng ngày — hai bài bổ sung cho nhau, không thay thế nhau.

## 4. Giới hạn

- **Bài viết cố tình chỉ là giới thiệu cơ bản, không đi sâu.** Tác giả nói rõ ngay đầu bài: các tài liệu khác đi rất sâu vào cách LLM hoạt động, bài này thì không — chỉ đưa overview ngắn gọn các khái niệm phổ biến nhất để người đọc đi xây tiếp. Đừng trích bài này như nguồn chuyên sâu về transformer, attention hay cơ chế training.
- **Các con số là ví dụ tham khảo, không phải dữ kiện về một model cụ thể.** "File zip 1TB" là ẩn dụ, không phải kích thước file thật; ví dụ training (10TB dữ liệu, 6.000 GPU, 12 ngày, khoảng $2M, file ~140GB) được tác giả gọi là "a rough guide" — hai con số 1TB và 140GB mô tả hai thứ khác nhau (ẩn dụ vs ví dụ) nên đừng đối chiếu trực tiếp với nhau. Tỉ lệ "70B chạy chậm hơn 7B khoảng 10 lần" cũng là ước lượng của tác giả, phụ thuộc phần cứng và inference engine.
- **Ngày đăng 17/03/2025; tên model và chi phí đã cũ.** Bài không nêu tên model cụ thể nào, nhưng bối cảnh (mốc 7B/70B, chi phí training ví dụ) gắn với thời điểm đăng; đừng dùng các con số này để so sánh model hiện tại.
- **Phần sampling strategy tác giả không đi vào chi tiết.** Bài liệt kê bốn chiến lược nhưng nói rõ "beyond the scope of this article" — note này cũng chỉ ghi lại ở mức liệt kê, không giải thích sâu cơ chế từng chiến lược.
- **Phần interpretability là nghiên cứu giai đoạn đầu.** Các phát hiện của Anthropic (ngôn ngữ tư duy chung, lên kế hoạch trước, pathway song song, bịa reasoning) được tác giả giới thiệu như hướng nghiên cứu mới; khả năng dẫn tới "hệ thống AI deterministic hơn" là triển vọng, chưa phải thực tế.
- **Không có hình/diagram mang nội dung.** Toàn văn bài chỉ có text và một code block ví dụ parameter; không có diagram nào để đọc hay nhúng.
- **Trùng lặp với các note khác trong kho — và phần mới ở note này.** Đã có trong các note trước: Karpathy "How I use LLMs" (cách dùng LLM thực tế, token, context); Karpathy "The space of minds" (áp lực tối ưu, bản chất trí tuệ LLM); Boris "Why Coding Is Solved" (Opus 4 → 4.7, model giỏi lên theo thời gian). **Mới ở note này:** định nghĩa nền tảng gọn nhất trong kho về parameter/pre-training/inference/tokenization/sampling; bốn sampling strategy được liệt kê đầy đủ trong một chỗ; phân biệt pre-training vs post-training theo vai trò kiến thức vs hành vi; ví dụ chi phí training cụ thể (10TB, 6.000 GPU, 12 ngày, $2M); interpretability của Anthropic như một hướng mới.

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/what-is-an-llm — "What Is An LLM?", Matt Pocock, aihero.dev, đăng 17/03/2025. Đọc toàn văn ngày 28/11/2026; toàn văn đã làm sạch lưu tại `sources/what-is-an-llm-aihero-2025-03-17.txt` (5.831 byte, 75 dòng).
- Tài nguyên tác giả dẫn trong bài: "Intro To Large Language Models" by Andrej Karpathy (YouTube); "How I Use LLM's" by Andrej Karpathy (YouTube); "Tracing the thoughts of a large language model" by Anthropic (anthropic.com); "Golden Gate Claude" by Anthropic (anthropic.com).
- Bài liên quan cùng tác giả trong kho: "AI Skills with Matt Pocock" (Pragmatic Engineer 09/2026: strategic vs tactical programming, day shift/night shift, wayfinder), "Skills for Real Engineers" (repo mattpocock/skills: 27 skill, 4 failure mode), "An Introduction To Plan Mode" (09/01/2026: plan mode mà tác giả sau đó đã bỏ để chuyển sang grilling), "Getting Started With Ralph" (Ralph loop, agent chạy tự động dài hạn), "11 Tips For AI Coding With Ralph Wiggum" (aihero.dev 08/01/2026: 11 tips — đã chắt lọc, chưa push).
- Bài liên quan cùng chủ đề trong kho: "How I use LLMs" (Andrej Karpathy — cách dùng LLM hằng ngày, video 28/02/2025), "The space of minds" (Andrej Karpathy — áp lực tối ưu và không gian trí tuệ), "Software 2.0" (Andrej Karpathy — software viết bằng parameter), "Power to the people" (Andrej Karpathy — LLM đảo ngược khuếch tán công nghệ), "Claude Code: Best practices for agentic coding" (Boris Cherny — khung deterministic/non-deterministic, liên quan trực tiếp tới sampling/temperature ở mục 5).
