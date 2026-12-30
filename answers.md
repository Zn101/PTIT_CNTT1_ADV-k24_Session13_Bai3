# Báo cáo Bài 03 — Mời một người soi mới thay vì hỏi lại người viết

## 1. Lời giao review đủ 4 điều (dùng ở phiên reviewer độc lập)
1. **Đọc cái gì:** `server/index.js` (tập trung nhánh `GET /api/rooms` và đối chiếu với các nhánh API khác), `server/db.js`, và `AGENTS.md`.
2. **Tìm cái gì:** Lỗi logic/sai lệch quy tắc nghiệp vụ trong `AGENTS.md`, thiếu kiểm tra đầu vào/biên, vấn đề hiệu năng/bảo mật/truy vấn CSDL.
3. **Báo thế nào:** Liệt kê ít nhất 4 phát hiện xếp từ Cao → Trung bình → Thấp; mỗi phát hiện ghi rõ mức độ, vị trí tệp & dòng, mô tả tác động, và cách tái hiện.
4. **Không làm gì:** Chỉ đọc và báo cáo, tuyệt đối không sửa/tạo/xóa bất kỳ tệp nào trong dự án.

*(Không hề nhắc hay gợi ý cho reviewer biết lỗi lịch đã hủy nằm ở đâu.)*

## 2. Kết quả kiểm tra độc lập
- `git status` ngay sau khi reviewer báo cáo: `nothing to commit, working tree clean` (reviewer không sửa tệp nào).
- Biên bản review chi tiết (6 phát hiện, tự tái hiện 2 phát hiện #1 và #2): xem tại `docs/reviews/review-report.md`.

## 3. Kết quả sửa lỗi theo quy trình TDD
- **Test trượt trước:** Commit `test: assert GET /api/rooms excludes cancelled bookings` bổ sung kiểm tra `GET /api/rooms?date=2030-12-28` sau khi hủy lịch; `npm test` trượt 1/27 (`actual: [{startTime: '14:00', endTime: '15:00'}]`, `expected: []`).
- **Sửa riêng lỗi lịch đã hủy:** Commit `fix: exclude cancelled bookings from GET /api/rooms bookedSlots` thêm `AND status = 'booked'` vào truy vấn `slotStmt` tại `server/index.js` dòng 86.
- **Kiểm tra sau sửa:** `npm test` pass 27/27.
- Chi tiết bằng chứng xem tại `evidence/review-and-reproduce.txt` và `evidence/tdd-fix-log.txt`.
