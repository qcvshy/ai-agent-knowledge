---
title: "Agentic Engine Optimization (AEO)"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/agentic-engine-optimization/"
date_read: 2026-11-16
topic: spec-va-ke-hoach
source: addy-osmani
type: checklist
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Agentic Engine Optimization (AEO)

## 1. Tóm tắt

AI coding agent đọc tài liệu theo cách khác hẳn con người: nén nhiều trang navigation thành 1-2 HTTP request, bỏ qua mọi analytics client-side, và lặng lẽ bỏ qua hoặc bịa ra nội dung khi tài liệu quá nặng token, cấu trúc kém, hoặc bị `robots.txt` chặn nhầm. Bài viết định nghĩa Agentic Engine Optimization (AEO) — thực hành cấu trúc, định dạng và phục vụ nội dung kỹ thuật sao cho AI coding agent thực sự dùng được — và đưa ra một stack 6 lớp (từ `robots.txt`, `llms.txt`, `skill.md` tới token surfacing và nút "Copy for AI") cùng checklist audit và thứ tự triển khai.

## 2. Ý chính

**Bối cảnh và phạm vi.** Tác giả là Director tại Google Cloud AI và mở đầu bằng disclosure: team Lighthouse (Chrome) đã ship thử nghiệm kiểm tra `llms.txt`; team Google Search/Webmaster đã ra guidance riêng về SEO và AI agent, và Search **không** chính thức khuyến nghị `llms.txt` làm chuẩn. Quan điểm AEO trong bài nhắm tới đối tượng developer — nơi agent tiêu thụ docs ngày càng nhiều qua Claude Code, Gemini CLI, Cursor, Copilot — chứ không phải khuyến nghị Google-wide. Cần đọc bài với lens đó.

**Agent đọc docs khác con người như thế nào.** Người dùng: vào homepage docs, điều hướng, skim heading, đọc vài đoạn, chạy code sample, theo 2-3 link nội bộ, ở lại 4-8 phút — analytics ghi lại tất cả. Agent: nén navigation nhiều trang thành 1-2 HTTP request, nhận toàn bộ trang rồi đi tiếp; khái niệm "user journey" sụp đổ thành một server-side event duy nhất. Hệ quả thực tế: mọi analytics event client-side (scroll depth, time-on-page, click, hoàn thành tutorial) đều vô hình — agent bỏ qua tất cả. Một nghiên cứu được trích dẫn ("Developer Experience with AI Coding Agents", arXiv) phân tích HTTP traffic của 9 AI coding agent lớn (Claude Code, Cursor, Cline, Aider, VS Code, Junie...) và xác nhận pattern này.

**Dấu vân tay (fingerprint) của traffic AI.** Nghiên cứu trên cho bảng signature để nhận diện agent traffic trong server log: Aider — Headless Chromium (Playwright), on-demand GET, full Mozilla/Safari user-agent; Claude Code — Node.js/Axios, on-demand GET, `axios/1.8.4`; Cline — curl, GET + quét OpenAPI/Swagger, `curl/8.4.0`; Cursor — Node.js/got, HEAD probe rồi GET, `got (sindresorhus/got)`; Junie — curl, sequential multi-page GET, `curl/8.4.0`; OpenCode — Headless Chromium (Playwright), full Mozilla/Safari user-agent; VS Code — Electron/Chromium, Chromium-style kèm Electron markers; Windsurf — Go/Colly, `colly`. Ngoài coding agent, các AI assistant web (ChatGPT, Claude, Gemini, Perplexity) cũng tạo fingerprint riêng khi user chia sẻ URL trong chat. Biết các signature này thì có thể segment AI traffic trong analytics — tác giả cho biết đã ngạc nhiên vì lượng traffic đó trong log của chính mình.

**Vấn đề token: docs có thể vô hình với agent.** Đây là phần tác giả cho là bị đánh giá thấp nhất: agent không có context vô hạn; giới hạn thực tế phổ biến 100K–200K token, và context management là ràng buộc chủ động trong mọi task. Ví dụ cụ thể từ nghiên cứu: Cisco Secure Firewall Management Center REST API Quick Start Guide (Version 10.0) nặng **193.217 token** — gần 718.000 ký tự — một tài liệu duy nhất đã đe dọa nuốt trọn hoặc vượt quá toàn bộ context khả dụng của hầu hết agent. Khi agent gặp tài liệu quá dài, một trong các điều sau xảy ra — không điều nào tốt: truncate lặng lẽ (cắt mất thông tin quan trọng), bỏ qua tài liệu để chọn cái ngắn hơn, thử chunking (thêm latency và bề mặt lỗi), hoặc fallback về parametric knowledge — tức bịa ra. Kết luận: **token count giờ là documentation metric hạng nhất**; không track token count từng trang docs là bỏ lỡ tín hiệu agent dùng để quyết định có đọc nội dung hay không. **Mục tiêu token thực tế (hướng dẫn thô):** quick start / getting started < 15.000 token; từng trang API reference < 25.000 token; full API reference thì chunk theo resource/endpoint, không theo product; conceptual guide < 20.000 token, link tới chi tiết thay vì nhúng vào.

**AEO stack — 6 lớp, từ nền tới bề mặt:**
- **Lớp 1 — Access control (`robots.txt`).** Đây là điểm dừng đầu tiên của agent: trước khi fetch, nhiều agent kiểm tra `robots.txt`. Một `robots.txt` cấu hình sai chặn AI crawler sẽ âm thầm từ chối agent truy cập docs hoàn toàn — không traffic, không lỗi, không dấu hiệu. Tác giả đã thấy team bị vấp mà không hề biết docs của mình vô hình với agent. Bước thực tế: audit `robots.txt` xem có chặn nhầm AI user-agent không; cân nhắc cho phép tường minh các pattern crawler AI nổi tiếng (Anthropic, OpenAI, Google, Perplexity); nếu cần kiểm soát tinh hơn, xem spec mới nổi `agent-permissions.json` — khai báo được interaction tự động nào được phép, rate limit, endpoint ưu tiên...
- **Lớp 2 — Discovery qua `llms.txt`.** Coi `llms.txt` như sitemap cho AI agent: file Markdown phẳng tại `yourdomain.com/llms.txt`, là thư mục có cấu trúc của toàn bộ documentation kèm mô tả, để agent biết cái gì liên quan mà không phải crawl cả site. `llms.txt` tốt: mô tả nói agent sẽ *tìm thấy gì*, không chỉ tên trang; kèm token count từng trang khi hữu ích; tổ chức theo task, không theo product hierarchy; bản thân file dưới 5.000 token.
- **Lớp 3 — Capability signaling qua `skill.md`.** `llms.txt` nói agent *ở đâu có gì*; `skill.md` nói sản phẩm *làm được gì*. Thay vì agent phải suy ra capability từ prose, `skill.md` khai báo chúng — map ý định tới endpoint và resource. Một `skill.md` cho auth service gồm: name/description, danh sách việc làm được (OAuth 2.0, phát hành/validate JWT, quản lý session...), required inputs (client ID/secret, redirect URI, scopes), constraints (rate limit 1.000 token request/phút/app, access token 1 giờ, refresh token 30 ngày, PKCE bắt buộc cho public client), và key documentation links. Nhờ đó agent quyết định được API có đáp ứng được ý định của user hay không *trước khi* đốt context budget đọc full.
- **Lớp 4 — Content formatting cho agent parsing.** Phục vụ Markdown, không chỉ HTML (nhiều platform cho truy cập Markdown thô bằng cách thêm `.md` vào URL hoặc query param — cần làm cho agent phát hiện được; Markdown tốn token ít hơn hẳn HTML vì không có tag noise, navigation chrome, footer). Cấu trúc để scan, không để đọc tuyến tính: heading hierarchy nhất quán (H1 → H2 → H3, không nhảy cấp), mở đầu mỗi section bằng outcome thay vì background, đặt code example ngay sau claim nó minh họa, dùng table cho parameter reference (nén tốt hơn prose list). Loại bỏ navigation noise (sidebar, breadcrumb, footer link) khỏi nội dung parse được. Front-load: 500 token đầu của mọi trang phải trả lời "đây là cái gì, làm được gì, cần gì để bắt đầu".
- **Lớp 5 — Token surfacing.** Hiển thị token count trên trang docs, lý tưởng là cả trong `llms.txt` và trên chính trang (metadata hoặc page header). Agent nhờ đó quyết định thông minh: "trang này 8K token — nhét trọn vào context được", "trang này 150K — chỉ fetch section liên quan", "trang này vượt context window — dùng summary từ llms.txt". Triển khai đơn giản: đếm ký tự server-side, chia cho ~4 để ước lượng token, expose qua meta tag hoặc HTTP response header.
- **Lớp 6 — "Copy for AI".** Nút UX bridge: developer đang làm việc trong IDE với AI assistant muốn đưa docs vào context thì hiện phải copy-paste từ HTML render — kèm navigation noise, footer, tất cả. Nút "Copy for AI" copy Markdown sạch vào clipboard là việc nhỏ nhưng cải thiện rõ chất lượng context agent nhận được. Anthropic, Cloudflare và các bên khác đã ship biến thể của nó; low effort, high signal.

**`AGENTS.md`: default mới nổi.** Như `README.md` là entry point mặc định cho developer người khám phá repo, `AGENTS.md` đang trở thành entry point cho AI agent: coding agent mở project thì tìm `AGENTS.md` ở root và nạp instruction vào mọi task sau đó. Một `AGENTS.md` tốt gồm: cấu trúc project và vị trí file quan trọng, link trực tiếp tới API/service docs liên quan, dev sandbox và test environment sẵn có, rate limit và constraint agent cần biết, pattern và convention ưa thích của codebase, link tới MCP server nếu có. Cisco DevNet đã dùng làm file mặc định trong GitHub template cho open-source project — project mới tạo ra đã có `AGENTS.md` pre-populated với nội dung riêng, link OpenAPI docs, DevNet sandbox và test environment.

**Giám sát AI referral traffic.** Các nguồn referral đáng theo dõi: `labs.perplexity.ai/referral`, `chatgpt.com/(none)`, `chatgpt.com/organic`, `link.edgepilot.com/referral`, `platform.openai.com/referral`, `perplexity/(not set)`, `claude.ai/referral`, `copilot.microsoft.com/referral`, `gemini.google.com/referral`. Đồng thời monitor HTTP fingerprint đã nêu (`axios/1.8.4`, `curl/8.4.0`, `got (sindresorhus/got)`, `colly`) để bắt direct agent traffic không có referrer. Xây segment AI traffic đúng cách cho leading indicator xem công việc AEO có tạo khác biệt không.

**Hàm ý rộng hơn cho developer experience.** Hầu hết giả định thiết kế portal cho người đều gãy trong thế giới agent-heavy: visual hierarchy trở nên vô nghĩa (agent đọc text, không đọc layout); progressive disclosure thành chướng ngại (agent muốn mọi thứ cùng lúc); interactive example mất giá trị trừ khi có static/API equivalent; user journey sụp đổ (tutorial nhiều chương thành một lần load context). Điều đó không có nghĩa human-centered design hết quan trọng — con người vẫn đọc docs, nhưng ngày càng đọc *bên trong context của AI assistant* — nghĩa là agent thường là consumer trực tiếp, dù con người là người hưởng lợi cuối cùng. Tài liệu tốt nhất sắp tới phải phục vụ cả hai đối tượng: scannable và cấu trúc tốt cho người, machine-readable và token-efficient cho agent.

**AEO audit checklist (từ bài gốc, rút gọn thành tiêu chí thoát):** Discovery — `llms.txt` tồn tại ở root với index có cấu trúc; `robots.txt` không chặn nhầm AI user-agent; `agent-permissions.json` định nghĩa access rule; `AGENTS.md` tồn tại trong repo và link tới docs liên quan. Content structure — trang docs có bản Markdown sạch; mỗi trang mở đầu bằng outcome statement rõ ràng trong 200 từ đầu; heading nhất quán và đúng hierarchy; code example theo ngay sau prose mô tả; parameter reference dùng table. Token economics — token count được track cho từng trang; không trang nào vượt 30.000 token nếu không có chunking strategy; token count expose trong `llms.txt` và dạng page metadata. Capability signaling — `skill.md` mô tả service/API *làm được gì*; mỗi skill gồm capability, required input, constraint, key doc link; có MCP server nếu phù hợp. Analytics — AI referral source đã segment; server log monitor fingerprint AI agent; có baseline tỉ lệ AI vs human traffic. UX bridge — có nút "Copy for AI"; Markdown source truy cập được qua URL convention (ví dụ thêm `.md`).

**Thứ tự bắt đầu (tác giả khuyến nghị):** 1. Audit `robots.txt` (10 phút, ngăn agent bị khóa lặng lẽ). 2. Thêm `llms.txt` (vài giờ, tăng discoverability ngay). 3. Đo và hiển thị token count (một weekend, leverage cao). 4. Viết `skill.md` cho top 3 API (bắt đầu từ API agent hay chạm tới nhất). 5. Thêm nút "Copy for AI" (low effort, high signal). 6. Thiết lập AI traffic monitoring (cho dữ liệu để justify mọi thứ còn lại).

Nhận xét thêm: bài viết thừa nhận `llms.txt` chưa phải chuẩn được Google Search chính thức khuyến nghị — giá trị của nó nằm ở đối tượng developer-facing docs, không nên coi là best practice SEO chung cho open web. Nhận xét thêm: các ngưỡng token (15K/25K/30K) là hướng dẫn thô của tác giả dựa trên giới hạn context 100K–200K hiện tại; khi context window của agent tăng lên, ngưỡng này sẽ lỗi thời và cần hiệu chỉnh lại.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Audit `robots.txt` (10 phút):** kiểm tra có chặn nhầm AI crawler user-agent không; cho phép tường minh các crawler AI nổi tiếng; xác minh bằng cách fetch một trang docs qua một agent thật và xem có bị chặn không.
- [ ] **Bước 2 — Thêm `llms.txt`:** tạo file tại domain root, tổ chức theo task (không theo product hierarchy), mỗi mục kèm mô tả "tìm thấy gì" và token count; giữ toàn bộ file dưới 5.000 token.
- [ ] **Bước 3 — Đo và hiển thị token count:** đếm ký tự server-side, chia ~4 để ước lượng token cho từng trang docs; expose trong `llms.txt` và dạng meta tag hoặc HTTP header; đặt cảnh báo khi trang vượt 30.000 token mà chưa có chunking strategy.
- [ ] **Bước 4 — Chunk trang quá nặng:** với trang vượt 25.000 token (API reference) hoặc 15.000 token (quick start), tách theo resource/endpoint hoặc tách conceptual guide thành trang chi tiết link tới, không nhúng hết vào một trang.
- [ ] **Bước 5 — Viết `skill.md` cho top 3 API:** mỗi skill ghi capability (làm được gì), required inputs, constraints (rate limit, token expiry), và key doc links; kiểm chứng bằng cách hỏi agent "API này có làm được X không?" và xem nó trả lời đúng không trước khi đọc full docs.
- [ ] **Bước 6 — Dọn nội dung cho agent parse:** đảm bảo có bản Markdown sạch (thêm `.md` vào URL), heading H1 → H2 → H3 không nhảy cấp, code example ngay sau claim, parameter reference dùng table, 500 token đầu trả lời "đây là gì, làm được gì, cần gì để bắt đầu".
- [ ] **Bước 7 — Thêm nút "Copy for AI":** copy Markdown sạch vào clipboard, không kèm navigation noise hay footer.
- [ ] **Bước 8 — Viết `AGENTS.md` cho repo:** gồm cấu trúc project, link docs liên quan, sandbox/test environment, rate limit, convention ưa thích, link MCP server nếu có.
- [ ] **Bước 9 — Thiết lập AI traffic monitoring:** segment AI referral source trong analytics (danh sách ở mục 2), monitor server log theo HTTP fingerprint (`axios/1.8.4`, `curl/8.4.0`, `got`, `colly`), lập baseline tỉ lệ AI vs human traffic trước khi đo hiệu quả.
- [ ] **Bước 10 — Chạy audit checklist đầy đủ:** đối chiếu từng mục trong AEO audit checklist ở mục 2; mục nào chưa đạt thì đưa vào backlog theo thứ tự ưu tiên ở "Thứ tự bắt đầu".

## 4. Giới hạn

- `llms.txt` là convention mới nổi, không phải chuẩn chính thức: Google Search không khuyến nghị nó làm chuẩn; giá trị của bài nằm ở developer-facing docs, không áp dụng nguyên xi cho SEO web mở.
- Các ngưỡng token là hướng dẫn thô gắn với giới hạn context 100K–200K tại thời điểm bài viết (04/2026); khi model context tăng, ngưỡng cần hiệu chỉnh lại.
- Bảng fingerprint HTTP dựa trên nghiên cứu "Developer Experience with AI Coding Agents" — user-agent và runtime của tool có thể đổi theo phiên bản, nên signature cần kiểm tra lại định kỳ thay vì hard-code vĩnh viễn.
- Bài viết tập trung vào docs công khai cho developer; docs nội bộ, docs sau auth, hoặc API không công khai sẽ cần thêm lớp access control mà bài không đi sâu.
- Tác giả có phát hành tool audit `agentic-seo` trên GitHub (được nhắc trong bài) — đó là tool của chính tác giả, nên phần giới thiệu tool mang tính tự quảng bá.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/agentic-engine-optimization/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-04-11
- Nghiên cứu được trích dẫn trong bài: "Developer Experience with AI Coding Agents" (arXiv) — phân tích HTTP traffic của 9 AI coding agent.
- Tool audit của tác giả: agentic-seo (GitHub).
