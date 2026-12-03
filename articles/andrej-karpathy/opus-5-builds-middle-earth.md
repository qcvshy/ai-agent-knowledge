---
title: "Opus 5 builds Middle-earth"
author: "Andrej Karpathy"
source_url: "https://x.com/karpathy/status/2083749667410727319"
date_read: 2026-12-03
topic: review-va-chat-luong
source: karpathy
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Opus 5 builds Middle-earth

## 1. Tóm tắt

Post X của Andrej Karpathy (02/08/2026) về một thí nghiệm: đưa cho Opus 5 đoạn đầu của *The Lord of the Rings*, một budget 1 triệu token (~$10), và yêu cầu render nó bằng three.js. Opus 5 làm việc ~2 giờ và viết 5.500 dòng code để render câu chuyện một cách procedural — "kind of janky but fun". Luận điểm chính có hai mặt. Thứ nhất, đây là cách test năng lực mới: chúng ta đang rời khỏi thời test LLM bằng những bài toy như "vẽ SVG con bồ nông đạp xe đạp", và một build sáng tạo chạy dài (long-horizon) như thế này nói nhiều hơn về năng lực thật của model. Thứ hai, kinh tế của stamina: những thứ không ai có lý mà bỏ công làm vì quá custom, giờ trở thành "sure, why not, it's ~free" — và hướng đi là những thế giới hyper-custom, kiểu "ephemeral GTA of X on demand", nơi người chơi có thể bước vào câu chuyện với vai trò NPC khán giả hay một nhân vật. Mặt còn lại là điểm yếu mà thí nghiệm phơi ra: LLM chưa tự audit được công việc của mình trong domain thế giới/game, vì chúng chưa perceive video hay chơi game một cách native và hiệu quả — Opus 5 phải chụp screenshot rất chậm và tỉ mỉ ở nhiều thời điểm, vẫn làm hỏng vài chỗ và tạo ra jank. Kết quả live tại karpathy.ai/lotr-movie ("A Long-expected Party").

## 2. Ý chính

**Eval toy đã lỗi thời — test bằng build sáng tạo chạy dài.** Karpathy mở đầu: "We're starting to leave the territory where you'd test an LLM by e.g. 'create an svg of pelican on a bicycle'." Thay vào đó, ông generalize bài test: đưa một đoạn văn giàu hình ảnh (đoạn đầu của LoTR) và xem model làm được gì với nó. Một build procedural hoàn chỉnh — đặt asset, dàn cảnh, animate — kiểm tra cùng lúc nhiều năng lực: đọc hiểu văn bản, lập kế hoạch không gian 3D, viết code dài, và giữ coherence qua ~2 giờ làm việc. Đây là eval mà kết quả tự nó đã là bằng chứng, không cần rubric chấm điểm riêng.

**Thí nghiệm: 1M token, ~$10, ~2 giờ, 5.500 dòng.** Input là đoạn đầu của *The Fellowship of the Ring* (chương "A Long-expected Party") cộng budget 1 triệu token (~$10). Output là một three.js render procedural của câu chuyện: model phải tự đặt và orchestrate "various polygon assets in (x,y,z) coordinates" và viết code animate tất cả — điều Karpathy gọi là "a bit mindboggling... that it even does anything at all". Kết quả "kind of janky but fun" — không hoàn hảo, nhưng chạy được và nhận ra được câu chuyện.

**Stamina economics: từ "không ai làm" thành "sao không làm".** "No one in their right mind would ever spend the time to write something this custom but LLMs have all the stamina and patience in the world." Đây là điểm kinh tế cốt lõi: khi chi phí biên của một artifact hyper-custom rơi xuống ~$10 và ~2 giờ không cần giám sát, cả một lớp thứ trước đây không đáng làm bỗng trở nên đáng làm. "There might be a lot more" — LoTR chỉ là một ví dụ, còn rất nhiều thứ tương tự chưa ai thử.

**Ephemeral GTA of X on demand.** Hướng đi ông hào hứng nhất: tạo những thế giới hyper-custom mà người chơi có thể bước vào — "to participate in the LoTR story as a spectator NPC, or one of the characters, or etc." Không phải một game được thiết kế sẵn, mà là một thế giới sinh ra theo yêu cầu cho một câu chuyện X bất kỳ, chơi xong rồi bỏ. Game/world trở thành một dạng content on-demand thay vì một sản phẩm cố định.

**Điểm yếu: model không tự audit được thế giới của chính nó.** "They can't easily audit their work because they aren't able to efficiently and natively perceive videos or play games within them." Trong thí nghiệm này, Opus 5 phải "very slowly and painstakingly take screenshots at different points, and it messed up a few times and created a bunch of jank." Đây là một khoảng trống năng lực thô (raw capability) — multimodal và gameplay — mà Karpathy cho là "still quite lacking". Nói cách khác: model giỏi generate, nhưng vòng kiểm chứng (nhìn lại thứ mình vừa làm, chơi thử nó) vẫn chậm, đắt và lỗi.

Nhận xét thêm: khoảng trống này là cùng một jaggedness mà các note Karpathy khác trong kho đã ghi — Dwarkesh ("AGI is still a decade away": model xuất sắc trong domain verifiable, lạc lối ngoài đó) và Skill Issue (thất bại thường là skill issue ở khâu xâu chuỗi). Ở đây jaggedness hiện ra dưới dạng cụ thể: generate 5.500 dòng code thì được, nhưng tự xem video mình render ra để sửa lỗi thì chưa. Vòng loop khép kín (generate → perceive → sửa) vẫn là frontier, không phải capability đã có.

## 3. Áp dụng thế nào

1. **Dùng build sáng tạo chạy dài làm eval cho agent.** Thay vì chỉ chấm unit test hay bài toy, giao một brief giàu hình ảnh + budget token + thời gian, rồi đánh giá artifact hoàn chỉnh. Cách này đo cùng lúc đọc hiểu, planning, code dài và coherence.
2. **Đặt budget rõ ràng trước khi giao.** 1M token (~$10) và ~2 giờ là khung thí nghiệm của Karpathy — một budget cụ thể giúp so sánh các lần chạy và các model với nhau, thay vì "cứ làm đi".
3. **Săn những thứ "không ai làm" bằng stamina của model.** Liệt kê các artifact hyper-custom mà team từng bỏ qua vì quá tốn công (visualization một lần, demo theo yêu cầu, thế giới/game cho một câu chuyện cụ thể) — đó chính là nơi agent tạo giá trị mới, không chỉ làm rẻ thứ đã có.
4. **Thiết kế vòng verify riêng cho worlds/games.** Vì model chưa tự audit được bằng video/gameplay, đừng trông chờ nó tự sửa: budget thời gian cho người (hoặc một pipeline screenshot + review) xem lại artifact ở nhiều thời điểm, và coi jank ở đâu là tín hiệu về frontier năng lực.
5. **Prototype "ephemeral X on demand" cho demo.** Một câu chuyện, một dataset, một brief → một trải nghiệm tương tác dùng một lần. Dạng này rẻ, nhanh và gây ấn tượng hơn slide hay video dựng sẵn.
6. **Đọc jank như diagnostic, không phải như lỗi vặt.** Chỗ model làm hỏng (Opus 5 "messed up a few times") cho biết chính xác capability nào còn thiếu — ở đây là perceive video và chơi game — để quyết định đầu tư vào tooling hay chờ model mạnh lên.

## 4. Giới hạn

- Thí nghiệm n = 1, không có baseline: chỉ có Opus 5 được thử, không so sánh với model khác, không lặp lại để đo variance. Các con số (~2 giờ, 5.500 dòng, ~$10) là báo cáo của tác giả, chưa xác minh độc lập; 1M token là budget được giao, post không nói rõ đã dùng hết bao nhiêu.
- Video đính kèm (92,6 giây) không được xem từng frame — note chắt lọc từ toàn văn post. Thumbnail của video đã đọc trực tiếp: một cảnh Shire low-poly lúc chạng vạng/tối, rất tối, thấy đường mòn, cây và đồi; không nhúng hình vì đây là ảnh đại diện video, không phải diagram mang kiến thức.
- Trang kết quả karpathy.ai/lotr-movie là app three.js — chỉ đọc được shell text ("A Long-expected Party", "J. R. R. Tolkien — The Fellowship of the Ring, Book I, Chapter I", "building the shire…"), không chạy thử được trải nghiệm tương tác qua text fetch.
- Post không nói Opus 5 dùng harness/tool nào để chụp screenshot và tự kiểm tra, cũng không đính kèm code — kết quả chỉ xem được tại trang live trên.
- "Opus 5" là tên model tại thời điểm 08/2026; các model sau đó có thể đã khác, đặc biệt ở đúng điểm yếu multimodal/gameplay mà post nêu.

## 5. Nguồn

- Post gốc: Andrej Karpathy, X, 02/08/2026, https://x.com/karpathy/status/2083749667410727319 (status ID 2083749667410727319).
- Toàn văn post lấy verbatim qua fxtwitter API (1.605 ký tự); ngày đăng xác minh 2 cách — fxtwitter `created_at` 02/08/2026 03:00:09 UTC và status-ID snowflake → 2026-08-02 03:00:09 UTC.
- Số liệu lúc đọc (03/12/2026): 6.344.300 views, 29.812 likes, 2.306 retweets, 1.801 replies, 12.121 bookmarks, 753 quotes. Video đính kèm 92,633 giây, 1920x1080.
- Kết quả live: https://karpathy.ai/lotr-movie (đã mở 03/12/2026, còn hoạt động).
- File nguồn verbatim: `sources/karpathy-opus5-builds-middle-earth-source.md` trong bản nháp.
