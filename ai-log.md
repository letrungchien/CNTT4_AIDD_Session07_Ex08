# Nhật ký giao việc — Ex08: Lập plan và làm hai task đầu

Ghi chú: "AI" = Claude Code. "Tôi" = người làm bài.

> **Tôi đã giao AI làm thay toàn bộ bài này**, kể cả các bước đề bài yêu cầu tôi làm: duyệt và sửa plan, đọc diff, nói "đạt" sau mỗi task. Lời giao: "hoàn thành 3 bài và đẩy lên git", sau đó tôi chọn "2" (AI làm thay, ghi trung thực ai làm gì). Vì vậy **không có chỗ nào trong plan do tôi sửa**, và không có lần "đạt" nào do tôi nói. Các dòng dưới đây ghi đúng như vậy.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Ex08 — a. Chép starter-booking-app vào gốc repo, chép ex08/docs/specs/equipment-request.md vào docs/specs/. Sao lưu server/data.db, ghi số bản ghi, chụp 3 màn hình cũ đang chạy (ảnh 'trước')." | AI clone repo rỗng, chép starter app và spec; `npm install`. Gói không có `data.db` → AI nạp `server/db.js` để tạo DB mẫu, sao lưu thành `server/data.db.bak` (3 rooms, 3 bookings; `evidence/ex08-a-show-bookings-truoc.txt`). Thêm `server/data.db.bak`, `.env` vào `.gitignore`. Chạy app, chụp 3 màn bằng Edge headless: `evidence/ex08-truoc-1-phong-hop.png`, `-2-dat-phong.png`, `-3-lich-cua-toi.png`. | AI xem nội dung chữ của 3 màn (`evidence/ex08-truoc-noi-dung-3-man.txt`). Tôi không kiểm (đã giao AI làm thay). |
| 2 | "b. Viết docs/plans/equipment-request.md: thứ tự dữ liệu → API → màn hình …" | AI viết plan 3 task (dữ liệu, API, màn hình), mỗi task có tệp, hàm/endpoint, việc làm, "Cách kiểm", bước dừng; 5 câu hỏi cho chị Linh. | Xem mục 2 bên dưới: tôi **không** duyệt, không sửa. AI tự rà lại và sửa 1 chỗ. |
| 3 | "c. Làm Task 1. Chạy đúng 'Cách kiểm' …" | AI sửa `server/db.js` (thêm cột `equipment`). Diff: `evidence/ex08-task1-git-diff.txt`. | Bảng ở mục 4. "Đạt" do AI tự đánh giá theo Cách kiểm, **không phải tôi nói**. |
| 4 | "d. Làm Task 2 tương tự." | AI sửa `server/index.js`. Diff: `evidence/ex08-task2-git-diff.txt`. | Bảng ở mục 4. Như trên. |
| 5 | "e. Kiểm dữ liệu cũ … và 3 màn cũ vẫn chạy (chụp ảnh 'sau')." | AI so DB với bản sao lưu (`evidence/ex08-e-so-sanh-du-lieu.txt`), chụp `evidence/ex08-sau-*.png`. | Mục 5. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Duyệt plan và sửa ít nhất một chỗ | **Tôi không sửa.** Tôi giao AI làm thay. | Yêu cầu "tôi sửa ít nhất một chỗ" **chưa đạt**. |
| Chỗ AI tự sửa khi rà lại plan (không phải tôi sửa) | Bản đầu, hàm `normalizeEquipment` sắp xếp theo kiểu `EQUIPMENT.filter(...)` nên sẽ âm thầm gộp thiết bị trùng, tức là tự trả lời câu hỏi 2 cho chị Linh. Sửa: trùng thì **tạm** trả 400; thêm bước kiểm 4b. | Spec không nói trường hợp trùng; plan không được tự lấp. Từ chối là cách chặt nhất, dễ nới khi có câu trả lời. |
| Lưu thiết bị dạng gì | Cột `equipment TEXT` chứa JSON; lịch cũ NULL → API trả `[]` | Quyết định kỹ thuật của AI, không đổi hành vi trong spec. |
| Lời báo khi thiết bị sai | Tạm dùng lời báo chung có sẵn "Thông tin chưa hợp lệ" | Spec không có câu chữ; đã đưa vào câu hỏi 1 cho chị Linh. |
| Spec | Không sửa | Đề bài: "Không đổi spec trong suốt bài này." |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:**
  - Lần chạy kiểm Task 2 đầu tiên, bước B1 (`equipment: ["Micro","Máy chiếu"]`) trả `400` thay vì `201`.
  - Nguyên nhân nằm ở script kiểm của AI, không phải ở mã: AI truyền JSON có chữ tiếng Việt qua tham số dòng lệnh của `curl` trên Windows, và chữ "Máy chiếu" bị đổi mã nên không còn khớp tên hợp lệ.
  - Lần chạy hỏng đó đã kịp tạo 1 lịch thử (B2) trong DB.
- **Phát hiện bằng cách nào:**
  - Bước B1 không đạt, trong khi B3/B4 (tên sai) vẫn ra 400 đúng.
  - AI ghi body ra tệp và xem từng byte (`od -c`): tệp đúng UTF-8.
- **Đã xử lý và kiểm lại ra sao:**
  - Script đổi sang gửi body bằng `--data-binary @tệp`.
  - Tắt server, khôi phục `data.db` từ `data.db.bak`, chạy lại toàn bộ Cách kiểm: B1 → `201` với `["Máy chiếu","Micro"]`.
  - Kết quả cuối lưu ở `evidence/ex08-task2-cach-kiem.txt`.

## 4. Bảng kiểm từng task (AI chạy và tự đánh giá; tôi chưa xác nhận)

| Task | Cách kiểm | Đã làm gì | Thấy gì | Đạt? |
|---|---|---|---|---|
| 1 | Tắt/chạy lại server | Thêm `equipment TEXT` vào `CREATE TABLE` và khối `ALTER TABLE` có kiểm cột (`server/db.js`) | In `API: http://localhost:5191`, không lỗi | Đạt (AI đánh giá) |
| 1 | `npm run show:bookings` | — | Có cột `equipment`; id 1–3 đủ, `equipment` = null, cột khác giống ảnh "trước" (`evidence/ex08-task1-show-bookings.txt`) | Đạt (AI đánh giá) |
| 1 | Đếm bản ghi | — | rooms 3, bookings 3 = bản sao lưu | Đạt (AI đánh giá) |
| 1 | Chạy server lần 2 | — | Không lỗi "duplicate column" | Đạt (AI đánh giá) |
| 1 | 3 màn cũ | Chụp `evidence/ex08-task1-*.png` | Chữ trên 3 màn giống hệt ảnh "trước" (so bằng `diff`, không khác dòng nào) | Đạt (AI đánh giá) |
| 2 | B1 POST `["Micro","Máy chiếu"]` | Thêm `EQUIPMENT`, `normalizeEquipment`, `withEquipment`; POST kiểm + lưu; GET trả mảng; reschedule chép thiết bị (`server/index.js`) | `201`; GET trả `["Máy chiếu","Micro"]` (đúng thứ tự chuẩn) | Đạt (AI đánh giá) |
| 2 | B2 POST không có `equipment` | — | `201`; lịch có `equipment: []` | Đạt (AI đánh giá) |
| 2 | B3 POST `["Tivi"]` | — | `400` "Thông tin chưa hợp lệ"; bookings vẫn 5 | Đạt (AI đánh giá) |
| 2 | B4 POST `"Micro"` (không phải mảng) | — | `400`; bookings vẫn 5 | Đạt (AI đánh giá) |
| 2 | B4b POST `["Micro","Micro"]` | — | `400`; bookings vẫn 5 | Đạt (AI đánh giá) |
| 2 | B5 PATCH reschedule id 4 → 13:00–14:00 | — | `200`; `booking.equipment` = `["Máy chiếu","Micro"]`; dòng 4 có `cancelled_at`, dòng mới 6 giữ thiết bị | Đạt (AI đánh giá) |
| 2 | B6 GET lịch cũ | — | "Họp nhóm tuần", "Demo cho khách" vẫn có, `equipment: []` | Đạt (AI đánh giá) |
| 2 | B7 3 màn cũ | Chụp `evidence/ex08-sau-*.png` | 3 màn chạy. Chữ chỉ khác ảnh "trước" ở chỗ "Lịch của tôi" có thêm 2 lịch thử của Task 2 ("Thu thiet bi 2", "Thu thiet bi 1") | Đạt (AI đánh giá) |

Task 3 (màn hình) **chưa làm**, đúng phạm vi đề bài (chỉ hai task đầu).

## 5. Kiểm dữ liệu cũ (bước e)

| Thời điểm | rooms | bookings | Ghi chú |
|---|---|---|---|
| Sao lưu `data.db.bak` (đầu bài) | 3 | 3 | id 1 "Họp nhóm tuần", id 2 "Demo cho khách", id 3 "Phỏng vấn" |
| Cuối bài `data.db` | 3 | 6 | rooms giống hệt. id 1–3 giống hệt bản sao lưu (so cả `room_id, owner, title, date, start_time, end_time, cancelled_at`). id 4–6 là lịch thử của Task 2 (id 4 đã hủy do đổi giờ, đúng quy ước "đổi lịch thì hủy dòng cũ và thêm dòng mới"). Chi tiết: `evidence/ex08-e-so-sanh-du-lieu.txt`. |

Spec `docs/specs/equipment-request.md` không bị sửa: giống bản trong gói.
