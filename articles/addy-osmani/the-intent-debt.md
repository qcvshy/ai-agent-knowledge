---
title: "The Intent Debt"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/intent-debt/"
date_read: 2026-11-16
topic: spec-va-ke-hoach
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# The Intent Debt

## 1. Tóm tắt

Có ba nơi debt có thể sống: technical debt trong code, cognitive debt trong đầu người, và intent debt trong các artifact mà bạn có thể chưa bao giờ viết — các goal, constraint và rationale giải thích vì sao hệ thống lại như vậy. Intent debt là loại duy nhất agent không trả hộ bạn được: agent viết được code và khôi phục được hiểu biết của bạn, nhưng cái why thì nó chỉ có thể bịa ra. Vì agent bắt đầu mỗi session lạnh như một người lạ, chi phí của việc không viết intent xuống giờ phải trả mỗi session, nhân với mỗi agent bạn chạy — nên viết xuống cái why đang trở thành thứ giá trị nhất có thể để lại trong repo.

## 2. Ý chính

**Mô hình Triple Debt (Margaret-Anne Storey): ba loại debt độc lập, mỗi loại tính tiền riêng.**
- **Technical debt sống trong code.** Tích lũy các lựa chọn implementation khiến hệ thống khó thay đổi hơn sau này: module rối, shortcut dưới deadline, abstraction bị rò rỉ. Chúng ta đã hiểu loại này hàng thập kỷ — cảm nhận qua build chậm, test mong manh, và nỗi sợ chạm vào một file cụ thể.
- **Cognitive debt sống trong con người.** Sự xói mòn của hiểu biết chung — khoảng cách giữa lượng code tồn tại và lượng bất kỳ con người nào hiểu được; tác giả gọi là comprehension debt. Nó tích lũy khi hệ thống lớn nhanh hơn mental model của team về nó. Code có thể pristine mà bạn vẫn mang cognitive debt nặng, vì không ai hiểu code pristine đó.
- **Intent debt sống trong artifact.** Sự vắng mặt hoặc xói mòn của rationale, goal và constraint *được externalize* — giải thích vì sao hệ thống lại như vậy. Từ khóa là externalized: rationale phải được viết xuống nơi teammate, future you, hay agent có thể đọc, không phải giữ trong đầu. Khi intent debt cao, hệ thống drift khỏi điều bạn định nó làm, và không ai nói được nó lệch từ khi nào hay vì sao. Ba loại này độc lập — tác giả nói phải mất một lúc mới thấm được điều này: có thể technical debt thấp mà intent debt cao; có thể bạn tự hiểu hệ thống hoàn toàn (không cognitive debt với bạn) trong khi intent của nó không tồn tại ở đâu ngoài hộp sọ của bạn (intent debt khổng lồ với mọi người khác). Từ bên trong chúng có cảm giác giống nhau, nhưng mỗi loại tính tiền riêng.

**Intent debt là loại duy nhất agent không giúp được.** AI sinh code nhanh hơn bao giờ hết, khiến technical debt rẻ hơn để gánh và rẻ hơn để trả: trỏ agent vào module rối là nó refactor được. Cognitive debt cũng hồi phục dễ hơn đa số engineer nghĩ: khi không hiểu một đoạn hệ thống, bạn nhờ agent giải thích; bạn tái tạo một phần mental model đã mất theo nhu cầu, vì code vẫn tồn tại và model đọc lại được cho bạn. Intent thì khác: **agent không thể sinh ra intent, vì intent là input duy nhất phải đến từ bạn.** Model có thể suy ra một rationale hợp lý từ code, giống như bạn đoán vì sao một engineer trước đã làm điều gì đó — nhưng phỏng đoán về intent không phải là intent. Model không biết con số debounce 300ms đó là quyết định UX có chủ đích, kết quả benchmark, hay một con số ai đó gõ một lần rồi không bao giờ xem lại. Nó sẽ bịa ra một lý do nghe tự tin, và điều đó còn tệ hơn thừa nhận nó không biết. Trong ba loại debt, intent debt là loại duy nhất agent không cứu bạn được: nó viết được code và khôi phục comprehension; cái why là thứ duy nhất nó chỉ có thể bịa ra.

**Agent làm chi phí của việc không viết xuống tăng theo cấp số nhân.** Team chịu đựng intent debt cao nhiều năm vì chúng ta mang nó trong đầu và trong doc cũ. Khi một con người mới vào team, bạn không viết mọi thứ xuống, vì họ hấp thụ intent dần theo thời gian: chuyện hành lang, comment code review, "à, chúng ta không làm kiểu đó vì vụ incident năm 2023". Kiến thức chuyển từ người sang người và tích lũy; engineer ở đó bốn năm chính là tài liệu intent — đắt đỏ và thất thoát, nhưng nó vận hành được. Agent phá vỡ mô hình đó: đưa agent vào team là tăng gấp đôi quy mô team trong một đêm bằng những người junior không có long-term memory. **Một agent bắt đầu hầu hết session trong trạng thái lạnh.** Nó không mang theo tacit intent mà con người của bạn xây dựng qua nhiều năm. Bất cứ thứ gì bạn chưa externalize thành artifact nó đọc được, nó không có. Điều đó thay đổi kinh tế học của việc không viết xuống: intent chưa externalize trước đây chỉ tốn tiền thỉnh thoảng — lúc onboarding hay sau khi ai đó rời đi; giờ bạn trả nó mỗi session, nhân với mỗi agent bạn chạy. Hình dung 20 agent bạn háo hức parallelize: mỗi agent là một teammate chưa từng gặp bạn, không đọc được suy nghĩ của bạn, và sẽ lấp mọi khoảng trống intent bằng phỏng đoán hợp lý. Orchestration tax mà tác giả viết trước đây một phần là intent-debt tax — phần lớn thứ khiến quản lý nhiều agent kiệt sức là việc cung cấp lại intent bạn chưa bao giờ viết xuống.

**Nửa còn lại của lập luận comprehension debt.** Khi viết về comprehension debt, tác giả lập luận rằng spec chi tiết không phải đáp án đầy đủ: dịch spec thành code chạy được liên quan tới vô số quyết định ngầm mà không spec nào bao quát hết, và một spec chi tiết tới mức *là* chương trình thì chính là chương trình viết bằng ngôn ngữ chậm hơn — ông vẫn tin vậy. Intent debt là sự thật bổ sung: không thể capture *mọi* intent không phải là giấy phép capture *không có* intent nào. Các quyết định ngầm mà agent giờ đưa ra thay bạn — những quyết định mà spec sẽ không bao giờ liệt kê hết — chính là các quyết định có rationale bốc hơi nếu bạn không ghi lại ít nhất những cái load-bearing. Bạn không thể viết xuống mọi thứ; bạn phải viết xuống cái why đằng sau các lựa chọn mà sai thì đắt, vì không ai reconstruct lại được sau này. Comprehension debt cảnh báo đừng tin code đúng chỉ vì nó tồn tại; intent debt cảnh báo đừng tin lý do còn sống chỉ vì code còn sống. Code là đáp án; intent là câu hỏi nó được tạo ra để giải. AI giỏi tuyệt vời trong việc đưa ra đáp án cho câu hỏi bạn quên viết xuống.

**Intent debt cao trông như thế nào — nó hiếm khi xuất hiện dưới dạng friction, mà dưới dạng một kiểu bất lực cụ thể:**
- Một agent "sửa" bug bằng cách xóa một guard clause, và không ai nói được guard đó là load-bearing hay đồ thừa, vì không doc hay commit message nào từng ghi vì sao nó ở đó.
- Một refactor thay đổi behavior mà user đang dựa vào; review pass vì diff trông sạch và test xanh, nhưng test chỉ mã hóa behavior trước đó, không bao giờ mã hóa intent.
- Bạn hỏi vì sao hai service nói chuyện qua queue thay vì direct call, và đáp án trung thực là "một agent gợi ý vậy và nghe có vẻ ổn". Đáp án đó chính là intent debt, đang tích lãi.
- Nếu bạn từng cảm nhận phiên bản cognitive surrender của điều này — bảo vệ một quyết định thiết kế mà bạn không reconstruct được — thì intent debt là phiên bản ở quy mô team, được viết xuống, của cùng một cái hố. Surrender là về tư thế của bạn trong khoảnh khắc; intent debt là thứ một trăm khoảnh khắc đó để lại trong repo cho người tiếp theo và agent tiếp theo thừa hưởng.

**Trả nợ: externalize intent thành artifact hạng nhất.** Hầu hết những gì tác giả viết trong vài tháng qua hóa ra đều là quản lý intent debt — ông chỉ chưa có từ để gọi. Nước đi giống nhau mỗi lần: **lấy intent ra khỏi đầu bạn và đặt nó ở nơi agent đọc được.**
- **Viết spec cho intent, không phải cho implementation.** Một spec tốt capture goal, constraint, non-negotiable, và một định nghĩa rõ ràng về done (nhanh, accessible, secure, delightful — vượt ra ngoài "functionally correct"). Spec mang intent mà code không tự mang được. Điều kiện thoát: spec nêu được goal + constraint + non-negotiable + định nghĩa done đo được, thay vì chỉ mô tả implementation.
- **Coi AGENTS.md là intent ledger, không phải config.** Đó là lý do tác giả cứ nhắc đừng dùng `/init`: file tự sinh mô tả code *là gì*; file intent mô tả team *muốn gì* — các convention, "chúng ta không làm kiểu này vì...", các constraint vô hình trong bất kỳ file đơn lẻ nào. Agent không suy ra được những thứ đó, và chúng cần chúng nhất.
- **Capture quyết định ở nơi chúng xảy ra.** Decision log nhẹ (ADR) là pure intent-debt paydown: ghi lại cái why ngay lúc quyết định gần như không tốn gì; reconstruct lại tám tháng sau, khi người biết chuyện đã chuyển team, tốn cả gia tài. Agent đã khiến việc log rẻ hơn bao giờ hết, nên cái cớ cũ không còn.
- **Để learning loop viết intent trả lại xuống.** Tác giả từng lập luận cho self-improving agent cập nhật learnings file cuối session; cùng một loop là một máy bơm intent debt chạy ngược: mỗi lỗi mà bạn ghi lại root cause, mỗi "chúng ta thử X và không được vì Y", là intent mà nếu không sẽ chỉ sống trong ký ức của bạn về một buổi chiều tồi tệ.
- Không thứ nào trong số này là tool mới — chúng là kỷ luật từ chối để cái why chỉ tồn tại trong đầu bạn, trong kỷ nguyên mà đầu bạn không còn là nơi phần lớn công việc diễn ra.

**Giá trị đã dịch chuyển đi đâu.** Trong thời gian dài, thứ khan hiếm và giá trị trong software là khả năng tạo ra implementation đúng — code đắt, nên chúng ta tối ưu cho việc viết nó. AI làm code rẻ, và comprehension thì khôi phục được. Intent — goal, constraint và lý do — là input duy nhất vẫn phải bắt nguồn từ con người, và cũng là thứ chúng ta tệ nhất trong việc externalize, vì hàng thập kỷ chúng ta thoát được bằng cách mang nó trong đầu. Điều đó vận hành được khi team chỉ là vài người có thể hấp thụ intent qua nhiều năm context chung; nó không vận hành được khi một nửa team là agent bắt đầu mỗi session như người lạ. Technical debt khiến hệ thống khó thay đổi; cognitive debt khiến hệ thống khó hiểu; intent debt khiến hệ thống khó biết được nó còn làm điều bạn muốn hay không — và đó là loại duy nhất agent của bạn không trả hộ được. Phần đó ở lại với bạn. Hãy viết xuống cái why, vì nó đang trở thành thứ giá trị nhất bạn có thể để lại trong repo.

Nhận xét thêm: bài này là nền tảng lý luận cho bài "Agent Skills" và "Loop Engineering" (cùng tác giả) — skill và state file trong loop chính là hai dạng artifact externalize intent; đọc ba bài cùng nhau sẽ thấy một hệ thống nhất quán thay vì ba ý rời rạc. Nhận xét thêm: ví dụ "debounce 300ms" và "guard clause bị xóa" đều là tình huống không có số liệu đo lường trong bài — tác giả dùng chúng làm minh họa định tính, không phải bằng chứng định lượng về tần suất intent debt xảy ra.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Kiểm tra intent debt hiện tại:** chọn 3 quyết định thiết kế gần đây (một con số magic, một guard clause, một lựa chọn kiến trúc) và thử trả lời "vì sao lại như vậy" chỉ bằng tài liệu trong repo — chỗ nào không trả lời được chính là intent debt.
- [ ] **Bước 2 — Viết spec cho intent, không phải implementation:** với mỗi task mới, spec phải nêu goal, constraint, non-negotiable và định nghĩa done đo được (nhanh, accessible, secure...) trước khi mô tả implementation; kiểm chứng bằng cách hỏi: một agent đọc spec này có biết được điều gì *không được* làm không?
- [ ] **Bước 3 — Viết lại AGENTS.md thành intent ledger:** thay file tự sinh bằng `/init` bằng file do con người viết — convention, "chúng ta không làm kiểu này vì...", constraint vô hình trong từng file đơn lẻ; rà soát lại mỗi khi có incident hoặc quyết định mới.
- [ ] **Bước 4 — Ghi decision log (ADR) ngay lúc quyết định:** mỗi quyết định load-bearing ghi một entry ngắn — quyết định gì, vì sao, đã loại trừ phương án nào; chi phí gần như bằng không lúc quyết định, đắt đỏ nếu reconstruct sau 8 tháng.
- [ ] **Bước 5 — Bật learning loop viết intent trả lại:** cuối mỗi session, agent cập nhật learnings file với root cause của lỗi và "đã thử X, không được vì Y" — biến ký ức buổi chiều tồi tệ thành intent trong repo.
- [ ] **Bước 6 — Chặn agent đoán intent:** trong instruction cho agent, quy định rõ — khi gặp rationale không được ghi lại (magic number, guard clause không rõ nguồn gốc), agent phải hỏi hoặc ghi cờ "intent không rõ" thay vì tự bịa lý do tự tin và hành động theo đó.
- [ ] **Bước 7 — Review intent, không chỉ review diff:** trong code review, kiểm tra xem thay đổi có xóa hoặc đổi behavior mà test chỉ mã hóa behavior cũ (không mã hóa intent) hay không — đặc biệt với guard clause và behavior user đang dựa vào.

## 4. Giới hạn

- Không thể capture mọi intent — tác giả tự thừa nhận một spec chi tiết tới mức là chương trình thì chính là chương trình viết bằng ngôn ngữ chậm hơn; bài viết không cho tiêu chí phân biệt "load-bearing" với "không đáng ghi" ngoài nguyên tắc "sai thì đắt".
- Bài viết là lập luận khái niệm, không có số liệu đo lường: không có nghiên cứu nào về tần suất intent debt gây lỗi, hay hiệu quả định lượng của ADR/spec/AGENTS.md trong việc giảm lỗi của agent.
- Mô hình Triple Debt được mượn từ Margaret-Anne Storey — bài blog chỉ tóm tắt mô hình, không trình bày đầy đủ nghiên cứu gốc; muốn dùng làm cơ sở học thuật thì đọc paper gốc.
- Các biện pháp trả nợ (spec, AGENTS.md, ADR, learnings file) đều là kỷ luật con người — agent không tự duy trì chúng; nếu team không viết, intent debt tích lũy lại ngay, bất kể tooling tốt tới đâu.
- Bài viết giả định team làm việc với agent thường xuyên; với team chưa dùng agent, chi phí intent debt vẫn tồn tại nhưng trả chậm hơn (chỉ lúc onboarding hoặc khi người rời đi), nên mức ưu tiên áp dụng có thể thấp hơn.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/intent-debt/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-06-05
- Mô hình Triple Debt: Margaret-Anne Storey (bài blog dẫn tới paper trên arXiv).
