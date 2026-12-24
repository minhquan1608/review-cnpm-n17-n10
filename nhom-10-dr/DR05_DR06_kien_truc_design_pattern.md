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

### 1.2. Các điểm sai lệch khi đối chiếu với mã nguồn thực tế
1. **Route gọi trực tiếp SQL & lặp logic truy vấn giữa nhiều module:** Trong `docs/20-design-patterns.md` dòng 47, nhóm mới tách sạch logic cho module nhượng chỗ (*"Route không tự viết logic nhượng chỗ; gọi transferService"*), đồng thời đã tự ghi nhận việc các route khác còn viết SQL trực tiếp là **nợ kỹ thuật** (`docs/20-design-patterns.md` dòng 87 và 234). Phần review bổ sung ở đây là chỉ rõ **hậu quả kỹ thuật cụ thể** phát sinh từ nợ kỹ thuật đó: `routes/applications.js`, `routes/contracts.js`, `routes/invoices.js`, `routes/listings.js`, `routes/users.js` đều viết câu SQL `db.prepare(...)` trực tiếp trong route handler; cùng một câu truy vấn kiểm tra giường `beds JOIN rooms` bị lặp lại ở 3 chỗ (`applications.js:111`, `contracts.js:140`, `contracts.js:256`) và **cùng thiếu `JOIN buildings` kiểm tra giới tính (`DR-D01`)**.
2. **God Component ở Frontend:** `client/src/pages/Transfers.jsx` phình tới **1.499 dòng**, gom cả 2 luồng nhượng chỗ trực tiếp, tin công khai, bảng danh sách và nhiều modal vào một file duy nhất, làm giảm khả năng bảo trì.
3. **Không đồng nhất xử lý phiên bảo mật giữa các route:** `routes/auth.js:85` tăng `token_version` khi người dùng tự đổi mật khẩu, nhưng `routes/users.js:139` lại cập nhật thẳng bảng `users` mà không gọi qua một hàm service dùng chung nên bỏ sót `token_version` (`DR-D03`).

---

## 2. DR06 — Kiểm chứng Design Patterns (≥ 2 patterns nhóm khai báo)

Nhóm 10 khai báo 14 mẫu trong `docs/20-design-patterns.md` (5 mẫu chính trong Checklist v2). Dưới đây là kết quả truy vết luồng thực thi cho **4 Design Patterns tiêu biểu**:

| # | Pattern nhóm khai báo | Vị trí trong code | Truy vết luồng thực thi & cơ chế hoạt động | Đánh giá (Đúng / Áp dụng sai / Chưa trọn vẹn) |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Singleton** (Module scope) | `server/src/db.js:10-13` | ES module tạo đúng 1 instance `export const db = new DatabaseSync(DB_PATH)` khi import lần đầu, bật `PRAGMA foreign_keys = ON` và `journal_mode = WAL`; mọi route/service dùng chung kết nối này. | **Áp dụng đúng & phù hợp** với SQLite (1 file DB / 1 tiến trình Node). |
| **2** | **Facade** | `server/src/transferService.js` | Các route `transfers.js`, `listings.js` gọi hàm public của `transferService` (đúng mô tả `docs/20` dòng 47: *"Route không tự viết logic nhượng chỗ; gọi transferService"*) để ẩn toàn bộ bước kiểm tra điều kiện (gồm cả `BR-T05` kiểm tra giới tính), transaction cập nhật `beds`, `students`, `contracts`, `contract_events` và gửi `notifications`. | **Áp dụng đúng**, giúp giảm trùng lặp logic phức tạp ở module nhượng chỗ. |
| **3** | **Repository / Data Mapper** *(một phần)* | `server/src/serializers.js`, `server/src/routes/*.js` | Nhóm mới có 14 hàm `*DTO()` trong `serializers.js` để chuyển đổi row SQLite sang JSON (loại `password_hash`), nhưng **không có lớp Repository tách biệt** — các route vẫn viết SQL raw trực tiếp. Nhóm đã ghi đây là nợ kỹ thuật (`docs/20` dòng 87, 234). | **Áp dụng chưa trọn vẹn:** Phần review bổ sung chỉ ra hậu quả cụ thể của việc thiếu Repository/Service dùng chung: thiếu kiểm tra giới tính tòa nhà ở 3 route (`DR-D01`) và không thu hồi phiên cũ khi Admin reset mật khẩu (`DR-D03`). |
| **4** | **Strategy** | `server/src/finance.js:15-39` (`calculateInvoice`), `server/src/middleware.js` (`authorize`) | `calculateInvoice({ roomFee, electricityStart, electricityEnd, electricityPrice, waterPrice })` chỉ nhận **2 con số đơn giá** qua tham số mặc định; công thức tính phí vẫn cố định 1 thuật toán duy nhất (`usage * price`). | **Gắn nhãn chưa chính xác:** `calculateInvoice` chỉ là **truyền tham số cấu hình (parameterization)**, không phải Strategy Pattern (không có cơ chế hoán đổi giữa các thuật toán tính phí khác nhau như giá bậc thang, khoán trọn gói, theo kỳ). |
