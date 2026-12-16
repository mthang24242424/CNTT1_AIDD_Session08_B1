# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Nguyễn Văn Nam
- Lớp: AIDD-2026
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): `Kết quả: 12/18 mục đạt.`
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): xem cuối buổi

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `node scripts/try-request.js GET /tasks` → HTTP 200, 6 việc hiện tại không có thứ tự |
| spec tiêu chí 1 — kết quả `#1,#2,#5,#3,#6` | Dữ liệu | Sửa | Bỏ sót việc #4 (due_date=null); spec không nói #4 đứng đâu | `node -e "const t=require('./data/tasks.json'); console.log(t.map(x=>x.id+':'+x.due_date))"` → id 4 có due_date null |
| spec tiêu chí 2 — kết quả `#6,#3,#5,#2,#1` | Dữ liệu | Sửa | Bỏ sót việc #4 (due_date=null) ở xếp ngược, cùng lý do tiêu chí 1 | `node -e "const t=require('./data/tasks.json'); console.log(t.filter(x=>!x.due_date).map(x=>x.id))"` → `[4]` |
| spec tiêu chí 3 — thứ tự tên `#2,#1,#3,#5,#6,#4` | Mã | Sửa | Thứ tự là Unicode, không phải locale vi; hai cách cho kết quả khác nhau — cần ghi rõ | `node -e "const t=[{id:1,t:'Duyệt giao diện màn hình đăng nhập'},{id:2,t:'Chuẩn bị dữ liệu demo'},{id:3,t:'Gửi báo cáo tuần'},{id:4,t:'Đặt phòng họp tầng 3'},{id:5,t:'Sửa lỗi đăng nhập trên Android'},{id:6,t:'Viết hướng dẫn cài đặt'}]; console.log(t.sort((a,b)=>a.t.localeCompare(b.t,'vi')).map(x=>x.id).join(','))"` → `2,1,4,3,5,6` (khác với `2,1,3,5,6,4` trong spec) |
| spec — thiếu tiêu chí sort=xyz → 400 | Yêu cầu | Sửa | Hà nói "gửi sort sai thì báo lỗi như done=maybe" (agent-session.txt) nhưng spec không có tiêu chí lỗi | `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400 INVALID_QUERY (hành vi tham chiếu đã có) |
| spec tiêu chí 4 (không gửi sort → thứ tự gốc) | Đối chiếu | Giữ | Đúng yêu cầu chị Linh, lệnh rõ, kết quả liệt kê đủ 6 việc | `node scripts/try-request.js GET /tasks` → HTTP 200, id 1,2,3,4,5,6 theo thứ tự gốc |
| spec tiêu chí 5 (npm run check) | Đối chiếu | Giữ | Đúng chuẩn "giữ phần cũ chạy đúng"; lệnh và kết quả rõ ràng | `npm run check` → `Kiểm tên: 0 lỗi. Test: 6/6 qua.` |
| plan Task 2 dòng Run/Expected — `chạy ổn là xong` | Đối chiếu | Sửa | Câu mơ hồ, không so được với kết quả cụ thể; không biết task 2 xếp đúng chưa | Đọc tệp dòng 59: `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong.` — không có id cụ thể |
| plan Task 3 (không có Run/Expected, tên "toàn bộ") | Mã | Sửa | check.mjs báo task 3 không có lệnh kiểm; tên kích hoạt cờ "kiểm cả tính năng"; step 2 dùng "đảm bảo..." | `node ../../check.mjs plan docs/plans/sort-tasks.md` → `Chưa đạt: Task 3` và `Chưa đạt: không task nào làm hoặc kiểm cả tính năng` |
