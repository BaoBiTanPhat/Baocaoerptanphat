# SIẾT LUẬT: MỘT NGUỒN LUẬT CHO MỌI CÔNG CỤ — 20/12/2026

> Viết cho: Owner. Báo cáo kết thúc work package phiên 20/12/2026 (Agent IDE: Claude Code, chạy trong VS Code).
> Mục Sổ Yêu Cầu Owner: `#262`. Nợ mới: `DEBT-202` · `DEBT-203` · `DEBT-204`.

---

## 1. BỐN YÊU CẦU CỦA OWNER — BỐN KẾT QUẢ

Nguyên văn: *«dự án sử dụng nhiều công cụ antigravity, cursos, vs code, với nhiều agent code khác nhau như claude code và codex của gpt v.v.. do đó cần siết luật»*

| Yêu cầu | Kết quả | Ở đâu |
|---|---|---|
| Chốt **gốc dự án** | ✅ Đã có sẵn trong sổ đường dẫn từ 09/08/2026 — nay Owner **xác nhận lại**, ghi rõ ngày và mã sổ | `.governance/registry/path-registry.md` mục A2 |
| Chốt **nơi đặt báo cáo** | ✅ `docs/` — báo cáo phiên ở `docs/reports/`. Cổng máy **chặn** báo cáo nằm ở gốc kho | `.governance/registry/path-registry.md` mục A2 |
| **Chỉ mục + changelog + lịch sử** đầy đủ | ✅ Lập **chỉ mục chung** và **changelog** (338 mục phiên bản) | `docs/INDEX.md` · `docs/CHANGELOG.md` |
| **Một nguồn luật**, cấm mỗi công cụ một kiểu | ✅ Luật mới §A4 vào **cả năm bản** + sổ ghi công cụ nào đọc tệp nào + cổng máy tự kiểm | §A4 `GOV-ONE-RULESET-ALL-TOOLS-001` · `.governance/registry/tool-entrypoints.md` |

---

## 2. HAI QUYẾT ĐỊNH THIẾT KẾ — VÌ SAO LÀM VẬY

**Gốc dự án ghi vào SỔ ĐƯỜNG DẪN, không ghi thẳng vào luật.** Chính bộ luật (§B3 mục 2) **cấm** đặt đường dẫn tuyệt đối trong thân luật. Lý do có thật: gốc dự án **đã đổi chỗ hai lần** trong quá khứ, mỗi lần đổi là mọi chỗ ghi cứng đều sai. Nay luật chỉ nói *"tra sổ đường dẫn"*; đổi chỗ thì sửa **một dòng ở sổ**, không phải sửa năm tệp luật.

**Changelog là BẢN SINH, không viết tay.** Changelog thật của dự án **đã nằm sẵn** trong `src/lib/version.ts` (338 mục). Viết tay thêm một tệp changelog nữa sẽ tạo **nguồn thứ hai** — đúng thứ anh dặn tránh. Nên `docs/CHANGELOG.md` do máy sinh ra từ nguồn đó (`npm run sinh:changelog`), và cổng máy báo đỏ nếu ai sửa tay hoặc nguồn đổi mà chưa sinh lại.

---

## 3. CÔNG CỤ NÀO ĐỌC LUẬT NÀO

Đo trước khi sửa: năm tệp luật **giống hệt nhau từng byte** (cùng một chuỗi băm). Sau khi sửa: **vẫn giống hệt nhau**.

| Công cụ / agent | Tệp nó tự đọc |
|---|---|
| Cursor | `.cursorrules` |
| Antigravity | `.antigravityrules` |
| Claude Code (dòng lệnh · trong VS Code · ứng dụng) | `CLAUDE.md` |
| Codex của GPT · agent đọc chuẩn AGENTS | `AGENTS.md` |
| Gemini | `GEMINI.md` |

**VS Code tự nó không có luật riêng** — luật đến từ agent chạy bên trong nó. Đo: `.vscode/settings.json` chỉ có cấu hình trình soạn thảo, **0** chỉ thị agent.

⚠️ **Trợ lý lập trình tích hợp sẵn của VS Code hiện KHÔNG có luật** (đo: không có tệp hướng dẫn của nó). Nếu anh định dùng trợ lý đó cho dự án, phải thêm một bản sao trước — sổ cửa vào đã ghi sẵn bốn bước.

**Thêm công cụ mới về sau:** chép **một bản sao giống hệt** + khai vào sổ cửa vào + thêm vào cổng so năm bản. **CẤM** viết luật riêng cho một công cụ.

---

## 4. CỔNG MÁY MỚI — `npm run test:mot-nguon-luat`

Đọc **dữ liệu thật** của kho, không dùng mẫu viết sẵn. Đã nối vào bộ cổng quản trị chung `test:gov-gates`.

| Mục | Kiểm gì |
|---|---|
| [1] | Năm tệp cửa vào tồn tại · giống hệt nhau · trùng danh sách mà cổng so-năm-bản đang so · đều chứa luật §A4 |
| [2] | Không tệp luật Cursor nào bật tự áp ngoài năm bản; tệp mới phải được khai |
| [3] | Không có tệp luật riêng của công cụ khác ở gốc kho (Windsurf, Cline, trợ lý VS Code…) |
| [4] | Bản sao luật lồng trong thư mục con phải được khai — xuất hiện bản mới ⇒ đỏ |
| [5] | Mọi đường dẫn trong chỉ mục có thật · mọi tệp sổ/quy trình đều có mặt trong chỉ mục |
| [6] | Changelog khớp nguồn |
| [7] | Không có báo cáo nằm ở gốc kho |

**Kết quả: 14 PASS / 0 FAIL.** Lần chạy đầu cổng **bắt đúng 3 lỗi của chính em** trong chỉ mục (viết tên tệp thiếu đường dẫn) — đã sửa.

**Kiểm ngược — cố tình gây lỗi để chứng minh cổng bắt được thật:**

| Gây lỗi | Cổng |
|---|---|
| Thêm tệp luật riêng của Windsurf ở gốc kho | ĐỎ ✅ |
| Thêm một bản sao luật lồng mới trong thư mục con | ĐỎ ✅ |
| Sửa tay changelog | ĐỎ ✅ |
| Đặt một báo cáo ở gốc kho | ĐỎ ✅ |
| Bật tự áp cho một tệp luật Cursor | ĐỎ ✅ |
| Làm lệch một trong năm bản luật | ĐỎ ✅ |

**6/6 bắt được.** Sau khi hoàn trả, mọi tệp khớp lại đúng chuỗi băm ban đầu và cổng xanh trở lại.

---

## 5. PHÁT HIỆN KHI LÀM — NÓI THẲNG

**(a) 12 bản sao luật CŨ nằm lồng trong thư mục con — `DEBT-202`, chờ anh chọn.** Bốn thư mục ảnh chụp ngày 16/08/2026 mỗi thư mục chứa một bộ `CLAUDE.md` · `AGENTS.md` · `GEMINI.md` đời cũ. Theo tài liệu công cụ, Claude Code, Codex và Gemini **có thể nạp** các tệp này khi làm việc trong thư mục đó — tức một agent có thể bị "tiêm" luật cũ. Em **không tự đổi tên** vì sổ phơi nhiễm ghi đây là hồ sơ lịch sử cấm sửa, và tệp đối chiếu của chúng kiểm **theo tên tệp**. Trong lúc chờ: đã khai đủ cả 14 tệp vào sổ cửa vào, luật cấm agent coi chúng là luật hiện hành, cổng đỏ nếu có bản lồng **mới**.

**(b) Lỗi của chính em hôm 23/11 — `DEBT-203`, đã vá nội dung.** Báo cáo công khai ngày 23/11 đã lộ **mã commit kho riêng** và **đường dẫn thư mục trên máy chủ**. Nguyên nhân: em chạy cổng an toàn **trước khi** chép báo cáo sang kho công khai — cổng quét thư mục đó nên lúc ấy **chưa thấy tệp**, báo xanh giả; sau đó em còn điền thêm mã commit và đẩy lại mà **không chạy lại cổng**. Đã gỡ cả hai khỏi bản công khai và chạy lại cổng **sau** khi chép: **7/7 sạch**. Rủi ro đánh giá là **thấp** (mã commit kho riêng không dùng được nếu không có quyền vào kho; thư mục kia là mặc định ai dùng PM2 cũng biết). Hai giá trị đó **vẫn nằm trong lịch sử git** của kho công khai — gỡ hẳn phải viết lại lịch sử, em **không tự làm**.

**(c) Nguồn changelog thiếu và trùng — `DEBT-204`.** Trong `src/lib/version.ts`: **không có mục** cho `V1.00.367` và `V1.00.368`; **8 phiên bản xuất hiện hai lần**. Changelog sinh ra trung thực đúng như nguồn — không tự bù, không tự gộp. Sửa nguồn là sửa tệp trong `src/`, để gộp vào lần phát hành kế tiếp.

---

## 6. GÓI BÀN GIAO VỀ NOTION (`GOV-NOTION-HANDOFF-001` §F1c)

| Trường | Nội dung |
|---|---|
| Mã mục sổ | `#262` |
| Nguyên văn Owner + mốc thật | *«dự án sử dụng nhiều công cụ antigravity, cursos, vs code, với nhiều agent code khác nhau như claude code và codex của gpt v.v.. do đó cần siết luật là: root là … — báo cáo … docs — tất cả lập chỉ mục tham chiếu, và cho changelog và history đầy đủ nha em — sử dung 1 nguồn, luật chung tránh mỗi công cụ mỗi tool làm 1 kiểu nha em»* — 20/12/2026 |
| Phạm vi áp dụng | Bộ luật Agent IDE (năm tệp) + sổ đường dẫn + chỉ mục + changelog của dự án ERP |
| Điều CẤM mở rộng | Không áp sang luật của Agent Notion (hai cuốn luật riêng, §C3) · không đổi mô hình năm bản byte-identical · không dời báo cáo lịch sử đang nằm ở gốc `docs/` |
| Trang Notion cần sửa | **CHƯA XÁC ĐỊNH** — đề xuất: trang mô tả luật Agent IDE / quản trị công cụ |
| Bằng chứng | Luật §A4 (năm bản cùng chuỗi băm) · cổng `test:mot-nguon-luat` 14/14 + kiểm ngược 6/6 · lớp bằng chứng: `FILE_PROVEN` |
| ĐIỀU CHƯA CHỨNG MINH | Chưa đo thực tế từng công cụ (Cursor, Antigravity, Codex, Gemini) có **thật sự** nạp đúng tệp cửa vào ghi trong sổ — mới dựa trên tài liệu công cụ và đo được Claude Code. Chưa đo công cụ nào nạp bản sao lồng. |
| `notion_sync_state` | `HANDOFF_PACKAGED` |

---

```
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   - Ghi Sổ Yêu Cầu Owner mục #262 TRƯỚC khi sửa (§F1b), cập nhật kết quả sau khi xong.
   - Luật mới §A4 GOV-ONE-RULESET-ALL-TOOLS-001 vào cả năm tệp luật, byte-identical;
     §V thêm 2 dòng chỉ mục; §W thêm 1 dòng lịch sử; nâng bản luật 3.1 → 3.2.
   - Sổ cửa vào mới .governance/registry/tool-entrypoints.md (công cụ → tệp luật).
   - path-registry.md thêm mục A2: gốc dự án (Owner xác nhận lại) + nơi đặt báo cáo.
   - docs/INDEX.md (chỉ mục chung) · docs/CHANGELOG.md sinh từ src/lib/version.ts (338 mục)
     · scripts/sinh-changelog.mjs (đọc được cả hai kiểu dòng đầu mục của nguồn).
   - Cổng mới test:mot-nguon-luat (7 nhóm, 14 điều) nối vào test:gov-gates; cổng so năm
     bản thêm 3 tệp tham chiếu + 1 dấu an toàn.
   - Vá báo cáo công khai 23/11 (lộ mã commit kho riêng + đường dẫn máy chủ).
   - Ghi DEBT-202 · DEBT-203 · DEBT-204.

2. PHẠM VI
   ĐỤNG    : 5 tệp luật · .governance/registry/{tool-entrypoints.md, path-registry.md,
             tech-debt.md} · docs/{INDEX.md, CHANGELOG.md, OWNER-REQUEST-LEDGER.md} ·
             docs/reports/ (2 tệp) · scripts/{sinh-changelog.mjs, check-governance-sync.ts}
             · scripts/tests/{mot-nguon-luat.test.mjs, kiem-an-toan-bao-cao-cong-khai.mjs}
             · package.json · kho công khai (1 báo cáo cũ + 1 báo cáo mới + trang bìa)
   KHÔNG ĐỤNG: src/ · CSDL · máy vận hành · số phiên bản · thư mục ảnh chụp lịch sử

3. BẰNG CHỨNG
   sha256 năm tệp luật trước/sau → cùng một chuỗi băm cả hai lần → FILE_PROVEN
   npm run test:mot-nguon-luat → 14 PASS / 0 FAIL → FILE_PROVEN
   kiểm ngược 6 ca cố tình gây lỗi → 6/6 cổng ĐỎ, hoàn trả khớp băm → FILE_PROVEN
   npm run test:gov-gates → chạy hết; FAIL duy nhất = báo cáo công khai 23/11 → đã vá →
     test:bao-cao-cong-khai 7/7 PASS trên nội dung thật
   npm run test:ledger-dup-id → PASS

4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #262

5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · commit 6df205c · file
       SIET-LUAT-MOT-NGUON-DA-CONG-CU-20261220.md
       Kho riêng: đã đẩy (mã commit kho riêng chỉ ghi ở bản nội bộ — cổng an toàn công khai cấm lộ).

6. CÒN SÓT / CHƯA LÀM
   - DEBT-202: 12 bản sao luật cũ lồng trong thư mục ảnh chụp — chờ Owner chọn A/B/C.
   - DEBT-203: hai giá trị bị lộ hôm 23/11 vẫn nằm trong lịch sử git kho công khai.
   - DEBT-204: nguồn changelog thiếu V1.00.367/368 và có 8 mục trùng.
   - Chưa đo thực tế Cursor/Antigravity/Codex/Gemini nạp đúng tệp cửa vào.

7. ĐANG CHỜ OWNER
   - Chọn A/B/C cho 12 bản sao luật lồng (DEBT-202) → không chặn việc gì đang chạy.
   - Có viết lại lịch sử kho công khai hay không (DEBT-203) → đề xuất: KHÔNG.
   - (Việc cũ, vẫn chặn vận hành) duyệt bố cục bản in báo giá (DEBT-152).

8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Owner trả lời A, B hoặc C cho DEBT-202 — một chữ là đủ.

9. CHƯA XÁC MINH ĐƯỢC
   - Từng công cụ có thật sự nạp đúng tệp cửa vào ghi trong sổ hay không — mới đo được
     Claude Code. Ai xác minh: chính từng công cụ, bằng một câu hỏi thử khi mở phiên.
   - Công cụ nào nạp bản sao luật lồng — dựa trên tài liệu công cụ, chưa đo.

10. TRẠNG THÁI CHUNG
   [x] PASS — bốn yêu cầu đã làm xong, có cổng máy và kiểm ngược; phần chờ Owner không
       chặn việc gì đang chạy.

11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   Phiên có bị nén ngữ cảnh không: CÓ (trước đợt này).
   Đã đọc lại sau nén: CLAUDE.md (§A1 · §A3 · §B3 · §F1b · §F1c · §G5 · §G7.0 · §G7.7 ·
   §G7.10 · §V · §W) · .governance/registry/path-registry.md · scripts/check-governance-sync.ts
   · scripts/tests/kiem-an-toan-bao-cao-cong-khai.mjs · scripts/tests/completion-report-gate.test.mjs
   · src/lib/version.ts (khối CHANGELOG). Việc này không đụng giao diện nên không đọc lại
   docs/UI-STANDARD.md.
═══════════════════════════════════════════
```
