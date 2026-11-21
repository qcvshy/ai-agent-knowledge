---
title: "Software 2.0"
author: "Andrej Karpathy"
source_url: "https://karpathy.medium.com/software-2-0-a64152b37c35"
date_read: 2026-11-21
topic: phan-doan-con-nguoi
source: andrej-karpathy
type: principle
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Software 2.0

## 1. Tóm tắt

Bài viết gốc trên Medium của Karpathy (11/11/2017, 9 phút đọc) là bài đặt tên cho cả một kỷ nguyên: neural network không phải "chỉ là một công cụ nữa trong hộp đồ machine learning" — chúng là sự khởi đầu của một thay đổi căn bản trong cách phát triển software. **Software 1.0** là code do con người viết tường minh (Python, C++...); **Software 2.0** là chương trình viết bằng ngôn ngữ trừu tượng, con người không đọc được — trọng số (weights) của neural network — và không ai viết trực tiếp, mà được tìm ra bằng tối ưu hoá (optimization) dựa trên một mục tiêu đo được. Hệ quả thực tế: phần lớn công việc "lập trình" trong stack 2.0 chuyển thành thu thập, làm sạch và gắn nhãn dataset — và toàn bộ hệ sinh thái tooling (IDE, GitHub, package manager) của 1.0 đều cần được phát minh lại cho 2.0. Đây là bài gốc mà mọi bài Karpathy khác trong kho đều dựa vào: "Verifiability" mở rộng nó thành khung dự đoán tự động hoá, "Sequoia Ascent 2026 summary" nối tiếp thành Software 3.0.

## 2. Ý chính

**Neural network không phải một classifier tốt hơn — mà là một cách viết software mới.** Cách hiểu sai thường gặp là coi neural network như "một tool nữa trong hộp đồ ML": có ưu/nhược điểm, dùng được chỗ này chỗ kia, đôi khi thắng Kaggle. Karpathy cho rằng cách hiểu đó bỏ lỡ bức tranh lớn: network là sự khởi đầu của một thay đổi căn bản trong cách phát triển software — Software 2.0.

**Software 1.0: con người chỉ ra một điểm cụ thể trong không gian chương trình.** Stack cổ điển được viết bằng Python, C++... gồm các chỉ dẫn tường minh cho máy tính. Mỗi dòng code con người viết ra là cách xác định một điểm cụ thể trong "program space" có hành vi mong muốn.

![Ảnh code minh hoạ Software 1.0 — đoạn code nhiều màu trên nền tối](assets/software-2.0/fig-a-software-1-code.jpeg)

[Hình 1 — ảnh minh hoạ Software 1.0: một đoạn code nhiều màu, hơi mờ, trên nền tối; đọc được các mảnh như `return`, `function`, `if`, dấu ngoặc và toán tử — tức code do con người viết, đúng như định nghĩa ở đoạn trên. Hình mang tính minh hoạ, không chứa diagram hay số liệu.]

**Software 2.0: chương trình là trọng số, không ai viết trực tiếp.** Ngược lại, Software 2.0 được viết bằng ngôn ngữ trừu tượng hơn nhiều, con người không thân thiện — trọng số của neural network. Không ai trực tiếp viết code này, vì một network điển hình có hàng triệu trọng số, và viết code trực tiếp bằng trọng số thì rất khó ("I tried" — tác giả cho biết ông đã thử).

![Sơ đồ mạng neural với mọi trọng số ghi bằng số](assets/software-2.0/fig-b-weights-diagram.png)

[Hình 2 — sơ đồ một mạng neural nhỏ với mọi trọng số ghi bằng số: lớp vào IL có 2 node (đầu vào σ_ex, σ_ey), hai lớp ẩn HL1 (node 1, 2, 3, … 12) và HL2 (node 1, 2, … 9), lớp ra OL có 2 node (đầu ra C_x, C_y); mỗi cạnh nối đều ghi một giá trị trọng số, ví dụ -4.3942, 7.762, 8.5568, 1.7398, -0.1999, 3.2954, 6.6242, -14.280, -6.8666, 5.0538. Hình này là minh chứng trực quan cho câu "coding directly in weights is kind of hard": toàn bộ "code" của network là một rừng số không đọc được, không có cấu trúc tường minh nào để con người viết tay.]

**Cách viết chương trình 2.0: mô tả mục tiêu, phác khung, rồi tìm kiếm.** Thay vì viết code, ta làm 3 việc: (1) mô tả mục tiêu về hành vi của chương trình mong muốn (ví dụ: "thỏa dataset các cặp input-output mẫu", hoặc "thắng một ván cờ Go"); (2) viết một khung code thô (kiến trúc neural network) xác định một tập con của không gian chương trình để tìm kiếm; (3) dùng tài nguyên tính toán để tìm kiếm trong tập đó một chương trình hoạt động được. Với neural network, ta giới hạn tìm kiếm trong một tập con liên tục của không gian chương trình, nơi quá trình tìm kiếm có thể (khá bất ngờ) trở nên hiệu quả nhờ backpropagation và stochastic gradient descent.

![Sơ đồ Program space: Software 1.0 là một điểm, Software 2.0 là một vùng được tìm bằng optimization](assets/software-2.0/fig-c-program-space.png)

[Hình 3 — sơ đồ "Program space", hình trung tâm của bài: một vòng tròn lớn là toàn bộ không gian chương trình, với mũi tên hai đầu ghi "Program complexity" (độ phức tạp của chương trình). Một chấm đỏ nhỏ được mũi tên đỏ ghi "Software 1.0" chỉ tới — tức 1.0 chỉ là một điểm cụ thể trong không gian. Một vùng màu xanh lớn được mũi tên xanh ghi "Software 2.0", bên trong có một đường zigzag với mũi tên ghi "(optimization)" — tức 2.0 là cả một vùng liên tục được tìm kiếm bằng tối ưu hoá. Tóm lại bằng hình: 1.0 chọn điểm, 2.0 tìm vùng.]

**Phép loại suy biên dịch: dataset là source code, training là compiler.** Ở Software 1.0, source code do con người viết (ví dụ vài file .cpp) được biên dịch thành binary làm việc hữu ích. Ở Software 2.0, source code thường gồm (1) dataset định nghĩa hành vi mong muốn và (2) kiến trúc neural network làm khung thô, còn nhiều chi tiết (trọng số) để điền vào. Quá trình train neural network chính là biên dịch dataset thành binary — network cuối cùng. Vì kiến trúc và hệ thống training ngày càng được chuẩn hoá thành hàng hoá (commodity), phần lớn công việc "phát triển software" chủ động chuyển thành thu thập (curating), mở rộng (growing), xử lý (massaging) và làm sạch (cleaning) dataset có nhãn. Đội ngũ cũng tách làm hai: các "lập trình viên 2.0" (người gắn nhãn dữ liệu) chỉnh sửa và mở rộng dataset, trong khi một số ít lập trình viên 1.0 duy trì code hạ tầng training, analytics, visualization và giao diện gắn nhãn.

**Vì sao chuyển đổi này xảy ra: thu thập dữ liệu dễ hơn viết chương trình.** Với một phần lớn các bài toán thực tế, thu thập dữ liệu (hay nói chung, xác định hành vi mong muốn) dễ hơn nhiều so với viết tường minh chương trình. Vì vậy ngành đang chứng kiến quá trình chuyển đổi lớn, trong đó nhiều code 1.0 được port sang code 2.0. Câu kết của đoạn này: "Software (1.0) is eating the world, and now AI (Software 2.0) is eating software."

**Quá trình chuyển đổi đang diễn ra — 6 ví dụ.**
- **Visual Recognition:** trước đây là engineered features + một ít ML ở cuối (ví dụ SVM); sau đó là CNN mạnh hơn nhiều nhờ dataset lớn (ImageNet) và tìm kiếm trong không gian kiến trúc CNN; gần đây người ta không còn tin vào khả năng tự tay viết kiến trúc nữa mà bắt đầu tìm kiếm trên cả kiến trúc.
- **Speech recognition:** trước đây nhiều preprocessing, gaussian mixture models và hidden markov models; nay gần như hoàn toàn là neural net. Câu nói đùa thường được trích, gán cho Fred Jelinek (1985): "Every time I fire a linguist, the performance of our speech recognition system goes up."
- **Speech synthesis:** trước đây là các cơ chế stitching (nối ghép); nay state of the art là các ConvNet lớn (ví dụ WaveNet) sinh trực tiếp tín hiệu audio thô.
- **Machine Translation:** trước đây là phrase-based statistical techniques; nay neural network nhanh chóng chiếm ưu thế. Kiến trúc tác giả thích nhất được train trong môi trường đa ngôn ngữ — một model duy nhất dịch từ bất kỳ ngôn ngữ nguồn nào sang bất kỳ ngôn ngữ đích nào — và trong môi trường weakly supervised (hoặc hoàn toàn unsupervised).
- **Games:** các chương trình chơi Go viết tay đã tồn tại từ lâu, nhưng AlphaGo Zero (một ConvNet nhìn trạng thái bàn cờ thô và đi nước) đã trở thành kỳ thủ mạnh nhất; tác giả kỳ vọng kết quả tương tự ở DOTA 2 hay StarCraft.
- **Databases:** cả các hệ thống truyền thống ngoài AI cũng có dấu hiệu chuyển đổi sớm. Ví dụ bài "The Case for Learned Index Structures" thay các thành phần cốt lõi của hệ quản trị dữ liệu bằng neural network, vượt B-Tree tối ưu cache tới 70% tốc độ trong khi tiết kiệm bộ nhớ tới một bậc độ lớn (order-of-magnitude).

**Nhiều ví dụ trên là việc của Google.** Tác giả lưu ý nhiều link trong bài là việc của Google, vì Google lúc đó đi đầu trong việc viết lại phần lớn chính mình thành code 2.0. Bài "One model to rule them all" phác thảo sớm viễn cảnh đó: sức mạnh thống kê của từng domain riêng lẻ được gộp thành một hiểu biết nhất quán về thế giới.

**Lợi ích của Software 2.0 — 8 điểm (so với codebase C++ production của 1.0).**
- **Computationally homogeneous (đồng nhất về mặt tính toán):** một neural network, xét tới bậc nhất, chỉ gồm sandwich của hai phép toán — nhân ma trận và ngưỡng tại 0 (ReLU). So với instruction set của software cổ điển (dị biệt và phức tạp hơn nhiều), chỉ cần implement 1.0 cho một số ít primitive tính toán cốt lõi (ví dụ nhân ma trận) là dễ dàng đưa ra các đảm bảo về correctness/performance hơn.
- **Simple to bake into silicon (dễ đưa xuống silicon):** vì instruction set nhỏ, việc implement network gần với silicon dễ hơn nhiều — ASIC chuyên dụng, neuromorphic chip... Thế giới sẽ thay đổi khi trí tuệ tiêu thụ ít điện trở nên phổ biến khắp nơi: những con chip nhỏ, rẻ có thể tích hợp sẵn một ConvNet pretrained, một bộ nhận dạng giọng nói và một mạng tổng hợp giọng nói WaveNet trong một "protobrain" gắn vào đồ vật.
- **Constant running time (thời gian chạy hằng số):** mỗi lần forward pass của một neural net điển hình tốn đúng cùng một lượng FLOPS — không có biến động theo đường thực thi qua codebase C++ sprawling. Có thể dùng dynamic compute graph, nhưng luồng thực thi thường vẫn bị giới hạn đáng kể — và gần như đảm bảo không bao giờ rơi vào vòng lặp vô hạn ngoài ý muốn.
- **Constant memory use (bộ nhớ dùng hằng số):** không có bộ nhớ cấp phát động ở đâu cả, nên cũng ít khả năng swap ra đĩa hay memory leak phải đi săn trong code.
- **Highly portable (rất dễ mang đi):** một chuỗi phép nhân ma trận dễ chạy trên cấu hình tính toán tùy ý hơn nhiều so với binary hay script cổ điển.
- **Very agile (rất linh hoạt):** muốn code C++ chạy nhanh gấp đôi (đổi lại hiệu năng kém đi nếu cần) thì rất khó tuning hệ thống theo spec mới. Nhưng ở 2.0, lấy network, bỏ một nửa số channel, retrain — và nó chạy nhanh đúng gấp đôi, hoạt động kém hơn một chút. "It's magic." Ngược lại, nếu có thêm data/compute, thêm channel và retrain là chương trình tốt hơn ngay.
- **Modules can meld into an optimal whole (các module có thể hòa thành một tổng thể tối ưu):** software thường được tách thành các module giao tiếp qua public function, API hay endpoint. Nhưng nếu hai module 2.0 vốn train riêng lẻ tương tác với nhau, ta có thể dễ dàng backpropagate xuyên suốt toàn bộ. Tác giả tưởng tượng: trình duyệt web tự thiết kế lại các chỉ dẫn hệ thống tầng thấp 10 tầng bên dưới để load trang hiệu quả hơn; hay thư viện computer vision (ví dụ OpenCV) được tự động tuning trên dữ liệu cụ thể của bạn. Với 2.0, đó là hành vi mặc định.
- **It is better than you (nó giỏi hơn bạn):** cuối cùng và quan trọng nhất — neural network là một đoạn code tốt hơn bất cứ thứ gì bạn hay tôi có thể nghĩ ra, trong một phần lớn các lĩnh vực có giá trị, ít nhất hiện tại là mọi thứ liên quan tới ảnh/video và âm thanh/giọng nói.

**Giới hạn của Software 2.0 — 3 điểm.**
- **Không hiểu được nó làm việc thế nào:** sau tối ưu hoá, ta có network lớn hoạt động tốt nhưng rất khó biết *tại sao*. Nhiều lĩnh vực sẽ phải lựa chọn: dùng model chính xác 90% mà ta hiểu, hay model chính xác 99% mà ta không hiểu.
- **Thất bại theo cách khó lường và âm thầm:** stack 2.0 có thể fail theo những cách không trực quan và đáng xấu hổ, hoặc tệ hơn — "silently fail", ví dụ âm thầm tiếp nhận bias trong dữ liệu training, rất khó phân tích và kiểm tra đúng cách khi kích thước dữ liệu dễ dàng lên tới hàng triệu mẫu.
- **Còn nhiều tính chất kỳ lạ đang được khám phá:** ví dụ sự tồn tại của adversarial examples và các cuộc tấn công (attacks) cho thấy bản chất khó lường của stack này.

**Lập trình trong stack 2.0: công việc là dataset, và tooling còn thiếu.**
- Software 1.0 là code ta viết; Software 2.0 là code do optimization viết ra dựa trên tiêu chí đánh giá (ví dụ "phân loại đúng dữ liệu training này"). Bất kỳ môi trường nào mà chương trình không hiển nhiên nhưng hiệu năng có thể được đánh giá lặp đi lặp lại (phân loại đúng ảnh? thắng ván Go?) đều sẽ chịu sự chuyển đổi này, vì optimization tìm được code tốt hơn con người viết.

![Ảnh chụp tweet của Karpathy: "Gradient descent can write code better than you. I'm sorry."](assets/software-2.0/fig-d-gradient-descent-tweet.png)

[Hình 4 — ảnh chụp tweet của Karpathy, 3:56 PM ngày 04/08/2017: "Gradient descent can write code better than you. I'm sorry." (343 Retweets, 1.161 Likes). Bên dưới là reply của David Pfau (@pfau, 05/08/2017) chỉ gồm một ảnh GIF với chữ "WHAT" (18 likes). Hình minh hoạ bằng giọng đùa cho ý của đoạn này: optimization tìm được code tốt hơn con người viết.]
- **Góc nhìn (lens) quyết định cách ngoại suy:** nếu nhận ra Software 2.0 là một programming paradigm mới nổi thay vì chỉ coi neural network là một classifier khá tốt trong ML, các ngoại suy trở nên rõ ràng hơn, và còn rất nhiều việc phải làm.
- **Khoảng trống tooling lớn nhất là IDE cho 2.0:** ta đã xây rất nhiều tooling hỗ trợ con người viết code 1.0 — IDE mạnh với syntax highlighting, debugger, profiler, go to def, tích hợp git... Trong stack 2.0, lập trình được thực hiện bằng cách tích lũy, xử lý và làm sạch dataset. Ai sẽ phát triển IDE Software 2.0 đầu tiên, hỗ trợ mọi workflow thu thập, visualize, làm sạch, gắn nhãn và tìm nguồn dataset? Ví dụ: IDE đẩy lên những ảnh mà network nghi ngờ bị gắn nhãn sai dựa trên per-example loss, hoặc hỗ trợ gắn nhãn bằng cách gợi ý nhãn từ dự đoán, hoặc gợi ý ví dụ hữu ích để gắn nhãn dựa trên độ không chắc chắn (uncertainty) của dự đoán.
- **GitHub cho 2.0?** GitHub là ngôi nhà rất thành công cho code 1.0. Có chỗ cho một "GitHub Software 2.0" không? Trong đó repository là dataset và commit là các lần thêm/sửa nhãn.
- **Conda cho 2.0?** Các package manager truyền thống và hạ tầng serving liên quan (pip, conda, docker...) giúp deploy và compose binary dễ hơn. Làm thế nào để deploy, chia sẻ, import và làm việc hiệu quả với binary 2.0? Đâu là phiên bản conda cho neural network?
- **Ngắn hạn và dài hạn:** trong ngắn hạn, Software 2.0 sẽ ngày càng phổ biến trong bất kỳ domain nào mà việc đánh giá lặp lại là khả thi và rẻ, và thuật toán khó thiết kế tường minh. Về dài hạn, tương lai của paradigm này sáng sủa, vì ngày càng rõ rằng khi ta phát triển AGI, nó chắc chắn sẽ được viết bằng Software 2.0.

Nhận xét thêm: bài này là bài gốc của cả chuỗi 1.0 → 2.0 → 3.0 trong kho — "Verifiability" (17/11/2025) lấy chính Software 2.0 làm tiền đề rồi đổi trục dự đoán từ specifiability sang verifiability; "Sequoia Ascent 2026 summary" nối tiếp thành Software 3.0, trong đó chương trình là context window. Nhận xét thêm: các ví dụ công nghệ trong bài gắn với trạng thái 2017 (WaveNet, AlphaGo Zero, DOTA 2/StarCraft còn là kỳ vọng, "One model to rule them all") — một số dự báo đã thành hiện thực, một số chi tiết đã lỗi thời; giá trị còn lại của bài là khung paradigm, không phải danh sách công nghệ cụ thể.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Trước khi viết code cho một bài toán, hỏi "thu thập dữ liệu có dễ hơn viết chương trình không?":** nếu hành vi mong muốn dễ mô tả bằng ví dụ (dataset input-output) hơn là bằng luật tường minh, đó là ứng viên cho stack 2.0 — đừng cố viết rule-based rồi mới nghĩ tới ML.
- [ ] **Bước 2 — Coi dataset là source code thật sự:** đầu tư thời gian vào thu thập, làm sạch và gắn nhãn dataset với cùng sự nghiêm túc như viết code — vì đó chính là nơi "chương trình" được viết ra; một dataset bẩn thì network train ra cũng mang theo bias và lỗi âm thầm.
- [ ] **Bước 3 — Thiết kế vòng đánh giá lặp lại được trước khi train:** vì 2.0 chỉ tối ưu được thứ đo được, hãy có sẵn tiêu chí đánh giá rõ ràng (accuracy, reward, benchmark) và chạy được nhiều lần, rẻ — nếu không đo được thì đừng kỳ vọng optimization tìm ra chương trình tốt.
- [ ] **Bước 4 — Khi network thất bại ở trường hợp khó/hiếm, sửa bằng dữ liệu chứ không sửa bằng code:** thêm ví dụ có nhãn của chính những trường hợp đó vào dataset thay vì viết thêm luật if-else vá lỗi — đó là cách "debug" của stack 2.0.
- [ ] **Bước 5 — Tận dụng tính agile của 2.0 để đổi tradeoff tốc độ/chất lượng:** cần chạy nhanh gấp đôi thì giảm channel và retrain; có thêm data/compute thì tăng channel và retrain — đừng viết lại hệ thống khi chỉ cần đổi spec hiệu năng.
- [ ] **Bước 6 — Đề phòng "silently fail" và adversarial examples:** vì network có thể sai âm thầm (bias trong data) hoặc sai khó lường, giữ lại một tầng kiểm tra độc lập (test set riêng, eval ngoài, human review ở điểm quyết định) thay vì tin hoàn toàn vào accuracy tổng thể.

## 4. Giới hạn

- Bài viết là một luận điểm paradigm từ 2017, không phải nghiên cứu thực nghiệm — các lợi ích liệt kê (đồng nhất tính toán, thời gian hằng số, dễ đưa xuống silicon...) là lập luận định tính, không có số đo so sánh hệ thống; ví dụ "vượt B-Tree tới 70% tốc độ" là kết quả của một bài báo được trích dẫn, không phải đo đạc của tác giả.
- Các ví dụ công nghệ gắn với 2017 và đã lỗi thời một phần: WaveNet, AlphaGo Zero, DOTA 2/StarCraft, "One model to rule them all" — một số kỳ vọng đã thành hiện thực theo hướng khác (ví dụ LLM thay vì ConvNet đa nhiệm), nên đừng dùng danh sách này làm bản đồ công nghệ hiện tại.
- Bài gốc trên Medium có **4 hình, và cả 4 đã đọc được nội dung và nhúng vào note ngày 21/11/2026**: hình 1 là ảnh code minh hoạ Software 1.0 (sau đoạn định nghĩa Software 1.0 về "program space"); hình 2 là sơ đồ mạng neural với mọi trọng số ghi bằng số (sau câu "coding directly in weights is kind of hard (I tried)"); hình 3 là sơ đồ "Program space" — 1.0 là một điểm, 2.0 là vùng tìm bằng optimization (sau đoạn về backpropagation/SGD); hình 4 là ảnh chụp tweet "Gradient descent can write code better than you. I'm sorry." (sau đoạn về optimization tìm code tốt hơn con người). Lưu ý về cách lấy hình: trang Medium trực tiếp bị Cloudflare Turnstile chặn cả ngày 21/11/2026 (trình duyệt live thử nhiều lần 19:35–19:45 và 19:54–20:02 đều không qua được, mỗi lần xác minh đều reset sau 60 giây), nên vị trí từng hình được xác định từ bản lưu của bài trên Wayback Machine (snapshot 24/12/2021) và file ảnh được tải trực tiếp từ CDN gốc của Medium (miro.medium.com) — hình 1 là ảnh trang trí, hình 2–4 mang nội dung. (Bản chắt lọc đầu tiên ghi nhầm là "3 hình chưa đọc được" vì bản text fetch chỉ hiện 3 vị trí ảnh; đã sửa sau khi đối chiếu với bản lưu đầy đủ.)
- Khung 1.0/2.0 là một phép loại suy mạnh nhưng không phải ranh giới tuyệt đối: nhiều hệ thống thực tế là lai (1.0 bao quanh 2.0, hoặc 2.0 nằm trong pipeline 1.0), và bài không bàn tới chi phí dữ liệu, năng lượng hay vận hành của stack 2.0.
- Dự báo "AGI chắc chắn sẽ được viết bằng Software 2.0" là kỳ vọng của tác giả năm 2017, không phải kết luận đã kiểm chứng — và chính tác giả sau này bổ sung Software 3.0 (lập trình LLM bằng prompt/context), tức khung 2 tầng này đã được mở rộng.

## 5. Nguồn

- Bài gốc: https://karpathy.medium.com/software-2-0-a64152b37c35
- Tác giả: Andrej Karpathy
- Ngày đọc: 2026-11-21
- Ngày đăng bài gốc: 2017-11-11 (bài ghi "Updated: 2021-03-13" trên Medium)
- Bài đăng trên Medium (karpathy.medium.com), 9 phút đọc. Toàn văn bài viết đã đọc đầy đủ ngày 21/11/2026; 4 hình trong bài đã đọc đầy đủ nội dung và nhúng vào note (xem mục 2 và Giới hạn). Bài liên quan cùng tác giả trong kho: "Verifiability" (khung verifiability xây trên Software 2.0), "2025 LLM Year in Review" và "Sequoia Ascent 2026 summary" (Software 3.0 nối tiếp Software 2.0).
