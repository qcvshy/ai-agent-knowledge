---
title: "How to write a good spec for AI agents"
author: Addy Osmani
source_url: "https://addyo.substack.com/p/how-to-write-a-good-spec-for-ai-agents"
date_read: 2026-11-16
topic: spec-va-ke-hoach
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# How to write a good spec for AI agents

## 1. Tóm tắt

Viết spec cho AI agent khác viết spec cho người: spec phải ngắn gọn, có cấu trúc, vừa đủ chi tiết để dẫn dắt agent mà không vượt quá "ngân sách chú ý" của model — nhồi một spec khổng lồ vào một prompt sẽ làm model mất tập trung và đi chệch hướng. Bài viết đưa ra 5 nguyên tắc viết spec tốt, checklist 6 lĩnh vực cốt lõi (rút ra từ phân tích hơn 2.500 file cấu hình agent của GitHub), hệ ranh giới 3 tầng (Always / Ask first / Never) và vòng lặp kiểm tra – phản hồi – tinh chỉnh để spec luôn là "source of truth" sống cùng project.

## 2. Ý chính

**Nguyên tắc 1 — Bắt đầu bằng spec cấp cao ngắn gọn, để AI mở rộng thành plan chi tiết.** Thay vì thiết kế quá kỹ từ đầu, viết một "product brief" gồm mục tiêu và vài yêu cầu cốt lõi, rồi nhờ agent triển khai thành spec đầy đủ (ví dụ thành file `spec.md`). Cách này tận dụng điểm mạnh của LLM là triển khai chi tiết, còn con người giữ quyền định hướng. Trước khi viết code, đọc lại và sửa spec do AI tạo ra — kiểm tra xem có đúng ý mình không, có chi tiết nào bịa đặt hay lệch hướng không.

**Nguyên tắc 2 — Dùng Plan Mode để ép planning-first.** Các tool như Claude Code có Plan Mode (Shift+Tab) giới hạn agent ở thao tác chỉ đọc: agent được phân tích codebase, đặt câu hỏi làm rõ điểm mơ hồ, rà soát kiến trúc, rủi ro bảo mật và chiến lược test — nhưng không được viết code cho tới khi bạn cho phép. Chỉ thoát Plan Mode khi plan không còn chỗ nào có thể hiểu sai. Việc này tránh cái bẫy nhảy thẳng vào sinh code khi spec chưa chắc.

**Nguyên tắc 3 — Spec phải có cấu trúc như tài liệu PRD, với 6 lĩnh vực cốt lõi.** Phân tích hơn 2.500 file cấu hình agent của GitHub cho thấy các spec hiệu quả nhất đều bao phủ 6 lĩnh vực sau (dùng làm checklist kiểm tra tính đầy đủ):
1. **Commands:** ghi lệnh thực thi đầy đủ kèm flag (`npm test`, `pytest -v`, `npm run build`), không chỉ tên tool.
2. **Testing:** chạy test thế nào, dùng framework nào, file test ở đâu, kỳ vọng coverage ra sao.
3. **Project structure:** code nguồn, test, docs nằm ở đâu — ghi rõ ràng, ví dụ `src/` cho code, `tests/` cho test, `docs/` cho tài liệu.
4. **Code style:** một đoạn code mẫu thể hiện style thật có giá trị hơn ba đoạn mô tả; kèm quy ước đặt tên và định dạng.
5. **Git workflow:** quy ước đặt tên branch, format commit message, yêu cầu với PR.
6. **Boundaries:** agent tuyệt đối không được chạm vào cái gì — secrets, thư mục vendor, config production. "Never commit secrets" là constraint hữu ích phổ biến nhất trong nghiên cứu của GitHub.

Ngoài ra: ghi rõ stack kèm phiên bản ("React 18 với TypeScript, Vite, Tailwind CSS", không phải "dự án React"); dùng format nhất quán (Markdown heading hoặc tag kiểu XML) vì model xử lý văn bản có cấu trúc tốt hơn văn xuôi tự do; spec hướng tới mục tiêu (what và why) hơn là chi tiết how ở giai đoạn đầu.

**Nguyên tắc 4 — Tích hợp spec vào toolchain, coi spec là "executable artifact".** Spec không viết xong rồi cất đi mà điều khiển implementation, checklist và chia task. GitHub Spec Kit dùng workflow 4 giai đoạn có cổng kiểm soát:
1. **Specify:** mô tả cấp cao (what và why, user journey, tiêu chí thành công) để agent tạo spec chi tiết.
2. **Plan:** đưa stack, kiến trúc, ràng buộc để agent tạo plan kỹ thuật; có thể yêu cầu nhiều phương án để so sánh.
3. **Tasks:** agent chia spec và plan thành các task nhỏ, kiểm chứng độc lập được (kiểu TDD cho agent) — ví dụ thay vì "build authentication" thì thành "tạo endpoint đăng ký user có validate định dạng email".
4. **Implement:** agent làm từng task; con người verify ở mỗi giai đoạn trước khi sang giai đoạn sau.

![Sơ đồ workflow Spec Kit: Specify, Plan, Tasks, Implement, mỗi giai đoạn đều có Validate](assets/how-to-write-a-good-spec-for-ai-agents/01-spec-driven-workflow.jpeg)

*Hình gốc từ bài viết của Addy Osmani.*

**Điều kiện thoát / tiêu chí kết thúc:** không chuyển giai đoạn khi giai đoạn hiện tại chưa được validate; "done" phải được định nghĩa bằng test hoặc tiêu chí thành công trong spec, không phải bằng cảm giác "có vẻ xong". Hình trong bài gốc vẽ vòng lặp này thành SPEC (refine) → CODE (generate) → TEST (verify): test fail thì quay lại bước code, test pass mới coi là done.

![Sơ đồ vòng lặp SPEC (refine) → CODE (generate) → TEST (verify): test fail quay lại code, test pass mới done](assets/how-to-write-a-good-spec-for-ai-agents/04-spec-iteration-loop.jpeg)

*Hình gốc từ bài viết của Addy Osmani.*

**Nguyên tắc 5 — Chia nhỏ: một nhiệm vụ tập trung mỗi lần (divide and conquer).** Nhồi toàn bộ project vào một prompt gây "curse of instructions" — càng nhiều chỉ thị cùng lúc, model càng khó tuân thủ hết (nghiên cứu cho thấy ngay cả GPT-4 và Claude cũng gặp vấn đề này). Các kỹ thuật chia nhỏ:
- **Chia spec theo phase hoặc component:** tách file/section (ví dụ SPEC_backend.md, SPEC_frontend.md), mỗi task chỉ nạp phần spec liên quan cộng các ràng buộc toàn cục.

![Sơ đồ so sánh monolithic prompt với modular prompts theo từng task](assets/how-to-write-a-good-spec-for-ai-agents/02-modular-specs.jpeg)

*Hình gốc từ bài viết của Addy Osmani.*
- **Extended TOC / tóm tắt phân tầng:** nhờ agent tóm tắt spec thành outline ngắn kèm tag tham chiếu tới section chi tiết; giữ "bản đồ tổng thể" trong prompt, chi tiết chỉ nạp khi cần.
- **Sub-agent hoặc skill cho từng phần spec:** mỗi sub-agent có context riêng và system prompt riêng (ví dụ Database Designer chỉ biết phần data model), agent chính điều phối.
- **Agent song song để tăng throughput:** một agent viết code, một agent viết test; hoặc build các component độc lập cùng lúc. Bắt đầu tối đa 2-3 agent, dùng MCP để chia sẻ tool, và định ranh giới rõ ràng để các agent không giẫm chân nhau. Bảng so sánh trong bài: single agent đơn giản, dễ debug, hợp module độc lập và project vừa/nhỏ; multi-agent throughput cao, hợp codebase lớn, nhưng tốn công điều phối và cần bộ nhớ chung.

**Cơ chế kiểm soát chất lượng trong spec:**
- **Ranh giới 3 tầng:** ✅ Always do (luôn làm, không cần hỏi — ví dụ luôn chạy test trước commit), ⚠️ Ask first (hỏi trước khi làm — sửa schema DB, thêm dependency, đổi CI/CD), 🚫 Never do (cấm tuyệt đối — commit secret, sửa `node_modules/`, xóa test đang fail khi chưa được phép).

![Sơ đồ ranh giới 3 tầng: Always do, Ask first, Never do](assets/how-to-write-a-good-spec-for-ai-agents/03-three-tier-boundaries.jpeg)

*Hình gốc từ bài viết của Addy Osmani.*
- **Tự kiểm chứng (self-verification):** dặn agent sau khi implement thì đối chiếu kết quả với spec, liệt kê yêu cầu nào chưa đáp ứng.
- **LLM-as-a-Judge:** dùng agent thứ hai (hoặc prompt riêng) review output của agent đầu theo tiêu chí chất lượng trong spec — hiệu quả với tiêu chí chủ quan như style, readability.
- **Conformance testing:** bộ test độc lập với ngôn ngữ (thường dạng YAML) đóng vai trò hợp đồng: code của agent phải pass toàn bộ case; ghi tiêu chí conformance trong mục Success của spec.
- **Đưa domain knowledge của mình vào spec:** quan hệ many-to-many giữa product và category, thư viện nào hay gặp lỗi, workaround cho bug của library ở version cụ thể — đây là thứ biến output trung bình thành output robust.
- **Spec là living document:** cập nhật spec mỗi khi có quyết định mới hoặc phát hiện thông tin mới; commit spec vào repo để giữ lịch sử, agent có thể đọc git diff/blame để hiểu thay đổi.
- **Tối giản cho task đơn giản:** task đơn giản thì spec nặng gây rối hơn là giúp; chỉnh độ chi tiết của spec theo độ phức tạp của task.

**Anti-pattern cần tránh (theo bài viết):** prompt mơ hồ ("build me something cool"); nhồi context quá dài mà không tóm tắt; bỏ qua review của con người (quy tắc của Willison: "không commit code mà mình không giải thích được cho người khác"); nhầm lẫn vibe coding với production engineering — prototype nhanh bằng AI thì được, nhưng ship lên production mà không có spec, test, review nghiêm ngặt thì sẽ gặp rắc rối; bỏ qua "lethal trifecta" của Willison — tốc độ (agent làm nhanh hơn khả năng review), tính không xác định (cùng input, output khác nhau), chi phí (khuyến khích cắt giảm khâu kiểm chứng).

Nhận xét thêm: checklist 6 lĩnh vực cốt lõi có thể dùng thẳng làm template SPEC.md hoặc AGENTS.md cho repo mới. Nhận xét thêm: nguyên tắc "chia nhỏ" trong bài này trùng với bài workflow 2026 của cùng tác giả — hai bài củng cố lẫn nhau, nên đọc kèm.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Viết spec cấp cao:** mô tả mục tiêu, người dùng, tiêu chí thành công trong 1 đoạn ngắn (what và why, chưa cần how).
- [ ] **Bước 2 — Nhờ AI mở rộng:** prompt agent tạo spec chi tiết từ brief trên; đọc lại toàn bộ spec, sửa chỗ bịa đặt hoặc lệch hướng trước khi làm tiếp.
- [ ] **Bước 3 — Kiểm tra 6 lĩnh vực cốt lõi:** commands, testing, project structure, code style, git workflow, boundaries — thiếu mục nào thì bổ sung.
- [ ] **Bước 4 — Ghi ranh giới 3 tầng:** liệt kê rõ Always do / Ask first / Never do, trong đó luôn có "Never commit secrets".
- [ ] **Bước 5 — Plan Mode trước, code sau:** bật Plan Mode (chỉ đọc), để agent đặt câu hỏi làm rõ, rà soát kiến trúc, bảo mật, test; chỉ thoát Plan Mode khi plan không còn điểm mơ hồ.
- [ ] **Bước 6 — Lưu spec thành file và commit:** lưu `SPEC.md` trong repo; spec này là source of truth cho mọi session sau.
- [ ] **Bước 7 — Chia task nhỏ:** nhờ agent chia plan thành task kiểm chứng độc lập được; mỗi task chỉ nạp phần spec liên quan, không nhồi toàn bộ spec.
- [ ] **Bước 8 — Định nghĩa "done" trước khi implement:** ghi tiêu chí thành công/test phải pass trong spec; sau mỗi task, bắt agent tự đối chiếu output với spec và liệt kê yêu cầu chưa đáp ứng.
- [ ] **Bước 9 — Cập nhật spec khi thay đổi:** mỗi quyết định mới hoặc thay đổi data model đều phải phản ánh vào spec, rồi đồng bộ lại với agent ("spec đã cập nhật như sau...").
- [ ] **Bước 10 — Task phức tạp mới dùng sub-agent/song song:** tối đa 2-3 agent lúc đầu, task độc lập, ranh giới rõ ràng; task đơn giản thì dùng một agent và spec ngắn gọn.

## 4. Giới hạn

- Task đơn giản, độc lập thì spec chi tiết gây rối hơn là giúp — chỉnh độ chi tiết theo độ phức tạp của task.
- Spec càng dài, model càng khó tuân thủ hết mọi chỉ thị ("curse of instructions") — giải pháp là chia nhỏ và tóm tắt phân tầng, không phải viết thêm.
- Multi-agent và agent song song làm tăng overhead điều phối, cần bộ nhớ chung và quản lý phụ thuộc giữa các sub-spec; tác giả cũng thừa nhận chạy nhiều agent "hiệu quả đến ngạc nhiên, nhưng mệt mỏi về mặt tinh thần".
- Nhiều kỹ thuật trong bài gắn với tính năng của tool cụ thể (Plan Mode của Claude Code, sub-agent của Claude Code, GitHub Spec Kit) — nguyên tắc thì dùng được chung, nhưng cách triển khai phải điều chỉnh theo tool đang dùng.
- Nghiên cứu GitHub về 2.500+ file cấu hình là phân tích quan sát trên file cấu hình, không phải thử nghiệm đối chứng — kết luận "6 lĩnh vực cốt lõi" là mẫu hình phổ biến, không phải quy luật đã chứng minh nhân quả.
- Lĩnh vực AI agent thay đổi nhanh; các tool và best practice trong bài có thể lỗi thời, tác giả khuyên theo dõi thêm blog của Simon Willison, Andrej Karpathy.

## 5. Nguồn

- Bài gốc: https://addyo.substack.com/p/how-to-write-a-good-spec-for-ai-agents
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Số liệu trong bài dẫn từ: GitHub — phân tích hơn 2.500 file cấu hình agent (github.blog); nghiên cứu về "curse of instructions" (OpenReview); quan sát của Simon Willison.
