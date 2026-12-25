# Nhóm 17 (ASHES) — UR05: Kiểm thử Nghiệp vụ Hoàn chỉnh (E2E) & Đối chiếu Slide / Video Demo

- **Kịch bản E2E cốt lõi đã chọn:** Chu trình vận hành tài chính & quản lý lưu trú liên vai trò gồm **4 vai trò** (`quanly01 → ketoan01 → chunha01 → nguoithue_p101`):
  1. **Quản lý (`quanly01`):** Tạo/gia hạn/thanh lý hợp đồng (gồm chu kỳ 3 tháng `HDG-P104-UP3M` và đổi khách giữa tháng trên `P101`), ghi khoản phát sinh (`"Sửa kính vỡ" 500.000 ₫` cho `P102`), xem trước hóa đơn kỳ `12/2026` và duyệt yêu cầu thay đổi người ở (`US-10`).
  2. **Kế toán (`ketoan01`):** Ghi nhận thanh toán một phần `2.000.000 ₫` cho `HD-202612-P101` → lập phiếu điều chỉnh giảm `-85.000 ₫` (`POST /invoices/:id/adjustments`) → đối chiếu hóa đơn trả trước & thanh lý.
  3. **Chủ nhà (`chunha01`):** Duyệt phiếu điều chỉnh `-85.000 ₫` → đối chiếu báo cáo công nợ `/reports/debts` và nhật ký hoạt động `/audit-logs`.
  4. **Người thuê (`nguoithue_p101`):** Đối soát số dư hóa đơn `4.085.000 ₫ → 2.085.000 ₫ → 2.000.000 ₫` → gửi yêu cầu `OCCUPANT_CHANGE` (`ADD` thành công, `MOVE_OUT`/`UPDATE` bị chặn cứng).
- **Kết quả lõi E2E:** Đường chuẩn thu tiền + giảm trừ đồng bộ số liệu **100%** giữa Kế toán, Chủ nhà và Người thuê (`TC-UR-04` PASS). Tuy nhiên, khi nối liền các luồng vận hành thực tế giữa **Cổng người thuê ↔ Hợp đồng ↔ Khoản phát sinh ↔ Thanh lý ↔ Hóa đơn tháng**, hệ thống phát sinh **04 lỗi nghiêm trọng mức L3 và L4 (`UR-F01`–`UR-F04`)**.

---

## Đối chiếu với Slide (`bao-cao-ashes.pdf`) & Video Demo (Google Drive)

- **Slide:** `next_nest/report/slides/bao-cao-ashes.pdf` (31 trang).
- **Video demo (từ Checklist v2 dòng 51):** [Link Google Drive Video demo Nhóm 17](https://drive.google.com/file/d/1xzKEgoKuUrU40RAnNH7CRP56MUQsjGCz/view?usp=sharing) — kịch bản quay trên bản live `https://ashes.eladevz.site`.

| Hạng mục đối chiếu | Nội dung Slide / Video demo trình bày | Thực tế kiểm thử E2E độc lập trên `cb83bb1` | Điểm chưa thể hiện / Sai lệch nghiêm trọng (L3/L4) |
| :--- | :--- | :--- | :--- |
| **Thu tiền & điều chỉnh công nợ đa vai trò** | Demo thu tiền, lập & duyệt điều chỉnh đồng bộ 4 vai trò. | **Khớp 100% (`TC-UR-04` PASS):** `HD-202612-P101` giảm chính xác `4.085.000 → 2.085.000 → 2.000.000 ₫`. | Video chỉ chạy kịch bản đường chuẩn một hợp đồng tĩnh trên mỗi phòng. |
| **Cổng người thuê thay đổi người ở (`US-10`)** | Slide & Checklist công bố `34/34` story hoàn thiện 100%. | **Lệch nghiêm trọng (`UR-F01` — L4):** Chỉ nhánh `ADD` chạy được; 2/3 thao tác `MOVE_OUT` & `UPDATE` chết cứng hoàn toàn do `NAME_ONLY` lược mất `occupant.id`. | Video demo bỏ qua thao tác xin người rời đi và sửa tên người ở. |
| **Thanh lý, hủy HĐ trả trước & đổi khách giữa tháng (`US-09`, `US-16`)** | Slide giới thiệu hỗ trợ linh hoạt chu kỳ 1/3/6 tháng, hủy trước ngày vào ở, khoản phát sinh và thanh lý cấn cọc. | **Lệch nghiêm trọng (`UR-F02` L4, `UR-F03` L3, `UR-F04` L3):** Đổi khách giữa tháng khóa `ALREADY_ISSUED` theo HĐ cũ; hủy HĐ `UPCOMING` 3 tháng nuốt sạch `3.000.000 ₫` cọc & tạo `3.581.000 ₫` nợ ma; thanh lý sớm làm mất trắng khoản phát sinh `500.000 ₫` và khóa xóa kỳ hóa đơn. | Không thử nghiệm bất kỳ nhánh tương tác chéo nào trong kịch bản demo. |

- **Ảnh & log kiểm chứng `cb83bb1`:** [03_cb83bb1_l3_l4_and_23ac_verification.txt](./logs/03_cb83bb1_l3_l4_and_23ac_verification.txt) · [60_cb83bb1_urf01_l4_moveout_blocked.png](./screenshots/60_cb83bb1_urf01_l4_moveout_blocked.png) · [61_cb83bb1_urf02_l4_turnover_already_issued.png](./screenshots/61_cb83bb1_urf02_l4_turnover_already_issued.png) · [62_cb83bb1_urf03_l3_cancel_upcoming_deposit_seized.png](./screenshots/62_cb83bb1_urf03_l3_cancel_upcoming_deposit_seized.png) · [63_cb83bb1_urf04_l3_extra_charge_dropped_settle.png](./screenshots/63_cb83bb1_urf04_l3_extra_charge_dropped_settle.png).
