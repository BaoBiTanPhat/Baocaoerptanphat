# R001 (AG) · Phân Tầng Bộ Luật 3 Tầng, Chính Sách Dữ Liệu TEST/FINAL & Dọn Gốc Dự Án · 23/12/2026

> **Số hiệu tuần tự:** `R001` · **Mã công cụ:** `AG` (Antigravity) · **Bản công khai đã lọc** từ `docs/reports/R001-AG-QUY-HOACH-PHAN-TANG-LUAT-VA-DON-DEP-20261223.md` (lược mã commit kho riêng và đường dẫn tuyệt đối máy cá nhân theo `GOV-PUBLIC-SAFE-001`).
> **Sổ Yêu Cầu Owner:** `#297` (báo cáo tuần tự theo công cụ + 1 luật đồng bộ không cắt bỏ) · `#298` (chính sách giai đoạn dữ liệu TEST vs FINAL, riêng `dm_dia_chi_vn` = FINAL) · `#299` (dọn dẹp, tinh gọn, phân tầng tham chiếu 3 tầng kèm chỉ mục rõ ràng).
> **Chỉ mục báo cáo chung (nội bộ):** `docs/reports/INDEX-BAO-CAO.md` · **Số hiệu kế tiếp:** `R002`.

---

## 1. Bối cảnh & Yêu cầu Owner đã khoá (`#297` · `#298` · `#299`)

1. **Một bộ luật chung đồng bộ cho mọi công cụ & agent — KHÔNG cắt bỏ nội dung (`#297`, `#299`):**
   - Thực trạng đo trước khi sửa: 5 tệp cửa vào (`.cursorrules` · `.antigravityrules` · `AGENTS.md` · `CLAUDE.md` · `GEMINI.md`) giống nhau từng byte nhưng dung lượng đạt **154.666 byte** (V3.3). Cơ chế tự nạp của **Antigravity cắt ở 24.000 byte** (đo trực tiếp trong phiên: cắt mất 130.792 byte) và **Codex cắt ở 32.768 byte** — khiến toàn bộ §G5, §G7 và §V nằm ngoài phần hai công cụ này tự đọc.
   - Giải pháp thi hành theo mô hình **3 tầng — 0 byte rơi rụng** (`DEBT-206`):
     - **Tầng 0 — LÕI ĐIỀU PHỐI (20.024 byte ≤ 24.000 byte, đồng bộ BYTE-IDENTICAL trên cả 5 tệp cửa vào):** chứa đủ §A1–§A8, tóm tắt MUST/CẤM + con trỏ tệp của **đủ 43 mã luật**, khối `BÁO CÁO KẾT THÚC` 11 trường (§G5), enum `NOTION_SYNC_STATE` (§F3) và bảng chỉ mục §V ⇒ Antigravity, Codex, Claude Code, Cursor, Gemini đều nạp **100% không bị cắt cụt**.
     - **Tầng 1 — TOÀN VĂN LUẬT (`.governance/rules/01..04-*.md` + `README.md`):** lưu **NGUYÊN VĂN 100%** mọi điều luật V3.3 (bảo chứng SHA-256 từng khối) cộng 3 luật mới (§A6, §A7, §A8).
     - **Tầng 2 — LỊCH SỬ & LƯU TRỮ (`.governance/rules/LICH-SU-LUAT.md` + `.governance/ARCHIVE-LEGACY-RULESET.md`):** lưu **NGUYÊN VĂN 100%** tiêu đề V3.3 và bảng §W lịch sử sửa luật.
2. **Quy chuẩn lưu báo cáo tuần tự dùng chung cho mọi công cụ trong `docs/reports/` (`#297`):**
   - Ban hành **§A7 `GOV-REPORT-NAMING-SEQ-001`** và lập sổ `docs/reports/INDEX-BAO-CAO.md`.
   - Mọi báo cáo mới của bất kỳ công cụ nào đặt theo khuôn `R<NNN>-<MA_CONG_CU>-<CHU_DE_NGAN>-<YYYYMMDD>.md` với mã chuẩn: `AG` (Antigravity) · `CC` (Claude Code) · `CDX` (Codex) · `GEM` (Gemini) · `CUR` (Cursor) · `VSC` (VS Code khác). Số `R001`, `R002`… chạy nối tiếp toàn dự án.
   - 94 báo cáo lịch sử trong `docs/reports/` và các báo cáo cũ ở gốc `docs/` giữ nguyên vị trí theo `GOV-EDIT-PRESERVE-001`.
3. **Chính sách giai đoạn dữ liệu TEST vs FINAL (`#298`):**
   - Ban hành **§A6 `GOV-DATA-STAGE-POLICY-001`** và sổ trạng thái `.governance/registry/data-stage-policy.md`.
   - Hiện hành: **`DATA_STAGE = TEST`**. Dữ liệu nghiệp vụ là dữ liệu thử nghiệm cho tới khi Owner tuyên bố tường minh `FINAL`.
   - **Ngoại lệ ĐÃ `FINAL`:** khối địa chỉ hành chính quốc gia (`dm_dia_chi_vn` và `docs/Danh Mục Địa Chỉ VN/`) — bảo vệ tuyệt đối.
   - Trong giai đoạn `TEST`, **chỉ chặn** 3 nhóm: (1) mật khẩu hệ thống / khoá đăng nhập / SSH, (2) API key / token / secret, (3) lỗi hệ thống thực sự nghiêm trọng (RBAC, bảo mật, sập dịch vụ, build/deploy/schema, hỏng `dm_dia_chi_vn`).
4. **Dọn dẹp & tinh gọn nhất quán trong gốc dự án (`#299`):**
   - **`.agents/skills/`:** Gỡ 128 thư mục sao chép thừa chưa theo dõi Git (làm đỏ `test:skill-distribution`), giữ nguyên vẹn 7 kỹ năng gọi đích danh `#291` ở `.agents/skills/` & `.claude/skills/` và 135 kỹ năng nguồn ở `.cursor/skills/`.
   - **Gốc dự án:** Xoá 5 thư mục rỗng hoàn toàn (`.backup/` · `.restore-ui-backup/` · `Cursor/` · `demo/` · `demos/`), dời tệp sao lưu SQL và 7 tệp tạm vào `backups/` (đảo ngược được, 0 tệp luật nằm rời), gỡ bản trùng byte `demo-khach-hang-metronic.html` ở gốc (bản giống từng byte vẫn giữ ở `public/`), bổ sung `.cursorignore` và chặn `backups/**` trong `.vscode/settings.json`.

---

## 2. Kết quả kiểm chứng

| Cổng / Phép đo | Kết quả | Lớp bằng chứng |
|---|---|---|
| `npm run test:phan-tang-luat` | 13/13 PASS: 5 tệp cửa vào khớp byte (`20.024 / 24.000 byte`), 7/7 khối nguyên văn V3.3 khớp SHA-256 & tái tạo đúng 100% V3.3 gốc, đủ 43/43 mã luật ở Tầng 0 & Tầng 1, `R001` khớp `INDEX-BAO-CAO.md`, `data-stage-policy.md` hợp lệ | `FILE_PROVEN` |
| `npm run test:phan-tang-luat:selftest` | 6/6 PASS — 5/5 ca cố tình phá đều bắt đỏ | `CODE_PROVEN` |
| `npm run test:skill-distribution` | PASS (7 nguồn · 14 bản sao khớp byte · 7 chính sách Codex · 0 thư mục thừa) | `FILE_PROVEN` |
| `npm run test:gov-gates` (29 cổng con) + `npm run test:path-audit` + `npm run test:report-gate` | **29/29 cổng quản trị PASS (0 FAIL)** (gồm `test:mot-nguon-luat` 17/17 · `test:version-policy` 37/37 · `test:bao-cao-cong-khai:selftest` 16/16 · `test:bao-cao-cong-khai` 26/26 · `test:secret-scan` 0/0 · `test:pii-scan` 0) · `test:path-audit` **25/25 PASS** · `test:report-gate` **1/1 PASS** | `FILE_PROVEN` + `CODE_PROVEN` |
| Commit kho riêng & pre-commit hook thật | 32 tệp phạm vi V3.4 qua đủ 4/4 cổng pre-commit (`secret-scan` · `pii-scan` · `script-parse` · `ledger-dup-id`), giữ nguyên phiên bản ứng dụng `V1.00.371` theo §I3 | `FILE_PROVEN` + `CODE_PROVEN` |
| Bằng chứng nạp thật Antigravity sau nén phiên (24/12/2026) | Phiên Antigravity nạp lại trực tiếp `AGENTS.md` và `GEMINI.md` V3.4 (**20.024 byte**) **100% đầy đủ, 0 byte bị cắt cụt** | `RUNTIME_PROVEN` |

---

## 3. Gói bàn giao quyết định cho Notion (`GOV-NOTION-HANDOFF-001` §F1c)

| Mục sổ | Nguyên văn Owner + mốc thật | Phạm vi · điều CẤM mở rộng | Khu vực Notion đích | Bằng chứng | Điều CHƯA chứng minh |
|---|---|---|---|---|---|
| `#297` | 23/12/2026 22:39 +07 — *«…tất cả các báo cáo phân tích , phiên làm việc đều nhất quán lưu ở …\docs quy hoạch cho bài bảng và nối tiếp nhau với các tiền tố số hiệu liên quan đến công cụ . Và 1 điều là anh có dùng agent nào claude code / codex, hay gemini thì cũng dùng 1 luật chung cho toàn hệ thống…»* | Quy chuẩn đặt tên báo cáo tuần tự `R<NNN>-<MA_CONG_CU>-...` trong `docs/reports/` + giữ 1 bộ luật đồng bộ 5 bản byte-identical không mất điều luật. Không đụng luật Notion. | Trang Quản trị công cụ / Governance IDE (`CHƯA XÁC ĐỊNH`) | Luật §A7, §A8 (V3.4), `INDEX-BAO-CAO.md`, `test:phan-tang-luat` 13/13 PASS (`FILE_PROVEN`), Antigravity nạp thật 100% (`RUNTIME_PROVEN`) | Chưa đồng bộ Notion; chưa mở phiên Codex mới kiểm nạp trực tiếp |
| `#298` | 23/12/2026 22:39 +07 — *«…hệ thống đang vận hành test dữ liệu cũng chỉ là test chưa phải dữ liệu thật của công ty riêng địa chỉ là final vì đây là khối import theo địa danh quốc gia nha em. Giai đoạn nào anh nói là dữ liệu final thì anh sẽ nói. Em chỉ chặn các vấn đề mật khẩu của hệ thống , key api , hoặc các vấn đề hệ thống thực sự nghiêm trọng nha em»* | Giai đoạn dữ liệu hiện tại = `TEST`; riêng `dm_dia_chi_vn` (`docs/Danh Mục Địa Chỉ VN/`) = `FINAL`. CẤM tự chuyển sang `FINAL` khi chưa có lệnh Owner; CẤM nới cổng bảo vệ mật khẩu/API key hoặc kho công khai. | Chính sách dữ liệu & Go-live (`CHƯA XÁC ĐỊNH`) | Luật §A6 (V3.4), `.governance/registry/data-stage-policy.md`, `test:secret-scan` PASS (`FILE_PROVEN`) | Chưa kiểm trực tiếp máy vận hành; chưa đồng bộ Notion |
| `#299` | 23/12/2026 22:39 +07 — *«hiểu 3 thì em nên dọn dẹp , tinh gọn nhất quán duy nhất , gộp tách xóa để sống chung hòa nhập thật nhịp nhàng nha em. Lưu ý quy tắc phân tầng tham chiếu chỉ mục cụ thể rõ ràng để ứng dụng cho dự án nhanh chóng nha em.»* | Dọn trong gốc dự án & `.agents/skills/` + phân tầng tham chiếu 3 tầng cho bộ luật. CẤM xoá kho sao lưu ngoài gốc hoặc 135 kỹ năng nguồn `.cursor/skills/`. | Quản trị gốc dự án & phân tầng luật (`CHƯA XÁC ĐỊNH`) | `test:skill-distribution` PASS, `test:phan-tang-luat` PASS, `DEBT-206` ĐÃ XỬ LÝ, `DEBT-205` ĐANG XỬ LÝ (`FILE_PROVEN`) | Kho sao lưu lạnh ngoài gốc chưa đụng tới; không sửa mã ứng dụng `src/` |

`notion_sync_state` cho cả ba mục `#297` · `#298` · `#299`: **`HANDOFF_PACKAGED`**.

---

```text
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   - Ghi nhận 3 quyết định Owner #297, #298, #299 vào Sổ Yêu Cầu Owner.
   - Triển khai bộ luật 3 tầng V3.4 (GOV-TIERED-RULESET-001): 5 bản cửa vào đồng bộ byte-identical ở 20.024 byte <= 24.000 byte (Antigravity đã RUNTIME_PROVEN nạp 100% không cắt cụt), bảo toàn 100% nguyên văn V3.3 (7 khối SHA-256) trong .governance/rules/ + thêm §A6, §A7, §A8.
   - Lập sổ chính sách dữ liệu .governance/registry/data-stage-policy.md (DATA_STAGE = TEST; dm_dia_chi_vn = FINAL).
   - Lập chuẩn và chỉ mục báo cáo tuần tự đa công cụ docs/reports/INDEX-BAO-CAO.md (mã AG/CC/CDX/GEM/CUR/VSC, bắt đầu R001).
   - Dọn 128 thư mục sao chép thừa trong .agents/skills/ (giữ đủ 7 kỹ năng #291 và 135 nguồn .cursor/skills/), dọn 5 thư mục rỗng gốc, dời tệp sao lưu/tạm vào backups/, gỡ trùng demo HTML ở gốc, thêm .cursorignore và chặn backups/** trong .vscode/settings.json.
   - Dựng cổng npm run test:phan-tang-luat (+ --selftest), cập nhật các cổng quản trị, commit gọn trên nhánh main và đẩy trọn bộ 5 báo cáo 21–23/12/2026 lên kho báo cáo công khai.
2. PHẠM VI
   ĐỤNG    : 5 tệp luật · .governance/rules/* · .governance/registry/* · docs/{INDEX.md, OWNER-REQUEST-LEDGER.md, WORKSPACE-MAP.md} · docs/reports/{INDEX-BAO-CAO.md, R001-AG-*.md} · WORK_LOG.md · .agents/skills/ (128 bản sao chưa theo dõi) · gốc dự án (5 thư mục rỗng, tệp tạm vào backups/, gỡ trùng demo HTML) · .cursorignore · .vscode/settings.json · scripts cổng quản trị · package.json · kho báo cáo công khai Baocaoerptanphat.
   KHÔNG ĐỤNG: src/ · migrations/ · CSDL local/VPS · máy vận hành · số phiên bản ứng dụng V1.00.371 (giữ nguyên theo §I3) · 135 kỹ năng nguồn .cursor/skills/ · kho sao lưu ngoài gốc.
3. BẰNG CHỨNG
   npm run test:phan-tang-luat → 13/13 PASS (20.024B <= 24.000B, 7/7 khối V3.3 khớp SHA-256) → FILE_PROVEN
   npm run test:phan-tang-luat:selftest → 6/6 PASS (5/5 ca phá bắt đỏ) → CODE_PROVEN
   npm run test:skill-distribution → PASS (0 thư mục thừa, 7/7 kỹ năng #291 khớp) → FILE_PROVEN
   npm run test:gov-gates (29/29 cổng) · test:path-audit (25/25) · test:report-gate (1/1) → PASS → FILE_PROVEN + CODE_PROVEN
   Antigravity nạp lại Tầng 0 sau nén phiên → 20.024/20.024 byte (0 byte cắt cụt) → RUNTIME_PROVEN
4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #297, #298, #299 (gói bàn giao Notion ở mục 3 phía trên)
5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · commit chính commit đưa tệp này lên (tệp không tự chứa mã của mình — sổ #253 · #283) · file R001-AG-QUY-HOACH-PHAN-TANG-LUAT-VA-DON-DEP-20261223.md (cùng đợt 4 báo cáo 21–22/12)
6. CÒN SÓT / CHƯA LÀM
   - DEBT-205 phần ngoài gốc (kho sao lưu lạnh ngoài gốc và sao lưu lịch sử trò chuyện ngoài máy — DEBT-200) giữ ĐANG XỬ LÝ.
   - Phát hành gói M3 (#296) lên máy vận hành và cập nhật mật khẩu quản trị VPS vào sổ bí mật nội bộ (DEBT-185) vẫn là bước nghiệp vụ kế tiếp.
7. ĐANG CHỜ OWNER
   - Tự cập nhật mật khẩu quản trị VPS mới đổi ngày 20/12 vào sổ bí mật nội bộ (DEBT-185) và duyệt kiểm chỉ đọc điều kiện phát hành M3 (#296) lên máy vận hành để khép M3 và mở M4.
8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Kiểm chỉ đọc điều kiện phát hành gói M3 (#296) lên máy vận hành sau khi Owner cập nhật sổ bí mật (DEBT-185) và xác nhận.
9. CHƯA XÁC MINH ĐƯỢC
   - Máy vận hành (VPS) và đồng bộ Notion chưa đo trực tiếp trong phiên này.
   - Phiên Codex mới tự nạp Tầng 0 (20.024B <= 32.768B) chưa mở kiểm trực tiếp trong phiên này (Antigravity đã RUNTIME_PROVEN 100%).
10. TRẠNG THÁI CHUNG
   [x] PASS — toàn bộ #297, #298, #299 đã hoàn tất, kiểm chứng đủ cổng, commit kho mã và công bố lên kho báo cáo công khai.
11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   Phiên bị nén: CÓ (00:08 24/12/2026). Đã đọc lại toàn phần các tệp luật V3.4 (tự nạp đủ 20.024B), docs/UI-STANDARD.md, UI-ACCEPTANCE-CHECKLIST.md, ui-standard-sources.md, docs/INDEX.md, docs/WORKSPACE-MAP.md, path-registry.md, tool-entrypoints.md, data-stage-policy.md, INDEX-BAO-CAO.md, R001-AG, các báo cáo 21–22/12 và các cổng quản trị liên quan.
═══════════════════════════════════════════
```
