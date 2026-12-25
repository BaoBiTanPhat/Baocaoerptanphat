# BÁO CÁO R011-AG — CẬP NHẬT CHUẨN THIẾT KẾ GIAO DIỆN & BỘ 65 TIÊU CHÍ NGHIỆM THU DÙNG LÂU DÀI (`#309`)

- **Số hiệu báo cáo:** `R011-AG`
- **Công cụ / Tác nhân:** Antigravity (`AG`) · Agent IDE
- **Ngày thực hiện:** `25/12/2026`
- **Mục Sổ Yêu Cầu Owner:** `#309` (`OWNER_LOCKED` · `HANDOFF_PACKAGED`)
- **Phạm vi:** Cập nhật tài liệu chuẩn giao diện duy nhất (`docs/UI-STANDARD.md` Doc `3.3 → 3.4`), bộ tiêu chí nghiệm thu (`docs/UI-ACCEPTANCE-CHECKLIST.md` Doc `1.3 → 1.4`, `60 → 65` tiêu chí), bảng nguồn chuẩn và chỉ mục tài liệu. **Không sửa mã nguồn ứng dụng, không đổi CSDL, không nâng phiên bản phát hành (giữ `V1.00.372`), không triển khai VPS.**

---

## 1. NĂM NHÓM TIÊU CHÍ CHUẨN HOÁ DÀI HẠN (RÚT TỪ `V1.00.371–V1.00.372`)

| # | Nhóm tiêu chí | Mục trong `UI-STANDARD.md` (Doc `3.4`) | Tiêu chí trong `UI-ACCEPTANCE-CHECKLIST.md` (Doc `1.4`) |
|---|---|---|---|
| **1** | **Ba khoá thẩm mỹ & mật độ màn đầu:** sát viền (không đệm kép `PageHeader` list `px-0`, Form/Wizard Sheet `px-3 sm:px-4`), tối ưu không gian (`1280×720` thấy nhiều dòng ngay màn đầu & không cắt cột cuối; `390×844` bảng `0px` tràn ngang & dòng đầu ở nửa trên), bo góc thanh mảnh nhẹ (`rounded-md` 6px, viền mảnh, bóng vừa, icon đầu trang `shrink-0`, badge 1 dòng `whitespace-nowrap`) | `§4.1` · `§4` · `§15` | `N3.7` (mới) |
| **2** | **Ba nhóm bố cục Mobile/Tablet (`< 1024px`) — không ép 1 kiểu:** Website/Desktop `>= 1024px` giữ nguyên 100% 2 cột. Dưới `1024px`: Nhóm 1 Danh mục gọn dùng Bottom Sheet `~88dvh` + `‹ Trước / Sau ›` (`variant="sheet"`); Nhóm 2 Chứng từ dài dùng Toàn màn chi tiết 2A có thanh quay lại dính đỉnh & dải thao tác dính đáy (`variant="fullscreen"`); Nhóm 3 Màn quản trị/phân quyền nhiều pha giữ 3 pha + dải ghim nhắc ngữ cảnh trên `< 1280px`. Bất biến: chọn thấy ngay, quay lại giữ đúng bộ lọc và vị trí cuộn, chỉ đổi hiển thị không đổi quyền | `§14.1` · `§0` · `§10` · `§15` | `N8.3` (nâng cấp) · `N8.5` (mới) |
| **3** | **Header 1 dải mảnh & lề sát viền cho Form Wizard nhiều bước:** ẩn dòng mô tả phụ trên header; gộp icon + tiêu đề + thanh bước đặt ngang (số cạnh nhãn, đường nối mảnh) + nút đóng thành 1 dải gọn (`≤ 56px` desktop / `≤ 90px` mobile); bỏ khoảng trắng + viền thừa dưới header; giữ bám đỉnh khi cuộn; lề thân Sheet `px-3 sm:px-4` khớp âm lề header và khoảng cách thẻ mục `space-y-3` | `§11.2` · `§0` · `§11.1` · `§15` | `N5.6` (mới) |
| **4** | **Lớp nổi Portal `z-[60]` & chống che trên Mobile / bàn phím ảo (`390×480`):** hộp thoại xác nhận nguy hiểm render qua portal `z-[60]` + `max-h-[92dvh]`; thanh thay đổi chưa lưu dính đáy đặt `sticky bottom-16 z-30 lg:bottom-0` nổi trên thanh điều hướng đáy; lớp 2A dùng `z-50` + `role="region"` để hộp thoại con luôn nổi lên trên | `§14.2` · `§0` · `§15` | `N8.6` (mới) |
| **5** | **Nghiệm thu đa thiết bị thực tế:** bổ sung khung đo `1280×720` (laptop hẹp), `768×1024` (tablet dọc) và `390×480` (bàn phím ảo — kiểm bấm trực tiếp nút chính & nút xác nhận); tách rõ kết quả Chromium giả lập với thiết bị vật lý thật (iPhone Safari / Android Chrome); không đánh đồng "0 tràn ngang" với "dễ thao tác" | `§14` · `§14.2` · `§20.8` · `§15` | `N9.6` (mới) |

---

## 2. BẰNG CHỨNG KIỂM CHỨNG CỔNG CHUẨN & QUẢN TRỊ

- Mọi dòng cũ bị thay thế đều được bảo toàn nguyên văn trong mục Lịch sử sửa đổi của chính từng tệp (`GOV-EDIT-PRESERVE-001`).
- Cổng đếm mục chuẩn giao diện (`test:standard-clause-count`): **PASS** (`23` mục · `47` heading ≥ mốc `22` · `35`).
- Cổng đếm toàn bộ điều khoản (`test:clause-count`): **PASS** (`440 ≥ 436`, từng tệp không giảm).
- Cổng nối nhãn kỹ năng với chuẩn giao diện (`test:ui-skill-conflict`): **PASS** (`0` vấn đề).
- Cổng tham chiếu tồn tại (`test:ref-exists-gate`): **PASS** (`122` đạt / `0` hỏng).
- Cổng một nguồn luật (`test:mot-nguon-luat`): **17 PASS / 0 FAIL**.
- Toàn bộ cổng quản trị (`test:gov-gates`): **PASS**.

---

## 3. GÓI BÀN GIAO ĐỒNG BỘ NOTION

- Đề xuất Agent Notion cập nhật trang *"Thiết kế Giao diện và Hệ thống Thiết kế ERP"* về mốc mới nhất: **`UI-STANDARD.md` Doc `3.4`** và **`UI-ACCEPTANCE-CHECKLIST.md` Doc `1.4` (65 tiêu chí)** (thay tham chiếu cũ), bổ sung tóm tắt 5 nhóm tiêu chí dài hạn ở bảng mục 1.
