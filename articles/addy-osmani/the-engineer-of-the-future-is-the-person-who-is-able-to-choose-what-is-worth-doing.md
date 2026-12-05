---
title: "The engineer of the future is the person who is able to choose what is worth doing"
author: "Addy Osmani"
source_url: "https://ai.engineer/talks/n97BCfyFIvw"
date_read: 2026-12-05
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# The engineer of the future is the person who is able to choose what is worth doing

## 1. Tóm tắt

Keynote bế mạc của Addy Osmani tại AI Engineer World's Fair (trang talk xuất bản 14/07/2026; video YouTube n97BCfyFIvw). Luận điểm trung tâm: khi agent tự động hoá phần lớn việc viết code, giá trị của engineer chuyển từ việc làm ra code sang việc **chọn cái gì đáng làm — và chịu trách nhiệm cho quyết định đó bằng evidence**. Bài keynote gom các khái niệm đã có trong kho (harness engineering, loop engineering, software factory, cognitive debt/surrender, orchestration tax) thành một khung mới: **alpha/decay**, **agency ladder**, **inner/outer loop**, và quy tắc release **"Explain it or don't ship it."**

## 2. Ý chính

### Chất lượng tạo evidence, phán quyết gán trách nhiệm

- Tests và các check khác giúp xác lập công việc có đạt chuẩn hay không. Nhưng vẫn cần một người quyết định evidence đó chứng minh được điều gì — và chịu trách nhiệm cho quyết định đó. Giữ human in the loop nghĩa là giữ lại trách nhiệm, không chỉ sắp xếp cho một người nhìn thấy output.
- Ownership ngày càng đi theo công việc thay vì job title (Osmani ghi nhận Boris Cherny về cách diễn đạt này). Prototype, build, sweep, grow và maintain là các mode kỹ thuật khác nhau, agent giúp được tất cả. Phán đoán khan hiếm là quyết định sản phẩm cần mode nào, quality bar nào áp dụng, và ai owns kết quả.

### Từ model tới software factory

- Một model đơn lẻ không phải toàn bộ hệ thống coding. **Harness engineering** bao quanh model bằng context, tools, filesystem và Git — môi trường khiến khả năng của nó dùng được cho delegated work. **Loop engineering** thêm prompting lặp lại, checking, remembering và quyết định bước tiếp theo. Thay vì hỏi một đáp án, engineer thiết kế một quy trình có thể tiếp tục làm việc — đó là lúc agent bắt đầu giống infrastructure.
- Ghép các mảnh lại thành **software factory** (Osmani nối với talk trước đó của Dex). Agent vận hành trong execution loop và tạo evidence; con người đưa ra các quyết định production xung quanh nó. Mục đích là dời phán đoán của con người tới các checkpoint có tác động lớn nhất, thay vì can thiệp liên tục vào từng bước thực thi.

### Clean code rẻ hơn cho agent đọc

- Khi code do AI hỗ trợ trở thành phần bình thường của repo, answerability trở thành yêu cầu kỹ thuật. Osmani dẫn nghiên cứu của Sonar: maintainability quan trọng vì phải có người hiểu được code — nhưng người đọc tiếp theo giờ có thể là agent chứ không chỉ đồng đội.
- Nghiên cứu controlled comparison dùng Claude Code với **Sonnet 4.6** trên các cặp repo: repo sạch có task pass rate gần như tương đương repo lộn xộn, với **7–8% fewer tokens** và khoảng **34% fewer file revisits**. Đây là kết quả trên các cặp repo và task được nghiên cứu, có variation theo task — không phải guarantee cho mọi agent hay codebase. Điểm hữu ích: agent có thể đạt kết quả tương tự trong khi tốn ít công sức đọc và quay lại hệ thống hơn.

![Clean code is cheaper for agents to read: 7–8% fewer tokens, 34% fewer file revisits, same pass rate.](assets/the-engineer-of-the-future/fig-a-clean-code-cheaper.webp)

*Hình: slide keynote — "Clean code is cheaper for agents to read. 7–8% fewer tokens. 34% fewer file revisits. Same pass rate."*

### Distrust without bandwidth

- Viết code rẻ hơn không tự động làm review rẻ hơn. Engineer có thể nghi ngờ code do AI sinh ra mà vẫn không đủ capacity để kiểm tra mọi thứ nó tạo ra. Trong survey của Sonar, **96%** người trả lời không hoàn toàn tin vào tính đúng đắn về mặt chức năng của code do AI sinh ra, trong khi **48%** hoàn toàn đồng ý rằng họ luôn kiểm tra code có AI hỗ trợ trước khi commit. Đây là thái độ và thực hành được báo cáo, không phải defect rate quan sát được; con số thứ hai không có nghĩa những người còn lại không bao giờ kiểm tra. Mối lo của Osmani là khoảng trống giữa sự nghi ngờ và bandwidth để hành động theo nó.
- **Verification phải trở nên rẻ hơn, rõ hơn và khó bỏ qua hơn.** Ở quy mô tổ chức, adoption có thể đi nhanh hơn governance, khiến review và validation thành bottleneck. Một record hữu ích của delegated work phải trả lời được: model đã chạm vào file nào? Constraints nào đã hướng dẫn nó? Nó tạo ra evidence gì? Risk nào đã được chấp nhận, và ai owns kết quả?
- Osmani nhắc tới Homer Simpson và automation máy tính như phiên bản hài hước của một tương lai ít có sự tham gia của con người. Vấn đề nghiêm túc: agent có thể tạo ra nhiều thay đổi hơn mức một người có thể hiểu. Khi generation tăng nhanh hơn comprehension, judgment có evidence hậu thuẫn trở nên khan hiếm.

### Alpha, decay và taste có thể dạy được

- **Alpha** là khoảng cách giữa những gì một người làm được hôm nay và những gì model hiện tại làm được. **Decay** là đồng hồ của khoảng cách đó: một capability có thể có giá trị mà không còn là lợi thế bền vững khi frontier của model tiến lên.
- Taste là một đáp án được đề xuất. Osmani dẫn Paul Graham: khi làm ra thứ gì đó trở nên dễ hơn, việc chọn làm cái gì trở nên quan trọng hơn. Nhưng taste cũng có thể thành cái tên mơ hồ cho công việc chưa được giải thích. Ông thích định nghĩa mà ông gán cho Mitchell Hashimoto: khả năng đưa ra **qualitative judgment chất lượng cao ở nơi chưa tồn tại metric khách quan**. Điều đó đặt taste trước khi benchmark có thể giải quyết câu hỏi, hoặc trước khi thị trường thể hiện đầy đủ preference.
- Giao diện do model tạo ra làm điều này cụ thể: nhìn UX agent tạo ra, một người có thể nhận ra trải nghiệm hoạt động — hoặc có gì đó sai — trước khi có metric cho sự khác biệt đó. Nếu tạo mười lựa chọn là rẻ, đóng góp có giá trị là chọn lựa chọn nào đáng tồn tại. Để cải thiện quyết định tương lai, judgment đó phải trở thành critique và examples mà team hoặc hệ thống có thể học theo. Taste vẫn hữu ích, nhưng coi nó là moat vĩnh cửu là bỏ qua cách learning vận hành.
- Bài kiểm tra decay áp dụng cho mọi capability mà engineer từng dựa vào:

| Capability | Điều gì làm lợi thế của nó thay đổi |
| --- | --- |
| Speed | Model hấp thụ thêm execution work. |
| Recall | Harness cung cấp memory. |
| Verification | Evals, static checks và model critique đi vào harness. |
| Taste | Model học từ examples và preferences. |

- Osmani kỳ vọng taste decay chậm nhất, nhưng ngay cả judgment cũng là một slope chứ không phải ranh giới không thấm qua được. Chiến lược nghề nghiệp là tiếp tục di chuyển lên level trách nhiệm tiếp theo thay vì bảo vệ mãi một capability.

### Một build pass có thể che giấu understanding đã mất

- **Cognitive debt** là sự xói mòn understanding và memory khi ngày càng nhiều problem solving được giao cho AI. Trong repo, nó xuất hiện như khoảng cách giữa lượng code tồn tại và lượng code mà bất kỳ con người nào trong team hiểu được. Build có thể pass test và PR có thể sẵn sàng merge trong khi team mất khả năng giải thích hệ thống mình đang ship. Pass check và giữ comprehension là hai property khác nhau.
- **Delegation depth** làm việc này khó hơn. Một agent run 30 giây giống như interaction; một task chạy một giờ hay một ngày là một workstream. Agent có thể ở trong hệ thống đủ lâu để con người mất dấu, đặc biệt khi nhiều task dài chạy song song. Review ở quy mô đó không thể chỉ là liếc qua kết quả cuối cùng — nó phải trở thành một control system.

### Borrowed confidence và orchestration tax

- **Cognitive surrender** đi xa hơn mất familiarity với code: nó là chấp nhận đáp án của AI trước khi hình thành judgment độc lập. Delegation yêu cầu agent làm việc và trả về đủ evidence để một người phán đoán. Surrender thay judgment đó bằng đáp án của agent.
- Osmani dẫn nghiên cứu Wharton như lời cảnh báo về borrowed confidence. Trong các reasoning experiment được dẫn, người tham gia chấp nhận output AI sai trong **73,2%** số trial mà họ consult AI và nó đưa ra đáp án sai. Nghiên cứu cũng báo cáo confidence tăng lên sau các lỗi. Đây là reasoning experiment, không phải software-review measurement, nhưng nó minh hoạ vì sao confidence vào một đáp án không thể thay thế evidence về tính đúng đắn của nó.
- Failure mode thứ ba là **orchestration tax**. Chạy hàng trăm hay hàng nghìn agent không tạo ra thêm human attention. Mỗi loop thêm vào đều đưa ra quyết định về routing, merging, verification và integration. Bandwidth nhận thức của con người không parallelize theo số agent.
- Cách sửa không nhất thiết là chạy ít agent hơn — mà là thiết kế attention một cách có chủ đích: con người bước vào quy trình ở đâu, họ thu thập thông tin gì ở đó, và họ có thể tái sử dụng được gì. Parallel execution chỉ giúp khi các quyết định phát sinh vẫn giữ được trong tầm quản lý.

### Accountability làm delegation scalable

- Accountability nghe như gánh nặng thêm, nhưng chính nó cho phép hệ thống lớn hơn scale được. Khi agent làm nhiều việc hơn, nhanh hơn và song song hơn, phải có người giải thích intent, kiểm tra evidence, chấp nhận risk và cải thiện hệ thống khi một quyết định hoá ra sai.
- Osmani đặt sự khác biệt nghề nghiệp là **half-life of an edge** so với **half-life of a signature**. Lợi thế về speed, recall, verification hay taste có thể biến mất theo một model release — đó là metaphor chiến lược, không phải khoảng thời gian đo được. Signature là con người, team hay tổ chức đứng sau công việc đã ship. Credibility xây dựng qua trách nhiệm đó có thể tồn tại lâu hơn bất kỳ lợi thế capability cụ thể nào. Skills tạo leverage; accountability biến nó thành trust.
- Agent có thể choose, route, merge, escalate và vận hành trong policy. Trong nhiều hệ thống, chúng nên làm vậy. Nhưng quyền thực thi không chuyển trách nhiệm về hậu quả. Agent có thể làm theo runbook mà không trở thành bên chịu chi phí khi nó thất bại. Câu hỏi vẫn còn: ai đã hiểu policy? Ai chấp nhận risk? Ai owns blast radius?
- **High agency** nghĩa là chủ động sở hữu outcome: biết khi nào delegate, inspect, stop và đặt tên mình lên kết quả. Tự làm mọi thứ không scale được. Agency ladder của Osmani đi từ flagging a problem qua executing, diagnosing, proposing, recommending và resolving — bước cuối cùng là discernment: quyết định liệu problem có đáng đầu tư hay không. Khi agent làm nhiều con đường trở nên khả thi hơn, việc chọn không theo đuổi một con đường có thể là quyết định có trách nhiệm.

### Handoff là evidence và trách nhiệm

- Mô hình vận hành tách inner execution loop khỏi outer engineering loop:

| Loop | Công việc | Vai trò |
| --- | --- | --- |
| Inner | Investigate, implement, test, report | Exercise capability. |
| Outer | Decide, verify, approve, own | Exercise agency. |

- Agent có thể chạy phần lớn inner loop. Outer loop quyết định công việc nào xứng đáng được chú ý và cái gì có thể tới production một cách có trách nhiệm.
- Handoff của agent là một **evidence package** phù hợp với task: diffs, tests, logs, rationale, traces, trajectories hay screenshots. Engineer sau đó quyết định công việc có đáng làm hay không, evidence có đủ hay không, và approve hay redirect. Ai approve kết quả thì phải own những gì tới production. Ranh giới này áp dụng dù team dùng vài agent hay hàng nghìn agent: nhìn thấy output của AI không giống như chấp nhận trách nhiệm dựa trên evidence.
- Osmani nêu rõ quy tắc release: **"Explain it or don't ship it."** Điều này không yêu cầu con người gõ từng dòng hay thậm chí đọc từng dòng — nó yêu cầu có người hiểu công việc đủ để bảo vệ nó.
- Ownership files trong codebase lớn là analogy quen thuộc: các directory hay khu vực kiến trúc cụ thể có người chịu trách nhiệm. Change do agent viết vẫn cần mối quan hệ đó giữa hệ thống và owner chịu trách nhiệm của nó. Trước release, các owner phải có thể giải thích change, chỉ ra evidence ủng hộ và hiểu risk họ đang chấp nhận.

### Cheaper software mở rộng công việc của engineering

- Automation nâng floor lên, và engineering di chuyển lên một level. Công việc ngày càng bao gồm **loop design**, **evidence design** và **brownfield stewardship** — chăm sóc các hệ thống hiện có trong khi agent thay đổi chúng. Ít keystroke hơn để lại nhiều software surface area cần taste, verification, ownership và care hơn.
- Osmani kết thúc bằng analogy lịch sử lạc quan: higher-level languages, frameworks, cloud và low-code tools khiến software dễ tạo ra hơn. Chi phí thấp hơn đưa những ý tưởng trước đây không khả thi vào tầm với, bộc lộ latent demand. Ông kỳ vọng agent sẽ mở rộng pattern đó: nhiều software trở nên khả thi hơn, và bottleneck chuyển từ việc nó có thể build được hay không sang việc nó có nên tồn tại hay không — và có ai chịu trách nhiệm cho nó hay không. Nhu cầu mở rộng đó là forecast của ông, với engineering responsibility ở trung tâm.
- Ông chốt lại: **"Build the factories, keep the lights on, and own the verdict."**

![Every time we made it easier to write software, we ended up writing exponentially more of it. The future belongs to engineers who make agent work legible, verifiable, and worth shipping.](assets/the-engineer-of-the-future/fig-b-easier-software-more-software.webp)

*Hình: slide kết — "Every time we made it easier to write software, we ended up writing exponentially more of it. The future belongs to engineers who make agent work legible, verifiable, and worth shipping."*

Nhận xét thêm: keynote này là khung tổng hợp nối các note đã có trong kho thành một câu chuyện duy nhất — factory/loop/harness (how), cognitive debt/surrender và orchestration tax (what goes wrong), rồi alpha/decay và agency ladder (so what cho career). Trong các ý đó, "Explain it or don't ship it" là takeaway hành động được nhất: nó biến verification từ một lời khuyên thành release gate, và nó cặp trực tiếp với note Evals (evidence design) và note Code Review trong kho.

## 3. Áp dụng thế nào

1. **Thiết kế handoff dưới dạng evidence package:** mỗi delegated task phải trả về diffs, tests, logs, rationale và traces/trajectories — không nhận "xong rồi" suông. Thiếu evidence thì coi như task chưa xong.
2. **Đặt checkpoint ở outer loop:** con người bước vào ở điểm decide/verify/approve/own, không phải từng bước thực thi. Định nghĩa trước ai approve và ai owns từng khu vực (ownership files) trước khi giao agent chạy.
3. **Áp dụng "Explain it or don't ship it" làm release gate:** trước khi merge, người approve phải giải thích được change làm gì, evidence nào ủng hộ nó và risk nào đang được chấp nhận — không cần đọc từng dòng, nhưng phải bảo vệ được nó.
4. **Chống cognitive debt:** sau mỗi long-running agent task, yêu cầu agent tóm tắt lại thay đổi và hệ quả của nó, rồi tự mình đọc lại diff trước khi approve; giữ thói quen đọc code thay vì chỉ đọc summary.
5. **Chống cognitive surrender:** tự hình thành judgment trước khi xem đáp án AI — viết kỳ vọng hoặc kết luận sơ bộ của mình trước, rồi mới đối chiếu với output của agent.
6. **Thiết kế attention có chủ đích:** giới hạn số loop chạy song song theo bandwidth review của team; mỗi loop phải có owner rõ ràng và điểm con người bước vào đã định trước.
7. **Đầu tư vào taste có thể dạy được:** biến judgment thành critique và examples để team và hệ thống học theo, thay vì giữ taste như bản năng mơ hồ không truyền được.
8. **Coi clean code là khoản đầu tư cho agent:** repo sạch giúp agent tốn ít token hơn và ít phải quay lại file hơn — maintainability giờ còn là chi phí vận hành của agent, không chỉ của con người.

## 4. Giới hạn

- Nguồn là **essay/tóm tắt talk** trên trang AIE (196 dòng), không phải verbatim transcript. youtubetotranscript.com trả 429 nên chưa đối chiếu từng câu với video YouTube n97BCfyFIvw.
- Ngày: trang talk xuất bản **14/07/2026**; ngày diễn ra event không ghi trên trang. Ảnh slide cho thấy đây là keynote tại AI Engineer World's Fair (sweep ghi có thể là World's Fair 06/2026 — chưa xác nhận).
- Số liệu Sonar: **7–8% fewer tokens, ~34% fewer file revisits, same pass rate** — từ controlled study trên các cặp repo với Claude Code + Sonnet 4.6; có variation theo task, không phải guarantee cho mọi agent hay codebase. **96%/48%** là thái độ và thực hành tự báo cáo trong survey, không phải defect rate quan sát được.
- Con số Wharton **73,2%** là reasoning experiment, không phải software-review measurement — chỉ minh hoạ borrowed confidence, không đo được review thực tế.
- "Half-life of an edge vs half-life of a signature" là metaphor chiến lược, không phải khoảng thời gian đo được.
- Nhiều nội dung overlap với các note đã có trong kho (software factories, loop/harness engineering, cognitive surrender, orchestration tax, comprehension debt) — note này tập trung vào framing mới: alpha/decay, agency ladder, inner/outer loop và "Explain it or don't ship it".
- Hai hình trong note là video stills (slide + speaker trên sân khấu) lấy từ trang AIE, đã đọc trực tiếp.

## 5. Nguồn

- Talk page (AI Engineer): https://ai.engineer/talks/n97BCfyFIvw
- Video (YouTube, n97BCfyFIvw): https://www.youtube.com/watch?v=n97BCfyFIvw
- Sonar, "2026 State of Code Developer Survey" (sonarsource.com) và "Does Code Cleanliness Affect Coding Agents?" (arxiv.org) — được dẫn trong trang talk; chưa mở trực tiếp bài nghiên cứu gốc.
