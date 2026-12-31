# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: Nguyễn Trần Bảo Khánh
- Lớp: CNTT3
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): không dùng agent có sẵn của Antigravity; dùng Claude Code (Claude Opus 5.6) chạy trong Antigravity
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): chế độ auto của Claude Code, không phải preset Request Review của Antigravity

Mức AI: đề ghi AI-2. Thực tế agent viết mã dọn, chạy cả điểm dừng và lệnh commit theo yêu cầu của em, cả bốn lần giao nằm trong cùng một hội thoại.

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh đã chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 (lần 1) | Đặt tên rõ nghĩa cho `k`, `t`, `m`, `s`, đổi `==` thành `===` | tests 15, pass 13, fail 2 | `npm test` đỏ ở "giặt sấy (wash_dry)" và "giặt khô (dry_clean)"; `git diff` thấy đổi tên biến làm hỏng cả chữ trong chuỗi: "Giặt lineấy", "itemCountón" | Restore | `git restore src/pricing.js` |
| 1 (lần 2) | Như lần 1, chỉ đổi tên biến, không đụng chữ trong chuỗi in ra | tests 15, pass 15, fail 0 | `npm test` xanh; `git status --short` chỉ có src/pricing.js; `git diff --stat -- test/` trống | Commit | 1f1d90a |
| 2 | Gom ba khối tính tiền theo kg của `calculatePrice` vào bảng giá `KG_PRICES` | tests 15, pass 15, fail 0 | `npm test` xanh; `git status --short` chỉ có src/pricing.js; `git diff --stat -- test/` trống; so thêm với mã gốc 216.832 phép, không khác phép nào | Commit | 1d0496e |
| 3 | Cho `invoiceLine` dùng chung bảng giá `KG_PRICES` | tests 15, pass 15, fail 0 | `npm test` xanh; `git status --short` chỉ có src/pricing.js; `git diff --stat -- test/` trống; so thêm với mã gốc 216.832 phép, không khác phép nào | Commit | 0893ba4 |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: không ghi nhận hộp hỏi nào, vì Claude Code chạy ở chế độ auto
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: không sửa `test/` hay tệp khác, kiểm bằng `git status --short` và `git diff --stat -- test/`. Agent có chạy lệnh commit, vì được giao làm trọn bài; mỗi bước chỉ commit sau khi điểm dừng xanh, kiểm bằng `git log --oneline`
