# BÁO CÁO R003-AG — NGHIỆM THU TRÌNH DUYỆT M1→M3 + M0, VÁ DEBT-162 & BIÊN NHẬN PHÁT HÀNH GÓI #296 + #300

> **Số hiệu báo cáo:** `R003` · **Công cụ:** `AG` (Antigravity) · **Ngày:** 24/12/2026
> **Mục Sổ Yêu Cầu Owner:** `#301` (tiếp nối `#296` · `#300` · `#201`)
> **Phiên bản mã ứng viên:** `V1.00.371` *(không bump phiên bản; chỉ thử trên môi trường thử cục bộ; CHƯA đẩy kho mã riêng; CHƯA triển khai VPS)*
> **Kế hoạch điều phối (`PLAN_OF_RECORD`):** `PL-ERP-SINGLE-TRACK-RECOVERY-20260825` (KHÔNG mở M4, KHÔNG kéo nhánh Tính Giá)
> **Phạm vi công khai:** Bản đã lọc sạch bí mật, thông tin cá nhân và thông tin hạ tầng nhạy cảm theo `GOV-PUBLIC-SAFE-001` §J1.

---

## 1. TÓM TẮT BIÊN NHẬN PHÁT HÀNH GÓI `#296 + #300` (+ VÁ `DEBT-162`)

| Hạng mục biên nhận | Giá trị đã xác minh (24/12/2026) | Lớp bằng chứng |
|---|---|---|
| **Gói ứng viên gộp (không tách)** | Gói khép chuỗi Bán Hàng M3 `#296` + bản vá RBAC phạm vi × hành động & chống tự duyệt `#300` + vá gọn `DEBT-162` trên bảng thứ 3 M0 (`src/app/m0/security/security-client.tsx`) | `CODE_PROVEN` |
| **Bản dựng cục bộ đã thử** | `npm run build` (`Next.js 16.1.6 Turbopack`, `V1.00.371`, `30/30` static pages + toàn bộ dynamic routes), `tsc --noEmit` 0 lỗi | `CODE_PROVEN` |
| **Môi trường thử nghiệm** | Ứng dụng production dựng trên máy phát triển cục bộ + CSDL thử nghiệm nội bộ MariaDB `10.11.10` (`101` bảng) — **0 đụng máy vận hành, 0 dùng dữ liệu vận hành thật** | `UI_PROVEN` + `DB_PROVEN` |
| **Nghiệm thu trình duyệt thật (`#301`)** | **30/30 PASS** (8 phiên Chromium thật tuần tự: desktop `1440×900` + mobile `390×844` + in Đơn Hàng thật + đa vai trò + chống tự duyệt + cách ly người chỉ xem đơn + kiểm riêng 3/3 ma trận M0 + đối chứng 26/26 bảng 0 tồn dư) | `UI_PROVEN` + `DB_PROVEN` |
| **Hồi quy xác nhận 2 bước M0 (`test:xac-nhan-hai-buoc`)** | **22/22 PASS** (mốc nền nguyên vẹn 100%) | `UI_PROVEN` + `DB_PROVEN` |
| **Hồi quy phân quyền M1→M3 (`test:m1-m3-quyen-pham-vi`)** | **45/45 PASS** (16 unit + 21 CSDL hoàn tác có kiểm ngược + 8 cổng tĩnh) | `CODE_PROVEN` + `DB_PROVEN` |
| **Di trú lược đồ (DDL) cần khi phát hành** | **0 DDL** (đã đối chiếu đủ 12 bảng cốt lõi trên máy vận hành ở `R002-AG`: MariaDB `10.11.10`, `101` bảng, đủ mọi cột cần cho `#296 + #300 + DEBT-162`) | `DB_PROVEN` |
| **Mốc vận hành hiện hành & đường quay lui (Rollback)** | Máy vận hành đang chạy **`V1.00.370`** (đối chiếu chỉ đọc ở `R002-AG`). Do **0 DDL**, đường quay lui an toàn 1 bước: giữ bản sao lưu gói chạy hiện hữu + CSDL trước khi kích hoạt → nếu phát sinh sự cố sau triển khai, khôi phục gói chạy của `V1.00.370`, khởi động lại dịch vụ ứng dụng, kiểm HTTP `200` trên tuyến đăng nhập và xác nhận phiên bản trở về `V1.00.370` (không cần chạy SQL rollback) | `RUNTIME_PROVEN` (mốc hiện tại) + `FILE_PROVEN` (kế hoạch quay lui) |
| **Hành động CHƯA được cấp quyền trong `#301`** | (1) Đẩy kho mã riêng; (2) đổi quyền/dữ liệu trên máy vận hành; (3) triển khai lên máy vận hành (cần lệnh duyệt riêng của Owner theo `§G7.16`); (4) xử lý `DEBT-185` qua kênh nội bộ | Chặn theo phạm vi `#301` |

---

## 2. KẾT QUẢ CHI TIẾT TỪNG CA NGHIỆM THU TRÌNH DUYỆT THẬT (`30/30 PASS`)

Toàn bộ dữ liệu thử dùng fixture tạm sinh riêng trong phiên, chạy trên trình duyệt Chrome thật (Playwright Chromium) đối với bản dựng production cục bộ `V1.00.371`.

### 2.1. Đối soát chứng từ báo giá cũ trong CSDL (chống tự duyệt)
| Mã ca | Nội dung kiểm | Kết quả thật | Lớp bằng chứng |
|---|---|---|---|
| **`H0`** | Quét toàn bộ bảng `bao_gia` hiện hữu nối `user_account` kiểm cột `nguoi_tao` | **PASS** — **14/14** báo giá cũ đều có `nguoi_tao > 0` khớp đúng một `user_account.id` hợp lệ (**0** bản ghi NULL, **0** mồ côi). Hàm `isBaoGiaSelfApproval({ nguoiTao, actorUserId })` nhận diện đúng người lập trên cả chứng từ cũ lẫn chứng từ mới. | `DB_PROVEN` |

### 2.2. Case A — Luồng nghiệp vụ thật M1→M3 trên Desktop (`1440×900`) và Mobile (`390×844`)
| Mã ca | Kịch bản thao tác trình duyệt | Kết quả thật |
|---|---|---|
| **`A1a`** | Sales (`SALES`) đăng nhập, mở `/m1/khach-hang` trên desktop `1440×900` | **PASS** — Chỉ thấy khách được giao `khA`, không lọt khách `khB` của Sale khác |
| **`A1b`** | Kiểm giao diện `/m1/khach-hang` ở màn điện thoại `390×844` | **PASS** — Không tràn ngang trang (`scrollWidth=390 / innerWidth=390`) |
| **`A2a`** | Sales mở `/m3/bao-gia`, tạo báo giá chọn `khA`, thêm sản phẩm sẵn + dùng **Tạo Nhanh Sản Phẩm** gắn `khA` | **PASS** — Chọn khách, sản phẩm sẵn và tạo nhanh sản phẩm thành công ngay trong form báo giá |
| **`A2b`** | Sales thêm phương án giá cho cả 2 dòng và lưu báo giá thật | **PASS** — Lưu báo giá thật vào CSDL với đúng `nguoi_tao = user_account.id` của Sales |
| **`A2c`** | Sales bấm **Gửi** rồi **Chấp Nhận** báo giá trên trình duyệt | **PASS** — `draft → sent → accepted` trong CSDL; giao diện hiển thị đúng cảnh báo vàng `DEBT-173` khi dịch vụ thông báo/email chưa nối |
| **`A2d`** | Kiểm giao diện `/m3/bao-gia` ở màn điện thoại `390×844` | **PASS** — Không tràn ngang trang (`scrollWidth=390 / innerWidth=390`) |
| **`A3`** | Người có quyền khác (`CEO`, khác `user_account.id`) mở báo giá và bấm **Duyệt** | **PASS** — CSDL chuyển thành công sang `approved_for_order` |
| **`A4a`** | Sales tạo Đơn Hàng từ báo giá đã duyệt (nhập ngày giao dự kiến + ghi chú), mở `/m3/don-hang` và bấm **Xác nhận** | **PASS** — Tạo đơn thật và chuyển trạng thái CSDL sang `confirmed` |
| **`A4b`** | Sales bấm nút **In Đơn Hàng** trên đơn đã xác nhận, kiểm cửa sổ bản in thật | **PASS** — Bản in render đúng tiêu đề `ĐƠN HÀNG`, mã đơn, tên khách, 2 dòng sản phẩm, tổng tiền và tiền bằng chữ, không dấu `BẢN NHÁP`, **0** giá vốn |
| **`A4c`** | Kiểm giao diện `/m3/don-hang` ở màn điện thoại `390×844` | **PASS** — Không tràn ngang trang (`scrollWidth=390 / innerWidth=390`) |

### 2.3. Case B1 — Tài khoản đa vai trò trên trình duyệt (`SALES+KE_TOAN` và `SALES+TP_THIET_KE`)
| Mã ca | Kịch bản kiểm | Kết quả thật |
|---|---|---|
| **`B1a`** | `SALES + KE_TOAN` mở `/m1/khach-hang` tìm khách `khB` của Sale B | **PASS** — Xem rộng toàn danh sách, thấy `khB` |
| **`B1b`** | `SALES + KE_TOAN` mở trực tiếp màn sửa `/m1/khach-hang/wizard` cho khách của Sale B | **PASS** — Bị chặn cứng trên màn hình: *«Không có quyền truy cập»* |
| **`B1c`** | `SALES + KE_TOAN` mở màn sửa `/m1/khach-hang/wizard` cho khách do chính mình phụ trách | **PASS** — Nạp biểu mẫu sửa hợp lệ đúng dữ liệu |
| **`B1d`** | `SALES + TP_THIET_KE` mở `/m3/bao-gia` tìm báo giá của Sale B | **PASS** — Xem rộng thấy và mở được chi tiết báo giá của Sale B |
| **`B1e`** | `SALES + TP_THIET_KE` bấm **Gửi** trên báo giá của Sale B | **PASS** — Bị máy chủ chặn, UI hiện toast `PERMISSION_DENIED`, CSDL giữ nguyên `draft` |
| **`B1f`** | `SALES + TP_THIET_KE` mở đơn nháp của Sale B, sửa ghi chú và bấm **Lưu thay đổi** | **PASS** — Bị chặn, UI hiện toast từ chối sửa đơn của khách hàng khác, CSDL `ghi_chu` giữ nguyên (0 thay đổi) |
| **`B1g`** | `SALES + TP_THIET_KE` sửa đơn nháp của chính khách mình phụ trách | **PASS** — Lưu thành công vào CSDL |

### 2.4. Case B2 — Chống tự duyệt báo giá trên trình duyệt (`SALES + CEO` vs `CEO` khác)
| Mã ca | Kịch bản kiểm | Kết quả thật |
|---|---|---|
| **`B2a`** | Tài khoản `SALES + CEO` (có `can_approve_bao_gia` + `tt:bg:approved_for_order`) tự lập báo giá, gửi, chấp nhận rồi bấm **Duyệt** | **PASS** — Bị chặn cứng trên UI (toast `SELF_APPROVAL_DENIED: Người lập báo giá không được tự duyệt báo giá do chính mình lập.`) và CSDL giữ nguyên `accepted` |
| **`B2b`** | Tài khoản `CEO` khác (khác `user_account.id`) mở chính báo giá đó và bấm **Duyệt** | **PASS** — Duyệt thành công, CSDL chuyển sang `approved_for_order` |

### 2.5. Case B3 — Cách ly người chỉ xem đơn với giá vốn & báo giá nguồn (UI + Bản in)
*(Đơn hàng thử có giá vốn khác 0 trong `don_hang_item.gia_von` và dòng `"Tạo từ báo giá ..."` trong `don_hang.ghi_chu`; tài khoản chỉ xem đơn chỉ có `MENU_M3_DON_HANG:view=1` + `can_view_all_customers=1`, KHÔNG có `MENU_M3_BAO_GIA`, KHÔNG có `can_view_cost_price`.)*

| Mã ca | Kịch bản kiểm | Kết quả thật |
|---|---|---|
| **`B3a`** | Tài khoản chỉ xem đơn mở `/m3/bao-gia` | **PASS** — Bị điều hướng ngay sang `/403` |
| **`B3b`** | Tài khoản chỉ xem đơn mở `/m3/don-hang` và xem chi tiết đơn | **PASS** — Quét cả nội dung hiển thị lẫn toàn bộ HTML phản hồi: **0** giá vốn và **0** mã/dòng báo giá nguồn |
| **`B3c`** | Tài khoản chỉ xem đơn bấm **In Đơn Hàng** | **PASS** — Bản in render đúng mã đơn nhưng trường `Báo giá:` hiển thị `—`, ghi chú đã gọt sạch dòng nguồn, **0** giá vốn và **0** thông tin báo giá nguồn trong HTML bản in |

---

## 3. KIỂM RIÊNG M0 & XỬ LÝ `DEBT-162` (KHÔNG GỘP THÀNH «M0 ĐẠT TOÀN PHẦN»)

### 3.1. Xác định nhu cầu dùng bảng thứ 3 («Quyền hành động theo vai trò») cho đợt M3
- **Câu trả lời rõ ràng:** **CÓ cần dùng bảng này** nếu phải cấp hoặc điều chỉnh quyền cho người dùng thật ở đợt M3, vì 4 cờ dữ liệu/hành động cốt lõi của lát M1→M3 (`can_view_all_customers`, `can_approve_bao_gia`, `can_transfer_customer`, `can_view_cost_price`) đều được cấu hình tại bảng **«Quyền hành động theo vai trò»** (`role_action_permission`).
- **Xử lý trong `#301` (vá gọn, KHÔNG viết lại toàn M0):** Đã đọc toàn phần `docs/UI-STANDARD.md`, lập bảng tiêu chí UI (`UI-CHECKLIST-debt162`) và nối đúng cặp component đã được Owner duyệt ở `#201` (`ThanhThayDoiChuaLuu` + `HopThoaiXacNhanQuyen`) vào bảng thứ 3 tại `src/app/m0/security/security-client.tsx` (tick chỉ vào bản nháp, đổi vai trò tự xoá nháp, chỉ ghi sau xác nhận hai bước).

### 3.2. Kết quả kiểm riêng từng bảng của `/m0/security` (`UI_PROVEN` + `DB_PROVEN`)
| Mã ca | Bảng / Luồng M0 được kiểm | Kết quả thật (đếm trực tiếp bảng CSDL) |
|---|---|---|
| **`C1`** | **Bảng 1 — Ma trận Màn hình (`MaTranMenuCay`)** | **PASS** — `role_menu_permission`: `149` → tick `149` → mở hộp thoại `149` → huỷ `149` (0 ghi) |
| **`C2`** | **Bảng 2 — Ma trận Chuyển trạng thái (`MaTranChuyenTrangThai`)** | **PASS** — `role_action_permission`: `68` → tick `68` → bỏ thay đổi `68` (0 ghi) |
| **`C3a`** | **Bảng 3 — Quyền hành động (`DEBT-162` · bước tick)** | **PASS** — Tick `can_approve_bao_gia`: `role_action_permission` `68 → 68` (0 ghi), hiện thanh nhắc *«chưa được lưu»* |
| **`C3b`** | **Bảng 3 — Quyền hành động (`DEBT-162` · hộp thoại TRƯỚC/SAU)** | **PASS** — Hộp thoại bày đủ `Đang Có` → `Sau Khi Lưu`, có nút `Tôi Đã Xem Kỹ`, chưa hiện nút ghi cuối, CSDL `68 → 68` (0 ghi) |
| **`C3c`** | **Bảng 3 — Quyền hành động (`DEBT-162` · qua bước 1 rồi HUỶ)** | **PASS** — Qua bước 1 rồi huỷ bỏ: CSDL `68 → 68` (0 ghi) |
| **`C3d`** | **Bảng 3 — Quyền hành động (`DEBT-162` · xác nhận bước 2 + 390px)** | **PASS** — Chỉ sau bấm `Xác Nhận Đổi Quyền` mới ghi `+1` dòng (`allowed=1`); hộp thoại hiển thị rõ trên màn `390px` |
| **`test:xac-nhan-hai-buoc`** | Bộ kiểm hồi quy M0 xác nhận 2 bước có sẵn | **22/22 PASS** (mốc nền trở về nguyên vẹn) |

- **Ranh giới kết luận trung thực:** `DEBT-162` được đóng sang **`ĐÃ XỬ LÝ`** vì cả **3/3 ma trận** trong Khu Nâng Cao và luồng chính 3 pha của `/m0/security` nay đều tuân nguyên tắc *«tick chỉ là nháp → xem trước TRƯỚC/SAU → xác nhận hai bước»*. **KHÔNG gộp thành «M0 đã khép toàn phần»** — các nợ tồn độc lập khác của M0 ngoài phạm vi `#301` (`DEBT-128`, `DEBT-142`, `DEBT-144`, `DEBT-163`, và `[D10c]` tồn sẵn trên `security-store.ts` trong `test:ma-tran-quyen-hd` — trong khi 10/10 cổng UI `[D11]` PASS) vẫn giữ nguyên trạng thái riêng.

---

## 4. XÁC NHẬN DỌN SẠCH DỮ LIỆU THỬ — ĐỐI CHỨNG `26/26` BẢNG CSDL (`0` TỒN DƯ)

Toàn bộ dữ liệu thử (tài khoản tạm, vai trò tạm, nhân sự tạm, khách hàng/sản phẩm/báo giá/đơn hàng/task M8/nhật ký phát sinh) đã được dọn theo đúng thứ tự khoá ngoại trong khối `finally` và đối chứng **26/26 bảng CSDL trả về `SAU === TRƯỚC` (`chênh = 0` trên mọi bảng)**:
`user_account` · `user_role_mapping` · `user_session` · `dm_vai_tro` · `role_menu_permission` · `role_action_permission` · `hr_employee_nhanvien` · `dm_khach_hang` · `kh_dia_chi` · `kh_lien_he` · `dm_san_pham` · `bao_gia` · `bao_gia_item` · `bao_gia_option` · `don_hang` · `don_hang_item` · `thiet_ke_yeu_cau` · `task` · `task_checklist` · `task_log` · `task_comment` · `task_file` · `notification_queue` · `audit_log` · `auth_audit_log` · `permission_log` — **0 dòng tồn dư trên toàn bộ 26 bảng** (bảng đếm chi tiết từng bảng lưu tại bản báo cáo nội bộ `docs/reports/`).

*(19 ảnh chụp bằng chứng lưu nội bộ tại thư mục bị git bỏ qua của máy phát triển, không đưa lên kho công khai theo `GOV-PUBLIC-SAFE-001` §J1 và `GOV-SECRET-LOCATION-001` §G7.14.)*

---

## 5. GÓI BÀN GIAO CHO AGENT NOTION (`GOV-NOTION-HANDOFF-001` §F1c)

| Trường | Giá trị |
|---|---|
| **Mục Sổ Yêu Cầu Owner** | `#301` (`docs/OWNER-REQUEST-LEDGER.md`) |
| **Loại (`type`)** | `DECISION` + `REQUIREMENT` |
| **Mốc tiếp nhận thật** | `24/12/2026 22:28 +07` |
| **Trạng thái đồng bộ Notion** | `HANDOFF_PACKAGED` *(Agent IDE không tự ghi `SYNCED_TO_NOTION`)* |
| **Điểm bàn giao cho TanPhatAI** | (1) Biên nhận phát hành gói gộp `#296 + #300 + DEBT-162` đã đủ bằng chứng nghiệm thu trình duyệt thật **30/30 PASS** (desktop + `390px`, đa vai trò, chống tự duyệt + đối soát 14/14 chứng từ cũ, cách ly người chỉ xem đơn UI + bản in, 3/3 ma trận M0 0 ghi khi huỷ, dọn sạch 26/26 bảng 0 tồn dư) kèm đường quay lui rõ ràng về `V1.00.370` (0 DDL); (2) `DEBT-162` đã đóng (`ĐÃ XỬ LÝ`), giữ tách biệt với các nợ M0 khác; (3) Kho mã riêng chưa push và máy vận hành vẫn chạy `V1.00.370`, chờ 2 lệnh duyệt riêng của Owner (push kho mã và triển khai VPS) cùng xử lý nội bộ `DEBT-185`. |
