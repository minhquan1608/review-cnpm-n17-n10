# Nhóm 17 (ASHES) — UR06: Xác minh Lỗi đã ghi nhận & Báo cáo Lỗi mới

---

## 1. Kiểm tra lại ≥ 2 lỗi Nhóm 17 đã ghi nhận trong `bug-report.md`

Nguồn: `next_nest/report/test/bug-report.md` (commit `cb83bb1`, 17 lỗi đã ghi nhận).

| Mã lỗi nhóm | Mô tả lỗi nhóm ghi nhận | PR sửa | Kết quả kiểm chứng trên `cb83bb1` |
| :--- | :--- | :--- | :--- |
| **BUG-16** | Hai thư mục trang phòng đặt tên tham số đường dẫn động khác nhau (`[id]` và `[roomId]`): build vẫn thành công nhưng giao diện không khởi động được. | PR #65 (`f1ccdd9`) | **Đã khắc phục xác nhận:** Trên `cb83bb1`, thư mục `next_nest/client/app/rooms/[id]` đã bị xóa và gộp về `app/rooms/[roomId]/page.tsx`; CI đã bổ sung bước khởi động thử bản build (`8f669d3`). |
| **BUG-09** | Tải lại trang Khoản phát sinh (`/billing/extra-charges`) rồi xóa một khoản thì không xóa được do mất kỳ đang chọn. | PR #33 | **Đã khắc phục xác nhận:** Trên `cb83bb1`, `extra-charges-client.tsx` tự fallback về `periods[0]?.id` và có hộp thoại `AlertDialog` xác nhận trước khi xóa (`confirmDelete`). |

---

## 2. Danh sách 3 lỗi mới phát hiện & xác minh trên `cb83bb1` (Đạt điều kiện ≥ 3 lỗi hợp lệ)

### F-U1 — Sai nhãn trạng thái phòng ở màn hình Khoản phát sinh (`US-16`)
- **Vị trí lỗi:** Màn hình `/billing/extra-charges` — `next_nest/client/components/billing/extra-charges-client.tsx` (dòng 107–115).
- **Căn cứ xác định lỗi:** Commit `cb83bb1`; tài liệu `next_nest/report/us/detailed/us-16.md` (`AC-16-05`, `BR-11`, `BR-20`) quy định chỉ phòng có hợp đồng hiệu lực/sắp hiệu lực mới thuộc diện thêm khoản phát sinh kỳ. Code hiện tại chỉ kiểm tra `r.status === "VACANT"` và đẩy mọi trạng thái khác (gồm cả `MAINTENANCE`) vào nhánh `else` gắn nhãn `"Chưa phát hành"`.
- **Cách tái hiện:** Đăng nhập `quanly01` → vào `/billing/extra-charges` → chọn kỳ `12/2026` → mở dropdown chọn phòng → quan sát `Phòng P103 · Chưa phát hành` (thực tế đang bảo trì) và `Phòng P302 · Phòng trống` (thực tế có hợp đồng sắp hiệu lực).
- **Ảnh hưởng:** Quản lý dễ chọn nhầm phòng đang bảo trì để nhập khoản phát sinh hoặc bỏ sót phòng sắp hiệu lực.
- **Minh chứng:** [screenshots/54_bug_extra_charges.png](./screenshots/54_bug_extra_charges.png) · `TC-UR-01` (FAIL).
- **Phản hồi của nhóm phát triển:** *(Đang chờ phản hồi sau khi gửi mẫu Pha 2 — sẽ cập nhật link/ảnh phản hồi ngay khi nhóm trả lời).*

### F-U2 — Mất mạng khi gửi yêu cầu cư dân làm nút bấm treo ở `Đang gửi…` không báo lỗi (`US-31`)
- **Vị trí lỗi:** Màn hình `/me/requests` — tầng gọi API client `next_nest/client/lib/api.ts` và mutation `use-tenant-requests.ts`.
- **Căn cứ xác định lỗi:** Commit `cb83bb1`; nguyên tắc phản hồi trạng thái hệ thống & xử lý ngoại lệ cho `US-31` (`AC-31-01`). Không cấu hình timeout và tắt chế độ chờ mạng vô hạn của TanStack Query cho thao tác ghi.
- **Cách tái hiện:** Đăng nhập `nguoithue_p101` → vào `/me/requests` → nhập tiêu đề hợp lệ → bật chế độ Offline trong DevTools → bấm **Gửi yêu cầu** → đợi 12 giây.
- **Ảnh hưởng:** Nút khóa cứng ở `Đang gửi…` không hiện thông báo lỗi kết nối hay nút thử lại; người thuê dễ tải lại trang gây mất nội dung đã gõ hoặc thao tác trùng khi mạng hồi phục.
- **Minh chứng:** [screenshots/43b_edge_offline_clean.png](./screenshots/43b_edge_offline_clean.png) · `TC-UR-02` (FAIL).
- **Phản hồi của nhóm phát triển:** *(Đang chờ phản hồi sau khi gửi mẫu Pha 2).*

### F-U3 — Màn hình Báo cáo Thu, chi và lợi nhuận mở lên trống hoàn toàn, thiếu nhất quán (`US-25`)
- **Vị trí lỗi:** Màn hình `/reports/profit` — `next_nest/client/components/reports/profit-report-page-client.tsx` (dòng 73–77).
- **Căn cứ xác định lỗi:** Commit `cb83bb1`; đối chiếu `US-25` (`AC-25-01`) với `US-23` (*Báo cáo doanh thu* `/reports/revenue` tự nạp sẵn 6 tháng gần nhất). `ProfitReportContent` đọc `searchParams.get("from") ?? ""` khiến `hasAppliedRange = false` khi mở từ menu.
- **Cách tái hiện:** Đăng nhập `chunha01` → mở *Báo cáo doanh thu* (tự hiển thị ngay 6 tháng) → chuyển sang *Thu, chi và lợi nhuận* → màn hình trống hoàn toàn, buộc chọn lại *Từ tháng*, *Đến tháng* và bấm *Xem báo cáo*.
- **Ảnh hưởng:** Gây lúng túng cho Chủ nhà (tưởng chưa có dữ liệu) và tăng thao tác thừa mỗi lần kiểm tra báo cáo.
- **Minh chứng:** [screenshots/35_nv08_profit.png](./screenshots/35_nv08_profit.png) · `TC-UR-03` (FAIL).
- **Phản hồi của nhóm phát triển:** *(Đang chờ phản hồi sau khi gửi mẫu Pha 2).*
