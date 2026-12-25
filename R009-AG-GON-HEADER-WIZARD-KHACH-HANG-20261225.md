# BÁO CÁO R009-AG — GỌN HEADER & SÁT VIỀN FORM NHẬP LIỆU KHÁCH HÀNG (`#307`)

- **Số hiệu báo cáo:** `R009-AG`
- **Công cụ / Tác nhân:** Antigravity (`AG`) · Agent IDE
- **Ngày thực hiện:** `25/12/2026`
- **Mục Sổ Yêu Cầu Owner:** `#307` (`OWNER_CONFIRMED` · `HANDOFF_PACKAGED`)
- **Trạng thái môi trường:** Đã sửa và kiểm thử trên bản dựng thử nội bộ. **Chưa bump phiên bản, chưa đẩy kho mã riêng, chưa triển khai lên máy vận hành** (máy vận hành giữ nguyên `V1.00.371`).

---

## 1. ĐỐI CHIẾU ĐIỂM OWNER KHOANH ĐỎ

| # | Ghi chú Owner | Đã xử lý | Số đo trước → sau |
|---|---|---|---|
| 1 | Header quá lớn, thô, khó đọc — ẩn mô tả, bước và tiêu đề cần hài hoà | Ẩn dòng mô tả; gộp tiêu đề + thanh 3 bước + nút đóng thành một dải mảnh (số bước đặt cạnh nhãn, đường nối mảnh, bo góc nhẹ); bỏ dải trắng thừa dưới header | Chiều cao header: desktop **138px → 50px**, mobile **128px → 84px** |
| 2 | Chưa tối ưu không gian, lề quá dày, chưa đúng chuẩn đã chốt | Bỏ lề cộng dồn giữa mép khung và thẻ mục (theo chuẩn giao diện §4); khoảng cách giữa các thẻ mục gọn hơn; header sát mép khung | Lề thẻ mục: desktop **24px → 16px**, mobile **24px → 12px** |

## 2. PHẠM VI

- Chỉ sửa 2 tệp giao diện của form Wizard Khách Hàng (khung bố cục wizard chỉ có form này dùng).
- **Không** đổi trường dữ liệu, kiểm tra hợp lệ, logic lưu, phân quyền, lược đồ CSDL; **không** đổi màn danh sách Khách Hàng; **không** đổi thành phần thẻ mục dùng chung.

## 3. BẰNG CHỨNG

| Bộ kiểm | Kết quả | Mức bằng chứng |
|---|---:|---|
| Kiểm tra kiểu TypeScript & biên dịch production | 0 lỗi · exit 0 | `CODE_PROVEN` |
| Trình duyệt thật — lượt TRƯỚC (đo mốc gốc, 2 kích thước) | 6/6 PASS | `UI_PROVEN` |
| Trình duyệt thật — lượt SAU (`1440×900`, `390×844`: không tràn ngang, ẩn mô tả, header gọn, lề ≤ 16px, đủ 3 bước, header ghim khi cuộn, 0 lỗi JS) | **14/14 PASS** | `UI_PROVEN` |
| Đối chứng sạch CSDL nội bộ sau kiểm thử | 5/5 bảng 0 tồn dư | `DB_PROVEN` |

> Lượt SAU đầu tiên 13/14 do phép đo lề trái tính cả 1px viền khung; đã sửa phép đo (không sửa giao diện để lách) và chạy lại đạt 14/14.

## 4. BƯỚC KẾ TIẾP

- Owner xem ảnh trước/sau (lưu nội bộ) và chốt duyệt, hoặc nêu điểm cần chỉnh.
- Khi duyệt: gộp cùng Đợt vá 1 (`R008-AG`) thành bản phát hành kế tiếp rồi triển khai lên máy vận hành.
