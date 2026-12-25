# Nhóm 17 (ASHES) — UR01 & UR02: Rà soát Yêu cầu người dùng & Nghiệm thu chức năng

- **Repo & Commit giao nộp:** `BooZDev/mini-apartment-management`, nhánh `main`, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (`21/12/2026 21:38`).
- **Thời điểm chạy xác minh trực tiếp trên `cb83bb1`:** `25/12/2026 00:42` (`BUG-09` & `P103` tại [logs/02_cb83bb1_ui_screenshots_log.txt](./logs/02_cb83bb1_ui_screenshots_log.txt)), `25/12/2026 15:03–15:21` (23 AC & 4 kịch bản L3/L4 tại [logs/03_cb83bb1_l3_l4_and_23ac_verification.txt](./logs/03_cb83bb1_l3_l4_and_23ac_verification.txt) và [logs/04_cb83bb1_l3_l4_screenshots_log.txt](./logs/04_cb83bb1_l3_l4_screenshots_log.txt)).
- **Đối tượng rà soát:** `BusinessProblem.md`, `UserStories.md`, `PrioritizedBacklog.md`, `BusinessRules.md`, 3 đặc tả chi tiết `us-10.md` (7 AC), `us-09.md` (10 AC), `us-16.md` (6 AC), `bug-report.md` và `172880_SE_17_Checklist_v2.xlsx`.
- **Nguyên tắc lựa chọn:** Chọn **3 User Stories thuộc 3 nhóm nghiệp vụ cốt lõi khác nhau** (`US-10`, `US-09`, `US-16` — không chọn đăng nhập/đăng xuất); chọn bảo vệ **03 lỗi chính mức L3–L4** (`UR-F01` L4, `UR-F02` L4, `UR-F04` L3), phân tách riêng điểm đặc tả còn thiếu (`UR-F03`, không chọn bảo vệ) và bổ sung **02 lỗi dự phòng** (`UR-F05` `BUG-09` và `UR-F06` nhãn phòng bảo trì `P103`).

---

## 1. UR01 — Rà soát Yêu cầu người dùng (Product Vision & Acceptance Criteria)

### 1.1. Tóm tắt bài toán & Product Vision
- **Bài toán:** Phần mềm quản lý chung cư mini cho thuê **ASHES**, phục vụ 5 vai trò (Quản trị hệ thống, Chủ nhà, Quản lý, Kế toán, Người thuê).
- **Giá trị cốt lõi:** Tự động hóa chu trình lập hóa đơn hằng tháng (`G1`), kiểm soát công nợ/thu tiền minh bạch (`G2`), cổng tự phục vụ cho người thuê (`G3`), báo cáo doanh thu – thu chi – lợi nhuận cho chủ nhà (`G4`) và kiểm soát dấu vết điều chỉnh/nhật ký (`G5`).

### 1.2. Đánh giá 3 User Stories & 23 Acceptance Criteria

| US ID | Nhóm nghiệp vụ | Khớp Product Vision? | Đánh giá tính rõ ràng, đầy đủ, kiểm thử được của AC | Phát hiện thiếu / mâu thuẫn giữa các artefact |
| :--- | :--- | :--- | :--- | :--- |
| **US-10** (*Gửi yêu cầu thay đổi người ở*, 7 AC) | Cổng người thuê & quản lý người ở | **Khớp** (`G3`, `BR-13..15`) | Cấu trúc Given–When–Then rõ ràng, liệt kê đủ 3 thao tác `ADD`, `MOVE_OUT`, `UPDATE` và dữ liệu mẫu `occupantId` (`us-10.md` mục 2 & 4). | Mâu thuẫn hợp đồng API giữa hai đầu đọc của người thuê (`TEN-01` `GET /me/room` và `TEN-06` `GET /me/contract` gọi `toOccupantSummary(..., 'NAME_ONLY')`, không trả `id` & `moveOutDate`) với `TEN-07` (`POST /me/requests` bắt buộc có `occupantId` cho `MOVE_OUT`/`UPDATE`) → trên giao diện người thuê không gửi được 2/3 loại yêu cầu của `US-10` (**`UR-F01` — L4**). Ngoài ra `GET /requests` & `GET /requests/:id` trả CCCD 12 số trần không ghi nhật ký `PERSONAL_DATA_VIEWED`. |
| **US-09** (*Gia hạn, kết thúc và thanh lý hợp đồng*, 10 AC) | Vòng đời hợp đồng & thanh lý / cọc | **Khớp** (`G1`, `G2`, `BR-11`, `BR-38`) | Bao phủ đầy đủ gia hạn, trùng thời gian, chốt công tơ, cấn cọc bật/tắt, hủy trước ngày vào ở (`AC-09-08`) và idempotency (`AC-09-10`). | 1) `BR-21` quy định tháng đầu của hợp đồng (vào ở giữa tháng) tính tiền phòng và các khoản cố định theo số ngày ở, nhưng `invoices_room_period_uk` (`init_schema.sql:352`) khóa hóa đơn tháng theo phòng → hợp đồng mới giữa tháng không được lập hóa đơn cho các ngày đầu (**`UR-F02` — L4**).<br>2) `AC-09-08` hoàn đủ cọc chỉ áp dụng khi *"không có khoản phải thu"*, còn `BR-26` chỉ nêu *"kết thúc trước hạn"* chứ chưa nêu riêng trường hợp hủy khi chưa ở ngày nào đối với hợp đồng `rentCycleMonths >= 2` đã lập sẵn hóa đơn `RENT_CYCLE` → điểm đặc tả còn thiếu cần nhóm làm rõ (**`UR-F03` — Không chọn bảo vệ**). |
| **US-16** (*Thêm khoản phát sinh trước khi phát hành*, 6 AC) | Khoản thu, chỉ số & hóa đơn | **Khớp** (`G1`, `G5`, `BR-17`, `BR-36`) | Rõ mã lỗi HTTP (`400`, `409`, `404`, `403`) và hành vi xem trước/phát hành kỳ tháng. | Thiếu quy định nối liền giữa `extra_charges` (`US-16`, `BIL-06`) với luồng thanh lý sớm (`US-09`, `CTR-04`/`CTR-08`, `AC-09-04`): khi phòng chưa phát hành hóa đơn tháng làm thanh lý sớm, khoản phát sinh đã ghi trước đó bị bỏ qua không có cảnh báo (**`UR-F04` — L3**). Ngoài ra có 02 lỗi dự phòng tại `/billing/extra-charges`: `BUG-09` vẫn mất kỳ khi F5 (`UR-F05`) và gắn nhãn sai phòng bảo trì `P103` (`UR-F06`). |

---

## 2. UR02 — Nghiệm thu trực tiếp 23 Acceptance Criteria trên `cb83bb1`

- **Khai báo của Nhóm 17 (`172880_SE_17_Checklist_v2.xlsx`):** 34/34 User Stories trong phạm vi (307 AC) đạt **100% Done**, `17/17` lỗi trong `bug-report.md` đã sửa.
- **Tiêu chí nghiệm thu tổng hợp:** Đạt mọi AC **và** không còn lỗi hợp lệ trên luồng nghiệp vụ của US đó.

### 2.1. Tổng hợp kết quả theo từng User Story

| US ID | Số AC | Kết quả kiểm thử 23 AC (`cb83bb1`) | Sai lệch phát hiện so với khai báo `100% Done` | Minh chứng |
| :--- | :---: | :--- | :--- | :--- |
| **US-10** | 7 | **6/7 AC PASS**, **`AC-10-04` tắc ở giao diện người thuê (`UR-F01` — L4, chọn bảo vệ)** | `TEN-01` (`tenant-portal.service.ts:64`) và `TEN-06` (`:95`) dùng `toOccupantSummary(..., 'NAME_ONLY')` (`occupant-view.ts:70-71`) không trả `id`, trong khi `TEN-07` bắt buộc có `occupantId` → trên UI `/me/requests`, người thuê không gửi được 2/3 thao tác `MOVE_OUT` và `UPDATE`. | [60_cb83bb1_urf01_l4_moveout_blocked.png](./screenshots/60_cb83bb1_urf01_l4_moveout_blocked.png) · [Log 23 AC](./logs/03_cb83bb1_l3_l4_and_23ac_verification.txt) |
| **US-09** | 10 | **9/10 AC đường đơn lẻ PASS**, **đổi khách giữa tháng mất ngày đầu trái `BR-21` (`UR-F02` — L4, chọn bảo vệ)**, **`AC-09-04` bỏ sót khoản phát sinh (`UR-F04` — L3, chọn bảo vệ)**, **đặc tả thiếu ở hủy HĐ 3 tháng (`UR-F03`, không chọn bảo vệ)** | 1) Đổi khách giữa tháng `P101` bị `invoices_room_period_uk` (`init_schema.sql:352`) khóa `ALREADY_ISSUED` theo HĐ cũ → hợp đồng mới từ `26/12/2026` không được tính tiền phòng và các khoản cố định cho `26–31/12` (riêng tiền phòng mất khoảng `677.000 ₫`) (**`UR-F02`**).<br>2) Hủy `UPCOMING` 3 tháng `HDG-P104-UP3M` cấn `3.000.000 ₫` cọc vào hóa đơn trả trước `TP-20261226-P104` và còn nợ `3.581.000 ₫` đến khi Kế toán lập phiếu điều chỉnh (**`UR-F03`** — chỗ đặc tả còn thiếu). | [61_cb83bb1_urf02_l4_turnover_already_issued.png](./screenshots/61_cb83bb1_urf02_l4_turnover_already_issued.png) · [61b_cb83bb1_urf02_p101_new_contract.png](./screenshots/61b_cb83bb1_urf02_p101_new_contract.png) · [62_cb83bb1_urf03_l3_cancel_upcoming_deposit_seized.png](./screenshots/62_cb83bb1_urf03_l3_cancel_upcoming_deposit_seized.png) |
| **US-16** | 6 | **6/6 AC đơn lẻ PASS**, nhưng **bỏ sót khoản phát sinh khi thanh lý sớm (`UR-F04` — L3, chọn bảo vệ)** + 2 lỗi dự phòng (`UR-F05`, `UR-F06`) | Khoản phát sinh `"Sửa kính vỡ" 500.000 ₫` trên `P102` (thấy trong bản xem trước kỳ `12/2026` trước khi thanh lý) bị bỏ qua không cảnh báo trên hóa đơn thanh lý và phòng biến mất khỏi bản xem trước nên giao diện không còn chỗ để xóa. | [63a_cb83bb1_urf04_preview_with_500k_before_settle.png](./screenshots/63a_cb83bb1_urf04_preview_with_500k_before_settle.png) · [63_cb83bb1_urf04_l3_extra_charge_dropped_settle.png](./screenshots/63_cb83bb1_urf04_l3_extra_charge_dropped_settle.png) |

### 2.2. Bảng chi tiết kết quả kiểm chứng từng AC (23/23 AC — trích từ `logs/03_cb83bb1_l3_l4_and_23ac_verification.txt`)

| US | AC ID | Cách thử trên `cb83bb1` (`git rev-parse HEAD = cb83bb10d6a2d2202a4ecc10810cb9379097e27c`) | Kết quả thực tế | Đánh giá |
| :--- | :--- | :--- | :--- | :---: |
| **US-16** | `AC-16-01` | `quanly01` `POST /billing-periods/{cur}/extra-charges` cho phòng `P102` chưa phát hành (`150.000 ₫`) rồi gọi `GET .../preview` | HTTP `201`, xuất hiện dòng `150.000 ₫` trong preview | **PASS** |
| **US-16** | `AC-16-02` | Gửi 4 payload sai: mô tả rỗng, mô tả 101 ký tự, `amount = 0`, `amount = 15000.5` | Cả 4 ca trả `400 VALIDATION_ERROR` | **PASS** |
| **US-16** | `AC-16-03` | Thêm khoản phát sinh cho phòng `P101` đã phát hành hóa đơn kỳ `12/2026` | HTTP `409 PERIOD_ALREADY_ISSUED` | **PASS** |
| **US-16** | `AC-16-04` | `DELETE /billing-periods/{cur}/extra-charges/{id}` trước khi phát hành rồi kiểm tra lại preview | HTTP `204`, biến mất khỏi preview | **PASS** |
| **US-16** | `AC-16-05` | Thêm khoản phát sinh cho `P104` (trống), `P103` (bảo trì) và `periodId` không tồn tại | API: `P104=409`, `P103=409`, `badPeriod=404`; UI dropdown gắn nhãn `"Phòng P103 · Chưa phát hành"` (`UR-F06`, dự phòng) | **API PASS / UI dự phòng (`UR-F06`)** |
| **US-16** | `AC-16-06` | Thử `POST .../extra-charges` bằng 3 vai trò `ketoan01`, `chunha01`, `nguoithue_p101` | Cả 3 vai trò trả `403 FORBIDDEN` | **PASS** |
| **US-10** | `AC-10-01` | `nguoithue_p101` `POST /me/requests` (`OCCUPANT_CHANGE`, `ADD`, đủ 4 trường bắt buộc `"Phạm Văn D"`) | HTTP `201`, `status=PENDING`, danh sách người ở chưa đổi | **PASS** |
| **US-10** | `AC-10-02` | `quanly01` `POST /requests/{id}/approve` cho yêu cầu `ADD` ở trên | HTTP `200 (APPROVED)`, `"Phạm Văn D"` thêm vào phòng `P101`, thông báo tăng `3 → 4` | **PASS** |
| **US-10** | `AC-10-03` | Gửi yêu cầu `ADD` với tiêu đề ngắn (`3` ký tự) hoặc thiếu trường `idNumber` | Cả 2 ca trả `400 VALIDATION_ERROR` | **PASS** |
| **US-10** | `AC-10-04` | Người thuê `nguoithue_p101` mở `/me/requests` chọn `Xin người rời đi` (`MOVE_OUT`) và kiểm tra luồng duyệt `MOVE_OUT` người đứng tên | **Tầng UI người thuê tắc cứng (`UR-F01` L4):** `TEN-01` & `TEN-06` không trả `id`/`moveOutDate`, `POST MOVE_OUT` không kèm `occupantId` trả `400`, UI chặn cứng (ảnh `60`). API vẫn xử lý `409 PRIMARY_TENANT_CANNOT_MOVE_OUT` nếu có `occupantId` lấy từ Quản lý | **API PASS / UI TẮC (`UR-F01` L4)** |
| **US-10** | `AC-10-05` | `nguoithue_p101` thử gọi trực tiếp `POST /rooms/:id/occupants`, `PATCH /occupants/:id`, `MOVE_OUT` người phòng `P102`; `quanly01` thử `POST /me/requests` | `directAdd=403`, `directPatch=403`, `qlMeReq=403`, `crossRoomMoveOut=404` | **PASS** |
| **US-10** | `AC-10-06` | `quanly01` từ chối yêu cầu với `responseNote` rỗng (`400`), có lý do (`200 REJECTED`), và duyệt lại yêu cầu đã `APPROVED` (`409`) | `rejectEmpty=400`, `rejectValid=200 (REJECTED)`, `reApproveDone=409` | **PASS** |
| **US-10** | `AC-10-07` | Tài khoản chỉ đọc `nguoithue_p301` (`READ_ONLY`) gửi `POST /me/requests` (`OCCUPANT_CHANGE`) | HTTP `403 FORBIDDEN` | **PASS** |
| **US-09** | `AC-09-01` | `quanly01` gia hạn hợp đồng `P102` với phụ lục `PL-01` đến `2028-12-31` | HTTP `200`, `newEndDate=2028-12-31`, giữ nguyên ID & tài khoản | **PASS** |
| **US-09** | `AC-09-02` | Tạo hợp đồng kế tiếp trên `P203` (`2028-01-01..2028-12-31`) rồi gia hạn hợp đồng trước trùng vào `2028-06-30` | HTTP `409 CONTRACT_PERIOD_OVERLAP` | **PASS** |
| **US-09** | `AC-09-03` | Gia hạn `P102` kèm giá thuê mới `3.200.000 ₫`, xác nhận hóa đơn cũ giữ nguyên | HTTP `200`, áp dụng giá mới cho chu kỳ sau | **PASS** |
| **US-09** | `AC-09-04` | Thêm khoản phát sinh `"Sửa kính vỡ" 500.000 ₫` cho `P102` (chưa phát hành kỳ 12), sau đó thanh lý sớm `P102` | Thanh lý cơ bản chạy `200` & phòng về `VACANT`, **nhưng khoản phát sinh `500.000 ₫` bị bỏ qua không cảnh báo trên hóa đơn thanh lý (`UR-F04` L3, ảnh `63a`/`63`)** | **CƠ BẢN PASS / SÓT PHÁT SINH (`UR-F04` L3)** |
| **US-09** | `AC-09-05` | Gọi `settlement-preview` trên `P102` với `applyDeposit: true` so với `applyDeposit: false` | `true`: cấn `3.000.000`, hoàn `0`; `false`: cấn `0`, hoàn `3.000.000` | **PASS** |
| **US-09** | `AC-09-06` | Gọi `settlement-preview` trên `P102` nhưng bỏ trống chỉ số `WATER` | HTTP `400 VALIDATION_ERROR` | **PASS** |
| **US-09** | `AC-09-07` | Thanh lý `P101` (đã phát hành hóa đơn kỳ `12/2026`), kiểm tra không tính lại tiền phòng; sau đó tạo HĐ2 cho `P101` từ `26/12/2026` | Thanh lý HĐ1 không tính lại `RENT` (`AC-09-07` PASS), **nhưng HĐ2 giữa tháng trên `P101` bị khóa `ALREADY_ISSUED` theo HĐ1, mất `26–31/12` trái `BR-21` (`UR-F02` L4, ảnh `61`/`61b`)** | **PASS (HĐ1) / HỎNG ĐỔI KHÁCH (`UR-F02` L4)** |
| **US-09** | `AC-09-08` | Hủy hợp đồng `UPCOMING` 1 tháng (`P303`, không có khoản phải thu) vs `UPCOMING` 3 tháng (`P104`, có hóa đơn trả trước `TP-20261226-P104` `6.581.000 ₫`) | 1 tháng (không có khoản phải thu): hoàn đủ `3.000.000 ₫` (**PASS**). 3 tháng (có hóa đơn trả trước): cấn `3.000.000 ₫` cọc & còn nợ `3.581.000 ₫` đến khi Kế toán lập phiếu điều chỉnh (**đặc tả còn thiếu — `UR-F03`, không chọn bảo vệ**) | **PASS (không nợ) / ĐẶC TẢ THIẾU (`UR-F03`)** |
| **US-09** | `AC-09-09` | `ketoan01` và `chunha01` thử gọi `POST /contracts/:id/renew` và `POST /contracts/:id/end` | Cả 4 ca đều bị chặn `403 FORBIDDEN` | **PASS** |
| **US-09** | `AC-09-10` | Gửi lặp `POST /contracts/:id/end` với cùng khóa `Idempotency-Key` | HTTP `200`, trả nguyên `settlementInvoice.id` cũ, không nhân bản | **PASS** |
