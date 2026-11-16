---
title: "Your parallel Agent limit"
author: Addy Osmani
source_url: "https://addyosmani.com/blog/cognitive-parallel-agents/"
date_read: 2026-11-16
topic: loop-va-dieu-phoi
source: addy-osmani
type: principle
applies_to: [solo, team]
tool: []
status: distilled
---

# Your parallel Agent limit

## 1. Tóm tắt

Chạy nhiều agent song song không chỉ là câu chuyện throughput — nó là một dạng lao động nhận thức mới mà gần như chưa ai nói tới. Bạn giữ nhiều problem context trong đầu cùng lúc, ra judgment call liên tục, và gánh thêm lo âu nền vì không biết agent nào đang lặng lẽ làm sai điều gì. Bài viết lập luận: băng thông nhận thức của con người không parallelize được — agent làm phần generate, bạn vẫn làm toàn bộ phần evaluate, decide, trust và integrate, và những việc đó đều single-threaded phía bạn. Tìm ra giới hạn song song của chính mình là một kỹ năng, và đa số sẽ học nó bằng cách khó trước khi học một cách có chủ đích.

## 2. Ý chính

**Song song thực sự đòi hỏi gì ở bạn.** Khi pair với một agent, mô hình nhận thức khá sạch: một active context, một luồng quyết định, một stream output để đánh giá — bạn đi sâu được, nhận ra drift được. Chạy bốn agent cùng lúc là việc khác hẳn về chất: bốn mental model khác nhau, bốn codebase khác nhau, bốn cách framing vấn đề khác nhau, bốn mức trust calibration khác nhau, bốn ước lượng "cái này có thể đang sai lặng lẽ tới mức nào". Phần bị đánh giá thấp nhất không phải cognition chủ động mà là background vigilance — phần tâm trí không thể hoàn toàn thư giãn vì biết có thứ gì đó có thể đang lệch khỏi quỹ đạo trong một thread bạn chưa kiểm tra 20 phút. Tác giả gọi đó là *ambient anxiety tax*: nó không hiện trong task list, nhưng rút từ cùng một reservoir như mọi thứ khác.

**Comprehension debt nhân lên theo thread.** Bài viết nối với khái niệm comprehension debt mà tác giả từng viết: khi để agent generate nhanh hơn tốc độ bạn hiểu được, debt tích lũy. Trong một session, debt đó bị giới hạn. Trong session song song, nó nhân lên đồng thời qua các thread, và bạn không phải lúc nào cũng biết thread nào đang chạy khoản nợ lớn nhất.

**Tải thực sự nằm ở đâu — 3 nguồn:**
- **Context switching đắt hơn vẻ ngoài.** Chuyển giữa các agent nghĩa là nạp lại mental model: task bắt đầu từ đâu, agent đã chốt approach nào, quyết định 30 phút trước giờ đang ràng buộc điều gì là chấp nhận được. Nghiên cứu về task switching cho thấy chi phí không nằm ở cú switch mà ở thời gian phục hồi — với bốn thread song song, bạn trả thuế đó liên tục, và lần phục hồi chưa bao giờ hoàn tất trước cú switch tiếp theo.
- **Judgment call không batch hay defer được.** Kỳ vọng ban đầu là agent song song sẽ giải phóng bandwidth bằng cách làm việc nền — và chúng có làm vậy — nhưng chúng cũng tạo ra stream liên tục những khoảnh khắc cần judgment, gây ngắt quãng: approach này có khớp architecture principle không? Có nên dừng thread này và redirect không? Lỗi này recoverable hay dấu hiệu drift nền tảng? Những thứ này không xếp hàng chờ được như email.
- **Trust calibration overhead, vô hình cho tới khi không còn vô hình.** Mỗi session agent mang một calibration động, ngầm định: đầu session bạn theo dõi sát; giữa session đang tốt, bạn nới dây dài hơn. Nhưng calibration đó phải duy trì riêng cho từng thread — và nó suy giảm khi bạn không theo dõi. Khoảnh khắc nhận ra mình đã mất dấu trust của một thread đang ở đâu, bạn quay lại đọc lại mọi thứ nó đã làm. Đó thường là thứ biến một buổi sáng năng suất thành buổi sáng kiệt sức.

**Vì sao thêm agent không scale tuyến tính.** Có một phép toán quyến rũ: một agent ship feature trong 40 phút, chạy bốn agent thì có bốn feature trong cùng cửa sổ thời gian. Phép toán đó đúng với throughput, sai với con người. Băng thông nhận thức của bạn không parallelize. Agent làm phần generate; bạn vẫn làm toàn bộ phần evaluate, decide, trust, integrate — tất cả single-threaded phía bạn. Cái scale được là throughput of supervision, không phải throughput of understanding. Bạn có thể supervise nhiều agent hơn số agent bạn hiểu sâu được — nhưng supervision không có understanding chính là nơi comprehension debt sống: code ship, còn mental model của bạn về thứ vừa build tụt lại phía sau với mỗi thread thêm vào. Đây là lý do metaphor conductor trong bài "The Code Agent Orchestra" vẫn đúng: conductor không chơi mọi nhạc cụ — họ giữ toàn bộ bản nhạc. Nhưng giữ toàn bộ bản nhạc thì kiệt sức chính vì nó là whole-system awareness, và bạn không thể mở rộng nó bằng cách cố gắng hơn.

**Tìm giới hạn của mình là một kỹ năng.** Hầu hết sẽ tìm ra nó bằng cách khó: session bắt đầu tốt với hai agent, thấy ổn nên thêm agent thứ ba, thêm agent thứ tư, và tới trưa bạn không còn review cẩn thận nữa — chỉ accept output. Nó không cảm giác như thất bại; nó cảm giác như năng suất. Giới hạn không phải con số cố định, nó dịch chuyển theo: độ phức tạp của từng thread (hai agent làm architectural problem mới lạ sẽ làm bạn kiệt sức nhanh hơn bốn agent làm migration có biên rõ); chất lượng spec upfront (brief mơ hồ tạo ambiguity giữa chừng kéo bạn quay lại thread liên tục; brief sắc nét với acceptance criteria rõ ràng làm thread tự chứa hơn — viết brief đúng trước khi spawn không phải overhead, mà là thứ cho phép bạn thực sự rời đi); thời lượng session (session ngắn, time-boxed khác hẳn về căn bản với session mở — không có end state xác định, bạn giữ open loop vô thời hạn); và cả trạng thái trong ngày (giới hạn vào ngày ngủ đủ, ít meeting khác hẳn chiều thứ Năm sau 6 giờ họp liên tục — dùng cùng số agent cho cả hai là miscalibration mà đa số không nhận ra cho tới khi đã burnout).

**Tác giả đã thay đổi gì.** Thứ nhất, đối xử session agentic dài như deep focus work: time-boxed, với scope rõ ràng cho từng thread. Cụ thể: định nghĩa thời lượng session *trước khi* spawn bất cứ thứ gì, và size scope của task cho vừa cửa sổ đó. Muốn chạy session 2 giờ với 3 thread thì scope mỗi thread thành thứ giải quyết được trong cửa sổ đó, với output review được trong 30 phút mỗi thread. Task không vừa shape đó thì hoặc chia nhỏ ra, hoặc giảm thread count. Time-boxing tạo checkpoint tự nhiên ngăn drift lặng lẽ — bạn check-in không phải vì lo lắng, mà vì session đã kết thúc. Nó cũng đổi tải lo âu nền: thread mở mang vigilance vô thời hạn; thread time-boxed mang vigilance có giới hạn — khác biệt đó nhân lên qua cả tuần. Thứ hai, chấp nhận rằng 3 thread tập trung, review kỹ tạo ra nhiều output dùng được hơn 6 thread mình chỉ supervise nửa vời. Throughput trông đẹp hơn với 6; code mình sẵn sàng merge mà không cần pass thứ hai thì đẹp hơn với 3. Giới hạn của tác giả cho một session điển hình là khoảng 3-4 thread tùy độ phức tạp — và biết con số đó nghĩa là ngừng coi "ít thread hơn" là thất bại.

**Cách calibrate có chủ đích.** Bắt đầu với số thread ít hơn một so với cảm giác đúng — cám dỗ là đẩy số agent lên tới khi có thứ gì vỡ; đảo ngược lại giúp bạn calibrated thay vì reactive. Theo dõi chất lượng review, không phải số agent: khi niềm tin vào thứ bạn đang accept bắt đầu giảm trước khi session kết thúc, bạn đã tìm thấy giới hạn cho session đó — tín hiệu đó trung thực hơn bất kỳ rule of thumb nào. Chú ý tín hiệu lo âu sớm: cảm giác không hoàn toàn biết chuyện gì đang xảy ra trong một thread chính là thông tin; khi nó xuất hiện đồng thời ở hơn một thread, bạn đã ở capacity. Và thử giảm scope trước khi giảm số lượng: thường lever không phải "chạy ít agent hơn" mà là "giao cho mỗi agent task chặt hơn" — scope chặt hơn mỗi thread làm giảm mental overhead từng thread mang theo, thực chất nâng số agent bạn chạy được trong khi vẫn thực sự nắm được công việc.

**Phần chưa được nói đủ.** Cuộc trò chuyện về AI coding agent gần như hoàn toàn xoay quanh agent làm được gì; nó cũng cần nói về con người sustain được gì. Giới hạn không phải thất bại cá nhân: working memory có giới hạn, context switching tốn chi phí thật, vigilance hữu hạn. Kỹ sư khai thác được nhiều nhất từ parallel agent về dài hạn sẽ không phải người chạy nhiều nhất cùng lúc — mà là người biết phân biệt throughput với understanding, và đối xử với khác biệt đó như một ràng buộc để thiết kế quanh nó, không phải điểm yếu để cố vượt qua. **Tìm ra giới hạn song song của chính mình là một kỹ năng. Đa số sẽ học nó bằng cách khó trước khi học có chủ đích. Mục tiêu là rút ngắn khoảng cách đó.**

Nhận xét thêm: bài viết dựa trên trải nghiệm cá nhân của tác giả và một nhận xét của Simon Willison (chạy 4 agent song song, làm tới 11 giờ sáng thì kiệt sức cả ngày) — không có nghiên cứu định lượng riêng về giới hạn thread tối ưu; con số 3-4 thread là giới hạn cá nhân của tác giả, không phải chuẩn chung.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Định giới hạn khởi điểm:** bắt đầu session song song với số thread ít hơn một so với cảm giác đúng (ví dụ thấy 4 là ổn thì chạy 3).
- [ ] **Bước 2 — Time-box trước khi spawn:** định nghĩa thời lượng session trước, rồi size scope mỗi thread cho vừa cửa sổ đó — output mỗi thread phải review được trong khoảng 30 phút.
- [ ] **Bước 3 — Viết brief sắc nét trước khi spawn:** mỗi thread có outcome, acceptance criteria rõ ràng — brief tốt là thứ cho phép bạn thực sự rời khỏi thread mà không bị kéo quay lại vì ambiguity.
- [ ] **Bước 4 — Theo dõi chất lượng review, không phải số agent:** trong session, khi niềm tin vào thứ mình đang accept bắt đầu giảm, dừng lại — đó là tín hiệu đã chạm giới hạn của session đó, dù số thread vẫn "trông ổn".
- [ ] **Bước 5 — Lắng nghe tín hiệu lo âu:** cảm giác "không hoàn toàn biết chuyện gì đang xảy ra trong thread này" là thông tin; khi nó xuất hiện ở hơn một thread cùng lúc, bạn đã ở capacity — giảm scope hoặc dừng spawn thêm.
- [ ] **Bước 6 — Giảm scope trước khi giảm số lượng:** khi thấy quá tải, thử giao task chặt hơn cho mỗi agent trước; scope chặt làm giảm mental overhead từng thread và thực chất nâng số thread bạn chạy được.
- [ ] **Bước 7 — Đừng coi ít thread là thất bại:** 3 thread tập trung, review kỹ cho ra nhiều code merge được hơn 6 thread supervise nửa vời; ghi lại giới hạn của mình cho từng loại session (độ phức tạp, thời lượng, trạng thái trong ngày) thay vì dùng một con số cố định cho mọi ngày.

## 4. Giới hạn

- Con số 3-4 thread là giới hạn cá nhân của tác giả cho session điển hình, không phải kết quả nghiên cứu — giới hạn của mỗi người dịch chuyển theo độ phức tạp thread, chất lượng spec, thời lượng session và trạng thái trong ngày.
- Bài viết tập trung vào chi phí nhận thức của người supervise, không đưa ra giải pháp tooling (dashboard, check-in tự động...) để giảm tải — muốn giảm tải bằng tool thì xem thêm "The Code Agent Orchestra" và "Your AI coding agents need a manager".
- Các khái niệm "ambient anxiety tax" và "comprehension debt" là framing của tác giả, không phải thuật ngữ nghiên cứu đã chuẩn hóa; phần trích dẫn nghiên cứu task switching trong bài không kèm nguồn cụ thể.
- Bài viết giả định bạn là người review cuối cùng mọi output; trong team có reviewer thứ hai hoặc quality gate tự động, giới hạn cá nhân có thể cao hơn — nhưng comprehension debt vẫn tích lũy ở cấp team.

## 5. Nguồn

- Bài gốc: https://addyosmani.com/blog/cognitive-parallel-agents/
- Tác giả: Addy Osmani
- Ngày đọc: 2026-11-16
- Ngày đăng bài gốc: 2026-04-07
- Bài viết tham chiếu: Simon Willison về trải nghiệm chạy 4 agent song song; bài "The Code Agent Orchestra" (metaphor conductor) và bài về management model của cùng tác giả.
