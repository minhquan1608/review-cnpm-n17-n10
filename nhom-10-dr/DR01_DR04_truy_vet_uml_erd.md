# Nhóm 10 (QLKTX) — DR01 đến DR04: Tiếp nhận, Sprint Backlog, Truy vết & UML/ERD

- **Repo & Commit giao nộp:** `trantuan321/ktx-management`, nhánh `main`, commit `1b08d17` (19/12/2026).

---

## 1. DR01 — Tiếp nhận và chạy lại sản phẩm ở local (không dùng link demo nhóm)

- **Môi trường độc lập:** Windows 11, Node.js `v22.23.5`, npm `10.9.9`, SQLite (`node:sqlite` tích hợp sẵn, không cần native addon).
- **Quy trình thực hiện:**
  1. Clone/checkout đúng commit bàn giao `1b08d17`.
  2. Cài đặt phụ thuộc: `npm ci`.
  3. Chạy bộ kiểm thử tự động (tạo DB tạm độc lập trong `os.tmpdir()` & seed mới): `npm test` → **17/17 PASS** (`3.88s`, 1 test hiệu năng opt-in skipped).
  4. Khởi chạy server & thực hiện nghiệp vụ cốt lõi (đăng nhập, duyệt đơn xếp giường, lập & thanh toán hóa đơn, nhượng chỗ).
- **Vấn đề phát sinh ghi nhận khi tiếp nhận:**
  - `docs/23-deployment.md` & `Dockerfile` cấu hình Node 24 trong khi `README.md` ghi `>= 22.5` và `package.json` thiếu trường `"engines"`.
  - Trong `172880_SE_Nhóm 10_Checklist_V2.xlsx` dòng 36 cột O vẫn ghi `client/dist` dù ở commit mới nhất `1b08d17` nhóm đã xóa `client/dist` và `server/data/ktx.db*` khỏi repo.

---

## 2. DR02 — Rà soát Backlog và quá trình thực hiện Sprint

- **Sprint lựa chọn:** **Sprint 2** (`docs/18-sprint-backlog.md` mục 3 — 31 SP, 7/7 hạng mục khai báo `Complete`, DoD yêu cầu *"Không còn bug Critical/Major"* và *"API + giao diện chạy đúng AC"*).
- **Đối chiếu Sprint Backlog vs Product Backlog (`docs/02-product-backlog.md`) & kiểm chứng 3 nhiệm vụ khai báo `Complete`:**

| WBS | Nhiệm vụ khai báo `Complete` | Người phụ trách | Kết quả kiểm chứng thực tế trên `1b08d17` | Sai lệch phát hiện |
| :--- | :--- | :--- | :--- | :--- |
| **WBS 1.7** (Sprint 1) & **2.3** (Sprint 2) | Đăng ký ở & xếp chỗ (`routes/applications.js`) + Hợp đồng nội trú (`routes/contracts.js`) | Trần Xuân Trọng / Lê Vĩnh Quốc | Luồng tạo/duyệt/gia hạn/trả phòng chạy được, chống trùng giường tốt. | **Sai lệch DoD (`F-D1` / `BUG-02`):** Cả 3 API duyệt đơn, tạo hợp đồng trực tiếp và chuyển phòng đều không kiểm tra giới tính tòa nhà (`buildings.gender` vs `students.gender`), cho phép xếp nam vào tòa nữ `B101`. |
| **WBS 2.4** (Sprint 2) | Tính phí & hóa đơn (`finance.js`, `routes/invoices.js`) | Đặng Minh Cường | Tạo & thanh toán hóa đơn đường chuẩn hoạt động. | **Sai lệch DoD (`F-D2` / `BUG-01`):** Chấp nhận `roomFee < 0` (hóa đơn âm), kẹp `end < start` về `0` thay vì báo lỗi `400`, và `PUT /api/invoices/:id` cho phép đảo hóa đơn đã thanh toán `paid → unpaid`. |
| **WBS 1.4** | Phân quyền tài khoản & đặt lại mật khẩu (`routes/users.js`, `routes/auth.js`) | Lê Vĩnh Quốc | Xác thực cơ bản chạy được. | **Sai lệch DoD (`F-D3` / `SEC-02`):** Admin reset mật khẩu không tăng `token_version` nên JWT cũ không bị thu hồi, vẫn gọi được API. |

- **Sai lệch bổ sung trong Checklist v2:** Dòng 51 tự chấm `Video demo: 1/1 = 100%` dù cột Ghi chú tự viết *"file local chưa đưa lên GitHub... Cần link Drive/YouTube"*.

---

## 3. DR03 — Truy vết xuyên artefact (2 User Stories nghiệp vụ chính)

| US / PBI | User Story / AC (`docs/02`) | UML / Thiết kế (`docs/19`, `docs/13`) | Source Code (`server/src/`) | Database (`docs/05-erd.md`, `schema.sql`) | Test Cases (`server/test/`, `docs/21`) | Đứt gãy truy vết phát hiện |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **US-1: Duyệt đơn xếp giường & lập hợp đồng** (WBS 1.7, 2.3) | Duyệt đơn, gán giường hợp lệ và sinh hợp đồng nội trú. | `AD-02`, `SD-02` (*Duyệt đơn*), `CD-01`. | `routes/applications.js:103-160`, `routes/contracts.js:125-177, 249-289`, `contracts.js`. | `buildings(gender)`, `rooms`, `beds`, `students(gender, bed_id)`, `applications`, `contracts`. | `integration.test.js` (Test 5, Test 7). | **Đứt gãy giữa DB/ERD và Code/Test:** CSDL có `buildings.gender` & `students.gender`, nhưng `applications.js` và `contracts.js` bỏ sót kiểm tra, và Test 5 & 7 không có ca test khác giới tính. |
| **US-2: Lập & thanh toán hóa đơn** (WBS 2.4) | Tính tiền phòng, điện, nước chính xác và ghi nhận thanh toán. | `SD-05` (*Hóa đơn*), `docs/13-quy-tac-tinh-phi.md`. | `routes/invoices.js:28-51, 152-298`, `finance.js:15-39`. | `invoices(room_fee, electricity_start/end, water_start/end, total, status, paid_at)`. | `integration.test.js` (Test 8). | **Đứt gãy giữa Quy tắc tài chính và Code/Test:** `finance.js` dùng `Math.max(0, end - start)` che giấu lỗi nhập ngược chỉ số; `PUT /:id` không khóa hóa đơn `paid`; Test 8 không test tiền âm / đảo trạng thái. |

---

## 4. DR04 — Rà soát UML và Database ERD

### 4.1. Đối chiếu ≥ 2 sơ đồ UML (`docs/19-uml-diagrams.md`) với mã nguồn
1. **`SD-02` (Sequence Diagram — Duyệt đơn đăng ký):** Sơ đồ mô tả luồng kiểm tra phòng/giường trống → cập nhật giường & sinh viên → tạo hợp đồng. Đối chiếu code `routes/applications.js:111-135`: **thiếu bước truy vấn `buildings` và kiểm tra điều kiện giới tính**, dẫn đến lỗi nghiệp vụ `BUG-02`.
2. **`SD-05` (Sequence Diagram — Hóa đơn) & `CD-01` (Class Diagram):** `CD-01` mô hình hóa `Invoice` gắn với `Contract` và tách dịch vụ `finance.js`; tuy nhiên trên code thực tế `routes/invoices.js` chứa trực tiếp toàn bộ SQL + logic chuyển trạng thái `PUT /:id` mà không kiểm tra bất biến trạng thái `paid`.

### 4.2. Đối chiếu ≥ 2 cụm bảng có quan hệ trong ERD (`docs/05-erd.md`) với `schema.sql` & DB thực tế
1. **Cụm bảng `USERS` ↔ `STUDENTS`:**
   - **Sai lệch ERD vs DB thực tế:** Trong `docs/05-erd.md` (dòng 81–94), bảng `USERS` chỉ có 9 cột (`id, username, password_hash, role, full_name, email, phone, student_id, is_active, created_at`), **thiếu 2 cột quan trọng `must_change_password` và `token_version`** hiện có trong `server/src/schema.sql:87-88` (được thêm ở Sprint 3.5 nhưng quên cập nhật ERD).
2. **Cụm bảng `BUILDINGS` ↔ `ROOMS` ↔ `BEDS` ↔ `STUDENTS` ↔ `CONTRACTS` ↔ `INVOICES`:**
   - Khóa ngoại và `UNIQUE INDEX ux_students_bed` chống trùng giường được cài đặt tốt trong `schema.sql`.
   - Tuy nhiên, `rooms` có `ON DELETE CASCADE` từ `buildings`, và `contracts`/`invoices` phụ thuộc chuỗi xóa dây chuyền; đồng thời `buildings.gender` (`CHECK (gender IN ('male', 'female', 'mixed'))`) tồn tại ở mức DB nhưng không có ràng buộc nhất quán ở tầng ứng dụng (`BUG-02`).
