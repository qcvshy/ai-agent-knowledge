---
title: "microgpt"
author: "Andrej Karpathy"
source_url: "https://karpathy.github.io/2026/02/12/microgpt/"
date_read: 2026-12-03
topic: agent-skills
source: andrej-karpathy
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# microgpt

## 1. Tóm tắt

Bài viết của Karpathy (12/02/2026) giới thiệu **microgpt** — một file Python duy nhất, 200 dòng, không cần cài thêm gì, chứa toàn bộ thuật toán để train và chạy inference cho một GPT: dataset, tokenizer, autograd, kiến trúc kiểu GPT-2, optimizer Adam, vòng lặp training và vòng lặp inference. Chạy xong trong khoảng 1 phút trên MacBook của tác giả, loss giảm từ ~3,3 (mức đoán mò) xuống ~2,37, và sinh ra được những cái tên mới nghe hợp lý như "kamon", "karai", "vialan".

Luận điểm trung tâm: toàn bộ nội dung thuật toán của một GPT nằm gọn trong 200 dòng này — "Everything else is just efficiency." Mọi thứ khác (dữ liệu hàng nghìn tỉ token, GPU, batch lớn, post-training) chỉ là mở rộng cùng một vòng lặp cốt lõi: dự đoán token tiếp theo, tính loss, backprop, cập nhật tham số. Bài viết là đỉnh cao của chuỗi micrograd → makemore → nanoGPT mà tác giả theo đuổi cả thập kỷ: đơn giản hoá LLM tới mức tối thiểu không thể giản lược thêm. Tác giả còn in toàn bộ file thành tranh triptych 3 cột và bán trên art store của mình.

![Toàn bộ file microgpt.py in thành tranh 3 cột (triptych) trên nền tối](assets/microgpt/fig-a-microgpt-triptych.jpg)

## 2. Ý chính

**Bảy mảnh ghép, mỗi mảnh vài chục dòng.** Toàn bộ file gồm: dataset → tokenizer → autograd → parameters → architecture → training loop → inference. Không framework, không GPU, chỉ Python chuẩn (`os`, `math`, `random`).

**Dataset: 32.033 cái tên, mỗi tên là một document.** File `names.txt` lấy từ repo makemore của tác giả. Mục tiêu của model là học pattern thống kê trong dữ liệu rồi sinh ra document mới có cùng pattern. Từ góc nhìn của model như ChatGPT, một đoạn hội thoại cũng chỉ là một "document" lạ mắt: khởi tạo document bằng prompt của bạn, phần trả lời của model chính là phần nối tiếp document đó theo thống kê.

**Tokenizer: ký tự là token, vocab chỉ có 27.** Mỗi ký tự duy nhất trong dataset (26 chữ thường a–z) được gán một số nguyên theo thứ tự alphabet, cộng thêm một token đặc biệt `BOS` (Beginning of Sequence) làm dấu phân cách: tên "emma" trở thành `[BOS, e, m, m, a, BOS]`. Model học rằng `BOS` mở đầu một tên mới và `BOS` tiếp theo kết thúc nó. Tokenizer sản phẩm như tiktoken (dùng cho GPT-4) thì gộp cụm ký tự thành subword cho hiệu quả, nhưng về nguyên tắc vẫn là ánh xạ text ↔ số nguyên.

**Autograd: một class `Value`, và chỉ có chain rule.** Đây là phần nặng toán nhất, nên tác giả viết hẳn một class `Value` bọc một số thực (`.data`) kèm gradient (`.grad`), các node con (`_children`) và đạo hàm cục bộ (`_local_grads`). Mỗi phép toán (+, *, **, log, exp, relu...) là một "mảnh lego": tính forward và biết đạo hàm cục bộ của nó. `backward()` đi ngược đồ thị theo thứ tự topo và nhân các đạo hàm cục bộ dọc đường đi — đó là toàn bộ chain rule. Ví dụ kiểm chứng trong bài: `a = 2.0`, `b = 3.0`, `L = a*b + a = 8.0` thì `a.grad = 4.0` (qua cả hai đường: b + 1) và `b.grad = 2.0` — giống hệt kết quả `torch.tensor(...).backward()`, chỉ khác là trên scalar thay vì tensor. Lưu ý dấu `+=` trong backward: khi một giá trị được dùng ở nhiều chỗ, gradient từ các nhánh phải cộng dồn, không gán đè.

**Tham số: 4.192 số thực, và đó là toàn bộ "kiến thức" của model.** Cấu hình: `n_embd = 16`, `n_head = 4`, `n_layer = 1`, `block_size = 16`, `head_dim = 4`. Các ma trận được tổ chức trong `state_dict` theo tên kiểu PyTorch (`wte`, `wpe`, `lm_head`, `layer0.attn_wq/wk/wv/wo`, `mlp_fc1/fc2`), khởi tạo bằng Gaussian nhỏ (std 0,08) rồi dồn phẳng vào một list `params` cho optimizer duyệt. Tự đếm lại: embedding 27×16 + 16×16 + 27×16 = 1.120, mỗi layer 4 ma trận attention 16×16 (1.024) + MLP 64×16 và 16×64 (2.048) = 3.072, tổng 4.192 — khớp với output của script. GPT-2 có 1,6 tỉ tham số (theo bài viết), các LLM hiện đại có hàng trăm tỉ — cùng một kiến trúc, chỉ rộng và sâu hơn.

**Kiến trúc: một hàm `gpt()` không trạng thái, theo GPT-2 với ba điểm giản lược.** Hàm nhận `token_id`, `pos_id` và KV cache, trả về logits cho token tiếp theo. Ba điểm khác GPT-2: RMSNorm thay LayerNorm, không dùng bias, ReLU thay GeLU. Diễn biến từng bước: embedding của token + embedding của vị trí cộng lại (mô hình hiện đại thường bỏ position embedding, dùng RoPE); block attention: token hiện tại chiếu thành query/key/value ("query hỏi 'mình đang tìm gì?', key nói 'mình chứa gì?', value nói 'mình có gì nếu được chọn?'"), dot product query–key chia cho căn bậc hai của `head_dim`, softmax thành attention weight, rồi lấy trung bình có trọng số của các value; block MLP: chiếu lên gấp 4 lần chiều embedding, ReLU, chiếu về; residual connection cộng output trở lại input ở cả hai block để gradient chảy thẳng. Điểm nhấn: attention là nơi duy nhất một token được "nhìn" các token trước nó — attention là cơ chế giao tiếp giữa các token, MLP là nơi "suy nghĩ" cục bộ tại từng vị trí. KV cache cũng tồn tại trong lúc training (thường bị giấu trong phép attention vector hoá xử lý mọi vị trí cùng lúc); ở đây vì xử lý từng token một nên cache được xây tường minh — và khác với inference thông thường, các key/value trong cache là node `Value` sống trong đồ thị tính toán nên backprop đi xuyên qua chúng.

**Training loop: 5 bước lặp lại 1.000 lần.** (1) Lấy một document, bọc bằng `BOS` hai đầu. (2) Chạy forward từng token, xây KV cache dần. (3) Tính loss: tại mỗi vị trí, loss là negative log probability của token đúng tiếp theo (`-log p(target)`) — gọi là cross-entropy loss, đo "độ ngạc nhiên" của model; trung bình loss trên toàn document thành một số vô hướng. (4) `loss.backward()` tính gradient cho mọi tham số. (5) Adam cập nhật: giữ hai trung bình chạy `m` (mean của gradient — momentum) và `v` (mean của gradient bình phương — learning rate thích ứng từng tham số), hiệu chỉnh bias `m_hat`/`v_hat` vì khởi tạo bằng 0, learning rate giảm tuyến tính theo step. Thông số Adam: lr 0,01, beta1 0,85, beta2 0,99, eps 1e-8. Sau 1.000 step, loss giảm từ ~3,3 (đoán mò trên 27 token: -log(1/27) ≈ 3,3) xuống ~2,37 — còn xa mức 0 hoàn hảo, nhưng model rõ ràng đã học được pattern thống kê của tên.

**Inference: sample từ phân phối, temperature điều khiển "độ sáng tạo".** Đóng băng tham số, chạy forward lặp lại: lấy logits → chia cho temperature → softmax → sample một token theo xác suất → đưa token đó trở lại làm input, cho tới khi gặp `BOS` hoặc hết `block_size`. Temperature 0,5 trong bài làm phân phối sắc hơn nên output bảo thủ hơn; temperature tiến về 0 là greedy (luôn chọn token khả dĩ nhất), temperature cao thì đa dạng nhưng có thể kém mạch lạc. 20 tên mẫu sau training: kamon, ann, karai, jaire, vialan, karia, yeran, anna, areli, kaina, konna, keylen, liole, alerin, earan, lenne, kana, lara, alela, anton.

**Chạy thử: chỉ cần `python train.py`.** Không pip install, không dependency. Output mẫu: `num docs: 32033`, `vocab size: 27`, `num params: 4192`, rồi loss từng step. Tác giả gợi ý thử đổi dataset, train lâu hơn (`num_steps`) hoặc tăng kích thước model để thấy kết quả cải thiện — đó là các núm vặn y hệt ở quy mô lớn.

**Lộ trình học theo từng lớp (progression train0 → train5).** Tác giả làm một gist `build_microgpt.py` mà ở phần Revisions có thể xem từng phiên bản và diff giữa các bước: train0 là bảng đếm bigram (không neural net, không gradient); train1 thêm MLP + gradient tính tay + SGD; train2 thay bằng autograd (class `Value`); train3 thêm position embedding + single-head attention + rmsnorm + residual; train4 thêm multi-head attention + vòng lặp layer (đủ kiến trúc GPT); train5 thêm Adam — chính là `train.py`.

**Từ đồ chơi tới production: cùng thuật toán, khác scale.** Bài viết đối chiếu từng mục theo đúng thứ tự các section: data (32K tên → hàng nghìn tỉ token internet, dedup, lọc chất lượng, trộn domain); tokenizer (ký tự → BPE subword, vocab ~100K); autograd (scalar Python thuần → tensor trên GPU/TPU, PyTorch, kernel FlashAttention — toán giống hệt, chỉ xử lý song song hàng loạt scalar); architecture (4.192 params → hàng trăm tỉ, embedding 10.000+, 100+ layer, thêm RoPE, GQA, gated activation, MoE — nhưng lõi attention giao tiếp + MLP tính toán xen kẽ trên residual stream vẫn giữ nguyên); training (1 document/step → batch hàng triệu token, gradient accumulation, mixed precision bf16/fp8, nghìn GPU chạy hàng tháng); optimization (Adam + linear decay → cả một chuyên ngành: weight decay, warmup, scaling law kiểu Chinchilla, sai một chi tiết có thể đốt hàng triệu đô compute); post-training (pretrained model chỉ là "document completer" — SFT đổi document thành hội thoại có tuyển chọn, RL cho model tự sinh rồi chấm điểm; về mặt thuật toán vẫn là train trên document, chỉ khác là token giờ do chính model sinh ra); inference (batching, KV cache paging kiểu vLLM, speculative decoding, quantization int8/int4, chia model qua nhiều GPU — vẫn chỉ là dự đoán token tiếp theo, làm cho nhanh hơn). Kết luận của tác giả: "if you understand microgpt, you understand the algorithmic essence."

**FAQ: bốn câu trả lời ngắn đáng nhớ.** Model có "hiểu" gì không? Về mặt cơ học thì không có phép màu nào: model là một hàm toán học ánh xạ token thành phân phối xác suất của token tiếp theo; "hiểu" hay không là câu hỏi triết học, nhưng cơ chế thì nằm gọn trong 200 dòng. Vì sao nó hoạt động? Optimizer nhích từng tham số một chút mỗi step để loss giảm; sau nhiều step, tham số lắng xuống các giá trị phản ánh quy luật thống kê của dữ liệu (tên thường bắt đầu bằng phụ âm, "qu" hay đi cùng nhau, hiếm khi có ba phụ âm liên tiếp) — model không học rule tường minh, nó học một phân phối xác suất tình cờ phản ánh các rule đó. Liên quan gì tới ChatGPT? ChatGPT là chính vòng lặp này scale lên khổng lồ, cộng post-training để thành chatbot: system prompt, tin nhắn của bạn và câu trả lời đều chỉ là token trong một sequence. Hallucination là gì? Model sample từ phân phối xác suất, nó không có khái niệm đúng/sai, chỉ biết sequence nào nghe hợp lý về mặt thống kê — microgpt "ảo giác" ra tên "karia" cũng là hiện tượng y hệt ChatGPT tự tin nói một sự thật sai.

Nhận xét thêm: bài này là mảnh ghép nền tảng còn thiếu của kho: các note khác trong kho (AutoResearch, Skill Issue, Software 2.0) nói về cách *dùng* agent, còn microgpt cho biết *bên trong* cái model mà agent chạy là gì — và vì thế nó giải thích luôn ba hiện tượng mà người dùng agent gặp hàng ngày: hallucination (sample từ phân phối), temperature (chia logits trước softmax), và chi phí của context dài (KV cache tăng theo từng token). Nhận xét thêm: lộ trình train0 → train5 là cách học mà repo này vẫn thiếu — các note khác mô tả hệ thống đã xong, còn đây là hệ thống được xây lên từng lớp, mỗi lớp thêm đúng một khái niệm.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Chạy thử `train.py` một lần:** tải gist về, chạy `python train.py`, xem loss giảm từ ~3,3 xuống ~2,37 trong khoảng 1 phút và đọc 20 tên mẫu cuối cùng.
- [ ] **Bước 2 — Đọc theo lộ trình train0 → train5:** mở gist `build_microgpt.py`, xem từng Revision để thấy mỗi khái niệm (bigram → MLP → autograd → attention → Adam) được thêm vào ở đâu, thay vì đọc 200 dòng một lúc.
- [ ] **Bước 3 — Đổi dataset:** thay `names.txt` bằng tên thành phố, tên Pokémon, từ tiếng Anh hay thơ ngắn — model sẽ học sinh ra đúng loại đó, code còn lại không cần đổi.
- [ ] **Bước 4 — Vặn thử ba núm:** tăng `num_steps`, tăng `n_embd`/`n_layer`, hoặc hạ `temperature` xuống 0,2 để thấy output bảo thủ hơn — đây là các núm vặn y hệt ở quy mô lớn.
- [ ] **Bước 5 — Dùng để giải thích hiện tượng của agent:** khi agent "ảo giác", nhớ rằng nó đang sample từ phân phối xác suất chứ không tra cứu sự thật; khi output quá ngẫu nhiên, nhớ temperature đang chia logits trước softmax; khi context dài tốn kém, nhớ KV cache tăng theo từng token.
- [ ] **Bước 6 — Dùng loss curve làm ví dụ khi nói về training:** loss 3,3 là đoán mò hoàn toàn, 0 là dự đoán hoàn hảo — mọi model production cũng chỉ đang đi trên cùng thang đo này.
- [ ] **Bước 7 — Đối chiếu với hệ production:** lấy bảng "Real stuff" trong bài và tự hỏi, với mỗi mục, đội làm LLM đã phải trả giá gì để scale từ 4.192 tham số lên hàng trăm tỉ.

## 4. Giới hạn

- **Hình triptych là bản cũ hơn của code, không khớp với file hiện tại.** Ảnh đã đọc trực tiếp từng dòng (đối chiếu hai vùng phóng to) và có ít nhất 6 điểm khác với gist/blog hiện tại: `num_steps = 500` (hiện tại 1.000), learning rate decay dạng cosine `lr_t = learning_rate * 0.5 * (1 + math.cos(math.pi * step / num_steps))` (hiện tại linear decay), `beta1 = 0,9` và `beta2 = 0,95` (hiện tại 0,85 và 0,99), `std = 0,02` khi khởi tạo ma trận (hiện tại 0,08), `block_size = 8` (hiện tại 16), và `attn_wo`/`mlp_fc2` khởi tạo với `std=0` (hiện tại không truyền `std`). Số liệu loss 3,3 → 2,37 trong bài ứng với bản hiện tại (1.000 step), không phải bản trong ảnh. Đừng copy hyperparameter từ ảnh tranh.
- **Số dòng 243 → 200:** bài đăng X ngày 11/02/2026 ban đầu nói 243 dòng, sau đó tác giả sửa thành 200 dòng (theo hồ sơ quét ngày 01/12/2026; X không đọc trực tiếp được vì x.com bị chặn). File gist hiện tại đã đếm trực tiếp: 200 dòng (03/12/2026), khớp với bài blog.
- **Con số "GPT-2 có 1,6 tỉ tham số" là theo bài viết** (GPT-2 lớn nhất thường được ghi là 1,5 tỉ). Các con số về quy mô production (hàng trăm tỉ tham số, nghìn GPU chạy hàng tháng, embedding 10.000+, 100+ layer) là ước lượng của tác giả, không phải số đo.
- **Đây là mô hình đồ chơi:** 1 layer, 4.192 tham số, dataset 32.000 tên ngắn — đủ để hiểu thuật toán, không đủ để suy ra trực tiếp hành vi của model lớn (emergent behavior, khả năng suy luận, tuân thủ chỉ dẫn đều không xuất hiện ở quy mô này).
- **Video micrograd 2,5 giờ** được nhắc trong bài (phần autograd) nhưng không chắt lọc ở đây; bài viết không kèm slide hay notebook nào khác ngoài Colab.
- Hình triptych đã đọc trực tiếp và nhúng nguyên bản (JPEG 4.122×2.414, 1,6 MB). Vì ảnh là file nhị phân nên khi push cần upload qua giao diện web, giống các ảnh khác trong kho.

## 5. Nguồn

- Bài gốc: https://karpathy.github.io/2026/02/12/microgpt/ — đăng 12/02/2026. Đọc toàn văn ngày 03/12/2026 (878 dòng).
- Gist microgpt.py: https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95 — đếm trực tiếp 200 dòng (03/12/2026). Gist `build_microgpt.py` (lộ trình train0 → train5) được link trong bài.
- Cũng có tại: https://karpathy.ai/microgpt.html, Google Colab notebook (link trong bài), tranh triptych bán tại karpathy.art.
- Bài liên quan cùng tác giả trong kho: "AutoResearch" (nanochat — cùng mạch "hiểu bằng cách tự xây"), "Software 2.0" (nền tảng lý thuyết), "How I use LLMs" (dùng model trong thực tế).
