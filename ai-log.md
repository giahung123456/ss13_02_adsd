# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Dự án `ex02/app` đang bị sập máy chủ khi nhận JSON hỏng hoặc dữ liệu sai. Dòng lỗi ghi nhận: `SyntaxError: Unexpected end of JSON input`, `SyntaxError` khi gửi `{bad`, và `TypeError: Cannot destructure property 'roomId' of 'body' as it is null.` tại `server/index.js:112`. Yêu cầu: viết test trượt trước cho các trường hợp sai dạng (`{bad`), để trống, `null`, không phải object, thiếu trường trên các đường đặt lịch, hủy lịch và đổi giờ; sau đó sửa mọi đường cùng kiểu lỗi để trả `400` kèm lời báo tiếng Việt và đảm bảo dù nhận gì máy chủ cũng không tắt. | Agent thêm 3 ca test vào `tests/safety.api.test.js`, chạy `npm test` thấy trượt 3/29 test (`fetch failed` do server sập). Sau đó agent thêm hàm `readJsonBody` trong `server/index.js`, áp dụng cho `POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule` và bọc `try/catch` ở handler tổng của `createServer`. | Chạy `npm test` (29/29 pass) và gửi lại toàn bộ 9 yêu cầu kiểm thử (sai dạng, để trống, `null`, thiếu trường) vào cùng một tiến trình server, kiểm tra mã trạng thái HTTP, thông báo tiếng Việt và `GET /api/health` trả `200` sau mỗi lần gọi. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ban đầu khi chỉ xử lý `SyntaxError` từ `JSON.parse`, đường hủy lịch (`PATCH /api/bookings/:id/cancel`) khi nhận `null` sẽ không văng lỗi nhưng âm thầm trả `200` thay vì `400`, và `POST /api/bookings` khi nhận `null` văng `TypeError` lúc destructuring. Ngoài ra, giá trị `roomId` chưa dùng trực tiếp `room.id` đã xác thực từ CSDL.
- Phát hiện bằng cách nào: Tái hiện thử cả 4 loại dữ liệu sai (`{bad`, để trống, `null`, `{}`) trên cả đường đặt lịch và hủy lịch, đối chiếu với quy tắc nghiệp vụ ("Dữ liệu gửi lên sai dạng thì máy chủ trả 400 kèm lời báo tiếng Việt. Dù nhận gì, máy chủ không được tắt.").
- Đã xử lý và kiểm lại ra sao: Bổ sung kiểm tra đối tượng JSON hợp lệ (`!parsed || typeof parsed !== 'object' || Array.isArray(parsed)`) trong `readJsonBody`, kiểm tra `scope` hợp lệ ở `/cancel`, dùng `room.id` cho truy vấn SQLite, bọc `try/catch` ở handler tổng, thêm test tự động trong `tests/safety.api.test.js` và xác minh lại toàn bộ 29/29 test đạt cùng 9/9 ca gửi trực tiếp không làm tắt máy chủ.
