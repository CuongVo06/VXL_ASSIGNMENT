# Hồ sơ thiết kế hệ thống (`design/`)

Thư mục này là nơi tập trung toàn bộ tài liệu thiết kế kiến trúc phần cứng và phần mềm trước khi bắt tay vào viết mã nguồn.

---

## 1. Nguyên tắc bắt buộc: "Thiết kế trước, lập trình sau"

Theo yêu cầu tại **Bước 6.1** của đặc tả đề tài, nhóm không lập trình máy trạng thái một cách cảm tính mà phải hoàn thiện bản vẽ thiết kế và kiểm tra chéo các trường hợp biên trước khi hiện thực trong `firmware/`:
- Xác định chính xác ánh xạ chân phần cứng, tổ hợp đèn, mức logic nút nhấn và thông số định thời.
- Xác định rõ kiến trúc phân lớp để tách biệt hoàn toàn lớp ứng dụng/FSM khỏi lớp phần cứng HAL.
- Phân tích đầy đủ các cung chuyển đổi giữa các chế độ để bảo đảm hệ thống không bao giờ rơi vào trạng thái nguy hiểm (như 2 tuyến cùng sáng đèn Xanh) hoặc kẹt bộ đếm thời gian.

---

## 2. Liên kết với cấu trúc Báo cáo chính thức

Các tài liệu trong `design/` là nguồn dữ liệu trực tiếp cho các mục trọng tâm trong báo cáo (`Template_Report_BTL_CO3009.docx`):
- **Mục 1.3 (Sơ đồ khối):** Lấy từ sơ đồ kiến trúc phân lớp trong `design/diagrams/`.
- **Mục 2 (Thiết kế dự án):** Tổng quan các chế độ hoạt động, sơ đồ chuyển đổi giữa các chế độ lớn và bảng phân tích chi tiết từng cung chuyển chế độ.
- **Mục 3.1 (Kết nối phần cứng):** Lấy từ bảng tra chân, tổ hợp đèn và cấu hình Timer trong `design/hardware/`.
- **Mục 3.4 (Sơ đồ máy trạng thái):** Lấy từ các sơ đồ `fsm_automatic`, `fsm_manual`, `fsm_tuning` trong `design/diagrams/`.

---

## 3. Cấu trúc thư mục con

- [`hardware/`](./hardware/README.md): Bảng tra chân kết nối giữa `XNUCLEO-F103RB` và các module `GROVE`, bảng tổ hợp điều khiển đèn giao thông, bảng mức logic nút nhấn, địa chỉ I2C và phép tính thông số Timer `10 ms`.
- [`diagrams/`](./diagrams/README.md): Quản lý file nguồn và quy chuẩn cho 5 sơ đồ bắt buộc của hệ thống trước khi xuất ảnh sang `report/figures/`.
