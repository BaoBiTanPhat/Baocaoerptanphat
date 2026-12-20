# QUẢN TRỊ ĐA CÔNG CỤ — ĐỢT 2: BẢNG KIỂM SOÁT CÔNG KHAI · XOÁ LỊCH SỬ LỘ · RANH GIỚI GỐC — 20/12/2026

> **Viết cho:** anh (Owner) + Agent Notion (TanPhatAI, phần gói bàn giao).
> **Sổ Yêu Cầu Owner:** `#263` · `#264` · `#265` · `#266` · `#267` · `#268` · `#269`.
> **Bản quy hoạch chờ duyệt:** nằm ở kho riêng (`docs/reports/`), không công khai.
> **Bản công khai này đã LƯỢC** các chi tiết về phần còn tồn đọng của việc xoá lịch sử, để không thành chỉ dẫn cho người ngoài.

## CHỈ MỤC

1. [Kết quả từng việc](#1-kết-quả-từng-việc)
2. [Việc anh cần làm / cần duyệt](#2-việc-anh-cần-làm--cần-duyệt)
3. [Gói bàn giao cho Agent Notion](#3-gói-bàn-giao-cho-agent-notion)
4. [Báo cáo kết thúc 11 trường](#4-báo-cáo-kết-thúc-11-trường)

---

## 1) KẾT QUẢ TỪNG VIỆC

| Sổ | Việc | Kết quả |
|---|---|---|
| `#263` | Bảng kiểm soát công khai | ✅ `BANG-KIEM-SOAT-CONG-KHAI.md` ở kho công khai, **máy sinh**. 191 tệp công khai · **0 trượt** · 10 ảnh/PDF phải rà tay · 128 báo cáo giữ nội bộ có mã lý do. Bảng **không chứa giá trị nhạy cảm nào**, chỉ ghi mã luật và số lần khớp |
| `#266` | `DEBT-202` — ảnh chụp luật cũ | ✅ Kiểm hợp nhất (0 rơi rụng) rồi **ĐỔI TÊN** 20 tệp, giữ nguyên từng byte |
| `#267` | `DEBT-203` — xoá thông tin lộ khỏi lịch sử kho công khai | ✅ Viết lại **256 commit**. Sau đó: 256/256 email ẩn danh · 256/256 thông điệp sạch · nội dung **26/26 PASS**. Quyết định này **thay thế** mục `#229` (03/09: "chấp nhận, không viết lại") |
| `#268` | History + changelog đầy đủ | ✅ §W · `WORK_LOG.md` (kèm dòng đánh dấu khoảng trống 12/08 → 22/11) · `docs/INDEX.md` · hàng lịch sử ở mọi sổ đã sửa |
| `#269` | Gom về gốc + luật chặt | ⚠️ **Luật đã có:** §A5 `GOV-PROJECT-ROOT-BOUNDARY-001` (bản luật **3.3**). **Việc gom: CHỜ ANH DUYỆT** — xem mục 2 |
| `#264` | Quy hoạch gốc | ⚠️ Bản đồ + quy hoạch xong. **Dời: chờ duyệt** |
| `#265` | Phân tầng luật | ⏸️ **Chờ duyệt.** Số đo: Codex chỉ đọc 22% tệp luật, Antigravity 16% ⇒ **không đọc tới** báo cáo kết thúc §G5 và 16 luật an toàn §G7 |

**Lỗi tự tìm thấy và đã sửa trong lượt** (mỗi lỗi có kiểm ngược):

1. Luật nhận diện **khoá riêng** của cổng quét kho riêng bị **chết từ khi tạo**: bộ lọc văn xuôi nuốt mất dòng tiêu đề khoá.
2. **Cổng báo cáo** chấm ĐẠT cả mã commit **đã bị xoá khỏi GitHub**, vì nó đọc kho cục bộ trên máy cũ. Sang máy mới lấy kho về thì mọi báo cáo cũ sẽ **đỏ**. Nay cổng chỉ ĐẠT khi commit đã đẩy lên GitHub; mã cũ được tra qua sổ ánh xạ.
3. `.gitignore` chỉ chặn `backups/` **trên Windows**. Trên Linux/macOS, bản sao CSDL `.sql` trong đó sẽ lọt. Nay đã chặn tường minh, kiểm ở cả hai chế độ.
4. Bảng công khai băm byte thô nên **lệch giữa các máy** (Windows đổi xuống dòng LF↔CRLF). Nay băm trên nội dung quy về LF, đã thử trên một bản lấy về mới.

## 2) VIỆC ANH CẦN LÀM / CẦN DUYỆT

| # | Việc | Vì sao cần anh |
|---|---|---|
| 1 | **Duyệt phương án gom sao lưu** (đề xuất: đóng gói vào `backups/`) + bảng tiêu chí T1–T8 | Sổ đường dẫn đang ghi "KHÔNG ĐỤNG"; bên trong có 217 tệp luật cũ nằm rời và sao lưu của **một dự án khác** |
| 2 | **Duyệt phương án phân tầng luật** (3 tầng, không mất chữ nào) | Phải thay các nhãn "BẮT BUỘC INLINE" — quyết định cũ của anh |
| 3 | Xoá 3 thư mục **rỗng** ở gốc · chọn vùng demo duy nhất · chọn nơi sao lưu ngoài máy | Xoá là việc không đảo ngược |
| 4 | Máy khác có bản sao kho báo cáo công khai không? | Nếu có: **xoá và lấy về lại**, không kéo cập nhật |

## 3) GÓI BÀN GIAO CHO AGENT NOTION

*(§F1c mục 4. Trang Notion cần sửa: **CHƯA XÁC ĐỊNH** cho mọi mục.)*

| Sổ | Nguyên văn + mốc thật | Phạm vi · CẤM mở rộng | Bằng chứng | Điều CHƯA chứng minh |
|---|---|---|---|---|
| `#263` | *«đẩy 1 bảng lên githubs report… bảng Publish kiểm soát không rò ri key, mật khẩu và api»* — 20/12/2026 | Bảng ở kho công khai. **Cấm** coi bảng là bằng chứng ảnh/PDF đã sạch | kho riêng (mã commit không công khai); công khai `1dd5484` · `86a00cf` · `9a72120` · FILE/RUNTIME | 10 ảnh/PDF chưa rà tay |
| `#264` | *«Kiểm tra root quy hoạch thật bài bản…»* — 20/12/2026 | Quy hoạch + bản đồ. **Cấm** coi là đã dời | kho riêng (mã commit không công khai) · FILE | Toàn bộ việc dời |
| `#265` | *«nâng cấp luật vượt giới hạn… phân tầng tham chiếu đầy đủ»* — 20/12/2026 | Mới là phương án. **Cấm** coi là luật đã phân tầng | bản quy hoạch mục 6 · FILE | Toàn bộ — chờ duyệt |
| `#269` | *«các agent hay đọc lộn xộn… viết thành luật thật chặc»* — 20/12/2026 | Luật §A5 đã ACTIVE (bản 3.3). **Cấm** suy ra sao lưu đã gom | kho riêng (mã commit không công khai) · cổng `test:mot-nguon-luat` 17/17 · FILE | Việc gom sao lưu; đăng ký lại công cụ với gốc mới |

`#266` · `#267` · `#268`: `notion_sync_state` = **NOT_APPLICABLE** (thuần kỹ thuật nội bộ / nhắc lại luật đã có).

## 4) BÁO CÁO KẾT THÚC 11 TRƯỜNG

```
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   - Bảng kiểm soát công khai máy sinh + bộ mẫu nhạy cảm dùng chung + cổng công khai quét cả lịch sử (#263)
   - Đổi tên 20 ảnh chụp luật cũ, giữ nguyên byte (#266, DEBT-202)
   - Viết lại lịch sử kho công khai 256 commit; sổ ánh xạ mã cũ→mới; cổng báo cáo chỉ ĐẠT khi commit đã đẩy (#267, DEBT-203)
   - Luật 3.3: §A5 GOV-PROJECT-ROOT-BOUNDARY-001 + cổng mục [8]; path-registry A3/A4; .gitignore /backups/ (#269)
   - Bản quy hoạch gốc + phương án phân tầng luật + bảng tiêu chí (#264, #265)
   - WORK_LOG + chỉ mục + lịch sử các sổ (#268)

2. PHẠM VI
   ĐỤNG    : 5 tệp luật · scripts/tests/ (lib/mau-nhay-cam.mjs, lib/kho-cong-khai.mjs, secret-scan-gate,
             kiem-an-toan-bao-cao-cong-khai, completion-report-gate, mot-nguon-luat) ·
             scripts/sinh-bang-kiem-soat-cong-khai.mjs · package.json · .gitignore · .gitattributes ·
             .governance/registry/ (tech-debt, secret-exposure-status, path-registry, tool-entrypoints,
             anh-xa-ma-commit-cong-khai) · docs/ (INDEX, OWNER-REQUEST-LEDGER, reports/) · WORK_LOG.md ·
             4 thư mục docs/_snapshot-2026-08-16-* · kho báo cáo công khai
   KHÔNG ĐỤNG: src/ · CSDL · máy vận hành · phiên bản (không bump) · 3 thư mục sao lưu ngoài gốc ·
             lịch sử kho mã riêng

3. BẰNG CHỨNG
   npm run test:gov-gates → exit 0 (gồm check:governance 5 bản byte-identical, mot-nguon-luat 17/17,
     clause-count, ref-exists 77/77, bao-cao-cong-khai 26/26) → FILE/RUNTIME_PROVEN
   kiem-an-toan-bao-cao-cong-khai --selftest → 16/16 → FILE_PROVEN
   test:report-gate --selftest → 7/7; mã bịa 1234567 → TRƯỢT (kiểm ngược) → FILE_PROVEN
   mot-nguon-luat kiểm ngược [8a] gỡ dòng /backups/ → đỏ; [8b] cắm tệp luật → đỏ; khôi phục → xanh
   bản lấy kho công khai về mới (CRLF) → bảng KHỚP, 7/7 tệp .sha256 OK → RUNTIME_PROVEN
   lịch sử kho công khai: 256/256 email ẩn danh, 256/256 thông điệp sạch, 0 commit còn chứa
     nội dung đã gỡ → RUNTIME_PROVEN

4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #263 · #264 · #265 · #266 · #267 · #268 · #269 (và #229 gắn SUPERSEDED bởi #267)

5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · commit (điền sau khi đẩy) · file QUAN-TRI-DA-CONG-CU-DOT-2-20261220.md

6. CÒN SÓT / CHƯA LÀM
   - Gom 3 thư mục sao lưu ngoài gốc về backups/ (DEBT-205) — chờ duyệt
   - Phân tầng luật (DEBT-206) — chờ duyệt
   - Kịch bản sao lịch sử công cụ có danh sách cấm (DEBT-205 mục f)
   - Cấu hình chặn backups/ cho TypeScript · ESLint · Cursor · VS Code (DEBT-205 mục e)
   - Rà tay 10 ảnh/PDF ở kho công khai

7. ĐANG CHỜ OWNER
   - Duyệt phương án gom sao lưu + bảng T1–T8 → chặn: DEBT-205
   - Duyệt phân tầng luật → chặn: DEBT-206 (Codex/Antigravity vẫn không đọc tới §G5/§G7)
   - Xoá 3 thư mục rỗng · vùng demo · nơi sao lưu ngoài máy · sao lưu dự án khác nằm nhầm chỗ

8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Anh duyệt (hoặc sửa) phương án gom sao lưu ở mục 4 bản quy hoạch.

9. CHƯA XÁC MINH ĐƯỢC
   - Antigravity có nạp .antigravityrules không — tài liệu của nó không nhắc tới — Ai: Owner mở Antigravity

10. TRẠNG THÁI CHUNG
   [x] PROVISIONAL  — phần làm được đã đủ bằng chứng; thiếu duyệt của Owner cho gom sao lưu và phân tầng
                      luật; điều kiện lên PASS: Owner duyệt + làm xong T1–T8, L1–L2

11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   Phiên có bị nén ngữ cảnh không: CÓ
   Đã đọc lại sau nén: CLAUDE.md (luật, tiêm lại) · path-registry.md · tool-entrypoints.md ·
   tech-debt.md (DEBT-202/203/204) · secret-exposure-status.md · OWNER-REQUEST-LEDGER.md (#229, #262–#269) ·
   docs/INDEX.md · completion-report-gate · mot-nguon-luat (mã nguồn cổng)
═══════════════════════════════════════════
```
