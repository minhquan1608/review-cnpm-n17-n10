# DR11 – Before / After, Nhóm 10 (QLKTX)

Cùng một bộ kiểm thử tự động (`server/test/dr11-review-fixes.test.js`, 4 ca độc lập), chỉ khác mã nguồn `server/src/`. Ngoài kiểm thử tự động, hệ thống còn được khởi động thật qua `node server/src/index.js` trên 2 cổng (`4311` cho `1b08d17` và `4312` cho `25e49d3`) để đối chứng trực tiếp qua HTTP.

| Hạng mục | `DR-D01` (Giới tính tòa nhà) | `DR-D02` (`paid → unpaid` & tiền phòng âm) | `DR-D03` (Thu hồi JWT khi reset MK) |
| :--- | :--- | :--- | :--- |
| **Nhánh sửa lỗi** | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) |
| **Commit gốc (`main`)** | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) |
| **Chỉ có test (chưa sửa)** | [`4c2c30c`](https://github.com/minhquan1608/ktx-management/commit/4c2c30c01e1ddf0758b4d2fb942b972716a349e5) | [`4c2c30c`](https://github.com/minhquan1608/ktx-management/commit/4c2c30c01e1ddf0758b4d2fb942b972716a349e5) | [`4c2c30c`](https://github.com/minhquan1608/ktx-management/commit/4c2c30c01e1ddf0758b4d2fb942b972716a349e5) |
| **Before (FAIL)** | [**Fail:** duyệt nam vào tòa nữ B trả `200` (mong `409`)](logs/01_before_fail.txt) | [**Fail riêng 2 ca:** `DR-D02a` đảo `paid → unpaid` trả `200` (mong `409`); `DR-D02b` tiền phòng `-500000` trả `201` (mong `400`)](logs/01_before_fail.txt) | [**Fail:** JWT cũ gọi `/auth/me` trả `200` (mong `401`)](logs/01_before_fail.txt) |
| **Commit đã sửa** | [`25e49d3`](https://github.com/minhquan1608/ktx-management/commit/25e49d3647414fe0f2b5ac0598f359575ee90515) | [`25e49d3`](https://github.com/minhquan1608/ktx-management/commit/25e49d3647414fe0f2b5ac0598f359575ee90515) | [`25e49d3`](https://github.com/minhquan1608/ktx-management/commit/25e49d3647414fe0f2b5ac0598f359575ee90515) |
| **After (PASS)** | [**Pass** (`409` trên duyệt đơn, tạo HĐ, chuyển phòng)](logs/02_after_pass.txt) | [**Pass** (`409` đảo/sửa `paid`; `400` tiền phòng âm)](logs/02_after_pass.txt) | [**Pass** (`401` token cũ; `200` mật khẩu mới)](logs/02_after_pass.txt) |
| **Diff thuần sửa lỗi** | [`compare/4c2c30c...25e49d3`](https://github.com/minhquan1608/ktx-management/compare/4c2c30c...25e49d3) · [Patch](logs/04_dr11_git_diff.patch) | [`compare/4c2c30c...25e49d3`](https://github.com/minhquan1608/ktx-management/compare/4c2c30c...25e49d3) · [Patch](logs/04_dr11_git_diff.patch) | [`compare/4c2c30c...25e49d3`](https://github.com/minhquan1608/ktx-management/compare/4c2c30c...25e49d3) · [Patch](logs/04_dr11_git_diff.patch) |
| **Ca đối chứng (phải giữ nguyên)** | Nam vào tòa `male` (`200`) và chuyển sang tòa `mixed` (`200`) đều hợp lệ. | Chỉ số `end < start` giữ nguyên quy tắc `max(0, end - start) = 0` của `docs/13` (`201`, tiền điện `0`); `PUT` khi hóa đơn còn `unpaid` vẫn hợp lệ (`200`). | Token của sinh viên khác (`sv02`) không bị ảnh hưởng (`200`); đăng nhập bằng mật khẩu mới lấy `newToken` trả `200`. |

---

## Đoạn code quyết định

### 1. `DR-D01` — `server/src/contracts.js` + `routes/applications.js` + `routes/contracts.js`
```js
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

### 2. `DR-D02` — `server/src/routes/invoices.js`
```js
// Khóa bất biến hóa đơn đã thanh toán trong PUT /api/invoices/:id (đúng docs/13 L58-72)
if (current.status === 'paid') {
  throw conflict('Hóa đơn đã thanh toán không thể chỉnh sửa hoặc đảo trạng thái.');
}

// Validate tiền phòng / đơn giá / chỉ số không âm trong buildInvoiceValues(...)
if (numRoomFee < 0) throw badRequest('Tiền phòng không được nhỏ hơn 0.');
// Giữ nguyên công thức max(0, end - start) của docs/13 L20-38, L131-134
```

### 3. `DR-D03` — `server/src/routes/users.js`
```js
// Trước (1b08d17): quên tăng token_version
db.prepare('UPDATE users SET password_hash = ? WHERE id = ?').run(hashPassword(String(password)), id);

// Sau (25e49d3): đồng bộ với routes/auth.js:85, vô hiệu hóa ngay mọi JWT cũ
db.prepare(
  'UPDATE users SET password_hash = ?, token_version = token_version + 1 WHERE id = ?',
).run(hashPassword(String(password)), id);
```

---

## Hồi quy toàn bộ backend & Chạy lại sản phẩm HTTP

| Bản | Lệnh / Cách chạy | Kết quả | Log |
| :--- | :--- | :--- | :--- |
| Gốc `1b08d17` | `npm test` | **17/17 Pass** (1 perf test skipped) | — |
| Chỉ có test `4c2c30c` (Before) | `node --test server/test/dr11-review-fixes.test.js` | **0/4 Pass, 4/4 Fail** | [01_before_fail.txt](logs/01_before_fail.txt) |
| Đã sửa `25e49d3` (After) | `node --test server/test/dr11-review-fixes.test.js` | **4/4 Pass, 0 Fail** (kèm toàn bộ ca đối chứng) | [02_after_pass.txt](logs/02_after_pass.txt) |
| **Full Regression `25e49d3`** | **`npm test`** | **21/21 Pass, 0 Fail** (17 ca gốc + 4 ca mới, 1 skipped) | [03_regression_full_pass.txt](logs/03_regression_full_pass.txt) |
| **Chạy lại App HTTP thật** | `node server/src/index.js` trên cổng `4311` (`1b08d17`) vs `4312` (`25e49d3`) | `DR-D01`: `200 → 409`; `DR-D02a`: `200 → 409`; `DR-D02b`: `201 → 400`; `DR-D03`: `200 → 401` | [05_app_http_before_vs_after.txt](logs/05_app_http_before_vs_after.txt) |

---

## Phạm vi ảnh hưởng của bản sửa & Đề xuất cải tiến
- **`DR-D01`:** Không làm ảnh hưởng luồng tòa `mixed` và luồng nhượng chỗ (`transferService.js`, Test 11 & 12 vẫn Pass). Giới hạn: sinh viên có `gender = 'other'` hiện bị chặn vào tòa `male`/`female` và chỉ xếp được vào tòa `mixed`.
- **`DR-D02`:** Khóa sửa/đảo ngược hóa đơn đã `paid` qua `PUT` (đúng `docs/13:58-72`); hóa đơn `unpaid` vẫn cập nhật bình thường và chỉ số ngược `end < start` giữ nguyên quy tắc `max(0, end - start)` của `docs/13:20-38,131-134`. **Đề xuất cải tiến:** nếu nhóm muốn ngăn nhập nhầm chỉ số ngược thay vì kẹp về `0`, cần cập nhật lại quy tắc trong `docs/13` trước khi trả `400`, đồng thời bổ sung luồng hủy/điều chỉnh thanh toán có audit log cho trường hợp thu nhầm.
- **`DR-D03`:** Chỉ tăng `token_version` của đúng `id` được reset (`WHERE id = ?`), vô hiệu hóa mọi phiên/thiết bị cũ của tài khoản đó mà không ảnh hưởng người dùng khác.

---

## Tự chạy lại kiểm chứng (3 lệnh)

```bash
git clone https://github.com/minhquan1608/ktx-management && cd ktx-management && npm ci
git checkout 4c2c30c && node --test server/test/dr11-review-fixes.test.js   # Before: 0/4 Pass (4 Fail)
git checkout 25e49d3 && node --test server/test/dr11-review-fixes.test.js   # After:  4/4 Pass
npm test                                                                    # Full Regression: 21/21 Pass
```
