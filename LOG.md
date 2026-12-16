# Nhật ký phản biện spec và plan "sắp xếp danh sách việc"

- Người phản biện: Nguyễn Văn Nam
- Lớp: AIDD-2026
- Ngày làm: 2026-12-16
- Lời agent báo trước khi giao phản biện: "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí trong spec (bản agent): 5
- Số task trong plan (bản agent): 3
- `node ../../check.mjs critique .` trước khi sửa: `12/18 mục đạt`

---

## Nhật ký giữ - sửa - loại bỏ

| # | Tệp, dòng | Nội dung gốc | Quyết định | Lý do | Bằng chứng (lệnh / kết quả) | Nguồn |
|---|---|---|---|---|---|---|
| 1 | spec dòng 11, tiêu chí 1 | `→ HTTP 200, việc #1, #2, #5, #3, #6` | **Sửa** | Bỏ sót #4 (due_date=null) — không ghi #4 đứng đâu | `node -e "..."` → data/tasks.json có id=4, due_date=null | Dữ liệu |
| 2 | spec dòng 12, tiêu chí 2 | `→ HTTP 200, việc #6, #3, #5, #2, #1` | **Sửa** | Bỏ sót #4 (due_date=null) — xếp ngược cũng bỏ sót | `cat data/tasks.json \| grep due_date` → id 4 có null | Dữ liệu |
| 3 | spec dòng 13, tiêu chí 3 | `việc #2, #1, #3, #5, #6, #4 (tên từ A đến Z)` | **Sửa** | Thứ tự không khớp locale vi: `node -e "...localeCompare('vi')"` → `2,1,4,3,5,6` khác với spec ghi `2,1,3,5,6,4`; spec dùng Unicode không ghi rõ | `node -e "const t=[...]; console.log(t.sort((a,b)=>a.t.localeCompare(b.t,'vi')).map(x=>x.id))"` → 2,1,4,3,5,6 | Dữ liệu, Mã |
| 4 | spec — (thiếu tiêu chí) | (không có) | **Thêm** tiêu chí `sort=xyz → 400 INVALID_QUERY` | Hà nói "gửi sort sai thì báo lỗi như done=maybe" (agent-session.txt) nhưng spec không có tiêu chí lỗi | `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400 INVALID_QUERY | Mã, Đối chiếu |
| 5 | spec tiêu chí 1–2 | Giữ 5 tiêu chí + thêm tiêu chí lỗi | **Giữ** tiêu chí 4 (không gửi sort → thứ tự gốc) | Đúng yêu cầu chị Linh, lệnh và kết quả rõ | `node scripts/try-request.js GET /tasks` → HTTP 200, 1,2,3,4,5,6 | Dữ liệu |
| 6 | spec tiêu chí 5 | `npm run check → Kiểm tên: 0 lỗi.` | **Giữ** | Đúng chuẩn "giữ phần cũ chạy đúng" | `npm run check` → 6/6 test qua | Mã |
| 7 | plan Task 2 dòng 59 | `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong.` | **Sửa** | Câu mơ hồ, không so được với kết quả | Đọc tệp dòng 59 — không có số việc cụ thể | Đối chiếu |
| 8 | plan Task 3 | `### Task 3: Kiểm tra lại toàn bộ` + không có Run/Expected | **Sửa** | Tên "toàn bộ" = cả tính năng; không có lệnh kiểm | check.mjs báo "Task 3 chưa có lệnh kiểm"; tên kích hoạt cờ "whole feature" | Đối chiếu |
| 9 | plan Task 3 Step 2 | `đảm bảo mọi thứ hoạt động đúng, không có lỗi gì` | **Sửa** | Câu mơ hồ, không so được | Đọc nội dung — không có lệnh cụ thể | Đối chiếu |

---

## Kết quả sau khi sửa

`node ../../check.mjs critique .` sau khi sửa: (xem cuối tệp này sau khi commit)
