---
title: "Auto-grading decade-old Hacker News discussions with hindsight"
author: "Andrej Karpathy"
source_url: "https://karpathy.bearblog.dev/auto-grade-hn/"
date_read: 2026-11-28
topic: review-va-chat-luong
source: andrej-karpathy
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [ChatGPT, Claude Code]
status: distilled
---

# Auto-grading decade-old Hacker News discussions with hindsight

## 1. Tóm tắt

Bài viết ngắn trên blog của Karpathy (10/12/2025) là nhật ký một "vibe coding thought exercise": ông tình cờ đọc thread HN "Gemini Pro 3 hallucinates the HN front page 10 years from now", trong đó có comment dẫn tới trang nhất HN đúng 10 năm trước (tháng 12/2015). Đang đọc các thảo luận cũ và tự chấm điểm "prescience" (độ nhìn xa) của từng người, ông nhận ra LLM làm việc này giỏi hơn mình nhiều. Thử nghiệm bằng tay: copy một cặp bài viết + thread comment vào ChatGPT 5.1 Thinking, kết quả là một phân tích hồi tố chi tiết hơn cả cách ông chấm tay. Thế là ông vibe code cả một dự án với Opus 4.5 (khoảng 3 giờ): lấy toàn bộ 31 trang nhất tháng 12/2015 (30 bài/ngày), để GPT 5.1 Thinking phân tích từng bài, rồi trình bày kết quả thành trang web tĩnh tại https://karpathy.ai/hncapsule/ (repo karpathy/hn-time-capsule). Tổng cộng 930 LLM query, tốn khoảng $58 và khoảng 1 giờ chạy. Bài viết còn nêu hai lý do vĩ mô khiến bài tập này đáng chú ý: khả năng dự đoán tương lai là thứ có thể (và nên) rèn luyện, và "future LLMs are watching" — mọi thứ chúng ta làm hôm nay đều có thể bị soi lại chi tiết trong tương lai vì khi đó việc đó sẽ gần như "free".

## 2. Ý chính

**1. Khởi đầu: từ một thread HN tới ý tưởng chấm điểm hồi tố.** Ông đọc thread Gemini 3 hallucinate trang nhất HN 10 năm sau, rồi theo comment của Bjartr tới trang nhất HN đúng 10 năm trước (tháng 12/2015). Trong lúc đọc và tự chấm điểm các thảo luận cũ theo độ prescient, ông nhận ra LLM có thể làm việc này tốt hơn mình — và đó là lúc ý tưởng thành dự án.

**2. LLM rất hợp với việc chấm điểm hồi tố.** Thử nghiệm bằng tay: copy một cặp bài viết + thread comment vào ChatGPT 5.1 Thinking, model trả về phân tích "what people thought + what actually happened in retrospect" — đẹp, chi tiết hơn nhiều so với cách ông tự chấm tay. Đây là điểm mấu chốt của bài: task này (đọc một lượng lớn text lịch sử, đối chiếu với kết quả đã biết, đánh giá từng phán đoán) là đúng sở trường của LLM.

**3. Lý do vĩ mô thứ nhất: rèn "forward future predictor".** Ông tin rằng khả năng dự đoán tương lai là thứ hoàn toàn có thể — và nên — rèn luyện được bằng training và nỗ lực. Việc chấm điểm hồi tố chính là dữ liệu training cho kỹ năng đó: biết ai đã đúng, ai đã sai, và vì sao.

**4. Lý do vĩ mô thứ hai: "future LLMs are watching".** Ông nhắc lại tweet của chính mình: "Be good, future LLMs are watching". Mọi thứ chúng ta làm hôm nay có thể bị soi xét chi tiết trong tương lai, vì khi đó việc đó sẽ "free". Nhiều cách hành xử hiện tại ngầm dựa trên giả định "security by obscurity" — rằng không ai để ý hay không ai tổng hợp lại được. Nhưng nếu intelligence thực sự trở nên "too cheap to meter", sẽ có thể tái tạo và tổng hợp hoàn hảo mọi thứ. Kết luận của ông: "LLMs are watching (or humans using them might be). Best to be good."

**5. Vibe coding toàn bộ dự án trong khoảng 3 giờ với Opus 4.5.** Ông mô tả dự án "relatively painless", chỉ vài trục trặc nhỏ nhưng "overall very impressive". Pipeline mà code (Opus viết) thực hiện: cho một ngày, tải trang nhất gồm 30 bài; với mỗi bài, tải/parse chính bài viết và toàn bộ comment thread qua Algolia API; gói tất cả thành một markdown prompt để phân tích; gửi prompt tới GPT 5.1 Thinking qua OpenAI API; thu thập và parse kết quả; render thành các trang HTML tĩnh; host tại karpathy.ai/hncapsule/; đồng thời host toàn bộ kết quả trung gian trong thư mục `data` (file `data.zip`) để người khác chơi tiếp.

**6. Prompt 6 mục có cấu trúc, format ép buộc để parse bằng chương trình.** Prompt yêu cầu phân tích trong 6 mục: (1) tóm tắt ngắn bài viết và thread; (2) chuyện gì thực sự đã xảy ra với chủ đề này (nghiên cứu ngắn rồi tóm tắt); (3) trao giải "Most prescient" và "Most wrong"; (4) các điểm thú vị/khác đáng chú ý; (5) chấm điểm từng người cụ thể; (6) điểm interestingness 0–10 cho bài phân tích. Format được ép chặt để parse bằng chương trình: mục 5 dùng header "Final grades" rồi danh sách "name: grade (optional comment)" (ví dụ mẫu: speckx: A+, tosh: A, keepamovin: A, bgwalter: D, fsflover: F); mục 6 dùng prefix "Article hindsight analysis interestingness score:" rồi một con số. Mục đích của việc ép format: tích lũy điểm của từng tài khoản qua thời gian dài để xác định ai prescient nhất / sai nhất.

**7. Hall of Fame: bảng xếp hạng người comment prescient nhất tháng 12/2015.** Trang Hall of Fame xếp hạng các top commenter theo "imdb-style score" của grade point average. Ông chúc mừng đích danh 10 người đứng đầu: pcwalton, tptacek, paulmd, cstross, greglindahl, moxie, hannob, 0xcde4c3db, Manishearth, johncolanduoni — GPT 5.1 Thinking thấy comment của họ "very insightful and prescient". Cuộn xuống cuối bảng là "the noise of HN" — phần ồn ào quen thuộc của diễn đàn.

**8. Chi phí và tốc độ: 930 query, khoảng $58, khoảng 1 giờ.** Chạy 31 ngày × 30 bài qua GPT 5.1 Thinking nghĩa là `31 * 30 =` 930 LLM query, tốn khoảng $58 và đâu đó khoảng 1 giờ. Con số này tự nó là một dữ kiện: phân tích hồi tố một tháng dữ liệu thảo luận của cả một cộng đồng giờ chỉ tốn vài chục đô và một giờ đồng hồ.

**9. Các thread ví dụ ông thấy thú vị.** Ông liệt kê vài thread để đọc cho vui: 03/12/2015 "Swift went open source"; 06/12/2015 "Launch of Figma"; 11/12/2015 "original announcement of OpenAI"; 16/12/2015 "geohot is building Comma"; 22/12/2015 "SpaceX launch webcast: Orbcomm-2 Mission"; 28/12/2015 "Theranos struggles". Sáu thread này đều là những câu chuyện mà 10 năm sau đã có kết cục rõ ràng — đúng loại vật liệu mà phân tích hồi tố phát huy tác dụng.

**10. Ảnh hero: screenshot trang kết quả, minh họa đúng "sản phẩm".** Ảnh duy nhất trong bài là screenshot trang HN Time Capsule cho bài "Introducing OpenAI" (10/10, 1107 points, 376 comments): panel trái xếp hạng các bài trong ngày theo điểm interestingness (Introducing OpenAI 10, "How Elon Musk and Y Combinator Plan to Stop Computers from Taking Over" 9, "Dow and DuPont to merge" 7, "US to ban soaps..." 8...); panel phải là danh sách grades (visarga: A+, Geee: A, camillomiller: A, glup: A-, astrofinch: A-...) và phần tóm tắt bài viết + thread (OpenAI ra mắt tháng 12/2015 như một lab nghiên cứu AI phi lợi nhuận, $1B committed funding, các tranh luận về deep learning có dẫn tới AGI không, AI risk là "fear-mongering" hay prudence, OpenAI có thực sự vì safety hay chỉ tham gia arms race...). Ảnh không chứa kiến thức nào ngoài bài viết — nó là bằng chứng trực quan cho định dạng output của pipeline.

Nhận xét thêm: pattern ở đây là "LLM-as-judge" áp cho dữ liệu lịch sử — cùng họ với note "Verifiability" trong kho, nhưng ở chiều ngược: thay vì kiểm chứng output của agent, dùng LLM để chấm lại phán đoán của con người trong quá khứ. Nhận xét thêm: việc ép format output để parse bằng chương trình (header "Final grades", prefix điểm số cố định) là cùng một nguyên tắc với "check phải đánh giá được bằng chương trình" trong note "Loops and Graphs" của Hanako — một prompt tốt cho pipeline tự động phải cho ra output mà code đọc được, không chỉ con người đọc được.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Chọn một kho dữ liệu lịch sử mà kết quả đã biết:** comment, bài viết, quyết định thiết kế hay dự đoán cũ — bất cứ thứ gì mà "chuyện gì đã xảy ra" giờ đã rõ ràng, vì đó là điều kiện để chấm điểm hồi tố có ý nghĩa.
- [ ] **Bước 2 — Viết prompt có cấu trúc cố định và format ép buộc để parse bằng chương trình:** tóm tắt → chuyện gì đã xảy ra → giải thưởng (prescient nhất / sai nhất) → điểm thú vị → chấm điểm từng người → điểm interestingness; quy định header và prefix cố định (kiểu "Final grades", "Article hindsight analysis interestingness score:") để code tích lũy điểm tự động thay vì đọc tay từng kết quả.
- [ ] **Bước 3 — Chạy thử bằng tay một mẫu trước khi tự động hóa toàn bộ:** như Karpathy copy một thread vào ChatGPT 5.1 Thinking trước — kiểm tra chất lượng phân tích trên 1 mẫu, sửa prompt cho ổn rồi mới chạy cả nghìn query.
- [ ] **Bước 4 — Tích lũy điểm theo người/thực thể qua thời gian:** đừng chỉ xem từng bài riêng lẻ; cộng dồn điểm (kiểu imdb-style score của grade point average) để tìm pattern — ai dự đoán giỏi một cách nhất quán, ai hay sai, và chủ đề nào dễ đoán sai nhất.
- [ ] **Bước 5 — Tính chi phí trước khi ngại quy mô:** 930 query phân tích cả một tháng dữ liệu chỉ tốn khoảng $58 và ~1 giờ — với task dạng này, chạy toàn bộ thường rẻ hơn nhiều so với cảm giác ban đầu, nên đừng cắt mẫu quá nhỏ.
- [ ] **Bước 6 — Dùng phân tích hồi tố để rèn "forward predictor" của chính mình:** đọc phân tích, đối chiếu với phán đoán của mình lúc đó, ghi lại mình đã đúng/sai ở đâu và vì sao — đó chính là dữ liệu training cho khả năng dự đoán tương lai.
- [ ] **Bước 7 — Viết và làm việc như thể sẽ có người (hoặc model) đọc lại sau 10 năm:** comment, quyết định kỹ thuật, review code hôm nay đều có thể bị soi lại chi tiết khi intelligence rẻ đi — "Best to be good" không chỉ là đạo đức, mà là chiến lược danh tiếng dài hạn.

## 4. Giới hạn

- Bài viết là nhật ký một thought exercise / vibe coding project, không phải nghiên cứu có đối chứng: không có đo lường độ chính xác của việc grading, không có baseline so sánh với chấm tay hay chấm bởi người khác — điểm số chỉ là ý kiến của một model.
- Grades do GPT 5.1 Thinking tự chấm, không kiểm chứng độc lập: model có thể bịa hoặc thiên vị (thiên vị comment dài, comment của người nổi tiếng, hoặc "nhớ" kết quả đã xảy ra theo cách sai lệch). Hall of Fame là kết quả của một model, không phải chân lý.
- Phạm vi chỉ là tháng 12/2015 (31 ngày × 30 bài) trên một cộng đồng duy nhất (Hacker News, thiên về tech/startup) — không đại diện cho mọi thảo luận, và một tháng là mẫu nhỏ để kết luận ai "prescient nhất" một cách chung chung.
- Số liệu chi phí (khoảng $58, khoảng 1 giờ, 930 query) và thời gian vibe coding (khoảng 3 giờ) gắn với giá API GPT 5.1 Thinking và Opus 4.5 tháng 12/2025 — giá và model đã thay đổi, không dùng làm báo giá hiện tại.
- Ảnh hero là screenshot trang kết quả (hncapsule) — minh họa, không chứa kiến thức ngoài bài viết; file ảnh đã lưu local tại `sources/auto-grade-hn-hero-hnhero.webp` (97.062 byte, 1200×713), không nhúng vào note.
- Prompt trong bài được trích nguyên văn trong khối code — note này chỉ tóm tắt lại cấu trúc, không sao chép toàn bộ prompt; muốn dùng lại thì xem bài gốc hoặc repo karpathy/hn-time-capsule.
- Tên model gắn với thời điểm 12/2025: ChatGPT 5.1 Thinking, Opus 4.5 — hiện đã có model mới hơn; lời khuyên "dùng model mạnh nhất" vẫn đúng, tên model cụ thể đã cũ.

## 5. Nguồn

- Bài gốc: https://karpathy.bearblog.dev/auto-grade-hn/ — "Auto-grading decade-old Hacker News discussions with hindsight", Andrej Karpathy, 10/12/2025. Đọc toàn văn ngày 28/11/2026 (bản HTML lưu tại `sources/auto-grading-hn-discussions-karpathy-2025-12-10.html`, 25.883 byte; bản text đã làm sạch lưu tại `sources/auto-grading-hn-discussions-karpathy-2025-12-10.txt`, 8.483 ký tự, 151 dòng).
- Kết quả: https://karpathy.ai/hncapsule/ — HN Time Capsule (930 bài phân tích, Hall of Fame).
- Repo: https://github.com/karpathy/hn-time-capsule — code của dự án (viết bằng Opus 4.5).
- Ảnh hero: https://bear-images.sfo2.cdn.digitaloceanspaces.com/karpathy/hnhero.webp — screenshot trang kết quả "Introducing OpenAI" (10/10, 1107 points, 376 comments) với danh sách grades và summary; đã xem trực tiếp file đã tải ngày 28/11/2026 (1200×713).
- Bài liên quan cùng tác giả trong kho: "Verifiability" (Andrej Karpathy — kiểm chứng), "Vibe coding MenuGen" (Andrej Karpathy — vibe coding), "HackerTube" (Andrej Karpathy — khai thác dữ liệu Hacker News), "How I use LLMs" (Andrej Karpathy — dùng LLM hằng ngày).
- Bài liên quan cùng chủ đề trong kho: "Loops and Graphs" (Hanako — check phải đánh giá được bằng chương trình), "Agentic Code Review" (Addy Osmani — review bằng agent).
