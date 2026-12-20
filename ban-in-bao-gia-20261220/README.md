# BỘ DUYỆT BẢN IN BÁO GIÁ — LƯỢT 2 — 20/12/2026

> **Để làm gì:** Anh xem ảnh và duyệt bản in mới. Duyệt xong mới đưa lên máy vận hành và làm tiếp mẫu in Đơn Hàng.
> **Đây là lượt 2** của cùng một yêu cầu (Sổ Owner `#274`). Lượt 1 Anh khen **bố cục thân bảng**, rồi góp ý 5 điểm (Sổ `#277`–`#281`).
> **Cách dựng:** `npx tsx scripts/dung-ban-xem-thu-bao-gia.mjs --dot=ban-in-bao-gia-20261220`. Lệnh này gọi **đúng hàm** ứng dụng dùng khi in thật (`generateBaoGiaPrintHtml`), không chép lại.
> **Trạng thái:** đã sửa trên máy phát triển, **CHƯA** đưa lên máy vận hành. Bộ 11/09 vẫn giữ ở `ban-in-bao-gia-20260911/` để Anh so.

---

## Anh góp ý gì — bản mới làm thế nào

| Anh dặn | Bản mới |
|---|---|
| *«Cột chọn thay bằng ghi chú hợp lý hơn… chọn stick như thế chưa đúng»* | Bỏ hẳn khái niệm «chọn»: **không** còn cột Chọn, ô đánh dấu, dòng tô «đã chọn», hay câu mời đánh dấu. Cột cuối nay là **«Ghi Chú»**, in ghi chú của từng mức số lượng. Ghi chú chung của sản phẩm in trong ô tên sản phẩm. Phụ đề ô ký khách đổi thành «Đại diện khách hàng». |
| *«Dòng tiêu đề radian cam đậm hơn nữa»* | Hàng tiêu đề bảng là **dải cam chuyển sắc ĐẬM**, đi từ cam cháy `#C2410C` sang cam `#F97316`. Tệp PDF vẫn nhẹ: bản 20 dòng nặng **292 KB** (dải chuyển sắc kiểu cũ làm phình lên 1.339 KB). |
| *«phân tách giữa các dòng trắng và cam nhạt như thế dễ đọc rồi»* | Giữ **sọc trắng xen cam nhạt**: dòng 2, 4… của mỗi sản phẩm tô cam nhạt. In trắng đen vẫn thấy sọc: xem ảnh **số 6**. |
| *«logo cty sử dụng hình ảnh gốc được cung cấp để sắc nét hơn»* | Logo đầu trang là **logo ngang gốc** (3362×1119 điểm ảnh, cùng họ logo hợp đồng mẫu). Ảnh xem trước chụp nét gấp đôi. |
| *«một logo cty mờ toàn trang in giống như hợp đồng mẫu»* | **Hình túi mờ giữa mọi trang**, lấy đúng ảnh trong **bộ biểu mẫu Tân Phát 2.0** (`BM-KD-08` hợp đồng và `BM-KD-01` báo giá, bản màu). Hình nằm **dưới** chữ nên không che chữ nào. |

---

## Mở cái nào trước

**Xem nhanh:** mở tệp `.png` (ảnh liền một khổ, chụp ở chế độ in).
**Xem đúng như in ra giấy, có chỗ ngắt trang:** mở tệp `.pdf` (A4, lề 1,5 cm).

| # | Bản | Ảnh | PDF | Số trang | Cỡ PDF |
|---|---|---|---|---|---|
| 1 | **1 dòng**: báo giá ngắn nhất | [ảnh](01-minh-hoa-01-dong.png) | [PDF](01-minh-hoa-01-dong.pdf) | 1 | 273 KB |
| 2 | **5 dòng**: cỡ hay gặp, **xem bản này trước** | [ảnh](02-minh-hoa-05-dong.png) | [PDF](02-minh-hoa-05-dong.pdf) | 2 | 280 KB |
| 3 | **20 dòng**: soi chỗ ngắt trang | [ảnh](03-minh-hoa-20-dong.png) | [PDF](03-minh-hoa-20-dong.pdf) | 3 | 292 KB |
| 4 | **30 dòng**: báo giá dài | [ảnh](04-minh-hoa-30-dong.png) | [PDF](04-minh-hoa-30-dong.pdf) | 4 | 297 KB |
| 5 | **Bản NHÁP**: có dấu chống gửi nhầm | [ảnh](05-minh-hoa-ban-nhap-co-dau-chim.png) | [PDF](05-minh-hoa-ban-nhap-co-dau-chim.pdf) | 2 | 293 KB |
| 6 | **Xem khi in trắng đen**: bản 5 dòng chuyển sang thang xám | [ảnh](06-xem-in-trang-den-05-dong.png) | — | — | — |

> ⚠️ **Năm bản này dùng DỮ LIỆU BỊA, có dán nhãn** (dải vàng *«DỮ LIỆU MINH HOẠ — KHÔNG PHẢI BÁO GIÁ THẬT»*).
> - Dữ liệu bịa giống hình dạng dữ liệu thật: 1 đến 4 mức số lượng mỗi sản phẩm, có sản phẩm chưa nhập quy cách, dòng cuối là một tên rất dài.
> - Ghi chú trong cột Ghi Chú («Giao làm 2 đợt», «Giá tốt nhất / Đặt cọc 30%», «Mẫu duyệt màu trước khi in hàng loạt») cũng là **câu chữ bịa**. Lý do: trong dữ liệu hiện có, chưa sản phẩm và mức số lượng nào nhập ghi chú.
>
> Bản dựng từ **dữ liệu thật** nằm ở `docs/anh-kiem-thu/ban-in-bao-gia-20261220/` (git bỏ qua). Bản đó vừa **1 trang**.

---

## Agent tự soát từng trang PDF trước khi trình (Sổ `#276`)

Agent xem ảnh liền khổ, rồi **xem từng trang PDF** ở cả bản màu lẫn bản xám. Lượt này tìm ra **4 lỗi mà ảnh chụp màn hình không lộ**, đã sửa cả 4:

1. **Hình túi mờ che mất chữ giữa trang.** Bản nháp đầu đặt hình đè lên chữ với chế độ hoà trộn: ảnh chụp trông đẹp, nhưng khi xuất PDF, Chrome bỏ chế độ đó nên nền trắng của hình che chữ. Nay hình nằm dưới chữ, và màu sọc trong suốt để hình hiện qua.
2. **Tên công ty và địa chỉ nhà máy bị xuống dòng**, vì logo ngang rộng hơn logo cũ. Nay ô «Mẫu số» nằm ở góc phải trên, khối chữ dùng hết bề ngang: tên công ty 1 dòng, địa chỉ 4 dòng, như lượt 1.
3. **Bảng tổng tiền bị cắt đôi**: dòng «TỔNG CỘNG» rơi một mình sang trang sau. Nay bảng tổng luôn nằm trọn trên một trang.
4. **Dòng chân trang rơi một mình sang trang mới**, tốn một tờ giấy chỉ để in một dòng. Lỗi này có từ bộ 11/09. Nay khối ký và chân trang luôn đi cùng nhau.

Kèm theo, Agent sửa một lỗi có từ 11/09: chữ chéo «BẢN NHÁP — KHÔNG GỬI KHÁCH» bị cụt mép trái, đọc thành «ẢN NHÁP». Nay đọc đủ cả cụm.

---

## Một câu cần Anh quyết

Khối tổng tiền vẫn ghi **«Tổng tiền hàng (phương án đã chọn)»** và cộng theo mức số lượng đang đánh dấu trong hệ thống. Trên giấy đã bỏ khái niệm «chọn», nên khi một sản phẩm có nhiều mức số lượng, dòng này dễ làm khách hiểu nhầm. Bỏ hay đổi dòng này là quyết định kinh doanh, nên em chưa tự đổi.

---

## Ghi nhận — có sẵn từ trước, ngoài phạm vi lần này

- Tên khách rất dài làm ô «Mã KH» xuống dòng. Đây là khối khách, Anh đã chấm «ổn» nên em không đụng.
- Ký hiệu tiền in `₫`, trong khi chuẩn §17.2 dùng `đ` (có từ trước).

---

## Bài kiểm tự động

`npm run test:ban-in-bao-gia`: **98/98 đạt**.

**Kiểm ngược:** cho bài kiểm chạy trên mã cũ để chắc nó bắt được lỗi thật, không đạt suông.
- Chạy trên mã lượt 1: **19 điều kiện báo đỏ**, đúng những điểm Anh góp ý.
- Chạy trên bản nháp lượt 2 (trước 4 sửa ở trên): **5 điều kiện báo đỏ**.

Bảng tiêu chí nghiệm thu: `docs/reports/UI-CHECKLIST-ban-in-bao-gia-20261220.md` (lượt 2 đạt 10/10).

**Bộ lượt 1:** bản README lượt 1 (các bảng, số trang, lý do dùng màu cam đặc…) tra lịch sử git của chính tệp này. Lượt 1 dùng màu cam đặc vì dải chuyển sắc làm PDF phình to. Lượt 2 vẫn có dải chuyển sắc mà PDF vẫn nhẹ, nhờ vẽ dải màu bằng ảnh SVG.
