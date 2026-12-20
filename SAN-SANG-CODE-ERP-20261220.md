# SẴN SÀNG VÀO CODE ERP — DỌN NỐT VIỆC TỒN · 20/12/2026 (đợt 3)

> **Viết cho:** anh (Owner) + Agent Notion (TanPhatAI, phần gói bàn giao).
> **Sổ Yêu Cầu Owner:** `#270` · `#271` · `#272`.
> **Bản công khai này đã LƯỢC:** đường dẫn mã nguồn, số liệu kinh doanh chính xác, và các chi tiết bảo mật còn tồn. Bản đầy đủ nằm ở kho riêng (`docs/reports/`).

## CHỈ MỤC

1. [Kết luận](#1-kết-luận)
2. [Đã làm trong đợt này](#2-đã-làm-trong-đợt-này)
3. [Việc cần anh duyệt](#3-việc-cần-anh-duyệt)
4. [Việc anh làm tay](#4-việc-anh-làm-tay)
5. [Việc Agent tự làm khi vào code](#5-việc-agent-tự-làm-khi-vào-code)
6. [Gói bàn giao cho Agent Notion](#6-gói-bàn-giao-cho-agent-notion)
7. [Khối báo cáo kết thúc](#7-khối-báo-cáo-kết-thúc)

---

## 1. KẾT LUẬN

**Máy phát triển ĐÃ SẴN SÀNG để code.** Mã khớp GitHub, cơ sở dữ liệu nội bộ chạy, kiểm kiểu 0 lỗi. Không món nợ nào chặn việc viết mã nói chung.

**Chỉ thiếu MỘT quyết định: anh chọn code phần nào tiếp theo.** Mặc định đề xuất:
1. Khép chuỗi Bán Hàng (M3).
2. Nối sang Lệnh Sản Xuất (M4).
3. Làm Tính Giá thành một đợt riêng.

Rà toàn bộ sổ nợ, sổ Owner và các báo cáo, gộp lại còn **68 việc**:

| Nhóm | Số việc |
|---|---|
| Cần anh duyệt | 31 |
| Agent tự làm | 30 |
| Anh làm tay | 7 |
| Đã xong hoặc lỗi thời | 2 |

## 2. ĐÃ LÀM TRONG ĐỢT NÀY

| Việc | Kết quả |
|---|---|
| Tăng tốc cổng kiểm báo cáo công khai (`#270`) | **22 giây → 3,3 giây**. Kết quả giống hệt bản cũ: 178/178 dấu băm trùng khít, cổng 26/26, kiểm ngược 16/16. **Không nới luật, không bỏ phép kiểm nào.** |
| Vá lỗ "đạt giả" | Kho báo cáo công khai được dời vào trong thư mục dự án. Cổng cũ không tìm thấy kho thì "bỏ qua" mà vẫn báo xanh. Nay: tìm đúng chỗ mới, **thiếu kho thì báo ĐỎ**; kho mã riêng được chặn để không gói nhầm kho công khai vào. |
| Cấu hình kiểm mã | Công cụ kiểm mã (ESLint) đang quét lạc vào thư mục sao lưu cũ; nay loại trừ đúng. Danh sách tệp kiểm kiểu không đổi. |
| Ghi nợ mới `DEBT-207` | 844 vấn đề lint có sẵn trong mã, trước đây chưa vào sổ. Không chặn bản dựng; dọn dần khi đụng từng module. |
| Kiểm cơ sở dữ liệu nội bộ (chỉ đọc) | Chế độ SQL là **nghiêm**: ghi quá độ dài cột thì báo lỗi, không cắt im lặng. Máy vận hành chưa đo. |
| Ghi bù `#272` | Câu anh hỏi 23/11 về việc chặn đưa vào vận hành chưa từng vào sổ; đã ghi bù, giữ mốc thật. |

## 3. VIỆC CẦN ANH DUYỆT

### 3A. Chặn việc code — đúng một việc

- **Phạm vi code tiếp theo** (`#254`). Mặc định:
  1. Khép M3: vá động cơ quy trình, làm mẫu in Đơn Hàng, bỏ chỗ hiện mã khách giả.
  2. Nối M4 Lệnh Sản Xuất.
  3. Tính Giá làm đợt riêng.
- **Anh trả lời:** "đồng ý thứ tự", hoặc nêu module muốn làm trước.

### 3B. Nên "gật một lần" trước khi vào M3

| # | Việc | Mặc định |
|---|---|---|
| 1 | Ba lỗi động cơ quy trình (`#235`) | Chặn xoá quy trình đang dùng · thêm trạng thái mới phải sửa mã kèm · quy trình Thiết kế kiểm từng bước |
| 2 | Quy ước tên bảng/cột mới (`DEBT-163`) | Không đổi tên cũ; tên mới theo kiểu tiếng Việt số đông |
| 3 | Một nguồn quyền xem giá vốn (`DEBT-098`) | Giữ cơ chế đang chạy thật, bỏ cơ chế thứ hai |
| 4 | Tài liệu cũ lệch cơ sở dữ liệu (`DEBT-029`) | Coi cơ sở dữ liệu thật là chuẩn; tài liệu cũ gắn nhãn lịch sử |
| 5 | Ô "Sale phụ trách" (`DEBT-047`) | Cho chọn mọi nhân viên đang làm, đánh dấu người chưa có tài khoản |
| 6 | Mẫu bố cục trang chứng từ (`DEBT-093`) | Agent dựng một trang mẫu cho anh xem trước khi code màn chứng từ mới |

### 3C. Chặn triển khai và bản in — không chặn code

- **Duyệt bằng mắt bản in Báo Giá** (`DEBT-152`). Xem 5 ảnh, khoảng 5 phút. Duyệt xong thì mở được triển khai bản V1.00.371 và mẫu in Đơn Hàng.
- **Triển khai V1.00.371.** Sau khi duyệt bản in, anh trả lời một câu "triển khai". Cùng lần đó Agent kiểm các việc còn tồn trên máy vận hành.

### 3D. Không chặn code — quản trị

Gom thư mục sao lưu ngoài gốc · xoá 3 thư mục rỗng · chọn một vùng demo · chọn nơi sao lưu lịch sử ngoài máy · phân tầng luật (chỉ cần khi chuyển sang Codex/Antigravity). Mỗi việc đã có phương án mặc định ở bản quy hoạch 20/12.

## 4. VIỆC ANH LÀM TAY

- Một việc phải làm bằng tài khoản GitHub của anh. Hướng dẫn nằm ở kho riêng; mất khoảng 3 phút.
- Máy khác (nếu có) còn bản sao kho báo cáo công khai: **xoá và lấy về lại**, vì lịch sử kho đã viết lại ngày 20/12.
- Danh sách người dùng thật + vai trò · chia khách hàng cho đội sale · danh mục sản phẩm thật. Ba việc này cần trước khi vận hành thật.
- Chuyển các gói bàn giao cho Agent Notion (không gấp).
- Gemini CLI · Antigravity: mở lại đúng thư mục gốc hiện tại, chỉ khi anh dùng hai công cụ này.

## 5. VIỆC AGENT TỰ LÀM KHI VÀO CODE

- **Đầu đợt M3:**
  - viết bài kiểm tự động cho động cơ quy trình;
  - rà toàn văn hai màn lớn nhất M3, liệt kê mọi nhánh dữ liệu giả;
  - bỏ hiển thị mã khách giả và mã nội bộ trên màn hình;
  - thiếu người phụ trách thì báo lỗi, không tự gán.
- **Khi đụng M1:**
  - mã khách theo chuẩn "KH + ngày giờ" anh đã chốt;
  - nạp khách hàng loạt báo lỗi từng dòng.
- **Mỗi module:** quyền ghi theo từng màn · dọn lint và nợ giao diện của chính màn đó.

## 6. GÓI BÀN GIAO CHO AGENT NOTION

| Mã sổ | Nguyên văn + mốc thật | Phạm vi · điều cấm mở rộng | Trang Notion | Điều CHƯA chứng minh |
|---|---|---|---|---|
| `#271` | *«Còn vấn đề nào chưa xử lý , chưa sẵn sàng, cần anh duyệt, hoặc anh làm thủ công thì xử lý hoặc đề xuất anh làm nhé. chuẩn bị chu đáo hết đi để tiến hành vào việc chính là code app erp tân phát nè em. mất thời gian cả ngày cho việc quy hoạch đó em»* — 20/12/2026 | Chuyển trọng tâm từ quy hoạch sang code ERP. **CẤM** suy ra Owner đã chọn module: phạm vi kế tiếp **chưa chốt** | CHƯA XÁC ĐỊNH (trang lộ trình, nếu có) | Owner chưa trả lời mục 3A, 3B |
| `#270` · `#272` | Thuần kỹ thuật / câu hỏi — `NOT_APPLICABLE` | — | — | — |

## 7. KHỐI BÁO CÁO KẾT THÚC

```
════════════ BÁO CÁO KẾT THÚC ════════════
1. ĐÃ LÀM
   - Tăng tốc cổng kiểm công khai 22 giây → 3,3 giây, kết quả giống hệt (178/178)
   - Vá lỗ đạt giả khi kho công khai dời chỗ; thiếu kho nay báo ĐỎ
   - Loại trừ thư mục sao lưu khỏi công cụ kiểm mã; ghi nợ DEBT-207
   - Rà toàn bộ việc tồn → 68 việc, lập bảng quyết định có mặc định; ghi bù #272

2. PHẠM VI
   ĐỤNG    : cổng kiểm · cấu hình kiểm mã · sổ đường dẫn · sổ nợ · sổ Owner · chỉ mục · báo cáo
   KHÔNG ĐỤNG: mã ứng dụng · cơ sở dữ liệu (chỉ đọc máy nội bộ) · máy vận hành · phiên bản · năm tệp luật

3. BẰNG CHỨNG
   so bản cũ/mới hàm băm → 178 = 178, thiếu 0 · thừa 0 → FILE_PROVEN
   cổng công khai 26/26 (3,3 giây) · kiểm ngược 16/16 · chuỗi cổng quản trị exit 0 → FILE_PROVEN
   thiếu kho → cổng ĐỎ (exit 1) → FILE_PROVEN
   danh sách tệp kiểm kiểu trước/sau giống hệt → CODE_PROVEN
   chế độ SQL máy nội bộ (phiên chỉ đọc) → nghiêm → DB_PROVEN (chỉ máy phát triển)

4. GHI SỔ YÊU CẦU OWNER
   [x] ĐÃ GHI — mục #270 · #271 · #272

5. PUSH BÁO CÁO CÔNG KHAI
   [x] ĐÃ PUSH — kho Baocaoerptanphat · file SAN-SANG-CODE-ERP-20261220.md (mã commit ở kho riêng, mục 5 bản đầy đủ)

6. CÒN SÓT / CHƯA LÀM
   - Các việc trên máy vận hành — gộp lần triển khai kế tiếp
   - Danh sách "Agent tự làm" — làm khi vào từng module
   - Gói bàn giao Notion bù cho các mục cũ; dọn trạng thái cũ trong sổ

7. ĐANG CHỜ OWNER
   - Phạm vi code tiếp theo (3A) → chặn: bắt đầu code
   - 6 hướng mặc định (3B) → chặn: vá động cơ quy trình, bảng mới, màn giá vốn
   - Duyệt bản in Báo Giá (3C) → chặn: triển khai V1.00.371, mẫu in Đơn Hàng

8. BƯỚC KẾ TIẾP — ĐÚNG MỘT VIỆC
   Khi anh chốt 3A: mở đợt M3 bằng bài kiểm tự động cho động cơ quy trình.

9. CHƯA XÁC MINH ĐƯỢC
   - Các việc trên máy vận hành — Ai: Agent, trong lần triển khai có duyệt của Owner

10. TRẠNG THÁI CHUNG
   [x] PROVISIONAL — đủ để code ngay khi Owner chốt 3A; lên PASS khi Owner trả lời 3A + 3B

11. NÉN PHIÊN & ĐỌC LẠI THAM CHIẾU
   Phiên có bị nén ngữ cảnh không: CÓ
   Đã đọc lại sau nén: luật (tiêm lại) · sổ đường dẫn · sổ nợ · sổ trạng thái bí mật · chỉ mục ·
   bản đồ thư mục · sổ Owner (#235, #254, #256, #270, #271)
═══════════════════════════════════════════
```
