# Hướng dẫn soạn thảo Báo cáo chính thức (`report/`)

Thư mục này dùng để lưu trữ file soạn thảo báo cáo (`.docx`) và file báo cáo nộp chính thức (`.pdf`), được trình bày theo mẫu chuẩn **`docs/Template_Report_BTL_CO3009.docx`**.

---

## 1. Cấu trúc 5 chương chuẩn theo Template

1. **Chương 1 — Giới thiệu dự án:**
   - 1.1. Tổng quan đề tài và bối cảnh phần cứng (`XNUCLEO-F103RB`).
   - 1.2. Các chức năng chính của hệ thống.
   - 1.3. Sơ đồ khối kiến trúc phân lớp (`Hình 1.2`).
2. **Chương 2 — Thiết kế dự án:**
   - 2.1. Tổng quan các chế độ hoạt động (`AUTOMATIC`, `MANUAL`, `TUNING`).
   - 2.2. Máy trạng thái chuyển đổi giữa các chế độ lớn (`Hình 2.1`).
   - 2.3. **Phân tích chuyển đổi giữa các chế độ lớn (Trọng tâm 30% điểm):** Phân tích rõ 5 khía cạnh cho từng cung chuyển (trạng thái đèn, quản lý timer/task, biến đếm thời gian, hiển thị LCD, bảo đảm an toàn không bao giờ 2 tuyến cùng Xanh).
3. **Chương 3 — Hiện thực dự án:**
   - 3.1. Kết nối phần cứng (bảng tra chân `D3–D10`, `I2C1`, tổ hợp đèn, mức logic nút nhấn, thông số Timer `10 ms` và `Hình 1.1`).
   - 3.2. Hiện thực `Scheduler O(1)` (cấu trúc dữ liệu Array/Linked List, giải thích độ phức tạp $O(1)$ của `SCH_Update`, cơ chế one-shot task, trích đoạn code).
   - 3.3. Hiện thực các module phụ trợ (`software_timer`, `button`, `traffic_light`, `dht20`, `lcd`).
   - 3.4. Thiết kế & Hiện thực các máy trạng thái (`Hình 3.1`, `Hình 3.2`, `Hình 3.3` và trích đoạn code `fsm_*.c`).
4. **Chương 4 — Tổng kết:**
   - 4.1. Kết quả đạt được (bảng đối chiếu với yêu cầu đề tài).
   - 4.2. Hạn chế hiện tại và hướng phát triển mở rộng.
   - 4.3. Phân công công việc và mức độ đóng góp thực tế của từng thành viên (khớp lịch sử commit GitHub).
5. **Chương 5 — Hướng dẫn sử dụng mã nguồn & Tài liệu tham khảo:**
   - 5.1. Cấu trúc cây thư mục mã nguồn.
   - 5.2. Hướng dẫn build & nạp trên `STM32CubeIDE`.
   - 5.3. Hướng dẫn vận hành hệ thống và link video demo.
   - Tài liệu tham khảo (liệt kê datasheet, RM0008, tài liệu môn học).

---

## 2. Quy ước đặt tên file nộp bắt buộc

- Tên file PDF nộp lên LMS phải tuân thủ đúng định dạng:
  **`CO3009_Nhom<XX>_Report.pdf`** *(ví dụ: `CO3009_Nhom05_Report.pdf`)*.
- Toàn bộ hình ảnh chèn vào báo cáo được lưu tập trung tại thư mục con [`figures/`](./figures/README.md).

---

## 3. Checklist kiểm tra trước khi xuất PDF nộp LMS

- [ ] **Trang bìa:** Điền đầy đủ Họ tên, MSSV, Lớp, Nhóm, Tên đề tài, Bảng phân công & % đóng góp (khớp với lịch sử commit trên GitHub), link repo GitHub, nhánh/tag nộp bài (`main` / `v1.0-final`) và **7 ký tự đầu của commit hash cuối**.
- [ ] **Xóa hướng dẫn mẫu:** **Xóa toàn bộ các đoạn văn bản `[Hướng dẫn]` màu xám** có sẵn trong file `Template_Report_BTL_CO3009.docx`.
- [ ] **Cập nhật Mục lục:** Nhấp chuột phải vào Mục lục (Table of Contents) → chọn **`Update Field -> Update entire table`** để số trang và tiêu đề khớp hoàn toàn.
- [ ] **Hình ảnh & Bảng biểu:** Đầy đủ `Hình 1.1` đến `Hình 3.3` rõ nét; đầy đủ bảng tra chân, bảng tổ hợp đèn, bảng phân tích chuyển chế độ, bảng kết quả kiểm thử.
- [ ] **Trích đoạn mã nguồn:** Trích dẫn ngắn gọn, đúng trọng tâm các phần tiêu biểu như `MX_GPIO_Init()`, `SCH_Update()`, và các hàm `fsm_*.c` (không dán tràn lan cả file dài).
- [ ] **Kiểm tra định dạng PDF:** Mở file `CO3009_Nhom<XX>_Report.pdf` kiểm tra không lỗi font tiếng Việt, không vỡ bảng hoặc nhảy trang bất thường trước khi nộp.
