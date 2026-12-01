---
title: "Your prompts should feel a little delusional"
author: "Lauren Tan"
source_url: "https://x.com/poteto/status/2126754224843473374"
date_read: 2026-12-01
topic: loop-va-dieu-phoi
source: lauren-tan
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Your prompts should feel a little delusional

## 1. Tóm tắt

Post X của Lauren Tan (@poteto), 28/11/2026 — một trong hai đồ mới duy nhất trong cửa sổ 28/11–01/12/2026 — với một luận điểm duy nhất, gói trong bốn ví dụ: prompt giao cho agent nên "cảm thấy hơi hoang tưởng một chút" (your prompts should feel a little delusional). Bốn bullet: "make this 100x faster" (làm nhanh hơn 100 lần); "delete half the codebase without breaking anything" (xoá nửa codebase mà không làm hỏng gì); "turn every bug we've ever fixed into a property test" (biến mọi bug từng sửa thành property test); "find all implicit invariants, formally prove them or find counterexamples" (tìm mọi invariant ẩn, chứng minh hình thức hoặc tìm counterexample). Post lan truyền mạnh — hơn 3,2 triệu lượt xem, 32 nghìn lượt thích, 26 nghìn bookmark (số liệu tại thời điểm đọc, 01/12/2026) — và một skill cộng đồng đã được đặt tên theo nó (be-delusional). Đây là bài ngắn nhất trong kho về số từ gốc, nhưng là một trong những bài được bookmark nhiều nhất: người ta lưu lại để dán vào coding agent vào sáng thứ Hai.

Nhận xét thêm: bài này là nửa còn lại của cặp bài "tham vọng + kiểm chứng" — Pt. 2 của pstack dạy cách giám sát agent thông minh hơn mình, bài này dạy cách đặt mục tiêu đủ lớn để agent có cái mà giám sát. Đọc kèm note "The Complete Guide to pstack, Pt. 2" sẽ thấy rõ quan hệ: Pt. 2 cho công cụ (indirect prompt, /architect, multi-phase planning), bài này cho thái độ (đừng xin ít hơn thứ bạn thực sự muốn).

## 2. Ý chính

**Tham vọng là thứ tự tìm kiếm, không phải lời hứa.** Một prompt nhỏ như "fix the login bug" chỉ cho ra một fix nhỏ. Một prompt lớn như "make this 100x faster" ép agent nhìn lại toàn bộ hình dạng của hệ thống: thời gian đi đâu, layer nào lặp lại công việc, feature nào không ai gọi tới. Bạn không thực sự kỳ vọng 100x — bạn đang bảo agent ngừng đánh bóng và bắt đầu đặt câu hỏi. (Diễn giải này theo bài phân tích trên Medium của Theo James; xem mục Nguồn.)

**"Make this 100x faster" — ép agent suy nghĩ lại kiến trúc.** Thay vì xin vài tối ưu nhỏ, mục tiêu cực đoan bắt agent xem xét lại thuật toán, phép tính dư thừa, pattern cấp phát bộ nhớ. Kể cả khi kết quả cuối cùng chỉ là 3x hay 5x, hướng tìm kiếm đã khác hoàn toàn so với việc xin "làm nhanh hơn một chút".

**"Delete half the codebase without breaking anything" — ép agent tìm code chết.** Nhiệm vụ xoá code khó hơn viết code: agent phải phân biệt code nào còn sống, code nào chỉ còn vì lịch sử, và code nào trông thừa nhưng thực ra là guard cho một sự cố cũ. Câu "without breaking anything" chỉ có nghĩa là "không làm hỏng thứ test nhìn thấy được" — agent sẽ giữ lời hứa đó một cách hoàn hảo và vẫn có thể phá thứ bạn quan tâm mà test không bao quát. (Cảnh báo này theo bài phân tích trên Medium; xem mục Nguồn.)

**"Turn every bug we've ever fixed into a property test" — biến lịch sử bug thành hàng rào.** Property test khác unit test ở chỗ nó không kiểm tra vài input cố định mà kiểm tra một tính chất trên rất nhiều input sinh ngẫu nhiên, kể cả edge case bạn chưa từng nghĩ tới. Mỗi bug từng sửa là một tính chất đã từng bị vi phạm — biến nó thành property test nghĩa là lần sau bug tương tự không thể quay lại âm thầm. Đây là bullet có lịch sử phong phú nhất trong bốn bullet: property-based testing bắt đầu từ QuickCheck, thư viện Haskell của Koen Claessen và John Hughes. (Theo bài phân tích trên Medium; xem mục Nguồn.)

**"Find all implicit invariants, formally prove them or find counterexamples" — yêu cầu mạnh nhất trong bốn bullet.** Invariant là điều kiện phải luôn đúng trong suốt quá trình chạy. Codebase nào cũng đầy invariant ẩn mà không ai viết ra — và prompt này yêu cầu agent đào chúng lên, rồi giải quyết dứt điểm bằng chứng minh hoặc bằng counterexample. Không đoán mò nữa: hoặc chứng minh được, hoặc tìm ra ví dụ phản bác.

**Hai trong bốn bullet là lưới an toàn, không phải mục tiêu.** Property test và invariant/proof không phải thứ bạn "đạt được" rồi xong — chúng là hàng rào viết ra thành lời. Đặt chúng trước, rồi mới xin 100x hay xoá nửa codebase: thứ tự đúng là chạy các prompt "hiểu" trước (invariant, property test), rồi mới chạy các prompt "đổi" (nhanh hơn, nhỏ hơn). (Gợi ý thứ tự này theo bài phân tích trên Medium và blog ManiG; xem mục Nguồn.)

**Bản tiếp nối ngay hôm sau: "empirical(ly)" là đối trọng của "delusional".** Ngày 29/11/2026, Lauren đăng thêm một post riêng (status 2127183911050690606): "it's kind of a cheat code to sprinkle in 'empirical(ly)' into your prompts" — rắc từ "empirical" vào prompt: be empirical, prove empirically. Mục tiêu tham vọng phải đi kèm bằng chứng đo được: định nghĩa thành công, thu thập evidence, cho thấy phần còn chưa chắc chắn. Đây là post khác, không thuộc post 28/11, nhưng là nửa còn lại của cùng một lời khuyên.

**Addy Osmani hưởng ứng: phiên bản tham vọng hơn "có thể khả thi hơn bạn nghĩ".** Addy Osmani bình luận rằng phiên bản tham vọng hơn 10–100 lần của một mục tiêu "may be more achievable with today's models than you think" (theo bản tin mer.vin tổng hợp; xem mục Nguồn). Cùng một thái độ với bài "The 70% problem" của chính Addy: đừng xin ít hơn thứ bạn thực sự muốn chỉ vì nghĩ model không làm được.

## 3. Áp dụng thế nào

1. **Chọn một bullet mỗi phiên, không cả bốn cùng lúc.** Mỗi bullet là một hướng tìm kiếm khác nhau; chạy cả bốn cùng lúc sẽ cho ra một diff khổng lồ không review nổi.
2. **Định nghĩa thanh proof trước khi chạy.** Với "100x faster": benchmark nào chứng minh? Với "delete half": test suite nào, cộng thêm smoke test thủ công trên flow thật? Với invariant: proof hay counterexample được chấp nhận ở dạng nào? Không có thanh proof, "delusional" chỉ là xin bừa.
3. **Chạy prompt "hiểu" trước prompt "đổi".** Biến bug cũ thành property test trước, liệt kê invariant trước — rồi mới xin nhanh hơn hay nhỏ hơn. Hàng rào phải đứng trước khi bạn bắt đầu phá.
4. **Kiểm tra "without breaking anything" bằng usage thật, không chỉ test.** Chạy flow người dùng thật hay click lung tung, đọc error message, kiểm tra state rối — vì test chỉ thấy thứ test được viết ra để thấy.
5. **Ghép với "empirically".** Sau mỗi prompt delusional, thêm yêu cầu đo đạc: "prove empirically" — số liệu, benchmark, so sánh trước/sau, và phần còn chưa chắc chắn. Đây là cách Lauren tự cân bằng lời khuyên của mình một ngày sau đó.
6. **Dùng làm bài test cho agent mới.** Giao cùng một prompt delusional cho hai setup khác nhau (model khác, skill khác) và so sánh: setup nào tìm ra được invariant thật, setup nào chỉ xoá code bừa. Prompt này là thước đo tốt vì nó phơi bày cả khả năng lẫn sự cẩu thả.

## 4. Giới hạn

- **Post không đưa ra kết quả nào.** Không có bằng chứng nào trong post hay trong thread chứng minh một lần tăng tốc 100x thực sự xảy ra. Mọi con số "100x" và "một nửa" đều là mục tiêu tu từ, không phải kết quả đo được.
- **"Without breaking anything" là lời hứa agent không thể giữ trọn.** Test chỉ bao quát thứ đã được viết ra; guard tồn tại vì một sự cố hai năm trước có thể bị xoá mà không test nào kêu lên. Xoá code theo prompt này mà không review thủ công là rủi ro thật.
- **Chứng minh hình thức cho toàn bộ codebase là không thực tế.** Tìm và chứng minh mọi invariant ẩn là công việc tốn kém; trong thực tế chỉ áp dụng được cho phần critical path, không phải toàn bộ codebase. Prompt này có giá trị như hướng tìm kiếm, không phải như checklist phải hoàn thành 100%.
- **Số liệu engagement thay đổi theo thời gian.** Lượt xem (3.222.406), thích (32.541), bookmark (26.049), repost (1.844), trả lời (1.028) là số liệu từ fxtwitter API tại thời điểm đọc 01/12/2026; các nguồn phụ ghi nhận con số thấp hơn vì đọc sớm hơn (ví dụ Medium ghi ~1,77 triệu lượt xem, ~24.100 lượt thích).
- **Post follow-up "empirical(ly)" ngày 29/11 là post riêng** (status 2127183911050690606), không phải phần của post 28/11 — note này đưa vào vì nó là đối trọng trực tiếp, nhưng đừng trích nó như nội dung của post gốc.
- **Các diễn giải về "tại sao prompt lớn lại hiệu quả" và "thứ tự chạy" đến từ bài phân tích thứ cấp** (Medium, blog ManiG), không phải lời của Lauren — note đã ghi rõ nguồn cho từng điểm.

## 5. Nguồn

- Post gốc trên X: https://x.com/poteto/status/2126754224843473374 — Lauren Tan (@poteto), 28/11/2026 19:04:55 UTC; toàn văn: "your prompts should feel a little delusional / • make this 100x faster / • delete half the codebase without breaking anything / • turn every bug we've ever fixed into a property test / • find all implicit invariants, formally prove them or find counterexamples". Không có hình hay media đính kèm.
- Mirror fxtwitter API: https://api.fxtwitter.com/poteto/status/2126754224843473374 — toàn văn khớp nguyên văn; ngày đăng xác minh 2 cách (created_at 28/11/2026 19:04:55 UTC + giải mã status ID bằng snowflake → 28/11/2026 19:04:55 UTC).
- Grok Bot Daily (thedaily.fm), 29/11/2026 — trích nguyên văn toàn bộ post kèm timestamp và status ID, khớp từng chữ với fxtwitter.
- Blog ManiG, "Delusional Prompts: Why AI Agents Need Bigger Asks" — trích nguyên văn bốn bullet, ghi ngày 28/11/2026, và nhận xét hai trong bốn bullet là safety net.
- Medium (Theo James), "Claude Code Prompts: Big Asks Fail Without the Why" — trích nguyên văn bốn bullet; phân tích "tham vọng là thứ tự tìm kiếm", cảnh báo "without breaking anything" chỉ nghĩa là thứ test nhìn thấy được, lịch sử QuickCheck, và gợi ý thứ tự chạy (prompt hiểu trước prompt đổi). Đây là phân tích thứ cấp, không phải lời của Lauren.
- mer.vin, 29/11/2026 — ghi nhận Addy Osmani hưởng ứng: phiên bản tham vọng hơn 10–100 lần của một mục tiêu "may be more achievable with today's models than you think".
- Post follow-up của Lauren Tan, 29/11/2026 (status 2127183911050690606): "it's kind of a cheat code to sprinkle in 'empirical(ly)' into your prompts — be empirical, prove empirically" — post riêng, xem mục 2.
- Skill cộng đồng "be-delusional" (AI Primer) — lấy cảm hứng trực tiếp từ post này; ghi nhận mức độ lan toả, không dùng làm nguồn nội dung.
