---
title: "The Home Repo Pattern"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/the-home-repo-pattern"
date_read: 2026-11-28
topic: agent-skills
source: matt-pocock
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# The Home Repo Pattern

## 1. Tóm tắt

Bài viết trên aihero.dev (12/11/2026) mô tả Home Repo Pattern: một repository duy nhất giữ skills dùng chung, AGENTS.md và shared docs của bạn, và trỏ tới mọi repo khác của bạn. Bạn chạy agent từ trong Home Repo, không phải từ trong một repo lẻ; AGENTS.md của nó chứa một pointer (dòng trỏ) cho mỗi repo khác, để agent mở hoặc clone repo đó khi cần. Bài viết cho sẵn một setup prompt dài để paste vào session mới: agent tự kiểm kê repos và shared material, grill bạn theo từng vòng, và không thay đổi gì cho tới khi bạn duyệt plan. Đây là đáp án của tác giả cho vấn đề quen thuộc: project trải dài nhiều repo, agent bắt đầu trong một repo thì chỉ thấy repo đó, mỗi repo giữ một bản copy skills và setup riêng, các bản copy trôi lệch nhau, và plan một feature xuyên repo thì làm việc mà không có toàn cảnh.

## 2. Ý chính

**1. Home Repo là một repo giữ shared material và trỏ tới mọi repo khác.** Một Home Repo giữ skills bạn dùng xuyên repo, AGENTS.md với pointer tới từng repo, steering files và shared docs (coding standards, glossary, quyết định ảnh hưởng toàn hệ thống). Bạn chạy agent trong Home Repo. AGENTS.md của nó giữ một navigation pointer cho mỗi repo khác, để agent mở hoặc clone repo đó khi cần. Sơ đồ trong bài: `acme/home` (gắn badge Skills và Tooling) với mũi tên trỏ tới `acme/storefront`, `acme/payments-api`, `acme/admin-dashboard` và "20 more repos...".

**2. Ba thứ bạn được: một chỗ cho steering files và tooling, một chỗ chạy mọi agent, và thay đổi quét qua nhiều repo từ một session.** Đó là ba lợi ích bài viết liệt kê. Khi project trải dài nhiều repo, agent bắt đầu trong một repo chỉ thấy repo đó; mỗi repo cuối cùng có bản copy skills và setup riêng, các bản copy trôi lệch nhau, và plan feature xuyên repo thì làm việc mà không có toàn cảnh. Home Repo cho agent một bản đồ của toàn hệ thống thay vì một góc riêng lẻ.

**3. Cái gì vào Home Repo, cái gì ở lại từng repo.** Vào Home Repo: skills dùng xuyên repo; AGENTS.md với pointers; steering files; shared docs như coding standards, glossary, quyết định toàn hệ thống — coding standards là doc đầu tiên đáng share vì một bộ chuẩn chung chuyển được qua mọi project; Home Repo còn có thể giữ một wiki nhỏ bằng Markdown và tooling. Ở lại từng repo: bất cứ thứ gì chỉ đúng với repo đó — AGENTS.md riêng của nó, build và test commands, docs riêng của repo. Code ở nguyên chỗ cũ, mỗi repo giữ history, remote và issue tracker của nó.

**4. Vì sao là một repo, không phải `~/.claude/skills`.** Thư mục user-level là giải pháp tạm cho tới khi mọi người dùng cùng skills, giữ trong project. Home Repo là một project: skills của nó được version bằng git, và một team có thể share nó. Với team, Home Repo là thứ bạn share, và mọi người chạy agent trong đó.

**5. AGENTS.md hay CLAUDE.md — đặt pointers vào file mà harness của bạn load.** Bài viết dùng AGENTS.md. Đặt pointers vào file nào harness của bạn load lúc bắt đầu session — Claude Code load CLAUDE.md. Nếu harness load file khác, thêm file đó như một dòng pointer tới AGENTS.md.

**6. Pointer là một dòng: tên, nó là gì, đường dẫn local, clone từ đâu nếu thiếu.** Mỗi pointer là một context pointer — một dòng nêu tên repo, nó nằm đâu trên disk, và clone từ đâu nếu chưa có. Ví dụ: `Storefront (Next.js app): ~/repos/acme/storefront. Clone from git@github.com:acme/storefront.git if missing.` Thêm hint khi repo cần: `Payments API: ~/repos/acme/payments-api. Read its AGENTS.md before changing it.` Agent dùng bản copy đã có trên disk nếu pointer trỏ đúng chỗ, chưa có thì clone về đó; có setup clone các repo vào trong Home Repo rồi gitignore chúng.

**7. Setup prompt: agent tự kiểm kê, grill theo vòng, chỉ đọc cho tới khi bạn duyệt plan.** Paste prompt vào session mới, bắt đầu trong thư mục chứa các repo. Luật làm việc trong prompt: agent tự tra mọi fact (filesystem, git, `gh`), dùng subagents cho tìm kiếm rộng, chỉ mang quyết định tới cho bạn; đặt quyết định theo từng vòng, đánh số từng câu, đưa đáp án đề xuất và viết sao cho "yes" là chấp nhận; câu hỏi phụ thuộc vào câu còn mở thì chờ vòng sau; cho tới khi bạn duyệt plan ở Step 3 thì chỉ đọc; secret ở nguyên chỗ cũ — không đọc `.env` và file secret khác.

**8. Step 1 — kiểm kê repos.** Tìm mọi git repo dưới home directory, bỏ qua dependency folders. Với mỗi repo, ghi path, remote, visibility (public hay private) và ngày commit cuối. Vòng hỏi đầu tiên: Home Repo trỏ tới repo nào (đề xuất repo có commit gần đây); nó ở đâu, mới hay repo có sẵn (đề xuất repo private mới nằm cạnh các repo khác); cá nhân hay share với team; harness load file nào lúc bắt đầu session (AGENTS.md, CLAUDE.md hay cả hai — đề xuất theo setup hiện tại). Xong khi mọi repo tìm được đều được đánh dấu in hay out, và ba câu còn lại đã trả lời.

**9. Step 2 — kiểm kê shared material, xếp vào đúng một trong bốn bucket.** Quét các repo đã chọn và thư mục skill ở user-level (như `~/.claude/skills`), liệt kê mọi skill (thư mục có SKILL.md), mọi AGENTS.md và CLAUDE.md, và mọi doc viết cho agent: coding standards, glossaries, ADRs. Xếp mỗi item vào một bucket: shared (đúng xuyên repo); duplicate (cùng item ở nhiều chỗ — diff các bản copy và đánh dấu bản mới nhất); repo-specific (về code, commands hay domain của một repo); installed (từ skills repo công khai hay marketplace). Xong khi mọi item nằm trong đúng một bucket.

**10. Step 3 — đồng ý plan: một bảng và một AGENTS.md.** Hiện bảng liệt kê mọi item, nó đang ở đâu, và đích của nó: shared và duplicate chuyển vào Home Repo, một bản copy, phiên bản mới nhất; repo-specific ở lại repo của nó; installed ở nguyên chỗ cài. Dưới bảng, hiện AGENTS.md của Home Repo: intro ngắn, rồi section "Other Repos" với một pointer mỗi repo. Quá khoảng 20 repo thì gom pointers thành một file mỗi area rồi trỏ tới các file đó. Giải quyết item còn mở ở các vòng sau. Xong khi bạn duyệt bảng và AGENTS.md.

**11. Step 4 — áp plan: tạo repo, copy shared material vào, dọn copy cũ trên branch riêng, commit — push là quyết định của bạn.** (1) Tạo Home Repo và AGENTS.md của nó; nếu harness load file khác thì thêm file đó như dòng pointer tới AGENTS.md. (2) Copy từng shared item vào, giữ nguyên thư mục skill. (3) Trong mỗi child repo, trên một local branch mới, xoá các bản copy đã chuyển đi; material repo-specific ở lại. (4) Commit trong Home Repo; pushing là quyết định của bạn. Xong khi mọi hàng trong bảng đã áp dụng; báo cáo kết quả từng hàng, branch đã tạo trong mỗi repo, và thứ gì bị skip cùng lý do.

**12. Quy mô: khoảng 20 repo thì ổn; khoảng 400 thì dùng progressive disclosure; hàng nghìn thì cần skills marketplace.** Khoảng 20 repo làm việc tốt. Ở khoảng 400, một pointer mỗi repo là quá nhiều quyết định cho agent — dùng progressive disclosure: trỏ tới một file mỗi area của business, và liệt kê repos của area đó trong file (ví dụ: `Billing (invoices, payments, tax): see repos/billing.md`). Ở hàng nghìn repo, skills có quá nhiều người dùng nên marketplace hợp lý hơn. Git submodules thì được — ở 5–10 repo kiểu submodules cũng ổn, nhưng plain pointers làm cùng việc mà không cần submodules.

**13. Worktrees, issues, CI — và quan hệ với monorepo.** Mỗi repo được clone một lần; mỗi feature lấy một worktree trong clone đó, để nhiều agent làm việc trong một repo cùng lúc. Agent chạm được tới issue tracker của mọi repo nên có thể hiểu chúng cùng nhau; để nó file issue vào đúng chỗ là được. Trong CI (software factory), đặt Home Repo trong sandbox và nó clone các repo khác khi cần; code chạy factory nằm trong Home Repo hoặc một repo nó trỏ tới. Monorepo vẫn là lựa chọn tốt khi có được; Home Repo thay thế nó khi không thể — ví dụ trộn repo public và private, hoặc team không chịu adopt monorepo. Không cần CLI hay tooling gì để bắt đầu: pointers trong AGENTS.md và tools sẵn có là đủ; sau này Home Repo là chỗ tốt để đặt tooling, như CLI nối agent với external services, với environment variables giữ trong cùng repo.

Nhận xét thêm: pattern này là nền hạ tầng cho cả pipeline trong các note Pocock trước — "The /implement-spec Skill" nói implementer giao tiếp bằng context pointers thay vì paste summary, và pointer của Home Repo chính là dạng context pointer đó ở tầng repo; "Watch me ship a 21,000-line feature" nhắc home repo của chính tác giả giữ custom skills không open source. Và kho ai-agent-knowledge này của bạn cũng là một dạng home repo cho tri thức: một repo giữ các note đã chắt lọc (skills) và index trỏ tới từng bài, để agent làm việc từ đó thay vì copy rải rác. Đọc note này cùng "Skills for Real Engineers" sẽ thấy một thang đầy đủ: skill là gì → tổ chức skills ra sao khi có nhiều repo.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Liệt kê repos của bạn trước khi làm gì (mục 8):** tìm mọi git repo dưới home directory, bỏ dependency folders; ghi path, remote, public/private, ngày commit cuối; đánh dấu repo nào Home Repo sẽ trỏ tới (ưu tiên repo có commit gần đây).
- [ ] **Bước 2 — Quyết định Home Repo ở đâu và ai dùng (mục 8):** repo private mới nằm cạnh các repo khác; cá nhân hay share với team; harness của bạn load AGENTS.md, CLAUDE.md hay cả hai.
- [ ] **Bước 3 — Kiểm kê shared material và xếp bucket (mục 9):** quét các repo đã chọn và thư mục skill user-level; mọi skill (thư mục có SKILL.md), AGENTS.md/CLAUDE.md, coding standards, glossaries, ADRs — xếp mỗi item vào đúng một bucket: shared / duplicate (diff, giữ bản mới nhất) / repo-specific / installed.
- [ ] **Bước 4 — Viết bảng plan và AGENTS.md rồi duyệt trước khi đổi gì (mục 10):** bảng liệt kê mọi item, vị trí hiện tại, đích đến; AGENTS.md có intro ngắn và section "Other Repos" với một pointer mỗi repo; quá ~20 repo thì gom pointer theo area.
- [ ] **Bước 5 — Áp plan theo đúng thứ tự (mục 11):** tạo Home Repo + AGENTS.md; copy shared item vào, giữ nguyên thư mục skill; trong mỗi child repo, trên branch mới, xoá copy đã chuyển; commit trong Home Repo; push là quyết định của bạn.
- [ ] **Bước 6 — Viết pointer theo đúng format một dòng (mục 6):** `<tên> (<nó là gì>): <đường dẫn local>. Clone from <remote> nếu thiếu.` Thêm hint khi repo cần, ví dụ "read its AGENTS.md first".
- [ ] **Bước 7 — Đặt pointers vào đúng file harness load (mục 5):** Claude Code load CLAUDE.md — nếu dùng AGENTS.md thì thêm CLAUDE.md như một dòng pointer tới AGENTS.md.
- [ ] **Bước 8 — Mở session trong Home Repo, không phải trong repo lẻ (mục 13):** đó cũng là nơi grill feature xuyên repo; mỗi feature lấy một worktree trong clone của repo đó.
- [ ] **Bước 9 — Khi lên ~400 repo thì chuyển sang progressive disclosure (mục 12):** trỏ tới một file mỗi area của business, liệt kê repos của area đó trong file; đừng cố giữ một pointer mỗi repo.
- [ ] **Bước 10 — Đừng thêm tooling vội (mục 13):** pointers trong AGENTS.md và tools sẵn có là đủ để bắt đầu; CLI hay tooling khác để sau, đặt trong chính Home Repo khi cần.

## 4. Giới hạn

- **Bài viết là guide của chính tác giả, chưa kiểm chứng độc lập.** Toàn bộ mô tả pattern, setup prompt bốn bước và các con số quy mô đều lấy từ trang aihero.dev của Matt Pocock (225 dòng, đọc toàn văn ngày 28/11/2026). Không có nguồn độc lập nào xác nhận pattern hoạt động ở quy mô nào trong thực tế.
- **Các con số quy mô là kinh nghiệm của tác giả, không phải số liệu đo lường:** khoảng 20 repo thì ổn; khoảng 400 thì một pointer mỗi repo là quá nhiều quyết định cho agent; hàng nghìn repo thì cần marketplace; 5–10 repo thì submodules cũng ổn. Bài viết không đưa bằng chứng hay benchmark cho các ngưỡng này.
- **Một diagram, đã đọc trực tiếp.** Sơ đồ trong bài (`acme/home` với badge Skills và Tooling, mũi tên trỏ tới `acme/storefront` và `acme/payments-api`, rồi `acme/admin-dashboard` và "20 more repos...") đã đọc trực tiếp từ ảnh; nội dung khớp với text trong bài, không có thông tin gì thêm ngoài text.
- **Setup prompt được tóm tắt, không chép nguyên văn.** Prompt trong bài là một code block dài (khoảng 120 dòng); note tóm tắt bốn bước và luật làm việc của nó, chỉ trích dẫn ngắn các dòng pointer mẫu. Muốn dùng thì lấy prompt gốc tại nguồn.
- **Ngày đăng:** trang aihero.dev ghi Published 2026-11-12; một bài tóm tắt trên Medium ghi 20/11/2026 là ngày của bài tóm tắt đó, không phải ngày đăng bài gốc. Note dùng ngày 12/11/2026 theo trang tác giả.
- **Trùng lặp với các note Pocock khác trong kho — và phần mới ở note này.** Đã có trong các note trước: skill là gì và failure mode (Skills for Real Engineers); grilling (An Introduction To Plan Mode, Watch me ship a 21,000-line feature); context pointers và task graph (The /implement-spec Skill); home repo của tác giả được nhắc thoáng qua trong video 21.000 dòng. **Mới ở note này:** pattern tổ chức skills và steering files xuyên repo; format pointer một dòng; setup prompt bốn bước có sẵn để paste; phân biệt shared / duplicate / repo-specific / installed; progressive disclosure ở ~400 repo; quan hệ với monorepo, submodules, worktrees và software factory.

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/the-home-repo-pattern — "The Home Repo Pattern", Matt Pocock, aihero.dev, đăng 12/11/2026 (225 dòng, đọc toàn văn ngày 28/11/2026; diagram đã đọc trực tiếp).
- Từ điển cùng tác giả: https://www.aihero.dev/ai-coding-dictionary/home-repo — "Home Repo | AI Coding Dictionary", aihero.dev, cập nhật 12/11/2026 (định nghĩa khớp với bài gốc, thêm progressive disclosure ở vài trăm repo).
- Đối chiếu: https://abvcreative.medium.com/ai-agents-keep-getting-lost-between-repositories-1284fcf6e8f1 (bài tóm tắt, khớp các dữ kiện chính); https://with-agents.dev/summaries/coding-with-agents/home-repo-pattern-matt-pocock/ (tóm tắt video cùng chủ đề, khớp: home repo, pointers, worktrees, monorepo).
- Bài liên quan cùng tác giả trong kho: "The /implement-spec Skill" (Matt Pocock — context pointers, task graph, fast-forward merge), "Watch me ship a 21,000-line feature with mattpocock/skills" (Matt Pocock — home repo của tác giả giữ custom skills không open source), "Getting Started With Ralph" (Matt Pocock — Ralph loop, agent chạy tự động dài hạn), "11 Tips For AI Coding With Ralph Wiggum" (Matt Pocock — 11 mẹo vận hành Ralph; đã chắt lọc, chưa push), "Skills for Real Engineers" (Matt Pocock — 27 skill, 4 failure mode), "An Introduction To Plan Mode" (Matt Pocock — plan mode mà tác giả sau đó đã bỏ để chuyển sang grilling), "The /improve-codebase-architecture Skill" (Matt Pocock — skill khảo sát codebase, HTML report + grilling), "AI Skills with Matt Pocock" (Matt Pocock — day shift/night shift, agent chạy ban đêm), "What Is An LLM?" (Matt Pocock — mô hình tư duy về LLM).
- Bài liên quan cùng chủ đề trong kho: "A practical guide to shipping with Claude Code" (Addy Osmani — Claude Ship, /ship, /steward, approval policy observe mode), "Boris Cherny: We Cut 80% of Claude Code's Prompt" (Boris Cherny — ablation, dynamic workflows, loops/routines), "Why Coding Is Solved, and What Comes Next" (Boris Cherny — /loop và routines, product overhang), "Claude Code: Best practices for agentic coding" (Boris Cherny — khung deterministic/non-deterministic, Stop hook, /goal, /code-review).
