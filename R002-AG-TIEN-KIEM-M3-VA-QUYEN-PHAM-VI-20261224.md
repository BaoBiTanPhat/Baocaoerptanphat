# BÁO CÁO R002-AG — TIỀN KIỂM CHỈ ĐỌC M3 #296, MA TRẬN QUYỀN HIỆU LỰC M1→M3 & VÁ RÀNG BUỘC QUYỀN × PHẠM VI

> **Số hiệu báo cáo:** `R002` · **Công cụ:** `AG` (Antigravity) · **Ngày:** 24/12/2026
> **Mục Sổ Yêu Cầu Owner:** `#300` (tiếp nối `#296` · `#297` · `#298` · `#299`)
> **Phiên bản mã hiện hành:** `V1.00.371` *(không bump phiên bản; chưa phát hành lên máy vận hành)*
> **Kế hoạch điều phối (`PLAN_OF_RECORD`):** `PL-ERP-SINGLE-TRACK-RECOVERY-20260825` (nhánh Tính Giá tách riêng tại `PL-ERP-TINH-GIA-20260825`, không kéo vào đợt này)

---

## 1. XÁC MINH CÁC MỐC AGENT NOTION KHÔNG ĐỌC TRỰC TIẾP ĐƯỢC

| Hạng mục | Kết quả xác minh thực tế (24/12/2026) | Lớp bằng chứng |
|---|---|---|
| **Kho mã riêng** | Nhánh `main` đồng bộ `origin/main` trước phiên `#300`; `src/lib/version.ts` = `V1.00.371` *(mã commit nội bộ đã che theo chính sách công khai)* | `CODE_PROVEN` |
| **Kho báo cáo công khai** | Nhánh `main` đồng bộ `origin/main` tại mốc `c8fad4e` trước khi đẩy `R002-AG` | `FILE_PROVEN` |
| **Plan ID đang hiệu lực** | `PL-ERP-SINGLE-TRACK-RECOVERY-20260825`; nhánh Tính Giá tách riêng `PL-ERP-TINH-GIA-20260825` | `FILE_PROVEN` |
| **Nhãn module `M2` trong mã & giao diện** | **0** nhãn module `M2` và **0** tuyến `/m2/` trong mã nguồn (`menu-registry.ts` đi thẳng `M0 → M1 → M3 → M4 → M5 → M6 → M7 → M8 → M9 → MF → MC`; các chuỗi `m2` duy nhất trong mã là đơn vị mét vuông của engine tính giá) | `CODE_PROVEN` |
| **Phiên bản đang chạy trên máy vận hành** | **`V1.00.370`** (bản dựng và triển khai tháng 09/2026) — **xác nhận chưa phát hành `#296` / `V1.00.371`** | `RUNTIME_PROVEN` |

---

## 2. KẾT QUẢ TIỀN KIỂM CHỈ ĐỌC MÁY VẬN HÀNH (CHUẨN BỊ CHO `#296`)

> **Kỷ luật chỉ đọc tuyệt đối:** 0 thay đổi tệp/quyền trên máy vận hành · 0 chứng từ thử · 0 lần thử đăng nhập HTTP · 0 triển khai (truy vấn SQL chỉ-đọc `READ ONLY`; đối chiếu xác thực thực hiện trong bộ nhớ, không in bí mật).

### 2.1. Tiến trình, mạng và tương thích lược đồ
- **Dịch vụ ứng dụng:** tiến trình PM2 đang `online`, `0` lần khởi động lại, Node 20 LTS, phục vụ bình thường qua lớp proxy HTTPS công khai (`/auth/login` trả **HTTP `200`**).
- **CSDL vận hành:** MariaDB `10.11.10` · **`101` bảng thật · `0` view** (khớp tuyệt đối mốc Owner khoá `101`).
- **Tương thích cột cho gói `#296` + `#300`:** Đã kiểm đủ danh sách cột trên máy vận hành của 12 bảng cốt lõi M1/M3/biểu mẫu (`bao_gia`, `bao_gia_item`, `bao_gia_option`, `don_hang`, `don_hang_item`, `dm_khach_hang`, `kh_lien_he`, `kh_dia_chi`, `dm_san_pham`, `hr_employee_nhanvien`, `dm_quy_trinh`, `form_phat_hanh`) → **0 di trú lược đồ (0 DDL) cần chạy khi phát hành `#296` + `#300`**.
- **Sẵn sàng quy trình & cấu trúc M1→M3 (`DATA_STAGE = TEST` theo §A6):**
  - Ba quy trình `WF_BAO_GIA`, `WF_DON_HANG`, `WF_THIET_KE` đều đang ở trạng thái `hoat_dong`.
  - Màn danh mục sản phẩm có rào cách ly sản phẩm mồ côi khi lập giao dịch mới (`filterSelectableForNewTransaction`).

### 2.2. Trạng thái `DEBT-185` (đối chiếu bcrypt chỉ đọc trên máy vận hành)
- Đối chiếu trong bộ nhớ các ứng viên trong sổ bí mật nội bộ với mã băm của cả hai tài khoản quản trị vận hành (`0` lượt thử đăng nhập HTTP, `failed_attempts = 0`, `0` giá trị bí mật xuất ra): **cả 2/2 tài khoản trả `NO_MATCH`** (tài khoản quản trị chính đổi mật khẩu ngày 20/12/2026).
- **Kết luận:** `DEBT-185` vẫn **`ĐANG XỬ LÝ`** — cần Owner cập nhật khoá quản trị máy vận hành mới vào sổ bí mật nội bộ.

### 2.3. Bảng quyền hiệu lực thực tế lát M1→M3 trên máy vận hành (`DB_PROVEN`)
Tổng quan lớp quyền đang chạy trên máy vận hành: `9` tài khoản · `9` vai trò · `11` lượt gán · `148` dòng quyền menu · `66` quyền hành động bật · `4` quyền trường giá vốn.

| Vai trò | Tình trạng gán | `M1 Khách Hàng` (V/C/U/D) | `M1 Sản Phẩm` (V/C/U/D) | `M3 Báo Giá` (V/C/U/D) | `M3 Đơn Hàng` (V/C/U/D) | `can_view_all_customers` | `can_approve_bao_gia` | `can_transfer_customer` | Giá vốn (`role_field_permission`) |
|---|---|---|---|---|---|---|---|---|---|
| `ADMIN` (`la_admin=1`) | 2 TK hoạt động | Toàn quyền (bypass) | Toàn quyền (bypass) | Toàn quyền (bypass) | Toàn quyền (bypass) | Bypass | Bypass | Bypass | Được xem (bypass) |
| `CEO` | 2 TK | `1/0/0/0` | `1/0/0/0` | `1/0/1/0` | `1/0/0/0` | **Có (`1`)** | **Có (`1`)** | Không (`0`) | **Có (4/4 cột)** |
| `TP_KINH_DOANH` | Chưa gán (0) | `1/0/0/0` | `0/0/0/0` | `1/0/1/0` | `0/0/0/0` | **Có (`1`)** | **Có (`1`)** | **Có (`1`)** | Ẩn (`0`) |
| `TP_THIET_KE` | Chưa gán (0) | `1/0/0/0` | `1/0/0/0` | `1/0/0/0` | `1/0/0/0` | **Có (`1`)** | Không (`0`) | Không (`0`) | Ẩn (`0`) |
| `KE_TOAN` | 1 TK | `1/0/0/0` | `0/0/0/0` | `0/0/0/0` | `0/0/0/0` | **Có (`1`)** | Không (`0`) | Không (`0`) | Ẩn (`0`) |
| `SALES` | 3 TK (2 đang làm việc, 1 đã nghỉ việc → fail-closed D2) | `1/1/1/0` | `1/1/1/0` | `1/1/1/0` | `1/1/1/0` | **Không (`0`)** | Không (`0`) | Không (`0`) | Ẩn (`0`) |
| `USER` | 3 TK (1 kèm `SALES`, 2 chờ phân quyền) | `0/0/0/0` | `0/0/0/0` | `0/0/0/0` | `0/0/0/0` | Không (`0`) | Không (`0`) | Không (`0`) | Ẩn (`0`) |

*(Quyền chuyển trạng thái `tt:`: `SALES` có các bước gửi/nhận/từ chối/hết hạn báo giá và xác nhận→đóng đơn hàng, KHÔNG có duyệt báo giá và KHÔNG có huỷ đơn; `CEO` và `TP_KINH_DOANH` có đủ bước báo giá.)*

---

## 3. RÀ SOÁT SÂU & XỬ LÝ 3 LỖ HỔNG RBAC PHÍA MÁY CHỦ + 1 TỒN ĐỌNG M0

Đối chiếu đúng 5 tiêu chí nghiệm thu trên lát M1→M3:

### 3.1. 🔴 Lỗi #1 (ĐÃ VÁ) — Leo thang hành động × phạm vi dữ liệu đa vai trò
- **Nguyên nhân gốc đã chứng minh (`CODE_PROVEN` + kiểm ngược `DB_PROVEN`):** Quyền menu (`role_menu_permission`) và quyền xem toàn bộ khách hàng (`can_view_all_customers`) trước đây được hợp độc lập giữa các vai trò. Do đó tài khoản mang đồng thời **`SALES` (sửa khách mình) + `KE_TOAN` / `TP_THIET_KE` / `CEO` (xem toàn phòng)** sẽ nhận `canViewAll = true` cho **CẢ thao tác ghi/xoá/chuyển trạng thái** → sửa được khách, sản phẩm, báo giá và đơn hàng của người khác.
- **Cách vá (0 di trú, giữ nguyên nền M0):**
  - Bổ sung hàm thuần `hasRoleWithActionAndViewAll(...)` (`src/lib/security/ownership-guard.ts`) và bộ phân giải `resolveCustomerScopeForAction(menuKey, action, email?, requiredActionCodes?)` + `listCustomersScopedForAction(...)` (`src/lib/security/customer-scope.ts`).
  - Quy tắc: non-admin đã liên kết nhân viên đang làm việc chỉ nhận `canViewAll = true` cho thao tác `(menuKey, action)` khi có **ít nhất một vai trò đơn lẻ** cấp **đồng thời** `(menuKey, action)` (giữ nguyên nguyên tắc bỏ tick là ngưng) **VÀ** `can_view_all_customers = 1` (cùng mã chuyển trạng thái / duyệt nếu có).
  - Nối vào toàn bộ đường đọc, ghi, xoá, chuyển trạng thái và in trên lát M1 Khách Hàng · M1 Sản Phẩm · M3 Báo Giá · M3 Đơn Hàng.

### 3.2. 🔴 Lỗi #2 (ĐÃ VÁ) — Thiếu cổng chặn người lập tự duyệt báo giá
- **Nguyên nhân gốc (`CODE_PROVEN`):** `transitionBaoGiaStatusAction(id, "approved_for_order")` chưa đối chiếu `bao_gia.nguoi_tao` với `user_account.id` của người thao tác ⇒ người có quyền duyệt vẫn tự duyệt được báo giá do chính mình lập.
- **Cách vá:** Thêm `isBaoGiaSelfApproval({ nguoiTao, actorUserId })` + mã lỗi `SELF_APPROVAL_DENIED` (`src/lib/m3/bao-gia-write-policy.ts`) và cưỡng chế bằng `requireCurrentUserId()` ngay tại `transitionBaoGiaStatusAction`.

### 3.3. 🔴 Lỗi #3 (ĐÃ VÁ) — Thiếu kiểm phạm vi khách hàng trên 10 action ghi M3 Báo Giá, 3 action ghi M1 Sản Phẩm & lệch cổng tạo đơn từ báo giá
- **Phát hiện & xử lý:**
  - Bổ sung kiểm phạm vi gắn hành động (`assertBaoGiaWritable` / `writableCustomer`) cho toàn bộ 10 action ghi/xoá/chuyển trạng thái trong `src/app/m3/bao-gia/actions.ts`, kèm khoá sửa-sau-duyệt (`assertBaoGiaEditable`) cho `deleteBaoGiaAction`.
  - Đồng bộ `createDonHangFromBaoGiaAction` trong `src/app/m3/bao-gia/actions.ts` yêu cầu đủ CẢ `m3_don_hang:create` VÀ `m3_bao_gia:view` (khớp `src/app/m3/don-hang/actions.ts`).
  - Bổ sung kiểm phạm vi khách hàng gắn hành động (`canOperateOnCustomerCode`) cho đủ 3 action create/update/delete trong `src/app/m1/san-pham/actions.ts`.

### 3.4. ✅ Đã xác minh đạt — Cách ly người chỉ xem Đơn Hàng với giá vốn & báo giá nguồn
- Đường xem (`projectedOrderData`, `listDonHangItemsAction`, `getDonHangBundleAction`, `DonHangPage`) và đường in (`loadPrintableOrder`, `don-hang-print-content.tsx`) đều che `gia_von` và gọt sạch `id_bao_gia` + dòng nguồn `"Tạo từ báo giá ..."` + mã `BG...` khi người dùng thiếu `m3_bao_gia:view` (đã siết thêm phạm vi khách báo giá gắn `m3_bao_gia:view`).
- Chứng minh qua `test:p1-gia-von` (`45/45`), `test:ban-in-don-hang` (Chrome A4 PDF ĐẠT), và `test:m1-m3-quyen-pham-vi` (`A14–A16`).

### 3.5. ⚠️ Tồn đọng thật phát hiện ở M0 Security — Mở lại `DEBT-162` (`ĐANG XỬ LÝ`)
- **Đã đạt:** Luồng chính 3 pha (`trung-tam-phan-quyen.tsx`), ma trận menu (`ma-tran-menu-cay.tsx`) và ma trận chuyển trạng thái (`ma-tran-chuyen-trang-thai.tsx`) đều đệm nháp + xem trước + xác nhận 2 bước, huỷ nháp ghi **0** dòng CSDL (`test:goi-thay-doi` `34/34 PASS`).
- **Còn sót (`CODE_PROVEN`):** Bảng thứ 3 **«Quyền hành động theo vai trò»** tại `src/app/m0/security/security-client.tsx` (hàm `handleToggleActionPermission`) vẫn ghi ngay khi tick `onChange`, chưa có bản nháp và hộp thoại trước–sau.
- **Kỷ luật phạm vi:** Cố ý không viết lại UI M0 trong đợt `#300` (giữ đúng phạm vi lát M1→M3 gói `#296` và quy tắc chốt tiêu chí UI trước khi sửa giao diện); đã mở lại **`DEBT-162`** sang `ĐANG XỬ LÝ`.

---

## 4. BẰNG CHỨNG KIỂM THỬ & BIÊN DỊCH (24/12/2026)

| Cổng / Kiểm thử | Kết quả thật | Lớp bằng chứng |
|---|---|---|
| `npm run test:m1-m3-quyen-pham-vi` *(bộ kiểm mới, nối vào `test:m3-gates`)* | **45/45 PASS** (16 unit + 21 CSDL thật trong giao dịch hoàn tác gồm **kiểm ngược `B1`** chứng minh khe cũ có thật + 8 cổng tĩnh; 0 dư lượng) | `CODE_PROVEN` + `DB_PROVEN` |
| `npm run test:m3-gates` *(11 bộ kiểm M3)* | **11/11 PASS** | `DB_PROVEN` |
| `npm run test:m1-ownership` | **90/90 PASS** | `CODE_PROVEN` |
| `npm run test:m1-owner` | **75/75 PASS** | `DB_PROVEN` |
| `npm run test:m1-multi-actor` | **54/54 PASS** | `DB_PROVEN` |
| `npm run test:m1-rbac` | **111/111 PASS** | `DB_PROVEN` |
| `npm run test:goi-thay-doi` | **34/34 PASS** | `DB_PROVEN` |
| `npm run test:p1-gia-von` | **45/45 PASS** | `CODE_PROVEN` + `DB_PROVEN` |
| `npm run test:ban-in-don-hang` | **PASS** (Chrome A4 PDF: 5 SP = 1 trang, 30 SP = 3 trang, 0 tràn cột, 0 rò giá vốn/nguồn) | `UI_PROVEN` |
| `npm run test:ban-in-bao-gia` | **103/103 PASS** | `CODE_PROVEN` |
| `tsc --noEmit --incremental false` & `npm run build` | **exit 0** (0 lỗi kiểu, build 30/30 trang tĩnh + toàn bộ route động) | `CODE_PROVEN` |
| Tiền kiểm chỉ đọc máy vận hành | `V1.00.370`, PM2 online 0 restart, HTTPS `/auth/login` HTTP `200`, MariaDB `10.11.10` · `101` bảng · 0 thiếu cột cho `#296` | `RUNTIME_PROVEN` + `DB_PROVEN` |

---

## 5. GÓI BÀN GIAO CHO AGENT NOTION (`GOV-NOTION-HANDOFF-001` §F1c)

| Trường | Giá trị |
|---|---|
| **Mục Sổ Yêu Cầu Owner** | `#300` |
| **Loại (`type`)** | `DECISION` + `REQUIREMENT` |
| **Mốc tiếp nhận thật** | `24/12/2026 14:53 +07` |
| **Ý định Owner** | Kiểm tra và xử lý theo bản phân tích đối chiếu M1/M2/M3, tiền kiểm chỉ đọc `#296` và bộ tiêu chí phân quyền M1→M3 từ Agent Notion |
| **Phạm vi đã thực hiện** | Xác minh Plan ID, nhãn M2, bản đang chạy VPS (`V1.00.370`), bảng quyền hiệu lực thực tế M1→M3, đo bcrypt `DEBT-185`; vá 3 lỗ hổng RBAC máy chủ lát M1→M3 (`resolveCustomerScopeForAction`, chống tự duyệt báo giá, cổng phạm vi action ghi M1/M3); mở lại `DEBT-162` |
| **Điều KHÔNG mở rộng** | Không triển khai VPS; không đổi quyền/dữ liệu VPS; không viết lại UI M0; không kéo Tính Giá hay M4; không bump phiên bản ERP; không chạm Notion |
| **Điều CHƯA chứng minh được** | Chưa đăng nhập kiểm chứng trực tiếp trên giao diện máy vận hành do `DEBT-185` còn mở và `#296`+`#300` chưa phát hành lên VPS; kịch bản đa vai trò mới chứng minh ở lớp máy chủ + CSDL thật (`DB_PROVEN`), chưa chạy phiên Playwright tương tác trên trình duyệt |
| **`decision_state`** | `OWNER_CONFIRMED` |
| **`notion_sync_state`** | `HANDOFF_PACKAGED` |

---

```text
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   - Xác minh kho mã riêng (V1.00.371), Plan ID (PL-ERP-SINGLE-TRACK-RECOVERY-20260825), 0 nhãn M2 trong mã nguồn.
   - Tiền kiểm CHỈ ĐỌC máy vận hành cho gói #296: V1.00.370, PM2 online 0 restart, HTTPS /auth/login HTTP 200, MariaDB 10.11.10 đúng 101 bảng (0 DDL cần chạy), trích bảng quyền hiệu lực thực tế M1→M3 (9 TK / 9 vai trò / 148 menu / 66 action / 4 field), đối chiếu bcrypt chỉ đọc DEBT-185 (2/2 admin NO_MATCH, 0 lượt đăng nhập).
   - Vá 3 lỗ hổng RBAC phía máy chủ trên lát M1→M3: (a) ràng buộc hành động × phạm vi dữ liệu theo từng vai trò chống leo thang đa vai trò; (b) chặn người lập tự duyệt báo giá (SELF_APPROVAL_DENIED); (c) bổ sung cổng phạm vi khách hàng cho 10 action ghi M3 Báo Giá, 3 action ghi M1 Sản Phẩm và đồng bộ cổng tạo đơn từ báo giá.
   - Thêm bộ kiểm thử tự động + kiểm ngược m1-m3-quyen-pham-vi-va-tu-duyet.test.ts (45/45 PASS), nối vào test:m3-gates; mở lại DEBT-162 cho bảng quyền hành động M0.
2. PHẠM VI
   ĐỤNG    : Lõi phân quyền phạm vi khách hàng, chính sách ghi báo giá, tầng xem/in/store M3, server actions & trang M1 Khách Hàng / M1 Sản Phẩm / M3 Báo Giá / M3 Đơn Hàng, bộ kiểm thử mới, package.json, các sổ quản trị và báo cáo R002-AG
   KHÔNG ĐỤNG: Máy vận hành (chỉ đọc, không deploy, không đổi quyền, không tạo chứng từ thử), lược đồ CSDL (0 DDL), UI M0 Security, engine Tính Giá, M4, phiên bản V1.00.371, Notion
3. BẰNG CHỨNG
   Tiền kiểm chỉ đọc máy vận hành → V1.00.370, PM2 online, HTTPS 200, MariaDB 10.11.10 / 101 bảng, DEBT-185 NO_MATCH (0 lượt login) → RUNTIME_PROVEN + DB_PROVEN
   npm run test:m1-m3-quyen-pham-vi → 45/45 PASS (gồm kiểm ngược B1 + 0 dư lượng) → CODE_PROVEN + DB_PROVEN
   npm run test:m3-gates (11/11) · test:m1-ownership (90/90) · test:m1-owner (75/75) · test:m1-multi-actor (54/54) · test:m1-rbac (111/111) · test:goi-thay-doi (34/34) · test:p1-gia-von (45/45) · test:ban-in-bao-gia (103/103) · test:ban-in-don-hang (Chrome A4 PDF) → ALL PASS → CODE_PROVEN + DB_PROVEN + UI_PROVEN
   tsc --noEmit (exit 0) · npm run build (exit 0) · test:gov-gates (PASS) → CODE_PROVEN + FILE_PROVEN
4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #300 trong docs/OWNER-REQUEST-LEDGER.md
5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — bản công khai này nằm tại kho BaoBiTanPhat/Baocaoerptanphat · tệp R002-AG-TIEN-KIEM-M3-VA-QUYEN-PHAM-VI-20261224.md
6. CÒN SÓT / CHƯA LÀM
   - DEBT-185 (ĐANG XỬ LÝ): mật khẩu quản trị máy vận hành đổi ngày 20/12/2026 chưa được cập nhật vào sổ bí mật nội bộ.
   - DEBT-162 (ĐANG XỬ LÝ — mở lại): bảng thứ 3 «Quyền hành động theo vai trò» trong M0 Security vẫn ghi ngay khi tick (để đợt riêng có bảng tiêu chí UI).
   - Gói #296 + bản vá #300 mới hoàn tất trên máy phát triển, chưa triển khai lên máy vận hành.
7. ĐANG CHỜ OWNER
   - Cập nhật khoá quản trị máy vận hành vào sổ bí mật nội bộ (gỡ DEBT-185) → Chặn: xác minh đăng nhập thực tế sau triển khai.
   - Phê duyệt lệnh phát hành gói M3 (#296 + #300) lên máy vận hành → Chặn: khép M3 trên máy vận hành trước khi chuyển M4.
8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Owner cập nhật mật khẩu quản trị máy vận hành vào sổ bí mật nội bộ (gỡ DEBT-185) và xác nhận lệnh phát hành gói M3 (#296 + #300) lên máy vận hành.
9. CHƯA XÁC MINH ĐƯỢC
   - Đăng nhập quản trị và nghiệm thu trực tiếp trên máy vận hành — vì DEBT-185 còn mở và gói #296/#300 chưa triển khai lên máy vận hành.
   - Phiên Playwright trực tiếp trên giao diện cho kịch bản đa vai trò sau sửa — mới chứng minh ở lớp máy chủ + CSDL thật.
10. TRẠNG THÁI CHUNG
   [x] PASS (cho phạm vi tiền kiểm chỉ đọc máy vận hành + rà soát và vá RBAC lát M1→M3 tại máy phát triển; phát hành vẫn chờ Owner duyệt)
11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   Phiên bị nén: CÓ · Tài liệu đã đọc lại sau nén: toàn bộ lõi phân quyền phạm vi khách hàng, chính sách báo giá, server actions/pages M1–M3, M0 security client, các kỹ năng gọi đích danh liên quan và các sổ quản trị dùng chung
═══════════════════════════════════════════
```
