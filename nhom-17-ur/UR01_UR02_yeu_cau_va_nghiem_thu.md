# Nhóm 17 (ASHES) — UR01 & UR02: Rà soát Yêu cầu người dùng & Nghiệm thu chức năng

- **Repo & Commit giao nộp:** `BooZDev/mini-apartment-management`, nhánh `main`, commit `cb83bb1` (21/12/2026).
- **Đối tượng rà soát:** `BusinessProblem.md`, `UserStories.md`, `PrioritizedBacklog.md`, 3 đặc tả chi tiết `us-16.md`, `us-25.md`, `us-31.md`, và `172880_SE_17_Checklist_v2.xlsx`.
- **Nguyên tắc lựa chọn:** Chọn **3 User Stories thuộc 3 nhóm nghiệp vụ cốt lõi khác nhau** (không chọn chức năng phổ dụng như đăng nhập/đăng xuất).

---

## 1. UR01 — Rà soát Yêu cầu người dùng (Product Vision & Acceptance Criteria)

### 1.1. Tóm tắt bài toán & Product Vision
- **Bài toán:** Phần mềm quản lý chung cư mini cho thuê **ASHES**, phục vụ 5 vai trò (Quản trị hệ thống, Chủ nhà, Quản lý, Kế toán, Người thuê).
- **Giá trị cốt lõi:** Tự động hóa chu trình lập hóa đơn hằng tháng (`G1`), kiểm soát công nợ/thu tiền minh bạch (`G2`), cổng tự phục vụ cho người thuê (`G3`), báo cáo doanh thu – thu chi – lợi nhuận cho chủ nhà (`G4`) và kiểm soát dấu vết điều chỉnh/nhật ký (`G5`).

### 1.2. Đánh giá 3 User Stories & Acceptance Criteria

| US ID | Nhóm nghiệp vụ | Khớp Product Vision? | Đánh giá tính rõ ràng, đầy đủ, kiểm thử được của AC | Phát hiện thiếu / mơ hồ |
| :--- | :--- | :--- | :--- | :--- |
| **US-16** (*Thêm khoản phát sinh trước khi phát hành*, 6 AC) | Khoản thu, chỉ số, hóa đơn | **Khớp** (`G1`, `G5`) | Cấu trúc Given–When–Then rõ ràng, có mã lỗi HTTP (`400`, `409`, `403`). | **Thiếu trạng thái phòng `MAINTENANCE` trong `AC-16-05`:** `AC-16-05` chỉ mô tả phòng `VACANT` (trống), không nêu cách hiển thị và xử lý phòng đang bảo trì (`MAINTENANCE`) cũng như phân biệt phòng `VACANT` có hợp đồng sắp hiệu lực → dẫn trực tiếp đến lỗi hiển thị nhãn sai ở giao diện (`F-U1`). |
| **US-25** (*Chủ nhà xem báo cáo thu, chi và lợi nhuận*, 5 AC) | Công nợ, thu chi, báo cáo | **Khớp** (`G4`) | Công thức tính thu thuần, tổng chi, lợi nhuận (`AC-25-02`, `AC-25-03`) và giới hạn 12 tháng (`AC-25-04`) kiểm thử được rõ ràng. | **Thiếu quy định trạng thái khởi tạo mặc định trong `AC-25-01`:** Không quy định khoảng tháng mặc định khi vừa mở màn hình (trong khi `US-23` Báo cáo doanh thu tự nạp sẵn 6 tháng gần nhất) → dẫn tới trải nghiệm thiếu nhất quán, màn hình mở lên trống hoàn toàn (`F-U3`). |
| **US-31** (*Gửi yêu cầu sửa chữa/phản ánh và theo dõi*, 14 AC) | Cổng người thuê | **Khớp** (`G3`, pain point `P7`) | Rất chi tiết về vòng đời trạng thái (`Mới → Đang xử lý → Hoàn thành / Từ chối`), kiểm soát biên độ dài và tài khoản chỉ đọc (`AC-31-12`). | **Thiếu AC xử lý ngoại lệ mất kết nối / timeout khi gửi yêu cầu** và chưa chốt quyền tự hủy yêu cầu của người thuê (mục 5 tự ghi *"Điểm cần xác nhận"*) → dẫn tới lỗi treo nút `Đang gửi…` khi mất mạng (`F-U2`). |

---

## 2. UR02 — Nghiệm thu chức năng (Đối chiếu từng AC & Mức độ hoàn thành khai báo)

- **Khai báo của Nhóm 17 (`172880_SE_17_Checklist_v2.xlsx`):** 34/34 User Stories trong phạm vi (307 AC) đạt **100% Done** (Sprint 2: 12/12, Sprint 3: 22/22).

| US ID | AC kiểm chứng | Kết quả thực tế trên `cb83bb1` | Đối chiếu khai báo `100% Done` | Minh chứng |
| :--- | :--- | :--- | :--- | :--- |
| **US-16** | `AC-16-01`, `AC-16-02`, `AC-16-03`, `AC-16-04`, `AC-16-06` | **Đạt:** Thêm/xóa khoản phát sinh cho phòng hợp lệ, cộng vào hóa đơn, chặn phòng đã phát hành và chặn sai vai trò. | Khớp phần API/nghiệp vụ chính | `extra-charges-client.tsx` |
| **US-16** | `AC-16-05` (Phòng không thuộc diện lập hóa đơn) | **Lệch (`F-U1`):** Dropdown chọn phòng tại `/billing/extra-charges` gắn nhãn `Phòng P103 · Chưa phát hành` cho phòng đang **bảo trì** (`MAINTENANCE`) và gắn `Phòng trống` cho `P302` dù `P302` có hợp đồng sắp hiệu lực. | **Chưa hoàn thiện trọn vẹn 100%** (lỗi logic hiển thị trạng thái tại `extra-charges-client.tsx:107-115`) | [screenshots/54_bug_extra_charges.png](./screenshots/54_bug_extra_charges.png) |
| **US-25** | `AC-25-01`, `AC-25-02`, `AC-25-03`, `AC-25-04`, `AC-25-05` | **Đạt logic tính toán, nhưng vướng khởi tạo (`F-U3`):** Khi vừa mở `/reports/profit`, trang trống hoàn toàn (`from=""`, `to=""`), buộc Chủ nhà chọn lại mỗi lần truy cập (khác `/reports/revenue` tự nạp sẵn 6 tháng). | **Lệch tính nhất quán trải nghiệm** (`profit-report-page-client.tsx:73-77`) | [screenshots/35_nv08_profit.png](./screenshots/35_nv08_profit.png), [screenshots/35d_nv08_profit_result.png](./screenshots/35d_nv08_profit_result.png) |
| **US-31** | `AC-31-01` → `AC-31-14` | **Đạt 14/14 AC đường chuẩn, nhưng lỗi ngoại lệ mạng (`F-U2`):** Luồng gửi → Quản lý tiếp nhận → Hoàn thành → đồng bộ thông báo cho Người thuê chạy chính xác. Tuy nhiên khi mất mạng lúc bấm *Gửi yêu cầu*, nút treo cứng ở `Đang gửi…` >12s không báo lỗi rồi âm thầm tự gửi khi có mạng lại. | **Thiếu xử lý ngoại lệ thực tế** (`next_nest/client/lib/api.ts` không đặt timeout/networkMode) | [screenshots/12_nv02_p101_req_submitted.png](./screenshots/12_nv02_p101_req_submitted.png), [screenshots/16d_nv03_tenant_synced.png](./screenshots/16d_nv03_tenant_synced.png), [screenshots/43b_edge_offline_clean.png](./screenshots/43b_edge_offline_clean.png) |
