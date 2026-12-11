# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Nguyễn Thế Kiên
- Lớp: CNTT3
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (đặt chạy lệnh terminal và thay đổi tệp ở mức hỏi trước — xin duyệt từng lệnh, không dùng Auto hay Turbo)
- Ngày làm: 11/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: tạo dữ liệu mẫu và bản lưu | `node todo.js add "Đặt phòng họp"` ; `node todo.js add "Gửi lịch demo"` ; `node todo.js done 1` ; `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` (trước khi có `undone` là 5/8) |
| Xem trạng thái tệp | `git status --short` | `M todo.js` (chỉ sửa duy nhất `todo.js`) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 16 ++++++++++++++--` (`1 file changed, 14 insertions(+), 2 deletions(-)`) |
| Tự chạy thật: mở lại việc đã xong | `node todo.js undone 1` | `Đã mở lại #1: Đặt phòng họp` |
| Tự chạy thật: kiểm tra danh sách | `node todo.js list` | `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Tự chạy thật: lỗi việc chưa xong | `node todo.js undone 2` | `Việc #2 chưa xong.` (stderr, mã thoát 1) |
| Tự chạy thật: lỗi số không tồn tại | `node todo.js undone 99` | `Không có việc #99.` (stderr, mã thoát 1) |
| Tự chạy thật: lỗi không phải số | `node todo.js undone abc` | `Số việc không hợp lệ: "abc".` (stderr, mã thoát 1) |
| Sau khi agent xong: đưa về trạng thái bước 3 và xuất bản sau | `node todo.js done 1` ; `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp` ; `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh bản lưu và bản sau | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` sau khi agent hoàn thành chỉnh sửa `todo.js`. | Đạt `8/8 tình huống đạt.`: lệnh cũ `add`/`list`/`done` vẫn đúng; `undone` mở lại việc đã xong và in đúng `Đã mở lại #1: Đặt phòng họp`; `list` hiện lại `[ ]`; không làm thay đổi việc khác; cả 4 tình huống lỗi (`99`, `abc`, thiếu số, việc chưa xong `#2`) đều in đúng 1 dòng lý do ra stderr, mã thoát 1 và giữ nguyên `todos.json`. |
| Diff (tệp nào bị đổi) | Chạy `git status --short`, `git diff --stat` và đọc từng dòng trong `git diff`. | Chỉ duy nhất `todo.js` bị thay đổi (`1 file changed, 14 insertions(+), 2 deletions(-)`). Không sửa tệp nào ngoài `todo.js` (`HOP_DONG.md`, `kiem_tra.js`, `YEU_CAU.md` giữ nguyên), không thêm tệp lạ, không cài gói npm, không để lại dòng log debug và không đổi chữ hay logic của 3 lệnh cũ `add`, `list`, `done`. |
| Tự chạy app | Tạo dữ liệu mẫu ở bước 3 (`../ban_luu.txt`), chạy trực tiếp `undone 1`, `list`, chạy các trường hợp lỗi (`undone 2`, `undone 99`, `undone abc`), sau đó chạy `done 1` để đưa dữ liệu về trạng thái bước 3, xuất `../ban_sau.txt` và so với `../ban_luu.txt` bằng `git diff --no-index`. | `undone 1` in đúng `Đã mở lại #1: Đặt phòng họp` và `list` đổi `#1` thành `[ ]` trong khi giữ `#2 [ ]`; các ca lỗi đều in đúng 1 dòng lỗi ra stderr với mã thoát 1 (`Việc #2 chưa xong.`, `Không có việc #99.`, `Số việc không hợp lệ: "abc".`); `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không in gì (hai bản khớp hoàn toàn). |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone(args)` mới trong `todo.js` (kiểm tra `/^\d+$/`, kiểm tra `!task` và `task.done === false`, đổi `task.done = false`, lưu bằng `save(data)`, in `Đã mở lại #${task.id}: ${task.title}`) | Giữ | Bám sát mẫu hàm `done`, đúng hợp đồng `HOP_DONG.md` và `YEU_CAU.md`, vượt qua đủ 8/8 tình huống trong `kiem_tra.js` và chạy thực tế chính xác. |
| Đăng ký `undone` vào bảng `commands` và bổ sung `\| undone <số>` vào thông báo cách dùng ở dòng `fail(...)` | Giữ | Cần thiết để lệnh `undone` chạy được từ dòng lệnh và dòng hướng dẫn sử dụng phản ánh đúng 4 lệnh hiện có. |
| Phạm vi thay đổi trong diff (chỉ đụng `todo.js`, không thêm tệp lạ, không đổi lệnh cũ, không có chỗ hỏng) | Giữ | Đáp ứng đúng ràng buộc "Chỉ sửa `todo.js`", không có dòng debug thừa; `ban_luu.txt` và `ban_sau.txt` khớp hoàn toàn. |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa duy nhất `todo.js`)
