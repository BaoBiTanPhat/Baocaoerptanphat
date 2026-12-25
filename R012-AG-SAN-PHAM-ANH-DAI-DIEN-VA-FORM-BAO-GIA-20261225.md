# BÁO CÁO R012-AG — ĐỔI CỘT & ẢNH ĐẠI DIỆN SẢN PHẨM, NGƯỜI LIÊN HỆ & LỀ FORM TẠO BÁO GIÁ (`#310`)

- **Số hiệu báo cáo:** `R012-AG`
- **Công cụ / Tác nhân:** Antigravity (`AG`) · Agent IDE
- **Ngày thực hiện:** `25/12/2026`
- **Mục Sổ Yêu Cầu Owner:** `#310` (`OWNER_CONFIRMED` · `HANDOFF_PACKAGED`)
- **Trạng thái môi trường:** Đã lập trình và kiểm thử trên bản dựng thử cục bộ. **Chưa nâng phiên bản, chưa đẩy kho mã riêng, chưa triển khai lên máy vận hành** (máy vận hành giữ nguyên `V1.00.372`). **0 thay đổi lược đồ CSDL.**

---

## 1. TỔNG HỢP 3 HẠNG MỤC ĐÃ XỬ LÝ

| Hạng mục | Nội dung đã xử lý | Kết quả kiểm chứng |
|---|---|---|
| **M1 Sản Phẩm — Cột & chuẩn icon `History`** | Đổi thứ tự cột cả đầu bảng và dữ liệu sang **Mã SP → Nhóm → Tên Sản Phẩm → Khách Hàng**; ghi nhận mẫu hiệu ứng icon `History` sáng nổi khi rê chuột theo từng dòng vào `docs/UI-STANDARD.md §20.6` (Doc `3.5`) | Khớp 4/4 cột; cổng đếm mục chuẩn giao diện PASS |
| **M1 Sản Phẩm — Ảnh đại diện & tải/thay ảnh** | Hiển thị ảnh đại diện thu nhỏ (`hinh_anh[0]`) trong cả bảng lẫn chế độ Lưới (fallback ô 2 chữ cái khi không có ảnh hoặc lỗi tải). Hoàn thiện tải lên / thay thế / đặt ảnh đại diện / xoá tối đa 3 ảnh ở cả Form Thêm-Sửa và Panel chi tiết (nén gọn, kiểm quyền & phạm vi khách hàng, lọc định dạng ảnh an toàn, lưu trong cột `hinh_anh` sẵn có nên không mất ảnh khi triển khai lại) | Bảng & Lưới hiển thị ảnh thật; thử bổ sung & thay ảnh cập nhật thumbnail ngay lập tức không cần tải lại trang |
| **M3 Báo Giá — Người Liên Hệ & không gian Form** | Ẩn hoàn toàn trường `Người Liên Hệ` trước khi chọn khách; chọn khách tự điền liên hệ mặc định (bỏ rò mã chức vụ nội bộ) kèm nút **Thay đổi** (mở dropdown chỉ gồm liên hệ của khách đó) và **+ Thêm liên hệ** (lưu thật vào hồ sơ khách hàng qua action bảo vệ 4 lớp quyền + phạm vi, chọn ngay không mất bản nháp báo giá). Tối ưu lề Form Báo Giá từ `24/32px` về `16/16px` (`p-0` + `px-3 sm:px-4`) và thu gọn header/thẻ mục | Lề 2 bên `16/16px`; cả 4 nhóm mục hiện gọn trên 1 màn hình desktop; mobile `390px` `0px` tràn ngang |

---

## 2. BẰNG CHỨNG KIỂM CHỨNG

| Bộ kiểm | Kết quả | Mức bằng chứng |
|---|---:|---|
| TypeScript (`tsc --noEmit`), quét chuẩn CSS & `next build` | **0 lỗi · exit 0** | `CODE_PROVEN` |
| Trình duyệt thật Playwright — lượt TRƯỚC (mốc gốc) & lượt SAU (15 kiểm tra chức năng + soi mắt 6 ảnh nội bộ + 0 lỗi JS) | **2/2 trước · 15/15 sau PASS** | `UI_PROVEN` |
| Đối chứng sạch CSDL thử sau kiểm thử | **6/6 bảng 0 tồn dư** | `DB_PROVEN` |
| Hồi quy phân quyền M1→M3 (`test:m1-m3-quyen-pham-vi`) | **45/45 PASS** | `DB_PROVEN` |
| Toàn bộ cổng quản trị (`test:gov-gates`) | **PASS** | `FILE_PROVEN` |

---

## 3. BƯỚC KẾ TIẾP

- Owner xem ảnh trước/sau (lưu nội bộ) để chốt duyệt nâng cấp phiên bản kế tiếp (`V1.00.373`) lên máy vận hành, hoặc nêu điểm cần tinh chỉnh thêm.
