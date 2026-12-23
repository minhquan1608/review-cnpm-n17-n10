# Nhóm 10 (QLKTX) — DR09: Phân tích Đóng góp Thành viên qua GitHub (theo quy trình C5.5 — Phần B & Phần C)

- **Kho mã nguồn đối chiếu:** `https://github.com/trantuan321/ktx-management`
- **Phạm vi dữ liệu trích xuất:**
  - **Toàn bộ nhánh gốc của Nhóm 10 (`--remotes=origin`):** **193 commit** (`158` non-merge + `35` merge PR), thời gian từ `2026-11-08` đến `2026-12-19` *(lưu ý kỹ thuật: không dùng `--all` nguyên bản vì bản clone cục bộ có thêm 2 commit sửa lỗi `DR11` của reviewer trên nhánh `fix/dr11-gender-invoice-token`; `--remotes=origin` giữ nguyên 100% toàn bộ nhánh thực tế của Nhóm 10, bao gồm 5 commit trên 2 nhánh chưa merge vào `main`)*.
  - **Nhánh giao nộp `main` (`1b08d1700707767e35848165f3f2ba056267690c`):** **188 commit** (`153` non-merge + `35` merge PR), dùng để đối chiếu 1–1 với `172880_SE_Nhóm 10_Checklist_V2.xlsx` (sheet `Thành viên & Đóng góp` và `Commits & PRs`).
- **Tài liệu hướng dẫn áp dụng:** `IT3180_0505_C5.5 — Thực hành kết hợp AI và Git phân tích Repository` (Mục 2 An toàn dữ liệu, Mục 3 Khung vai trò Prompt 0, Mục 5 Phần B Bước B1–B4, Mục 6 Phần C Tự phản biện).
- **Quy tắc bắt buộc & An toàn dữ liệu:**
  1. Đã rà soát kho mã nguồn trước khi trích xuất dữ liệu cho AI: không phát hiện API key hay mật khẩu production thực tế (`JWT_SECRET` trong `config.js` chỉ là chuỗi fallback mặc định đã ghi nhận ở `DR08`; file Excel mật khẩu sinh viên đã được nhóm không commit theo ghi chú Checklist v2). Địa chỉ email cá nhân trong lịch sử Git công khai chỉ sử dụng để gộp danh tính ở Bước B1.
  2. Mọi nhận xét đều kèm bằng chứng cụ thể (mã commit, đường dẫn tệp, con số đo trực tiếp từ `git log`), tách bạch rõ **"dữ liệu Git nói gì"** với **"suy đoán / câu hỏi cần xác minh"**.
  3. **TUYỆT ĐỐI không xếp hạng** thành viên "giỏi hơn / lười hơn". Mọi bảng đều sắp xếp trung lập theo thứ tự chữ cái (A–Z) hoặc thứ tự Checklist.
  4. **Giới hạn của dữ liệu Git:** `git log` **KHÔNG** ghi nhận viết báo cáo/nội dung tài liệu trước khi người khác upload hộ, làm slide, thiết kế wireframe/Figma, thuyết trình, quản lý dự án, họp nhóm, pair programming hay review code ngoài GitHub. Không được kết luận ai "làm ít" chỉ vì ít commit hoặc ít dòng code.

---

## Bước B1 — Kiểm tra và gộp danh tính tác giả (Prompt 2)

### Lệnh thu thập dữ liệu
```bash
git shortlog -sne --no-merges --remotes=origin
git log --remotes=origin --no-merges --format='%ae | %an' | sort -u
```

### Phát hiện danh tính trùng lặp (*Cạm bẫy #2 — Danh tính lẫn lộn*)
Lệnh `git shortlog -sne --no-merges --remotes=origin` trả về **10 dòng tác giả** (trên riêng `main` là **9 dòng**), nhiều hơn số thành viên thật là **8 người**. Nguyên nhân do **2 thành viên** commit dưới 2 tên tác giả khác nhau nhưng cùng một địa chỉ email:

| Danh tính gốc (Tên chuẩn theo Checklist v2) | Email gốc trong Git | Các bí danh (`author name`) phát hiện | Số commit (`origin/*` / `main`) | Bằng chứng gộp |
| :--- | :--- | :--- | :---: | :--- |
| **Phan Phạm Tuấn Anh** | `icefirewater12@gmail.com` | `PhanPhamTuanAnh` (53 / 53), `trantuan321` (1 / 0) | **54 / 53** | Cùng email `icefirewater12@gmail.com`; `trantuan321` xuất hiện tại commit `52d8274` trên `origin/feat/pm-dashboard-reports-docs` |
| **Lê Vĩnh Quốc** | `vinhquocpu2@gmail.com` | `lequoc1420` (15 / 14), `vinhquocpu2` (5 / 5) | **20 / 19** | Cùng email `vinhquocpu2@gmail.com`; `lequoc1420` có thêm 1 commit `de6def6` trên `origin/vinhquocpu2-patch-2` |
| **Đặng Minh Cường** | `curious13306@gmail.com` | `Cuongminh-dev` | **22 / 22** | 1 danh tính duy nhất |
| **Hà Văn Hùng** | `havanhungk102l@gmail.com` | `hung-0` | **7 / 7** | 1 danh tính duy nhất |
| **Ngô Đức Thắng** | `ngothangduc7@gmail.com` | `Thang20062611` | **5 / 5** | 1 danh tính duy nhất |
| **Nguyễn Trọng Đăng** | `trongdangbn@gmail.com` | `trongdangbn-1212` | **24 / 24** | 1 danh tính duy nhất |
| **Phạm Mạnh Hùng** | `phammanhhungbt2@gmail.com` | `Hung-dollar` | **13 / 10** | 1 danh tính duy nhất; có thêm 3 commit (`8409a6f`, `3138cc0`, `e9dcaa7`) trên `origin/feat/pm-dashboard-reports-docs` |
| **Trần Xuân Trọng** | `txtrong318@gmail.com` | `trongsupham318` | **13 / 13** | 1 danh tính duy nhất |

### Nội dung file `.mailmap` chuẩn hóa danh tính
```text
Phan Phạm Tuấn Anh <icefirewater12@gmail.com> PhanPhamTuanAnh <icefirewater12@gmail.com>
Phan Phạm Tuấn Anh <icefirewater12@gmail.com> trantuan321 <icefirewater12@gmail.com>
Lê Vĩnh Quốc <vinhquocpu2@gmail.com> lequoc1420 <vinhquocpu2@gmail.com>
Lê Vĩnh Quốc <vinhquocpu2@gmail.com> vinhquocpu2 <vinhquocpu2@gmail.com>
Đặng Minh Cường <curious13306@gmail.com> Cuongminh-dev <curious13306@gmail.com>
Hà Văn Hùng <havanhungk102l@gmail.com> hung-0 <havanhungk102l@gmail.com>
Ngô Đức Thắng <ngothangduc7@gmail.com> Thang20062611 <ngothangduc7@gmail.com>
Nguyễn Trọng Đăng <trongdangbn@gmail.com> trongdangbn-1212 <trongdangbn@gmail.com>
Phạm Mạnh Hùng <phammanhhungbt2@gmail.com> Hung-dollar <phammanhhungbt2@gmail.com>
Trần Xuân Trọng <txtrong318@gmail.com> trongsupham318 <txtrong318@gmail.com>
```

### Cảnh báo trường hợp mơ hồ cần xác nhận với nhóm
- **Về ánh xạ email–tên tác giả:** Không còn trường hợp mơ hồ (8/8 email khớp 1–1 với sheet `Thành viên & Đóng góp` trong Checklist v2; không có `noreply@github.com` ở trường `author`).
- **Trường hợp cần xác nhận thêm với nhóm:**
  1. **5 commit trên nhánh chưa merge vào `main`:** `origin/feat/pm-dashboard-reports-docs` có 4 commit (`52d8274` của `trantuan321`; `8409a6f`, `3138cc0`, `e9dcaa7` của `Hung-dollar`) và `origin/vinhquocpu2-patch-2` có 1 commit (`de6def6` của `lequoc1420`). Cần hỏi nhóm xem nội dung các commit này đã được upload thủ công sang `main` bằng commit khác (dạng trùng lặp) hay bị bỏ quên khi bàn giao.
  2. **Tỷ lệ `committer = GitHub <noreply@github.com>` rất cao:** `151/158` commit (`95,6%`) trên `origin/*` và `150/153` commit (`98,0%`) trên `main` được đẩy qua giao diện GitHub Web UI, không có trailer `Co-authored-by`, khiến không thể phân biệt người tự viết với người upload hộ.

---

## Bước B2 & B3 — Phân tích đóng góp thành viên từ lịch sử Git đầy đủ (Prompt 3)

### Lệnh thu thập dữ liệu
```bash
git log --remotes=origin --no-merges --numstat --date=short \
  --pretty=format:'COMMIT|%h|%an|%ae|%ad|%s' > gitlog_full.txt
```

### 1. Bảng tổng hợp đóng góp mỗi thành viên (đã gộp danh tính, xếp A–Z)

#### 1a. Số liệu thô toàn bộ nhánh gốc (`--remotes=origin`, 158 non-merge) & đối chiếu `main` (`1b08d17`, 153 non-merge)

| Thành viên (A–Z) | Commit `origin/*` (`main` / `!main`) | Commit rỗng (0 file) | Dòng thêm (`origin/*` / `main`) | Dòng xóa (`origin/*` / `main`) | Dòng net (`origin/*` / `main`) | Số file từng chạm | Thời gian hoạt động (Số ngày) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Đặng Minh Cường** | 22 (22 / 0) | **12** | +1.685 / +1.685 | -156 / -156 | +1.529 / +1.529 | 9 | `2026-11-16` → `2026-12-14` (3 ngày) |
| **Hà Văn Hùng** | 7 (7 / 0) | 0 | +937 / +937 | -31 / -31 | +906 / +906 | 11 | `2026-11-30` → `2026-12-14` (2 ngày) |
| **Lê Vĩnh Quốc** | 20 (19 / 1) | **8** | +2.984 / +2.970 | -9 / -9 | +2.975 / +2.961 | 13 | `2026-11-16` → `2026-12-14` (3 ngày) |
| **Ngô Đức Thắng** | 5 (5 / 0) | 0 | +1.450 / +1.450 | -457 / -457 | +993 / +993 | 10 | `2026-11-17` → `2026-12-13` (3 ngày) |
| **Nguyễn Trọng Đăng** | 24 (24 / 0) | **4** | +3.149 / +3.149 | -1.497 / -1.497 | +1.652 / +1.652 | 14 | `2026-11-29` → `2026-12-14` (3 ngày) |
| **Phạm Mạnh Hùng** | 13 (10 / 3) | 0 | +7.488 / +4.781 | -735 / -553 | +6.753 / +4.228 | 23 | `2026-11-14` → `2026-12-15` (5 ngày) |
| **Phan Phạm Tuấn Anh** | 54 (53 / 1) | **3** | +42.652 / +28.644 | -11.801 / -11.801 | +30.851 / +16.843 | 169 | `2026-11-08` → `2026-12-19` (9 ngày) |
| **Trần Xuân Trọng** | 13 (13 / 0) | **5** | +1.322 / +1.322 | -65 / -65 | +1.257 / +1.257 | 5 | `2026-11-16` → `2026-12-14` (3 ngày) |
| **Tổng cộng** | **158 (153 / 5)** | **32** | **+61.667 / +44.938** | **-14.751 / -14.569** | **+46.916 / +30.369** | — | **`2026-11-08` → `2026-12-19` (14 ngày)** |

#### 1b. Số liệu sau khi lọc artifact/tệp tự sinh (`node_modules/`, `package-lock.json`, `client/dist/`, `ktx.db*`, `.xlsx`, `.pptx`) & đối chiếu Checklist v2

| Thành viên (A–Z) | Vai trò & Phạm vi khai báo (Checklist v2) | Commit có thay đổi nguồn (`main`) | +Dòng thuần (`main`) | -Dòng thuần (`main`) | Net thuần (`main`) | +Dòng / -Dòng thuần (`origin/*`) | Nhận xét đối chiếu Checklist v2 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Đặng Minh Cường** | Backend · 22 cmt · 14 endpoint, 2 UI | 10 | +1.685 | -156 | +1.529 | +1.685 / -156 | Tổng 22 cmt khớp Checklist nhưng **12/22 là commit rỗng** (0 file thay đổi). |
| **Hà Văn Hùng** | BA · 7 cmt · 0 endpoint, 0 UI, tài liệu | 7 | +937 | -31 | +906 | +937 / -31 | Khớp 7 cmt; ngoài tài liệu (`docs/02, 03, 11, 22`) còn đứng tên upload 5 file code FE/BE (`PR #3`). |
| **Lê Vĩnh Quốc** | Fullstack · 19 cmt · 19 endpoint, 5 UI | 10 | +2.970 | -9 | +2.961 | +2.984 / -9 | Khớp 19 cmt `main` sau gộp 2 bí danh, nhưng **8/19 là commit rỗng**; từng đẩy nhầm `auth.js`, `middleware.js` ra gốc (`fc6628a`). |
| **Ngô Đức Thắng** | UI/UX · 5 cmt · 9 endpoint, 2 UI | 5 | +1.450 | -457 | +993 | +1.450 / -457 | Khớp 5 cmt; trong đó `0480759` (`+449/-449`) là đổi CRLF/LF (0 diff logic). Wireframe/UI có phần do người khác gộp commit. |
| **Nguyễn Trọng Đăng** | Backend · 24 cmt · 14 endpoint, 3 UI | 16 | +2.042 | -1.497 | +545 | +2.042 / -1.497 | Khớp 24 cmt nhưng có **4 commit rỗng** và **5 cặp Delete+Create trùng 100% byte** (`+1.333/-1.333`). |
| **Phạm Mạnh Hùng** | PM / Kiểm thử · 10 cmt · 7 endpoint, 2 UI, 18 test | 9 | +2.483 | -521 | +1.962 | +4.687 / -703 | Khớp 10 cmt `main`; giảm mạnh từ `+4.781` xuống `+2.483` khi bỏ `package-lock.json` (`+2.273` ở `255d56d`). Không trực tiếp commit file trong `server/test/`. |
| **Phan Phạm Tuấn Anh** | Kiến trúc & CSDL · 53 cmt · 0 endpoint, 0 UI, 14 bảng DB | 37 | +15.613 | -761 | +14.852 | +26.010 / -761 | Khớp 53 cmt `main`; LOC giảm gần nửa khi bỏ `node_modules/` (`±9.335`), `package-lock.json` (`+3.111`), `client/dist/`. Vẫn chiếm >54% LOC thuần do upload gộp gói Sprint 1 & `Transfers.jsx`. |
| **Trần Xuân Trọng** | Backend · 13 cmt · 12 endpoint, 1 UI, 13 test | 8 | +1.322 | -65 | +1.257 | +1.322 / -65 | Khớp 13 cmt nhưng **5/13 là commit rỗng**; là tác giả chính trên Git của `server/test/` (1.091 dòng). |
| **Tổng cộng** | **8 thành viên · 153 cmt `main`** | **102** | **+28.502** | **-3.497** | **+25.005** | **+41.117 / -3.679** | **Số học khớp 100% Checklist v2**, nhưng dấu vết Git bị nhiễu nặng bởi Web UI, file tự sinh và upload gộp. |

---

### 2. Phân loại công việc theo đường dẫn tệp và mô tả commit

Quy tắc phân loại theo đường dẫn tệp: **Backend** (`server/src/**`, `auth.js`, `middleware.js`), **Frontend** (`client/src/**`, `client/index.html`), **Tài liệu** (`docs/**`, `README.md`, `.md`, `.pptx`, `.xlsx`), **Test** (`server/test/**`), **Cấu hình** (`.github/**`, `Dockerfile`, `docker-compose.yml`, `package*.json`, `.gitignore`, `.dockerignore`, `client/dist/**`, `server/data/**`, `node_modules/**`). Giá trị trong ô: `số commit chạm (tổng LOC thuần thêm+xóa)` trên nhánh `main` (`1b08d17`).

| Thành viên (A–Z) | Backend | Frontend | Tài liệu | Test | Cấu hình | Đối chiếu dữ liệu Git với vai trò khai báo |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Đặng Minh Cường** | 6 (808) | 1 (555) | 1 (182) | 0 (0) | 2 (296) | Phù hợp Backend + một phần FE (`Invoices.jsx`, `Students.jsx`). |
| **Hà Văn Hùng** | 2 (65) | 3 (196) | 2 (707) | 0 (0) | 0 (0) | Chính là Tài liệu (BA); 5 commit BE/FE thuộc đợt upload `PR #3` (`AuthContext`, `ChangePassword`...). |
| **Lê Vĩnh Quốc** | 7 (1.562) | 3 (1.417) | 1 (0) | 0 (0) | 0 (0) | Khớp vai trò Fullstack (cân bằng BE & FE, gồm `studentImport.js`, `Contracts.jsx`, `Transfers.jsx`). |
| **Ngô Đức Thắng** | 3 (326) | 2 (1.581) | 0 (0) | 0 (0) | 0 (0) | Chủ yếu FE (`Maintenance.jsx`, `Notifications.jsx`, components); phần wireframe/HTML nằm trong gói upload của Tuấn Anh. |
| **Nguyễn Trọng Đăng** | 6 (910) | 4 (1.756) | 10 (873) | 0 (0) | 0 (0) | BE + FE + Slide/Báo cáo Sprint 2–3 *(lưu ý: BE & FE bị đội bởi 5 cặp Delete+Create trùng byte)*. |
| **Phạm Mạnh Hùng** | 2 (425) | 5 (1.552) | 4 (1.026) | 0 (0) | 2 (1) | Trên `origin/*` có thêm 3 commit (`+2.204` dòng BE/FE/Docs trên nhánh chưa merge); chưa có commit trực tiếp trong `server/test/`. |
| **Phan Phạm Tuấn Anh** | 7 (3.274) | 3 (6.709) | 23 (5.834) | 1 (371) | 22 (186) | Rất rộng trên mọi tầng dù khai báo `0 endpoint, 0 UI` — bằng chứng rõ của việc khởi tạo khung & upload gộp cho nhóm. |
| **Trần Xuân Trọng** | 2 (21) | 0 (0) | 3 (275) | 3 (1.091) | 0 (0) | Dấu vết mạnh nhất ở tầng **Test** (`integration.test.js`, `import-change-password.test.js`); phần code BE `applications.js` chủ yếu được upload ban đầu qua gói của Tuấn Anh. |

---

### 3. Nhịp làm việc theo tuần ISO (`2026-W45` → `2026-W51`)

Thống kê commit non-merge theo tuần trên toàn bộ `origin/*` (`158` commit) — trong ngoặc là số commit trên `main` (`153` commit) nếu khác:

| Thành viên (A–Z) | W45 *(08/11)* | W46 *(09–15/11)* | W47 *(16–22/11)* | W48 *(23–29/11)* | W49 *(30/11–06/12)* | W50 *(07–13/12)* | W51 *(14–19/12)* | Số tuần hoạt động | Số ngày có commit |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Đặng Minh Cường** | 0 | 0 | 4 | 0 | 4 | 0 | **14** | 3 / 7 | 3 |
| **Hà Văn Hùng** | 0 | 0 | 0 | 0 | 1 | 0 | **6** | **2 / 7** | **2** |
| **Lê Vĩnh Quốc** | 0 | 0 | 5 | 0 | 4 | 0 | **11** (10) | 3 / 7 | 3 |
| **Ngô Đức Thắng** | 0 | 0 | 1 | 0 | 2 | 2 | 0 | 3 / 7 | 3 |
| **Nguyễn Trọng Đăng** | 0 | 0 | 0 | **14** | 0 | 4 | 6 | 3 / 7 | 3 |
| **Phạm Mạnh Hùng** | 0 | 1 | 0 | 2 | 0 | 1 | **9** (6) | 4 / 7 | 5 |
| **Phan Phạm Tuấn Anh** | 2 | 11 (10) | 0 | 1 | 0 | 0 | **40** | 4 / 7 | 9 |
| **Trần Xuân Trọng** | 0 | 0 | 2 | 0 | 3 | 0 | **8** | 3 / 7 | 3 |
| **Tổng (`origin/*`)** | **2** | **12** | **12** | **17** | **14** | **7** | **94 (59,5%)** | — | **14 ngày** |
| **Tổng (`main`)** | **2** | **11** | **12** | **17** | **14** | **7** | **90 (58,8%)** | — | **14 ngày** |

**Dữ liệu Git cho thấy về nhịp làm việc:**
- **Dồn cục rất mạnh vào tuần cuối `W51` (14–19/12/2026):** `94/158` commit non-merge (`59,5%`) trên `origin/*` và `90/153` (`58,8%`) trên `main` tập trung trong tuần cuối; riêng **ngày `2026-12-14`** ghi nhận **92 commit trên `main`** (`58` non-merge + `34` merge PR; `62` non-merge nếu tính cả `origin/*`).
- **Hoạt động rời rạc theo từng đợt upload (batch):** Toàn bộ 8 thành viên chỉ có commit trong tổng cộng **14 ngày** trên khung thời gian 6 tuần (`08/11`–`19/12`). `Hà Văn Hùng` chỉ có dấu vết trong **2 tuần / 2 ngày** (`30/11` và `14/12`); 5 thành viên khác (`Cường`, `Quốc`, `Thắng`, `Đăng`, `Trọng`) mỗi người chỉ có commit trong đúng **3 ngày** (khớp với 3 mốc kết thúc Sprint 1, 2, 3).

---

### 4. Cảnh báo cần người kiểm chứng (kèm bằng chứng cụ thể)

#### (a) Commit tăng/giảm dòng đột biến (*Cạm bẫy #3 — Số dòng LOC là thước đo tồi*)

| Hash | Ngày | Tác giả (`author`) | Mô tả commit | Dòng thêm / xóa (thô) | Dòng thuần (lọc artifact) | Phân tích thực chất |
| :--- | :---: | :--- | :--- | :---: | :---: | :--- |
| `52d8274` | `2026-11-14` | `trantuan321` | `Initial commit` | `+14.008 / -0` | `+10.397 / -0` | Bản init 61 file trên nhánh ngoài `main` (`feat/pm-dashboard-reports-docs`), trùng phần lớn code với `main`. |
| `b2bda1a` | `2026-11-14` | `PhanPhamTuanAnh` | `Add files via upload` | **`+9.335 / -0`** | `0 / 0` | Đẩy nhầm 78 file thư mục `node_modules/` (như `yallist`, `yargs-parser`) qua Web UI. |
| `2718925` | `2026-11-15` | `PhanPhamTuanAnh` | `Delete node_modules directory` | **`+0 / -9.335`** | `0 / 0` | Xóa lại đúng 78 file `node_modules/` đã đẩy nhầm hôm trước (dọn rác có ích). |
| `2342a26` | `2026-11-15` | `PhanPhamTuanAnh` | `Add files via upload` | **`+7.527 / -0`** | `+7.442 / -0` | Upload gộp 45 file source FE/BE + `client/dist/` của cả nhóm vào cuối Sprint 1. |
| `a5c5610` | `2026-11-09` | `PhanPhamTuanAnh` | `Add files via upload` | `+3.145 / -0` | `+34 / -0` | `3.111` dòng đến từ file tự sinh `package-lock.json`. |
| `255d56d` | `2026-12-13` | `Hung-dollar` | `feat(reports): thêm dữ liệu Excel test và cập nhật báo cáo` | `+2.382 / -10` | `+119 / -0` | `2.273` dòng đến từ `package-lock.json`; code thật chỉ 119 dòng + 2 file `.xlsx`. |
| `eb19271` | `2026-11-14` | `PhanPhamTuanAnh` | `Add files via upload` | `+2.105 / -0` | `+2.105 / -0` | Upload gộp 10 file `docs/01..10` (bao gồm cả tài liệu phân công cho BA, PM, UI/UX). |
| `3184af0` | `2026-12-14` | `PhanPhamTuanAnh` | `Add files via upload` | `+1.198 / -158` | `+1.198 / -158` | Thay đổi lớn trên duy nhất 1 file `client/src/pages/Transfers.jsx`. |
| `0480759` | `2026-11-17` | `Thang20062611` | `Add files via upload` | **`+449 / -449`** | `+449 / -449` | Net `0`; kiểm chứng bằng `git show -w --stat 0480759` trả về **rỗng 100%** (chỉ đổi ký tự xuống dòng CRLF/LF). |

#### (b) Kiểm tra net ÂM lớn & các hành vi xóa hàng loạt
- **Không có thành viên nào có tổng dòng net âm chung cuộc** (cả thô lẫn sau khi lọc artifact).
- Tuy nhiên có **2 nhóm thao tác xóa lớn cần phân biệt bản chất**:
  1. **Dọn rác / chuẩn hóa repo có ích (`PhanPhamTuanAnh`):** Xóa `node_modules/` (`2718925`, `-9.335`), xóa 3 file HTML slide trùng (`7fd3ae2`, `a14e7eb`, `ecba6b6`, tổng `-1.620`), xóa `docs/16-sprint4-report.md` (`3bb6330`, `-220`), xóa `server/data/ktx.db*`, `client/dist/`, `auth.js`, `middleware.js` thừa ngày `19/12` → đây là refactor/dọn repo tốt, không phải phá hoại.
  2. **5 cặp Delete + Create trùng khớp 100% từng byte (`trongdangbn-1212`, ngày `2026-11-29`):** Xóa rồi tạo lại nguyên xi 5 file qua Web UI gồm `server/src/routes/beds.js` (`218b843`/`9f5c4d2`, `±103`), `buildings.js` (`3a3c787`/`2c2ce51`, `±123`), `rooms.js` (`eff3a4d`/`7288bd7`, `±229`), `client/src/pages/Rooms.jsx` (`04d01b6`/`f85173d`, `±598`), `Buildings.jsx` (`5406ded`/`ac2dde1`, `±280`). Hành vi này tạo ra **10 commit** và **`+1.333 / -1.333` dòng** với **0 byte thay đổi thực tế** (nhiều khả năng do chưa quen cách cập nhật file trên GitHub Web UI nên xóa cũ tạo mới).

#### (c) Chênh lệch commit, commit rỗng, merge rỗng & khả năng "commit hộ" (*Cạm bẫy #4*)
- **Chênh lệch commit rất lớn:** `PhanPhamTuanAnh` (53 cmt `main` / 54 cmt `origin/*`) gấp **10,6 lần** `Thang20062611` (5 cmt) và **7,6 lần** `hung-0` (7 cmt), trong khi khai báo Checklist v2 ghi `PhanPhamTuanAnh` phụ trách `0 endpoint, 0 UI`. Dữ liệu Git cho thấy dấu hiệu rất rõ của việc **gom code/tài liệu của nhiều thành viên rồi upload hộ** (`2342a26`, `eb19271`).
- **32 commit rỗng** (0 file thay đổi, chiếm `20,9%` trên `main` và `20,3%` trên `origin/*`): tập trung ở `Cuongminh-dev` (**12/22**), `lequoc1420` (**8/19**), `trongsupham318` (**5/13**), `trongdangbn-1212` (**4/24**), `PhanPhamTuanAnh` (**3/53**). Ví dụ: `d027863`, `50f3938`, `0b445e7`.
- **19/35 merge commit không thay đổi nội dung** khi đo bằng `git diff <merge>^1 <merge> --stat` (trong sheet `Commits & PRs` Checklist v2, nhóm tự ghi nhận 16 PR *"nội dung không đổi"*).
- **~98% commit trên `main` (`150/153`) đẩy qua GitHub Web UI** (`committer = noreply@github.com`); chỉ có `Hung-dollar` (3/10 trên `main`, 6/13 trên `origin/*`) và `trantuan321` (`52d8274`) sử dụng Git CLI.

---

### 5. Năm câu hỏi cần đặt cho Nhóm 10 để làm rõ

1. **Về upload gộp / commit hộ:** Trong các gói lớn như `2342a26` (`+7.527` dòng, 45 file source) và `eb19271` (`+2.105` dòng, 10 file `docs/01..10`) do `PhanPhamTuanAnh` đẩy lên, thực tế phần nào do từng thành viên (`Trọng`, `Thắng`, `Hà Văn Hùng`, `Quốc`...) soạn ở máy cá nhân rồi gửi cho Tuấn Anh upload gộp?
2. **Về quy trình GitHub Web UI & commit/PR rỗng:** Vì sao ngày `14/12/2026` phát sinh tới `58` commit non-merge + `34` merge PR (trong đó có `32` commit rỗng và `19/35` merge không đổi nội dung), cũng như 5 cặp Delete+Create trùng byte ngày `29/11` của `trongdangbn-1212`? Nhóm trao đổi và hợp nhất code hàng tuần bằng kênh nào trước khi đẩy lên GitHub?
3. **Về nhánh chưa merge (`origin/feat/pm-dashboard-reports-docs` & `origin/vinhquocpu2-patch-2`):** 4 commit của `Hung-dollar`/`trantuan321` (`8409a6f`, `3138cc0`, `e9dcaa7`, `52d8274`) và 1 commit của `lequoc1420` (`de6def6`) chưa được merge vào `main` — nội dung của chúng đã được đưa vào `main` theo đường khác chưa, hay có phần nào bị sót?
4. **Về phân công thực tế của các thành viên ít dấu vết trên Git:** `Hà Văn Hùng` (BA, 7 commit trong 2 ngày nhưng có 5 file code ở `PR #3`) và `Ngô Đức Thắng` (UI/UX, 5 commit trong 3 ngày, trong đó `0480759` chỉ đổi CRLF/LF) có thể trình bày trực tiếp phần wireframe, đặc tả hoặc giao diện nào do chính mình thực hiện không?
5. **Về kiểm thử (`server/test/`):** Checklist v2 ghi `Phạm Mạnh Hùng` phụ trách `18 test` còn `Trần Xuân Trọng` phụ trách `13 ca`, nhưng trên Git toàn bộ commit cập nhật `server/test/` thuộc về `Trần Xuân Trọng` (`1.091` dòng) và `PhanPhamTuanAnh` (`371` dòng). Hai bạn phân chia việc thiết kế test case và viết mã kiểm thử tự động như thế nào?

---

## Bước B4 — Soi chất lượng commit message (Prompt 4)

### Lệnh thu thập dữ liệu
```bash
git log --remotes=origin --no-merges --format='%an | %s' > commit_msg.txt
```

### 1. Tiêu chí chấm & tỷ lệ toàn nhóm
- **Rõ ràng:** Nêu rõ loại thay đổi, đối tượng và mục đích (dạng Conventional Commits hoặc câu mô tả hành động cụ thể, ví dụ `feat(reports): ...`, `Update README with demo account details`).
- **Tạm được:** Chỉ ghi tên file/thư mục bị tác động theo mẫu mặc định của GitHub Web UI (`Create X`, `Update X`, `Delete X`, `Change in routes/...`, `Initial commit`), chưa nêu lý do hoặc nội dung sửa đổi bên trong.
- **Mơ hồ:** Không cho biết thay đổi file nào hay làm gì — điển hình là chuỗi mặc định `"Add files via upload"` (hoặc chuỗi `< 4` ký tự, `"fix"`, `"update"`).

| Mức chất lượng | Số lượng trên `origin/*` (`158` cmt) | Tỷ lệ (`origin/*`) | Số lượng trên `main` (`153` cmt) | Tỷ lệ (`main`) | Ví dụ tiêu biểu (Hash · Tác giả · Message) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Rõ ràng** | **23** | **14,6%** | **20** | **13,1%** | `255d56d` (`Hung-dollar`): `feat(reports): thêm dữ liệu Excel test và cập nhật báo cáo`<br>`4a761ca` (`Hung-dollar`): `feat: Enhance styles for responsiveness and layout`<br>`8ef5aa7` (`PhanPhamTuanAnh`): `Add .dockerignore to exclude unnecessary files`<br>`9b66bd6` (`hung-0`): `Add business rules for room transfer in KTX` |
| **Tạm được** | **45** | **28,5%** | **44** | **28,8%** | `3d42bab` (`trongdangbn-1212`): `Change in routes/beds`<br>`5f1876b` (`trongsupham318`): `Update integration.test.js`<br>`2718925` (`PhanPhamTuanAnh`): `Delete node_modules directory`<br>`7f561bb` (`trongsupham318`): `Đăng ký ở và xếp chỗ` |
| **Mơ hồ** | **90** | **57,0%** | **89** | **58,2%** | `2342a26` (`PhanPhamTuanAnh`): `Add files via upload` *(45 file, +7.527 dòng)*<br>`db4eb52` (`lequoc1420`): `Add files via upload` *(2 file, +1.125 dòng)*<br>`d027863` (`Cuongminh-dev`): `Add files via upload` *(commit rỗng)*<br>`0480759` (`Thang20062611`): `Add files via upload` *(đổi CRLF/LF)* |

### 2. Phân bố chất lượng commit message theo từng thành viên (`origin/*` / `main`)

| Thành viên (A–Z) | Rõ ràng | Tạm được | Mơ hồ (`Add files via upload`) | Ghi chú |
| :--- | :---: | :---: | :---: | :--- |
| **Đặng Minh Cường** | 0 / 0 | 1 / 1 | 21 / 21 | 95,5% dùng mặc định Web UI |
| **Hà Văn Hùng** | 1 / 1 | 0 / 0 | 6 / 6 | 1 message rõ (`9b66bd6`) |
| **Lê Vĩnh Quốc** | 0 / 0 | 0 / 0 | 20 / 19 | 100% là `Add files via upload` |
| **Ngô Đức Thắng** | 0 / 0 | 1 / 1 | 4 / 4 | 80% là `Add files via upload` |
| **Nguyễn Trọng Đăng** | 1 / 1 | 16 / 16 | 7 / 7 | 16 message dạng `Create/Delete/Change in ...` |
| **Phạm Mạnh Hùng** | **10 / 7** | 0 / 0 | 3 / 3 | Tỷ lệ message rõ ràng cao nhất nhóm (áp dụng Conventional Commits) |
| **Phan Phạm Tuấn Anh** | **11 / 11** | 23 / 22 | 20 / 20 | Viết rõ ở đợt dọn repo 15–19/12; giai đoạn đầu chủ yếu `Add files via upload` |
| **Trần Xuân Trọng** | 0 / 0 | 4 / 4 | 9 / 9 | 69,2% là `Add files via upload` |

### 3. Gợi ý quy ước commit message ngắn gọn cho nhóm sinh viên
Áp dụng **Conventional Commits rút gọn** kèm ràng buộc sử dụng Git CLI (hạn chế upload qua Web UI):
- **Cú pháp:** `<loại>(<module>): <mô tả ngắn gọn việc đã làm>` (dưới 72 ký tự, nêu *tại sao / làm gì*, không dùng `"Add files via upload"` hay `"update"`).
- **6 loại cơ bản:** `feat` (tính năng mới), `fix` (sửa lỗi), `docs` (tài liệu), `test` (kiểm thử), `refactor` (tái cấu trúc), `chore` (cấu hình/dọn repo).
- **Ví dụ áp dụng cho QLKTX:**
  - `feat(contracts): kiem tra gioi tinh toa nha khi duyet don va doi phong`
  - `fix(invoices): chan sua hoa don da thanh toan va tien phong am`
  - `test(users): bo sung test thu hoi JWT sau khi admin reset mat khau`

---

## Phần C — Kiểm chứng thực tế & Phản biện kết quả phân tích (Prompt 5)

### 1. Kiểm chứng trực tiếp trên commit/file gốc (đối chiếu chống sai/bịa số)
Reviewer đã trực tiếp chạy `git show` và `git diff` trên kho mã nguồn `ktx-management` cho 4 nhận xét trọng yếu:
1. **Kiểm chứng `2342a26` (`PhanPhamTuanAnh`, `2026-11-15`):** `git show --stat --oneline 2342a26` xác nhận đúng 45 file, `+7.527` dòng, bao gồm cả `client/dist/assets/*`, `client/src/*` và `server/src/*` → khớp 100% nhận xét "upload gộp gói Sprint 1".
2. **Kiểm chứng 5 cặp Delete+Create của `trongdangbn-1212` (`2026-11-29`):** Chạy `git diff <delete>~1 <create> -- <file>` cho cả 5 tệp (`218b843~1..9f5c4d2` `beds.js`, `3a3c787~1..2c2ce51` `buildings.js`, `eff3a4d~1..7288bd7` `rooms.js`, `04d01b6~1..f85173d` `Rooms.jsx`, `5406ded~1..ac2dde1` `Buildings.jsx`) → **cả 5 lệnh đều trả về rỗng 100%** (trùng từng byte).
3. **Kiểm chứng `0480759` (`Thang20062611`, `+449/-449`):** Chạy `git show -w --stat 0480759` trả về chuỗi rỗng `""` → xác nhận 100% là thay đổi ký tự xuống dòng (CRLF/LF), không phải viết lại 449 dòng code.
4. **Kiểm chứng commit rỗng (`d027863`, `50f3938`, `0b445e7`) và 19/35 merge rỗng:** Chạy `git show --stat` cho thấy 0 file thay đổi; lặp `git diff <merge>^1 <merge> --stat` qua toàn bộ 35 merge commit trên `1b08d17` xác nhận đúng **19/35** merge rỗng.

### 2. Ba kết luận mà dữ liệu Git KHÔNG ĐỦ để khẳng định chắc chắn

| # | Kết luận Git KHÔNG đủ căn cứ khẳng định | Vì sao dữ liệu Git bị giới hạn | Thông tin cần bổ sung để kiểm chứng |
| :-: | :--- | :--- | :--- |
| **1** | **Ai thực sự viết từng phần mã nguồn và tài liệu trong các gói upload gộp (`2342a26`, `eb19271`)** | 98% commit trên `main` đẩy qua Web UI, không có `Co-authored-by`. Git chỉ ghi người bấm nút **Commit/Upload**, không ghi tác giả thật đã code ở máy cá nhân. | Phỏng vấn vấn đáp trực tiếp từng thành viên trên chính module được phân công (`WBS`), xem lịch sử trao đổi nhóm (Zalo/Discord/Drive) hoặc kiểm tra file gốc trên máy cá nhân. |
| **2** | **Đóng góp thực tế của các vai trò phi-code / bán-code (BA, UI/UX, PM, kiểm thử thủ công, thuyết trình)** | Git không ghi nhận phỏng vấn khách hàng, vẽ wireframe/Figma, xây dựng slide PPTX ngoài repo, quản lý Sprint, họp nhóm, review code bằng miệng hay chạy 41 mục checklist UI thủ công. | Nhật ký họp Sprint (Sprint Review/Retrospective), lịch sử chỉnh sửa Google Docs/Excel/Canva/Figma, bảng theo dõi task (Trello/Jira/Sheet) và đánh giá chéo nội bộ nhóm. |
| **3** | **Nguyên nhân thật sự của hiện tượng dồn commit ngày `14/12` và 32 commit rỗng** | Git chỉ thấy dấu thời gian đẩy lên remote; không phân biệt được giữa *"nhóm nước đến chân mới làm trong 1 tuần cuối"* với *"nhóm làm đều ở máy local/nhánh cá nhân nhưng chỉ gom upload lên GitHub cuối Sprint"*. | Xem metadata ngày tạo/sửa file cục bộ, lịch sử bản nháp tài liệu, nhật ký họp hàng tuần và báo cáo tiến độ từng Sprint gửi giảng viên. |

### 3. Nếu chỉ nhìn số dòng code (LOC) để chấm điểm, ai có nguy cơ bị đánh giá oan nhất?
1. **Hà Văn Hùng (BA — `+906` dòng net, 7 commit trong 2 ngày):** Có nguy cơ bị đánh giá thấp nhất nếu chấm bằng LOC vì vai trò phân tích nghiệp vụ (phỏng vấn khách hàng, Product Vision, Product Backlog, Scope, Traceability) tạo ra ít dòng code và nhiều tài liệu ban đầu (`docs/01, 02, 03`) còn nằm trong gói `eb19271` do `PhanPhamTuanAnh` upload hộ.
2. **Ngô Đức Thắng (UI/UX — `+993` dòng net, 5 commit):** Có số commit ít nhất nhóm (5 commit), trong đó commit lớn `+449/-449` (`0480759`) lại là đổi CRLF/LF; nhưng công việc thiết kế giao diện, wireframe, kiểm tra nhất quán 41 mục UI vốn khó phản ánh qua LOC, và phần `client/src/` ban đầu cũng nằm trong gói `2342a26` của trưởng nhóm kiến trúc.
3. **Trần Xuân Trọng (Backend & Test — `+1.257` dòng net, 8 commit có nội dung thật):** Viết bộ test tích hợp chất lượng cao (`server/test/`, `1.091` dòng — ít dòng hơn nhiều so với UI hay lockfile) và được phân công `12 endpoint`, nhưng mã nguồn ban đầu các route đã bị tính vào LOC của `PhanPhamTuanAnh`.
- *Chiều ngược lại:* Nếu chấm máy móc theo LOC thô, `PhanPhamTuanAnh` (`+42.652` dòng trên `origin/*`) và `Phạm Mạnh Hùng` (`+7.488` dòng) sẽ bị thổi phồng giả bởi `node_modules/`, `package-lock.json`, `client/dist/` và nhánh chưa merge; còn `Nguyễn Trọng Đăng` bị đội giả `+1.333 / -1.333` dòng do 5 cặp Delete+Create trùng byte.

---

## Kết luận tổng hợp `DR09`
1. **Đối chiếu định lượng:** Tổng số commit trên nhánh giao nộp `main` (`1b08d17`) khớp **100%** với Checklist v2 (**153 non-merge + 35 merge = 188 commit**, đủ 8/8 thành viên sau khi gộp danh tính `lequoc1420` + `vinhquocpu2` → `Lê Vĩnh Quốc`, và `trantuan321` + `PhanPhamTuanAnh` → `Phan Phạm Tuấn Anh` trên toàn bộ `origin/*`).
2. **Đánh giá quy trình Git & độ tin cậy số liệu:** Chất lượng dấu vết Git còn thấp do **98,0% commit trên `main`** (`95,6%` trên `origin/*`) đẩy qua GitHub Web UI, dẫn đến **58,2% commit message mơ hồ** (`Add files via upload`), **32 commit rỗng** (`20,9%`), **19/35 merge rỗng**, **5 cặp Delete+Create trùng 100% byte**, **1 commit đổi CRLF/LF (`±449` dòng)**, và **58,8% commit non-merge dồn vào tuần cuối `W51`** (riêng ngày `14/12` có `92` commit gồm cả merge).
3. **Khuyến nghị sử dụng kết quả:** Số liệu Git ở đây đóng vai trò **cơ sở đặt 5 câu hỏi xác minh khi vấn đáp với Nhóm 10**, không dùng để chấm điểm hay xếp hạng cá nhân dựa trên LOC hoặc số commit đơn lẻ.
