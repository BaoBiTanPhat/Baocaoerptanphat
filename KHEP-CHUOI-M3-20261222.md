# M3 · Khép chuỗi Báo Giá → Đơn Hàng · 22/12/2026

> **Bản công khai đã lọc** từ bản nội bộ `docs/reports/KHEP-CHUOI-M3-20261222.md` (đã lược mã commit kho riêng, vân tay bản dựng và các số liệu đếm/số tiền nội bộ theo `GOV-PUBLIC-SAFE-001`).

## 1. Phạm vi đã chốt trước khi sửa (`#296`)
- Căn cứ Sổ `#296` (*«ok em làm đi em»*), tiếp nối `#287` và `#292`–`#295`: hoàn thiện chuỗi Bán Hàng M3 trên máy phát triển, tích hợp in Đơn Hàng đã duyệt (`DEBT-212`), khép phần quyền ngừng quy trình & người thao tác (`DEBT-176`, `DEBT-210`), xử lý thiếu người phụ trách không tự gán mặc định (`DEBT-046`), kiểm thử xuyên suốt và lập hồ sơ đề nghị duyệt phát hành trước khi mở M4 và Tính Giá.
- Chỉ thực hiện trên máy phát triển và bản sao CSDL thử độc lập; **chưa triển khai lên máy vận hành**, chưa bump phiên bản (`V1.00.371`), không sửa ngầm dữ liệu lịch sử.

## 2. Kết quả triển khai trên máy phát triển

| Hạng mục | Kết quả |
|---|---|
| **In Đơn Hàng (`DEBT-212`)** | Tích hợp mẫu Đơn Hàng thuần tiếng Việt đã duyệt vào chi tiết Đơn Hàng (nút máy in cạnh Sửa); kiểm quyền theo màn và phạm vi khách ở máy chủ; chống ghi đè khi chuyển mẫu; không lộ giá vốn hay mã báo giá nguồn cho tài khoản chỉ xem đơn; giữ dấu nhắc «không gửi» cho đơn nháp/huỷ; thuế giữ «Theo hóa đơn» |
| **Quyền & lịch sử quy trình (`DEBT-176`, `DEBT-210`)** | Khi ngừng quy trình cho phép xác nhận thu hồi quyền đang cấp, chặn thừa hưởng sai khi thay mã quy trình, giữ chặn xoá quy trình đang chạy; ghi đúng người thao tác từ phiên đăng nhập thay cho «system» |
| **Người phụ trách (`DEBT-046`, `#287`)** | Ngừng tự gán mặc định người số 1 khi thiếu phụ trách; phân biệt nhân viên và tài khoản (có nhãn khi chưa có tài khoản, không tự cấp quyền); yêu cầu xác nhận khi người phụ trách báo giá cũ đã nghỉ |
| **Kiểm thử xuyên suốt Báo Giá → Đơn Hàng → In** | Chạy thật trên Chrome (Playwright) + Next.js bản build + MariaDB tách riêng: tạo nháp → gửi → chấp nhận → duyệt → in Báo Giá → tạo Đơn Hàng → xác nhận → lưu trên màn 390 px → in Đơn Hàng, đối chiếu trực tiếp trạng thái CSDL `confirmed` và bản PDF A4 (cả bản 5 dòng 1 trang và 30 dòng 3 trang lặp đầu bảng) |

## 3. Bằng chứng kiểm thử nội bộ

| Bộ kiểm | Kết quả |
|---|---|
| Bản in & định tuyến biểu mẫu | `test:ban-in-bao-gia` **103/103** · `test:ban-in-don-hang` & `test:don-hang-ma-khach` PASS · `form-output-registry` **98/98** · `form-output-dispatch` **31/31** · `form-output-m3` **66/66** · bảo vệ nội dung trình duyệt **8/8** |
| Cổng nghiệp vụ M3 | `test:m3-gates` (10 nhóm, gồm duyệt giá **51/51**, chặn tạo đơn từ báo giá chưa duyệt **11/11**, quy trình **57/57**, hoàn thiện Đơn Hàng **35/35**) · `test:mot-bao-gia-mot-don` **18/18** · `test:bao-xanh-gia` **18/18** · `test:san-pham-bao-gia` **26/26** |
| Quy trình & phân quyền | `test:quy-trinh-mach-lac` **21/21** · `test:quyen-so-do-quy-trinh` **8/8** · `test:hanh-dong-chua-ho-tro` **20/20** · `test:cong-ghi-quyen` PASS |
| Biên dịch & vận hành | `tsc --noEmit` 0 lỗi · `npm run build` **30/30 trang tĩnh** · `test:van-tay-ban-dung` **52/52** · không phát sinh lỗi ESLint mới so với mốc nền |

## 4. Điều kiện trước và sau phát hành lên máy vận hành
1. **Chờ Owner duyệt** phát hành gói M3 và mở kiểm chỉ đọc trên máy vận hành (`DEBT-185` còn mở — cần cập nhật mật khẩu quản trị VPS mới vào sổ bí mật nội bộ).
2. **Trước triển khai:** đối chiếu lược đồ & dữ liệu thực tế (gói không có migration), chạy quy trình tăng phiên bản chính thức (`npm run release:bump`), sao lưu và xác nhận điểm lùi.
3. **Sau triển khai:** kiểm phiên bản, vân tay bản dựng, đăng nhập, quyền tối thiểu, xem/in chứng từ có sẵn và nhật ký; không tạo chứng từ thử trên máy vận hành.
4. **Sau khi chốt chặng M3 mới chuyển sang M4** theo thứ tự `#287`.

## 5. Gói bàn giao Notion · `HANDOFF_PACKAGED`

| Mục | Nội dung |
|---|---|
| Sổ · mốc · nguyên văn | `#296` · 22/12/2026 11:48 +07 · *«ok em làm đi em»* |
| Phân loại & phạm vi | `DECISION` · `OWNER_CONFIRMED` · hoàn thiện M3 trên máy phát triển, kiểm thử xuyên suốt và trình duyệt phát hành. Không phải lệnh triển khai trực tiếp. |
| Khu vực đích & bằng chứng | Tài liệu nghiệp vụ M3 Bán Hàng (mã trang đích CHƯA XÁC ĐỊNH) · `V1.00.371` · CODE + DB + UI + RUNTIME nội bộ; chưa xác minh trên máy vận hành hay đồng bộ Notion. |

```text
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   Tích hợp in Đơn Hàng đã duyệt (DEBT-212), siết quyền ngừng quy trình và lưu người thao tác (DEBT-176, DEBT-210), bỏ gán mặc định phụ trách (DEBT-046), kiểm thử xuyên suốt Báo Giá → Đơn Hàng → In trên máy phát triển.
2. PHẠM VI
   ĐỤNG mã M0, M1, M3, đầu ra biểu mẫu, kiểm thử, sổ và tài liệu trên máy phát triển + bản sao CSDL thử.
   KHÔNG ĐỤNG máy vận hành, dữ liệu vận hành, số phiên bản V1.00.371, 5 tệp luật, M4 và Tính Giá.
3. BẰNG CHỨNG
   CODE, DB, UI, RUNTIME và FILE_PROVEN nội bộ theo bảng mục 3 (test:m3-gates 10 nhóm, bản in 103/103, form-output 98/31/66/8, tsc 0 lỗi, build 30/30 trang, Chrome 3 cỡ màn hình).
4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #296 và cập nhật tiến độ #287.
5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · commit chính commit đưa tệp này lên (tệp không tự chứa mã của mình — sổ #253 · #283) · file KHEP-CHUOI-M3-20261222.md
6. CÒN SÓT / CHƯA LÀM
   Kiểm vận hành, phát hành gói M3, sau đó sang M4 rồi Tính Giá. DEBT-185 và DEBT-208 còn mở; lỗi ESLint có sẵn từ mốc cũ chưa tăng thêm.
7. ĐANG CHỜ OWNER
   Cập nhật mật khẩu quản trị VPS vào sổ bí mật nội bộ (DEBT-185) và duyệt kiểm chỉ đọc điều kiện phát hành M3.
8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Kiểm chỉ đọc điều kiện phát hành gói M3 trên máy vận hành sau khi Owner duyệt.
9. CHƯA XÁC MINH ĐƯỢC
   Máy vận hành, bản in giấy, điện thoại vật lý và đồng bộ Notion chưa đo trong đợt này.
10. TRẠNG THÁI CHUNG
   [x] PROVISIONAL — đã kiểm đầy đủ tại máy phát triển, chờ duyệt và kiểm vận hành.
11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   CÓ. Đã đọc lại phạm vi #296, #287, sổ nợ, path-registry, tool-entrypoints, UI-STANDARD.md, bảng nghiệm thu và AGENTS.md.
═══════════════════════════════════════════
```
