---
title: "It is hard to communicate how much programming has changed"
author: "Andrej Karpathy"
source_url: "https://x.com/karpathy/status/2026731645169185220"
date_read: 2026-12-03
topic: loop-va-dieu-phoi
source: karpathy
type: pattern
applies_to: [greenfield, brownfield, solo, team]
tool: []
status: distilled
---

# It is hard to communicate how much programming has changed

## 1. Tóm tắt

X post của Andrej Karpathy, 25/02/2026 — hai tháng sau post 26/12/2025 "I've never felt this much behind as a programmer" trong kho. Luận điểm: lập trình không thay đổi dần dần mà đổi đột ngột, đúng vào tháng 12/2025 — "coding agents basically didn't work before December and basically work since". Nguyên nhân theo anh: model có quality cao hơn đáng kể, long-term coherence và tenacity tốt hơn, đủ sức power through những task lớn và dài — tới mức cực kỳ disruptive với default programming workflow.

Bằng chứng là một ví dụ cụ thể: cuối tuần đó anh build một dashboard phân tích video cho camera ở nhà bằng đúng một prompt tiếng Anh — agent tự chạy ~30 phút không giám sát, tự research và fix từng issue, trả lại report hoàn chỉnh, anh "didn't touch anything". Việc từng là cả một weekend project chỉ 3 tháng trước, nay là thứ kick off rồi quên đi 30 phút.

Hệ quả: lập trình trở nên unrecognizable — không còn gõ code vào editor nữa, mà spin up AI agent, giao task bằng tiếng Anh, quản lý và review công việc của chúng song song. "The biggest prize" là leo lên các tầng abstraction để dựng long-running orchestrator Claws — với đủ tools, memory và instructions — quản nhiều Code instance chạy song song cho mình. Nhưng chưa hoàn hảo: vẫn cần high-level direction, judgement, taste, oversight, iteration, và hiệu quả nhất với task well-specified, verify/test được. Kỹ năng cốt lõi là trực giác phân rã task vừa đủ: giao đi phần agent làm được, giúp quanh rìa phần còn lại.

Post này mở rộng chứ không trùng hai note trước trong kho: post 26/12/2025 chẩn đoán nghề đang bị refactor và khoảng cách 10X nằm ở "skill issue" (chưa có ví dụ cụ thể nào về agent chạy dài không giám sát), còn note "A few random notes from claude coding" (26/01/2026) là ghi chép thực hành sau vài tuần dùng Claude Code rất nhiều (workflow lật 80/20, ba kiểu lỗi, tenacity, atrophy). Post này thêm ba thứ mới: mốc thời gian chính xác (tháng 12/2025), một bằng chứng chạy dài 30 phút không giám sát với stack cụ thể, và đích đến là orchestrator Claws — tầng cao nhất của "củ hành" trong note "Skill Issue".

## 2. Ý chính

**1. Bước ngoặt tháng 12/2025, không phải tiến bộ dần dần.** Thay đổi không đến theo kiểu "progress as usual" — nó đến đột ngột, "specifically this last December". Karpathy tự gắn dấu hoa thị ("a number of asterisks") vào nhận định của mình, nhưng khẳng định cốt lõi vẫn giữ: trước tháng 12 agent "basically didn't work", từ tháng 12 trở đi thì "basically work". Ba phẩm chất model đổi cùng lúc: quality cao hơn đáng kể, long-term coherence, tenacity — và chính tổ hợp ba thứ đó mới đủ để agent power through task lớn và dài, "well past enough" để phá vỡ workflow mặc định của lập trình.

Nhận xét thêm: mốc tháng 12 khớp với timeline trong kho — Opus 4.5 ra mắt tháng 11/2025, workflow của Karpathy lật từ 80% viết tay sang 80% agent coding trong tháng 12 (note "A few random notes"), và post 26/12 ghi lại cảm giác "never felt this much behind" ngay trong tháng đó. Post này là lần đầu anh đặt tên cho mốc thời gian đó một cách tường minh.

**2. Ví dụ dashboard camera nhà: một prompt, 30 phút, không chạm tay.** Prompt anh viết liệt kê toàn bộ công việc như một work order: đây là local IP và username/password của DGX Spark; log in, set up ssh keys, set up vLLM, download và bench Qwen3-VL, set up server endpoint để inference video, một web UI dashboard cơ bản, test mọi thứ, set up với systemd, record memory notes cho chính nó, và viết markdown report. Agent đi làm trong ~30 phút: gặp nhiều issue, tự research giải pháp online, resolve từng cái một, viết code, test, debug, set up service, rồi quay lại với report — "it was just done". So sánh của anh: tất cả những việc đó "could easily have been a weekend project just 3 months ago", còn hôm nay là thứ "you kick off and forget about for 30 minutes".

Nhận xét thêm: điểm đáng chú ý trong prompt không phải độ dài mà là cấu trúc — mỗi clause là một deliverable kiểm chứng được (login được, bench xong, endpoint chạy, dashboard lên, service chạy qua systemd, report viết xong), và clause cuối "record memory notes for yourself" biến agent thành thứ học được từ chính lần chạy đó. Đây là cùng một pattern "giao success criteria, đừng giao chỉ dẫn từng bước" trong note "A few random notes" (mục 7).

**3. Lập trình trở nên unrecognizable: hết thời gõ code vào editor.** "You're not typing computer code into an editor like the way things were since computers were invented, that era is over." Công việc mới: "spinning up AI agents, giving them tasks *in English* and managing and reviewing their work in parallel". Đơn vị công việc dời từ dòng code sang agent, và từ viết sang quản lý + review song song nhiều agent cùng lúc.

**4. "The biggest prize": leo tầng abstraction tới long-running orchestrator Claws.** Đích đến không phải là một agent giỏi, mà là leo lên các tầng abstraction để dựng "long-running orchestrator Claws with all of the right tools, memory and instructions that productively manage multiple parallel Code instances for you". Đây là tầng cao nhất của "củ hành" mà note "Skill Issue" (phỏng vấn No Priors, 20/03/2026) mô tả: LLM → agent → claw (agent lặp liên tục, có memory, có sandbox riêng) → instruction cho claw → tối ưu hoá chính instruction đó. Post này viết trước phỏng vấn đó một tháng, và đã gọi tên đích đến đó: "the leverage achievable via top tier 'agentic engineering' feels very high right now".

Nhận xét thêm: "Claws" ở đây là danh từ chung cho orchestrator — không phải tên một sản phẩm. OpenClaw của Peter Steinberg là một implementation cụ thể của ý này (như note "Skill Issue" đã ghi), và "Agentic engineering" (post 04/02/2026 trong kho) là tên gọi Karpathy đặt cho cả kỷ luật này: 99% thời gian orchestrate agent thay vì viết code trực tiếp, với mục tiêu leverage mà không compromise quality.

**5. Chưa hoàn hảo — và điều đó không làm luận điểm yếu đi.** "It's not perfect, it needs high-level direction, judgement, taste, oversight, iteration and hints and ideas." Karpathy không tuyên bố autopilot: agent vẫn cần direction ở tầng cao, judgement, taste, oversight, iteration, và cả hints and ideas từ người. Đây là cùng một đường ranh mà note "Agentic engineering" vẽ: professional dùng agent thì phải oversight và scrutiny, không còn "Accept All" như vibe coding nữa.

**6. Chạy tốt nhất ở task well-specified và verify/test được.** "It works a lot better in some scenarios than others (e.g. especially for tasks that are well-specified and where you can verify/test functionality)." Đây là tiêu chí chọn task để giao agent dài hơi — và cũng là cùng một caveat mà note "Skill Issue" ghi cho AutoResearch: pattern này chỉ hợp với thứ có objective metric dễ đánh giá ("If you can't evaluate then you can't auto research it"). Verification là ranh giới, không phải tính năng phụ: note "Agentic engineering" trong kho triangulate cùng điểm này với Boris "Steps of AI Adoption" (Step 2 đòi self-verification loop trước khi song song hoá) và Pocock "The /implement-spec Skill" (review bằng test chạy được).

**7. Kỹ năng cốt lõi: trực giác phân rã task vừa đủ.** "The key is to build intuition to decompose the task just right to hand off the parts that work and help out around the edges." Kỹ năng mới không phải viết code giỏi hơn, mà là biết chia việc sao cho phần giao đi là phần agent làm được, còn mình giúp quanh rìa. Đây là cùng một kỹ năng mà post 26/12 gọi là "skill issue" (chưa xâu chuỗi được capability sẵn có) và note "A few random notes" gọi là leverage qua success criteria — post này đặt tên cho nó gọn nhất: intuition to decompose.

**8. "Nowhere near business as usual".** Câu kết: "But imo, this is nowhere near 'business as usual' time in software." Sau tất cả các caveat, Karpathy vẫn giữ nguyên mức độ của nhận định: đây không phải một cải tiến thường lệ trong nghề, mà là một phase shift — cùng kết luận với note "A few random notes": capability của agent "crossed some kind of threshold of coherence around December 2025 and caused a phase shift in software engineering".

## 3. Áp dụng thế nào

1. **Chọn task để giao agent dài hơi bằng hai tiêu chí trong post:** task phải well-specified (mô tả được rõ ràng bằng lời) và verify/test được (chạy thử là biết đúng sai). Bắt đầu từ những việc có thể kiểm chứng bằng test hoặc bằng chạy được — đừng bắt đầu từ task mơ hồ, không có tiêu chí xong.
2. **Viết prompt như một work order, không như một câu hỏi.** Liệt kê từng deliverable kiểm chứng được theo mẫu của prompt dashboard: môi trường (máy nào, credential nào), từng bước cần setup (ssh keys, vLLM, download + bench model, endpoint, UI, test, systemd), và sản phẩm cuối (memory notes + markdown report). Mỗi clause phải là thứ bạn có thể kiểm tra đúng/sai khi agent quay lại.
3. **Giao success criteria, đừng giao chỉ dẫn từng bước.** Để agent tự quyết định cách làm và tự research khi gặp issue — như trong ví dụ, agent "researched solutions online, resolved them one by one" mà không cần hỏi lại. Đây là cùng kỹ thuật trong note "A few random notes" (mục 7): "Get it to write tests first and then pass them", "Change your approach from imperative to declarative to get the agents looping longer and gain leverage".
4. **Kick off rồi quên đi trong một khung thời gian có giới hạn — rồi quay lại review.** Ví dụ trong post là ~30 phút không giám sát. Quay lại thì review report và diff (bằng IDE, như setup trong note "A few random notes": vài session Claude Code bên trái, IDE bên phải để xem code + sửa tay), không ngồi xem từng bước agent làm.
5. **Bắt agent tự ghi memory notes cho mình.** Đưa clause "record memory notes for yourself" vào prompt như Karpathy đã làm — memory là một phần của setup, không phải thứ thêm vào sau. Agent chạy sau sẽ bắt đầu từ những gì agent chạy trước đã học.
6. **Leo tầng dần: từ giao từng task → chạy nhiều agent song song → dựng orchestrator Claw.** Mỗi tầng chỉ leo khi tầng dưới đã chạy ổn: trước hết giao được một task dài và review được kết quả, rồi mới quản nhiều agent song song, rồi mới dựng Claw với tools, memory và instructions đúng để nó quản các Code instance thay mình.
7. **Luyện trực giác phân rã bằng cách chia nhỏ có chủ đích.** Trước khi giao, tự hỏi: phần nào của task này agent làm được, phần nào mình phải giúp quanh rìa? Chia sao cho phần giao đi là phần well-specified và verify được; phần mơ hồ, cần judgement và taste thì giữ lại cho mình.

## 4. Giới hạn

- **Post ngắn, n = 1, tự báo cáo, không có số đo độc lập.** Toàn bộ post chỉ có 2.439 ký tự, 4 đoạn, và bằng chứng duy nhất là một ví dụ do chính tác giả kể lại — không có log, repo, report hay benchmark kèm theo để đối chiếu. Các chi tiết kỹ thuật trong ví dụ (DGX Spark, vLLM, Qwen3-VL, systemd) chỉ biết qua lời kể của tác giả, không được kiểm chứng độc lập.
- **Mọi con số đều là ước lượng nói miệng.** "~30 minutes", "just 3 months ago", "last 2 months", "last December" — tất cả đều là ước lượng thời gian của tác giả, không phải số đo. "Basically didn't work / basically work" là nhận định định tính, và chính tác giả đã gắn dấu hoa thị ("a number of asterisks") vào nó.
- **Post không có hình/diagram đính kèm.** fxtwitter API trả `media: None` — không có gì để đọc hay nhúng; cũng không có thumbnail/cover image.
- **Prompt trong ví dụ chứa username/password của máy local.** Post chỉ kể lại thói quen của tác giả trên máy nhà riêng của mình — không nên copy theo: đưa credential vào prompt là practice không nên làm theo, nhất là với agent có thể ghi log hoặc gọi tool bên ngoài.
- **Ví dụ là task low-stakes, chạy local.** Dashboard camera nhà mình, chạy trên máy của mình, lỗi thì chỉ mình chịu — ví dụ này không chứng minh được gì cho production codebase, code phải maintain lâu dài, hay task có stakes cao. Bản thân post cũng ghi rõ agent "works a lot better in some scenarios than others".
- **Bối cảnh thời gian: tháng 02/2026.** "Last December" trong post là tháng 12/2025. Nhiều chi tiết (model, tool, capability) đã đổi sau thời điểm đó — đọc post như một mốc thời gian, không phải mô tả hiện tại.
- **Đối chiếu không đều giữa các đoạn.** Đoạn 1, 3, 4 đối chiếu từng chữ được với hai nguồn độc lập (kbr.sh in lại toàn văn; derekcbriggs.github.io trích nguyên văn). Đoạn 2 (ví dụ dashboard) chỉ đối chiếu được với một nguồn — kbr.sh — vì derekcbriggs lược đoạn này và đánh dấu "…". Ngoài ra còn có các bản tóm tắt lại đoạn 2 (The New Stack, nielsberglund.com, AATF) nhưng chúng là paraphrase, không phải trích nguyên văn, nên không dùng để đối chiếu từng chữ.

## 5. Nguồn

- Post gốc: Andrej Karpathy, X, 25/02/2026 18:50:53 UTC — https://x.com/karpathy/status/2026731645169185220 (status 2026731645169185220; 5.182.127 views, 36.746 likes, 4.628 retweets tính đến 03/12/2026).
- Toàn văn lấy qua fxtwitter API: https://api.fxtwitter.com/karpathy/status/2026731645169185220 (03/12/2026). Ngày đăng xác minh 2 cách: fxtwitter `created_at` (Wed Feb 25 18:50:53 +0000 2026) và status-ID snowflake (→ 2026-02-25 18:50:53 UTC) — khớp nhau tới từng giây.
- Đối chiếu từng chữ: kbr.sh — Kevin B. Ridgway, "Karpathy On How Much Software Engineering Has Changed", 26/02/2026, in lại toàn văn 4 đoạn (https://kbr.sh/blogmark/2026/Feb/26/karpathy-hard-to-communicate-how-much-programming-has-changed/); derekcbriggs.github.io — Derek C. Briggs, "AI Literacy and Informed Skepticism Part 3: How Does AI Work?", 05/03/2026, trích đoạn 1, 3, 4 nguyên văn, lược đoạn 2 (https://derekcbriggs.github.io/posts/2026-03-05_AI%20Literacy%20Pt%203/).
- Toàn văn post đã lưu trong kho bản nháp: `sources/karpathy-it-is-hard-to-communicate-how-much-programming-has-changed-source.md`.
- Cross-reference trong kho: "I've never felt this much behind as a programmer" (X post 26/12/2025); "A few random notes from claude coding" (X post 26/01/2026); "Agentic engineering" (X post 04/02/2026); "Skill Issue: Andrej Karpathy on Code Agents, AutoResearch, and the Loopy Era of AI" (phỏng vấn No Priors, 20/03/2026).
