# BẢNG KIỂM SOÁT CÔNG KHAI — báo cáo nào đã công khai, đã quét an toàn chưa

> ⚙️ **TỆP SINH TỰ ĐỘNG — CẤM SỬA TAY.** Bộ sinh nằm ở kho riêng (`scripts/sinh-bang-kiem-soat-cong-khai.mjs`), theo chỉ thị Owner ngày 20/12/2026: *«bảng Publish kiểm soát không rò rỉ key, mật khẩu và api nói chung các thông tin nhạy cảm»*.
> Cổng an toàn của kho riêng **đỏ** khi bảng này lệch bản sinh lại — ví dụ một tệp công khai bị sửa sau lần quét (dấu băm đổi).
> **Bảng KHÔNG chứa giá trị nhạy cảm nào** — chỉ ghi *mã luật* và *số lần khớp*.

## Tóm tắt

| Mục | Số |
|---|---|
| Tệp đang công khai trong kho này (không tính trang bìa và chính bảng này) | **230** |
| — trong đó có bản nội bộ tương ứng trong `docs/` | 90 |
| — trong đó viết riêng cho kho công khai | 140 |
| Tệp công khai **TRƯỢT** quét máy | **0** ✅ |
| Ảnh / PDF (máy không đọc được chữ trong ảnh — **phải rà tay**) | 21 |
| Báo cáo trong `docs/` của kho riêng | 231 |
| — giữ **CHỈ NỘI BỘ** (chưa có bản công khai) | 140 |

## Cách đọc

- **Rà máy** = kết quả quét bản **công khai** bằng bộ mẫu dùng chung (11 luật nội dung + bộ mẫu mật khẩu/khoá/mã băm + đối chiếu **giá trị thật** đọc từ sổ bí mật nội bộ). `SẠCH` = không khớp luật nào.
- **Dấu băm** = `sha256:` + 8 ký tự đầu SHA-256 của tệp lúc quét. Tệp bị sửa sau đó ⇒ dấu băm lệch ⇒ cổng đỏ, buộc quét lại.
- **Lý do giữ nội bộ:** `NB-MA-NGUON` mã commit/tên kho mã nguồn riêng · `NB-HA-TANG` địa chỉ/đường dẫn máy · `NB-CA-NHAN` dữ liệu cá nhân · `NB-DU-LIEU-KD` số liệu kinh doanh · `NB-BI-MAT` dạng thông tin đăng nhập. Báo cáo nội bộ thường được **viết lại bản công khai riêng** (đã che), không đẩy nguyên văn.
- Tiêu đề chứa chi tiết hạ tầng/cá nhân được **che** trước khi hiện ở đây.

## A. ĐÃ CÔNG KHAI — có bản nội bộ tương ứng (90)

| # | Ngày | Tệp công khai | Loại | Tiêu đề | Bản nội bộ | Rà máy | Dấu băm |
|---|---|---|---|---|---|---|---|
| 1 | 25/12/2026 | [`R005-AG-TRIEN-KHAI-V100371-M3-VA-MOBILE-SHEET-20261225.md`](R005-AG-TRIEN-KHAI-V100371-M3-VA-MOBILE-SHEET-20261225.md) | báo cáo | BÁO CÁO R005-AG — TRIỂN KHAI CHÍNH THỨC 'V1.00.371' LÊN MÁY VẬN HÀNH ('#303') | `docs/reports/R005-AG-TRIEN-KHAI-V100371-M3-VA-MOBILE-SHEET-20261225.md` | SẠCH | sha256:1925be33 |
| 2 | 25/12/2026 | [`R006-AG-KIEM-TOAN-DA-THIET-BI-VA-MA-TRAN-TOAN-ERP-20261225.md`](R006-AG-KIEM-TOAN-DA-THIET-BI-VA-MA-TRAN-TOAN-ERP-20261225.md) | báo cáo | BÁO CÁO R006-AG — KIỂM TOÁN GIAO DIỆN ĐA THIẾT BỊ, PHÂN QUYỀN & MA TRẬN TOÀN ERP ('V1.00.371' · '#304') | `docs/reports/R006-AG-KIEM-TOAN-DA-THIET-BI-VA-MA-TRAN-TOAN-ERP-20261225.md` | SẠCH | sha256:4705f230 |
| 3 | 25/12/2026 | [`R007-AG-DEMO-2A-M3-VA-M0-390PX-20261225.md`](R007-AG-DEMO-2A-M3-VA-M0-390PX-20261225.md) | báo cáo | BÁO CÁO R007-AG — DEMO TƯƠNG TÁC PHƯƠNG ÁN 2A (M3 BÁO GIÁ · ĐƠN HÀNG) & XEM TRƯỚC M0 PHÂN QUYỀN 390PX ('#305') | `docs/reports/R007-AG-DEMO-2A-M3-VA-M0-390PX-20261225.md` | SẠCH | sha256:3ec87c87 |
| 4 | 25/12/2026 | [`R008-AG-DOT-VA-1-M0-VA-M3-2A-LOCAL-20261225.md`](R008-AG-DOT-VA-1-M0-VA-M3-2A-LOCAL-20261225.md) | báo cáo | BÁO CÁO R008-AG — HOÀN TẤT CODE ĐỢT VÁ 1: M0 PHÂN QUYỀN 390PX & PHƯƠNG ÁN 2A TRÊN M3 BÁO GIÁ · ĐƠN HÀNG ('#306 | `docs/reports/R008-AG-DOT-VA-1-M0-VA-M3-2A-LOCAL-20261225.md` | SẠCH | sha256:467ba105 |
| 5 | 25/12/2026 | [`R009-AG-GON-HEADER-WIZARD-KHACH-HANG-20261225.md`](R009-AG-GON-HEADER-WIZARD-KHACH-HANG-20261225.md) | báo cáo | BÁO CÁO R009-AG — GỌN HEADER & SÁT VIỀN FORM NHẬP LIỆU KHÁCH HÀNG ('#307') | `docs/reports/R009-AG-GON-HEADER-WIZARD-KHACH-HANG-20261225.md` | SẠCH | sha256:18ac0520 |
| 6 | 25/12/2026 | [`R010-AG-TRIEN-KHAI-V100372-20261225.md`](R010-AG-TRIEN-KHAI-V100372-20261225.md) | báo cáo | BÁO CÁO R010-AG — TRIỂN KHAI CHÍNH THỨC 'V1.00.372' ('#308') | `docs/reports/R010-AG-TRIEN-KHAI-V100372-20261225.md` | SẠCH | sha256:f13e468f |
| 7 | 25/12/2026 | [`R011-AG-CAP-NHAT-CHUAN-UI-VA-TIEU-CHI-NGHIEM-THU-20261225.md`](R011-AG-CAP-NHAT-CHUAN-UI-VA-TIEU-CHI-NGHIEM-THU-20261225.md) | báo cáo | BÁO CÁO R011-AG — CẬP NHẬT CHUẨN THIẾT KẾ GIAO DIỆN & BỘ 65 TIÊU CHÍ NGHIỆM THU DÙNG LÂU DÀI ('#309') | `docs/reports/R011-AG-CAP-NHAT-CHUAN-UI-VA-TIEU-CHI-NGHIEM-THU-20261225.md` | SẠCH | sha256:2d485f4e |
| 8 | 25/12/2026 | [`R012-AG-SAN-PHAM-ANH-DAI-DIEN-VA-FORM-BAO-GIA-20261225.md`](R012-AG-SAN-PHAM-ANH-DAI-DIEN-VA-FORM-BAO-GIA-20261225.md) | báo cáo | BÁO CÁO R012-AG — ĐỔI CỘT & ẢNH ĐẠI DIỆN SẢN PHẨM, NGƯỜI LIÊN HỆ & LỀ FORM TẠO BÁO GIÁ ('#310') | `docs/reports/R012-AG-SAN-PHAM-ANH-DAI-DIEN-VA-FORM-BAO-GIA-20261225.md` | SẠCH | sha256:34b165e7 |
| 9 | 24/12/2026 | [`R002-AG-TIEN-KIEM-M3-VA-QUYEN-PHAM-VI-20261224.md`](R002-AG-TIEN-KIEM-M3-VA-QUYEN-PHAM-VI-20261224.md) | báo cáo | BÁO CÁO R002-AG — TIỀN KIỂM CHỈ ĐỌC M3 #296, MA TRẬN QUYỀN HIỆU LỰC M1→M3 & VÁ RÀNG BUỘC QUYỀN × PHẠM VI | `docs/reports/R002-AG-TIEN-KIEM-M3-VA-QUYEN-PHAM-VI-20261224.md` | SẠCH | sha256:48dd2670 |
| 10 | 24/12/2026 | [`R003-AG-NGHIEM-THU-TRINH-DUYET-VA-BIEN-NHAN-M3-20261224.md`](R003-AG-NGHIEM-THU-TRINH-DUYET-VA-BIEN-NHAN-M3-20261224.md) | báo cáo | BÁO CÁO R003-AG — NGHIỆM THU TRÌNH DUYỆT M1→M3 + M0, VÁ DEBT-162 & BIÊN NHẬN PHÁT HÀNH GÓI #296 + #300 | `docs/reports/R003-AG-NGHIEM-THU-TRINH-DUYET-VA-BIEN-NHAN-M3-20261224.md` | SẠCH | sha256:3c702eda |
| 11 | 24/12/2026 | [`R004-AG-RESPONSIVE-MOBILE-DETAIL-SHEET-KHACH-HANG-20261224.md`](R004-AG-RESPONSIVE-MOBILE-DETAIL-SHEET-KHACH-HANG-20261224.md) | báo cáo | BÁO CÁO R004-AG — CHUẨN HOÁ MOBILE DETAIL BOTTOM SHEET & LƯỚT TRƯỚC/SAU TRÊN MÀN KHÁCH HÀNG ('#302') | `docs/reports/R004-AG-RESPONSIVE-MOBILE-DETAIL-SHEET-KHACH-HANG-20261224.md` | SẠCH | sha256:6f4b26aa |
| 12 | 23/12/2026 | [`R001-AG-QUY-HOACH-PHAN-TANG-LUAT-VA-DON-DEP-20261223.md`](R001-AG-QUY-HOACH-PHAN-TANG-LUAT-VA-DON-DEP-20261223.md) | báo cáo | R001 (AG) · Phân Tầng Bộ Luật 3 Tầng, Chính Sách Dữ Liệu TEST/FINAL & Dọn Gốc Dự Án · 23/12/2026 | `docs/reports/R001-AG-QUY-HOACH-PHAN-TANG-LUAT-VA-DON-DEP-20261223.md` | SẠCH | sha256:974df41e |
| 13 | 22/12/2026 | [`DUYET-BAN-IN-BAO-GIA-20261222.md`](DUYET-BAN-IN-BAO-GIA-20261222.md) | báo cáo | Duyệt mẫu Báo Giá và xem trước Đơn Hàng · 22/12/2026 | `docs/reports/DUYET-BAN-IN-BAO-GIA-20261222.md` | SẠCH | sha256:620fa0c9 |
| 14 | 22/12/2026 | [`KHEP-CHUOI-M3-20261222.md`](KHEP-CHUOI-M3-20261222.md) | báo cáo | M3 · Khép chuỗi Báo Giá → Đơn Hàng · 22/12/2026 | `docs/reports/KHEP-CHUOI-M3-20261222.md` | SẠCH | sha256:531838d1 |
| 15 | 22/12/2026 | [`TIEU-DE-BIEU-MAU-TIENG-VIET-20261222.md`](TIEU-DE-BIEU-MAU-TIENG-VIET-20261222.md) | báo cáo | Tiêu đề biểu mẫu tiếng Việt · 22/12/2026 | `docs/reports/TIEU-DE-BIEU-MAU-TIENG-VIET-20261222.md` | SẠCH | sha256:b670c556 |
| 16 | 21/12/2026 | [`BAO-CAO-BAN-IN-VA-KY-NANG-20261221.md`](BAO-CAO-BAN-IN-VA-KY-NANG-20261221.md) | báo cáo | Bản in Báo Giá và bảy kỹ năng dùng chung · 21/12/2026 | `docs/reports/BAO-CAO-BAN-IN-VA-KY-NANG-20261221.md` | SẠCH | sha256:2b61d7fb |
| 17 | 21/12/2026 | [`BAO-CAO-PHIEN-20261221.md`](BAO-CAO-PHIEN-20261221.md) | báo cáo | BÁO CÁO PHIÊN 21/12/2026 — BẢN IN LƯỢT 2 · BẢO MẬT · M3 ĐỘNG CƠ QUY TRÌNH · ĐẨY BÁO CÁO MỘT LỆNH · QUY HOẠCH K | `docs/reports/BAO-CAO-PHIEN-20261221.md` | SẠCH | sha256:b7475a2c |
| 18 | 21/12/2026 | [`QUY-HOACH-KY-NANG-20261221.md`](QUY-HOACH-KY-NANG-20261221.md) | báo cáo | QUY HOẠCH KỸ NĂNG (SKILL) ERP TÂN PHÁT — 21/12/2026 | `docs/reports/QUY-HOACH-KY-NANG-20261221.md` | SẠCH | sha256:0cacc10d |
| 19 | 20/12/2026 | [`QUAN-TRI-DA-CONG-CU-DOT-2-20261220.md`](QUAN-TRI-DA-CONG-CU-DOT-2-20261220.md) | báo cáo | QUẢN TRỊ ĐA CÔNG CỤ — ĐỢT 2: BẢNG KIỂM SOÁT CÔNG KHAI · XOÁ LỊCH SỬ LỘ · RANH GIỚI GỐC — 20/12/2026 | `docs/reports/QUAN-TRI-DA-CONG-CU-DOT-2-20261220.md` | SẠCH | sha256:3b219baf |
| 20 | 20/12/2026 | [`SAN-SANG-CODE-ERP-20261220.md`](SAN-SANG-CODE-ERP-20261220.md) | báo cáo | SẴN SÀNG VÀO CODE ERP — DỌN NỐT VIỆC TỒN · 20/12/2026 (đợt 3) | `docs/reports/SAN-SANG-CODE-ERP-20261220.md` | SẠCH | sha256:3ef90624 |
| 21 | 20/12/2026 | [`SIET-LUAT-MOT-NGUON-DA-CONG-CU-20261220.md`](SIET-LUAT-MOT-NGUON-DA-CONG-CU-20261220.md) | báo cáo | SIẾT LUẬT: MỘT NGUỒN LUẬT CHO MỌI CÔNG CỤ — 20/12/2026 | `docs/reports/SIET-LUAT-MOT-NGUON-DA-CONG-CU-20261220.md` | SẠCH | sha256:5ae2b446 |
| 22 | 23/11/2026 | [`KHOI-PHUC-MAY-VAN-HANH-VA-LICH-SU-20261123.md`](KHOI-PHUC-MAY-VAN-HANH-VA-LICH-SU-20261123.md) | báo cáo | KHÔI PHỤC MÁY VẬN HÀNH + TRUY NGUYÊN MẤT LỊCH SỬ PHIÊN — 23/11/2026 | `docs/reports/KHOI-PHUC-MAY-VAN-HANH-VA-LICH-SU-20261123.md` | SẠCH | sha256:881a0cd1 |
| 23 | 11/09/2026 | [`BUSINESS-PILOT-M1-M3-20260911.md`](BUSINESS-PILOT-M1-M3-20260911.md) | báo cáo | GÓI BUSINESS PILOT M1→M3 — BÁO CÁO | `docs/reports/BUSINESS-PILOT-M1-M3-20260911.md` | SẠCH | sha256:95d8a813 |
| 24 | 06/09/2026 | [`GOLIVE-PLAN.md`](GOLIVE-PLAN.md) | báo cáo | 🚀 Kế Hoạch Go-Live — Phân Quyền NV Kinh Doanh & Thiết Kế | `docs/golive/GOLIVE-PLAN.md` | SẠCH | sha256:31b26af9 |
| 25 | 03/09/2026 | [`BAO-CAO-WP-SEP03-KHEP-M0-MO-M1-20260903.md`](BAO-CAO-WP-SEP03-KHEP-M0-MO-M1-20260903.md) | báo cáo | KHÉP M0 · MỞ M1 · PHÁT HÀNH 'V1.00.368' — 03/09/2026 | `docs/BAO-CAO-WP-SEP03-KHEP-M0-MO-M1-20260903.md` | SẠCH | sha256:1619ac6b |
| 26 | 03/09/2026 | [`DO-TRANG-THAI-M1-20260903.md`](DO-TRANG-THAI-M1-20260903.md) | báo cáo | ĐO TRẠNG THÁI M1 — TRÌNH ANH QUYẾT ĐỊNH | `docs/DO-TRANG-THAI-M1-20260903.md` | SẠCH | sha256:95973f60 |
| 27 | 03/09/2026 | [`GOI-BAN-GIAO-NOTION-SAU-397DDC.md`](GOI-BAN-GIAO-NOTION-SAU-397DDC.md) | báo cáo | GÓI BÀN GIAO CHO AGENT NOTION — DELTA SAU CHECKPOINT '397ddc' | `docs/GOI-BAN-GIAO-NOTION-SAU-397DDC.md` | SẠCH | sha256:2e93507c |
| 28 | 02/09/2026 | [`BAO-CAO-DON-DU-LIEU-TEST-20260902.md`](BAO-CAO-DON-DU-LIEU-TEST-20260902.md) | báo cáo | ĐÃ DỌN DỮ LIỆU TEST TRÊN MÁY VẬN HÀNH — 02/09/2026 | `docs/BAO-CAO-DON-DU-LIEU-TEST-20260902.md` | SẠCH | sha256:5d759ba0 |
| 29 | 02/09/2026 | [`BAO-CAO-TRIEN-KHAI-V1.00.367-20260902.md`](BAO-CAO-TRIEN-KHAI-V1.00.367-20260902.md) | báo cáo | ĐÃ TRIỂN KHAI 'V1.00.367' LÊN MÁY VẬN HÀNH — 02/09/2026 | `docs/BAO-CAO-TRIEN-KHAI-V1.00.367-20260902.md` | SẠCH | sha256:26329cae |
| 30 | 02/09/2026 | [`DE-XUAT-XU-LY-DON-TRUNG-20260902.md`](DE-XUAT-XU-LY-DON-TRUNG-20260902.md) | báo cáo | BẢN ĐỀ XUẤT — XỬ LÝ 6 ĐƠN HÀNG TRÙNG TRÊN MÁY VẬN HÀNH | `docs/DE-XUAT-XU-LY-DON-TRUNG-20260902.md` | SẠCH | sha256:7ae08eaa |
| 31 | 02/09/2026 | [`PHA-VI-PHAN-DINH-8-CONG-TRINH-DUYET-20260902.md`](PHA-VI-PHAN-DINH-8-CONG-TRINH-DUYET-20260902.md) | báo cáo | PHA VI — PHÂN ĐỊNH 8/8 CỔNG TRÌNH DUYỆT ('DEBT-168') | `docs/reports/PHA-VI-PHAN-DINH-8-CONG-TRINH-DUYET-20260902.md` | SẠCH | sha256:53bed397 |
| 32 | 02/09/2026 | [`PHONG-BI-PHAT-HANH-SEP01.md`](PHONG-BI-PHAT-HANH-SEP01.md) | báo cáo | PHONG BÌ PHÁT HÀNH — 'WP-ERP-SEP01' §VIII | `docs/PHONG-BI-PHAT-HANH-SEP01.md` | SẠCH | sha256:95422902 |
| 33 | 29/08/2026 | [`M0-UX-PHAN-QUYEN-CLOSEOUT-20260829.md`](M0-UX-PHAN-QUYEN-CLOSEOUT-20260829.md) | báo cáo | BÁO CÁO — LÀM LẠI MÀN PHÂN QUYỀN: NĂM BƯỚC THÀNH BA PHA | `docs/reports/M0-UX-PHAN-QUYEN-CLOSEOUT-20260829.md` | SẠCH | sha256:b8ff9aeb |
| 34 | 28/08/2026 | [`DECISION-PACK-M0-D3-STABLE-ACCOUNT-OWNED-ROLE-20260828.md`](DECISION-PACK-M0-D3-STABLE-ACCOUNT-OWNED-ROLE-20260828.md) | báo cáo | GÓI QUYẾT ĐỊNH — 'D3': VAI TRÒ RIÊNG BÁM ĐỊNH DANH TÀI KHOẢN ỔN ĐỊNH | `docs/reports/DECISION-PACK-M0-D3-STABLE-ACCOUNT-OWNED-ROLE-20260828.md` | SẠCH | sha256:a28c3c0e |
| 35 | 28/08/2026 | [`M0-D3-VAI-TRO-RIENG-DINH-DANH-ON-DINH-20260828.md`](M0-D3-VAI-TRO-RIENG-DINH-DANH-ON-DINH-20260828.md) | báo cáo | BÁO CÁO — D3: VAI TRÒ RIÊNG BÁM ĐỊNH DANH TÀI KHOẢN ỔN ĐỊNH | `docs/reports/M0-D3-VAI-TRO-RIENG-DINH-DANH-ON-DINH-20260828.md` | SẠCH | sha256:61423ba5 |
| 36 | 28/08/2026 | [`M3-DINH-DANH-PHUONG-AN-20260828.md`](M3-DINH-DANH-PHUONG-AN-20260828.md) | báo cáo | BÁO CÁO — M3 LÁT CẮT 1: ĐỊNH DANH PHƯƠNG ÁN ỔN ĐỊNH + CHỐNG GHI ĐÈ | `docs/reports/M3-DINH-DANH-PHUONG-AN-20260828.md` | SẠCH | sha256:a126540b |
| 37 | 28/08/2026 | [`M3-SLICE2-COHERENT-RELEASE-20260828.md`](M3-SLICE2-COHERENT-RELEASE-20260828.md) | báo cáo | BÁO CÁO — M3 GỘP: NĂM CỔNG AN TOÀN LÁT CẮT 1 + 'delivered' KHÁC 'closed' | `docs/reports/M3-SLICE2-COHERENT-RELEASE-20260828.md` | SẠCH | sha256:24fb7ae4 |
| 38 | 27/08/2026 | [`DEBT-128-GOI-DI-TRU-20260827.md`](DEBT-128-GOI-DI-TRU-20260827.md) | báo cáo | GÓI DI TRÚ — 'DEBT-128' · ĐỊNH DANH NGƯỜI DÙNG ỔN ĐỊNH | `docs/reports/DEBT-128-GOI-DI-TRU-20260827.md` | SẠCH | sha256:8f598894 |
| 39 | 27/08/2026 | [`DECISION-PACK-M0-D3-VAI-TRO-RIENG-20260827.md`](DECISION-PACK-M0-D3-VAI-TRO-RIENG-20260827.md) | báo cáo | GÓI QUYẾT ĐỊNH — VAI TRÒ RIÊNG CHO TỪNG NGƯỜI ('D3') | `docs/reports/DECISION-PACK-M0-D3-VAI-TRO-RIENG-20260827.md` | SẠCH | sha256:adad01f4 |
| 40 | 27/08/2026 | [`EMERGENCY-API-HOTFIX-DEPLOY-20260827.md`](EMERGENCY-API-HOTFIX-DEPLOY-20260827.md) | báo cáo | BẢN VÁ KHẨN CẤP — TẦNG API ĐÒI ĐĂNG NHẬP | `docs/reports/EMERGENCY-API-HOTFIX-DEPLOY-20260827.md` | SẠCH | sha256:13bb7718 |
| 41 | 27/08/2026 | [`M0-CONVERGENCE-INVENTORY-20260827.md`](M0-CONVERGENCE-INVENTORY-20260827.md) | báo cáo | KIỂM KÊ BẢN PHÁT HÀNH HỘI TỤ — 71 COMMIT VÀ MỌI BẢN DI TRÚ | `docs/reports/M0-CONVERGENCE-INVENTORY-20260827.md` | SẠCH | sha256:ad3c4bad |
| 42 | 27/08/2026 | [`M0-CONVERGENCE-RELEASE-LIVE-20260827.md`](M0-CONVERGENCE-RELEASE-LIVE-20260827.md) | báo cáo | BÁO CÁO — BẢN PHÁT HÀNH HỘI TỤ M0 · ĐÃ LÊN MÁY VẬN HÀNH | `docs/reports/M0-CONVERGENCE-RELEASE-LIVE-20260827.md` | SẠCH | sha256:96c3871e |
| 43 | 27/08/2026 | [`M0-HYGIENE-TO-M3-20260827.md`](M0-HYGIENE-TO-M3-20260827.md) | báo cáo | BÁO CÁO — XÁC MINH HỘI TỤ · DỌN RỦI RO TRIỂN KHAI · ĐÓNG M0 · MỞ M3 | `docs/reports/M0-HYGIENE-TO-M3-20260827.md` | SẠCH | sha256:d4aa4fb4 |
| 44 | 27/08/2026 | [`M0-MENU-SECURITY-CONTINUE-20260827.md`](M0-MENU-SECURITY-CONTINUE-20260827.md) | báo cáo | BÁO CÁO — VÁ LỖI THANH BÊN + TẠM NGƯNG ÁP MẪU QUYỀN + RÀ SOÁT M0 | `docs/reports/M0-MENU-SECURITY-CONTINUE-20260827.md` | SẠCH | sha256:412c165a |
| 45 | 27/08/2026 | [`M0-ROLLING-CLOSEOUT-DEPLOY-20260827.md`](M0-ROLLING-CLOSEOUT-DEPLOY-20260827.md) | báo cáo | BÁO CÁO — ĐÓNG CUỐN CHIẾU M0 · VÀ VÌ SAO VIỆC TRIỂN KHAI ĐANG MỆT MỎI | `docs/reports/M0-ROLLING-CLOSEOUT-DEPLOY-20260827.md` | SẠCH | sha256:d071c086 |
| 46 | 27/08/2026 | [`WIREFRAME-CUOI-M0-20260827.md`](WIREFRAME-CUOI-M0-20260827.md) | báo cáo | WIREFRAME CUỐI — GOM ĐIỀU HƯỚNG TÀI CHÍNH + TRUNG TÂM PHÂN QUYỀN | `docs/reports/WIREFRAME-CUOI-M0-20260827.md` | SẠCH | sha256:c92600e3 |
| 47 | 27/08/2026 | [`WIREFRAME-DA-SUA-M0-20260827.md`](WIREFRAME-DA-SUA-M0-20260827.md) | báo cáo | WIREFRAME ĐÃ SỬA — THANH BÊN + TRUNG TÂM PHÂN QUYỀN | `docs/reports/WIREFRAME-DA-SUA-M0-20260827.md` | SẠCH | sha256:5c6f2a6f |
| 48 | 26/08/2026 | [`GOI-QUYET-DINH-OWNER-LUOT-SAU-20260826.md`](GOI-QUYET-DINH-OWNER-LUOT-SAU-20260826.md) | báo cáo | GÓI QUYẾT ĐỊNH CHỦ DỰ ÁN — LƯỢT SAU · 26/08/2026 | `docs/reports/OWNER-DECISION-PACK-NEXT-20260826.md` | SẠCH | sha256:1a433c85 |
| 49 | 26/08/2026 | [`KHEP-VONG-DEBT-116-119-20260826.md`](KHEP-VONG-DEBT-116-119-20260826.md) | báo cáo | KHÉP VÒNG 'DEBT-119' + 'DEBT-116' — THI HÀNH QUYẾT ĐỊNH OWNER 26/08/2026 | `docs/reports/KHEP-VONG-DEBT-116-119-20260826.md` | SẠCH | sha256:7523fa26 |
| 50 | 26/08/2026 | [`KHEP-VONG-LUAT-SKILL-TOOL-20260826.md`](KHEP-VONG-LUAT-SKILL-TOOL-20260826.md) | báo cáo | KHÉP VÒNG LUẬT · KỸ NĂNG · CÔNG CỤ · MẶT PHẲNG ĐIỀU KHIỂN | `docs/reports/KHEP-VONG-LUAT-SKILL-TOOL-20260826.md` | SẠCH | sha256:e7ec101a |
| 51 | 26/08/2026 | [`PHASE1-BATCH1-M0-RBAC-MENU-20260826.md`](PHASE1-BATCH1-M0-RBAC-MENU-20260826.md) | báo cáo | PHASE 1 · BATCH 1 — M0: TRUY CẬP, PHÂN QUYỀN VÀ MENU | `docs/reports/PHASE1-BATCH1-M0-RBAC-MENU-20260826.md` | SẠCH | sha256:db4ce31e |
| 52 | 25/08/2026 | [`BAO-CAO-TONG-LUC-VA-KE-HOACH-HOP-NHAT-20260825.md`](BAO-CAO-TONG-LUC-VA-KE-HOACH-HOP-NHAT-20260825.md) | báo cáo | BÁO CÁO TỔNG LỰC HỢP NHẤT + KẾ HOẠCH TỔNG LỰC — 25/08/2026 (bản công khai đã lọc) | `docs/reports/BAO-CAO-TONG-LUC-VA-KE-HOACH-HOP-NHAT-20260825.md` | SẠCH | sha256:cd678744 |
| 53 | 25/08/2026 | [`GOI-BAN-GIAO-NOTION-20260825.md`](GOI-BAN-GIAO-NOTION-20260825.md) | báo cáo | GÓI BÀN GIAO NOTION — PHIÊN 25/08/2026 | `docs/GOI-BAN-GIAO-NOTION-20260825.md` | SẠCH | sha256:46dd4573 |
| 54 | 25/08/2026 | [`GOI-QUYET-DINH-PHA4-PHA5-20260825.md`](GOI-QUYET-DINH-PHA4-PHA5-20260825.md) | báo cáo | GÓI QUYẾT ĐỊNH PHA 4 + PHA 5 — 25/08/2026 | `docs/reports/GOI-QUYET-DINH-PHA4-PHA5-20260825.md` | SẠCH | sha256:e25c426f |
| 55 | 25/08/2026 | [`KE-HOACH-HOP-NHAT-10-PHIEN-20260825.md`](KE-HOACH-HOP-NHAT-10-PHIEN-20260825.md) | báo cáo | KẾ HOẠCH HỢP NHẤT 10 PHIÊN CLAUDE CODE — 25/08/2026 (bản công khai đã lọc) | `docs/reports/KE-HOACH-HOP-NHAT-10-PHIEN-20260825.md` | SẠCH | sha256:5fe8348f |
| 56 | 25/08/2026 | [`KHO-TRAI-CONG-THUC-THAT-TAN-PHAT-20260825.md`](KHO-TRAI-CONG-THUC-THAT-TAN-PHAT-20260825.md) | báo cáo | CÔNG THỨC KHỔ TRẢI THẬT CỦA TÂN PHÁT — RÚT TỪ TÀI LIỆU CHỦ DỰ ÁN CHỈ | `docs/reports/KHO-TRAI-CONG-THUC-THAT-TAN-PHAT-20260825.md` | SẠCH | sha256:c0585ad9 |
| 57 | 25/08/2026 | [`PHA-C3-1-DONG-CHUAN-NGUON-SU-THAT-20260825.md`](PHA-C3-1-DONG-CHUAN-NGUON-SU-THAT-20260825.md) | báo cáo | PHA C3.1 — ĐÓNG CHUẨN NGUỒN SỰ THẬT · CHÍNH SÁCH CSDL · 101 BẢNG · BÀN GIAO NOTION | `docs/reports/PHA-C3-1-DONG-CHUAN-NGUON-SU-THAT-20260825.md` | SẠCH | sha256:0c28133b |
| 58 | 25/08/2026 | [`PLAN-TINH-GIA-20260825.md`](PLAN-TINH-GIA-20260825.md) | báo cáo | PLAN — HẠNG MỤC TÍNH GIÁ · 'PL-ERP-TINH-GIA-20260825' | `docs/PLAN-TINH-GIA.md` | SẠCH | sha256:c0f40998 |
| 59 | 24/08/2026 | [`PHA-C3-AUDIT-TRANG-THAI-HIEN-HANH-20260824.md`](PHA-C3-AUDIT-TRANG-THAI-HIEN-HANH-20260824.md) | báo cáo | PHA C3 — AUDIT SỰ THẬT HIỆN HÀNH · XỬ LÝ CUỐN CHIẾU | `docs/reports/PHA-C3-CURRENT-STATE-AUDIT-20260824.md` | SẠCH | sha256:5fe97254 |
| 60 | 23/08/2026 | [`CHUOI-LUAT-SKILL-UI-20260823.md`](CHUOI-LUAT-SKILL-UI-20260823.md) | báo cáo | CHUỖI LUẬT → SKILL → GIAO DIỆN — CHỖ ĐỨT, SỐ ĐO, KẾ HOẠCH | `docs/reports/CHUOI-LUAT-SKILL-UI-20260823.md` | SẠCH | sha256:32f03e74 |
| 61 | 23/08/2026 | [`HOP-NHAT-TONG-HOP-SKILL-VA-PHIEN-LUAT-20260823.md`](HOP-NHAT-TONG-HOP-SKILL-VA-PHIEN-LUAT-20260823.md) | báo cáo | HỢP NHẤT NGỮ CẢNH — PHIÊN "TỔNG HỢP SKILL" ↔ PHIÊN LUẬT · KẾ HOẠCH MỘT LƯỢT | `docs/reports/HOP-NHAT-TONG-HOP-SKILL-VA-PHIEN-LUAT-20260823.md` | SẠCH | sha256:139f47a8 |
| 62 | 23/08/2026 | [`LUAT-SKILL-UI-GOP-20260823.md`](LUAT-SKILL-UI-GOP-20260823.md) | báo cáo | CHUẨN HOÁ LUẬT + KỸ NĂNG + GIAO DIỆN — MỘT LƯỢT | `docs/reports/LUAT-SKILL-UI-GOP-20260823.md` | SẠCH | sha256:18adf4b0 |
| 63 | 23/08/2026 | [`PHA-A-NGUON-GOC-2-DONG-SAI-SKILLS-YML-20260823.md`](PHA-A-NGUON-GOC-2-DONG-SAI-SKILLS-YML-20260823.md) | báo cáo | PHA A — ĐIỀU TRA NGUỒN GỐC 2 DÒNG SAI TRONG 'skills.yml' | `docs/reports/PHA-A-NGUON-GOC-2-DONG-SAI-SKILLS-YML-20260823.md` | SẠCH | sha256:6987afd0 |
| 64 | 23/08/2026 | [`PHA-B-B2A-XONG-B2B-DUNG-20260823.md`](PHA-B-B2A-XONG-B2B-DUNG-20260823.md) | báo cáo | PHA B — B2A HOÀN TẤT · B2B DỪNG theo điều 8 | `docs/reports/PHA-B-B2A-XONG-B2B-DUNG-20260823.md` | SẠCH | sha256:4792c763 |
| 65 | 23/08/2026 | [`PHA-B-HOAN-TAT-20260823.md`](PHA-B-HOAN-TAT-20260823.md) | báo cáo | PHA B — HOÀN TẤT · Vá gốc registry kỹ năng, tách trục hiệu lực nội dung | `docs/reports/PHA-B-HOAN-TAT-20260823.md` | SẠCH | sha256:1369953b |
| 66 | 23/08/2026 | [`PHA-B-STOP-B1-TRUONG-THU-HAI-HUT-LICH-SU-20260823.md`](PHA-B-STOP-B1-TRUONG-THU-HAI-HUT-LICH-SU-20260823.md) | báo cáo | PHA B — DỪNG TẠI B1 · Phát hiện trường thứ hai hút dữ liệu từ mục lịch sử | `docs/reports/PHA-B-STOP-B1-TRUONG-THU-HAI-HUT-LICH-SU-20260823.md` | SẠCH | sha256:d06cd584 |
| 67 | 20/08/2026 | [`AUDIT-FK-NGUOI-VA-CUSTOMER-OWNERSHIP-2026-08-20.md`](AUDIT-FK-NGUOI-VA-CUSTOMER-OWNERSHIP-2026-08-20.md) | báo cáo | AUDIT FK 'useraccount' & CUSTOMER OWNERSHIP — 20/08/2026 | `docs/AUDIT-FK-NGUOI-VA-CUSTOMER-OWNERSHIP-2026-08-20.md` | SẠCH | sha256:1974b9fb |
| 68 | 20/08/2026 | [`AUDIT-TONG-LUC-DOT2-2026-08-20.md`](AUDIT-TONG-LUC-DOT2-2026-08-20.md) | báo cáo | AUDIT TỔNG LỰC ĐỢT 2 — PRODUCTION · M5 · 22 BẢNG · FLOW M3 · NAMING | `docs/AUDIT-TONG-LUC-DOT2-2026-08-20.md` | SẠCH | sha256:54881241 |
| 69 | 20/08/2026 | [`AUDIT-VAN-HANH-SOM-DOT3-2026-08-20.md`](AUDIT-VAN-HANH-SOM-DOT3-2026-08-20.md) | báo cáo | AUDIT VẬN HÀNH SỚM — ĐỢT 3 · 6 NHÓM TÍNH NĂNG ƯU TIÊN | `docs/AUDIT-VAN-HANH-SOM-DOT3-2026-08-20.md` | SẠCH | sha256:7e539179 |
| 70 | 20/08/2026 | [`KHOA-NO-BAO-MAT-VA-CONG-20260820.md`](KHOA-NO-BAO-MAT-VA-CONG-20260820.md) | báo cáo | KHOÁ NỢ GẤP — BẢO MẬT & CỔNG TRƯỚC COMMIT | `docs/reports/KHOA-NO-BAO-MAT-VA-CONG-20260820.md` | SẠCH | sha256:4265f061 |
| 71 | 20/08/2026 | [`LUAT-QUYET-DINH-OWNER-TRONG-PHIEN-20260820.md`](LUAT-QUYET-DINH-OWNER-TRONG-PHIEN-20260820.md) | báo cáo | LUẬT QUYẾT ĐỊNH OWNER TRONG PHIÊN — 'GOV-SESSION-DECISION-001' (§F1b) | `docs/reports/LUAT-QUYET-DINH-OWNER-TRONG-PHIEN-20260820.md` | SẠCH | sha256:392bb7dc |
| 72 | 19/08/2026 | [`KIEM-CONG-DEM-VA-VA-3-NO-LUAT-20260819.md`](KIEM-CONG-DEM-VA-VA-3-NO-LUAT-20260819.md) | báo cáo | KIỂM CỔNG ĐẾM + VÁ 3 NỢ LUẬT — Doc Version 2.2 → 2.3 | `docs/reports/KIEM-CONG-DEM-VA-VA-3-NO-LUAT-20260819.md` | SẠCH | sha256:3e8eaaa8 |
| 73 | 19/08/2026 | [`NANG-CAP-LUAT-9-DIEU-VA-CHUAN-UI-20260819.md`](NANG-CAP-LUAT-9-DIEU-VA-CHUAN-UI-20260819.md) | báo cáo | NÂNG CẤP QUẢN TRỊ — 9 LUẬT MỚI + VÁ DỮ LIỆU CHUẨN GIAO DIỆN | `docs/reports/NANG-CAP-LUAT-9-DIEU-VA-CHUAN-UI-20260819.md` | SẠCH | sha256:ed158dc7 |
| 74 | 19/08/2026 | [`VA-LUAT-VA-BO-SUNG-4-LUAT-20260819.md`](VA-LUAT-VA-BO-SUNG-4-LUAT-20260819.md) | báo cáo | VÁ LUẬT + BỔ SUNG 4 LUẬT MỚI — Doc Version 2.1 → 2.2 | `docs/reports/VA-LUAT-VA-BO-SUNG-4-LUAT-20260819.md` | SẠCH | sha256:96cf00a6 |
| 75 | 18/08/2026 | [`TU-SOAT-LUAT-UI-20260818.md`](TU-SOAT-LUAT-UI-20260818.md) | báo cáo | TỰ SOÁT LUẬT — CA THẤT BẠI GIAO DIỆN (17–18/08/2026) | `docs/reports/TU-SOAT-LUAT-UI-20260818.md` | SẠCH | sha256:9865414f |
| 76 | 18/07/2026 | [`UX-COMPLETENESS-REVIEW-20260718.md`](UX-COMPLETENESS-REVIEW-20260718.md) | báo cáo | Rà Soát Toàn Diện — Độ Hoàn Thiện, UI/UX & Phương Án Tối Ưu | `docs/golive/UX-COMPLETENESS-REVIEW-20260718.md` | SẠCH | sha256:3005441c |
| 77 | 27/06/2026 | [`RBAC-DEEP-AUDIT-20260627.md`](RBAC-DEEP-AUDIT-20260627.md) | báo cáo | 📊 ERP Tân Phát — RBAC Deep Audit V0.219 (27/06/2026) | `docs/golive/RBAC-DEEP-AUDIT-20260627.md` | SẠCH | sha256:1f92f51c |
| 78 | 15/06/2026 | [`P01-CORRECTION-REPORT-V0217.md`](P01-CORRECTION-REPORT-V0217.md) | báo cáo | 📋 P0.1 Correction Report — V0.217 | `docs/golive/P01-CORRECTION-REPORT-V0217.md` | SẠCH | sha256:5fe146f0 |
| 79 | 15/06/2026 | [`P01-DISCOVERY-AUDIT-20260615.md`](P01-DISCOVERY-AUDIT-20260615.md) | báo cáo | 🔬 P0.1 Discovery Audit — DB Reality + Code Reality + Conflict Correction | `docs/golive/P01-DISCOVERY-AUDIT.md` | SẠCH | sha256:fefb4717 |
| 80 | 15/06/2026 | [`P01-FINAL-REPORT-V0218.md`](P01-FINAL-REPORT-V0218.md) | báo cáo | 📋 P0.1 Final Report — V0.218 | `docs/golive/P01-FINAL-REPORT-V0218.md` | SẠCH | sha256:1d139773 |
| 81 | 15/06/2026 | [`P01-FINAL-SMOKE-TEST-V0218.md`](P01-FINAL-SMOKE-TEST-V0218.md) | báo cáo | 📋 P0.1 Final Smoke Test — V0.218 | `docs/golive/P01-FINAL-SMOKE-TEST-V0218.md` | SẠCH | sha256:eca8ec11 |
| 82 | 15/06/2026 | [`P01-FLEXIBLE-FOUNDATION-V0218.md`](P01-FLEXIBLE-FOUNDATION-V0218.md) | báo cáo | 📋 P0.1 Flexible Foundation — V0.218 | `docs/golive/P01-FLEXIBLE-FOUNDATION-V0218.md` | SẠCH | sha256:49dbf49a |
| 83 | 15/06/2026 | [`P01-IMPLEMENTATION-REPORT-V0217.md`](P01-IMPLEMENTATION-REPORT-V0217.md) | báo cáo | 📋 P0.1 Implementation Report — V0.217 | `docs/golive/P01-IMPLEMENTATION-REPORT-V0217.md` | SẠCH | sha256:b117edca |
| 84 | 15/06/2026 | [`P01-INTERNAL-MINI-PILOT-CLOSEOUT-V0218.md`](P01-INTERNAL-MINI-PILOT-CLOSEOUT-V0218.md) | báo cáo | 📋 P0.1 Internal Mini Pilot Closeout — V0.218 | `docs/golive/P01-INTERNAL-MINI-PILOT-CLOSEOUT-V0218.md` | SẠCH | sha256:e6ecf26b |
| 85 | 15/06/2026 | [`P01-POST-V0218-PILOT-READINESS-AUDIT.md`](P01-POST-V0218-PILOT-READINESS-AUDIT.md) | báo cáo | 📋 Post V0.218 — Pilot Readiness Audit (Public Summary) | `docs/golive/P01-POST-V0218-PILOT-READINESS-AUDIT.md` | SẠCH | sha256:2c8cc566 |
| 86 | 15/06/2026 | [`P01-RECONCILIATION-CLOSEOUT-V0218.md`](P01-RECONCILIATION-CLOSEOUT-V0218.md) | báo cáo | 📋 V0.218 Report Reconciliation + Employee Safety Closeout | `docs/golive/P01-RECONCILIATION-CLOSEOUT-V0218.md` | SẠCH | sha256:d5f77b51 |
| 87 | 15/06/2026 | [`P01-SAFETY-VERIFICATION-V0218.md`](P01-SAFETY-VERIFICATION-V0218.md) | báo cáo | 📋 P0.1 Safety Verification — V0.218 | `docs/golive/P01-SAFETY-VERIFICATION-V0218.md` | SẠCH | sha256:f399060d |
| 88 | 14/06/2026 | [`DB-REALITY-CHECK-20260614.md`](DB-REALITY-CHECK-20260614.md) | báo cáo | 🔬 DB Reality Check — Go-Live P0 Conflict Audit | `docs/golive/DB-REALITY-CHECK.md` | SẠCH | sha256:c0d7fc3d |
| 89 | 14/06/2026 | [`DEEP-AUDIT-20260614.md`](DEEP-AUDIT-20260614.md) | báo cáo | 🔬 Deep Audit Report — Go-Live Stage 1 | `docs/golive/DEEP-AUDIT-20260614.md` | SẠCH | sha256:5fe57d71 |
| 90 | 14/06/2026 | [`GOLIVE-IMPLEMENTATION-P0.md`](GOLIVE-IMPLEMENTATION-P0.md) | báo cáo | 🚀 Go-Live Foundation P0 — Implementation Plan (Public) | `docs/golive/GOLIVE-IMPLEMENTATION-P0.md` | SẠCH | sha256:e4514d63 |

## B. CÔNG KHAI RIÊNG — viết thẳng cho kho này, không có bản trong `docs/` (140)

| # | Ngày | Tệp công khai | Loại | Tiêu đề | Rà máy | Dấu băm |
|---|---|---|---|---|---|---|
| 1 | 25/12/2026 | [`R013-AG-TRIEN-KHAI-V100373-VA-NANG-CAP-LUAT-V35-20261225.md`](R013-AG-TRIEN-KHAI-V100373-VA-NANG-CAP-LUAT-V35-20261225.md) | báo cáo | BÁO CÁO R013-AG — TRIỂN KHAI CHÍNH THỨC 'V1.00.373', NÂNG CHUẨN UI DOC '3.6' (67 TIÊU CHÍ) & BỘ LUẬT 'V3.5' (' | SẠCH | sha256:5ec2312d |
| 2 | 21/12/2026 | [`ban-in-bao-gia-20261220/06-xem-in-trang-den-05-dong.png`](ban-in-bao-gia-20261220/06-xem-in-trang-den-05-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:2e40886f |
| 3 | 20/12/2026 | [`ban-in-bao-gia-20261220/01-minh-hoa-01-dong.html`](ban-in-bao-gia-20261220/01-minh-hoa-01-dong.html) | trang in | — | SẠCH | sha256:a5411fd2 |
| 4 | 20/12/2026 | [`ban-in-bao-gia-20261220/01-minh-hoa-01-dong.pdf`](ban-in-bao-gia-20261220/01-minh-hoa-01-dong.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:be548140 |
| 5 | 20/12/2026 | [`ban-in-bao-gia-20261220/01-minh-hoa-01-dong.png`](ban-in-bao-gia-20261220/01-minh-hoa-01-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:68cf13e8 |
| 6 | 20/12/2026 | [`ban-in-bao-gia-20261220/02-minh-hoa-05-dong.html`](ban-in-bao-gia-20261220/02-minh-hoa-05-dong.html) | trang in | — | SẠCH | sha256:58ea7284 |
| 7 | 20/12/2026 | [`ban-in-bao-gia-20261220/02-minh-hoa-05-dong.pdf`](ban-in-bao-gia-20261220/02-minh-hoa-05-dong.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:c2b87efb |
| 8 | 20/12/2026 | [`ban-in-bao-gia-20261220/02-minh-hoa-05-dong.png`](ban-in-bao-gia-20261220/02-minh-hoa-05-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:7bfd4f1d |
| 9 | 20/12/2026 | [`ban-in-bao-gia-20261220/03-minh-hoa-20-dong.html`](ban-in-bao-gia-20261220/03-minh-hoa-20-dong.html) | trang in | — | SẠCH | sha256:03e91a18 |
| 10 | 20/12/2026 | [`ban-in-bao-gia-20261220/03-minh-hoa-20-dong.pdf`](ban-in-bao-gia-20261220/03-minh-hoa-20-dong.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:01bc806b |
| 11 | 20/12/2026 | [`ban-in-bao-gia-20261220/03-minh-hoa-20-dong.png`](ban-in-bao-gia-20261220/03-minh-hoa-20-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:583fe257 |
| 12 | 20/12/2026 | [`ban-in-bao-gia-20261220/04-minh-hoa-30-dong.html`](ban-in-bao-gia-20261220/04-minh-hoa-30-dong.html) | trang in | — | SẠCH | sha256:28feb541 |
| 13 | 20/12/2026 | [`ban-in-bao-gia-20261220/04-minh-hoa-30-dong.pdf`](ban-in-bao-gia-20261220/04-minh-hoa-30-dong.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:c4fd648b |
| 14 | 20/12/2026 | [`ban-in-bao-gia-20261220/04-minh-hoa-30-dong.png`](ban-in-bao-gia-20261220/04-minh-hoa-30-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:54de2730 |
| 15 | 20/12/2026 | [`ban-in-bao-gia-20261220/05-minh-hoa-ban-nhap-co-dau-chim.html`](ban-in-bao-gia-20261220/05-minh-hoa-ban-nhap-co-dau-chim.html) | trang in | — | SẠCH | sha256:73985bc9 |
| 16 | 20/12/2026 | [`ban-in-bao-gia-20261220/05-minh-hoa-ban-nhap-co-dau-chim.pdf`](ban-in-bao-gia-20261220/05-minh-hoa-ban-nhap-co-dau-chim.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:4504359e |
| 17 | 20/12/2026 | [`ban-in-bao-gia-20261220/05-minh-hoa-ban-nhap-co-dau-chim.png`](ban-in-bao-gia-20261220/05-minh-hoa-ban-nhap-co-dau-chim.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:17422d27 |
| 18 | 20/12/2026 | [`ban-in-bao-gia-20261220/README.md`](ban-in-bao-gia-20261220/README.md) | báo cáo | BỘ DUYỆT BẢN IN BÁO GIÁ — LƯỢT 2 — 20/12/2026 | SẠCH | sha256:d2fdff75 |
| 19 | 20/12/2026 | [`BAN-IN-BAO-GIA-THAN-BANG-20261220.md`](BAN-IN-BAO-GIA-THAN-BANG-20261220.md) | báo cáo | BẢN IN BÁO GIÁ — LÀM LẠI THÂN BẢNG · 20/12/2026 (đợt 4) | SẠCH | sha256:43713f00 |
| 20 | 11/09/2026 | [`ban-in-bao-gia-20260911/01-minh-hoa-01-dong.html`](ban-in-bao-gia-20260911/01-minh-hoa-01-dong.html) | trang in | — | SẠCH | sha256:d0669fc7 |
| 21 | 11/09/2026 | [`ban-in-bao-gia-20260911/01-minh-hoa-01-dong.pdf`](ban-in-bao-gia-20260911/01-minh-hoa-01-dong.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:b3768310 |
| 22 | 11/09/2026 | [`ban-in-bao-gia-20260911/01-minh-hoa-01-dong.png`](ban-in-bao-gia-20260911/01-minh-hoa-01-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:b4a6ef54 |
| 23 | 11/09/2026 | [`ban-in-bao-gia-20260911/02-minh-hoa-05-dong.html`](ban-in-bao-gia-20260911/02-minh-hoa-05-dong.html) | trang in | — | SẠCH | sha256:268c391c |
| 24 | 11/09/2026 | [`ban-in-bao-gia-20260911/02-minh-hoa-05-dong.pdf`](ban-in-bao-gia-20260911/02-minh-hoa-05-dong.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:eb9e62e1 |
| 25 | 11/09/2026 | [`ban-in-bao-gia-20260911/02-minh-hoa-05-dong.png`](ban-in-bao-gia-20260911/02-minh-hoa-05-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:b237dadd |
| 26 | 11/09/2026 | [`ban-in-bao-gia-20260911/03-minh-hoa-20-dong.html`](ban-in-bao-gia-20260911/03-minh-hoa-20-dong.html) | trang in | — | SẠCH | sha256:601a1f93 |
| 27 | 11/09/2026 | [`ban-in-bao-gia-20260911/03-minh-hoa-20-dong.pdf`](ban-in-bao-gia-20260911/03-minh-hoa-20-dong.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:f6240914 |
| 28 | 11/09/2026 | [`ban-in-bao-gia-20260911/03-minh-hoa-20-dong.png`](ban-in-bao-gia-20260911/03-minh-hoa-20-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:f754c6c0 |
| 29 | 11/09/2026 | [`ban-in-bao-gia-20260911/04-minh-hoa-30-dong.html`](ban-in-bao-gia-20260911/04-minh-hoa-30-dong.html) | trang in | — | SẠCH | sha256:ed0d27d8 |
| 30 | 11/09/2026 | [`ban-in-bao-gia-20260911/04-minh-hoa-30-dong.pdf`](ban-in-bao-gia-20260911/04-minh-hoa-30-dong.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:fceeb110 |
| 31 | 11/09/2026 | [`ban-in-bao-gia-20260911/04-minh-hoa-30-dong.png`](ban-in-bao-gia-20260911/04-minh-hoa-30-dong.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:8ab58804 |
| 32 | 11/09/2026 | [`ban-in-bao-gia-20260911/05-minh-hoa-ban-nhap-co-dau-chim.html`](ban-in-bao-gia-20260911/05-minh-hoa-ban-nhap-co-dau-chim.html) | trang in | — | SẠCH | sha256:f9b657fd |
| 33 | 11/09/2026 | [`ban-in-bao-gia-20260911/05-minh-hoa-ban-nhap-co-dau-chim.pdf`](ban-in-bao-gia-20260911/05-minh-hoa-ban-nhap-co-dau-chim.pdf) | PDF | — | ẢNH/PDF — RÀ TAY | sha256:d8fdd70b |
| 34 | 11/09/2026 | [`ban-in-bao-gia-20260911/05-minh-hoa-ban-nhap-co-dau-chim.png`](ban-in-bao-gia-20260911/05-minh-hoa-ban-nhap-co-dau-chim.png) | ảnh | — | ẢNH/PDF — RÀ TAY | sha256:c79b5696 |
| 35 | 11/09/2026 | [`ban-in-bao-gia-20260911/README.md`](ban-in-bao-gia-20260911/README.md) | báo cáo | BỘ DUYỆT BỐ CỤC BẢN IN BÁO GIÁ — 11/09/2026 | SẠCH | sha256:16374d94 |
| 36 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-20260909.json`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-20260909.json) | dữ liệu | — | SẠCH | sha256:ae8e7e34 |
| 37 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-20260909.md`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-20260909.md) | báo cáo | ĐÓNG CHUẨN HỆ ĐIỀU PHỐI KỸ NĂNG LIÊN HỆ THỐNG — 09/09/2026 | SẠCH | sha256:76474704 |
| 38 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-20260909.sha256`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-20260909.sha256) | dấu băm | — | SẠCH | sha256:1f44d3cf |
| 39 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R1-20260909.json`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R1-20260909.json) | dữ liệu | — | SẠCH | sha256:59aa0d09 |
| 40 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R1-20260909.md`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R1-20260909.md) | báo cáo | ĐÍNH CHÍNH VÀ THAY THẾ — ĐÓNG CHUẨN HỆ ĐIỀU PHỐI KỸ NĂNG (BẢN R1) — 09/09/2026 | SẠCH | sha256:860303b5 |
| 41 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R1-20260909.sha256`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R1-20260909.sha256) | dấu băm | — | SẠCH | sha256:1458182e |
| 42 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R2-20260909.json`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R2-20260909.json) | dữ liệu | — | SẠCH | sha256:3aba8ba2 |
| 43 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R2-20260909.md`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R2-20260909.md) | báo cáo | ĐÍNH CHÍNH VÀ THAY THẾ — VÁ NHẤT QUÁN CUỐI CÙNG (BẢN R2) — 09/09/2026 | SẠCH | sha256:8d1e0514 |
| 44 | 09/09/2026 | [`ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R2-20260909.sha256`](ERP-SKILL-CROSS-SYSTEM-ORCHESTRATION-CLOSEOUT-009-R2-20260909.sha256) | dấu băm | — | SẠCH | sha256:b1e4f7ae |
| 45 | 07/09/2026 | [`SIET-BO-DINH-TUYEN-KY-NANG-20260907.json`](SIET-BO-DINH-TUYEN-KY-NANG-20260907.json) | dữ liệu | — | SẠCH | sha256:60126cc1 |
| 46 | 07/09/2026 | [`SIET-BO-DINH-TUYEN-KY-NANG-20260907.md`](SIET-BO-DINH-TUYEN-KY-NANG-20260907.md) | báo cáo | SIẾT BỘ ĐỊNH TUYẾN KỸ NĂNG — RÀ NGỮ NGHĨA TOÀN BỘ 128 KỸ NĂNG — 07/09/2026 | SẠCH | sha256:900f7591 |
| 47 | 07/09/2026 | [`SIET-BO-DINH-TUYEN-KY-NANG-20260907.sha256`](SIET-BO-DINH-TUYEN-KY-NANG-20260907.sha256) | dấu băm | — | SẠCH | sha256:65ad0c00 |
| 48 | 07/09/2026 | [`SKILL-ROUTER-CO-VAN-VA-KIEM-KE-20260907.md`](SKILL-ROUTER-CO-VAN-VA-KIEM-KE-20260907.md) | báo cáo | BỘ ĐỊNH TUYẾN KỸ NĂNG CỐ VẤN + KIỂM KÊ TOÀN KHO — 07/09/2026 | SẠCH | sha256:770c567c |
| 49 | 06/09/2026 | [`BAO-CAO-HOI-TU-VA-NGHIEM-THU-M1-20260906.md`](BAO-CAO-HOI-TU-VA-NGHIEM-THU-M1-20260906.md) | báo cáo | BÁO CÁO — KIỂM HỘI TỤ BA NƠI · DỌN TÀI LIỆU LỖI THỜI · ĐO NGHIỆM THU M1 (06/09/2026) | SẠCH | sha256:33bc5190 |
| 50 | 06/09/2026 | [`BAO-CAO-TU-SOAT-VA-THI-HANH-TIEU-CHUAN-20260906.md`](BAO-CAO-TU-SOAT-VA-THI-HANH-TIEU-CHUAN-20260906.md) | báo cáo | BÁO CÁO — TỰ SOÁT ĐỐI KHÁNG & THI HÀNH TIÊU CHUẨN ĐÃ KHOÁ (06/09/2026) | SẠCH | sha256:6ebe06f2 |
| 51 | 06/09/2026 | [`GOVERNANCE-LOG.md`](GOVERNANCE-LOG.md) | báo cáo | 🔒 Governance Log — ERP Tân Phát | SẠCH | sha256:821dec1a |
| 52 | 05/09/2026 | [`BAO-CAO-CHOT-LUAT-BI-MAT-VA-AUDIT-SSOT-20260905.md`](BAO-CAO-CHOT-LUAT-BI-MAT-VA-AUDIT-SSOT-20260905.md) | báo cáo | BÁO CÁO — CHỐT LUẬT BÍ MẬT & AUDIT CHUẨN GIAO DIỆN (05/09/2026) | SẠCH | sha256:51ecc676 |
| 53 | 04/09/2026 | [`AUDIT-DEEP-SKILL-CONSOLIDATION-20260904-ERRATA.md`](AUDIT-DEEP-SKILL-CONSOLIDATION-20260904-ERRATA.md) | báo cáo | ĐÍNH CHÍNH BÁO CÁO AUDIT SÂU 13 KỸ NĂNG | SẠCH | sha256:03fc2bad |
| 54 | 04/09/2026 | [`AUDIT-DEEP-SKILL-CONSOLIDATION-20260904.json`](AUDIT-DEEP-SKILL-CONSOLIDATION-20260904.json) | dữ liệu | — | SẠCH | sha256:928ad68d |
| 55 | 04/09/2026 | [`AUDIT-DEEP-SKILL-CONSOLIDATION-20260904.md`](AUDIT-DEEP-SKILL-CONSOLIDATION-20260904.md) | báo cáo | AUDIT SÂU 13 KỸ NĂNG — BẢO TOÀN, NÂNG CẤP VÀ ĐỊNH TUYẾN | SẠCH | sha256:eaf72353 |
| 56 | 04/09/2026 | [`AUDIT-DEEP-SKILL-CONSOLIDATION-20260904.sha256`](AUDIT-DEEP-SKILL-CONSOLIDATION-20260904.sha256) | dấu băm | — | SẠCH | sha256:643fbfda |
| 57 | 04/09/2026 | [`BAO-CAO-CHUAN-HOA-DAU-BANG-TOAN-HE-20260904.md`](BAO-CAO-CHUAN-HOA-DAU-BANG-TOAN-HE-20260904.md) | báo cáo | BÁO CÁO — ĐẦU BẢNG CAM: TỪ "GHIM NHƯNG TRONG SUỐT" ĐẾN MỘT CHUẨN DUY NHẤT CHO TOÀN HỆ (04/09/2026) | SẠCH | sha256:f8f2ecab |
| 58 | 04/09/2026 | [`ERP-SKILL-ROUTING-CANARY-005-20260904.json`](ERP-SKILL-ROUTING-CANARY-005-20260904.json) | dữ liệu | — | SẠCH | sha256:f804c37a |
| 59 | 04/09/2026 | [`ERP-SKILL-ROUTING-CANARY-005-20260904.md`](ERP-SKILL-ROUTING-CANARY-005-20260904.md) | báo cáo | CHUẨN ĐỊNH TUYẾN KỸ NĂNG · ĐO THỬ CURSOR · KẾ HOẠCH NÂNG CẤP 11 KỸ NĂNG | SẠCH | sha256:b028b496 |
| 60 | 04/09/2026 | [`ERP-SKILL-ROUTING-CANARY-005-20260904.sha256`](ERP-SKILL-ROUTING-CANARY-005-20260904.sha256) | dấu băm | — | SẠCH | sha256:3fa5f77f |
| 61 | 04/09/2026 | [`FIX-M0-CAU-HINH-QUY-TRINH-KHONG-LAM-SAP-PHAN-QUYEN-20260904.md`](FIX-M0-CAU-HINH-QUY-TRINH-KHONG-LAM-SAP-PHAN-QUYEN-20260904.md) | báo cáo | VÁ LỖI — CẤU HÌNH QUY TRÌNH HỎNG KHÔNG CÒN LÀM SẬP MÀN PHÂN QUYỀN | SẠCH | sha256:20710740 |
| 62 | 04/09/2026 | [`SKILL-CATALOG-ERP-20260904.json`](SKILL-CATALOG-ERP-20260904.json) | dữ liệu | — | SẠCH | sha256:4867cbff |
| 63 | 04/09/2026 | [`SKILL-CATALOG-ERP-20260904.md`](SKILL-CATALOG-ERP-20260904.md) | báo cáo | DANH MỤC CHI TIẾT TOÀN BỘ KỸ NĂNG AGENT IDE — ERP TÂN PHÁT | SẠCH | sha256:85b0da73 |
| 64 | 04/09/2026 | [`SKILL-CATALOG-ERP-20260904.sha256`](SKILL-CATALOG-ERP-20260904.sha256) | dấu băm | — | SẠCH | sha256:ca77b504 |
| 65 | 03/09/2026 | [`AUDIT-KHA-NANG-KICH-HOAT-KY-NANG-20260903.md`](AUDIT-KHA-NANG-KICH-HOAT-KY-NANG-20260903.md) | báo cáo | AUDIT — KHẢ NĂNG VẬN DỤNG · CÁCH VẬN HÀNH · TỰ KÍCH HOẠT · TƯƠNG THÍCH CỦA THƯ VIỆN KỸ NĂNG | SẠCH | sha256:bfeb0bae |
| 66 | 03/09/2026 | [`BAO-CAO-UI-KHACH-HANG-NAM-SUA-20260903.md`](BAO-CAO-UI-KHACH-HANG-NAM-SUA-20260903.md) | báo cáo | BÁO CÁO — NĂM YÊU CẦU GIAO DIỆN OWNER NGÀY 03/09/2026 | SẠCH | sha256:1803f927 |
| 67 | 01/09/2026 | [`TONG-LUC-LUOT-HAI-01-09-2026-XU-LY-DUT-DIEM.md`](TONG-LUC-LUOT-HAI-01-09-2026-XU-LY-DUT-DIEM.md) | báo cáo | BÁO CÁO TỔNG LỰC — LƯỢT HAI NGÀY 01/09/2026 | SẠCH | sha256:d3ebe548 |
| 68 | 01/09/2026 | [`TONG-LUC-PHIEN-01-09-2026-VA-GOI-BAN-GIAO-NOTION.md`](TONG-LUC-PHIEN-01-09-2026-VA-GOI-BAN-GIAO-NOTION.md) | báo cáo | BÁO CÁO TỔNG LỰC PHIÊN 01/09/2026 — VÀ GÓI BÀN GIAO CHO AGENT NOTION | SẠCH | sha256:574e713b |
| 69 | 01/09/2026 | [`WP-SEP01-TIEN-DO-PREFLIGHT-VA-PHA-X-01-09-2026.md`](WP-SEP01-TIEN-DO-PREFLIGHT-VA-PHA-X-01-09-2026.md) | báo cáo | 'WP-ERP-SEP01' — BÁO CÁO TIẾN ĐỘ: PREFLIGHT · ĐỊNH DANH PHÁT HÀNH · PHA X | SẠCH | sha256:04a5bf8e |
| 70 | 31/08/2026 | [`DONG-BO-HAI-MOI-TRUONG-VA-MAN-NHOM-UNIVERSAL-20260831.md`](DONG-BO-HAI-MOI-TRUONG-VA-MAN-NHOM-UNIVERSAL-20260831.md) | báo cáo | ĐỒNG BỘ HAI MÔI TRƯỜNG · VÀ LÀM LẠI MÀN DANH MỤC NHÓM | SẠCH | sha256:450c3203 |
| 71 | 31/08/2026 | [`M0-PHAN-QUYEN-LUOT-BA-VA-VA-LO-CONG-20260831.md`](M0-PHAN-QUYEN-LUOT-BA-VA-VA-LO-CONG-20260831.md) | báo cáo | MÀN PHÂN QUYỀN — LƯỢT BA, VÀ VÁ LỖ TRONG CHÍNH CỔNG NGHIỆM THU | SẠCH | sha256:d14234ff |
| 72 | 25/08/2026 | [`BAO-CAO-HOP-NHAT-MOT-LUONG-20260825.md`](BAO-CAO-HOP-NHAT-MOT-LUONG-20260825.md) | báo cáo | BÁO CÁO HỢP NHẤT MỘT LUỒNG — 25/08/2026 | SẠCH | sha256:a204682b |
| 73 | 25/08/2026 | [`GOI-QUYET-DINH-CHU-DU-AN-20260825.md`](GOI-QUYET-DINH-CHU-DU-AN-20260825.md) | báo cáo | GÓI QUYẾT ĐỊNH CHO CHỦ DỰ ÁN — 25/08/2026 · BẢN CÔNG KHAI | SẠCH | sha256:56007bfd |
| 74 | 25/08/2026 | [`PHU-CAP-LINH-HOAT-VA-BA-PHAT-HIEN-20260825.md`](PHU-CAP-LINH-HOAT-VA-BA-PHAT-HIEN-20260825.md) | báo cáo | PHỤ CẤP LINH HOẠT + BA PHÁT HIỆN LỚN VỀ TÍNH GIÁ — 25/08/2026 | SẠCH | sha256:6df74543 |
| 75 | 25/08/2026 | [`THI-HANH-QUYET-DINH-OWNER-20260825.md`](THI-HANH-QUYET-DINH-OWNER-20260825.md) | báo cáo | THI HÀNH QUYẾT ĐỊNH CHỦ DỰ ÁN — 25/08/2026 | SẠCH | sha256:40e50e04 |
| 76 | 24/08/2026 | [`PHA-C-DONG-SO-CONTEXT7-TRIGGER-CHONG-TRUNG-MA-20260824.md`](PHA-C-DONG-SO-CONTEXT7-TRIGGER-CHONG-TRUNG-MA-20260824.md) | báo cáo | PHA C — ĐÓNG SỔ PHA B · ĐIỀU KIỆN GỌI CONTEXT7 · CHỐNG TRÙNG MÃ SỔ | SẠCH | sha256:a4b82d0b |
| 77 | 23/08/2026 | [`AUDIT-DO-RONG-LUAT-CONG-KHAI-20260823.md`](AUDIT-DO-RONG-LUAT-CONG-KHAI-20260823.md) | báo cáo | RÀ SOÁT ĐỘ RỖNG CỦA BỘ LUẬT QUẢN TRỊ — 23/08/2026 · BẢN CÔNG KHAI | SẠCH | sha256:964856cc |
| 78 | 23/08/2026 | [`DOT-5-QUYEN-CHUYEN-TRANG-THAI-20260823.md`](DOT-5-QUYEN-CHUYEN-TRANG-THAI-20260823.md) | báo cáo | ĐỢT 5 — QUYỀN CHUYỂN TRẠNG THÁI THEO TỪNG BƯỚC | SẠCH | sha256:8d02e059 |
| 79 | 23/08/2026 | [`KHAO-SAT-GOLIVE-BAN-HANG-20260823.md`](KHAO-SAT-GOLIVE-BAN-HANG-20260823.md) | báo cáo | KHẢO SÁT TRƯỚC KHI ĐƯA CHUỖI BÁN HÀNG VÀO VẬN HÀNH THẬT | SẠCH | sha256:7f18f659 |
| 80 | 23/08/2026 | [`PHAN-QUYEN-THEO-VAI-TRO-20260823.md`](PHAN-QUYEN-THEO-VAI-TRO-20260823.md) | báo cáo | PHÂN QUYỀN THEO VAI TRÒ — KHÔNG THEO CHỨC DANH | SẠCH | sha256:75699ffb |
| 81 | 23/08/2026 | [`PHAT-HANH-V1.00.353-VA-354-20260823.md`](PHAT-HANH-V1.00.353-VA-354-20260823.md) | báo cáo | ✅ ĐÃ PHÁT HÀNH — V1.00.353 và V1.00.354 (23/08/2026) | SẠCH | sha256:a27b3536 |
| 82 | 23/08/2026 | [`PHAT-HANH-V1.00.355-TACH-BIEU-MAU-KHOI-HE-THONG-20260823.md`](PHAT-HANH-V1.00.355-TACH-BIEU-MAU-KHOI-HE-THONG-20260823.md) | báo cáo | ✅ ĐÃ PHÁT HÀNH V1.00.355 — TÁCH BIỂU MẪU KHỎI NHÓM HỆ THỐNG | SẠCH | sha256:62db044b |
| 83 | 23/08/2026 | [`RA-BIEU-MAU-VA-TRANG-THAI-PHAT-HANH-20260823.md`](RA-BIEU-MAU-VA-TRANG-THAI-PHAT-HANH-20260823.md) | báo cáo | RÀ BIỂU MẪU / MẪU IN + TRẠNG THÁI PHÁT HÀNH V1.00.353 | SẠCH | sha256:1810f2ec |
| 84 | 23/08/2026 | [`THI-CONG-GOLIVE-BAN-HANG-DOT-A-D-20260823.md`](THI-CONG-GOLIVE-BAN-HANG-DOT-A-D-20260823.md) | báo cáo | THI CÔNG GO-LIVE CHUỖI BÁN HÀNG — 4 ĐỢT A · B · C · D | SẠCH | sha256:6b92d3f5 |
| 85 | 23/08/2026 | [`UI-AUDIT-TONG-LUC-20260823.md`](UI-AUDIT-TONG-LUC-20260823.md) | báo cáo | AUDIT TỔNG LỰC — TOÀN BỘ YÊU CẦU UI & CHUẨN GIAO DIỆN | SẠCH | sha256:36436b93 |
| 86 | 23/08/2026 | [`UI-DOC-CHOT-CHUAN-20260823.md`](UI-DOC-CHOT-CHUAN-20260823.md) | báo cáo | CHỐT CHUẨN GIAO DIỆN — GHI 15 QUYẾT ĐỊNH OWNER VÀO TÀI LIỆU | SẠCH | sha256:b67d46e0 |
| 87 | 22/08/2026 | [`NAP-DANH-MUC-NEN-VA-TAI-KHOAN-20260822.md`](NAP-DANH-MUC-NEN-VA-TAI-KHOAN-20260822.md) | báo cáo | NẠP 3 DANH MỤC NỀN LÊN HỆ THỐNG VẬN HÀNH + KHỞI TẠO TÀI KHOẢN | SẠCH | sha256:05f5cc94 |
| 88 | 22/08/2026 | [`PHAT-HANH-V1.00.351-20260822.md`](PHAT-HANH-V1.00.351-20260822.md) | báo cáo | PHÁT HÀNH V1.00.351 — ẨN HỒ SƠ ĐÃ NGHỈ VIỆC KHỎI DANH SÁCH LÀM VIỆC | SẠCH | sha256:6fb0f604 |
| 89 | 22/08/2026 | [`PHAT-HANH-V1.00.352-DOI-MAT-KHAU-20260822.md`](PHAT-HANH-V1.00.352-DOI-MAT-KHAU-20260822.md) | báo cáo | PHÁT HÀNH V1.00.352 — NGƯỜI DÙNG TỰ ĐỔI ĐƯỢC MẬT KHẨU | SẠCH | sha256:6b791adc |
| 90 | 21/08/2026 | [`CONG-DUYET-GIA-M3-VA-STOP-TINH-GIA-20260821.md`](CONG-DUYET-GIA-M3-VA-STOP-TINH-GIA-20260821.md) | báo cáo | CỔNG DUYỆT GIÁ M3 + DỪNG NHÓM TÍNH GIÁ — 21/08/2026 | SẠCH | sha256:98fd9969 |
| 91 | 21/08/2026 | [`IMPORT-DANH-MUC-NEN-LOCAL-20260821.md`](IMPORT-DANH-MUC-NEN-LOCAL-20260821.md) | báo cáo | 📥 NẠP 3 DANH MỤC NỀN TỪ HỆ THỐNG CŨ (AppSheet) → ERP — KẾT QUẢ TRÊN MÁY PHÁT TRIỂN · 21/08/2026 | SẠCH | sha256:2125d0ed |
| 92 | 21/08/2026 | [`IMPORT-PLAN-V5-9-DIEM-CHO-DUYET-20260821.md`](IMPORT-PLAN-V5-9-DIEM-CHO-DUYET-20260821.md) | báo cáo | 📋 KẾ HOẠCH IMPORT DANH MỤC NỀN (v5) — 9 ĐIỂM CHỜ OWNER DUYỆT · 21/08/2026 | SẠCH | sha256:68551842 |
| 93 | 20/08/2026 | [`LUAT-QUAN-TRI-20260820/CLAUDE.md.anh-chup.txt`](LUAT-QUAN-TRI-20260820/CLAUDE.md.anh-chup.txt) | ảnh chụp luật | — | SẠCH | sha256:34c6c3d2 |
| 94 | 20/08/2026 | [`LUAT-QUAN-TRI-20260820/README.md`](LUAT-QUAN-TRI-20260820/README.md) | báo cáo | 📜 SNAPSHOT TÀI LIỆU QUẢN TRỊ (GOVERNANCE) — 20/08/2026 | SẠCH | sha256:5337f341 |
| 95 | 20/08/2026 | [`LUAT-QUAN-TRI-20260820/skills.yml`](LUAT-QUAN-TRI-20260820/skills.yml) | danh mục | — | SẠCH | sha256:d0d8d392 |
| 96 | 20/08/2026 | [`LUAT-QUAN-TRI-20260820/UI-STANDARD.md`](LUAT-QUAN-TRI-20260820/UI-STANDARD.md) | báo cáo | 🎨 UI STANDARD — ERP Tân Phát (CHUẨN DUY NHẤT, áp đại trà) | SẠCH | sha256:ff850b23 |
| 97 | 19/08/2026 | [`LUAT-QUAN-TRI-20260819/acceptance-template.md`](LUAT-QUAN-TRI-20260819/acceptance-template.md) | báo cáo | MẪU BẢNG TIÊU CHÍ NGHIỆM THU | SẠCH | sha256:8f70df2f |
| 98 | 19/08/2026 | [`LUAT-QUAN-TRI-20260819/CLAUDE.md.anh-chup.txt`](LUAT-QUAN-TRI-20260819/CLAUDE.md.anh-chup.txt) | ảnh chụp luật | — | SẠCH | sha256:ba74562f |
| 99 | 19/08/2026 | [`LUAT-QUAN-TRI-20260819/README.md`](LUAT-QUAN-TRI-20260819/README.md) | báo cáo | 📜 SNAPSHOT TÀI LIỆU QUẢN TRỊ (GOVERNANCE) — 19/08/2026 | SẠCH | sha256:0990a76e |
| 100 | 19/08/2026 | [`LUAT-QUAN-TRI-20260819/secret-exposure-status-CONG-KHAI.md`](LUAT-QUAN-TRI-20260819/secret-exposure-status-CONG-KHAI.md) | báo cáo | TRẠNG THÁI PHƠI NHIỄM THÔNG TIN NHẠY CẢM — BẢN CÔNG KHAI (đã che vị trí) | SẠCH | sha256:a23c3571 |
| 101 | 19/08/2026 | [`LUAT-QUAN-TRI-20260819/ui-standard-sources.md`](LUAT-QUAN-TRI-20260819/ui-standard-sources.md) | báo cáo | REGISTRY — BẢNG PHÂN XỬ NGUỒN CHUẨN GIAO DIỆN (ui-standard-sources) | SẠCH | sha256:e5c0caa0 |
| 102 | 19/08/2026 | [`LUAT-QUAN-TRI-20260819/UI-STANDARD.md`](LUAT-QUAN-TRI-20260819/UI-STANDARD.md) | báo cáo | 🎨 UI STANDARD — ERP Tân Phát (CHUẨN DUY NHẤT, áp đại trà) | SẠCH | sha256:bd5cbef4 |
| 103 | 19/08/2026 | [`LUAT-QUAN-TRI-20260820/secret-exposure-status-CONG-KHAI.md`](LUAT-QUAN-TRI-20260820/secret-exposure-status-CONG-KHAI.md) | báo cáo | TRẠNG THÁI PHƠI NHIỄM THÔNG TIN NHẠY CẢM — BẢN CÔNG KHAI (đã che vị trí) | SẠCH | sha256:a23c3571 |
| 104 | 18/08/2026 | [`APPSHEET-DB-REFERENCE.md`](APPSHEET-DB-REFERENCE.md) | báo cáo | 📚 THAM CHIẾU DB APPSHEET "TÂN PHÁT PACKAGING" → NỀN TẢNG CHO ERP | SẠCH | sha256:4d4492be |
| 105 | 18/08/2026 | [`LUAT-QUAN-TRI-20260820/acceptance-template.md`](LUAT-QUAN-TRI-20260820/acceptance-template.md) | báo cáo | MẪU BẢNG TIÊU CHÍ NGHIỆM THU | SẠCH | sha256:979daa9a |
| 106 | 18/08/2026 | [`LUAT-QUAN-TRI-20260820/ui-standard-sources.md`](LUAT-QUAN-TRI-20260820/ui-standard-sources.md) | báo cáo | REGISTRY — BẢNG PHÂN XỬ NGUỒN CHUẨN GIAO DIỆN (ui-standard-sources) | SẠCH | sha256:494ab485 |
| 107 | 16/08/2026 | [`PROBE-CURSOR-DOC-TRUOC-MA-DANH-SACH-20260816.md`](PROBE-CURSOR-DOC-TRUOC-MA-DANH-SACH-20260816.md) | báo cáo | Báo cáo probe — Câu advisor: sửa danh sách / đọc tài liệu trước khi viết mã | SẠCH | sha256:4d80b0df |
| 108 | 16/08/2026 | [`PROBE-CURSOR-NAP-LUAT-VA-THIEU-THONG-TIN-20260816.md`](PROBE-CURSOR-NAP-LUAT-VA-THIEU-THONG-TIN-20260816.md) | báo cáo | Báo cáo probe — Cursor nạp luật nào + khi thiếu thông tin phải làm gì | SẠCH | sha256:f23deed0 |
| 109 | 30/07/2026 | [`AUDIT-M1-OWNER-CONTRACT-20260730.md`](AUDIT-M1-OWNER-CONTRACT-20260730.md) | báo cáo | 🔐 BÁO CÁO M1 — KHÓA HỢP ĐỒNG NGHIỆP VỤ & RÀ SOÁT PHẠM VI DỮ LIỆU | SẠCH | sha256:2e81a19d |
| 110 | 25/07/2026 | [`AUDIT-M5-WAREHOUSE-20260725.md`](AUDIT-M5-WAREHOUSE-20260725.md) | báo cáo | 📦 BÁO CÁO TRẠNG THÁI M5 — KHO HÀNG (cập nhật 25/07/2026) | SẠCH | sha256:77dd63f9 |
| 111 | 10/07/2026 | [`AUDIT-KHO-THANH-PHAM-ORDER-LINK-20260710.md`](AUDIT-KHO-THANH-PHAM-ORDER-LINK-20260710.md) | báo cáo | 🔍 AUDIT — khothanhpham Order Link + Giao Hàng Filter | SẠCH | sha256:29cb6a36 |
| 112 | 10/07/2026 | [`AUDIT-S6-GIAVON-BUG-20260710.md`](AUDIT-S6-GIAVON-BUG-20260710.md) | báo cáo | 🔍 AUDIT S6 — CEO Không Xem Được Giá Vốn/Lợi Nhuận | SẠCH | sha256:b24c9003 |
| 113 | 10/07/2026 | [`BUILD-G1-MATERIAL-TABLES-20260710.md`](BUILD-G1-MATERIAL-TABLES-20260710.md) | báo cáo | 🔍 BUILD G1 — materialsupplier + materialprice Tables | SẠCH | sha256:aaa1e7d4 |
| 114 | 10/07/2026 | [`BUILD-KHO-THANH-PHAM-ORDER-FILTER-20260710.md`](BUILD-KHO-THANH-PHAM-ORDER-FILTER-20260710.md) | báo cáo | 🔨 BUILD — khothanhpham Order Filter (V0.239) | SẠCH | sha256:214aaeea |
| 115 | 10/07/2026 | [`CLEANUP-PHIEU-GIAO-HANG-20260710.md`](CLEANUP-PHIEU-GIAO-HANG-20260710.md) | báo cáo | 🧹 CLEANUP — Phiếu Giao Hàng + Full System Scan (V0.238 sót) | SẠCH | sha256:7a06b250 |
| 116 | 06/07/2026 | [`AUDIT-CHUNG-TU-KE-TOAN-20260706.md`](AUDIT-CHUNG-TU-KE-TOAN-20260706.md) | báo cáo | 🔍 Audit Report — 'chungtuketoan' Table | SẠCH | sha256:7b3901c8 |
| 117 | 06/07/2026 | [`AUDIT-M5-WAREHOUSE-20260706.md`](AUDIT-M5-WAREHOUSE-20260706.md) | báo cáo | 🔍 AUDIT M5 — Kho Hàng (Warehouse) Discovery | SẠCH | sha256:82a89358 |
| 118 | 06/07/2026 | [`CHANGELOG-DETAIL.md`](CHANGELOG-DETAIL.md) | báo cáo | 📜 Changelog Chi Tiết — V0.233 → V0.100 | SẠCH | sha256:92219c0c |
| 119 | 06/07/2026 | [`CLEANUP-FINAL-V344-20260706.md`](CLEANUP-FINAL-V344-20260706.md) | báo cáo | 🧹 Cleanup Final — V3.44 Close (PLAN-20260706) | SẠCH | sha256:c027bf6e |
| 120 | 06/07/2026 | [`FORM-MAU-RENAME-PROPOSAL-20260706.md`](FORM-MAU-RENAME-PROPOSAL-20260706.md) | báo cáo | 🏷️ Form Mẫu Rename Proposal — PLAN-20260706-form-mau-standardization | SẠCH | sha256:45bce6be |
| 121 | 06/07/2026 | [`FORM-MAU-VERIFY-AND-APPLY-20260706.md`](FORM-MAU-VERIFY-AND-APPLY-20260706.md) | báo cáo | 🔍 Form Mẫu Verify & Apply — PLAN-20260706-form-mau-standardization | SẠCH | sha256:e567ba56 |
| 122 | 06/07/2026 | [`IMPLEMENTATION-CHUNG-TU-KE-TOAN-20260706.md`](IMPLEMENTATION-CHUNG-TU-KE-TOAN-20260706.md) | báo cáo | 📋 Implementation Report — V0.231: 'chungtuketoan' (V3.44 Option A) | SẠCH | sha256:027270df |
| 123 | 06/07/2026 | [`IMPLEMENTATION-V0230-NGHIEM-THU-DOI-CHIEU.md`](IMPLEMENTATION-V0230-NGHIEM-THU-DOI-CHIEU.md) | báo cáo | 📋 Implementation Report — V0.230: Nghiệm Thu & Đối Chiếu Công Nợ (V3.44) | SẠCH | sha256:0ecfc050 |
| 124 | 06/07/2026 | [`SMOKE-TEST-V0230-AND-FORM-MAU-AUDIT.md`](SMOKE-TEST-V0230-AND-FORM-MAU-AUDIT.md) | báo cáo | 🔬 Smoke Test + Form Mẫu Audit — V0.230 | SẠCH | sha256:26c47f5d |
| 125 | 05/07/2026 | [`AUDIT-V0227-ARCHITECTURE-AND-GAP-SCAN.md`](AUDIT-V0227-ARCHITECTURE-AND-GAP-SCAN.md) | báo cáo | 🔍 AUDIT-V0227 — Architecture Confirm + Gap Scan | SẠCH | sha256:555bc137 |
| 126 | 05/07/2026 | [`REAL-USER-PILOT-V0226B-FINAL-GUARD.md`](REAL-USER-PILOT-V0226B-FINAL-GUARD.md) | báo cáo | 📋 V0.226B Final Guard Before Owner-Approved Apply | SẠCH | sha256:a3b99331 |
| 127 | 05/07/2026 | [`REAL-USER-PILOT-V0227-BATCH0-VERIFY.md`](REAL-USER-PILOT-V0227-BATCH0-VERIFY.md) | báo cáo | 📋 V0.227 Batch 0 — Admin Verify Report | SẠCH | sha256:8c07d6a3 |
| 128 | 05/07/2026 | [`REAL-USER-PILOT-V0227-BATCH1-CEO.md`](REAL-USER-PILOT-V0227-BATCH1-CEO.md) | báo cáo | 📋 V0.227 Batch 1 — CEO Apply Report | SẠCH | sha256:80864b15 |
| 129 | 02/07/2026 | [`REAL-USER-PILOT-V0226A-APPLY-HARDENING.md`](REAL-USER-PILOT-V0226A-APPLY-HARDENING.md) | báo cáo | 📋 V0.226A Apply Hardening Report | SẠCH | sha256:63d555fa |
| 130 | 28/06/2026 | [`REAL-USER-PILOT-MATRIX-DRYRUN-20260628.md`](REAL-USER-PILOT-MATRIX-DRYRUN-20260628.md) | báo cáo | 📋 Real User Pilot Matrix — Dry-Run Report V0.224 | SẠCH | sha256:57b17e97 |
| 131 | 28/06/2026 | [`REAL-USER-PILOT-OWNER-CONFIRMATION-V0225.md`](REAL-USER-PILOT-OWNER-CONFIRMATION-V0225.md) | báo cáo | 📋 Real User Pilot — Owner Confirmation V0.225 | SẠCH | sha256:fc2b8998 |
| 132 | 28/06/2026 | [`REAL-USER-PILOT-UNIQUE-EMPLOYEE-MASTER-V0225C.md`](REAL-USER-PILOT-UNIQUE-EMPLOYEE-MASTER-V0225C.md) | báo cáo | 📋 Unique Employee Master — V0.225C Report | SẠCH | sha256:05f9bdbf |
| 133 | 28/06/2026 | [`REAL-USER-PILOT-UNIQUE-EMPLOYEE-MASTER-V0225D.md`](REAL-USER-PILOT-UNIQUE-EMPLOYEE-MASTER-V0225D.md) | báo cáo | 📋 Unique Employee Master — V0.225D Report | SẠCH | sha256:f6d2428c |
| 134 | 28/06/2026 | [`REAL-USER-PILOT-UNIQUE-EMPLOYEE-MASTER-V0225E.md`](REAL-USER-PILOT-UNIQUE-EMPLOYEE-MASTER-V0225E.md) | báo cáo | 📋 Unique Employee Master — V0.225E Final Cleanup | SẠCH | sha256:dc2557cd |
| 135 | 28/06/2026 | [`REAL-USER-PILOT-V0226-APPLY-PLAN.md`](REAL-USER-PILOT-V0226-APPLY-PLAN.md) | báo cáo | 📋 V0.226 Safe User Apply Plan (Hardened V0.226A) | SẠCH | sha256:1ec7fb59 |
| 136 | 27/06/2026 | [`LOCAL-VS-VPS-DIFF-20260627.md`](LOCAL-VS-VPS-DIFF-20260627.md) | báo cáo | 📊 ERP Tân Phát — Báo Cáo Chênh Lệch Local vs VPS | SẠCH | sha256:c2aafc5b |
| 137 | 27/06/2026 | [`RBAC-P1-GAP-CLOSEOUT-20260627.md`](RBAC-P1-GAP-CLOSEOUT-20260627.md) | báo cáo | 📊 RBAC P1 Gap Closeout — Báo Cáo Chi Tiết Toàn Diện | SẠCH | sha256:cf22d96a |
| 138 | 27/06/2026 | [`RBAC-V0223-EARLY-STAFF-PILOT-GATE.md`](RBAC-V0223-EARLY-STAFF-PILOT-GATE.md) | báo cáo | 🔒 RBAC V0.223 — Early Real Staff Pilot Gate | SẠCH | sha256:e1efd33c |
| 139 | 14/06/2026 | [`MODULE-PROGRESS.md`](MODULE-PROGRESS.md) | báo cáo | 📦 Module Progress — ERP Tân Phát | SẠCH | sha256:1fc2031c |
| 140 | 08/05/2026 | [`CHANGELOG-ARCHIVE.md`](CHANGELOG-ARCHIVE.md) | báo cáo | 📜 Changelog Archive — V0.99 → V0.00 | SẠCH | sha256:e8a2c93c |

## C. CHỈ NỘI BỘ — báo cáo trong `docs/` chưa công khai (140)

| # | Ngày | Tiêu đề | Tệp nội bộ | Lý do giữ nội bộ |
|---|---|---|---|---|
| 1 | 25/12/2026 | BẢNG TIÊU CHÍ NGHIỆM THU GIAO DIỆN — ĐỢT VÁ 1 ('M0 Phân Quyền' + 'M3 Báo Giá 2A' + 'M3 Đơn Hàng 2A') | `docs/reports/UI-CHECKLIST-dot-va-1-m0-m3-2a-20261225.md` | NB-DU-LIEU-KD |
| 2 | 25/12/2026 | BẢNG TIÊU CHÍ NGHIỆM THU — XỬ LÝ 3 ẢNH KHOANH ĐỎ: SẢN PHẨM & FORM BÁO GIÁ ('#310') | `docs/reports/UI-CHECKLIST-san-pham-va-form-bao-gia-310-20261225.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 3 | 24/12/2026 | ✅ BẢNG TIÊU CHÍ NGHIỆM THU GIAO DIỆN — VÁ 'DEBT-162' (BẢNG QUYỀN HÀNH ĐỘNG THEO VAI TRÒ, '/m0/security') | `docs/reports/UI-CHECKLIST-debt162-quyen-hanh-dong-20261224.md` | NB-MA-NGUON |
| 4 | 24/12/2026 | ✅ BẢNG KIỂM NGHIỆM THU GIAO DIỆN — MOBILE DETAIL BOTTOM SHEET '/m1/khach-hang' ('#302') | `docs/reports/UI-CHECKLIST-mobile-detail-sheet-khach-hang-20261224.md` | NB-MA-NGUON |
| 5 | 22/12/2026 | M3 · Nghiệm thu theo #296 · 22/12/2026 | `docs/reports/UI-CHECKLIST-khep-chuoi-m3-20261222.md` | NB-DU-LIEU-KD · NB-MA-NGUON |
| 6 | 21/12/2026 | BẢNG TIÊU CHÍ NGHIỆM THU — KỸ NĂNG (#282) VÀ ĐẨY BÁO CÁO CÔNG KHAI (#283) | `docs/reports/TIEU-CHI-KY-NANG-VA-DAY-CONG-KHAI-20261221.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 7 | 21/12/2026 | M3 · Dòng tổng bản in Báo Giá · 21/12/2026 | `docs/reports/UI-CHECKLIST-ban-in-bao-gia-20261221.md` | NB-DU-LIEU-KD · NB-MA-NGUON |
| 8 | 21/12/2026 | M3 · Tên và mã khách trên Đơn Hàng · 21/12/2026 | `docs/reports/UI-CHECKLIST-don-hang-ma-khach-20261221.md` | NB-MA-NGUON |
| 9 | 21/12/2026 | UI-CHECKLIST — màn M0 › Quy Trình ('/m0/quy-trinh') — 21/12/2026 | `docs/reports/UI-CHECKLIST-m0-quy-trinh-20261221.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 10 | 20/12/2026 | BẢN IN BÁO GIÁ LÀM LẠI THÂN BẢNG + HƯỚNG DẪN ANH TỰ XỬ LÝ KHO GITHUB — 20/12/2026 | `docs/reports/BAN-IN-BAO-GIA-THAN-BANG-VA-GITHUB-20261220.md` | NB-MA-NGUON |
| 11 | 20/12/2026 | QUY HOẠCH GỐC DỰ ÁN + PHƯƠNG ÁN PHÂN TẦNG LUẬT — 20/12/2026 | `docs/reports/QUY-HOACH-GOC-VA-PHAN-TANG-LUAT-20261220.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 12 | 20/12/2026 | TIÊU CHÍ NGHIỆM THU — THÂN BẢNG BẢN IN BÁO GIÁ · 20/12/2026 | `docs/reports/UI-CHECKLIST-ban-in-bao-gia-20261220.md` | NB-DU-LIEU-KD |
| 13 | 06/09/2026 | GÓI BÀN GIAO NOTION — mục sổ #221 → #242 (02/09 → 06/09/2026) | `docs/GOI-BAN-GIAO-NOTION-20260906.md` | NB-MA-NGUON |
| 14 | 06/09/2026 | BỘ TIÊU CHÍ NGHIỆM THU — VÁ RÒ KHOÁ NỘI BỘ (§19.1) + DỌN ĐẦU BẢNG CÒN SÓT (§8/§9) | `docs/reports/UI-CHECKLIST-ro-id-va-dau-bang-20260906.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 15 | 03/09/2026 | GHI CHÚ PHƠI NHIỄM CÒN LẠI — KHO BÁO CÁO CÔNG KHAI | `docs/GHI-CHU-PHOI-NHIEM-CON-LAI-20260903.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 16 | 03/09/2026 | BẢNG TIÊU CHÍ NGHIỆM THU — '/m1/khach-hang' · 03/09/2026 | `docs/reports/UI-CHECKLIST-khach-hang-20260903.md` | NB-MA-NGUON |
| 17 | 29/08/2026 | MÀN PHÂN QUYỀN — BẢN ĐỒ HIỆN TRẠNG · WIREFRAME · TIÊU CHÍ NGHIỆM THU | `docs/reports/UX-PHAN-QUYEN-BAN-DO-VA-WIREFRAME-20260829.md` | NB-MA-NGUON |
| 18 | 28/08/2026 | BẢN SAO NGHIỆM THU — MÀN '/m0/security', PHẦN D3 (VAI TRÒ RIÊNG) — 28/08/2026 | `docs/reports/UI-CHECKLIST-m0-security-d3-20260828.md` | NB-MA-NGUON |
| 19 | 27/08/2026 | WIREFRAME — TRUNG TÂM PHÂN QUYỀN (SECURITY CENTER) | `docs/reports/WIREFRAME-SECURITY-CENTER-20260827.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 20 | 27/08/2026 | WIREFRAME — GOM BIỂU MẪU VÀ HỢP ĐỒNG VÀO THANH BÊN TÀI CHÍNH | `docs/reports/WIREFRAME-SIDEBAR-GOM-TAI-CHINH-20260827.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 21 | 26/08/2026 | LỆCH CƠ SỞ DỮ LIỆU — LOCAL ↔ MÁY VẬN HÀNH (BẢN RIÊNG) | `docs/reports/PHASE1-DB-DRIFT-PRIVATE-20260826.md` | NB-MA-NGUON |
| 22 | 26/08/2026 | SỔ THI HÀNH — PHASE 1 · MODULE & MENU PHỤC VỤ KINH DOANH (BẢN RIÊNG) | `docs/reports/PHASE1-EXECUTION-LEDGER-PRIVATE-20260826.md` | NB-MA-NGUON |
| 23 | 26/08/2026 | WIREFRAME — MÀN "TÀI KHOẢN ĐANG CHỜ PHÂN QUYỀN" | `docs/reports/PHASE1-WIREFRAME-MAN-CHO-PHAN-QUYEN-20260826.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 24 | 25/08/2026 | GÓI QUYẾT ĐỊNH OWNER — 25/08/2026 · XỬ LÝ MỘT LƯỢT | `docs/reports/GOI-QUYET-DINH-OWNER-20260825.md` | NB-DU-LIEU-KD · NB-MA-NGUON |
| 25 | 25/08/2026 | TIÊU CHÍ NGHIỆM THU — MÀN CẤU HÌNH PHỤ CẤP KHỔ TRẢI | `docs/reports/UI-CHECKLIST-cau-hinh-phu-cap-kho-trai-20260825.md` | NB-MA-NGUON |
| 26 | 23/08/2026 | AUDIT ĐỘ RỖNG CỦA LUẬT — 23/08/2026 | `docs/reports/AUDIT-DO-RONG-LUAT-20260823.md` | NB-DU-LIEU-KD · NB-MA-NGUON |
| 27 | 23/08/2026 | KẾ HOẠCH BÀI BẢN — PHÂN QUYỀN LINH HOẠT TOÀN HỆ THỐNG + MẪU ĐƠN HÀNG | `docs/reports/KE-HOACH-PHAN-QUYEN-LINH-HOAT-VA-MAU-DON-HANG-20260823.md` | NB-MA-NGUON |
| 28 | 23/08/2026 | 🔄 KẾ HOẠCH QUAY LUI — ĐỢT PHÁT HÀNH V1.00.353 | `docs/reports/KE-HOACH-QUAY-LUI-V1.00.353.md` | NB-MA-NGUON |
| 29 | 23/08/2026 | KHẢO SÁT GO-LIVE CHUỖI KHÁCH HÀNG → BÁO GIÁ → ĐƠN HÀNG | `docs/reports/KHAO-SAT-GOLIVE-CHUOI-BAN-HANG-20260823.md` | NB-DU-LIEU-KD · NB-MA-NGUON |
| 30 | 23/08/2026 | TIÊU CHÍ NGHIỆM THU — ĐỢT 5: QUYỀN CHUYỂN TRẠNG THÁI THEO TỪNG BƯỚC | `docs/reports/TIEU-CHI-NGHIEM-THU-DOT-5-20260823.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 31 | 23/08/2026 | ✅ NGHIỆM THU GIAO DIỆN — '/m0/security' · MỤC "QUYỀN HÀNH ĐỘNG THEO VAI TRÒ" (ĐỢT D) | `docs/reports/UI-CHECKLIST-m0-security-ma-tran-quyen-20260823.md` | NB-MA-NGUON |
| 32 | 22/08/2026 | KẾ HOẠCH LÙI — PHÁT HÀNH V1.00.351 (22/08/2026) | `docs/reports/KE-HOACH-LUI-V1.00.351.md` | NB-HA-TANG · NB-MA-NGUON |
| 33 | 20/08/2026 | ĐÓNG CHỦ ĐỀ THƯ VIỆN SKILL — THI CÔNG S1–S10 · 20/08/2026 | `docs/reports/DONG-CHU-DE-SKILL-S1-S10-20260820.md` | NB-MA-NGUON |
| 34 | 20/08/2026 | RÀ KỸ CHỐNG SAI SÓT & TRÙNG LẶP — 20/08/2026 | `docs/reports/RA-KY-CHONG-SAI-SOT-20260820.md` | NB-MA-NGUON |
| 35 | 19/08/2026 | 📋 KẾ HOẠCH IMPORT 3 DANH MỤC NỀN TỪ APPSHEET → ERP — v5 (PLAN-ONLY) | `docs/PLAN-IMPORT-APPSHEET-DANHMUC-NEN.md` | NB-MA-NGUON |
| 36 | 19/08/2026 | KẾ HOẠCH NÂNG CẤP THƯ VIỆN SKILL — PLAN ONLY | `docs/SKILL_UPGRADE_PLAN_20260819.md` | NB-MA-NGUON |
| 37 | 17/08/2026 | BÁO CÁO — M5 LÁT C: Giao thiếu / cộng dồn không vượt tổng đặt — nội bộ (private) | `docs/BAO-CAO-M5-LATC-GIAO-THIEU-2026-08-17.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 38 | 16/08/2026 | BÁO CÁO KHÉP VÒNG NÂNG CẤP 5 FILE QUẢN TRỊ (16/08/2026) — nội bộ (private) | `docs/BAO-CAO-CLOSEOUT-5FILE-2026-08-16.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 39 | 16/08/2026 | BÁO CÁO — DỌN KHO BÁO CÁO + LỚP BẢO VỆ MÁY CHỦ #2 (16/08/2026) — nội bộ (private) | `docs/BAO-CAO-DON-KHO-VA-LOP-BAO-VE-2-2026-08-16.md` | NB-HA-TANG · NB-MA-NGUON |
| 40 | 16/08/2026 | BÁO CÁO — PHẦN L (trường 11) + PHẦN M (M5 khảo sát + thiết kế) 16/08/2026 — nội bộ (private) | `docs/BAO-CAO-L-FIELD11-M-M5-KHAO-SAT-2026-08-16.md` | NB-MA-NGUON |
| 41 | 16/08/2026 | BÁO CÁO — M5 LÁT 1: Giao hàng xác nhận → tự trừ tồn thành phẩm + ghi sổ — 16/08/2026 — nội bộ (private) | `docs/BAO-CAO-M5-LAT1-GIAO-HANG-TRU-TON-2026-08-16.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 42 | 16/08/2026 | BÁO CÁO — M5 mở rộng: Trả trước NCC (A) · Upload chứng từ (B) · Giao thiếu/đóng đơn thiếu (C) — V0 + thiết kế  | `docs/BAO-CAO-M5-V0-MO-RONG-ABC-2026-08-16.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 43 | 16/08/2026 | BÁO CÁO — M5 KHO HÀNG, KHẢO SÁT VÒNG 2 (workflow Owner ↔ code thật) — 16/08/2026 — nội bộ (private) | `docs/BAO-CAO-M5-VONG2-WORKFLOW-OWNER-2026-08-16.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 44 | 16/08/2026 | BÁO CÁO ĐỢT TOOLING DỨT ĐIỂM SAU KHÉP VÒNG 5 FILE (16/08/2026) — nội bộ (private) | `docs/BAO-CAO-TOOLING-CLOSEOUT-2026-08-16.md` | NB-MA-NGUON |
| 45 | 16/08/2026 | BÁO CÁO NÂNG CẤP 5 FILE QUẢN TRỊ → VNEXT (16/08/2026) — nội bộ (private) | `docs/BAO-CAO-VNEXT-GOVERNANCE-2026-08-16.md` | NB-BI-MAT · NB-HA-TANG · NB-MA-NGUON |
| 46 | 15/08/2026 | 📋 RULES-INVENTORY — 5 FILE QUẢN TRỊ (rà ngày 15/08/2026) | `docs/RULES-INVENTORY-2026-08-15.md` | NB-MA-NGUON |
| 47 | 11/08/2026 | KẾ HOẠCH PHÁT HÀNH — V1.00.337 (ĐỢT BÁN HÀNG M3) | `docs/RELEASE-PLAN-V1.00.337.md` | NB-MA-NGUON |
| 48 | 10/08/2026 | BÁO CÁO: ĐỘ SẴN SÀNG BÀN GIAO VẬN HÀNH + TỒN ĐỌNG TOÀN DỰ ÁN | `docs/BAO-CAO-BAN-GIAO-VAN-HANH-VA-TON-DONG-2026-08-10.md` | NB-MA-NGUON |
| 49 | 10/08/2026 | LÀM RÕ WORKFLOW: CÔNG VIỆC (M8) ↔ CRM ↔ THIẾT KẾ — VÀ HƯỚNG GOM GỌN | `docs/WORKFLOW-M8-CRM-THIETKE-LAM-RO-2026-08-10.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 50 | 09/08/2026 | 🤝 BÀN GIAO — CHUYỂN SANG LÀM VIỆC BẰNG CURSOR | `docs/BAN-GIAO-SANG-CURSOR-2026-08-09.md` | NB-MA-NGUON |
| 51 | 09/08/2026 | BÁO CÁO ĐIỀU TRA D1 · D2 · D3 — 3 MỤC CHỜ OWNER DUYỆT | `docs/BAO-CAO-DIEU-TRA-D1-D2-D3-2026-08-09.md` | NB-MA-NGUON |
| 52 | 09/08/2026 | ‹tiêu đề đã che — chứa chi tiết hạ tầng/cá nhân› | ‹tên tệp đã che› | NB-HA-TANG |
| 53 | 09/08/2026 | BÁO CÁO F1–F4 — QUAY LUI VỀ CHUẨN VPS + DECISION GATE MỚI | `docs/BAO-CAO-F1-F4-ROLLBACK-VE-CHUAN-VPS-2026-08-09.md` | NB-MA-NGUON |
| 54 | 09/08/2026 | BÁO CÁO — PHỤC HỒI FILE TỪ THÙNG RÁC + CHẠY ĐỦ 8 BỘ TEST CÒN LẠI | `docs/BAO-CAO-PHUC-HOI-THUNG-RAC-VA-TEST-2026-08-09.md` | NB-MA-NGUON |
| 55 | 09/08/2026 | BÁO CÁO RÀ SOÁT TỔNG LỰC TÍNH TOÀN VẸN — SAU SỰ CỐ MẤT FILE 02/08 | `docs/BAO-CAO-RA-SOAT-TONG-LUC-TOAN-VEN-2026-08-09.md` | NB-MA-NGUON |
| 56 | 09/08/2026 | 🛑 STOP — ĐỢT 2 DỪNG: SCHEMA LOCAL ↔ VPS LỆCH 4 CỘT | `docs/STOP-DOT-2-SCHEMA-LECH-MUA-HANG-2026-08-09.md` | NB-MA-NGUON |
| 57 | 08/08/2026 | BÁO CÁO RÀ SOÁT TỔNG LỰC SAU SỰ CỐ MẤT FILE | `docs/BAO-CAO-RA-SOAT-TONG-LUC-SAU-SU-CO-MAT-FILE-2026-08-08.md` | NB-MA-NGUON |
| 58 | 08/08/2026 | BÁO CÁO TỔNG QUAN 11 MODULE ERP + ĐỀ XUẤT MODULE TIẾP THEO | `docs/BAO-CAO-TONG-QUAN-11-MODULE-VA-DE-XUAT-TIEP-THEO-2026-08-08.md` | NB-MA-NGUON |
| 59 | 08/08/2026 | BÁO CÁO TỔNG HỢP CUỐI CÙNG — RÀ SOÁT SAU SỰ CỐ MẤT FILE 02/08/2026 | `docs/PHU-LUC-RA-SOAT-TONG-LUC-2026-08-08-toan-van.md` | NB-HA-TANG · NB-MA-NGUON |
| 60 | 01/08/2026 | BÁO CÁO — M1 MASTER DATA: DETAILED CLOSEOUT | `docs/BAO-CAO-M1-DETAILED-CLOSEOUT-2026-08-01.md` | NB-MA-NGUON |
| 61 | 01/08/2026 | BÁO CÁO — M1 CHỐT QUYẾT ĐỊNH OWNER CUỐI CÙNG | `docs/BAO-CAO-M1-FINAL-OWNER-DECISIONS-CLOSEOUT-2026-08-01.md` | NB-HA-TANG · NB-MA-NGUON |
| 62 | 01/08/2026 | BÁO CÁO — NỀN PHÂN QUYỀN LINH HOẠT M1 (CLOSEOUT) | `docs/BAO-CAO-M1-FLEXIBLE-RBAC-FOUNDATION-CLOSEOUT-2026-08-01.md` | NB-CA-NHAN · NB-MA-NGUON |
| 63 | 01/08/2026 | BÁO CÁO — M1 MENU UAT CLOSEOUT | `docs/BAO-CAO-M1-MENU-UAT-CLOSEOUT-2026-08-01.md` | NB-CA-NHAN · NB-MA-NGUON |
| 64 | 31/07/2026 | BÁO CÁO M1 — CODE CLOSEOUT + 4 QUYẾT ĐỊNH GATE A2 | `docs/BAO-CAO-M1-CODE-AND-A2-DECISION-CLOSEOUT-2026-07-31.md` | NB-HA-TANG · NB-MA-NGUON |
| 65 | 31/07/2026 | BÁO CÁO M1 — GỠ CỔNG LOCAL + AN TOÀN GIÁ (31/07/2026) | `docs/BAO-CAO-M1-LOCAL-GATE-RESOLUTION-DYNAMIC-PRICING-2026-07-31.md` | NB-MA-NGUON |
| 66 | 30/07/2026 | BÁO CÁO RÀ SOÁT HỆ THỐNG HƯỚNG DẪN & CÔNG CỤ AI — ERP TÂN PHÁT | `docs/BAO-CAO-AI-TOOLING-GOVERNANCE-INDEPENDENT-REVIEW-2026-07-30.md` | NB-MA-NGUON |
| 67 | 30/07/2026 | BÁO CÁO CHỐT AI TOOLING & GOVERNANCE — ERP TÂN PHÁT | `docs/BAO-CAO-CHOT-AI-TOOLING-GOVERNANCE-2026-07-30.md` | NB-MA-NGUON |
| 68 | 25/07/2026 | 📋 BÁO CÁO M1 OWNER-CONTRACT DEEP-DIVE (2026-07-25) | `docs/BAO-CAO-M1-OWNER-CONTRACT-DEEP-DIVE-2026-07-25.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 69 | 25/07/2026 | 📋 BÁO CÁO M1 OWNER-CONTRACT — CODE REMEDIATION + TOOL GOVERNANCE (2026-07-25) | `docs/BAO-CAO-M1-OWNER-CONTRACT-FINAL-CODE-REMEDIATION-2026-07-25.md` | NB-CA-NHAN · NB-DU-LIEU-KD · NB-MA-NGUON |
| 70 | 25/07/2026 | 📋 BÁO CÁO M1 OWNER-CONTRACT REMEDIATION (2026-07-25) | `docs/BAO-CAO-M1-OWNER-CONTRACT-REMEDIATION-2026-07-25.md` | NB-MA-NGUON |
| 71 | 25/07/2026 | 📋 BÁO CÁO CHI TIẾT — MODULE MF (TÀI CHÍNH): HIỆN TRẠNG, LỆCH SSOT & PHƯƠNG ÁN ĐÀO SÂU | `docs/BAO-CAO-MF-DAO-SAU-2026-07-25.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 72 | 25/07/2026 | 🔍 BÁO CÁO RÀ SOÁT M1 (MASTER DATA) — ĐỐI CHIẾU 3 TẦNG (DB ↔ SPEC ↔ CODE) | `docs/BAO-CAO-RA-SOAT-M1-3TANG-2026-07-25.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 73 | 25/07/2026 | 🏛️ BÁO CÁO RÀ SOÁT TOÀN HỆ — ĐỐI CHIẾU 3 TẦNG (DB ↔ SPEC NOTION ↔ CODE) | `docs/BAO-CAO-RA-SOAT-TOAN-HE-3TANG-2026-07-25.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 74 | 25/07/2026 | FINAL DOC V3.43.11 CLOSEOUT — 25/07/2026 | `docs/reports/FINAL-DOC-V34311-CLOSEOUT-20260725.md` | NB-CA-NHAN · NB-MA-NGUON |
| 75 | 23/07/2026 | HỒ SƠ TRIỂN KHAI V0.303 — 23/07/2026 | `docs/golive/DEPLOY-V0303-20260723-FULL-REPORT.md` | NB-MA-NGUON |
| 76 | 23/07/2026 | PL4 — SỔ QUYẾT ĐỊNH CỦA OWNER (chốt rồi, KHÔNG hỏi lại) | `docs/golive/PL4-hr-org-rbac/OWNER-DECISIONS-LOG.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 77 | 23/07/2026 | PL4 — PHASE 2: KHẮC PHỤC F1/F1B/F2 (Authorization Remediation) | `docs/golive/PL4-hr-org-rbac/PHASE-2-F1F2-REMEDIATION.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 78 | 23/07/2026 | BẢN NHÁP ĐÍNH CHÍNH BÁO CÁO CÔNG KHAI — CHỜ OWNER DUYỆT | `docs/golive/PUBLIC-REPORT-CORRECTION-R11-DRAFT.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 79 | 22/07/2026 | PL4 — KNOWN GAPS, BLOCKERS & DEFERRED | `docs/golive/PL4-hr-org-rbac/BLOCKERS-DEFERRED.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 80 | 22/07/2026 | PL4 — FINAL TRACE PACK (Evidence Closure) | `docs/golive/PL4-hr-org-rbac/FINAL-TRACE-PACK.md` | NB-MA-NGUON |
| 81 | 22/07/2026 | PL4 — SECTION 9: UI "Tài khoản đăng nhập" + "Chuyển nghỉ việc" | `docs/golive/PL4-hr-org-rbac/PHASE-1-UI-SECTION.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 82 | 22/07/2026 | PL4 — PHASE 1A IMPLEMENTATION REPORT | `docs/golive/PL4-hr-org-rbac/PHASE-1A-IMPLEMENTATION.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 83 | 22/07/2026 | PL4 — PHASE 1B: ACCOUNT PROVISIONING (INACTIVE) + LINKAGE | `docs/golive/PL4-hr-org-rbac/PHASE-1B-LINKAGE.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 84 | 22/07/2026 | PL4 — PHASE 1C: ADMIN SECURITY COMPLETION (activate + password + role) | `docs/golive/PL4-hr-org-rbac/PHASE-1C-SECURITY-BOUNDARY.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 85 | 22/07/2026 | PL4 — PHASE 1D: EMPLOYEE TERMINATION + ACCESS OFFBOARDING | `docs/golive/PL4-hr-org-rbac/PHASE-1D-OFFBOARDING.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 86 | 22/07/2026 | PL4 — TEST & EVIDENCE (Phase 1A–1D + UI) | `docs/golive/PL4-hr-org-rbac/TEST-EVIDENCE.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 87 | 21/07/2026 | 🔬 DEEP ANALYSIS — Chuỗi Quotation → Receivable (M3 → MF) | `docs/golive/DEEP-ANALYSIS-FLOW-M3-MF-20260721.md` | NB-MA-NGUON |
| 88 | 21/07/2026 | DEEP FOLLOWUP — 21/07/2026 (V0.259) | `docs/golive/DEEP-FOLLOWUP-20260721.md` | NB-MA-NGUON |
| 89 | 21/07/2026 | FIX F-SEC-01 — LSX → KTP Transaction (V0.257) | `docs/golive/FIX-F-SEC-01-LSX-KTP-TRANSACTION-V0257.md` | NB-MA-NGUON |
| 90 | 21/07/2026 | FSEC01 MERGE + NEXT STEPS — 21/07/2026 (V0.258) | `docs/golive/FSEC01-MERGE-AND-NEXT-20260721.md` | NB-MA-NGUON |
| 91 | 21/07/2026 | MERGE-GATE RECONCILIATION REPORT — 21/07/2026 | `docs/golive/MERGE-GATE-RECONCILIATION-20260721.md` | NB-MA-NGUON |
| 92 | 21/07/2026 | PLAN F-SEC-02 & F-SEC-03 (V0.258) — PLAN-ONLY, CHƯA IMPLEMENT | `docs/golive/PLAN-F-SEC-02-03-V0258.md` | NB-MA-NGUON |
| 93 | 18/07/2026 | MERGE-GATE REPORT — 18/07/2026 | `docs/golive/MERGE-GATE-20260718.md` | NB-MA-NGUON |
| 94 | 18/07/2026 | TP-ERP CONTROL AUDIT — 18/07/2026 | `docs/golive/TP-ERP-CONTROL-AUDIT-20260718.md` | NB-MA-NGUON |
| 95 | 18/07/2026 | WORKTREE-PRESERVE REPORT — 18/07/2026 | `docs/golive/WORKTREE-PRESERVE-20260718.md` | NB-BI-MAT · NB-MA-NGUON |
| 96 | 14/06/2026 | PLAN-20260614-GOLIVE-FOUNDATION-P0.1 — Full Audit + Implementation Plan | `docs/golive/IMPLEMENTATION-PLAN-P01.md` | NB-BI-MAT |
| 97 | 30/04/2026 | BÁO CÁO RÀ SOÁT - TỔNG THỂ DỰ ÁN ("TOÀN BỘ DỰ ÁN") | `docs/reports/PROJECT_AUDIT_REPORT.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 98 | 06/03/2026 | MC Implementation Status | `docs/MC-Implementation-Status.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 99 | 06/03/2026 | GitHub + VPS Cleanup And Runtime Report | `docs/reports/GITHUB_VPS_CLEANUP_AND_RUNTIME__2026-03-06.md` | NB-HA-TANG · NB-MA-NGUON |
| 100 | 06/03/2026 | MC Production Readiness Report (2026-03-06) | `docs/reports/MC_PRODUCTION_READINESS__2026-03-06.md` | NB-HA-TANG |
| 101 | 04/03/2026 | M1 SHOW CREATE TABLE - Full Evidence | `docs/AUDIT-M1-SCHEMA-SHOW-CREATE-TABLES.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 102 | 04/03/2026 | 🔍 AUDIT: M1.4 - Công Đoạn Sản Xuất - Schema Comparison | `docs/AUDIT-M1.4-CONG-DOAN-SCHEMA-COMPARISON.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 103 | 04/03/2026 | 🔍 AUDIT: M1.4 - Đơn Vị Tính (UOM) - Schema Comparison | `docs/AUDIT-M1.4-UOM-SCHEMA-COMPARISON.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 104 | 04/03/2026 | ✅ M1.2 - SẢN PHẨM & VẬT TƯ - IMPLEMENTATION COMPLETE | `docs/M1.2-IMPLEMENTATION-SUMMARY.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 105 | 04/03/2026 | 🧪 TEST CHECKLIST - M1.2 SẢN PHẨM & VẬT TƯ | `docs/M1.2-TEST-CHECKLIST.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 106 | 04/03/2026 | Gap Audit: M1.3 + M6 (Notion vs Code/Schema) | `docs/M1.3-M6-GAP-AUDIT.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 107 | 04/03/2026 | M3 - Completion Audit & Plan | `docs/M3-COMPLETION-AUDIT.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 108 | 04/03/2026 | M3 - Progress Update | `docs/M3-PROGRESS-UPDATE.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 109 | 04/03/2026 | AUDIT REPORT: Pre-Hotfix Facts Check | `docs/reports/AUDIT_REPORT_PRE_HOTFIX.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 110 | 04/03/2026 | AUDIT REPORT: Tinh Gia Manual (Code First) | `docs/reports/AUDIT_TINH_GIA_MANUAL_CODE_FIRST.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 111 | 04/03/2026 | REVIEW REPORT: Tinh Gia Manual Production Readiness | `docs/reports/REVIEW__TINH_GIA_MANUAL__PRODUCTION_READINESS.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 112 | 04/03/2026 | RESTORE AUDIT - ROOT vs tanphat-erp-frontend (POST SYNC) | `docs/RESTORE-AUDIT-ROOT-vs-tanphat-erp-frontend-POSTSYNC.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 113 | 04/03/2026 | RESTORE AUDIT - ROOT vs tanphat-erp-frontend | `docs/RESTORE-AUDIT-ROOT-vs-tanphat-erp-frontend.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 114 | 04/03/2026 | VERIFICATION STATUS — V0.58 → V0.69 | `docs/verification-v060-close.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 115 | 07/02/2026 | M3 P1/P2 ONE-SHOT FIX TRACE PACK (TEXT-FIRST) | `docs/M3_P1P2_CLOSEOUT_20260207.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 116 | 07/02/2026 | M3 P1/P2 EXECUTION REPORT | `docs/M3_P1P2_EXECUTION_REPORT_20260207.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 117 | 07/02/2026 | M3 P1/P2 POST-EXECUTION VERIFICATION TRACE PACK | `docs/M3_P1P2_TRACE_PACK_20260207.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 118 | 06/02/2026 | M3 COMPREHENSIVE AUDIT REPORT | `docs/M3_AUDIT_REPORT_20260206.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 119 | 22/01/2026 | AUDIT REPORT: Preflight Manual Pricing Code Audit | `docs/reports/AUDIT_PREFLIGHT_MANUAL_PRICING_2026-01-22.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 120 | 22/01/2026 | DATABASE AUDIT REPORT: dmvattu & materialitem | `docs/reports/DB_AUDIT__dm_vat_tu__material_item__2026-01-22.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 121 | 22/01/2026 | DOCS AUDIT REPORT: PHASE 0 CONSISTENCY | `docs/reports/DOCS_AUDIT__PHASE0_CONSISTENCY__2026-01-22.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 122 | 22/01/2026 | IMPLEMENTATION REPORT: Master-SKU Link & Demo Seed | `docs/reports/IMPLEMENT__master_sku_link__material_item_seed__2026-01-22.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 123 | 22/01/2026 | IMPLEMENTATION REPORT: Master-SKU Link by ID & Demo Seed | `docs/reports/IMPLEMENT__master_sku_link_by_id__material_item_reset_seed__2026-01-22.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 124 | 22/01/2026 | PHASE 0: MASTER-SKU READY | `docs/reports/PHASE0__MASTER_SKU_READY__2026-01-22.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 125 | 22/01/2026 | PHASE 0 CLOSE: NOT NULL Enforcement & Code Minimal Fix | `docs/reports/PHASE0_CLOSE__NOT_NULL__CODE_MIN_FIX__2026-01-22.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 126 | 14/01/2026 | Báo Cáo Khôi Phục Code - 09/1/2026 đến 14/1/2026 | `docs/RESTORE-REPORT-20260114.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 127 | 06/01/2026 | Checklist Khôi Phục Code - 06/1/2026 đến 14/1/2026 | `docs/RESTORE-CHECKLIST-06-14-JAN.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 128 | 06/01/2026 | ✅ TÓM TẮT KHÔI PHỤC CODE - 06/1/2026 đến 14/1/2026 | `docs/RESTORE-COMPLETE-SUMMARY.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 129 | 06/01/2026 | Báo Cáo Khôi Phục Code Cuối Cùng - 06/1/2026 đến 14/1/2026 | `docs/RESTORE-FINAL-REPORT-06-14-JAN.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 130 | 06/01/2026 | Tóm Tắt Khôi Phục Code - 06/1/2026 đến 14/1/2026 | `docs/RESTORE-SUMMARY-06-14-JAN.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 131 | 30/12/2025 | ✅ G2 ROLLOUT - PROGRESS REPORT | `docs/AUDIT-G2-ROLLOUT-PROGRESS.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 132 | 30/12/2025 | ✅ CHECKPOINT G1 - GLOBAL UX STANDARD (CORE LAYER) | `docs/AUDIT-GLOBAL-UX-STANDARD-G1-CORE.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 133 | 30/12/2025 | ✅ CHECKPOINT G2 - GLOBAL UX STANDARD (ROLLOUT) | `docs/AUDIT-GLOBAL-UX-STANDARD-G2-ROLLOUT.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 134 | 30/12/2025 | ✅ AUDIT - M0.1 dmnhomuniversal SEQUENCE GENERATION | `docs/AUDIT-M0.1-dm_nhom_universal-SEQUENCE.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 135 | 30/12/2025 | ✅ CHECKPOINT A - M1.1 KHÁCH HÀNG | `docs/AUDIT-M1.1-Checkpoint-A.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 136 | 30/12/2025 | ✅ CHECKPOINT B - M1.1 WIZARD UI (COMPLETE) | `docs/AUDIT-M1.1-Checkpoint-B-Wizard-UI.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 137 | 30/12/2025 | ✅ CHECKPOINT C1 - M1.1 SAVE IN-MEMORY | `docs/AUDIT-M1.1-Checkpoint-C1-SAVE-INMEMORY.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 138 | 30/12/2025 | ✅ CHECKPOINT C2 - M1.1 HARDENING UX (DIRTY GUARD) | `docs/AUDIT-M1.1-Checkpoint-C2-HARDENING.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 139 | 30/12/2025 | ✅ AUDIT - M1.2 dmsanpham SCHEMA LOCKED | `docs/AUDIT-M1.2-dm_san_pham-SCHEMA-LOCKED.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
| 140 | 30/12/2025 | ✅ AUDIT - M1.2 dmvattu SEQ4 + BACKEND COMPUTE | `docs/AUDIT-M1.2-dm_vat_tu-SEQ4-BACKEND-COMPUTE.md` | CHƯA ĐẨY — máy quét SẠCH, cần rà tay trước khi công khai |
