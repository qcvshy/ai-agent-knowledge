---
title: "How Anthropic Merges 30,000 Code Changes a Day"
author: Addy Osmani
source_url: "https://www.youtube.com/watch?v=AnsXWH2_EBU"
date_read: 2026-12-03
topic: loop-va-dieu-phoi
source: YouTube
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: draft
---

# How Anthropic Merges 30,000 Code Changes a Day

## 1. Tóm tắt

Talk tại AIE CODE, 29/10/2026 (~18–19 phút): Manish Kapur (Sonar) dẫn dắt Addy Osmani — làm developer experience cho Claude Code tại Anthropic, sau ~14 năm ở Google — trả lời câu hỏi: khi agent viết code nhanh hơn người review được, làm sao merge với độ tin cậy? Luận điểm trung tâm: **viết code đã là phần được giải quyết; verification — niềm tin rằng change đúng — mới là phần khan hiếm.** Anthropic là ví dụ cực đoan: từ khoảng 2.500 code change được merge mỗi ngày vào tháng 05/2026 lên hơn 30.000 mỗi ngày vào tháng 09/2026, trên monorepo toàn công ty (con số do chính Anthropic công bố trong bài blog "Redesigning source control at Anthropic", 13/10/2026).

Cách Anthropic đạt được volume đó không phải review nhanh hơn, mà là đổi mô hình review: Claude làm first-pass review và phải **thử trải nghiệm như user thật** (end-to-end test, mở app trong browser, lint, chạy tool), hooks tự sửa PR trong vòng lặp chặt, chuẩn của team được codify trong CLAUDE.md/AGENTS.md, và con người cuối cùng **review evidence, không review diff** — xem video agent click qua feature, screenshot mobile/desktop, kết quả test — với độ sâu review scale theo rủi ro. Talk cũng đặt khung software factory (light vs dark), mô hình verification zero-trust nhiều lớp của Sonar, và ba thứ phải kiểm soát khi agent tự trị: identity, permission, sandbox.

```mermaid
flowchart TD
    A[Team standards: CLAUDE.md, AGENTS.md] --> R[Claude first-pass review, thử như user thật]
    R --> H[Hooks soi diff trên mỗi edit, sửa tight loop]
    H --> E[Verification evidence: test, screenshot, video]
    E --> P{Người review evidence, sâu theo rủi ro}
    P --> M[Merge]
```

Sơ đồ trên vẽ lại từ bản text của diagram trên trang talk chính thức của AI Engineer ("Read the diagram as text") — slide gốc trong video không đọc trực tiếp được, xem Giới hạn.

## 2. Ý chính

**Viết code đã xong, verification chưa xong — confidence là phần khan hiếm.** Kapur mở đầu bằng một khảo sát tay giơ trong phòng: gần như ai cũng có coding agent mở PR trong tuần qua, nhưng rất ít người review từng dòng trước khi merge. Khoảng trống đó chính là chủ đề của talk. Viết code nhanh hơn không làm ship nhanh hơn nếu change vẫn kẹt ở khâu delivery.

**Số liệu nền của ngành: throughput tăng, merge fail vẫn cao.** Kapur dẫn phân tích của CircleCI trên 28 triệu CI workflow: throughput tăng khoảng 59%, nhưng cứ 10 lần thử merge code vào production thì khoảng 3 lần fail. Tốc độ sản xuất tăng không đồng nghĩa khả năng tiếp nhận của hệ thống tăng theo.

**Software factory là "harnessing loops at scale".** Định nghĩa của Addy, lấy từ essay "Software Factories, Light and Dark" của chính anh: factory không phải một agent viết implementation, mà là vòng lặp plan → build → check → ship được lặp đi lặp lại ở quy mô lớn, và câu hỏi quyết định là con người còn giữ judgment ở đâu trong vòng lặp đó. **Lights-on factory:** agent giúp plan, build, check, ship, con người vẫn áp judgment và taste bên trong loop. **Dark factory:** agent tự scope, build, check liên tục, con người lùi về intent và chỉ vào khi có exception thật sự. Hầu hết team đang ở đâu đó trên phổ này, và đi được bao xa về phía dark phụ thuộc vào verification mà agent tạo ra có đủ đáng tin không.

**Con số 2.500 → 30.000 là toàn công ty, trên monorepo — đã xác minh từ nguồn gốc.** Bài blog "Redesigning source control at Anthropic" (13/10/2026) viết: "In May 2026, Anthropic averaged around 2,500 code changes merged per day; as of September, we merged over 30,000 per day." Bài blog nói về việc migrate monorepo khỏi git sang hệ thống nội bộ Scion, nên đây là số merge trên monorepo toàn Anthropic, không phải của một team riêng. Tăng hơn 12 lần trong khoảng 4 tháng. Kapur trong talk nhắc tới chính bài blog này (anh nói đã đọc nó tối hôm trước) — khớp thời gian: blog đăng 13/10, talk 29/10.

**Một ví dụ quy mô vừa: đợt refresh claude.ai.** Khoảng 3.000 PR được merge trong một window ngắn, bởi cả engineer, product designer và các function khác — không chỉ engineer — với hiệu năng được báo cáo tăng khoảng 3 lần. Đây là con số riêng cho một đợt refresh, khác với số merge hàng ngày toàn công ty; và "tăng 3 lần" không nêu rõ metric đo là gì.

**Claude first-pass review: review bằng cách thử, không chỉ bằng cách đọc.** Mọi change đều qua Claude review trước, và điểm then chốt là review phải thử trải nghiệm như user thật: chạy end-to-end test, mở app trong browser, chạy lint và các tool khác — bất cứ check nào xây được confidence thì làm. Review ở đây bao gồm quan sát hành vi thực tế, không chỉ đọc diff và thấy nó "trông có vẻ đúng".

**Hooks biến mỗi edit thành một cơ hội sửa.** Khi review phát hiện bug hoặc thiếu functionality, mỗi lần code được sửa thì hook tự chạy, soi diff và hỗ trợ sửa PR trong vòng lặp chặt. Anthropic còn dùng chính product code review của mình (theo blog là Antique, xây cùng Scion trong 5 tháng) để automate càng nhiều khâu review càng tốt. Feedback hữu ích là feedback gắn với code vừa đổi: một edit là một cơ hội nữa để kiểm tra xem fix đã đóng gap chưa.

**Taste của team phải được viết xuống để agent đọc được.** Best practice và kỳ vọng của team được ghi vào file chia sẻ như CLAUDE.md và AGENTS.md. Những file này cung cấp tiêu chí review cho agent — nhưng con người vẫn chịu trách nhiệm kiểm chứng evidence mà agent đưa ra.

**Con người review evidence, không review diff — và độ sâu scale theo rủi ro.** Với một UI change, bằng chứng có thể là video agent click qua feature trong browser, hoặc screenshot trên mobile và desktop. Người review xem agent đã thử interaction nào và app đã phản hồi ra sao, rồi tự quyết định evidence có phủ được trải nghiệm cần thiết không. Khi nào một PR do agent mở là an toàn để merge? Câu trả lời của Addy: khi bạn có đủ confidence rằng sẽ không có gì sai, hoặc rủi ro đã được mitigate tối đa có thể — đó là judgment về công việc và hệ quả của nó, không phải một ngưỡng số test cố định.

**"Verify the work" phải có nghĩa cụ thể.** Bảo agent "verify đi" là quá mơ hồ — người implement sẽ hỏi lại: verify bằng cái gì? Câu trả lời cụ thể của Addy là ba loại test Anthropic dựa vào nhiều nhất: **end-to-end test, property-based test và visual verification test** — ba cách khác nhau để kiểm tra hành vi, và lựa chọn này quan trọng khi mục tiêu cuối cùng là merge tự động. Nếu đã có check đúng và đủ (correct and complete), chất lượng output của agent "can easily two to three [times]" — tức cải thiện 2–3 lần, theo lời Addy ở khoảng 05:03 trong talk.

**Zero-trust, multi-layered verification trong mọi loop.** Mô hình của Sonar mà Kapur trình bày: verification không dồn vào một gate cuối, mà đặt trong từng vòng lặp — agent loop, CI loop, và bảo trì code. Ba lớp bắt ba loại lỗi khác nhau: **deterministic analysis** (bug và security issue đã biết: SQL injection, buffer overflow); **agentic review** (logic và intent — thứ deterministic check khó đánh giá); **software supply-chain security** (CVE đã biết, malware, package độc hại). Một lớp không thay được lớp khác: agent review tốt không chứng minh được dependency có độc hại không, cũng như deterministic check không chứng minh được implementation có đúng ý đồ sản phẩm không.

**Agent không chỉ cần review code — cần biết nó được phép chạm vào cái gì.** Addy kể pattern gặp ở nhiều công ty: cho team thử nghiệm agent, vài tháng sau phát hiện có hàng trăm, thậm chí hàng nghìn agent đang chạm vào hệ thống và dữ liệu, có thể deploy lên production, mà không ai biết rõ chúng đang làm gì. Ba thứ phải kiểm soát: **control, permission và sandbox** — permission quyết định agent được truy cập/làm gì, sandbox giữ execution trong đúng giới hạn của task. Kapur gọi cách tiếp cận của Sonar là "guide rails": dẫn agent đi đúng đường cho phép và chặn nó đi lệch. Kèm theo đó là **agent identity và telemetry** — biết agent nào đã làm gì.

**Label PR do agent viết; ownership vẫn thuộc về người.** Cả hai đều ủng hộ gắn label cho PR do agent viết: label cho biết change này đến từ đâu và có thể cần thêm constraint/check nào. Kapur muốn giữ label ít nhất 6–9 tháng tới, nhất là vì khách hàng tài chính cần auditability. Nhưng authorship và ownership là hai bản ghi riêng: người kick off một Claude run vẫn chịu trách nhiệm cho kết quả và phải sửa nếu nó hỏng. Anthropic đã qua giai đoạn tự hào về authorship — không ngại ghi Claude là tác giả, vì cái quan trọng là outcome có đúng cho user không.

**Dự báo: cuối 2027, đa số team chạy "light factories with some dark corners".** Trong lightning round, Addy dự báo tới cuối 2027 hầu hết team sẽ vận hành light factory với một vài góc dark — những pocket tự trị, chứ không phải toàn bộ dark factory. Kapur đoán Anthropic sẽ tới đó sớm hơn. Sonar dự báo 5% tổ chức hiện chạy software factory với agent tự trị, lên 34% trong một năm, và 39% với financial services.

**Kỹ năng cần xây tùy theo vai trò.** Với engineering leader: xác định gap giữa testing hiện tại và evidence cần có để team thoải mái cho agent sign off trên merge. Với junior developer: làm quen hands-on với đủ loại test — end-to-end, property test — để verification thành thứ cụ thể mà họ thiết kế và đánh giá được, thay vì một khái niệm mơ hồ.

**Câu kết của Kapur: "Fast to write is not fast to ship."** Viết nhanh không phải ship nhanh. Team cần nhìn vào thứ thực sự được merge, verify output, và giữ agent trong sandbox trước khi change chạm production. Autonomy phải được **earn** bằng verification: chỉ khi output đủ đáng tin thì mới vận hành với ít can thiệp hơn.

Nhận xét thêm: điểm đáng chú ý nhất của talk không phải con số 30.000, mà là nó đảo ngược câu hỏi thường gặp — thay vì hỏi "làm sao review nhanh hơn", Anthropic hỏi "làm sao để agent tự tạo ra evidence đủ tốt để con người không cần đọc code". Đó là cùng một logic với note "How the Claude Code team thinks about verification" đã có trong kho, nhưng ở đây nó được đặt trong khung vận hành đầy đủ (hooks, taste file, label, sandbox) chứ không chỉ là kỹ thuật review. Ngược lại, talk không nói gì về chi phí của mô hình này — chạy e2e test, browser check và video recording cho 30.000 change/ngày tốn bao nhiêu compute, và tỉ lệ false positive của agent review là bao nhiêu, đều không được đề cập; và toàn bộ phần "multi-layered verification" là framing của Sonar — một vendor bán tool kiểm tra code — nên nghe với tâm thế đó.

## 3. Áp dụng thế nào

1. **Đo gap verification trước khi tăng autonomy.** Liệt kê các check hiện tại của team (test, lint, review tay) rồi hỏi: evidence nào cần có để một agent sign off được một merge mà không cần người đọc diff? Khoảng trống đó là roadmap, không phải model mới.
2. **Bắt đầu từ "verify the work" có nghĩa cụ thể.** Với mỗi loại change, định nghĩa trước: end-to-end test nào, property test nào, visual test nào phải pass. Đừng giao cho agent một chỉ thị mơ hồ — agent chỉ verify được khi có thứ để check.
3. **Cho agent review bằng cách thử, không chỉ đọc.** Cấu hình first-pass review để agent chạy e2e test, mở app trong browser, chạy lint — và yêu cầu nó nộp kèm bằng chứng (screenshot, video, log test) thay vì chỉ một nhận xét "trông ổn".
4. **Gắn hook vào mỗi edit.** Mỗi lần code đổi, hook tự chạy và soi diff để bug được sửa trong vòng lặp chặt, thay vì đợi tới cuối mới review một diff lớn.
5. **Codify taste của team vào file agent đọc được.** Viết CLAUDE.md/AGENTS.md với best practice và kỳ vọng review của team — đó là tiêu chí review mà agent sẽ consult, và là nơi duy nhất "taste" tồn tại dưới dạng machine-readable.
6. **Review evidence theo rủi ro, không review mọi diff như nhau.** Change rủi ro thấp (docs, test-only) có thể merge trên evidence mỏng; change chạm payment, auth, migration cần evidence dày (video + screenshot đa thiết bị + test). Định nghĩa trước các tier này.
7. **Áp ba lớp verification, đừng dồn vào một lớp.** Deterministic check (lint, SAST, dependency scan) + agentic review (logic, intent) + supply-chain check (CVE, malware). Audit pipeline của team xem lớp nào đang thiếu — nếu tất cả đều là agentic review, bạn đang trả tiền model để bắt lỗi mà linter bắt miễn phí.
8. **Gắn label cho PR do agent viết và giữ một human owner.** Label ghi rõ nguồn gốc và check bổ sung cần có; owner là người chịu trách nhiệm sửa nếu hỏng — không có chuyện "AI viết nên AI chịu".
9. **Kiểm soát identity, permission và sandbox trước khi scale agent.** Liệt kê mọi agent đang chạy, nó chạm hệ thống/dữ liệu nào, telemetry ở đâu. Sandbox phải chặn agent làm ngoài phạm vi task — đây là điều kiện tiên quyết, không phải việc làm sau.
10. **Đi dần về dark theo evidence, không theo hype.** Chỉ nới autonomy ở những loop mà agent đã chứng minh tạo ra verification đáng tin; giữ light factory ở những chỗ evidence còn mỏng. Mục tiêu cuối 2027 của Addy là "light factories with some dark corners" — pocket tự trị, không phải toàn bộ dark.

## 4. Giới hạn

- **Không lấy được transcript nguyên văn đầy đủ.** Đợt quét 01/12 xác nhận youtubetotranscript.com có full transcript (254 dòng), nhưng khi lấy lại ngày 03/12/2026 trang này trả lỗi 429 (rate limit) nên không thử lại; usetranscribe.io trả 404 cho video này; PodHood không có tập này trong danh sách đã duyệt; ulisten.ai và youtube-distilled.com không tìm được URL transcript. Note này được chắt lọc từ 4 nguồn thứ cấp chi tiết đã đọc toàn văn (trang talk chính thức của AI Engineer, aietalks, Developers Digest, YT Insights Explorer) cộng bài blog chính thức của Anthropic — các câu trích trong note chỉ dùng khi ít nhất 2 nguồn ghi cùng một câu. Nếu lấy được transcript gốc sau này, nên đối chiếu lại toàn bộ note.
- **Con số 2.500 → 30.000 đã xác minh là toàn công ty, trên monorepo — nhưng là số do Anthropic tự công bố, không có audit độc lập.** Nguồn gốc là bài blog "Redesigning source control at Anthropic" (13/10/2026) của chính Anthropic; talk chỉ nhắc lại. Tháng 05 và tháng 09 đều là 2026 — một nguồn thứ cấp (aitop.news) ghi nhầm thành 2025 ở một chỗ, đã bỏ qua theo các nguồn còn lại và blog gốc.
- **Slide trong video không đọc trực tiếp được.** YouTube bị chặn trực tiếp; chỉ có thumbnail của video (ảnh bìa, không mang kiến thức) là xem được. Sơ đồ vòng lặp trong note là vẽ lại từ bản text của diagram trên trang ai.engineer ("Read the diagram as text") và flowchart tương đương trên Developers Digest — nội dung 5 bước khớp nhau ở cả hai nguồn, nhưng layout và nhãn gốc trên slide chưa được xác minh.
- **Ngày talk vs ngày đăng video.** Task và đợt quét ghi talk ngày 29/10/2026; video đăng YouTube ngày 28/10/2026 (giờ UTC). Note dùng 29/10/2026 làm ngày talk theo lịch sự kiện; chênh lệch có thể do múi giờ.
- **Các con số survey không có baseline.** Faros AI: PR lớn hơn 51% và code tới production không qua review tăng 31% — slide không nêu baseline hay khoảng thời gian so sánh. Sonar State of Code survey được mô tả là "forthcoming" (sắp công bố) tại thời điểm talk, với hơn 1.000 developer; dự báo 5% → 34% factory tự trị (39% với financial services) là projection của Sonar, không phải số đo.
- **"Hiệu năng tăng khoảng 3 lần" của đợt refresh claude.ai không nêu metric.** Không rõ đo bằng gì (latency, throughput, Lighthouse...), và "~3.000 PR trong một window ngắn" không nêu window dài bao lâu.
- **Claim "2–3 lần" chất lượng là ước lượng của diễn giả, không phải số đo.** Câu "can easily two to three [times] the quality of your outcomes" (khoảng 05:03) là nhận định của Addy khi đã có check correct-and-complete, không có nghiên cứu hay benchmark đi kèm trong talk.
- **Phần verification nhiều lớp là framing của Sonar — vendor bán tool kiểm tra code.** Kapur trình bày mô hình deterministic + agentic + supply-chain; Sonar bán chính các tool ở lớp deterministic và agentic, nên phần này có lợi ích thương mại. Nội dung kỹ thuật khớp với thực hành của Anthropic, nhưng nên đọc với tâm thế đó.
- **Dự báo cuối 2027 là dự báo, không phải số liệu.** "Light factories with some dark corners" và 34% factory tự trị trong một năm đều là forecast của diễn giả/Sonar.
- **Scion và Antique chỉ là bối cảnh, không phải nội dung talk.** Thông tin về Scion (team 7 người, 5 tháng migrate, footprint nhỏ hơn 200 lần, CI tiết kiệm 25% CPU, ~25 triệu checkout/ngày) lấy từ bài blog Anthropic 13/10/2026, không phải từ lời trong talk; talk chỉ nhắc tới con số merge. Note không gộp hai nguồn này thành một câu chuyện duy nhất.
- **Chưa đối chiếu với note cùng chủ đề trong kho.** Kho đã có "Software Factories, Light and Dark" (essay gốc của Addy — nguồn của framing light/dark) và "How the Claude Code team thinks about verification" — note này là delivery talk khác, tập trung vào vận hành review ở scale 30.000 merge/ngày, không thay thế hai note đó.

## 5. Nguồn

- Manish Kapur (Sonar) & Addy Osmani (Anthropic), "How Anthropic Merges 30,000 Code Changes a Day", talk tại AIE CODE, 29/10/2026 (~18–19 phút): https://www.youtube.com/watch?v=AnsXWH2_EBU (video đăng 28/10/2026 giờ UTC)
- Trang talk chính thức, AI Engineer — đọc toàn văn, có diagram vòng lặp review dưới dạng text: https://ai.engineer/talks/AnsXWH2_EBU-anthropic-merges-30-000-code-changes-day
- AIE Talks, "How Anthropic Merges 30,000 Code Changes a Day" — key ideas có timestamp (02:55, 03:48, 05:38, 09:20, 11:48, 13:19, 14:41, 17:40): https://aietalks.com/talks/how-anthropic-merges-30-000-code-changes-a-day
- Developers Digest, "How Anthropic Merges 30,000 Code Changes a Day: Addy Osmani on Verifying the Software Factory", 27/11/2026: https://www.developersdigest.tech/blog/addy-osmani-anthropic-30000-code-changes-a-day-ai-engineer-2026
- YT Insights Explorer, "How Anthropic Merges 30,000 Code Changes a Day": https://yt-insights-explorer.rmax.ai/videos/how-anthropic-merges-30-000-code-changes-a-day-manish-kapur-sonar-addy-osmani-anthropic-ansxwh2-ebu/index.html
- Anthropic, "Redesigning source control at Anthropic", Engineering blog, 13/10/2026 — nguồn gốc của con số 2.500 (05/2026) → hơn 30.000 (09/2026) merge/ngày trên monorepo, và thông tin về Scion/Antique: https://www.anthropic.com/engineering/redesigning-source-control
- Addy Osmani, "Software Factories, Light and Dark" (essay) — nguồn gốc của framing light/dark factory; kho đã có note riêng tại `articles/addy-osmani/software-factories-light-and-dark.md`
- File nguồn đã lưu: `sources/addy-osmani-how-anthropic-merges-30000-code-changes-a-day-transcript.md` — ghi lại toàn văn trang ai.engineer, outline có timestamp của aietalks, trích đoạn blog Anthropic, và log các mirror đã thử (youtubetotranscript 429, usetranscribe 404, PodHood không có tập này)
