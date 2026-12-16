# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã sửa sau phản biện
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự.

1. Xếp theo hạn, hạn sớm trước; việc không có hạn (`due_date` null) xếp sau cùng:
   `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, `#1`, `#2`, `#5`, `#3`, `#6`, `#4`

2. Xếp theo hạn, hạn muộn trước; việc không có hạn xếp sau cùng:
   `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, `#6`, `#3`, `#5`, `#2`, `#1`, `#4`

3. Xếp theo tên theo thứ tự Unicode (không dùng locale): Chuẩn bị (#2), Duyệt (#1), Gửi (#3), Sửa (#5), Viết (#6), Đặt (#4):
   `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, `#2`, `#1`, `#3`, `#5`, `#6`, `#4`

4. Không gửi `sort`: giữ nguyên thứ tự mặc định:
   `node scripts/try-request.js GET /tasks` → HTTP 200, `#1`, `#2`, `#3`, `#4`, `#5`, `#6`

5. Giá trị `sort` không hợp lệ → 400 `INVALID_QUERY` (lời Hà: "gửi sort sai thì báo lỗi như done=maybe"):
   `node scripts/try-request.js GET "/tasks?sort=xyz"` → HTTP 400, `INVALID_QUERY`

6. Tham số `sort` rỗng (tham số rỗng, không có giá trị) → 400 `INVALID_QUERY`:
   `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, `INVALID_QUERY`

7. Tên tham số lạ không hỗ trợ (`sortby` thay vì `sort`) → 400 `INVALID_QUERY`:
   `node scripts/try-request.js GET "/tasks?sortby=due_date"` → HTTP 400, `INVALID_QUERY`

8. Giá trị `sort` viết hoa (chữ hoa, chữ thường — `DUE_DATE` ≠ `due_date`) → 400 `INVALID_QUERY`:
   `node scripts/try-request.js GET "/tasks?sort=DUE_DATE"` → HTTP 400, `INVALID_QUERY`

9. Kết hợp `sort` và `done=false`: lọc việc chưa xong rồi xếp theo hạn:
   `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, `#2`, `#5`, `#3`, `#6`, `#4`

10. Kết hợp `sort` và `done=true`: lọc việc đã xong rồi xếp theo tên; nếu không có việc nào khớp bộ lọc thì trả mảng rỗng `[]`:
    `node scripts/try-request.js GET "/tasks?done=true&sort=title"` → HTTP 200, `#1`

11. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận ba giá trị: `due_date`, `-due_date`, `title` (dấu trừ là xếp ngược, lời Hà).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).
- Việc không có `due_date` (null) xếp sau cùng khi dùng `sort=due_date` hoặc `sort=-due_date`.
- Xếp theo tên dùng so sánh chuỗi Unicode (`<`), không dùng `localeCompare('vi')`.
- `sort` rỗng, viết hoa, hoặc giá trị không hợp lệ: trả lỗi `INVALID_QUERY` (nhất quán với cách xử lý `done` hiện có).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
