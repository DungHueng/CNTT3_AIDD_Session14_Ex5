# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Hoàng Trung Dũng
- Lớp: CNTT3
- Mốc main khi review (`git rev-parse --short main`): `94f57b1`
- PR 1, nhánh `pr-1-find-customer`, mã commit: `9d9d8c3`
- PR 2, nhánh `pr-2-notify-return`, mã commit: `69eb24d`

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối trực tiếp chuỗi `q` và `phone` vào câu SQL thay vì dùng tham số `?` | Gây lỗ hổng SQL Injection, cho phép đọc toàn bộ bảng `customers` hoặc thao túng truy vấn | Dùng tham số `?` của `node:sqlite`: `db.prepare('SELECT id, name, phone, member FROM customers WHERE name LIKE ? OR phone LIKE ? ORDER BY id').all('%' + q + '%', '%' + phone + '%')` | `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trả về `200` kèm toàn bộ 8 khách hàng (id 1 đến 8) |
| 1 | Xử lý lỗi | Important | `src/routes/customers.js:27-29` | Bắt `catch (e)` rồi trả `sendJson(res, 200, [])`, vi phạm `AGENTS.md` | Nuốt lỗi truy vấn SQL, che giấu sự cố và trả sai HTTP 200 thay vì để `src/server.js` ghi log và trả 500 | Bỏ khối `try/catch` trả mảng rỗng để lỗi không lường trước được `src/server.js` xử lý và trả 500 | `node scripts/try-api.js GET "/customers?q='"` gây lỗi cú pháp SQLite nhưng API trả `200` và `[]` không có log lỗi |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13-15` | Tự viết `normalizePhoneNumber` chỉ bỏ `[\s.-]`, bỏ qua `normalizePhone()` ở `src/utils/phone.js` và không xử lý đầu `+84` | Trùng lặp tiện ích sẵn có (vi phạm `AGENTS.md`) và không tìm được khách khi nhập số quốc tế `+84` | Xóa `normalizePhoneNumber`, dùng `normalizePhone()` từ `../utils/phone` (hoặc kết hợp chuẩn hóa đầu `+84` cho tìm kiếm một phần) | `node scripts/try-api.js GET "/customers?q=%2B84 900 000 101"` trả về `200 []` thay vì khách hàng `0900000101` |
| 2 | Quy ước | Critical | `src/routes/orders.js:63` | Thay `now()` bằng `new Date().toISOString()`, vi phạm `AGENTS.md` cấm dùng `new Date()` trong `src/routes` | Bỏ qua `LAUNDRY_API_NOW`, lưu `returned_at` theo UTC ISO lệch múi giờ, sai định dạng `YYYY-MM-DD HH:MM:SS` và làm giờ trong SMS sai (`12:36` thay vì `19:40`) | Khôi phục `const returnedAt = now();` như trên `main` và lấy giờ SMS từ `returnedAt.slice(11, 16)` | `$env:LAUNDRY_API_NOW="2026-12-21 19:40:00"; node scripts/try-api.js POST /orders/5/return`: `main` trả `"returned_at": "2026-12-21 19:40:00"` (không `[sms]`), còn PR 2 trả `"2026-12-31T05:36:12.463Z"` và `[sms]` ghi `"lúc 12:36"` |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';` trong mã nguồn | Lộ khóa bí mật vào mã nguồn và lịch sử Git, vi phạm `AGENTS.md` | Đọc khóa từ biến môi trường `process.env.SMS_API_KEY` theo mẫu `.env.example` | `git show pr-2-notify-return:src/notify.js` dòng 5 có `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';` |
| 2 | Bảo mật | Critical | `src/notify.js:10` | In toàn bộ `packet` gồm cả `key: SMS_API_KEY` ra `console.log` | Làm lộ khóa API ra log hệ thống, vi phạm `AGENTS.md` ("không in khóa ra log") | Không đưa trường `key` vào chuỗi log (chỉ log `to` và `content`) | `$env:LAUNDRY_API_NOW="2026-12-21 19:40:00"; node scripts/try-api.js POST /orders/5/return` trên PR 2 in `[sms] gửi {"to":"0900000105",...,"key":"DEMO_NOT_A_REAL_KEY"}` |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Để khối `catch (e) {}` rỗng trong `notifyReturned`, vi phạm `AGENTS.md` | Nuốt im lặng mọi lỗi khi tạo hoặc gửi SMS, không có log để theo dõi | Ghi log lỗi trong `catch (e)` bằng `console.error` mà không làm hỏng việc trả đồ | `node -e "const { notifyReturned } = require('./src/notify'); console.log('ret:', notifyReturned(null, { id: 5, amount: 53000, returned_at: '2026-12-21 19:40:00' }));"` trên PR 2 in `ret: undefined` và không có log lỗi |

## Điểm làm tốt

- PR 1: Đăng ký đúng route `GET /customers` trong `src/server.js:12`, đặt tên hàm `handleFindCustomer` đúng quy ước, kiểm tra thiếu `q` trả `400 MISSING_QUERY`, định dạng JSON snake_case, và bổ sung 3 test trong `test/find-customer.test.js` (`npm test` qua 12/12).
- PR 2: Tách riêng module `src/notify.js`, tái sử dụng `vnd()` từ `src/utils/money.js` để định dạng tổng tiền (`53.000đ`), nội dung tin nhắn đủ số đơn, giờ trả và tổng tiền, giữ nguyên HTTP 200 khi trả đồ và bổ sung test trong `test/notify.test.js` (`npm test` qua 10/10).

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): PR 1 có lỗ hổng SQL Injection nghiêm trọng ở `src/routes/customers.js:24`, nuốt lỗi SQL thành `200 []` và không hỗ trợ số `+84`. PR 2 phá vỡ hành vi `returned_at` và `LAUNDRY_API_NOW` so với `main`, ghi cứng và in khóa SMS ra log, đồng thời để `catch` rỗng.
