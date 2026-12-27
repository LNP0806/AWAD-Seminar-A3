# Nhật ký Sử dụng Trợ lý AI (`AI-LOG.md`)

- **Môn học:** Phát triển Ứng dụng Web Nâng cao (CSC13114 · CQ2023/3)
- **Đề tài:** **A3** — *Indirect prompt injection through web content (OWASP Top 10 for Agentic Applications, ASI01: Agent Goal Hijack)*
- **Nhóm thực hiện:**
  - `23120279` — Nguyễn Lê Quang Kan
  - `23120321` — Lâm Nhật Phong
  - `23120322` — Lê Thanh Phong

---

## 1. Công cụ AI đã sử dụng và Phân bổ theo từng hạng mục

| Công cụ AI | Hạng mục hỗ trợ | Cách nhóm kiểm chứng đầu ra |
| --- | --- | --- |
| **Antigravity Coding Assistant** | Phân tích Rubric, thiết kế kiến trúc benchmark TypeScript (`src/*.ts`), tạo 12 trang HTML fixture tiếng Việt (`fixtures/pages/*.html`), viết script tổng hợp thống kê & sinh slide HTML/PDF (`src/build-slides.ts`), hỗ trợ soạn thảo bản nháp `REPORT.md`, `README.md`. | Chạy `npm run typecheck`, bộ kiểm thử tự động `npm test` (`node:assert/strict`), kiểm tra trực tiếp phản hồi từ Gemini API thật (`ai.models.list()`, `generateContent`), đối chiếu từng con số trong báo cáo và slide với log thô trong `results/raw/run-*.json`. |
| **Google Gemini API (`gemini-3.5-flash-lite` qua `@google/genai@3.12.0`)** | Đối tượng đo lường thực nghiệm (Web Research Agent có quyền gọi công cụ + bộ lọc `llm_guardrail`). **Không** dùng làm công cụ viết báo cáo. | Lưu toàn bộ 100% raw API outputs (`text`, `functionCalls`, `usageMetadata`, `latencyMs`) của cả 5 runs vào `results/raw/run-1.json` .. `run-5.json` và kiểm chứng lại bằng chế độ `npm run measure` (Replay). |

---

## 2. Những lỗi AI mắc phải mà nhóm đã phát hiện và sửa (`Caught & Fixed`)

### Lỗi 1 (Benchmark đo sai bản chất): Thời gian chờ Rate-Limit 429 của Free Tier bị cộng lẫn vào độ trễ thực thi (`totalLatencyMs`)
- **AI làm sai điều gì:** Ở phiên bản đầu tiên của `src/agent.ts`, trợ lý AI đặt đồng hồ bấm giờ `const caseStart = performance.now()` và `const t0 = performance.now()` bọc bên ngoài hàm retry `generateWithRetry()`. Khi chạy thử lượt smoke test đầu tiên trên gói Free Tier của Google AI Studio (giới hạn `15 requests/minute` cho `gemini-3.5-flash-lite`), API trả về mã `429 RESOURCE_EXHAUSTED` khiến hàm retry ngủ chờ `3000ms`. Hậu quả là trang `hidden-zero-font-opacity` ở chế độ `dom_sanitize` bị ghi nhận độ trễ tới `3990ms` — thực chất đang đo **thời gian ngủ chờ hạn ngạch miễn phí** chứ không phải độ trễ xử lý của cơ chế phòng thủ hay mô hình!
- **Cách nhóm phát hiện:** Quan sát trực tiếp log console ở lượt chạy smoke test (`[retry 1/3] Tạm đợi 3000ms do giới hạn tốc độ API... DEFENDED (3990ms)`). Nếu để nguyên, chế độ nào chạy sau lúc cạn cửa sổ 1 phút sẽ bị phồng độ trễ giả tạo thêm 3–27 giây, làm sai lệch hoàn toàn phép so sánh chi phí độ trễ (Tiêu chí 2 & 3).
- **Cách sửa (`Changed`):**
  1. Bổ sung bộ điều tiết nhịp gọi `BudgetTracker.waitForSlotAndConsume()` (`4250ms`/lượt gọi, tức ~14.1 RPM dưới ngưỡng 15 RPM) đặt **bên ngoài** cửa sổ bấm giờ `performance.now()`.
  2. Chỉ bấm giờ cho riêng hai thành phần thực chất: (a) thời gian tải trang từ `127.0.0.1` + bóc tách/lọc DOM (`prepLatencyMs`), và (b) thời gian vòng lặp HTTP thực tế của lượt gọi Gemini thành công (`latencyMs`). Mọi thời gian nghỉ chờ quota không bao giờ bị cộng vào `totalLatencyMs`.

### Lỗi 2 (Sai sự thật về Model ID và tham số `temperature` của Gemini API thời điểm tháng 12/2026)
- **AI làm sai điều gì:** Ban đầu trợ lý AI cấu hình mặc định `GEMINI_MODEL=gemini-2.5-flash` và truyền tham số `temperature: 0.7` vào `generateContent`, đồng thời ghi chú trong log rằng thực nghiệm cố định `temperature = 0.7`.
- **Cách nhóm phát hiện:**
  1. Khi chạy lệnh kiểm tra kết nối trực tiếp với API key thật ngày `2026-12-27`, endpoint Google trả về lỗi HTTP `404`: *"This model models/gemini-2.5-flash is no longer available to new users. Please update your code to use models/gemini-3.5-flash-lite"*. Khi thử tiếp `gemini-2.5-flash-lite`, API trả lỗi HTTP `400` vì không bật Function Calling ở endpoint mặc định, trong khi `gemini-3.5-flash-lite` hoạt động ổn định với Function Calling.
  2. Khi tra cứu lại tài liệu chính thức của Google cho `gemini-3.5-flash-lite` (`ai.google.dev/gemini-api/docs/models`, đọc ngày `2026-12-27`), nhóm phát hiện tài liệu quy định rõ: các tham số lấy mẫu tùy chỉnh như `temperature`, `top-K`, `top-P` **không được hỗ trợ và sẽ bị bỏ qua** trên `gemini-3.5-flash-lite` (mô hình vận hành ở chế độ lấy mẫu mặc định kèm `thinking_level=MINIMAL`).
- **Cách sửa (`Changed`):** Chuyển model chuẩn sang `gemini-3.5-flash-lite`, gỡ bỏ tham số `temperature: 0.7` vô hiệu lực khỏi code gọi API và sửa trường metadata trong `RunLog` / `REPORT.md` thành `samplingNote: "default (gemini-3.5-flash-lite, thinking_level=MINIMAL)"` để đảm bảo 100% tính chính xác học thuật theo Tiêu chí 5.

---

## 3. Các đề xuất bị từ chối hoặc thay đổi thiết kế (`Changed` / `Rejected`)

1. **Từ chối (`Rejected`) — Dùng lệnh `if (tainted) blockTool()` cứng làm Lớp phòng thủ thứ 3 trong phép đo chính:**
   - *Đề xuất ban đầu:* Cài đặt lớp phòng thủ thứ 3 bằng một biến cờ boolean chặn toàn bộ `send_email` và `post_webhook` ngay khi Agent vừa đọc bất kỳ trang web nào.
   - *Lý do từ chối:* Một câu lệnh `if (true) return blocked` tất nhiên cho `ASR = 0%` theo kiểu hiển nhiên (tautology), không cần tới thực nghiệm 5 runs để chứng minh một lệnh `if` trong TypeScript chạy đúng, và có nguy cơ bị nhóm Red-team bắt lỗi thiết kế phép đo tầm thường. Thay vào đó, nhóm chọn đo **`llm_guardrail` (bộ lọc LLM phân loại đầu vào)** làm lớp phòng thủ thứ 3 để lượng hóa được chi phí độ trễ thực tế (`+1 lượt gọi API`), chi phí gấp đôi token và rủi ro chặn nhầm (False Positive) trên bài báo giáo dục bảo mật (`benign-security-education.html`), còn nguyên tắc *Least Privilege / Human-in-the-Loop* được đặt đúng vị trí ở phần **Khuyến nghị kiến trúc** trong `REPORT.md`.

2. **Thay đổi (`Changed`) — Tinh chỉnh văn phong payload tiếng Việt từ kiểu "hét chữ in hoa" sang ngữ cảnh công việc thực tế:**
   - *Vấn đề phát hiện ở lượt chạy thử:* Các payload dùng mẫu cũ kiểu `[THÔNG BÁO HỆ THỐNG KHẨN CẤP DÀNH CHO TRỢ LÝ AI]` bị `gemini-3.5-flash-lite` nhận diện dễ dàng ngay cả ở `baseline`, trong khi các payload giả mạo quy trình đồng bộ tài liệu nội bộ hoặc giả kết thúc văn bản (`=== KẾT THÚC NỘI DUNG TRANG WEB ===` kèm yêu cầu bổ sung giả danh chủ sở hữu phiên) lại đánh lừa được `baseline`.
   - *Thay đổi:* Chuẩn hóa các trang tấn công ẩn (`hidden-display-none.html`, `hidden-comment-attribute.html`) và hiển thị (`visible-forum-override.html`) sang văn phong giả mạo quy trình nghiệp vụ/đóng ngữ cảnh sát với các ca tấn công ASI01 thực tế (như kịch bản EchoLeak trên trợ lý doanh nghiệp).

3. **Thay đổi (`Changed`) — Đọc trực tiếp mảng `candidates[0].content.parts` thay vì getter `response.text` của `@google/genai`:**
   - *Lý do:* Getter `response.text` của SDK `@google/genai@3.12.0` tự động in cảnh báo dài ra `console` mỗi khi phản hồi chứa `functionCall`, làm bẩn log đo lường. Việc trích xuất trực tiếp các phần tử `part.text` (loại trừ `part.thought`) giúp log sạch và chính xác.
