# Duyệt mẫu Báo Giá và xem trước Đơn Hàng · 22/12/2026

> **Bản công khai đã lọc** từ bản nội bộ `docs/reports/DUYET-BAN-IN-BAO-GIA-20261222.md` (lược mã commit kho riêng và các số tiền chi tiết theo `GOV-PUBLIC-SAFE-001`).
> Cập nhật sau `#293`–`#295`: đã duyệt Đơn Hàng và bỏ dòng phụ đề tiếng Anh — xem [`TIEU-DE-BIEU-MAU-TIENG-VIET-20261222.md`](TIEU-DE-BIEU-MAU-TIENG-VIET-20261222.md).

## 1. Mốc duyệt Báo Giá (`#292`)
- Owner đã duyệt bằng mắt mẫu Báo Giá màu 5 sản phẩm sau khi bỏ hậu tố ở dòng tổng (`#289`), chốt mốc Sổ `#292` (*«ok em anh thấy rồi đạt»*).
- Giữ nguyên mẫu Báo Giá đã duyệt làm chuẩn bố cục cho mẫu Đơn Hàng minh hoạ.

## 2. Dựng bản xem trước Đơn Hàng theo `#287`
- Dùng dữ liệu minh hoạ (5 dòng sản phẩm trích từ phương án mẫu, tên khách rút gọn, địa chỉ giao ví dụ — không dùng số liệu đơn thật, không hiện khoá nội bộ hay giá vốn).
- Giữ đồng bộ với Báo Giá đã duyệt: logo ngang gốc sắc nét, dải tiêu đề cam đậm, dòng xen màu trắng/cam nhạt, hình túi mờ toàn trang, cột Ghi Chú, chỉ 1 mức giá đã chốt cho mỗi sản phẩm đặt.
- Dòng thuế giữ «Theo hóa đơn», 2 ô ký tay («Người lập đơn» và «Khách hàng xác nhận»), không tự thêm tỷ lệ VAT hay điều khoản thanh toán ngoài phạm vi duyệt.
- Kết quả kiểm hình ảnh A4: đối chiếu đủ 5 phép nhân và tổng khớp 100%, thu gọn khoảng cách để gói trọn trong **1 trang A4** không tràn ngang, kiểm ảnh PNG trích xuất trực tiếp từ PDF màu. Chưa tích hợp mở in vào ứng dụng cho tới khi Owner duyệt riêng.

## 3. Gói bàn giao Notion · `HANDOFF_PACKAGED`

| Mục và mốc | Nguyên văn | Phạm vi và giới hạn | Đích | Bằng chứng và điều chưa xác minh |
|---|---|---|---|---|
| `#292` · 22/12/2026 10:33 +07 | *«ok em anh thấy rồi đạt»* | Duyệt mẫu màu Báo Giá sau `#289`. Không suy thành duyệt Đơn Hàng hoặc lệnh triển khai. | M3 · mẫu Báo Giá (trang đích CHƯA XÁC ĐỊNH) | `FILE_PROVEN` + duyệt bằng mắt của Owner trên mẫu minh hoạ (`V1.00.371`). Chưa kiểm máy vận hành hay bản in giấy. |

```text
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   Ghi nhận duyệt mẫu Báo Giá (#292) và dựng riêng bản xem trước Đơn Hàng minh họa khổ A4 (1 trang) theo #287.
2. PHẠM VI
   ĐỤNG sổ, chỉ mục, nhật ký và bộ xem trước minh họa.
   KHÔNG ĐỤNG mẫu Báo Giá đã duyệt, mã ERP, phiên bản V1.00.371, CSDL và máy vận hành.
3. BẰNG CHỨNG
   FILE_PROVEN: đối chiếu bản Báo Giá đã duyệt; Đơn Hàng minh họa 5 dòng khớp phép tính, PDF A4 1 trang và ảnh màu không tràn lề.
4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #292, đã đóng gói bàn giao Notion.
5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · commit chính commit đưa tệp này lên (tệp không tự chứa mã của mình — sổ #253 · #283) · file DUYET-BAN-IN-BAO-GIA-20261222.md
6. CÒN SÓT / CHƯA LÀM
   DEBT-152 đã qua khâu duyệt bố cục, còn xác minh sau triển khai; mẫu Đơn Hàng chờ duyệt trước khi tích hợp.
7. ĐANG CHỜ OWNER
   Duyệt riêng bản Đơn Hàng minh họa trước khi tích hợp (đã hoàn tất ở báo cáo TIEU-DE-BIEU-MAU-TIENG-VIET-20261222.md).
8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Đối chiếu phản hồi của Owner về mẫu Đơn Hàng minh họa.
9. CHƯA XÁC MINH ĐƯỢC
   Chưa đo in giấy thực tế hoặc in từ dữ liệu máy vận hành; mẫu Đơn Hàng lúc này là bản xem trước độc lập.
10. TRẠNG THÁI CHUNG
   [x] PASS — đã ghi duyệt Báo Giá và kiểm bản xem trước Đơn Hàng trong phạm vi tài liệu.
11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   KHÔNG trong lượt ghi duyệt. Đã đối chiếu sổ #135–136, #287, #289, #292, DEBT-152 và bộ biểu mẫu tham khảo.
═══════════════════════════════════════════
```
