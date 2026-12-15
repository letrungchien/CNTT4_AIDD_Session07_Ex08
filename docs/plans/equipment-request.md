# Plan: Ghi thiết bị cần chuẩn bị

Spec: `docs/specs/equipment-request.md` (đã duyệt, không sửa trong bài này).
Quy ước: `AGENTS.md`.
Thứ tự: dữ liệu → API → màn hình. Mỗi task xong thì **dừng để người làm bài đọc diff** rồi mới sang task sau.

## Điểm xuất phát (đã kiểm trước khi viết plan)
- `server/data.db` có 3 phòng, 3 lịch (id 1 "Họp nhóm tuần", id 2 "Demo cho khách" của Nam; id 3 "Phỏng vấn" của Hà). Đã sao lưu thành `server/data.db.bak`.
- Bảng `bookings` chưa có cột thiết bị. `POST /api/bookings` chỉ nhận `roomId, owner, title, date, startTime, endTime`.
- `PATCH /api/bookings/:id/reschedule` hủy dòng cũ (ghi `cancelled_at`) và thêm dòng mới, chỉ chép `room_id, owner, title, date`.
- Ảnh "trước" của 3 màn: `evidence/ex08-truoc-*.png`.

## Quy ước dùng trong plan (không phải quy tắc nghiệp vụ mới)
- Tên thiết bị hợp lệ đúng như spec: `Máy chiếu`, `Micro`, `Bảng trắng` (đúng chữ, đúng dấu). Thứ tự chuẩn là thứ tự này (spec, Hành vi 2).
- API nhận `equipment` là mảng tên thiết bị. Thiếu trường `equipment` thì coi như không chọn gì (để form cũ và lịch cũ vẫn chạy — spec tiêu chí 5).
- DB lưu `equipment` dạng văn bản JSON, ví dụ `["Máy chiếu","Micro"]`. Lịch cũ có `equipment` = NULL, API trả `[]`.

## Task 1 — Dữ liệu: thêm cột `equipment`

- **Tệp:** `server/db.js`
- **Việc cần làm:**
  1. Trong khối kiểm `PRAGMA table_info(bookings)`, nếu chưa có cột `equipment` thì `ALTER TABLE bookings ADD COLUMN equipment TEXT` (không có giá trị mặc định, lịch cũ để NULL).
  2. Thêm `equipment TEXT` vào câu `CREATE TABLE IF NOT EXISTS bookings` cho DB tạo mới.
  3. Không sửa, không xóa dòng nào; không đổi dữ liệu mẫu.
- **Cách kiểm:**
  1. Tắt và chạy lại `npm run server`. → Server in `API: http://localhost:5191`, không lỗi.
  2. `npm run show:bookings` → bảng có thêm cột `equipment`; 3 dòng id 1–3 vẫn đủ, `equipment` = `null`, các cột khác giống `evidence/ex08-a-show-bookings-truoc.txt`.
  3. Đếm bản ghi: `rooms` = 3, `bookings` = 3 (bằng bản sao lưu).
  4. Chạy lại server lần 2 → không lỗi "duplicate column" (lệnh thêm cột chỉ chạy một lần).
  5. Mở http://localhost:5190 → 3 màn cũ hiện y như ảnh "trước".
- **Dừng:** đưa `git diff server/db.js` cho người làm bài đọc.

## Task 2 — API: nhận, kiểm, trả và giữ thiết bị

- **Tệp:** `server/index.js`
- **Hàm/endpoint:**
  - Hằng `EQUIPMENT = ['Máy chiếu', 'Micro', 'Bảng trắng']` và hàm `normalizeEquipment(value)`:
    - `undefined` → `[]`.
    - Không phải mảng, hoặc có phần tử không thuộc `EQUIPMENT` → không hợp lệ.
    - Có phần tử trùng → **tạm** coi là không hợp lệ (400). Đây là cách chặt nhất, dễ nới về sau, trong khi chờ chị Linh trả lời câu hỏi 2. Không âm thầm gộp.
    - Hợp lệ → mảng sắp theo thứ tự trong `EQUIPMENT`.
  - `POST /api/bookings`: gọi `normalizeEquipment(body.equipment)`. Không hợp lệ → **400**, **không** INSERT. Hợp lệ → INSERT kèm `equipment` (JSON).
  - `BOOKING_SELECT` / `GET /api/bookings`: trả thêm `equipment` dạng mảng (NULL → `[]`).
  - `PATCH /api/bookings/:id/reschedule`: dòng mới chép `equipment` của dòng cũ (spec, Hành vi 3).
- **Việc không làm:** không đụng phần hủy lịch, kiểm trùng giờ, `GET /api/rooms`; không thêm endpoint sửa thiết bị (spec: "Không làm: sửa thiết bị sau khi đặt").
- **Cách kiểm** (server đang chạy, dùng `curl`; ghi lại số `bookings` trước và sau):
  1. `POST` với `"equipment":["Micro","Máy chiếu"]` → `201`; `GET /api/bookings?owner=Nam` có lịch đó với `"equipment":["Máy chiếu","Micro"]` (đúng thứ tự chuẩn).
  2. `POST` không có trường `equipment` → `201`; lịch đó có `"equipment":[]`.
  3. `POST` với `"equipment":["Tivi"]` → `400`; số `bookings` không tăng (spec tiêu chí 4).
  4. `POST` với `"equipment":"Micro"` (không phải mảng) → `400`; số `bookings` không tăng.
  4b. `POST` với `"equipment":["Micro","Micro"]` → `400` (tạm, chờ câu hỏi 2); số `bookings` không tăng.
  5. `PATCH /api/bookings/<id ở bước 1>/reschedule` đổi giờ → `200`; `booking.equipment` = `["Máy chiếu","Micro"]`; `show:bookings`: dòng cũ có `cancelled_at`, dòng mới giữ `equipment` (spec tiêu chí 3).
  6. `GET /api/bookings?owner=Nam` → "Họp nhóm tuần", "Demo cho khách" vẫn có, `equipment: []` (spec tiêu chí 5).
  7. 3 màn cũ vẫn chạy như ảnh "trước" (màn hình chưa đổi ở task này).
- **Dừng:** đưa `git diff server/index.js` và kết quả 7 bước trên.

## Task 3 — Màn hình (chưa làm trong bài này)

- **Tệp:** `src/BookingForm.jsx`, `src/MyBookings.jsx`, có thể `src/styles.css`.
- **Việc cần làm:**
  - Form "Đặt phòng" có 3 ô đánh dấu "Máy chiếu", "Micro", "Bảng trắng", mặc định không chọn; gửi `equipment` là mảng đã chọn.
  - Thẻ ở "Lịch của tôi" hiện "Cần: …" theo `equipment` (API đã sắp thứ tự); mảng rỗng thì không hiện dòng này.
  - Sau đổi giờ, thẻ vẫn hiện dòng "Cần".
- **Cách kiểm:** chạy đúng spec tiêu chí 1–3 và 5 trên giao diện, chụp ảnh.
- **Dừng:** đưa diff.

## Câu hỏi cho chị Linh
(Spec không trả lời; plan **không** tự lấp. Task 1–2 làm theo cách không khóa câu trả lời.)
1. **Lời báo khi tên thiết bị không hợp lệ** viết thế nào? (Spec chỉ nói "máy chủ từ chối".) Task 2 tạm dùng lời báo chung đang có, "Thông tin chưa hợp lệ".
2. **Gửi trùng một thiết bị**, ví dụ `["Micro","Micro"]`: từ chối hay gộp làm một? Task 2 tạm từ chối.
3. **Viết khác hoa/thường hoặc có dấu cách thừa**, ví dụ `"micro"`, `" Micro "`: có coi là hợp lệ không? Task 2 chỉ nhận đúng chữ như spec.
4. **Thứ tự "Cần: …" khi chọn cả ba:** spec tiêu chí 1 chỉ có hai thiết bị. Xác nhận thứ tự là "Máy chiếu, Micro, Bảng trắng"?
5. **Người khác (lễ tân) có cần thấy thiết bị không?** Spec chỉ nói thẻ ở "Lịch của tôi". Vấn đề ban đầu là "đến giờ họp mới biết thiếu máy chiếu", vậy ai là người chuẩn bị máy?
