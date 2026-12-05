---
title: "An Engineer's Guide to AI Code Model Evals"
author: "Addy Osmani"
source_url: "https://addyosmani.com/blog/ai-evals/"
date_read: 2026-12-05
topic: review-va-chat-luong
source: addy-osmani
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# An Engineer's Guide to AI Code Model Evals

## 1. Tóm tắt

Bài deep-dive của Addy Osmani (đăng 25/07/2025) về **evals** — đánh giá model viết code — dựa trên kinh nghiệm phát triển khả năng coding của Gemini tại Google. Luận điểm trung tâm: evals là **unit test cho model** — chúng định nghĩa "tốt" là gì rồi đo nó, nên không có evals thì không thể biết bản model mới có thật sự tốt hơn bản cũ hay không. Ba khái niệm cốt lõi của bài: **evals** (bộ task + tiêu chí chấm), **goldens** (đáp án mẫu làm chuẩn) và **hill climbing** (vòng lặp cải thiện từng bước dựa trên kết quả eval). Kết luận của bài: evals vừa là **thước đo** vừa là **la bàn** — đo được model đã đi tới đâu và chỉ hướng cần đi tiếp, và câu hỏi của ngành đang dịch từ "Can it code?" sang **"Can it engineer?"**.

## 2. Ý chính

**Vì sao cần evals: output của model không xác định (nondeterministic).** Viết software truyền thống thì viết test để biết code chạy đúng ý; model sinh code thì output thay đổi theo từng lần chạy, nên cần một cách robust để định nghĩa và phát hiện "giải pháp tốt". Evals cho phép đo khả năng của model một cách định lượng: ví dụ minh họa trong bài, pass rate tăng từ 70% lên 85% sau một bản cập nhật là bằng chứng cải thiện có ý nghĩa. Không có evals, không có cách khách quan nào để biết bản mới tốt hơn bản cũ, và cũng không bắt được **regression** — bản cập nhật vô tình làm model tệ đi ở một số task. Evals là feedback loop dẫn dắt phát triển model, giống như test dẫn dắt phát triển software.

**Eval trông như thế nào: một task = prompt + hành vi mong muốn + metric.** Mỗi task trong eval gồm ba phần: **Input/Prompt** (mô tả bài toán hoặc starter code), **Desired output or behavior** (đáp án tham chiếu — gọi là **golden** — hoặc bộ test/tiêu chí output phải thỏa), và **Evaluation metric** (thường là **pass rate**: code có pass hết unit test không). Task có thể nhỏ (viết hàm Fibonacci) hoặc thực tế (sửa bug trong app React nhiều file).

![Ba thành phần của một eval: prompt, hành vi mong muốn, metric](assets/an-engineers-guide-to-ai-code-model-evals/fig-a-evals-anatomy.webp)

*Hình 1 — Một eval gồm Input/Prompt (ví dụ: implement React component hiển thị danh sách user từ API), Desired output or behavior (`<UserList users={users}/>` — code xuất ra danh sách user), và Evaluation metric (pass rate cho unit test).*

**Benchmark đã tiến hóa từ câu đố sang công việc thật.** Benchmark đời đầu như HumanEval (bài toán lập trình + hidden test) và MBPP (khoảng 1.000 bài Python crowd-sourced) dùng task hàm đơn lẻ và metric **Pass@k** (trong k lần sinh, có ít nhất một lần pass test không). Benchmark hiện đại đi xa hơn "chạy được không": SWE-bench dùng thử thách thực tế từ codebase production (ví dụ: thêm retry logic vào hàm kết nối database mà vẫn giữ timeout logic, logging đúng, không vỡ integration test) — và ngay cả model rất lớn cũng còn xa mới làm tốt. **Autoraters** (thường là LLM-as-a-judge, model lớn được prompt/fine-tune để chấm output của model khác) giúp scale đánh giá: chấm cả functional correctness, style, security, maintainability kèm giải thích và confidence score, rút thời gian đánh giá từ vài tuần xuống vài giờ.

**Hill climbing: vòng lặp 5 bước dùng eval để cải thiện model.** Có bộ eval mới chỉ là nửa câu chuyện — nửa còn lại là làm gì với kết quả. Hill climbing (mượn từ thuật toán tối ưu: bắt đầu từ một nghiệm rồi cải thiện dần) coi mỗi phiên bản model là một điểm trên địa hình, "độ cao" là điểm eval: (1) **Baseline evaluation** — đo kỹ model hiện tại trên toàn bộ task, tìm điểm yếu (ví dụ: fail nhiều task Next.js API routes); (2) **Analyze failures** — coi failure như bug report: vì sao fail (không biết hàm thư viện, sai cú pháp, hiểu sai yêu cầu), có thể dùng LLM-as-a-judge hỗ trợ nhưng insight của developer vẫn quan trọng; (3) **Propose an improvement** — thay đổi có mục tiêu: fine-tune thêm ví dụ đúng dạng đang fail, hoặc thêm quy tắc vào prompt; (4) **Re-evaluate** — chạy lại cùng bộ eval, đo "step up" (ví dụ minh họa trong bài: pass rate riêng cho Next.js tăng từ 40% lên 80%); (5) **Repeat**. Đây là vòng lặp thực nghiệm, giống agile/scientific method: tập trung vào **leading metrics** (cải thiện eval ngay) để đẩy **lagging metric** (chất lượng model tổng thể).

![Vòng lặp hill climbing: đo baseline, phân tích lỗi, đo lại](assets/an-engineers-guide-to-ai-code-model-evals/fig-b-hill-climbing.webp)

*Hình 2 — Hill climbing: Baseline Evaluation (đo model hiện tại) → Analyze Failures (tìm điểm yếu) → Re-Evaluate, Measure the "Step Up" (thay đổi có mục tiêu rồi đánh giá bản mới), rồi Repeat — lặp lại vòng này.*

**Hai cảnh báo khi hill climbing: overfitting và local optima.** **Overfitting vào eval:** nếu train trực tiếp trên task eval hoặc tối ưu quá mức vào một bộ eval cố định, điểm cao nhưng model không thực sự giỏi hơn — giống học sinh học thuộc đáp án đề cũ. Đã có bằng chứng nhiều model vô tình được train trên các bài HumanEval và MBPP phổ biến, làm điểm số kém tin cậy. Cách giảm: giữ eval **fresh** (không nằm trong dữ liệu train) và luân phiên task. **Local optima:** hill climbing có thể kẹt ở cực đại cục bộ — cải thiện một metric mà vô tình làm hại năng lực khác. Cần theo dõi **broad suite of evals** (algorithms, web, APIs...) để bắt regression chéo. Một điểm tinh tế bài nêu: thứ đang tối ưu có thể là tổ hợp model + tooling/prompt, không chỉ model — nếu mục tiêu là đo năng lực nội tại của model thì chỉ nên fine-tune, đừng lẫn prompt engineering vào.

**Goldens: đáp án mẫu là xương sống của eval.** **Golden** (golden example/output) là ground-truth reference: code tham chiếu đúng, hoặc hành vi mong đợi (kết quả test mà đáp án đúng phải pass). Nó là answer key của eval — không có golden (hoặc dạng ground truth nào đó) thì không đo được output lệch bao nhiêu. Goldens dùng theo hai cách: **Automatic grading** — so sánh hành vi thay vì so text (code đúng không nhất thiết giống hệt golden; thường là chạy cùng test case trên code của model và code golden rồi so kết quả; task mở thì autorater so trừu tượng hơn), và **Guiding human evaluation** — cho người chấm (hoặc LLM-as-a-judge) so output với golden để chấm độ gần với lý tưởng. Xây golden tốt là một nghệ thuật: golden phải thực sự đúng và chất lượng cao (thường do subject-matter expert viết/kiểm chứng), nếu không bạn đang đo theo một chuẩn sai. Goldens còn nối thẳng vào vòng train: khi model fail một task, xem golden để biết nó đáng lẽ làm gì, rồi có thể đưa golden đó vào dữ liệu train (**error-driven training**: lấy instance sai + golden answer đưa vào vòng train sau) — nhưng phải chọn lọc, train hết golden của eval là overfitting. Goldens cũng giúp **slicing**: gắn nhãn task theo loại (React useEffect vs Next.js routing vs database access) để thấy model yếu ở đâu và cần thu thập dữ liệu gì tiếp theo.

![Goldens: đáp án mẫu, answer key, so sánh](assets/an-engineers-guide-to-ai-code-model-evals/fig-c-goldens.webp)

*Hình 3 — Goldens: Golden (correct solution or output — ví dụ `def add(a, b): return a + b`) → Answer Key (used to evaluate model output) → Comparison (guides automatic or human evaluation); vòng dưới: "Used to evaluate model output".*

**Case study: cải thiện kỹ năng full-stack web của model, 30% → 50% → 70%.** Bài gộp mọi khái niệm vào một kịch bản: model viết code chuyên React/Next.js. (1) **Define the evals:** 20–50 task đại diện — Task A: Next.js API route nhận form (name, email) lưu DB, tiêu chí: compile được, thiếu field trả 400, đúng dữ liệu lưu và trả 200; Task B: React component profile card, fetch API on mount, loading spinner, dùng đúng `useState`/`useEffect`, golden là component viết tay; Task C: fix bug login form không cập nhật state trong project Next.js nhiều file, golden là patch (diff), eval bằng test suite của app. (2) **Baseline measurement:** chạy model, N=5 tries/task (Pass@5), chỉ đúng ~30% task web, yếu nhất ở Next.js; pattern lỗi: quên init state/cleanup effect, async/await sai, không rành convention Next.js như `getServerSideProps`. (3) **Analyze and improve:** fine-tune thêm ví dụ React hiện đại, thêm rule vào prompt, nạp docs/ví dụ Next.js — chạy lại eval, pass rate lên ~50%. (4) **Results feeding back:** lặp tiếp (30% → 50% → 70%), kèm human feedback (senior engineer review code model sinh, biến thành golden hoặc training data mới — tương tự RLHF nhưng cho code quality), và giữ mắt trên eval tổng quát để không phá năng lực chung. Khi task cũ đạt 90%+, phải **raise the bar** bằng task khó hơn — đúng cách benchmark ngành đã tiến hóa (từ algorithm puzzle sang multi-file project, API integration).

![Case study full-stack: định nghĩa eval, đo baseline, cải thiện, đưa kết quả trở lại](assets/an-engineers-guide-to-ai-code-model-evals/fig-d-case-study.webp)

*Hình 4 — Case study: Define the Evals (create tasks involving React and Next.js) → Baseline Measurement (run current model on the tasks) → Analyze and Improve (fine-tune with additional examples) → Results Feeding Back (re-run evals, update model in production).*

**Best practices và pitfalls.** Align eval với task thật (benchmark đang dịch từ câu đố sang thử thách engineering thực tế — leo đúng ngọn đồi thì điểm eval mới đổi thành impact thật). Giữ eval **consistent** để so sánh công bằng giữa các bản, nhưng **evolve** định kỳ và duy trì **holdout set** không bao giờ train lên (đo generalization thật). Coi chừng **data leakage và proxy metrics**: model có thể game metric (ví dụ: hardcode output nếu đoán được test) — thiết kế metric khuyến khích hành vi thật sự muốn, thường kết hợp nhiều metric (functional test + style + human review). Dùng eval để lái **thiết kế model**: kết quả có thể gợi ý model lớn/nhỏ hơn, decoding strategy khác, hay cơ chế second-chance (cho model thấy lỗi test rồi sửa lại — eval cả khả năng debug, không chỉ code lần đầu). Và làm eval là việc liên ngành: engineer (domain expert) định nghĩa "good" cùng PM; coi eval suite như testbed sống cho "feature" là model.

Nhận xét thêm: bài này là nền tảng lý thuyết cho note "How the Claude Code team thinks about verification" đã có trong kho — verification ở đó là eval áp cho output của agent trong lúc làm việc, còn ở đây là eval áp cho chính model khi train. Nhận xét thêm: hill climbing trong bài chính là cùng một vòng lặp với flow grill → implement → code-review trong note "Skills for Real Engineers", chỉ khác đối tượng đo: model thay vì agent.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Định nghĩa "good" trước khi làm:** với task của mình (kể cả khi dùng agent chứ không train model), viết trước golden — output đúng trông như thế nào — và tiêu chí pass/fail rõ ràng. Như câu quote trong bài: "Before testing, define what good outputs look like".
- [ ] **Bước 2 — Xây eval suite nhỏ từ task thật:** 5–10 task đại diện cho việc bạn thực sự cần (không phải toy problem), chạy baseline và ghi lại pass rate ban đầu.
- [ ] **Bước 3 — Hill-climb theo đúng vòng lặp:** phân tích failure theo pattern (không sửa lung tung), thay đổi một thứ một lần (prompt, skill, AGENTS.md hay dữ liệu ví dụ), rồi đo lại trên cùng bộ eval.
- [ ] **Bước 4 — Giữ một holdout set:** vài task không bao giờ dùng để chỉnh prompt/skill — chỉ dùng để đo, để biết cải thiện là thật chứ không phải overfit vào bộ test của mình.
- [ ] **Bước 5 — Dùng LLM-as-judge cho phần định tính:** readability, style, security — nhưng kèm rubric viết sẵn và đối chiếu mẫu với chấm của người, đừng tin điểm judge mù.
- [ ] **Bước 6 — Nâng độ khó khi pass rate vượt 90%:** task cũ quá dễ thì thiết kế task khó hơn (multi-file, API thật, edge case), giữ lại vài task gốc để bắt regression.
- [ ] **Bước 7 — Đo cả thay đổi tooling:** khi đổi prompt hay skill, nhớ rằng bạn đang đo tổ hợp model + tooling — nếu muốn biết riêng model thì đừng lẫn prompt engineering vào phép đo.

## 4. Giới hạn

- Bài đăng 25/07/2025; landscape benchmark đã đổi từ đó (SWE-bench, LiveCodeBench và các benchmark mới tiếp tục ra) — tên benchmark trong bài vẫn đúng nhưng thứ hạng model trên đó đã cũ.
- Các con số pass rate trong bài (70% → 85%, Next.js 40% → 80%, case study 30% → 50% → 70%) đều là **ví dụ minh họa**, không phải kết quả đo thật — bài không tách rõ số nào là thật, số nào là ví dụ, nên đừng trích chúng như dữ liệu.
- Claim về autoraters ("high agreement with human raters", rút thời gian từ vài tuần xuống vài giờ) không kèm số liệu hay nguồn cụ thể trong bài; LLM-as-a-judge có bias riêng (ưa output dài, ưa style quen) mà bài không đề cập.
- Bằng chứng model bị train lén trên HumanEval/MBPP chỉ trích một link arXiv chung chung, không nêu tên nghiên cứu hay mức độ rò rỉ cụ thể.
- Bài viết từ góc nhìn team train model ở lab lớn (Google/Gemini); các bước áp dụng cho người dùng agent ở mục 3 — đặc biệt bước 7 về đo tổ hợp model + tooling — là suy ra từ nguyên lý của bài, không phải nội dung bài gốc viết cho người dùng cuối.
- Bài không có code hay config mẫu nào cho harness eval (không nhắc framework cụ thể như Inspect, DeepEval hay LangSmith) — chỉ trình bày khái niệm, nên muốn triển khai phải tự chọn tool.
- Cả 4 hình trong bài đều là diagram tự vẽ của tác giả (không phải dữ liệu đo), đã đọc trực tiếp nội dung và nhúng vào note; không có hình nào khác trong bài.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/ai-evals/ — đăng 25/07/2025. Đọc toàn văn ngày 05/12/2026 (328 dòng).
- Cả 4 hình trong bài đã đọc trực tiếp nội dung và nhúng vào note: fig-a sơ đồ 3 thành phần của eval (prompt → hành vi mong muốn → metric), fig-b vòng lặp hill climbing, fig-c vai trò của goldens, fig-d 4 bước case study full-stack.
- Bài liên quan cùng tác giả trong kho: "How the Claude Code team thinks about verification" (verification cho output của agent) và "Agentic Engineering" (kỷ luật plan → direct → review → test).
