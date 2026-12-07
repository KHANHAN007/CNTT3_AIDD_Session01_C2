# Bản nộp N3

Thư mục `todo-n3/` hiển thị trực tiếp mã nguồn và ba tệp test trên GitHub. Tệp `data/tasks.json` không nằm trong phần mã Git theo dõi.

Tệp `n3_submission.zip` là bản đầy đủ để kiểm tra lịch sử Git: nó chứa thư mục bài C2 (gồm `todo-n3/.git` và `data/tasks.json` nằm ngoài Git của repo bài tập) cùng thư mục `cong_cu` bên cạnh. Sau khi giải nén, mở terminal trong `CNTT3_AIDD_Session01_C2` và chạy `node kiem_tra.js`; kết quả đã xác minh là 10/10 mục đạt. Trong `todo-n3`, `git show --stat HEAD` chỉ có `src/filters.js` và `src/tasks.js`, còn `git status --short --ignored` chỉ hiện `!! data/`.
