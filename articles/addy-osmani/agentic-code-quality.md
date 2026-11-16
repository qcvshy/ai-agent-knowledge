---
title: "Agentic Code Quality"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/agentic-code-quality/"
date_read: 2026-11-16
topic: review-va-chat-luong
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Agentic Code Quality

## 1. Tóm tắt

Khi agent tạo ra hàng trăm nghìn tới hàng triệu thay đổi mỗi ngày, review code bằng mắt người không còn mở rộng được nữa. Bài viết lập luận rằng chất lượng phần mềm trong kỷ nguyên agent không nằm ở việc đọc từng diff, mà nằm ở các constraint (ràng buộc) đặt quanh agent: quality gate, back-pressure và môi trường cho agent phản hồi đáng tin cậy. Người vẫn đọc code, nhưng chỉ ở những chỗ phán đoán con người thực sự tạo ra khác biệt — còn lại, constraint là người gác cổng.

## 2. Ý chính

**Chất lượng nằm ở constraint quanh agent, không nằm ở việc đọc code.** Tác giả khẳng định: "Software quality now depends on the constraints you set around your agents." Constraint quyết định một đề xuất thay đổi có đủ an toàn, đúng, đúng phạm vi và hữu ích để ship hay không — trước khi nó đi từ agent ra production.

**Quality gate có nhiều dạng, mỗi loại một trách nhiệm riêng.** Không chỉ unit test: còn property test, acceptance test, mutation testing (tạo biến thể của code rồi chạy cùng bộ test để chắc không có bug lọt qua), metric chất lượng như cyclomatic complexity và độ dài dòng code để giữ code dễ đọc. Ngoài ra còn có quy tắc kiến trúc do team tự định nghĩa, ví dụ linter như ESLint có thể enforce, và nhiều tool có hook để kéo agent hoặc con người vào khi có lỗi. Tiêu chí thoát của một gate: đề xuất phải vượt qua được tập check đã định — test xanh, metric trong ngưỡng, không vi phạm quy tắc kiến trúc — thì mới được đi tiếp.

**Constraint tác động ở ba thời điểm.** Một số constraint định hình công việc trước khi bắt đầu (quy tắc, kiến trúc, quyền hạn). Một số cho phản hồi trong lúc agent làm việc (compiler báo lỗi, test fail). Một số quyết định output có được vượt biên production hay không (CI chặn deploy, chính sách bảo mật). Tác giả nhấn mạnh: back-pressure phải tồn tại xuyên suốt loop, không phải chỉ một lần review ở cuối.

**Môi trường phải cho agent phản hồi đáng tin cậy và thất bại ít tốn kém.** Nhiều lý do con người ship code dở cũng đúng với agent: môi trường giòn, build không xác định (nondeterministic), thiếu quyền, test yếu. Môi trường cần có: feedback đáng tin, failure mode ít gây hại, và khả năng tích lũy thành công dần dần. Niềm tin vào agent phải là niềm tin "khó giành được" (hard-earned), bắt đầu từ tin tưởng nhưng phải kiểm chứng tính đúng đắn.

**Khi nào được phép bỏ qua việc đọc code.** Tác giả dẫn danh sách của Guillermo Rauch về các tình huống low-stakes mà không đọc code có thể chấp nhận được — mọi trường hợp "được" thực chất đều là tuyên bố về mức stakes thấp: không có user, code dùng một lần, prototype. Khi stakes tăng lên, phải có thứ gì đó đọc code: nếu không phải con người đọc từng diff thì phải là constraint.

**Chất lượng không phải một metric duy nhất.** Chất lượng là tập hợp các tín hiệu có trọng số khác nhau với từng team: correctness, maintainability, performance, security, efficiency, comprehensibility. Quan trọng không phải có bao nhiêu constraint, mà là constraint có đủ khó để đạt chuẩn production readiness hay không. Điều kiện thoát ở đây là "đạt bar chất lượng của team", không phải "đủ số lượng check".

**Back-pressure và bài toán mở rộng (scaling).** Khi khối lượng thay đổi vượt quá khả năng tiêu thụ của tool kiểm chứng, hệ thống tắc nghẽn ở tốc độ con người. Để mở rộng có 3 lựa chọn: (1) mở rộng hệ thống verification để có thêm capacity; (2) giảm tốc độ agent tạo thay đổi để verification kịp theo; (3) hạ bar chất lượng để verification bớt chặn. Tác giả cho rằng cần sẵn sàng làm cả ba, đồng thời có thể nới lỏng constraint ở hướng ít quan trọng để tăng throughput — siết chặt nơi mình quan tâm nhất, nới lỏng nơi khác. Nhưng cũng phải đánh đổi giữa các chiều chất lượng (ví dụ security với việc giao sản phẩm đúng hạn) và giữa đổi mới với chất lượng.

**Vai trò mới của con người: dồn sự chú ý vào phán đoán tinh tế.** Vì human attention khan hiếm và đắt, nên chỉ kéo con người vào khi guardrail tự động bị phá vỡ, hoặc vào các vấn đề mang tính chủ quan: taste, intent, architecture. Tác giả kết luận: constraint mạnh nên đặt ở nơi phục vụ đồng thời hai mục tiêu — vừa bảo vệ chất lượng, vừa giữ production chảy; constraint nào không phục vụ mục tiêu nào thì nên gỡ hoặc nới; và chuẩn chất lượng phải sẵn sàng nâng lên hoặc hạ xuống theo từng trường hợp. Ràng buộc cuối cùng là ràng buộc con người tự đặt lên chính mình: đứng sau các quyết định đã đưa ra khi xây dựng và vận hành hệ thống.

Nhận xét thêm: bài viết không đưa ra con số hay ngưỡng cụ thể nào cho các gate (ví dụ cyclomatic complexity bao nhiêu là đủ) — team phải tự định nghĩa bar của mình, và bài viết cũng không bàn cách đo "đủ khó" của một constraint ngoài việc nó có chặn được thay đổi xấu hay không.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Liệt kê các chiều chất lượng team quan tâm:** correctness, maintainability, performance, security, efficiency, comprehensibility — xếp thứ tự ưu tiên, vì không thể tối đa tất cả cùng lúc.
- [ ] **Bước 2 — Với mỗi chiều, định nghĩa ít nhất một gate có tiêu chí thoát rõ ràng:** ví dụ unit + property + acceptance test phải xanh; mutation testing không để bug lọt; metric complexity và độ dài dòng trong ngưỡng; quy tắc kiến trúc enforce bằng linter (ví dụ ESLint) có hook báo lỗi.
- [ ] **Bước 3 — Đặt gate ở cả ba thời điểm:** trước khi agent làm (quy tắc, quyền, kiến trúc), trong lúc làm (compiler, test fail nhanh), và trước production (CI chặn deploy, quét bảo mật cuối pipeline) — không dồn tất cả về cuối.
- [ ] **Bước 4 — Kiểm tra môi trường của agent:** build có xác định không, agent có đủ quyền không, test có đủ mạnh không, failure có ít tốn kém không; sửa môi trường trước khi trách agent.
- [ ] **Bước 5 — Định nghĩa "khi nào được bỏ qua việc đọc code":** chỉ bỏ qua ở low-stakes (không user, throwaway, prototype); stakes cao thì bắt buộc có người hoặc constraint đọc.
- [ ] **Bước 6 — Khi verification tắc nghẽn, chọn có chủ đích một trong ba:** mở rộng verification, giảm tốc độ agent tạo thay đổi, hoặc hạ bar — và ghi lại quyết định cùng lý do, thay vì để hàng đợi âm thầm phình ra.
- [ ] **Bước 7 — Siết chặt nơi quan tâm nhất, nới lỏng nơi khác:** rà soát định kỳ constraint nào không còn phục vụ mục tiêu chất lượng hay dòng chảy production thì gỡ hoặc nới.
- [ ] **Bước 8 — Dành sự chú ý của con người cho taste, intent và architecture:** chỉ kéo người vào khi guardrail tự động bị phá vỡ hoặc quyết định mang tính chủ quan.

## 4. Giới hạn

- Bài viết mang tính nguyên tắc, không đưa ngưỡng số cụ thể cho bất kỳ gate nào — team phải tự định nghĩa bar của mình.
- Mô hình constraint bỏ qua vấn đề autonomy: agent có thể làm đúng ý định nhưng thất bại khi thông tin thiếu hoặc yêu cầu mơ hồ, cả ở task lẫn ở cách harness được tham số hóa.
- "Hạ bar chất lượng" được nêu như một lựa chọn scaling hợp lệ, nhưng bài viết không đưa tiêu chí nào để quyết định khi nào hạ bar là chấp nhận được và khi nào là nguy hiểm.
- Một phần nội dung nằm trong các sơ đồ hình ảnh (ví dụ sơ đồ phân loại autonomy theo risk/evidence/track record, danh sách chi tiết của Guillermo Rauch) — bản text chỉ trích được ý chính qua caption, không đọc được toàn bộ chi tiết trong hình.
- Bài viết giả định team đã có CI, test và tooling đủ mạnh để làm gate; với codebase chưa có hạ tầng đó, bước đầu tiên là xây gate chứ không phải siết agent.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/agentic-code-quality/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-08-08
