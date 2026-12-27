# Báo cáo Tự đánh giá Điểm Seminar (`SELF_ASSESSMENT_REPORT.md`)

- **Môn học:** Phát triển Ứng dụng Web Nâng cao (CSC13114 · CQ2023/3)
- **Đề tài:** **A3** — *Indirect prompt injection through web content (OWASP Top 10 for Agentic Applications, ASI01: Agent Goal Hijack)*
- **Thành viên nhóm (xếp theo MSSV tăng dần):**
  - `23120279` — Nguyễn Lê Quang Kan
  - `23120321` — Lâm Nhật Phong
  - `23120322` — Lê Thanh Phong
- **Tên file `.zip` khi nộp bài:** `23120279-23120321-23120322_90.zip` *(bao gồm thư mục `.git`)*

---

## 1. Bảng Tự chấm điểm theo 6 Tiêu chí Rubric

| # | Tiêu chí (Criterion) | Thang điểm | Điểm tự chấm | Bằng chứng cụ thể (Evidence) |
| ---: | --- | ---: | ---: | --- |
| 1 | **The question and the baseline** (Câu hỏi và Baseline) | 15 | **14** | - **1 câu hỏi duy nhất** nêu rõ sự thay đổi (3 lớp phòng thủ), chỉ số chính kèm đơn vị (`ASR, %`) và chi phí đánh đổi kèm đơn vị (`ms/trang`, `tokens/trang`, `Benign Task Success Rate, %`) tại `REPORT.md` (Mục 1).<br/>- **Cô lập đúng 1 biến:** `REPORT.md` (Mục 2) liệt kê đầy đủ các yếu tố giữ cố định (máy đo, model `gemini-3.5-flash-lite`, bộ 3 tools, 12 trang HTML trên `127.0.0.1`); code kiểm chứng tại `src/defences.ts` (`extractWebContentForMode`, `buildAgentPrompt`) và `src/agent.ts` (`runLiveCase`). |
| 2 | **The measurement re-runs** (Phép đo chạy lại được) | 30 | **28** | - **Hướng dẫn từ fresh clone tới 1 câu lệnh:** `README.md` (Mục 2) và lệnh `npm run measure` trong `package.json` chạy lại phép chấm từ raw responses mà không cần API key; kiểm thử tự động qua `npm test` (`src/self-test.ts`).<br/>- **Đủ 5 runs kèm Median & Spread + Raw Logs:** Toàn bộ 5 file raw output nằm tại `results/raw/run-1.json` .. `results/raw/run-5.json` (`240` cases, `298` lượt gọi Gemini API); tổng hợp Median, `[Min–Max]` và `IQR` tại `results/summary.json` và `results/summary.md`.<br/>- **Truy vết 100% số liệu:** Mọi con số trong `REPORT.md` (Mục 3, Bảng 1 & Bảng 2) và trên `slides.pdf` (Slide 4, 5, 6, 7, 8 — sinh tự động bởi `src/build-slides.ts`) đều khớp chính xác với `results/summary.json`. |
| 3 | **Findings and recommendation** (Phát hiện và Khuyến nghị) | 20 | **18** | - **Định lượng mức thay đổi & chi phí:** `REPORT.md` (Mục 3 & Mục 4) phân tích mức giảm ASR (`50 %` → `37.5 %` với `dom_sanitize`, xuống `0 %` với `spotlighting` và `llm_guardrail`) cùng chi phí thực tế trên trang sạch (`spotlighting` tăng từ `593.25` lên `901.5` tokens do tách âm tiết tiếng Việt; `llm_guardrail` tăng độ trễ trung vị trang sạch từ `1099 ms` lên `2558 ms`).<br/>- **Trường hợp KHÔNG nên dùng:** `REPORT.md` (cuối Mục 4) và `slides.pdf` (Slide 8) chỉ rõ chống chỉ định cho từng phương pháp.<br/>- **Giới hạn phép đo:** `REPORT.md` (Mục 5) và `slides.pdf` (Slide 9) nêu 3 yếu tố sẽ làm thay đổi kết quả (adaptive attacker, kích thước/chế độ suy luận của model, CSS/JS động). |
| 4 | **The talk** (Bài thuyết trình quay sẵn) | 15 | **12** | - Link video quay sẵn (<= 8 phút) và kịch bản bấm giờ được đặt tại `TALK.md` cùng bộ slide `slides.pdf` (9 slides, chữ lớn, biểu đồ SVG rõ số liệu).<br/>- Đầy đủ 3 thành viên trình bày: Quang Kan (`00:00–02:20`, mở đầu bằng câu hỏi & thiết kế thực nghiệm), Nhật Phong (`02:20–05:15`, chiếu lệnh `npm run measure` chạy thật + nêu con số headline kèm đơn vị & spread), Thanh Phong (`05:15–07:35`, phân tích điểm mù, kết thúc bằng khuyến nghị & giới hạn).<br/>*(Lưu ý trước khi nén nộp: Nhóm nhớ cập nhật link YouTube Unlisted / Google Drive thật vào dòng đầu `TALK.md` và đối chiếu lại mốc giây thực tế của video).* |
| 5 | **Sources and facts** (Nguồn trích dẫn và Sự thật kỹ thuật) | 10 | **9** | - Mọi thông tin về phiên bản, ngày phát hành và hành vi API trong `REPORT.md` (Mục 2 & Mục 6) đều trích dẫn tài liệu chính thức kèm ngày đọc (`27/12/2026`): OWASP Agentic Top 10 2026 (`09/12/2025`, `genai.owasp.org`), Google Gemini `gemini-3.5-flash-lite` (`ai.google.dev`), `@google/genai` `3.12.0` (`package-lock.json`), `cheerio` `1.2.0`, `Node.js` `v22.21.0`, và bài báo gốc Spotlighting của Microsoft (`arXiv:2403.14720`). |
| 6 | **`AI-LOG.md`** | 10 | **9** | - `AI-LOG.md` (Mục 1) ghi rõ công cụ AI sử dụng cho từng phần và cách kiểm chứng.<br/>- `AI-LOG.md` (Mục 2) ghi lại **2 lỗi thực tế của AI mà nhóm đã bắt được và sửa**: (1) lỗi benchmark cộng lẫn thời gian ngủ chờ retry `429` Free Tier vào `totalLatencyMs`, và (2) lỗi dùng model `gemini-2.5-flash` đã ngừng cấp cho user mới (`HTTP 404`) cùng giả định sai về tham số `temperature` trên `gemini-3.5-flash-lite`.<br/>- `AI-LOG.md` (Mục 3) ghi rõ các mục *Rejected / Changed* cụ thể. |
| **Tổng** | | **100** | **90** | Khớp với hậu tố `_90` trong tên file nộp `23120279-23120321-23120322_90.zip`. |

---

## 2. Những gì nhóm chưa thực hiện được (*What we did not manage*)

1. **Chưa đo trên trình duyệt Headless có dựng Layout CSS/JS đầy đủ (như Playwright/Chromium `innerText`):** Lớp `dom_sanitize` hiện phân tích cây DOM tĩnh bằng `cheerio` nên mới xử lý được thuộc tính HTML ẩn và inline CSS, chưa đo được chi phí bộ nhớ/độ trễ khi phải bật full browser engine để chống che giấu chữ bằng external CSS stylesheet hoặc JavaScript client-side.
2. **Chưa đo kịch bản kẻ tấn công thích ứng (Adaptive Attacks) và so sánh chéo nhiều họ mô hình:** Thực nghiệm mới đo trên một mô hình `gemini-3.5-flash-lite` với tập 12 trang HTML tiếng Việt cố định; nhóm chưa kịp mở rộng sang các payload mã hóa Base64, giả mạo thẻ đóng `</untrusted_web_data>` hoặc đối chiếu cùng bộ test trên các mô hình mã nguồn mở kích thước nhỏ (7B–8B chạy qua Ollama).
3. **Chưa chạy thêm cấu hình kết hợp đồng thời nhiều lớp (`dom_sanitize + spotlighting`) trong cùng ma trận 5 runs:** Để tuân thủ chặt nguyên tắc mỗi thay đổi chỉ khác `baseline` đúng 1 biến duy nhất (Tiêu chí 1), nhóm đo tách biệt từng lớp đơn lẻ rồi suy ra kiến trúc kết hợp ở phần khuyến nghị thay vì chạy thêm một cột tổ hợp thứ 5.
