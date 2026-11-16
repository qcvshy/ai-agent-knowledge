---
title: "How the Claude Code team does code review"
author: "Addy Osmani, Morgan Westlee Lunt, Qing Wang"
source_url: "https://claude.dev/blog/solving-code-review-at-anthropic/"
date_read: 2026-11-16
topic: review-va-chat-luong
source: addy-osmani
type: pattern
applies_to: [team]
tool: [claude-code]
status: distilled
---

# How the Claude Code team does code review

## 1. Tóm tắt

Bài viết trên blog Claude developer (15/10/2026) mô tả cách team Claude Code review code do agent viết ở quy mô lớn: Claude viết khoảng 90% code của chính Claude Code, và trong monorepo của Anthropic, số change landing mỗi ngày tăng từ khoảng 2.500 (tháng 5) lên hơn 30.000 (tháng 9). Team không bỏ review mà dời phần lớn việc đọc sang máy: 6 lớp check tự động cộng với rollback, human tập trung vào nơi rủi ro cao nhất, và làm cho sai lầm rẻ để undo. Kết quả từ tháng 6 tới tháng 9: số PR merged vào codebase Claude Code tăng hơn gấp đôi, trong khi tỷ lệ PR phải revert giảm hơn 40%. Đáng đọc cho team nào đang để agent mở PR và thấy review tay không theo kịp volume.

## 2. Ý chính

**Rethink mục đích của code review.** Khi agent viết code, số change tăng nhanh; review line-by-line thủ công ở tốc độ đó gần như không thể. Review làm hai việc: (1) tìm và fix issue trước khi ship, (2) xây shared context và hiểu biết về codebase trong team. Bài này tập trung vào việc thứ nhất, quay lại việc thứ hai ở cuối. Tác giả cho rằng "did a human read the code?" là proxy không chính xác cho câu hỏi thật: "change này có thể sai ở đâu, và check nào — tự động hay con người — là check đúng để bắt nó?" Câu hỏi đó cũng đổi *thời điểm* review diễn ra: trước đây review là gate ở cuối đường (viết code, mở PR, chờ đồng nghiệp); giờ review chạy liên tục, "more like spellcheck while you write" — hầu hết change đã được Claude review và fix ít nhất một lần trước khi con người được yêu cầu xem; điều này bắt hầu hết lỗi routine và dành attention của team cho câu hỏi cấp cao hơn.

**Tài nguyên khan hiếm: thời gian và attention của con người.** Mục tiêu là giữ human time cho issue chỉ con người giải quyết được, và đảm bảo automated check bắt phần còn lại. Human time bao gồm cả hai mặt của chi phí review: thời gian review, và thời gian fix hậu quả của code xấu — cắt mặt thứ nhất không giúp gì nếu thời gian chỉ chuyển sang mặt thứ hai. Mục tiêu cụ thể: hầu hết PR trong các repo Claude Code (CLI, desktop và web app, mobile app) merge với **tối đa một human in the loop** (người đó có thể là author), mà không tăng revert hay incident. Để đo human time, team track human approval trên mỗi PR (median và 95th percentile), human comment, và thời gian PR chờ con người; revert và incident rate là guardrail — nếu chúng tăng, nghĩa là human time không được tiết kiệm mà chỉ bị dời chỗ.

**6 lớp check + rollback (life of a change).** Một change điển hình, từ laptop của engineer (hoặc Claude session trong Slack), đi qua nhiều lớp review; phần lớn path là tự động, attention của con người đi tới nơi có risk. Mỗi lớp bắt được một số vấn đề và bỏ sót một số khác; ít defect lọt qua tất cả, và rollback xử lý phần còn lại.

![Sơ đồ life of a change: các lớp review từ trước PR tới sau merge](assets/how-the-claude-code-team-does-code-review/fig-a-life-of-a-change.svg)

*Hình gốc từ bài viết trên blog Claude developer.*
1. **Verify trước khi ai khác nhìn.** Hầu hết review giờ diễn ra trước khi PR tồn tại: cho Claude thứ nó có thể chạy — test, build, hoặc screenshot để so với design — và yêu cầu nó show output thay vì nói "xong rồi"; sau đó một subagent review diff với fresh context. Cả hai thói quen đều từ best-practices guide của team. Trước khi mở PR, nhiều engineer còn chạy vài internal skill: một skill săn bug, một skill đơn giản hóa diff, một skill check behavior end-to-end; UI change còn được check với design guideline. Boris Cherny (creator của Claude Code) gọi việc cho Claude cách verify công việc của nó là "probably the most important thing" để có kết quả tốt — ông ước tính nó làm kết quả tốt hơn 2–3 lần: "Verification looks different for each domain. It might be as simple as running a bash command, or running a test suite, or testing the app in a browser or phone simulator."
2. **AI review trên mọi PR.** Mọi PR đều được Claude review trước khi con người nhìn: đọc diff với toàn bộ repo và stated intent của PR, hỏi: change có giải quyết đúng problem, có fit hệ thống, hay break thứ khác không? Với bug fix, nó tìm root cause. Bản public, Code Review for Claude Code, hiện generally available trên plan Team và Enterprise; `/code-review` chạy bản nhẹ hơn local. Khi launch research preview, tỷ lệ internal PR nhận được substantive review comment tăng từ 16% lên 54%; hầu hết PR trên 1.000 dòng đều có finding, hầu hết PR nhỏ đều sạch. Admin đặt mỗi repo ở Quick, Standard hoặc Deep — Deep đáng giá ở nơi một bug bị bỏ sót tốn kém hơn thời gian review thêm. **Finding được verify bởi agent khác trước khi con người review:** nhiều agent tìm bug song song, rồi một nhóm riêng vote cho từng finding, chỉ finding đủ số đồng thuận mới được post; finding chỉ về style, diagnostic hoặc cleanup bị drop (team đã A/B test các filter này trên chính PR của mình trước khi giữ lại). Finding còn lại hiện thành inline comment sắp xếp theo severity, tag Important, Nit hoặc Pre-existing — bug PR không gây ra không bị nhìn như lỗi của author. **Mọi finding đều phải được trả lời:** hoặc fix, hoặc resolve thread với lý do; thường agent nhận fix qua đêm nên author quay lại thấy PR đã qua thêm một vòng.
3. **Security review có thể block.** Security có automated review riêng; PR không thể merge khi còn bất kỳ finding nào từ bug review hoặc security review đang mở — hoặc fix, hoặc đóng thread với lý do ngắn (đó là cách clear false positive). Nếu commit sau fix issue, finding tự clear. Có thể setup tương tự bằng open-source security review GitHub Action hoặc lệnh `/security-review`.
4. **Automated check chặn merge.** Những thứ quen thuộc: lint, type check, test trên mọi platform, và build (team đã viết về scaling CI cho volume này). Một CLI PR điển hình có thể chạy hàng chục check trước khi ai nhìn tới. PR template hỏi change đã được test thế nào và undo ra sao; Claude có thể điền, nhưng người yêu cầu change phải sign off.
5. **Human approval theo risk.** Docs fix và auto-updater change mang risk khác nhau nên được review khác nhau:

   | Risk | Ví dụ | Human approval |
   | --- | --- | --- |
   | Low | Docs, copy, internal-only feature, additive change sau flag | Không cần, khi automated review và security check đã xanh |
   | Medium | Product change thông thường, và change ở sensitive area như caching, auto-updater, system prompt | Một người |
   | High | Code rủi ro cao nhất, cộng một số ít path luôn cần hai người | Hai người |

   **Change quyết định tier, không phải author:** một classifier đọc change và chọn risk tier; classifier thứ hai hỏi liệu change cụ thể này có cần thêm người dù tier của nó nói không; một số path luôn cần con người — bất cứ thứ gì owner liệt kê là sensitive và bất kỳ CI workflow file nào. **Chỉ trusted author mới được path nhẹ hơn:** chỉ author trong trusted list của repo (chủ yếu là team sở hữu repo) mới được lighter path; người khác cần thêm một người approve. Approval của agent không bao giờ tính là approval của người — automated review có thể clear low-risk change nhưng không thể lấp slot yêu cầu con người. **Người prompt change phải chịu trách nhiệm:** trên PR do agent viết, người điều khiển agent tính là một trong các reviewer bắt buộc, giống như họ tự gõ code. **Approval chỉ cover một commit cụ thể:** nếu commit mới land mà hệ thống không vouch được (ví dụ agent push hoặc merge do người resolve bằng tay), approval phải được cho lại.
6. **Merge queue, flag và gradual release.** Merge queue chạy lại mọi check với main sau khi apply change, để hai PR pass riêng lẻ không combine thành broken main. Behavior mới thường ship sau flag cho nhân viên Anthropic trước (heavy use nội bộ thường surface regression trước user); public release đi tới channel `latest` trước, channel `stable` theo sau.
7. **Phát hiện nhanh, rollback nhanh.** Một số lỗi vẫn lọt qua, nên lớp cuối là bắt nhanh: flag tắt được mà không cần deploy; Claude Code có on-call rotation hàng tuần; incident review hỏi lớp nào lẽ ra phải bắt được issue. Việc notice một bad merge vẫn phụ thuộc vào author, on-call và revert/incident dashboard; team chưa có circuit breaker tự siết approval khi các số đó xấu đi — engineer muốn có chúng trước khi nhiều code hơn chuyển sang zero-human merge. Một đồng nghiệp nói slowing down có làm giảm error rate, nhưng chủ yếu vì bạn làm ít đi mọi thứ; team thà nhanh hơn trong việc notice và fix problem.

![Sơ đồ 6 lớp check: verification, required CI, AI review, security review, human approval, merge queue và rollback](assets/how-the-claude-code-team-does-code-review/fig-b-six-layers.svg)

*Hình gốc từ bài viết trên blog Claude developer.*

**Làm reviewer tốt hơn — incident thành eval, noise được đo, review phải converge.** Process review liên tục cải thiện theo vòng lặp.
- **Incident thành eval:** team thu thập PR từng gây incident, kèm fix-forward và revert, nhờ engineer hiểu code đó confirm từng bug và vị trí của nó; reviewer chạy với tập đó mỗi ngày; eval lớn lên theo mỗi incident, và mọi thay đổi với reviewer đều được score với toàn bộ tập.

![Sơ đồ incident thành eval: incident/revert thành case, chạy eval mỗi ngày](assets/how-the-claude-code-team-does-code-review/fig-c-incident-eval.svg)

*Hình gốc từ bài viết trên blog Claude developer.*
- **Đo noise bằng hành vi của con người với comment:** dễ bắt thêm bug nếu không ngại flag nhiều non-bug, nên cần check; team phân loại mọi comment reviewer để lại theo cách người trên PR phản hồi: họ fix finding, nói nó sai, nói behavior là intentional, hoặc quyết định nó không quan trọng. Team cũng chạy reviewer trên PR biết là sạch và đếm tần suất nó báo thứ có thể dẫn tới harmful change. Priority được viết ra: bắt real bug trước, cắt review round sau. Noise tốn kém hơn khi author là agent: con người wave off một nit trong vài giây, agent fix nó — nghĩa là thêm một commit và một round review.
- **Review phải converge:** agent author và agent reviewer có thể giữ nhau bận rộn vô hạn — một CLI PR đã qua hơn 50 round review và fix qua đêm trước khi author dừng nó. Khi chạy git blame lên thứ reviewer cứ flag, khoảng 59% là code đã tồn tại từ pass đầu tiên của reviewer — reviewer hiếm khi tìm bug mới, mà tìm thêm vài bug cũ mỗi round. Team tự làm tệ hơn: đã quen chạy nhiều round theo mặc định vì mỗi pass bắt thêm thứ mới — điều này đáng giá trên change rủi ro, nhưng không phải trên mọi PR. Team giờ track round-to-pass song song với recall, và đổi cách re-review: **round cap** — sau 3 round, reviewer yêu cầu author lùi lại và reconsider approach; **diff-only re-review** sau vài pass đầu; **flag class of bug** để author fix mọi instance, không phải một dòng; **không lặp lại** finding đã post. Hình trong bài gốc (FIG D, "Review that converges") cho số liệu trước/sau các thay đổi này trên internal PR: tỷ lệ pass sau một round review và fix tăng từ 65% lên 78%, tỷ lệ cần từ 5 round trở lên giảm từ 8,9% xuống 1,5%, và số round trung bình để pass giảm từ 2,08 xuống 1,32.

![Sơ đồ review that converges: pass sau 1 round 65% lên 78%, cần từ 5 round trở lên 8,9% xuống 1,5%, số round trung bình 2,08 xuống 1,32](assets/how-the-claude-code-team-does-code-review/fig-d-review-converges.svg)

*Hình gốc từ bài viết trên blog Claude developer.* Review agent cũng chạy nightly trên code hiện có để bắt bug cũ trước khi chúng xuất hiện ở nơi khác.

**Con người ở lại đâu trong loop.** Kéo senior engineer khỏi deep work để bắt lỗi routine tốn kém hơn nhiều so với automated review. Con người vẫn chịu trách nhiệm: **quyết định có build hay không** (direction, taste, scope — một team tuyên bố review bottleneck đã giải quyết vẫn giữ human review cho change từ ngoài team, để có người hỏi "should we even do this?"); **review code rủi ro** như billing, auto-updater và CI workflow; **review architecture** đặt pattern người khác sẽ copy; **đọc evidence** (test output, command đã chạy và kết quả trả về, screenshot, finding của reviewer — nếu không nói được check sẽ miss gì thì yêu cầu real review thay vì quick approval); **own outcome** — một người accountable cho mọi change ship, bất kể ai gõ nó.

**Chia sẻ context trong team — job thứ hai của review.** Review vốn để lan truyền hiểu biết về codebase: đọc diff của teammate là cách học thứ gì đã đổi và các phần khớp nhau ra sao; nếu máy đọc hầu hết, làm sao ai học được code? Team thừa nhận không có formal process cho việc này; không ai giữ complete mental model của Claude Code trong đầu, và team không nghĩ ai cần làm vậy. Khi ai đó muốn hiểu một phần codebase, họ nhờ Claude viết explainer cho đúng slice đó — mất vài phút và phản ánh code như hiện tại; một số người còn nhờ Claude build artifact nhỏ visualize phần code đó và dạy theo cách người đó thích học. Nếu mục tiêu là dùng human attention tốt, cách này thắng việc đọc trivial diff line-by-line: one-line copy change dạy bạn gần như không gì; explainer cho module bạn sắp đổi dạy bạn rất nhiều.

![Sơ đồ chia sẻ context: nếu máy đọc hầu hết code thì học code bằng explainer theo slice](assets/how-the-claude-code-team-does-code-review/fig-learning-diagram.png)

*Hình gốc từ bài viết trên blog Claude developer.* Văn hóa default làm việc trên open Slack channel cũng giúp, vì bạn thấy người khác đang build gì trong lúc họ build.

**"You land it, you own it".** Nếu bạn land change nhỏ hoặc vừa và có gì sai, team norm là bạn thường fix nó. Vài thứ giữ cho điều này không tệ đi: change nhỏ nên dễ review, debug và revert; mọi thứ đều reversible (flag, revert, staged release undo hầu hết lỗi trong vài phút); blast radius đặt ra bar (code đắt đỏ cần nhiều người và check hơn); regression surface nhanh qua telemetry và internal use; và không phải blame — owning fix nghĩa là bạn có nhiều context nhất; incident review nhìn vào hệ thống. Ownership cũng được share: phần lớn team làm việc trong open channel, nơi ai cũng thấy người khác đang build gì, pick up thread, hoặc point Claude vào gap; feedback đến từ người không own code nữa; sự openness đó là phần lớn lý do quality giữ cao mà không cần gate trên từng dòng.

**Khi đổi hướng.** Agent làm việc bắt đầu rẻ, nên một số work không nên land. Thường ai đó trong channel hỏi tại sao, point tới quyết định trước đó, hoặc suggest route đơn giản hơn, và author đóng hoặc reshape PR. Vì code viết nhanh nên đóng PR không cảm giác như mất mát; trick là raise hướng khác sớm trong thread, không phải dưới dạng blocking comment trên PR đã xong.

**Checklist để adopt (phần kết bài).** Hầu hết mảnh ghép để làm điều này với team của bạn đã tồn tại hôm nay.
- *Trước PR:* cho agent check nó có thể chạy, liệt kê trong `CLAUDE.md` ngắn, cộng hook chạy formatter và linter; chạy `/code-review` và `/security-review` local, hoặc fresh-context subagent review; thêm `REVIEW.md` và dời repeated review comment vào đó.
- *Trên mọi PR:* yêu cầu CI, thêm "Testing", "Risk" và "How to revert" vào PR template; thêm AI reviewer (Code Review for Claude Code hoặc Claude Code GitHub Action) trên một repo, tune `REVIEW.md` vài tuần rồi mở rộng; thêm automated security review và yêu cầu mọi review thread được resolve trước khi merge; match review effort với risk (quick pass cho routine change, deep pass nơi missed bug đắt — Quick, Standard hoặc Deep trong Code Review); cap review round; sau vài pass đầu chỉ re-review diff mới.
- *Approval:* viết risk tier, đặt theo change chứ không theo author; bắt đầu strict và nới lỏng theo evidence; giữ lighter approval path cho author tin cậy; dùng CODEOWNERS và branch protection để auth, billing, CI và release workflow, installer luôn cần con người; không bao giờ để approval của bot thay required human; dismiss approval trên commit mới.
- *Merge và sau đó:* dùng merge queue, feature flag, internal use trước, staged release và one-step rollback; biến incident và revert thành eval set, rescore reviewer mỗi khi prompt, tool hoặc model của nó đổi; đo human time, với revert và incident rate làm guardrail.

**Hướng đi tiếp theo và vấn đề mở.** Announcement của Code Review nói approving PR vẫn là human call; product post finding, không post approval. Repo nội bộ của Anthropic đi xa hơn, để owner quyết định low-risk change nào merge chỉ dựa trên automated check, và đường ranh đó vẫn đang dịch chuyển. Khi review miss thứ gì, team hỏi model đã không có gì trước mặt, rồi đưa fix vào `CLAUDE.md`, skill hoặc check mới. Mục tiêu không đổi: ít human time hơn trên mỗi change, và không nhiều revert hơn trước. Tác giả kết bằng lời mời: nếu team bạn để agent mở PR, họ muốn nghe bạn đã automate check nào, check nào vẫn cần con người, và bạn nghĩ họ sai ở đâu. Bài ghi cảm ơn Emma Webb, Michael Segner và Amie Rotherham đã review.

Nhận xét thêm: các số liệu trong bài (2.500 → 30.000+ change/ngày, PR merged tăng hơn 2×, revert giảm hơn 40%, review comment 16% → 54%, 59% flag là code cũ) là số liệu nội bộ của Anthropic do tác giả báo cáo, không phải benchmark độc lập — khi trích dẫn lại nên giữ nguồn kèm theo. Nhận xét thêm: bài này là case study của một team cụ thể (Claude Code) với repo và hạ tầng của Anthropic; checklist ở cuối bài là phần áp dụng được rộng rãi nhất cho team khác, trong khi các con số và mức độ automation (zero-human merge cho low-risk change) phản ánh quy mô và độ tin cậy hạ tầng của riêng họ.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Cho agent thứ nó có thể chạy trước khi mở PR:** liệt kê check trong `CLAUDE.md` ngắn (test, build, screenshot so với design...), yêu cầu agent show output thay vì nói "xong rồi"; chạy subagent review diff với fresh context hoặc `/code-review` và `/security-review` local trước khi mở PR.
- [ ] **Bước 2 — Viết `CLAUDE.md` ngắn và `REVIEW.md` theo repo:** `CLAUDE.md` mô tả stack, convention, goal và non-goal (giữ ngắn, point sang doc khác); `REVIEW.md` do code owner viết — nói failure trông như thế nào trong phần code đó, cap số nit, liệt kê path bỏ qua, yêu cầu file + line làm evidence thay vì đoán từ tên, và yêu cầu summary bắt đầu bằng số lượng và nói rõ khi không có gì cần fix.
- [ ] **Bước 3 — Thêm AI reviewer lên một repo trước:** dùng Code Review for Claude Code hoặc Claude Code GitHub Action; tune `REVIEW.md` vài tuần rồi mới mở rộng; khi launch, đo tỷ lệ PR nhận substantive comment (team Claude Code đi từ 16% lên 54%) để biết reviewer có đang làm việc không.
- [ ] **Bước 4 — Bắt agent khác verify finding trước khi post:** nếu tự build reviewer, cho nhiều agent tìm bug song song rồi vote — chỉ post finding đủ đồng thuận; drop finding chỉ về style/diagnostic/cleanup; tag Important/Nit/Pre-existing để bug cũ không bị nhìn như lỗi của author.
- [ ] **Bước 5 — Yêu cầu mọi finding phải được trả lời:** hoặc fix, hoặc resolve thread với lý do ngắn (cách clear false positive); PR không merge khi còn finding mở từ bug review hoặc security review.
- [ ] **Bước 6 — Viết risk tier theo change, không theo author:** Low (docs, copy, internal-only, additive sau flag — không cần human khi automated check xanh), Medium (product change thường, sensitive area như caching/auto-updater/system prompt — một người), High (code rủi ro cao nhất và path luôn cần hai người — hai người); bắt đầu strict, nới lỏng theo evidence; dùng classifier hoặc quy tắc rõ ràng để xếp tier.
- [ ] **Bước 7 — Bảo vệ path nhạy cảm bằng CODEOWNERS + branch protection:** auth, billing, CI và release workflow, installer luôn cần con người; approval của bot không bao giờ thay required human; dismiss approval khi có commit mới mà hệ thống không vouch được.
- [ ] **Bước 8 — Dùng merge queue + flag + staged release:** merge queue chạy lại mọi check trên main sau khi apply change; ship behavior mới sau flag cho nội bộ trước, rồi `latest`, rồi `stable`; flag phải tắt được mà không cần deploy.
- [ ] **Bước 9 — Cap review round và ép converge:** sau 3 round, reviewer yêu cầu author lùi lại reconsider approach; sau vài pass đầu chỉ re-review diff mới; flag class of bug để fix mọi instance; không lặp lại finding đã post; track round-to-pass song song với recall.
- [ ] **Bước 10 — Biến incident thành eval và đo noise:** thu thập PR từng gây incident kèm fix-forward/revert, confirm bug và vị trí, chạy reviewer với tập đó mỗi ngày và rescore mỗi khi prompt/tool/model đổi; phân loại comment theo phản hồi của người trên PR (fix / sai / intentional / không quan trọng) và chạy reviewer trên PR sạch để đếm false positive có hại.
- [ ] **Bước 11 — Đo human time với revert/incident làm guardrail:** track human approval trên mỗi PR (median và p95), human comment, thời gian PR chờ con người; nếu revert/incident tăng thì human time không được tiết kiệm mà chỉ bị dời chỗ — siết lại approval.
- [ ] **Bước 12 — Giữ con người ở quyết định đúng:** con người quyết định có build hay không, review code rủi ro (billing, auto-updater, CI) và architecture đặt pattern; đọc evidence (test output, command đã chạy và kết quả, screenshot, finding) thay vì approve nhanh; ai land change thì own fix khi nó break.
- [ ] **Bước 13 — Thay đọc diff line-by-line bằng explainer theo slice:** khi cần hiểu phần code sắp đổi, nhờ Claude viết explainer cho đúng slice đó (vài phút, phản ánh code hiện tại) hoặc build artifact nhỏ visualize nó; đọc one-line copy change dạy gần như không gì, explainer cho module sắp đổi dạy nhiều hơn.

## 4. Giới hạn

- Bài viết là case study nội bộ của Anthropic/Claude Code team — các số liệu (2.500 → 30.000+ change/ngày, PR merged tăng hơn 2×, revert giảm hơn 40%, 16% → 54% substantive comment, 59% flag là code cũ) là số liệu tự báo cáo của team, không có phương pháp đo chi tiết trong bài và không phải benchmark độc lập.
- Mức độ automation cao nhất trong bài (low-risk change merge chỉ với automated check, zero-human merge) phản ánh hạ tầng, trusted-author list và văn hóa on-call/rollback của Anthropic; team khác áp dụng cần bắt đầu strict và nới lỏng theo evidence của chính mình, như chính tác giả khuyên.
- Team thừa nhận chưa có circuit breaker tự siết approval khi revert/incident tăng, và chưa có formal process cho việc lan truyền hiểu biết codebase khi máy đọc hầu hết diff — hai khoảng trống này vẫn mở ngay cả với team viết bài.
- Bài gắn chặt với hệ sinh thái Claude Code (Code Review for Claude Code trên plan Team/Enterprise, `/code-review`, `/security-review`, `CLAUDE.md`, `REVIEW.md`); dùng stack khác cần map lại từng mảnh ghép (ví dụ GitHub Action tương đương) thay vì áp nguyên tên tool.
- Bài tập trung vào job thứ nhất của review (tìm và fix issue); job thứ hai (xây shared understanding) được thừa nhận là chưa có quy trình chính thức — chỉ có explainer theo slice và open Slack channel.

## 5. Nguồn

- Bài gốc: https://claude.dev/blog/solving-code-review-at-anthropic/
- Tác giả: Addy Osmani, Morgan Westlee Lunt, Qing Wang
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-10-15
- Bài đăng trên Claude developer blog (claude.dev). Bài tóm tắt tham khảo: https://blogs.techbytes.app/posts/how-the-claude-code-team-does-code-review/
- Bài liên quan cùng tác giả: "The 80% Problem in Agentic Coding" (trong cùng kho) — bài này là case study thực tế của team Claude Code cho các vấn đề verification bottleneck và comprehension debt mà bài kia nêu.
