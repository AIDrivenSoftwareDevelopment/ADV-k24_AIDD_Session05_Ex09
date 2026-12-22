# Bàn giao: Chức năng đổi phòng giữ nguyên giờ

## 1. Mục tiêu
Cho phép người dùng chuyển một lịch đặt phòng sang phòng khác trong khi giữ nguyên ngày và khung giờ (`startTime`–`endTime`), bảo toàn đầy đủ lịch sử trong cơ sở dữ liệu và ngăn chặn đặt trùng phòng đích.

## 2. Đã xong (Phiên 1 — chỉ giao diện, chưa lưu)
- Đã dựng giao diện đổi phòng ngay trên từng thẻ lịch trong `src/MyBookings.jsx`:
  - Tải thêm danh sách phòng từ `GET /api/rooms` song song với `GET /api/bookings?owner=Nam`.
  - Thêm nút `"Đổi phòng"` bên cạnh `"Đổi giờ"` và `"Hủy lịch"` trên mỗi thẻ lịch.
  - Khi bấm `"Đổi phòng"`, mở form inline `.booking-edit-form` ngay trên thẻ, chỉ hiển thị các phòng khác phòng hiện tại (`rooms.filter(r => r.id !== booking.roomId)`), hiển thị nhắc rõ giữ nguyên ngày và giờ, kèm nút `"Lưu phòng mới"`, `"Đóng"` và vùng báo lỗi `.booking-edit-error`.
  - Đóng các chế độ đang mở khác (`Đổi giờ`, `Hủy lịch`) để tránh xung đột giao diện trên cùng thẻ.
- **Đã thử ở Phiên 1:**
  - Chạy `npm run build` thành công không lỗi.
  - Mở `http://localhost:5190` -> tab `"Lịch của tôi"`: bấm `"Đổi phòng"` trên thẻ `"Họp nhóm tuần"` (`Phòng Sen`), kiểm tra dropdown chỉ liệt kê `Phòng Trúc (10 người)` và `Phòng Mai (20 người)` (không lặp lại `Phòng Sen`).
  - Bấm `"Lưu phòng mới"` xác nhận hiện thông báo tạm `"Chưa nối API lưu đổi phòng (đang chờ Phiên 2)."` và bấm `"Đóng"` quay lại trạng thái thẻ ban đầu; các nút `"Đổi giờ"` và `"Hủy lịch"` vẫn hoạt động bình thường.
  - Đã lưu ảnh giao diện Phiên 1 tại `evidence/01-session1-change-room-ui.png`.

## 3. Còn lại (Phiên 2 — API lưu và nối giao diện)
1. Bổ sung endpoint `PATCH /api/bookings/:id/change-room` trong `server/index.js` nhận `{roomId}`.
2. Cập nhật `saveRoomChange` trong `src/MyBookings.jsx` gọi `PATCH /api/bookings/:id/change-room`, thêm trạng thái đang lưu `savingRoomId`, cập nhật lại thẻ lịch bằng `result.booking` mới và hiển thị lỗi trực tiếp trên form nếu API trả lỗi (như 409 trùng giờ).

## 4. Quyết định đã chốt (quy tắc nghiệp vụ bắt buộc)
- **Đổi phòng không sửa dòng cũ:** Khi đổi phòng thành công, phải chạy trong một transaction SQLite (`BEGIN` ... `COMMIT`, `ROLLBACK` nếu lỗi):
  1. Đánh dấu hủy dòng lịch cũ: `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` với mốc ISO `new Date().toISOString()`.
  2. Chèn một dòng lịch mới: `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)` dùng `roomId` đích và giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`, để `cancelled_at = NULL`.
  3. Trả HTTP 200 `{ok: true, booking}` với đối tượng `booking` của dòng mới (`newId`) theo cấu trúc `BOOKING_SELECT`.
- **Phòng đích trùng giờ:** Kiểm tra `SELECT id FROM bookings WHERE room_id = ? AND date = ? AND cancelled_at IS NULL AND start_time < ? AND end_time > ?` trên phòng đích (`roomId`) cùng ngày và khung giờ của lịch cũ. Nếu có trùng: trả HTTP **409** `{error: 'Phòng đã có người đặt trong giờ này'}`, **không** cập nhật `cancelled_at` của lịch cũ và **không** tạo dòng mới.
- **Validate đầu vào:** Trả HTTP 400 `{error: 'Thông tin chưa hợp lệ'}` nếu `roomId` thiếu, không phải số nguyên dương, trùng với phòng hiện tại, hoặc phòng đích không tồn tại trong bảng `rooms`; trả HTTP 404 `{error: 'Không tìm thấy'}` nếu lịch không tồn tại hoặc đã bị hủy.

## 5. Bước tiếp
1. Trong `server/index.js`, thêm nhánh xử lý `PATCH /api/bookings/:id/change-room` theo đúng Mục 4 (tương tự cấu trúc transaction của `/reschedule`).
2. Trong `src/MyBookings.jsx`, nối `saveRoomChange` với `PATCH /api/bookings/:id/change-room`, vô hiệu hóa nút khi đang gửi, cập nhật danh sách lịch với `result.booking` khi thành công, hoặc hiển thị `result.error` trong `changeRoomError` khi thất bại.
3. Chạy `npm run build`.

## 6. Cách kiểm
1. Reset `server/data.db`, chạy `npm run server` và `npm run dev`.
2. **Trường hợp thành công:** Đổi lịch `id=1` (`Họp nhóm tuần`, Phòng Sen, `2026-12-14`, `09:00–10:00`) sang `Phòng Mai`. Kiểm giao diện đổi sang `Phòng Mai` và giữ nguyên `Thứ Hai, 14/12 · 09:00–10:00`. Chạy `npm run show:bookings`: số dòng tăng 3 -> 4, dòng `id=1` (`room_id=1`) có `cancelled_at`, dòng mới `id=4` (`room_id=3`, `09:00–10:00`) có `cancelled_at = null`.
3. **Trường hợp trùng phòng đích:** Đặt thêm một lịch ở `Phòng Trúc` ngày `2026-12-14` giờ `09:00–10:00` (`id=5`), sau đó thử đổi lịch `id=4` (`Phòng Mai`, `09:00–10:00`) sang `Phòng Trúc`. Phải báo lỗi `"Phòng đã có người đặt trong giờ này"` (HTTP 409) ngay trên form, và chạy `npm run show:bookings` thấy tổng số dòng vẫn là 5, lịch `id=4` vẫn ở `room_id=3` với `cancelled_at = null`.
