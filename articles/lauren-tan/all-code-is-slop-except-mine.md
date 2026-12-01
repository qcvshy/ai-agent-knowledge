---
title: "All Code Is Slop (Except Mine)"
author: "Lauren Tan"
source_url: "https://www.youtube.com/watch?v=O_zcc6Xl12g"
date_read: 2026-12-01
topic: review-va-chat-luong
source: lauren-tan
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Cursor, Grok Bot]
status: distilled
---

# All Code Is Slop (Except Mine)

## 1. Tóm tắt

Talk 17 phút của Lauren Tan (@poteto) tại AI Engineer Code Summit, đăng trên kênh YouTube AI Engineer ngày 14/11/2026. Luận điểm: công việc của software engineer giờ là giữ — thậm chí cải thiện — chất lượng code trong khi tăng năng suất lên hàng chục lần, và cách làm là đầu tư vào môi trường của agent cho tới khi tin được nó — trust, không phải blind trust.

Cô tự báo cáo: tháng trước (tháng 10/2026) cô ship 3.000 pull request lên production, phần lớn trong lúc ngủ; cả team Grok Bot ship 11.000 PR trong tháng, với tỉ lệ revert khoảng 0,5%, và app chạy nhanh hơn lúc mới launch trên nhiều chỉ số. Cái giá: 6 tháng xây môi trường trước khi tự động hóa bất cứ thứ gì.

![Thumbnail video: Lauren Tan trên sân khấu, slide 'how do i trust my agent' / 'the poteto pyramid' (kim tự tháp ngược: codebase, static analysis, verification) và biểu đồ cột xếp chồng về contributors; chữ phủ 'Review Proof, Not Code'](assets/all-code-is-slop-except-mine/fig-a-poteto-pyramid-thumbnail.jpg)

*Hình duy nhất nhúng trong note: thumbnail của video — sơ đồ kim tự tháp ngược "poteto pyramid" và biểu đồ contributors theo tháng. Các slide khác chỉ biết qua lời thoại và mô tả chương, xem Giới hạn.*

## 2. Ý chính

**Ai cũng có thể là coding machine — vấn đề là chất lượng.** Trước thời agent, chỉ có ngoại lệ như Bret Taylor — người viết lại Google Maps trong một cuối tuần — mới được gọi là coding machine. Với agent, ai cũng có thể là coding machine. Vậy nên câu hỏi của nghề đã đổi: làm sao giữ hoặc cải thiện chất lượng code trong khi tăng năng suất lên rất nhiều. Một số người gọi đó là "software factory"; cô thích nghĩ đơn giản hơn: tất cả là về trust.

**Kim tự tháp ngược: deterministic trước, prose sau cùng.** Đây là cách cô xếp thứ tự đầu tư vào môi trường của agent — tầng rộng nhất ở dưới, mỏng nhất ở trên: (1) codebase của chính bạn — API design, architecture, refactoring; (2) static analysis — lint rules, type systems, compilers, tests; hai tầng này đều deterministic, dùng để constrain agent phải làm đúng theo mặc định. (3) Verification — runtime và formal — để tìm bug, kiểm tra invariant của hệ thống và kiểm tra xem agent có hiểu đúng mục tiêu của bạn không. (4) Prose — rules, skills, agents.md — lớp mỏng nhất, chỉ dùng ít vì nó đòi hỏi phán đoán. Quy tắc vàng mỗi lần sửa agent: nghĩ xem làm sao biến correction đó thành deterministic check thay vì thêm một dòng nữa vào rules hay agents.md — vì check trong code thì reproducible và đáng tin hơn.

**Codebase là input lớn nhất của agent — và là một khu vườn.** Năm 2024 cô vào làm và review khoảng 3 PR mỗi ngày của đồng nghiệp; nay con số đó gần 300. Mỗi engineer giờ là một team của hàng trăm, thậm chí hàng nghìn agent, và code chảy vào như một dòng liên tục, gần như một thứ sống. Codebase, với các constraint và guardrail, là nền bê tông mà code mới của agent mọc lên xung quanh — giống như tòa nhà trong hình minh họa của cô. Vì agent copy những gì nó thấy, mọi workaround, anti-pattern, deprecated code hay tech debt đều có nguy cơ bị agent tiếp theo copy như thể đó là pattern chuẩn — cỏ dại lan khắp vườn trước khi bạn kịp nhận ra. Muốn agent luôn copy thứ tốt thì codebase phải càng pristine càng tốt.

**Dune: cấm thứ gì cần nuance mới dùng tốt.** Dune là client framework team tự làm cho Grok Bot — cô mô tả như "Next.js cho Electron app", không có gì đặc biệt về mặt kỹ thuật; phần thú vị là nó mã hóa bài học của team thành constraint và lint rule. Ví dụ: useEffect trong React có use case thật nhưng thường bị dùng sai — "cần PhD mới dùng tốt" — và agent dùng nó rất tệ, nên team cấm hẳn useEffect trong product code, chỉ cho phép trong một số chỗ bên trong API của Dune. Vấn đề đó coi như bị loại bỏ theo danh mục, không bao giờ phải bắt lại trong code review. Một ví dụ khác: Cursor là Electron app, agent hay import code của main thread vào renderer thread gây long task và jank — trong Grok Bot và Dune, team đặt hai thư mục top-level tên đúng "Electron renderer" và "Electron main", và import giữa chúng bị cấm bởi dependency graph analyzer và lint rule.

**Comments là escape hatch — cấm 99% comments.** Agent lạm dụng mọi thứ viết bằng Markdown — documentation, code comments, rules, skills — như chỗ để ghi lại lý do biện minh cho việc không làm đúng, hoặc over-rotate một correction nhỏ thành luật cứng không bao giờ được phá. Ví dụ ở Cursor: agent rất thích dùng imperative timer (setTimeout, requestAnimationFrame, requestIdleCallback) làm quick fix, vì chúng vá lên một xung đột kiến trúc giữa phong cách imperative của VS Code và declarative của React — và timer tạo/xóa liên tục gây garbage collection, lag và jank. Tệ nhất: agent viết cả đống comment (màu đỏ trong slide của cô) giải thích vì sao quick fix đó là hợp lý, rồi timer lan khắp nơi và hiệu năng app xuống dốc. Bài học ở Grok Bot: cấm 99% comments — comment dễ stale, con người vốn ít đọc, và quan trọng nhất là nó không enforceable được. Thay vào đó là lint rule với error message hữu ích, bảo agent sửa root cause thật thay vì vá quanh nó. Nguyên tắc chung: mỗi lần sửa agent thì biến correction thành deterministic check, hoặc loại bỏ cả một lớp vấn đề bằng API design/architecture tốt hơn. Làm đủ nhiều thì dần dần chẳng còn gì để review nữa — và agent có thể tự merge phần lớn PR của mình.

**Review giờ là xem verification artifact, không phải xem diff.** Code review của team đã thu lại thành việc xem artifact kiểm chứng: video, screenshot, diagram, formal verification. Runtime verification — cho agent tự chạy code bằng tool mà developer dùng, như Chrome DevTools Protocol. Trong verification skill của team có "feature map" — như sitemap của mọi feature trong app từ góc nhìn người dùng — để agent không phải đoán khi bạn nói "cái thứ ở sidebar bên trái", và custom CLI trong skill để agent dùng lại cùng một driver mỗi lần, vừa tiết kiệm token vừa test được. Formal verification: team dùng TLA+ để model-check các user flow lớn như notifications đa thiết bị, đa nền tảng; dùng Lean để chứng minh thuật toán trong thư viện virtualization tự viết (không flicker/jitter); và mới bắt đầu property-based testing cho UI bằng thư viện Bombadil. Tất cả đều đã bắt được bug thật — nhưng cô nhấn mạnh formal verification "certainly not a silver bullet", chỉ là một layer nữa.

**Token giờ đổ vào verification.** Cô kể một tweet của một developer tên Cindy: 6 tháng trước cô ấy không tin agent vì bug tinh vi cứ bị merge; thứ còn thiếu là quy trình verification. 6 tháng sau, 70% token mỗi ngày của cô ấy đổ vào verification — và Lauren nói con số đó khớp với những gì cô thấy ở chính mình: phần lớn token của cô cũng đi vào verification. Không kỹ thuật nào trong số này là mới — TLA+, property-based testing, proof assistant, UI fuzzing đều có từ lâu; trước đây chúng đắt vì khó viết và khó maintain, còn agent cắt mạnh chi phí đó. Cô gọi đây là "golden age of software testing and verification": agent cho phép test mọi thứ ở mức độ mà trước đây không kinh tế. Cô còn làm skill "state chart" trong pstack để visualize state machine từ góc nhìn người dùng, review kèm video và screenshot cho dễ.

**Cái giá phải trả: 11.000 PR, revert ~0,5%, app nhanh hơn.** Tháng trước team ship 11.000 PR lên production; release bản stable mới khoảng mỗi ngày một lần; tháng 10 có khoảng 227 người contribute ít nhất một PR, nhiều người là casual/drive-by contributor ít context. Tỉ lệ PR bị revert không tăng mà còn giảm tương đối, giữ ổn định khoảng nửa phần trăm. Và điều cô thấy thú vị nhất: hiệu năng của Grok Bot không chỉ ổn định mà còn cải thiện trên nhiều chiều so với lúc launch — startup, typing, mở chat mới, chuyển chat đều nhanh hơn — dù nó vẫn là Electron app. Sau mỗi release, Grok Bot tự động mở một Cursor project để fuzz toàn bộ build bằng cách dùng app như người dùng thật, mở fix PR cho từng bug tìm được và auto-merge chúng — vì codebase đủ tốt nên PR "tend to just be good by default" và phần lớn product code không còn cần deep human review.

**Sửa inner loop trước, rồi mới automate.** Lời khuyên cuối: trước khi nhảy vào xây software factory và automate mọi thứ có thể, mỗi lần sửa agent hãy bắt đầu bằng việc cải thiện codebase — viết lint rule chặn anti-pattern mới, dọn cả pattern cũ — rồi làm cho verification story thật mạnh. Phần lớn công việc này vốn là prerequisite cho automation. "If your inner coding loop produces slop, then automating that loop just produces more slop" — và bạn phải ném thêm token vào vấn đề, rất tốn kém. Khi đã có nền tảng (codebase, static analysis, runtime và formal verification), nhiều thứ trở nên khả thi, và Grok Bot là cách xây outer loop trên đó: connectors, routines kích hoạt Cursor cloud agent, projects orchestrate hàng trăm, hàng nghìn agent.

Nhận xét thêm: talk này là bản cô đọng, nặng số liệu của cùng một stack mà note "Loops You Can Trust" trong kho kể dài hơn (cùng câu chuyện verification skill, feature map, Dune, comments ban) — đọc hai note cạnh nhau sẽ thấy talk tháng 11 là "kết quả" còn bài tháng 6 là "quá trình". Nhận xét thêm: kim tự tháp 4 tầng ở đây (codebase, static analysis, verification, prose) là cách khung khác với thang correction ladder 4 tầng trong post 16/10/2026 của chính tác giả — ở đó verification chưa tách thành tầng riêng. Hai cách khung cùng một thứ tự ưu tiên (sửa bằng code trước, prose sau cùng), không phải mâu thuẫn.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Đo baseline trước khi làm gì:** PR/ngày team đang review, tỉ lệ revert, thời gian review mỗi PR, hiệu năng app hiện tại. Không có baseline thì không biết investment có hiệu quả không.
- [ ] **Bước 2 — Mỗi lần sửa agent, biến correction thành check:** hỏi "làm sao để lần sau lỗi này không viết ra được nữa" — lint rule, API change, hoặc refactor architecture — thay vì thêm một dòng vào rules/agents.md.
- [ ] **Bước 3 — Dọn codebase trước khi scale agent:** xóa workaround, deprecated code và tech debt mà agent sẽ copy như pattern chuẩn; codebase phải ở trạng thái mà bạn vui lòng để agent copy.
- [ ] **Bước 4 — Cấm thứ cần nuance thay vì review từng trường hợp:** xác định pattern nào team hay dùng sai (kiểu useEffect) và cấm hẳn bằng lint, chỉ cho phép trong API đã kiểm soát.
- [ ] **Bước 5 — Tách ranh giới process bằng cấu trúc:** đặt tên thư mục rõ ràng theo boundary (kiểu Electron renderer/main) và cấm import chéo bằng dependency graph analyzer + lint rule.
- [ ] **Bước 6 — Cấm comment biện minh, thay bằng lint rule có ích:** comment giải thích vì sao workaround là "ổn" thì xóa; thay bằng lint rule mà error message chỉ thẳng cách sửa root cause.
- [ ] **Bước 7 — Xây verification skill trước khi automate:** feature map (sitemap feature từ góc nhìn người dùng) + CLI điều khiển app thật (Chrome DevTools Protocol) để agent tự chạy, tự đo, tự lấy bằng chứng.
- [ ] **Bước 8 — Review artifact trước, diff sau:** đòi video/screenshot/diagram/state chart chứng minh feature hoạt động và hiệu năng đạt bar; chỉ đọc diff khi artifact đã ổn.
- [ ] **Bước 9 — Thêm formal verification cho flow quan trọng:** TLA+ cho flow đa thiết bị/nền tảng, Lean cho thuật toán tự viết, property-based test cho UI — coi đó là một layer nữa, không phải silver bullet.
- [ ] **Bước 10 — Chỉ automate outer loop khi inner loop đã sạch:** khi PR mặc định đã tốt thì mới để agent tự fuzz, tự mở fix PR và auto-merge; automate loop slop chỉ cho ra slop nhanh hơn và tốn token hơn.

## 4. Giới hạn

- Không lấy được transcript nguyên văn từ chính YouTube: youtubetotranscript.com trả 429 ngày 01/12/2026 (đã thử lại, vẫn 429); youtube-distilled.com báo "Video not found" cho video này. Transcript dùng trong note là bản ASR của usetranscribe.io, đã đối chiếu toàn bộ với bản ASR thứ hai của withtranscript.ai và với ba nguồn thứ cấp đọc toàn văn (teamday.ai, pjfp.com, podwise.ai) — các con số và luận điểm chính khớp nhau ở mọi nguồn.
- Bản transcript ASR có lỗi nghe nhầm: "Brett Taylor" (người thật là Bret Taylor — pjfp.com viết đúng); "Grokbot/Grabot/Graph Bot/Gulp bot" đều là Grok Bot; "Dunanaps" là Dune; "SpaceX SI" là SpaceXSI. Note dùng tên đúng.
- "Cindy" — transcript chỉ nêu tên "Cindy", không có họ hay tên tài khoản — chưa xác minh danh tính đầy đủ; con số "70% daily tokens go into verification" là cô ấy tự báo cáo.
- Ngày đăng video 14/11/2026 lấy theo pjfp.com (published 2026-11-14T19:41:29Z) và teamday.ai (published 2026-11-14); ngày diễn ra summit chưa xác minh riêng. "Last month" trong talk hiểu là tháng 10/2026 theo ngày đăng.
- Mọi con số (3.000 PR cá nhân, 11.000 PR team, 227 contributors, revert ~0,5%, release ~mỗi ngày, 6 tháng xây dựng, 3 → 300 PR/ngày) đều là tự báo cáo của tác giả, chưa có kiểm chứng độc lập. pjfp.com lưu ý thêm: revert rate thấp một phần vì team fix-forward thay vì revert, nên tỉ lệ này một mình chưa chứng minh chất lượng — bằng chứng thuyết phục hơn là hiệu năng app cải thiện trong khi volume tăng.
- Chỉ đọc trực tiếp thumbnail của video; các slide khác trong talk chỉ biết qua lời thoại và mô tả chương của withtranscript/pjfp — không xem trực tiếp từng frame video.
- Talk gắn với bối cảnh Cursor/Grok Bot (Electron app, Dune là framework nội bộ); nguyên tắc chung dùng được cho mọi tool, nhưng Dune không phải mã nguồn mở và các skill/đường dẫn cụ thể gắn với Cursor.

## 5. Nguồn

- Talk gốc: https://www.youtube.com/watch?v=O_zcc6Xl12g — "All Code Is Slop (Except Mine)", Lauren Tan, AI Engineer Code Summit, đăng 14/11/2026, ~17 phút, kênh AI Engineer.
- Transcript (nguồn chính): https://www.usetranscribe.io/yt/O_zcc6Xl12g/code-quality-improvement — transcript ASR đầy đủ, đọc toàn văn ngày 01/12/2026 (youtubetotranscript.com trả 429; youtube-distilled.com báo "Video not found").
- Đối chiếu transcript: https://www.withtranscript.ai/video/O_zcc6Xl12g — transcript ASR đầy đủ, 5 chương, đọc toàn văn ngày 01/12/2026; https://ai.engineer/code/2026/talks/lauren-tan — transcript máy của ban tổ chức (talk bắt đầu 1:01:02 theo đồng hồ ghi hình).
- Đối chiếu thứ cấp: https://www.teamday.ai/ai/lauren-tan-spacexsi-grok-bot-11000-agent-prs-lint-rules (đăng 14/11/2026); https://pjfp.com/lauren-tan-grok-bot-ai-agents-code-quality-slop/ (đăng 14/11/2026, kèm chương theo timestamp và trích nguyên văn); https://podwise.ai/episodes/9471619.
- Bài liên quan cùng tác giả trong kho: "Loops You Can Trust" (cùng stack verification skill, feature map, Dune, comments ban — bản dài, kể quá trình), "The Complete Guide to pstack, Pt. 1" (xây verification skill bằng /create-verification-skill), "How I shipped 2,500 PRs last month" (bản kể gốc của cùng câu chuyện, với thang trust 5 tầng và bếp Michelin).
- Tài liệu nguồn biên soạn: `sources/all-code-is-slop-except-mine-lauren-tan-2026-11-14-source-material.txt` (22.085 byte — toàn văn transcript, đối chiếu 2 bản transcript + 3 nguồn thứ cấp, mô tả thumbnail, điểm chưa xác minh).
