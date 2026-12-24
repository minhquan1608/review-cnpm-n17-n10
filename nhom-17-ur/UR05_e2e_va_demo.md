# Nhóm 17 (ASHES) — UR05: Kiểm thử Nghiệp vụ Hoàn chỉnh (E2E) & Đối chiếu Slide / Video Demo

- **Kịch bản E2E cốt lõi đã chọn:** Chu trình vận hành tài chính liên vai trò của chung cư mini gồm **4 vai trò** (`quanly01 → ketoan01 → chunha01 → nguoithue_p101`):
  1. **Quản lý (`quanly01`):** Lập hợp đồng chu kỳ 3 tháng cho phòng trống `P104` (tự sinh hóa đơn kỳ thuê `TP-20261220-P104` & cấp tài khoản tạm) → Ghi bổ sung chỉ số nước cho `P202` kỳ `12/2026` → Xem trước & Phát hành hóa đơn tháng (tự bỏ qua phòng thiếu chỉ số, chống phát hành trùng).
  2. **Kế toán (`ketoan01`):** Ghi nhận thanh toán một phần `2.000.000 ₫` cho `HD-202612-P101` (sinh biên lai `BL-202612-0012`) → Lập phiếu điều chỉnh giảm `-85.000 ₫` cho `HD-202612-P101`.
  3. **Chủ nhà (`chunha01`):** Duyệt phiếu điều chỉnh `-85.000 ₫` → Xem Báo cáo công nợ, Doanh thu, Thu-Chi-Lợi nhuận, Nhật ký hoạt động.
  4. **Người thuê (`nguoithue_p101`):** Kiểm tra đồng bộ số dư hóa đơn `4.085.000 ₫ → 2.085.000 ₫ → 2.000.000 ₫` → Gửi yêu cầu sửa vòi nước → Quản lý tiếp nhận & hoàn thành → Kiểm tra đồng bộ trạng thái & chuông thông báo (`3 → 4`).
- **Kết quả lõi E2E:** Toàn bộ chu trình tài chính chạy từ đầu đến cuối **khớp số liệu 100%** giữa Kế toán, Chủ nhà và Người thuê (`28.720.000 ₫ → 28.635.000 ₫` công nợ toàn tòa nhà).

---

## Đối chiếu với Slide (`bao-cao-ashes.pdf`) & Video Demo (Google Drive)

- **Slide:** `next_nest/report/slides/bao-cao-ashes.pdf` (31 trang).
- **Video demo (từ Checklist v2 dòng 51):** [Link Google Drive Video demo Nhóm 17](https://drive.google.com/file/d/1xzKEgoKuUrU40RAnNH7CRP56MUQsjGCz/view?usp=sharing) — kịch bản quay trên bản live `https://ashes.eladevz.site`.

| Hạng mục đối chiếu | Nội dung Slide / Video demo trình bày | Thực tế kiểm thử E2E độc lập trên `cb83bb1` | Điểm chưa thể hiện / Sai lệch phát hiện |
| :--- | :--- | :--- | :--- |
| **Chu trình lập HĐ → Hóa đơn → Thu tiền → Báo cáo** | Demo suôn sẻ trên dữ liệu sẵn có của bản live `ashes.eladevz.site`. | **Khớp:** Luồng nghiệp vụ chính hoạt động tốt, đồng bộ số liệu chính xác giữa 4 vai trò. | Video chỉ chạy đường chuẩn (happy path) trên bản live đã dựng sẵn. |
| **Khoản phát sinh (`US-16`)** | Slide & Bug Report công bố `34/34` story hoàn thiện 100% và `BUG-09` (lấy kỳ từ đường dẫn) đã sửa. | **Lệch (`UR-F01`, `UR-F03`):** Dropdown gắn nhãn `Chưa phát hành` cho phòng đang bảo trì `P103` (bấm Lưu bị từ chối `409`); khi chọn kỳ cũ (`11/2026`) rồi F5 vẫn bị mất kỳ đang chọn và nhảy về kỳ mới nhất (`12/2026`) vì code không lưu kỳ vào URL. | Không xuất hiện trong kịch bản demo đường chuẩn. |
| **Người thuê gửi yêu cầu khi mạng yếu/mất mạng (`US-31`)** | Video demo gửi yêu cầu thành công trong điều kiện mạng ổn định. | **Lệch (`UR-F02`):** Khi mất mạng, nút treo cứng ở `Đang gửi…` >12s không báo lỗi. | Chưa kiểm thử ngoại lệ kết nối trong kịch bản demo. |

- **Ảnh chuỗi E2E & kiểm chứng `cb83bb1`:** [18_nv04_contract_created.png](./screenshots/18_nv04_contract_created.png), [26_nv05_preview_12_2026.png](./screenshots/26_nv05_preview_12_2026.png), [29_nv06_payment_saved.png](./screenshots/29_nv06_payment_saved.png), [33b_nv07_chunha_approved.png](./screenshots/33b_nv07_chunha_approved.png), [34b_nv07_p101_sync.png](./screenshots/34b_nv07_p101_sync.png), [55b_cb83bb1_p103_409_rejected.png](./screenshots/55b_cb83bb1_p103_409_rejected.png), [56b_cb83bb1_bug09_after_f5.png](./screenshots/56b_cb83bb1_bug09_after_f5.png), [57_cb83bb1_offline_stuck.png](./screenshots/57_cb83bb1_offline_stuck.png).
