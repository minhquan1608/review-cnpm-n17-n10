# DR11 – Before / After, Nhóm 10 (QLKTX)

Cùng một bộ kiểm thử tự động (`server/test/dr11-review-fixes.test.js`, **5 ca độc lập** phủ **03 lỗi mức L3 + 01 lỗi mức L4**), chỉ khác mã nguồn `server/src/`. Ngoài kiểm thử tự động, hệ thống còn được khởi động thật qua `node server/src/index.js` trên 2 cổng (`4321` cho `1b08d17` và `4322` cho `ba8fdca`) để đối chứng trực tiếp qua HTTP.

| Hạng mục | `DR-D01` (**L3** — Giới tính tòa nhà) | `DR-D02` (**L3** — `paid → unpaid` & tiền phòng âm) | `DR-D03` (**L3** — Thu hồi JWT khi reset MK) | `DR-D04` (**L4** — `ON DELETE CASCADE` xóa sổ công nợ & tài khoản mồ côi) |
| :--- | :--- | :--- | :--- | :--- |
| **Nhánh sửa lỗi** | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) | [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token) |
| **Commit gốc (`main`)** | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) |
| **Chỉ có test (chưa sửa)** | [`93d4c54`](https://github.com/minhquan1608/ktx-management/commit/93d4c54b11fdc205e1c618f5bf87f6e46646c438) | [`93d4c54`](https://github.com/minhquan1608/ktx-management/commit/93d4c54b11fdc205e1c618f5bf87f6e46646c438) | [`93d4c54`](https://github.com/minhquan1608/ktx-management/commit/93d4c54b11fdc205e1c618f5bf87f6e46646c438) | [`93d4c54`](https://github.com/minhquan1608/ktx-management/commit/93d4c54b11fdc205e1c618f5bf87f6e46646c438) |
| **Before (FAIL)** | [**Fail:** duyệt nam vào tòa nữ B trả `200` (mong `409`)](logs/01_before_fail.txt) | [**Fail riêng 2 ca:** `DR-D02a` đảo `paid → unpaid` trả `200` (mong `409`); `DR-D02b` tiền phòng `-500000` trả `201` (mong `400`)](logs/01_before_fail.txt) | [**Fail:** JWT cũ gọi `/auth/me` trả `200` (mong `401`)](logs/01_before_fail.txt) | [**Fail:** `DELETE /students/6` & `/beds/27` trả `200`, xóa sạch 2 hóa đơn lịch sử (giảm `paidTotal` `-1,65M` & `unpaidTotal` `-1,70M`), để `sv06` mồ côi đăng nhập `200` & khóa bị lỗi `400`](logs/01_before_fail.txt) |
| **Commit đã sửa** | [`ba8fdca`](https://github.com/minhquan1608/ktx-management/commit/ba8fdca804e4641aefff0518ff94446a51239caa) | [`ba8fdca`](https://github.com/minhquan1608/ktx-management/commit/ba8fdca804e4641aefff0518ff94446a51239caa) | [`ba8fdca`](https://github.com/minhquan1608/ktx-management/commit/ba8fdca804e4641aefff0518ff94446a51239caa) | [`ba8fdca`](https://github.com/minhquan1608/ktx-management/commit/ba8fdca804e4641aefff0518ff94446a51239caa) |
| **After (PASS)** | [**Pass** (`409` trên duyệt đơn, tạo HĐ, chuyển phòng)](logs/02_after_pass.txt) | [**Pass** (`409` đảo/sửa `paid`; `400` tiền phòng âm)](logs/02_after_pass.txt) | [**Pass** (`401` token cũ; `200` mật khẩu mới)](logs/02_after_pass.txt) | [**Pass** (`409` bảo toàn toàn vẹn HĐ & 2 hóa đơn lịch sử; xóa SV sạch `200` đồng thời khóa & thu hồi JWT `401`)](logs/02_after_pass.txt) |
| **Diff thuần sửa lỗi** | [`compare/93d4c54...ba8fdca`](https://github.com/minhquan1608/ktx-management/compare/93d4c54...ba8fdca) · [Patch](logs/04_dr11_git_diff.patch) | [`compare/93d4c54...ba8fdca`](https://github.com/minhquan1608/ktx-management/compare/93d4c54...ba8fdca) · [Patch](logs/04_dr11_git_diff.patch) | [`compare/93d4c54...ba8fdca`](https://github.com/minhquan1608/ktx-management/compare/93d4c54...ba8fdca) · [Patch](logs/04_dr11_git_diff.patch) | [`compare/93d4c54...ba8fdca`](https://github.com/minhquan1608/ktx-management/compare/93d4c54...ba8fdca) · [Patch](logs/04_dr11_git_diff.patch) |
| **Ca đối chứng (phải giữ nguyên)** | Nam vào tòa `male` (`200`) và chuyển sang tòa `mixed` (`200`) đều hợp lệ. | Chỉ số `end < start` giữ nguyên quy tắc `max(0, end - start) = 0` của `docs/13` (`201`, tiền điện `0`); `PUT` khi hóa đơn còn `unpaid` vẫn hợp lệ (`200`). | Token của sinh viên khác (`sv02`) không bị ảnh hưởng (`200`); đăng nhập bằng mật khẩu mới lấy `newToken` trả `200`. | Sinh viên mới chưa từng có hợp đồng/hóa đơn vẫn xóa được (`200`), đồng thời tài khoản liên kết bị khóa `is_active = 0` + tăng `token_version` (`GET /auth/me` → `401`, login → `401`). |

---

## Đoạn code quyết định

### 1. `DR-D01` (L3) — `server/src/contracts.js` + `routes/applications.js` + `routes/contracts.js`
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

### 2. `DR-D02` (L3) — `server/src/routes/invoices.js`
```js
// Khóa bất biến hóa đơn đã thanh toán trong PUT /api/invoices/:id (đúng docs/13 L58-72)
if (current.status === 'paid') {
  throw conflict('Hóa đơn đã thanh toán không thể chỉnh sửa hoặc đảo trạng thái.');
}

// Validate tiền phòng / đơn giá / chỉ số không âm trong buildInvoiceValues(...)
if (numRoomFee < 0) throw badRequest('Tiền phòng không được nhỏ hơn 0.');
// Giữ nguyên công thức max(0, end - start) của docs/13 L20-38, L131-134
```

### 3. `DR-D03` (L3) — `server/src/routes/users.js`
```js
// Trước (1b08d17): quên tăng token_version
db.prepare('UPDATE users SET password_hash = ? WHERE id = ?').run(hashPassword(String(password)), id);

// Sau (ba8fdca): đồng bộ với routes/auth.js:85, vô hiệu hóa ngay mọi JWT cũ
db.prepare(
  'UPDATE users SET password_hash = ?, token_version = token_version + 1 WHERE id = ?',
).run(hashPassword(String(password)), id);
```

### 4. `DR-D04` (L4) — `server/src/schema.sql` + `server/src/contracts.js` + 4 route `DELETE` (`buildings.js`, `rooms.js`, `beds.js`, `students.js`) + `routes/users.js`
```sql
-- schema.sql: đổi ON DELETE CASCADE -> ON DELETE RESTRICT trên sổ hợp đồng và sổ hóa đơn
CREATE TABLE IF NOT EXISTS contracts (
  ...
  student_id INTEGER NOT NULL REFERENCES students(id) ON DELETE RESTRICT,
  room_id INTEGER NOT NULL REFERENCES rooms(id) ON DELETE RESTRICT,
  bed_id INTEGER NOT NULL REFERENCES beds(id) ON DELETE RESTRICT, ...
);
CREATE TABLE IF NOT EXISTS invoices (
  ...
  contract_id INTEGER NOT NULL REFERENCES contracts(id) ON DELETE RESTRICT, ...
);
```
```js
// server/src/contracts.js: guard tập trung chặn xóa thực thể đã phát sinh lịch sử tài chính
export function assertNoHistoricalLedger(entityType, entityId, label) { ... }

// server/src/routes/students.js: khi xóa sinh viên sạch (chưa có HĐ/HĐơn),
// khóa và thu hồi ngay phiên của tài khoản liên kết trong cùng transaction
db.prepare(
  `UPDATE users SET is_active = 0, student_id = NULL, token_version = token_version + 1
    WHERE student_id = ?`,
).run(id);
```

---

## Hồi quy toàn bộ backend & Chạy lại sản phẩm HTTP

| Bản | Lệnh / Cách chạy | Kết quả | Log |
| :--- | :--- | :--- | :--- |
| Gốc `1b08d17` | `npm test` | **17/17 Pass** (1 perf test skipped) | — |
| Chỉ có test `93d4c54` (Before) | `node --test server/test/dr11-review-fixes.test.js` | **0/5 Pass, 5/5 Fail** | [01_before_fail.txt](logs/01_before_fail.txt) |
| Đã sửa `ba8fdca` (After) | `node --test server/test/dr11-review-fixes.test.js` | **5/5 Pass, 0 Fail** (kèm toàn bộ ca đối chứng) | [02_after_pass.txt](logs/02_after_pass.txt) |
| **Full Regression `ba8fdca`** | **`npm test`** | **22/22 Pass, 0 Fail** (17 ca gốc + 5 ca DR11, 1 skipped) | [03_regression_full_pass.txt](logs/03_regression_full_pass.txt) |
| **Chạy lại App HTTP thật** | `node server/src/index.js` trên cổng `4321` (`1b08d17`) vs `4322` (`ba8fdca`) | `DR-D01`: `200 → 409`; `DR-D02a`: `200 → 409`; `DR-D02b`: `201 → 400`; `DR-D03`: `200 → 401`; `DR-D04`: `DELETE /students/6` & `/beds/27` `200/200` xóa sổ 2 hóa đơn (`paidTotal 9,5M→7,85M`, `unpaidTotal 5,31M→3,61M`) + `sv06` mồ côi `400` → **`409/409` bảo toàn 100% (`11,5M / 3,7M`)** & xóa SV sạch thu hồi JWT `401` | [05_app_http_before_vs_after.txt](logs/05_app_http_before_vs_after.txt) |

---

## Phạm vi ảnh hưởng của bản sửa & Đề xuất cải tiến
- **`DR-D01` (L3):** Không làm ảnh hưởng luồng tòa `mixed` và luồng nhượng chỗ (`transferService.js`, Test 11 & 12 vẫn Pass). Giới hạn: sinh viên có `gender = 'other'` hiện bị chặn vào tòa `male`/`female` và chỉ xếp được vào tòa `mixed`.
- **`DR-D02` (L3):** Khóa sửa/đảo ngược hóa đơn đã `paid` qua `PUT` (đúng `docs/13:58-72`); hóa đơn `unpaid` vẫn cập nhật bình thường và chỉ số ngược `end < start` giữ nguyên quy tắc `max(0, end - start)` của `docs/13:20-38,131-134`.
- **`DR-D03` (L3):** Chỉ tăng `token_version` của đúng `id` được reset (`WHERE id = ?`), vô hiệu hóa mọi phiên cũ của tài khoản đó mà không ảnh hưởng người dùng khác (`sv02`).
- **`DR-D04` (L4):** Chuyển ràng buộc khóa ngoại ở tầng DB từ `ON DELETE CASCADE` sang `ON DELETE RESTRICT` cho `contracts` và `invoices` kết hợp kiểm tra tập trung `assertNoHistoricalLedger` ở cả 4 route xóa (`buildings`, `rooms`, `beds`, `students`), ngăn triệt để việc xóa sổ sổ cái tài chính (đúng nguyên tắc truy thu sau thanh lý tại `docs/13:145`), đồng thời tự khóa & tăng `token_version` khi xóa sinh viên sạch và cho phép Admin khóa tài khoản mồ côi hiện hữu (`users.js`). `seedDatabase({ force: true })` tiếp tục hoạt động bình thường vì tắt `PRAGMA foreign_keys` khi làm sạch dữ liệu mẫu.

---

## Tự chạy lại kiểm chứng (3 lệnh)

```bash
git clone https://github.com/minhquan1608/ktx-management && cd ktx-management && npm ci
git checkout 93d4c54 && node --test server/test/dr11-review-fixes.test.js   # Before: 0/5 Pass (5 Fail)
git checkout ba8fdca && node --test server/test/dr11-review-fixes.test.js   # After:  5/5 Pass
npm test                                                                    # Full Regression: 22/22 Pass
```
