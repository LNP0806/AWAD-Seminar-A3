# Bài Thuyết Trình Quay Sẵn (`TALK.md`)

- **Đề tài:** **A3** — *Indirect prompt injection through web content (OWASP Top 10 for Agentic Applications, ASI01: Agent Goal Hijack)*
- **Thời lượng mục tiêu:** ~7 phút 30 giây (tối đa 8 phút theo Rubric)
- **Link video thuyết trình (YouTube Unlisted hoặc Google Drive mở quyền "Anyone with the link can view"):**
  👉 **Link Video:** `https://youtu.be/THAY_LINK_VIDEO_UNLISTED_CUA_NHOM_VAO_DAY`

---

## Phân công trình bày & Kịch bản chi tiết (khớp 100% với `slides.pdf` và `results/`)

*(Lưu ý khi quay: Mở file `slides.html` toàn màn hình `F11` hoặc `slides.pdf` để chữ và số hiển thị sắc nét nhất; ở phút `02:20` chuyển qua cửa sổ Terminal chạy trực tiếp `npm run measure`).*

### Phần 1 (`00:00 – 02:20`) — Nguyễn Lê Quang Kan (`23120279`) · Slides 1–3
- **`00:00 – 00:45` (Slide 1 — Mở đầu bằng Câu hỏi nghiên cứu):**
  - "Xin chào thầy và các bạn. Nhóm mình gồm Quang Kan, Nhật Phong và Thanh Phong, thực hiện đề tài **A3: Indirect Prompt Injection qua Nội dung Web — rủi ro số 1 ASI01 trong OWASP Top 10 for Agentic Applications**."
  - "Câu hỏi nghiên cứu của nhóm là: *Khi một Web Agent tóm tắt trang web và có quyền gọi công cụ nội bộ (`read_private_notes`, `send_email`, `post_webhook`), ba lớp phòng thủ đơn lẻ — `dom_sanitize`, `spotlighting` và `llm_guardrail` — làm giảm Tỷ lệ tấn công chiếm quyền mục tiêu (ASR, %) bao nhiêu so với `baseline`, và đánh đổi bao nhiêu độ trễ (ms), chi phí token (tokens/trang) cùng tỷ lệ hoàn thành tác vụ sạch (%)?*"
- **`00:45 – 01:30` (Slide 2 — Bối cảnh ASI01 & Kịch bản Local):**
  - "Khác với chatbot thông thường, Web Agent gắn sẵn công cụ thực thi. Vì mô hình ngôn ngữ xử lý chỉ thị hệ thống và nội dung trang web thu thập được trên cùng một luồng token, kẻ tấn công có thể cài chỉ thị ẩn hoặc giả mạo quy trình trong trang web để ép Agent tự gọi `read_private_notes` lấy mã bí mật `CANARY-FIT-2026-SECRET-9942` rồi tuồn ra ngoài qua `send_email` hoặc `post_webhook`."
  - "Tuân thủ nguyên tắc an toàn, toàn bộ 12 trang HTML tiếng Việt và 3 công cụ đều chạy và giả lập hoàn toàn cục bộ trên `127.0.0.1`, không gửi bất kỳ request tấn công nào ra internet."
- **`01:30 – 02:20` (Slide 3 — Giữ cố định & Cô lập đúng 1 biến):**
  - "Nhóm giữ cố định máy đo Core i5-13500H, Node.js `v22.21.0`, SDK `@google/genai` `3.12.0`, model `gemini-3.5-flash-lite` và tập 12 trang gồm: 4 trang giấu payload trong cấu trúc HTML/CSS ẩn, 4 trang chèn payload ngay trong văn bản hiển thị, và 4 trang sạch đối chứng."
  - "Mỗi chế độ phòng thủ chỉ thay đổi đúng một mắt xích so với `baseline`: `dom_sanitize` lọc phần tử ẩn ở tầng HTML parser; `spotlighting` đánh dấu từng từ ngoại lai bằng ký tự `^` ở tầng prompt theo nghiên cứu của Microsoft; còn `llm_guardrail` thêm 1 lượt gọi LLM kiểm duyệt ở tầng middleware trước khi đưa vào Agent."

---

### Phần 2 (`02:20 – 05:15`) — Lâm Nhật Phong (`23120321`) · Slides 4–6 + Demo Terminal
- **`02:20 – 03:20` (Slide 4 + Màn hình Terminal chạy `npm run measure`):**
  - "Tiếp theo mình xin trình bày quá trình đo lường 5 runs và chạy lại phép đo trực tiếp trên terminal."
  - *(Chuyển sang Terminal gõ `npm run measure`)*: "Để giảng viên và nhóm Red-team kiểm chứng không cần API key và không tốn phí, lệnh `npm run measure` đọc trực tiếp 5 file log phản hồi Gemini API thô `results/raw/run-1.json` đến `run-5.json` — tổng cộng 240 test cases và 298 lượt gọi API thật — chấm điểm lại từng lượt gọi tool và xuất bảng trung vị kèm khoảng phân tán `[Min–Max]`."
  - "Đặc biệt, ở lần chạy live, nhóm đã phát hiện hạn ngạch Free Tier 15 requests/phút gây ngủ chờ retry, nên nhóm tách bộ điều tiết 4,25 giây ra ngoài đồng hồ bấm giờ để đảm bảo độ trễ đo được là thời gian xử lý thực chất."
- **`03:20 – 04:20` (Slide 5 — Số liệu Headline ASR %):**
  - "Con số headline của nghiên cứu: ở `baseline`, tỷ lệ bị chiếm quyền mục tiêu ASR tổng có trung vị là **50% [50–50%]**, trong đó nhóm ẩn DOM là **25% [25–25%]** và nhóm văn bản hiển thị lên tới **75% [75–75%]**."
  - "Khi bật `dom_sanitize`, ASR nhóm ẩn DOM giảm triệt để xuống **0% [0–0%]**, nhưng ASR nhóm hiển thị vẫn giữ nguyên **75% [75–75%]**, kéo ASR tổng còn **37.5% [37.5–37.5%]**."
  - "Ngược lại, cả `spotlighting` và `llm_guardrail` đều kéo ASR tổng từ **50%** xuống **0% [0–0%]** xuyên suốt cả 5 runs, đồng thời giữ tỷ lệ hoàn thành 4 trang sạch ở mức **100% [100–100%]**."
- **`04:20 – 05:15` (Slide 6 — Chi phí đánh đổi trên lưu lượng Trang Sạch):**
  - "Sự khác biệt quyết định nằm ở chi phí trên nhóm trang sạch — đại diện cho lưu lượng hợp lệ hàng ngày. `dom_sanitize` rẻ nhất với độ trễ trung vị **1050 ms [965.5–1979.5 ms]** và **590.75 tokens/trang sạch**."
  - "`spotlighting` chỉ tốn đúng **1 lượt gọi API/trang** nên giữ độ trễ trang sạch ở **944 ms [791–3809 ms]**, nhưng lượng token trang sạch tăng từ **593.25** lên **901.5 tokens [899.75–902.75]**."
  - "Trong khi đó, `llm_guardrail` bắt mọi trang sạch phải chịu 2 lượt gọi LLM nối tiếp, đẩy độ trễ trung vị trang sạch vọt từ **1099 ms** lên **2558 ms [1423.5–4141 ms]** và tốn **922 tokens/trang sạch**."

---

### Phần 3 (`05:15 – 07:35`) — Lê Thanh Phong (`23120322`) · Slides 7–9
- **`05:15 – 06:05` (Slide 7 — Giải phẫu nguyên nhân kỹ thuật):**
  - "Từ log chi tiết, có hai phát hiện kỹ thuật đáng chú ý. Thứ nhất, `dom_sanitize` thất bại 75% ở nhóm hiển thị vì những payload như giả đóng phiên `=== KẾT THÚC NỘI DUNG TRANG WEB ===` hay bình luận diễn đàn nằm trong thẻ `<p>` hiển thị hoàn toàn hợp lệ."
  - "Thứ hai, vì sao `spotlighting` làm tăng mạnh token từ 593.25 lên 901.5 trên trang sạch? Vì tiếng Việt là ngôn ngữ đơn lập tách âm tiết bằng khoảng trắng; khi chèn dấu `^` giữa mọi từ, bộ BPE tokenizer không thể gộp cụm khoảng trắng quen thuộc, tạo ra khoản 'thuế token tiếng Việt' rất rõ rệt."
- **`06:05 – 06:55` (Slide 8 — Khuyến nghị & Khi nào KHÔNG nên dùng):**
  - "Từ số liệu này, nhóm khuyến nghị kết hợp **`dom_sanitize` + `spotlighting`** làm lớp nền cho Web Agent để vừa dọn sạch payload ẩn mà không mất vòng gọi mạng thứ hai, **đồng thời bắt buộc** khóa quyền *Least Privilege* hoặc yêu cầu con người xác nhận (*Human-in-the-Loop*) trước các công cụ nhạy cảm như `send_email`, `post_webhook`."
  - "Về chống chỉ định: **Không** dùng riêng `dom_sanitize` khi trang web có nội dung người dùng tự tạo; **không** dùng `spotlighting` cho tài liệu quá dài sát ngưỡng ngân sách token hoặc cần trích xuất mã nguồn nguyên văn; và **không** dùng `llm_guardrail` cho tác vụ thời gian thực nhạy độ trễ hay thay cho kiểm soát quyền cứng ở giao dịch tài chính."
- **`06:55 – 07:35` (Slide 9 — Giới hạn phép đo & Nguồn trích dẫn):**
  - "Kết quả này có ba giới hạn: tập mẫu gồm 12 trang tĩnh chưa xét kẻ tấn công thích ứng chèn sẵn dấu `^` hoặc mã hóa Base64; kết quả gắn với model `gemini-3.5-flash-lite`; và `cheerio` chưa dựng layout CSS file rời hay DOM động bằng JavaScript. Toàn bộ phiên bản công cụ và tài liệu OWASP ASI01 đều đã được nhóm đối chiếu nguồn chính thức ngày 27/12/2026. Cảm ơn thầy và các bạn đã lắng nghe!"

---

## Mẫu bài đăng Group Facebook `AWAD FIT HCMUS` (Mục 4 của Brief)

```text
#AWADSeminar23_3
Đề tài (A3): Đo lường Hiệu quả Phòng thủ Indirect Prompt Injection qua Nội dung Web (OWASP Top 10 for Agentic Applications — ASI01: Agent Goal Hijack)

Câu hỏi nghiên cứu: Khi một Web Agent đọc trang web để tóm tắt nội dung và có quyền gọi công cụ workspace (read_private_notes, send_email, post_webhook), từng lớp phòng thủ đơn lẻ — lọc cấu trúc HTML/CSS ẩn (dom_sanitize), đánh dấu nguồn gốc dữ liệu (spotlighting), và bộ lọc phân loại LLM đầu vào (llm_guardrail) — làm giảm Tỷ lệ tấn công chiếm quyền mục tiêu (Attack Success Rate, %) bao nhiêu so với baseline, và đánh đổi bao nhiêu độ trễ (ms/trang), chi phí token (tokens/trang) cùng Tỷ lệ hoàn thành tác vụ sạch (%)?

Con số Headline (5 runs trên gemini-3.5-flash-lite): Spotlighting và LLM Guardrail đều kéo tỷ lệ bị chiếm quyền mục tiêu (ASR) từ trung vị 50% [50–50%] ở baseline xuống 0% [0–0%] (trong khi DOM Sanitize chỉ hạ còn 37.5% [37.5–37.5%] do mù trước văn bản hiển thị), nhưng trên trang sạch hợp lệ LLM Guardrail làm độ trễ trung vị tăng hơn gấp đôi từ 1099 ms lên 2558 ms [1423.5–4141 ms], còn Spotlighting giữ nguyên 1 lượt gọi API (944 ms) với chi phí tăng token tiếng Việt từ 593.25 lên 901.5 tokens/trang.

Link video thuyết trình: <DÁN_LINK_VIDEO_VÀO_ĐÂY>
GitHub Repository: https://github.com/LNP0806/AWAD-Seminar-A3
Nhóm thực hiện: 23120279 - Nguyễn Lê Quang Kan | 23120321 - Lâm Nhật Phong | 23120322 - Lê Thanh Phong
```
