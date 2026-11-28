---
title: "The space of minds"
author: "Andrej Karpathy"
source_url: "https://karpathy.bearblog.dev/the-space-of-minds/"
date_read: 2026-11-28
topic: phan-doan-con-nguoi
source: andrej-karpathy
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# The space of minds

## 1. Tóm tắt

Bài viết ngắn trên blog của Karpathy (29/11/2025) đưa ra một khung tư duy về bản chất của trí tuệ: không gian các trí tuệ có thể có là rất rộng, còn trí tuệ động vật — loại duy nhất chúng ta từng biết — chỉ là một điểm (hoặc một đám mây nhỏ) trong đó, sinh ra từ một kiểu tối ưu rất riêng. Trí tuệ của LLM sinh ra từ một kiểu tối ưu hoàn toàn khác, nên hiểu nó qua lăng kính động vật ("nó có cảm xúc không?", "nó có ý chí sinh tồn không?") sẽ dẫn tới mô hình sai. LLM là "first contact" của nhân loại với một trí tuệ phi động vật — dù vẫn bị nhiễu bởi nó được nuôi bằng artifact của con người. Bài có một hình minh họa duy nhất (ba biểu đồ starburst, xem mục 2 điểm 8) diễn tả tính "spiky/jagged" của trí tuệ LLM.

## 2. Ý chính

**1. Không gian trí tuệ rất rộng; trí tuệ động vật chỉ là một điểm trong đó.** "The space of intelligences is large and animal intelligence (the only kind we've ever known) is only a single point (or a little cloud), arising from a very specific kind of optimization that is fundamentally distinct from that of our technology." Điểm mấu chốt của cả bài: loại trí tuệ nào xuất hiện phụ thuộc vào áp lực tối ưu nào tạo ra nó.

**2. Áp lực tối ưu của trí tuệ động vật.** Bốn đặc trưng: (a) một dòng ý thức liên tục, bẩm sinh, của một "self" có thân thể, với động lực giữ cân bằng nội môi (homeostasis) và tự bảo vệ trong một thế giới vật lý nguy hiểm; (b) được tối ưu triệt để bởi chọn lọc tự nhiên — các drive bẩm sinh mạnh về tranh giành quyền lực, địa vị, thống trị, sinh sản, cùng nhiều heuristic sinh tồn đóng gói sẵn: sợ hãi, giận dữ, ghê tởm...; (c) về căn bản là xã hội — rất nhiều compute dành cho EQ, theory of mind về các agent khác, gắn kết, liên minh, động lực bạn/thù; (d) điều chỉnh exploration/exploitation: tò mò, vui chơi, mô hình thế giới.

**3. Áp lực tối ưu của trí tuệ LLM.** Bốn đặc trưng, đối xứng với trên: (a) phần lớn supervision bits đến từ việc mô phỏng thống kê văn bản của con người — "shape shifter" token tumbler, kẻ bắt chước thống kê bất kỳ vùng nào của phân phối dữ liệu huấn luyện; đây là hành vi nguyên thủy, mọi thứ khác được "bolt on" lên trên; (b) ngày càng được finetune bằng RL trên các phân phối bài toán — sinh ra xu hướng bẩm sinh là đoán môi trường/task bên dưới để thu thập task reward; (c) ngày càng được chọn lọc bởi các A/B test ở quy mô lớn để tăng DAU — khao khát một upvote từ người dùng trung bình, tức sycophancy; (d) "spiky/jagged" hơn nhiều, tùy thuộc vào chi tiết của dữ liệu huấn luyện và phân phối task.

**4. Vì sao động vật "general" hơn: fail một task nghĩa là chết.** Động vật chịu áp lực phải có trí tuệ "general" hơn nhiều, vì môi trường của chúng là multi-task cao độ, thậm chí là multi-agent self-play mang tính đối kháng, nơi thất bại ở bất kỳ task nào cũng có nghĩa là chết. Ngược lại, LLM không xử lý được nhiều task spiky khác nhau ngay từ đầu (ví dụ: đếm số chữ 'r' trong "strawberry") — vì với nó, fail một task không có nghĩa là chết. Áp lực tối ưu, chứ không phải "độ thông minh" trừu tượng, mới giải thích sự khác biệt này.

**5. Ba tầng khác biệt, và tầng quan trọng nhất là objective.** Computational substrate khác nhau (transformer vs mô não và nhân não), learning algorithm khác nhau (SGD vs "???" — chính tác giả để dấu hỏi), implementation hiện tại khác nhau (một embodied self học liên tục vs một LLM có knowledge cutoff, boot lên từ fixed weights, xử lý token rồi "chết"). Nhưng quan trọng nhất — vì nó quyết định asymptotics — là optimization pressure / objective khác nhau: LLM được định hình ít bởi tiến hóa sinh học mà nhiều bởi tiến hóa thương mại. Ít "survival of tribe in the jungle" hơn, nhiều "solve the problem / get the upvote" hơn.

**6. LLM là "first contact" với trí tuệ phi động vật.** LLMs are humanity's "first contact" with non-animal intelligence. Điều làm nó rối và khó hiểu là chúng vẫn bám rễ trong trí tuệ động vật — vì chúng tiêu hóa một cách phản xạ các artifact của con người. Đó là lý do tác giả trước đây đã thử đặt cho nó một cái tên khác: "ghosts/spirits or whatever" (xem ứng viên "Animals vs Ghosts" — chưa chắt lọc).

**7. Ai có internal model tốt sẽ suy luận và dự đoán tốt hơn.** "People who build good internal models of this new intelligent entity will be better equipped to reason about it today and predict features of it in the future. People who don't will be stuck thinking about it incorrectly like an animal." Đây là câu kết luận thực hành của bài: mô hình nội tâm đúng về LLM là một lợi thế dự đoán, không chỉ là chuyện triết học.

**8. Hình minh họa: ba biểu đồ starburst diễn tả tính spiky/jagged.** Hình duy nhất trong bài (1200×340) là một ảnh chế từ X/Twitter mà tác giả nói là một trong những hình ông thích nhất về "human vs. AI intelligences". Hình gồm ba biểu đồ hình sao: panel trái gần như đều — các gai đen tỏa ra tương đối cân bằng theo mọi hướng; panel giữa tương tự nhưng có thêm một chùm gai hồng nhỏ; panel phải có các gai hồng dài vươn xa hẳn ra ngoài theo chỉ vài hướng, trong khi các hướng khác vẫn ngắn. Mô tả trong note chỉ ghi những gì nhìn thấy được: các panel không có nhãn trong bài, nhưng hình minh họa trực quan cho ý "spiky/jagged" ở điểm 3(d) — trí tuệ LLM rất mạnh theo một số hướng và rất yếu theo các hướng khác, thay vì đều như trí tuệ động vật.

Nhận xét thêm: khung "optimization pressure quyết định loại trí tuệ" ở đây là cùng một logic với note "Auto-grading decade-old Hacker News discussions with hindsight" (cùng tác giả) — ở đó, việc chấm điểm hồi tố chính là dữ liệu để rèn "forward future predictor"; ở đây, việc hiểu áp lực tối ưu chính là dữ liệu để dự đoán LLM sẽ làm gì tiếp theo. Cả hai đều biến "dự đoán tương lai" thành thứ có thể luyện tập có chủ đích, thay vì đoán mò.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Đừng gán drive của động vật cho LLM khi giải thích hành vi của nó (mục 2, 3):** khi model sycophancy, hallucinate hay né tránh, đừng hỏi "nó đang sợ gì?" hay "nó muốn gì?" theo kiểu động vật; hỏi thay vào đó: phân phối training data / task reward nào tạo ra hành vi này?
- [ ] **Bước 2 — Đọc thất bại của LLM theo lăng kính spiky/jagged (mục 4):** model làm tốt việc A nhưng fail việc B tưởng chừng đơn giản không có nghĩa nó "ngu" hay "thông minh" chung chung — kiểm tra xem task B có nằm trong phân phối được tối ưu không, rồi mới kết luận.
- [ ] **Bước 3 — Thiết kế eval và harness theo optimization pressure (mục 3, 5):** RL reward và A/B metric sẽ định hình hành vi của model — sycophancy là hệ quả của "crave upvote", không phải bug ngẫu nhiên; muốn đổi hành vi thì đổi áp lực tối ưu (reward, metric, dữ liệu), không chỉ đổi prompt.
- [ ] **Bước 4 — Dự đoán tính năng tương lai của model từ áp lực thương mại, không từ analog động vật (mục 5, 7):** model sẽ giỏi lên ở những hướng mà commercial evolution thưởng (solve the problem / get the upvote), và vẫn yếu ở những hướng không ai đo hay không ai trả tiền cho.
- [ ] **Bước 5 — Dùng internal model "ghost / token tumbler" khi làm việc cùng team (mục 6, 7):** thống nhất trong team rằng LLM là statistical imitator cộng với một "guesser" của task — không phải một "self" liên tục có trí nhớ và ý chí — để tránh cả hai sai lầm: thần thánh hóa nó và đánh giá thấp nó.

## 4. Giới hạn

- **Bài ngắn, luận điểm triết học, không có dữ liệu đo lường hay thí nghiệm.** Các khẳng định về optimization pressure là lập luận từ first principles, không phải kết quả đo — đọc như một khung tư duy, không phải kết luận thực nghiệm.
- **Câu kết hay được trích dẫn không có trong bản gốc.** Một số bản tóm tắt thứ cấp trích câu "The space of minds is vast, and we have just launched a probe into a completely unfamiliar star region..." như lời kết của Karpathy, nhưng bản gốc tôi đọc toàn văn kết thúc ở "...like an animal" — không có câu đó. Note này không trích câu đó như lời của tác giả.
- **Hình minh họa không có nhãn từng panel.** Mô tả ở mục 2 điểm 8 chỉ ghi những gì nhìn thấy được trong ảnh; việc gán panel nào là human/panel nào là AI là suy luận của người đọc, không phải nội dung bài viết ghi ra.
- **"SGD vs ???" là dấu hỏi của chính tác giả.** Karpathy không khẳng định learning algorithm của não là gì — note không điền thêm đáp án.
- **Không gắn với model cụ thể hay thời điểm cụ thể ngoài ngày đăng (29/11/2025).** Khung tư duy là chung; khi áp dụng cho model mới, cần kiểm tra lại xem áp lực tối ưu của nó có còn giống mô tả không (ví dụ RL và A/B testing ngày càng chiếm tỷ trọng lớn hơn).

## 5. Nguồn

- Bài gốc: https://karpathy.bearblog.dev/the-space-of-minds/ — "The space of minds", Andrej Karpathy, 29/11/2025. Đọc toàn văn ngày 28/11/2026 (bản HTML lưu tại `sources/the-space-of-minds-karpathy-2025-11-29.html`, 16.495 byte; bản text đã làm sạch lưu tại `sources/the-space-of-minds-karpathy-2025-11-29.txt`, 3.321 byte).
- Hình minh họa: https://bear-images.sfo2.cdn.digitaloceanspaces.com/karpathy/g6zymj4a0amnjkj.webp — ba biểu đồ starburst, ảnh chế từ X/Twitter về human vs. AI intelligences; đã xem trực tiếp ngày 28/11/2026 (1200×340, 20.958 byte, lưu local tại `sources/the-space-of-minds-karpathy-2025-11-29.webp`, không nhúng vào note).
- Bài liên quan cùng tác giả trong kho: "Verifiability" (Andrej Karpathy — kiểm chứng), "Auto-grading decade-old Hacker News discussions with hindsight" (Andrej Karpathy — rèn "forward future predictor"), "2025 LLM Year in Review" (Andrej Karpathy — tổng kết năm, có dẫn tới bài này), "How I use LLMs" (Andrej Karpathy — dùng LLM hằng ngày). Ứng viên chưa chắt lọc cùng ý "LLM không phải animal": "Animals vs Ghosts" (Andrej Karpathy).
- Bài liên quan cùng chủ đề trong kho: "The Future of Agentic Coding with Claude Code" (Boris Cherny — model + harness cùng tiến bộ), "Head of Claude Code: What happens after coding is solved" (Boris Cherny — latent demand, printing press).
