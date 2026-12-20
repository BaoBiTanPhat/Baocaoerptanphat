# BẢN IN BÁO GIÁ — LÀM LẠI THÂN BẢNG · 20/12/2026 (đợt 4)

> **Viết cho:** anh (Owner) + Agent Notion (TanPhatAI, phần gói bàn giao).
> **Sổ Yêu Cầu Owner:** `#274` (bản in) · `#276` (tự xem bằng hình trước khi báo). `#273` · `#275` là việc nội bộ, xem bản đầy đủ.
> **Bản công khai này đã LƯỢC:** đường dẫn mã nguồn, số liệu lấy từ dữ liệu thật, và toàn bộ phần bảo mật kho. Bản đầy đủ nằm ở kho riêng (`docs/reports/`).

## CHỈ MỤC

1. Anh dặn gì — bản mới làm thế nào
2. Ảnh để anh xem
3. Đặt cạnh bộ cũ và mẫu tham khảo
4. Agent tự xem bằng hình trước khi báo
5. Một điểm CỐ Ý lệch chuẩn — cần anh gật
6. Ghi nhận ngoài phạm vi
7. Gói bàn giao về Notion
8. Khối báo cáo kết thúc

---

## 1. Anh dặn gì — bản mới làm thế nào

> *«phần header , footer ổn, phần nội dung tiêu đề san phẩm 1 quy cách chung 1 ô gộp với option số lượng phía sau từng ô tương ứng với ô đơn giá và giá tiền ô đơn vị tính»*

| Anh dặn | Bản mới |
|---|---|
| Tên sản phẩm + **một quy cách chung**, **một ô gộp** | Cột «Tên Sản Phẩm / Quy Cách» gộp dọc theo số mức số lượng: tên in đậm, dưới là «Quy cách: …» |
| **Các mức số lượng phía sau** | Mỗi mức số lượng một dòng, nằm bên phải ô gộp |
| Ô **ĐVT · Đơn giá · Thành tiền** cho từng dòng | Mỗi dòng đủ 4 ô: ĐVT · Số Lượng · Đơn Giá · Thành Tiền |
| Đầu trang, chân trang **giữ nguyên** | Không đổi một chi tiết: logo · công ty · khối khách · tổng tiền · ghi chú · khối ký · chân trang |

Hai việc nhỏ đi kèm, rút từ dữ liệu thật (chỉ đọc):

- Toàn bộ phương án giá thật đang mang tên máy đặt kiểu «Option - 1000 cái». Tên này chỉ lặp lại số lượng nên **không in nữa**. Phương án nào có tên mang thông tin khác (ví dụ chất liệu) thì vẫn in, thành một dòng nhỏ dưới số lượng.
- Quy cách thật hay **chép lại tên sản phẩm ở đầu**, nên bản cũ in tên hai lần. Bản mới bỏ phần chép lặp đó.

## 2. Ảnh để anh xem

Thư mục [`ban-in-bao-gia-20261220/`](ban-in-bao-gia-20261220/README.md) có README giải thích từng bản.

| Bản | Ảnh (mở cái này) | PDF (đúng như in giấy) | Số trang |
|---|---|---|---|
| **5 dòng — xem trước** | [02-minh-hoa-05-dong.png](ban-in-bao-gia-20261220/02-minh-hoa-05-dong.png) | [PDF](ban-in-bao-gia-20261220/02-minh-hoa-05-dong.pdf) | 2 |
| 1 dòng | [01-minh-hoa-01-dong.png](ban-in-bao-gia-20261220/01-minh-hoa-01-dong.png) | [PDF](ban-in-bao-gia-20261220/01-minh-hoa-01-dong.pdf) | 1 |
| 20 dòng (soi ngắt trang) | [03-minh-hoa-20-dong.png](ban-in-bao-gia-20261220/03-minh-hoa-20-dong.png) | [PDF](ban-in-bao-gia-20261220/03-minh-hoa-20-dong.pdf) | 3 |
| 30 dòng | [04-minh-hoa-30-dong.png](ban-in-bao-gia-20261220/04-minh-hoa-30-dong.png) | [PDF](ban-in-bao-gia-20261220/04-minh-hoa-30-dong.pdf) | 4 |
| Bản nháp có dấu chìm | [05-minh-hoa-ban-nhap-co-dau-chim.png](ban-in-bao-gia-20261220/05-minh-hoa-ban-nhap-co-dau-chim.png) | [PDF](ban-in-bao-gia-20261220/05-minh-hoa-ban-nhap-co-dau-chim.pdf) | 2 |

Năm bản đều dùng **dữ liệu bịa có dán nhãn** (dải vàng «DỮ LIỆU MINH HOẠ — KHÔNG PHẢI BÁO GIÁ THẬT»). Bản dựng từ dữ liệu thật chỉ xem trên máy nội bộ. Bộ cũ 11/09 giữ nguyên ở [`ban-in-bao-gia-20260911/`](ban-in-bao-gia-20260911/README.md) để so.

## 3. Đặt cạnh bộ cũ và mẫu tham khảo

| Điểm | Bộ 11/09 (anh bác) | Mẫu tham khảo «Báo Giá BG-2026-0042» | Bản mới 20/12 |
|---|---|---|---|
| Kiểu thân | Mỗi sản phẩm một **khối riêng** + bảng con «Phương án giá» | **Một bảng liền**, mỗi sản phẩm một dòng | **Một bảng liền** |
| Tên + quy cách | Dải đầu khối «Tên — quy cách», chép lặp tên | Hai cột riêng | **Một ô gộp**: tên đậm + «Quy cách:» ngay dưới (theo lời anh) |
| Nhiều mức số lượng | Mỗi phương án một dòng trong bảng con | Không có | Mỗi mức một dòng phía sau ô gộp |
| ĐVT | Một lần ở góc dải đầu khối | Cột riêng | **Ô riêng trên từng dòng** (theo lời anh) |
| Màu tiêu đề cột | Xám nhạt | Xanh đậm | **Cam đặc** (màu thương hiệu) |
| Ô chọn phương án | Cột đầu bảng con | Không có | Cột hẹp «Chọn» cuối dòng |
| Số trang (20 dòng) | 4 | — | **3**, dù nhiều dòng giá hơn |
| Đầu trang / chân trang | — | — | **Giữ y bộ 11/09** (đã đặt hai ảnh cạnh nhau so từng khối) |

## 4. Agent tự xem bằng hình trước khi báo

Agent dựng **từng trang PDF thành ảnh** rồi tự mở xem (bản 1, 5, 20, 30 dòng, bản nháp, bản dữ liệu thật), và đặt ảnh mới cạnh ảnh 11/09. Xem bằng hình bắt được **3 lỗi mà bài kiểm tự động không thấy**. Cả ba đã sửa:

1. **Tiêu đề cột không lặp ở trang 2, trang 3.** Lỗi nằm ở **công cụ dựng bản xem thử**: nó ép chế độ «màn hình» từ tệp thứ hai trở đi. Đọc chữ trong PDF cho thấy cả **5/5 PDF minh hoạ bộ 11/09 lọt nút «In Báo Giá»** (đã ghi đính chính vào README bộ đó). Lệnh in thật trong ứng dụng không bị lỗi này. Sau khi sửa: tiêu đề lặp ở 3/3 trang (20 dòng) và 4/4 trang (30 dòng), 0 nút in trong PDF.
2. **Chữ «CHỌN» chạm sát viền phải.** Nới cột Chọn 6% → 7%.
3. **Ô gộp che mất dấu chìm «BẢN NHÁP».** Bỏ nền trắng của ô gộp.

Lúc chuẩn bị bản công khai, Agent đối chiếu từng giá trị của dữ liệu mẫu. Hai ô **«NV phụ trách»** và **«Người liên hệ»** chưa chắc là bịa. Agent đã thay bằng «Nhân Viên Minh Hoạ» và «Chị Minh Hoạ - 0000 000 001», cả ở bộ mới lẫn bộ 11/09. Bộ 11/09 được dựng lại đúng quy trình cũ: số trang 5/5 bằng nhau, chữ trong PDF chỉ khác đúng ba giá trị đã thay.

## 5. Một điểm CỐ Ý lệch chuẩn — cần anh gật

Chuẩn giao diện **màn hình** (§2) tô hàng tiêu đề bảng bằng **dải cam chuyển sắc**. Bản in dùng **cam đặc**. Đo trên bản 20 dòng:

| Cách tô | Cỡ PDF |
|---|---|
| Dải chuyển sắc chéo (đúng §2 màn hình) | 1.420 KB |
| Dải chuyển sắc ngang | 913 KB |
| **Cam đặc** | **283 KB** (bằng bộ 11/09) |

Khi xuất PDF, Chrome biến dải chuyển sắc thành **ảnh cho từng ô**. Báo giá gửi khách qua Zalo/email, nên tệp nhẹ quan trọng hơn. Trên giấy, hai cách gần như giống nhau. Anh muốn dải chuyển sắc thì đổi lại được trong một dòng.

## 6. Ghi nhận ngoài phạm vi

- Chữ dấu chìm bị cụt ở hai mép giấy (ảnh 11/09 cũng cụt y hệt).
- Tên khách rất dài làm «Mã KH» xuống dòng trong PDF (khối khách — anh đã chấm «ổn»).
- Ký hiệu tiền in `₫` thay vì `đ` của chuẩn §17.2 (có từ trước).
- Mẫu in **Đơn Hàng** chưa làm — chờ anh duyệt bản này (khoá Owner: Đơn Hàng **không** chép bố cục Báo Giá).

## 7. Gói bàn giao về Notion

| Mã sổ | Nguyên văn + mốc thật | Phạm vi · điều CẤM mở rộng | Trang Notion cần sửa | Bằng chứng | Điều CHƯA chứng minh |
|---|---|---|---|---|---|
| `#274` | *«xem lại bố cục , mẫu tham khảo đi em chưa đạt, phần header , footer ổn, phần nội dung tiêu đề san phẩm 1 quy cách chung 1 ô gộp với option số lượng phía sau từng ô tương ứng với ô đơn giá và giá tiền ô đơn vị tính. xem lại xử lý lại đi em»* — tin nhắn Owner tối 20/12/2026 | Chỉ **thân bảng bản in Báo Giá**. CẤM đổi đầu trang · khối khách · tổng tiền · ghi chú · khối ký · chân trang. CẤM áp sang mẫu in Đơn Hàng | Trang đặc tả biểu mẫu Báo Giá (M3) — **CHƯA XÁC ĐỊNH** đích danh | Bài kiểm bản in 77/77 · kiểm kiểu 0 lỗi · bộ ảnh dựng từ hàm in thật — lớp **CODE_PROVEN** | **Owner CHƯA duyệt bố cục mới.** Chưa triển khai máy vận hành ⇒ chưa có bằng chứng trên máy vận hành. Điểm lệch cam đặc chờ Owner gật. Notion **chưa** được coi là đã đổi |

## 8. Khối báo cáo kết thúc

```
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   - Làm lại thân bảng bản in Báo Giá theo lời Owner (#274): một bảng liền,
     tên + một quy cách chung trong ô gộp dọc, mỗi mức số lượng một dòng có
     ĐVT · Số Lượng · Đơn Giá · Thành Tiền; đầu trang/chân trang không đổi.
   - Tự xem bằng hình (#276): dựng từng trang PDF thành ảnh và xem; bắt và sửa
     3 lỗi bài kiểm tự động không thấy.
   - Đo và chọn đầu bảng cam đặc thay dải chuyển sắc (PDF 1.420 KB → 283 KB).
   - Bài kiểm bản in: thêm 17 điều kiện cho thân bảng mới; kiểm ngược trên mã cũ.
   - Thay «NV phụ trách» và «Người liên hệ» trong dữ liệu mẫu bằng giá trị chắc
     chắn bịa (bộ mới và bộ 11/09, dựng lại đúng quy trình cũ).

2. PHẠM VI
   ĐỤNG    : hàm in Báo Giá (chỉ thân bảng) · bài kiểm bản in · công cụ dựng
             bản xem thử · bộ ảnh ban-in-bao-gia-20261220/ (mới) · bộ ảnh
             ban-in-bao-gia-20260911/ (thay tên mẫu, README thêm 3 dòng) · sổ
   KHÔNG ĐỤNG: máy vận hành · triển khai · số phiên bản · CSDL (chỉ đọc) ·
             tệp luật · mẫu in Đơn Hàng

3. BẰNG CHỨNG
   Bài kiểm bản in → 77/77 PASS → CODE_PROVEN
   Kiểm ngược bài kiểm mới trên mã cũ → 12 điều kiện mới FAIL → CODE_PROVEN
   Kiểm kiểu toàn dự án → 0 lỗi → CODE_PROVEN
   Dựng ảnh từ hàm in thật + dựng từng trang PDF + Agent xem ảnh → tiêu đề cột
     lặp 3/3 trang (20 dòng) · 4/4 (30 dòng) · 0 nút in trong PDF → FILE_PROVEN
     (chưa phải bằng chứng trên máy vận hành)

4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #273 · #274 · #275 · #276

5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · file BAN-IN-BAO-GIA-THAN-BANG-20261220.md (mã commit ở kho riêng, mục 5 bản đầy đủ)

6. CÒN SÓT / CHƯA LÀM
   - Bố cục mới chưa được Owner duyệt ⇒ chưa triển khai máy vận hành
   - Mẫu in Đơn Hàng chưa làm (chờ duyệt Báo Giá)
   - Dấu chìm cụt mép · Mã KH xuống dòng · ký hiệu ₫ — có sẵn, ngoài phạm vi
   - Các việc bảo mật kho — xem bản đầy đủ ở kho riêng

7. ĐANG CHỜ OWNER
   - Duyệt bố cục thân bảng mới + điểm lệch cam đặc → chặn: triển khai bản in
     và làm mẫu in Đơn Hàng
   - Thứ tự code (Sổ #254) + 6 mặc định ở báo cáo SAN-SANG-CODE-ERP-20261220.md
     → chặn: bắt đầu đợt code chính
   - Các việc bảo mật kho — xem bản đầy đủ ở kho riêng

8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Owner mở ban-in-bao-gia-20261220/02-minh-hoa-05-dong.png và trả lời
   «duyệt» hoặc chỉ chỗ cần sửa.

9. CHƯA XÁC MINH ĐƯỢC
   - Bản in mới trên máy vận hành (chưa triển khai) — ai: Agent, sau khi Owner duyệt

10. TRẠNG THÁI CHUNG
   [x] PROVISIONAL  — thiếu: Owner duyệt bố cục; điều kiện lên PASS: Owner
                      duyệt ảnh, triển khai có bằng chứng máy vận hành

11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   Phiên có bị nén ngữ cảnh không: CÓ (hai lần)
   Đã đọc lại sau nén: chuẩn giao diện docs/UI-STANDARD.md TOÀN PHẦN (dòng
   1–620) sau lần nén thứ nhất, trước khi chốt; bảng tiêu chí nghiệm thu; bài
   kiểm và công cụ dựng; README hai bộ ảnh. Sau lần nén thứ hai không sửa mã
   giao diện nào.
═══════════════════════════════════════════
```
