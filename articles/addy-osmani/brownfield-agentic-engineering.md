---
title: "Brownfield Agentic Engineering"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/brownfield-agentic-engineering/"
date_read: 2026-11-16
topic: brownfield
source: addy-osmani
type: pattern
applies_to: [brownfield, solo, team]
tool: []
status: distilled
---

# Brownfield Agentic Engineering

## 1. Tóm tắt

Codebase cũ (brownfield) không còn là mô tả đầy đủ về cách hệ thống thực sự vận hành: kiến thức tổ chức, dịch vụ legacy và kỳ vọng của các team khác nằm ngoài cây thư mục. Thả agent vào đó mà không giám sát thì dễ được code "chạy được" nhưng sai thiết kế hệ thống và test giòn. Bài viết đưa ra cách làm việc với agent trong codebase cũ: phân vùng theo rủi ro, ghi lại những gì code không nói được, khóa hành vi hiện tại bằng characterization test trước khi thay đổi, và di trú theo đơn vị hoàn chỉnh — với mục tiêu tối ưu là thay đổi rẻ mà vẫn an toàn.

## 2. Ý chính

**Codebase cũ là bài toán ràng buộc ẩn, không phải bài toán viết code.** Repo không còn mô tả đầy đủ hành vi thực tế của hệ thống; institutional knowledge, duct tape, legacy service và kỳ vọng của team khác sống ngoài cây thư mục. Muốn thay đổi an toàn phải học các ràng buộc đó trước khi viết code mới, và chứng minh thay đổi không phá vỡ chúng. Tác giả lưu ý một góc nhìn mới: ngay khi agent thả code mà con người không tự viết từng quyết định, ta đã ở trong một brownfield project — vì vậy nguyên tắc này áp dụng rộng hơn cả codebase lâu đời.

**Phân vùng codebase trước khi agent chạm vào (Zones).** Chia codebase thành 3 vùng theo rủi ro, và vùng quyết định agent được làm gì ở đó:
- **Green (xanh lá) — an toàn:** test coverage tốt, convention hiện đại, isolation tốt. Agent được chạy vòng lặp chặt (tight loop) tự lặp lại.
- **Yellow (vàng) — chất lượng lẫn lộn:** coverage không tin cậy hoàn toàn. Agent chỉ được sửa code sau khi đã viết characterization test khóa hành vi hiện tại.
- **Red (đỏ) — nhạy cảm:** auth, billing, permissions, payroll — những thứ ít người hiểu rõ. Agent phải pair với con người ở mọi bước, hoặc không làm.
- Ba quy tắc biến zone thành quy trình thay vì ẩn dụ: **con người vẽ bản đồ, không phải agent** (để agent tự chọn thì nó bắt đầu từ file đáng sợ nhất, vì file đó có tên hấp dẫn nhất); **zone chỉ đổi khi đã xứng đáng** (yellow thành green khi characterization test đã có và owner của module đã review những thay đổi đầu tiên của agent); **zone quyết định động từ** (green = tight loop, yellow = tests first, red = pair hoặc không làm).

![Phân vùng codebase thành 3 zone Green / Yellow / Red và động từ tương ứng cho agent](assets/brownfield-agentic-engineering/01.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Chỉ ghi lại những gì code không nói được.** Agent suy ra được khá nhiều từ repo: cấu trúc module, call graph, naming, cách tổ chức test, những gì type và linter đã bắt. Đừng phí prose vào những thứ đó. Chỉ viết xuống: nuance riêng của business/team, trade-off giải thích *vì sao* hệ thống được cấu trúc như vậy, guideline không được tool nào enforce, domain rule, ràng buộc bên ngoài, và bối cảnh lịch sử đằng sau những đoạn code trông có vẻ sai. Nguyên tắc nền: **code là source of truth; mọi thứ thêm vào chỉ là phần không suy ra được dễ dàng.** Mức độ tự chủ của một thay đổi nên theo blast radius, observability và recoverability — không theo độ tự tin của model.

![Chỉ ghi lại những gì code không nói được: thứ agent suy ra được từ repo vs thứ đáng viết xuống](assets/brownfield-agentic-engineering/02.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Làm cho nghiên cứu sống sót qua session (comprehension memo).** Với việc yellow và red, chạy một pass chỉ-đọc riêng, tạo comprehension memo ngắn gọn, bền vững: entry points, owners, callers, abstraction hiện có, test, production signals, lịch sử liên quan, câu hỏi mở. Mọi khẳng định phải trích dẫn file, issue, ownership record hoặc dashboard. Nếu exploration không để lại artifact bền vững, agent tiếp theo phải trả lại tiền khảo cổ học — chat history không phải hệ thống ghi chép tốt, nhất là sau compaction. Sau nghiên cứu, bắt đầu planning với context sạch: hỏi mỗi phương án chạm vào file nào, bảo toàn invariant nào, đảo ngược ra sao; con người chọn hướng đi. Implementation dừng lại nếu phát hiện bản đồ sai. Review bắt đầu với context mới và làm ngược từ acceptance criteria — reviewer sạch dễ phát hiện test chứng minh implementation nhưng bỏ qua requirement hơn.

![Comprehension memo: từ research chỉ-đọc qua memo bền vững tới plan, implement và review với context mới](assets/brownfield-agentic-engineering/03.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Mỗi lần sửa lặp lại là một mảnh harness còn thiếu.** Instructions ghi lại fact bất thường của repo; skill đóng gói quy trình tái dùng (ví dụ: kiểm tra blast radius, verify schema change); plugin cho quyền truy cập có kiểm soát tới ownership catalog, incident archive, dashboard. Harness là môi trường làm việc quanh agent: context, tools, permissions, tests, logs, recovery. Bài kiểm tra thực tế: khi agent làm sai, nếu ta lặng lẽ sửa diff thì session sau lặp lại lỗi đó. Khi cùng một review comment xuất hiện lần nữa, hãy đưa nó vào lint rule, hook, type, test hoặc skill. Chỉ giữ prose cho ràng buộc không enforce được bằng máy. Deny rule, scoped credential hay CI check không cần phải nhớ. Theo thời gian, harness trở thành bản ghi các lỗi mà team đã quyết định không trả tiền hai lần.

![Thang đưa correction lặp lại vào harness: từ sửa lặng lẽ, review comment, prose, skill, lint/hook/test tới deny rule được enforce](assets/brownfield-agentic-engineering/04.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Bắt đầu bằng việc zero-risk: khóa hành vi hôm nay trước khi cải thiện nó.** Đừng bắt đầu bằng "viết lại monolith bằng Rust". Trình tự: (1) giải thích hệ thống vận hành ra sao hôm nay (không sửa gì); (2) viết characterization test khóa hành vi hiện tại — kể cả phần xấu, vì trong hệ thống cũ, một phần hành vi xấu đó chính là thứ business đang chạy, và agent sẽ vui vẻ "sửa" nó trong khi test suite vẫn xanh; (3) mechanical transform (codemod, rename, move — nhàm chán và diff được); (4) inventory dead code và unused export (liệt kê, chưa cần xóa); (5) chỉ sau đó mới chạm phần khó. **Một session không được vừa viết test vừa làm cho test pass** — pin hành vi trước, ở pass riêng hoặc do con người làm; nếu không, suite xanh chỉ mã hóa implementation vừa bịa ra.

![Trình tự zero-risk: giải thích hệ thống → pin hành vi bằng characterization test → transform cơ học → inventory dead code](assets/brownfield-agentic-engineering/05.webp)
*Hình gốc từ bài viết của Addy Osmani.*
 Khi không có test suite trung thực, dùng cách chạy song song: replay/shadow traffic lên cả old path và new path, diff payload, chỉ promote khi khớp. Netflix dùng đúng cách này trong GraphQL cutover; GitHub có thư viện Scientist làm việc tương tự (gửi call tới cả hai path, trả về đáp án cũ, diff đáp án mới ở nền). Một bề mặt mà chỉ production traffic mới thực sự hiểu thì theo định nghĩa là red zone, cho tới khi có stand-in cho traffic đó.

![Chạy song song old path và new path, diff payload, chỉ promote khi khớp (Scientist, Netflix GraphQL cutover)](assets/brownfield-agentic-engineering/06.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Di trú theo đơn vị hoàn chỉnh.** Migration hoàn tất khi new path hoạt động **và** old dependency đã biến mất một cách chứng minh được. Migration dở dang đặc biệt gây rối cho agent: search trả về cách cũ ở 40 file, cách mới ở 12 file, và một shim trình bày cả hai như đều hiện hành — agent thấy tiền lệ mâu thuẫn. Thà hoàn thành một route end-to-end (kể cả xóa old path) còn hơn convert 30 file rồi để cả hai pattern cùng sống. Nếu việc xóa là ticket cleanup tương lai thì migration unit chưa hoàn tất. Test vẫn xanh trong khi replacement vẫn lặng lẽ gọi legacy implementation — nghiên cứu SWE Refactor Bench gọi đây là "migration blindness": trên 520 agent runs, 340 qua migration audit nhưng chỉ 28 qua cả ba giai đoạn (migration audit, behavioral test, independent verification), tức 5,4% trên 8 frontier model. Nếu codemod làm được thay đổi routine thì dùng agent để viết và kiểm tra codemod, còn agent chỉ xử lý exception queue.

![Di trú theo đơn vị hoàn chỉnh: migration dở dang vs một route end-to-end, và migration blindness (28/520)](assets/brownfield-agentic-engineering/07.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Bài học từ các migration lớn — cái chuyển được giữa các công ty là cấu trúc quanh agent, không phải con số headline.** Bun port Zig sang Rust: codebase 535.000 dòng, khoảng 50 workflow trong 11 ngày, hai adversarial reviewer cho mỗi unit và toàn bộ test suite hiện có làm merge gate; phần đáng copy là hàng giờ bỏ vào porting guide map Zig idiom sang Rust trước khi agent chạy. Anthropic stress-test rulebook của mình trên một mini-migration dùng một lần rồi vứt output trước khi chạy rộng. Nghiên cứu có kiểm soát VB6 sang C#: 92% behavioral equivalence với feature đơn giản, 47% với feature phức tạp (trung bình 70% trên 12 feature; feature phức tạp tốn gấp ~6 lần token) — unit size là đòn bẩy. Stripe chuyển 3,7 triệu dòng sang TypeScript trong một PR, không dùng agent, sau nhiều tháng làm codemod; artifact bền vững là migration machine. Spotify merge hơn 650 agent PR mỗi tháng trên rails mà Backstage và Fleet Management đã dựng từ nhiều năm trước (hình trong bài gốc ghi rõ: Fleet Management có từ 2022, agent chỉ cắm vào từ 2025). Asana dọn backlog Enzyme nhiều năm trong hai tuần với chi phí khoảng 12.000 USD model và hạ tầng — tác giả lưu ý đó chỉ là bill token do vendor báo cáo, không phải nghiên cứu tiết kiệm có kiểm soát, và không thay thế ước tính staffing 5 năm trên sổ sách. Phần chuyển được: migration cơ khí hẹp, suite đã có sẵn, con người vẫn review mọi thay đổi. Shopify rebuild app Shop từ React Native sang Swift/Kotlin native trong 12 tuần với team nhỏ và checkpoint cỡ màn hình có agent gate; app merchant lớn hơn vẫn là bài toán brownfield: hàng trăm màn hình, tích hợp platform sâu, cùng gate, đồng hồ dài hơn.

![Bảng tổng kết các migration lớn: Bun, VB6→C#, Stripe, Spotify, Asana — cái chuyển được là cấu trúc, không phải con số](assets/brownfield-agentic-engineering/08.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Agent thay đổi giá của việc thử, không thay đổi bằng chứng cần để chọn.** Agent làm việc thử nhiều implementation khả thi rẻ hơn nhiều — có thể implement tất cả các phương án cạnh tranh, chạy cùng unit test, profile hiệu năng rồi mới quyết định — nhưng bằng chứng cần để chọn một phương án vẫn như cũ.

**Song song hóa sau cùng (parallelize last).** Song song nhân lên bottleneck đã có: automated verification xử lý được 5 thay đổi đã kiểm tra; một senior đọc từng dòng thì thành hàng đợi, chú ý phân mảnh, rồi phê duyệt hình thức. Chỉ fan-out sau khi một unit đã có judge đáng tin (nói "không" một cách tin cậy), recovery path rẻ khi sai, và review format con người hấp thụ được. Automated review nên mở đầu bằng intent, invariant đã đổi, kết quả test, parity mismatch và rollback route — full diff vẫn có sẵn phía sau. Chú ý của con người đi trước tới blast radius lớn nhất và oracle yếu nhất. Worktree isolate thay đổi, không isolate hành vi: chúng có thể chia sẻ Git metadata, credential, local service và network. Agent không giám sát mà tiêu thụ nội dung không tin cậy cần sandbox mạnh hơn và scoped credential.

![Song song hóa sau cùng: 3 điều kiện trước khi fan-out và format review tự động nên mở đầu bằng gì](assets/brownfield-agentic-engineering/09.webp)
*Hình gốc từ bài viết của Addy Osmani.*


**Agent định giá sự mơ hồ.** Số dòng generated không nói codebase có cải thiện không. Nên track: lead time, review minutes, human interventions, escaped defects, rollbacks, oracle mismatches, suppression còn sót lại. Với migration, track thêm: old imports còn lại, traffic phục vụ bởi new path, parity mismatches, legacy dependency đã gỡ. Bẫy: suite xanh trong khi toàn bộ traffic vẫn đi old path là busywork. Sau lần sửa, agent nên để lại hơn cả bản sửa: một synthetic user journey, một ownership record và một regression test — vì thứ kỹ sư và agent tiếp theo thừa hưởng cũng quan trọng.

![Agent định giá sự mơ hồ: metric nên track cho agent work và migration, thay vì số dòng generated](assets/brownfield-agentic-engineering/10.webp)
*Hình gốc từ bài viết của Addy Osmani.*


Nhận xét thêm: bài này là bài dài và dày nhất trong 5 bài, và là bài duy nhất tập trung vào brownfield; các pattern zone/blast radius/characterization test của nó cũng là nền tảng cho bài "Human judgment doesn't leave the software factory" (cùng đợt) — hai bài bổ sung nhau hơn là trùng lặp, vì bài này nói về *cách làm việc trong* codebase cũ, bài kia nói về *nơi đặt* phán đoán con người trong factory.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Vẽ bản đồ zone bằng tay:** liệt kê module theo 3 vùng green/yellow/red (red: auth, billing, permissions, payroll và bất cứ thứ gì ít người hiểu). Ghi zone vào file repo (ví dụ AGENTS.md) kèm động từ cho từng vùng. Tiêu chí thoát: mọi module nhạy cảm đã có zone; không module nào chưa phân loại mà agent được chạm vào.
- [ ] **Bước 2 — Viết "những gì code không nói được":** chỉ ghi nuance business, trade-off "vì sao", guideline không tool nào enforce, domain rule, ràng buộc ngoài và lịch sử của code trông sai. Xóa mọi đoạn mà agent suy ra được từ code (cấu trúc module, naming, tổ chức test). Tiêu chí thoát: file ngắn, mỗi khẳng định đều là thứ không đọc được từ code.
- [ ] **Bước 3 — Trước mọi việc yellow/red: chạy pass research chỉ-đọc, xuất comprehension memo** (entry points, owners, callers, abstraction, test, production signals, lịch sử, câu hỏi mở; mọi claim trích dẫn file/issue/dashboard). Tiêu chí thoát: memo đã lưu thành file bền vững trong repo, không chỉ nằm trong chat.
- [ ] **Bước 4 — Planning với context sạch:** liệt kê file mỗi phương án chạm vào, invariant bảo toàn, cách đảo ngược; con người chọn hướng đi. Implementation dừng ngay nếu phát hiện bản đồ sai.
- [ ] **Bước 5 — Review với context mới, làm ngược từ acceptance criteria:** reviewer không dùng lại context của implementer. Tiêu chí thoát: reviewer xác nhận test chứng minh requirement, không chỉ chứng minh implementation.
- [ ] **Bước 6 — Khóa hành vi trước khi sửa:** viết characterization test pin hành vi hiện tại (kể cả phần xấu) ở pass riêng hoặc do người làm; chỉ sau đó mới cho agent sửa. Với bề mặt không có test trung thực, chạy song song old/new path, diff payload, chỉ promote khi khớp.
- [ ] **Bước 7 — Di trú theo đơn vị hoàn chỉnh:** mỗi unit phải xong end-to-end gồm xóa old path; không để shim trình bày cả hai pattern như hiện hành. Tiêu chí thoát: không còn file nào gọi legacy code của unit đó; old import = 0.
- [ ] **Bước 8 — Đưa correction lặp lại vào harness:** review comment xuất hiện lần hai thì chuyển thành lint rule, hook, type, test hoặc skill; chỉ giữ prose cho ràng buộc không enforce được bằng máy.
- [ ] **Bước 9 — Song song hóa sau cùng:** chỉ fan-out khi một unit đã có judge đáng tin, recovery path rẻ và review format hấp thụ được; review tự động mở đầu bằng intent, invariant đổi, kết quả test, parity mismatch, rollback route.
- [ ] **Bước 10 — Track đúng metric:** lead time, review minutes, human interventions, escaped defects, rollbacks, oracle mismatches; với migration thêm old imports còn lại, traffic trên new path, parity mismatches, legacy dependency đã gỡ. Không dùng số dòng generated làm thước đo.

## 4. Giới hạn

- Bài viết là tổng hợp kinh nghiệm và case study, không phải nghiên cứu có kiểm soát: các con số headline (Bun, Asana, Spotify) là báo cáo của vendor/công ty, tác giả tự cảnh báo không nên copy con số mà copy cấu trúc.
- Một số số liệu có tranh cãi ngay trong bài: Bun là công ty thuộc Anthropic, và Zig's Andrew Kelley phản đối điều các test chứng minh — nên đừng trích con số Bun như bằng chứng hiệu quả tuyệt đối.
- Pattern zone và characterization test giả định codebase đủ lớn và team đủ người để có owner từng module; với project solo nhỏ, chi phí vẽ bản đồ và viết memo có thể nặng hơn lợi ích — áp dụng ở mức rút gọn.
- Characterization test khóa cả hành vi xấu: cần phân biệt rõ "hành vi xấu nhưng business đang chạy" (giữ) với "bug thật sự" (sửa có chủ đích) — bài không đưa tiêu chí phân biệt, quyết định này vẫn thuộc về con người.
- Shadow/replay traffic đòi hỏi hạ tầng (khả năng chạy song song hai path và diff payload) mà nhiều team nhỏ không có sẵn.
- Bài viết ngày 14/09/2026; các tool và thực hành agent thay đổi nhanh, một số ví dụ (Scientist, Stripe, Bun) có thể lỗi thời theo thời gian.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/brownfield-agentic-engineering/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-09-14
- Nghiên cứu trích dẫn trong bài: SWE Refactor Bench (arxiv.org) — 520 agent runs, 28/520 (5,4%) qua cả ba giai đoạn kiểm chứng; nghiên cứu VB6-to-C# (arXiv 2608.28972) — 92% equivalence với feature đơn giản, 47% với feature phức tạp.
