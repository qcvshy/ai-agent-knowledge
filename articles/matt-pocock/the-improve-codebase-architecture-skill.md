---
title: "The /improve-codebase-architecture Skill"
author: "Matt Pocock"
source_url: "https://www.aihero.dev/skills-improve-codebase-architecture"
date_read: 2026-11-27
topic: loop-va-dieu-phoi
source: matt-pocock
type: pattern
applies_to: [brownfield, solo, team]
tool: []
status: distilled
---

# The /improve-codebase-architecture Skill

## 1. Tóm tắt

Bài viết trên AI Hero của Matt Pocock (đăng 13/05/2026, cập nhật 24/08/2026; 9 phút đọc, bài 12/27 trong loạt AI Skills for Real Engineers) giới thiệu skill **/improve-codebase-architecture**: một vòng khảo sát codebase để tìm các **deepening opportunity** — những chỗ một module nông (shallow) có thể trở thành module sâu (deep) — rồi trình bày chúng dưới dạng một báo cáo HTML trực quan, và grill bạn qua đúng candidate bạn chọn. Skill **không bao giờ sửa code**: toàn bộ một lần chạy chỉ tạo ra một cuộc trò chuyện và một file HTML trong thư mục tạm của hệ điều hành; việc refactor thật làm sau, trong một session riêng, qua flow build bình thường. Luận điểm trung tâm: đây là **bảo trì định kỳ**, chạy vài ngày một lần, ngoài mọi chain, để xếp hàng việc cần làm chứ không phải để làm việc đó.

## 2. Ý chính

**Skill là gì và chạy ra sao.** `improve-codebase-architecture` quét codebase để tìm những module nông — interface phức tạp gần bằng thứ nó che giấu — có thể trở thành module sâu. Nó viết các ứng viên thành một báo cáo HTML tự chứa, rồi grill bạn qua candidate bạn chọn. Nó không bao giờ thay đổi code: toàn bộ lần chạy chỉ tạo một cuộc trò chuyện và một file HTML trong thư mục tạm của hệ điều hành; bạn làm refactor sau, trong một session riêng, qua flow build bình thường. Vì vậy nó là một công cụ khảo sát (survey), không phải công cụ refactor — chạy được cả trên codebase bạn chưa sẵn sàng chạm vào. Bạn gọi nó bằng cách gõ `/improve-codebase-architecture`; agent sẽ không tự tìm tới nó.

**Ý tưởng cốt lõi: depth (độ sâu).** Một module sâu (deep) đặt nhiều behaviour sau một interface nhỏ và ổn định. Một module nông (shallow) để lộ implementation qua một interface rộng gần bằng code bên dưới. Báo cáo tìm ba dạng nông:
- Hàm thuần (pure function) được tách ra chỉ để test được, trong khi bug thật nằm ở cách caller dùng chúng (không có **locality** — tính cục bộ).
- Module rò rỉ qua các **seam** (đường ranh giới) của nó.
- Một khái niệm mà bạn không hiểu được nếu không mở năm file cùng lúc.

Với mỗi dạng, skill đề xuất cách deepening để sửa nó.

**Hai bộ lọc chống lời khuyên dọn dẹp chung chung.** Thứ nhất, mọi ứng viên phải qua **deletion test** (bài kiểm tra xóa): nếu xóa module này đi, độ phức tạp của nó sẽ chui sau một interface nhỏ hơn, hay sẽ lan ra các caller? Chỉ trường hợp đầu mới được một card. Thứ hai, trừ khi bạn chỉ nó vào một khu vực cụ thể, skill đọc lịch sử commit gần đây trước và tập trung quét vào các đường dẫn hay thay đổi. Deepening ở code không ai chạm tới là một refactor không bao giờ hoàn vốn.

**Bốn tình huống dùng.** (1) **Routine upkeep** — chạy vài ngày một lần, hoặc khi có lúc rảnh, để cấu trúc không mục rữa giữa các feature. (2) **Before a big build** — trỏ nó vào spec và hỏi "how can we make this change easy?" (làm sao để thay đổi này trở nên dễ dàng?) — đây là prompt hiệu quả nhất cho skill. (3) **Brownfield audit** — chạy trên một repo lớn, không có cấu trúc, hoặc vibe-coded, để biết nó đang có hình thù gì. (4) **Legacy test work** — dùng nó để tìm các seam còn thiếu trước khi viết test cho code không test được.

**Phân biệt với các skill anh em.** Để thiết kế một module đã chọn sẵn, dùng **/codebase-design** — skill này tìm module để làm, còn `codebase-design` là nơi bạn thiết kế nó. Với một effort quá lớn để giữ trong một session, dùng **/wayfinder**. Với "thứ cụ thể này đang hỏng", dùng **/diagnosing-bugs** — nó sẽ đưa bạn trở lại đây khi phát hiện thật sự là không có seam tốt để khóa bug lại.

**Không cần chuẩn bị gì để chạy, và nó ghi ở hai nơi.** Nếu `GLOSSARY.md` hoặc các ADR trong `docs/adr/` tồn tại, skill đọc chúng và dùng chính danh từ của domain bạn: ứng viên sẽ đọc là "deepen the Order intake module" chứ không phải "refactor the FooBarHandler". Nó ghi ở hai nơi: báo cáo nằm ở `<tmpdir>/architecture-review-<timestamp>.html`, ngoài repo; trong vòng grilling, nó thêm hoặc mài sắc thuật ngữ trong `GLOSSARY.md` (tạo file nếu chưa có), và đề nghị ghi một candidate bị từ chối thành ADR, để lần chạy sau không gợi lại nó nữa.

**Mỗi ứng viên là một card, có badge sức mạnh.** Mỗi card gồm: các file liên quan, điểm friction, giải pháp bằng tiếng Anh thường, lợi ích tính theo **locality** và **leverage**, sơ đồ before/after, và một strength badge:

| Badge | Ý nghĩa |
| --- | --- |
| `Strong` | Deletion test qua rõ ràng và friction là thật. Hãy coi trọng các ứng viên này. |
| `Worth exploring` | Deepening có vẻ hợp lý, nhưng lợi ích phụ thuộc vào hướng code sẽ đi tiếp. |
| `Speculative` | Đưa vào cho đủ. Bạn có thể bỏ qua hầu hết các ứng viên này. |

Báo cáo kết thúc bằng một **Top recommendation** — candidate mà skill sẽ làm đầu tiên. Rồi skill dừng lại và hỏi bạn muốn khám phá candidate nào. Tại thời điểm đó, bạn chưa quyết định gì, và chưa dòng code nào thay đổi.

**Grilling sau khi chọn: output là một quyết định, không phải một diff.** Khi bạn chọn một candidate, một session grilling bắt đầu trên nó: các ràng buộc, cái gì đi sau seam, test nào còn sống, và interface đã deepened nên trông ra sao. Output của session đó là một quyết định, không phải một diff. Từ đó flow bình thường áp dụng: đưa quyết định vào **/to-spec**, rồi **/to-tickets**, rồi **/implement**.

**FAQ — bị grill cả tiếng về một ý, tắt được không?** Được. Nói ngay khi gọi skill ("don't grill me, just show the report"). Đây là phàn nàn phổ biến nhất về skill. Một người dùng từng khen nó là "a convenient way to get a thorough analysis of improvements" (cách tiện để có một phân tích kỹ về các cải tiến), nhưng sau khi vòng grilling được thêm vào, thấy nó "borderline unusable" (gần như không dùng được): trong các session của họ, skill đề xuất một giải pháp rồi hỏi "10's or 100's of questions" (hàng chục đến hàng trăm câu hỏi). Ý đồ thiết kế là báo cáo đi trước, grilling chỉ bắt đầu trên candidate bạn đã chọn. Nhưng các model yếu hơn bỏ qua báo cáo và hỏi thẳng về ý đầu tiên chúng nghĩ ra. Kết quả trong thread đó khác nhau rất nhiều tùy model. Đây là một open issue, và skill chưa có chế độ no-grill được ghi lại.

**FAQ — báo cáo mở ra dạng HTML thô, không có diagram, là sao?** Báo cáo tải Tailwind và Mermaid từ CDN, nên cần mạng khi mở nó. Nếu thứ gì đó chặn các script đó, trang vỡ ra mà không báo lỗi. Trong một trường hợp được báo cáo, một security hook yêu cầu SRI hash; agent đã thêm hash, nhưng CDN trả về cho trình duyệt các byte khác với `curl` đã tính hash, nên trình duyệt chặn script. Môi trường offline và locked-down gặp vấn đề tương tự. Agent không tự thấy được vì nó không bao giờ render trang. Cách workaround: yêu cầu inline CSS và diagram SVG vẽ tay thay vì dùng CDN. Đây cũng là một open issue.

**FAQ — có mười hai ứng viên, làm trong cùng một session hay mở session mới?** Một candidate một session. Nếu làm nhiều candidate trong một cuộc trò chuyện, context window sẽ đầy vì báo cáo, grilling, sửa domain-model và thay đổi code dồn lại cùng lúc. Báo cáo chỉ là một file tạm, nên hãy mang candidate đi tiếp, không mang file. Chọn một, grill nó, đưa quyết định vào `/to-spec`. Biến phần còn lại thành **/tickets** để lấy riêng sau. Đưa cải tiến đã chọn vào một spec thay vì đi thẳng vào implementation. Người ta hỏi điều này thường xuyên, và bản thân skill không ghi lại workflow cho việc đó.

**FAQ — nên prompt nó thế nào?** Prompt bằng thứ bạn sắp xây tiếp theo. Nếu một build lớn sắp tới, trỏ nó vào spec và hỏi "how can we make this change easy?" Một lần chạy không có prompt sẽ tự tìm hot spot — ổn cho routine upkeep, nhưng có hướng đi thì báo cáo mới hành động được.

**FAQ — codebase legacy lớn thì sao?** Một phần. Nó làm tốt trên các codebase lớn thiếu cấu trúc nhất quán, và là công cụ upkeep được khuyên dùng sau bất kỳ lần setup cấu trúc một lần nào. Nhưng người dùng với các project ngoài tầm kiểm soát báo cáo nó chỉ "helped a little but still doesn't seem to cut it" (giúp được chút ít nhưng vẫn chưa đủ). Một developer với codebase legacy tám năm báo cáo model đi vòng tròn, dù cùng skill đó cho ra một graph sạch trên repo gọn gàng. Chưa có skill `/refactor` chuyên cho trường hợp này. Nếu codebase không có từ vựng chung, chạy **/grill-with-docs** trước để tạo một bộ — thường làm output của skill này tốt hơn nhiều.

**FAQ — khác /codebase-design ở đâu?** `/codebase-design` là một tài liệu tham khảo, không phải session driver. Nó cung cấp từ vựng (module, interface, depth, seam, adapter, leverage, locality), và skill này dùng nó. Nếu bạn giao `/codebase-design` cho một agent mới như một task, nó sẽ fail theo một cách đã biết: vì không có quy trình riêng để theo, agent tự bịa ra một quy trình, khám phá lại code, và chạy rất lâu trước khi hỏi bạn bất cứ điều gì. Hãy chạy skill này, và để nó dùng skill kia.

**FAQ — nó có bao giờ bảo codebase của bạn ổn không?** Hiếm khi. Skill tồn tại để đưa ra finding, nên nó có xu hướng tạo candidate thay vì kết luận không có gì sai. Hãy dùng strength badge để hiệu chỉnh: nếu mọi candidate trong một báo cáo đều là `Speculative`, nghĩa là skill không tìm thấy gì.

**FAQ — chạy được trên Codex hay harness khác không?** Một phần. Bước Explore gọi trực tiếp Claude Code `Agent` tool với `subagent_type=Explore`. Một harness không có tool đó có thể bỏ qua bước khám phá song song thay vì dùng công cụ tương đương của nó. Skill vẫn chạy, nhưng lần quét kém kỹ hơn. Đã có người đề xuất một bản viết lại trung lập với harness, nhưng chưa được merge.

**FAQ — làm sao implement deep module trong TypeScript?** Skill không có câu trả lời tốt. Người ta thường hỏi xin một file `TYPESCRIPT.md` với bố cục file và module cụ thể cho các nguyên tắc này, và file đó không tồn tại. Skill chỉ cho bạn biết deepening thuộc về đâu và cái gì đi sau seam. Bạn phải tự biến nó thành cấu trúc package hoặc thư mục.

**Dấu hiệu một lần chạy tốt.** Các ứng viên gọi tên khái niệm của domain bạn, không phải tên class bịa ra. Các ứng viên nằm trong file bạn đã sửa gần đây, không phải phần repo không ai chạm tới. Không có code nào thay đổi trong lần chạy. File mới duy nhất là báo cáo HTML trong thư mục tạm. Nó dừng lại sau báo cáo và hỏi bạn muốn khám phá candidate nào. Mỗi card giải thích lợi ích bằng locality hoặc leverage, và nói test nào trở nên đơn giản hơn — không chỉ "sạch hơn". Khi bạn từ chối một candidate vì một lý do lâu dài, nó đề nghị ghi lại thành ADR.

**Vị trí của skill trong hệ thống.** `improve-codebase-architecture` là **periodic maintenance**: chạy vài ngày một lần, ngoài mọi chain, để xếp hàng việc cần làm, không phải để làm việc đó. Các skill lân cận: **/codebase-design** sở hữu từ vựng depth-and-seam mà mọi candidate dùng; **/grilling** đi qua cây quyết định sau khi bạn chọn candidate; **/domain-modeling** giữ `GLOSSARY.md` và các ADR luôn cập nhật trong lúc bạn ra quyết định. Output của nó là một ý tưởng, quay lại flow build chính ở **/grill-with-docs** hoặc **/to-spec**. Đối tác của nó ở cuối flow chính là **/retro**: skill này cải thiện code mà agent làm việc trong đó, còn `retro` cải thiện môi trường xung quanh (check, tiêu chuẩn, steering file) sau một build. Để biết skill nào hợp với tình huống nào, **/ask-matt** là router trên toàn bộ tập skill.

Nhận xét thêm: bài này là mảnh ghép còn thiếu trong flow mà note "Skills for Real Engineers" đã mô tả (grill → spec → tickets → implement → code-review → retro) — skill này là bước bảo trì định kỳ chạy *ngoài* flow chính, tạo ra các ý tưởng để đưa trở lại flow qua grill-with-docs hoặc to-spec. Nhận xét thêm: hai open issue trong bài (grilling quá dài, report vỡ vì CDN) đều là những chỗ skill tự thừa nhận chưa xử lý tốt — đáng nhớ khi dùng, vì chúng ảnh hưởng trực tiếp tới trải nghiệm chạy skill chứ không phải lý thuyết. Nhận xét thêm: lời khuyên "một candidate một session" và "mang candidate đi, không mang file" cũng áp dụng cho chính cách dùng kho này: mỗi note là một candidate đã quyết, không phải cả báo cáo.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Cài skill và 3 skill phụ:** chạy `npx skills@latest add mattpocock/skills --skill=improve-codebase-architecture --skill=codebase-design --skill=grilling --skill=domain-modeling`, rồi gõ `/improve-codebase-architecture` trong coding agent. Lưu ý: agent sẽ không tự tìm tới skill này, bạn phải gọi đích danh.
- [ ] **Bước 2 — Chạy định kỳ, và có hướng khi cần:** chạy vài ngày một lần để upkeep; trước một build lớn, trỏ nó vào spec và hỏi "how can we make this change easy?" — đây là prompt hiệu quả nhất, đừng chạy không prompt rồi mong báo cáo hành động được.
- [ ] **Bước 3 — Đọc báo cáo từ trên xuống:** bắt đầu từ Top recommendation và các card badge `Strong`; `Worth exploring` thì cân nhắc theo hướng code sắp đi; `Speculative` thì bỏ qua gần hết. Nếu tất cả đều là `Speculative`, coi như skill không tìm thấy gì.
- [ ] **Bước 4 — Một candidate một session:** chọn một candidate, grill nó, đưa quyết định vào `/to-spec`; biến phần còn lại thành `/tickets` để lấy riêng sau. Đừng làm nhiều candidate trong cùng một cuộc trò chuyện — context window sẽ đầy.
- [ ] **Bước 5 — Trong lúc grill, ghi lại quyết định:** thuật ngữ mới thì thêm/mài sắc trong `GLOSSARY.md`; candidate bị từ chối vì lý do lâu dài thì ghi thành ADR để lần chạy sau không gợi lại.
- [ ] **Bước 6 — Nếu bị grill quá lâu:** nói ngay khi gọi skill — "don't grill me, just show the report". Đây là phàn nàn phổ biến nhất, và chưa có chế độ no-grill chính thức.
- [ ] **Bước 7 — Báo cáo mở ra dạng HTML thô, không diagram:** kiểm tra mạng và CDN (Tailwind, Mermaid); ở môi trường offline hoặc locked-down, yêu cầu inline CSS và diagram SVG vẽ tay thay vì dùng CDN.
- [ ] **Bước 8 — Codebase legacy không có từ vựng chung:** chạy `/grill-with-docs` trước để tạo vocabulary, rồi mới chạy skill này — output sẽ tốt hơn nhiều.

## 4. Giới hạn

- Bài đăng 13/05/2026, cập nhật 24/08/2026; repo `mattpocock/skills` phát triển rất nhanh (số sao và số skill có thể đã đổi từ khi bài đăng) — các con số về repo trong note chỉ đúng tại thời điểm đọc.
- Bài viết không có hình/diagram mang kiến thức: ảnh duy nhất là ảnh chân dung tác giả (trang trí). Các sơ đồ before/after nằm trong báo cáo HTML do skill tạo ra khi chạy, không có trong bài viết nên không có gì để nhúng hay mô tả ở đây.
- Các câu chuyện người dùng trong mục FAQ (bị grill hàng trăm câu hỏi, model đi vòng tròn trên codebase 8 năm, SRI hash bị chặn) là báo cáo cá nhân, chưa được kiểm chứng độc lập trong note này; kết quả thực tế khác nhau nhiều tùy model và harness.
- Note này chắt lọc từ bài viết trên aihero.dev; file SKILL.md gốc trong repo `mattpocock/skills` chưa được đọc trực tiếp trong lần này (truy cập GitHub bị chặn trong phiên làm việc nền), các chi tiết về quy trình đã đối chiếu qua bản mirror công khai của SKILL.md — nếu cần áp dụng lệnh cụ thể, đối chiếu lại với SKILL.md gốc trước khi chạy.
- Hành vi trên harness khác Claude Code chỉ là "một phần": bước Explore gọi trực tiếp Claude Code `Agent` tool với `subagent_type=Explore`; bản viết lại trung lập với harness đã được đề xuất nhưng chưa merge.
- Skill hiếm khi kết luận codebase đã ổn — nó sinh ra để đưa ra finding. Đừng đọc một báo cáo toàn candidate là bằng chứng codebase tệ; hãy dùng badge `Speculative` để hiệu chỉnh.
- Bài thừa nhận không có hướng dẫn implement deep module trong TypeScript (chưa có file `TYPESCRIPT.md`): skill chỉ cho biết deepening thuộc về đâu và cái gì đi sau seam, còn cấu trúc package/thư mục bạn phải tự quyết.

## 5. Nguồn

- Bài gốc: https://www.aihero.dev/skills-improve-codebase-architecture — đăng 13/05/2026, cập nhật 24/08/2026. Đọc toàn văn ngày 27/11/2026 (176 dòng: text, bảng 4 tình huống dùng, bảng 3 strength badge, 9 câu FAQ; 1 ảnh chân dung tác giả, không có hình/diagram mang kiến thức).
- Cài đặt: `npx skills@latest add mattpocock/skills --skill=improve-codebase-architecture --skill=codebase-design --skill=grilling --skill=domain-modeling`, rồi gõ `/improve-codebase-architecture`. Source: repo `mattpocock/skills`.
- Bài liên quan cùng tác giả trong kho: "Skills for Real Engineers" (flow grill → spec → tickets → implement → code-review → retro — skill này là bước bảo trì định kỳ ngoài flow chính, tạo ý tưởng đưa trở lại flow), "An Introduction To Plan Mode" (tác giả bỏ plan mode, chuyển sang grilling — skill này cũng kết thúc bằng một vòng grilling trên candidate đã chọn), "Getting Started With Ralph" và "11 Tips For AI Coding With Ralph Wiggum" (vòng lặp Ralph vận hành các task đã xếp hàng — skill này là một nguồn xếp hàng task cho vòng lặp đó).
