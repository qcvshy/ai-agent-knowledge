---
title: "Vibe coding MenuGen"
author: "Andrej Karpathy"
source_url: "https://karpathy.bearblog.dev/vibe-coding-menugen/"
date_read: 2026-11-20
topic: loop-va-dieu-phoi
source: andrej-karpathy
type: pattern
applies_to: [greenfield, solo]
tool: [cursor]
status: distilled
---

# Vibe coding MenuGen

## 1. Tóm tắt

Bài viết trên blog của Karpathy (27/04/2025) là nhật ký vibe coding một app thật từ đầu tới cuối: **MenuGen** — chụp ảnh menu nhà hàng rồi sinh ảnh minh họa cho từng món ăn. Tác giả là người gần như không có kinh nghiệm web development, không viết một dòng code nào trực tiếp — 100% code do Cursor + Claude viết — và vẫn đưa app từ prototype local tới sản phẩm thật có đăng ký, thanh toán và người dùng trả tiền. Bài học lớn: prototype đầu tiên ra rất nhanh (cảm giác xong 80% nhưng thực ra mới ~20%), còn phần "đưa lên production" — API key, deploy, auth, thanh toán, database — mới là phần việc nặng nhọc, mà phần lớn thời gian lại tiêu ở các tab trình duyệt và trang settings chứ không phải trong code editor. Nên đọc trước khi vibe code một app thật, để khỏi bất ngờ khi prototype "chạy ngon" rồi kẹt ở 20% cuối.

## 2. Ý chính

**MenuGen là gì.** Đi ăn nhà hàng, nhìn menu toàn món lạ (Pâté là gì? Tagine? Cavatappi có phải pasta không? "Confit tubers folded with matured curd and finished with a beurre noisette infusion" rốt cuộc là món gì?) — Karpathy đã tốn cả đời google hình món ăn. Nhân dịp một vibe coding hackathon, ông xây app mình luôn muốn mà không tìm thấy ở đâu: chụp ảnh menu, app sinh ảnh cho từng món để hình dung món đó là salad, cá, súp hay gì. App tại menugen.app, có thu phí với markup 10%.

**Prototype local ra rất nhanh — và đó là cái bẫy.** Dùng Cursor + Claude 3.7, mô tả app, Claude viết toàn bộ React frontend rất nhanh: trang web đẹp, font nhiều màu mượt mà, CSS animation, responsive design — chỉ trừ chức năng backend thật. Cảm giác như xong 80% nhưng thực ra mới khoảng 20%. *Tiêu chí thoát của bước này:* app chạy được trên localhost và demo được luồng chính bằng mắt thường.

**API là chặng đầu tiên của "phần việc thật".** Cần gọi OpenAI API để OCR tên món từ ảnh: phải lấy API key, mò qua các menu "projects" và phân quyền rắc rối. Claude cứ hallucinate các API, tên model, quy ước input/output đã deprecated — phải copy-paste docs qua lại một lúc mới xong. Khi gọi API riêng lẻ đã chạy thì dính rate limit nặng: chỉ được vài query mỗi 10 phút. Tương tự với Replicate API để sinh ảnh: kiến thức của LLM đã lỗi thời, mà ngay cả docs chính thức cũng hơi lỗi thời (API giờ không trả JSON trực tiếp mà trả về một dạng Streaming object mà cả ông và Claude đều không hiểu), rồi cũng dính rate limit khiến debug rất khó. Ông được cho biết đây là biện pháp chống fraud thường gặp, nhưng nó cũng làm khó tài khoản mới hợp lệ. Replicate được cho là đang chuyển sang kiểu mua credits trước.

**Deploy lên Vercel: lỗi chỉ xuất hiện ở production.** Đăng ký Vercel, thêm project, cấu hình, trỏ tới GitHub repo, push lên master, build báo ERROR — lỗi lint do unused variables và mấy thứ cơ bản, nhưng khó hiểu/khó debug vì local chạy ngon, chỉ build trên Vercel mới lỗi, nên ông debug bằng cách push các commit debug giả lên master để ép redeploy. Sửa xong lỗi build thì site vẫn không chạy: file `.env.local` chứa API key của OpenAI và Replicate nằm trong `.gitignore` (đúng!) nên không được push lên git — phải tự vào Vercel project settings tìm đúng chỗ và thêm env key bằng tay. Ông hiểu vấn đề khá nhanh nhưng nhìn ra một vibe coder mới vào nghề có thể kẹt ở đây rất lâu. Bất ngờ tiếp theo: Vercel tự động deploy repo *private* chưa sẵn sàng của ông lên một URL hoàn toàn public và dễ đoán.

**Authentication (Clerk): API hallucinate và mê cung settings.** Claude đề xuất dùng Clerk, ông nghe theo: đăng ký, cấu hình, lấy API key. Claude hallucinate khoảng 1000 dòng code dùng Clerk API đã deprecated — phải copy-paste docs qua lại nhiều lần mới gỡ dần. Clerk đang chạy ở deployment "Development"; muốn chuyển sang "Production" thì phải qua thêm nhiều vòng: Clerk đòi host app trên custom domain mình sở hữu (menugen.vercel.com không được) — phải mua tên miền menugen.app, nối domain vào Vercel project, đổi DNS records, chọn OAuth provider (Google) — rồi sang Google Cloud Console tạo project, thêm OAuth Credential, chờ quy trình phê duyệt, rồi đi qua đi lại giữa các settings lồng nhau của Vercel, Clerk và Google. Ông đã nghĩ tới chuyện bỏ project ở đoạn này, đến sáng hôm sau thấy khá hơn.

**Thanh toán (Stripe): snippet sai ngôn ngữ và một lỗi thiết kế nghiêm trọng.** Thêm một website, tài khoản, docs, key nữa. Chọn "Next.js" làm backend, copy đoạn snippet đầu tiên trong docs getting-started vào app thì ERROR: Stripe đưa code JavaScript cho Next.js nhưng app của ông viết bằng TypeScript nên linter báo lỗi khắp nơi; Claude vá dần sau vài lần bảo "fix errors" và sau khi ông dọa chuyển sang ChatGPT. Rồi trong Stripe dashboard: tạo Product, tạo Price, tìm price key (không phải product key!), copy các key qua lại. Tới đây ông bắt được Claude dùng một cách tiếp cận rất tệ để đối soát thanh toán Stripe thành công với credits của user: nó định khớp bằng địa chỉ email — nhưng email user đưa ở Stripe checkout có thể khác email tài khoản Google dùng để đăng ký, nên user có thể đã trả tiền mà không nhận được credits. Ông chỉ ra lỗi, Claude lập tức xin lỗi và viết lại đúng bằng cách truyền unique user id trong request metadata. Claude cảm ơn và hứa sẽ làm đúng trong tương lai — ông biết đó chỉ là "gaslighting". Rồi chỉ còn vài click để nâng deployment từ Development lên Production, làm lại Product, làm lại Price, copy lại key và id ở local và trong Vercel settings... rồi nó chạy được.

**Database và work queue: bỏ lại làm "future work".** Tới đây mọi xử lý vẫn làm "in the moment" — request rồi kết quả ngay tại chỗ, không cache, không lưu gì. Nếu response quá lâu (menu dài, nhiều món, hoặc API chậm) thì request có thể timeout và hỏng; refresh trang là mất hết. Cách đúng là có database để đăng ký và theo dõi công việc, client chỉ hiển thị state mới nhất khi sẵn sàng — ví dụ Supabase PostgreSQL (dù Claude đề xuất Vercel KV, mà ông biết thực ra đã deprecated), cộng thêm queue service như Upstash để chạy xử lý. Nghĩa là thêm service, thêm login, thêm API key, thêm cấu hình, thêm docs — "too much bear. Leave as future work."

**TLDR của tác giả.** Vibe coding MenuGen là một cuộc phiêu lưu vừa phấn khích vừa vui khi làm demo local, nhưng hơi vất vả khi làm app thật đã deploy. Xây app hiện đại giống như lắp đồ IKEA: đủ thứ service, docs, API key, cấu hình, deployment dev/prod, tính năng team và bảo mật, rate limit, pricing tier... Trong khi đó LLM có kiến thức hơi lỗi thời, mắc những lỗi thiết kế tinh vi nhưng nghiêm trọng khi xem kỹ, và đôi khi hallucinate hoặc "gaslight" về cách giải quyết. Nhưng phần thú vị nhất: ông gần như không tốn công trong code editor. Phần lớn thời gian ở trình duyệt, chuyển qua lại giữa các tab và trang settings, cấu hình và gắn kết một "con quái vật". Tất cả công việc và state đó đều không nằm trong tầm với của LLM — "how are we supposed to be automating society by 2027 like this?"

**Hướng đi tiếp theo tác giả đề xuất.**
- Một nền tảng làm app "batteries included" — ngược lại với Vercel Marketplace: có quan điểm rõ ràng, cấu hình sẵn mọi thứ cơ bản ai cũng cần (domain, hosting, authentication, payments, database, server functions). Nếu có service làm mấy thứ này "just work" thì sẽ tuyệt vời.
- Các service trở nên LLM-friendly hơn: mọi thứ bảo user làm thì trước sau gì cũng bị copy-paste sang LLM, nên chi bằng nói chuyện trực tiếp với LLM — service nên có CLI tool, backend cấu hình được bằng curl, docs viết bằng Markdown. "Don't talk to a developer. Don't ask a developer to visit, look, or click. Instruct and empower their LLM."
- Lần sau ông cân nhắc dùng stack đơn giản hơn: HTML/CSS/JS cơ bản + Python backend (FastAPI + Fly.io kiểu vậy), thay vì "serverless multiverse" của web development hiện đại.
- Cuối cùng, có lẽ MenuGen không nên là một app đầy đủ tính năng: bản chất nó chỉ là một call GPT để OCR menu, rồi một vòng for để sinh ảnh từng món và trình bày đẹp. Nó gần như chỉ là một prompt, hoặc một custom GPT, hoặc kiểu trả lời dạng Artifact. Nhiều app khác có thể cũng như vậy — đăng lên store và kiếm markup theo cách đó?

**Kết luận.** Ông khá hài lòng vì đã vibe code xong app tùy chỉnh đầu tiên tới vạch đích của một thứ thật, giải quyết một nhu cầu có từ lâu, và chia sẻ được với bạn bè. Vibe code app web đầy đủ hôm nay còn lộn xộn và không phải ý hay cho thứ gì thực sự quan trọng — nhưng đã thấy rõ dấu hiệu của sự vĩ đại, ngành chỉ cần thêm thời gian để thích nghi. Ông háo hức với viễn cảnh rào cản làm app giảm gần về zero, ai cũng build và publish app dễ như làm TikTok, và các automation siêu tùy chỉnh trở thành một canvas mới cho sáng tạo của con người.

![Ảnh chụp màn hình MenuGen: bên trái là ảnh menu giấy của nhà hàng Spago, mũi tên "menugen!" chỉ sang bên phải là lưới ảnh món ăn được sinh ra cho từng món (Kaya French Toast, Curry & Waffle, Iberico Pork Dumplings "Agnolotti", Avocado Toast, Spago's Laksa Noodle...) kèm tên và mô tả món](assets/vibe-coding-menugen/fig-a-menugen-screenshot.png)

*Hình gốc từ bài viết trên blog của tác giả.* Hình minh họa: bên trái là menu giấy chụp bằng điện thoại (Spago, Wolfgang Puck — mục "Spago Breakfast Signatures", "Breakfast Classics", "Coffee Selection"...), bên phải là lưới ảnh các món ăn đã được sinh ra, mỗi ô có tên món và mô tả ngắn lấy từ menu. Hình cho thấy đúng "sản phẩm" của app: từ ảnh menu → menu đã được visualize.

Nhận xét thêm: bài này là "bằng chứng thực địa" cho luận điểm của chính Karpathy ở bài "Verifiability" — phần việc mà agent làm tốt (viết React component) là phần có feedback nhanh và rõ (chạy local, nhìn thấy ngay), còn phần làm dở (API đã đổi, thiết kế thanh toán sai, quên env key) là phần cần kiến thức thế giới thực cập nhật, state và common sense mà agent không kiểm chứng được. Nhận xét thêm: con số "1000 dòng code hallucinate" và "cảm giác 80% nhưng thực ra 20%" là cách nói ước lượng của tác giả, không phải số đo chính xác; và stack cụ thể (Claude 3.7, Clerk, Replicate, Vercel) đã có thể thay đổi kể từ tháng 04/2025.

## 3. Áp dụng thế nào

- [ ] **Bước 1 — Dùng vibe coding cho prototype và demo, không dùng cho hệ thống quan trọng:** xác định trước app này chỉ là demo/prototype cá nhân hay là sản phẩm thật — nếu là sản phẩm thật thì chuẩn bị tinh thần cho chặng deploy/auth/payment, đừng lấy tốc độ prototype làm thước đo tiến độ.
- [ ] **Bước 2 — Khi agent báo "xong", kiểm tra lại bằng tiêu chí 20/80:** prototype chạy local mới chỉ là ~20% — liệt kê riêng các hạng mục còn lại (API key, rate limit, deploy, env key, auth, payment, database/queue) rồi mới ước lượng thời gian hoàn thành.
- [ ] **Bước 3 — Chuẩn bị sẵn docs mới nhất để paste cho agent:** khi agent hallucinate API/model đã deprecated, đừng tranh cãi với nó — copy đoạn docs chính thức liên quan paste lại cho agent; đây là cách tác giả gỡ kẹt hiệu quả nhất trong bài.
- [ ] **Bước 4 — Kiểm tra kỹ mọi chỗ agent nối hai hệ thống với nhau bằng email/tên/định danh "trông giống nhau":** như vụ Stripe khớp bằng email — bắt agent dùng unique user id xuyên suốt thay vì khớp bằng email, tên, hoặc bất cứ thứ gì user có thể nhập khác nhau ở hai nơi.
- [ ] **Bước 5 — Trước khi deploy, kiểm tra checklist "bí mật và môi trường":** env key đã thêm bằng tay ở production chưa (file `.env.local` không bao giờ tự lên production), domain đã trỏ đúng chưa, deployment đang ở Development hay Production, và repo private có bị auto-deploy lên URL public không.
- [ ] **Bước 6 — Khi agent đề xuất một service, kiểm tra độc lập xem service đó còn được hỗ trợ không:** ví dụ trong bài Claude đề xuất Vercel KV dù nó đã deprecated — tra nhanh docs/status của service trước khi làm theo.
- [ ] **Bước 7 — Nếu app chỉ là "một call LLM + một vòng for", cân nhắc đừng xây app:** thử viết dưới dạng một prompt tốt, một custom GPT, hoặc một Artifact trước — chỉ xây app đầy đủ khi đã chắc luồng đó đáng công sức deploy, auth và thanh toán.

## 4. Giới hạn

- Bài viết là nhật ký trải nghiệm cá nhân của một người gần như không biết web development, dùng stack cụ thể tháng 04/2025 (Cursor + Claude 3.7, OpenAI API, Replicate, Vercel, Clerk, Stripe) — người đã biết web dev sẽ gặp ít kẹt hơn ở các bước cấu hình, và stack/tool đã thay đổi nhiều kể từ đó.
- Bài không đo lường chi phí (tiền API, thời gian từng chặng) một cách hệ thống — các con số như "khoảng 1000 dòng code" hay "cảm giác 80%" là ước lượng chủ quan của tác giả.
- Kết luận "vibe coding chưa phù hợp cho thứ gì thực sự quan trọng" là đánh giá tại thời điểm 04/2025; chính tác giả sau đó (bài "HackerTube", 31/10/2026) cho thấy với Claude Code và Opus 5.5, một app tương tự đã làm được trong ~2 giờ với ít thao tác tay hơn — ranh giới này đang dịch chuyển nhanh.
- App MenuGen phục vụ nhu cầu ngách (xem ảnh món ăn trong menu) và tác giả tự nhận kết quả sinh ra "không chính xác là món bạn sẽ được phục vụ" — chỉ cho ý tưởng chung về món ăn.

## 5. Nguồn

- Bài gốc: https://karpathy.bearblog.dev/vibe-coding-menugen/
- Tác giả: Andrej Karpathy
- Ngày đọc: 2026-11-20
- Ngày đăng bài gốc: 2025-04-27
- Bài đăng trên blog cá nhân của tác giả (Bear Blog). App: https://www.menugen.app. Bài đăng kèm (companion tweet) trên X của tác giả @karpathy. Bài liên quan cùng tác giả: "2025 LLM Year in Review" (mục vibe coding) và "Sequoia Ascent 2026 summary" (mục "MenuGen and the Moment Software Disappears", "Vibe Coding vs. Agentic Engineering").
