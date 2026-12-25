# BÁO CÁO R006-AG — KIỂM TOÁN GIAO DIỆN ĐA THIẾT BỊ, PHÂN QUYỀN & MA TRẬN TOÀN ERP (`V1.00.371` · `#304`)

- **Số hiệu báo cáo:** `R006-AG`
- **Công cụ / Tác nhân:** Antigravity (`AG`) · Agent IDE
- **Ngày thực hiện:** `25/12/2026`
- **Mục Sổ Yêu Cầu Owner:** `#304` (`OWNER_CONFIRMED` · `HANDOFF_PACKAGED`)
- **Mốc kiểm toán:** Bản dựng `V1.00.371` (chỉ kiểm toán và lập ma trận — **0 sửa mã**, **0 đổi quyền**, **0 triển khai**, **0 tồn dư dữ liệu thử**).
- **Kế hoạch tham chiếu:** `PL-ERP-SINGLE-TRACK-RECOVERY-20260825`.

---

## 1. ĐỐI CHIẾU MỐC CHUẨN UI & KHO MÃ VS NOTION

- **Chuẩn hiện hành duy nhất trong kho mã (`V1.00.371`):**
  - `docs/UI-STANDARD.md`: **Doc Version `3.3`** (24/12/2026 · `#302` · 23 mục đánh số · 43 tiêu đề).
  - `docs/UI-ACCEPTANCE-CHECKLIST.md`: **Doc Version `1.3`** (24/12/2026 · `#302` · **60 tiêu chí**).
- **Lệch tham chiếu trên Notion (`KN21`):** Con trỏ trong tài liệu Notion còn dẫn mốc cũ (`Doc 3.0 / 58 tiêu chí`). Đây chỉ là lệch con trỏ tham chiếu, **không có hai chuẩn song song**. Đề xuất Agent Notion đồng bộ con trỏ về `Doc 3.3 / 60 tiêu chí`.
- **Đối chiếu chuỗi quyết định Owner (từ Sổ Yêu Cầu Owner):**
  - Giữ nguyên tắc thường trực không đổi mạnh giao diện (`#13`), mẫu tham chiếu `/m5/kho-thanh-pham` (`#14`), có demo/mẫu duyệt khi đổi mạnh (`#15`), vá theo module khi đụng (`#78`).
  - Chuẩn bảng/hiển thị còn hiệu lực: 25 dòng/trang (`#233`), đầu bảng cam ghim kín trên `<tr>` (`#236`–`#240`), cấm rò khoá nội bộ `id` (`§19.1`), ngày `DD/MM/YYYY` thay `DD/MM/YY` (`§17.1`), cấm `rounded-xl`/`2xl` (đo toàn bộ 80 route = **0 vi phạm**).
  - Chuẩn phân quyền M0 (`#181`, `#190`, `#192`, `#196`, `#201`): `USER` = chờ phân quyền, vai trò riêng bám định danh tài khoản, Trung tâm 3 pha, xác nhận 2 bước mọi thay đổi quyền.
  - Chuẩn responsive mới (`#302`): thay quy tắc stack cũ trên `/m1/khach-hang` bằng Bottom Sheet `~88dvh` + `‹ Trước` / `Sau ›` cho `< 1024px`, giữ 100% Desktop `>= 1024px`; các màn khác chưa nhân bản.

---

## 2. PHẠM VI THIẾT BỊ ĐÃ ĐO VS CHƯA ĐO

- **Đã đo thực tế bằng trình duyệt Chromium trên môi trường thử `V1.00.371` (4 màn đại diện × 7 cấu hình, 19 ảnh kiểm chứng đã soi bằng mắt, 0 tồn dư dữ liệu thử):**
  - Desktop chuẩn `1440×900` · Laptop hẹp `1280×720` · Tablet ngang `1024×768` · Tablet dọc `768×1024` · Mobile dọc `390×844` · Mobile xoay ngang `844×390` · Mobile mô phỏng bàn phím ảo `390×480`.
- **CHƯA KIỂM (ghi nhận trung thực, không suy diễn đạt):**
  - **iPhone Safari thật** (iOS WebKit & bàn phím ảo iOS vật lý).
  - **Android Chrome thật** (thiết bị Android vật lý).
  - **Sau đăng nhập trực tiếp trên máy vận hành** (bị chặn bởi `DEBT-185` chờ đồng bộ khoá quản trị trong sổ nội bộ).

---

## 3. KẾT QUẢ KIỂM SÂU 4 MÀN ĐẠI DIỆN M1→M3 & M0

| Màn hình | 1440 / 1280 / 1024 | Tablet dọc 768 | Mobile 390 / Xoay 844×390 / Phím ảo 390×480 | Các điểm lệch đo được thật | Đề xuất xử lý |
|---|---|---|---|---|---|
| **Khách Hàng (`/m1/khach-hang`)** | ✅ Đạt (0 tràn ngang, ghim cam `0px`, 2 cột nguyên vẹn) | ✅ Đạt (Bottom Sheet gọn, đủ 5 mục) | ✅ Đạt (giữ lọc & vị trí cuộn khi xoay `844×390`; Dialog Chuyển Sale vừa khung `390×480`) | Lưu ý nhỏ: khi xoay ngang `844×390`, vùng cuộn thân Sheet còn `170px` do hero cố định; dialog con còn dùng đơn vị `vh` | **GIỮ LÀM MẪU CHUẨN** cho nhóm danh mục nền |
| **Báo Giá (`/m3/bao-gia`)** | ⚠️ Lệch P2/P3 trên `1280×720` | ❌ Lệch nặng P2 | ❌ Lệch nặng P2 (riêng Form Tạo Báo Giá đạt trên `390×844` & `390×480`, chỉ lệch nhỏ nút đóng & thứ tự nút) | (1) Thiếu `min-w-0` trên cột lưới bảng (`N8.1`); (2) bấm dòng chỉ tô viền mờ, **panel chi tiết tụt sâu xuống `Y=1490px` (768px) và `Y=1569px` (390px)**; (3) đầu bảng xám `<Table>` không ghim (`DEBT-187`), cắt mép cột Ngày trên `1280px`; (4) badge `"Đã Duyệt Tạo Đơn"` gãy dọc 4 dòng; (5) ngày dùng sai chuẩn (`DD/MM/YY` trong bảng & `YYYY-MM-DD` trên hero); (6) thanh lọc ngoài card đẩy bảng xuống giữa màn `390px` | **SỬA ĐỢT 1:** chuẩn hóa bảng/ngày/badge + chờ Owner chọn **2A (Full-screen detail sheet `94dvh`)** hoặc **2B (Bottom Sheet `88dvh`)** |
| **Đơn Hàng (`/m3/don-hang`)** | ⚠️ Lệch P3 trên `1280×720` | ❌ Lệch nặng P2 | ❌ Lệch nặng P2 | (1) Trên `1280×720` khối đầu trang + 2 thẻ KPI lớn + thanh lọc + tiêu đề bảng đẩy bảng xuống chỉ còn thấy ~1,5 dòng; (2) trên `390px` cụm trên chiếm ~740px chỉ hé nửa dòng đầu ở mép đáy; (3) **8/8 cột không ẩn** trên mobile; (4) icon đầu trang bị bóp méo vì thiếu `shrink-0`; (5) bấm dòng **panel chi tiết tụt xuống `Y=1400px` (768px) và `Y=1612px` (390px)**; (6) chưa ghim đầu bảng & chưa phân trang 25 dòng (`DEBT-187`) | **SỬA ĐỢT 1** (cùng mẫu 2A/2B với Báo giá) + gọn đầu trang/KPI + ẩn cột phụ mobile |
| **Trung tâm Phân quyền (`/m0/security`)** | ✅ Đạt bố cục 3 pha & accordion nâng cao | ✅ Đạt (`ovf=0px`, 5 mục nâng cao gọn) | ⚠️ Lệch P1/P2 (bố cục đầu trang & phân tầng hộp thoại xác nhận) | (1) Đầu trang trên `390px` thiếu `flex-col sm:flex-row` và thiếu `shrink-0` ở biểu tượng khiên ⇒ khiên bẹp thành chấm nhỏ, tiêu đề gãy 4 dòng dọc; (2) **Hộp thoại xác nhận thay đổi quyền (`hop-thoai-xac-nhan-quyen`) đặt `z-50` nội tuyến trong `<main>`** (cùng cấp và đứng trước thanh đáy mobile `z-50`) ⇒ nguy cơ bị thanh đáy che nút xác nhận trên mobile; (3) lỗi chữ *"bớt bớt"* ở 2 vị trí hướng dẫn Thu hẹp; (4) nợ đã biết `DEBT-154` (tạo TK nằm ở Nhân sự), `DEBT-155` (test tự động mới phủ 1/3 đường) | **GIỮ LUỒNG 3 PHA (KHÔNG dùng Bottom Sheet)** + vá gọn 3 lỗi trên và phủ đủ 3 đường test `DEBT-155` |

---

## 4. MA TRẬN PHỦ TOÀN ERP (80/80 MÀN HÌNH)

Toàn hệ thống có **80 route thực tế** (= **75 màn trong `DANH_MUC_MAN_HINH`** + **5 trang hệ thống/đăng nhập/demo**). Toàn bộ 8 module chính (`m0`, `m1`, `m3`, `m4`, `m5`, `mf`, `bieu-mau`, `admin`) đều đã nối cổng phân quyền từng màn. **0/80 route** còn `rounded-xl`/`rounded-2xl`.

| Phân nhóm | Số route | Danh sách tóm tắt | Trạng thái trình duyệt | Hướng xử lý |
|---|---:|---|---|---|
| **Nhóm A — 4 màn đại diện kiểm sâu** | 4 | `/m1/khach-hang`, `/m3/bao-gia`, `/m3/don-hang`, `/m0/security` | **ĐÃ KIỂM SÂU 7 VIEWPORT** (Khách hàng Đạt; 3 màn kia có điểm lệch cụ thể ở §3) | Vá Đợt 1 cho M0 + M3 sau khi Owner chốt 2A/2B |
| **Nhóm B — 7 màn List-Detail danh mục/kho** | 7 | `/m1/san-pham`, `/m1/nhan-su`, `/m1/vi-tri`, `/m1/vat-tu`, `/m0/phong-ban`, `/m5/kho-thanh-pham`, `/m5/giao-hang` | **CHƯA KIỂM ĐA THIẾT BỊ** (quét mã: đều đang stack mobile dưới danh sách; riêng `vat-tu` còn dùng `Standard*` cũ) | Phù hợp nhân rộng `ResponsiveDetailPanel` (Đợt 2) sau khi Owner duyệt |
| **Nhóm C1 — Màn con M1→M3 & Biểu mẫu** | 27 | Màn con `khach-hang/wizard`, `dia-chi`, `dia-chi-vn`, `lien-he`, `cong-doan`, `uom`, `uom-conversion`, `material-item`, `bang-gia-cong-doan`, `admin/pricing`, `m1`, `m3`, `bao-gia/{item,option}`, `don-hang/item`, `crm/*`, `thiet-ke`, `tinh-gia-*`, `bieu-mau/*`, trang công khai | **CHƯA KIỂM ĐA THIẾT BỊ** (quét mã: 4 màn M1 còn `Standard*`, 3 màn còn `h-12` `DEBT-186`, 4 màn con M3 còn cột thao tác `DEBT-094`) | Ưu tiên kiểm biểu mẫu `khach-hang/wizard` trong đợt M1→M3; giữ đóng Tính Giá theo `#287`; bảo vệ tuyệt đối dữ liệu địa chỉ quốc gia (`FINAL`) |
| **Nhóm C2 — M0 còn lại & Hệ thống/Auth** | 11 | `/403`, `/auth/login`, `/auth/change-password`, `/dashboard`, `/ux-demo`, `/m0`, `/m0/dm-nhom-universal`, `/m0/quy-trinh`, `/m0/security/huong-dan`, 2 redirect cũ | **CHƯA KIỂM ĐA THIẾT BỊ** (trừ HTTP 200 `/auth/login` ở R005) | Kiểm màn đăng nhập/đổi mật khẩu với bàn phím ảo khi đụng Auth; giữ nợ cũ `DEBT-146`/`147`/`175`/`178`/`179` |
| **Nhóm C3 — M4, M5 còn lại, M6–M9, MC, MF** | 31 | 5 màn M4, 9 màn M5 (dạng List/Sheet), 6 màn M6/M7/M8/M9/MC, 11 màn MF | **CHƯA KIỂM ĐA THIẾT BỊ** (quét mã: `DEBT-171` thiếu khung cuộn ở 8 màn M4/M5/MF; `DEBT-087` `confirm/alert` ở `/mf/ke-toan`) | Chưa mở pha theo thứ tự `#3` & `#287`; giữ nguyên trạng thái `CHƯA KIỂM` |

---

## 5. QUYẾT ĐỊNH CẦN OWNER CHỐT ĐỂ ĐI TIẾP ĐỢT VÁ 1

1. **Chốt kiểu xem chi tiết mobile (`< 1024px`) cho 2 màn chứng từ dài (`/m3/bao-gia` và `/m3/don-hang`):**
   - **Phương án 2A (Khuyên dùng):** **Full-Screen Detail Sheet (`94dvh`)** — thanh quay lại `‹ Danh sách` dính đỉnh, tối đa chiều cao đọc nhiều dòng sản phẩm/giá/trạng thái quy trình, thanh thao tác Duyệt/Tạo đơn/In dính đáy tách biệt thanh điều hướng, quay lại giữ nguyên bộ lọc & vị trí cuộn; Desktop `>= 1024px` giữ nguyên 2 cột.
   - **Phương án 2B:** Tái dùng nguyên mẫu **Bottom Sheet `88dvh` + `‹ Trước` / `Sau ›`** như `/m1/khach-hang`.
2. **Duyệt phạm vi Đợt vá 1:** Vá 4 lỗi M0 Phân quyền (`/m0/security`) + chuẩn hoá đa thiết bị M3 Báo giá & Đơn hàng trước, chưa nhân hàng loạt sang 7 màn Nhóm B cho tới khi Đợt 1 nghiệm thu đạt.
