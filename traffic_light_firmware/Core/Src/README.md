# Thư mục Mã nguồn (`traffic_light_firmware/Core/Src/`)

Thư mục này chứa đủ 10 file `.c` ứng dụng hiện thực tương ứng với từng header trong `Core/Inc/`, cùng với `main.c` và các file hệ thống do `STM32CubeIDE` sinh ra (`stm32f1xx_hal_msp.c`, `stm32f1xx_it.c`, `system_stm32f1xx.c`, `syscalls.c`, `sysmem.c`).

---

## 1. Danh sách file nguồn & Ràng buộc kỹ thuật từng nhóm

### A. Dùng chung (`global.c`)
- Định nghĩa và gán giá trị khởi tạo mặc định cho các biến toàn cục dùng chung giữa các FSM (trạng thái chế độ hiện tại, thời gian Đỏ/Xanh/Vàng mặc định hợp lệ, biến đếm giây hiển thị, dữ liệu nhiệt độ/độ ẩm).

### B. Bộ lập lịch tác vụ $O(1)$ (`scheduler.c`)
- **Độ phức tạp bắt buộc:** Hàm `SCH_Update()` phải đạt độ phức tạp thời gian **$O(1)$** (sử dụng danh sách đã sắp xếp theo **Delay tương đối**; mỗi lần ngắt chỉ giảm `Delay` của phần tử đầu danh sách `SCH_tasks_G[0]`, khi về `0` thì tăng `RunMe`).
- **Hỗ trợ one-shot task:** Nếu `Period == 0`, sau khi thực thi trong `SCH_Dispatch_Tasks()`, tác vụ phải được tự động xóa khỏi danh sách.
- **Cấu trúc lưu trữ:** Nhóm có thể tự chọn cài đặt bằng **Array** (mảng tĩnh có sắp xếp/dịch chuyển hoặc vòng) hoặc **Linked List** (danh sách liên kết) và giải thích chi tiết ưu/nhược điểm trong báo cáo.
- **Điểm móc vào `main.c`:**
  - Gọi `SCH_Update()` bên trong callback ngắt Timer `HAL_TIM_PeriodElapsedCallback()`.
  - Gọi `SCH_Dispatch_Tasks()` liên tục trong vòng lặp `while (1)` của `main.c`.

### C. Nhóm Module phụ trợ (`software_timer.c`, `button.c`, `traffic_light.c`, `dht20.c`, `lcd.c`)
> Đây là **nơi duy nhất** (cùng với `main.c`) được phép gọi các hàm `HAL_*`.

| File nguồn | Yêu cầu kỹ thuật trọng tâm |
| :--- | :--- |
| `software_timer.c` | Cập nhật bộ đếm các timer phần mềm thông qua một task định kỳ `10 ms` trên scheduler. |
| `button.c` | Quét trạng thái các nút nhấn mỗi `10 ms`, hiện thực thuật toán **chống dội phím (debounce)**, phát hiện nhấn đơn và nhấn giữ (nếu dùng), cung cấp API sạch kiểu `isButtonPressed(index)`. |
| `traffic_light.c` | Cung cấp API điều khiển từng tuyến đèn (ví dụ `traffic_set(1, RED)`) ánh xạ đúng sang cặp tín hiệu GPIO dựa theo bảng tổ hợp đã kiểm chứng ở Bước 3.2. |
| `dht20.c` | Giao tiếp bus `I2C1` theo đúng quy trình datasheet `DHT20`, đọc dữ liệu với **chu kỳ hợp lý** (ví dụ `1–2 s/lần`, tuyệt đối không đọc liên tục làm nghẽn I2C/CPU) và quy đổi nhiệt độ (°C), độ ẩm (%RH). |
| `lcd.c` | Giao tiếp `LCD I2C` (IC `PCF8574`): khởi tạo 4-bit, xóa màn hình, đặt con trỏ hàng/cột, in chuỗi và số. **Lưu ý:** luôn dịch trái 1 bit địa chỉ I2C 7-bit (`addr << 1`) khi gọi `HAL_I2C_Master_Transmit()`. |

### D. Nhóm Máy trạng thái (`fsm_automatic.c`, `fsm_manual.c`, `fsm_tuning.c`)
- **RÀNG BUỘC TUYỆT ĐỐI:** **Không được chứa bất kỳ lệnh `HAL_GPIO_*`, `HAL_I2C_*`, `HAL_TIM_*` hay `HAL_Delay()` nào.**
- Mọi thao tác đọc nút, bật/tắt đèn, định thời và in thông tin lên LCD đều phải gọi gián tiếp qua API của nhóm module phụ trợ (`button`, `traffic_light`, `software_timer`, `lcd`).
- Các hàm thực thi FSM được đăng ký chạy định kỳ dưới dạng tác vụ của `Scheduler O(1)` (hoặc điều phối qua bộ chọn chế độ chính).
