# BÁO CÁO R008-AG — HOÀN TẤT CODE ĐỢT VÁ 1: M0 PHÂN QUYỀN 390PX & PHƯƠNG ÁN 2A TRÊN M3 BÁO GIÁ · ĐƠN HÀNG (`#306`)

- **Số hiệu báo cáo:** `R008-AG`
- **Công cụ / Tác nhân:** Antigravity (`AG`) · Agent IDE
- **Ngày thực hiện:** `25/12/2026`
- **Mục Sổ Yêu Cầu Owner:** `#306` (`OWNER_LOCKED` · `HANDOFF_PACKAGED`)
- **Trạng thái môi trường:** Đã hoàn tất lập trình và kiểm thử cục bộ trên bản dựng thử nội bộ. **Chưa bump phiên bản, chưa đẩy kho mã riêng, chưa triển khai lên máy vận hành** (máy vận hành giữ nguyên bản `V1.00.371`). **Không nhân rộng sang 7 màn danh mục Nhóm B, không đổi lược đồ CSDL, không đổi phân quyền thật.**

---

## 1. PHẠM VI ĐỢT VÁ 1 ĐÃ HOÀN TẤT (THEO CHỈ ĐẠO SÁT VIỀN · TỐI ƯU KHÔNG GIAN · BO GÓC THANH MẢNH NHẸ)

| Hạng mục | Nội dung đã lập trình | Kết quả đo thực tế trên trình duyệt |
|---|---|---|
| **Thành phần dùng chung 2A (`ResponsiveDetailPanel`)** | Bổ sung chế độ `variant="fullscreen"` (Phương án 2A) cho màn `< 1024px` qua portal phủ kín trên thanh điều hướng đáy (có thanh `‹ Danh sách` dính đỉnh, thân cuộn riêng, dải thao tác chính dính đáy, giữ nguyên `scrollTop` & bộ lọc khi quay lại, vẫn để các hộp thoại/form con nổi lên trên); giữ nguyên 100% chế độ `variant="sheet"` của `/m1/khach-hang` | Hồi quy `/m1/khach-hang` `390×844` PASS; Báo Giá & Đơn Hàng 2A mở ngay lập tức, hit-test nút đỉnh/đáy 0 bị che |
| **M0 — Phân Quyền (`/m0/security`)** | (1) Đầu trang `390px` sát viền, gọn 1 dòng (`25px`), biểu tượng khiên `36×36px` (`shrink-0`) hết bẹp; (2) thêm dải ghim đỉnh trên `< 1280px` luôn báo rõ đang sửa quyền của ai kèm nút `Đổi người`; (3) sửa lỗi chữ *"bớt bớt"* → *"bỏ bớt"* tại 2 vị trí; (4) đưa `HopThoaiXacNhanQuyen` ra portal `z-[60]` và nâng `ThanhThayDoiChuaLuu` lên trên thanh điều hướng đáy mobile (`bottom-16 lg:bottom-0`) | `M0-390-HDR` PASS · `M0-390-3PATHS` PASS · Trên khung bàn phím ảo `390×480`: cả thanh nháp lẫn hộp thoại xác nhận 2 bước (`Huỷ Bỏ` · `Tôi Đã Xem Kỹ`) nổi trên thanh đáy, hit-test bấm được trực tiếp, huỷ 0 ghi |
| **M3 — Báo Giá (`/m3/bao-gia`)** | Sát viền (`edgeDelta=0px`, bỏ đệm thừa đầu trang); gộp ô tìm & pill lọc vào trong 1 thẻ bảng `rounded-md` thanh mảnh nhẹ; dựng đầu bảng cam gradient 3 chặng ghim kín trên `<tr>` + phân trang mặc định **25 dòng/trang**; chuẩn ngày **`DD/MM/YYYY`** toàn bảng và chi tiết; badge trạng thái 1 dòng (`22px`); áp Phương án **2A** trên `< 1024px` | Laptop `1280×720` mở 2 cột: 0 tràn ngang, cột `Ngày Tạo` `DD/MM/YYYY` hiện trọn không cắt mép; Mobile `390×844` mở ngay 2A & bấm `‹ Danh sách` giữ chính xác vị trí cuộn cũ |
| **M3 — Đơn Hàng (`/m3/don-hang`)** | Thay cụm tiêu đề + 2 thẻ KPI lớn + thanh lọc rời bằng đầu trang phẳng sát viền + 1 dải pill thống kê `rounded-md` gọn và thanh lọc trong thẻ bảng; dựng đầu bảng cam gradient ghim trên `<tr>` + phân trang mặc định **25 dòng/trang**; ẩn cột phụ trên mobile đạt `0px` tràn ngang bảng; bỏ cột tiến độ thanh toán `0%` chết (giữ ghi chú theo dõi ở Công Nợ trong chi tiết); sửa lặp ký hiệu tiền; áp Phương án **2A** trên `< 1024px` | Laptop `1280×720` hiện ngay **8/8 dòng đơn** trên màn đầu (trước chỉ ~1,5 dòng); Mobile `390×844` `tableOvf=0px`, dòng đầu ở `Y=295px` (trước ~740px); mở ngay 2A & nút `In Đơn Hàng` / chuyển trạng thái hit-test 0 bị che |

---

## 2. TỔNG HỢP BẰNG CHỨNG KIỂM CHỨNG

| Bộ kiểm | Kết quả | Mức bằng chứng |
|---|---:|---|
| Kiểm tra kiểu TypeScript (`tsc --noEmit`) & biên dịch production (`next build`) | **0 lỗi · 30/30 trang tĩnh** | `CODE_PROVEN` |
| Quét chuẩn UI (`rounded-xl/2xl`, lỗi chữ *"bớt bớt"*, cú pháp Tailwind v4) trên 6 tệp đã sửa | **0 vi phạm** | `CODE_PROVEN` |
| Kiểm thử trình duyệt thật Playwright Chromium đa kích thước (`1280×720`, `390×844`, `390×480` phím ảo) trên 4 màn (`/m3/bao-gia`, `/m3/don-hang`, `/m0/security`, hồi quy `/m1/khach-hang`) + soi mắt 7 ảnh nội bộ | **14/14 PASS · 0 lỗi JS** | `UI_PROVEN` |
| Đối chứng sạch CSDL nội bộ sau kiểm thử trình duyệt | **10/10 bảng 0 tồn dư** | `DB_PROVEN` |
| Hồi quy phân quyền M1→M3 (`test:m1-m3-quyen-pham-vi`) | **45/45 PASS** | `DB_PROVEN` |
| Hồi quy gói thay đổi & hoàn tác M0 (`test:goi-thay-doi`) | **34/34 PASS** | `DB_PROVEN` |

---

## 3. PHẠM VI CHƯA XÁC MINH & BƯỚC KẾ TIẾP

- **Chưa xác minh:** thiết bị vật lý thật (iPhone Safari iOS, Android Chrome) và sau đăng nhập trực tiếp trên máy vận hành (`DEBT-185`).
- **Chưa thực hiện:** chưa nhân rộng sang 7 màn danh mục Nhóm B, chưa bump phiên bản phát hành, chưa đẩy kho mã riêng và chưa triển khai lên máy vận hành.
- **Bước kế tiếp duy nhất (chờ Owner):** Owner xem 7 ảnh kiểm chứng thực tế Đợt vá 1 (hoặc bấm thử trên máy phát triển) rồi chốt duyệt để đóng gói bump phiên bản kế tiếp (`V1.00.372`) và triển khai lên máy vận hành, hoặc nêu điểm cần tinh chỉnh thêm trước khi phát hành.
