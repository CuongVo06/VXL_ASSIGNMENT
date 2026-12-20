# Thư mục hình ảnh Báo cáo (`report/figures/`)

Thư mục này lưu giữ toàn bộ hình ảnh gốc (`.png`, `.jpg`, `.svg`) được chèn vào báo cáo, đặt tên thống nhất khớp với đánh số hình trong `Template_Report_BTL_CO3009.docx`.

---

## 1. Danh mục hình ảnh chuẩn cần chuẩn bị

| Tên file chuẩn | Mã hình trong Báo cáo | Mô tả nội dung |
| :--- | :---: | :--- |
| `fig_1_1_hardware_setup.*` | **Hình 1.1** | Ảnh chụp hệ thống phần cứng hoàn chỉnh của nhóm (`XNUCLEO-F103RB` gắn mạch `GROVE`, 2 module đèn, 2 module nút nhấn, `DHT20` và `LCD I2C` đang hoạt động). |
| `fig_1_2_system_block.*` | **Hình 1.2** | Sơ đồ khối hệ thống phân lớp (Hardware → Drivers/Modules → Scheduler $O(1)$ → Application/FSM). |
| `fig_2_1_mode_fsm.*` | **Hình 2.1** | Sơ đồ máy trạng thái chuyển đổi giữa 3 chế độ lớn (`AUTOMATIC`, `MANUAL`, `TUNING`). |
| `fig_3_1_fsm_automatic.*` | **Hình 3.1** | Sơ đồ máy trạng thái chế độ tự động (`fsm_automatic`). |
| `fig_3_2_fsm_manual.*` | **Hình 3.2** | Sơ đồ máy trạng thái chế độ bằng tay (`fsm_manual`). |
| `fig_3_3_fsm_tuning.*` | **Hình 3.3** | Sơ đồ máy trạng thái chế độ chỉnh thời gian (`fsm_tuning`). |

---

## 2. Quy ước chất lượng & Đồng bộ

- **Độ rõ nét:** Xuất ảnh ở độ phân giải cao (tối thiểu `300 DPI` hoặc kích thước đủ lớn đối với ảnh PNG) để chữ và nhãn cung chuyển trên sơ đồ không bị mờ khi xuất PDF hoặc in ấn.
- **Tương phản & Nền:** Ưu tiên sử dụng **nền trắng**, chữ đen/màu đậm dễ đọc trên nền giấy trắng của tài liệu Word/PDF.
- **Đồng bộ nguồn:** Mọi sơ đồ `fig_1_2` đến `fig_3_3` phải được xuất trực tiếp từ các file thiết kế gốc trong `design/diagrams/` để bảo đảm khi chỉnh sửa thiết kế có thể cập nhật đồng bộ sang báo cáo.
