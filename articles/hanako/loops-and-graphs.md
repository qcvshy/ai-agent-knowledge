---
title: "Loops and Graphs: how to stop babysitting agents and only approve the last step"
author: "Hanako (@hanakoxbt)"
source_url: "https://x.com/hanakoxbt/status/2091515787366306154"
date_read: 2026-11-26
topic: loop-va-dieu-phoi
source: hanako
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# Loops and Graphs: how to stop babysitting agents and only approve the last step

## 1. Tóm tắt

Bài X Article của Hanako (23/08/2026, 16,5 triệu lượt xem) về cách thoát khỏi việc ngồi canh từng bước agent làm: hầu hết mọi người chỉ xây một trong hai thứ cần thiết. Loop làm cho một đơn vị công việc đúng mà không cần bạn; graph quyết định những đơn vị đó là gì. Bài viết tách rạch ròi hai tầng: loop là produce – check – correct – repeat until green, với cái check phải là điều kiện mà chương trình đánh giá được; graph là hình dạng của công việc — node nào chạy, node nào chạy song song, node nào chờ, node nào không chạy, kết quả quay lại đâu. Từ đó bài viết đi vào bốn loại node (splitter, worker, code node, gate), hai đường quay lại (correction edge và learning edge), quy tắc trả lại đúng một unit chứ không phải cả batch, và cách mở gate theo blast radius thay vì theo confidence. Kết luận thực hành: xây gate trước, đặt con người vào đúng một bước — bước có hậu quả cao nhất và khó đảo ngược nhất — và phê duyệt bước cuối cùng, không phải từng bước trung gian. Bài này là một phần của khóa học 5 layers của tác giả (xem mục Giới hạn).

## 2. Ý chính

**1. Loop là một cái check có thể fail — và check là toàn bộ vấn đề.** Gọt bỏ mọi thứ khác, một loop có bốn phần: produce, check, correct, repeat until green. Không có thứ gì đó có thể làm công việc fail trong lúc bạn vắng mặt thì bạn không có loop, bạn chỉ có một scheduler. Sai lầm phổ biến: xây phần việc trước, rồi gắn một bước review vào cuối, và bước review đó lại là một model khác được nhờ nhìn output — hai kẻ lạc quan đồng ý với nhau. Phải viết điều kiện trước, và viết sao cho một chương trình có thể đánh giá được:

- GREEN: test suite exit 0; mọi claim đều kèm source line; diff chỉ chạm các file đã liệt kê trong plan.
- NOT A CHECK: output trông tốt; model nói nó tự tin; không có lỗi nào được báo.

Cái cuối cùng bẫy cả người cẩn thận: không có lỗi không phải bằng chứng của đúng. Xây loop trên đó thì hệ thống sẽ tự tin lặp lại cùng một lỗi cho tới khi hết budget, với log sạch sẽ suốt quá trình.

**2. Trần của loop: nó chỉ làm một đơn vị tốt hơn, không quyết định đơn vị nào tồn tại.** Loop không quyết định những unit nào tồn tại, thứ tự của chúng, hay việc hai trong năm bước thực ra không cần chờ nhau. Kết quả: một agent rất giỏi chạy ba bước sai, theo thứ tự sai, mỗi lần một bước. Mọi bước đều đúng, kết quả vẫn chậm và vẫn sai hình dạng — và tune loop cũng không sửa được, vì lỗi không nằm trong bất kỳ unit nào. Đây là lúc người ta đổ lỗi cho model, và cũng là lúc tầng tiếp theo bắt đầu đáng tiền.

**3. Graph là hình dạng của công việc — và "and then" không phải là một edge.** Graph trả lời: cái gì chạy, cái gì chạy cùng lúc, cái gì chờ, cái gì không bao giờ chạy, và kết quả quay lại đâu. Chỉ có hai thứ: node là một đơn vị công việc — một job có giới hạn, một input vào, một output ra; edge là một dependency — output của node này nuôi input của node kia. Sai lầm đằng sau mọi lần chờ không cần thiết là coi "and then" như một edge: "summarize the file and then check the weather" không có edge nào giữa hai việc đó, vì thời tiết không tiêu thụ bản tóm tắt. Đó là hai node độc lập mà một script tuyến tính đã xâu chuỗi lại, và việc xâu chuỗi đó đến từ thứ tự bạn gõ chúng. Bài kiểm tra cho mọi mũi tên trong pipeline sẵn có: bước sau có thực sự đọc output của bước trước không? Nếu không gọi tên được biến nào đi qua, thì không có edge, và thời gian chờ là lãng phí thuần túy. Hầu hết các chain đều có hai ba mũi tên như vậy, và tìm ra chúng thường là cú tăng tốc lớn nhất có thể.

**4. Bốn loại node, và một loại trong đó không phải là model.** Splitter, worker, code node, gate — đó là toàn bộ vốn từ. Splitter cắt công việc thành các unit và đứng ở đầu; nó quyết định nhiều hơn bất kỳ node nào khác, vì cắt sai chiều sẽ lãng phí mọi thứ phía sau: cắt repo theo folder thì bốn worker audit cùng ba file; cắt theo blast radius thì mỗi worker thấy thứ những worker khác không thấy. Worker làm một unit mỗi người, với một lens, trong context riêng của mình — phần cuối này hay bị bỏ qua nhất: đưa bốn auditor một cửa sổ chung thì chúng hội tụ — người đầu viết một finding, những người còn lại đọc nó, và cả bốn báo cáo đều xoay quanh cùng một thứ. Bạn trả gấp bốn lần cho một ý kiến với ba tiếng vọng. Code node là thứ người ta hay quên là nó tồn tại: merge, ranking, dedup, so sánh mọi export trước và sau. Không cái nào trong đó là reasoning; mỗi cái có đúng một đáp án đúng, mỗi cái chỉ vài dòng code, và chạy nó qua model chỉ thêm chi phí, độ trễ và phương sai cho một bước vốn không có những thứ đó. Quy tắc nhận diện: nếu mô tả được phép biến đổi mà không dùng các từ judge, decide, assess hay summarize thì đó là code. Một graph mà mọi edge đều là agent thì đang trả tiền thuê cho chính hệ thống dây của mình.

**5. Loop sống bên trong một node; graph sống giữa các node.** Một câu giải quyết toàn bộ sự nhầm lẫn: bên trong một unit là produce, check, correct, repeat until green; giữa các unit là split, fan out, merge, gate, send back — không cái nào trong danh sách thứ hai diễn đạt được từ bên trong một unit. Vì vậy không phải chọn một trong hai: graph không có loop trong các node sẽ sản xuất công việc chưa kiểm chứng song song — tệ hơn làm tuần tự vì có nhiều công việc chưa kiểm chứng hơn; loop không có graph bao quanh chỉ là một bước rất tốt trong một hàng đợi không ai thiết kế.

**6. Hai đường quay lại, và đường mà ai cũng bỏ qua.** Graph không có đường quay lại chỉ là một pipeline: nó sản xuất output rồi quên. Tuần sau nó bắt đầu lại từ cùng một chỗ với cùng những điểm mù. Graph làm việc có hai đường quay lại với hai việc khác nhau. Correction edge thì ngắn: một gate trả một unit về lại bước đã tạo ra nó, và nó sửa lần chạy đang diễn ra. Learning edge thì dài: một kết quả được chấp nhận quay lại splitter dưới dạng một constraint, và nó sửa mọi lần chạy sau đó. Hầu hết mọi người xây cái đầu và bỏ cái sau; dấu hiệu nhận biết là một hệ thống nhanh nhưng không bao giờ thông minh hơn. Learning edge không mang output, nó mang một constraint suy ra từ output:

- ACCEPTED: utils slice ported, green on first pass.
- DERIVED: adapters preserve keyword args exactly.
- LANDS IN: the splitter's brief for every later slice.

Chú ý chỗ nó đáp xuống: không phải trong hướng dẫn của worker, mà trong brief định hình cách công việc được cắt. Một nguyên nhân đã xác nhận trở thành một quy tắc, để lần hỏng tiếp theo bắt đầu từ chỗ lần này kết thúc.

**7. Trả lại unit, không phải batch — sai lầm đắt nhất trên đường quay lại.** Bốn slice đã được port, một slice fail test. Nếu cả batch quay lại, ba slice đúng bị viết lại; phiên bản tiếp theo của chúng khác đi chứ không tốt hơn, vì vốn dĩ chúng không có gì sai. Giờ bạn phải verify lại cả bốn, và bất kỳ slice nào trong ba slice kia cũng có thể fail lần này vì lý do không liên quan. Bạn đã biến một failure thành bốn kết quả không chắc chắn và còn trả tiền cho việc đó; làm hai lần trong một run thì hệ thống không bao giờ hội tụ. Từ bên ngoài trông như model cứ fail liên tục; thực ra đường quay lại đang phá hủy công việc đúng. Bốn thứ đi cùng một lần trả lại, mỗi thứ làm một việc:

- UNIT: handlers slice.
- VERDICT: red.
- REASON: test_auth_redirect failed.
- EVIDENCE: expected 302, got 200, handlers/auth.py:88.
- SCOPE: fix this file only, do not touch other slices.

Dòng scope quan trọng hơn vẻ ngoài của nó: không có nó, một unit bị trả lại sẽ phình ra — agent mở file, thấy hai vấn đề kề bên, sửa luôn cả hai, và một lần sửa một slice trở thành một diff bốn file không ai review. Giới hạn ở ba lần thử: nếu một unit fail ba lần sửa thì vấn đề nằm ở plan đã tạo ra nó, và loop không nhìn thấy plan.

**8. Mở gate theo blast radius, không theo confidence.** Hầu hết các bài viết đều xây một confidence score, đặt ngưỡng, và cho mọi thứ trên ngưỡng đi qua — đó là biến sai. Confidence là input yếu nhất trong quyết định đó, vì một lý do dễ bỏ sót: nó là thứ duy nhất model có thể tác động. Biến mạnh là chuyện gì xảy ra nếu thay đổi đó sai. Xếp công việc theo mức độ đắt đỏ của sai lầm khi phải undo:

- Reversible và contained: sửa copy, test, một function biệt lập có coverage. Một lần merge tệ chỉ tốn một lần revert, nên lane này mở đầu tiên.
- Reversible nhưng wide: shared utility, thêm schema, bất cứ thứ gì một tá caller cùng chạm. Gate bằng deterministic check cộng với một trajectory sạch.
- Hard to reverse: migration, deletion, bất cứ thứ gì ghi vào production data hay chuyển tiền. Lane này không mở, bất kể score bao nhiêu.

Hàng thứ ba không phải là một ngưỡng đặt rất cao; đó là một lane không mở, và sự khác biệt này quan trọng vì ngưỡng thì bị chỉnh còn lane đóng thì không. Bên trong một lane đang mở, gate đọc evidence theo thứ tự: deterministic results trước, rồi trajectory của lần chạy này, rồi tần suất công việc từ node này đã bị rollback trước đây, và đánh giá của chính model cuối cùng.

**9. Bắt đầu từ đâu trên công việc của chính bạn.** Lấy một việc bạn làm lặp đi lặp lại. Vẽ splitter, các lane, merge, một gate, một back edge. Xây gate trước: mọi thứ dễ hơn khi đã có thứ gì đó có thể fail ầm ĩ, và một graph không có gate chỉ là cách nhanh hơn để sản xuất output chưa kiểm chứng. Rồi tới các lane. Learning edge làm cuối cùng, vì không thể suy ra constraint từ kết quả được chấp nhận cho tới khi có thứ gì đó đang chấp nhận kết quả. Đặt con người vào một bước, tại điểm có hậu quả cao nhất và khó đảo ngược nhất: phê duyệt merge, chọn fix nào ship — không phải review output trung gian, không phải xác nhận từng bước. Một con người ở giữa graph trở thành node chậm nhất trong đó, và graph chạy nhanh đúng bằng tốc độ một người đọc.

**10. Năm layers xếp chồng lên nhau.** Bài viết là một phần của khóa học 5 layers của tác giả (agent-layers.vercel.app), theo thứ tự quan trọng: (1) Prompt engineering — cải thiện message; (2) Context engineering — kiểm soát những gì model thấy; (3) Harness engineering — xây máy móc quanh lời gọi model; (4) Loop engineering — làm công việc cải thiện qua feedback; (5) Graph engineering — điều phối toàn bộ công việc. Các layer xếp chồng, không thay thế nhau: một prompt hoàn hảo trong context trống là vô dụng, và một context hoàn hảo không có loop chỉ sống sót đúng một lần chạy.

Nhận xét thêm: khung "loop trong node, graph giữa các node" của bài này khớp trực tiếp với hai bài loop engineering của Addy Osmani trong kho ("Loop Engineering", "Practical Loop Engineering") — Hanako nói rõ hơn về phía graph (splitter, code node, learning edge), còn Osmani nói kỹ hơn về vận hành loop (budget, retry, escalation). Nhận xét thêm: nguyên tắc "gate đọc deterministic results trước, đánh giá của model cuối cùng" là cùng một trực giác về verifiability như bài "Verifiability" của Karpathy trong kho — bằng chứng kiểm chứng được bằng chương trình luôn đứng trước tự đánh giá của model. Nhận xét thêm: "phê duyệt merge, không review từng bước" cũng là cách diễn đạt khác của cùng ý tưởng "approve the last step" trong tiêu đề bài — và là đối trọng thực hành của "cognitive surrender" trong các bài của Osmani: con người rút khỏi từng bước nhưng giữ lại đúng bước quyết định.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Viết check trước khi viết phần việc (mục 1):** với mỗi unit, viết điều kiện GREEN sao cho chương trình đánh giá được (test exit 0, claim kèm source line, diff chỉ chạm file trong plan). Không chấp nhận "trông tốt", "model tự tin", "không có lỗi" làm check.
- [ ] **Bước 2 — Kiểm tra mọi mũi tên trong pipeline sẵn có (mục 3):** bước sau có thực sự đọc output của bước trước không? Gọi tên biến đi qua; không gọi được thì xóa edge và cho hai node chạy song song.
- [ ] **Bước 3 — Tách bốn loại node khi vẽ graph (mục 4):** splitter cắt theo blast radius, worker mỗi người một lens trong context riêng, việc nào mô tả được mà không cần judge/decide/assess/summarize thì giao cho code node, không cho model.
- [ ] **Bước 4 — Đặt loop vào trong node, graph ra ngoài node (mục 5):** mỗi node có produce – check – correct – repeat until green của riêng nó; giữa các node chỉ có split, fan out, merge, gate, send back.
- [ ] **Bước 5 — Xây cả hai đường quay lại (mục 6):** correction edge trả unit lỗi về bước tạo ra nó; learning edge biến kết quả được chấp nhận thành constraint và đưa vào brief của splitter cho mọi lần chạy sau.
- [ ] **Bước 6 — Trả lại đúng unit lỗi, kèm đủ bốn thứ (mục 7):** UNIT, VERDICT, REASON, EVIDENCE và SCOPE ("fix this file only"). Giới hạn ba lần thử; quá ba lần thì sửa plan, không sửa unit nữa.
- [ ] **Bước 7 — Mở gate theo blast radius (mục 8):** chia lane theo mức độ khó đảo ngược — contained mở trước, wide gate bằng deterministic check + trajectory sạch, hard-to-reverse không mở bất kể score. Trong lane mở, đọc evidence theo thứ tự: deterministic results, trajectory, rollback history, đánh giá của model cuối cùng.
- [ ] **Bước 8 — Đặt con người vào một bước duy nhất (mục 9):** phê duyệt merge / chọn fix nào ship, tại điểm hậu quả cao nhất và khó đảo ngược nhất; không review output trung gian.

## 4. Giới hạn

- Bài gốc là X Article, đọc qua bản mirror đầy đủ trên nitter vì x.com bị chặn trực tiếp — xem mục Nguồn. Toàn văn đã lưu local; không có hình/diagram trong bản mirror nên note không có ảnh nhúng.
- Bài viết là một phần của khóa học 5 layers của tác giả trên agent-layers.vercel.app (20 bài học, kèm template và config). Khóa học này có phí và không được đọc; note chỉ lấy tên và mô tả ngắn của năm layers từ trang giới thiệu công khai của site, và toàn bộ phần còn lại chắt lọc từ bài X Article miễn phí.
- Các ví dụ (port 4 slice, test_auth_redirect, adapters preserve keyword args) là ví dụ minh họa của tác giả, không phải kết quả đánh giá có kiểm soát; các khẳng định như "tìm edge giả thường là cú tăng tốc lớn nhất" hay "hầu hết các chain đều có hai ba mũi tên như vậy" là nhận định kinh nghiệm của tác giả, không có số liệu đi kèm trong bài.
- Bài viết không bàn chi tiết cách implement splitter, gate hay learning edge bằng công cụ cụ thể nào; phần đó nằm trong khóa học có phí.
- Một số thuật ngữ của tác giả (splitter, code node, blast radius, learning edge) là cách gọi riêng của bài, không phải thuật ngữ chuẩn đã thống nhất trong ngành; note giữ nguyên cách gọi của tác giả.

## 5. Nguồn

- Bài gốc (X Article): https://x.com/hanakoxbt/status/2091515787366306154
- Tác giả: Hanako @hanakoxbt
- Ngày đăng bài gốc: 2026-08-23
- Ngày đọc: 2026-11-26
- Bài đăng trên X giới thiệu bài này: https://x.com/solenlive/status/2123835599555551269 (bài đăng 20/11/2026 — cũng là bài đăng chứa video "How I use LLMs" của Karpathy; người dùng đã xác nhận video đó lấy từ YouTube gốc).
- Toàn văn bài gốc đọc qua bản mirror nitter https://nitter.tiekoetter.com/i/article/2091515787366306154 (x.com bị chặn 403, xcancel suspended khi đọc ngày 21/11/2026); toàn văn đã lưu local. Lượt xem ghi trong bản mirror: 16.576.587.
- Site khóa học đi kèm trong bài: https://agent-layers.vercel.app — tên và mô tả ngắn của năm layers (prompt, context, harness, loop, graph engineering) lấy từ trang giới thiệu công khai của site này, đọc ngày 26/11/2026; nội dung khóa học có phí (20 bài học, template, config) không được đọc.
- Bài liên quan cùng chủ đề trong kho: "Loop Engineering" và "Practical Loop Engineering" (Addy Osmani, loop-va-dieu-phoi), "Verifiability" (Andrej Karpathy, review-va-chat-luong), "How I use LLMs" (Andrej Karpathy — video trong cùng bài đăng trên X đã dẫn tới bài này).
