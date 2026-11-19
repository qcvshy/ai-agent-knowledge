---
title: "Critical thinking when agents do the work"
author: "Addy Osmani"
source_url: "https://x.com/addyosmani/article/2117512471930167377"
date_read: 2026-11-19
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [solo, team]
tool: []
status: distilled
---

# Critical thinking when agents do the work

## 1. Tóm tắt

Bài viết dạng X article của Addy Osmani (03/11/2026) về điều đang mất dần khi agent làm phần lớn công việc: tư duy phản biện. Mở đầu: ngày càng ít thứ trong công việc hằng ngày bắt tác giả phải suy nghĩ phản biện, vì quá nhiều việc đã chạy qua agent. Bài viết đi dọc một phổ ba giai đoạn — cognitive offloading, deferral, cognitive surrender — và cho một bộ thực hành cụ thể để giữ lại khả năng phán đoán: sáu câu hỏi tự hỏi trước khi nhờ agent, kỷ luật verification (green check chỉ có một nghĩa duy nhất), và thói quen luyện tập hàng tuần/tháng. Bài này là bản mở rộng và thực hành hóa của bài blog "Cognitive Surrender" (tháng 5/2026, đã có trong kho) — cùng ba giai đoạn, cùng nghiên cứu Wharton của Shaw và Nave — nhưng thêm phần thực hành mới: sáu câu hỏi, supervision paradox, orchestration tax, và lịch luyện tập định kỳ.

## 2. Ý chính

**Phổ ba giai đoạn: offloading → deferral → surrender.** Tác giả mượn khung từ nghiên cứu Wharton của Steven Shaw và Gideon Nave (thuật ngữ "cognitive surrender" do hai tác giả này đặt ra):

- **Cognitive offloading** — giao việc ghi nhớ/tính toán cho công cụ, là bình thường và hữu ích.
- **Deferral** — bắt đầu giao cả phán đoán: để agent quyết thay, và chỉ xem lại khi có gì đó sai.
- **Cognitive surrender** — không còn kiểm tra nữa; chấp nhận output của AI mặc định, và tin tưởng nó nhiều hơn dù nó sai.

Điểm nguy hiểm không nằm ở giai đoạn một, mà ở chỗ trượt dần sang giai đoạn ba mà không nhận ra. *Tiêu chí thoát cho mỗi lần nhờ agent:* bạn phải nói được mình đang ở giai đoạn nào — nếu không trả lời được, mặc định là đang ở deferral hoặc surrender.

**Sáu câu hỏi tự hỏi trước khi nhờ agent.** Đây là phần thực hành cốt lõi của bài, dùng để ép bản thân suy nghĩ trước khi offload:

1. Tôi đã tự đưa ra giả thuyết (hypothesis) trước khi hỏi chưa?
2. Tôi đang nhờ nó giúp tôi suy nghĩ, hay nhờ nó suy nghĩ thay tôi?
3. Điều gì phải đúng thì kết luận này mới sai? (What would have to be true for this to be wrong?)
4. Tôi đã nghe lập luận ngược từ một góc nhìn khác chưa?
5. Tôi có dám đặt cược vào kết luận này trước mặt người sẽ phải maintain nó không?
6. Tôi đang ngừng luyện tập điều gì?

**Verification surrender — green check chỉ có một nghĩa duy nhất.** Khi agent báo test xanh, phải hỏi: check đó chứng minh được gì, và *không* chứng minh được gì? Định nghĩa "verified" ngay từ đầu, trước khi giao việc. Finish line phải hữu hình: một test pass, một screenshot, một log/trace — không phải lời agent nói "xong rồi". Đọc command agent đã chạy và output của nó trước khi đọc summary. Cho subagent tự critique công việc của mình trong fresh context. Và luôn hỏi "Did I miss anything?" — câu hỏi này rẻ nhưng bắt được nhiều thứ. Quy tắc: "If you can't say what the checks would miss, ask for a real review rather than a quick approval" — nếu không nói được check sẽ miss gì, hãy yêu cầu một review thật thay vì một approval nhanh.

**Đọc diff như thể AI không viết nó.** Đọc để biết agent đã quyết định gì, không chỉ xem nó đổi gì. Yêu cầu agent liệt kê các quyết định và giả định nó đã đưa ra. Quiz chính mình: chỉ merge sau khi pass một bài quiz do agent viết về change đó — nếu không trả lời được quiz thì chưa hiểu đủ để merge. Kiểm tra một con số mà recommendation của agent phụ thuộc vào — một con số sai ở đó làm sập cả kết luận.

**Orchestration tax.** Khoảng cách giữa lượng output agent tạo ra và lượng output bạn sẵn sàng đứng tên. Tác giả định nghĩa: "When you're producing more than you can stand behind, you're no longer reviewing. You're hoping." Khi output vượt quá khả năng đứng tên của bạn, bạn không còn review nữa — bạn đang hy vọng. *Tiêu chí thoát:* trước khi tăng số agent chạy song song, kiểm tra xem bạn còn đọc và chịu trách nhiệm được cho output của chúng không; nếu không, giảm số agent hoặc tăng check tự động.

**Prompt là kỹ năng tư duy phản biện.** Chất lượng prompt phản ánh chất lượng suy nghĩ của người viết: một prompt tốt buộc bạn phải nói rõ giả thuyết, ràng buộc, và tiêu chí thành công trước khi agent làm việc. Viết prompt cẩu thả là triệu chứng của việc đã ngừng suy nghĩ, không phải nguyên nhân.

**Intent debt.** Khi bạn giao việc mà không nói rõ ý định, agent đoán ý định thay bạn — và mỗi lần đoán sai tích lũy thành nợ: code làm đúng yêu cầu chữ nghĩa nhưng sai ý định, và không ai còn nhớ ý định gốc là gì.

**Delegating-to vs cooperating-with (Andy Clark).** Tác giả mượn phân biệt của triết gia Andy Clark: giao việc cho AI (delegating-to) khác với hợp tác cùng AI (cooperating-with). Ở chế độ hợp tác, hai bên khuếch đại lẫn nhau (mutual amplification): bạn suy nghĩ rõ hơn vì phải diễn đạt cho agent, agent làm nhanh hơn vì có hướng dẫn của bạn. Ở chế độ giao việc thuần túy, bạn chỉ nhận output và dần mất khả năng đánh giá nó.

**Supervision paradox.** Nghiên cứu của Anthropic được trích trong bài: "supervising Claude requires the very coding skills that may atrophy from AI overuse" — giám sát Claude đòi hỏi đúng những kỹ năng lập trình có thể teo đi vì dùng AI quá nhiều. Càng dùng agent nhiều, càng cần kỹ năng để giám sát nó — và kỹ năng đó càng mòn đi nếu bạn không luyện. Đây là vòng lặp cần phá vỡ bằng thực hành có chủ ý, không phải bằng ý chí.

**Thực hành hàng tuần và hàng tháng.**

- **Hàng tuần:** viết một ít code không dùng agent — giữ lại "reps" cơ bản, giống như tập gym giữ cơ.
- **Hàng tháng:** viết ra những gì bạn đã ngừng làm, và quyết định cái nào bạn chấp nhận không làm nữa, cái nào cần lấy lại. Câu hỏi để tự soi: "How lost would you be if AI didn't exist?" — nếu AI biến mất ngày mai, bạn lạc lõng tới mức nào?

**Tiêu chuẩn cá nhân (the bar).** Tác giả đặt ra một chuẩn: "if I wouldn't feel comfortable attributing the output to myself, I won't output it" — nếu không thoải mái ký tên mình dưới output đó thì không xuất nó ra. Chuẩn này được giữ bằng taste — và taste cộng dồn qua thời gian: shared config, hook, và test mà team cùng duy trì giúp chuẩn đó không phụ thuộc vào trí nhớ của một người.

**Mức team: shared system theory bị mòn.** Tác giả trích Margaret-Anne Storey: khi mọi người đều dùng agent, hiểu biết chung của team về hệ thống (shared system theory) bị mòn — mỗi người hiểu một slice qua agent của mình, không ai còn giữ bức tranh tổng thể. Counter: review chung, explainer theo slice, và open channel nơi người khác thấy bạn đang build gì.

**Ví dụ nhỏ: delegate quyết định low-stakes.** Tác giả kể việc delegate cả quyết định nhỏ như chọn khách sạn — tiết kiệm thời gian, nhưng cũng là một lần nữa không phải suy nghĩ. Điểm của ví dụ: offloading không xấu, nhưng cần ý thức mình đang offload cái gì, và cái gì không nên offload.

**Checklist kết bài (8 mục).** Be intentional (cố ý, không mặc định); Be honest about your place on the spectrum (trung thực về vị trí của mình trên phổ); Have a hypothesis (có giả thuyết trước khi hỏi); A green check means one thing (green check chỉ có một nghĩa); Look for evidence (tìm evidence, không tin lời nói); Read to know what decisions it made (đọc để biết agent đã quyết định gì); Craft your prompt (viết prompt như một bài tập tư duy); Set a bar, and stick to it (đặt chuẩn và giữ chuẩn).

Nhận xét thêm: bài này không đưa ra ngưỡng số cho việc "đang ở giai đoạn nào trên phổ" — nó là công cụ tự đánh giá, không phải bài test chẩn đoán; giá trị nằm ở sáu câu hỏi và kỷ luật verification, hai thứ dùng được ngay trong ngày. Nhận xét thêm: khái niệm orchestration tax ở đây trùng với bài X article "Your coding agents made you a manager" (08/11/2026, cùng kho) — hai bài cùng tuần, cùng tác giả, cùng dùng một thuật ngữ cho cùng một vấn đề: output vượt quá khả năng đứng tên thì review biến thành hy vọng.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Trước khi nhờ agent, trả lời sáu câu hỏi (viết ra, không nghĩ trong đầu):** giả thuyết của tôi là gì? Tôi nhờ nó giúp suy nghĩ hay suy nghĩ thay tôi? Điều gì phải đúng thì kết luận mới sai? Tôi đã nghe lập luận ngược chưa? Tôi có dám đặt cược trước mặt người maintain không? Tôi đang ngừng luyện tập điều gì?
- [ ] **Bước 2 — Định nghĩa "verified" trước khi giao việc:** viết ra finish line hữu hình (test nào phải pass, screenshot nào phải có, log/trace nào phải thấy); green check chỉ có nghĩa là "check đó đã chạy và pass", không phải "mọi thứ đều đúng".
- [ ] **Bước 3 — Đọc command và output trước summary:** khi agent báo xong, đọc command nó đã chạy và kết quả trả về trước khi đọc phần tóm tắt; hỏi "check này chứng minh được gì, và không chứng minh được gì?".
- [ ] **Bước 4 — Cho subagent tự critique trong fresh context:** sau khi agent xong việc, mở một subagent mới chỉ để critique — và luôn hỏi "Did I miss anything?".
- [ ] **Bước 5 — Đọc diff như thể AI không viết nó:** yêu cầu agent liệt kê quyết định và giả định nó đã đưa ra; kiểm tra một con số mà recommendation phụ thuộc vào; chỉ merge sau khi pass quiz do agent viết về change đó.
- [ ] **Bước 6 — Áp chuẩn cá nhân:** không xuất output nào mà bạn không thoải mái ký tên dưới nó; nếu không nói được check sẽ miss gì, yêu cầu real review thay vì quick approval.
- [ ] **Bước 7 — Đo orchestration tax của mình:** đếm số agent đang chạy và lượng output mỗi ngày; nếu output vượt quá khả năng bạn đọc và chịu trách nhiệm, giảm số agent hoặc tăng check tự động — đừng tăng số session.
- [ ] **Bước 8 — Luyện tập định kỳ:** mỗi tuần viết một ít code không dùng agent; mỗi tháng viết ra những gì đã ngừng làm và quyết định cái nào chấp nhận bỏ, cái nào lấy lại; tự hỏi "How lost would you be if AI didn't exist?".
- [ ] **Bước 9 — Chuyển từ delegating-to sang cooperating-with:** khi giao việc, viết prompt như một bài tập tư duy — giả thuyết, ràng buộc, tiêu chí thành công rõ ràng; ghi ý định (intent) vào spec để không tích intent debt.
- [ ] **Bước 10 — Ở mức team:** giữ shared system theory bằng review chung và explainer theo slice; đưa taste vào shared config, hook và test để chuẩn không phụ thuộc vào một người.

## 4. Giới hạn

- Bài viết là một X article mang tính phản tư cá nhân, không phải nghiên cứu — các khung (phổ ba giai đoạn, sáu câu hỏi, orchestration tax) là đề xuất thực hành của tác giả, không có số liệu đo lường hiệu quả trong bài.
- Nghiên cứu Wharton của Shaw và Nave được trích ở mức khái niệm (thuật ngữ "cognitive surrender" và phát hiện người tham gia chấp nhận đáp án sai của AI); chi tiết số liệu của nghiên cứu nằm trong bài blog "Cognitive Surrender" (tháng 5/2026, đã có trong kho), không được nhắc lại đầy đủ ở đây.
- Nghiên cứu Anthropic về supervision paradox được trích bằng một câu, không có link hay chi tiết phương pháp trong bài — khi trích lại nên giữ nguồn là "nghiên cứu Anthropic được tác giả trích dẫn".
- Bài không phân biệt rõ khi nào offloading là hợp lý (ví dụ delegate quyết định low-stakes như chọn khách sạn) và khi nào là surrender — ranh giới đó người đọc phải tự đặt bằng chuẩn cá nhân của mình.
- Bài gốc đăng trên X; trang x.com bị chặn nên không mở trực tiếp để đối chiếu được. Toàn văn được đọc qua bản mirror đầy đủ (xem mục Nguồn) và đối chiếu với nhiều bài tường thuật khác; bản mirror không có hình ảnh/diagram nào kèm theo, nên ghi chú này không nhúng hình — nếu bản gốc trên X có hình minh họa thì ghi chú này chưa bao gồm.

## 5. Nguồn

- Bài gốc: https://x.com/addyosmani/article/2117512471930167377
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-19
- Ngày đăng bài gốc: 2026-11-03
- Lưu ý về nguồn: trang x.com bị chặn nên không mở trực tiếp được. Toàn văn bài gốc (tiếng Anh) được đọc qua bản mirror đầy đủ tại https://hooninedev.com/en/261104 (bản mirror ghi rõ mọi câu trích đều được đối chiếu lại với bản gốc) và đối chiếu với các bài tường thuật khác (Business Insider 05/11/2026; https://paulkuo.tw/en/posts/addy-osmani-critical-thinking-when-agents-do-the-work). Bản mirror không có hình ảnh/diagram kèm theo.
- Bài liên quan cùng tác giả: "Cognitive Surrender" (blog, tháng 5/2026, trong cùng kho) — bài X này là bản mở rộng và thực hành hóa của bài đó; "Your coding agents made you a manager" (X article, 08/11/2026, trong cùng kho) — cùng dùng khái niệm orchestration tax.
