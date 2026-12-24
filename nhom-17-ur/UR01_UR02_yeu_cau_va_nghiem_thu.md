# Nhóm 17 (ASHES) — UR01 & UR02: Rà soát Yêu cầu người dùng & Nghiệm thu chức năng

- **Repo & Commit giao nộp:** `BooZDev/mini-apartment-management`, nhánh `main`, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (`21/12/2026 21:38`).
- **Thời điểm chạy xác minh trực tiếp trên `cb83bb1`:** `25/12/2026 00:38–00:46` (log API tự động 25 AC tại [logs/01_cb83bb1_ac_and_tc_verification.txt](./logs/01_cb83bb1_ac_and_tc_verification.txt) và log chụp ảnh giao diện tại [logs/02_cb83bb1_ui_screenshots_log.txt](./logs/02_cb83bb1_ui_screenshots_log.txt)).
- **Đối tượng rà soát:** `BusinessProblem.md`, `UserStories.md`, `PrioritizedBacklog.md`, 3 đặc tả chi tiết `us-16.md` (6 AC), `us-25.md` (5 AC), `us-31.md` (14 AC), `bug-report.md` và `172880_SE_17_Checklist_v2.xlsx`.
- **Nguyên tắc lựa chọn:** Chọn **3 User Stories thuộc 3 nhóm nghiệp vụ cốt lõi khác nhau** (không chọn chức năng phổ dụng như đăng nhập/đăng xuất).

---

## 1. UR01 — Rà soát Yêu cầu người dùng (Product Vision & Acceptance Criteria)

### 1.1. Tóm tắt bài toán & Product Vision
- **Bài toán:** Phần mềm quản lý chung cư mini cho thuê **ASHES**, phục vụ 5 vai trò (Quản trị hệ thống, Chủ nhà, Quản lý, Kế toán, Người thuê).
- **Giá trị cốt lõi:** Tự động hóa chu trình lập hóa đơn hằng tháng (`G1`), kiểm soát công nợ/thu tiền minh bạch (`G2`), cổng tự phục vụ cho người thuê (`G3`), báo cáo doanh thu – thu chi – lợi nhuận cho chủ nhà (`G4`) và kiểm soát dấu vết điều chỉnh/nhật ký (`G5`).

### 1.2. Đánh giá 3 User Stories & Acceptance Criteria

| US ID | Nhóm nghiệp vụ | Khớp Product Vision? | Đánh giá tính rõ ràng, đầy đủ, kiểm thử được của AC | Phát hiện thiếu / mơ hồ |
| :--- | :--- | :--- | :--- | :--- |
| **US-16** (*Thêm khoản phát sinh trước khi phát hành*, 6 AC) | Khoản thu, chỉ số, hóa đơn | **Khớp** (`G1`, `G5`) | Cấu trúc Given–When–Then rõ ràng, nêu rõ mã lỗi HTTP (`400`, `409`, `403`). | `AC-16-05` (`us-16.md` dòng 48) quy định phòng không có hợp đồng tính phí thì không thêm được khoản phát sinh (backend trả `409 ROOM_NOT_OCCUPIED`), nhưng chưa quy định nhãn phân biệt phòng `MAINTENANCE` (bảo trì) trên dropdown UI → phòng bảo trì `P103` rơi vào nhánh `else` gắn nhãn `"Chưa phát hành"` (`UR-F01`). |
| **US-25** (*Chủ nhà xem báo cáo thu, chi và lợi nhuận*, 5 AC) | Công nợ, thu chi, báo cáo | **Khớp** (`G4`) | Công thức tính thu thuần, tổng chi, lợi nhuận (`AC-25-02`, `AC-25-03`) và giới hạn 12 tháng (`AC-25-04`) kiểm thử được rõ ràng. | `AC-25-01` mô tả người dùng chọn khoảng tháng rồi mới xem (nên màn hình chờ chọn kèm câu hướng dẫn là đúng AC); ghi nhận mức **góp ý UX** về việc đồng nhất khoảng mặc định 6 tháng như `/reports/revenue` (không tính là lỗi vi phạm AC). |
| **US-31** (*Gửi yêu cầu sửa chữa/phản ánh và theo dõi*, 14 AC) | Cổng người thuê | **Khớp** (`G3`, pain point `P7`) | Rất chi tiết về vòng đời trạng thái (`Mới → Đang xử lý → Hoàn thành / Từ chối`), biên độ dài và tài khoản chỉ đọc (`AC-31-12`). | `AC-31-01` (`us-31.md` dòng 50) chỉ mô tả gửi thành công, chưa quy định xử lý khi mất kết nối mạng/timeout (và mục 5 tự ghi chưa chốt quyền tự hủy yêu cầu) → phát sinh lỗi treo nút `Đang gửi…` khi mất mạng (`UR-F02`). |

---

## 2. UR02 — Nghiệm thu trực tiếp 25 Acceptance Criteria trên `cb83bb1`

- **Khai báo của Nhóm 17 (`172880_SE_17_Checklist_v2.xlsx`):** 34/34 User Stories trong phạm vi (307 AC) đạt **100% Done**, `17/17` lỗi trong `bug-report.md` đã sửa.
- **Tiêu chí nghiệm thu tổng hợp:** Đạt từng AC ở tầng API/nghiệp vụ **và** không còn lỗi hợp lệ trên giao diện/quy trình của US đó.

### 2.1. Tổng hợp kết quả theo từng User Story

| US ID | Số AC | Kết quả kiểm thử 25 AC (`cb83bb1`) | Sai lệch so với khai báo `100% Done` | Minh chứng |
| :--- | :---: | :--- | :--- | :--- |
| **US-16** | 6 | **6/6 AC tầng API PASS**, nhưng **UI còn 2 lỗi (`UR-F01`, `UR-F03`)** | 1) Dropdown `extra-charges-client.tsx:116-134` gắn nhãn `"Phòng P103 · Chưa phát hành"` cho phòng đang bảo trì `MAINTENANCE`, nhập xong bấm lưu mới bị chặn `409` (`UR-F01`).<br>2) `BUG-09` (`bug-report.md` dòng 25) khai đã sửa *"Lấy kỳ từ đường dẫn"*, nhưng `extra-charges-client.tsx:60-67` chỉ dùng `useState("")`, F5 vẫn nhảy về `periods[0]` (`UR-F03`). | [55a_cb83bb1_p103_dropdown.png](./screenshots/55a_cb83bb1_p103_dropdown.png) · [55b_cb83bb1_p103_409_rejected.png](./screenshots/55b_cb83bb1_p103_409_rejected.png) · [56a](./screenshots/56a_cb83bb1_bug09_before_f5.png) / [56b](./screenshots/56b_cb83bb1_bug09_after_f5.png) · [Log AC](./logs/01_cb83bb1_ac_and_tc_verification.txt) |
| **US-25** | 5 | **5/5 AC PASS** (không có lỗi vi phạm AC) | Khớp AC (`100%`). Ghi nhận góp ý UX nạp sẵn 6 tháng ở `UR03`. | [35_nv08_profit.png](./screenshots/35_nv08_profit.png) · [35d_nv08_profit_result.png](./screenshots/35d_nv08_profit_result.png) · [Log AC](./logs/01_cb83bb1_ac_and_tc_verification.txt) |
| **US-31** | 14 | **14/14 AC đường chuẩn PASS**, nhưng **còn lỗi ngoại lệ mất mạng nằm ngoài AC (`UR-F02`)** | Khi bật Offline và bấm *Gửi yêu cầu* (tiêu đề `"Kiểm tra mất mạng sạch"`), nút treo cứng `Đang gửi…` >12s không báo lỗi rồi âm thầm gửi khi có mạng lại. | [57_cb83bb1_offline_stuck.png](./screenshots/57_cb83bb1_offline_stuck.png) · [12_nv02_p101_req_submitted.png](./screenshots/12_nv02_p101_req_submitted.png) · [Log AC](./logs/01_cb83bb1_ac_and_tc_verification.txt) |

### 2.2. Bảng chi tiết kết quả kiểm chứng từng AC (25/25 AC — trích từ `logs/01_cb83bb1_ac_and_tc_verification.txt`)

| US | AC ID | Cách thử trên `cb83bb1` (`git rev-parse HEAD = cb83bb10d6a2d2202a4ecc10810cb9379097e27c`) | Kết quả thực tế | Đánh giá |
| :--- | :--- | :--- | :--- | :---: |
| **US-16** | `AC-16-01` | `quanly01` `POST /billing-periods/{cur}/extra-charges` cho phòng `P102` chưa phát hành (`150.000 ₫`) rồi gọi `GET .../preview` | HTTP `201`, xuất hiện dòng `150.000 ₫` trong preview | **PASS** |
| **US-16** | `AC-16-02` | Gửi 4 payload sai: mô tả rỗng, mô tả 101 ký tự, `amount = 0`, `amount = 15000.5` | Cả 4 ca trả `400 VALIDATION_ERROR` | **PASS** |
| **US-16** | `AC-16-03` | Thêm khoản phát sinh cho phòng `P101` đã phát hành hóa đơn kỳ `12/2026` | HTTP `409 PERIOD_ALREADY_ISSUED` | **PASS** |
| **US-16** | `AC-16-04` | `DELETE /billing-periods/{cur}/extra-charges/{id}` trước khi phát hành rồi kiểm tra lại preview | HTTP `204`, biến mất khỏi preview | **PASS** |
| **US-16** | `AC-16-05` | Thêm khoản phát sinh cho phòng trống `P104`, phòng bảo trì `P103` và kỳ không tồn tại; đồng thời mở UI `/billing/extra-charges` chọn `P103` | API: `P104=409`, `P103=409 ROOM_NOT_OCCUPIED`, `badPeriod=404`. **UI:** dropdown gắn nhãn sai `P103 · Chưa phát hành`, bấm Lưu mới báo `409` (`55a`, `55b`) | **API PASS / UI LỖI (`UR-F01`)** |
| **US-16** | `AC-16-06` | Thử `POST .../extra-charges` bằng 3 vai trò `ketoan01`, `chunha01`, `nguoithue_p101` | Cả 3 vai trò trả `403 FORBIDDEN` | **PASS** |
| **US-25** | `AC-25-01` | `chunha01` gọi `GET /reports/profit?fromMonth=2026-01&toMonth=2026-12` | HTTP `200`, trả đủ 12 tháng tăng dần | **PASS** |
| **US-25** | `AC-25-02` | Kiểm tra kỳ `2026-11`: đối chiếu `profit == revenue - expenses` và mảng `expensesByCategory` | HTTP `200`: `rev=10.515.000`, `exp=750.000`, `profit=9.765.000`, `2` danh mục chi | **PASS** |
| **US-25** | `AC-25-03` | Kiểm tra khoảng không phát sinh (`2026-01`–`2026-02`) | HTTP `200`: `revenue=0, expenses=0, profit=0, expensesByCategory=[]` | **PASS** |
| **US-25** | `AC-25-04` | Gửi 3 ca lỗi: đảo thứ tự (`2026-12`..`2026-10`), quá 12 tháng (`2025-12`..`2026-12`), sai định dạng (`2026-13`) | Cả 3 ca trả `400` | **PASS** |
| **US-25** | `AC-25-05` | Gọi `/reports/profit` khi chưa đăng nhập, bằng `quanly01` và `nguoithue_p101` | `anon=401`, `QL=403`, `NT=403` | **PASS** |
| **US-31** | `AC-31-01` | `nguoithue_p101` `POST /me/requests` (`MAINTENANCE`, tiêu đề hợp lệ); thêm thử nghiệm ngoại lệ mất mạng trên UI | API: HTTP `201`, `status=NEW`. **UI Offline:** nút treo cứng `Đang gửi…` >12s (`57_cb83bb1_offline_stuck.png`) | **AC PASS / LỖI NGOÀI AC (`UR-F02`)** |
| **US-31** | `AC-31-02` | Kiểm tra biên độ dài tiêu đề: rỗng, 4 ký tự, 101 ký tự, đúng 5 ký tự | `empty=400`, `4=400`, `101=400`, `5=201` | **PASS** |
| **US-31** | `AC-31-03` | Kiểm tra biên độ dài mô tả: 1001 ký tự vs đúng 1000 ký tự | `1001=400`, `1000=201` | **PASS** |
| **US-31** | `AC-31-04` | Thử giả mạo `roomId` (`P102`) và trộn payload `occupantChange` vào yêu cầu `MAINTENANCE` | `roomId=400`, `occupantChange=400` | **PASS** |
| **US-31** | `AC-31-05` | `nguoithue_p101` gọi `GET /me/requests` | HTTP `200`, chỉ trả các yêu cầu thuộc `P101` (`onlyP101=true`) | **PASS** |
| **US-31** | `AC-31-06` | `quanly01` lọc `GET /requests?type=MAINTENANCE&status=NEW` và `PATCH /:id/status` sang `IN_PROGRESS` | `list=200`, `patch=200 (IN_PROGRESS)` | **PASS** |
| **US-31** | `AC-31-07` | `quanly01` chuyển `IN_PROGRESS → DONE` kèm `responseNote`, kiểm tra thông báo của `nguoithue_p101` | `patch=200 (DONE)`, số thông báo tăng `3 → 4` | **PASS** |
| **US-31** | `AC-31-08` | Từ chối `REJECTED` với `responseNote` rỗng, 501 ký tự và lý do hợp lệ | `empty=400`, `501=400`, hợp lệ `200 (REJECTED)` | **PASS** |
| **US-31** | `AC-31-09` | Chuyển trạng thái sai: `DONE → IN_PROGRESS`, `REJECTED → IN_PROGRESS`, `NEW → DONE` | Cả 3 ca bị chặn `409` | **PASS** |
| **US-31** | `AC-31-10` | Gọi `PATCH /status` lên yêu cầu `OCCUPANT_CHANGE` và `POST /approve` lên yêu cầu `MAINTENANCE` | Cả 2 ca bị chặn `409` | **PASS** |
| **US-31** | `AC-31-11` | Xác nhận chuyển `DONE` không tự sinh khoản thu; Quản lý thêm thủ công qua `US-16` | Không sinh tự động; thêm/xóa thủ công hoạt động ở `AC-16-01`/`04` | **PASS** |
| **US-31** | `AC-31-12` | Tài khoản chỉ đọc `nguoithue_p301` thử `POST /me/requests` và `GET /me/requests` | `POST=403`, `GET=200` | **PASS** |
| **US-31** | `AC-31-13` | Kiểm tra RBAC: `ketoan01`, `chunha01`, `nguoithue_p101` gọi `GET /requests` & `PATCH /status` | Cả 4 ca sai quyền trả `403` | **PASS** |
| **US-31** | `AC-31-14` | Gọi `GET /me/requests` và `POST /me/requests` không có phiên đăng nhập | Cả 2 ca trả `401` | **PASS** |
