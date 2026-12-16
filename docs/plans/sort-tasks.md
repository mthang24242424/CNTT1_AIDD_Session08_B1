# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`) để app xếp danh sách việc.

**Architecture:** Thêm `src/utils/sort.js` chứa hàm so sánh theo hạn; `handleListTasks` đọc `sort` và xếp danh sách trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: (không có task trước)
- Produces: `compareByDue(a, b) -> number`: âm nếu việc `a` có hạn trước việc `b`; việc `due_date=null` xếp sau cùng.

- [ ] **Step 1: Viết `compareByDue(a, b)` trong `src/utils/sort.js`**

So hai chuỗi `due_date` dạng YYYY-MM-DD bằng `localeCompare`; nếu một bên null thì null xếp sau.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json').filter(x => x.due_date); console.log(t.sort(compareByDue).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 2: Thêm sắp xếp vào GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `src/utils/sort.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `compareByDue` từ Task 1.
- Produces: `GET /tasks?sort=...` như spec tiêu chí 1–5.

- [ ] **Step 1: Đọc `sort` trong `handleListTasks`**

Danh sách giá trị được phép: `due_date`, `-due_date`, `title`. Nếu `sort` có nhưng không thuộc danh sách: `sendError(res, 400, 'INVALID_QUERY', ...)`. Nếu không có `sort`: giữ nguyên thứ tự.

- [ ] **Step 2: Áp sắp xếp**

`sort=due_date`: dùng `compareByDue`, null xếp sau. `sort=-due_date`: đảo kết quả `compareByDue`, null sau. `sort=title`: so chuỗi Unicode (`a < b`).

- [ ] **Step 3: Thêm `sort` vào dòng `GET /tasks` của `docs/api.md`**

- [ ] **Step 4: Kiểm tiêu chí lỗi**

Run: `node scripts/try-request.js GET "/tasks?sort=xyz"`
Expected: HTTP 400, `{"error":{"code":"INVALID_QUERY","message":"..."}}`

- [ ] **Step 5: Kiểm sắp xếp theo hạn**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, thứ tự id: `1`, `2`, `5`, `3`, `6`, `4` (hạn sớm trước, null sau cùng)

- [ ] **Step 6: Dừng để Nam đọc diff** (không commit)

---

### Task 3: Kiểm các trường hợp còn lại trong spec

**Files:** không đổi tệp.

**Interfaces:**
- Consumes: Task 2 — `GET /tasks?sort=...` đã hoạt động.
- Produces: lệnh kiểm từng tiêu chí còn lại trong spec cho kết quả đúng.

- [ ] **Step 1: Kiểm xếp ngược theo hạn**

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, thứ tự id: `6`, `3`, `5`, `2`, `1`, `4` (hạn muộn trước, null sau cùng)

- [ ] **Step 2: Kiểm xếp theo tên**

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, thứ tự id: `2`, `1`, `3`, `5`, `6`, `4` (thứ tự Unicode)

- [ ] **Step 3: Kiểm không gửi sort**

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, thứ tự id: `1`, `2`, `3`, `4`, `5`, `6`

- [ ] **Step 4: Kiểm phần cũ không bị vỡ**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi. Test: 6/6 qua.`
