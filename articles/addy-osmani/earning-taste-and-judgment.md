---
title: "Earning taste and judgment"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/earning-judgment/"
date_read: 2026-11-16
topic: phan-doan-con-nguoi
source: addy-osmani
type: checklist
applies_to: [solo, team]
tool: []
status: distilled
---

# Earning taste and judgment

## 1. Tóm tắt

Taste và judgment của tác giả gần như toàn bộ đến từ hàng nghìn reps — boilerplate, bug fix, giải quyết vấn đề — chứ không phải tài năng. Agent đang tự động hóa chính những reps đó, nên con đường từ junior lên senior bị thay đổi căn bản: entry-level suy yếu (thất nghiệp cử nhân mới ra trường 5.6% tính đến tháng 3/2026), trong khi thứ bền vững và không chấm điểm được không phải là giải bài toán đã có đáp án, mà là chọn xây cái gì và đánh giá nó có tốt không. Bài viết đưa ra 7 việc cụ thể để chủ động đi lấy taste và judgment, thay vì chờ reps tự đến.

## 2. Ý chính

**Taste từng là sản phẩm phụ của reps — và reps đang biến mất.** Tác giả học cách nghĩ về code theo những cách khác nhau về cơ bản qua hàng nghìn reps boilerplate, bug fix và giải quyết vấn đề; gần như toàn bộ taste và judgment của ông đến từ reps, không phải tài năng. Theo thời gian, ông xử lý được abstraction và trade-off ngày càng phức tạp — đó là cách junior trưởng thành thành senior. Agent sẽ tự động hóa tất cả các reps đó, và điều này thay đổi căn bản con đường từ junior lên senior.

**Entry-level đang suy yếu — số liệu.** Tính đến tháng 3/2026, thất nghiệp ở cử nhân mới ra trường là 5.6%, thiếu việc làm (underemployment) 41.5% — cử nhân mới ra trường giờ có khả năng thất nghiệp cao hơn lực lượng lao động nói chung, đảo ngược chuẩn lịch sử (Federal Reserve Bank of New York). Forbes, dẫn St. Louis Fed: cử nhân computer engineering mới ra trường thất nghiệp 7.5%, computer science 6.1%, cao hơn nhiều ngành phi kỹ thuật. Indeed Hiring Lab: junior và standard tech title giảm 34% kể từ đầu 2020 so với chỉ 19% ở senior và manager; tỷ lệ tin tuyển dụng tech yêu cầu 5+ năm kinh nghiệm tăng từ 37% lên 42%, trong khi số cử nhân CS vẫn tăng. Nhóm lao động đầu sự nghiệp chịu ảnh hưởng AI nhiều nhất (22–25 tuổi) giảm việc làm tương đối 13% trong nghiên cứu gốc của Stanford Digital Economy Lab; follow-up tháng 2/2026 sửa thành 16% tới tháng 10/2025 (Brynjolfsson, Chandar & Chen) — và trong nhiều nghề, nhóm tuổi này chiếm khoảng một nửa tổng tuyển dụng.

**Đừng hoảng — nhưng hiểu đúng bản chất.** Entry-level software-developer job không chỉ là việc làm mà còn là một hệ thống đào tạo. Mark Russinovich và Scott Hanselman (Microsoft) cảnh báo agent giúp senior nhưng cướp đi phần việc của junior và thu hẹp kim tự tháp: ví dụ của Hanselman — chèn sleep() để lấp race condition; senior phát hiện lỗi và giúp bạn học từ đó; junior bỏ qua code review, push lên production, race condition sau đó làm sập site — rồi lặp lại. Điểm thực sự của họ: agent không tự làm điều này; đây ít là câu chuyện AI mà là câu chuyện con người chọn dùng sản phẩm ra sao. MIT Technology Review (2026) cảnh báo tự động hóa giai đoạn học tập thì mua được output bây giờ nhưng làm xã hội dần kém năng lực hơn về sau; World Economic Forum cảnh báo giữa 2026 rằng cắt tuyển entry-level có thể làm yếu talent pipeline. Tuy nhiên tác giả lưu ý đây không hoàn toàn là câu chuyện AI: một phần là điều chỉnh sau cơn bùng tuyển dụng từ 2022 tới 2025, và chính các tác giả Stanford cũng thận trọng từ đầu — tín hiệu ban đầu còn mờ, chỉ sau 2024 dữ liệu mới đủ sạch để tách ra phần suy giảm do AI. Quá nhiều thông báo "synthetic labor" của vendor là marketing, không phải tiên tri.

**Bức tranh lạc quan vẫn tồn tại song song — và cả hai đều đúng.** Future of Jobs 2025 của WEF (tháng 1/2025) dự báo tới 2030 có khoảng 170 triệu vai trò mới xuất hiện so với chỉ 92 triệu bị thay thế — tăng ròng 78 triệu. Torsten Sløk (Apollo Global Management) gây xôn xao khi tuyên bố "zero evidence of job losses because of AI". Tác giả giải thích mâu thuẫn: net và entry-level là hai câu hỏi khác nhau. Người lạc quan không sai — senior role đòi hỏi judgment và critical thinking sẽ tăng đáng kể trong khi junior role có thể thu hẹp. Goldman Sachs, nhìn vào payroll 2026, ước tính mất ròng khoảng 16.000 việc làm ở Mỹ mỗi tháng, với Gen Z và entry-level chịu nặng nhất — câu trả lời thực nghiệm cho "zero evidence". Tăng trưởng tổng thể và bậc thang đầu tiên biến mất đều đúng cùng lúc — và nếu bạn là người đang cố leo lên bậc đó, con số ròng chẳng an ủi được gì.

**Thứ bền vững: chọn xây cái gì và đánh giá nó có tốt không.** Nếu AI layer giỏi ở bất cứ thứ gì, đó sẽ là bất cứ thứ gì có answer key. Trường học toàn là answer key. Tác giả đề xuất: bớt nhìn vào số lượng việc làm, tập trung hơn vào phát triển taste — "compressed experience in the form of earned pattern-matching" (kinh nghiệm nén lại dưới dạng pattern-matching đã được kiếm bằng công sức). Kent Beck lưu ý AI agent khó có thể sở hữu taste (tức judgment), nên phần đó sẽ do con người cung cấp.

**Hai món nợ: cognitive surrender và comprehension.** Khi mới học code, thầy khôn ngoan dặn đừng copy-paste từ Stack Overflow; ai cũng từng vi phạm, nhất là giữa sự nghiệp. Vấn đề tệ hơn khi offload quyết định copy-paste cho AI agent. Shaw và Nave (Wharton) khảo sát 1.372 người tham gia qua ~10.000 trial và thấy họ có xu hướng chấp nhận output AI sai gần 80% thời gian; độ chính xác giảm ~15 điểm so với baseline không có AI, trong khi độ tự tin tăng ~12%.

**Vai trò của con người: outer loop.** Agent chạy loop gồm investigate, implement, test, report. Con người sở hữu outer loop: quyết định kết quả có đáng chú ý không; verify kết quả xứng đáng được approve (diff, test result, log và một lời giải thích ngắn gọn vì sao); approve hoặc block; gánh hậu quả. Ranh giới là evidence. Khoảng cách giữa hai loop đang tăng nhanh và bạn phải quản lý nó.

**Bảy việc cụ thể để xây taste và judgment.** (1) Đọc code nhiều hơn code bạn tạo ra rất nhiều — săn logic error, security hole, edge case tinh vi hay đơn giản; thường xuyên tự hỏi về code đã đọc: mình có cân nhắc đúng thứ không? (2) Giữ wrong log — mỗi lỗi agent mắc phải ghi một câu; sau 30 ngày bạn sẽ thấy pattern. (3) Làm vài việc theo cách khó một cách có chủ đích — tự build parser, hoặc CRM, hoặc thứ gì có ý nghĩa từ đầu; bảo vệ collateral learning của mình; Karpathy nhấn mạnh các fundamental như memory, view (thế giới hiện ra với hệ thống ra sao) và storage mà agent hay làm sai. (4) Đi sâu vào một hệ thống end-to-end — đẩy tới tận failure, rồi học cảm giác depth thực sự là gì. (5) Học specify và verify tách riêng — viết spec là tư duy rõ ràng; verification là evidence; chất lượng spec là lever lớn nhất. (6) Build một eval — test framework quanh rubric gồm correctness, maintainability, efficiency, security, style; chạy trên 50 PR thật do AI agent tạo; ghi lại test failure và fix gây bất ngờ; calibrate để làm cho internal quality function của mình trở nên tường minh. (7) Calibrate autonomy theo từng task — tăng tối đa ở task rẻ và reversible, giảm ở task mà failure đắt; học calibrate là bản năng senior đáng luyện mỗi ngày. Tiêu chí thoát cho từng việc: wrong log có pattern sau 30 ngày; eval chạy xong 50 PR và rubric đã được calibrate; autonomy được đặt khác nhau theo từng task chứ không để mặc định.

**Người làm agent khuyên junior điều gì.** Boris Cherny (Claude Code): con người vẫn cần biết craft nền tảng của software engineering — language, compiler, runtime, system design; câu "coding is largely solved" của ông là về workflow mà cá nhân ông thấy hiệu quả, không phải về việc bỏ fundamental. Anthropic: paradox of supervision — họ chỉ dùng AI hỗ trợ khi đã biết đáp án, và cảnh báo rằng supervise agent đòi hỏi đúng những kỹ năng sẽ teo đi khi bạn dựa dẫm quá mức vào nó; với junior, trưởng thành vào trạng thái đó một cách chủ đích thay vì chấp nhận đáp án mù quáng cần nỗ lực. Gergely Orosz: suy nghĩ kỹ xem bạn sẵn sàng để muscle nào teo đi — ông dùng AI để code nhưng zero AI để viết; hãy ý thức về trade-off và quyết định cái nào mình giữ sắc bén.

**Giá trị bền vững tập trung ở đâu: tối ưu cho tài nguyên khan hiếm.** Capital dồi dào, thời gian dồi dào; quan hệ thật — đặc biệt là track record làm việc tốt — vẫn khan hiếm: tác giả có thể raise tiền trong vài tuần nhưng không thể raise reputation. Khi vibe-coding làm việc kiếm tiền nhanh trở nên tầm thường, đồng tiền nhanh đó đáng giá rất ít; nước đi khan hiếm là chọn thứ đáng ship. Từ đó, 4 nguyên tắc: (1) Finish the last mile — automation lo 80–90% dễ dàng của software engineering; last mile — edge case, architecture, taste — mới là toàn bộ cuộc chơi; khi first draft trở nên miễn phí, finish chính là sản phẩm. (2) Solve the hard version — bitter lesson của Richard Sutton: phiên bản dễ đã được giải rồi; giá trị bền vững nằm ở phiên bản khó. (3) Build in public near hard problems — constraint từng khiến junior bỏ open source (một project ra hồn mất một người một năm, dễ bị clone từng mảnh) ít quan trọng hơn sự khan hiếm của một track record open-source thực sự tốt; hãy nghĩ như expected goals (xG) trong bóng đá: reputation và public work quyết định bạn có bao nhiêu cơ hội trước khung thành, judgment quyết định bạn có chuyển hóa được không; gần như mọi cơ hội thật của tác giả đều đến từ việc làm public, không từ job đã nộp. (4) Be a T-shaped generalist — developer có kiến thức sâu ở một hai lĩnh vực và hiểu biết rộng sẽ cho kết quả tốt nhất; với AI assistance, developer làm được nhiều hơn với tư cách individual contributor trên ít lĩnh vực hơn; team nhỏ, cross-functional, end-to-end sẽ thắng.

Nhận xét thêm: bài này trùng lặp rất nhiều với "The Agent-Era Career" (cùng tác giả, đăng cách nhau 8 ngày) — cùng luận điểm answer key, last mile, hard version, build in public, xG, attention; khác biệt chính là bài này tập trung vào dữ liệu thị trường lao động entry-level và 7 việc cụ thể, còn bài kia tập trung vào lời khuyên sự nghiệp tổng quát hơn. Nhận xét thêm: các số liệu thị trường lao động đều là trích dẫn từ nguồn bên thứ ba (NY Fed, Stanford, Indeed, Goldman Sachs) và bài viết không trình bày phương pháp đo trong bản text; dùng làm tham chiếu, không phải số liệu đã tự kiểm chứng.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Đọc nhiều hơn viết:** mỗi tuần dành thời gian đọc code (của người khác và của agent) và tự hỏi: mình có cân nhắc đúng thứ không? Săn logic error, security hole, edge case.
- [ ] **Bước 2 — Mở wrong log:** mỗi lỗi agent mắc phải ghi một câu; sau 30 ngày rà lại để tìm pattern lặp lại, rồi biến pattern đó thành check hoặc rule.
- [ ] **Bước 3 — Làm một việc theo cách khó, có chủ đích:** tự build một parser hoặc một hệ thống nhỏ từ đầu, không dùng agent; đi sâu một hệ thống end-to-end tới tận failure.
- [ ] **Bước 4 — Tách specify khỏi verify:** viết spec trước (tư duy rõ ràng), rồi verify bằng evidence độc lập (test, log) — không để agent tự chấm bài của chính nó.
- [ ] **Bước 5 — Build một eval cá nhân:** rubric gồm correctness, maintainability, efficiency, security, style; chạy trên 50 PR thật do AI tạo; ghi lại failure và fix gây bất ngờ; calibrate rubric cho tới khi quality function của mình tường minh.
- [ ] **Bước 6 — Calibrate autonomy theo từng task:** tăng tối đa ở task rẻ, reversible; giảm ở task failure đắt; ghi lại quyết định calibrate để luyện bản năng senior mỗi ngày.
- [ ] **Bước 7 — Chọn muscle để giữ:** quyết định rõ kỹ năng nào mình không để teo đi (ví dụ viết, system design, đọc code) và luyện chúng có chủ đích, kể cả khi agent làm được.
- [ ] **Bước 8 — Build in public gần hard problem:** chọn một vấn đề khó, làm public, tích lũy track record — reputation là tài nguyên khan hiếm nhất, không raise được như tiền.

## 4. Giới hạn

- Các số liệu thị trường lao động là trích dẫn từ nguồn bên thứ ba và có thể lỗi thời nhanh (dữ liệu tới tháng 3/2026 và tháng 10/2025); bản thân tác giả cũng lưu ý tín hiệu ban đầu còn mờ và một phần suy giảm là điều chỉnh sau cơn bùng tuyển dụng 2022–2025, không hoàn toàn do AI.
- Bảy việc cụ thể là lời khuyên từ kinh nghiệm cá nhân của tác giả, không phải kết quả nghiên cứu có đối chứng về hiệu quả của từng việc.
- Bài viết tập trung vào junior developer và thị trường Mỹ (số liệu NY Fed, Stanford, Indeed, Goldman Sachs đều về Mỹ); mức độ áp dụng cho thị trường khác, ví dụ Việt Nam, không được bàn tới.
- Trùng lặp lớn với "The Agent-Era Career" — đọc cả hai sẽ thấy lặp lại nhiều luận điểm và ví dụ (answer key, last mile, hard version, build in public, xG).
- Bài viết không bàn tới vai trò của team/mentor trong việc tạo reps thay thế cho junior — các giải pháp đều ở cấp cá nhân.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/earning-judgment/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-07-14
- Số liệu trích trong bài: Federal Reserve Bank of New York (thất nghiệp cử nhân mới ra trường 5.6%, underemployment 41.5%, tháng 3/2026); Forbes/St. Louis Fed (computer engineering 7.5%, CS 6.1%); Indeed Hiring Lab (junior title −34% từ đầu 2020; yêu cầu 5+ năm kinh nghiệm 37%→42%); Stanford Digital Economy Lab, Brynjolfsson, Chandar & Chen (giảm việc làm tương đối 16% tới tháng 10/2025); WEF Future of Jobs 2025 (170 triệu vai trò mới vs 92 triệu bị thay thế tới 2030); Goldman Sachs (mất ròng ~16.000 việc/tháng ở Mỹ, 2026); Shaw và Nave, Wharton (1.372 người, ~10.000 trial, chấp nhận output AI sai ~80%).
