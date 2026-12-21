---
title: "Tech Credit"
author: "Boris Cherny"
source_url: "https://x.com/bcherny/status/2133385146942529738"
date_read: 2026-12-21
topic: phan-doan-con-nguoi
source: boris-cherny
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: [Claude Code]
status: distilled
---

# Tech Credit

## 1. Tóm tắt

Post X ngắn của Boris Cherny (17/12/2026) đặt tên cho một hành vi mới anh quan sát trong chính team của mình tại Anthropic: khi model ngày càng thông minh, mọi người bắt đầu **hoãn việc sang tương lai** — thay vì build feature hôm nay, họ đẩy nó sang một hai tháng nữa, khi model mạnh hơn sẽ build tốt hơn và nhanh hơn. Boris gọi hiện tượng này là **Tech Credit**, đối ngược với tech debt: tech debt là làm ngay và trả giá sau, Tech Credit là chờ bây giờ và hưởng lợi sau. Anh đưa hai cách đọc cùng lúc. Cách đọc thiện chí: đây là hệ quả phụ của tiến bộ tăng tốc và opportunity cost ngày càng lớn của thời gian con người — vì product overhang (phần sản phẩm model đã đủ sức làm nhưng chưa ai build) còn rất lớn, một giờ engineering ship được thứ gì đó thường đáng giá hơn một giờ tiến triển chậm chạp trên bài toán mà model tương lai sẽ xử lý nhanh gọn. Cách đọc kém thiện chí, do chính anh nêu: engineer đang lười dần, kỳ vọng model làm nhiều hơn, và ngày càng "dị ứng" với việc model không làm được khá tự chủ. Hai bổ sung cùng ngày: tên thay thế "tech deflation", và heuristic quyết định khi được hỏi — "I try it with today's model and see how it goes." Đây là note ngắn nhưng là mảnh ghép còn thiếu trong cụm Boris của kho: các note trước nói model mạnh lên làm thay đổi *cách* làm việc; note này nói nó bắt đầu làm thay đổi *khi nào* người ta quyết định làm việc.

## 2. Ý chính

1. **Hiện tượng: hoãn việc có chủ đích vì kỳ vọng model tương lai.** "People on the team deferring work to the future, when newer models will be able to do the work more easily." Đơn vị hoãn cụ thể: một feature lẽ ra build hôm nay bị đẩy sang một hai tháng nữa. Đây không phải trì hoãn vì thiếu người hay đổi ưu tiên sản phẩm, mà vì chính đường cong năng lực model trở thành một biến trong quyết định lập kế hoạch — chờ đợi trở thành một chiến lược có lý do.
2. **Định nghĩa bằng đối nghịch với tech debt.** Tech debt: làm việc bây giờ, trả chi phí sau (vay từ tương lai). Tech Credit: không làm bây giờ, thu lợi sau (cho tương lai vay — hay đúng hơn, đặt cược rằng tương lai sẽ rẻ hơn). Tên thay thế Boris đề xuất cùng ngày, "tech deflation", nói rõ cơ chế hơn: cùng một công việc, càng chờ thì chi phí thực hiện càng co lại vì model mạnh lên — giảm phát của chi phí engineering theo thời gian.
3. **Cách đọc thiện chí: opportunity cost của giờ người tăng khi công cụ mạnh lên.** Lập luận gồm hai vế. Vế một: tiến bộ đang tăng tốc, nên xác suất model một hai tháng nữa làm tốt hơn hẳn là cao. Vế hai: product overhang lớn — có rất nhiều thứ model hiện tại đã build được mà chưa ai build — nên một giờ engineering dùng để ship một thứ trong vùng overhang đó thường có giá trị hơn một giờ mài giũa chậm một bài toán nằm ngoài khả năng tự chủ của model hôm nay nhưng sẽ nằm trong khả năng của model tương lai. Hoãn, trong cách đọc này, là phân bổ lại giờ người khan hiếm sang nơi nó tạo giá trị ngay.
4. **Cách đọc kém thiện chí: dị ứng với việc không tự chủ được.** Boris tự nêu mặt trái: "we (engineers) are becoming lazier, expect models to do more, and are growing increasingly allergic to work that the model cannot do fairly autonomously." Nguy cơ không nằm ở từng quyết định hoãn cụ thể mà ở ngưỡng chịu đựng bị hạ dần: việc nào model không làm gần như tự động được thì cảm thấy không đáng bắt đầu, kể cả khi nó đáng làm và model hôm nay cộng với người vẫn làm được. Phản ứng bên ngoài cùng ngày đẩy cách đọc này xa hơn — dax gọi nó là procrastination: người có token không giới hạn lại sản xuất rất ít, vì "why bother doing anything" khi model sau sẽ làm thay.
5. **Heuristic quyết định: thử với model hôm nay trước.** Khi được hỏi tiêu chuẩn nào để quyết định làm ngay hay chờ, Boris không đưa công thức mà đưa một phép thử: "I try it with today's model and see how it goes." Tức quyết định hoãn phải dựa trên bằng chứng thực nghiệm về khoảng cách năng lực hiện tại — đã thử và thấy model hôm nay vật lộn thật — chứ không dựa trên cảm giác chung chung rằng việc này "khó" hay kỳ vọng mơ hồ về model sau. Heuristic này cũng là van an toàn chống cách đọc kém thiện chí: nếu chưa thử, bạn không biết mình đang tối ưu opportunity cost hay đang né việc.
6. **Bối cảnh làm cho quan sát có trọng lượng.** Đây không phải suy đoán từ bên ngoài: Boris mô tả hành vi trong team của chính anh, tại công ty đang build các model đó — nơi kỳ vọng về model tương lai có cơ sở thông tin tốt nhất và product overhang được cảm nhận trực tiếp nhất. Nó cũng nối thẳng với các luận điểm đã có trong kho: product overhang (Sequoia, Odd Lots), model chứ không phải harness quyết định tăng trưởng, và mốc "Claude ngang trình lập trình" tháng 11/2025 trong essay NYT — Tech Credit là hệ quả hành vi bậc hai của chính những điều đó: khi năng lực tăng đủ nhanh và đủ dự đoán được, lịch trình làm việc bắt đầu uốn theo lịch phát hành model.

Nhận xét thêm: Tech Credit là một khoản đặt cược có lãi suất âm — nó chỉ sinh lời nếu model tiếp theo thật sự đến, đủ mạnh, đúng vào khoảng thời gian đã giả định khi quyết định không bắt đầu. Ba rủi ro post không nêu: yêu cầu có thể thay đổi trong lúc chờ (feature hoãn có thể không còn cần, hoặc cần khác đi); việc hoãn tích tụ thành một hàng đợi ẩn không ai theo dõi như backlog thật; và kỹ năng phán đoán "việc này model sau sẽ làm nhanh" tự nó cần được hiệu chỉnh bằng phép thử ở ý 5, nếu không mọi việc khó đều trông giống việc của model tương lai. Đặt cạnh tech debt: nợ kỹ thuật ít nhất còn nhìn thấy được trong code; tín dụng kỹ thuật nằm trong lịch và trong đầu người, nên dễ bị quên hơn.

## 3. Áp dụng thế nào

1. Khi cân nhắc hoãn một feature vì "model sau sẽ làm tốt hơn", viết quyết định ra như một khoản tín dụng có kỳ hạn: hoãn tới khi nào, kỳ vọng model lúc đó làm được gì cụ thể, và việc gì sẽ được ship thay vào giờ người tiết kiệm được. Không điền được ba ô đó thì đó là né việc, không phải Tech Credit.
2. Trước khi hoãn, chạy phép thử của Boris: giao việc cho model hôm nay và xem nó đi được bao xa. Chỉ hoãn khi khoảng cách năng lực là thật và đo được — model vật lộn ở phần cốt lõi — chứ không phải vì việc trông khó hoặc nhàm.
3. Chỉ hoãn khi product overhang thật sự còn lớn với bạn: tức có sẵn một danh sách việc model hiện tại làm tốt và đáng ship ngay để lấp giờ người được giải phóng. Nếu không có việc thay thế giá trị hơn, opportunity cost bằng không và lập luận thiện chí sụp đổ.
4. Theo dõi hàng đợi hoãn như backlog thật: mỗi mục có ngày xem lại gắn với mốc model dự kiến, và khi mốc đến thì quyết định lại bằng phép thử mới — build, hoãn tiếp có lý do mới, hay hủy vì yêu cầu đã đổi. Đừng để tín dụng đáo hạn trong im lặng.
5. Tự kiểm tra dấu hiệu dị ứng: nếu bạn thấy mình ngày càng chỉ nhận việc model làm gần như tự chủ được và né mọi việc cần ngồi cùng nó vật lộn, đó là cách đọc kém thiện chí đang thắng. Việc khó hôm nay đôi khi chính là nơi judgment của bạn tạo giá trị — và là dữ liệu để biết model thiếu gì.
6. Trong team, làm cho quyết định hoãn minh bạch như quyết định vay nợ: ai đề xuất, dựa trên phép thử nào, kỳ vọng model nào, xem lại khi nào. Tech debt được quản lý vì nó được gọi tên; Tech Credit cũng vậy.

## 4. Giới hạn

- Post gốc chỉ khoảng 1.000 ký tự: một quan sát hành vi và một cái tên, không số liệu — không biết bao nhiêu feature bị hoãn, hoãn bao lâu, hay kết quả khi model mới đến có đúng kỳ vọng không. Cả cách đọc thiện chí lẫn kém thiện chí đều là diễn giải của tác giả, chưa được kiểm chứng bằng dữ liệu team.
- Bối cảnh quan sát là team tại Anthropic — nơi thông tin về model sắp ra tốt hơn hẳn mặt bằng chung và product overhang lớn bất thường. Với team không biết lịch model và ít việc chờ ship, cùng một hành vi hoãn có thể thuần túy là trì hoãn; heuristic thử-với-model-hôm-nay là phần chuyển giao được, còn kết luận opportunity cost thì phụ thuộc bối cảnh.
- Hai fold-in cùng ngày (tên "tech deflation", heuristic "I try it with today's model and see how it goes") lấy qua nguồn thứ cấp đưa tin lại (ai-roundup, aicodingweekly, lookonchain), chưa xác minh được status ID gốc của các reply; phản ứng của dax và ghi chú rằng một blog ngách đã dùng cụm "tech credit" từ tháng 11/2025 cũng theo các nguồn đó.
- Post không bàn chi phí của việc chờ: yêu cầu thay đổi, đối thủ ship trước, hay việc hoãn làm mất momentum và ngữ cảnh. Note bổ sung các rủi ro này trong phần nhận xét thêm, không phải ý của tác giả.

## 5. Nguồn

- Boris Cherny, post X, 17/12/2026 09:13 giờ Việt Nam: https://x.com/bcherny/status/2133385146942529738 — đọc toàn văn qua mirror fxtwitter API ngày 21/12/2026.
- Bổ sung cùng ngày qua nguồn thứ cấp: "Another possible name for this: tech deflation" và reply "I try it with today's model and see how it goes" (AI Roundup 17/12/2026, https://ai-roundup.rinti.se/issues/2026-12-17-anthropics-agent-teams-gemini-titanium-replit-buys-cline-safety-staff-testify.html); phản ứng của dax gọi là procrastination (AI Coding Daily 17/12/2026, https://aicodingweekly.news/stories/tech-credit-boris-cherny-dax-procrastination).
