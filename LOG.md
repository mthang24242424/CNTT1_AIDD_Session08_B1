# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Nguyễn Mạnh Thắng
- Lớp: CNTT1
- Agent báo (chép một câu từ `agent-session.txt`): Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay.
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 4/12 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 12/12 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `sed -n 7p docs/specs/sort-tasks.md` → "Là người dùng app di động..." |
| spec tiêu chí 1 — sort=due_date bỏ sót việc #4 (null) | Dữ liệu | Sửa | `data/tasks.json` cho thấy việc #4 có `due_date: null`; spec gốc chỉ liệt kê `#1,#2,#5,#3,#6`, bỏ sót #4 phải xuất hiện cuối cùng | `node -e "const t=require('./data/tasks.json'); console.log(t.map(x=>x.id+':'+x.due_date).join(','))"` → `1:2026-12-08,2:2026-12-10,3:2026-12-14,4:null,5:2026-12-13,6:2026-12-18` |
| spec tiêu chí 2 — sort=-due_date bỏ sót việc #4 (null) | Dữ liệu | Sửa | Cùng lý do với tiêu chí 1; null phải xếp sau cùng dù đảo chiều | `node -e "const t=require('./data/tasks.json').filter(x=>x.due_date); console.log(t.sort((a,b)=>b.due_date.localeCompare(a.due_date)).map(x=>x.id).join(','))"` → `6,3,5,2,1` (thiếu 4) |
| spec tiêu chí 3 — ghi chú "chờ chị Linh duyệt cách so sánh tên" | Yêu cầu | Sửa | Spec đã duyệt không được để mở vấn đề chưa chốt; cần quyết định rõ trước khi lập plan | `grep -n "chờ chị Linh" docs/specs/sort-tasks.md` → dòng 17 còn ghi "chờ chị Linh duyệt cách so sánh tên" |
| spec thiếu tiêu chí sort=xyz → 400 INVALID_QUERY | Yêu cầu | Sửa | Hà nói rõ trong `agent-session.txt`: "Gửi sort sai thì báo lỗi như done=maybe"; spec gốc không có tiêu chí này | `grep -n "INVALID_QUERY" docs/specs/sort-tasks.md` → không có dòng nào (trước khi sửa) |
| spec thiếu tiêu chí kết hợp done + sort | Đối chiếu | Sửa | So spec với `docs/api.md`: GET /tasks đã hỗ trợ `done`; spec không kiểm trường hợp dùng cả hai tham số cùng lúc | `grep "done" docs/specs/sort-tasks.md` → không có tiêu chí nào kết hợp done và sort (trước khi sửa) |
| plan Task 2 Step 3 — Expected mơ hồ "chạy ổn là xong" | Mã | Sửa | `src/routes/tasks.js` cho thấy `handleListTasks` trả mảng; Expected phải ghi thứ tự id cụ thể thay vì "chạy ổn" | `grep -n "chạy ổn" docs/plans/sort-tasks.md` → Task 2 Step 3 ghi "chạy ổn là xong" |
| plan Task 3 "Kiểm tra lại toàn bộ" — không có lệnh Run cụ thể | Đối chiếu | Sửa | Tiêu đề ôm cả tính năng; không có dòng Run/Expected nào; không thể tự động kiểm được | `grep -n "Run:" docs/plans/sort-tasks.md` → chỉ có ở Task 1 và Task 2, Task 3 không có |
| plan Task 1 — Interfaces ghi đủ Consumes/Produces | Đối chiếu | Giữ | Task 1 không phụ thuộc task nào (đúng), và mô tả rõ hàm `compareByDue` đầu ra; thứ tự phụ thuộc hợp lệ | `head -30 docs/plans/sort-tasks.md` → Task 1 ghi "Consumes: (không có task trước)" |
| plan — không có bước git commit trong toàn bộ plan | Mã | Giữ | AGENTS.md quy định "agent không tự commit"; plan dùng "Dừng để Nam đọc diff" đúng quy ước | `grep -n "git commit" docs/plans/sort-tasks.md` → không có dòng nào |
