# Nhóm 10 (QLKTX) — DR10 & DR11: Phân tích Lỗi (Root Cause), Sửa lỗi & Kiểm thử Hồi quy

- **Commit gốc giao nộp (`main`):** `1b08d1700707767e35848165f3f2ba056267690c`
- **Commit chỉ có test (Before — FAIL):** `bdce0d7de2aee62933bc582e0c8974fa9e99b070` (`test(dr11): add failing reproduction and control tests for BUG-02, BUG-01, SEC-02`)
- **Commit sửa lỗi (After — PASS):** `a902af9d9b45e7909b57833102ade84e6801e814` trên nhánh [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) (*`fix(dr11): enforce building gender, invoice integrity, and JWT revocation on password reset`*)
- **Diff thuần sửa lỗi:** [`compare/bdce0d7...a902af9`](https://github.com/minhquan1608/ktx-management/compare/bdce0d7...a902af9) · Chi tiết xem thêm [before-after.md](./before-after.md)
- **Mức độ phức tạp:** **3 lỗi mức L3** (vượt xa yêu cầu tối thiểu `≥ 1 lỗi L3` của Developer Reviewer).

---

## 1. DR10 — Phân tích 3 lỗi kỹ thuật L3 & Root Cause trên `1b08d17`

### F-D1 (`BUG-02` — Mức L3): Không kiểm tra giới tính tòa nhà khi duyệt đơn, tạo hợp đồng và chuyển phòng
- **Vị trí lỗi:** `server/src/routes/applications.js:111-141`, `server/src/routes/contracts.js:138-150` và `255-266`.
- **Căn cứ xác định lỗi:** Commit `1b08d17`; `docs/05-erd.md` & `server/src/schema.sql:16,58` định nghĩa rõ `buildings.gender IN ('male', 'female', 'mixed')` và `students.gender IN ('male', 'female', 'other')`.
- **Root Cause:** Truy vấn kiểm tra giường chỉ `JOIN rooms` mà **không `JOIN buildings`**, và không có hàm kiểm tra sự tương thích giữa `students.gender` với `buildings.gender`.
- **Cách tái hiện:** Chạy `DR11-BUG-02` trong `server/test/dr11-review-fixes.test.js` trên `1b08d17` → `POST /api/applications/:id/approve` cho sinh viên nam vào giường tòa nữ `B` trả **`200`** (thay vì chặn `409`).
- **Phạm vi ảnh hưởng:** Tương tác liên thành phần `Building ↔ Room ↔ Bed ↔ Student ↔ Application ↔ Contract`, phá vỡ quy tắc phân khu nam/nữ của KTX.
- **Phản hồi của nhóm phát triển:** *(Đang chờ phản hồi sau khi gửi mẫu Pha 2).*

### F-D2 (`BUG-01` — Mức L3): Lỗ hổng toàn vẹn dữ liệu & trạng thái hóa đơn
- **Vị trí lỗi:** `server/src/routes/invoices.js:28-51` (`buildInvoiceValues`), `server/src/routes/invoices.js:244-289` (`PUT /:id`), `server/src/finance.js:24-25`.
- **Căn cứ xác định lỗi:** Commit `1b08d17`; quy tắc nghiệp vụ tài chính `docs/13-quy-tac-tinh-phi.md`.
- **Root Cause:** (1) `buildInvoiceValues` không validate `roomFee >= 0`, `price >= 0`, `end >= start` (mà `finance.js` dùng `Math.max(0, end - start)` âm thầm kẹp về `0`); (2) `PUT /api/invoices/:id` không kiểm tra `current.status === 'paid'`, cho phép ghi đè `status = 'unpaid'` và xóa `paid_at = null`.
- **Cách tái hiện:** Chạy `DR11-BUG-01` trên `1b08d17` → `POST /api/invoices` với `roomFee: -500000` trả **`201`** (tạo hóa đơn âm); `PUT /api/invoices/:id` đảo hóa đơn `paid` về `unpaid` trả `200`.
- **Phạm vi ảnh hưởng:** Sai lệch số liệu công nợ, báo cáo doanh thu, và mất tính bất biến chứng từ đã thu tiền.
- **Phản hồi của nhóm phát triển:** *(Đang chờ phản hồi sau khi gửi mẫu Pha 2).*

### F-D3 (`SEC-02` — Mức L3): Admin đặt lại mật khẩu không thu hồi JWT cũ
- **Vị trí lỗi:** `server/src/routes/users.js:132-143` (`POST /:id/reset-password`).
- **Căn cứ xác định lỗi:** Commit `1b08d17`; đối chiếu với `server/src/middleware.js` (xác thực `payload.tv === user.token_version`) và `server/src/routes/auth.js:85` (có tăng `token_version = token_version + 1` khi tự đổi mật khẩu).
- **Root Cause:** Câu lệnh SQL ở `users.js:139` chỉ chạy `UPDATE users SET password_hash = ? WHERE id = ?`, bỏ sót `token_version = token_version + 1`.
- **Cách tái hiện:** Chạy `DR11-SEC-02` trên `1b08d17` → đăng nhập `sv01` lấy `oldToken` → Admin reset mật khẩu `sv01` → gọi `GET /api/auth/me` bằng `oldToken` vẫn trả **`200`** (thay vì `401`).
- **Phạm vi ảnh hưởng:** Tương tác giữa quản trị tài khoản (`users.js`) và xác thực phiên (`middleware.js` / `auth.js`) — phiên bị lộ vẫn hoạt động sau khi Admin reset mật khẩu.
- **Phản hồi của nhóm phát triển:** *(Đang chờ phản hồi sau khi gửi mẫu Pha 2).*

---

## 2. DR11 — Chi tiết Sửa lỗi & Kết quả Kiểm thử Before → After + Regression

### 2.1. Tóm tắt thay đổi mã nguồn (`bdce0d7..a902af9`, 5 tệp mã nguồn, `+91 / -19` dòng)
- `server/src/contracts.js`: Thêm hàm dùng chung `assertBuildingGenderCompatible(studentGender, buildingGender, buildingName)` (cho phép tòa `mixed`, chặn khác giới tính ở tòa `male`/`female` bằng `409 Conflict`).
- `server/src/routes/applications.js` & `server/src/routes/contracts.js`: `JOIN buildings b ON b.id = r.building_id` và gọi `assertBuildingGenderCompatible(...)` trong cả 3 luồng: duyệt đơn (`POST /:id/approve`), tạo hợp đồng (`POST /`), và chuyển phòng (`POST /:id/change-room`).
- `server/src/routes/invoices.js`: Bổ sung validate số hữu hạn, không âm (`roomFee`, `electricityPrice`, `waterPrice`, chỉ số điện/nước), chặn `end < start` trả `400 Bad Request`; khóa `PUT /:id` trả `409 Conflict` nếu `current.status === 'paid'`.
- `server/src/routes/users.js`: Bổ sung `token_version = token_version + 1` trong `POST /:id/reset-password`.
- `server/test/dr11-review-fixes.test.js`: Thêm 3 bộ test tích hợp tự động kiểm chứng trực tiếp cả 3 lỗi.

### 2.2. Kết quả kiểm chứng Before (`FAIL`) → After (`PASS`) & Regression (`17/17 PASS`)

| Giai đoạn | Lệnh chạy | Kết quả | File log minh chứng |
| :--- | :--- | :--- | :--- |
| **Before** (`bdce0d7` chỉ có test, chưa sửa code) | `node --test server/test/dr11-review-fixes.test.js` | **0 Pass / 3 Fail** (`BUG-02`: 200≠409, `BUG-01`: 201≠400, `SEC-02`: 200≠401) | [logs/01_before_fail.txt](./logs/01_before_fail.txt) |
| **After** (`a902af9` đã sửa) | `node --test server/test/dr11-review-fixes.test.js` | **3 Pass / 0 Fail** (chuyển toàn bộ `FAIL → PASS`, kèm toàn bộ ca đối chứng) | [logs/02_after_pass.txt](./logs/02_after_pass.txt) |
| **Full Regression** (`a902af9`) | `npm test` (chạy toàn bộ test gốc + test DR11) | **20 Pass / 0 Fail** (17/17 test gốc Nhóm 10 + 3/3 test DR11 đều PASS, 1 perf test skipped) | [logs/03_regression_full_pass.txt](./logs/03_regression_full_pass.txt) |
| **Git Diff thuần sửa lỗi** (`bdce0d7..a902af9`) | `git diff bdce0d7..a902af9` | 5 files changed, `+91 / -19` lines | [logs/04_dr11_git_diff.patch](./logs/04_dr11_git_diff.patch) |
