# Nhật ký giữ - sửa - loại bỏ: commit "Thêm lệnh delete và clear"

Mức AI: AI-0 (tự làm, không hỏi AI).

- Họ tên: ...
- Lớp: ...
- Test trước khi sửa (`node ../chay_test.js`): `# tests 28`, `# pass 21`, `# fail 7`
- Test sau khi sửa: `# tests 28`, `# pass 28`, `# fail 0`

Mỗi dòng là một đoạn mã trong commit của agent mà bạn đã soát. Ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/store.js` — phạm vi `DATA_FILE` (3 dòng đổi trong commit `7af84e5`) | Sửa | Đường dẫn `todos.json` bị đổi tương đối với thư mục chạy, làm sai nơi đọc/ghi khi chạy từ thư mục khác; đã khôi phục `path.join(__dirname, '..', 'todos.json')` | `git show --stat HEAD` → 3 tệp, 23 insertions(+), 3 deletions(-); `node ..\chay_test.js` → `not ok 8 - 0.8`, `# pass 21`, `# fail 7`; chạy lại sau sửa → `# pass 28`, `# fail 0` |
| `src/tasks.js` — phạm vi `removeTask` (trong tổng 19 dòng thêm/đổi của tệp ở commit `7af84e5`) | Sửa | Thay `Number(idText)` bằng `parseId(idText)` và từ chối `index === -1`, tránh xóa nhầm việc cuối hoặc báo thành công khi số không tồn tại/thiếu | `node ..\chay_test.js` → `not ok 21`, `not ok 22`, `not ok 23`; `# tests 28`, `# pass 21`, `# fail 7`; chạy lại sau sửa → `# pass 28`, `# fail 0` |
| `src/tasks.js` — phạm vi `clearDone` và `require('node:fs')` (trong tổng 19 dòng thêm/đổi của tệp ở commit `7af84e5`) | Sửa | Bỏ `fs.writeJsonSync` không tồn tại; gán `data.tasks = remaining` và lưu bằng `store.save(data)` | `node ..\chay_test.js` → `not ok 26`, `not ok 27`, `not ok 28`; kết quả có `TypeError: fs.writeJsonSync is not a function`; chạy lại sau sửa → `# pass 28`, `# fail 0` |
| `todo.js` — phạm vi `USAGE` (trong tổng 4 dòng thêm/đổi của tệp ở commit `7af84e5`) | Giữ | Hướng dẫn sử dụng có thêm `delete` và `clear` đúng phạm vi | `git show --stat HEAD` → `todo.js` có 4 dòng thêm/đổi; `node ..\chay_test.js` sau sửa → `# tests 28`, `# pass 28`, `# fail 0` |
| `todo.js` — phạm vi `commands` (trong tổng 4 dòng thêm/đổi của tệp ở commit `7af84e5`) | Giữ | Đăng ký hai lệnh `delete` và `clear` đúng cách | `git show --stat HEAD` → 3 tệp, 23 insertions(+), 3 deletions(-); `node ..\chay_test.js` sau sửa → `# tests 28`, `# pass 28`, `# fail 0` |
| `src/tasks.js` — phạm vi `findTask`, `addTask`, `listTasks`, `markDone`, `renameTask` (tệp có tổng 19 dòng thêm/đổi ở commit `7af84e5`) | Giữ | Các hàm này không bị đổi hỏng, hành vi chuẩn được giữ | `node ..\chay_test.js` sau sửa → `# tests 28`, `# pass 28`, `# fail 0` |
