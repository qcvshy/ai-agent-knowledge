---
title: "The Agent-Era Career"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/career-advice-age-of-agents/"
date_read: 2026-11-16
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [solo, team]
tool: []
status: distilled
---

# The Agent-Era Career

## 1. Tóm tắt

AI giỏi ở bất cứ thứ gì có answer key; sự nghiệp của bạn là mọi thứ không có answer key. Dựa trên 14+ năm ở Google (dẫn team Chrome, Gemini, Cloud AI) và hành trình bắt đầu làm engineering từ năm 16 tuổi ở nông thôn Ireland, tác giả đưa ra lời khuyên sự nghiệp cho kỷ nguyên agent: tối ưu cho tài nguyên khan hiếm (reputation, quan hệ), học cách tìm vấn đề thay vì chỉ giải vấn đề, chuyển từ làm sang điều phối, sở hữu thứ mình ship, giải phiên bản khó, và sprint last mile — vì khi first draft miễn phí, finish chính là sản phẩm.

## 2. Ý chính

**Luận điểm trung tâm: career là phần không có answer key.** Nếu AI layer giỏi ở bất cứ thứ gì, đó sẽ là thứ có answer key — trường học toàn là answer key, toàn xoay quanh việc đưa ra đáp án đúng. Thứ làm công việc bền vững và không chấm điểm được trong thời đại AI không phải là giỏi giải quyết vấn đề hơn, xây hệ thống, hiểu con người hay tạo ra thứ mới cool hơn — mà là chọn xây cái gì và đánh giá nó có tốt không. Phần còn lại AI sẽ làm tốt hơn và nhanh hơn.

**Tối ưu cho tài nguyên khan hiếm.** Hầu như không có thứ gì tác giả được biết đến đến từ việc đuổi theo lương cao nhất. Những năm làm open source gần như không có payoff trực tiếp, nhưng mang lại reputation và quan hệ rồi compounding thành cơ hội sau này. Ông có thể tiêu hết comp của bất kỳ job nào, nhưng reputation thì cứ tiếp tục trả lãi. Capital dồi dào, thời gian dồi dào; quan hệ thật — đặc biệt track record làm việc tốt — vẫn khan hiếm: ông có thể raise tiền trong vài tuần nhưng không thể raise reputation. Kế hoạch: làm việc tốt, và đảm bảo những người thích việc tốt nhìn thấy nó. Trong thế giới vibe-coding làm việc kiếm tiền nhanh trở nên tầm thường, đồng tiền nhanh đó đáng giá rất ít; khi ship thứ gì đó quá dễ, nước đi khan hiếm là chọn thứ đáng ship.

**Học cách tìm vấn đề, không chỉ giải vấn đề.** Lần đầu tiên tác giả cảm thấy gánh nặng của lựa chọn thay vì giải pháp, LeetCode có vẻ là thước đo kỹ năng. Nhưng khi agent hấp thụ hết công việc đó, giải quyết vấn đề trở nên rẻ còn lựa chọn vấn đề trở nên khan hiếm. Câu chuyện gốc của ông: nhận thấy dial-up chậm, tạo ra chunked multi-connection fetching, nhận ra mình sẽ không bao giờ giải quyết được vấn đề đó trong đời, rồi nhanh chóng chuyển sang vấn đề phức tạp hấp dẫn tiếp theo — tìm vấn đề có trước giải quyết vấn đề. Ông từng chứng kiến sinh viên cực giỏi ngã sấp mặt khi agent chạy qua problem set của họ: cùng agent, cùng problem set, nhưng token và time budget khác nhau hoàn toàn. Vì sao? Vì người giỏi mang judgment và intuition vào công việc; người còn lại chỉ mang một prompt.

**Taste là pattern-matching, nhưng phải kiếm bằng công sức.** Tác giả từng xây judgment bằng cách cày boilerplate và fix bug, được thấy và cảm nhận sâu sắc những abstraction tệ nhất con người có thể nghĩ ra; mỗi commit mang lại hindsight và judgment. Agent tự động hóa các reps đó. Rủi ro thật không phải agent viết code dở — chuyện đó từng xảy ra rồi — mà là mất khả năng nhận biết: judgment sẽ teo đi, output sẽ trông rất giống code chạy được. Tiêu chí thoát ở đây không phải số lượng reps mà là khả năng nhận biết: bạn biết ngay khi nào nên nói không.

**Deliberate practice thay vì giao hết cho agent.** Người thực hành giỏi không đặt agent trước mọi thứ. Họ chọn vài vấn đề thực sự quan trọng, làm theo cách khó, không dùng agent, xây mental model sâu về cách hệ thống và ngôn ngữ vận hành. Đọc code nhiều hơn gấp nghìn lần code mình viết. Coi mỗi diff từ agent như một review của con người mà mình cần justify cẩn thận. Đi sâu ít nhất một hệ thống end-to-end, từ intake tới output. Hàng ngày, giữ một log riêng về mỗi lần thấy agent gợi ý thứ trông sai và flag nó một cách tự tin — đó là nơi taste tích lũy. Engineer phát triển mạnh sẽ không phải người nhanh nhất trong việc nhận suggestion, mà là người biết ngay lập tức khi nào nên nói không.

**Chuyển từ làm sang điều phối (directing).** Giống như delegate cho con người, cần học delegate cho agent: scope task, define done, calibrate trust, verify kết quả. Autonomy là một setting, không phải rank — một công tắc theo từng task: tăng tối đa ở thứ nhỏ, reversible, rẻ để check; giảm ở thứ mà sai lầm khó undo. Specification và verification là hai kỹ năng riêng biệt, bổ sung cho nhau: agent không giỏi hơn intent bạn đưa cho nó; engineer giỏi nhất là người biết viết spec chính xác — tư duy rõ ràng được viết ra cho người khác đọc được. Verification, không phải evidence suông — không phải evidence kiểu agent tự chấm bài của chính nó. Tác giả nhấn mạnh: "There's nothing more demoralizing than delegation without verification at scale."

**Sở hữu thứ mình ship.** Nếu agent viết code và nó break ở production, "the AI did it" không phải là lời bào chữa. Tên bạn ở trên change đó. Hãy giữ tư thế của một con người có trách nhiệm, hiểu thứ gì đã ra ngoài và sửa nó ra sao.

**Giải phiên bản khó (most ambitious version).** Bitter lesson của Rich Sutton: trong gần như mọi lĩnh vực, phương pháp tổng quát mở rộng được theo compute sẽ đánh bại phương pháp hand-tuned. Áp dụng vào sự nghiệp: giải phiên bản dễ của vấn đề chẳng có ý nghĩa gì, nó đáng giá gần như bằng không; giá trị tập trung ở phiên bản khó.

**Sprint the last mile.** Không có turnkey agent nào viết cả hệ thống end-to-end. Theo quy tắc chung, bạn nhận được 70% feature nhanh chóng từ agent, và 30% cuối — debug edge case gnarly, tìm ra kiến trúc đúng, nuôi dưỡng taste đúng — sẽ là toàn bộ cuộc chơi. Output trung vị ngày nay là bất cứ thứ gì agent tạo ra từ một lazy prompt; giá trị cá nhân duy nhất bạn mang lại là đi xa hết mức có thể vượt qua trung vị đó. Khi first draft miễn phí, finish chính là sản phẩm. Chiến thuật của tác giả: cứ vài tháng lại rebuild hoàn toàn từ đầu bằng model mới nhất, sắc bén nhất — ít mệt mỏi hơn việc chăm sóc code cũ nửa vời. Công việc của ông là finish strong; khác biệt giữa finish strong và finish okay là polish: bỏ thêm một giờ, thứ mà ai quan trọng cũng nhìn thấy ngay.

**Tăng cả xG lẫn finishing.** Trong bóng đá, xG đo số cơ hội mà lối chơi của bạn đáng lẽ tạo ra; finishing đo bạn có chuyển hóa được không. Bạn không thể lên kế hoạch cho số cơ hội mình nhận được, nhưng có thể hy vọng lối chơi tạo ra đủ, và theo sự nghiệp bạn có thể giỏi hơn trong việc kết thúc chúng. Sự nghiệp cũng vậy: reputation đưa bạn tới trước khung thành, bạn chuyển hóa bằng judgment tốt. Cơ hội đến dù bạn đã sẵn sàng hay chưa; bạn nhận được bao nhiêu và kết thúc được cái nào là tùy bạn. Tác giả chỉ từng có cơ hội lớn nhờ việc làm public, không nhờ job đã nộp. Bạn không thể script cơ hội nào sẽ đến, chỉ có thể quyết định mình có đứng ở nơi chúng rơi xuống không. Một sai lầm dễ mắc là neo vào bất cứ sản phẩm nào công ty bạn đang có: team giỏi nhanh chóng biến offering hiện tại thành thứ không thể nhận ra, nên hãy bet vào team và market opportunity, không phải demo — demo chỉ là snapshot, team mới là trajectory.

**Về superintelligence và frontier work.** Có thể (tác giả tin là vậy) model tương lai cuối cùng sẽ thay thế phần lớn việc làm của knowledge worker — nhưng không xóa sổ qua đêm, không thay thế tất cả, và không làm được nhiều task chúng ta làm. Việc mới sẽ được tạo ra. Verification sẽ luôn là bottleneck: luôn cần ai đó quyết định vấn đề nào đáng giải và phân bổ lượng judgment đúng cho từng vấn đề — và người đó có thể là bạn. Quan trọng hơn, bạn có thể làm frontier work ngay bây giờ, từ vị trí hiện tại: cánh cổng vào AI research nhỏ hơn vẻ ngoài, không cần lab để xây intuition — chỉ cần dùng model thật mạnh và biến những gì mình nhận thấy thành evaluation; eval và benchmark là nơi hiểu biết sống.

Nhận xét thêm: bài này trùng lặp rất lớn với "Earning taste and judgment" (đăng trước đó 8 ngày) — cùng luận điểm answer key, last mile, hard version, build in public, xG, attention là tài nguyên quý nhất; khác biệt chính là bài này nghiêng về lời khuyên sự nghiệp tổng quát (bet vào team/market, superintelligence, frontier work qua eval) còn bài kia nghiêng về dữ liệu thị trường lao động và 7 việc cụ thể. Nhận xét thêm: các con số 70%/30% và "cứ vài tháng rebuild từ đầu" là quy tắc ngón tay cái và thói quen cá nhân của tác giả, không phải số liệu đo lường.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Kiểm kê tài nguyên khan hiếm của mình:** reputation và quan hệ đang ở đâu; chọn việc làm tốt và đảm bảo người thích việc tốt nhìn thấy nó, thay vì tối ưu lương ngắn hạn.
- [ ] **Bước 2 — Luyện tìm vấn đề:** trước khi giải, dành thời gian chọn vấn đề đáng giải; ghi lại vì sao vấn đề này đáng giải và phiên bản khó của nó là gì.
- [ ] **Bước 3 — Deliberate practice có chủ đích:** chọn vài vấn đề quan trọng, làm theo cách khó không dùng agent; đọc code nhiều hơn gấp nghìn lần code mình viết; giữ log hàng ngày về mỗi lần agent gợi ý thứ trông sai.
- [ ] **Bước 4 — Delegate như delegate cho người:** scope task, define done, calibrate trust, verify kết quả; đặt autonomy theo từng task (cao ở task nhỏ/reversible, thấp ở task sai lầm khó undo).
- [ ] **Bước 5 — Tách spec khỏi verification:** viết spec chính xác trước; verify bằng evidence độc lập, không để agent tự chấm bài của chính nó.
- [ ] **Bước 6 — Sở hữu thứ mình ship:** trước khi ship, tự hỏi: mình có hiểu thứ gì đã ra ngoài và sửa nó ra sao không; nếu không, chưa đủ điều kiện ship.
- [ ] **Bước 7 — Sprint the last mile:** lấy 70% từ agent rồi dồn sức vào 30% cuối (edge case, kiến trúc, taste, polish); cân nhắc rebuild từ đầu định kỳ thay vì chăm sóc code cũ nửa vời.
- [ ] **Bước 8 — Build in public gần hard problem và bet vào team/market:** chọn vấn đề khó, làm public, tích lũy track record; khi chọn cơ hội, đánh giá team và market opportunity thay vì demo hiện tại.
- [ ] **Bước 9 — Làm frontier work từ vị trí hiện tại:** dùng model thật mạnh, biến những gì mình nhận thấy thành eval/benchmark — đó là nơi hiểu biết sống.

## 4. Giới hạn

- Bài viết trùng lặp lớn với "Earning taste and judgment" — đọc cả hai sẽ thấy lặp lại nhiều luận điểm, ví dụ và cả câu kết ("the world isn't short on opportunity...").
- Các con số 70%/30% là quy tắc ngón tay cái của tác giả, không phải số liệu đo lường; thói quen "rebuild từ đầu cứ vài tháng" là thói quen cá nhân, có thể không khả thi với codebase production lớn hay team đông người.
- Lời khuyên "bet vào team và market, không phải demo" và "làm frontier work ngay bây giờ" giả định người đọc có đủ tự do lựa chọn cơ hội — với engineer bị ràng buộc bởi hợp đồng, visa hay thị trường lao động hẹp, mức độ áp dụng bị hạn chế.
- Bài viết không bàn tới vai trò của mentor/team trong việc tạo reps thay thế cho junior; các giải pháp đều ở cấp cá nhân.
- Bài viết ghi rõ nó "grew out of Phil Chen's original" (một bài đăng trên X) — một phần luận điểm có nguồn gốc từ bài đăng đó, nhưng bản text đã đọc không trích dẫn đầy đủ nội dung gốc của Phil Chen.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/career-advice-age-of-agents/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-07-06
- Bài viết phát triển từ bài đăng gốc của Phil Chen trên X (được dẫn trong bài).
- Tác giả: bắt đầu engineering năm 16 tuổi; hơn 14 năm ở Google, dẫn team Chrome, Gemini và Cloud AI.
