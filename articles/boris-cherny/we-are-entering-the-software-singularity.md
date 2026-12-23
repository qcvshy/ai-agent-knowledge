---
title: "We are entering the software singularity"
author: "Boris Cherny"
source_url: "https://borischerny.com/ai/2026/12/21/software-singularity.html"
date_read: 2026-12-23
topic: phan-doan-con-nguoi
source: boris-cherny
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# We are entering the software singularity

## Tóm tắt

Bài blog của Boris Cherny (creator và Head of Claude Code tại Anthropic), đăng 21/12/2026. Luận điểm: lịch sử lập trình là lịch sử *friction* (ma sát — chi phí giao dịch giữa điều người muốn và máy làm được) giảm theo từng bậc độ lớn; ba kỷ nguyên machine code/assembly (1948–1957), ngôn ngữ bậc cao (1957–2024) và prompting AI (2024–nay). Khi friction viết code sụp xuống, phần mềm được xây nhanh hơn tốc độ lập kế hoạch — "software singularity" — và nút thắt chuyển từ viết code sang diễn đạt rõ sản phẩm cần xây, thiết kế hệ thống ở mức cao và cách kiểm chứng giả định. Bài có 5 hình; 2 hình mang nội dung (biểu đồ ký tự/chương trình và hình "số người viết được phần mềm") được nhúng dưới đây.

![Số ký tự để biểu diễn một chương trình theo năm ngôn ngữ ra đời (thang log): machine code ~3.400 ký tự, assembly ~2.500, các ngôn ngữ bậc cao cụm quanh vài trăm đến ~1.200, prompting ~125 ký tự](figures/we-are-entering-the-software-singularity-fig-a.webp)

*Hình 1 (bản gốc của tác giả, thu nhỏ): "Characters per program (log scale)" theo năm. Điểm prompting (cam, ~2025) nằm quanh 125 ký tự — thấp hơn cụm ngôn ngữ bậc cao khoảng một bậc độ lớn.*

## Ý chính

1. **Friction là khung đọc lịch sử phần mềm.** Tác giả vẽ "vũ trụ các chương trình" theo ngôn ngữ: trục x là năm ngôn ngữ ra đời, trục y là số ký tự cần để biểu diễn một chương trình (Hình 1). Đây là proxy không hoàn hảo cho friction — khoảng cách giữa ý muốn của người và máy thực thi. Ba kỷ nguyên: machine code và assembly (1948–1957), ngôn ngữ bậc cao (1957–2024), prompting AI (2024–nay).
2. **Mỗi lần friction giảm một bậc độ lớn, cầu và lượng phần mềm bùng nổ.** Ngôn ngữ bậc cao gần tiếng Anh hơn số 0/1: ít phím gõ hơn, ít đòi hỏi đào tạo chuyên sâu hơn, compiler gánh phần khó. Lập trình viên năng suất hơn, nghề mở cho nhiều người hơn, nhu cầu lập trình viên tăng, phần mềm lan từ chính phủ/nghiên cứu sang giao thông, tài chính, y tế, thương mại, giải trí. Nhưng phần lớn vấn đề giải được bằng phần mềm vẫn không được giải vì số lập trình viên còn ít và chi phí thường quá cao.
3. **Friction đang giảm lần nữa, và vẫn đang giảm.** LLM đủ mạnh để tạo chương trình bằng prompting thay vì viết source code tay; hôm nay cần ít prompting hơn một năm trước để viết một chương trình. Độ dài task model tự hoàn thành, đo bằng thời gian người có kỹ năng, từ khoảng 50 phút (03/2025) lên khoảng 30–40 giờ hiện nay, thực tế thường dài hơn đáng kể (số liệu tác giả dẫn từ arXiv và METR). Chuỗi leo thang: hardware → machine code → ngôn ngữ bậc cao → agents → agents quản agents.
4. **Tỷ lệ code do model viết tăng nhanh — số liệu do tác giả đưa ra.** Khi Claude Code ra mắt 02/2025, Claude viết một tỷ lệ một chữ số thấp của code merge tại Anthropic; 15 tháng sau hơn 80%; nay gần 100%, và tác giả nói hơn một năm chưa viết tay dòng nào. Tại Google, tỷ lệ code mới do AI viết tăng gấp ba lên ba phần tư trong khoảng một năm rưỡi (tác giả dẫn Semafor). Đây là tuyên bố của tác giả và nguồn ông dẫn, chưa kiểm chứng độc lập trong note này.
5. **Năng suất tăng và lỗi ship giảm cùng lúc — cũng theo tác giả.** Output của một product engineer tại Anthropic nay bằng output của 10–100 kỹ sư vài năm trước, và tốc độ tăng output tự nó đang tăng tốc (tác giả nhấn mạnh đây là nhịp phát triển sản phẩm, không phải tuyên bố về tăng tốc nghiên cứu model). Dù sản xuất nhiều code hơn, lỗi đã ship giảm đáng kể, độ tin cậy và hiệu năng cải thiện. Nhiều người đã ngừng viết, debug và tối ưu code thủ công; cả việc đưa code lên production cũng ngày càng tự động — Claude Code được viết bằng Claude, kể cả tooling release.
6. **Đường đi không thẳng: mỗi thất bại thành một test case được tự động hoá.** Tháng 3 (năm bài viết), tác giả ship một bug khiến Claude "đãng trí" hai tuần, lọt qua mọi kiểm tra người và tự động; phát lại review với toàn bộ code trong tầm mắt, Opus 4.6 vẫn bỏ sót, Opus 4.7 ra mười tuần sau thì bắt được. Cách làm: mỗi failure là một test case để xét, iterate và tự động hoá giải pháp để không tái diễn.
7. **Tăng tốc đến từ việc gỡ bottleneck liên tục, cộng văn hoá.** Các nút thắt được nhận diện và xử lý lặp lại: design, coding, permission prompts, code review, merging, security review. Vì hạ tầng được biểu diễn bằng code, model được "double-leveraged": vừa viết code, vừa làm hạ tầng tốt hơn để đưa code tới người dùng nhanh và rẻ hơn. Phần văn hoá: cá nhân được trao quyền thử ý tưởng, đề xuất và sở hữu mảng sản phẩm/lĩnh vực kinh doanh lớn, ít thủ tục rườm rà. Phạm vi một người sở hữu phình nhanh: một–hai kỹ sư sở hữu sản phẩm/tính năng từng cần hàng chục đến hàng trăm kỹ sư; team một–hai người xây ngôn ngữ lập trình, trình duyệt, hệ điều hành mới. Ở ngày càng nhiều lĩnh vực, phải liên tục tìm bài toán khó hơn để giao cho model.
8. **Thời gian hoàn thành công việc sụp xuống; ngoại lệ chủ yếu là phối hợp.** Dự án từng đo bằng tuần/tháng/năm; sản phẩm lớn, migration hạ tầng, hệ thống mới từng cần hàng trăm–nghìn kỹ sư nhiều năm, nay việc hàng trăm kỹ sư nhiều năm thành vài kỹ sư vài tháng. Ngoại lệ: một số dự án hạ tầng lớn vẫn nhiều tháng; thay đổi sản phẩm ảnh hưởng nhiều người dùng hoặc cần phối hợp nhiều team vẫn lâu — phần lớn chậm do phối hợp với chức năng phi kỹ thuật, team/tổ chức khác, hoặc quy trình của chính công ty. Đôi khi vẫn cần nhiều công sức người để lái model ra code đúng, hệ thống mạch lạc, sản phẩm dùng được — tác giả nói chính mình cũng vật lộn và kỳ vọng model tiến bộ hơn sẽ cải thiện.
9. **Roadmap dài hạn chết; công việc chính chuyển sang articulating.** Team Claude Code từng làm roadmap sáu tháng: bản đầu mất 4–6 tháng để hoàn thành, bản sau 2–3 tháng, rồi một tháng; từ đó bỏ roadmapping dài hạn, tập trung cải thiện *process* iterate và quyết định xây gì tiếp. Team đặt mục tiêu, thống nhất cách tiếp cận chung, để cá nhân/sub-team tự quyết cách đến đó. Phần lớn công việc xây phần mềm không còn là coding mà là *diễn đạt rõ* (articulating) thứ cần xây: bài toán sản phẩm, thiết kế hệ thống mức cao, quy trình kiểm chứng giả định. Nói rõ được ba thứ đó thì giao thực thi cho Claude, còn người nghĩ ý tưởng lớn tiếp theo.
10. **Ngôn ngữ bậc cao mới là tiếng Anh (hoặc tiếng Nhật, tiếng Tây Ban Nha…).** Tưởng tượng giải thích Chromium cho lập trình viên năm 1950 hay Grand Theft Auto cho game developer thập niên 1970: tầng trừu tượng chưa đủ cao và xây phần mềm quá chậm nên khó hình dung ứng dụng cỡ đó, chưa nói thị trường cho chúng. Ông của tác giả là lập trình viên thập niên 60–70; prompting nay cho phép người không phải kỹ sư viết phần mềm tuỳ chọn trong chớp mắt. Câu hỏi mở: một thập kỷ nữa điều gì tồn tại mà hôm nay nghe bất khả thi?
11. **Định nghĩa "software singularity".** Điểm mà phần mềm xây nhanh hơn lập kế hoạch. Hẹp hơn singularity của Good, Vinge, Kurzweil và Hanson: không cần máy thông minh hơn người, chỉ cần máy biến ý tưởng thành phần mềm chạy được nhanh hơn tốc độ ta quyết định việc tiếp theo. Tác giả gợi ý đây có thể là bằng chứng đầu tiên của một general singularity đang thành hình. Giới hạn không còn là code mà là khả năng tưởng tượng điều tiếp theo; càng khó nhìn về phía trước vì vừa tưởng tượng ra là xây được ngay. Câu kết: "What comes next? That is up to all of us."

![Số người viết được phần mềm: 1.200 người thời machine code/assembly (1955), 47 triệu người thời ngôn ngữ bậc cao (2025), và tiềm năng 8,3 tỷ người thời prompting](figures/we-are-entering-the-software-singularity-fig-b.webp)

*Hình 2 (bản gốc của tác giả, thu nhỏ): "People who can write software" — 1.200 người (machine code và assembly, 1955), 47 triệu người (ngôn ngữ bậc cao, 2025), 8,3 tỷ người (prompting, tiềm năng).*

Nhận xét thêm: Bài này là bản tuyên ngôn dài của cùng một luận điểm đã xuất hiện rải rác trong các note Boris khác trong kho — coding largely solved (Lenny's Podcast), printing press (nhiều note), product overhang (Sequoia), tech credit (hoãn việc chờ model). Điểm mới đáng giữ là khung friction/transaction cost nối ba kỷ nguyên và định nghĩa singularity hẹp, kiểm chứng được bằng quan sát (xây nhanh hơn lên kế hoạch) thay vì tuyên bố về trí tuệ máy. Hình 2 cho thấy hệ quả phía cung: khi prompting là "ngôn ngữ", dân số viết được phần mềm tiềm năng nhảy từ 47 triệu lên toàn bộ nhân loại — nhưng đó là tiềm năng, không phải thực tế tiếp cận, kỹ năng diễn đạt và kiểm chứng.

## Áp dụng thế nào

1. **Đo friction của quy trình của bạn, không chỉ tốc độ viết code.** Liệt kê các nút thắt quanh coding (design, permission, review, merge, security review, release) và gỡ từng cái như tác giả mô tả; hạ tầng biểu diễn bằng code cho đòn bẩy kép vì model sửa được cả code lẫn đường đưa code ra production.
2. **Chuyển đầu tư sang articulating.** Trước khi giao việc cho agent, viết rõ ba thứ: bài toán sản phẩm, thiết kế hệ thống mức cao, và cách kiểm chứng giả định/kết quả. Nếu chưa nói rõ được, đó là nút thắt thật — không phải tốc độ gõ code.
3. **Thay roadmap dài hạn bằng process iterate.** Khi thời gian hoàn thành sụp xuống, roadmap sáu tháng tự lỗi thời trước khi xong. Đặt mục tiêu + cách tiếp cận chung, để người/sub-team tự quyết đường đi, và rút ngắn chu kỳ quyết định "xây gì tiếp".
4. **Biến mỗi failure thành test case tự động.** Bug lọt qua mọi kiểm tra không kết thúc bằng sửa tay: xét lại vì sao kiểm tra bỏ sót, thêm kiểm tra tự động bắt đúng lớp lỗi đó, để cùng một failure không tái diễn (đây cũng là tinh thần "encode the fix" trong note Reflecting on a Year of Claude Code).
5. **Mở rộng phạm vi sở hữu của cá nhân/team nhỏ.** Việc từng cần hàng chục kỹ sư nay một–hai người làm được; giao mảng sản phẩm trọn vẹn thay vì lát cắt hẹp, kèm quyền thử nghiệm và ít thủ tục — nhưng giữ kiểm chứng (test, review tự động) tương xứng với phạm vi.
6. **Kiểm tra giả định "chậm do code" trước khi kết luận.** Nếu dự án vẫn lâu, xác định chậm nằm ở phối hợp phi kỹ thuật, quy trình công ty, hay lái model ra hệ thống mạch lạc — ba nguyên nhân tác giả nêu — rồi xử lý đúng chỗ đó thay vì thêm người viết code.
7. **Dùng định nghĩa singularity hẹp làm thước đo thực dụng.** Hỏi: với việc này, xây thử có nhanh hơn họp lên kế hoạch không? Nếu có, xây bản chạy được để học thay vì tranh luận trên giấy; nếu chưa, phần articulating/kiểm chứng là nơi cần đầu tư.

## Giới hạn

- Số liệu nội bộ Anthropic (gần 100% code do Claude viết, output một kỹ sư bằng 10–100 kỹ sư, lỗi ship giảm đáng kể) và số liệu Google (ba phần tư code mới do AI viết) là tuyên bố của tác giả và nguồn ông dẫn, không có dữ liệu độc lập trong bài để kiểm chứng; note này ghi lại như tuyên bố, không phải sự kiện đã xác minh. Tương tự, độ dài task 50 phút → 30–40 giờ dẫn từ arXiv/METR mà không nêu phương pháp đo trong bài.
- Biểu đồ Hình 1 là proxy tự nhận "không hoàn hảo": số ký tự/chương trình không đo trực tiếp friction, và cách chọn chương trình/ngôn ngữ để vẽ không được mô tả trong bài. Hình 2 là minh hoạ tiềm năng (8,3 tỷ người), không phải số người thực tế tiếp cận được công cụ, biết diễn đạt yêu cầu hay kiểm chứng kết quả.
- Góc nhìn từ trong Anthropic — nơi model, hạ tầng và văn hoá đều thuận lợi bất thường; tác giả tự nêu ngoại lệ (hạ tầng lớn, phối hợp nhiều team, lái model vẫn tốn công) nhưng không định lượng chúng. Việc chuyển kết luận sang tổ chức khác cần xét điều kiện của tổ chức đó.
- Bài có 5 hình: 2 hình mang nội dung đã nhúng (biểu đồ ký tự/chương trình; số người viết được phần mềm). Ba hình còn lại là minh hoạ: cây đòn bẩy Speech → Printing press (c. 1450) → Software (1948) → AI (2024), người đứng trước xoáy "event horizon", và con trỏ prompt ">▮" ở cuối bài — đã đọc, không nhúng vì không mang thêm nội dung ngoài văn bản.
- Đây là bài luận định hướng (principle), không phải hướng dẫn kỹ thuật; các khẳng định về tương lai ("có thể là bằng chứng đầu tiên của general singularity") là suy đoán của tác giả.

## Nguồn

- Boris Cherny, "We are entering the software singularity", blog cá nhân borischerny.com, 21/12/2026: https://borischerny.com/ai/2026/12/21/software-singularity.html (đọc toàn văn trực tiếp 23/12/2026, gồm cả 5 hình).
