---
title: "9 Things People Get Wrong With /grill-me and /grill-with-docs"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/things-people-get-wrong-with-grill-me-and-grill-with-docs"
date_read: 2026-11-30
topic: loop-va-dieu-phoi
source: matt-pocock
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# 9 Things People Get Wrong With /grill-me and /grill-with-docs

## 1. Tóm tắt

Skill `/grill-with-docs` đã trở thành lựa chọn thay thế plan mode phổ biến trong agent workflow: nó hỏi bạn liên tục cho đến khi hai bên đạt shared understanding về thứ sắp build. Nhưng cách dùng này đòi hỏi chính người dùng phải có kỹ năng lập kế hoạch — skill không thay thế kỹ sư mà hỗ trợ họ.

Bài viết trên AI Hero của Matt Pocock (đăng 25/05/2026) liệt kê 9 lỗi thường gặp nhất khi dùng `/grill-me` và `/grill-with-docs`: trả lời câu hỏi sai độ phân giải, scope quá lớn, quá thụ động hoặc grill mãi không code, xóa context sau buổi grill, dùng model yếu để grill, và không grill song song. Nắm được các lỗi này thì buổi grill cho ra thiết kế dùng được thay vì một phiên hỏi đáp kéo dài rồi bỏ đi.

## 2. Ý chính

**Lỗi 1 — Trả lời câu hỏi high-fidelity trong lúc grill.** Không phải câu hỏi nào cũng grill được. Câu hỏi low-fidelity không cần prototype hay hình ảnh chi tiết để trả lời ("URL của route này nên là gì?") thì grill được; câu hỏi high-fidelity cần nhìn kỹ, cần prototype ("UI này nên có cảm giác thế nào khi dùng?", bố cục form field chia nhiều trang hay một form khổng lồ) thì không. Gặp câu hỏi không grill được thì dùng handoff pattern: tiếp tục grill các câu low-fidelity ở session đầu (session xanh), handoff sang một session prototype riêng để build thử cho hiểu rõ, rồi hand back về session grill ban đầu để tiếp tục. Sơ đồ trong bài vẽ đúng vòng này: **grill → prototype → grill lại**, và ghi tên file handoff là `handoff.md` (đi) và `handoff-2.md` (về).

**Lỗi 2 — Scope quá lớn: câu hỏi high-fidelity ẩn.** Scope càng lớn, càng nhiều câu hỏi high-fidelity chưa lộ ra. Lên kế hoạch cho nhiều ngày làm việc mà chưa có nền tảng đã chạy được thì kết quả thường kém, vì cứ plan vào tương lai thay vì build trên thứ mình biết là chạy được.

**Lỗi 3 — Scope quá lớn: chạm dumb zone của context window.** Bắt đầu với context window gần như trống, nhưng grill mãi thì sẽ chạm "dumb zone" của model — khoảng 120k token với hầu hết model state-of-the-art, theo ước lượng của tác giả. Qua ngưỡng đó, quan hệ attention bị căng và model bắt đầu ra quyết định tệ hơn. Cách sửa: nhờ agent chia scope lớn thành các chunk nhỏ có thể grill được rồi grill từng chunk riêng, giữ mình trong "smart zone" và tránh chạm tường context giữa buổi.

**Lỗi 4 — Quá thụ động.** Grilling là conversation, không phải interview. Agent hỏi, nhưng chính bạn phải xác định mình đang đi đâu, hiểu scope, giữ nhịp và lái chủ động. Quá thụ động thì agent sẽ hỏi tới 540 câu và làm scope nổ tung với những thứ low-fidelity không đáng.

**Lỗi 5 — Quá chủ động: grill mãi không code (over-grilling).** Đầu kia của phổ là grill liên tục về chi tiết low-fidelity trong khi lẽ ra phải viết code rồi. Chỉ plan mà không build là grill quá mức. Điểm giữa đúng là: tham gia lái buổi grill một cách chủ động, đồng thời biết lúc nào dừng plan để bắt đầu implement.

**Lỗi 6 — Xóa context sau buổi grill.** Buổi grill tạo ra một artifact cực kỳ giá trị: một context window đầy quyết định thiết kế — hàng trăm lựa chọn (tính bằng token) về cách hệ thống nên hoạt động, theo cách diễn đạt của bài gốc. Còn budget context thì implement luôn trong cùng session, không cần handoff. Sắp hết context thì tạo PRD bằng skill `/2PRD` làm handoff artifact. Tuyệt đối không xóa context rồi bắt đầu lại chỉ để viết PRD — đó là vứt đi toàn bộ công việc thiết kế; mọi quyết định trong buổi grill đều phải trở thành code hoặc được ghi lại trong artifact handoff.

**Lỗi 7 — Dùng model "dumb" để grill.** Khi grill, bạn dựa vào hai nguồn tri thức: contextual (file bạn đưa, prompt, kết quả tool — rất đáng tin, quan trọng ở phase implement) và parametric (training data và parameters của model — kém tin hơn nhưng sáng tạo, quan trọng ở phase grill). Grilling cần parametric knowledge để model gợi ý những điều bạn chưa nghĩ tới — nếu bạn đã nghĩ tới thì bạn đã đưa vào context rồi. Model yếu sẽ không cho ý tưởng hay. Cần model frontier lớn, nhiều parameters để có câu hỏi gợi mở và gợi ý sáng tạo; còn lúc implement thì dùng model nhỏ hơn cũng được vì thông tin lúc đó chủ yếu đã nằm trong context.

**Lỗi 8 — Không grill song song.** Kỹ thuật đơn giản mà hiệu quả: grill nhiều session cùng lúc. Đang grill ở session A, agent hỏi bạn một câu, bạn trả lời; trong lúc agent suy nghĩ thì chuyển sang session B trả lời câu hỏi ở đó; session A xong thì quay lại — giống như quản lý hai thread Slack cùng lúc, không phải context-switch nặng. Lợi ích: gấp đôi throughput, làm được nhiều planning hơn trong cùng thời gian, nhiều quyết định thiết kế chảy song song. Hầu hết mọi người xử lý thoải mái tối đa hai session; nếu một session đang chạy task dài như research thì có thể lên ba.

**Lỗi 9 — Tiền đề: coi skill như thay thế kỹ sư, và thiếu kỹ năng lập kế hoạch.** Phần mở đầu của bài đặt hai tiền đề cho toàn bộ hướng dẫn: các skill này không thay thế engineer mà được thiết kế để hỗ trợ bạn, và grilling hiệu quả đòi hỏi chính bạn phải có planning skills. Coi skill như người thay mình quyết định — thay vì công cụ giúp mình quyết định tốt hơn — là lỗi gốc mà 8 lỗi trên chỉ là biểu hiện.

Nhận xét thêm: bài này là phần thực hành cụ thể cho hai ý đã có trong kho — note "AI Skills with Matt Pocock" (tập Pragmatic Engineer) kể nguồn gốc grill-me và khái niệm smart zone/dumb zone, còn note "An Introduction To Plan Mode" giải thích plan mode mà /grill-with-docs đang thay thế. Nhận xét thêm: dumb zone ~120k token ở đây và smart zone ~150k token đầu trong tập Pragmatic Engineer là hai cách khung khác nhau từ hai nguồn khác nhau, không phải cùng một ngưỡng — đừng gộp thành một con số.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Chọn scope nhỏ trước khi grill:** nếu scope lớn, nhờ agent chia thành các chunk nhỏ có thể grill được rồi grill từng chunk riêng, thay vì grill một mạch nhiều ngày làm việc.
- [ ] **Bước 2 — Phân loại câu hỏi theo fidelity:** câu low-fidelity ("URL route này là gì?") thì trả lời ngay trong session; câu high-fidelity ("UI này nên có cảm giác thế nào?") thì dừng lại, handoff sang session prototype riêng (ghi `handoff.md`), build thử cho hiểu rồi hand back (`handoff-2.md`) về session grill.
- [ ] **Bước 3 — Lái chủ động, có điểm dừng:** trong buổi grill, tự xác định hướng đi và scope, giữ nhịp câu hỏi; khi đã đủ quyết định thiết kế thì dừng plan và bắt đầu code, đừng grill thêm chi tiết low-fidelity.
- [ ] **Bước 4 — Giữ lại context sau buổi grill:** còn budget thì implement luôn trong cùng session; sắp hết thì tạo PRD bằng skill PRD (`/2PRD` theo text bài — kiểm tra tên hiện tại, xem Giới hạn) làm handoff artifact; không bao giờ xóa context rồi bắt đầu lại chỉ để viết PRD.
- [ ] **Bước 5 — Chọn model theo phase:** dùng model frontier lớn để grill (cần parametric knowledge); chuyển sang model nhỏ hơn, rẻ hơn khi implement (thông tin đã nằm trong context).
- [ ] **Bước 6 — Grill song song:** mở hai session grill cùng lúc, trả lời xen kẽ trong lúc agent ở session kia đang suy nghĩ; thêm session thứ ba chỉ khi một session đang chạy task dài như research.

## 4. Giới hạn

- Bài không đánh số 9 lỗi trong text — text trình bày thành 6 khối nội dung. Bản chắt lọc tách scope quá lớn thành 2 vấn đề, tách thụ động/chủ động quá mức thành 2 lỗi, và lấy tiền đề ở phần mở đầu làm mục 9; cách đếm này là của bản chắt lọc để khớp với tựa bài, không phải cấu trúc đánh số của bài gốc.
- 8 hình trong bài đã đọc toàn bộ ngày 30/11/2026: đều là video still minh họa (slide + tác giả nói), không có diagram dữ liệu nào cần nhúng. Chỉ hai hình bổ sung chi tiết ngoài text: hình handoff ghi tên file `handoff.md` / `handoff-2.md`, và hình PRD ghi `/to-prd`.
- Mâu thuẫn tên skill PRD: text bài viết `/2PRD`, hình 5 trong bài ghi `/to-prd` — chưa xác minh tên hiện tại trong repo mattpocock/skills; kiểm tra trước khi dùng.
- "540 câu hỏi" là con số minh họa của tác giả cho trường hợp quá thụ động; bản tóm tắt yedapo viết "500-question loops" — hai con số không khớp nhau, đều không phải thống kê.
- Dumb zone khoảng 120k token là ước lượng của tác giả cho "most state-of-the-art models", không phải ngưỡng đo được; smart zone ~150k token đầu trong tập Pragmatic Engineer là cách khung khác từ nguồn khác, không đồng nhất với dumb zone.
- Bài đăng 25/05/2026 — các skill `/grill-me`, `/grill-with-docs` và tên skill PRD có thể đã đổi kể từ đó; kiểm tra repo mattpocock/skills hiện tại trước khi áp dụng nguyên văn.
- Bài chỉ nói về `/grill-me` và `/grill-with-docs` trong Claude Code; không nói về các skill phỏng vấn khác hay về plan mode (xem note "An Introduction To Plan Mode" trong kho).

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/things-people-get-wrong-with-grill-me-and-grill-with-docs — đăng 25/05/2026 (Published: 2026-05-25T13:34:56.674Z). Đọc toàn văn ngày 30/11/2026 (178 dòng, gồm text, 2 bảng và 8 hình).
- 8 hình trong bài đã đọc toàn bộ ngày 30/11/2026 (video stills; hình 1: sơ đồ handoff với `handoff.md` / `handoff-2.md`; hình 5: context window với nhãn `/to-prd`; các hình còn lại chỉ minh họa nội dung text đã có).
- Đối chiếu: yedapo summary (đọc toàn văn 30/11/2026) — khớp 4 takeaways chính và cấu trúc 4 chương; khác biệt nhỏ: "500-question" thay vì "540" trong bài gốc.
- Bài liên quan cùng tác giả trong kho: "AI Skills with Matt Pocock" (nguồn gốc grill-me, smart zone vs dumb zone), "An Introduction To Plan Mode" (/grill-with-docs thay thế plan mode), "The /implement-spec Skill" (sau khi grill xong thì implement bằng spec).
- Tài liệu nguồn biên soạn: `sources/9-things-people-get-wrong-with-grill-me-and-grill-with-docs-matt-pocock-2026-05-25-source-material.txt` (toàn văn bài gốc + ghi chú đọc 8 hình + đối chiếu yedapo).
