# Bài 09 — Đổi phòng qua hai hội thoại (`ex09/app`)

## 1. Phiên 1: Đề xuất giao diện (chỉ giao diện, chưa lưu) & Bản bàn giao `docs/handoff.md`

- **Thiết kế giao diện đề xuất:**
  - Trên mỗi thẻ lịch của màn `Lịch của tôi` (`src/MyBookings.jsx`), thêm nút `"Đổi phòng"` cạnh `"Đổi giờ"` và `"Hủy lịch"`.
  - Bấm `"Đổi phòng"` mở form inline `.booking-edit-form` ngay trên thẻ, giữ nguyên ngày và giờ hiển thị nhắc rõ trên nhãn (`Chuyển sang phòng (giữ nguyên Thứ Hai, 14/12 · 09:00–10:00)`), danh sách `<select>` chỉ hiện các phòng khác phòng hiện tại (`rooms.filter(r => r.id !== booking.roomId)`), kèm nút `"Lưu phòng mới"`, `"Đóng"` và vùng hiển thị lỗi `.booking-edit-error`.
- **Kiểm chứng ở Phiên 1 (trước khi nối API):**
  - `npm run build` thành công.
  - Bấm `"Đổi phòng"` trên thẻ `Họp nhóm tuần` (`Phòng Sen`): dropdown chỉ hiện `Phòng Trúc (10 người)` và `Phòng Mai (20 người)`. Bấm `"Lưu phòng mới"` hiện thông báo tạm `"Chưa nối API lưu đổi phòng (đang chờ Phiên 2)."` (`evidence/01-session1-change-room-ui.png`).
  - Đã ghi đầy đủ bản bàn giao trong `docs/handoff.md` (gồm mục tiêu, đã xong kèm nội dung đã thử, còn lại, quyết định nghiệp vụ ở mục 3, bước tiếp, cách kiểm) và commit mốc Phiên 1 (`Phiên 1: dựng giao diện đổi phòng và bản bàn giao`).

## 2. Phiên 2: Đọc `docs/handoff.md`, nối API và kiểm chứng

Đã mở phiên mới chỉ giao đọc `docs/handoff.md`, thêm endpoint `PATCH /api/bookings/:id/change-room` trong `server/index.js` và nối `saveRoomChange` trong `src/MyBookings.jsx`.

### Trường hợp 1: Đổi phòng thành công (`Phòng Sen` -> `Phòng Mai`, giữ nguyên `2026-12-14 · 09:00–10:00`)

- Giao diện cập nhật thẻ `"Họp nhóm tuần"` sang `Phòng Mai`, giữ nguyên `Thứ Hai, 14/12 · 09:00–10:00` (`evidence/02-session2-change-room-success.png`).
- Kết quả `npm run show:bookings`:

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-22T07:49:42.782Z' │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 3       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

- Đạt: số dòng tăng 3 -> 4; dòng cũ `id=1` (`room_id=1`) được giữ nguyên với `cancelled_at` hợp lệ; dòng mới `id=4` (`room_id=3`) giữ đúng `owner`, `title`, `date`, `09:00–10:00` và `cancelled_at = null`.

### Trường hợp 2: Phòng đích bị trùng giờ

- Đặt thêm lịch `id=5` (`Họp giao ban Phòng Trúc`, `room_id=2`, `2026-12-14`, `09:00–10:00`), sau đó bấm `"Đổi phòng"` trên lịch `id=4` (`Phòng Mai`, `09:00–10:00`) và chọn `Phòng Trúc` -> `"Lưu phòng mới"`.
- Giao diện hiển thị lỗi `"Phòng đã có người đặt trong giờ này"` (HTTP 409) ngay trên form (`evidence/03-session2-change-room-clash.png`).
- Kết quả `npm run show:bookings`:

```text
┌─────────┬────┬─────────┬───────┬───────────────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title                     │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼───────────────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'           │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-22T07:49:42.782Z' │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách'          │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'               │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 3       │ 'Nam' │ 'Họp nhóm tuần'           │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
│ 4       │ 5  │ 2       │ 'Nam' │ 'Họp giao ban Phòng Trúc' │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
└─────────┴────┴─────────┴───────┴───────────────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

- Đạt: tổng số dòng giữ nguyên 5; lịch cũ `id=4` vẫn ở `room_id=3` (`Phòng Mai`) với `cancelled_at = null`.
