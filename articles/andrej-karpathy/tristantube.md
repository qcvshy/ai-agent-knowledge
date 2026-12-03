---
title: "TristanTube"
author: "Andrej Karpathy"
source_url: "https://x.com/karpathy/status/2119114537442189652"
date_read: 2026-12-03
topic: loop-va-dieu-phoi
source: karpathy
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# TristanTube

## 1. Tóm tắt

Một post ngắn trên X (07/11/2026, 278 ký tự) của Andrej Karpathy: đầu tuần đó Tristan Hume đăng tier list các kênh YouTube yêu thích của mình (thume.ca, 01/11/2026, cập nhật list 2020) — Karpathy thấy hay nên giao cho Claude Code biến nó thành **TristanTube** (karpathy.ai/tristan-tube/): 47K video "super nerdy" kèm TV mode để xem thư giãn, "one-shotted với Claude Code trong 3 phút". Post này là quote post của chính post HackerTube ngày 01/11 của ông — cùng một pattern, áp cho một danh sách đã được curate sẵn: lần này không cần lọc 43 triệu comment như HackerTube, vì công việc khó nhất — chọn kênh nào hay — đã có Tristan làm sẵn.

## 2. Ý chính

**Nguồn tín hiệu đã có sẵn, không cần mining.** Tristan Hume xếp hạng 156 kênh YouTube theo tier S/A/B/C/D, chủ yếu về engineering, science và craft — S-tier gồm Applied Science, Clickspring, Stuff Made Here, Captain Disillusion và Kiwami Japan. Đây là điểm khác lớn nhất so với HackerTube: ở HackerTube, agent phải tự lọc 43 triệu comment Hacker News trong 20 năm để tìm ra 6.454 video đáng xem; ở đây, danh sách kênh đã có sẵn trong một bài blog, agent chỉ còn việc liệt kê video của từng kênh và trình bày lại. Nhận xét thêm: cùng một dạng app, nhưng độ khó dồn hết vào chất lượng của list đầu vào — list càng đáng tin thì app càng hay mà không cần thêm code.

**Sản phẩm: một YouTube thu nhỏ từ một list.** Theo nguồn thứ cấp đã tải và đếm file dữ liệu videos.json (~3,8 MB) ngày 08/11/2026, site có 156 kênh với 47.339 video, tổng cộng ~11.400 giờ xem; S 5 kênh/640 video, A 14 kênh/1.552 video, B 12 kênh/2.352 video, C 33 kênh/10.242 video, D 92 kênh/32.553 video; 87 trong 156 kênh là mới so với list 2020. Site có For You feed ngẫu nhiên, trang từng kênh, search, dark mode, trang About — và TV mode: bấm T (hoặc nút TV) để xem fullscreen, video này nối video khác, không cần bấm gì thêm. Phím tắt đã đọc trực tiếp từ site live: `1`–`9` nhảy tới 10–90% video, `0` xem lại từ đầu, `N` video sau, `P` video trước, Space tạm dừng, `←`/`→` ±10 giây, `M` tắt tiếng, `Esc` thoát.

**Quy tắc chọn video: trọng số theo tier, không theo độ lớn kênh.** Theo trang About của site (qua nguồn thứ cấp), For You feed không xếp theo lượt xem: nó pick một kênh ngẫu nhiên có trọng số theo tier — S ×10, A ×6, B ×4, C ×2,5, D ×1 — rồi lấy video nhiều view hơn trong hai video ngẫu nhiên của kênh đó, và không lặp lại video trong cùng một session. Nhờ trọng số tính theo kênh chứ không theo số video, một kênh D có 2.917 video (Scott Manley) không lấn át kênh S chỉ có vài chục video. Nhận xét thêm: đây là chi tiết thiết kế đáng học nhất của note này — một quy tắc ranking chỉ hai dòng nhưng sửa được đúng lỗi mà thuật toán gợi ý thường mắc: kênh đăng nhiều sẽ chiếm hết feed.

**Prompt gần đúng — toàn bộ spec chỉ có một câu.** Khi có người hỏi, Karpathy reply cùng ngày rằng ông không nhớ chính xác prompt, nhưng đại ý là: "here's a link to Tristan top channels, build a YouTube style viewer for its videos. Add an about page, dark mode, and TV mode for laid back watching". Đó là toàn bộ đặc tả: một link, một câu yêu cầu viewer kiểu YouTube, cộng ba tính năng (About, dark mode, TV mode). Nhận xét thêm: so với usaciv trong kho — nơi brief cũng chỉ một câu nhưng agent phải tự gom 31 nguồn dữ liệu — TristanTube là đầu kia của cùng một phổ: brief một câu, dữ liệu đã curate sẵn, agent chỉ còn việc trình bày.

**"One-shotted trong 3 phút" — đặt trong bối cảnh.** Con số 3 phút là Karpathy tự báo; ông không nói 3 phút gồm những gì. Bối cảnh làm nó hợp lý: đây là lần thứ hai trong cùng một tuần ông build dạng app này — HackerTube trước đó mất ~2 giờ với Opus 5.5, trong đó phần lớn thời gian là mining comment và setup server; lần này không có bước đó. Nhận xét thêm: đừng đọc 3 phút như benchmark cho app bất kỳ — đọc nó như "lần thứ hai build một viewer đơn giản từ một list sạch". Bài học thực tế là ở chỗ khác: khi list đầu vào đã tốt, chi phí còn lại của một app trình bày gần như bằng không.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Chọn một list đáng tin có sẵn, đừng tự xây list từ đầu:** một bài blog xếp hạng, một newsletter gợi ý, subscriptions của chính mình, hay danh sách đọc của một người thầy — list là sản phẩm, code chỉ là vỏ bọc. Nếu list dở thì app dở dù code có hay.
- [ ] **Bước 2 — Giao cho agent bằng một prompt ngắn kiểu Karpathy:** đưa link của list + "build a YouTube style viewer for its videos", cộng thêm 2–3 tính năng muốn có (About, dark mode, TV mode) — không cần spec dài khi dữ liệu đầu vào đã rõ ràng.
- [ ] **Bước 3 — Ép dữ liệu về một file JSON duy nhất:** liệt kê uploads của từng kênh (TristanTube dùng yt-dlp, chỉ video thường, không Shorts/livestream) và lưu thành một file videos.json với id, title, duration, views, channel — một file tĩnh là đủ, không cần database hay login.
- [ ] **Bước 4 — Thêm quy tắc ranking chống kênh lớn nuốt kênh nhỏ:** pick kênh ngẫu nhiên có trọng số theo độ tin cậy của nguồn, rồi mới pick video trong kênh đó — thay vì xếp toàn bộ video theo lượt xem, vì cách đó luôn đẩy kênh đăng nhiều lên đầu.
- [ ] **Bước 5 — Thêm chế độ xem thụ động nếu mục đích là xem thư giãn:** fullscreen, tự phát video tiếp theo, phím tắt để next/previous/nhảy đoạn — TV mode là tính năng rẻ nhưng quyết định app có được dùng thật hay không.
- [ ] **Bước 6 — Kiểm tra như người dùng trước khi tin:** mở TV mode, skip vài video, search tên một kênh, xem About có đúng list gốc không — rồi mới nhờ agent sửa chỗ nào lệch.

## 4. Giới hạn

- Nguồn rất ngắn: post gốc chỉ 278 ký tự (n = 1), không có prompt gốc, không có log, repo, chi phí hay thời gian từng chặng; mọi suy luận về cách build đều từ kết quả live và nguồn thứ cấp, không phải từ tác giả mô tả.
- "3 phút" là con số Karpathy tự báo; ông không nói 3 phút gồm những gì (chỉ generate code lần đầu, hay cả deploy và sửa lỗi) và không nguồn độc lập nào kiểm chứng.
- Prompt chỉ là "gần đúng" theo chính lời Karpathy ("could not remember it exactly") — câu prompt trong note trích qua 2 nguồn thứ cấp độc lập (eraofminds, missumai) khớp từng chữ với nhau, nhưng reply gốc trên X chưa đọc trực tiếp được (x.com bị chặn, không lấy được status ID của reply).
- Số 47.339 video / 156 kênh / ~11.400 giờ và quy tắc ranking theo tier là từ nguồn thứ cấp đếm file videos.json ngày 08/11/2026 — tôi chưa tự tải và đếm lại file đó; con số 47K trong post là làm tròn.
- Site live karpathy.ai/tristan-tube/ mở ngày 03/12/2026 còn hoạt động, nhưng bản fetch chỉ đọc được shell text (tiêu đề, player, phím tắt TV mode) vì site chạy bằng JS — danh sách video thực tế chưa xem qua trình duyệt, và nội dung site có thể đổi; đây là demo cá nhân, không có cam kết vận hành.
- Post không có hình hay diagram đính kèm (media: none trong response fxtwitter). Ảnh duy nhất trong thread là ảnh chụp trang chủ HackerTube ở post được quote — đã có trong note "HackerTube" trong kho, không nhúng lại.
- Gu của list là gu của Tristan Hume (engineering, science, craft) — site phản ánh gu đó, không phải "YouTube hay nhất" nói chung; 92/156 kênh là tier D, tức phần lớn catalog là kênh ít được Tristan đánh giá cao.
- Ngày đăng xác minh 2 cách, khớp tới từng giây: fxtwitter created_at "Sat Nov 07 17:07:31 +0000 2026" và status-ID snowflake đều → 07/11/2026 17:07:31 UTC (created_timestamp 1794071251 trong cùng response cũng khớp).

## 5. Nguồn

- Post gốc: https://x.com/karpathy/status/2119114537442189652 — Andrej Karpathy (@karpathy), X post 07/11/2026, 17:07:31 UTC (xác minh 2 cách: status-ID snowflake → 17:07:31 UTC; fxtwitter API created_at "Sat Nov 07 17:07:31 +0000 2026"). Toàn văn post lấy nguyên văn qua fxtwitter API ngày 03/12/2026; post là quote post của post HackerTube 01/11/2026 (status 2116957135661945283). Số liệu tương tác tại thời điểm đọc: 1.195.832 views, 9.694 likes, 809 reposts, 773 replies, 246 quotes, 10.529 bookmarks (fxtwitter).
- Site live: https://karpathy.ai/tristan-tube/ — mở ngày 03/12/2026 còn hoạt động (chỉ đọc được shell text và phím tắt TV mode qua fetch).
- Tier list gốc: Tristan Hume, "My YouTube tier list, six years later", https://thume.ca/2026/11/01/youtube-tier-list-2026/ (01/11/2026, cập nhật list 2020).
- Reply về prompt (trích qua 2 nguồn thứ cấp độc lập, khớp từng chữ; reply gốc chưa đọc trực tiếp): https://eraofminds.com/blog/what-is-tristantube/ và https://missumai.com/p/tristantube.
- Số liệu videos.json và quy tắc ranking (nguồn thứ cấp, đếm ngày 08/11/2026): https://eraofminds.com/blog/what-is-tristantube/.
- Bài liên quan cùng tác giả trong kho: "HackerTube" (cùng pattern, 43 triệu comments → 6.454 video, ~2 giờ với Opus 5.5), "usaciv" (cùng chuỗi demo giao việc lớn, mơ hồ cho agent; agent tự gom 31 nguồn), "Agentic engineering", "Skill Issue", "It is hard to communicate how much programming has changed".
- Tài liệu nguồn biên soạn: `sources/tristantube-karpathy-2026-11-07-source-material.txt` (6.101 byte, toàn văn post + post được quote + reply về prompt + các điểm chưa xác minh).
