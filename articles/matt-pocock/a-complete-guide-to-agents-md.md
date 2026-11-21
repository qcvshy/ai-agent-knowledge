---
title: "A Complete Guide To AGENTS.md"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/a-complete-guide-to-agents-md"
date_read: 2026-11-21
topic: loop-va-dieu-phoi
source: matt-pocock
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# A Complete Guide To AGENTS.md

## 1. Tóm tắt

Bài viết trên AI Hero của Matt Pocock (đăng 18/01/2026) hướng dẫn cách viết file `AGENTS.md` — file Markdown check vào Git để tùy chỉnh cách AI coding agent hành xử trong repo, nằm ngay dưới system prompt trong lịch sử hội thoại. Luận điểm trung tâm: file `AGENTS.md` lý tưởng nên **càng nhỏ càng tốt**, vì mỗi token trong đó bị load lại ở **mọi request** và ăn vào "instruction budget" hữu hạn của model; mọi thứ khác nên sống ở nơi khác và được trỏ tới bằng **progressive disclosure** — agent chỉ load đúng thứ nó cần, đúng lúc cần. Bài viết giải thích vì sao `AGENTS.md` cứ phình to thành "ball of mud" (vòng lặp: agent làm điều không thích → thêm rule cấm → lặp lại hàng trăm lần), vì sao không bao giờ dùng script tự sinh `AGENTS.md`, và đưa ra công thức tối thiểu cho file root (một câu mô tả project, package manager nếu không phải npm, lệnh build/typecheck nếu không chuẩn), cách tách rules theo domain ra file riêng, cách lồng `AGENTS.md` theo thư mục cho monorepo, và một prompt copy-paste để nhờ agent refactor file hiện có theo nguyên tắc này.

## 2. Ý chính

**AGENTS.md là gì và nằm ở đâu.** Một file Markdown check vào Git, tùy chỉnh cách AI coding agent hành xử trong repo. Nó ngồi ngay dưới system prompt trong conversation history — tức là lớp cấu hình nằm giữa chỉ dẫn gốc của agent và codebase thật. File chứa hai loại hướng dẫn: **personal scope** (phong cách commit, coding pattern ưa thích) và **project scope** (project làm gì, dùng package manager nào, quyết định kiến trúc). Đây là open standard được nhiều — nhưng không phải tất cả — tool hỗ trợ. Ngoại lệ đáng chú ý: Claude Code không dùng `AGENTS.md` mà dùng `CLAUDE.md`; có thể symlink hai file để mọi tool hoạt động giống nhau (`ln -s AGENTS.md CLAUDE.md`).

**Vì sao AGENTS.md phình to thành ball of mud.** Có một vòng feedback tự nhiên khiến file lớn lên nguy hiểm: (1) agent làm điều mình không thích, (2) mình thêm rule để cấm, (3) lặp lại hàng trăm lần trong nhiều tháng, (4) file thành "ball of mud". Nhiều dev khác nhau thêm ý kiến mâu thuẫn, không ai làm một vòng rà soát phong cách toàn diện. Kết quả là một mớ hỗn độn khó bảo trì, thực sự làm giảm hiệu năng của agent.

**Đừng bao giờ tự sinh AGENTS.md.** Một thủ phạm khác: file `AGENTS.md` tự động sinh ra. Tác giả khuyên không bao giờ dùng initialization script (như `/init`) để tự sinh file này — chúng nhồi vào file những thứ "hữu ích cho hầu hết trường hợp" nhưng lẽ ra nên được progressive disclosure. File sinh ra ưu tiên tính toàn diện hơn tính kiềm chế.

**Instruction budget: giới hạn cứng của model.** Trích Kyle (Humanlayer): LLM frontier có tư duy (thinking) tuân theo được khoảng **150–200 instruction** với độ nhất quán hợp lý; model nhỏ hơn theo được ít instruction hơn, và model không suy nghĩ theo được ít hơn model có suy nghĩ. Mọi token trong `AGENTS.md` đều được load ở **mọi request**, dù có liên quan hay không — nên đây là bài toán ngân sách cứng. Bảng tác động: file nhỏ, tập trung → còn nhiều token cho instruction theo từng task; file lớn, phình to → ít token cho việc thật, agent bị rối; instruction không liên quan → vừa lãng phí token vừa làm agent mất tập trung. Kết luận: **file AGENTS.md lý tưởng nên càng nhỏ càng tốt.**

**Staleness: tài liệu cũ đầu độc context của agent.** Tài liệu lỗi thời nhanh. Với dev con người, doc cũ gây khó chịu nhưng con người có đủ trí nhớ tích hợp để hoài nghi doc xấu; với AI agent — đọc documentation ở mọi request — thông tin cũ **actively poisons the context** (chủ động đầu độc context). Nguy hiểm nhất là document cấu trúc filesystem: đường dẫn file thay đổi liên tục; nếu `AGENTS.md` ghi "authentication logic lives in `src/auth/handlers.ts`" mà file đó đã đổi tên hay dời chỗ, agent sẽ tự tin tìm sai chỗ. Thay vì document cấu trúc, hãy mô tả **capabilities** — gợi ý mọi thứ *có thể* ở đâu và hình dạng tổng thể của project, để agent tự sinh documentation just-in-time trong lúc lập kế hoạch. Khái niệm domain (như "organization" vs "group" vs "workspace") ổn định hơn đường dẫn file nên an toàn hơn để document — nhưng ngay cả chúng cũng có thể drift trong codebase được AI hỗ trợ thay đổi nhanh. Giữ một "light touch".

**Công thức tối thiểu cho root AGENTS.md: chỉ 3 thứ.** Hãy tàn nhẫn với những gì cho vào đây — đây là mức tối thiểu tuyệt đối: (1) **một câu mô tả project** (đóng vai trò như role-based prompt, ví dụ "This is a React component library for accessible data visualization." — câu này neo mọi quyết định của agent); (2) **package manager** (nếu không phải npm — ví dụ "This project uses pnpm workspaces.", nếu không agent sẽ mặc định dùng npm và sinh lệnh sai; `corepack` cũng tốt để hệ thống tự xử lý cảnh báo); (3) **lệnh build/typecheck** (nếu không chuẩn). "That's honestly it. Everything else should go elsewhere."

**Progressive disclosure: tách rules theo domain ra file riêng.** Thay vì nhồi mọi thứ vào `AGENTS.md`, hãy cho agent chỉ thứ nó cần ngay lúc đó và trỏ tới tài nguyên khác khi cần. Agent rất nhanh trong việc điều hướng hệ thống documentation phân tầng và đủ hiểu context để tìm thứ cần. Ví dụ: thay vì liệt kê "Always use const instead of let. Never use var. Use interface instead of type..." trong `AGENTS.md`, chỉ viết một dòng trỏ nhẹ, không "always", không viết hoa ép buộc: "For TypeScript conventions, see docs/TYPESCRIPT.md". Lợi ích: rule TypeScript chỉ load khi agent viết TypeScript; task khác (debug CSS, quản lý dependency) không tốn token; file giữ được sự tập trung và portable khi model thay đổi. **Lồng progressive disclosure sâu hơn:** `docs/TYPESCRIPT.md` có thể trỏ tới `docs/TESTING.md`, tạo thành cây tài nguyên khám phá được (`docs/` → TYPESCRIPT.md → TESTING.md → BUILD.md…), thậm chí link tới tài nguyên ngoài như Prisma hay Next.js docs — agent điều hướng các hệ thống phân tầng này hiệu quả. **Agent skills** cũng là một dạng progressive disclosure: agent chỉ kéo kiến thức vào khi cần.

**AGENTS.md lồng nhau cho monorepo.** Không giới hạn ở một file root — có thể đặt `AGENTS.md` ở subdirectory và chúng **merge với root**. Root chứa mục đích monorepo, cách điều hướng package, tool dùng chung (pnpm workspaces); mỗi package chứa mục đích riêng, tech stack riêng, convention riêng (ví dụ `packages/api/AGENTS.md`: "This package is a Node.js GraphQL API using Prisma. Follow docs/API_CONVENTIONS.md for API design patterns."). Cảnh báo: **đừng overload bất kỳ tầng nào** — agent nhìn thấy tất cả các file `AGENTS.md` đã merge trong context; giữ mỗi tầng tập trung vào thứ liên quan tới phạm vi của nó.

**Prompt refactor có sẵn (copy-paste cho agent).** Khi file đã phình to, nhờ agent refactor theo 5 bước: (1) **tìm mâu thuẫn** — xác định instruction nào xung đột nhau, hỏi người dùng giữ bản nào; (2) **trích essentials** — chỉ thứ thuộc về root AGENTS.md (câu mô tả, package manager, lệnh build/typecheck không chuẩn, thứ thực sự liên quan tới mọi task); (3) **nhóm phần còn lại** thành từng nhóm logic (TypeScript conventions, testing, API design, Git workflow) và tạo file Markdown riêng cho mỗi nhóm; (4) **tạo cấu trúc file** — root AGENTS.md tối thiểu với link tới các file riêng + từng file riêng + cấu trúc thư mục `docs/` đề xuất; (5) **đánh dấu để xóa** những instruction thừa (agent đã biết), quá mơ hồ, hoặc quá hiển nhiên ("write clean code").

**Quyết định "cái này thuộc về đâu" — bảng tra nhanh.** Root `AGENTS.md`: thứ liên quan tới mọi task trong repo. File riêng: thứ liên quan tới một domain (TypeScript, testing...). Cây documentation lồng nhau: thứ có thể tổ chức theo tầng. Kết luận của bài: file `AGENTS.md` lý tưởng nhỏ, tập trung, trỏ đi nơi khác — cho agent vừa đủ context để bắt đầu làm việc, kèm breadcrumb tới hướng dẫn chi tiết hơn; mọi thứ còn lại sống trong progressive disclosure (file riêng, cây `AGENTS.md` lồng nhau, hoặc skill). Như vậy instruction budget hiệu quả, agent tập trung, và setup bền vững khi tool và best practice thay đổi.

Nhận xét thêm: bài này là "bản vận hành" của nguyên tắc instruction budget mà nhiều bài khác chỉ nhắc qua — nó cho con số cụ thể (~150–200 instructions) và một công thức tối thiểu có thể kiểm chứng được (đếm xem root AGENTS.md của mình có vượt quá 3 mục essentials không). Nhận xét thêm: ý "đừng document cấu trúc filesystem, hãy mô tả capabilities" cũng là cùng một nguyên tắc với lời khuyên trong note "Skills for Real Engineers" — đừng ghi file path hay code snippet vào spec vì sẽ lỗi thời nhanh; cả hai đều xuất phát từ việc context của agent bị "đầu độc" bởi thông tin cũ.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Kiểm tra root AGENTS.md hiện tại có vượt quá 3 mục essentials không:** một câu mô tả project, package manager (nếu không phải npm), lệnh build/typecheck (nếu không chuẩn) — mọi thứ khác là ứng viên để dời đi.
- [ ] **Bước 2 — Dời rules theo domain ra file riêng và trỏ nhẹ tới chúng:** thay vì "Always use const instead of let...", chỉ viết "For TypeScript conventions, see docs/TYPESCRIPT.md" — không "always", không viết hoa ép buộc; để rule chỉ load khi agent làm việc trong domain đó.
- [ ] **Bước 3 — Xây cây progressive disclosure:** cho `docs/TYPESCRIPT.md` trỏ tới `docs/TESTING.md`, `docs/BUILD.md`... tạo thành cây tài nguyên khám phá được; có thể link cả tài nguyên ngoài (Prisma, Next.js docs).
- [ ] **Bước 4 — Với monorepo, dùng AGENTS.md lồng nhau:** root giữ mục đích chung + cách điều hướng package + tool dùng chung; mỗi package giữ mục đích và convention riêng; đừng overload bất kỳ tầng nào vì agent thấy tất cả các file đã merge.
- [ ] **Bước 5 — Không bao giờ dùng script tự sinh AGENTS.md (như `/init`):** file sinh ra ưu tiên toàn diện hơn kiềm chế; viết tay file tối thiểu rồi để agent tự khám phá phần còn lại qua progressive disclosure.
- [ ] **Bước 6 — Khi file đã phình to, dùng prompt refactor 5 bước trong bài:** tìm mâu thuẫn (hỏi người dùng giữ bản nào) → trích essentials → nhóm phần còn lại thành file riêng → tạo cấu trúc file → đánh dấu xóa instruction thừa/mơ hồ/hiển nhiên; và từ nay về sau, mỗi lần định thêm thứ gì vào AGENTS.md, hỏi trước "nó thuộc về đâu" theo bảng tra nhanh.

## 4. Giới hạn

- Con số "150–200 instructions" là trích dẫn từ bài viết của Kyle (Humanlayer), không phải kết quả đo đạc của chính tác giả — và là con số cho "frontier thinking LLMs" tại thời điểm viết; model mới hơn, context window lớn hơn có thể làm con số này lỗi thời, nên dùng như nguyên tắc định hướng (giữ file nhỏ) thay vì ngưỡng cứng.
- Bài viết giả định agent đọc `AGENTS.md` ở mọi request và các tool hỗ trợ progressive disclosure qua file Markdown/link — với tool không hỗ trợ `AGENTS.md` (Claude Code dùng `CLAUDE.md`) cần symlink; với tool không follow link trong file thì cây documentation có thể không được điều hướng như kỳ vọng.
- "Một câu mô tả project" là mức tối thiểu theo tác giả, nhưng với repo có nhiều quy ước bắt buộc (compliance, security) thì root file có thể cần nhiều hơn 3 mục — công thức tối thiểu là điểm khởi đầu, không phải giới hạn cứng.
- Bài viết không có hình/diagram: toàn bộ nội dung là text, code block và bảng — không có hình nào để nhúng hay mô tả.
- Bài đăng 18/01/2026, khá mới; các tool và chuẩn (AGENTS.md, CLAUDE.md) vẫn đang biến động — kiểm tra lại hỗ trợ của tool mình dùng trước khi áp dụng symlink hay cấu trúc lồng nhau.

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/a-complete-guide-to-agents-md — đăng 18/01/2026. Đọc toàn văn ngày 21/11/2026 (291 dòng, gồm text, code block và bảng; không có hình/diagram trong bài).
- Khái niệm "instruction budget" và con số ~150–200 instructions được trích từ bài viết của Kyle tại Humanlayer (link trong bài gốc: www.humanlayer.dev) — note này không đọc trực tiếp bài của Humanlayer, chỉ dùng con số như tác giả trích dẫn.
- Bài liên quan cùng tác giả trong kho: "Skills for Real Engineers" (bộ skill chạy trên nền AGENTS.md tối thiểu này — agent skills là một dạng progressive disclosure), "Cursor Rules for Better AI Development" (rules kiểu này nên sống ở file riêng được AGENTS.md trỏ tới, đúng như bài này khuyên).
