---
title: "My LLM coding workflow going into 2026"
author: Addy Osmani
source_url: "https://addyo.substack.com/p/my-llm-coding-workflow-going-into"
date_read: 2026-11-16
topic: phan-doan-con-nguoi
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [claude-code, codex, gemini-cli]
status: distilled
---

# My LLM coding workflow going into 2026

## 1. Tóm tắt

Bài viết tổng hợp workflow code cùng LLM mà tác giả đúc kết sau hơn một năm làm project: coi LLM như một pair programmer mạnh nhưng cần chỉ dẫn, context và giám sát chặt — không phải một coder tự chủ đáng tin. Workflow gồm: lập kế hoạch và viết spec trước khi code; chia nhỏ công việc; nạp context đầy đủ; chọn model/tool theo từng việc; test và review kỹ (code do AI viết cần soi kỹ hơn, không phải ít hơn); commit nhỏ thường xuyên; tune hành vi AI bằng rules file; dựa vào CI/CD và linter làm vòng kiểm soát tự động; coi mỗi session là cơ hội học. Luận điểm xuyên suốt: AI khuếch đại chuyên môn sẵn có của bạn, và con người vẫn là người chịu trách nhiệm cuối cùng cho phần mềm tạo ra. (Lưu ý: bài này bao quát nhiều chủ đề — spec, scope, context, review — nên được xếp vào chủ đề `phan-doan-con-nguoi` vì luận điểm cốt lõi là trách nhiệm và phán đoán của con người; các phần chuyên sâu xem thêm 2 bài cùng tác giả trong kho này.)

## 2. Ý chính

**Bài học 1 — Lập kế hoạch trước: brainstorm spec cùng AI rồi mới code.** Lỗi phổ biến là nhảy thẳng vào sinh code với prompt mơ hồ. Quy trình của tác giả: mô tả ý tưởng, nhờ LLM đặt câu hỏi lặp lại cho tới khi yêu cầu và edge case được làm rõ, rồi tổng hợp thành `spec.md` gồm yêu cầu, quyết định kiến trúc, data model, chiến lược test. Sau đó đưa spec vào model có khả năng reasoning để tạo project plan chia nhỏ thành task/milestone, lặp lại việc sửa và nhờ AI phê bình plan cho tới khi plan mạch lạc, đầy đủ. Chỉ sau đó mới code. Tác giả ví đây như "waterfall trong 15 phút" — một phase lập kế hoạch nhanh nhưng có cấu trúc, giúp phần code sau đó trôi chảy hơn nhiều.

**Bài học 2 — Quản lý scope là tất cả: cho LLM từng task vừa miếng, không nhồi cả codebase.** Đừng yêu cầu output nguyên khối lớn; chia project thành bước/ticket lặp lại và làm từng cái một ("Okay, let's implement Step 1 from the plan" — code xong, test xong, rồi mới sang Step 2). Mỗi chunk đủ nhỏ để AI xử lý trong context và con người hiểu được code nó tạo ra. Hỏi quá nhiều một lúc dễ tạo ra "mớ hỗn độn" khó gỡ — một developer được trích dẫn mô tả kết quả như "10 dev làm việc mà không nói chuyện với nhau". Một số tool hỗ trợ workflow chia nhỏ này, ví dụ tạo file "prompt plan" chứa chuỗi prompt cho từng task để Cursor thực thi lần lượt.

**Bài học 3 — LLM chỉ giỏi bằng context bạn cung cấp: cho nó xem code, docs và ràng buộc liên quan.** Nạp cho AI code cần sửa/tham chiếu, ràng buộc kỹ thuật, điểm khó và cách tiếp cận nên dùng. Tool hiện đại giúp việc này: Claude Projects có thể import cả repo GitHub vào context; Cursor/Copilot tự kèm file đang mở. Tác giả đi xa hơn: dùng MCP như Context7 hoặc copy tay các phần codebase/API docs quan trọng vào hội thoại khi nghi model không có chúng. Kỹ thuật "brain dump": liệt kê mọi thứ model nên biết trước khi code — mục tiêu cấp cao và bất biến, ví dụ giải pháp tốt, cảnh báo về cách tiếp cận nên tránh; với thư viện niche hoặc API mới thì dán docs/README chính thức để AI không làm việc trong mù mờ. Có thể tự động hóa việc đóng gói context bằng tool như gitingest hoặc repo2txt (dump phần liên quan của codebase thành file text cho LLM đọc). Nguyên tắc: đừng để AI làm việc với thông tin nửa vời; đồng thời chỉ chọn phần code liên quan tới task và nói rõ AI không cần tập trung vào đâu để tiết kiệm token. Hình trong bài gốc dùng ẩn dụ tảng băng trôi: lỗi prompt (prompt failure) chỉ là phần nổi trên mặt nước; bốn nguyên nhân chìm bên dưới là cửa sổ context hữu hạn (limited context window), content không có cấu trúc (unstructured content), thông tin cạnh tranh nhau (information competition) và model bị quá tải (overwhelmed model).

![Sơ đồ tảng băng trôi: lỗi prompt chỉ là phần nổi, bên dưới là limited context window, unstructured content, information competition và overwhelmed model](assets/my-llm-coding-workflow-going-into-2026/02-img-f92ab8a8.png)

*Hình gốc từ bài viết của Addy Osmani.*

**Bài học 4 — Không phải LLM nào cũng như nhau: chọn tool có chủ đích, sẵn sàng đổi model giữa chừng.** Mỗi model có "tính cách" riêng; nếu một model bí hoặc cho output trung bình, thử model khác — tác giả từng copy cùng một prompt sang service khác để xem nó xử lý tốt hơn không ("model musical chairs"). Dùng phiên bản "pro" mới nhất khi có thể vì chất lượng quan trọng, và chi phí trả thêm thường xứng đáng với hiệu suất tăng thêm. Tác giả hiện nghiêng về Gemini cho nhiều việc code vì tương tác tự nhiên và thường hiểu đúng ngay lần đầu, nhưng sẵn sàng đổi khi cần ý kiến thứ hai.

**Bài học 5 — Dùng AI agent chuyên biệt cho từng giai đoạn SDLC, nhưng luôn giám sát.** CLI agent (Claude Code, OpenAI Codex CLI, Google Gemini CLI) chạy ngay trong thư mục project: đọc file, chạy test, sửa issue nhiều bước. Async agent (Jules, GitHub Copilot Agent) clone repo vào cloud VM, làm việc nền rồi mở PR. Tác giả thường đưa plan/to-do list hoặc nạp `spec.md`/`plan.md` vào context trước khi ra lệnh thực thi để agent đi đúng trình tự. Chưa tới giai đoạn để agent code cả feature mà không giám sát và mong kết quả hoàn hảo. Có thể chạy nhiều agent song song bằng tool điều phối như Conductor (một agent chính, một agent phụ làm review), nhưng việc giám sát nhiều thread AI cùng lúc rất tốn sức mental — đa số trường hợp tác giả chỉ dùng một agent chính và thêm một agent phụ cho review. Nguyên tắc: đây là power tool, con người vẫn cầm cò và định hướng kết quả.

**AI cải thiện developer experience ở đâu — bốn vòng lặp trong hình của bài gốc.** Hình trong bài gốc vẽ bốn vòng lặp lồng nhau của developer experience và đánh dấu từng điểm AI giảm toil: **Design Loop** (Design, Deliberate, Plan, Think, Observe, Analyze) — chatbot cho SWE, AI auto-triage, AI refactorings & maintenance; **Inner Loop** (Think, Code, Build, Test, kèm Lint) — code completion & intent-to-code, AI-assisted debug & auto-error-fixes, automated testing; **Submit Loop** (Lint, PreSubmit, Code Review, Submit, Postsubmit, Staging) — AI-assisted code review; **Outer Loop** (Measure, Canary, Production, Experiment, Flag Flip, Release) — AI performance refactorings và resource efficiency.

![Sơ đồ Where can AI improve DX: bốn vòng lặp Design, Inner, Submit và Outer Loop với các điểm AI giảm toil](assets/my-llm-coding-workflow-going-into-2026/03-img-3e8398cc.png)

*Hình gốc từ bài viết của Addy Osmani.*

**Bài học 6 — Bạn chịu trách nhiệm về chất lượng: review và test kỹ, đừng tin mù quáng output của LLM.** Quy tắc cốt lõi: coi mọi đoạn code do AI sinh ra như code của một junior developer — đọc kỹ, chạy thử, test khi cần. Tác giả trích Simon Willison: LLM pair programmer là "quá tự tin và dễ mắc lỗi" — nó viết code (kể cả bug) với vẻ hoàn toàn chắc chắn và sẽ không tự báo là có gì sai trừ khi bạn bắt được. Lồng testing vào workflow: giai đoạn planning đã gồm danh sách test hoặc test plan cho từng bước; sau khi implement một task thì bắt agent chạy test suite và debug nếu fail (vòng lặp write code → run tests → fix). Hình trong bài gốc lưu ý thêm: nếu dùng AI để viết test thì càng cần chiến lược nhấn mạnh human oversight — test là safety net giúp de-risk AI coding, nhưng chỉ khi con người giám sát việc tạo ra chúng.

![Hình Tests are a safety net: test giúp de-risk AI coding, nhưng dùng AI viết test thì cần human oversight](assets/my-llm-coding-workflow-going-into-2026/06-img-01a7a816.png)

*Hình gốc từ bài viết của Addy Osmani.* Ngoài test tự động, review code bằng tay và bằng AI: tạm dừng review từng dòng code đã sinh ra; mở session AI thứ hai (hoặc model khác) để phê bình code của session đầu — ví dụ Claude viết code rồi nhờ Gemini review hàm đó. Code do AI viết cần soi kỹ hơn vì có thể thuyết phục bề ngoài nhưng giấu lỗi. Tác giả dùng Chrome DevTools MCP để agent "có mắt": xem DOM, performance trace, console log, network trace, giúp chẩn đoán bug UI dựa trên dữ liệu runtime thật thay vì phân tích tĩnh. Hình trong bài gốc tóm tắt quy trình này thành: code do AI sinh ra là bản nháp (draft) → vòng AI Review Process gồm Human Review (đọc code và truy vết intent — reading & intent trace) lặp qua lại với Human + AI Updates (refinement) → code đã merge đáng tin (reliable merged code).

![Sơ đồ Treat AI-generated code as a draft: AI Code Generation (Draft) qua AI Review Process tới Reliable Merged Code](assets/my-llm-coding-workflow-going-into-2026/04-img-fd35bc06.png)

*Hình gốc từ bài viết của Addy Osmani.*

**Bài học 7 — Commit thường xuyên là save point: commit nhỏ, rõ ràng, và dùng branch/worktree để cách ly thử nghiệm.** Commit sớm và thường xuyên hơn cả khi code tay: sau mỗi task nhỏ hoặc mỗi lần sửa tự động thành công thì commit với message rõ ràng, để khi gợi ý tiếp theo của AI gây bug thì có checkpoint gần nhất để revert hoặc cherry-pick. Commit history gọn gàng còn là log để brief lại cho AI (hoặc chính mình) về những gì đã đổi — LLM rất giỏi đọc diff và dùng git bisect để tìm commit gây bug, nhưng chỉ khi history gọn gàng. Dùng branch hoặc git worktree để chạy nhiều session AI song song trên cùng repo mà không can thiệp lẫn nhau; thử nghiệm thất bại thì vứt worktree đi, main không mất gì; thành công thì merge. Kỷ luật: xong task → chạy test → commit; mỗi chunk thành commit hoặc PR riêng.

**Bài học 8 — Tune AI bằng style guide, ví dụ và rules file: một chút chỉnh upfront cho output tốt hơn nhiều.** Tác giả duy trì file CLAUDE.md (và GEMINI.md cho Gemini CLI) chứa quy tắc quy trình và preference (viết theo style của project, theo lint rule, tránh dùng hàm nào đó, ưu tiên functional style hơn OOP...), nạp cho Claude lúc bắt đầu session để giữ model đúng hướng. Ngoài rules file, có thể set tone bằng custom instructions/system prompt (Copilot, Cursor đều có) — ví dụ "dùng indent 4 spaces, tránh arrow function trong React, tên biến mô tả rõ, code phải pass ESLint". Kỹ thuật ví dụ inline: cho AI xem một hàm đã implement theo cách muốn rồi bảo làm tương tự cho hàm khác; hoặc tự viết một comment rồi nhờ AI tiếp tục cùng style. Thêm quy tắc chống hallucination: "Nếu không chắc về điều gì hoặc thiếu context codebase, hãy hỏi để làm rõ thay vì bịa ra đáp án"; "Khi fix bug, giải thích ngắn gọn lý do trong comment". Tóm lại: đối xử với AI như onboard nhân viên mới — đưa style guide và mẹo khởi đầu, lợi tức đầu tư rất lớn.

**Bài học 9 — Dùng CI/CD, linter và review bot: AI làm tốt nhất trong môi trường tự động bắt lỗi.** Repo dùng AI nhiều phải có CI robust: test tự động chạy mỗi commit/PR, kiểm tra style (ESLint, Prettier...), ideally có staging deploy cho branch mới. Khi AI mở PR (qua Jules hoặc Copilot Agent), CI chạy test và báo fail — đưa log fail trở lại cho AI để debug, tạo vòng lặp cộng tác phản hồi nhanh. Đưa cả output của linter vào prompt ("code này không pass linter, hãy sửa các lỗi sau") — khi AI thấy output của tool (test fail, lint warning), nó sẽ rất cố gắng sửa. Một số agent từ chối coi task là "xong" cho tới khi mọi test pass — đúng sự siêng năng cần có. Review bot (CodeRabbit hoặc tương tự) là lớp lọc thêm: lấy feedback của bot làm prompt cải tiến tiếp. Chu trình tốt đẹp: AI viết code → tool tự động bắt lỗi → AI sửa → con người giám sát hướng lớn. Lưu ý: nếu project thiếu test hoặc kiểm tra tự động, lỗi của AI sẽ lọt qua với bug tinh vi cho tới mãi sau này. Tác giả đặt mục tiêu tăng cường quality gate quanh đóng góp của AI: nhiều test hơn, nhiều monitoring hơn, có thể cả AI-review-AI.

**Bài học 10 — Coi mỗi session AI là cơ hội học: AI khuếch đại chuyên môn sẵn có, không thay thế nền tảng.** Dùng LLM giúp tác giả tiếp xúc với ngôn ngữ, framework, kỹ thuật mới; nhờ AI giải thích code hoặc lý do đằng sau một fix (như phỏng vấn ứng viên về code của họ); dùng AI làm trợ lý nghiên cứu để liệt kê lựa chọn hoặc so sánh trade-off. Nhưng nếu thiếu nền tảng vững, AI chỉ khuếch đại sự mơ hồ — tác giả cảnh báo nguy cơ "Dunning-Kruger on steroids" (tưởng mình xây được thứ tuyệt vời cho tới khi nó sụp đổ). Lời khuyên: tiếp tục rèn kỹ năng cốt lõi, định kỳ code không dùng AI để giữ kỹ năng thô sắc bén. Kết luận của bài: AI là force multiplier, nhưng kỹ sư con người vẫn là đạo diễn của buổi diễn.

**Số liệu đáng chú ý trong bài:** tại Anthropic, kỹ sư dùng Claude Code nhiều tới mức khoảng 90% code của chính Claude Code do Claude Code viết (theo Pragmatic Engineer, được tác giả trích dẫn).

Nhận xét thêm: bài này là tổng quan workflow cá nhân của tác giả, không phải hướng dẫn từng bước cho một tool cụ thể — giá trị nằm ở thứ tự các bước và kỷ luật giám sát, không nằm ở tên tool. Nhận xét thêm: bài học 1 (plan trước) và bài học 2 (chia nhỏ) trùng khớp với bài "How to write a good spec for AI agents" trong kho này; bài học về rules file (bài học 8) liên hệ trực tiếp với khái niệm Agent Skills trong bài "Agent Skills".

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Plan trước khi code:** mô tả ý tưởng, nhờ LLM đặt câu hỏi lặp lại cho tới khi yêu cầu và edge case rõ ràng; tổng hợp thành `spec.md` (yêu cầu, kiến trúc, data model, chiến lược test); đưa spec vào model reasoning để tạo plan chia nhỏ thành task/milestone; sửa và nhờ AI phê bình plan cho tới khi mạch lạc.
- [ ] **Bước 2 — Làm từng task một:** ra lệnh "implement Step 1 from the plan"; code xong, test xong mới sang Step 2; nếu AI đi chệch, dừng lại, lùi một bước và chia vấn đề nhỏ hơn.
- [ ] **Bước 3 — Nạp context trước khi giao việc:** kèm code liên quan, docs/RAM của API niche, ràng buộc và cảnh báo (brain dump: mục tiêu, bất biến, ví dụ tốt, cách tiếp cận nên tránh); dùng gitingest/repo2txt hoặc Context7 khi codebase lớn; nói rõ AI không cần tập trung vào đâu để tiết kiệm token.
- [ ] **Bước 4 — Chọn model theo việc:** nếu model bí hoặc output trung bình, copy cùng prompt sang model khác thử; dùng model "pro" mới nhất cho bước quan trọng, model nhẹ hơn cho việc lặp lại đơn giản.
- [ ] **Bước 5 — Nạp spec/plan vào context trước khi cho agent thực thi:** với CLI agent (Claude Code, Codex CLI, Gemini CLI), load `spec.md`/`plan.md` rồi mới ra lệnh; với async agent (Jules, Copilot Agent), giao task kèm plan; luôn giám sát từng bước, chưa để agent chạy cả feature không giám sát.
- [ ] **Bước 6 — Test và review mọi output:** coi code AI sinh ra như code của junior — đọc kỹ từng dòng, chạy test suite sau mỗi task, bắt agent debug khi fail; mở session/model khác để review chéo code; với UI, dùng tool cho agent thấy runtime thật (ví dụ Chrome DevTools MCP) thay vì chỉ phân tích tĩnh.
- [ ] **Bước 7 — Commit như save point:** xong task → chạy test → commit ngay với message rõ ràng; dùng branch/worktree riêng cho mỗi thử nghiệm AI để có thể vứt bỏ hoặc merge độc lập.
- [ ] **Bước 8 — Viết rules file cho project:** tạo `CLAUDE.md` (hoặc `GEMINI.md`, custom instructions của Copilot/Cursor) ghi style, lint rule, hàm cấm dùng, preference; kèm 1-2 ví dụ code mẫu để AI bắt chước; thêm quy tắc "không chắc thì hỏi, đừng bịa" và "fix bug thì giải thích lý do trong comment".
- [ ] **Bước 9 — Dựng quality gate tự động:** CI chạy test + lint mỗi commit/PR; đưa log fail và lỗi linter trở lại cho AI để sửa; dùng review bot làm lớp lọc thêm và lấy feedback của bot làm prompt cải tiến.
- [ ] **Bước 10 — Học từ mỗi session:** nhờ AI giải thích code/lý do fix, liệt kê lựa chọn và trade-off khi chưa chắc chắn; định kỳ code không dùng AI để giữ kỹ năng.

## 4. Giới hạn

- Đây là workflow cá nhân của tác giả sau hơn một năm thử nghiệm, thiên về Claude/Gemini và các tool tác giả dùng — không phải quy trình đã được kiểm chứng trên nhiều team hay nhiều loại project.
- Chạy nhiều agent song song (kể cả chỉ 2 agent) tốn sức giám sát; tác giả thừa nhận cách này "hiệu quả đến ngạc nhiên nhưng mệt mỏi về mặt tinh thần" và đa số trường hợp chỉ dùng một agent chính.
- Workflow giả định project đã có test, CI và kỷ luật version control — với codebase không có test, AI dễ tự tin báo "mọi thứ ổn" trong khi đã làm hỏng nhiều chỗ; cần đầu tư test trước khi kỳ vọng AI làm việc hiệu quả.
- AI khuếch đại cả chuyên môn lẫn sự thiếu chuyên môn: người thiếu nền tảng vững có thể rơi vào "Dunning-Kruger on steroids" — tưởng mình xây được thứ tốt cho tới khi nó sụp đổ. Bài viết khuyên code không dùng AI định kỳ để giữ kỹ năng.
- Tool và model thay đổi rất nhanh (bài viết tháng 12/2025): tên tool, tính năng (Plan Mode, async agent, Skills) và model "tốt nhất hiện tại" có thể đã khác; các nguyên tắc (plan trước, chia nhỏ, nạp context, test/review) bền hơn tên tool cụ thể.

## 5. Nguồn

- Bài gốc: https://addyo.substack.com/p/my-llm-coding-workflow-going-into
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2025-12-18
- Số liệu trong bài dẫn từ: Pragmatic Engineer — khoảng 90% code của Claude Code do chính Claude Code viết; quan sát của Simon Willison về LLM "quá tự tin và dễ mắc lỗi".
