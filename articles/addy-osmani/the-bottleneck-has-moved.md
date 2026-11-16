---
title: "The bottleneck has moved from writing code to knowing it's correct."
author: Addy Osmani
source_url: "https://addyo.substack.com/p/agentic-verification"
date_read: 2026-11-16
topic: review-va-chat-luong
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: [fast-check, hypothesis, proptest]
status: distilled
---

# The bottleneck has moved from writing code to knowing it's correct.

## 1. Tóm tắt

Khi model đã đủ tốt để viết code hàng loạt, nút thắt cổ chai không còn là viết code mà là **biết code đó có đúng không**. Bài viết lập luận: thứ từng làm "good code" đắt đỏ — test, benchmark, spec, chạy e2e thật — nay là thứ rẻ, có thể nhờ agent làm; vì vậy công việc của con người chuyển từ "đọc từng dòng" sang "xây vòng lặp mà agent tự chạy để verify công việc của chính nó". Agent nào tự verify được sẽ cho chất lượng cao hơn hẳn agent chỉ được con người verify, và tác giả nói thẳng: ông luôn chọn một feedback loop tốt hơn thay vì một model tốt hơn một chút. Bài này dành cho ai đang chạy agent mà vẫn review bằng cách đọc diff tay.

**Lưu ý về tên/URL bài:** trang Archive của Substack Elevate liệt kê bài này với tiêu đề "The bottleneck has moved from writing code to knowing it's correct." (14/10/2026), nhưng trang bài viết hiển thị tiêu đề "Agentic Verification" và URL slug là `/p/agentic-verification`. Nội dung trang khớp với mô tả của bài bottleneck (cùng câu mở đầu và ngày đăng 2026-10-14), nên ghi chú này dùng tiêu đề theo Archive và URL theo trang bài viết thực tế.

## 2. Ý chính

**Luận điểm trung tâm: verification là nơi chất lượng sinh ra.** Cho agent một cách tự verify công việc của nó thì chất lượng output cải thiện mạnh. Agent viết code "tốt hơn nhiều ở quy mô lớn" (much better on average at scale) — phần "at scale" đến từ verification, vì agent làm cho việc kiểm tra trở nên rẻ. Những thứ từng đắt (test, benchmark, spec, chạy e2e thật) nay là thứ rẻ, có thể nhờ agent làm. Hệ quả: công việc của con người ít còn là "review từng dòng" mà là "xây loop agent tự chạy được". **Điều kiện thoát của một vòng lặp agent:** agent tự chạy check, đọc output, thử lại cho tới khi pass check — trước khi bất kỳ con người nào phải nhìn vào. Ngoài ra, khi agent làm sai, hãy ghi lại (shared config, hook, hoặc test) để lỗi đó không lặp lại lần hai — để "taste" (gu thẩm mỹ/kinh nghiệm) được cộng dồn. Con người vẫn sở hữu thứ được ship, nhưng giờ họ review **bằng chứng**, không chỉ review diff.

**Hai vòng feedback, một nhanh một chậm.** Nếu agent không tự verify được output, nó thực chất đang đoán; và một phỏng đoán sai sẽ được verify bởi test suite của bạn — tức là vòng lặp qua lại: con người đọc diff, chạy test, checkout app, tìm bug, báo lại. Đó là vòng feedback chậm nhất, đắt nhất, và không scale được quá một con người. Ngược lại, nếu agent tự test được output của mình, nó sẽ viết change, chạy check, đọc output, thử lại nhiều lần cho tới khi pass check — tất cả diễn ra trước khi con người nhìn thấy gì. Tác giả khẳng định khó mà nói quá mức cải thiện chất lượng khi so sánh agent tự verify với vòng lặp do con người chi phối.

![Hai vòng lặp feedback — vòng do con người chi phối chậm và đắt, vòng agent tự verify nhanh và rẻ](assets/the-bottleneck-has-moved/img02.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Test có một định nghĩa mới.** Nhiều năm nay test là công cụ chính con người dùng để tìm bug và refactor an toàn. Những lý do đó vẫn đúng, nhưng giờ test còn là **cách agent cảm nhận thế giới và biết khi nào thì xong**. Không phải test nào cũng có giá trị ngang nhau cho mục đích này.

![Tổng quan các loại test đáng đầu tư cho agent — example test, property, E2E, differential và fast & deterministic](assets/the-bottleneck-has-moved/img01.png)
*Hình gốc từ bài viết của Addy Osmani.*

**E2E test là oracle tốt nhất cho agent.** Nếu chỉ được chọn một loại test, tác giả chọn E2E: nó mô tả việc người dùng thật làm (đăng ký, thêm hàng vào giỏ, checkout, thấy xác nhận), bỏ qua cấu trúc nội bộ của code và chỉ thấy những gì người dùng thấy. Vì vậy E2E rất khó bị "lừa": unit test dựa trên mock có thể pass trong khi feature vẫn hỏng — vì agent và test của bạn cùng chia sẻ một hiểu lầm. E2E thì khác: hoặc toàn bộ luồng chạy được, hoặc không. Giá trị riêng của E2E với agent (ngoài CI/CD):
- Chỉ bao phủ các user flow quan trọng, có ý nghĩa — không phải mọi path có thể.
- Cho biết sai ở đâu: screenshot, tracing và giải thích bước nào fail cho agent biết vấn đề là gì, thay vì để nó mò mẫm trong bóng tối ("Timeout after 30s" không nói lên gì).
- Chạy được cả trên cấu hình local của agent lẫn môi trường deploy.
- Định nghĩa "done": "Implement this feature" quá mơ hồ; "Make this E2E test pass" là mục tiêu agent tự đuổi theo được.
- **Đánh đổi thật:** E2E chậm hơn và flaky hơn unit test truyền thống. Lựa chọn không phải là loại bỏ chúng mà là ưu tiên một tập nhỏ test có giá trị cao.
- Ghi chú thêm trong bài (dẫn Lauren, @poteto): ngoài E2E, nên cho agent "tay và mắt" trên hệ thống thật đang chạy — một skill/CLI được duy trì để biết cách launch, điều khiển và quan sát app (CDP, simulator, API harness...) cộng với một **feature map**: danh mục theo góc nhìn người dùng — feature nào tồn tại, người dùng thật tới đó bằng cách nào, phím tắt/selector, kết quả kỳ vọng và các gotcha.

![E2E test 4 bước — sign up, add to cart, check out, see it worked](assets/the-bottleneck-has-moved/img03.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Property-based testing — test cái không được phép xảy ra.** Hầu hết test con người viết là test ví dụ: "với input này thì output phải là thế này" — tốt để đảm bảo thứ gì đó chạy được, nhưng kém trong việc đảm bảo thứ gì đó không bao giờ được fail, vì con người không nghĩ ra hết mọi input có thể fail. Property test đảo ngược tiền đề: đặt ra một quy tắc phải luôn đúng, rồi tool sinh hàng trăm/nghìn input để phá vỡ nó. Tool: fast-check (JS/TS), Hypothesis (Python), proptest (Rust). Khi tìm ra lỗi, input được rút gọn về case tối thiểu gây lỗi, không ném ra một blob dữ liệu ngẫu nhiên. Các property thường gặp ở gần như mọi project:
- Round-trip encoding: encode rồi decode ra đúng giá trị ban đầu; parse rồi serialize ra đúng giá trị ban đầu.
- Invariant: sort không đổi số lượng hay nội dung collection; số dư không bao giờ âm; tiền vào bằng tiền ra.
- Idempotency: migrate, normalize hoặc retry cùng một việc hai lần cho kết quả như làm một lần.
- Equivalence: hàm đã tối ưu cho cùng kết quả với hàm đơn giản, đúng.
- **Vì sao quan trọng với agent:** agent sẽ tự bịa ra test ví dụ mà nó pass theo logic nội bộ của chính nó; property buộc agent phải đối mặt với mọi input được sinh ra, không chỉ input nó chọn. Property cũng là cách đặc tả yêu cầu rất tốt: nói "tổng giỏ hàng luôn bằng tổng các line item" là một đặc tả mà agent dùng để viết code, còn generator thì đi tìm điểm sai lệch.
- **Checklist của tác giả khi dùng property test:** bắt đầu với hàm nhỏ, gần như thuần (parser, formatter, tính giá); viết property bằng tiếng Anh thường trước khi code nó; khi thư viện test tìm ra lỗi, lưu lại minimized test case để regression test; khi viết code mới, nhờ agent đưa property thay vì test ví dụ (nó làm việc này rất giỏi một khi được bảo); khi thay hệ thống cũ, sinh diff giữa hai hệ thống.
- Ghi chú thêm trong bài: Boris Cherny (Claude Code) còn dùng model (Lean, TLA+) cho những state machine, concurrency và data-flow khó nhằn nhất — prompt ngắn có thể phát hiện race condition và bug tinh vi bằng cách xây model, tìm counterexample, tái hiện rồi fix.

![Property-based testing — round-trip, invariants, idempotency, equivalence và shrink lỗi về case nhỏ nhất](assets/the-bottleneck-has-moved/img04.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Differential testing — hệ thống cũ làm oracle.** Một failure mode kinh điển của rewrite: hệ mới pass test suite mới nhưng lệch khỏi hệ cũ ở nhiều khác biệt nhỏ, không được ghi lại — khoảng cách giữa spec chính thức và hành vi thực tế. Người dùng dựa vào thứ thực sự chạy, không phải thứ spec nói là phải chạy. Differential testing lấp khoảng đó: chạy hệ cũ và hệ mới song song với cùng input; nếu output khác nhau thì hoặc là bug ở hệ mới, hoặc là thay đổi có chủ ý cần ghi lại thành breaking change. **Điều kiện thoát của vòng migration:** mọi khác biệt đều đã được giải thích — hoặc fix, hoặc ghi vào danh sách approved change kèm lý do. Bí quyết để tự tin: chuyển hết mọi thứ qua rồi mới xóa hệ cũ — chạy song song cả hai hệ là gấp đôi công hiểu từng hệ, và tạo ra hai cách khác nhau để migration hỏng. Lời khuyên thực hành:
- Normalize mọi thứ không quan trọng và thứ tự không mang ý nghĩa ngữ nghĩa trước khi so sánh, để không bị ngập trong false diff vô hạn.
- Theo dõi intended change trong danh sách approved change: mỗi thay đổi muốn làm đều ghi kèm lý do — giữ cho "khác nhau" không trở thành trạng thái chấp nhận được.
- Chọn input cho khôn: input chọn tay sẽ bỏ sót edge case hiếm; sinh input ngẫu nhiên, replay mẫu live traffic, hoặc cả hai. Việc này tương đương property-based testing với property "output hệ mới khớp output hệ cũ".
- Differential testing đặc biệt hợp với migration quy mô lớn có agent hỗ trợ: lặp lại vòng tweak hệ mới → chạy differential test → review mismatch → fix → chạy lại. Vì hệ cũ là oracle nên không cần giải thích từng edge case cho agent. Các team đã làm cả hai cách kể lại rằng đây là chuyển đổi từ "fix một chỗ hỏng rồi tạo ra chỗ hỏng khác" sang "tiến triển có phương pháp qua từng điểm so sánh".

![Differential testing — chạy hệ cũ và hệ mới với cùng input, so sánh output qua normalize và diff](assets/the-bottleneck-has-moved/img05.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Test phải nhanh và deterministic, nếu không agent học sai bài.** Đây không chỉ là tốn thời gian — mà là một bài huấn luyện. Nếu test chậm hoặc không ổn định, agent sẽ học rằng thỉnh thoảng retry test còn hơn cố fix vấn đề. Con người tử tế với hạ tầng test kém: ta biết test nào là flake, biết rerun CI khi fail, sẵn sàng chờ 20 phút cho một build có thể flaky. Agent thì học từ incentive của vòng lặp: nếu retry test fail mà thỉnh thoảng lại pass, nó sẽ chọn retry làm chiến lược ưa thích; nếu test chạy 15 phút, nó sẽ chạy ít lần hơn, gom nhiều change hơn giữa mỗi lần chạy, và mất khả năng xác định chính xác change nào gây lỗi. Cả hai failure mode đều làm agent tệ đi mà không có dấu hiệu thất bại nào nhìn thấy được — kết quả là output chất lượng thấp hơn cho con người review. Tác giả đưa ra hình mẫu "good" cho hạ tầng test của agent:
- Test suite chạy đủ nhanh để chạy trong mỗi chu kỳ; với core loop thì dưới 1 giây là tuyệt vời. Viết một command agent dễ tìm và chạy, kèm quiet flag phù hợp.
- Test suite cho cùng kết quả mỗi lần: dùng seeded randomness, frozen clock, controlled networking, isolated state. Nếu fail thì hệ thống đang hỏng.
- Test flaky tách khỏi suite chính và loại bỏ ngay lập tức. Một test flaky trong suite chính còn tệ hơn không có test nào, vì nó phá vỡ niềm tin vào mọi kết quả khác.
- Output ngắn gọn, đúng trọng tâm: message cụ thể về cái gì fail tốt hơn log dài về cái gì pass. Output thừa tốn attention và bandwidth tinh thần của agent mỗi turn.
- Vòng lặp đầu tiên nhanh cho agent; chạy E2E nặng và diff test trước khi integrate change.
- Coi hạ tầng test là một component mà agent phụ thuộc vào. Cải thiện nó có hiệu ứng cộng dồn tích cực lên mọi task.
- Thói quen thực hành thêm trong bài: restate mục tiêu rõ ràng ("restate what you think the success criteria are") trước khi code; dùng fresh-context hoặc reviewer agent riêng cho verification; coi chính test được sinh ra cũng là artifact cần soi xét (test này có thực sự phân biệt được implementation đúng với implementation "nghe có vẻ đúng" không?).

![Fast & deterministic — test chậm/flaky dạy agent bài sai, test nhanh và ổn định là chuẩn tốt](assets/the-bottleneck-has-moved/img06.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Kết luận của tác giả.** Trước khi bảo agent làm thứ gì, phải biết nó phải thành công ở cái gì: một E2E workflow, một property cụ thể, hay một so sánh với hệ thống trước. Bất cứ thứ gì cũng phải nhanh và deterministic, rồi để agent iterate trên solution. Công việc của bạn không cần là đọc từng dòng output, nhưng bạn cần định nghĩa success trông như thế nào — bạn đang dùng judgment của mình tốt hơn, và nó scale tốt hơn việc bạn đọc diff bao giờ hết. Khi test agent của bạn, cần có ví dụ về thứ nên xảy ra và property về thứ không được xảy ra; để thắng, quy trình test của agent cần nhanh và chính xác.

Nhận xét thêm: bài viết không đưa ra số liệu đo lường mức cải thiện chất lượng khi thêm self-verification (ví dụ tỷ lệ bug giảm bao nhiêu) — các khẳng định là kinh nghiệm và lập luận của tác giả, không phải kết quả thử nghiệm đối chứng. Nhận xét thêm: luận điểm "test là cách agent biết khi nào xong" nối trực tiếp với nguyên tắc "Verification is non-negotiable" trong bài Agent Skills của cùng tác giả — hai bài bổ sung cho nhau: bài Skills nói verification phải có bằng chứng, bài này nói bằng chứng đó nên là loại check nào (E2E, property, differential) và hạ tầng test phải nhanh/deterministic ra sao.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Định nghĩa "done" trước khi giao việc:** viết ra success criteria dưới dạng E2E workflow, property, hoặc so sánh với hệ cũ — trước khi agent viết một dòng code nào; bảo agent restate lại success criteria nó hiểu, rồi mới cho code.
- [ ] **Bước 2 — Viết E2E test cho flow người dùng quan trọng nhất trước:** chọn 3–5 flow có ý nghĩa nhất (đăng ký, thêm giỏ, checkout, xác nhận...); mỗi test phải cho screenshot/tracing và chỉ rõ bước nào fail.
- [ ] **Bước 3 — Bổ sung property test cho hàm thuần nhỏ:** bắt đầu với parser, formatter, tính giá; viết property bằng tiếng Anh thường trước ("tổng giỏ luôn bằng tổng line item"), rồi nhờ agent implement property bằng fast-check / Hypothesis / proptest; lưu minimized failing case làm regression test.
- [ ] **Bước 4 — Với migration/rewrite, dựng differential harness trước khi viết code mới:** chạy hệ cũ và hệ mới song song trên cùng input (sinh ngẫu nhiên + replay mẫu live traffic); normalize khác biệt không quan trọng; mọi mismatch hoặc fix hoặc ghi vào danh sách approved change kèm lý do; chỉ xóa hệ cũ khi diff đã sạch.
- [ ] **Bước 5 — Làm test suite nhanh và deterministic:** đo thời gian chạy core loop, mục tiêu dưới 1 giây; dùng seeded randomness, frozen clock, controlled networking, isolated state; viết một command duy nhất agent dễ tìm và chạy, kèm quiet flag.
- [ ] **Bước 6 — Tách và xóa test flaky ngay:** test flaky ra khỏi suite chính ngay khi phát hiện; không để agent học thói quen retry thay vì fix.
- [ ] **Bước 7 — Rút ngắn output của test:** chỉ in message cụ thể về cái fail; bỏ log dài về cái pass để tiết kiệm attention của agent mỗi turn.
- [ ] **Bước 8 — Ghi lại lỗi để taste cộng dồn:** mỗi lần agent làm sai, ghi vào shared config, hook hoặc test để lỗi đó không lặp lại lần hai.
- [ ] **Bước 9 — Cho agent "tay và mắt" trên hệ thật:** duy trì skill/CLI để launch, điều khiển và quan sát app đang chạy (CDP, simulator, API harness) kèm feature map theo góc nhìn người dùng (feature nào, tới bằng cách nào, kết quả kỳ vọng, gotcha).
- [ ] **Bước 10 — Dùng reviewer agent riêng cho verification:** fresh-context hoặc agent reviewer độc lập để verify; và soi xét chính test được sinh ra — test này có phân biệt được implementation đúng với implementation "nghe có vẻ đúng" không?

## 4. Giới hạn

- Bài viết là lập luận và kinh nghiệm của tác giả, không kèm số liệu đo lường (ví dụ: self-verification giảm bug bao nhiêu %); áp dụng vào team thì nên tự đo trước/sau.
- E2E test được ca ngợi nhưng tác giả thừa nhận trade-off thật: chậm và flaky hơn unit test — chỉ nên giữ một tập nhỏ test giá trị cao, không phải phủ mọi path bằng E2E.
- Property-based và differential testing đòi hỏi đầu tư hạ tầng (generator, harness so sánh, normalize output); với project nhỏ hoặc codebase chưa có test nền, chi phí setup ban đầu có thể lớn hơn lợi ích ngay lập tức.
- "Test nhanh dưới 1 giây" là mục tiêu cho core loop, không phải cho toàn bộ suite — E2E nặng và diff test vẫn cần chạy trước khi integrate, theo chính tác giả.
- Bài tập trung vào code; các loại verification khác (review bảo mật, kiểm tra compliance, đánh giá UX) không được đề cập — đừng coi test pass là đủ cho mọi loại rủi ro.
- Tác giả làm việc tại Anthropic và bài viết mang góc nhìn của người xây tool viết code; các ví dụ (Claude, Lean/TLA+ của Boris Cherny) phản ánh hệ sinh thái đó.

## 5. Nguồn

- Bài gốc: https://addyo.substack.com/p/agentic-verification
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-10-14
- Tiêu đề theo Archive Substack Elevate: "The bottleneck has moved from writing code to knowing it's correct." — trang bài viết hiển thị tiêu đề "Agentic Verification" với cùng ngày đăng và nội dung; xem lưu ý ở mục 1.
