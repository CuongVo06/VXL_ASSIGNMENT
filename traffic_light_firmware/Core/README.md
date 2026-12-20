# Kiến trúc mã nguồn ứng dụng (`traffic_light_firmware/Core/`)

Thư mục `Core/` tuân theo cấu trúc chuẩn do `STM32CubeIDE` sinh ra và định hướng tổ chức mã nguồn tại **Mục 5.1** của `Template_Report_BTL_CO3009.docx`:

- [`Inc/`](./Inc/README.md): Chứa toàn bộ file header (`.h`) khai báo kiểu dữ liệu, hằng số và nguyên mẫu hàm công khai.
- [`Src/`](./Src/README.md): Chứa toàn bộ file mã nguồn (`.c`) hiện thực chi tiết, cùng với `main.c` và các file cấu hình ngắt/hệ thống của STM32.
- `Startup/`: Chứa file khởi động assembly `startup_stm32f103rbtx.s` cho vi điều khiển `STM32F103RBTX`.

---

## Bảng phân bổ 4 lớp kiến trúc phần mềm

| Lớp kiến trúc | Thành phần / Module | Vai trò & Quyền truy cập phần cứng |
| :--- | :--- | :--- |
| **1. Dùng chung** | `global` | Lưu trạng thái hệ thống hiện tại, hằng số chế độ (`AUTOMATIC`, `MANUAL`, `TUNING`), thời gian cài đặt `Đỏ – Xanh – Vàng` và dữ liệu môi trường dùng chung. |
| **2. Bộ lập lịch $O(1)$** | `scheduler` | Quản lý hàng đợi tác vụ theo thời gian thực (`SCH_Add_Task`, `SCH_Delete_Task`, `SCH_Update` $O(1)$, `SCH_Dispatch_Tasks`), hỗ trợ one-shot task. |
| **3. Module phụ trợ (Hardware Abstraction)** | `software_timer`, `button`, `traffic_light`, `dht20`, `lcd` | Giao tiếp trực tiếp với ngoại vi thông qua thư viện STM32 HAL và cung cấp API sạch, độc lập phần cứng cho lớp trên. |
| **4. Ứng dụng / Máy trạng thái (FSM)** | `fsm_automatic`, `fsm_manual`, `fsm_tuning` | Điều khiển logic đèn giao thông, chuyển chế độ an toàn và hiển thị giao diện; **tuyệt đối không gọi trực tiếp hàm `HAL_*`**. |
