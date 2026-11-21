---
title: "Cursor Rules for Better AI Development"
author: "Matt Pocock"
source_url: "https://www.totaltypescript.com/cursor-rules-for-better-ai-development"
date_read: 2026-11-21
topic: agent-skills
source: matt-pocock
type: checklist
applies_to: [greenfield, brownfield, solo, team]
tool: [Cursor]
status: distilled
---

# Cursor Rules for Better AI Development

## 1. Tóm tắt

Bài viết của Matt Pocock (đăng 23/04/2025, cập nhật 28/04/2025) chia sẻ bộ `.cursor/rules` của chính ông cho việc viết TypeScript bằng AI, sau khi thấy các thư mục community rules hiện có chất lượng thấp: viết sơ sài, ít ví dụ code, khó áp dụng rộng. Bộ rules tập trung hoàn toàn vào tính năng ngôn ngữ TypeScript, documentation, cấu trúc code (như Result types) và dạy AI những điểm tinh tế cụ thể (như `noUncheckedIndexedAccess`) cùng thói quen thực hành — chứ không gắn với framework nào. Ông phân biệt hai loại rules: **Workspace Rules** — share được, gắn với project, version trong Git — và **Global Rules** — mang tính cá nhân, sống trong IDE của từng người. Bài viết ngắn; nội dung thực chất nằm trong file ruleset tải về (14 file, 401 dòng) mà note này đã đọc toàn văn. Thông điệp ngầm: rules tốt không phải là danh sách "best practice" chung chung mà là những chỉ dẫn cụ thể, có ví dụ tốt/xấu, dạy AI những thứ nó hay làm sai.

## 2. Ý chính

**Vì sao cần rules riêng: community rules hiện có quá yếu.** Tác giả đã thử dựa vào các thư mục community `.cursor/rules` nhưng thấy thất vọng — các rules ở đó chất lượng thấp, viết sơ sài, ít ví dụ code và không áp dụng rộng được. Ông chia sẻ bộ của mình để khởi động thảo luận về điều gì làm nên AI coding guidance hiệu quả.

**Hai loại rules, hai nơi ở khác nhau.** **Workspace Rules** — share được, gắn với project cụ thể, version trong Git để cả team dùng chung. **Global Rules** — mang tính cá nhân, sống trong IDE, điều chỉnh AI theo phong cách và workflow riêng của từng người. Phân biệt này quan trọng: đừng nhét sở thích cá nhân vào rules của team, và đừng bắt cả team theo thói quen của một người.

**14 rules trong ruleset (đã đọc toàn văn file tải về).** Nhóm theo chủ đề:

- **Kiểu và cấu trúc dữ liệu.** *Discriminated unions*: chủ động dùng union có discriminant để mô hình hoá dữ liệu ở một trong vài dạng — ví dụ event `user.created`/`user.deleted`, và đặc biệt dùng để tránh "bag of optionals": thay vì `{ status: "idle" | "loading" | "success" | "error"; data?: TData; error?: Error }` (cho phép trạng thái không thể xảy ra, như vừa success vừa có error), viết `{ status: "idle" } | { status: "loading" } | { status: "success"; data: TData } | { status: "error"; error: Error }`; xử lý bằng `switch` trên discriminant. *Enums*: không thêm enum mới vào codebase (giữ enum cũ); muốn hành vi kiểu enum thì dùng object `as const` — và nhớ numeric enum có reverse mapping (enum 4 giá trị có tới 8 key vì `Direction[0]` trả về `"Up"`). *Interface extends*: LUÔN ưu tiên `interface extends` thay cho toán tử `&` vì `&` có performance tệ trong TypeScript; chỉ dùng `&` khi `extends` không làm được. *Optional properties*: dùng cực kỳ hạn chế — chỉ khi property thực sự optional; nếu không, viết `userId: string | undefined` (bắt buộc phải truyền) thay vì `userId?: string` để việc quên truyền bị lỗi biên dịch thay vì gây bug xác thực lúc chạy. *Readonly*: mặc định dùng `readonly` cho property của object type để tránh mutation vô tình; chỉ bỏ khi property thực sự mutable.
- **Viết code để AI (và người sau) hiểu.** *Return types*: khi khai báo function ở top-level của module, luôn khai báo return type — "this will help future AI assistants understand the function's purpose"; ngoại lệ duy nhất là component trả về JSX (không cần vì luôn là JSX). *JSDoc*: dùng JSDoc cho function và type, nhưng súc tích và chỉ khi behavior không tự hiển nhiên; dùng tag `{@link}` để liên kết tới function/type khác trong cùng file. *Naming conventions*: kebab-case cho tên file, camelCase cho biến/hàm, PascalCase cho class/type/interface, ALL_CAPS cho hằng số và giá trị enum, tiền tố `T` cho type parameter (`TKey`, `TValue`). *Default exports*: không dùng default export trừ khi framework bắt buộc (ví dụ Next.js yêu cầu default export cho page) — vì default export gây nhầm lẫn ở file import (có thể import với tên tùy ý). *Import type*: dùng `import type` ở top-level thay vì inline `import { type ... }`, vì trong một số môi trường import inline không bị xóa khi transpile và để lại `import "./user";` thừa.
- **Dạy AI những điểm nó hay sai vì training cutoff và vì TypeScript khó.** *Installing libraries*: đừng để AI dựa vào training data của nó để chọn version library — training data có cutoff date, nó không biết các phát triển mới nhất; thay vào đó bảo AI cài bản mới nhất bằng package manager (`pnpm add`, `yarn add`, `npm install`). *NoUncheckedIndexedAccess*: dạy AI rằng nếu user bật flag này trong `tsconfig.json`, việc index vào object/array trả về `string | undefined` chứ không phải `string` — điều AI hay đoán sai. *Any inside generic functions*: cho phép dùng `any` **trong thân** generic function, vì TypeScript thường không khớp được logic runtime với logic trong types (ví dụ hàm đảo "hello"/"goodbye" với conditional return type — không có cách viết gọn nào khác ngoài `as any`); ngoài generic function thì dùng `any` cực kỳ hạn chế.
- **Xử lý lỗi.** *Throwing*: suy nghĩ kỹ trước khi viết code throw error — nếu lỗi throw ra tạo kết quả mong muốn trong hệ thống (ví dụ throw custom error trong request handler của backend framework) thì cứ làm; nhưng với code mà người gọi phải try/catch thủ công, hãy dùng **Result type** (`{ ok: true; value: T } | { ok: false; error: E }`) để người gọi xử lý lỗi một cách tường minh thay vì bị throw bất ngờ.

Nhận xét thêm: bộ rules này là "phần mềm" của cùng một triết lý với repo skills — thay vì dặn AI bằng nguyên tắc chung chung, hãy cho nó quy tắc cụ thể, có ví dụ tốt/xấu, và dạy nó những cạm bẫy cụ thể của codebase. Nhận xét thêm: hai rules có giá trị nhất vượt ra ngoài TypeScript là "đừng tin training data khi cài library" và "return type giúp AI tương lai hiểu function" — cả hai đều xuất phát từ việc coi code là tài liệu cho agent đọc, không chỉ cho máy chạy.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Tách rules thành hai tầng:** rules chung của team cho vào Workspace Rules version trong Git; sở thích cá nhân (phong cách viết, thói quen) cho vào Global Rules trong IDE — đừng trộn hai tầng.
- [ ] **Bước 2 — Lấy 14 rules này làm điểm khởi đầu, rồi điều chỉnh theo codebase của mình:** giữ nguyên các rule về `interface extends`, discriminated unions, `import type`, no default export và `readonly` mặc định; sửa hoặc bỏ các rule không khớp với thực tế project (ví dụ project đã dùng enum rộng rãi thì giữ enum cũ thay vì viết lại).
- [ ] **Bước 3 — Viết mọi rule theo dạng có ví dụ tốt/xấu:** mỗi rule nên có code BAD và GOOD như trong ruleset này — AI học từ ví dụ cụ thể tốt hơn từ câu khẩu hiệu chung chung.
- [ ] **Bước 4 — Thêm rule "đừng tin training data" vào rules của team:** bắt AI cài library bằng package manager để luôn lấy bản mới nhất, thay vì để nó tự chọn version theo dữ liệu huấn luyện đã lỗi thời.
- [ ] **Bước 5 — Bắt buộc return type ở top-level function và hạn chế optional property:** hai rule này rẻ mà hiệu quả cao — return type giúp AI (và người) tương lai hiểu function làm gì; `string | undefined` bắt buộc thay cho `?` biến lỗi quên truyền thành lỗi biên dịch.
- [ ] **Bước 6 — Dạy AI các nuance của tsconfig trong rules:** nếu project bật `noUncheckedIndexedAccess` (hay flag nào khác thay đổi semantics), ghi rõ vào rules — đừng giả định AI biết flag đang bật.

## 4. Giới hạn

- Bộ rules chỉ bao phủ TypeScript thuần túy (ngôn ngữ, documentation, cấu trúc) — không có rule nào về framework, testing, kiến trúc hay quy trình làm việc với agent; muốn dùng cho project không phải TypeScript thì phần lớn rules không áp dụng được.
- Bài viết đăng 23/04/2025 và ruleset đính kèm là snapshot tại thời điểm đó — TypeScript và Cursor đều đã thay đổi sau đó (ví dụ TypeScript viết lại bằng Go, tốc độ tăng 10x); một số rule có thể đã lỗi thời hoặc đã có cách làm mới tốt hơn, cần đối chiếu với thực tế hiện tại trước khi áp dụng nguyên xi.
- Bài viết tự nó rất ngắn (phần mở đầu + link tải ruleset); toàn bộ nội dung thực chất nằm trong file ZIP tải về — note này chắt lọc từ file ZIP đó (14 file, 401 dòng, đọc toàn văn ngày 21/11/2026), không phải chỉ từ trang bài viết.
- Ảnh duy nhất trong bài là chữ ký của tác giả (file SVG, mang tính trang trí) nên không nhúng; ruleset không có hình/diagram nào.
- Các rule mang tính ý kiến (opinionated) của một tác giả — ví dụ "không dùng default export" hay "luôn dùng interface extends" là lựa chọn có tranh cãi trong cộng đồng; dùng làm điểm khởi đầu để thảo luận trong team thay vì coi là chuẩn tuyệt đối.

## 5. Nguồn

- Bài gốc: https://www.totaltypescript.com/cursor-rules-for-better-ai-development — đăng 23/04/2025, cập nhật 28/04/2025. Đọc toàn văn trang bài viết ngày 21/11/2026.
- Ruleset: file `cursor-rules.zip` tải từ link trong bài viết (https://res.cloudinary.com/total-typescript/raw/upload/v1745426569/articles/cursor-rules-for-better-ai-development/cursor-rules.zip) ngày 21/11/2026 — 14 file Markdown trong thư mục `rules/` (401 dòng), đã đọc toàn văn tất cả các file: any-inside-generic-functions, default-exports, discriminated-unions, enums, import-type, installing-libraries, interface-extends, jsdoc-comments, naming-conventions, no-unchecked-indexed-access, optional-properties, readonly-properties, return-types, throwing.
- Bài liên quan cùng tác giả trong kho: "Skills for Real Engineers" (bộ skill đầy đủ cho coding agent), "A Complete Guide To AGENTS.md" (cách tổ chức steering file — rules kiểu này nên sống ở file riêng được AGENTS.md trỏ tới, thay vì nhét hết vào AGENTS.md).
