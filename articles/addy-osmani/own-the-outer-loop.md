---
title: "Own the Outer Loop"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/own-the-outer-loop/"
date_read: 2026-11-16
topic: phan-doan-con-nguoi
source: addy-osmani
type: principle
applies_to: [solo, team]
tool: []
status: distilled
---

# Own the Outer Loop

## 1. Tóm tắt

Bản viết lại của keynote bế mạc AI Engineer World's Fair 2026. Tác giả lập luận rằng khi agent đã chạy được inner loop (investigate – implement – verify – repeat) và factory đã chạy ở quy mô lớn, công việc của engineer dịch chuyển lên outer loop: sở hữu accountability cho hệ thống. Ba khái niệm trung tâm là Quality (các check lắp trước khi thả hệ thống), Verdict (quyết định cuối cùng trước khi công việc đi vào hệ thống phụ thuộc) và Answerability (đảm bảo rằng khi bị hỏi, bạn giải thích được vì sao).

## 2. Ý chính

**Ba khái niệm: Quality – Verdict – Answerability.** Quality là mọi check lắp đặt trước khi thả hệ thống chạy; các check tạo ra evidence, và từ evidence mà suy ra Verdict. Verdict là quyết định production cuối cùng: ship, block, redirect, thu hẹp response, thêm guardrail, hay reject hoàn toàn — "The model may write the line, but the Verdict is mine." Answerability là cam kết rằng nếu ai đó hỏi, bạn giải thích được vì sao. Ba khái niệm này là khung để trả lời câu hỏi ai chịu trách nhiệm cho hệ thống agent. Slide mở đầu của keynote tóm gọn luận điểm: "The engineer of the future will choose what is worth doing, then own the evidence, understanding and verdict for work increasingly automated by agents." (Kỹ sư tương lai sẽ chọn việc gì đáng làm, rồi sở hữu evidence, understanding và verdict cho công việc ngày càng được agent tự động hóa.)

**Agent, loop, factory — và ranh giới là evidence.** Tác giả định nghĩa: agent là model cộng với harness (file, tool, memory, skill, sandbox, permission, observability, recovery); loop là investigate – implement – verify – repeat; factory là nhiều loop chạy cùng lúc ở quy mô lớn. Ở trung tâm factory là ranh giới cẩn thận giữa bên trong và bên ngoài hệ thống: bên trong, agent thu thập input (intent của product team, kiến thức về work đã ship, incident gần đây, feedback user), investigate task, implement plan, verify kết quả; rồi evidence vượt qua ranh giới, con người sở hữu hệ thống phụ thuộc xem evidence và quyết định có tiếp tục không. Tác giả nhấn mạnh: trước đây agent làm inner loop của execution loop, giờ agent chạy cả inner loop — engineer sở hữu outer loop.

**Sơ đồ Harness Engineering (hình trong bài gốc).** Công thức: agent = model + harness; harness gồm prompts, tools, state, constraints, feedback loops. Model ở trung tâm — "reasons / decides", được mô tả là "one chip on the board" (chỉ một con chip trên bo mạch). Các khối quanh model: CONTEXT (rules, memory), CONTROL (plans, routing), OBSERVE (tests, logs), ACTION (tools, MCPs), PERSIST (files, git), HOOKS (block, retry). Hai vòng học từ thất bại: FAILURE (agent slipped) quay lại CONTEXT, và HOOKS dẫn tới RATCHET (new rule — luật mới được siết vào).

![Sơ đồ harness engineering: agent là model cộng với harness](assets/own-the-outer-loop/02-harness-car.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Sơ đồ Loop Engineering (hình trong bài gốc).** Công thức: loop = goal + cadence + isolated work + verification + state. Ở trung tâm là RECURSIVE GOAL (iterate until done — lặp cho tới khi xong). Các khối quanh vòng: AUTOMATE (cadence finds work), ACT (agents in worktrees), LEARNING (tomorrow reads today — ngày mai đọc lại hôm nay), VERIFY (maker != checker — người làm khác người kiểm), ISOLATION (parallel, no chaos), DECIDE (ship, block, queue), VERDICT (owns outer loop), STATE (memory lives outside — memory nằm ngoài loop). Câu kết của slide: "Loops change the work. They do not delete the engineer." (Loop thay đổi công việc, chứ không xóa bỏ engineer.)

![Sơ đồ loop engineering: goal, cadence, isolation, verification và state](assets/own-the-outer-loop/03-loop-cycle.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Sơ đồ Agentic Software Factory (hình trong bài gốc).** Input bên trái — product intent, incidents, user feedback — được gom dưới nhãn "stuff worth doing" (những thứ đáng làm), đi vào agent inner loop gồm guide/context, generate, verify/solve (sandbox, traces, tests). Từ đó sinh ra evidence gồm tests, diff summary, risk notes; evidence đi xuống human verdict (ship / block / redirect), rồi lên prod → users → monitor, và monitor phản hồi ngược (đường đứt nét) về inner loop. Hộp đỏ "lights off fails here" (tắt đèn là thất bại ở đây) cũng trỏ về human verdict. Câu kết của slide: "The win is not removing people from the loop. The win is moving human judgment to the highest leverage checkpoint." (Cái được không phải là loại con người khỏi loop, mà là đưa judgment của con người lên checkpoint có leverage cao nhất.)

![Sơ đồ agentic software factory: evidence qua human verdict rồi tới prod](assets/own-the-outer-loop/04-factory.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Sơ đồ The Loop Boundary Is Evidence (hình trong bài gốc).** Inner loop của agent là capability — "do work, return evidence": INVESTIGATE (inspect, search, plan) → IMPLEMENT (change, refactor, generate) → TEST (run checks, compare results) → REPORT (summarize what changed). Ranh giới ở giữa là EVIDENCE: diff · tests, logs · why. Outer loop của engineer là agency — "decide what earns production trust": DECIDE (is this worth doing?) → VERIFY (is the evidence enough?) → APPROVE (ship, block, or redirect) → OWN (carry the consequence). Vòng phản hồi đứt nét dưới cùng: "constraints and learning feed the next run". Câu kết của slide: "The inner loop is capability. The outer loop is accountability. Investigate · implement · test · report crosses into decide · verify · approve · own."

![Sơ đồ ranh giới loop là evidence: inner loop và outer loop](assets/own-the-outer-loop/05-loop-boundary-evidence.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Bên trong là capability, bên ngoài là agency.** Bên trong hệ thống chỉ có một thứ agent làm: capability — investigate task, implement plan, test kết quả, report lại. Bên ngoài hệ thống cũng chỉ có một thứ: agency — quyền quyết định, verify, approve và sở hữu. Điều kiện thoát của inner loop: một independent check (không phải lời tự khẳng định của model) quyết định công việc đã xong.

![Slide: agent chạy inner loop, engineer sở hữu outer loop](assets/own-the-outer-loop/06-inner-outer-loop.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Code AI không còn là chuyện nhỏ — số liệu.** Sonar's 2026 State of Code report: 42% code được commit là do AI tạo ra hoặc được AI hỗ trợ đáng kể, và tỷ lệ này được kỳ vọng tiếp tục tăng chứ không chững lại. Nghĩa là tạo ra code ngày càng rẻ; tài nguyên khan hiếm chuyển sang review, validation, understanding và maintenance. Nghiên cứu AI accountability tháng 6/2026 của GitLab: review và validation là bottleneck hiện tại khi dùng AI, và đáng lo hơn là governance thường diễn ra sau khi code đã được tạo — sau khi rủi ro đã được chấp nhận và quyền sở hữu đã mất kiểm soát.

**Biểu đồ AI code share (hình trong bài gốc, nguồn: Sonar State of Code Developer Survey report 2026).** Đường tăng dần theo năm: 2023 — 6%, 2024 — 19%, hiện tại (now) — 42%, 2026 ước tính — 55%, 2027 ước tính — 65%. Hộp chú thích: "42% of committed code is already AI-generated or significantly assisted". Câu kết của slide: "The factory is no longer experimental. It is entering the commit history." (Factory không còn là thử nghiệm nữa. Nó đã đi vào commit history.)

![Biểu đồ tỷ lệ code do AI tạo ra qua các năm (Sonar 2026)](assets/own-the-outer-loop/07-ai-code-share.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Biểu đồ Reviewers are already overloaded (hình trong bài gốc, nguồn: Sonar State of Code Developer Survey report 2026).** Ba thanh số liệu: 96% không hoàn toàn tin code do AI tạo ra (Do not fully trust AI-generated code); 48% luôn verify code AI trước khi commit (Always verify AI code before committing); 38% nói review code AI tốn thời gian hơn review code người viết (Say reviewing AI code takes longer than human code). Hộp chú thích: "2x trust gap: skepticism is high, but verification is not keeping up" (khoảng cách trust gấp đôi: hoài nghi thì cao, nhưng verification không theo kịp). Câu kết của slide: "The risk is not that engineers distrust AI. It is that they distrust it and still ship faster than they verify." (Rủi ro không phải là engineer không tin AI, mà là họ không tin nó nhưng vẫn ship nhanh hơn tốc độ verify.)

![Biểu đồ reviewers đã quá tải (Sonar 2026)](assets/own-the-outer-loop/08-reviewers-overloaded.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Biểu đồ Generation moved faster than control (hình trong bài gốc, nguồn: GitLab AI accountability research, June 2026).** Năm thanh số liệu: 85% cho rằng review/validation giờ là bottleneck; 84% cho rằng governance sau khi code đã được tạo ra là thách thức; 82% cho rằng code AI có nguy cơ tạo technical debt mới; 80% áp dụng AI nhanh hơn policy; 43% không thể phân biệt đáng tin cậy code AI với code người viết. Hộp chú thích: 92% báo cáo gặp một thách thức governance nào đó với code do AI tạo ra. Câu kết của slide: "This is the argument for the HumanVerdict: provenance, intent, and ownership need a first-class interface." (Đây chính là lý do cho HumanVerdict: provenance, intent và ownership cần một interface hạng nhất.)

![Biểu đồ generation đi nhanh hơn control (GitLab 6/2026)](assets/own-the-outer-loop/09-governance-gap.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Back pressure và 4 loop con người vẫn ở lại.** Tác giả phân biệt process với quality: quality chính là back pressure theo nghĩa đen — không cấp cho agent nhiều autonomy tới mức tối đa nó có thể dùng, mà chỉ vừa đủ để ta còn chặn được, điều tiết được, kiểm tra được và giữ được tính người. Các tín hiệu kỹ thuật thông thường (type check, test, hook, sandbox limit, audit log, monitor) chính là back pressure giữ hệ thống trung thực. Tin tưởng hệ thống không có nghĩa là không cần human in the loop — mà là con người không cần ở inner loop, mà ở 4 loop khác: constraints loop (đặt input, kiến trúc, instruction, invariant nào?), sampling loop (sample và review bao nhiêu output?), audit loop (giữ evidence nào và làm sao để audit log hiệu quả?), ownership loop (sở hữu phần nào của production boundary?).

**Agent ship nhiều hơn bạn review được.** Đây là hệ quả trực tiếp: agent có thể ship nhiều hơn khả năng review của con người, và tài nguyên khan hiếm là judgment của con người, được cung cấp thông tin bởi các quality signal như log hay test. Báo cáo tháng 6/2026 về AI cho thấy agentic delegation ở tầm giờ (hour-scale time horizon) về cơ bản đã tới nơi trong môi trường thử nghiệm; vì vậy ranh giới ownership phải được thiết lập ngay khi hệ thống bắt đầu ship nhiều hơn khả năng review. Slide "The agent can ship more than you can review" đặt tiếp câu hỏi: "So what are you still for?" (Vậy bạn còn để làm gì?)

![Slide: agent có thể ship nhiều hơn khả năng review của bạn](assets/own-the-outer-loop/10-agent-can-ship.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Biểu đồ Delegation depth is now real (hình trong bài gốc, nguồn: OpenAI Economic Research, June 25 2026).** Tỷ lệ task ở mức human-equivalent mà agent hoàn thành: task >30 phút — 80,6%; task >1 giờ — 70,2%; task >8 giờ — 25,6%. Hộp chú thích: >60 giờ agent turns mỗi ngày đối với nhóm p99 internal daily active users tính tới tháng 6/2026. Câu kết của slide: "When tasks become hours long and parallel, the scarce resource is no longer generation. It is answerable delegation." (Khi task dài hàng giờ và chạy song song, tài nguyên khan hiếm không còn là generation nữa, mà là answerable delegation.)

![Biểu đồ delegation depth: tỷ lệ task agent hoàn thành ở mức human-equivalent](assets/own-the-outer-loop/11-delegation-depth.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Ba chi phí ẩn của delegation.** (1) Cognitive surrender — chấp nhận mù quáng thứ AI đưa ra: định nghĩa trong slide là "When you blindly accept what AI gives you and stop critical thinking" (khi bạn chấp nhận mù quáng thứ AI đưa ra và ngừng tư duy phản biện). Khi AI sai, 73% số người vẫn chấp nhận đáp án sai và còn tự tin hơn cả khi không có AI (nghiên cứu Wharton của Shaw và Nave, 1.372 người — xem chi tiết ở bài "Cognitive Surrender" và "Earning taste and judgment").

![Slide: cognitive surrender — chấp nhận mù quáng thứ AI đưa ra](assets/own-the-outer-loop/12-cognitive-surrender.jpg)
*Hình gốc từ bài viết của Addy Osmani.* (2) Cognitive debt — xói mòn hiểu biết và trí nhớ về cách giải quyết vấn đề ("The erosion of your understanding and memory around how to solve problems"): agent càng lên kế hoạch dài hơi, khoảng cách giữa code agent tạo ra và hiểu biết của bạn càng lớn, chi phí leo lại learning curve tăng gần như theo hàm mũ; thử nghiệm đối chứng ngẫu nhiên của Anthropic (52 engineer): nhóm học qua code do AI tạo ra đạt 50% trong bài quiz comprehension so với 67% của nhóm không dùng AI — thấp hơn 17 điểm phần trăm.

![Slide: cognitive debt — xói mòn hiểu biết và trí nhớ](assets/own-the-outer-loop/13-cognitive-debt.jpg)
*Hình gốc từ bài viết của Addy Osmani.* (3) Orchestration tax — định nghĩa trong slide là "The diminishing returns and cognitive drain experienced when managing parallel AI agents at once" (lợi nhuận giảm dần và sự hao mòn nhận thức khi quản lý nhiều AI agent song song): spin up nhiều agent thì dễ, nhưng cognitive bandwidth của bạn không song song hóa được: lái agent tránh hành vi tệ, sàng lọc output, ưu tiên việc quan trọng, verify constraint và giả định nguy hiểm nhất — tất cả đều tốn công và không tự động hóa được. Brownfield đặc biệt nguy hiểm ở đây, vì hành vi hệ thống cần audit không nằm trong code mà nằm trong "vết sẹo" (scars) của hệ thống.

![Slide: orchestration tax — chi phí quản lý nhiều agent song song](assets/own-the-outer-loop/14-orchestration-tax.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Alpha, decay, taste — ba pattern định hình sự nghiệp.** Alpha là nước đi có giá trị cao nhất của người dẫn đầu; decay là pattern đã thành hình mà mọi người học qua lặp lại (plateau); taste là khả năng cảm nhận sớm nhất sự dẫn đầu của alpha hay sự thay đổi của decay — phán đoán về điều sắp tới trước khi có evidence. Tác giả dẫn ý của Paul Graham (khi ai cũng làm được mọi thứ, chọn làm cái gì mới quan trọng) và định nghĩa operational của Mitchell Hashimoto: taste là đưa ra phán đoán định tính chất lượng cao ở nơi chưa có metric khách quan. Từ giờ taste dẫn dắt mọi thứ: alpha dịch chuyển là taste thay đổi, decay phai đi vì ta bắt đầu taste khác đi. Bước tiếp theo là operationalize taste: đặt tên cho nó để đưa từ limbic sang conscious, luyện qua critique và ví dụ, làm rõ rationale của nó. Và nước đi mang lại lợi thế cạnh tranh bền nhất là liên tục dời "edge" lên cao hơn: từ chỉ làm task, sang dạy nó, hệ thống hóa nó, quyết định khi nào nên làm nó, và sở hữu kết quả.

**Định nghĩa alpha/decay/taste trong các slide (hình trong bài gốc).** "Alpha is the gap. Alpha: what makes you meaningfully better than what current models can do. Decay: how fast the models catch up." (Alpha là khoảng cách: điều khiến bạn tốt hơn một cách có ý nghĩa so với model hiện tại; decay là tốc độ model bắt kịp.)

![Slide: định nghĩa alpha và decay](assets/own-the-outer-loop/15-alpha-decay.png)
*Hình gốc từ bài viết của Addy Osmani.* "Taste is the judgment before the metric exists. Hard to create. Easy to copy. Valuable because it decides what everyone copies next." (Taste là phán đoán trước khi metric tồn tại; khó tạo, dễ sao chép; có giá trị vì nó quyết định thứ mà mọi người sẽ sao chép tiếp theo.)

![Slide: định nghĩa taste — phán đoán trước khi metric tồn tại](assets/own-the-outer-loop/16-taste-judgment.png)
*Hình gốc từ bài viết của Addy Osmani.* Slide kiểm tra "Is it a capability? Then it decays" liệt kê những gì đã mất: Speed — gone, 600 dòng code trong lúc bạn đi lấy cà phê; Recall — gone, giờ chỉ là context window; Verification — đang được tự động hóa, và con người từng là mắt xích yếu nhất. Còn lại: Taste — alpha, reset mỗi release, sẽ mất lâu hơn để decay; Judgment — một độ dốc (slope) chứ không phải một bức tường (wall).

![Slide: capability nào cũng decay — chỉ còn taste và judgment](assets/own-the-outer-loop/17-capability-decays.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Chỉ con người mới thừa hưởng hậu quả.** "Only people can choose. Only people inherit consequence. Agents can be asked to choose, route, merge, and escalate safely inside a policy, but they cannot inherit the consequences." Mọi codebase có lẽ nên đi kèm một dạng **accountability contract** nêu rõ: checklist đã được hiểu khi change được accept, evidence đã đi vào quyết định, ai accountable cho change đó, và trạng thái hệ thống sau khi change bị block — cùng với attention và taste của bạn, evidence/verdict/ownership của bạn, alpha/decay/taste của bạn. Slide cùng ý viết gọn hơn: "The agent can choose. Only people inherit consequences." với câu kết: "Automation executes inside policy. Accountability owns the blast radius." (Automation thực thi trong policy; accountability sở hữu blast radius.)

![Slide: agent có thể chọn, chỉ con người thừa hưởng hậu quả](assets/own-the-outer-loop/23-consequences.jpg)
*Hình gốc từ bài viết của Addy Osmani.* Slide trước đó đặt lại câu hỏi: "Stop asking what AI can't do. Ask what only a human can be answerable for." (Ngừng hỏi AI không làm được gì. Hãy hỏi chỉ con người mới có thể answerable cho điều gì.)

![Slide: đừng hỏi AI không làm được gì, hãy hỏi chỉ con người mới answerable cho điều gì](assets/own-the-outer-loop/18-answerable-for.jpg)
*Hình gốc từ bài viết của Addy Osmani.* Slide về developer vs engineer thêm: "Everyone is a developer now. That doesn't make them an engineer. What should engineers avoid to stay effective and accountable?" (Ai cũng là developer rồi, nhưng điều đó không khiến họ thành engineer. Engineer nên tránh điều gì để vẫn hiệu quả và accountable?)

![Slide: ai cũng là developer, nhưng chưa chắc là engineer](assets/own-the-outer-loop/19-developer-vs-engineer.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Accountability mở rộng factory.** Con người giữ "edge" của hệ thống theo cả hai hướng: chọn việc gì đáng làm, định nghĩa constraint, quyết định evidence có đủ để tiếp tục không, và chăm sóc kết quả. "Accountability will scale the factory" — không có accountability thì không có luật lệ, không có trade-off, không có rủi ro, không có safety net; nếu không ai sở hữu hậu quả của một quyết định thì agency cao chỉ mang lại hỗn loạn. Slide cùng ý viết: "Accountability is not what remains after agents get good. It is what lets the rest scale." (Accountability không phải thứ còn lại sau khi agent đã giỏi; nó là thứ giúp phần còn lại scale được.)

![Slide: accountability là thứ giúp phần còn lại scale được](assets/own-the-outer-loop/21-accountability-scales.jpg)
*Hình gốc từ bài viết của Addy Osmani.* Tác giả kết bằng hình ảnh: half-life của một edge chỉ là một release, nhưng half-life của một signature (tên bạn gắn trên công việc, tới mức bạn cảm thấy có thể đứng sau thứ đã ship) là cả sự nghiệp. Skill cho bạn leverage; accountability biến leverage thành trust.

**Biểu đồ half-life (hình trong bài gốc).** Trục dọc là durability, trục ngang là model releases. Đường accountability nằm ngang, không suy giảm theo thời gian. Ba đường còn lại đều decay: speed (đỏ) decay nhanh nhất, rồi verification (xanh dương), rồi taste (tím) — taste bền nhất trong ba thứ nhưng vẫn decay. Tiêu đề slide: "The half life of an edge is a release. The half life of a signature is a career."

![Biểu đồ half-life: edge decay theo release, signature bền cả sự nghiệp](assets/own-the-outer-loop/22-half-life-signature.png)
*Hình gốc từ bài viết của Addy Osmani.*

**Vai trò tương lai rebundle quanh ownership (hình trong bài gốc).** "Roles are unbundling from craft and rebundling around ownership. Prototype. Build. Sweep. Grow. Maintain. The title matters less than the part of the system you can own." (Các vai trò đang tách khỏi craft và tái gộp quanh ownership: prototype, build, sweep, grow, maintain. Chức danh ít quan trọng hơn phần nào của hệ thống mà bạn có thể own.)

![Slide: vai trò tái gộp quanh ownership — prototype, build, sweep, grow, maintain](assets/own-the-outer-loop/20-future-careers.png)
*Hình gốc từ bài viết của Addy Osmani.*

**High agency và agency ladder.** Trong workflow agentic điển hình, **high agency là nghệ thuật biết khi nào delegate, khi nào inspect, khi nào stop, và khi nào own kết quả của một process**. Ladder of agency chạy từ thấp lên cao: flag một potential problem, investigate nó, execute để xử lý nó, diagnose nó, propose solution, recommend fix, và resolve issue. Một rung cao trên ladder là discernment: tìm ra vấn đề, thấy nó không đáng fix, và bỏ qua — "found it, it's not worth fixing, moving on".

**Sơ đồ The Agency Ladder (hình trong bài gốc) — kim tự tháp 7 rung, từ LEAST AGENCY lên MOST AGENCY, mỗi rung kèm câu nói điển hình của agent.** 1 — FLAG: "There's a problem." (rồi bỏ đi, để lại cho người khác). 2 — EXECUTE: "Hand me the fix — I'll ship it." 3 — DIAGNOSE: "Here's the problem, and the cause." 4 — PROPOSE: "...and a few ways to fix it." 5 — RECOMMEND: "...and here's the one I'd pick." (ghi chú: "live here from day one" — hãy sống ở rung này ngay từ ngày đầu). 6 — RESOLVE: "Found it. Fixed it. Looping you in." (ghi chú: "earn your way up to here" — phải xứng đáng mới lên được đây). 7 — DISCERN (đỉnh kim tự tháp, hiếm): "Found it — not worth fixing. Moving on." (ghi chú: "the rare apex — knowing what NOT to do" — đỉnh hiếm: biết điều gì KHÔNG nên làm).

![Sơ đồ agency ladder: 7 rung từ flag tới discern](assets/own-the-outer-loop/24-agency-ladder.jpg)
*Hình gốc từ bài viết của Addy Osmani.*

**Twelve pillars và brownfield là frontier.** Brownfield là frontier cho factory muốn scale: mọi innovation nhỏ có thể chưa cảm thấy nhiều, nhưng production environment là rất nhiều. Khi build hệ thống hoàn toàn mới, dễ plan và implement đủ back pressure mechanism hơn vì bạn có full control; khi thêm intelligent agent vào legacy system thì khác hẳn. Legacy system bao gồm toàn bộ production behavior, kỳ vọng tương lai của customer, migration history, release và budget cycle, unspoken assumption, edge case, data weirdness, runbook procedural, và mọi vết sẹo (scar) tích lũy mà không ai chăm sóc hệ thống. Làm steward của brownfield đòi hỏi durable engineering: biến implicit knowledge thành explicit constraint, giữ nó coherent qua các team và thế hệ, formalize knowledge đó thành test procedure và functional specification, gắn knowledge đó với objective evidence — đồng thời ratchet failure thành nhiều learning hơn; vì nếu hệ thống không nhận được sự chăm sóc nó luôn nhận, mọi thứ sẽ sụp đổ.

**New work is real work — kết luận.** Công việc sẽ thú vị hơn khi bạn scale: vì khi mọi thứ khác đã được build, người ta sẽ muốn build thứ mới — dùng alpha và taste đã phát triển qua craft để design loop mới graft lên software factory, hoặc build greenfield system dùng toàn bộ knowledge của factory trong một effort elegant, well-meaning, principled; design và implement form of evidence mới đủ tầm verification cho system mới; chăm sóc brownfield system giờ phức tạp tới mức cần dedicated attention; design và quản lý back-pressure mechanism mới; design agent mới; và build agency. Và khi làm vậy, họ sẽ thấy tất cả đều là real work — đó là điều tốt. Automation tạo ra bottleneck: bottleneck trong production đáng để own, vì automation cho control ở industrial scale — nhưng cũng có bottleneck mới phát sinh từ industrial scale. **Bottleneck dịch chuyển từ "can we build this?" sang "should this exist, can we answer for it?"** Tác giả đề xuất một operating model thực tế để scale agentic engineering: có inner loop và outer loop; inner loop là nơi work được làm; loop được design càng independent càng tốt; **đặt mọi quality assurance và verification bên trong loop; một khi đã design và validate chính loop đó, việc còn lại duy nhất là grant autonomy bằng cách đặt back-pressure mechanism kiểm soát tốc độ chạy loop và scope hoạt động của nó, và đặt con người vào đúng quyết định của họ**. Đừng treat understanding như hand-off hay release gate, mà như point of decision nơi con người được primed để đưa insight của mình; và với mọi artifact tồn tại và được feed back vào production, vào team và engineer mới, hãy để lại artifact tốt hơn. **"Build the factory; keep the lights on; make work legible, verifiable, owned."** Agent có thể viết code, nhưng trước khi nó tới tay user, ai đó phải giải thích vì sao nó nên tồn tại, vì sao nó đủ an toàn để thành một phần của production, và họ sẽ làm gì khi nó sai. Đó là agentic engineering ở outer loop — đó là công việc bây giờ.

**Sơ đồ New Work Is Real Work (hình trong bài gốc).** Tầng dưới là automated task layer: typing · boilerplate · first drafts · routine fixes · repeated checks — "fewer keystrokes, more surface area" (ít phím bấm hơn, nhưng surface area lớn hơn). Từ đó mũi tên đi lên ENGINEERING MOVES UP A LEVEL (own the loops, evidence, systems, and consequences), dẫn tới ba khối việc mới: LOOP DESIGN (what runs, when, and why), EVIDENCE DESIGN (what proves it worked), BROWNFIELD CARE (keep real systems healthy). Dòng chữ đỏ dưới cùng: "NOT LESS ENGINEERING" (không phải ít engineering hơn). Và bottleneck mới được liệt kê: coordination · verification · maintenance · product judgment · incident learning. Câu mở của slide: "The job is not to protect the old loop. It is to own the new one." (Công việc không phải là bảo vệ loop cũ, mà là sở hữu loop mới.)

![Sơ đồ new work is real work: loop design, evidence design, brownfield care](assets/own-the-outer-loop/25-new-work-real-work.png)
*Hình gốc từ bài viết của Addy Osmani.*

Nhận xét thêm: bài này trùng lặp đáng kể với "Software Factories, Light and Dark" (cùng các khái niệm loop/harness/factory, back pressure, inner/outer loop) — khác biệt chính là bài này đi sâu vào accountability và 3 chi phí ẩn, trong khi bài kia đi sâu vào dark/light factory và tiêu chí cho loop tự động. Nhận xét thêm: một số số liệu trong bài (ví dụ 42% của Sonar) được tác giả trích từ báo cáo của bên thứ ba mà bài viết không đính kèm phương pháp đo chi tiết trong bản text đã đọc.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Vẽ ranh giới evidence của team:** liệt kê evidence nào phải vượt qua ranh giới trước khi ship (diff, test, log, lời giải thích ngắn nối chúng lại) và ai là người sở hữu Verdict cho từng loại thay đổi.
- [ ] **Bước 2 — Định nghĩa Verdict rõ ràng cho từng thay đổi:** ship, block, redirect, thu hẹp response, thêm guardrail, hay reject — và ghi lại Verdict cùng lý do để sau này answerable.
- [ ] **Bước 3 — Đặt con người vào đúng 4 loop:** constraints (input, kiến trúc, invariant), sampling (review bao nhiêu output), audit (giữ evidence nào, audit log hiệu quả ra sao), ownership (sở hữu phần nào của production boundary) — và rút con người khỏi inner loop.
- [ ] **Bước 4 — Đo khoảng cách trust-verification:** nếu team vẫn bày tỏ distrust với AI code nhưng chưa đưa distrust đó vào quy trình verification, bổ sung check cho tới khi mức verification khớp với mức nghi ngờ.
- [ ] **Bước 5 — Chống 3 chi phí ẩn:** time-box nỗ lực giải quyết các step không actionable; dùng worktree, scope và evidence để giảm coupling giữa plan ban đầu và work phát sinh; đặt mọi thay đổi trong software thành opt-in permission; ưu tiên attention trong quyết định kiến trúc.
- [ ] **Bước 6 — Operationalize taste của team:** đặt tên cho taste đang theo đuổi, luyện qua critique và ví dụ cụ thể, viết rõ rationale — để taste thành thứ có thể thảo luận và truyền lại, không chỉ là cảm giác.
- [ ] **Bước 7 — Dời edge lên cao:** với mỗi task lặp lại, hỏi xem team đã tiến từ "làm task" lên "dạy task, hệ thống hóa task, quyết định khi nào làm task, sở hữu kết quả" tới đâu.
- [ ] **Bước 8 — Viết accountability contract cho mỗi change:** ghi rõ checklist đã hiểu khi accept change, evidence đã dùng cho quyết định, ai accountable cho change, và trạng thái hệ thống nếu change bị block — vì chỉ con người mới thừa hưởng hậu quả, agent thì không.
- [ ] **Bước 9 — Luyện agency ladder:** với mỗi vấn đề agent flag, đi hết ladder — flag → investigate → execute → diagnose → propose → recommend → resolve — và coi discernment (tìm ra vấn đề nhưng quyết định không đáng fix, bỏ qua) là một rung cao, không phải thất bại.
- [ ] **Bước 10 — Chăm sóc brownfield như steward:** biến implicit knowledge (unspoken assumption, edge case, data weirdness, runbook, "vết sẹo" của hệ thống) thành explicit constraint, formalize thành test procedure và functional spec gắn với objective evidence; mỗi failure phải ratchet thành learning.
- [ ] **Bước 11 — Để lại artifact tốt hơn:** với mọi artifact được feed back vào production/team mới, đảm bảo nó legible, verifiable và owned — và trước khi ship, ai đó phải giải thích được vì sao nó nên tồn tại, vì sao đủ an toàn, và sẽ làm gì khi nó sai.

## 4. Giới hạn

- Bài viết là bản viết lại của một keynote, nên nhiều ý được trình bày qua slide/hình ảnh; toàn bộ 25 hình trong bài gốc đã được đọc trực tiếp (tải về và đọc từng hình, 2026-11-16) và chi tiết trong hình đã được bổ sung vào mục 2 (sơ đồ harness/loop/factory/loop boundary, các biểu đồ AI code share, reviewers overloaded, governance gap, delegation depth, agency ladder, half-life, new work).
- Các số liệu (Sonar 42%, GitLab 6/2026, Anthropic 50% vs 67%) là trích dẫn từ báo cáo bên thứ ba; bài viết không trình bày phương pháp đo trong phần text đã đọc, nên dùng làm tham chiếu chứ không phải số liệu đã tự kiểm chứng.
- Bài viết trùng lặp nhiều với "Software Factories, Light and Dark" (cùng tác giả, cùng series) — đọc cả hai sẽ thấy lặp lại các khái niệm loop/harness/factory và back pressure.
- Khung Quality–Verdict–Answerability mang tính nguyên tắc; bài viết không đưa ra template hay checklist cụ thể để một team triển khai Verdict log hay audit loop.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/own-the-outer-loop/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-07-15
- Bài viết là bản viết lại của keynote bế mạc AI Engineer World's Fair 2026 của tác giả.
- Số liệu trích trong bài: Sonar's 2026 State of Code report (42% code commit do AI tạo/hỗ trợ); GitLab June 2026 AI accountability research; thử nghiệm đối chứng ngẫu nhiên của Anthropic (50% vs 67% comprehension quiz, 52 engineer); OpenAI Economic Research, June 25 2026 (delegation depth: 80,6% / 70,2% / 25,6%); nghiên cứu Wharton (73% chấp nhận đáp án sai, 1.372 người).
- Chi tiết trong 25 hình của bài gốc đã được đọc trực tiếp từ file ảnh tải về từ addyosmani.com (2026-11-16), xem thư mục `img-check/own-the-outer-loop/`.
