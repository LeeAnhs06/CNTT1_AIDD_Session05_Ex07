# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Soạn `AGENTS.md` (tối đa 15 dòng, mỗi dòng kiểm được) cho màn "Lịch theo phòng", sau đó dựng màn `RoomSchedule.jsx` và gắn vào `main.jsx` theo đúng `AGENTS.md`: chỉ hiện lịch chưa hủy xếp theo ngày rồi giờ, có lời nhắn khi phòng trống, định dạng ngày giờ/thẻ giống các màn đã có, chỉ để xem (không sửa, không hủy). | Agent đã tạo `AGENTS.md` (9 dòng), tạo `src/RoomSchedule.jsx`, cập nhật `src/main.jsx` và chạy `npm run build` thành công. | Mở `http://localhost:5190/` qua browser subagent, kiểm tra "Lịch theo phòng" với cả 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`) và bấm kiểm tra lại cả 3 màn cũ ("Phòng họp", "Đặt phòng", "Lịch của tôi"). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch. Cả 7 dòng quy ước trong `AGENTS.md` đều đạt và 3 màn cũ vẫn hoạt động bình thường.
- Phát hiện bằng cách nào: Bấm kiểm tra trực tiếp từng phòng trên màn "Lịch theo phòng" và thao tác đặt/hủy thử trên 3 màn cũ.
- Đã xử lý và kiểm lại ra sao: Lưu ảnh minh chứng tại `evidence/room-schedule.png` và đối chiếu từng dòng quy ước trong bảng báo cáo.
