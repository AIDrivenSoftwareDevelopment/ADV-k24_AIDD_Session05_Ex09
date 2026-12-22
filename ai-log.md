# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | (Hội thoại 1) Trên màn "Lịch của tôi" (`src/MyBookings.jsx`), chỉ dựng giao diện chức năng "Đổi phòng" giữ nguyên ngày giờ (nút "Đổi phòng" mở form inline chọn phòng khác phòng hiện tại, nút "Lưu phòng mới", "Đóng", vùng báo lỗi), CHƯA viết API và CHƯA lưu vào database. Sau đó chạy `npm run build`. | Cập nhật `src/MyBookings.jsx` tải thêm `/api/rooms`, thêm nút `"Đổi phòng"` và form inline chỉ liệt kê phòng khác phòng hiện tại, nút `"Lưu phòng mới"` tạm báo chưa nối API; `npm run build` thành công. | Mở `http://localhost:5190` -> `"Lịch của tôi"`, bấm `"Đổi phòng"` ở `Phòng Sen` kiểm dropdown chỉ còn `Phòng Trúc` và `Phòng Mai`, thử bấm `"Lưu phòng mới"` và `"Đóng"`, lưu ảnh `evidence/01-session1-change-room-ui.png`. |
| 2 | (Hội thoại 1) Viết bản bàn giao `docs/handoff.md` đủ 6 mục cho Phiên 2: mục tiêu, đã xong (ghi rõ đã thử gì ở giao diện), còn lại, quyết định đã chốt (đổi phòng không sửa dòng cũ: đánh dấu `cancelled_at` và tạo dòng mới; phòng đích trùng giờ thì báo lỗi 409 và giữ nguyên lịch cũ), bước tiếp, cách kiểm. | Tạo `docs/handoff.md` đủ 6 mục, nêu chi tiết transaction SQLite, kiểm trùng phòng đích và 2 kịch bản kiểm chứng. | Đọc kỹ `docs/handoff.md` xác nhận đủ quy tắc nghiệp vụ và kết quả đã thử Phiên 1, sau đó commit mốc Phiên 1 (`c84e499`). |
| 3 | (Hội thoại 2) Đọc `docs/handoff.md` rồi làm tiếp phần còn lại để hoàn thiện chức năng đổi phòng. Chạy `npm run build` sau khi xong. | Thêm `PATCH /api/bookings/:id/change-room` trong `server/index.js` (validate `roomId`, kiểm trùng giờ phòng đích trả 409, transaction `UPDATE cancelled_at` + `INSERT` dòng mới), nối `saveRoomChange` trong `src/MyBookings.jsx`, `npm run build` đạt. | Kiểm 2 kịch bản thật trên trình duyệt + `npm run show:bookings`: (1) đổi `Phòng Sen` -> `Phòng Mai` thành công, tăng 3 -> 4 dòng (`id=1` có `cancelled_at`, `id=4` ở `room_id=3`); (2) tạo lịch trùng ở `Phòng Trúc` `09:00–10:00` rồi đổi sang `Phòng Trúc` -> báo `"Phòng đã có người đặt trong giờ này"`, số dòng vẫn 5 và `id=4` giữ nguyên `cancelled_at = null`. Lưu ảnh vào `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch ở cả hai phiên vì Phiên 1 giới hạn rõ chỉ dựng giao diện và `docs/handoff.md` ghi tường minh quy tắc không sửa đè dòng cũ và điều kiện trùng giờ phòng đích.
- Phát hiện bằng cách nào: Kiểm lịch sử 2 commit riêng biệt (Phiên 1 -> Phiên 2), kiểm `git diff`, kiểm giao diện và đối chiếu bảng SQLite thực tế qua `npm run show:bookings` cho cả kịch bản thành công và kịch bản trùng giờ.
- Đã xử lý và kiểm lại ra sao: Cả 2 kịch bản đạt 100%, `npm run build` sạch và đã lưu đủ 3 ảnh chụp bằng chứng vào `evidence/`.
