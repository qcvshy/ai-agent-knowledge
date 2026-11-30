---
title: "Learn Anything With My /teach Skill"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/learn-anything-with-my-teach-skill"
date_read: 2026-11-30
topic: loop-va-dieu-phoi
source: matt-pocock
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# Learn Anything With My /teach Skill

## 1. Tóm tắt

Hỏi Claude "dạy tôi X" thường cho ra một bài giải thích dài viết từ trí nhớ của model, không đo ni đóng giày cho ai, và sang session sau là quên sạch. Skill `/teach` của Matt Pocock đảo ngược cách đó: nó biến Claude thành gia sư riêng cho một chủ đề qua nhiều session — thư mục bạn chạy skill chính là khóa học, với mission, nguồn đã kiểm chứng, bài học tương tác và hồ sơ tiến độ lưu thành file để session sau tiếp tục từ đúng chỗ dừng lại.

Bài viết trên AI Hero của Matt Pocock (đăng 08/06/2026) hướng dẫn cài đặt và chạy skill: tạo thư mục riêng cho chủ đề, cài `mattpocock/skills`, gõ `/teach me French` (hay bất cứ chủ đề nào), trả lời vài câu hỏi về mục tiêu và trình độ, rồi nhận bài học HTML tương tác có audio và quiz. Nguyên tắc cốt lõi: dạy từ nguồn đã ghi lại, không dạy từ trí nhớ của model.

## 2. Ý chính

**Học là dự án, không phải một câu trả lời.** `/teach` dùng khi việc học chính là dự án — một khóa học kéo dài nhiều session — chứ không phải khi cần giải thích một khái niệm một lần cho xong. Một câu hỏi lẻ thì hỏi thẳng là đủ; một chủ đề cần học nghiêm túc thì mới cần skill này.

**Hỏi mission trước, dạy sau.** Lần đầu chạy `/teach <chủ đề>` trong thư mục trống, agent không dạy ngay mà hỏi trước: vì sao bạn muốn học cái này, trình độ hiện tại của bạn, thành công với bạn trông như thế nào, bạn thích học kiểu gì. Trả lời càng cụ thể, bài học càng đúng người. Từ câu trả lời đó agent viết `MISSION.md` — mục tiêu và bối cảnh học của bạn.

**Coi parametric knowledge là không đáng tin.** Đây là nguyên tắc cốt lõi của skill, theo chính lời Matt: nó không dạy từ những gì model đã biết, mà coi parametric knowledge là untrusted. Thay vào đó agent tìm nguồn chất lượng cao, ghi vào `RESOURCES.md` trước khi dạy, rồi dạy từ các nguồn đó. Mỗi bài học trích dẫn nguồn của nó và đề xuất một nguồn chính — đọc tới đâu kiểm chứng được tới đó, thay vì tin mù vào trí nhớ của model.

**Thư mục là khóa học: năm mảnh giữ trạng thái.** Skill biến thư mục làm việc thành một khóa học có trạng thái, gồm `MISSION.md` (vì sao học), `RESOURCES.md` (nguồn đã kiểm chứng), `lessons/` (bài học HTML ngắn, tương tác, có audio và quiz), `reference/glossary.html` (cheat sheet tích lũy dần) và `learning-records/` (hồ sơ tiến độ — bạn đã chứng minh là biết gì). Thêm `NOTES.md` giữ sở thích học của bạn và `assets/` giữ style và quiz dùng chung. Session sau mở đúng thư mục đó và xin bài tiếp theo, agent tiếp tục từ learning records thay vì bắt đầu lại.

**Bài học được sinh theo nhu cầu, không làm sẵn cả khóa.** Bài học không soạn trước toàn bộ: mỗi bài là một file HTML ngắn, gắn với mission, sinh ra khi bạn cần, dựa trên những gì bạn đã học và còn thiếu. Học xong bài đầu thì báo lại cho agent — học được gì, chỗ nào khó, muốn tập trung vào đâu — agent tạo bài tiếp theo, cập nhật learning records và bổ sung reference. Ví dụ trong bài: bài học tiếng Pháp có nút tap-to-hear kèm phiên âm, quiz phản hồi ngay, và một ô "vous rule" được cá nhân hóa theo hoàn cảnh của chính người học (dùng `vous` với bố mẹ vợ, họ hàng và người lớn tuổi).

**Skill không tự chạy — phải gọi đích danh.** Frontmatter của skill đặt `disable-model-invocation: true`, nên agent không bao giờ tự load `/teach` dù yêu cầu nghe đúng như thứ nó làm. Bạn phải gõ `/teach` và chủ đề. Đây là skill do người dùng gọi (user-invoked), không phải discipline mà model tự chọn.

**Chi phí đầu vào rẻ hơn vẻ ngoài của nó.** Theo bản test độc lập của AI Craftbook (10/2026, skill version 5beb35b): message đầu tiên khi dùng skill chỉ 176–194 từ (vài câu hỏi) so với 639–686 từ khi hỏi thẳng không có skill; `SKILL.md` thêm khoảng 3.091 token mỗi lần chạy `/teach`, và sau khi cài thì thêm khoảng 58 token mỗi session. Lượt đầu tốn $0,030–0,031 với skill so với $0,027–0,028 không có skill — gần như ngang nhau vì message trả về ngắn hơn bù cho prompt dài hơn.

Nhận xét thêm: `/teach` là mặt "học" của cùng một mẫu mà `/grill-me` thể hiện ở mặt "plan" trong kho — cả hai đều hỏi trước khi làm (mission interview thay cho grill interview), đều giữ trạng thái trong file (MISSION/learning-records thay cho spec/tickets), và đều coi parametric knowledge là thứ phải kiểm chứng bằng nguồn. Khác nhau ở đích: grill kiểm tra một plan bạn đã có, teach xây kiến thức bạn chưa có. Nhận xét thêm: nguyên tắc "dạy từ nguồn đã ghi, không từ trí nhớ model" ở đây là cùng một nguyên tắc mà note "LLM Knowledge Bases" của Karpathy nêu cho agent nói chung — ghi kiến thức ra file để đọc lại thay vì tin vào weights.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Tạo thư mục riêng cho một chủ đề:** `mkdir learning-french` (hay tên chủ đề của bạn) và mở thư mục đó trong editor; giữ thư mục học tách khỏi repo làm việc vì nó là workspace có trạng thái của riêng việc học.
- [ ] **Bước 2 — Cài skill:** chạy `npx skills@latest add mattpocock/skills`, chọn `/teach` khi được hỏi, chọn Claude Code làm agent, cài ở project scope, chọn symlink install; nếu cài đặt tạo `.agents` thay vì `.claude` thì chạy `ln -s .agents .claude` để hai thư mục trỏ cùng một chỗ.
- [ ] **Bước 3 — Trả lời mission interview thật cụ thể:** gõ `/teach me <chủ đề>` rồi trả lời vì sao bạn học, trình độ hiện tại, thành công trông như thế nào, thích học kiểu gì — càng chi tiết, bài học càng đúng người; đừng trả lời qua loa rồi trông chờ bài học hay.
- [ ] **Bước 4 — Kiểm tra RESOURCES.md trước khi tin bài học:** mở `RESOURCES.md` xem agent đã ghi nguồn nào, kiểm tra nguồn chính của bài đầu; bài học chỉ là hướng dẫn tới nguồn, không phải nguồn.
- [ ] **Bước 5 — Học bài đầu trong browser rồi báo lại:** mở file bài học trong browser, làm audio và quiz, rồi quay lại nói với agent bạn học được gì, chỗ nào khó, muốn tập trung vào đâu — agent tạo bài tiếp theo và cập nhật learning records từ phản hồi đó.
- [ ] **Bước 6 — Tiếp tục từ đúng thư mục, xin bài tiếp theo:** session sau mở lại thư mục đó và gõ `/teach next lesson`; đừng bắt đầu thư mục mới cho cùng một chủ đề, vì trạng thái học nằm trong các file đó.
- [ ] **Bước 7 — Đừng dùng skill cho câu hỏi một lần:** cần giải thích nhanh một khái niệm thì hỏi thẳng; chỉ mở một khóa `/teach` khi bạn định học chủ đề đó qua nhiều session.

## 4. Giới hạn

- Bài gốc chủ yếu là hướng dẫn cài đặt và chạy skill (08/06/2026), không mô tả chi tiết nguyên tắc "parametric knowledge untrusted" — nguyên tắc này lấy từ lời Matt trích trong bài dev.to và từ hành vi của SKILL.md (RESOURCES.md trước khi dạy), đã ghi rõ nguồn; các con số chi phí/token và kết quả test message đầu tiên là của AI Craftbook (10/2026, skill version 5beb35b), không phải của bài gốc.
- Skill không có bước assessment: tài liệu của tác giả thừa nhận phàn nàn phổ biến nhất là teach mặc định đã biết trình độ của bạn và không có bước đánh giá; câu hỏi về trình độ trong message đầu tiên là model tự thêm, không có trong SKILL.md (issue #725 trong repo).
- Chất lượng, độ chính xác và nhịp độ của các bài học chưa được kiểm chứng độc lập — bản test của AI Craftbook chỉ dừng ở message đầu tiên; bài học càng về sau càng phụ thuộc vào nguồn agent tự tìm.
- File `GLOSSARY-FORMAT.md` có trong thư mục skill nhưng SKILL.md không link tới nó — muốn có glossary thì phải hỏi rõ; tác giả đã ghi nhận là issue mở.
- Bài đăng 06/2026, bản skill được test là 10/2026 — skill có thể đã đổi kể từ đó; kiểm tra repo mattpocock/skills hiện tại trước khi áp dụng nguyên văn. Thử đọc SKILL.md trực tiếp qua raw.githubusercontent.com ngày 30/11/2026 thì 404 vì đường dẫn đã đổi; bản đối chiếu dùng là bản AI Craftbook reproduce nguyên văn (5beb35b).
- Cả hai hình trong bài đã đọc trực tiếp ngày 30/11/2026: đều là video still minh họa (terminal gõ `/teach me french` với Claude Code v2.1.168, Opus 4.8; bài học tiếng Pháp tương tác với audio và quiz), không có diagram dữ liệu nào cần nhúng.
- Skill chỉ nói về học trong Claude Code; không nói về việc học trong lúc đang làm task khác — trường hợp đó tài liệu gợi ý handoff sang thư mục dạy riêng trước (xem note "AI Skills with Matt Pocock" trong kho).

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/learn-anything-with-my-teach-skill — đăng 08/06/2026 (Published: 2026-06-08T16:45:34.558Z). Đọc toàn văn ngày 30/11/2026 (119 dòng, gồm text, code block và 2 hình).
- 2 hình trong bài đã đọc toàn bộ ngày 30/11/2026 (video stills; hình 0: terminal VS Code gõ `/teach me french`, Claude Code v2.1.168, Opus 4.8, thư mục learning-french; hình 1: bài học tiếng Pháp tương tác — tap-to-hear audio, phiên âm, ô "vous rule" cá nhân hóa, link Lawless French & The Good Life France).
- Đối chiếu: AI Craftbook, "Teach Skill: Multi-Session AI Tutor, First Message Tested" (https://aicraftbook.com/skills/teach) — đọc toàn văn; SKILL.md reproduce nguyên văn, version 5beb35b (main, 19/10/2026), test 22/10/2026, agent Claude Code 2.1.293, model claude-sonnet-5-5; các con số first-message, token và chi phí lấy từ đây.
- Đối chiếu: dev.to, "How to LEARN with your own custom-made course" (https://dev.to/lamjesus/how-to-learn-with-your-own-custom-made-course-29kd) — trích lời Matt Pocock về /teach ("It does not teach from what the model already knows. It treats parametric knowledge as untrusted." / "Reach for it when the learning is the project.") và bốn mảnh của workspace.
- Đối chiếu: irfansp.dev, "Matt Pocock's Skills: a Practical Learning Guide" (https://irfansp.dev/agent-artifacts/artifacts/matt-pocock-skills-learning-guide/) — snapshot mattpocock/skills commit c55ee460 (18/09/2026); mô tả /teach: mission/resources/records/lessons, retrieval practice, spacing, interleaving; RESOURCES.md phải xong trước khi dựa vào memory.
- Bài liên quan cùng tác giả trong kho: "AI Skills with Matt Pocock" (nguồn gốc grill-me và khái niệm smart zone/dumb zone; teach skill được nhắc tới), "How to Actually Code with AI (ft. Matt Pocock)" (teach skill trong chuỗi skill; planning trên paper cards), "9 Things People Get Wrong With /grill-me and /grill-with-docs" (grill interview hỏi trước khi làm — cùng mẫu với mission interview ở đây), "Getting Started With Ralph" (vòng lặp dài với file trạng thái — cùng họ với thư mục khóa học ở đây).
- Bài liên quan cùng chủ đề trong kho: "LLM Knowledge Bases" của Karpathy (ghi kiến thức ra file để đọc lại thay vì tin vào weights — cùng nguyên tắc với RESOURCES.md ở đây).
- Tài liệu nguồn biên soạn: `sources/learn-anything-with-my-teach-skill-matt-pocock-2026-06-08-source-material.txt` (toàn văn bài gốc + ghi chú đọc 2 hình + đối chiếu aicraftbook, dev.to, irfansp + các điểm chưa xác minh).
