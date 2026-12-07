# Bài 02 — N3: Giữ phần đúng phạm vi

Sau khi dựng repo bằng `node tao_repo.js`, tôi dùng `git status --short --ignored` và `git diff` để xem các thay đổi. Bảng dưới đây ghi quyết định cho từng tệp:

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong ba việc, đúng yêu cầu. | `git diff`; `git add src/filters.js src/tasks.js` |
| `src/filters.js` | Giữ | Bộ lọc phải đọc `dueDate` để khớp tên trường mới. | `git diff`; `git add src/filters.js src/tasks.js` |
| `src/app.js` | Bỏ thay đổi | Dòng in phiên bản 1.0.1 không thuộc việc đổi tên trường. | `git diff`; `git restore -- package.json src/app.js` |
| `package.json` | Bỏ thay đổi | Thêm phiên bản 1.0.1 không thuộc việc đổi tên trường. | `git diff`; `git restore -- package.json src/app.js` |
| `src/tasks.backup.js` | Bỏ tệp | Tệp sao lưu do agent tạo thêm, không cần trong kết quả cuối. | `git status --short --ignored`; `rm src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên ngoài Git | Đây là dữ liệu thật, được `.gitignore` bỏ qua và không được sửa hay xóa. | `git check-ignore data/tasks.json`; `shasum -a 256 data/tasks.json`; `git status --short --ignored` |

Sau khi chọn hai tệp cần giữ, tôi kiểm tra phần đã thêm bằng `git diff --cached --stat`, chạy `npm test` (4/4 đạt), rồi tạo một commit bằng `git commit -m 'Đổi tên trường ngày hạn thành dueDate'`.
