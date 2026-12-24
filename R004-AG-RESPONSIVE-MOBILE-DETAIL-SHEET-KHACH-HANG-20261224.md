# BÁO CÁO R004-AG — CHUẨN HOÁ MOBILE DETAIL BOTTOM SHEET & LƯỚT TRƯỚC/SAU TRÊN MÀN KHÁCH HÀNG (`#302`)

- **Số hiệu báo cáo:** `R004-AG`
- **Công cụ / Tác nhân:** Antigravity (`AG`) · Agent IDE
- **Ngày thực hiện:** `24/12/2026`
- **Mục Sổ Yêu Cầu Owner:** `#302` (`OWNER_LOCKED` · `HANDOFF_PACKAGED`)
- **Trạng thái phát hành:** Hoàn tất và kiểm thử trình duyệt thật trên môi trường phát triển cục bộ (`V1.00.371`); **KHÔNG nâng phiên bản**, **CHƯA đẩy kho mã riêng**, **CHƯA triển khai lên máy vận hành** (máy vận hành giữ nguyên `V1.00.370`).

---

## 1. BỐI CẢNH & QUYẾT ĐỊNH OWNER (`#302`)

Khi rà soát thực tế màn Khách Hàng (`/m1/khach-hang`):
- **Website / Desktop (`>= 1024px`)** đã đạt kỳ vọng và được yêu cầu **giữ nguyên 100%, không thay đổi**.
- **Mobile (`< 1024px`)** phát sinh bất tiện lớn do quy tắc cũ xếp bảng chi tiết xuống cuối trang (bên dưới 25 dòng danh sách và phân trang), khiến người dùng phải cuộn hết trang xuống dưới để xem chi tiết rồi cuộn ngược lên đầu mỗi lần chuyển sang khách hàng khác.

Owner chốt hai quyết định cho gói `#302`:
1. **Mẫu trải nghiệm Mobile (`< 1024px`):** **Bottom Sheet trượt từ dưới lên (`~88dvh`, bo góc trên `rounded-t-md`) + thanh điều hướng `‹ Trước` · `vị trí / tổng` · `Sau ›` dính đáy** để lướt nhanh bản ghi kế tiếp mà không đóng sheet; đóng sheet quay lại đúng vị trí cuộn cũ của danh sách; **Website/Desktop (`>= 1024px`) giữ nguyên 100%**.
2. **Phạm vi thực hiện:** Cập nhật chuẩn thiết kế UI (`UI-STANDARD.md` Doc `3.3` §0/§10/§14 và `UI-ACCEPTANCE-CHECKLIST.md` Doc `1.3` `N8.3`), dựng thành phần dùng chung `ResponsiveDetailPanel`, triển khai chuẩn trước trên `/m1/khach-hang` để Owner nghiệm thu trước khi nhân bản sang 8 màn danh sách–chi tiết còn lại.

---

## 2. KẾT QUẢ THỰC HIỆN

1. **Cập nhật chuẩn UI & bảng kiểm (bảo toàn 100% lịch sử sửa đổi):**
   - Đọc toàn phần chuẩn giao diện (`619` dòng) và bảng kiểm 60 tiêu chí (`179` dòng), lập bảng kiểm nghiệm thu riêng trước khi sửa mã.
   - Cập nhật đồng bộ §0, §10, §14 của `UI-STANDARD.md` (Doc Version `3.2` → `3.3`) và mục `N8.3` của `UI-ACCEPTANCE-CHECKLIST.md` (Doc Version `1.2` → `1.3`), giữ nguyên văn toàn bộ dòng cũ trong bảng lịch sử; các cổng bảo toàn điều khoản (`test:standard-clause-count`, `test:clause-count`) đều đạt.
2. **Dựng thành phần dùng chung `ResponsiveDetailPanel`:**
   - Từ `1024px` trở lên (`lg:`): giữ nguyên 100% bố cục 2 cột cạnh nhau với panel bám dính (`sticky top-4`), 0 thay đổi giao diện Desktop.
   - Dưới `1024px` (Mobile / Tablet dọc): mở Bottom Sheet (`max-h-[88dvh]`, bo góc trên `6px` theo chuẩn §1, 0 `rounded-xl`/`rounded-2xl`), hero cam cố định đỉnh, thân chi tiết cuộn độc lập (tự cuộn về đầu khi đổi bản ghi), thanh `‹ Trước` / `Sau ›` dính đáy che gọn thanh điều hướng mobile, khoá cuộn nền không làm nhảy vị trí cuộn danh sách, và mọi hộp thoại con (`Chuyển Sale`, `Xác nhận Xóa`...) luôn nổi phía trên Bottom Sheet.
3. **Tích hợp trên `/m1/khach-hang`:**
   - Giữ nguyên toàn bộ thông tin, nút thao tác và hành vi bấm lại dòng để đóng.
   - Bổ sung bảo vệ thứ tự tải chi tiết khi bấm `Sau ›` liên tiếp nhanh và tự đồng bộ trang danh sách khi lướt vượt qua 25 dòng/trang.

---

## 3. BẰNG CHỨNG KIỂM THỬ THỰC TẾ TRÊN MÔI TRƯỜNG THỬ

Chạy trên bản dựng production cục bộ bằng trình duyệt Chromium thật ở 3 kích thước màn hình (**8/8 PASS · 0 FAIL**, đã đối chiếu trực tiếp 7 ảnh chụp và xác nhận 0 tồn dư dữ liệu thử):

| Mã | Hạng mục kiểm thử | Kết quả |
|---|---|---|
| **M1** | Desktop `1440×900` — bảo toàn 2 cột, 0 mobile sheet, đầu bảng cam ghim cố định (`0px` lệch), không tràn ngang | ✅ **PASS** |
| **M2** | Tablet ngang `lg` `1024×768` — giữ nguyên bố cục 2 cột Desktop, 0 mobile sheet, không tràn ngang | ✅ **PASS** |
| **M3** | Mobile `390×844` — danh sách không tràn ngang (`scrollWidth = 390`) | ✅ **PASS** |
| **M4** | Mobile `390×844` — chạm dòng giữa danh sách mở ngay Bottom Sheet `~88%` khung nhìn, bo góc `6px`, che gọn thanh đáy | ✅ **PASS** |
| **M5** | Mobile `390×844` — bấm `Sau ›` chuyển khách kế tiếp và tự cuộn đầu nội dung, bấm `‹ Trước` quay lại đúng khách cũ | ✅ **PASS** |
| **M6** | Mobile `390×844` — hộp thoại con `Chuyển Sale` nổi phía trên Bottom Sheet; bấm `Hủy` chỉ đóng hộp thoại, giữ nguyên Sheet | ✅ **PASS** |
| **M7** | Mobile `390×844` — đóng Sheet bằng nút `X` và bằng nền mờ đều giữ nguyên tuyệt đối vị trí cuộn của danh sách (0 nhảy lên đầu) | ✅ **PASS** |
| **DB0** | Đối chứng sạch CSDL thử sau kiểm thử (`7/7` bảng khớp tuyệt đối `SAU === TRƯỚC`, 0 tồn dư) | ✅ **PASS** |

- Kiểm tra biên dịch & cổng chất lượng: TypeScript `0` lỗi · Production build exit `0` · kiểm lớp Tailwind v4 & bo góc cấm = `0` vi phạm · toàn bộ cổng quản trị đạt.

---

## 4. GÓI BÀN GIAO NOTION & BƯỚC KẾ TIẾP

- **Đồng bộ Notion (`#302`):** Đã đóng gói bàn giao (`HANDOFF_PACKAGED`) cho chuẩn UI Responsive mới (`UI-STANDARD.md` Doc `3.3` §10/§14 · `UI-ACCEPTANCE-CHECKLIST.md` Doc `1.3` `N8.3`). Agent IDE không tự ghi `SYNCED_TO_NOTION`.
- **Còn mở / Chờ Owner quyết:**
  1. Xác nhận ưng ý mẫu Mobile Bottom Sheet trên `/m1/khach-hang` để nhân bản sang 8 màn danh sách–chi tiết còn lại (`san-pham`, `nhan-su`, `vi-tri`, `phong-ban`, `bao-gia`, `don-hang`, `giao-hang`, `kho-thanh-pham`).
  2. Lệnh duyệt đẩy kho mã riêng và triển khai bản cập nhật lên máy vận hành (máy vận hành hiện giữ nguyên `V1.00.370`).
