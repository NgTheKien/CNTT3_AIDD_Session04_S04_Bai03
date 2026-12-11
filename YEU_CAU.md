# Yêu cầu cho lệnh `undone`

Họ tên: Nguyễn Thế Kiên
Lớp: CNTT3

## Mục tiêu: Thêm lệnh `undone <số>` vào app Todo, mở lại việc đã xong thành chưa xong và in ra xác nhận.

## Bối cảnh: App Todo dòng lệnh chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục dạng JSON `{ nextId, tasks: [{ id, title, done }] }`. Mỗi việc khi list in `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

## Ràng buộc: Chỉ sửa `todo.js`. Không cài thêm gói npm, không đổi cấu trúc và cách lưu của `todos.json`. Số id giữ nguyên, trạng thái `done` chuyển từ `true` sang `false`. Nếu việc đang chưa xong hoặc số không hợp lệ/không tồn tại/thiếu số, in đúng một dòng thông báo lỗi ra stderr, thoát với mã 1 và không thay đổi dữ liệu. Ba lệnh cũ `add`, `list`, `done` hoạt động y như trước.

## Tiêu chí hoàn thành:
- Mở lại việc đã xong: `node todo.js undone 1` in ra `Đã mở lại #1: Đặt phòng họp`, và khi chạy `node todo.js list` hiện `[ ]`.
- Việc khác không bị đổi: lệnh `undone` chỉ đổi trạng thái của việc được chỉ định.
- Lỗi số không phải số hoặc thiếu số: `node todo.js undone abc` và `node todo.js undone` in một dòng lỗi ra stderr, thoát mã 1, dữ liệu không đổi.
- Lỗi số không tồn tại: `node todo.js undone 99` in một dòng lỗi ra stderr, thoát mã 1, dữ liệu không đổi.
- Lỗi việc chưa xong: `node todo.js undone 2` (với việc #2 chưa xong) in một dòng lỗi ra stderr, thoát mã 1, dữ liệu không đổi.
- Ba lệnh cũ không bị ảnh hưởng: `node todo.js add "Việc mới"`, `node todo.js list`, `node todo.js done 1` chạy đúng kết quả như trước.
