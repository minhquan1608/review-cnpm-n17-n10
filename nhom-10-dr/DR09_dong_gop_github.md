# Nhóm 10 (QLKTX) — DR09: Xác định Công sức và Đóng góp Thành viên qua GitHub

- **Nguồn đối chiếu:** Lịch sử Git tại commit `1b08d1700707767e35848165f3f2ba056267690c` (`git shortlog -sn --no-merges 1b08d17`, tổng **153 commit non-merge + 35 merge = 188 commit**) đối chiếu với khai báo trong `172880_SE_Nhóm 10_Checklist_V2.xlsx` (sheet `Thành viên & Đóng góp`) và `docs/18-sprint-backlog.md`.
- **Nguyên tắc khách quan:** Lịch sử Git chỉ phản ánh thao tác đẩy/gộp mã lên GitHub (không ghi nhận phân tích yêu cầu, họp nhóm, làm offline trước khi upload hộ), nên được dùng để đối chiếu xác minh chứ không để quy chụp cá nhân.

---

## Bảng đối chiếu Đóng góp Khai báo (Checklist v2) vs Dấu vết Git thực tế (`1b08d17`)

| Thành viên | Tài khoản GitHub | Khai báo Checklist v2 (Commit / Vai trò / Phạm vi) | Thực tế Git (`1b08d17`, non-merge) | Phát hiện bất thường cần làm rõ |
| :--- | :--- | :--- | :--- | :--- |
| **Phan Phạm Tuấn Anh** | `PhanPhamTuanAnh` (`trantuan321`) | 53 cmt · Kiến trúc & CSDL · 0 endpoint, 0 UI, 14 bảng DB | **53 cmt** (gồm gói upload lớn ban đầu `2342a26` +7.527 dòng & đợt dọn repo 15–19/12) | `git blame` ghi nhận tỷ trọng dòng code rất lớn (kể cả phần WBS 1.1, 1.7 giao người khác) do đứng ra upload gộp gói Sprint 1. |
| **Nguyễn Trọng Đăng** | `trongdangbn-1212` | 24 cmt · Backend · 14 endpoint, 3 UI | **24 cmt** | Có **5 cặp Delete + Create** qua Web UI trên các file giống hệt 100% từng byte (`Buildings.jsx`, `Rooms.jsx`, `rooms.js`, `buildings.js`, `beds.js`) làm đội giả số commit và `+/- LOC`. |
| **Đặng Minh Cường** | `Cuongminh-dev` | 22 cmt · Backend · 14 endpoint, 2 UI | **22 cmt** | Có **12/22 commit là commit rỗng** (0 dòng thay đổi thực chất) do upload trùng qua GitHub Web UI. |
| **Lê Vĩnh Quốc** | `lequoc1420` (14) + `vinhquocpu2` (5) | 19 cmt · Fullstack · 19 endpoint, 5 UI | **19 cmt** (14 + 5) | Có **8/19 commit là commit rỗng**; từng đẩy nhầm `auth.js`, `middleware.js` ra thư mục gốc (`fc6628a`, đã được dọn ở đợt cuối). |
| **Trần Xuân Trọng** | `trongsupham318` | 13 cmt · Backend · 12 endpoint, 1 UI, Test | **13 cmt** | Có **5/13 commit rỗng**; đóng góp rõ nhất ở phần test tích hợp (`server/test/`). |
| **Phạm Mạnh Hùng** | `Hung-dollar` | 10 cmt · PM / Kiểm thử · 7 endpoint, 2 UI, 18 test | **10 cmt** | Tỷ lệ commit message rõ ràng cao nhất nhóm (có dùng Git CLI). |
| **Hà Văn Hùng** | `hung-0` | 7 cmt · BA · 0 endpoint, 0 UI, tài liệu | **7 cmt** | Khớp vai trò BA (tập trung vào tài liệu `docs/01, 02, 03, 11, 22`). |
| **Ngô Đức Thắng** | `Thang20062611` | 5 cmt · UI/UX · 9 endpoint, 2 UI | **5 cmt** | Số commit thấp nhất nhóm, chủ yếu đẩy dồn vào 2 mốc ngày. |

## Kết luận tổng hợp `DR09`
1. **Số lượng commit khớp số học 100%** với bảng Checklist v2 (`153` non-merge + `35` merge = `188`), **nhưng chất lượng dấu vết Git lệch đáng kể so với thực chất**:
   - **32 commit rỗng** (chiếm >20% tổng commit non-merge) và **19/35 merge commit không thay đổi nội dung** khi đo bằng `git diff <merge>^1 <merge> --stat` (trong bảng Checklist v2 nhóm ghi nhận 16 PR *"nội dung không đổi"*).
   - **~95% commit đẩy qua GitHub Web UI** với message mơ hồ (`"Add files via upload"`), và **>50% commit dồn vào tuần cuối** (riêng ngày 14/12 có 92 commit).
2. **Đánh giá:** Nhóm nhiều khả năng làm việc offline rồi upload dồn cuối mỗi sprint hoặc upload hộ qua tài khoản trưởng nhóm kiến trúc (`PhanPhamTuanAnh`), dẫn tới số liệu commit chưa phản ánh chính xác tiến độ làm việc liên tục từng tuần.
