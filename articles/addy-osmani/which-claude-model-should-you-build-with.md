---
title: "Which Claude model should you build with? Fable, Opus, Sonnet, or Haiku"
author: "Addy Osmani"
source_url: "https://claude.dev/blog/which-claude-model-should-you-build-with/"
date_read: 2026-11-19
topic: agent-skills
source: addy-osmani
type: checklist
applies_to: [greenfield, brownfield, solo, team]
tool: [claude-code]
status: distilled
---

# Which Claude model should you build with? Fable, Opus, Sonnet, or Haiku

## 1. Tóm tắt

Bài viết trên blog Claude developer (09/11/2026) là guide chọn model và effort cho Claude: bốn model GA là Haiku 5.5, Sonnet 5.5, Opus 5.5 và Fable 5.2 (Mythos 5.2 chỉ qua chương trình verification). Quy tắc TL;DR: bắt đầu hầu hết việc ở Opus 5.5 với effort mặc định `medium`; xuống Sonnet 5.5 cho việc đã scope rõ, xuống nữa Haiku 5.5 cho việc đơn giản, volume cao; lên Fable 5.2 cho project kỹ thuật khó nhất hoặc run unattended dài. Điểm mấu chốt ít người để ý: **điều chỉnh effort trước khi đổi model** — effort là núm chỉnh mịn hơn model, và qua mức `high`, thêm một mức effort có thể tốn bằng đổi sang model lớn hơn. Bài còn cho bảng giá, bảng task, số liệu benchmark so sánh model/effort, cách mix model và subagent, advisor tool, và cách tự đo trên chính công việc của mình. Đáng đọc cho ai đang dùng Claude Code/API và muốn kiểm soát chi phí mà không mất quality. Lưu ý: giá và tên model là tại 09/11/2026 — sẽ lỗi thời theo thời gian.

## 2. Ý chính

**TL;DR — chọn model nào cho việc gì.**

- **Bắt đầu ở Opus 5.5, effort `medium` (mặc định trong Claude Code).** Đây là default tốt cho hầu hết việc — và chỉ bằng một nửa giá per-token của Fable 5.2.
- **Xuống Sonnet 5.5** cho việc đã scope rõ (well-scoped work).
- **Xuống nữa Haiku 5.5** cho việc đơn giản, volume cao: classification, routing, tagging, extraction — và cho subagent làm side task.
- **Lên Fable 5.2** cho project kỹ thuật khó nhất hoặc run unattended dài, hoặc khi Opus 5.5 ở `high` vẫn chưa đủ.
- **Điều chỉnh effort trước khi đổi model.** Effort là núm chỉnh mịn hơn model: qua mức `high`, thêm một mức effort có thể tốn bằng đổi sang model lớn hơn — nên so sánh cả hai. Effort cao hơn giúp khi model cần suy nghĩ lâu hơn, gọi nhiều tool hơn, hoặc tự check công việc của mình — nhưng thêm latency, và không thêm kiến thức hay kỹ năng mà model không có. Cần kiến thức/kỹ năng mới thì phải lên model, không phải lên effort.

**Bảng task → model + effort (tóm tắt từ bài).**

| Công việc | Model + effort |
| --- | --- |
| Engineering hằng ngày, debug, multi-PR | Opus 5.5, medium → high |
| Classification, routing, tagging, extraction | Haiku 5.5, medium |
| Subagent tìm file, đọc log, tóm tắt | Haiku 5.5 hoặc Sonnet 5.5, model default |
| Chat / tương tác | Sonnet 5.5 (hoặc Haiku 5.5 cho chat đơn giản ở volume lớn), low/medium |
| Coding đã scope rõ | Sonnet 5.5, medium → high |
| Docs/slide/spreadsheet hằng ngày | Sonnet 5.5, high (medium trong Claude Code); model tài chính phức tạp hoặc pile source lớn → Opus 5.5 |
| Task agent lặp lại (investigation, review, drafting) | Sonnet 5.5, medium |
| Computer use / vision-heavy | Opus 5.5, medium |
| Refactor/migration lớn, architecture, dẫn nhiều subagent | Fable 5.2, medium → high |
| Deep research, science, quantitative | Fable 5.2, medium → high |
| Không chắc | Opus 5.5, medium |

**Bảng so sánh bốn model (giá và cấu hình, tại 09/11/2026).**

| | Haiku 5.5 | Sonnet 5.5 | Opus 5.5 | Fable 5.2 |
| --- | --- | --- | --- | --- |
| Giá input / output (per 1M token) | $0.10 / $0.50 (≤100K prompt); $0.50 / $2.50 (>100K) | $2 / $10 | $4 / $20 | $8 / $40 |
| Cache read (per 1M token) | $0.01 / $0.05 | $0.10 | $0.20 | $0.20 |
| Context | 1M token | 1M token | 1M token | 1M token |
| Max output | 128K token | 128K token | 128K token | 128K token |
| Thinking (API) | Adaptive, bật mặc định (tắt được) | Adaptive, bật (`between_tools` bỏ qua thinking đầu) | Adaptive, luôn bật | Adaptive, luôn bật |
| Effort mặc định (API) | medium | high (medium trong Claude Code) | medium | high (medium trong Claude Code) |
| Fast mode | Không | Không | Có | Có |

**Trade-off: model lớn hơn không phải lúc nào cũng thắng.**

- **Terminal-Bench 3.0:** Fable 5.1 ở `max` đạt 58,0% so với Opus 5.5 ở `high` đạt 58,9% — với một nửa số token.
- **FrontierCode 2.0:** Fable 5.2 ở `high` ngang Opus 5.5 ở `max` (45,3% so với 45,5%) với khoảng một nửa chi phí mỗi task.
- **Task khó nhất gánh phần lớn chi phí:** trên một benchmark tìm kiếm 20 problem, hai problem gánh 43% tổng chi phí.
- **Latency vs accuracy:** Fable 5.2 nhanh hơn Fable 5.1 tới 30%; Sonnet 5.5 nhanh hơn Sonnet 5 tới 30%.
- **SWE-bench Pro, Opus 5.5:** `medium` thấp hơn `high` khoảng 2,5 điểm với khoảng 70% chi phí; `low` thấp hơn khoảng 8 điểm với khoảng một phần ba chi phí; `xhigh` cao hơn khoảng 1,4 điểm với 2,5 lần chi phí của `high`.
- **Chiến lược low-effort trước, re-run failure ở high:** chạy low effort trước, chỉ re-run task fail ở high — đạt khoảng 97% pass với khoảng $0,17/task, so với 95,3% pass với $0,29/task khi chạy tất cả ở high (cùng subset SWE-bench Pro). Rẻ hơn *và* điểm cao hơn — vì re-run ở high sau khi đã thấy lỗi là cách dùng effort hiệu quả hơn chạy high ngay từ đầu.
- **Fast mode** (chỉ Opus và Fable): nhanh hơn với giá premium — dùng khi tốc độ quan trọng hơn chi phí.

**Thứ tự leo thang khi model chưa đủ tốt.** (1) Kiểm tra xem nó có tự verify công việc của mình được không. (2) Tăng effort một mức. (3) Lên model tiếp theo, bắt đầu ở effort thấp. Đừng nhảy thẳng lên model lớn nhất.

**Context vs chi phí.** Run dài phần lớn là cache read, nên giữ main context gọn quan trọng hơn khi main model càng đắt. Giữ context của model đắt cho quyết định; để subagent rẻ hơn đọc phần verbose. Haiku 5.5 có giá token theo độ dài prompt: ≤100K prompt tính tier thấp, >100K tính gấp 5 lần — nhưng tier dài vẫn chỉ bằng một phần tư giá per-token của Sonnet; Haiku lời nhất ở prompt ngắn (giá input bằng một phần hai mươi Sonnet).

**Mix model — đổi model giữa chừng.**

- Đổi ở điểm ngắt tự nhiên (natural break): prompt cache thuộc về model đã viết nó — chạy `/compact` trước trong Claude Code, hoặc bắt đầu fresh với một plan ngắn. Trên API, mở session mới bằng một summary.
- **Thinking-block compatibility:** Opus 5.5 đọc được thinking block của Sonnet/Haiku; Sonnet đọc được của Haiku; Fable 5.2 đọc được của Opus/Sonnet/Haiku; Fable 5.1 đọc được của Opus 5.5. Đi xuống (move down) sẽ mất reasoning trước đó; đi từ Fable 5.2 sang bất kỳ model GA nào khác cũng mất reasoning của nó.
- **Subagent trên model nhỏ hơn:** đặt `model: haiku` hoặc `model: sonnet` trong định nghĩa subagent; biến môi trường `CLAUDE_CODE_SUBAGENT_MODEL` đặt default cho subagent. Ví dụ trong bài — `.claude/agents/log-reader.md`: name log-reader, tool Read/Grep/Glob/Bash, model haiku, báo cáo file/test/dòng lỗi đầu tiên của mỗi failure, không edit. Giữ model nhỏ ở việc mà lỗi rẻ để phát hiện. Subagent Explore built-in chạy trên model của session (API cap ở Opus) — tự định nghĩa Explore riêng với `model: haiku`, pin bằng `ANTHROPIC_DEFAULT_HAIKU_MODEL`. Alias `haiku` resolve ra Haiku 5.5 (cần Claude Code v2.1.293+; trên Bedrock/Google Cloud/Foundry/AWS vẫn là Haiku 4.5).
- **Alias `opusplan`:** Claude Code có alias `opusplan` — plan bằng Opus trong plan mode, rồi thực thi plan bằng Sonnet, tức là code edits nằm trên Sonnet. Lời khuyên trong bài làm ngược lại: giữ code edits trên main model, chỉ giao cho model nhỏ hơn việc mà lỗi rẻ để phát hiện (tìm file, chạy test, đọc log). Đo `opusplan` trên task của chính bạn trước khi đặt nó làm default.

**Advisor tool (beta).** Executor nhanh/rẻ hơn + advisor mạnh hơn; phần lớn token tính theo giá executor. Trong bốn pairing ở bảng advisor của platform, không pairing nào rõ ràng thắng executor chạy một mình. Ví dụ: Opus 5.5 executor ở `high` + Fable 5.1 advisor đạt 90,1% với $2,92/attempt trên một internal coding benchmark — cao hơn Opus chạy một mình 1,7 điểm với khoảng 2,1 lần tiền, ở rìa của run-to-run noise, và cũng chỉ bằng mức tăng effort mang lại. Advisor chỉ giúp khi nó thêm capability mà executor thiếu *và* executor chịu hỏi — mà executor hỏi ít hơn ở effort thấp. Bài khuyên đo consult rate của executor trước, và kiểm tra executor của bạn chấp nhận advisor nào (ví dụ Sonnet 5.5 executor chấp nhận Fable 5.2, Opus 5.5, Opus 5 và Sonnet 5.5; Fable 5.2 executor chỉ chấp nhận Fable 5.2 hoặc Mythos 5.2). Kết luận của bài: advisor chưa chứng minh được giá trị rõ ràng — đừng dùng chỉ vì nghe hay.

**Delegate bulk work cho worker rẻ hơn.** Opus 5.5 lead + tối đa 25 Sonnet 5.5 worker trên một internal defect-search benchmark với khoảng 22M token source: rẻ hơn khoảng một phần ba so với Opus chạy một mình ở default effort, điểm số tương đương. Bỏ qua multiagent orchestration khi chỉ có một chuỗi step phụ thuộc nhau, hoặc khi việc vừa trong một context window.

**Compatibility trước khi migrate.**

- Fable 5.2 giữ lại thinking (preserved thinking): API trả 400 nếu bất cứ thứ gì trước thinking block của Fable 5.2 bị thay đổi, trừ khi opt in để drop thinking.
- Không tắt được thinking trên Opus/Fable (báo lỗi); Sonnet think mặc định; Haiku tắt được thinking ở `high` trở xuống.
- Forced tool use `any`/`tool` trả 400 trên Sonnet/Opus/Fable — gửi `auto`, đánh dấu tool `strict: true`.
- Computer use chỉ qua `computer_toolset_20260801`.
- **Haiku 4.5 → 5.5 migration:** thay `budget_tokens` bằng effort; bỏ temperature/top_p/top_k không phải default; kết thúc `messages` bằng user turn.
- **Safety fallback:** request bị flag cybersecurity → Opus 4.8; bị flag biology → Opus 5. Build mọi request cho model strict nhất; để code chọn model khi routing đơn giản.

**Đo trên chính công việc của mình.** Lấy task thật, viết outcome check, chạy mỗi candidate ở 2–3 effort level trong session riêng, ghi chi phí từ `usage`, plot score vs spend, chỉ giữ setup multi-model nếu nó thắng mọi điểm single-model, và shadow-run winner trước khi cutover. Check nhanh bằng `/model` + `/usage` trong Claude Code.

Nhận xét thêm: insight quan trọng nhất của bài không phải bảng giá mà là thứ tự ưu tiên — effort trước, model sau — và kết quả low-effort-first + re-run failure ở high (97% pass, $0,17/task) thắng cả all-high về điểm lẫn chi phí, ngược trực giác "cứ chạy mạnh nhất cho chắc". Nhận xét thêm: bài này là guide tại một thời điểm (09/11/2026) — giá, tên model (Fable/Mythos là tên riêng của Anthropic), benchmark và tính năng (advisor beta, fast mode) đều sẽ đổi; khi trích lại sau này phải ghi rõ "tại thời điểm bài viết".

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Đặt default theo TL;DR:** Opus 5.5, effort `medium` cho hầu hết việc; Sonnet 5.5 cho việc đã scope rõ; Haiku 5.5 cho classification/routing/extraction và subagent side task; Fable 5.2 chỉ cho project khó nhất hoặc run unattended dài.
- [ ] **Bước 2 — Khi model chưa đủ tốt, leo thang theo thứ tự:** (1) kiểm tra nó có tự verify được không; (2) tăng effort một mức; (3) lên model tiếp theo, bắt đầu ở effort thấp. Không nhảy thẳng lên model lớn nhất.
- [ ] **Bước 3 — Thử chiến lược low-effort trước:** chạy task ở effort thấp, chỉ re-run task fail ở high — đo xem có đạt pass rate cao hơn với chi phí thấp hơn all-high không (trong bài: 97% pass, $0,17/task so với 95,3%, $0,29/task).
- [ ] **Bước 4 — Viết task table cho team của bạn:** map từng loại việc (debug, review, drafting, extraction...) sang model + effort, dựa trên bảng trong bài rồi tune theo dữ liệu của chính mình.
- [ ] **Bước 5 — Giữ main context gọn, đẩy việc đọc verbose xuống subagent rẻ:** định nghĩa subagent với `model: haiku` hoặc `model: sonnet` (ví dụ log-reader: chỉ Read/Grep/Glob/Bash, báo cáo file/test/dòng lỗi đầu tiên, không edit); đặt `CLAUDE_CODE_SUBAGENT_MODEL` làm default; pin Explore riêng bằng `ANTHROPIC_DEFAULT_HAIKU_MODEL`.
- [ ] **Bước 6 — Đổi model ở điểm ngắt tự nhiên:** chạy `/compact` trước trong Claude Code hoặc bắt đầu fresh với plan ngắn; nhớ rằng đi xuống sẽ mất reasoning trước đó, và đi từ Fable 5.2 sang model khác cũng mất reasoning.
- [ ] **Bước 7 — Đừng dùng advisor tool hay `opusplan` mặc định khi chưa đo:** advisor chưa chứng minh thắng executor một mình (ví dụ tốt nhất +1,7 điểm với 2,1 lần tiền, ở rìa noise — và cũng chỉ bằng mức tăng effort mang lại); đo consult rate của executor trước; `opusplan` (plan Opus, execute Sonnet) ngược với lời khuyên trong bài (giữ code edits trên main model) — đo trước khi đặt làm default.
- [ ] **Bước 8 — Kiểm tra compatibility trước khi migrate:** Fable 5.2 preserved thinking (400 nếu sửa thứ gì trước thinking block mà không opt in drop); forced tool use `any`/`tool` → 400 trên Sonnet/Opus/Fable, gửi `auto` + `strict: true`; Haiku 4.5 → 5.5: thay `budget_tokens` bằng effort, bỏ temperature/top_p/top_k không default, kết thúc `messages` bằng user turn.
- [ ] **Bước 9 — Đo trên chính công việc của mình:** lấy task thật, viết outcome check, chạy mỗi candidate ở 2–3 effort level trong session riêng, ghi chi phí từ `usage`, plot score vs spend; chỉ giữ setup multi-model nếu nó thắng mọi điểm single-model; shadow-run winner trước khi cutover; check nhanh bằng `/model` + `/usage`.
- [ ] **Bước 10 — Nhớ Haiku tier pricing khi dùng Haiku:** prompt ≤100K tính tier thấp, >100K tính gấp 5 lần — Haiku lời nhất ở prompt ngắn.

## 4. Giới hạn

- **Giá và tên model là tại 09/11/2026 và sẽ lỗi thời.** Fable 5.2, Mythos 5.2, Haiku/Sonnet/Opus 5.5 là tên model của Anthropic tại thời điểm bài viết; giá per-token ($0,10–$8 input) có thể đổi; khi trích lại sau này phải ghi rõ thời điểm.
- Benchmark trong bài (Terminal-Bench 3.0, FrontierCode 2.0, SWE-bench Pro, internal coding benchmark của Anthropic) là kết quả do tác giả/Anthropic báo cáo trên tập task cụ thể — không đảm bảo lặp lại trên công việc của bạn; bài cũng nói rõ điều này và khuyên tự đo (mục cuối).
- Kết quả advisor tool (Opus 5.5 high + Fable 5.1 advisor: 90,1%, $2,92/attempt, +1,7 điểm với 2,1 lần tiền) được chính bài ghi là "ở rìa của run-to-run noise" — không đủ chắc để kết luận advisor có ích.
- Bài gắn chặt với hệ sinh thái Claude/Anthropic (Claude Code, `/model`, `/usage`, `/compact`, `CLAUDE_CODE_SUBAGENT_MODEL`, alias `haiku`/`opusplan`, computer toolset version) — dùng stack khác cần map lại; một số chi tiết version-specific (cần Claude Code v2.1.293+ cho alias `haiku` → Haiku 5.5; trên Bedrock/Google Cloud/Foundry/AWS vẫn là Haiku 4.5).
- Các figure FIG A–E trong bài gốc là **video demo (mp4)** — FIG A: cùng một ảnh alley được render thành code bởi cả bốn model (demo bởi Lance Martin); FIG B: cùng một portfolio site bởi cả bốn model (demo bởi Addy Osmani); FIG C: Fable 5.2 game-engine world với 16 looks (demo bởi Dan Fein); FIG D: một project, bốn model — Fable migrate shop JS→TS, Opus build subscription, Sonnet viết product page, Haiku sort customer message (demo bởi Dan Fein); FIG E: Opus plan, các Haiku subagent song song vẽ map layer (demo bởi Lance Martin) — nên ghi chú này không nhúng hình tĩnh nào; toàn bộ nội dung kiến thức (bảng giá, bảng task, quy tắc) nằm trong text.

## 5. Nguồn

- Bài gốc: https://claude.dev/blog/which-claude-model-should-you-build-with/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-19
- Ngày đăng bài gốc: 2026-11-09
- Bài đăng trên Claude developer blog (claude.dev). Các bài tóm tắt tham khảo: https://home.carldmitchell.com/articles/which-claude-model-should-you-build-with và https://sulattechnologies.com/news/claude-fable-opus-sonnet-or-haiku-which-model-should-you-build-with/
- Bài liên quan cùng tác giả: "The Agent Stack Bet" (trong cùng kho) — bài này là guide chọn model cụ thể trong stack mà bài kia nêu khung.
