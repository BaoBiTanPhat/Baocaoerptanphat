# BÁO CÁO R013-AG — TRIỂN KHAI CHÍNH THỨC `V1.00.373`, NÂNG CHUẨN UI DOC `3.6` (67 TIÊU CHÍ) & BỘ LUẬT `V3.5` (`#311`)

- **Số hiệu báo cáo:** `R013-AG` (nối tiếp `R012-AG`)
- **Công cụ / Tác nhân:** Antigravity (`AG`) · Agent IDE
- **Ngày thực hiện:** `25/12/2026`
- **Mục Sổ Yêu Cầu Owner:** `#311` (`OWNER_LOCKED` · `HANDOFF_PACKAGED`) — Owner duyệt triển khai bản nâng cấp và yêu cầu cập nhật đầy đủ bộ tiêu chí giao diện, bộ luật quản trị, nhật ký thay đổi và lịch sử.
- **Nội dung gói:** (1) Sản Phẩm (thứ tự 4 cột mới + ảnh đại diện thu nhỏ + tải lên/thay/xoá tối đa 3 ảnh) và Form Báo Giá (ẩn Người Liên Hệ khi chưa chọn khách + tự điền mặc định + dropdown đổi + Thêm Nhanh Liên Hệ + sát viền) từ `#310` (`R012-AG`); (2) Nâng chuẩn giao diện lên Doc `3.6` và bộ nghiệm thu lên **67 tiêu chí** (`Doc 1.5`); (3) Nâng đồng bộ 5 tệp bộ luật quản trị lên **`V3.5`**; (4) Triển khai **`V1.00.373`** lên máy vận hành.

---

## 1. NÂNG CHUẨN GIAO DIỆN & BỘ LUẬT QUẢN TRỊ

| Hạng mục | Nội dung cập nhật | Kiểm chứng |
|---|---|---|
| Chuẩn giao diện (`UI-STANDARD.md` Doc `3.5 → 3.6`) | Chuẩn hoá lề thân Form Sheet sát viền (`12px` mobile / `16px` desktop), quy tắc trường con phụ thuộc đối tượng cha (ẩn khi chưa chọn cha, tự điền mặc định, đổi hoặc thêm nhanh đúng phạm vi cha), ảnh đại diện sản phẩm thu nhỏ kèm dự phòng 2 chữ cái đầu & đồng bộ tức thời khi cập nhật ảnh; giữ nguyên văn toàn bộ lịch sử sửa đổi | Đạt cổng đếm mục chuẩn (`23` mục · `47` heading) |
| Bộ nghiệm thu giao diện (`UI-ACCEPTANCE-CHECKLIST.md` Doc `1.4 → 1.5`) | Nâng từ `65 → 67 tiêu chí` (thêm `N5.7` và `N7.6`), đồng bộ chỉ mục và bảng nguồn chuẩn | Đạt cổng bảo toàn điều khoản (`441 ≥ 436`) |
| Bộ luật quản trị đa công cụ (`V3.4 → V3.5`) | Đồng bộ từng byte cả 5 bản cửa vào Tier 0 (`20.131 / 24.000 byte`), gỡ con số cứng *"60 tiêu chí"* về trỏ động theo nguyên tắc tách luật khỏi trạng thái (`§B`), bảo toàn 100% nguyên văn 7 khối niêm phong V3.3 ở Tầng 1 và ghi đủ lịch sử nâng cấp `3.4 → 3.5` | `check:governance` OK · `test:phan-tang-luat` **13/13** · selftest **6/6** · `test:mot-nguon-luat` **17/17** · `test:version-policy` **37/37** |

---

## 2. CHUỖI PHÁT HÀNH & TRIỂN KHAI `V1.00.373`

| Bước | Kết quả |
|---|---|
| Nâng phiên bản & CHANGELOG | `V1.00.372 → V1.00.373`, sinh lại nhật ký thay đổi đủ `340` mục; cổng trước commit xác nhận tăng đúng 1 bậc |
| Tiền kiểm lược đồ | Phần thay đổi gồm giao diện, action nghiệp vụ dùng bảng/cột sẵn có, tài liệu và tệp phiên bản: **0** tệp di trú/SQL, **0** thay đổi thư viện ⇒ **không cần DDL** |
| Sao lưu trước phát hành | Sao lưu CSDL (kiểm toàn vẹn nén PASS) + sao lưu thư mục chạy `V1.00.372` |
| Di trú & kiểm chứng | Đủ các bộ kiểm chứng lược đồ đạt (0 lỗi nghiêm trọng); tiền kiểm phát hành và nạp dữ liệu phát hành đạt |
| Build & kích hoạt | Build production standalone, tiến trình ứng dụng chạy ổn định (`0` khởi động lại), áp cấu hình chặn bộ nhớ đệm Nginx |
| Tuyến trọng yếu | **10/10 xanh** (`/` · `/auth/login` · `/m0/security` · `/m1/khach-hang` · `/m1/san-pham` · `/m3/bao-gia` · `/m3/don-hang` · `/m6` · `/m7` · `/mc`) |

---

## 3. KIỂM CHỨNG ĐỘC LẬP SAU TRIỂN KHAI

| Bộ kiểm | Kết quả | Mức bằng chứng |
|---|---:|---|
| Định danh phát hành (kho mã ≡ máy vận hành, vân tay bản dựng khớp tệp đang chạy theo hợp đồng `VT-2`) | **6 PASS / 0 FAIL** | `RUNTIME_PROVEN` |
| Trang đăng nhập công khai: mã trạng thái, chặn bộ nhớ đệm, số phiên bản | `200` · `no-store` · hiển thị `V1.00.373`, không còn `V1.00.372` | `RUNTIME_PROVEN` |
| Trình duyệt thật desktop (`1440×900`) + mobile (`390×844`) | Chân trang hiển thị *"Version V1.00.373"* | `UI_PROVEN` (trang đăng nhập) |

---

## 4. ĐƯỜNG QUAY LUI & GIỚI HẠN XÁC MINH

- **Đường quay lui:** quay về mốc `V1.00.372` từ thư mục chạy dự phòng; không cần khôi phục CSDL vì không có thay đổi lược đồ.
- **Chưa xác minh:** giao diện sau đăng nhập trên máy vận hành và trình duyệt trên thiết bị vật lý thật (iPhone Safari / Android Chrome) — Owner kiểm trực tiếp.
- **Mã commit công khai:** xem trực tiếp trên lịch sử kho báo cáo công khai `Baocaoerptanphat`.
