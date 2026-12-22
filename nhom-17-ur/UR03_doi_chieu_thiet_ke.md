# Nhóm 17 (ASHES) — UR03: Rà soát Thiết kế dưới góc nhìn người dùng

- **Đối tượng rà soát:** 20 bản Wireframe `next_nest/report/ui-ux/M01..M19 (*.png)` (commit `d3554d7`, PR #8), tài liệu nghiệp vụ `03-UseCasesAndFlows.md` và giao diện thực tế trên `cb83bb10d6a2d2202a4ecc10810cb9379097e27c`.
- **Nguyên tắc:** Không mặc nhiên coi mọi khác biệt giữa wireframe và sản phẩm thực tế là lỗi — chỉ ghi nhận những điểm gây sai lệch nghiệp vụ hoặc bất tiện rõ rệt cho người dùng.

---

## Đối chiếu 3 màn hình nghiệp vụ cốt lõi

| # | Màn hình thực tế | Wireframe / Tài liệu đối chiếu | Khác biệt quan sát được | Đánh giá (Lỗi vs Góp ý UX / Khác biệt chấp nhận được) | Minh chứng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `/contracts/new` (*Lập hợp đồng thuê*) | `M05 · Lập hợp đồng thuê.png` (`US-07`, `US-21`) | Sản phẩm bổ sung thêm nút gợi ý tên đăng nhập từ SĐT, chọn chu kỳ thu tiền phòng (1/3/6 tháng) và hiển thị mật khẩu tạm có nút sao chép. Tuy nhiên, trên biểu mẫu dài ~18 trường, tải lại trang (F5) hoặc rời trang làm mất sạch dữ liệu đang nhập mà không có cảnh báo. | - Bổ sung gợi ý SĐT & chu kỳ thu: **Cải tiến tốt** (không phải lỗi).<br>- Mất dữ liệu biểu mẫu dài khi F5 không cảnh báo: **Bất tiện UX (nhỏ)** — nên thêm `beforeunload` khi `isDirty` (`TC-UR-05`). | [screenshots/17_nv04_new_contract_form.png](./screenshots/17_nv04_new_contract_form.png), [screenshots/18_nv04_contract_created.png](./screenshots/18_nv04_contract_created.png) |
| **2** | `/requests` & `/requests/[id]` (*Danh sách & xử lý yêu cầu*) | `M10 · Danh sách yêu cầu cần xử lý.png`, `M11 · Chi tiết và duyệt yêu cầu.png` (`US-31`) | Luồng lọc theo loại/trạng thái và cập nhật *Tiếp nhận → Hoàn thành* khớp tài liệu nghiệp vụ. Tuy nhiên, hộp thoại xác nhận (*"Tiếp nhận xử lý yêu cầu?"*) thiếu thuộc tính `role="dialog"` chuẩn ARIA (khác với modal Ghi nhận thanh toán dùng Radix Dialog). | - Bố cục chi tiết gọn hơn wireframe: **Chấp nhận được**.<br>- Thiếu `role="dialog"` trên hộp thoại xác nhận: **Góp ý khả năng tiếp cận (nhỏ)**. | [screenshots/13_nv03_quanly_requests.png](./screenshots/13_nv03_quanly_requests.png), [screenshots/15d_nv03_completed.png](./screenshots/15d_nv03_completed.png) |
| **3** | `/me/invoices` (*Hóa đơn & lịch sử thanh toán — Người thuê*) | `M17 · Hóa đơn của tôi — Người thuê.png`, `M19 · Lịch sử thanh toán — Người thuê.png` (`US-29`) | Bảng kê 7 khoản thu rõ ràng. Tuy nhiên: (a) Tab *Lịch sử thanh toán* còn để lộ chuỗi kỹ thuật tiếng Anh `(CANCELLED)` trong câu tiếng Việt; (b) Ở màn hình điện thoại `375px`, bảng rộng `819px–938px` làm khuất cột *Thao tác* bên phải. | - Lộ chuỗi `(CANCELLED)` trong UI tiếng Việt: **Lỗi hiển thị nhỏ (L1)**.<br>- Khuất cột thao tác trên mobile `375px`: **Góp ý UX** (nên chuyển dạng thẻ card cho mobile). | [screenshots/10_nv02_p101_invoice_detail.png](./screenshots/10_nv02_p101_invoice_detail.png), [screenshots/49a_resp_tenant_inv_375.png](./screenshots/49a_resp_tenant_inv_375.png) |

### Góp ý UX bổ sung trên các màn Sprint 3 (chưa có Wireframe)
- Trong Checklist v2 (dòng 6), nhóm chỉ thiết kế wireframe cho 20 màn (`M01`–`M19`) và **chưa có wireframe cho các màn Sprint 3** như `/billing/extra-charges` (`US-16`), `/reports/profit` (`US-25`), `/audit-logs` (`US-33`).
- Riêng `/reports/profit` (`US-25`): màn hình mở lên hiển thị lời nhắc *"Chọn khoảng tháng và nhấn Xem báo cáo để hiển thị số liệu."* (đúng `AC-25-01`, **không tính là lỗi**); tuy nhiên để đồng nhất trải nghiệm với `/reports/revenue`, nhóm có thể cân nhắc tự chọn sẵn khoảng 6 tháng mặc định.
