# DR11 – Before / After, Nhóm 10 (QLKTX)

Cùng một bộ kiểm thử tự động (`server/test/dr11-review-fixes.test.js`), chỉ khác mã nguồn `server/src/`. Mọi ca kiểm thử đều chạy trên CSDL SQLite độc lập sinh mới trong `os.tmpdir()`.

| Hạng mục | `DR-D01` (`BUG-02` — Giới tính tòa nhà) | `DR-D02` (`BUG-01` — Toàn vẹn & trạng thái hóa đơn) | `DR-D03` (`SEC-02` — Thu hồi JWT khi reset MK) |
| :--- | :--- | :--- | :--- |
| **Nhánh sửa lỗi** | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) |
| **Commit gốc (`main`)** | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) |
| **Chỉ có test (chưa sửa)** | [`bdce0d7`](https://github.com/minhquan1608/ktx-management/commit/bdce0d7de2aee62933bc582e0c8974fa9e99b070) | [`bdce0d7`](https://github.com/minhquan1608/ktx-management/commit/bdce0d7de2aee62933bc582e0c8974fa9e99b070) | [`bdce0d7`](https://github.com/minhquan1608/ktx-management/commit/bdce0d7de2aee62933bc582e0c8974fa9e99b070) |
| **Before (FAIL)** | [**Fail:** duyệt nam vào tòa nữ B trả `200` (mong `409`)](logs/01_before_fail.txt) | [**Fail:** tiền phòng `-500000` trả `201` (mong `400`)](logs/01_before_fail.txt) | [**Fail:** JWT cũ gọi `/auth/me` trả `200` (mong `401`)](logs/01_before_fail.txt) |
| **Commit đã sửa** | [`a902af9`](https://github.com/minhquan1608/ktx-management/commit/a902af9d9b45e7909b57833102ade84e6801e814) | [`a902af9`](https://github.com/minhquan1608/ktx-management/commit/a902af9d9b45e7909b57833102ade84e6801e814) | [`a902af9`](https://github.com/minhquan1608/ktx-management/commit/a902af9d9b45e7909b57833102ade84e6801e814) |
| **After (PASS)** | [**Pass** (`409` trên duyệt đơn, tạo HĐ, chuyển phòng)](logs/02_after_pass.txt) | [**Pass** (`400` tiền âm / `end < start`; `409` đảo `paid`)](logs/02_after_pass.txt) | [**Pass** (`401` token cũ; `200` mật khẩu mới)](logs/02_after_pass.txt) |
| **Diff thuần sửa lỗi** | [`compare/bdce0d7...a902af9`](https://github.com/minhquan1608/ktx-management/compare/bdce0d7...a902af9) · [Patch](logs/04_dr11_git_diff.patch) | [`compare/bdce0d7...a902af9`](https://github.com/minhquan1608/ktx-management/compare/bdce0d7...a902af9) · [Patch](logs/04_dr11_git_diff.patch) | [`compare/bdce0d7...a902af9`](https://github.com/minhquan1608/ktx-management/compare/bdce0d7...a902af9) · [Patch](logs/04_dr11_git_diff.patch) |
| **Ca đối chứng (phải giữ nguyên)** | Nam vào tòa `male` (`200`) và chuyển sang tòa `mixed` (`200`) đều hợp lệ. | `electricityEnd === electricityStart` (`electricityFee = 0`) và `PUT` khi hóa đơn còn `unpaid` đều hợp lệ (`201`/`200`). | Token của sinh viên khác (`sv02`) không bị ảnh hưởng (`200`); đăng nhập bằng mật khẩu mới lấy `newToken` trả `200`. |

---

## Đoạn code quyết định

### 1. `DR-D01` (`BUG-02`) — `server/src/contracts.js` + `routes/applications.js` + `routes/contracts.js`
```js
// server/src/contracts.js — hàm kiểm tra dùng chung cho cả 3 luồng
export function assertBuildingGenderCompatible(studentGender, buildingGender, buildingName = '') {
  if (!buildingGender || buildingGender === 'mixed') return;
  if (studentGender !== buildingGender) {
    const targetLabel = buildingGender === 'male' ? 'nam' : 'nữ';
    const buildingSuffix = buildingName ? ` (${buildingName})` : '';
    throw conflict(
      `Giới tính sinh viên không phù hợp với khu tòa nhà dành cho ${targetLabel}${buildingSuffix}.`,
    );
  }
}
```
Áp dụng kèm `JOIN buildings b ON b.id = r.building_id` ở cả 3 điểm: `POST /api/applications/:id/approve`, `POST /api/contracts`, và `POST /api/contracts/:id/change-room`.

### 2. `DR-D02` (`BUG-01`) — `server/src/routes/invoices.js`
```js
// Validate tiền & chỉ số trong buildInvoiceValues(...)
if (numRoomFee < 0) throw badRequest('Tiền phòng không được nhỏ hơn 0.');
if (numElecEnd < numElecStart) throw badRequest('Chỉ số điện cuối kỳ phải lớn hơn hoặc bằng chỉ số đầu kỳ.');
if (numWaterEnd < numWaterStart) throw badRequest('Chỉ số nước cuối kỳ phải lớn hơn hoặc bằng chỉ số đầu kỳ.');

// Khóa bất biến hóa đơn đã thanh toán trong PUT /api/invoices/:id
if (current.status === 'paid') {
  throw conflict('Hóa đơn đã thanh toán không thể chỉnh sửa hoặc đảo trạng thái.');
}
```

### 3. `DR-D03` (`SEC-02`) — `server/src/routes/users.js`
```js
// Trước (1b08d17): quên tăng token_version
db.prepare('UPDATE users SET password_hash = ? WHERE id = ?').run(hashPassword(String(password)), id);

// Sau (a902af9): đồng bộ với routes/auth.js:85, vô hiệu hóa ngay mọi JWT cũ
db.prepare(
  'UPDATE users SET password_hash = ?, token_version = token_version + 1 WHERE id = ?',
).run(hashPassword(String(password)), id);
```

---

## Hồi quy toàn bộ backend

| Bản | Lệnh chạy | Kết quả | Log |
| :--- | :--- | :--- | :--- |
| Gốc `1b08d17` | `npm test` | **17/17 Pass** (1 perf test skipped) | — |
| Chỉ có test `bdce0d7` (Before) | `node --test server/test/dr11-review-fixes.test.js` | **0/3 Pass, 3/3 Fail** | [01_before_fail.txt](logs/01_before_fail.txt) |
| Đã sửa `a902af9` (After) | `node --test server/test/dr11-review-fixes.test.js` | **3/3 Pass, 0 Fail** (gồm toàn bộ ca đối chứng) | [02_after_pass.txt](logs/02_after_pass.txt) |
| **Full Regression `a902af9`** | **`npm test`** | **20/20 Pass, 0 Fail** (17 ca gốc + 3 ca mới, 1 skipped) | [03_regression_full_pass.txt](logs/03_regression_full_pass.txt) |

---

## Phạm vi ảnh hưởng của bản sửa
- **`DR-D01` (`BUG-02`):** Không làm ảnh hưởng luồng tòa hỗn hợp (`mixed`) và luồng nhượng chỗ (`transferService.js`, Test 11 & 12 vẫn Pass). Giới hạn: chưa thêm trigger mức SQLite nên nếu có thao tác ghi SQL trực tiếp ngoài API thì vẫn cần kiểm tra; kiểm tra đang thực thi nhất quán ở tầng ứng dụng.
- **`DR-D02` (`BUG-01`):** Khóa sửa/đảo ngược hóa đơn đã `paid` qua `PUT`; hóa đơn `unpaid` vẫn cập nhật bình thường. Nếu thực tế kế toán cần hủy thanh toán nhầm, hệ thống nên bổ sung luồng phiếu hủy/điều chỉnh có audit log thay vì ghi đè `PUT`.
- **`DR-D03` (`SEC-02`):** Chỉ tăng `token_version` của đúng `id` được reset (`WHERE id = ?`), vô hiệu hóa mọi phiên/thiết bị cũ của tài khoản đó mà không ảnh hưởng người dùng khác.

---

## Tự chạy lại kiểm chứng (3 lệnh)

```bash
git clone https://github.com/minhquan1608/ktx-management && cd ktx-management && npm ci
git checkout bdce0d7 && node --test server/test/dr11-review-fixes.test.js   # Before: 0/3 Pass (3 Fail)
git checkout a902af9 && node --test server/test/dr11-review-fixes.test.js   # After:  3/3 Pass
npm test                                                                    # Full Regression: 20/20 Pass
```
