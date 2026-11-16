---
title: "Agentic Skill Decay"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/agentic-skill-decay/"
date_read: 2026-11-16
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Agentic Skill Decay

## 1. Tóm tắt

Trước đây, kỹ năng lập trình tích lũy dần như tác dụng phụ của việc tự viết code: thử cách khác nhau, debug, review code người khác. Agent giờ bỏ qua phần lớn công việc đó, nên một task hoàn thành không còn đồng nghĩa với việc người làm đã học được gì. Bài viết lập luận rằng xây dựng chuyên môn giờ phải có chủ đích: đưa ra giả thuyết trước khi prompt, hỏi "tại sao" liên tục, đọc diff, dự đoán điểm có thể lỗi, thỉnh thoảng tự làm bằng tay — và ghi bài học vào nơi agent sau này tìm được. Người mới vào nghề là nhóm rủi ro nhất, vì code hợp lý có thể đến nhanh hơn khả năng phán xét của họ.

## 2. Ý chính

**Mastery vẫn đến từ reps — nhưng reps giờ không tự đến nữa.** Trước agent, tác giả học JavaScript, C++, tối ưu hiệu năng đồ họa bằng cách làm hàng nghìn rep nhỏ: thử một hướng, xem nó fail, trace bug, đọc fix của người khác, mang bài học đi tiếp. Mỗi lần thất bại là một building block. Agent đi thẳng từ problem tới patch trong vài phút, bỏ qua các bước "xem nó fail, trace bug, đọc fix của người khác". Kết luận: xây reps giờ phải chủ đích (deliberate). Điều kiện thoát cho một rep tốt: task đóng lại **và** mental model của người làm đã dịch chuyển — tác giả nói rõ "tôi vẫn dùng agent rất tích cực, chỉ là không muốn issue đóng lại trong khi mental model của mình vẫn đứng yên".

![Mastery still comes from the reps — agent đi thẳng từ problem tới patch, bỏ qua các bước học](assets/agentic-skill-decay/01.webp)
*Hình gốc từ bài viết của Addy Osmani.*

**Làm agent tốt dựa trên hai năng lực của con người.** (1) **Deep expertise** — hiểu domain đủ sâu để định nghĩa outcome tốt, bao gồm user/product/business, hệ thống thực sự vận hành ra sao, và edge case nào khiến feature vô dụng. (2) **Applied judgment** — dùng taste để biến expertise thành plan rõ ràng, kiểm chứng được: chọn context đúng, constraint không được vượt, test và verification làm cho "tốt" trở nên cụ thể và kiểm tra được. Bốn kỹ năng cần luyện: decision making (chọn việc đáng làm), specifying (làm outcome rõ ràng), steering (sửa giữa chừng), verifying (quyết định bằng chứng đã đủ chưa).

![Good agent work rests on two abilities — deep expertise và applied judgment](assets/agentic-skill-decay/02.webp)
*Hình gốc từ bài viết của Addy Osmani.*

**Short-circuit: từ problem tới solution mà bỏ qua học.** Nhiều người dùng AI để đi thẳng từ problem tới outcome, bỏ qua mọi thứ vốn xây knowledge base và dạy cách suy luận trade-off. Các AI lab lớn tập trung giúp hoàn thành outcome nhanh nhất có thể, và không giúp hành trình học trừ khi người dùng nói rõ đó là mục tiêu. Khác biệt giữa "giúp tôi build app đặt lịch" và "giúp tôi build app đặt lịch và dạy tôi cách làm, đi từng bước một" — hầu hết mọi người không làm câu thứ hai, một phần vì không biết đó là lựa chọn, một phần vì áp lực ship nhanh. Junior engineer đặc biệt cần chủ động với hành trình học của mình.

**Task hoàn thành không nhất thiết là một rep.** Khi task xong, không có nghĩa là đã học được gì — chỉ là task đã xong. Phải chủ động tìm cơ hội học, hoặc yêu cầu agent tóm tắt trong lúc build hoặc cuối task: những learning chính nào giúp mình (ở trình độ junior/intermediate) tăng knowledge base hoặc cải thiện cách nghĩ về problem. Tác giả tự áp dụng khi học thứ chưa quen (ví dụ lập trình đồ họa 3D phức tạp): yêu cầu AI giải thích concept vừa implement, giúp suy luận các thành phần kết nối ra sao — pairing với agent để học. Ngược lại, khi không có mistake trong quá trình thì càng không có teaching moment: khi mọi thứ đúng, người ta chỉ nghĩ "xong rồi, sang task sau"; khi có lỗi, người ta mới buộc phải reflect — vì sao sai, cái gì tốt hơn, mình chưa nghĩ tới điều gì.

**Bằng chứng: nghiên cứu Anthropic 2026 về junior học thư viện Python Trio.** Nhóm dùng AI assistant đạt 50% trong quiz follow-up, so với 67% của nhóm làm bằng tay — chênh lệch 17 điểm phần trăm. Trong nhóm AI, kết quả tốt đến từ những người hỏi câu hỏi mang tính khái niệm và yêu cầu giải thích, thay vì coi model như máy bán code. Tác giả tự nhận nghiên cứu ngắn hạn, chỉ một thư viện Python, nên không kết luận dứt khoát — nhưng vẫn thấy đáng chú ý. Hệ quả thực tế: chỉ giỏi prompting mà không hiểu cách mọi thứ vận hành thì sẽ yếu ở khâu verification.

**Bốn điểm để chậm lại trong loop.** (1) Trước khi prompt: viết ra giả thuyết của mình về cái gì sai, để agent kiểm chứng và xem mình đúng hay sai. (2) Trong lúc agent làm: hỏi "tại sao" nhiều — không chỉ nó đổi cái gì mà vì sao chọn hướng đó, nó loại trừ cái gì, nó giả định gì về hệ thống. (3) Khi patch về: đọc diff và hỏi cái gì vẫn có thể fail — đây là phút có giá trị cao nhất trong cả loop và dễ bỏ qua nhất. (4) Thỉnh thoảng: tự làm một problem nhỏ bằng tay, nhất là ở phần stack mình vẫn đang học — chậm, nhưng là cách duy nhất một số thứ thấm vào. Điểm mấu chốt không phải dùng agent ít đi: trước đây reps đến như tác dụng phụ của việc viết code, giờ phải chủ đích đưa chúng trở lại.

![Four places to slow down — bốn điểm chậm lại trong loop làm việc với agent](assets/agentic-skill-decay/03.webp)
*Hình gốc từ bài viết của Addy Osmani.*

**Dùng agent tích cực dù sao đi nữa — nhưng biết giới hạn.** Tác giả không cho rằng nên tránh agent hay lãng mạn hóa việc gõ từng dòng; có ngày chạy 5–10 session song song. Một lần ông vô tình yêu cầu nhầm project thêm dark mode — sai lầm đó làm rõ ràng buộc: **agent throughput tăng nhanh hơn attention của con người.** Không biết code-level expertise còn giá trị bao lâu, vì model cải thiện quá nhanh để chắc chắn điều gì.

**Verification là sàn, imagination là trần.** Chỉ prompt được thứ mình hình dung ra: ý tưởng phải tồn tại trước thì agent mới build được, nên nâng imagination thì làm được nhiều hơn. Chỉ giữ lại được thứ mình xác nhận là tốt, nên nâng verification thì giữ được an toàn hơn. Mọi thứ thực sự ship được nằm ở giữa. Ví dụ: site album 3D — bản đầu render được nhưng sai interaction pattern và hiệu năng mobile kém; cần expertise để nhận ra, rồi giả thuyết về nguyên nhân, rồi mới profile hoặc nhờ agent profile.

![Verification is the floor, imagination is the ceiling](assets/agentic-skill-decay/04.webp)
*Hình gốc từ bài viết của Addy Osmani.*

**Thế hệ sau có cần expertise không?** Câu hỏi hợp lệ, và câu trả lời hiện tại là có — ở những chỗ agent làm chưa hoàn hảo và công việc cần được kiểm tra. Ví dụ: yêu cầu tối ưu một loop/animation/scheduling routine, agent có thể làm điều đó với cái giá là thứ khác; nếu không biết cần soi gì, hoặc không đọc được implementation, có thể ship thứ không làm đúng ý mình. **Skill và MCP mã hóa được một workflow hữu ích, nhưng không nói được khi nào giả định của workflow đó không còn phù hợp với hệ thống của mình.** Nghiên cứu Anthropic trên khoảng 400.000 Claude Code session: chỉ cần expertise trung cấp về task đang làm cũng làm tăng khả năng đạt verified success so với người mới — không cần một thập kỷ kinh nghiệm toàn stack, chỉ cần **hiểu domain đủ để nhận ra "tốt" nghĩa là gì**. Đây cũng là lý do tác giả mừng khi thấy Claude Code best practices guide mở đầu bằng verification: testing, screenshot và các signal khác cho agent thứ để iterate, và cho con người bằng chứng để review thay vì chỉ một summary nói task đã xong.

**Return on expertise đang tăng.** Nền tảng software engineering vẫn quan trọng; khi sàn đã được nâng lên, AI cũng làm tăng lợi tức của kỹ năng và expertise sẵn có. Junior hết junior bằng cách ship thứ thật, mắc lỗi, học, xây reps. Expert có trực giác về cái gì nên build, verify ra sao, làm sao biết nó tốt, không hỏng, maintainable, scale được. Tác giả gặp tình huống này ít nhất vài lần mỗi tuần: một frontier model tạo cho ông UI "nhìn ổn" cho text editor đang build, nhưng dùng screen real estate chưa tối ưu, contrast màu kém, scrolling model chưa tốt — những thứ ông biết vì đã từng mắc lỗi đó. Người không có expertise có thể prompt, đưa ra thế giới, rồi dừng lại — không biết cái gì tốt hơn vì chưa bỏ thời gian xây expertise.

**Một rep tốt phải mài sắc cả hai phía: người và agent.** Khi làm việc với agent, mỗi ngày nên có vòng lặp mà cả hai cùng tốt lên: bài học được thêm vào lessons hoặc memory để agent cải thiện, nếu không mỗi session mới giống như onboard một nhân viên mới bị mất trí nhớ — không nhớ subtlety của business, product, team, user. Nhưng cần cẩn thận: không phải thứ gì cũng đáng ghi; chỉ ghi thứ thực sự hữu ích và cụ thể cho problem của mình, tránh đầu tư quá mức vào markdown. Cách làm của tác giả: khi học được bài học, dành vài phút xem có đáng thêm vào lessons.md, nhờ agent thêm vào memory, hay thứ gì giúp nó "dính" lại không — vì bản thân ông cũng sẽ quên và chuyển sang problem khác. Khi một giả thuyết bị sửa, cân nhắc xem correction đó có xứng đáng thành lint rule, type constraint, documentation convention hay test để nó ở lại và giúp ích sau này. Ví dụ cụ thể: phát hiện subtle scrolling bug trong UI component, làm việc qua lại với agent, bài học nằm đâu đó trong đó — nếu chỉ ở trong chat window thì sẽ biến mất khi chat chết hoặc bị compact; nếu codify thành lesson/test/lint rule nhỏ trong repo thì agent tương lai học được.

![A good rep should sharpen both of you — mài sắc cả người và agent](assets/agentic-skill-decay/05.webp)
*Hình gốc từ bài viết của Addy Osmani.*

**Outer loop mà engineer cần sở hữu.** Đầu tư vào expertise và craftsmanship: làm reps, mắc lỗi, học từ chúng. Theo thời gian sẽ biết cái gì đáng tồn tại, viết được plan, định nghĩa "done" là gì, và lên kế hoạch cho những chỗ con người ở lại trong loop để kiểm tra correctness, safety, user impact. AI tiếp tục đẩy engineering lên các tầng abstraction cao hơn, và **càng chạy được nhiều agent thì càng cần cẩn thận chọn nơi đặt thời gian, taste và judgment giới hạn của mình.**

Nhận xét thêm: bài này trùng lặp đáng kể với "Human judgment doesn't leave the software factory" (cùng đợt, 21/08/2026) — cùng câu chuyện dark-mode-nhầm-project, cùng ý comprehension debt, cùng luận điểm verification/judgment. Điểm khác: bài này tập trung vào *cá nhân* (làm sao junior và chính tác giả giữ được kỹ năng), bài kia tập trung vào *hệ thống* (factory, nơi đặt judgment trong quy trình). Đọc một trong hai là đủ cho ý chính; đọc cả hai thì bài này cho phần thực hành học tập cá nhân, bài kia cho phần thiết kế tổ chức.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Trước khi prompt: viết giả thuyết ra.** Ghi 1-2 dòng: mình nghĩ cái gì sai / solution sẽ có hình dạng ra sao, rồi để agent kiểm chứng. Tiêu chí thoát: có giả thuyết viết xuống trước khi prompt đầu tiên, và cuối task đối chiếu xem mình đúng hay sai ở đâu.
- [ ] **Bước 2 — Prompt kiểu pair để học, không phải kiểu vending machine:** thêm yêu cầu "dạy tôi cách làm, đi từng bước" khi mục tiêu có học tập; yêu cầu agent giải thích concept vừa implement và cách các thành phần kết nối.
- [ ] **Bước 3 — Trong lúc agent làm: hỏi "tại sao" liên tục.** Không chỉ hỏi nó đổi cái gì, mà vì sao chọn hướng đó, loại trừ phương án nào, giả định gì về hệ thống. Ghi lại câu trả lời làm mình bất ngờ.
- [ ] **Bước 4 — Khi patch về: đọc diff và hỏi "cái gì vẫn có thể fail".** Đây là phút giá trị cao nhất trong loop. Tiêu chí thoát: nêu được ít nhất một failure mode cụ thể (kể cả khi kết luận là không có) trước khi approve/merge.
- [ ] **Bước 5 — Thỉnh thoảng tự làm bằng tay:** chọn một problem nhỏ ở phần stack mình đang học và giải không dùng agent. Tiêu chí thoát: tự giải thích được vì sao solution hoạt động, không chỉ thấy nó chạy.
- [ ] **Bước 6 — Cuối mỗi task: yêu cầu agent tóm tắt learning chính** ("những learning nào giúp tôi ở trình độ X hiểu problem này tốt hơn?"). Nếu task không có lỗi, càng phải chủ động hỏi — vì task suôn sẻ không tạo teaching moment tự nhiên.
- [ ] **Bước 7 — Ghi bài học vào nơi bền vững:** sau mỗi correction đáng giá, dành vài phút quyết định: thêm vào lessons.md, nhờ agent thêm vào memory, hay nâng thành lint rule / type constraint / test / documentation convention. Tiêu chí thoát: bài học nằm trong repo hoặc memory, không chỉ trong chat window (chat sẽ chết, compaction sẽ ăn mất).
- [ ] **Bước 8 — Luyện 4 kỹ năng theo thứ tự ưu tiên:** decision making (chọn việc đáng làm) → specifying (outcome rõ ràng, kiểm chứng được) → steering (sửa giữa chừng) → verifying (quyết định bằng chứng đã đủ). Mỗi tuần chọn một kỹ năng để chủ đích luyện trong task thật.
- [ ] **Bước 9 — Đặt giới hạn số session song song theo attention của mình, không theo throughput của agent:** nếu đã 5 session mà không theo kịp, giảm xuống; agent throughput tăng nhanh hơn attention của con người.

## 4. Giới hạn

- Nghiên cứu Trio (50% vs 67%) là nghiên cứu ngắn hạn trên một thư viện Python, tác giả tự nói không kết luận dứt khoát — đừng trích con số 17 điểm phần trăm như bằng chứng phổ quát về "AI làm hại việc học".
- Nghiên cứu 400.000 Claude Code session được tác giả trích dẫn nhưng bài không cho chi tiết phương pháp; "intermediate expertise tăng verified success" là phát biểu tóm tắt, không có số liệu cụ thể trong bài.
- Bài viết là kinh nghiệm cá nhân của một expert lâu năm (hàng nghìn giờ performance panel, v.v.) — lời khuyên "thỉnh thoảng làm bằng tay" có chi phí cơ hội khác nhau rất lớn giữa junior đang chạy deadline và expert có thời gian; bài không phân biệt hai trường hợp này.
- Luận điểm "verification là sàn, imagination là trần" đúng với công việc sáng tạo/sản phẩm, nhưng với task thuần kỹ thuật có đáp án đúng rõ ràng (ví dụ: fix bug theo spec chặt), imagination ít liên quan hơn.
- Bài không đề cập tới việc đo lường skill decay: không có metric hay cadence nào để tự kiểm tra xem expertise của mình có đang mòn đi không — checklist ở mục 3 là suy ra từ bài, không phải tác giả đưa ra sẵn.
- Trùng lặp lớn với "Human judgment doesn't leave the software factory" (21/08/2026): cùng anecdote dark mode, cùng ý comprehension debt và verification. Nếu đã đọc bài kia, phần mới ở đây chủ yếu là thực hành học tập cá nhân (giả thuyết trước khi prompt, hỏi tại sao, làm bằng tay, lessons.md) và hai nghiên cứu Anthropic.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/agentic-skill-decay/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-08-31
- Nghiên cứu trích dẫn trong bài: nghiên cứu Anthropic 2026 — junior học thư viện Python Trio, nhóm dùng AI đạt 50% quiz follow-up so với 67% nhóm làm tay; nghiên cứu Anthropic trên khoảng 400.000 Claude Code session về expertise theo task và verified success.
