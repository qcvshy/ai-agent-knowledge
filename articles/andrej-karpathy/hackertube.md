---
title: "HackerTube"
author: "Andrej Karpathy"
source_url: "https://karpathy.bearblog.dev/hacker-tube/"
date_read: 2026-11-21
topic: loop-va-dieu-phoi
source: andrej-karpathy
type: pattern
applies_to: [greenfield, solo]
tool: [Claude Code]
status: distilled
---

# HackerTube

## 1. Tóm tắt

Bài viết ngắn trên blog của Karpathy (31/10/2026) là nhật ký một "weekend hack": tối thứ Sáu 11 giờ đêm, chán ngán YouTube đầy thumbnail phóng đại và gợi ý tệ, ông giao cho Claude Code (Opus 5.5) nhiệm vụ xây một YouTube clone chỉ gồm những video được người dùng Hacker News giới thiệu đi giới thiệu lại — và khoảng 2 giờ sau, **HackerTube** (hackertube.org) đã chạy: 6.454 video qua 150 chủ đề, lọc ra từ toàn bộ comment Hacker News 2007–2026. Ông gần như không động vào code hay terminal: việc tay duy nhất là tạo API key Google Cloud, bật một VPS và mua tên miền — còn lại agent tự làm hết, kể cả deploy, bảo mật và tối ưu. Đây là bản cập nhật thực địa cho bài "Vibe coding MenuGen" (04/2025): cùng một dạng app, nhưng lần này phần "đưa lên production" vốn ngốn hết thời gian đã được agent tự xử lý trong ~2 giờ.

## 2. Ý chính

**Khởi đầu: YouTube không còn xem được.** Tối thứ Sáu 11 giờ, mệt, mở YouTube định xem gì đó thì thấy "an enshittified wall of slop" — thumbnail phóng đại quá mức, gợi ý toàn những chủ đề cũ lặp đi lặp lại, nội dung tệ. Thuật toán đó có thể hợp với người dùng internet trung vị, nhưng không hợp với ông. Sáng thứ Bảy, ông giao việc cho Opus 5.5: viết một YouTube clone của riêng mình, dựa trên những video đã được giới thiệu trên Hacker News.

**Pipeline: từ toàn bộ comment HN xuống 6.454 video.** Opus tải toàn bộ comment Hacker News (dataset công khai trên Hugging Face), lọc, rồi chạy Sonnet duyệt từng comment trong một Workflow (tính năng của Claude Code) để loại spam và nội dung kém, cuối cùng giữ lại ~40.000 comment giới thiệu một video YouTube. Kết quả: 6.454 video được vài người trên HN giới thiệu, từ 2007–2026, chia thành 150 chủ đề. Sau đó agent bọc lại bằng giao diện kiểu YouTube, lấy tên miền, đẩy lên VPS, bảo mật, harden, tối ưu — và xong.

**HackerTube có gì khác YouTube.**
- Chỉ chứa nội dung chất lượng — video phải được cộng đồng HN giới thiệu lặp lại mới có mặt.
- Dùng thumbnail ở khung hình 50% của video thay vì thumbnail do người đăng tải lên — tạm biệt mặt hốt hoảng và mũi tên đỏ.
- Gợi ý ForYou tùy chỉnh mà không cần tài khoản người dùng, state chỉ lưu trong browser session local.
- Có keyboard shortcuts.
- Có export toàn bộ dữ liệu của site để người dùng đưa cho agent của mình và tự tạo một phiên bản tương tự.

**"Tôi chỉ nói chuyện với Claude, còn lại nó làm hết."** Trong phần EDIT bổ sung, ông mô tả cách làm việc hiện tại: dùng Claude Code (desktop app cho Mac), model mặc định Opus 5.5 ở mức Medium effort. Ông không còn làm gì giống engineering truyền thống nữa — không đọc/viết code, không gõ lệnh trong terminal — chỉ nói chuyện với Claude và để nó làm mọi thứ. Việc tay duy nhất trong lần này: 1) tạo API key từ Google Cloud UI để query metadata video trên YouTube, 2) bật một VPS, 3) mua tên miền. Ông làm mấy việc tay đó xen kẽ trong lúc Claude đang làm việc thật, nên vẫn có cảm giác như làm việc nhóm. Khi VPS đã lên, ông đưa IP cho Claude và bảo nó update, deploy, secure, harden, optimize code — và nó làm toàn bộ.

**Thời gian: ~2 giờ.** "This takes ~2 hours now. I can breathe again. Thank you Opus 5.5 <3."

![Trang chủ HackerTube — lưới video tuyển từ gợi ý lặp lại của Hacker News](assets/hackertube/fig-a-hackertube-homepage.webp)

[Ảnh chụp màn hình trang chủ HackerTube: thanh trên cùng có logo HackerTube (nút play màu cam, chữ "Hacker" đen, "Tube" cam), ô Search, biểu tượng "?" và mặt trăng (dark mode); dưới đó là các chip lọc — "All" (đang chọn), "Tech pioneers & interviews", "Satire & parody", "Film & TV clips", "Media, journalism & propaganda", "Stand-up & sketch comedy". Sidebar trái: Home, Liked, History, Watch later, Settings, rồi mục Explore với số lượng video theo chuyên mục (Arts, Comedy, Music… 1.731; Software Engineering… 1.604; Politics, History & So… 1.425…). Lưới video 3 cột × 2 hàng, mỗi video dùng thumbnail là khung hình ở giữa video (50%) thay vì thumbnail do người đăng chọn: "The Physics and Philosophy of Time - with Carlo Rovelli" (The Royal Institution, 1.4M views); "The economics of open source by C J Silverio | JSConf EU 2019" (JSConf, 92K views); "Russ Hanneman — Silicon Valley S2" (Brettski889, 454K views); "Who's faster around London: a taxi driver or a GPS?" (Tom Scott plus, 3.5M views); "Fatboy Slim - The Rockafeller Skank" (Top 2000 a gogo, 523K views); "The $200M Machine that Prints Microchips: The EUV Photolithography System" (Branch Education, 2.4M views).]

*Hình gốc từ bài viết trên blog của tác giả (https://bear-images.sfo2.cdn.digitaloceanspaces.com/karpathy/image-2.webp, 1200×680). Hình cho thấy đúng "sản phẩm": một trang video kiểu YouTube nhưng nội dung được tuyển từ gợi ý lặp lại của HN, thumbnail trung thực (khung hình giữa video) thay vì thumbnail câu view. Lưu ý: tên đầy đủ của các chuyên mục ở sidebar, chip lọc ngoài cùng bên phải và chữ phủ trên thumbnail video 6 ("Photoresist", bị che một phần) không đọc được chắc chắn trong hình. File ảnh đã tải về `assets/hackertube/fig-a-hackertube-homepage.webp` (89.176 byte) và nhúng ở trên; nội dung hình đã đối chiếu trực tiếp với file đã tải ngày 21/11/2026.*

Nhận xét thêm: bài này là "bằng chứng thực địa" cho thấy ranh giới mà bài "Vibe coding MenuGen" vẽ ra tháng 04/2025 — prototype nhanh nhưng production nặng nhọc — đã dịch chuyển rất nhanh chỉ sau ~18 tháng: cùng một dạng app web đầy đủ (UI, dữ liệu, deploy, bảo mật), nhưng lần này agent tự lo cả chặng production. Nhận xét thêm: con số "~40.000 comment" và "6.454 video / 150 chủ đề" là số tác giả nêu trong bài; bài đăng trên X cùng ngày của ông nói 43 triệu comment HN đã được lọc — con số đó không có trong bài blog, nên note này chỉ dùng số trong bài blog.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Khi muốn một tool "chỉ dành cho mình", thử định nghĩa nó bằng dữ liệu sẵn có thay vì viết từ đầu:** xác định một nguồn tín hiệu chất lượng mà cộng đồng đã tạo ra (như comment HN giới thiệu video), rồi giao cho agent nhiệm vụ lọc + trình bày lại — thay vì tự thiết kế thuật toán gợi ý hay tự viết UI từ con số 0.
- [ ] **Bước 2 — Giao cả chặng production, không chỉ prototype:** khi giao việc cho agent, liệt kê rõ cả deploy, domain, server, bảo mật và tối ưu trong cùng một nhiệm vụ — như Karpathy đưa IP VPS rồi bảo agent "update, deploy, secure, harden and optimize" — thay vì chỉ nhờ viết code rồi tự lo phần còn lại.
- [ ] **Bước 3 — Giữ lại cho mình đúng 3 việc tay không giao được cho agent:** API key phải tạo bằng tay trên giao diện web của nhà cung cấp, bật máy chủ, và mua tên miền — chuẩn bị sẵn 3 việc này trước khi giao việc để agent không bị kẹt chờ.
- [ ] **Bước 4 — Dùng "tiêu chí cộng đồng lặp lại" làm bộ lọc chất lượng thay cho thuật toán gợi ý:** nếu một nội dung được nhiều người khác nhau giới thiệu lặp lại qua thời gian dài (vài người, nhiều tháng/năm), đó là tín hiệu chất lượng mạnh và rẻ hơn nhiều so với việc xây hệ thống ranking riêng.
- [ ] **Bước 5 — Thiết kế để người dùng tự nhân bản được:** xuất dữ liệu của sản phẩm kèm hướng dẫn ngắn để người khác đưa cho agent của họ và tạo bản của riêng mình — như HackerTube export toàn bộ dữ liệu kèm DATA.md cho agent — vì đó vừa là tính năng, vừa là cách sản phẩm lan truyền.
- [ ] **Bước 6 — Đo lại ranh giới vibe coding sau mỗi lần model mới ra:** những gì tháng 04/2025 còn là "chưa phù hợp cho thứ quan trọng" thì tháng 10/2026 đã làm được trong ~2 giờ — trước khi kết luận một việc "agent chưa làm được", kiểm tra lại bằng model và tool mới nhất thay vì dựa vào trải nghiệm cũ.

## 4. Giới hạn

- Bài viết là nhật ký một weekend hack, không phải hướng dẫn kỹ thuật chi tiết — không có prompt, không có cấu trúc Workflow Sonnet, không có số liệu chi phí (token, tiền API YouTube, tiền VPS) hay thời gian từng chặng; con số "~2 giờ" bao gồm cả thời gian ông làm việc tay xen kẽ.
- Kết quả phụ thuộc nặng vào nguồn tín hiệu Hacker News: site phản ánh gu của cộng đồng HN (nhiều talk và kỹ thuật, ít lĩnh vực khác) và là snapshot — không có video mới trừ khi tác giả refresh lại dữ liệu.
- Site chạy bằng Google API key và một VPS do tác giả quản lý — key có thể bị thu hồi, VPS có thể sập; đây là demo cá nhân, không phải dịch vụ có cam kết vận hành.
- Trải nghiệm "chỉ nói chuyện với Claude" của tác giả dựa trên Claude Code desktop app cho Mac + Opus 5.5 (Medium effort) cuối tháng 10/2026 — model, tool và giá có thể đã thay đổi; người dùng tool khác có thể không tái hiện được y hệt.

## 5. Nguồn

- Bài gốc: https://karpathy.bearblog.dev/hacker-tube/
- Tác giả: Andrej Karpathy
- Ngày đọc: 2026-11-21
- Ngày đăng bài gốc: 2026-10-31
- Bài đăng trên blog cá nhân của tác giả (Bear Blog). Site: https://hackertube.org. Dataset comment HN: open-index/hacker-news trên Hugging Face (link trong bài gốc). Bài liên quan cùng tác giả trong kho: "Vibe coding MenuGen" (ranh giới vibe coding tháng 04/2025 mà bài này cập nhật), "2025 LLM Year in Review" (mục vibe coding và agent sống trên máy local), "Sequoia Ascent 2026 summary" (agentic engineering và hạ tầng agent-native).
