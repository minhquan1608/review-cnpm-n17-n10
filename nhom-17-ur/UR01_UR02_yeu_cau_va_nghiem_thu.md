# Nhóm 17 (ASHES) — UR01 & UR02: Rà soát Yêu cầu người dùng & Nghiệm thu chức năng

- **Repo & Commit giao nộp:** `BooZDev/mini-apartment-management`, nhánh `main`, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (`21/12/2026`).
- **Đối tượng rà soát:** `BusinessProblem.md`, `UserStories.md`, `PrioritizedBacklog.md`, 3 đặc tả chi tiết `us-16.md`, `us-25.md`, `us-31.md`, `bug-report.md` và `172880_SE_17_Checklist_v2.xlsx`.
- **Nguyên tắc lựa chọn:** Chọn **3 User Stories thuộc 3 nhóm nghiệp vụ cốt lõi khác nhau** (không chọn chức năng phổ dụng như đăng nhập/đăng xuất).

---

## 1. UR01 — Rà soát Yêu cầu người dùng (Product Vision & Acceptance Criteria)

### 1.1. Tóm tắt bài toán & Product Vision
- **Bài toán:** Phần mềm quản lý chung cư mini cho thuê **ASHES**, phục vụ 5 vai trò (Quản trị hệ thống, Chủ nhà, Quản lý, Kế toán, Người thuê).
- **Giá trị cốt lõi:** Tự động hóa chu trình lập hóa đơn hằng tháng (`G1`), kiểm soát công nợ/thu tiền minh bạch (`G2`), cổng tự phục vụ cho người thuê (`G3`), báo cáo doanh thu – thu chi – lợi nhuận cho chủ nhà (`G4`) và kiểm soát dấu vết điều chỉnh/nhật ký (`G5`).

### 1.2. Đánh giá 3 User Stories & Acceptance Criteria

| US ID | Nhóm nghiệp vụ | Khớp Product Vision? | Đánh giá tính rõ ràng, đầy đủ, kiểm thử được của AC | Phát hiện thiếu / mơ hồ |
| :--- | :--- | :--- | :--- | :--- |
| **US-16** (*Thêm khoản phát sinh trước khi phát hành*, 6 AC) | Khoản thu, chỉ số, hóa đơn | **Khớp** (`G1`, `G5`) | Cấu trúc Given–When–Then rõ ràng, nêu rõ mã lỗi HTTP (`400`, `409`, `403`). | **`AC-16-05` mới nêu trường hợp phòng `VACANT` ở bước lưu**, chưa nêu rõ quy tắc hiển thị phân biệt phòng `MAINTENANCE` (bảo trì) và phòng có hợp đồng sắp hiệu lực trong kỳ trên danh sách chọn phòng (`UR-F01`), cũng như cơ chế giữ kỳ chọn khi tải lại trang (`UR-F03`). |
| **US-25** (*Chủ nhà xem báo cáo thu, chi và lợi nhuận*, 5 AC) | Công nợ, thu chi, báo cáo | **Khớp** (`G4`) | Công thức tính thu thuần, tổng chi, lợi nhuận (`AC-25-02`, `AC-25-03`) và giới hạn 12 tháng (`AC-25-04`) kiểm thử được rõ ràng. | `AC-25-01` mô tả người dùng chọn khoảng tháng rồi mới xem (nên màn hình chờ chọn kèm câu hướng dẫn là đúng AC); ghi nhận mức **góp ý UX** về việc đồng nhất khoảng mặc định 6 tháng như `/reports/revenue` (không tính là lỗi vi phạm AC). |
| **US-31** (*Gửi yêu cầu sửa chữa/phản ánh và theo dõi*, 14 AC) | Cổng người thuê | **Khớp** (`G3`, pain point `P7`) | Rất chi tiết về vòng đời trạng thái (`Mới → Đang xử lý → Hoàn thành / Từ chối`), biên độ dài và tài khoản chỉ đọc (`AC-31-12`). | **`AC-31-01` chỉ mô tả gửi thành công, chưa quy định xử lý khi mất kết nối mạng/timeout** (và mục 5 tự ghi chưa chốt quyền tự hủy yêu cầu) → phát sinh lỗi treo nút `Đang gửi…` khi mất mạng (`UR-F02`). |

---

## 2. UR02 — Nghiệm thu chức năng (Đối chiếu từng AC & Mức độ hoàn thành khai báo)

- **Khai báo của Nhóm 17 (`172880_SE_17_Checklist_v2.xlsx`):** 34/34 User Stories trong phạm vi (307 AC) đạt **100% Done**, `17/17` lỗi trong `bug-report.md` đã sửa.

| US ID | AC kiểm chứng | Kết quả thực tế trên `cb83bb1` | Đối chiếu khai báo `100% Done` | Minh chứng |
| :--- | :--- | :--- | :--- | :--- |
| **US-16** | `AC-16-01`, `AC-16-02`, `AC-16-03`, `AC-16-04`, `AC-16-06` | **Đạt:** Thêm/xóa khoản phát sinh hợp lệ, cộng vào hóa đơn, chặn phòng đã phát hành và chặn sai vai trò. | Khớp phần API chính | `extra-charges-client.tsx` |
| **US-16** | `AC-16-05` & giữ ngữ cảnh kỳ chọn (`BUG-09` trong `bug-report.md`) | **Lệch (`UR-F01`, `UR-F03`):**<br>1) Backend có chặn `409 ROOM_NOT_OCCUPIED` khi lưu (`billing-periods.service.ts:253-258`), nhưng UI dropdown lại gắn nhãn `Phòng P103 · Chưa phát hành` cho phòng đang **bảo trì** (`MAINTENANCE`) và `Phòng trống` cho `P302` (hợp đồng bắt đầu `30/12/2026 <= 31/12/2026`, thuộc kỳ `12/2026`) (`UR-F01`).<br>2) `BUG-09` khai báo đã sửa *"Lấy kỳ từ đường dẫn"* nhưng `extra-charges-client.tsx:60-67` chỉ dùng `useState("")`, tải lại trang (F5) vẫn mất kỳ cũ đang chọn (`UR-F03`). | **Chưa hoàn thiện 100%** (còn lỗi giao diện & lỗi `BUG-09` chưa khắc phục triệt để như khai báo) | [screenshots/54_bug_extra_charges.png](./screenshots/54_bug_extra_charges.png), `extra-charges-client.tsx:60-67,107-115` |
| **US-25** | `AC-25-01` → `AC-25-05` | **Đạt đầy đủ AC:** Chọn khoảng tháng hiển thị đúng biểu đồ và bảng thu – chi – lợi nhuận; màn hình ban đầu có câu hướng dẫn *"Chọn khoảng tháng và nhấn Xem báo cáo để hiển thị số liệu."* (Ghi nhận góp ý UX ở `UR03`). | Khớp AC | [screenshots/35_nv08_profit.png](./screenshots/35_nv08_profit.png), [screenshots/35d_nv08_profit_result.png](./screenshots/35d_nv08_profit_result.png) |
| **US-31** | `AC-31-01` → `AC-31-14` | **Đạt 14/14 AC đường chuẩn, nhưng lỗi ngoại lệ mạng (`UR-F02`):** Luồng gửi → Quản lý tiếp nhận → Hoàn thành → đồng bộ thông báo chạy chính xác. Khi mất mạng lúc bấm *Gửi yêu cầu*, nút treo cứng ở `Đang gửi…` >12s không báo lỗi rồi âm thầm tự gửi khi có mạng lại. | **Thiếu xử lý ngoại lệ mất kết nối** (căn cứ nguyên tắc phản hồi trạng thái hệ thống) | [screenshots/12_nv02_p101_req_submitted.png](./screenshots/12_nv02_p101_req_submitted.png), [screenshots/16d_nv03_tenant_synced.png](./screenshots/16d_nv03_tenant_synced.png), [screenshots/43b_edge_offline_clean.png](./screenshots/43b_edge_offline_clean.png) |
