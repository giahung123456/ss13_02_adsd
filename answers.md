# S13 Bài 02 - Một yêu cầu hỏng làm cả web tắt

## 1. Bảng kết quả kiểm thử trước khi sửa (Mục 4.1)

Khởi chạy `npm run server` và gửi các yêu cầu sai dạng (`{bad`), để trống (`""`), `null`, và thiếu trường (`{}`) vào các đường API đặt lịch, hủy lịch (và kiểm tra thêm đường đổi giờ). Sau mỗi yêu cầu, kiểm tra `GET /api/health` để xác nhận máy chủ còn chạy hay đã tắt.

| STT | Đường gọi | Loại dữ liệu | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Đặt lịch (`POST /api/bookings`) | Sai dạng | `{bad` | Không trả lời (`ECONNRESET`) | Không |
| 2 | Đặt lịch (`POST /api/bookings`) | Để trống | *(trống)* | Không trả lời (`ECONNRESET`) | Không |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | `null` | Không trả lời (`ECONNRESET`) | Không |
| 4 | Đặt lịch (`POST /api/bookings`) | Thiếu trường | `{}` | `400 {"error":"Thông tin chưa hợp lệ"}` | Có |
| 5 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | Sai dạng | `{bad` | Không trả lời (`ECONNRESET`) | Không |
| 6 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | Để trống | *(trống)* | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Có |
| 7 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `null` | `null` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[]}` | Có |
| 8 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | Thiếu trường | `{}` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[]}` | Có |
| 9 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | Sai dạng | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |

### Dòng lỗi ghi nhận từ máy chủ trước khi sửa

- Khi gửi `{bad` vào `POST /api/bookings` hoặc `PATCH /api/bookings/1/cancel`:
  `SyntaxError: Expected property name or '}' in JSON at position 1`
- Khi gửi body để trống (`""`) vào `POST /api/bookings`:
  `SyntaxError: Unexpected end of JSON input`
- Khi gửi `null` vào `POST /api/bookings`:
  `TypeError: Cannot destructure property 'roomId' of 'body' as it is null.` (tại `server/index.js:112`)

### Nguyên nhân

1. `POST /api/bookings` và `PATCH/POST /api/bookings/:id/cancel` gọi `JSON.parse(raw)` trực tiếp không bọc `try/catch`, và không kiểm tra kết quả phân tích có phải là đối tượng JSON hợp lệ (không phải `null`, mảng hay kiểu nguyên thủy).
2. Hàm xử lý request bất đồng bộ trong `createServer(async (request, response) => ...)` không có `try/catch` bao ngoài, nên mọi ngoại lệ chưa bắt (`SyntaxError`, `TypeError`) trở thành unhandled rejection làm tiến trình Node.js tắt hẳn.
3. Riêng `PATCH /api/bookings/:id/cancel` khi nhận `null` không sập nhưng bỏ qua lỗi và trả `200` thay vì `400`.

---

## 2. Quy trình sửa có test (Mục 4.2)

1. **Viết test trượt trước:** Bổ sung 3 ca kiểm thử trong `tests/safety.api.test.js` kiểm tra dữ liệu sai dạng (`{bad`), để trống (`""`), `null`, sai kiểu (`[]`, `"text"`, `123`), thiếu trường (`{}`) và `scope` không hợp lệ trên cả 3 đường API (`POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule`), đồng thời gọi `GET /api/health` sau mỗi yêu cầu để đảm bảo máy chủ vẫn sống.
   - Chạy `npm test` trước khi sửa: **26 pass, 3 fail** (lỗi `fetch failed` do máy chủ sập; xem `evidence/02-failing-tests-before-fix.txt`).
2. **Sửa toàn bộ các đường cùng kiểu lỗi trong `server/index.js`:**
   - Thêm hàm dùng chung `readJsonBody(request, {allowEmpty})` đọc và phân tích JSON trong `try/catch`, kiểm tra kiểu đối tượng JSON hợp lệ (loại `null`, mảng, kiểu nguyên thủy) và trả lời báo lỗi tiếng Việt rõ ràng.
   - Áp dụng `readJsonBody` cho cả `POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel` (cho phép body rỗng mặc định `scope = 'single'`, từ chối `null`/sai kiểu/`scope` lạ bằng `400`), và `PATCH /api/bookings/:id/reschedule`.
   - Chuẩn hóa dùng `room.id` (số nguyên đã xác thực từ CSDL) khi truy vấn/chèn để tránh lỗi bind SQLite.
   - Bọc `try/catch` toàn bộ handler trong `createServer` để dù nhận bất kỳ yêu cầu nào máy chủ cũng không tắt.
3. Chạy lại `npm test`: **29 pass, 0 fail** (xem `evidence/03-after-fix-verify.txt`).

---

## 3. Bảng kết quả kiểm thử lại sau khi sửa (Mục 4.3)

Gửi lại đúng 9 yêu cầu như bảng mục 4.1 liên tiếp vào **cùng một máy chủ đang chạy** (không khởi động lại), kiểm tra `GET /api/health` sau mỗi lần gọi:

| STT | Đường gọi | Loại dữ liệu | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Đặt lịch (`POST /api/bookings`) | Sai dạng | `{bad` | `400 {"error":"Dữ liệu JSON không hợp lệ"}` | Có (`health=200`) |
| 2 | Đặt lịch (`POST /api/bookings`) | Để trống | *(trống)* | `400 {"error":"Dữ liệu gửi lên không được để trống"}` | Có (`health=200`) |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | `null` | `400 {"error":"Dữ liệu gửi lên phải là đối tượng JSON hợp lệ"}` | Có (`health=200`) |
| 4 | Đặt lịch (`POST /api/bookings`) | Thiếu trường | `{}` | `400 {"error":"Thông tin chưa hợp lệ"}` | Có (`health=200`) |
| 5 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | Sai dạng | `{bad` | `400 {"error":"Dữ liệu JSON không hợp lệ"}` | Có (`health=200`) |
| 6 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | Để trống | *(trống)* | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Có (`health=200`) |
| 7 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `null` | `null` | `400 {"error":"Dữ liệu gửi lên phải là đối tượng JSON hợp lệ"}` | Có (`health=200`) |
| 8 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | Thiếu trường | `{}` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[]}` | Có (`health=200`) |
| 9 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | Sai dạng | `{bad` | `400 {"error":"Dữ liệu JSON không hợp lệ"}` | Có (`health=200`) |

> Ghi chú: Với đường hủy lịch (`PATCH /api/bookings/:id/cancel`), body để trống hoặc `{}` là hợp lệ (mặc định `scope = "single"` để tương thích client chỉ gọi hủy đơn), còn mọi dữ liệu sai dạng (`{bad`), `null`, sai kiểu (`[]`, chuỗi, số) hoặc `scope` không hợp lệ đều trả `400` kèm lời báo tiếng Việt và máy chủ luôn hoạt động bình thường.
