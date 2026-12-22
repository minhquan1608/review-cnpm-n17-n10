# Nhóm 10 (QLKTX) — DR07 & DR08: Kiểm chứng Kiểm thử & Code Review PR

---

## 1. DR07 — Rà soát và kiểm chứng hoạt động kiểm thử (≥ 5 Test Cases)

- **Đối chiếu báo cáo kiểm thử (`docs/21-test-report.md`):** Nhóm khai báo 18 test tự động (17 mặc định Pass + 1 hiệu năng opt-in), 0 bug mở.
- **Thực thi lại trên `1b08d17`:** `npm test` → **17/17 PASS** (`3.88s`, 1 perf test skipped).
- **Rà soát chi tiết 6 Test Cases (kết hợp test gốc của nhóm và ca biên/bảo mật bị bỏ sót):**

| # | Test Case | Nguồn | Mục tiêu & Đối chiếu `docs/21-test-report.md` | Kết quả thực thi trên `1b08d17` | Nhận xét chất lượng kiểm thử |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Test 5** (*Đăng ký ở & xếp chỗ, chống trùng*) | `server/test/integration.test.js` | Khớp `docs/21`: kiểm tra duyệt đơn và chống xếp trùng 1 giường. | **PASS** | Thiếu ca kiểm tra **khác giới tính tòa nhà** (nam vào tòa nữ) → bỏ lọt `BUG-02`. |
| **2** | **Test 6** (*Quản lý tài khoản & đặt lại mật khẩu*) | `server/test/integration.test.js:352` | Khớp `docs/21`: kiểm tra Admin gọi `POST /users/:id/reset-password` trả `200` và đăng nhập lại bằng mật khẩu mới. | **PASS** | **Không kiểm tra JWT cũ sau khi reset** → bỏ lọt `SEC-02`. |
| **3** | **Test 7** (*Hợp đồng: gia hạn, chuyển phòng, trả phòng*) | `server/test/integration.test.js:374` | Khớp `docs/21`: kiểm tra vòng đời hợp đồng & lịch sử. | **PASS** | Không kiểm tra chuyển phòng sang tòa khác giới tính (`BUG-02`). |
| **4** | **Test 8** (*Hóa đơn: tính tiền, thanh toán, phân quyền*) | `server/test/integration.test.js:452` | Khớp `docs/21`: chỉ test tạo hóa đơn hợp lệ & thanh toán. | **PASS** | **Thiếu toàn bộ ca biên/ngoại lệ**: tiền âm, chỉ số `end < start`, `PUT` đảo trạng thái hóa đơn `paid → unpaid` → bỏ lọt `BUG-01`. |
| **5** | **Test 16** (*Đổi mật khẩu lần đầu & vô hiệu hóa phiên cũ*) | `server/test/import-change-password.test.js` | Khớp `docs/21`: kiểm tra `auth.js` tăng `token_version` khi sinh viên tự đổi mật khẩu. | **PASS** | Test kỹ cho `auth.js` nhưng không áp dụng tiêu chuẩn tương tự cho `users.js` (`reset-password`). |
| **6** | **Bộ test bổ sung DR11** (`DR11-BUG-02`, `DR11-BUG-01`, `DR11-SEC-02`) | `server/test/dr11-review-fixes.test.js` | Kiểm thử trực tiếp 3 khoảng trống trên đối với bản giao nộp `1b08d17`. | **0/3 PASS (3/3 FAIL)** trên `1b08d17` | Chứng minh báo cáo *"0 bug mở"* chưa phản ánh đủ các lỗi nghiệp vụ & bảo mật trọng yếu. |

---

## 2. DR08 — Code Review (≥ 2 Pull Requests có thay đổi logic nghiệp vụ / thiết kế)

Nguồn: `172880_SE_Nhóm 10_Checklist_V2.xlsx` (sheet `Commits & PRs`) & `git show` trên `trantuan321/ktx-management`.

### PR #18 — `Merge pull request #18 from trantuan321/trongsupham318-patch-1`
- **Merge SHA:** `1d16aba` (commit con `22fdb69`, ngày 14/12/2026, tác giả: `trongsupham318` — Trần Xuân Trọng).
- **Phạm vi thay đổi:** `server/src/routes/applications.js` (`+19 / -1` dòng).
- **Mục đích:** Cập nhật logic xử lý đơn đăng ký ở KTX (`POST /api/applications/:id/approve`).
- **Phân tích lỗi logic & quy trình:**
  1. **Lọt lỗi nghiệp vụ L3 (`BUG-02`):** Truy vấn giường chỉ `JOIN rooms` mà không `JOIN buildings`, bỏ sót kiểm tra `buildings.gender` vs `students.gender`, cho phép duyệt sinh viên nam vào tòa nữ.
  2. **Thiếu tái sử dụng (vi phạm DRY):** Logic kiểm tra giường trống/phòng trống viết trực tiếp trong route thay vì dùng chung hàm với `routes/contracts.js`.
  3. **Quy trình review:** Tác giả tự merge PR mà không có code review từ thành viên khác.

### PR #5 — `Merge pull request #5 from trantuan321/trantuan321-patch-2`
- **Merge SHA:** `561e546` (commit con `02e4f53`, ngày 14/12/2026, tác giả: `PhanPhamTuanAnh`).
- **Phạm vi thay đổi:** `server/src/app.js` (`+40 / -1`), `server/src/config.js` (`+5`), `server/src/db.js` (`+2 / -1`).
- **Mục đích:** Cập nhật cấu hình ứng dụng, kết nối DB và middleware xử lý lỗi trung tâm.
- **Phân tích lỗi bảo mật & bảo trì:**
  1. **Rủi ro bảo mật (`SEC-04`):** `config.js` đặt giá trị fallback công khai cho `JWT_SECRET` (nếu môi trường deploy quên set biến môi trường, bất kỳ ai đọc repo cũng tự ký được JWT admin).
  2. **Commit message mơ hồ:** Ghi `"Add files via upload"` qua GitHub Web UI, không mô tả lý do thay đổi 3 file lõi hệ thống.

### Nhận xét chung về chất lượng PR của Nhóm 10
- Trong tổng số **35 PR đã merge**, có tới **16 PR là commit rỗng** (*"Upload tệp qua GitHub (nội dung không đổi)"*, ví dụ PR #15, #19–#26, #28–#29, #32–#35) và **95% commit đẩy qua GitHub Web UI**, làm giảm mạnh hiệu quả kiểm soát chất lượng qua Pull Request.
