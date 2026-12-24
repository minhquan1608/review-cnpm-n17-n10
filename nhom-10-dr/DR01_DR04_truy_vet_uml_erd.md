# Nhóm 10 (QLKTX) — DR01 đến DR04: Tiếp nhận, Sprint Backlog, Truy vết & UML/ERD

- **Repo & Commit giao nộp:** `trantuan321/ktx-management`, nhánh `main`, commit `1b08d1700707767e35848165f3f2ba056267690c` (`19/12/2026 23:14`).

---

## 1. DR01 — Tiếp nhận, build và chạy lại sản phẩm ở local (không dùng link demo nhóm)

- **Môi trường độc lập:** Windows 11, Node.js `v22.23.5`, npm `10.9.9`, SQLite (`node:sqlite` tích hợp sẵn, không cần native addon).
- **Quy trình thực hiện & minh chứng chạy thực tế:**
  1. Clone/checkout đúng commit bàn giao `1b08d17`, cài đặt `npm ci`.
  2. Chạy build frontend production: `npm run build` (`vite build` workspace `client`) → **exit code 0** (`dist/assets/index-CQCBwbxv.js 330.06 kB`, built in `1.22s`) — xem log tại [logs/06_dr01_npm_run_build.txt](./logs/06_dr01_npm_run_build.txt).
  3. Chạy bộ kiểm thử tự động trên DB SQLite tạm: `npm test` → **17/17 PASS** (`3.88s`, 1 test hiệu năng opt-in skipped).
  4. Khởi chạy thực tế máy chủ Express (`node server/src/index.js`, cổng `4311`, DB SQLite mới trong `os.tmpdir()`) và thực hiện trực tiếp các nghiệp vụ qua HTTP (`GET /api/health`, đăng nhập 3 vai trò, truy vấn tòa nhà/phòng/giường, gửi & duyệt đơn đăng ký, tạo & thanh toán hóa đơn) — xem log chạy ứng dụng thực tế tại [logs/05_app_http_before_vs_after.txt](./logs/05_app_http_before_vs_after.txt).
- **Vấn đề phát sinh ghi nhận khi tiếp nhận:**
  - `docs/23-deployment.md` & `Dockerfile` cấu hình Node 24 trong khi `README.md` ghi `>= 22.5` và `package.json` thiếu trường `"engines"`.
  - Trong `172880_SE_Nhóm 10_Checklist_V2.xlsx` dòng 36 cột O vẫn ghi `client/dist` dù ở commit `1b08d17` nhóm đã xóa `client/dist` và `server/data/ktx.db*` khỏi repo.

---

## 2. DR02 — Rà soát Backlog và quá trình thực hiện Sprint

- **Sprint lựa chọn:** **Sprint 2** (`docs/18-sprint-backlog.md` mục 3 — 31 SP, 7/7 hạng mục khai báo `Complete`, DoD yêu cầu *"Không còn bug Critical/Major"* và *"API + giao diện chạy đúng AC"*).
- **Đối chiếu Sprint 2 Backlog vs Product Backlog (`docs/02-product-backlog.md`) & kiểm chứng 03 nhiệm vụ cùng thuộc Sprint 2 khai báo `Complete`:**

| WBS (Sprint 2) | Nhiệm vụ khai báo `Complete` | Người phụ trách | Kết quả kiểm chứng thực tế trên `1b08d17` | Sai lệch phát hiện |
| :--- | :--- | :--- | :--- | :--- |
| **WBS 2.3** | Hợp đồng nội trú: tạo, gia hạn, trả phòng, chuyển phòng (`routes/contracts.js`, `contracts.js`) | Lê Vĩnh Quốc | Luồng xem, gia hạn, trả phòng và lưu `contract_events` chạy đúng (`Test 7` PASS). | **Sai lệch DoD (`DR-D01`):** Nhóm hẹn siết ràng buộc giới tính tòa nhà ở Sprint 2 (`docs/10:59,74`), nhưng cả `POST /api/contracts` lẫn `POST /api/contracts/:id/change-room` (và duyệt đơn sinh hợp đồng) đều chưa kiểm tra `buildings.gender`, cho phép xếp nam vào tòa nữ `B`. |
| **WBS 2.4** | Tính phí & hóa đơn: tiền phòng, điện, nước (`finance.js`, `routes/invoices.js`) | Đặng Minh Cường | Tạo, sinh hàng loạt và thanh toán hóa đơn đường chuẩn hoạt động (`Test 8` PASS). | **Sai lệch DoD (`DR-D02`):** `PUT /api/invoices/:id` cho phép sửa chỉ số và đảo hóa đơn đã thanh toán `paid → unpaid` (vi phạm trực tiếp `docs/13:58-72`), đồng thời `POST /api/invoices` chấp nhận tiền phòng âm (`roomFee < 0`). |
| **WBS 2.5** | Thông báo & yêu cầu sửa chữa (`notify.js`, `routes/notifications.js`, `routes/maintenance.js`) | Ngô Đức Thắng | Luồng quản lý đăng thông báo, sinh viên xem và gửi/cập nhật yêu cầu sửa chữa hoạt động đúng theo khai báo (`Test 9`, `Test 10` PASS). | **Khớp khai báo hoàn thành** (có đầy đủ cả backend và 2 trang UI `Notifications.jsx`, `Maintenance.jsx`). |

- **Sai lệch bổ sung trong Checklist v2:** Dòng 51 tự chấm `Video demo: 1/1 = 100%` dù cột Ghi chú tự viết *"file local chưa đưa lên GitHub... Cần link Drive/YouTube"*.

---

## 3. DR03 — Truy vết xuyên artefact (2 User Stories nghiệp vụ chính)

| US / PBI | User Story / Yêu cầu (`docs/01`, `docs/02`) | UML / Thiết kế (`docs/19`, `docs/13`) | Source Code (`server/src/`) | Database (`docs/05-erd.md`, `schema.sql`) | Test Cases (`server/test/`, `docs/21`) | Đứt gãy truy vết phát hiện |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **US-1: Xếp chỗ & Hợp đồng nội trú** (WBS 2.3; phỏng vấn C6) | Tòa nam/nữ xếp đúng giới (`docs/01:72-73`), lập/chuyển hợp đồng hợp lệ. | `AD-02`, `SD-02` (*Duyệt đơn*), `CD-01`, `BR-T05` (`docs/11:44`). | `routes/applications.js:111-141`, `routes/contracts.js:138-150, 255-266`, `contracts.js`. | `buildings(gender)`, `rooms`, `beds`, `students(gender, bed_id)`, `applications`, `contracts`. | `integration.test.js` (`Test 5`, `Test 7`). | **Đứt gãy giữa Yêu cầu/DB và Code/Test:** `docs/01` (C6) & `schema.sql` có phân khu giới tính, luồng nhượng chỗ (`BR-T05`) có kiểm tra, nhưng 3 luồng duyệt đơn/hợp đồng/chuyển phòng cùng `Test 5 & 7` đều bỏ sót (`DR-D01`). |
| **US-2: Tính phí & quản lý hóa đơn** (WBS 2.4; `docs/13`) | Tính tiền phòng/điện/nước; hóa đơn `paid` chỉ xem, không sửa (`docs/13:58-72`). | `SD-05` (*Hóa đơn*), sơ đồ trạng thái `docs/13:58-72`. | `routes/invoices.js:28-51, 244-289`, `finance.js:15-39`. | `invoices(room_fee, electricity_start/end, water_start/end, total, status, paid_at)`. | `integration.test.js` (`Test 8`). | **Đứt gãy giữa Thiết kế trạng thái và Code/Test:** `docs/13:66,72` cấm sửa hóa đơn `paid`, nhưng `PUT /api/invoices/:id` cho ghi đè `status = 'unpaid'` và sửa chỉ số; `POST` không chặn tiền phòng âm; `Test 8` bỏ sót cả hai ca (`DR-D02`). |

---

## 4. DR04 — Rà soát UML và Database ERD

### 4.1. Đối chiếu ≥ 2 sơ đồ UML (`docs/19-uml-diagrams.md`) với mã nguồn
1. **`SD-02` (Sequence Diagram — Duyệt đơn đăng ký):** Sơ đồ mô tả luồng kiểm tra phòng/giường trống → cập nhật giường & sinh viên → tạo hợp đồng. Đối chiếu code `routes/applications.js:111-135`: **thiếu bước truy vấn `buildings` và kiểm tra giới tính tòa nhà** như đã cam kết ở `docs/01` (C6) và `docs/10:74`, dẫn đến lỗi `DR-D01`.
2. **`SD-05` (Sequence Diagram — Hóa đơn) & `CD-01` (Class Diagram):** `CD-01` mô hình hóa `Invoice` gắn với `Contract` và tách dịch vụ `finance.js`; đối chiếu với sơ đồ trạng thái hóa đơn ở `docs/13:58-72` cho thấy `routes/invoices.js` (`PUT /:id`) chưa cài đặt ràng buộc bất biến trạng thái `paid` (`DR-D02`).

### 4.2. Đối chiếu ≥ 2 cụm bảng có quan hệ trong ERD (`docs/05-erd.md`) với `schema.sql` & DB thực tế
1. **Cụm bảng `USERS` ↔ `STUDENTS`:**
   - **Sai lệch ERD vs DB thực tế (`202416324-DR04-01-04`):** Trong `docs/05-erd.md` (dòng **87–98**), bảng `USERS` liệt kê **10 cột** (`id, username, password_hash, role, full_name, email, phone, student_id, is_active, created_at`), **thiếu 2 cột bảo mật `must_change_password` và `token_version`** hiện có ở dòng 95–96 trong 12 cột của bảng `users` tại `server/src/schema.sql` (dòng **85–98**, được thêm ở Sprint 3.5 nhưng quên cập nhật ERD).
2. **Cụm bảng `BUILDINGS` ↔ `ROOMS` ↔ `BEDS` ↔ `STUDENTS` ↔ `CONTRACTS` ↔ `INVOICES`:**
   - Khóa ngoại và `UNIQUE INDEX ux_students_bed` chống trùng giường được cài đặt tốt trong `schema.sql`.
   - `buildings.gender` (`CHECK (gender IN ('male', 'female', 'mixed'))`) và `rooms.price_per_month >= 0` (`schema.sql` dòng **36**) có ràng buộc ở DB, nhưng ở bảng `invoices` chưa có ràng buộc `CHECK (room_fee >= 0)` và tầng ứng dụng chưa kiểm tra đồng bộ giới tính tòa nhà (`DR-D01`, `DR-D02`).
