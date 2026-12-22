# Review Record — IT3180 (Lớp `172880`)

- **Người review:** Lê Phước Minh Quân (`202416324`, Nhóm 6) · GitHub: [minhquan1608](https://github.com/minhquan1608) · **Thời điểm:** `23/12/2026`
- **User Reviewer (`UR01`–`UR06`):** Nhóm 17, **ASHES** (`BooZDev/mini-apartment-management`) · **Developer Reviewer (`DR01`–`DR11`):** Nhóm 10, **QLKTX** (`trantuan321/ktx-management`)
- **Khai báo sử dụng AI:** Công cụ AI (Antigravity) được sử dụng hỗ trợ đọc mã nguồn, đề xuất ca kiểm thử, phân tích nguyên nhân lỗi, hỗ trợ viết bản vá và tổng hợp hồ sơ theo Mục II.5 của `HƯỚNG DẪN REVIEW BÀI TẬP LỚN.docx`; sinh viên tự kiểm chứng trực tiếp và chịu trách nhiệm hoàn toàn khi kiểm tra vấn đáp.

**Mở nhanh:** [Phiên bản đã review](#phiên-bản-đã-review) · [Bảng UR](#a-user-review--nhóm-17-ashes) · [3 lỗi UR](#3-lỗi-ur-đã-xác-minh) · [5 test case UR](nhom-17-ur/UR04_test_cases_bo_sung.md) · [Bảng DR](#b-developer-review--nhóm-10-qlktx) · [3 lỗi L3 đã sửa](#3-lỗi-dr-mức-l3-đều-đã-sửa-ở-dr11) · [Before/After](nhom-10-dr/before-after.md)

## Phiên bản đã review

| Sản phẩm | Commit chính (bản giao nộp) | Bản cũ đã xem trước đó |
| :--- | :--- | :--- |
| Nhóm 17 `mini-apartment-management` | [`cb83bb1`](https://github.com/BooZDev/mini-apartment-management/commit/cb83bb10d6a2d2202a4ecc10810cb9379097e27c) (`21/12/2026 21:38`, PR #74) | `c7d3d3c` (`14/12/2026` — từng phát hiện lỗi khởi chạy `[id]`/`[roomId]`, nay đã xác nhận nhóm sửa ở `BUG-16`) |
| Nhóm 10 `ktx-management` | [`1b08d17`](https://github.com/trantuan321/ktx-management/commit/1b08d1700707767e35848165f3f2ba056267690c) (`19/12/2026 23:14`, bản giao nộp) | `1b601e4` (`19/12/2026` — trước đợt dọn `ktx.db*`, `client/dist/`, `auth.js`) |
| Nhánh sửa lỗi `DR11` (Fork) | [`a902af9`](https://github.com/minhquan1608/ktx-management/commit/a902af9d9b45e7909b57833102ade84e6801e814) (nhánh [`fix/dr11-gender-invoice-token`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token)) | Commit chỉ có test Before FAIL: [`bdce0d7`](https://github.com/minhquan1608/ktx-management/commit/bdce0d7de2aee62933bc582e0c8974fa9e99b070) |

---

## A. User Review – Nhóm 17 (ASHES)

Chạy kiểm thử độc lập trên Windows 11, Node.js `v22.23.5`, PGlite (`pnpm db:test`, cổng `54329`), NestJS (`localhost:3001`), Next.js (`localhost:3000`) và đối chiếu trực tiếp mã nguồn/tài liệu tại `cb83bb10d6a2d2202a4ecc10810cb9379097e27c`.

| Task | Đối tượng đã review | Phát hiện | Minh chứng | Nội dung ghi nhận |
| :--- | :--- | :--- | :--- | :--- |
| **UR01** | `BusinessProblem.md`, `UserStories.md`, `US-16`, `US-25`, `US-31` (3 nhóm nghiệp vụ cốt lõi) | `UR-F01`, `UR-F02`, `UR-F03` | [UserStories.md](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/docs/01-requirement-context/UserStories.md) · [US-16](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/us/detailed/us-16.md#L33-L45) · [US-25](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/us/detailed/us-25.md#L28-L39) · [US-31](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/us/detailed/us-31.md#L40-L60) · [Chi tiết](nhom-17-ur/UR01_UR02_yeu_cau_va_nghiem_thu.md) | 3 US khớp Product Vision, nhưng thiếu tiêu chí biên/ngoại lệ trong AC: `AC-16-05` bỏ sót trạng thái `MAINTENANCE`, `AC-25-01` thiếu khoảng tháng mặc định, `US-31` thiếu ngoại lệ mất mạng. |
| **UR02** | Nghiệm thu trực tiếp `US-16`, `US-25`, `US-31` vs Checklist v2 (`34/34 story = 100%`) | `UR-F01`, `UR-F02`, `UR-F03` | [Đối chiếu AC](nhom-17-ur/UR01_UR02_yeu_cau_va_nghiem_thu.md) · [Ảnh UR-F01](nhom-17-ur/screenshots/54_bug_extra_charges.png) · [Ảnh UR-F02](nhom-17-ur/screenshots/43b_edge_offline_clean.png) · [Ảnh UR-F03](nhom-17-ur/screenshots/35_nv08_profit.png) | Đường chuẩn chạy đúng, nhưng chưa trọn vẹn 100% do sai nhãn phòng bảo trì, treo nút khi mất mạng và báo cáo lợi nhuận mở trống. |
| **UR03** | 20 Wireframes (`M01..M19`) & 3 màn hình: `/contracts/new` (`M05`), `/requests` (`M10`/`M11`), `/me/invoices` (`M17`/`M19`) | Bất tiện UX nhỏ (F5 mất form dài, thiếu `role="dialog"`, sót `(CANCELLED)`) | [Wireframes M01–M19](https://github.com/BooZDev/mini-apartment-management/tree/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/ui-ux) · [Đối chiếu thiết kế](nhom-17-ur/UR03_doi_chieu_thiet_ke.md) | Tách bạch cải tiến hợp lý với bất tiện UX; ghi nhận nhóm chưa có wireframe cho các màn Sprint 3 (`US-16`, `US-25`). |
| **UR04** | Rà soát `tc-01..34.md` (510 TC) + 5 Test Cases độc lập (`TC-UR-01..05`) | 3 Fail (`UR-F01..03`), 1 Pass, 1 góp ý UX | [TC nhóm 17](https://github.com/BooZDev/mini-apartment-management/tree/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/us/testcase) · [5 Test Cases bổ sung](nhom-17-ur/UR04_test_cases_bo_sung.md) | Phủ các tình huống ngoại lệ trạng thái phòng, mất mạng, mặc định báo cáo và biên nhập liệu mà bộ test của nhóm bỏ sót. |
| **UR05** | E2E tài chính 5 vai trò đối chiếu Slide & Video demo | Luồng tài chính khớp 100%; video chưa phủ ngoại lệ | [Slide PDF](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/slides/bao-cao-ashes.pdf) · [Video demo](https://drive.google.com/file/d/1xzKEgoKuUrU40RAnNH7CRP56MUQsjGCz/view?usp=sharing) · [Chi tiết E2E](nhom-17-ur/UR05_e2e_va_demo.md) | Công nợ `P101` giảm khớp tuyệt đối `4.085.000 → 2.085.000 → 2.000.000 ₫` đồng thời ở Kế toán, Chủ nhà và Người thuê. |
| **UR06** | Xác minh 2 lỗi cũ (`BUG-16`, `BUG-09`) + 3 lỗi mới hợp lệ (`UR-F01`–`UR-F03`) | Đạt đủ 3 lỗi mới hợp lệ | [Bug Report N17](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/test/bug-report.md) · [Hồ sơ UR06](nhom-17-ur/UR06_bao_loi_va_phan_hoi.md) | `BUG-16` & `BUG-09` đã sửa xác nhận trên `cb83bb1`. |

### 3 lỗi UR đã xác minh

#### UR-F01 – Sai nhãn trạng thái phòng bảo trì và phòng sắp hiệu lực ở màn hình Khoản phát sinh (`US-16`)
- **Vị trí:** `/billing/extra-charges` — [`extra-charges-client.tsx` L107–115](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/client/components/billing/extra-charges-client.tsx#L107-L115), commit `cb83bb1`.
- **Căn cứ:** [`us-16.md` (`AC-16-05`)](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/us/detailed/us-16.md#L42) quy định chỉ phòng có hợp đồng hiệu lực hoặc sắp hiệu lực mới thuộc diện lập khoản phát sinh. Code chỉ kiểm tra `r.status === "VACANT"` nên đẩy phòng bảo trì (`MAINTENANCE`) vào nhánh `else` gắn nhãn `"Chưa phát hành"`.
- **Tái hiện:** Đăng nhập `quanly01` → `/billing/extra-charges` → kỳ `12/2026` → mở dropdown thấy `Phòng P103 · Chưa phát hành` (thực tế đang bảo trì) và `Phòng P302 · Phòng trống` (thực tế có hợp đồng sắp hiệu lực).
- **Minh chứng:** [ảnh dropdown sai nhãn](nhom-17-ur/screenshots/54_bug_extra_charges.png) · `TC-UR-01` (FAIL).
- **Ảnh hưởng:** Quản lý dễ chọn nhầm phòng đang bảo trì để nhập khoản thu hoặc bỏ sót phòng sắp vào ở.
- **Phản hồi của nhóm:** `[CẦN BỔ SUNG: Đã gửi / phản hồi của Nhóm 17]`.

#### UR-F02 – Mất mạng khi gửi yêu cầu cư dân làm nút bấm treo ở `Đang gửi…` không báo lỗi (`US-31`)
- **Vị trí:** `/me/requests` — [`api.ts`](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/client/lib/api.ts) & [`use-tenant-requests.ts`](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/client/hooks/use-tenant-requests.ts), commit `cb83bb1`.
- **Căn cứ:** [`us-31.md` (`AC-31-01`)](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/report/us/detailed/us-31.md#L42) và nguyên tắc phản hồi trạng thái hệ thống (Nielsen H1 & H9): không cấu hình timeout và giữ `networkMode: 'online'` mặc định khiến mutation treo vô hạn khi mất mạng.
- **Tái hiện:** Đăng nhập `nguoithue_p101` → `/me/requests` → nhập tiêu đề → bật Offline trong DevTools → bấm **Gửi yêu cầu** → đợi >12s nút vẫn kẹt `Đang gửi…` không báo lỗi; bật lại mạng thì âm thầm tự gửi.
- **Minh chứng:** [ảnh treo nút Đang gửi…](nhom-17-ur/screenshots/43b_edge_offline_clean.png) · `TC-UR-02` (FAIL).
- **Ảnh hưởng:** Người thuê ở khu vực sóng yếu không biết yêu cầu đã gửi hay chưa, dễ F5 mất nội dung đã gõ hoặc gửi lặp.
- **Phản hồi của nhóm:** `[CẦN BỔ SUNG: Đã gửi / phản hồi của Nhóm 17]`.

#### UR-F03 – Màn hình Báo cáo Thu, chi và lợi nhuận mở lên trống hoàn toàn, lệch hành vi với Báo cáo doanh thu (`US-25`)
- **Vị trí:** `/reports/profit` — [`profit-report-page-client.tsx` L73–77](https://github.com/BooZDev/mini-apartment-management/blob/cb83bb10d6a2d2202a4ecc10810cb9379097e27c/next_nest/client/components/reports/profit-report-page-client.tsx#L73-L77), commit `cb83bb1`.
- **Căn cứ:** Đối chiếu `US-25` (`/reports/profit`) với `US-23` (`/reports/revenue` tự nạp sẵn 6 tháng gần nhất). Hàm `ProfitReportContent` đọc `searchParams.get("from") ?? ""` nên `hasAppliedRange = false` mỗi lần mở từ menu.
- **Tái hiện:** Đăng nhập `chunha01` → mở *Báo cáo doanh thu* (tự nạp sẵn 6 tháng) → chuyển sang *Thu, chi và lợi nhuận* → trang trống hoàn toàn, buộc chọn lại *Từ tháng*, *Đến tháng* và bấm *Xem báo cáo*.
- **Minh chứng:** [ảnh màn hình trống](nhom-17-ur/screenshots/35_nv08_profit.png) · `TC-UR-03` (FAIL).
- **Ảnh hưởng:** Thiếu nhất quán trong cùng phân hệ Báo cáo, dễ khiến Chủ nhà nhầm tưởng chưa có dữ liệu thu chi và tăng thao tác lặp.
- **Phản hồi của nhóm:** `[CẦN BỔ SUNG: Đã gửi / phản hồi của Nhóm 17]`.

### Lỗi cũ của Nhóm 17 đã xác minh lại (`UR06`)

| Lỗi trong `bug-report.md` | Cách kiểm chứng trên `cb83bb1` | Kết quả |
| :--- | :--- | :--- |
| **BUG-16** (PR #65): Xung đột đường dẫn động `[id]` và `[roomId]` khiến frontend crash khi khởi động | Kiểm tra cây thư mục `next_nest/client/app/rooms/` và `.github/workflows/ci.yml` trên `cb83bb1` | Đã xóa `[id]`, gộp về `[roomId]` và thêm bước khởi động thử trong CI → **Đã sửa** |
| **BUG-09** (PR #33): Tải lại trang Khoản phát sinh rồi xóa bị lỗi do mất kỳ đang chọn | Kiểm tra `extra-charges-client.tsx` (`periods[0]?.id` fallback & `AlertDialog` xác nhận xóa) | Giữ đúng kỳ và có hộp xác nhận trước khi xóa → **Đã sửa** |

---

## B. Developer Review – Nhóm 10 (QLKTX)

| Task | Đối tượng đã review | Phát hiện | Minh chứng | Nội dung ghi nhận |
| :--- | :--- | :--- | :--- | :--- |
| **DR01** | Tiếp nhận `ktx-management` (`1b08d17`), dựng DB SQLite độc lập & chạy `npm test` | Chạy sạch cục bộ (`17/17` Pass); thiếu `"engines"` trong `package.json` | [Commit 1b08d17](https://github.com/trantuan321/ktx-management/tree/1b08d1700707767e35848165f3f2ba056267690c) · [DR01–DR04](nhom-10-dr/DR01_DR04_truy_vet_uml_erd.md) | Tự chạy local thành công không dùng link demo Render của nhóm. |
| **DR02** | Sprint 2 Backlog (`docs/18`) vs `docs/02` & Checklist v2 | `DR-D01`, `DR-D02`, `DR-D03` mâu thuẫn DoD & `0 bug mở`; Video demo chấm `100%` dù chưa có link | [Sprint Backlog](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/docs/18-sprint-backlog.md) · [DR01–DR04](nhom-10-dr/DR01_DR04_truy_vet_uml_erd.md) | 3 nhiệm vụ khai báo `Complete` (`WBS 1.7/2.3`, `2.4`, `1.4`) đều còn lỗi L3. |
| **DR03** | Truy vết xuyên 5 artefact cho 2 US lõi: *Duyệt đơn/HĐ* & *Hóa đơn* | `DR-D01`, `DR-D02` | [Traceability](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/docs/22-traceability.md) · [Bảng truy vết](nhom-10-dr/DR01_DR04_truy_vet_uml_erd.md) | Đứt gãy giữa DB/Quy tắc tính phí với tầng Route & bộ Test. |
| **DR04** | UML (`SD-02`, `SD-05`, `CD-01`) & ERD (`USERS↔STUDENTS`, `BUILDINGS..INVOICES`) vs `schema.sql` | ERD bảng `USERS` thiếu 2 cột `must_change_password`, `token_version` | [ERD L81–94](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/docs/05-erd.md#L81-L94) · [schema.sql L77–90](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/server/src/schema.sql#L77-L90) | Xác nhận `ux_students_bed` đúng, nhưng ERD chưa cập nhật 2 cột Sprint 3.5. |
| **DR05** | So khớp kiến trúc (`docs/06`, `docs/25`) với mã nguồn thực tế | Route viết SQL trực tiếp, lặp query giường ở 3 chỗ; `Transfers.jsx` 1.499 dòng | [Kiến trúc](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/docs/06-kien-truc.md) · [DR05 & DR06](nhom-10-dr/DR05_DR06_kien_truc_design_pattern.md) | Thiếu tầng Repository chung trực tiếp gây sót kiểm tra đồng bộ (`DR-D01`, `DR-D03`). |
| **DR06** | Kiểm chứng 4 Design Patterns: `Singleton`, `Facade`, `Repository`, `Strategy` | `Singleton` & `Facade` đúng; `Repository` nửa vời; `Strategy` (`calculateInvoice`) là truyền tham số | [Design Patterns](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/docs/20-design-patterns.md) · [DR05 & DR06](nhom-10-dr/DR05_DR06_kien_truc_design_pattern.md) | Truy vết trực tiếp luồng thực thi `db.js`, `transferService.js`, `finance.js`. |
| **DR07** | Rà soát & chạy lại 6 Test Cases (`Test 5, 6, 7, 8, 16` + bộ test DR11) vs `docs/21` | 17/17 test gốc Pass nhưng thiếu ca biên/bảo mật; 3/3 test DR11 Fail trên `1b08d17` | [Test Report](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/docs/21-test-report.md) · [Log Before FAIL](nhom-10-dr/logs/01_before_fail.txt) | Chứng minh khoảng trống kiểm thử trong `docs/21-test-report.md`. |
| **DR08** | Code Review 2 PR: **PR #18** (`1d16aba`, `applications.js`) & **PR #5** (`561e546`, `app/config/db`) | Lọt `DR-D01`, fallback `JWT_SECRET`, tự merge không review; 16/35 PR rỗng | [PR #18](https://github.com/trantuan321/ktx-management/pull/18) · [PR #5](https://github.com/trantuan321/ktx-management/pull/5) · [DR07 & DR08](nhom-10-dr/DR07_DR08_test_va_pr_review.md) | Phân tích chi tiết diff và chất lượng quy trình merge PR. |
| **DR09** | Phân tích đóng góp 8 thành viên qua 188 commit (`153` non-merge + `35` merge) vs Checklist v2 | 32 commit rỗng, 5 cặp xóa-tạo file trùng 100%, 95% Web UI, >50% dồn tuần cuối | [Commits](https://github.com/trantuan321/ktx-management/commits/1b08d1700707767e35848165f3f2ba056267690c) · [Bảng đối chiếu DR09](nhom-10-dr/DR09_dong_gop_github.md) | Đối chiếu minh bạch từng thành viên với sheet `Thành viên & Đóng góp`. |
| **DR10** | Tái hiện & tìm Root Cause 3 lỗi kỹ thuật **mức L3**: `DR-D01`, `DR-D02`, `DR-D03` | Xác định chính xác dòng code gốc trên `1b08d17`, tái hiện 3/3 FAIL | [DR10 & DR11](nhom-10-dr/DR10_DR11_loi_va_ket_qua_sua.md) · [Log Before FAIL](nhom-10-dr/logs/01_before_fail.txt) | Đủ 5 mục chuẩn cho từng lỗi. |
| **DR11** | Fork [`minhquan1608/ktx-management`](https://github.com/minhquan1608/ktx-management/tree/fix/dr11-gender-invoice-token), sửa **3/3 lỗi L3** (`bdce0d7` → `a902af9`) + Regression | **3/3 Fail → Pass** (kèm ca đối chứng) & **20/20 Regression Pass** | [Before / After](nhom-10-dr/before-after.md) · [Diff thuần sửa lỗi](https://github.com/minhquan1608/ktx-management/compare/bdce0d7...a902af9) · [Regression PASS](nhom-10-dr/logs/03_regression_full_pass.txt) | Vượt xa điều kiện bắt buộc `>= 1 lỗi L3`; giữ sạch `main` tại `1b08d17`. |

### 3 lỗi DR mức L3 (đều đã sửa ở `DR11`)

#### DR-D01 (`BUG-02`, L3 — đã sửa) – Không kiểm tra giới tính tòa nhà khi duyệt đơn, tạo hợp đồng và chuyển phòng
- **Vị trí:** [`applications.js` L111–141](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/server/src/routes/applications.js#L111-L141), [`contracts.js` L138–150 & L255–266](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/server/src/routes/contracts.js#L138-L150), commit `1b08d17`.
- **Căn cứ & Nguyên nhân gốc:** [`schema.sql` L16, L58](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/server/src/schema.sql#L16) định nghĩa `buildings.gender IN ('male','female','mixed')` và `students.gender`, nhưng cả 3 luồng chỉ `JOIN rooms` mà không `JOIN buildings` để đối chiếu giới tính.
- **Tái hiện & Sửa:** Trước (`bdce0d7`): duyệt nam vào tòa nữ `B` trả `200` ([Fail](nhom-10-dr/logs/01_before_fail.txt)) → Sau (`a902af9`): thêm `assertBuildingGenderCompatible(...)` tại `contracts.js:4-14`, trả `409` ở cả 3 luồng trong khi tòa `mixed` vẫn trả `200` ([Pass](nhom-10-dr/logs/02_after_pass.txt) · [Diff](https://github.com/minhquan1608/ktx-management/compare/bdce0d7...a902af9)).
- **Phản hồi của nhóm:** `[CẦN BỔ SUNG: Đã gửi / phản hồi của Nhóm 10]`.

#### DR-D02 (`BUG-01`, L3 — đã sửa) – Lỗ hổng toàn vẹn dữ liệu và máy trạng thái hóa đơn
- **Vị trí:** [`invoices.js` L28–51 & L244–289](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/server/src/routes/invoices.js#L28-L51), [`finance.js` L24–25](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/server/src/finance.js#L24-L25), commit `1b08d17`.
- **Căn cứ & Nguyên nhân gốc:** `buildInvoiceValues` không validate tiền âm/`end < start` (`finance.js` dùng `Math.max(0, ...)` che lỗi); `PUT /api/invoices/:id` không kiểm tra `current.status === 'paid'`, cho phép đảo `paid → unpaid`.
- **Tái hiện & Sửa:** Trước (`bdce0d7`): tiền phòng `-500000` trả `201` ([Fail](nhom-10-dr/logs/01_before_fail.txt)) → Sau (`a902af9`): chặn tiền âm & `end < start` bằng `400`, khóa `PUT` hóa đơn `paid` bằng `409`, giữ nguyên `end === start` & `PUT` hóa đơn `unpaid` ([Pass](nhom-10-dr/logs/02_after_pass.txt) · [Diff](https://github.com/minhquan1608/ktx-management/compare/bdce0d7...a902af9)).
- **Phản hồi của nhóm:** `[CẦN BỔ SUNG: Đã gửi / phản hồi của Nhóm 10]`.

#### DR-D03 (`SEC-02`, L3 — đã sửa) – Admin đặt lại mật khẩu không thu hồi JWT cũ
- **Vị trí:** [`users.js` L132–143](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/server/src/routes/users.js#L132-L143), đối chiếu [`auth.js` L85](https://github.com/trantuan321/ktx-management/blob/1b08d1700707767e35848165f3f2ba056267690c/server/src/routes/auth.js#L85), commit `1b08d17`.
- **Căn cứ & Nguyên nhân gốc:** `POST /:id/reset-password` chỉ chạy `UPDATE users SET password_hash = ? WHERE id = ?`, bỏ sót `token_version = token_version + 1` nên `middleware.js` vẫn chấp nhận JWT cũ.
- **Tái hiện & Sửa:** Trước (`bdce0d7`): JWT cũ sau reset gọi `/api/auth/me` vẫn trả `200` ([Fail](nhom-10-dr/logs/01_before_fail.txt)) → Sau (`a902af9`): bổ sung `token_version = token_version + 1`, từ chối `401` token cũ của `sv01` trong khi `sv02` vẫn `200` ([Pass](nhom-10-dr/logs/02_after_pass.txt) · [Diff](https://github.com/minhquan1608/ktx-management/compare/bdce0d7...a902af9)).
- **Phản hồi của nhóm:** `[CẦN BỔ SUNG: Đã gửi / phản hồi của Nhóm 10]`.
