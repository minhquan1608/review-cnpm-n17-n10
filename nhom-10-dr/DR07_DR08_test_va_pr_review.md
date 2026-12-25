# Nhóm 10 (QLKTX) — DR07 & DR08: Kiểm chứng Kiểm thử & Code Review PR

---

## 1. DR07 — Rà soát và kiểm chứng hoạt động kiểm thử (≥ 5 Test Cases)

- **Đối chiếu báo cáo kiểm thử (`docs/21-test-report.md`):** Nhóm khai báo 18 test tự động (17 mặc định Pass + 1 hiệu năng opt-in), 0 bug mở.
- **Thực thi lại trên `1b08d17`:** `npm test` → **17/17 PASS** (`3.88s`, 1 perf test skipped).
- **Rà soát chi tiết 6 nhóm Test Cases (kết hợp 5 test gốc của nhóm và bộ 5 ca kiểm thử bổ sung DR11):**

| # | Test Case | Nguồn | Mục tiêu & Đối chiếu `docs/21-test-report.md` | Kết quả thực thi trên `1b08d17` | Nhận xét chất lượng kiểm thử |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Test 5** (*Đăng ký ở & xếp chỗ, chống trùng*) | `server/test/integration.test.js` | Khớp `docs/21`: kiểm tra duyệt đơn và chống xếp trùng 1 giường. | **PASS** | Thiếu ca kiểm tra **khác giới tính tòa nhà** (nam vào tòa nữ) → bỏ lọt `DR-D01` (L3). |
| **2** | **Test 6** (*Quản lý tài khoản & đặt lại mật khẩu*) | `server/test/integration.test.js:352` | Khớp `docs/21`: kiểm tra Admin gọi `POST /users/:id/reset-password` trả `200` và đăng nhập lại bằng mật khẩu mới. | **PASS** | **Không kiểm tra JWT cũ sau khi reset** → bỏ lọt `DR-D03` (L3). |
| **3** | **Test 7** (*Hợp đồng: gia hạn, chuyển phòng, trả phòng*) | `server/test/integration.test.js:374` | Khớp `docs/21`: kiểm tra vòng đời hợp đồng & lịch sử. | **PASS** | Không kiểm tra chuyển phòng sang tòa khác giới tính (`DR-D01` L3) và không kiểm tra xóa sinh viên/giường sau `terminate(force=true)` gây mất sổ hóa đơn (`DR-D04` L4). |
| **4** | **Test 8** (*Hóa đơn: tính tiền, thanh toán, phân quyền*) | `server/test/integration.test.js:452` | Khớp `docs/21`: chỉ test tạo hóa đơn hợp lệ & thanh toán. | **PASS** | **Thiếu ca kiểm tra bất biến trạng thái `paid`** (theo `docs/13:58-72`) và tiền phòng âm → bỏ lọt `DR-D02` (L3). |
| **5** | **Test 16** (*Đổi mật khẩu lần đầu & vô hiệu hóa phiên cũ*) | `server/test/import-change-password.test.js` | Khớp `docs/21`: kiểm tra `auth.js` tăng `token_version` khi sinh viên tự đổi mật khẩu. | **PASS** | Test kỹ cho `auth.js` nhưng không áp dụng kiểm tra tương tự cho `users.js` (`reset-password`). |
| **6** | **Bộ test bổ sung DR11** (`DR11-DR-D01`, `DR11-DR-D02a`, `DR11-DR-D02b`, `DR11-DR-D03`, `DR11-DR-D04`) | `server/test/dr11-review-fixes.test.js` | Kiểm thử trực tiếp **03 lỗi L3 + 01 lỗi L4** (5 ca độc lập kèm ca đối chứng) đối với bản giao nộp `1b08d17`. | **0/5 PASS (5/5 FAIL)** trên `93d4c54` (`1b08d17`) → **5/5 PASS** & **22/22 Regression PASS** trên `ba8fdca` | Chứng minh báo cáo *"0 bug mở"* chưa phản ánh đủ các lỗi nghiệp vụ, bảo mật và toàn vẹn lược đồ dữ liệu trọng yếu. |

---

## 2. DR08 — Code Review (≥ 2 Pull Requests có thay đổi logic nghiệp vụ / thiết kế)

Nguồn: `git show 22fdb69` (PR #18) và `git show 02e4f53` (PR #5) trên `trantuan321/ktx-management`.

### PR #18 — `Merge pull request #18 from trantuan321/trongsupham318-patch-1`
- **Merge SHA:** `1d16aba` (commit con `22fdb69`, ngày `14/12/2026`, tác giả: `trongsupham318` — Trần Xuân Trọng).
- **Phạm vi thay đổi thực tế (`git show 22fdb69`):** `server/src/routes/applications.js` (`+19 / -1` dòng).
- **Mục đích thực tế của PR:** Bổ sung đoạn tự động sinh hợp đồng nội trú 12 tháng (`createContract`) ngay bên trong transaction khi quản lý duyệt đơn đăng ký (`POST /api/applications/:id/approve`).
- **Phân tích lỗi logic & quy trình:**
  1. **Mở rộng hậu quả của lỗi giới tính có sẵn (`DR-D01`):** Truy vấn giường thiếu `JOIN buildings` đã tồn tại từ trước PR #18; tuy nhiên khi PR #18 tự động sinh hợp đồng 12 tháng ngay lúc duyệt đơn mà không bổ sung kiểm tra giới tính, **hậu quả sai sót bị nhân rộng** (xếp sai tòa nữ không chỉ gán nhầm giường mà còn tự phát sinh luôn hợp đồng hiệu lực sai tòa).
  2. **Thiếu kiểm tra ràng buộc và quy trình review:** Thời hạn hợp đồng `addMonths(startDate, 12)` được gán cứng thay vì cho tùy biến, commit message mơ hồ (`"Add files via upload"`), và tác giả tự merge PR mà không có code review từ thành viên khác.

### PR #5 — `Merge pull request #5 from trantuan321/trantuan321-patch-2`
- **Merge SHA:** `561e546` (commit con `02e4f53`, ngày `14/12/2026`, tác giả: `PhanPhamTuanAnh`).
- **Phạm vi thay đổi thực tế (`git show 02e4f53`):** `server/src/app.js` (`+39 / -1`), `server/src/config.js` (`+5`), `server/src/db.js` (`+1 / -1`) — tổng `+45 / -2` dòng.
- **Mục đích thực tế của PR:** Đăng ký các route mới và cấu hình middleware trong `app.js`, cập nhật khởi tạo DB ở `db.js`, và bổ sung 3 hằng số đơn giá (`ELECTRICITY_PRICE`, `WATER_PRICE`, `TRANSFER_FEE`) trong `config.js`.
- **Phân tích lỗi bảo trì & bảo mật:**
  1. **Nhận xét trên dòng PR thay đổi:** Trong `config.js`, 3 biến môi trường mới đọc bằng `Number(process.env.ELECTRICITY_PRICE || 3500)` không kiểm tra `Number.isFinite` hay `>= 0` (nếu cấu hình nhầm chuỗi chữ hoặc số âm sẽ làm sai toàn bộ phép tính hóa đơn); `app.js` gom nhiều thay đổi cùng lúc nhưng commit message chỉ ghi `"Add files via upload"` qua GitHub Web UI.
  2. **Rủi ro có sẵn liền kề mà người review PR nên phát hiện:** Ngay phía trên các dòng thêm mới trong `config.js:9` đã có sẵn khóa `JWT_SECRET` dự phòng công khai (`'ktx-dev-secret-change-me'`), nhưng quá trình mở & merge PR không rà soát và cảnh báo rủi ro này.

### Nhận xét chung về chất lượng PR của Nhóm 10
- Kiểm tra toàn bộ 35 merge commit trên `1b08d17` bằng `git diff <merge>^1 <merge> --stat` cho thấy có tới **19/35 merge commit không thay đổi nội dung tệp nào** (trong bảng Checklist v2 nhóm đánh nhãn *"nội dung không đổi"* cho 16 PR), kết hợp với ~98% commit đẩy qua GitHub Web UI làm giảm hiệu quả kiểm soát chất lượng qua Pull Request.
