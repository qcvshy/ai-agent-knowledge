---
title: "The Efficiency Paradox: Why Making Software Easier to Write Means We'll Write Exponentially More"
author: "Addy Osmani"
source_url: "https://addyosmani.com/blog/the-efficiency-paradox/"
date_read: 2026-12-04
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# The Efficiency Paradox: Why Making Software Easier to Write Means We'll Write Exponentially More

## 1. Tóm tắt

Bài viết ngắn của Addy Osmani (đăng 29/12/2025), xuất phát từ thread của Aaron Levie về Jevons Paradox và AI. Luận điểm trung tâm: mỗi lần viết phần mềm trở nên dễ hơn, chúng ta lại viết nhiều hơn theo cấp số nhân — không ít đi. AI-assisted development sẽ lặp lại pattern này ở quy mô lớn hơn: rào cản bị gỡ bỏ không phải năng lực mà là **activation energy** để bắt đầu một thứ mới. Khi chi phí của knowledge work giảm một bậc độ lớn, nhu cầu tiềm ẩn trước đây không kinh tế để đáp ứng sẽ bộc lộ — và bottleneck chuyển từ "can we build this?" sang **"should we build this?"**, nơi kỹ năng quyết định trở thành imagination, taste và judgment.

## 2. Ý chính

**Pattern lặp lại qua mọi lớp abstraction.** Khi high-level language thay assembly, programmer không viết ít code hơn — họ viết nhiều hơn hàng chục lần, giải những bài toán trước đây không kinh tế để làm. Khi framework trừu tượng hoá phần plumbing, chúng ta không giảm output — chúng ta xây ứng dụng tham vọng hơn. Khi cloud loại bỏ việc quản trị infrastructure, chúng ta không thu hẹp lại — chúng ta dựng service cho những use case không bao giờ biện minh được cho một server room.

**Jevons Paradox, qua khung của Levie.** Aaron Levie dùng Jevons Paradox làm khung: hiệu quả tăng không làm giảm nhu cầu mà bộc lộ nhu cầu tiềm ẩn. Điều này đang diễn ra trong thời gian thực với developer tool. Câu hỏi ai cũng đặt ra ban đầu là "liệu nó có thay thế developer không?" — nhưng hãy nhìn chuyện thực sự xảy ra: team dùng tool không thu nhỏ headcount mà **mở rộng product surface area**. Startup ba người trước đây chỉ duy trì nổi một sản phẩm giờ duy trì bốn. Team enterprise trước đây chỉ thử được hai cách tiếp cận giờ thử bảy cách.

**Rào cản bị gỡ là activation energy, không phải năng lực.** Hãy nghĩ tới internal tool bạn cứ trì hoãn vì "mất hai tuần của một người mà không ai rảnh" — giờ nó mất ba giờ. Việc refactoring bạn cứ hoãn vì phép tính risk/reward không hợp lý — phép tính vừa đổi. Thứ bị loại bỏ không phải là năng lực làm việc, mà là năng lượng kích hoạt cần để bắt đầu một thứ mới.

**Không chỉ viết code nhanh hơn — mà là loại vấn đề nào trở nên kinh tế để giải.** Đây là phần đáng chú ý nhất theo tác giả: rào cản hạ xuống không chỉ là tốc độ viết code, mà là những loại vấn đề nào trở nên khả thi về mặt kinh tế để giải bằng software. Nghĩ về mọi internal tool không tồn tại ở công ty bạn — không phải vì không ai nghĩ ra, mà vì phép tính ROI không bao giờ vượt ngưỡng. Dashboard tuỳ chỉnh giúp một team hiệu quả hơn 10% nhưng mất một tuần để build. Data pipeline mở khoá insight nhưng đòi kiến thức chuyên sâu. Integration làm mượt một workflow nhưng chạm ba hệ thống khác nhau. Những thứ này không trượt cost-benefit vì lợi ích thấp — chúng trượt vì chi phí cao. Hạ chi phí đó xuống "10x", và đột nhiên bạn có một vụ nổ các dự án khả thi. Đây chính xác là điều đang xảy ra với AI-assisted development, và nó sẽ kịch tính hơn các lần chuyển đổi trước vì chúng ta đang biến công việc trước đây "không thể" thành có thể.

**Hiệu ứng bậc hai: mỗi tool mới tạo nhu cầu cho thêm tool.** Khi việc build web application trở nên dễ hơn, chúng ta không chỉ có nhiều web application hơn — chúng ta có cả một hệ sinh thái monitoring tool, deployment platform, debugging tool và testing framework. Mỗi thứ trong số đó lại sinh hệ sinh thái riêng của nó. Hiệu ứng compounding là phi tuyến. Áp logic này cho mọi domain mà rào cản đang hạ xuống: mỗi capability mới được mở khoá tạo nhu cầu cho capability hỗ trợ; mỗi workflow trở nên khả thi tạo nhu cầu cho workflow kề bên. Surface area của những gì kinh tế để làm mở rộng theo mọi hướng.

**Tính toán của engineer đổi hẳn.** Hiện tại chúng ta được đào tạo để cực kỳ chọn lọc về thứ mình build, vì thời gian là tài nguyên khan hiếm. Nhưng khi chi phí build giảm mạnh, yếu tố giới hạn trở thành imagination, "taste" và judgment — không phải năng lực implementation. Kỹ năng chuyển từ "what can I build given my constraints?" sang "what should we build given that constraints have in some ways evaporated?"

**Lỗi dự đoán chúng ta cứ lặp lại.** Mỗi lần làm thứ gì đó hiệu quả hơn, chúng ta dự đoán nó sẽ có nghĩa là cần ít thứ đó hơn. Nhưng cải tiến hiệu quả không giảm nhu cầu — nó bộc lộ nhu cầu tiềm ẩn trước đây không kinh tế để đáp ứng. Than đá. Computing. Cloud infrastructure. Và giờ là knowledge work. Pattern nhất quán đến mức gánh nặng chứng minh nên đổi chiều: thay vì hỏi "will AI agents reduce the need for human knowledge workers?", nên hỏi "what orders of magnitude increase in knowledge work output are we about to see?"

**Người phát triển được là người ôm lấy abstraction cao hơn.** Với software engineer, đây là chuyển đổi chúng ta đã điều hướng thành công nhiều lần. Developer phát triển mạnh không phải người chống lại abstraction cấp cao hơn — mà là người dùng chúng để xây hệ thống tham vọng hơn. Logic đó áp dụng ngay bây giờ, chỉ ở quy mô lớn hơn. Câu hỏi thực sự là liệu chúng ta đã chuẩn bị cho một thế giới mà bottleneck chuyển từ "can we build this?" sang "should we build this?" — một không gian vấn đề khác hẳn về căn bản, và nó đòi những kỹ năng khác hẳn về căn bản.

**Kết: nghịch lý không phải là hiệu quả tạo ra abundance.** Chúng ta sắp biết chuyện gì xảy ra khi chi phí của knowledge work giảm một bậc độ lớn. Lịch sử gợi ý rằng chúng ta (có lẽ) sẽ không làm ít việc hơn — chúng ta sẽ phát hiện ra mình đã đầu tư quá ít vào knowledge work vì trước đây làm tất cả những thứ thực sự đáng làm là quá đắt. "The paradox isn't that efficiency creates abundance. The paradox is that we keep being surprised by it."

Nhận xét thêm: bài này là phần bổ sung trực tiếp cho note "The Next Two Years of Software Engineering" trong kho — cùng theme về vai trò engineer chuyển từ implementation sang judgment; và cho note "Beyond the 70%" — 30% của con người mà bài đó mô tả (system design, review/QA, judgment) chính là "taste và judgment" mà bài này đặt làm yếu tố giới hạn mới. Nhận xét thêm: khung Jevons Paradox ở đây là lập luận định tính — bài không đưa ra mô hình định lượng nào cho "orders of magnitude", nên đừng trích con số đó như dự báo.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Lập lại danh sách những thứ đang bị hoãn vì "không đủ người":** liệt kê các internal tool, refactoring và integration đang trì hoãn, rồi tính lại ROI với chi phí mới — việc từng mất hai tuần giờ có thể chỉ còn vài giờ.
- [ ] **Bước 2 — Đổi câu hỏi từ "làm nổi không?" sang "có đáng làm không?":** với mỗi dự án mới, taste và judgment là bộ lọc — không phải năng lực implementation.
- [ ] **Bước 3 — Đặt tiêu chí "should we build this?" cho team:** mỗi dự án AI-assisted cần lý do tồn tại rõ ràng, không chỉ vì build được.
- [ ] **Bước 4 — Dự trù hệ sinh thái đi kèm:** mỗi tool mới sẽ cần monitoring, testing và deployment — tính chi phí vận hành, không chỉ chi phí build, vì hiệu ứng bậc hai làm surface area nở ra theo mọi hướng.
- [ ] **Bước 5 — Đầu tư vào kỹ năng phân biệt:** system design, đánh giá trade-off, và khả năng nói "không" với dự án không đáng làm — đó là phần việc của con người khi implementation không còn là bottleneck.

## 4. Giới hạn

- Bài là essay lập luận, không có số liệu đo được hay methodology — các ví dụ (startup ba người từ 1 lên 4 sản phẩm, team thử từ 2 lên 7 cách tiếp cận, tool hai tuần còn ba giờ, hạ chi phí "10x") là minh hoạ, không phải dữ liệu nghiên cứu.
- Bài không có hình/diagram.
- Bài xuất phát từ thread X của Aaron Levie về Jevons Paradox và AI — thread gốc không được đọc trong note này; Jevons Paradox được dùng làm khung lập luận, không phải phân tích kinh tế định lượng.
- Dự đoán "orders of magnitude increase in knowledge work output" là suy luận từ pattern lịch sử, không phải dự báo có kiểm chứng — bài tự ghi "perhaps" khi nói chúng ta sẽ không làm ít việc hơn.
- Bài đăng 29/12/2025, viết trong bối cảnh AI-assisted development đầu 2026 — pattern có thể đúng về hướng nhưng tốc độ và quy mô thực tế vẫn là câu hỏi mở.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/the-efficiency-paradox/ — đăng 29/12/2025. Đọc toàn văn ngày 04/12/2026 (72 dòng, không có hình/diagram trong bài).
- Bài này ban đầu là phản hồi cho thread của Aaron Levie về Jevons Paradox và AI; phản hồi gốc của tác giả đăng trên X/Twitter (ghi trong phần cuối bài gốc).
- Bài liên quan cùng tác giả trong kho: "The Next Two Years of Software Engineering" (5 câu hỏi định hình nghề SE, cùng theme về vai trò engineer), "Beyond the 70%: Maximizing the human 30% of AI-assisted coding" (30% của con người — taste và judgment), "Comprehension Debt" (chi phí ẩn khi code AI sinh ra không được con người hiểu).
