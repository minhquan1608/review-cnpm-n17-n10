# Nhóm 10 (QLKTX) — DR05 & DR06: So khớp Kiến trúc & Kiểm chứng Design Patterns

- **Tài liệu đối chiếu:** `docs/06-kien-truc.md`, `docs/25-tong-quan-he-thong.md`, `docs/20-design-patterns.md` (commit `1b08d1700707767e35848165f3f2ba056267690c`).

---

## 1. DR05 — So khớp Kiến trúc với mã nguồn thực tế

> **Ghi chú phạm vi DR05:** Do không có biểu mẫu hướng dẫn riêng của giảng viên cho mục `DR05`, phần đối chiếu này được thực hiện trực tiếp dựa trên tài liệu kiến trúc của nhóm (`docs/06-kien-truc.md`, `docs/25-tong-quan-he-thong.md`) kết hợp phương pháp phân tích cấu trúc mã nguồn trong `C5.5`.

### 1.1. Kiến trúc thiết kế (`docs/06-kien-truc.md` & `docs/20-design-patterns.md` mục 2)
Tài liệu mô tả kiến trúc **3 lớp rõ ràng**:
- **Presentation (React SPA):** `client/src/pages/`, `components/`, `api.js`.
- **Application / Controller (Express):** `server/src/routes/*.js`, `middleware.js`, `serializers.js`.
- **Domain / Service:** `contracts.js`, `transferService.js`, `finance.js`, `notify.js`, `studentImport.js`, `auth.js`.
- **Data (SQLite):** `db.js`, `schema.sql`.

### 1.2. Các sai sót kiến trúc & vi phạm phân tầng khi đối chiếu với mã nguồn thực tế
1. **Sai sót kiến trúc dữ liệu & phân tầng xóa (`DR-D04` — Mức L4, đã sửa ở DR11):** Toàn bộ chuỗi bảng danh mục → giao dịch tài chính (`buildings → rooms → beds / students → contracts → invoices`) đặt `ON DELETE CASCADE` (`schema.sql:30, 49, 127-129, 144`), còn `users.student_id` đặt `ON DELETE SET NULL` (`schema.sql:93`). Do không có tầng Domain Service quản lý vòng đời thực thể, 4 route `DELETE` (`buildings.js:103-121`, `rooms.js:213-227`, `beds.js:92-101`, `students.js:183-192`) chỉ kiểm tra trạng thái lưu trú hiện thời (`occupied`/`active`) mà bỏ qua sổ cái lịch sử `contracts`/`invoices`, dẫn tới xóa sổ doanh thu – công nợ khi dọn hồ sơ sau thanh lý và để lại tài khoản sinh viên mồ côi vẫn đăng nhập được nhưng Admin không thể khóa (`users.js:35, 113`).
2. **Route gọi trực tiếp SQL & lặp logic truy vấn giữa nhiều module (`DR-D01`, `DR-D03` — Mức L3):** Trong `docs/20-design-patterns.md` dòng 47, nhóm mới tách sạch logic cho module nhượng chỗ (`transferService`), đồng thời tự ghi nhận các route còn viết SQL trực tiếp là **nợ kỹ thuật** (`docs/20` dòng 87, 234). Phần review bổ sung chỉ rõ **hậu quả kỹ thuật trực tiếp**: cùng một câu truy vấn kiểm tra giường `beds JOIN rooms` bị lặp ở 3 chỗ (`applications.js:111`, `contracts.js:140`, `contracts.js:256`) và cùng thiếu `JOIN buildings` kiểm tra giới tính (`DR-D01`); `routes/users.js:140` cập nhật thẳng bảng `users` không dùng chung logic với `routes/auth.js:85` nên quên tăng `token_version` (`DR-D03`).
3. **Khớp nối chặt FE↔BE gây lộ dữ liệu ngang (ghi nhận bổ sung):** `client/src/pages/Transfers.jsx` phình tới **1.499 dòng** (God Component) và ở dòng `443` gọi trực tiếp `GET /api/students` với vai trò sinh viên để lọc danh sách người nhận nhượng chỗ; kéo theo backend `routes/students.js` phải mở `GET /api/students` & `GET /api/students/:id` cho mọi vai trò đã đăng nhập thay vì tách endpoint tìm kiếm tối giản (nguy cơ Horizontal IDOR lộ thông tin cá nhân sinh viên khác).

---

## 2. DR06 — Kiểm chứng Design Patterns (≥ 2 patterns nhóm khai báo)

Nhóm 10 khai báo 14 mẫu trong `docs/20-design-patterns.md` (5 mẫu chính trong Checklist v2). Dưới đây là kết quả truy vết luồng thực thi cho **4 Design Patterns tiêu biểu**:

| # | Pattern nhóm khai báo | Vị trí trong code | Truy vết luồng thực thi & cơ chế hoạt động | Đánh giá (Đúng / Áp dụng sai / Chưa trọn vẹn) |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Singleton** (Module scope) | `server/src/db.js:8-10` | ES module tạo đúng 1 instance `export const db = new DatabaseSync(DB_PATH)` khi import lần đầu, bật `PRAGMA foreign_keys = ON` và `journal_mode = WAL`; mọi route/service dùng chung kết nối này. | **Áp dụng đúng & phù hợp** với SQLite (1 file DB / 1 tiến trình Node). |
| **2** | **Facade** | `server/src/transferService.js` | Các route `transfers.js`, `listings.js` gọi hàm public của `transferService` (đúng mô tả `docs/20` dòng 47: *"Route không tự viết logic nhượng chỗ; gọi transferService"*) để ẩn toàn bộ bước kiểm tra điều kiện (gồm cả `BR-T05` kiểm tra giới tính), transaction cập nhật `beds`, `students`, `contracts`, `contract_events` và gửi `notifications`. | **Áp dụng đúng**, giúp giảm trùng lặp logic phức tạp ở module nhượng chỗ. |
| **3** | **Repository / Data Mapper** *(một phần)* | `server/src/serializers.js`, `server/src/routes/*.js` | Nhóm mới có 14 hàm `*DTO()` trong `serializers.js` để chuyển đổi row SQLite sang JSON (loại `password_hash`), nhưng **không có lớp Repository tách biệt** — các route vẫn viết SQL raw trực tiếp. Nhóm đã ghi đây là nợ kỹ thuật (`docs/20` dòng 87, 234). | **Áp dụng chưa trọn vẹn:** Phần review bổ sung chỉ ra hậu quả cụ thể của việc thiếu Repository/Service dùng chung: thiếu kiểm tra giới tính tòa nhà ở 3 route (`DR-D01`), quên thu hồi phiên cũ khi Admin reset mật khẩu (`DR-D03`) và 4 route xóa không bảo vệ lịch sử tài chính (`DR-D04`). |
| **4** | **Strategy** | `server/src/finance.js:15-39` (`calculateInvoice`), `server/src/middleware.js` (`authorize`) | `calculateInvoice({ roomFee, electricityStart, electricityEnd, electricityPrice, waterPrice })` chỉ nhận **2 con số đơn giá** qua tham số mặc định; công thức tính phí vẫn cố định 1 thuật toán duy nhất (`usage * price`). | **Gắn nhãn chưa chính xác:** `calculateInvoice` chỉ là **truyền tham số cấu hình (parameterization)**, không phải Strategy Pattern (không có cơ chế hoán đổi giữa các thuật toán tính phí khác nhau như giá bậc thang, khoán trọn gói, theo kỳ). |
