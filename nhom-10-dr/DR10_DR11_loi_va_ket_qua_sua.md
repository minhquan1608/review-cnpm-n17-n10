# Nhóm 10 (QLKTX) — DR10 & DR11: Phân tích Lỗi (Root Cause), Sửa lỗi & Kiểm thử Hồi quy

- **Commit gốc giao nộp (`main`):** `1b08d1700707767e35848165f3f2ba056267690c` (`19/12/2026 23:14`)
- **Thời điểm tái hiện lần đầu các lỗi DR-D01, DR-D02, DR-D03:** `20/12/2026 17:57` (chạy lại qua bộ test tự động trên `4c2c30c` lúc `23/12/2026 02:06` và qua Express HTTP server thật lúc `23/12/2026 02:07`)
- **Commit chỉ có test (Before — FAIL):** `4c2c30c01e1ddf0758b4d2fb942b972716a349e5` (`23/12/2026 02:06:22`, `test(dr11): add failing reproduction and control tests for DR-D01, DR-D02, DR-D03`)
- **Commit sửa lỗi (After — PASS):** `25e49d3647414fe0f2b5ac0598f359575ee90515` (`23/12/2026 02:06:24`) trên nhánh [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) (*`fix(dr11): enforce building gender, paid-invoice immutability, non-negative fee, and JWT revocation`*)
- **Diff thuần sửa lỗi:** [`compare/4c2c30c...25e49d3`](https://github.com/minhquan1608/ktx-management/compare/4c2c30c...25e49d3) · Chi tiết xem thêm [before-after.md](./before-after.md)
- **Mức độ phức tạp:** **03 lỗi mức L3** (vượt xa yêu cầu tối thiểu `>= 1 lỗi L3` của Developer Reviewer).

---

## 1. DR10 — Phân tích 03 lỗi kỹ thuật L3 & Root Cause trên `1b08d17`

### DR-D01 (`202416324-DR03-01-01`, Mức L3): Không kiểm tra giới tính tòa nhà khi duyệt đơn, tạo hợp đồng và chuyển phòng
- **Vị trí lỗi:** `server/src/routes/applications.js:111-141`, `server/src/routes/contracts.js:138-150` và `255-266`.
- **Căn cứ xác định lỗi (và lý do vẫn là lỗi hợp lệ dù nhóm từng ghi chú ở Sprint 1):**
  1. **Yêu cầu gốc rõ ràng:** Biên bản phỏng vấn khách hàng `docs/01-bien-ban-phong-van.md:72-73` (câu C6) ghi rõ: *"Có, tòa nam và tòa nữ phải xếp đúng giới. Tòa hỗn hợp thì linh hoạt hơn... ràng buộc giới tính có thể siết chặt ở Sprint 2."*
  2. **Cam kết Sprint 2 chưa hoàn thành:** Nhóm từng ghi nhận ở `docs/03-scope-statement.md:169` và `docs/10-sprint1-report.md:59,74` là *"Ràng buộc giới tính tòa/phòng chưa siết — đưa vào Sprint 2"*. Sau đó nhóm khai báo Sprint 2 hoàn thành `7/7 (100%)` và `0 bug mở`, nhưng bản giao nộp `1b08d17` vẫn chưa cài đặt.
  3. **Hệ thống tự mâu thuẫn nội bộ:** Luồng nhượng chỗ đã áp dụng đúng quy tắc này (`docs/11-quy-tac-nhuong-cho.md:44`, `BR-T05`: *"Người nhận phải cùng giới tính với tòa nhà, bỏ qua nếu tòa mixed"*), nhưng 3 luồng xếp chỗ chính lại bỏ sót.
- **Root Cause:** Truy vấn kiểm tra giường chỉ `JOIN rooms` mà **không `JOIN buildings`**, và thiếu hàm kiểm tra sự tương thích giữa `students.gender` với `buildings.gender`.
- **Cách tái hiện:** Tái hiện lần đầu `20/12/2026 17:57`; chạy lại `DR11-DR-D01` trên `4c2c30c` (`23/12/2026 02:06`) và qua HTTP server thật (`23/12/2026 02:07`) → `POST /api/applications/:id/approve` cho sinh viên nam vào giường tòa nữ `B` trả **`200 OK`** thay vì `409 Conflict`.
- **Phạm vi ảnh hưởng:** Tương tác liên thành phần `Building ↔ Room ↔ Bed ↔ Student ↔ Application ↔ Contract`, vi phạm quy tắc phân khu nam/nữ của KTX.
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### DR-D02 (`202416324-DR03-01-02`, Mức L3): Cho phép sửa và đảo ngược hóa đơn đã thanh toán `paid → unpaid` (lỗi chính) & chấp nhận tiền phòng âm (lỗi phụ)
- **Vị trí lỗi:** `server/src/routes/invoices.js:241-288` (`PUT /:id`) và `server/src/routes/invoices.js:29-54` (`buildInvoiceValues`).
- **Căn cứ xác định lỗi:**
  1. **Lỗi chính (máy trạng thái `paid`):** Tài liệu `docs/13-quy-tac-tinh-phi.md` mục 4 (dòng 58–72) quy định rõ: `paid --> paid : Chỉ xem, không sửa chỉ số` và bảng trạng thái ghi `paid | Đã thanh toán | Xem; lưu paid_at`.
  2. **Lỗi phụ (tiền phòng âm):** Theo `docs/13:20-34` và `schema.sql:36`, tiền phòng lấy từ giá phòng (`rooms.price_per_month >= 0`) nên không thể nhận giá trị âm.
  3. *(Lưu ý tách biệt với đặc tả chỉ số ngược)*: `docs/13:20-38, 131-134` đã chủ động đặc tả `max(0, chỉ số cuối - chỉ số đầu)` với ghi chú *"hệ thống không chặn nhưng không tạo số âm"*. Vì vậy hành vi kẹp `end < start` về `0` **không tính là lỗi** (được giữ nguyên trong bản sửa và chỉ đề xuất cải tiến nếu nhóm cập nhật lại `docs/13`).
- **Root Cause:** (1) `PUT /api/invoices/:id` không kiểm tra `current.status === 'paid'`, cho phép ghi đè `status = 'unpaid'`, xóa `paid_at = null` và sửa chỉ số trên hóa đơn đã thanh toán; (2) `buildInvoiceValues` không validate `roomFee >= 0`.
- **Cách tái hiện:** Tái hiện lần đầu `20/12/2026 17:57`; chạy lại 2 ca test `DR11-DR-D02a` (`PUT` đảo `paid → unpaid` trả **`200`** thay vì `409`) và `DR11-DR-D02b` (`POST` với `roomFee: -500000` trả **`201`** thay vì `400`) lúc `23/12/2026 02:06`.
- **Phạm vi ảnh hưởng:** Phá vỡ tính bất biến chứng từ đã thu tiền và làm sai lệch số liệu công nợ/doanh thu tổng hợp.
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### DR-D03 (`202416324-DR03-01-03`, Mức L3): Admin đặt lại mật khẩu không thu hồi JWT cũ
- **Vị trí lỗi:** `server/src/routes/users.js:132-145` (`POST /:id/reset-password`).
- **Căn cứ xác định lỗi:** Commit `1b08d17`; đối chiếu với `server/src/middleware.js` (xác thực `payload.tv === user.token_version`) và `server/src/routes/auth.js:85` (có tăng `token_version = token_version + 1` khi tự đổi mật khẩu).
- **Root Cause:** Câu lệnh SQL ở `users.js:140` chỉ chạy `UPDATE users SET password_hash = ? WHERE id = ?`, bỏ sót `token_version = token_version + 1`.
- **Cách tái hiện:** Tái hiện lần đầu `20/12/2026 17:57`; chạy lại `DR11-DR-D03` trên `4c2c30c` (`23/12/2026 02:06`) → đăng nhập `sv01` lấy `oldToken` → Admin reset mật khẩu `sv01` → gọi `GET /api/auth/me` bằng `oldToken` vẫn trả **`200 OK`** thay vì `401 Unauthorized`.
- **Phạm vi ảnh hưởng:** Tương tác giữa quản trị tài khoản (`users.js`) và xác thực phiên (`middleware.js` / `auth.js`) — phiên bị lộ vẫn hoạt động sau khi Admin reset mật khẩu.
- **Phản hồi của nhóm phát triển:** Chưa gửi.

---

## 2. DR11 — Chi tiết Sửa lỗi, Chạy lại App & Kết quả Kiểm thử

### 2.1. Tóm tắt thay đổi mã nguồn (`4c2c30c..25e49d3`, 5 tệp mã nguồn, `+86 / -19` dòng)
- `server/src/contracts.js`: Thêm hàm dùng chung `assertBuildingGenderCompatible(studentGender, buildingGender, buildingName)` (cho phép tòa `mixed`, chặn khác giới tính ở tòa `male`/`female` bằng `409 Conflict`).
- `server/src/routes/applications.js` & `server/src/routes/contracts.js`: `JOIN buildings b ON b.id = r.building_id` và gọi `assertBuildingGenderCompatible(...)` trong cả 3 luồng: duyệt đơn (`POST /:id/approve`), tạo hợp đồng (`POST /`), và chuyển phòng (`POST /:id/change-room`).
- `server/src/routes/invoices.js`: Khóa `PUT /:id` trả `409 Conflict` nếu `current.status === 'paid'` (đúng `docs/13:58-72`); validate số hữu hạn & không âm (`roomFee`, đơn giá, chỉ số) trả `400 Bad Request`; giữ nguyên quy tắc `max(0, end - start)` của `docs/13:20-38`.
- `server/src/routes/users.js`: Bổ sung `token_version = token_version + 1` trong `POST /:id/reset-password`.

### 2.2. Kết quả kiểm chứng Before (`FAIL`) → After (`PASS`), Chạy lại App HTTP & Regression

| Giai đoạn | Lệnh / Cách chạy | Kết quả | File log minh chứng |
| :--- | :--- | :--- | :--- |
| **Build gốc (`1b08d17`)** | `npm run build` (`vite build`) | **Exit code 0** (`330.06 kB`, `1.22s`) | [logs/06_dr01_npm_run_build.txt](./logs/06_dr01_npm_run_build.txt) |
| **Before** (`4c2c30c` chỉ có test, chưa sửa code) | `node --test server/test/dr11-review-fixes.test.js` | **0 Pass / 4 Fail** (`DR-D01`: 200≠409, `DR-D02a`: 200≠409, `DR-D02b`: 201≠400, `DR-D03`: 200≠401) | [logs/01_before_fail.txt](./logs/01_before_fail.txt) |
| **After** (`25e49d3` đã sửa) | `node --test server/test/dr11-review-fixes.test.js` | **4 Pass / 0 Fail** (chuyển toàn bộ `FAIL → PASS`, kèm ca đối chứng tòa `mixed`, `end < start -> 0`, `PUT` khi `unpaid`, `sv02` không bị ảnh hưởng) | [logs/02_after_pass.txt](./logs/02_after_pass.txt) |
| **Full Regression** (`25e49d3`) | `npm test` (toàn bộ test gốc + test DR11) | **21 Pass / 0 Fail** (17/17 test gốc Nhóm 10 + 4/4 test DR11 đều PASS, 1 perf test skipped) | [logs/03_regression_full_pass.txt](./logs/03_regression_full_pass.txt) |
| **Chạy lại App HTTP thật** (`1b08d17` vs `25e49d3`) | Khởi động `node server/src/index.js` trên cổng `4311` (`1b08d17`) và `4312` (`25e49d3`), gọi HTTP thật cho cả 3 lỗi | `1b08d17`: `200`, `200 (status=unpaid)`, `201 (total=-420000)`, `200 (user=sv01)` → `25e49d3`: `409`, `409`, `400`, `401` | [logs/05_app_http_before_vs_after.txt](./logs/05_app_http_before_vs_after.txt) |
| **Git Diff thuần sửa lỗi** (`4c2c30c..25e49d3`) | `git diff 4c2c30c..25e49d3` | 5 files changed, `+86 / -19` lines | [logs/04_dr11_git_diff.patch](./logs/04_dr11_git_diff.patch) |
