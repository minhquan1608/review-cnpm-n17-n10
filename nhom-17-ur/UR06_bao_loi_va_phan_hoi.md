# Nhóm 17 (ASHES) — UR06: Xác minh Lỗi đã ghi nhận & Báo cáo 3 Lỗi hợp lệ

---

## 1. Kiểm tra lại 02 lỗi Nhóm 17 đã ghi nhận trong `bug-report.md`

Nguồn: `next_nest/report/test/bug-report.md` (commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c`, 17 lỗi đã ghi nhận).

| Mã lỗi nhóm | Mô tả lỗi & Cách sửa nhóm khai báo | PR sửa | Kết quả kiểm chứng trên `cb83bb1` |
| :--- | :--- | :--- | :--- |
| **BUG-16** | Hai thư mục trang phòng đặt tên tham số đường dẫn động khác nhau (`[id]` và `[roomId]`): build vẫn thành công nhưng giao diện không khởi động được. Cách sửa: gộp về `[roomId]`, thêm khởi động thử vào CI. | PR #65 (`f1ccdd9`) | **Đã khắc phục xác nhận:** Trên `cb83bb1`, thư mục `next_nest/client/app/rooms/[id]` đã bị xóa và gộp về `app/rooms/[roomId]/page.tsx`; CI đã có bước khởi động thử bản build (`8f669d3`). |
| **BUG-09** | Tải lại trang Khoản phát sinh (`/billing/extra-charges`) rồi xóa một khoản thì không xóa được do mất kỳ đang chọn. Cách sửa khai báo: **"Lấy kỳ từ đường dẫn, thêm hộp xác nhận xóa"**. | PR #33 | **Chưa khắc phục triệt để (`→ UR-F03`):** Phần hộp thoại `AlertDialog` xác nhận xóa và nút xóa đã hoạt động (nhờ fallback `periods[0]?.id`), **nhưng hoàn toàn không lấy/lưu kỳ từ đường dẫn URL** (`extra-charges-client.tsx:60-67` chỉ dùng `useState("")`, không dùng `useSearchParams`). Khi chọn kỳ cũ rồi nhấn F5, trang vẫn mất kỳ đang chọn và nhảy về kỳ mới nhất. |

---

## 2. Danh sách 03 lỗi hợp lệ đã xác minh trên `cb83bb1` (Đạt điều kiện ≥ 3 lỗi hợp lệ)

### UR-F01 — Sai nhãn trạng thái phòng ở dropdown màn hình Khoản phát sinh (`US-16`)
- **Vị trí lỗi:** Màn hình `/billing/extra-charges` — `next_nest/client/components/billing/extra-charges-client.tsx` (dòng 107–115), commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c`.
- **Căn cứ xác định lỗi:** Theo `next_nest/report/us/detailed/us-16.md` (`AC-16-05`, `BR-11`, `BR-20`), phòng không có hợp đồng hiệu lực hoặc sắp hiệu lực không thuộc diện lập khoản phát sinh kỳ (máy chủ đã có kiểm tra chặn `409 ROOM_NOT_OCCUPIED` khi lưu tại `next_nest/apis/src/billing/billing-periods.service.ts:253-258`). Tuy nhiên, trên giao diện `extra-charges-client.tsx:107-115`, logic tạo nhãn chỉ rẽ nhánh `pv?.status === "ALREADY_ISSUED"` và `r.status === "VACANT"`, đẩy phòng đang bảo trì (`MAINTENANCE`) vào nhánh `else` gắn nhãn `"Chưa phát hành"` khiến phòng bảo trì trông như thuộc diện lập hóa đơn. Đồng thời, trong bộ dữ liệu mẫu `seed-demo.mjs:198`, phòng `P302` có hợp đồng sắp hiệu lực bắt đầu ngày `shift(TODAY, 0, 7)` (`30/12/2026 <= 31/12/2026`, xuất hiện trong bản xem trước kỳ `12/2026` tại `26_nv05_preview_12_2026.png`) nhưng dropdown vẫn gắn nhãn `"Phòng trống"`.
- **Cách tái hiện:** Đăng nhập `quanly01` → vào `/billing/extra-charges` → chọn kỳ `12/2026` → mở dropdown chọn phòng → quan sát `Phòng P103 · Chưa phát hành` (thực tế đang bảo trì) và `Phòng P302 · Phòng trống` (thực tế có hợp đồng bắt đầu `30/12/2026` thuộc kỳ `12/2026`).
- **Ảnh hưởng:** Quản lý dễ chọn nhầm phòng bảo trì `P103`, mất công nhập đầy đủ mô tả và số tiền rồi bấm lưu mới bị máy chủ từ chối `409`; đồng thời dễ bỏ qua `P302` vì tưởng là phòng trống không có hợp đồng trong kỳ.
- **Minh chứng:** [screenshots/54_bug_extra_charges.png](./screenshots/54_bug_extra_charges.png) · `TC-UR-01` (FAIL).
- **Phản hồi của nhóm phát triển:** Chưa có phản hồi *(mẫu báo lỗi đã chuẩn bị tại `PHA2_TIN_NHAN_BAO_LOI_NHOM17_VA_NHOM10.md`, sẽ cập nhật ảnh/link phản hồi ngay sau khi gửi và nhận trả lời từ Nhóm 17)*.

### UR-F02 — Mất mạng khi gửi yêu cầu cư dân làm nút bấm treo ở `Đang gửi…` không báo lỗi (`US-31`)
- **Vị trí lỗi:** Màn hình `/me/requests` — tầng gọi API client `next_nest/client/lib/api.ts` và hook `next_nest/client/hooks/use-tenant-requests.ts`, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c`.
- **Căn cứ xác định lỗi:** Đặc tả `next_nest/report/us/detailed/us-31.md` (`AC-31-01`) mới mô tả luồng gửi thành công và **chưa quy định xử lý khi mất mạng**; căn cứ đánh giá là nguyên tắc phản hồi trạng thái hệ thống & xử lý lỗi cho người dùng cuối (Nielsen H1, H9). Mã nguồn không cấu hình timeout cho thao tác ghi và giữ nguyên cơ chế `networkMode: 'online'` mặc định của TanStack Query khiến mutation bị treo vô thời hạn khi mất kết nối.
- **Cách tái hiện:** Đăng nhập `nguoithue_p101` → vào `/me/requests` → nhập tiêu đề hợp lệ → bật chế độ Offline trong DevTools → bấm **Gửi yêu cầu** → đợi 12 giây.
- **Ảnh hưởng:** Nút khóa cứng ở `Đang gửi…` không hiện thông báo lỗi kết nối hay nút thử lại; người thuê ở khu vực sóng yếu dễ tải lại trang gây mất nội dung đã gõ hoặc phát sinh gửi lặp âm thầm khi có mạng lại.
- **Minh chứng:** [screenshots/43b_edge_offline_clean.png](./screenshots/43b_edge_offline_clean.png) · `TC-UR-02` (FAIL).
- **Phản hồi của nhóm phát triển:** Chưa có phản hồi *(sẽ cập nhật sau khi gửi báo lỗi cho Nhóm 17)*.

### UR-F03 — Lỗi `BUG-09` khai báo đã sửa nhưng vẫn mất kỳ đang chọn khi tải lại trang Khoản phát sinh (`US-16`)
- **Vị trí lỗi:** Màn hình `/billing/extra-charges` — `next_nest/client/components/billing/extra-charges-client.tsx` (dòng 60–67, 151–153) và `next_nest/client/app/billing/extra-charges/page.tsx`, commit `cb83bb10d6a2d2202a4ecc10810cb9379097e27c`.
- **Căn cứ xác định lỗi:** Theo Phần C.1 của `HƯỚNG DẪN REVIEW BÀI TẬP LỚN.docx`, lỗi đã có trong Bug Report nhưng được khai báo đã khắc phục mà reviewer chứng minh được vẫn tồn tại được tính là lỗi hợp lệ. Trong `next_nest/report/test/bug-report.md` (`BUG-09`, PR #33), Nhóm 17 khai báo cách sửa là **"Lấy kỳ từ đường dẫn, thêm hộp xác nhận xóa"** với trạng thái **"Đã sửa"**. Tuy nhiên kiểm chứng trực tiếp trên `cb83bb1` cho thấy cả `extra-charges/page.tsx` lẫn `extra-charges-client.tsx` **không dùng `useSearchParams` và không đọc/ghi tham số kỳ trên URL**; trạng thái `selectedPeriodId` chỉ lưu bằng `useState("")` và mặc định `periods[0]?.id`.
- **Cách tái hiện:** Đăng nhập `quanly01` → mở `/billing/extra-charges` → đổi dropdown kỳ hóa đơn từ kỳ mới nhất sang một kỳ cũ hơn (ví dụ `11/2026`) → quan sát URL trình duyệt không có tham số kỳ → nhấn `F5` tải lại trang → kỳ đang chọn lập tức bị mất và nhảy về lại kỳ đầu danh sách (`periods[0]`).
- **Ảnh hưởng:** Quản lý đang kiểm tra hoặc chỉnh sửa khoản phát sinh ở kỳ cũ nếu tải lại trang sẽ bị chuyển ngầm sang kỳ mới nhất mà không có thông báo, dễ nhập hoặc xóa nhầm khoản phát sinh của kỳ khác.
- **Minh chứng:** `extra-charges-client.tsx:60-67,151-153` · `bug-report.md` (`BUG-09`) · `TC-UR-03` (FAIL).
- **Phản hồi của nhóm phát triển:** Chưa có phản hồi *(sẽ cập nhật sau khi gửi báo lỗi cho Nhóm 17)*.
