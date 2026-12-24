# Nhóm 17 (ASHES) — UR06: Xác minh Lỗi đã ghi nhận & Báo cáo 05 Phát hiện (3 chính + 2 dự phòng)

---

## 1. Kiểm tra lại 02 lỗi Nhóm 17 đã ghi nhận trong `bug-report.md`

Nguồn: `next_nest/report/test/bug-report.md` (commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c`, 17 lỗi đã ghi nhận).

| Mã lỗi nhóm | Mô tả lỗi & Cách sửa nhóm khai báo | PR sửa | Kết quả kiểm chứng trên `cb83bb1` (`25/12/2026`) |
| :--- | :--- | :--- | :--- |
| **BUG-16** | Hai thư mục trang phòng đặt tên tham số đường dẫn động khác nhau (`[id]` và `[roomId]`): build vẫn thành công nhưng giao diện không khởi động được. Cách sửa: gộp về `[roomId]`, thêm khởi động thử vào CI. | PR #65 (`f1ccdd9`) | **Đã sửa thật:** Trên `cb83bb1`, thư mục `next_nest/client/app/rooms/[id]` đã bị xóa và gộp về `app/rooms/[roomId]/page.tsx`; CI đã có bước khởi động thử bản build (`8f669d3`). |
| **BUG-09** (`bug-report.md` dòng 25) | Tải lại trang Khoản phát sinh (`/billing/extra-charges`) rồi xóa một khoản thì không xóa được, nguyên nhân khai là **"mất kỳ đang chọn"** và cách sửa là **"Lấy kỳ từ đường dẫn, thêm hộp xác nhận xóa"** (trạng thái Đã sửa). | PR #33 (`cb1237d`) | **Sửa một phần (`→ UR-F03`):** Phần không xóa được sau khi tải lại đã hết (đã sửa ở `cb1237d` và có hộp xác nhận xóa), **nhưng nguyên nhân đã khai vẫn còn**: trang chỉ giữ kỳ trong `useState("")`, không đọc hay ghi kỳ trên URL (`extra-charges-client.tsx:60-67`), nên F5 vẫn nhảy về `periods[0]`. |

---

## 2. Danh sách 05 phát hiện đã xác minh trên `cb83bb1` (3 lỗi chính + 2 lỗi dự phòng)

### UR-F01 (`202416324-UR02-B01-01`) — Sai nhãn phòng bảo trì `P103` ở dropdown màn hình Khoản phát sinh (`US-16`)
- **Vị trí lỗi:** Màn hình `/billing/extra-charges` — `next_nest/client/components/billing/extra-charges-client.tsx` (dòng 116–134), commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (xác minh `25/12/2026 00:38`).
- **Căn cứ xác định lỗi:** `AC-16-05` (`us-16.md` dòng 48): phòng không có hợp đồng tính phí thì không thêm được khoản phát sinh, máy chủ chặn `409 ROOM_NOT_OCCUPIED` (`billing-periods.service.ts:253-258`). Dropdown chỉ xét hai trường hợp `"Đã phát hành"` và `"Phòng trống"`, nên phòng đang bảo trì `P103` rơi vào nhánh còn lại và bị gắn nhãn `"Chưa phát hành"`, giống phòng đang chờ lập hóa đơn. AC không quy định nhãn; lỗi nằm ở chỗ nhãn trái với trạng thái thật của phòng.
- **Cách tái hiện:** `TC-UR-01`: đăng nhập `quanly01` → `/billing/extra-charges` → chọn kỳ hiện tại (`12/2026`) → mở dropdown Phòng áp dụng → thấy `"Phòng P103 · Chưa phát hành"` dù phòng đang bảo trì → nhập nội dung và số tiền → bấm lưu → bị từ chối `409`.
- **Ảnh hưởng:** Quản lý chọn nhầm phòng bảo trì, nhập xong nội dung và số tiền rồi mới bị từ chối `409`, phải làm lại từ đầu.
- **Minh chứng:** [screenshots/55a_cb83bb1_p103_dropdown.png](./screenshots/55a_cb83bb1_p103_dropdown.png) · [screenshots/55b_cb83bb1_p103_409_rejected.png](./screenshots/55b_cb83bb1_p103_409_rejected.png) · [logs/02_cb83bb1_ui_screenshots_log.txt](./logs/02_cb83bb1_ui_screenshots_log.txt).
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### UR-F02 (`202416324-UR04-B02-02`) — Mất mạng khi gửi yêu cầu cư dân làm nút bấm treo ở `Đang gửi…` không báo lỗi (`US-31`)
- **Vị trí lỗi:** Màn hình `/me/requests` — tầng gọi API client `next_nest/client/lib/api.ts` và hook `next_nest/client/hooks/use-tenant-requests.ts`, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (xác minh `25/12/2026 00:42`).
- **Căn cứ xác định lỗi:** `AC-31-01` (`us-31.md` dòng 50) chưa quy định xử lý khi mất mạng; căn cứ đánh giá là nguyên tắc phản hồi trạng thái hệ thống & xử lý lỗi cho người dùng cuối (Nielsen H1, H9). Mã nguồn không cấu hình timeout cho thao tác ghi và giữ `networkMode: 'online'` mặc định của TanStack Query khiến mutation bị treo vô thời hạn khi mất kết nối.
- **Cách tái hiện:** `TC-UR-02`: đăng nhập `nguoithue_p101` → `/me/requests` → nhập tiêu đề `"Kiểm tra mất mạng sạch"` → bật chế độ Offline trong DevTools → bấm **Gửi yêu cầu** → đợi >12 giây thấy nút khóa cứng ở `Đang gửi…` không báo lỗi; bật lại mạng thì tự âm thầm gửi đi.
- **Ảnh hưởng:** Người thuê ở khu vực sóng yếu không biết yêu cầu đã gửi hay chưa, dễ F5 mất nội dung đã gõ hoặc phát sinh gửi lặp khi có mạng lại.
- **Minh chứng:** [screenshots/57_cb83bb1_offline_stuck.png](./screenshots/57_cb83bb1_offline_stuck.png) · [logs/02_cb83bb1_ui_screenshots_log.txt](./logs/02_cb83bb1_ui_screenshots_log.txt).
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### UR-F03 (`202416324-UR02-B02-03`) — Lỗi `BUG-09` sửa một phần: vẫn mất kỳ đang chọn khi F5 vì không lấy kỳ từ URL (`US-16`)
- **Vị trí lỗi:** Màn hình `/billing/extra-charges` — `next_nest/client/components/billing/extra-charges-client.tsx` (dòng 60–67) và `next_nest/client/app/billing/extra-charges/page.tsx`, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (xác minh `25/12/2026 00:39`).
- **Căn cứ xác định lỗi:** `BUG-09` (`bug-report.md` dòng 25) khai nguyên nhân là `"mất kỳ đang chọn"` và cách sửa là `"Lấy kỳ từ đường dẫn"`, trạng thái Đã sửa. Trên `cb83bb1`, phần không xóa được đã hết (sửa ở `cb1237d`), nhưng nguyên nhân đã khai vẫn còn: trang chỉ giữ kỳ trong `useState("")`, không đọc hay ghi kỳ trên URL (`extra-charges-client.tsx:60-67`), nên tải lại trang là quay về `periods[0]`. Theo Phần C.1 của hướng dẫn, lỗi khai đã khắc phục nhưng vẫn tồn tại được tính là lỗi hợp lệ.
- **Cách tái hiện:** `TC-UR-03`: đăng nhập `quanly01` → mở `/billing/extra-charges` → đổi dropdown kỳ hóa đơn sang kỳ cũ (`11/2026`) → quan sát URL trình duyệt vẫn là `/billing/extra-charges` → nhấn `F5` tải lại trang → kỳ đang chọn bị mất và nhảy về lại kỳ đầu danh sách (`12/2026`, `periods[0]`).
- **Ảnh hưởng:** Quản lý đang kiểm tra hoặc chỉnh sửa khoản phát sinh ở kỳ cũ nếu tải lại trang sẽ bị chuyển ngầm sang kỳ mới nhất mà không có thông báo, dễ nhập hoặc xóa nhầm khoản phát sinh của kỳ khác.
- **Minh chứng:** [screenshots/56a_cb83bb1_bug09_before_f5.png](./screenshots/56a_cb83bb1_bug09_before_f5.png) · [screenshots/56b_cb83bb1_bug09_after_f5.png](./screenshots/56b_cb83bb1_bug09_after_f5.png) · `extra-charges-client.tsx:60-67` · `bug-report.md?plain=1#L25`.
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### UR-F04 (`202416324-UR03-B03-04` — Lỗi dự phòng dễ demo) — Lộ mã trạng thái nội bộ `(CANCELLED)` trên giao diện người thuê (`US-29`)
- **Vị trí lỗi:** `/me/invoices`, tab *Lịch sử thanh toán* — `next_nest/client/components/tenant-billing/tenant-invoices-page-client.tsx` dòng 332, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (xác minh `25/12/2026 00:39`).
- **Căn cứ xác định lỗi:** `us-29.md` dòng 44 và 56 quy định giao dịch đã hủy hiển thị nhãn `"Đã hủy"`. Câu mô tả trên trang lại ghi *"Các giao dịch đã hủy (CANCELLED) được giữ lại để đối soát và không cộng vào số tiền đã trả."*, để lộ mã trạng thái nội bộ tiếng Anh.
- **Cách tái hiện:** Đăng nhập `nguoithue_p101` → `/me/invoices` → chuyển sang tab *Lịch sử thanh toán* → đọc dòng mô tả dưới tiêu đề.
- **Ảnh hưởng:** Người thuê gặp mã kỹ thuật tiếng Anh, không khớp nhãn `"Đã hủy"` trong bảng. Mức nhẹ, không sai dữ liệu.
- **Minh chứng:** [screenshots/58_cb83bb1_tenant_cancelled.png](./screenshots/58_cb83bb1_tenant_cancelled.png).
- **Phản hồi của nhóm phát triển:** Chưa gửi.

### UR-F05 (`202416324-UR04-A01-05` — Lỗi dự phòng tài liệu kiểm thử) — Kết quả của 486/510 test case hộp đen để trống `[ ]`
- **Vị trí lỗi:** `next_nest/report/us/testcase/`, 30/34 file `tc-*.md`, cột *"Kết quả"*, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c` (xác minh `25/12/2026 00:35`).
- **Căn cứ xác định lỗi:** `report.md` dòng 2234 nói mỗi file test case hộp đen *"kèm kết quả chạy"*. Thực tế `486/510` test case còn ô kết quả trống `[ ]`. Cuối file có kết quả unit test nhưng không ứng với từng ca, ví dụ `tc-16.md` có 11 ca hộp đen còn unit test chỉ có 6.
- **Cách tái hiện:** Mở `tc-16.md`, xem cột *"Kết quả"*. Đếm toàn bộ trên `cb83bb1`:
  ```bash
  git grep -h '\[ \]' cb83bb1 -- next_nest/report/us/testcase | wc -l      # 486
  git grep -hE '^\| *\**TC-' cb83bb1 -- next_nest/report/us/testcase | wc -l   # 510
  ```
- **Ảnh hưởng:** Không biết ca nào đã chạy, đạt hay chưa đạt, nên không dùng được bộ này để nghiệm thu hay kiểm thử hồi quy.
- **Minh chứng:** https://github.com/BooZDev/mini-apartment-management/tree/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/us/testcase.
- **Phản hồi của nhóm phát triển:** Chưa gửi.
