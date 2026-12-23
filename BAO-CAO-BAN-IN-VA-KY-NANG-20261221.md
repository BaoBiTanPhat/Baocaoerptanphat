# Bản in Báo Giá và bảy kỹ năng dùng chung · 21/12/2026

> **Bản công khai đã lọc** từ bản nội bộ `docs/reports/BAO-CAO-BAN-IN-VA-KY-NANG-20261221.md` (lược mã commit kho riêng và giá trị tiền mẫu cụ thể theo `GOV-PUBLIC-SAFE-001`).

## Phạm vi và tiêu chí đã chốt trước khi sửa

Sổ `#289` ghi *«chốt là bỏ nha em»*. Sổ `#291` ghi *«A cho cả Codex và Claude Code»*, theo câu hỏi về bảy kỹ năng gọi đích danh, giữ nguyên 128 kỹ năng cũ và chỉ gọi đích danh sau kiểm thử. Áp dụng phương án A ở §6–7 của [`QUY-HOACH-KY-NANG-20261221.md`](QUY-HOACH-KY-NANG-20261221.md).

| Việc | Cách kiểm và ngưỡng đạt |
|---|---|
| Nhãn tổng | Cả 0, 1 và nhiều phương án đều hiện đúng một «Tổng tiền hàng», không còn hậu tố «(phương án đã chọn)». Giữ phép tính và cảnh báo lệch tiền; đối chiếu bản màu và bản thang xám. |
| Kỹ năng | 7 thao tác lặp (T3, T4, T6, T7, T8, T11, T12) mỗi việc 1 nguồn duy nhất, kiểm đường dẫn, lệnh, trường hợp dùng và không dùng. Không thao tác trên máy vận hành. |
| Bảo toàn | 128/128 mã băm kỹ năng cũ khớp nguyên vẹn. Không đổi nhãn, gộp hay bật tự nạp/tự thi hành. |
| Phát hành cục bộ | Mỗi công cụ (Codex · Claude Code) nhận 7 bản khớp byte với nguồn, chặn gọi ngầm; cổng kiểm bắt bản sai, thiếu, thừa. |

## Kết quả kiểm tra tại máy · 21–22/12/2026

### 1. Bản in Báo Giá (`#289`)
- Bỏ hẳn hậu tố «(phương án đã chọn)» ở dòng tổng tiền hàng cho mọi số lượng phương án; giữ nguyên bố cục, cột Ghi Chú, dải cam đậm, sọc trắng/cam nhạt, logo ngang gốc và hình mờ giữa trang.
- Kiểm tự động `npm run test:ban-in-bao-gia`: **101/101 PASS** (3 ca 0/1/nhiều phương án cùng bắt được lỗi trên mã cũ); đã đối chiếu đủ 12 trang của 5 PDF minh hoạ (cả màu và thang xám).

### 2. Bảy kỹ năng gọi đích danh (`#291`)
- Nguồn duy nhất tại `.cursor/skills/<tên>/SKILL.md`, phân phối byte-identical cho Codex (`.agents/skills/` kèm `allow_implicit_invocation: false`) và Claude Code (`.claude/skills/` kèm `disable-model-invocation: true`):
  - `erp-public-report` (`R3_RELEASE`) · `erp-debt-ledger` (`R1_CODE`) · `erp-scoped-commit` (`R3_RELEASE`) · `erp-print-preview` (`R1_CODE`) · `erp-vps-readonly` (`R2_DATA_OR_AUTH`) · `erp-notion-handoff` (`R1_CODE`) · `erp-windows-dev` (`R2_DATA_OR_AUTH`).
- Kết quả đo: **128/128** kỹ năng cũ khớp băm; Codex CLI và Claude Code CLI đều nhận diện đủ **7/7** kỹ năng dự án; bộ định tuyến đạt **245/245** (14 lượt đúng · 70 ca âm); cổng `npm run test:skill-distribution` PASS.

### 3. M3 · Đơn Hàng (`#287`, `DEBT-172`)
- Bỏ 3 chỗ tạo mã khách giả trên màn Đơn Hàng; chỉ hiển thị mã nghiệp vụ từ danh sách khách đã lọc theo quyền, thiếu tên hiện «Không xác định». Kiểm 5 tình huống trên Chrome ở 3 cỡ màn hình đều đạt.
- Ghi nhận `DEBT-211` để đối chiếu lần chỉnh cũ của `audit-ui`. TypeScript và build 30/30 trang đạt; phiên bản giữ nguyên `V1.00.371`.

## Gói bàn giao Notion · `HANDOFF_PACKAGED`

| Mục | Nguyên văn và mốc | Phạm vi | Đích | Bằng chứng | Chưa chứng minh |
|---|---|---|---|---|---|
| `#289` (tiếp `#277`) | *«chốt là bỏ nha em»* · 21/12/2026 21:45 +07 | Bỏ hậu tố «(phương án đã chọn)» ở dòng tổng mọi bản in Báo Giá. Không suy duyệt toàn mẫu hay Đơn Hàng. | M3 · Báo Giá (trang đích CHƯA XÁC ĐỊNH) | CODE + UI mẫu minh hoạ: `101/101`, 5 PDF, giữ nguyên `V1.00.371` | Duyệt toàn mẫu, máy vận hành và đồng bộ Notion |

```text
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   Bỏ hậu tố dòng tổng bản in Báo Giá (#289), phát hành tại máy 7 kỹ năng gọi đích danh (#291) và sửa 3 chỗ hiện mã khách giả trên Đơn Hàng (#287).
2. PHẠM VI
   ĐỤNG mã hiển thị M3, 7 kỹ năng mới, công cụ kiểm thử, danh mục, sổ và tài liệu.
   KHÔNG ĐỤNG 128 kỹ năng cũ, năm tệp luật, dữ liệu vận hành, quyền và số phiên bản V1.00.371.
3. BẰNG CHỨNG
   CODE: test:ban-in-bao-gia 101/101 · test:skill-router 245/245 · tsc/build 30/30. FILE_PROVEN: 128/128 băm cũ · 14 bản sao khớp byte · 2 CLI nhận diện 7/7. UI_PROVEN: 12 trang PDF minh họa và 5 ca mã khách ở 3 cỡ màn hình.
4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #288, #289, #290, #291 (gói bàn giao Notion #289 ở bảng trên).
5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · commit chính commit đưa tệp này lên (tệp không tự chứa mã của mình — sổ #253 · #283) · file BAO-CAO-BAN-IN-VA-KY-NANG-20261221.md
6. CÒN SÓT / CHƯA LÀM
   DEBT-152 chờ duyệt toàn mẫu (đã xử lý tiếp ở báo cáo 22/12), DEBT-172 còn màn khác, DEBT-073 và DEBT-211 còn mở.
7. ĐANG CHỜ OWNER
   Duyệt toàn bộ mẫu Báo Giá trước khi dựng mẫu in Đơn Hàng (đã giải quyết ở báo cáo ngày 22/12).
8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Dựng mẫu in Đơn Hàng theo mẫu Báo Giá sau khi được duyệt.
9. CHƯA XÁC MINH ĐƯỢC
   Chưa đo phiên mô hình nạp và chạy thực tế từng kỹ năng; chưa kiểm trên máy vận hành.
10. TRẠNG THÁI CHUNG
   [x] PROVISIONAL — đã kiểm đầy đủ tại máy phát triển, chờ duyệt mẫu và xác minh vận hành.
11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   CÓ. Đã đọc lại AGENTS.md §G5 và §G7.8, UI-STANDARD.md, bảng kiểm, path-registry, tool-entrypoints, sổ Owner, sổ nợ và quy hoạch kỹ năng.
═══════════════════════════════════════════
```
