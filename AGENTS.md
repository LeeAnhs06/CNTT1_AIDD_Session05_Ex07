# Quy ước màn Lịch theo phòng

1. Thêm nút điều hướng "Lịch theo phòng" trên thanh `.app-nav` và hiển thị màn `RoomSchedule`.
2. Cho phép chọn một phòng từ danh sách phòng thật (`GET /api/rooms`).
3. Lấy lịch từ `GET /api/bookings` (chỉ gồm lịch chưa hủy), lọc theo `roomId` đang chọn, xếp tăng dần theo `date` rồi `startTime`.
4. Hiển thị danh sách lịch bằng thẻ `.booking-card` trong `.booking-list`, ghi rõ người đặt (`owner`), nội dung (`title`), ngày dạng `"Thứ Hai, 14/12"` và giờ dạng `"09:00–10:00"`.
5. Nếu phòng đang chọn chưa có lịch nào thì hiện khung `.empty-state` với lời nhắn rõ ràng.
6. Màn này chỉ để xem: không có nút sửa, không có nút hủy.
7. Dùng màu chính `#b3121b` và nút bo góc `8px` đồng bộ với các màn hiện có.
