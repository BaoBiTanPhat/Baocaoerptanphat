# BÁO CÁO PHIÊN 21/12/2026 — BẢN IN LƯỢT 2 · BẢO MẬT · M3 ĐỘNG CƠ QUY TRÌNH · ĐẨY BÁO CÁO MỘT LỆNH · QUY HOẠCH KỸ NĂNG

> **Trả lời tin nhắn Owner 20/12/2026** (Sổ `#277`–`#287`). **Bản công khai** — đã lược mã commit kho riêng và chi tiết tài khoản máy vận hành; dữ liệu trong ảnh là dữ liệu bịa có dán nhãn.
> **Phiên có bị nén ngữ cảnh:** CÓ — xem trường 11.

---

## 1. BẢN IN BÁO GIÁ — LƯỢT 2 (Sổ `#277`–`#281`) — CHỜ ANH DUYỆT

Làm đủ 5 điểm Anh dặn. Bộ ảnh duyệt: [`ban-in-bao-gia-20261220/README.md`](ban-in-bao-gia-20261220/README.md).

| Anh dặn | Đã làm |
|---|---|
| Cột Chọn → Ghi Chú | Bỏ hẳn khái niệm «chọn» (cột, ô đánh dấu, dòng tô); thay bằng cột **Ghi Chú** |
| Tiêu đề cam đậm hơn | Dải cam chuyển sắc **đậm** (cam cháy → cam), PDF 20 dòng vẫn nhẹ ~292 KB |
| Giữ sọc trắng / cam nhạt | Giữ; ảnh `06` cho thấy in trắng đen vẫn phân biệt sọc |
| Logo gốc sắc nét | Logo ngang gốc 3362×1119 ở góc trang |
| Logo mờ toàn trang như hợp đồng mẫu | Hình túi mờ giữa **mọi trang**, lấy đúng ảnh trong bộ biểu mẫu 2.0 |

**Đây là lượt 2** của cùng một yêu cầu (`GOV-ITERATION-LIMIT-001`). Nếu lượt này vẫn chưa đạt, em sẽ **đổi cách làm** (không sửa tiếp theo cách cũ).

**Một câu hỏi:** nhãn ở dòng tổng **«(phương án đã chọn)»** — Anh muốn **giữ**, **ẩn khi báo giá có nhiều phương án**, hay **bỏ hẳn**?

---

## 2. BẢO MẬT (Sổ `#284` · `#285` · `#286`) — XONG

- **Đo chỉ-đọc máy vận hành bằng bcrypt** (không tốn lượt đăng nhập, không in giá trị): **không tài khoản nào** còn dùng mật khẩu từng lọt, cả máy vận hành lẫn máy phát triển ⇒ **không cần đổi** mật khẩu tài khoản thử nghiệm nào.
- Theo lời Anh *«không có key hoặc pass hệ thống thì không sao có thể bỏ qua»* ⇒ **bỏ qua** việc tạo lại kho công khai. `DEBT-203` + `DEBT-209` đóng.
- **Một việc Anh cần biết:** sổ bí mật nội bộ có một dòng cần Anh cập nhật — chi tiết ở bản nội bộ (`DEBT-185`).
- `DEBT-208` (ảnh chuyển khoản trong kho riêng) **vẫn mở**. Thư mục `docs/Form Mẫu Tham Khảo/BỘ BIỂU MẪU TÂN PHÁT 2.0/` vẫn **chưa đưa vào git** (em không tự thêm).

---

## 3. M3 — ĐỘNG CƠ QUY TRÌNH (Sổ `#287` · SAN-SANG §3B mục 1) — XONG PHẦN NÀY

Em hiểu *«cứ như em đề xuất mà làm»* là **duyệt luôn 6 mặc định** ở `SAN-SANG-CODE-ERP-20261220.md` §3B. Mục 1 (động cơ quy trình) đã làm:

| Nợ | Mặc định Anh duyệt | Đã làm | Trạng thái |
|---|---|---|---|
| `DEBT-180` | Thiết kế kiểm từng bước, không nhảy thẳng tới «Đã duyệt» | Trước khi ghi, đọc trạng thái hiện tại từ CSDL rồi kiểm theo quy trình `WF_THIET_KE` | **ĐÃ XỬ LÝ** |
| `DEBT-176` | Chặn xoá quy trình đang dùng; cảnh báo trước khi «Ngừng» | Chặn xoá quy trình đang Hoạt Động (và quy trình Ngừng còn chứng từ mà chưa có quy trình thay thế); chuyển sang Ngừng phải qua hộp **«Xác Nhận Ngừng Quy Trình»** nêu số chứng từ sẽ bị chặn | **ĐANG XỬ LÝ** — còn phần quyền `tt:` đóng băng |
| `DEBT-177` | Thêm trạng thái = cần sửa mã, ghi rõ trên màn | Hộp lưu ý trên tab Trạng Thái: «cần sửa mã nguồn kèm theo — báo bộ phận kỹ thuật trước khi lưu» | **HOÃN CÓ CHỦ ĐÍCH** |

**Lúc chụp ảnh kiểm tra, em phát hiện và sửa luôn 2 lỗi:**
1. **Lỗi có từ trước:** mở «Sửa» bất kỳ quy trình nào thì ô «Đối tượng» và «Trạng thái bắt đầu» **trắng**, nút «Cập nhật» **tắt** ⇒ **không ai sửa được quy trình nào**. Nguyên nhân: thư viện ô chọn tự xoá giá trị khi nạp chậm. Đã sửa.
2. **Lỗi do chính phần em vừa làm:** hộp «Xác Nhận Ngừng» bật lên thì panel bật thêm hộp «Xác Nhận Thoát» chồng lên. Đã sửa.

Ghi thêm nợ nhỏ **`DEBT-210`**: màn Quy Trình ghi người sửa là `system` thay vì tên tài khoản.

**Bằng chứng:** bài kiểm mới `test:m3-dong-co-quy-trinh` **30/30** — chạy hàm thật trên CSDL nội bộ, các phép ghi thử nằm trong giao dịch **luôn huỷ** (CSDL không đổi một dòng). Kiểm ngược 4 lượt (cố tình gỡ từng phần sửa) đều báo đỏ. `tsc` 0 lỗi · `npm run build` exit 0 · `test:gov-gates` exit 0 · 6 ảnh chụp ở `docs/anh-kiem-thu/m0-quy-trinh-20261221/` · đã bấm thật «Ngừng Quy Trình» rồi trả về «Hoạt Động» trên máy nội bộ. Checklist 60 tiêu chí: `docs/reports/UI-CHECKLIST-m0-quy-trinh-20261221.md`. **CHƯA** đưa lên máy vận hành.

**Tiếp theo của M3:** mẫu in Đơn Hàng (sau khi Anh duyệt bản in báo giá) · dọn mã khách bịa trên màn Đơn Hàng → rồi M4 Lệnh Sản Xuất → Tính Giá sau.

---

## 4. ĐẨY BÁO CÁO CÔNG KHAI MỘT LỆNH (Sổ `#283`) — XONG

Anh phản ánh đẩy báo cáo tốn thời gian. Nay chỉ còn **một lệnh** `npm run day:bao-cao`, ra **một** commit công khai (trước đây 2), cổng an toàn chạy 2 lần, trượt thì **không** commit / **không** push. Bài kiểm 20/20. **Báo cáo này là lần dùng thật đầu tiên** — thời gian đo được ghi ở trường 3.

---

## 5. QUY HOẠCH KỸ NĂNG (Sổ `#282`) — ĐÃ RÀ, CHỜ ANH CHỌN

Chi tiết: [`QUY-HOACH-KY-NANG-20261221.md`](QUY-HOACH-KY-NANG-20261221.md). Tóm tắt:

- **Vấn đề gốc:** 128 kỹ năng chỉ **Cursor** đọc được; **Claude Code (công cụ đang code chính) thấy 0/128**. Chưa kỹ năng nào được duyệt «còn hiệu lực».
- **Rà 128/128:** 43 còn hiệu lực · 44 chưa chắc · 41 hết hiệu lực · 65 chỗ trỏ tới tệp không còn tồn tại.
- **29 cụm trùng / chia nhỏ / lỗi thời** — rà đối kháng: 24 xác nhận, **5 bác** (không được gộp).
- **13 thao tác làm hằng ngày:** 1 đủ · 5 có nhưng lỗi thời · **7 không có kỹ năng nào**.
- `audit-ui` bị sửa ngày 07/09 dù Anh đã khoá từ 23/08 — cần Anh xem.

**Anh chọn một:** **(A)** viết 7 kỹ năng mới cho việc hằng ngày + mở kênh để Claude Code đọc được kỹ năng đã duyệt, giữ mọi khoá cũ *(em đề xuất)* · **(B)** làm cả gộp 22 cụm (cần Anh gỡ khoá `#250`, không xoá tệp nào) · **(C)** chưa làm thêm.

---

## 6. GÓI BÀN GIAO NOTION (`GOV-NOTION-HANDOFF-001` §F1c)

| Mục sổ | Nguyên văn Owner + mốc thật | Phạm vi · CẤM mở rộng | Trang Notion cần sửa | Bằng chứng | ĐIỀU CHƯA CHỨNG MINH |
|---|---|---|---|---|---|
| `#277`–`#281` | *«Cột chọn thay bằng ghi chú…»* · *«Dòng tiêu đề radian cam đậm hơn nữa…»* · *«…trắng và cam nhạt… dễ đọc rồi»* · *«logo cty sử dụng hình ảnh gốc…»* · *«một logo cty mờ toàn trang in giống như hợp đồng mẫu»* — 20/12/2026 | Chỉ bản in **báo giá**; CẤM suy ra cho mẫu in khác | CHƯA XÁC ĐỊNH (trang mẫu in M3) | `test:ban-in-bao-gia` · bộ ảnh lượt 2 — UI_PROVEN trên máy phát triển | Owner **chưa duyệt** lượt 2; chưa lên máy vận hành |
| `#282` | *«Cơ chế cập nhật nâng cấp skill, quy hoạch skill như thế nào rồi em?…»* — 20/12/2026 | Chỉ kỹ năng của dự án ERP; CẤM gộp/xoá khi chưa duyệt | CHƯA XÁC ĐỊNH | `QUY-HOACH-KY-NANG-20261221.md` — DOC_PROVEN | Chưa chạy thử kỹ năng nào trong phiên thật; Owner chưa chọn A/B/C |
| `#284` | *«các tài khoản là thử nghiệm chưa có dữ liệu thật em tự đổi dùm anh là xong»* — 20/12/2026 | Tài khoản thử nghiệm máy vận hành | Không | DB_PROVEN (chỉ đọc, bcrypt) | Không đổi gì vì đo được không cần |
| `#285` | *«không có key hoặc pass hệ thống thì không sao có thể bỏ qua»* — 20/12/2026 | Chỉ việc tạo lại kho công khai | Không | `DEBT-203` ĐÃ XỬ LÝ | — |
| `#286` | *«chỉ các vấn đề liên quan đến hệ thống, pass, key, còn dữ liệu hiện tại mới test thôi…»* — 20/12/2026 | Chính sách mức nhạy cảm giai đoạn thử | CHƯA XÁC ĐỊNH (trang chính sách dữ liệu) | Sổ `#286` | Khi có dữ liệu thật phải xét lại |
| `#287` | *«M3-M4 -tính giá cứ như em đề xuất mà làm nha em»* — 20/12/2026 | Thứ tự M3 → M4 → Tính Giá + 6 mặc định SAN-SANG §3B | CHƯA XÁC ĐỊNH (trang lộ trình M3/M4) | `test:m3-dong-co-quy-trinh` 30/30 — CODE + DB + UI_PROVEN trên máy phát triển | Chưa lên máy vận hành; phần quyền `tt:` (DEBT-176) còn mở; cách hiểu «gồm cả 6 mặc định» là của Agent — Owner xác nhận lại nếu khác |

`notion_sync_state`: các mục trên **HANDOFF_PACKAGED** khi gói này lên kho công khai; `#283` NOT_APPLICABLE.

---

```
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   - #287 M3: DEBT-180 ĐÃ XỬ LÝ · DEBT-176 ĐANG XỬ LÝ · DEBT-177 HOÃN CÓ CHỦ ĐÍCH;
     vá thêm lỗi «không sửa được quy trình nào» (có sẵn) + hộp Thoát chồng hộp Ngừng;
     ghi DEBT-210.
   - #283: dựng npm run day:bao-cao (một commit công khai) + bài kiểm 20/20; dùng thật
     lần đầu cho báo cáo này.
   - #282: rà chỉ-đọc 128/128 kỹ năng + 29 cụm rà đối kháng + 13 thao tác; báo cáo
     QUY-HOACH-KY-NANG-20261221.md. KHÔNG sửa tệp kỹ năng nào.
   - #284–#286: đo bcrypt máy vận hành (không tài khoản nào dùng mật khẩu từng lọt), bỏ qua tạo lại kho.
   - Sổ #282 #283 #287 ghi trạng thái; sổ nợ 176/177/180 + DEBT-210; WORK_LOG.

2. PHẠM VI
   ĐỤNG    : src/lib/m0-quy-trinh-store.ts · src/app/m0/quy-trinh/{actions.ts,
             quy-trinh-client.tsx} · src/components/workflow/workflow-form-builder.tsx ·
             src/app/m3/{thiet-ke,bao-gia,don-hang}/actions.ts · scripts/day-bao-cao-
             cong-khai.mjs · scripts/tests/{m3-dong-co-quy-trinh.test.ts,
             day-bao-cao-cong-khai.test.mjs} · package.json · sổ Owner · sổ nợ ·
             WORK_LOG · docs/reports (4 tệp mới) · CSDL nội bộ (WF_THIET_KE: Ngừng rồi
             trả về Hoạt Động; chỉ khác ngay_sua/nguoi_sua)
   KHÔNG ĐỤNG: máy vận hành (không triển khai, không ghi) · 5 tệp luật · tệp kỹ năng ·
             skills.yml · version (không bump) · sổ bí mật (chỉ đọc)

3. BẰNG CHỨNG
   npm run test:m3-dong-co-quy-trinh → 30 PASS / 0 FAIL; kiểm ngược 4 lượt đều đỏ → DB_PROVEN (CSDL nội bộ)
   npx tsc --noEmit -p . → exit 0 → CODE_PROVEN
   npm run build → exit 0 → CODE_PROVEN
   npm run test:gov-gates → exit 0 · check:governance → synced → FILE_PROVEN
   test:quy-trinh-mach-lac 21/21 · test:quyen-chuyen-trang-thai 29/29 · test:m3-gates exit 0
   Chụp thật máy nội bộ (6 ảnh) + bấm Ngừng rồi Hoạt Động → UI_PROVEN (máy phát triển)
   npm run test:day-bao-cao → 20/20; pre-commit 4/4 PASS khi commit kho riêng
   Đẩy công khai bằng npm run day:bao-cao → một commit (thời gian từng bước ghi ở bản nội bộ)

4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #282 (trạng thái) · #283 (trạng thái) · #287 (trạng thái);
       quyết định #277–#287 đã ghi từ đầu phiên

5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · commit chính commit đưa tệp này lên (tệp không tự chứa mã của mình — sổ #253 · #283) · file BAO-CAO-PHIEN-20261221.md
       (kèm QUY-HOACH-KY-NANG-20261221.md + bộ ảnh bản in lượt 2 ban-in-bao-gia-20261220/;
       đẩy bằng npm run day:bao-cao — một commit, cổng an toàn hai lần)

6. CÒN SÓT / CHƯA LÀM
   - DEBT-176 phần quyền tt: đóng băng khi xoá/đổi mã quy trình (chưa dọn)
   - DEBT-210 người sửa ghi «system» trên màn Quy Trình
   - DEBT-185 một dòng trong sổ bí mật nội bộ cần Anh cập nhật
   - DEBT-208 ảnh chuyển khoản trong kho riêng (chờ Anh)
   - Đẩy kho riêng lên GitHub (hơn origin 4 commit sau khi commit báo cáo) — làm cuối phiên
   - Chưa triển khai lên máy vận hành (bản in + động cơ quy trình)
   - Mẫu in Đơn Hàng · dọn mã khách bịa màn Đơn Hàng · M4 — chưa bắt đầu

7. ĐANG CHỜ OWNER
   - Duyệt bản in báo giá lượt 2 + trả lời nhãn «(phương án đã chọn)» → chặn: mẫu in
     Đơn Hàng và việc đưa bản in lên máy vận hành
   - Chọn A/B/C cho quy hoạch kỹ năng → chặn: viết kỹ năng mới, mở kênh Claude Code
   - Xem việc audit-ui bị sửa sau khi khoá → không chặn
   - Cập nhật một dòng trong sổ bí mật nội bộ (DEBT-185) → chặn: kiểm màn quản trị trên máy vận hành

8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Dọn mã khách bịa trên màn Đơn Hàng (M3), trong lúc chờ Anh duyệt bản in lượt 2.

9. CHƯA XÁC MINH ĐƯỢC
   - Động cơ quy trình trên máy vận hành — chưa triển khai. Ai: Agent sau khi Anh cho triển khai
   - Bản in lượt 2 đạt ý Anh hay chưa — chỉ Anh xác minh được
   - Kỹ năng «còn hiệu lực» mới đọc nội dung, chưa chạy thử thật — Agent, sau khi Anh chọn
   - Ảnh chỉ cỡ máy tính 1440×900, chưa cỡ điện thoại

10. TRẠNG THÁI CHUNG
   [x] PROVISIONAL  — thiếu: Owner duyệt bản in lượt 2 + chọn A/B/C kỹ năng; chưa triển khai.
                      Điều kiện lên PASS: Owner duyệt + triển khai có kiểm chứng vận hành

11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   Phiên có bị nén ngữ cảnh không: CÓ
   Đã đọc lại sau nén: docs/UI-STANDARD.md §11 (234–265) · §18 (362–375) · §19 (377–411)
   trước khi sửa thêm giao diện; mẫu khối §G5 + §F1c đọc từ tệp luật CLAUDE.md đã nạp lại;
   field 5 đối chiếu mẫu ở BAN-IN-BAO-GIA-THAN-BANG-VA-GITHUB-20261220.md
═══════════════════════════════════════════
```
