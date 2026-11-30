---
title: "usaciv"
author: "Andrej Karpathy"
source_url: "https://x.com/karpathy/status/2125779541952246039"
date_read: 2026-11-30
topic: loop-va-dieu-phoi
source: andrej-karpathy
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# usaciv

## 1. Tóm tắt

Một post trên X (26/11/2026) của Andrej Karpathy: ông giao cho Claude một câu yêu cầu duy nhất — lấp đầy một bản đồ game kiểu Civilization bằng dữ liệu thật của nước Mỹ — và nhận lại một ứng dụng web chạy được. Claude Code desktop app, model Opus 5.5 ở mức medium, bật ultracode, chạy khoảng 7 giờ, viết khoảng 45.000 dòng code, tải và xử lý 31 nguồn dữ liệu công khai (Census, BEA, BLS, EIA, NOAA, USGS, DoD, NPS, FAA, FEMA, CDC...) rồi hòa tất cả lên một lưới lục giác 25 km duy nhất. Kết quả, usaciv, chạy tại karpathy.ai/usaciv: dữ liệu thật được dịch sang ngôn ngữ game — GDP thành Gold yield, chuyên môn ngành thật của thành phố thành districts, lực lượng lao động thật thành citizens, công viên quốc gia và đại học thành wonders theo quy tắc công bố. Ứng dụng có 19 lenses, City View cho 524 metros, 9 advisors và một Explorer biến bất kỳ cột dữ liệu nào của hơn 3.100 counties thành bảng và scatter plot. Karpathy thừa nhận Claude đã bỏ qua vài bang và vùng lãnh thổ (không nêu tên), và bản thân ông cũng chưa biết dự án sẽ đi đâu tiếp — ông mời người khác tiếp quản vì chỉ còn một nửa quota tuần của Claude. Đây là ứng viên mạnh nhất còn lại trong backlog quét lại ngày 30/11/2026, và là note X post thứ sáu của Karpathy trong kho.

![Title card của trailer 30 giây đính kèm post: bản đồ lục giác nước Mỹ liền kề, phía đông xanh lá, phía tây nâu/vàng đất, một ngôi sao ở vùng Trung Tây phía bắc, chữ "THE UNITED STATES / as a strategy game — built from real public data" trên nền tối](assets/usaciv/fig-a-trailer-thumbnail.jpg)

*Hình đính kèm duy nhất của post là một video trailer 30 giây do Claude làm (1920×1080). Ảnh trên là thumbnail của video, đã đọc trực tiếp ngày 30/11/2026 — khung hình mở đầu của trailer, một title card, không phải sơ đồ dữ liệu. File ảnh đã tải về `assets/usaciv/fig-a-trailer-thumbnail.jpg` (54.958 byte) và nhúng ở trên; nội dung từng khung hình trong 30 giây video chưa xem hết. Chi tiết đối chiếu xem tài liệu nguồn biên soạn tại `sources/usaciv-karpathy-2026-11-26-source-material.txt`.*

## 2. Ý chính

**Một câu brief mơ hồ, một sản phẩm chạy được.** Brief gần như chỉ có một câu: lấp đầy bản đồ game kiểu Civilization bằng dữ liệu thật của Mỹ. Không có spec, không có danh sách nguồn, không có thiết kế. Agent tự tìm dữ liệu, tự làm sạch, tự nghĩ cách trình bày, tự ship — và sản phẩm chạy được ngay trong buổi tối. Nhận xét thêm: đây là cùng một mẫu với HackerTube trước đó trong kho (giao một việc lớn, mơ hồ, nhận lại sản phẩm chạy được), chỉ khác là lần này dữ liệu đầu vào không có sẵn thành một danh sách mà agent phải tự đi gom từ 31 nguồn.

**Bước khó nhất là hòa dữ liệu, không phải vẽ bản đồ.** 31 cơ quan công bố dữ liệu theo địa giới, đơn vị và thời điểm khác nhau. Việc đưa tất cả về một lưới lục giác 25 km chung — độ cao thật, phủ đất, GDP, việc làm, nhà máy điện, mỏ, cảng, sân bay, căn cứ, công viên, đại học, luồng vận tải, thảm họa — mới là phần việc nặng. Lưới chung đó là thứ biến 31 dataset rời rạc thành một bản đồ duy nhất có thể duyệt được.

**Dịch dữ liệu sang ngôn ngữ game, không chỉ tô màu lên bản đồ.** Mỗi lớp dữ liệu được gán một vai trong game: GDP thành Gold yield; district của thành phố là chuyên môn ngành thật của nó — San Jose có Campus, Detroit là "Motor city"; citizens là lực lượng lao động thật; wonders được chọn theo quy tắc công bố, ví dụ công viên quốc gia theo lượt khách thăm và đại học theo chi tiêu R&D. Con số minh họa duy nhất trong post: 1 trong 4 lao động ở San Jose là kỹ sư, coder hoặc nhà khoa học, so với 1 trong 14 trên toàn quốc.

**Bộ máy bên trong: lenses, City View, advisors, Explorer.** 19 lenses (thu nhập, bằng cấp, tín ngưỡng, thảm họa...), City View cho 524 metros, 9 advisors và một Explorer. Explorer là phần biến bản đồ thành công cụ nghiên cứu: chọn bất kỳ cột dữ liệu nào của bất kỳ county nào trong hơn 3.100 counties, nó trả ra bảng và scatter plot liên kết với bản đồ.

**Cấu hình chạy và cái giá phải trả.** Claude Code desktop app, Opus 5.5 ở mức medium, bật ultracode. Chạy trên subscription thường của Karpathy — trong reply ông nói đây chỉ là side project cá nhân nên dùng gói thường, không phải gói của employer. Sau 7 giờ chạy, ông còn một nửa quota tuần của Claude. Nhận xét thêm: quota tuần, chứ không phải tiền hay thời gian chờ, là trần thực tế của kiểu build này — một run dài ăn gần nửa tuần quota của một người dùng nặng.

**Những gì tác giả tự thừa nhận là chưa xong.** Claude đã bỏ qua vài bang và vùng lãnh thổ, không nêu tên và không nói vì sao. Bản thân Karpathy viết ông cũng không chắc dự án sẽ đi đâu — có thể mở rộng hoặc phát triển thành game — và mời người khác tiếp quản. Source code cấp phép MIT, lấy từ menu help ("?") trong app.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Chọn một domain có dữ liệu công khai dày, và một khung trình bày quen thuộc:** usaciv lấy khung Civilization vì ai cũng hiểu ngay Gold/district/citizen nghĩa là gì. Khung quen thuộc giúp người xem hiểu dữ liệu mà không cần học giao diện mới.
- [ ] **Bước 2 — Giao brief ở mức mục tiêu, không liệt kê nguồn:** bảo agent tự tìm, tải và xử lý dữ liệu công khai; chỉ định rõ output mong muốn (bản đồ duyệt được, chạy trên web) thay vì chỉ từng nguồn.
- [ ] **Bước 3 — Ép một lưới chung duy nhất:** yêu cầu mọi nguồn phải hòa về cùng một đơn vị không gian/thời gian trước khi trình bày — đây là bước quyết định chất lượng, và là bước đầu tiên nên kiểm tra khi nhận bàn giao.
- [ ] **Bước 4 — Đòi một bảng ánh xạ dữ liệu → khái niệm trình bày:** mỗi lớp dữ liệu phải có vai trò rõ ràng trong khung trình bày (như GDP → Gold), kèm quy tắc chọn (như wonders theo lượt khách/R&D) để người khác kiểm chứng được.
- [ ] **Bước 5 — Đòi kèm source manifest:** danh sách từng nguồn, vintage, license và hash file — như Almanac trên trang usaciv mà nguồn thứ cấp đã xác minh có đủ 31 nguồn. Không có manifest thì không kiểm chứng được gì.
- [ ] **Bước 6 — Thêm một Explorer, không chỉ bản đồ tĩnh:** cho phép chọn bất kỳ cột dữ liệu nào của bất kỳ đơn vị nào và xem bảng + scatter plot — đó là thứ biến demo thành công cụ.
- [ ] **Bước 7 — Tính quota trước khi chạy dài:** một run 7 giờ ăn khoảng nửa quota tuần của Karpathy; đừng bắt đầu run dài khi quota còn ít, và chia nhỏ nếu có thể kiểm tra giữa chừng.
- [ ] **Bước 8 — Dành ngân sách kiểm chứng lớn hơn ngân sách tạo:** đọc 45.000 dòng code và kiểm tra 31 dataset đã nối nhau tốn thời gian hơn nhiều so với tạo ra chúng — lên kế hoạch kiểm chứng trước khi tin vào output.

## 4. Giới hạn

- 7 giờ và 45.000 dòng code là con số Karpathy tự báo; không nguồn nào kiểm đếm lại code — FourWeekMBA và CellCog đều ghi rõ chưa kiểm tra.
- 31 nguồn chưa được đối chiếu từng nguồn một trong note này; nguồn thứ cấp AI Timeline xác minh Almanac trên site có đủ 31 nguồn kèm vintage, license và hash, nhưng note này không mở Almanac để đọc từng nguồn.
- Không rõ bang hay vùng lãnh thổ nào bị bỏ qua, và vì sao (thiếu dữ liệu nguồn, xử lý địa không gian, hay agent tự quyết) — post không nói, và không nguồn thứ cấp nào nêu tên.
- "Một nửa quota tuần còn lại" là cách Karpathy diễn đạt; post gốc viết "quote" (chính tả của post), nghĩa là quota.
- Reply "regular sub" chỉ có qua trích dẫn của CellCog (đọc qua X API), chưa lấy được nguyên văn trực tiếp trong lần này.
- Video trailer 30 giây: chỉ đọc thumbnail (title card); chưa xem từng khung hình.
- Số liệu tương tác trong note (3.209.065 lượt xem, 29.136 likes, 1.688 replies, 2.470 reposts, 990 quotes, 16.579 bookmarks) là số fxtwitter ghi tại thời điểm đọc 30/11/2026; các nguồn đọc sớm hơn ghi số thấp hơn (FourWeekMBA ~463.000 lượt xem lúc đọc 26/11; CellCog 1,13 triệu trong nửa ngày đầu).
- "MIT license" không có trong post gốc; thông tin này từ các nguồn thứ cấp (aistify, halacli, claudegpt.si) và menu help trong app.
- Bài viết tháng 11/2026, sau HackerTube (01/11/2026) trong kho — cùng một chuỗi demo "giao việc lớn, mơ hồ cho agent", nhưng usaciv là lần đầu agent phải tự gom dữ liệu từ nhiều nguồn thay vì xử lý một danh sách có sẵn (TristanTube, 07/11/2026, là một bài cùng chuỗi nhưng chưa có note trong kho).

## 5. Nguồn

- Post gốc: https://x.com/karpathy/status/2125779541952246039 — Andrej Karpathy (@karpathy), X post 26/11/2026, 02:31:52 UTC (xác minh 2 cách: status-ID snowflake → 02:31:52 UTC; fxtwitter API created_at "Thu Nov 26 02:31:52 +0000 2026"). Toàn văn post lấy nguyên văn qua fxtwitter API ngày 30/11/2026; đính kèm duy nhất là video trailer 30 giây do Claude làm.
- Bản đồ: https://karpathy.ai/usaciv/ — "usaciv — the United States as a strategy game"; source code lấy từ menu help ("?") trong app.
- CellCog: https://cellcog.ai/blog/karpathy-claude-civilization-map/ — đọc toàn văn; bảng số liệu đối chiếu khớp post gốc; trích reply "regular sub" (03:01 UTC 26/11/2026).
- FourWeekMBA: https://fourweekmba.com/ai-karpathy-had-claude-build-a-civilization-map-of-the-us/ — đọc toàn văn; đã mở site và mô tả title + màn hình chờ "Surveying the land".
- CivFanatics: https://civfanatics.com/2026/11/26/karpathy-turns-the-real-usa-into-a-civilization-map/ — trích nguyên văn phần đầu post, đối chiếu số liệu.
- AI Timeline: https://aitimeline.news/en/English-Topics/2026-11-27-X%E8%8B%B1%E6%96%87%E7%83%AD%E7%82%B9%E9%80%89%E9%A2%98%E7%AE%80%E6%8A%A5/ — xác minh Almanac trên site liệt kê đủ 31 nguồn kèm vintage, license, hash.
- Bài liên quan cùng tác giả trong kho: "HackerTube" (giao việc lớn mơ hồ cho agent, 43 triệu comments → 6.454 video, ~2 giờ), "Agentic engineering" (agent workflow thành default của professional kèm oversight), "I've never felt this much behind as a programmer" (nghề lập trình đang bị refactor).
- Tài liệu nguồn biên soạn: `sources/usaciv-karpathy-2026-11-26-source-material.txt` (12.660 byte, toàn văn post + đối chiếu 3 nguồn + các điểm chưa xác minh).
