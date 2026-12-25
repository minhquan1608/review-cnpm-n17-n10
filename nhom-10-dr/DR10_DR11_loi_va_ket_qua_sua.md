# Nhóm 10 (QLKTX) — DR10 & DR11: Phân tích 04 Lỗi L3/L4 (Root Cause), Sửa lỗi & Kiểm thử Hồi quy

- **Commit gốc giao nộp (`main`):** `1b08d1700707767e35848165f3f2ba056267690c` (`19/12/2026 23:14`)
- **Thời điểm tái hiện:** `DR-D01`, `DR-D02`, `DR-D03` tái hiện lần đầu `20/12/2026 17:57`; `DR-D04 (L4)` tái hiện `25/12/2026 14:45` — toàn bộ 4 lỗi (5 ca) được chạy lại đồng thời trên `93d4c54` lúc `25/12/2026 14:52` và qua Express HTTP server thật lúc `25/12/2026 14:56`
- **Commit chỉ có test (Before — FAIL):** `93d4c54b11fdc205e1c618f5bf87f6e46646c438` (`25/12/2026 14:52:07`, `test(dr11): add failing reproduction and control tests for DR-D01, DR-D02, DR-D03 (L3) and DR-D04 (L4)`)
- **Commit sửa lỗi (After — PASS):** `ba8fdca804e4641aefff0518ff94446a51239caa` (`25/12/2026 14:53:10`) trên nhánh [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) (*`fix(dr11): fix L3 gender/invoice/JWT bugs and L4 ON DELETE CASCADE ledger/orphan-user flaw`*)
- **Diff thuần sửa lỗi:** [`compare/93d4c54...ba8fdca`](https://github.com/minhquan1608/ktx-management/compare/93d4c54...ba8fdca) · Chi tiết xem thêm [before-after.md](./before-after.md)
- **Mức độ phức tạp:** **04 lỗi mức L3 & L4 (03 lỗi L3 + 01 lỗi L4 — TẤT CẢ 4/4 ĐÃ SỬA Ở DR11)**, loại bỏ hoàn toàn các lỗi L1/L2 khỏi danh sách Findings.

---

## 1. DR10 — Phân tích 04 lỗi kỹ thuật L3/L4 & Root Cause trên `1b08d17`

### DR-D01 (`202416324-DR03-01-01`, Mức L3): Không kiểm tra giới tính tòa nhà khi duyệt đơn, tạo hợp đồng và chuyển phòng
- **Vị trí lỗi:** `server/src/routes/applications.js:111-141`, `server/src/routes/contracts.js:138-150` và `255-266`.
- **Căn cứ xác định lỗi (và lý do vẫn là lỗi hợp lệ dù nhóm từng ghi chú ở Sprint 1):**
  1. **Yêu cầu gốc rõ ràng:** Biên bản phỏng vấn khách hàng `docs/01-bien-ban-phong-van.md:72-73` (câu C6) ghi rõ: *"Có, tòa nam và tòa nữ phải xếp đúng giới. Tòa hỗn hợp thì linh hoạt hơn... ràng buộc giới tính có thể siết chặt ở Sprint 2."*
  2. **Cam kết Sprint 2 chưa hoàn thành:** Nhóm từng ghi nhận ở `docs/03-scope-statement.md:169` và `docs/10-sprint1-report.md:59,74` là *"Ràng buộc giới tính tòa/phòng chưa siết — đưa vào Sprint 2"*. Sau đó nhóm khai báo Sprint 2 hoàn thành `7/7 (100%)` và `0 bug mở`, nhưng bản giao nộp `1b08d17` vẫn chưa cài đặt.
  3. **Hệ thống tự mâu thuẫn nội bộ:** Luồng nhượng chỗ đã áp dụng đúng quy tắc này (`docs/11-quy-tac-nhuong-cho.md:44`, `BR-T05`: *"Người nhận phải cùng giới tính với tòa nhà, bỏ qua nếu tòa mixed"*), nhưng 3 luồng xếp chỗ chính lại bỏ sót.
- **Root Cause:** Truy vấn kiểm tra giường chỉ `JOIN rooms` mà **không `JOIN buildings`**, và thiếu hàm kiểm tra sự tương thích giữa `students.gender` với `buildings.gender`.
- **Cách tái hiện:** Tái hiện lần đầu `20/12/2026 17:57`; chạy lại `DR11-DR-D01` trên `93d4c54` và qua HTTP server thật (`05_app_http_before_vs_after.txt`) → `POST /api/applications/6/approve` cho sinh viên nam vào giường tòa nữ `B` trả **`200 OK`** thay vì `409 Conflict`.
- **Phạm vi ảnh hưởng:** Tương tác liên thành phần `Building ↔ Room ↔ Bed ↔ Student ↔ Application ↔ Contract`, vi phạm quy tắc phân khu nam/nữ của KTX.
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### DR-D02 (`202416324-DR03-01-02`, Mức L3): Cho phép sửa và đảo ngược hóa đơn đã thanh toán `paid → unpaid` (lỗi chính) & chấp nhận tiền phòng âm (lỗi phụ)
- **Vị trí lỗi:** `server/src/routes/invoices.js:241-288` (`PUT /:id`) và `server/src/routes/invoices.js:29-54` (`buildInvoiceValues`).
- **Căn cứ xác định lỗi:**
  1. **Lỗi chính (máy trạng thái `paid`):** Tài liệu `docs/13-quy-tac-tinh-phi.md` mục 4 (dòng 58–72) quy định rõ: `paid --> paid : Chỉ xem, không sửa chỉ số` và bảng trạng thái ghi `paid | Đã thanh toán | Xem; lưu paid_at`.
  2. **Lỗi phụ (tiền phòng âm):** Theo `docs/13:20-34` và `schema.sql:36`, tiền phòng lấy từ giá phòng (`rooms.price_per_month >= 0`) nên không thể nhận giá trị âm.
  3. *(Lưu ý tách biệt với đặc tả chỉ số ngược)*: `docs/13:20-38, 131-134` đã chủ động đặc tả `max(0, chỉ số cuối - chỉ số đầu)` nên hành vi kẹp `end < start` về `0` **không tính là lỗi** và được giữ nguyên trong bản sửa.
- **Root Cause:** (1) `PUT /api/invoices/:id` không kiểm tra `current.status === 'paid'`, cho phép ghi đè `status = 'unpaid'`, xóa `paid_at = null` và sửa chỉ số trên hóa đơn đã thanh toán; (2) `buildInvoiceValues` không validate `roomFee >= 0`.
- **Cách tái hiện:** Chạy `DR11-DR-D02a` (`PUT` đảo `paid → unpaid` trả **`200`** thay vì `409`) và `DR11-DR-D02b` (`POST` với `roomFee: -500000` trả **`201`** với `total = -390000` thay vì `400`).
- **Phạm vi ảnh hưởng:** Phá vỡ tính bất biến chứng từ đã thu tiền và làm sai lệch số liệu công nợ/doanh thu tổng hợp.
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### DR-D03 (`202416324-DR03-01-03`, Mức L3): Admin đặt lại mật khẩu không thu hồi JWT cũ
- **Vị trí lỗi:** `server/src/routes/users.js:132-145` (`POST /:id/reset-password`).
- **Căn cứ xác định lỗi:** Đối chiếu `server/src/middleware.js` (xác thực `payload.tv === user.token_version`) và `server/src/routes/auth.js:85` (có tăng `token_version = token_version + 1` khi tự đổi mật khẩu).
- **Root Cause:** Câu lệnh SQL ở `users.js:140` chỉ chạy `UPDATE users SET password_hash = ? WHERE id = ?`, bỏ sót `token_version = token_version + 1`.
- **Cách tái hiện:** Chạy `DR11-DR-D03` trên `93d4c54` / HTTP thật → đăng nhập `sv01` lấy `oldToken` → Admin reset mật khẩu `sv01` → gọi `GET /api/auth/me` bằng `oldToken` vẫn trả **`200 OK`** thay vì `401 Unauthorized`.
- **Phạm vi ảnh hưởng:** Tương tác giữa quản trị tài khoản (`users.js`) và xác thực phiên (`middleware.js` / `auth.js`) — phiên bị lộ vẫn hoạt động sau khi Admin reset mật khẩu.
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### DR-D04 (`202416324-DR04-01-04`, Mức L4 — Sai sót thiết kế CSDL & kiến trúc phân tầng xóa): `ON DELETE CASCADE` xóa sổ hợp đồng/hóa đơn lịch sử và tạo tài khoản sinh viên mồ côi không thể khóa
- **Vị trí lỗi:** `server/src/schema.sql:30, 49, 93, 127-129, 144, 178, 219` (`ON DELETE CASCADE` / `ON DELETE SET NULL`), 4 route xóa chỉ kiểm tra đang lưu trú (`server/src/routes/buildings.js:103-121`, `rooms.js:213-227`, `beds.js:92-101`, `students.js:183-192`), và `server/src/routes/users.js:35, 113`.
- **Căn cứ xác định lỗi:**
  1. `docs/13-quy-tac-tinh-phi.md:145, 148-149` quy định rõ khi kết thúc hợp đồng với `force: true` trong lúc còn công nợ, *"Hóa đơn chưa thanh toán giữ nguyên để truy thu"*.
  2. Tuy nhiên về **thiết kế CSDL và kiến trúc**, toàn bộ chuỗi `buildings → rooms → beds → contracts → invoices` và `students → contracts → invoices` lại đặt **`ON DELETE CASCADE`**, trong khi `users.student_id` đặt **`ON DELETE SET NULL`** (`schema.sql:93`) mà không khóa tài khoản. Bốn route `DELETE` chỉ chặn khi còn giường `occupied` hoặc hợp đồng `active`, hoàn toàn bỏ qua lịch sử hợp đồng đã kết thúc (`terminated`/`expired`) và hóa đơn tài chính.
- **Root Cause (L4 — Kiến trúc & Lược đồ dữ liệu):** (1) Vi phạm thiết kế toàn vẹn sổ cái tài chính ở tầng Schema (`ON DELETE CASCADE` thay vì `ON DELETE RESTRICT` trên bảng giao dịch `contracts`/`invoices`); (2) Phân chia trách nhiệm sai giữa tầng Route xóa và vòng đời tài khoản `users` (`ON DELETE SET NULL` biến tài khoản thành mồ côi `student_id = NULL` nhưng giữ nguyên `is_active = 1` và `token_version` cũ, đồng thời `PUT /api/users/:id` ở `users.js:35, 113` ép `role === 'student'` phải có `studentId` nên Admin không thể khóa chính tài khoản mồ côi đó!).
- **Cách tái hiện:** Tái hiện trên `93d4c54` & HTTP server thật (`1b08d17`, `05_app_http_before_vs_after.txt`):
  1. Kết thúc hợp đồng `contract#4` của `SV006` (`id=6`) với `force: true` → `HTTP 200` (còn 2 hóa đơn: 1 đã thu `1.650.000 ₫`, 1 chưa thu `1.700.000 ₫`).
  2. Gọi `DELETE /api/students/6` → **`HTTP 200`** và `DELETE /api/beds/27` → **`HTTP 200`**: `ON DELETE CASCADE` âm thầm **xóa sổ hoàn toàn 2 hóa đơn lịch sử** (`c6Invoices: 2 → 0`), làm doanh thu báo cáo `/api/stats` tụt ngay `paidTotal: 9.500.000 → 7.850.000 ₫` (`-1.650.000 ₫`) và công nợ tụt `unpaidTotal: 5.310.000 → 3.610.000 ₫` (`-1.700.000 ₫`).
  3. Tài khoản `sv06` trở thành mồ côi (`studentId = null`), vẫn đăng nhập thành công (`POST /api/auth/login` → **`200`**), và khi Admin gọi `PUT /api/users/8 { isActive: false }` để khóa thì bị hệ thống từ chối **`HTTP 400`** (*"Tài khoản sinh viên phải liên kết với hồ sơ sinh viên."*).
- **Phạm vi ảnh hưởng:** Sai sót thiết kế ở mức lược đồ CSDL & phân tầng (L4): xóa một hồ sơ/giường/phòng đã kết thúc hợp đồng gây mất sạch chứng từ doanh thu – công nợ trong hệ thống và tạo tài khoản mồ côi vượt tầm kiểm soát của Admin.
- **Phản hồi của nhóm phát triển:** Chưa gửi.

---

## 2. DR11 — Chi tiết Sửa lỗi, Chạy lại App & Kết quả Kiểm thử

### 2.1. Tóm tắt thay đổi mã nguồn (`93d4c54..ba8fdca`, 10 tệp mã nguồn, `+177 / -27` dòng)
- `server/src/schema.sql`: Chuyển `ON DELETE CASCADE` sang `ON DELETE RESTRICT` tại khóa ngoại `contracts(student_id, room_id, bed_id)` và `invoices(contract_id)` để bảo vệ toàn vẹn sổ cái ngay tại tầng CSDL.
- `server/src/contracts.js`: Thêm 2 hàm domain tập trung: `assertBuildingGenderCompatible(...)` (`DR-D01`) và `assertNoHistoricalLedger(entityType, entityId, label)` (`DR-D04`).
- `server/src/routes/applications.js` & `server/src/routes/contracts.js`: `JOIN buildings` và gọi `assertBuildingGenderCompatible(...)` trong cả 3 luồng (`approve`, `create`, `change-room`).
- `server/src/routes/invoices.js`: Khóa `PUT /:id` trả `409` nếu `current.status === 'paid'`; validate `roomFee >= 0` trả `400`; giữ nguyên `max(0, end - start)` theo `docs/13`.
- `server/src/routes/buildings.js`, `rooms.js`, `beds.js`, `students.js`: Gọi `assertNoHistoricalLedger(...)` trước khi xóa; riêng `DELETE /api/students/:id` (khi sinh viên sạch chưa có lịch sử HĐ/HĐơn) khóa `is_active = 0`, gán `student_id = NULL` và tăng `token_version = token_version + 1` trong cùng transaction.
- `server/src/routes/users.js`: Bổ sung `token_version = token_version + 1` trong `POST /:id/reset-password` (`DR-D03`), và cho phép Admin vô hiệu hóa (`isActive: false`) tài khoản sinh viên mồ côi mà không bị lỗi `400` (`DR-D04`).

### 2.2. Kết quả kiểm chứng Before (`FAIL`) → After (`PASS`), Chạy lại App HTTP & Regression

| Giai đoạn | Lệnh / Cách chạy | Kết quả | File log minh chứng |
| :--- | :--- | :--- | :--- |
| **Build gốc (`1b08d17`) & sau sửa (`ba8fdca`)** | `npm run build` (`vite build`) | **Exit code 0** (`330.06 kB`, `1.16s`) | [logs/06_dr01_npm_run_build.txt](./logs/06_dr01_npm_run_build.txt) |
| **Before** (`93d4c54` chỉ có test, chưa sửa code) | `node --test server/test/dr11-review-fixes.test.js` | **0 Pass / 5 Fail** (`DR-D01`: 200≠409, `DR-D02a`: 200≠409, `DR-D02b`: 201≠400, `DR-D03`: 200≠401, `DR-D04`: 200≠409) | [logs/01_before_fail.txt](./logs/01_before_fail.txt) |
| **After** (`ba8fdca` đã sửa cả 4 lỗi L3/L4) | `node --test server/test/dr11-review-fixes.test.js` | **5 Pass / 0 Fail** (kèm toàn bộ ca đối chứng: tòa `mixed`, `end < start -> 0`, `PUT` khi `unpaid`, `sv02` không bị ảnh hưởng, xóa SV sạch `200` + thu hồi JWT `401`) | [logs/02_after_pass.txt](./logs/02_after_pass.txt) |
| **Full Regression** (`ba8fdca`) | `npm test` (toàn bộ test gốc + 5 ca DR11) | **22 Pass / 0 Fail** (17/17 test gốc Nhóm 10 + 5/5 test DR11 đều PASS, 1 perf test skipped) | [logs/03_regression_full_pass.txt](./logs/03_regression_full_pass.txt) |
| **Chạy lại App HTTP thật** (`1b08d17` vs `ba8fdca`) | Khởi động `node server/src/index.js` trên cổng `4321` (`1b08d17`) và `4322` (`ba8fdca`) cho cả 4 lỗi | `1b08d17`: `200`, `200 (unpaid)`, `201 (-390000)`, `200 (sv01)`, `200/200` xóa 2 HĐơn (`paidTotal -1,65M`, `unpaidTotal -1,70M`) + `sv06` lock `400` → `ba8fdca`: **`409`, `409`, `400`, `401`, `409/409` bảo toàn 100% (`11,5M / 3,7M`) + `sv06` lock `200` + xóa SV sạch JWT `401`** | [logs/05_app_http_before_vs_after.txt](./logs/05_app_http_before_vs_after.txt) |
| **Git Diff thuần sửa lỗi** (`93d4c54..ba8fdca`) | `git diff 93d4c54..ba8fdca` | 10 files changed, `+177 / -27` lines | [logs/04_dr11_git_diff.patch](./logs/04_dr11_git_diff.patch) |
