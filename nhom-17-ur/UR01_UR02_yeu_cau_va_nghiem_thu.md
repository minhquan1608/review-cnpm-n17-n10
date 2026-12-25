# Nhóm 17 (ASHES) — UR01 & UR02: Rà soát Yêu cầu người dùng & Nghiệm thu chức năng

- **Repo & Commit giao nộp:** `BooZDev/mini-apartment-management`, nhánh `main`, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (`21/12/2026 21:38`).
- **Thời điểm chạy xác minh trực tiếp trên `cb83bb1`:** `25/12/2026 15:03–15:06` (log API tự động 23 AC + 4 lỗi L3/L4 tại [logs/03_cb83bb1_l3_l4_and_23ac_verification.txt](./logs/03_cb83bb1_l3_l4_and_23ac_verification.txt) và log chụp ảnh giao diện tại [logs/04_cb83bb1_l3_l4_screenshots_log.txt](./logs/04_cb83bb1_l3_l4_screenshots_log.txt)).
- **Đối tượng rà soát:** `BusinessProblem.md`, `UserStories.md`, `PrioritizedBacklog.md`, `BusinessRules.md`, 3 đặc tả chi tiết `us-10.md` (7 AC), `us-09.md` (10 AC), `us-16.md` (6 AC), `bug-report.md` và `172880_SE_17_Checklist_v2.xlsx`.
- **Nguyên tắc lựa chọn:** Chọn **3 User Stories thuộc 3 nhóm nghiệp vụ cốt lõi khác nhau** (Cổng người thuê & người ở `US-10`, Vòng đời hợp đồng & thanh lý/cọc `US-09`, Khoản thu/khoản phát sinh & hóa đơn `US-16` — không chọn chức năng phổ dụng như đăng nhập/đăng xuất) và **chỉ giữ lại 04 lỗi có độ phức tạp cao mức L3 và L4** (loại bỏ hoàn toàn lỗi L1/L2 khỏi danh sách phát hiện).

---

## 1. UR01 — Rà soát Yêu cầu người dùng (Product Vision & Acceptance Criteria)

### 1.1. Tóm tắt bài toán & Product Vision
- **Bài toán:** Phần mềm quản lý chung cư mini cho thuê **ASHES**, phục vụ 5 vai trò (Quản trị hệ thống, Chủ nhà, Quản lý, Kế toán, Người thuê).
- **Giá trị cốt lõi:** Tự động hóa chu trình lập hóa đơn hằng tháng (`G1`), kiểm soát công nợ/thu tiền minh bạch (`G2`), cổng tự phục vụ cho người thuê (`G3`), báo cáo doanh thu – thu chi – lợi nhuận cho chủ nhà (`G4`) và kiểm soát dấu vết điều chỉnh/nhật ký (`G5`).

### 1.2. Đánh giá 3 User Stories & 23 Acceptance Criteria

| US ID | Nhóm nghiệp vụ | Khớp Product Vision? | Đánh giá tính rõ ràng, đầy đủ, kiểm thử được của AC | Phát hiện thiếu / mâu thuẫn giữa các artefact |
| :--- | :--- | :--- | :--- | :--- |
| **US-10** (*Gửi yêu cầu thay đổi người ở*, 7 AC) | Cổng người thuê & quản lý người ở | **Khớp** (`G3`, `BR-13..15`) | Cấu trúc Given–When–Then rõ ràng, liệt kê đủ 3 thao tác `ADD`, `MOVE_OUT`, `UPDATE` và dữ liệu mẫu `occupantId` (`us-10.md` mục 2 & 4). | Mâu thuẫn hợp đồng thiết kế giữa `us-10.md` (`AC-10-04`, `AC-10-05` yêu cầu gửi `occupantId` khi `MOVE_OUT`/`UPDATE`) với `API-Specification.md` `TEN-07` & `occupant-view.ts` (`NAME_ONLY` lược bỏ hoàn toàn `id` & `moveOutDate` khỏi `/me/room` và `/me/contract`) → 2/3 thao tác chết hoàn toàn (**`UR-F01` — L4**). Ngoài ra `GET /requests` & `GET /requests/:id` trả CCCD 12 số trần không ghi nhật ký `PERSONAL_DATA_VIEWED` dù `BR-36` yêu cầu ghi nhật ký truy cập CCCD. |
| **US-09** (*Gia hạn, kết thúc và thanh lý hợp đồng*, 10 AC) | Vòng đời hợp đồng & thanh lý / cấn cọc | **Khớp** (`G1`, `G2`, `BR-11`, `BR-38`) | Bao phủ đầy đủ gia hạn, trùng thời gian, chốt công tơ, cấn cọc bật/tắt, hủy trước ngày vào ở (`AC-09-08`) và idempotency (`AC-09-10`). | 1) `AC-09-08` quy định hủy hợp đồng chưa bắt đầu thì *"hoàn đủ cọc và không lập hóa đơn thanh lý"*, nhưng không đồng bộ với quy tắc thu tiền phòng theo chu kỳ nhiều tháng (`rentCycleMonths = 3`) tự phát hành sớm hóa đơn `RENT_CYCLE` → nuốt sạch `3.000.000 ₫` cọc và tạo `3.581.000 ₫` nợ ma (**`UR-F03` — L3**).<br>2) `BR-11`/`BR-21` và `CTR-02` cho phép tạo hợp đồng mới khi phòng trả giữa tháng, nhưng thiết kế DB `invoices_room_period_uk` & `meter_readings_room_type_period_uk` lại khóa duy nhất theo `(room_id, period_id)` thay vì hợp đồng → hợp đồng mới giữa tháng mất toàn bộ hóa đơn tháng (**`UR-F02` — L4**). |
| **US-16** (*Thêm khoản phát sinh trước khi phát hành*, 6 AC) | Khoản thu, chỉ số & hóa đơn | **Khớp** (`G1`, `G5`, `BR-17`, `BR-36`) | Rõ mã lỗi HTTP (`400`, `409`, `404`, `403`) và hành vi xem trước/phát hành kỳ tháng. | Thiếu quy định nối liền giữa `extra_charges` (`US-16`, `BIL-06`) với luồng thanh lý sớm (`US-09`, `CTR-04`/`CTR-08`, `AC-09-04`): khi phòng chưa phát hành hóa đơn tháng làm thủ tục thanh lý sớm, khoản phát sinh đã ghi nhận trước đó bị bỏ rơi hoàn toàn khỏi hóa đơn thanh lý và khóa vĩnh viễn xóa kỳ hóa đơn (**`UR-F04` — L3**). |

---

## 2. UR02 — Nghiệm thu trực tiếp 23 Acceptance Criteria trên `cb83bb1`

- **Khai báo của Nhóm 17 (`172880_SE_17_Checklist_v2.xlsx`):** 34/34 User Stories trong phạm vi (307 AC) đạt **100% Done**, `17/17` lỗi trong `bug-report.md` đã sửa.
- **Tiêu chí nghiệm thu tổng hợp:** Đạt từng AC ở tầng API/nghiệp vụ **và** không còn lỗi nghiệp vụ/kiến trúc mức L3–L4 trên luồng thực thi của US đó.

### 2.1. Tổng hợp kết quả theo từng User Story

| US ID | Số AC | Kết quả kiểm thử 23 AC (`cb83bb1`) | Lỗi mức L3/L4 phát hiện so với khai báo `100% Done` | Minh chứng |
| :--- | :---: | :--- | :--- | :--- |
| **US-10** | 7 | **6/7 AC PASS**, **`AC-10-04` tắc ở UI/API người thuê (`UR-F01` — L4)** | `occupant-view.ts:71-72` (`NAME_ONLY`) xóa trường `id` & `moveOutDate` khỏi `GET /me/room` và `GET /me/contract`, khiến cả 2 luồng `MOVE_OUT` & `UPDATE` chết cứng (`POST /me/requests` trả `400`, UI `/me/requests` luôn báo *"Chưa lấy được danh sách người ở của phòng"* dù danh sách người ở bên trái có đủ 2 người). | [60_cb83bb1_urf01_l4_moveout_blocked.png](./screenshots/60_cb83bb1_urf01_l4_moveout_blocked.png) · [Log 23 AC](./logs/03_cb83bb1_l3_l4_and_23ac_verification.txt) |
| **US-09** | 10 | **8/10 AC PASS**, **`AC-09-08` FAIL (`UR-F03` — L3)**, **`AC-09-04` bỏ sót khoản phát sinh (`UR-F04` — L3)**, **đổi khách giữa tháng hỏng hóa đơn tháng (`UR-F02` — L4)** | 1) Hủy `UPCOMING` 3 tháng `HDG-P104-UP3M` trước ngày vào ở nuốt `3.000.000 ₫` cọc & để lại `3.581.000 ₫` nợ ma `TP-20261226-P104` (**`UR-F03`**).<br>2) Đổi khách giữa tháng `P101` bị `invoices_room_period_uk` khóa `ALREADY_ISSUED` theo HĐ cũ, HĐ mới không lập được hóa đơn tháng (**`UR-F02`**). | [61_cb83bb1_urf02_l4_turnover_already_issued.png](./screenshots/61_cb83bb1_urf02_l4_turnover_already_issued.png) · [62_cb83bb1_urf03_l3_cancel_upcoming_deposit_seized.png](./screenshots/62_cb83bb1_urf03_l3_cancel_upcoming_deposit_seized.png) · [Log 23 AC](./logs/03_cb83bb1_l3_l4_and_23ac_verification.txt) |
| **US-16** | 6 | **6/6 AC đơn lẻ PASS**, nhưng **mất nhất quán khi liên thông thanh lý `US-09` (`UR-F04` — L3)** | Khoản phát sinh `"Sửa kính vỡ" 500.000 ₫` trên `P102` (chưa phát hành) bị bỏ sót khỏi hóa đơn thanh lý, biến mất khỏi `/billing/extra-charges` sau thanh lý và khóa chết `DELETE /billing-periods/:id` bằng `409 PERIOD_IN_USE`. | [63_cb83bb1_urf04_l3_extra_charge_dropped_settle.png](./screenshots/63_cb83bb1_urf04_l3_extra_charge_dropped_settle.png) · [Log 23 AC](./logs/03_cb83bb1_l3_l4_and_23ac_verification.txt) |

### 2.2. Bảng chi tiết kết quả kiểm chứng từng AC (23/23 AC — trích từ `logs/03_cb83bb1_l3_l4_and_23ac_verification.txt`)

| US | AC ID | Cách thử trên `cb83bb1` (`git rev-parse HEAD = cb83bb10d6a2d2202a4ecc10810cb9379097e27c`) | Kết quả thực tế | Đánh giá |
| :--- | :--- | :--- | :--- | :---: |
| **US-16** | `AC-16-01` | `quanly01` `POST /billing-periods/{cur}/extra-charges` cho phòng `P102` chưa phát hành (`150.000 ₫`) rồi gọi `GET .../preview` | HTTP `201`, xuất hiện dòng `150.000 ₫` trong preview | **PASS** |
| **US-16** | `AC-16-02` | Gửi 4 payload sai: mô tả rỗng, mô tả 101 ký tự, `amount = 0`, `amount = 15000.5` | Cả 4 ca trả `400 VALIDATION_ERROR` | **PASS** |
| **US-16** | `AC-16-03` | Thêm khoản phát sinh cho phòng `P101` đã phát hành hóa đơn kỳ `12/2026` | HTTP `409 PERIOD_ALREADY_ISSUED` | **PASS** |
| **US-16** | `AC-16-04` | `DELETE /billing-periods/{cur}/extra-charges/{id}` trước khi phát hành rồi kiểm tra lại preview | HTTP `204`, biến mất khỏi preview | **PASS** |
| **US-16** | `AC-16-05` | Thêm khoản phát sinh cho `P104` (trống), `P103` (bảo trì) và `periodId` không tồn tại | `P104=409`, `P103=409`, `badPeriod=404` | **PASS** |
| **US-16** | `AC-16-06` | Thử `POST .../extra-charges` bằng 3 vai trò `ketoan01`, `chunha01`, `nguoithue_p101` | Cả 3 vai trò trả `403 FORBIDDEN` | **PASS** |
| **US-10** | `AC-10-01` | `nguoithue_p101` `POST /me/requests` (`OCCUPANT_CHANGE`, `ADD`, đủ 4 trường bắt buộc `"Phạm Văn D"`) | HTTP `201`, `status=PENDING`, danh sách người ở chưa đổi | **PASS** |
| **US-10** | `AC-10-02` | `quanly01` `POST /requests/{id}/approve` cho yêu cầu `ADD` ở trên | HTTP `200 (APPROVED)`, `"Phạm Văn D"` thêm vào phòng `P101`, thông báo tăng `3 → 4` | **PASS** |
| **US-10** | `AC-10-03` | Gửi yêu cầu `ADD` với tiêu đề ngắn (`3` ký tự) hoặc thiếu trường `idNumber` | Cả 2 ca trả `400 VALIDATION_ERROR` | **PASS** |
| **US-10** | `AC-10-04` | Người thuê `nguoithue_p101` mở `/me/requests` chọn `Xin người rời đi` (`MOVE_OUT`) và kiểm tra luồng duyệt `MOVE_OUT` người đứng tên | **Tầng UI/API người thuê chết cứng (`UR-F01` L4):** `GET /me/room` & `/me/contract` trả 0 trường `id`/`moveOutDate`, `POST MOVE_OUT` thiếu `id` bị `400`, UI chặn cứng (ảnh `60`). Chỉ khi mượn `id` từ Quản lý gửi hộ thì `approve` mới trả `409 PRIMARY_TENANT_CANNOT_MOVE_OUT` | **API PASS / UI TẮC (`UR-F01` L4)** |
| **US-10** | `AC-10-05` | `nguoithue_p101` thử gọi trực tiếp `POST /rooms/:id/occupants`, `PATCH /occupants/:id`, `MOVE_OUT` người phòng `P102`; `quanly01` thử `POST /me/requests` | `directAdd=403`, `directPatch=403`, `qlMeReq=403`, `crossRoomMoveOut=404` | **PASS** |
| **US-10** | `AC-10-06` | `quanly01` từ chối yêu cầu với `responseNote` rỗng (`400`), có lý do (`200 REJECTED`), và duyệt lại yêu cầu đã `APPROVED` (`409`) | `rejectEmpty=400`, `rejectValid=200 (REJECTED)`, `reApproveDone=409` | **PASS** |
| **US-10** | `AC-10-07` | Tài khoản chỉ đọc `nguoithue_p301` (`READ_ONLY`) gửi `POST /me/requests` (`OCCUPANT_CHANGE`) | HTTP `403 FORBIDDEN` | **PASS** |
| **US-09** | `AC-09-01` | `quanly01` gia hạn hợp đồng `P102` với phụ lục `PL-01` đến `2028-12-31` | HTTP `200`, `newEndDate=2028-12-31`, giữ nguyên ID & tài khoản | **PASS** |
| **US-09** | `AC-09-02` | Tạo hợp đồng kế tiếp trên `P203` (`2028-01-01..2028-12-31`) rồi gia hạn hợp đồng trước trùng vào `2028-06-30` | HTTP `409 CONTRACT_PERIOD_OVERLAP` | **PASS** |
| **US-09** | `AC-09-03` | Gia hạn `P102` kèm giá thuê mới `3.200.000 ₫`, xác nhận hóa đơn cũ giữ nguyên | HTTP `200`, áp dụng giá mới cho chu kỳ sau | **PASS** |
| **US-09** | `AC-09-04` | Thêm khoản phát sinh `"Sửa kính vỡ" 500.000 ₫` cho `P102` (chưa phát hành kỳ 12), sau đó thanh lý sớm `P102` | Thanh lý cơ bản chạy `200` & phòng về `VACANT`, **nhưng khoản phát sinh `500.000 ₫` bị bỏ sót hoàn toàn khỏi hóa đơn thanh lý (`UR-F04` L3, ảnh `63`)** | **CƠ BẢN PASS / SÓT PHÁT SINH (`UR-F04` L3)** |
| **US-09** | `AC-09-05` | Gọi `settlement-preview` trên `P102` với `applyDeposit: true` so với `applyDeposit: false` | `true`: cấn `3.000.000`, hoàn `0`, còn nợ `25.386.000`; `false`: cấn `0`, hoàn `3.000.000`, còn nợ `28.386.000` | **PASS** |
| **US-09** | `AC-09-06` | Gọi `settlement-preview` trên `P102` nhưng bỏ trống chỉ số `WATER` | HTTP `400 VALIDATION_ERROR` | **PASS** |
| **US-09** | `AC-09-07` | Thanh lý `P101` (đã phát hành hóa đơn kỳ `12/2026`), kiểm tra không tính lại tiền phòng; sau đó tạo HĐ2 cho `P101` từ `26/12/2026` | Thanh lý HĐ1 không tính lại `RENT` (`AC-09-07` PASS), **nhưng HĐ2 giữa tháng trên `P101` bị khóa `ALREADY_ISSUED` theo HĐ1 (`UR-F02` L4, ảnh `61`)** | **PASS (HĐ1) / HỎNG ĐỔI KHÁCH (`UR-F02` L4)** |
| **US-09** | `AC-09-08` | Hủy hợp đồng `UPCOMING` 1 tháng (`P303`) vs `UPCOMING` 3 tháng (`P104`, `HDG-P104-UP3M`, cọc `3.000.000 ₫`) trước ngày vào ở | 1 tháng: hoàn đủ `3.000.000 ₫`; **3 tháng (`HDG-P104-UP3M`): FAIL trực tiếp `AC-09-08` — cọc `3.000.000 ₫` bị nuốt sạch (`refund=0`) và để lại `3.581.000 ₫` nợ ma `TP-20261226-P104` (`UR-F03` L3, ảnh `62`)** | **FAIL (`UR-F03` L3)** |
| **US-09** | `AC-09-09` | `ketoan01` và `chunha01` thử gọi `POST /contracts/:id/renew` và `POST /contracts/:id/end` | Cả 4 ca đều bị chặn `403 FORBIDDEN` | **PASS** |
| **US-09** | `AC-09-10` | Gửi lặp `POST /contracts/:id/end` với cùng khóa `Idempotency-Key` | HTTP `200`, trả nguyên `settlementInvoice.id` cũ, không nhân bản | **PASS** |
