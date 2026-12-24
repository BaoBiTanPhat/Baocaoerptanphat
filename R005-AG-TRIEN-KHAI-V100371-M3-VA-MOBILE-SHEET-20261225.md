# BÁO CÁO R005-AG — TRIỂN KHAI CHÍNH THỨC `V1.00.371` LÊN MÁY VẬN HÀNH (`#303`)

- **Số hiệu báo cáo:** `R005-AG`
- **Công cụ / Tác nhân:** Antigravity (`AG`) · Agent IDE
- **Ngày giờ triển khai:** `25/12/2026`
- **Mục Sổ Yêu Cầu Owner:** `#303` (`OWNER_LOCKED` · `HANDOFF_PACKAGED`)
- **Phiên bản vận hành:** Nâng từ `V1.00.370` lên **`V1.00.371`** — **`LIVE_VERIFIED` (`RUNTIME_PROVEN`)**

---

## 1. PHẠM VI GÓI PHÁT HÀNH `V1.00.371`

1. **Khép chuỗi Bán Hàng M3 (`#296`):** Báo giá → Đơn hàng → In Đơn Hàng dùng chung khung chuẩn tiếng Việt với Báo Giá, bỏ gán người phụ trách mặc định, ghi đúng người thao tác quy trình và cho phép thu hồi quyền ngừng.
2. **Siết phân quyền máy chủ lát M1→M3 (`#300` · `R002-AG`):** Ràng buộc chặt hành động × phạm vi dữ liệu đa vai trò (xem rộng không kéo theo sửa rộng), chặn người lập tự duyệt báo giá, bổ sung cổng phạm vi khách hàng cho các thao tác ghi M1/M3.
3. **Đóng `DEBT-162` trên phân quyền M0 (`#301` · `R003-AG`):** Đưa bảng «Quyền hành động theo vai trò» về đúng cơ chế nháp → xem trước TRƯỚC/SAU → xác nhận hai bước.
4. **Chuẩn hoá Mobile Detail Bottom Sheet trên `/m1/khach-hang` (`#302` · `R004-AG`):** Màn `< 1024px` mở Bottom Sheet trượt từ dưới lên (`~88dvh`, bo 6px) kèm thanh `‹ Trước` / `Sau ›` và giữ nguyên vị trí cuộn khi đóng; Website/Desktop (`>= 1024px`) giữ nguyên 100%.

---

## 2. KIỂM CHỨNG AN TOÀN, LƯỢC ĐỒ & DỮ LIỆU TRƯỚC KHI KÍCH HOẠT

- **Sao lưu & đường lùi:** Đã sao lưu toàn bộ CSDL (kiểm toàn vẹn gói nén đạt) và sao lưu thư mục chạy bản `V1.00.370` trước khi kéo mã mới; không có thay đổi lược đồ phá vỡ tương thích ngược.
- **Di trú & tương thích lược đồ:**
  - Chạy đủ 5 bộ di trú và 4 bộ kiểm chứng sau di trú: **đạt toàn bộ**.
  - Kiểm hợp đồng lược đồ (`preflight:schema`): **0 bảng thiếu · 0 cột thiếu · 0 cột bắt buộc bị kẹt** (tương thích hoàn toàn với `101` bảng trên máy vận hành; giữ lưu ý kỹ thuật 6 bảng dựng truy vấn động không kiểm tĩnh được).
- **Tiền kiểm & nạp dữ liệu phát hành:**
  - Tiền kiểm phụ thuộc, kết nối CSDL, bản sao lưu và chạy khô kịch bản nạp: **ĐẠT**.
  - Nạp dữ liệu bắt buộc và xác minh quyền chuyển trạng thái (`tt:%` đang hoạt động): **ĐẠT**.

---

## 3. XÁC MINH THỰC TẾ SAU TRIỂN KHAI (`RUNTIME_PROVEN`)

| Hạng mục xác minh | Kết quả đo trực tiếp |
|---|---|
| **Định danh phát hành & vân tay bản dựng (`VT-2`)** | **6 PASS / 0 FAIL** — kho mã và máy vận hành khớp tuyệt đối ở `V1.00.371`, vân tay hợp đồng `VT-2` khớp toàn bộ tệp đang chạy |
| **Tiến trình ứng dụng & Reverse Proxy** | Tiến trình ứng dụng trực tuyến (`0` lần khởi động lại ngoài ý muốn), cấu hình no-cache Nginx hợp lệ và đã nạp lại |
| **9 tuyến trọng yếu (`/`, `/auth/login`, `/m0/security`, `/m1/khach-hang`, `/m3/bao-gia`, `/m3/don-hang`, `/m6`, `/m7`, `/mc`)** | **9/9 lành mạnh** trên cả máy chủ nội bộ lẫn HTTPS công khai (`200` / `307` chuyển hướng đăng nhập, `0` lỗi `404`/`500`/`502`) |
| **Phản hồi trang đăng nhập HTTPS** | `HTTP 200 OK` · `Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate` · xác nhận hiển thị đúng phiên bản **`V1.00.371`** |

---

## 4. GÓI BÀN GIAO NOTION & BƯỚC KẾ TIẾP

- **Đồng bộ Notion (`#303`):** Đã đóng gói bàn giao (`HANDOFF_PACKAGED`) cập nhật mốc vận hành chính thức từ `V1.00.370` lên **`V1.00.371`**. Agent IDE không tự ghi `SYNCED_TO_NOTION`.
- **Còn mở / Bước kế tiếp:**
  1. Owner trải nghiệm trực tiếp bản **`V1.00.371`** trên điện thoại thật tại màn Khách Hàng (`/m1/khach-hang`) và luồng M3 để chốt việc nhân bản Mobile Bottom Sheet sang 8 màn danh sách–chi tiết còn lại.
  2. Xử lý `DEBT-185` qua kênh nội bộ nếu cần cập nhật thông tin đăng nhập quản trị trong sổ bí mật nội bộ (lượt triển khai này chỉ xác minh tới cổng HTTP + giao diện công khai `V1.00.371`, chưa thực hiện đăng nhập có phiên trực tiếp trên máy vận hành).
