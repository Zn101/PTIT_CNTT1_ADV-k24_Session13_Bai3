# Biên bản review

Phạm vi review: `server/index.js` (tập trung nhánh `GET /api/rooms` và đối chiếu với các nhánh API khác), `server/db.js`, đối chiếu quy tắc nghiệp vụ trong `AGENTS.md`.
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `GET /api/rooms` (`server/index.js` dòng 85–88) thiếu điều kiện `AND status = 'booked'`, khiến lịch đã hủy vẫn xuất hiện trong `bookedSlots`. | Cao | Tự tái hiện qua API: hủy lịch id=1 (`PATCH /api/bookings/1/cancel`) rồi gọi `GET /api/rooms?date=2027-03-15`, thấy Phòng Sen vẫn trả `bookedSlots: [{"startTime":"09:00","endTime":"10:00"}]` thay vì `[]`. | đã xác nhận | **Sửa ngay** (viết test trượt trước rồi thêm `AND status = 'booked'`), vì vi phạm trực tiếp quy tắc nghiệp vụ mục 5 & 7 của `AGENTS.md` và đúng lỗi lễ tân báo. |
| 2 | `GET /api/rooms` (`server/index.js` dòng 80–89) không validate định dạng `date` (`YYYY-MM-DD`), trả `200 OK` với `bookedSlots: []` khi gửi ngày sai định dạng. | Trung bình | Tự tái hiện qua API: gọi `GET /api/rooms?date=15/03/2027` nhận `200` với `bookedSlots: []` cho tất cả phòng. | đã xác nhận | **Hoãn sang đợt sau**, vì phạm vi đợt sửa này chỉ sửa riêng lỗi lịch đã hủy để không mở rộng thay đổi ngoài phạm vi. |
| 3 | Truy vấn N+1 trong `GET /api/rooms` (`rooms.map` gọi `slotStmt.all` từng phòng) và bảng `bookings` thiếu index trên `(room_id, date, status)`. | Trung bình | Đọc mã nguồn `server/index.js` dòng 82–89 và `server/db.js` dòng 7–14. | tùy bối cảnh | **Chưa sửa ngay**, do hiện tại hệ thống chỉ có 3 phòng họp và lượng dữ liệu nhỏ; ghi nhận để tối ưu khi mở rộng. |
| 4 | Thiếu giới hạn kích thước request body khi đọc stream và thiếu `try/catch` tổng bao ngoài callback `createServer`. | Trung bình | Đọc mã nguồn `server/index.js` dòng 75, 104–105, 185–187, 198–199, 245–246. | đúng nhưng đã biết | **Chưa sửa trong đợt này**, giữ gọn phạm vi sửa lỗi lịch đã hủy; sẽ xử lý ở hạng mục hardening riêng. |
| 5 | Schema trả về của `GET /api/rooms` không nhất quán (có/không có `bookedSlots` tùy query `date`) và dùng `SELECT *`. | Thấp | Đọc mã nguồn `server/index.js` dòng 82–89. | tùy bối cảnh | **Giữ nguyên**, tránh làm vỡ kỳ vọng của frontend hoặc test hiện có. |
| 6 | Không bật `PRAGMA foreign_keys = ON` trong `server/db.js` và không `trim()` `owner`/`title` trước khi lưu ở `POST /api/bookings`. | Thấp | Đọc mã nguồn `server/db.js` dòng 5–14 và `server/index.js` dòng 128–143. | đã xác nhận | **Ghi nhận backlog**, không sửa trong đợt này để tránh lan phạm vi. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.
