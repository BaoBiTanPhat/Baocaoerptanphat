# Tiêu đề biểu mẫu tiếng Việt · 22/12/2026

> **Bản công khai đã lọc** từ bản nội bộ `docs/reports/TIEU-DE-BIEU-MAU-TIENG-VIET-20261222.md` (lược mã commit kho riêng và giá trị tiền mẫu theo `GOV-PUBLIC-SAFE-001`).

## 1. Phạm vi và tiêu chí chốt trước khi sửa (`#293`–`#295`)
- Owner duyệt bố cục Đơn Hàng (`#293` *«đơn hàng ok luôn em»*) kèm yêu cầu bỏ phụ đề tiếng Anh lặp tên chứng từ như *Sales Order* (`#294`) và áp thống nhất cho toàn bộ biểu mẫu khác (`#295`).
- Không dịch tự động tên riêng, thương hiệu, địa chỉ hay dữ liệu nhập; không thay đổi cách tính tiền, quyền, quy trình, CSDL hay số phiên bản `V1.00.371`.

## 2. Kết quả rà soát & cập nhật toàn bộ biểu mẫu

| Mẫu biểu | Thay đổi thực hiện | Đối chiếu hiển thị |
|---|---|---|
| **Đơn Hàng** | Bỏ dòng «Sales Order», giữ «ĐƠN HÀNG» nối thẳng số đơn | Vẫn trọn 1 trang A4 (5 sản phẩm minh hoạ, 2 ô ký), giữ nguyên logo, dải cam, hình mờ |
| **Báo Giá** | Bỏ dòng «Quotation» ở cả bản in chính lẫn 5 bản minh hoạ, không để dòng trắng thừa | Đối chiếu 12 trang PDF so với mốc `#292`: khối tổng gọn hơn (nằm trọn trang 1 với mẫu 5 sản phẩm) |
| **Phiếu Giao Hàng** (mẫu HTML tham khảo) | Bỏ dòng «Delivery Note» và thống nhất nhãn vai trò «Kinh doanh» | Giữ nguyên cấu trúc và dữ liệu mẫu |
| **Lệnh Sản Xuất · Phiếu Điều In · Nghiệm Thu · Đối Chiếu Công Nợ** | Đã rà 4 bộ dựng còn lại | Không có phụ đề tiếng Anh dư thừa cần gỡ |

## 3. Bằng chứng kiểm thử
- Kiểm ngược trước khi sửa bắt đúng toàn bộ các dòng dịch cũ; giữ bài kiểm lịch sử trong mã kiểm thử.
- `npm run test:ban-in-bao-gia`: **103/103 PASS** (gồm kiểm không xoá nhầm từ tiếng Anh thuộc dữ liệu nhập).
- `form-output-registry.test.ts`: **84/84 PASS** · `form-output-dispatch.test.ts`: **25/25 PASS**.
- Đã kiểm văn bản kết xuất trong Chrome trên 7 tệp HTML tham khảo và 3 bản mẫu công khai; xem đủ 12 trang PDF Báo Giá và 1 trang PDF Đơn Hàng; TypeScript 0 lỗi, `npm run build` đạt **30/30 trang tĩnh**.

## 4. Gói bàn giao Notion · `HANDOFF_PACKAGED`

| Mốc nhận tại IDE | Nguyên văn | Phạm vi và giới hạn | Đích & bằng chứng |
|---|---|---|---|
| `#293` · 22/12/2026 10:59 +07 | *«đơn hàng ok luôn em»* | Duyệt bố cục Đơn Hàng sau chỉnh `#294`; không suy lệnh triển khai hay đổi tính tiền | M3 · Đơn Hàng (trang đích CHƯA XÁC ĐỊNH) · FILE + UI mẫu |
| `#294` · 22/12/2026 10:59 +07 | *«chỉ là các chữ tiến anh như sales order nó bị dư thừa , không phải song ngữ , không phải tiếng anh…»* | Bỏ phụ đề tiếng Anh, giữ nguyên phần còn lại | M3 · Đơn Hàng · PDF và ảnh màu đối chiếu |
| `#295` · 22/12/2026 10:59 +07 | *«các form khác cũng tương tự nha em»* | Tiêu đề mọi biểu mẫu ERP chỉ dùng tiếng Việt; giữ tên riêng, thương hiệu và mã | Chuẩn biểu mẫu · CODE (5 bộ dựng) + UI mẫu (`V1.00.371`) |

```text
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   Ghi duyệt bố cục Đơn Hàng (#293), bỏ dòng phụ đề tiếng Anh lặp tên chứng từ trên Đơn Hàng, Báo Giá và các biểu mẫu liên quan (#294–#295), kết xuất đối chiếu ảnh màu.
2. PHẠM VI
   ĐỤNG mẫu in, nhãn trạng thái in, kiểm thử, sổ và tài liệu.
   KHÔNG ĐỤNG quyền, logic tính tiền, dữ liệu nghiệp vụ, số phiên bản V1.00.371 và máy vận hành.
3. BẰNG CHỨNG
   CODE: 103/103 (test:ban-in-bao-gia), 84/84 (form-output-registry), 25/25 (form-output-dispatch), tsc 0 lỗi, build 30/30 trang. UI_PROVEN: đã xem đối chiếu 13 trang PDF minh họa.
4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #293, #294, #295 (gói bàn giao Notion ở mục 4).
5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · commit chính commit đưa tệp này lên (tệp không tự chứa mã của mình — sổ #253 · #283) · file TIEU-DE-BIEU-MAU-TIENG-VIET-20261222.md
6. CÒN SÓT / CHƯA LÀM
   DEBT-152 còn xác minh sau triển khai; DEBT-212 tích hợp in Đơn Hàng vào ứng dụng (đã thực hiện tiếp ở báo cáo KHEP-CHUOI-M3-20261222.md).
7. ĐANG CHỜ OWNER
   Không còn câu hỏi về tiêu đề hoặc duyệt bố cục hai mẫu Báo Giá và Đơn Hàng.
8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Tích hợp mẫu Đơn Hàng đã duyệt vào luồng M3 trong gói #296.
9. CHƯA XÁC MINH ĐƯỢC
   Bản in giấy thực tế và máy vận hành chưa kiểm trong lượt chỉnh tiêu đề.
10. TRẠNG THÁI CHUNG
   [x] PASS — tiêu đề thuần tiếng Việt đã kiểm đầy đủ tại máy phát triển.
11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   KHÔNG trong lượt #293–#295. Đã đối chiếu sổ Owner, sổ nợ, danh mục mẫu, chuẩn giao diện và mốc đã duyệt.
═══════════════════════════════════════════
```
