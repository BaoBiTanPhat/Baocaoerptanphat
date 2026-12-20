# BỘ DUYỆT THÂN BẢNG BẢN IN BÁO GIÁ — 20/12/2026 (làm lại theo ý Anh)

> **Để làm gì:** Anh xem ảnh rồi duyệt **thân bảng mới**. Duyệt xong mới đưa lên máy vận hành và làm tiếp mẫu in Đơn Hàng.
> **Vì sao làm lại:** Ngày 20/12, Anh bác thân bảng bộ 11/09 (Sổ Owner `#274`, lần thứ nhất). Anh chấm đầu trang và chân trang là «ổn».
> **Bộ dựng:** `npx tsx scripts/dung-ban-xem-thu-bao-gia.mjs --dot=ban-in-bao-gia-20261220`. Bộ dựng gọi **đúng hàm** mà ứng dụng dùng khi in thật (`generateBaoGiaPrintHtml`), không chép lại.
> **Trạng thái:** đã sửa trên máy phát triển, **CHƯA** đưa lên máy vận hành. Bộ 11/09 ở thư mục `ban-in-bao-gia-20260911/` giữ nguyên để Anh so.

---

## Anh dặn gì — bản mới làm thế nào

> *«phần nội dung tiêu đề san phẩm 1 quy cách chung 1 ô gộp với option số lượng phía sau từng ô tương ứng với ô đơn giá và giá tiền ô đơn vị tính»*

| Anh dặn | Bản mới |
|---|---|
| Tên sản phẩm + **một quy cách chung** trong **một ô gộp** | Cột «Tên Sản Phẩm / Quy Cách» gộp dọc theo số mức số lượng. Tên in đậm, dưới tên là dòng «Quy cách: …» |
| **Các mức số lượng** nằm phía sau ô gộp | Mỗi mức số lượng một dòng riêng, nằm bên phải ô gộp |
| Mỗi dòng có ô **ĐVT · Đơn giá · Thành tiền** | Mỗi dòng đủ 4 ô: ĐVT · Số Lượng · Đơn Giá · Thành Tiền, thẳng cột |
| Đầu trang, chân trang giữ nguyên | **Không đổi một chi tiết nào**: logo, công ty, khối khách, tổng tiền, ghi chú, khối ký, chân trang |

Cột hẹp «Chọn» ở cuối mỗi dòng vẫn giữ, vì chân báo giá có câu mời khách đánh dấu phương án rồi ký.

---

## Mở cái nào trước

**Xem nhanh:** mở tệp `.png` (ảnh liền một khổ, chụp ở chế độ in). **Xem đúng như in ra giấy, có chỗ ngắt trang:** mở tệp `.pdf` (A4, lề 1,5 cm).

| # | Bản | Ảnh | PDF | Số trang | Cỡ PDF |
|---|---|---|---|---|---|
| 1 | **1 dòng** — báo giá ngắn nhất | [ảnh](01-minh-hoa-01-dong.png) | [PDF](01-minh-hoa-01-dong.pdf) | 1 | 259 KB |
| 2 | **5 dòng** — cỡ hay gặp, **xem bản này trước** | [ảnh](02-minh-hoa-05-dong.png) | [PDF](02-minh-hoa-05-dong.pdf) | 2 | 266 KB |
| 3 | **20 dòng** — soi chỗ ngắt trang | [ảnh](03-minh-hoa-20-dong.png) | [PDF](03-minh-hoa-20-dong.pdf) | 3 | 282 KB |
| 4 | **30 dòng** — báo giá dài | [ảnh](04-minh-hoa-30-dong.png) | [PDF](04-minh-hoa-30-dong.pdf) | 4 | 292 KB |
| 5 | **Bản NHÁP** — có dấu chống gửi nhầm | [ảnh](05-minh-hoa-ban-nhap-co-dau-chim.png) | [PDF](05-minh-hoa-ban-nhap-co-dau-chim.pdf) | 2 | 279 KB |

> ⚠️ **Năm bản này dùng DỮ LIỆU BỊA, có dán nhãn** (dải vàng *«DỮ LIỆU MINH HOẠ — KHÔNG PHẢI BÁO GIÁ THẬT»*). Dữ liệu bịa nay **giống hình dạng dữ liệu thật**:
> - mỗi sản phẩm có 1 đến 4 mức số lượng (1.000 · 2.000 · 5.000 · 10.000);
> - có sản phẩm chưa nhập quy cách;
> - có quy cách chép lại tên sản phẩm ở đầu;
> - dòng cuối là một tên **rất dài** (106 ký tự).
>
> Bản dựng từ **dữ liệu thật** chứa tên và điện thoại khách nên **không** để ở đây. Bản đó chỉ nằm ở thư mục nội bộ trên máy phát triển, git bỏ qua.

---

## Số trang khi in đúng chế độ in — so với bộ 11/09

| Bản | 11/09 | 20/12 | Ghi chú |
|---|---|---|---|
| 1 dòng | 1 | 1 | |
| 5 dòng | 2 | 2 | Trang 2 chỉ còn khối ký: quy tắc «không cắt đôi khối ký» làm đúng việc |
| 20 dòng | 4 | **3** | Bộ mới có NHIỀU dòng giá hơn: trung bình 2,6 mức/sản phẩm so với 2 phương án trước đây |
| 30 dòng | 6 | **4** | |
| Bản nháp | 2 | 2 | |

---

## Agent đã tự xem bằng hình trước khi trình (Sổ `#276`)

Agent mở và xem từng ảnh: ảnh liền khổ bản 5 dòng; **ảnh từng trang PDF** của bản 5, 20, 30 dòng, bản nháp, bản 1 dòng; và bản dữ liệu thật (chỉ xem trên máy nội bộ). Agent cũng đặt ảnh mới cạnh ảnh 11/09.

Trong lúc xem, Agent tìm ra và sửa **3 chỗ** mà bài kiểm tự động không bắt được:

1. **Tiêu đề cột không lặp lại ở trang 2, 3.** Nguyên nhân: công cụ dựng bản xem thử ép chế độ «màn hình». Lỗi này có từ bộ 11/09: cả 5 tệp PDF minh hoạ 11/09 đều lọt nút «In Báo Giá». Đã sửa công cụ. Nay tiêu đề lặp lại ở 3/3 trang (20 dòng) và 4/4 trang (30 dòng). Lệnh in thật trong ứng dụng **không** bị lỗi này, vì trình duyệt luôn in ở chế độ in.
2. **Chữ «CHỌN» chạm sát viền phải.** Đã nới cột Chọn 6% → 7% (lấy 1% từ cột tên).
3. **Ô gộp tên sản phẩm che mất dấu chìm «BẢN NHÁP».** Đã bỏ nền trắng của ô gộp.

## Một điểm CỐ Ý lệch chuẩn — cần Anh gật

Chuẩn giao diện **màn hình** (§2) tô hàng tiêu đề bảng bằng **dải màu cam chuyển sắc**. Bản in này dùng **màu cam đặc** `#F97316`. Lý do đo được trên bản 20 dòng: khi xuất PDF, Chrome biến dải chuyển sắc thành **ảnh chụp cho từng ô**, làm tệp phình từ **283 KB lên 1.420 KB**. Gửi báo giá qua Zalo hay email thì tệp nhẹ quan trọng hơn; trên giấy hai cách gần như không phân biệt được. Anh muốn dải chuyển sắc thì em đổi lại được trong một dòng.

## Ghi nhận — có sẵn từ trước, ngoài phạm vi lần này

- Chữ dấu chìm «BẢN NHÁP — KHÔNG GỬI KHÁCH» bị cụt ở hai mép giấy. Ảnh 11/09 cũng cụt y hệt.
- Tên khách rất dài làm «Mã KH» xuống dòng trong bản PDF (khối khách — Anh đã chấm «ổn», không đụng).
- Ký hiệu tiền in `₫` thay vì `đ` như chuẩn §17.2 (có từ trước).

---

## Bài kiểm tự động

`npm run test:ban-in-bao-gia` — **77/77 đạt**: 60 điều kiện cũ còn nguyên, cộng 17 điều kiện mới nhóm `[15]` cho thân bảng mới.

**Kiểm ngược:** chạy chính bài kiểm mới lên mã 11/09 thì **12 điều kiện `[15]` báo đỏ**, đúng những chỗ Anh bác. Như vậy bài kiểm bắt được bố cục sai thật, không đạt suông.

Bảng tiêu chí nghiệm thu: `UI-CHECKLIST-ban-in-bao-gia-20261220.md` (ở kho riêng).
