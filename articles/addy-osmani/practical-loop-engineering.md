---
title: "Practical Loop Engineering"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/practical-loop-engineering/"
date_read: 2026-11-16
topic: loop-va-dieu-phoi
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [claude-code, codex]
status: distilled
---

# Practical Loop Engineering

## 1. Tóm tắt

Loop engineering là kỹ thuật thiết kế vòng lặp tự sửa của agent: hành động, kiểm tra kết quả, điều chỉnh cho tới khi đạt mục tiêu cụ thể. Bài viết thực hành hóa khái niệm này qua hai primitive của Claude Code — `/goal` (chạy tới khi đạt điều kiện hoàn thành đo được) và `/loop` (chạy lại theo chu kỳ) — cùng bốn loại loop theo cách gọi của Claude Code team, và các quy tắc vận hành rút ra từ thực tế: người làm không được giao cả judgment cho agent, agent làm không được tự quyết định việc mình làm là tốt, và loop chỉ phù hợp khi "done" được định nghĩa rõ ràng.

## 2. Ý chính

**Loop là gì — và hai primitive cốt lõi.** Loop là một autonomous, self-correcting feedback cycle: agent lặp lại hành động, test kết quả, điều chỉnh cách tiếp cận cho tới khi đạt goal cụ thể. Trong Claude Code có hai primitive: **`/goal`** — đẩy một task có giới hạn tới khi đạt finish line đo được; **`/loop`** — chạy lại theo timer hoặc interval cố định, dùng để lên lịch thay đổi. Tác giả thường chạy 5–10 agent song song, tối đa khoảng 5 concurrent; có task giao hoàn toàn được nếu stopping condition và constraint rõ ràng, có task phải theo dõi sát và code-review.

**Giải phẫu một vòng loop (hình trong bài gốc).** Một loop gồm 3 bước: **GOAL** — phát biểu "done" thành điều kiện mà máy có thể đánh giá; **ACT** — agent thay đổi code, chạy build, sửa tiếp; **EVALUATE** — compiler, linter, test, cộng thêm một model riêng đọc goal để chấm. Điều kiện đạt thì dừng; fail thì lỗi được đưa trở lại làm input của vòng tiếp theo. "The evaluate step is the whole game" — loop chỉ tốt bằng check quyết định nó xong: một **strong check** phải (a) deterministic (cùng input, cùng verdict), (b) đủ nhanh để chạy mỗi turn, (c) độc lập với người đã làm ra change đó.

![Giải phẫu một vòng loop: GOAL – ACT – EVALUATE](assets/practical-loop-engineering/anatomy-of-a-loop.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**Trước khi có primitive: bash loop tự chế và Ralph loop.** Trước khi Claude Code và Codex tích hợp sẵn primitive, loop engineering chủ yếu là tự setup bash loop thủ công. Đầu năm, nhiều người thử nghiệm Ralph loop của Geoff Huntley, chia sẻ workflow và điều gì hiệu quả — phần lớn trên personal project, nơi gặp tường chắn thì chi phí thấp. Giờ các pattern đã được bake sẵn rõ hơn, và cách babysit loop cũng rõ hơn: có thể dựa vào output của primitive trong Claude Code và Codex. Nhưng vẫn phải diligently: loop bỏ mặc một mình mà end goal hoặc constraint chưa định nghĩa tốt sẽ đẩy vào trạng thái có vấn đề. Mức độ nuance khác nhau giữa evergreen codebase không user, ít complexity lịch sử, với brownfield codebase kiểu ngân hàng.

**Bốn loại loop theo Claude Code team.** Định nghĩa của họ: loop là agent lặp lại chu kỳ công việc cho tới khi stop condition đạt được; phân loại theo cách trigger, cách dừng, primitive dùng, và loại task phù hợp nhất. Không phải task nào cũng cần loop phức tạp — bắt đầu từ giải pháp đơn giản nhất, dùng pattern có chọn lọc.
- **Turn-based (manual/agentic loop):** mọi prompt gửi đi đều bắt đầu một manual loop do con người điều khiển từng turn. Claude thu thập context, hành động, kiểm tra việc mình làm, lặp lại nếu cần, rồi trả về. Ví dụ: nhờ tạo like button — đọc code, sửa, chạy test, đưa lại thứ tin là hoạt động; con người kiểm tra thủ công rồi viết prompt tiếp theo.
- **Goal-based:** một turn không đủ với task phức tạp; agent làm tốt hơn khi được iterate. Định nghĩa "done" trông ra sao bằng `/goal`: mỗi lần Claude muốn dừng, một evaluator model kiểm tra điều kiện và gửi nó quay lại làm việc cho tới khi goal đạt được hoặc tới số turn đã định. Tiêu chí xác định (deterministic criteria) như số test pass hoặc vượt ngưỡng điểm đặc biệt hiệu quả. Ví dụ: `/goal get the homepage Lighthouse score to 90 or above, stop after 5 tries`.
- **Time-based:** công việc lặp lại — task giữ nguyên, chỉ input thay đổi (tóm tắt Slack message mỗi sáng); hoặc công việc phụ thuộc hệ thống ngoài, cách giao tiếp đơn giản là kiểm tra theo interval và phản ứng với thay đổi (PR có thể nhận review hoặc fail CI). Dùng `/loop` để trigger Claude chạy lại theo interval. Ví dụ: `/loop 5m check my PR, address review comments, and fix failing CI`. `/loop` chạy trên máy của mình, tắt máy là dừng; muốn chạy trên cloud thì tạo routine bằng `/schedule`.
- **Proactive (tầng cao nhất):** trigger bởi event hoặc schedule, không có con người real-time. Mỗi task thoát khi goal của nó đạt được; routine tự thân chạy tới khi bị tắt. Phù hợp nhất cho dòng công việc lặp lại, định nghĩa rõ: bug report, issue triage, migration, dependency upgrade. Quản lý usage bằng cách route routine tới model nhỏ hơn, nhanh hơn, và dùng model mạnh nhất cho judgment call.
- **Bảng so sánh trong hình gốc (trigger / dừng khi nào / phù hợp nhất):** turn-based dừng khi Claude tự đánh giá task xong hoặc khi cần thêm context từ bạn, hợp cho task ngắn ngoài quy trình thường xuyên; goal-based dừng khi goal đạt hoặc chạm turn cap ("stop after 5 tries"), hợp cho task có exit criteria kiểm chứng được; time-based dừng khi bạn cancel hoặc công việc tự hoàn thành (PR đã merge, queue đã rỗng), hợp cho recurring work và theo dõi hệ thống ngoài; proactive thì mỗi task thoát ở goal riêng, routine chạy tới khi bạn tắt. Hình gốc kết lại: mỗi nấc trao cho agent thêm một chút quyền kiểm soát; goal và loop là hai nấc giữa — và đó là nơi bài viết này sống.

![Bốn loại loop: turn-based, goal-based, time-based, proactive](assets/practical-loop-engineering/four-kinds-of-loops.png)

*Hình gốc từ bài viết của Addy Osmani.*

**Verification advice đáng lấy nguyên vẹn — skill verify-frontend-change.** Claude Code team đưa ra một skill mẫu để kiểm tra UI change end-to-end trước khi tuyên bố xong: không bao giờ báo cáo UI change hoàn thành chỉ dựa trên edit thành công. Verify như human reviewer: (1) start dev server, mở page đã sửa trong browser; (2) tương tác trực tiếp với change — với control mới (button, input, toggle): click, xác nhận state change kỳ vọng, screenshot trước/sau; (3) kiểm tra browser console: zero error hoặc warning mới; (4) dùng Chrome DevTools MCP, chạy performance trace và audit Core Web Vitals. Nếu bước nào fail, sửa rồi chạy lại từ bước 1 — không trả lại công việc verify một phần.

**Viết điều kiện cho `/goal`: checkable hay không (hình trong bài gốc).** Quy tắc của hình: "If you cannot state 'done' as a check a machine can run, you are not ready to loop." Ví dụ trong hình: `/goal all tests in test/auth pass and the lint step is clean or stop after 20 turns` — gồm the command (điều kiện máy đánh giá được), và the bound (luôn đặt giới hạn). **Checkable — cứ loop:** all tests trong test/auth pass; lint step sạch; p95 latency dưới 300ms; Lighthouse score >= 90; build không có type error. **Not checkable — giữ lại cho người:** make the code cleaner; improve the user experience; make it feel faster; refactor this properly; make the copy more engaging. Cơ chế check: sau mỗi turn, điều kiện được đưa cho một model nhỏ, nhanh (mặc định Haiku), trả lời yes/no kèm lý do ngắn; cần Claude Code v2.1.139+.

![Viết điều kiện cho /goal: checkable hay không](assets/practical-loop-engineering/goal-write-a-condition.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**Cách tác giả dùng `/goal`.** Dùng goal để build bất kỳ piece of work cụ thể nào cho tới khi provably done — ví dụ: đảm bảo experience load trong 5 giây, cứ tiếp tục cho tới khi xong; và tốt hơn nữa là nói rõ tooling nào được dùng. Goal thật ông đã chạy tới con số: review và close (hoặc move forward) 10 issue GitHub gần nhất — semi-open-ended; hoặc làm cho page load nhanh hơn 50%. Đôi khi hiệu quả, đôi khi không — quan trọng là thử nghiệm. Ví dụ goal chi tiết trong bài: `/goal Refactor the data-fetching layer in Dashboard.tsx until Lighthouse performance score is >= 92 and LCP is under 1.8s as shown by the Lighthouse CLI output. Do not change the public API of any hooks. Each turn must improve at least one reported metric; abort if two consecutive turns show no improvement. Stop after 10 turns.` — gồm điều kiện đo được, ràng buộc không đổi, quy tắc abort khi không cải thiện, và giới hạn turn.

**Cách tác giả dùng `/loop`.** Loop giống scheduler hơn: theo dõi thứ gì đó hoặc lặp lại pattern theo cadence — như cron. Tốt cho polling log, monitoring external state, check-in định kỳ, các task lặp lại theo chu kỳ mà mình vẫn tự làm bằng tay. Chi tiết cadence từ hình trong bài gốc: interval có thể đứng trước (`/loop 30m "check CI and fix what broke"`) hoặc đứng sau (`/loop "triage new issues" every 2 hours`); đơn vị là s (giây — làm tròn lên), m (phút), h (giờ), d (ngày); cadence tối thiểu 1 phút. Vòng đời: tạo → first fire → fire mỗi N trong khi session còn mở → ngày 7 fire lần cuối → tự xóa. Nguyên tắc chọn interval: match interval với tốc độ thứ được theo dõi thực sự thay đổi — "a one-minute loop on a repo that sees one PR a day is paying to check an empty inbox."

![Cadence của /loop: cú pháp, đơn vị và vòng đời](assets/practical-loop-engineering/loop-cadence.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**Giao việc gì, và theo dõi cái gì.** Task an toàn hơn: viết documentation cho feature vừa implement, kiểm tra test coverage đã đủ chưa. Task phức tạp hơn — dù đã cho spec tốt và stopping condition — vẫn có khả năng đáng kể là không đúng hết, nên theo dõi sát hơn. Task chạm tới thứ nhạy cảm — quyền truy cập hệ thống, auth, security, finance — thì chắc chắn theo dõi sát. Xu hướng chung: mọi người sẽ ngày càng thoải mái delegate, miễn là có cách rõ ràng để verify goal hoặc stopping condition đã đạt — nhưng vẫn cần nhìn code, nhìn thứ được generate, để chắc nó đạt bar của mình.

**Maker và checker phải là hai agent khác nhau.** Thói quen quan trọng: không để agent làm ra việc tự quyết định việc đó là tốt. Một sub-agent draft change; một sub-agent khác verify. Theo hình trong bài gốc: Sub-agent A (maker) draft change — có đủ lý do để tin là nó đã đúng; Sub-agent B (checker) có fresh context, dùng model khác nếu được, và cố gắng bác bỏ (tries to refute). Verdict: holds thì ship; fails thì trả về A kèm lý do cụ thể. Prompt của checker phải ghi rõ: mọi dimension quan trọng (đặt tên cụ thể), spec hoặc issue cần check đối chiếu, và câu "Try to refute this. Default to fail" — vì agent viết code thì quá tử tế khi tự chấm bài của chính mình. Agent có thể tự tin về một chiều nhưng mù chiều khác — ví dụ: tin rằng baseline performance của experience nó tạo ra là ổn, nhưng chỉ đánh giá trên desktop trong khi người dùng quan tâm mobile. Bài học xương máu: tác giả từng nhờ agent xem competitor và chuẩn bị list cùng các PR local (chưa push) về những gap chưa có feedback trực tiếp từ user; ông suýt push các change đó. Đọc research thì kỹ, nhưng không nhìn implementation đủ kỹ. Khi nhìn kỹ, các change đó thêm rất nhiều complexity cho user mà gain không đáng bao nhiêu. Kết luận: giao task chứ đừng giao cả taste và judgment; giao việc rồi kiểm tra lại xem nó có đạt bar không. **Lưu ý quan trọng: evaluator đứng sau `/goal` không phải checker này** — nó không xem nội dung tốt hay xấu; nó chỉ xem conversation transcript để kiểm tra hard rule đã nêu có đạt không.

![Maker và checker: hai agent khác nhau, checker cố gắng bác bỏ](assets/practical-loop-engineering/maker-and-checker.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**Workflow hàng ngày: triage PR của repo Agent Skills.** Repo Agent Skills của tác giả có hơn 80.000 star (tại thời điểm bài viết; bài "Agent Skills" tháng 5 ghi hơn 27.000 star — tăng trưởng trong 3 tháng), và cho tới gần đây nhận tới 80–90 PR mỗi ngày cần review. Trước đây ông dành thời gian mỗi ngày kiểm tra; giờ với loop: cứ mỗi 24h hoặc 12h, kiểm tra repo có issue mở mới nào và tóm tắt urgency, hoặc review lần đầu. Ví dụ: `/loop every 1h "Check the GitHub repository for any new open issues. Provide a bulleted summary of their urgency."` Các run song song được isolate trong Git worktree riêng — theo hình trong bài gốc: không isolate thì 3 agent cùng sửa một tree, một branch, edit chồng lên nhau; mỗi agent một worktree (ví dụ worktree-api, worktree-docs, worktree-perf) thì mỗi bên có clean checkout và branch riêng, không va chạm. Trên CLI: `claude --worktree perf` (hoặc `-w`), checkout nằm ở `.claude/worktrees/perf/` trên branch `worktree-perf`; hoặc cấu hình theo từng sub-agent bằng frontmatter `isolation: worktree` trong `.claude/agents/<name>.md` — sub-agent đó chạy trong temporary tree của riêng nó. Lưu ý cleanup: temporary worktree chỉ tự xóa khi sub-agent không tạo change nào.

![Chạy song song trong worktree riêng để isolate thay đổi](assets/practical-loop-engineering/worktrees-isolation.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**Kết hợp loop và goal.** Dùng loop để lên lịch kiểm tra, rồi goal để giải quyết problem: `/loop every 24h "Check GitHub for issues labeled 'bug'. If one exists, use /goal to implement a fix until all local tests pass and push the branch."` Nhưng lưu ý goal có giới hạn về lượng nội dung nhồi vào được. Quy tắc từ hình trong bài gốc: mỗi goal chỉ một objective rõ ràng và một exit đo được — nhồi bốn outcome không liên quan vào một goal thì evaluator không còn gì sắc để kiểm tra. Về phía loop: nó là heartbeat — thức dậy theo cadence, nhìn xem có việc gì không, quyết định có gì để làm hay không; khi idle thì rẻ, và goal chỉ được spawn khi thực sự có việc ("if a match", chạy tới khi test pass). Ví dụ composed từ Claude Code team cho thấy hướng đi: `/schedule` (research preview) chạy routine kiểm tra report mới, `/goal` định nghĩa done là gì, skill document cách verify, Dynamic workflows orchestrate agent triage từng report, fix, review fix, và Auto mode để routine chạy không dừng xin permission. Ví dụ prompt: `/schedule every hour: check the project-feedback channel for bug reports. /goal: don't stop until every report found this run is triaged, actioned, and responded to. When fixing a bug, use a workflow to explore three solutions in parallel worktrees and have a judge adversarially review them.`

![Kết hợp loop và goal: loop là heartbeat, goal chỉ spawn khi có việc](assets/practical-loop-engineering/loop-plus-goal.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**Triage thực tế làm gì.** Khi loop và goal chạy cùng nhau trong PR triage, hệ thống giúp ông tiếp tục nhận PR và issue, theo kịp thứ đổ lên, và đặc biệt là cross-reference: khi làm goal rework một phần hệ thống, đảm bảo issue nào chạm tới phần đó được đóng do rework, và không giẫm chân nhau. Scheduled task hữu ích để định kỳ review PR mới và đóng thứ rõ ràng không phù hợp. Một stopping condition tốt: contribution guideline ghi rõ hiện không nhận translation (khó maintain vì team không nói đủ ngôn ngữ); bảo loop đóng issue/PR nào chạm tới khía cạnh đó — làm rất tốt khi chạy theo lịch, giảm batch cần review. Hình trong bài gốc nhấn mạnh thêm: "The loop does not review for me. It shrinks what I review" — và "A constraint you can state in one sentence is a constraint an agent can enforce a hundred times a week" (ví dụ câu "We currently do not accept translations" trong guideline trở thành rule để routine đóng PR chạm tới phần đó).

![Triage thực tế: loop thu hẹp phạm vi cần review thay vì review thay người](assets/practical-loop-engineering/triage-in-practice.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**Nên loop cái gì, nên giữ lại cái gì (hình trong bài gốc).** Hình quyết định bằng chất lượng của check có thể viết ra, không phải bằng bản thân task: **Loop it** — greenfield có spec rõ; module được fence kỹ và có test bao quanh; triage và label hygiene; dependency bumps và codemods; mechanical migrations; perf work có con số gắn kèm; bất cứ thứ gì mình đã chạy bằng tay mỗi sáng. **Hold the reins** — goal mơ hồ sẽ loop mãi; quyết định kiến trúc cần judgment sâu; thiết kế schema và data model; brownfield cho tới khi có research pass map nó xong; bất cứ thứ gì mà "done" là vấn đề taste; việc chạm tới real user mà không có rollback; lần chạy đầu tiên của bất cứ thứ gì mới. Nguyên tắc back pressure: chỉ cấp cho loop đúng mức autonomy mà mình có thể verify rẻ — không hơn một inch; mức an toàn có thể đạt tăng theo độ mạnh của check, không theo độ lớn của task ("Cheap generation raises the value of verification; it does not lower it").

![Nên loop cái gì và nên giữ lại cái gì](assets/practical-loop-engineering/where-to-point-a-loop.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**So sánh nhanh 3 primitive (hình trong bài gốc).** Bảng đối chiếu goal / loop / schedule: **dùng để làm gì** — một task tới finish line / theo dõi theo cadence / routine sống lâu hơn mình; **chạy tới khi** — điều kiện đạt / mình dừng hoặc tới ngày 7 / mình xóa; **cần session mở** — có / có / không (chạy trên cloud); **hết hạn** — khi dừng / 7 ngày / không bao giờ; **cadence tối thiểu** — không áp dụng (không tính giờ) / 1 phút / 1 giờ; **dùng khi** — "done" là một check thật / input thay đổi, task giữ nguyên / việc phải sống lâu hơn session. Rule of thumb: "Goal is a finish line. Loop is a heartbeat. Schedule is a heartbeat that keeps beating after you close the laptop." Lưu ý: routine đang ở research preview, cần đăng nhập Claude subscription và có giới hạn số run mỗi ngày theo tài khoản.

![So sánh 3 primitive: goal, loop và schedule](assets/practical-loop-engineering/choose-your-primitive.svg)

*Hình gốc từ bài viết của Addy Osmani.*

**Loop không mua được gì.** Nếu không có ý rõ ràng về end-state / done / good nghĩa là gì cho completion, loop có thể không phải pattern phù hợp. Ví dụ goal mơ hồ: "keep going until this UI design is good" — tốt theo ai, đánh giá bằng gì? Task cần human taste, subjective design, hoặc open-ended creative exploration không phù hợp. Khi đã có ý khá rõ về goal, loop là lựa chọn đáng cân nhắc.

**Fine print — dấu hiệu loop đang quay tại chỗ và vòng đời của loop.** Dấu hiệu kinh điển: cùng một command bị thử đi thử lại mà kết quả không đổi. Thử cùng command lần thứ ba mà không thay đổi so với lần thứ hai thì có lẽ đã tới lúc dừng. Hai chi tiết vòng đời: recurring loop hết hạn 7 ngày sau khi tạo (tác giả trước đây nói nhầm là 3 ngày — thực tế là 7); loop là session-scoped, nên dừng khi bắt đầu conversation mới — nhưng resume session bằng `--resume` hoặc `--continue` sẽ mang lại recurring task còn trong cửa sổ 7 ngày. Nếu cần thứ sống lâu hơn session, `/schedule` chạy trên cloud. Lời khuyên cuối: nếu có check nào đã chạy bằng tay mỗi sáng, đó là loop đầu tiên của mình — của tác giả là đống PR.

Nhận xét thêm: bài này là phần thực hành cụ thể của "Loop Engineering" (07/06/2026, chưa chắt lọc trong đợt này) — cùng khái niệm loop nhưng bài này tập trung vào primitive `/goal`/`/loop` của Claude Code và ví dụ vận hành hàng ngày, trong khi bài tháng 6 nói về 5 building block tổng quát. Hai bài bổ sung nhau; bài này không thay thế bài tháng 6. Bài này cũng chồng chéo với "Human judgment doesn't leave the software factory" ở chủ đề verification và maker/checker, nhưng ở cấp độ vận hành loop đơn lẻ thay vì factory.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Chọn đúng primitive theo bản chất công việc:** task một lần, có finish line đo được → `/goal`; việc lặp lại theo chu kỳ hoặc theo dõi trạng thái bên ngoài → `/loop`; việc cần sống lâu hơn session và chạy trên cloud → `/schedule`. Tiêu chí thoát: mỗi loop đang chạy đều ghi rõ nó là loại nào và vì sao.
- [ ] **Bước 2 — Viết goal với 4 thành phần bắt buộc:** (a) điều kiện hoàn thành đo được bằng tool cụ thể (ví dụ: Lighthouse score >= 92 và LCP < 1.8s theo Lighthouse CLI output); (b) ràng buộc không được vượt (ví dụ: không đổi public API của hooks); (c) quy tắc abort (ví dụ: abort nếu 2 turn liên tiếp không cải thiện metric nào); (d) giới hạn turn tối đa (ví dụ: stop sau 10 turns). Kiểm tra "checkable" theo hình trong bài gốc: điều kiện phải thuộc dạng "all tests pass / lint sạch / p95 latency < 300ms / Lighthouse >= 90 / build không type error", không thuộc dạng "make the code cleaner / improve the user experience / make it feel faster" — nếu không diễn đạt được thành check máy chạy được thì chưa sẵn sàng loop (evaluator mặc định là Haiku, trả yes/no kèm lý do ngắn; cần Claude Code v2.1.139+). Tiêu chí thoát: goal không chứa từ mơ hồ kiểu "good", "tốt hơn", "nhanh hơn" mà không có số.
- [ ] **Bước 3 — Bắt đầu từ check chạy bằng tay mỗi sáng:** chọn một check lặp lại hàng ngày (của tác giả: đống PR) làm loop đầu tiên, trước khi loop hóa thứ phức tạp hơn.
- [ ] **Bước 4 — Tách maker và checker thành hai agent khác nhau:** một sub-agent draft change, một sub-agent khác verify (fresh context, model khác nếu được, cố gắng bác bỏ — "Try to refute this. Default to fail"). Prompt của checker phải ghi rõ mọi dimension quan trọng, spec/issue cần đối chiếu. Không để agent làm ra việc tự quyết định việc đó là tốt — và nhớ evaluator của `/goal` chỉ kiểm tra hard rule trong transcript, không đánh giá chất lượng nội dung.
- [ ] **Bước 5 — Viết skill verify cho loại change lặp lại:** theo mẫu verify-frontend-change — mở page thật trong browser, tương tác trực tiếp với control mới, screenshot trước/sau, console zero error/warning mới, performance trace + Core Web Vitals qua Chrome DevTools MCP. Nếu bước nào fail, sửa rồi chạy lại từ bước 1.
- [ ] **Bước 6 — Kết hợp loop + goal cho triage:** `/loop` theo lịch kiểm tra (ví dụ: mỗi 24h check issue label 'bug'), nếu có thì dùng `/goal` fix tới khi local test pass rồi push branch. Ghi stopping condition từ contribution guideline vào loop (ví dụ: đóng issue/PR về translation vì guideline không nhận translation).
- [ ] **Bước 7 — Chạy run song song trong worktree riêng** để isolate thay đổi (`claude --worktree perf` hoặc `-w`, checkout ở `.claude/worktrees/perf/` trên branch `worktree-perf`; hoặc frontmatter `isolation: worktree` trong `.claude/agents/<name>.md` cho từng sub-agent — lưu ý temporary worktree chỉ tự xóa khi sub-agent không tạo change nào); theo dõi sát task chạm auth, security, finance hoặc quyền truy cập hệ thống — giao task, không giao judgment.
- [ ] **Bước 8 — Phát hiện loop quay tại chỗ:** cùng một command thử lần thứ ba mà kết quả không đổi so với lần thứ hai → dừng loop, xem lại goal hoặc constraint thay vì để nó chạy tiếp.
- [ ] **Bước 9 — Nhớ vòng đời loop:** recurring loop hết hạn sau 7 ngày (không phải 3 ngày); loop dừng khi bắt đầu conversation mới — resume bằng `--resume`/`--continue` để mang lại task còn trong cửa sổ 7 ngày; cần sống lâu hơn session thì dùng `/schedule` trên cloud.
- [ ] **Bước 10 — Trước khi loop hóa: kiểm tra "done" đã rõ chưa.** Nếu không diễn đạt được end-state bằng tiêu chí đo được, hoặc task cần human taste / subjective design / creative exploration mở — thì chưa dùng loop; dùng turn-based manual loop có con người điều khiển từng turn.
- [ ] **Bước 11 — Dùng bảng "loop it / hold the reins" (hình trong bài gốc) trước khi giao loop:** loop ngay — greenfield có spec rõ, module fence kỹ có test, triage/label hygiene, dependency bump/codemod, migration cơ học, perf có số, việc đã chạy tay mỗi sáng; giữ lại cho người — goal mơ hồ, quyết định kiến trúc cần judgment sâu, thiết kế schema/data model, brownfield chưa map xong, "done" là taste, việc chạm real user không có rollback, lần chạy đầu tiên của thứ mới. Nguyên tắc back pressure: chỉ cấp autonomy đúng mức mình verify rẻ được.
- [ ] **Bước 12 — Đặt cadence theo tốc độ thay đổi thực tế và nhớ giới hạn của từng primitive:** interval `/loop` tối thiểu 1 phút, đơn vị s/m/h/d (giây làm tròn lên), có thể đặt trước hoặc sau prompt; đừng chạy loop 1 phút cho repo chỉ có 1 PR/ngày. `/schedule` cadence tối thiểu 1 giờ, đang research preview, cần đăng nhập Claude subscription và có giới hạn run/ngày theo tài khoản.

## 4. Giới hạn

- Bài viết gắn chặt với Claude Code (primitive `/goal`, `/loop`, `/schedule`, auto mode, dynamic workflows) và Codex; người dùng harness khác không có primitive tương đương phải tự dựng bash loop hoặc dùng cron/scheduler — bài có nhắc Ralph loop và bash loop nhưng không hướng dẫn chi tiết cách dựng.
- Một số tính năng nhắc trong bài là research preview tại thời điểm viết (auto mode, dynamic workflows, `/schedule` trên cloud) — có thể đã đổi tên, đổi hành vi hoặc không còn tồn tại; cần kiểm tra doc hiện tại của Claude Code trước khi áp dụng.
- `/schedule` và routine chạy trên cloud đồng nghĩa công việc chạy ngoài máy local — bài không bàn về rủi ro bảo mật/secret khi routine cloud truy cập repo và chạy tự động.
- Ví dụ "80–90 PR mỗi ngày" và "hơn 80.000 star" gắn với repo Agent Skills của chính tác giả — quy mô đó không đại diện cho repo thông thường; loop triage PR có thể là overkill với repo chỉ có vài PR mỗi tuần.
- Bài không đưa số liệu đo lường hiệu quả của loop (tỷ lệ goal đạt được, chi phí token, thời gian tiết kiệm) — các ví dụ là anecdote vận hành, không phải đánh giá có kiểm soát.
- Evaluator của `/goal` chỉ kiểm tra hard rule trong transcript, không đánh giá chất lượng — nếu chỉ dựa vào `/goal` mà không có checker độc lập thì vẫn có nguy cơ "đạt goal" nhưng chất lượng kém; bài có nêu điểm này nhưng không đưa giải pháp ngoài maker/checker tách biệt.
- Chồng chéo với "Loop Engineering" (07/06/2026, chưa chắt lọc trong đợt này): bài này là phần thực hành với primitive cụ thể, bài tháng 6 là khung tổng quát 5 building block — nên đọc kèm nếu muốn đủ bức tranh.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/practical-loop-engineering/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-08-14
- Bài gốc ban đầu đăng trên Substack của tác giả.
- Nguồn trích dẫn trong bài: Claude Code team — write-up về 4 loại loop (turn-based, goal-based, time-based, proactive); Ralph loop của Geoff Huntley; doc Claude Code về `/goal`, `/loop`, `/schedule`, auto mode, dynamic workflows.
- Số liệu trong bài: repo Agent Skills hơn 80.000 star, tới 80–90 PR/ngày cần review (tại thời điểm bài viết).
