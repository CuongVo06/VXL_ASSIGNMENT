# Thư mục Header (`traffic_light_firmware/Core/Inc/`)

Thư mục này lưu giữ các file header (`.h`) được phân chia rõ ràng theo 4 lớp kiến trúc (ngoài `main.h`, `stm32f1xx_hal_conf.h` và `stm32f1xx_it.h` do STM32CubeIDE tự sinh).

---

## 1. Danh sách các file header hiện có (Bước 4 – Bước 6 & Mục 5.1 Báo cáo)

| Nhóm lớp | Tên file `.h` | Nội dung khai báo chính |
| :--- | :--- | :--- |
| **Dùng chung** | `global.h` | Enum trạng thái chế độ (`MODE_INIT`, `MODE_AUTO`, `MODE_MANUAL`, `MODE_TUNING`), enum trạng thái đèn, các biến thời gian Đỏ/Xanh/Vàng dùng chung (`extern`), biến lưu nhiệt độ/độ ẩm. |
| **Scheduler $O(1)$** | `scheduler.h` | Cấu trúc `sTask` gồm `pTask`, `Delay`, `Period`, `RunMe`, `TaskID`; hằng số `SCH_MAX_TASKS`; nguyên mẫu các hàm `SCH_Init`, `SCH_Add_Task`, `SCH_Delete_Task`, `SCH_Update`, `SCH_Dispatch_Tasks`. |
| **Module phụ trợ** *(phụ thuộc phần cứng)* | `software_timer.h` | API khởi tạo, đặt cờ đếm thời gian (`setTimer`), kiểm tra hết giờ (`isTimerExpired`) và cập nhật (`timerRun`). |
| | `button.h` | API đọc nút nhấn định kỳ, kiểm tra nhấn đơn (`isButtonPressed`), nhấn giữ (`isButtonLongPressed`) và xóa cờ nút. |
| | `traffic_light.h` | Hằng số màu đèn (`RED`, `GREEN`, `YELLOW`, `OFF`), định danh tuyến (`ROAD_1`, `ROAD_2`), API đặt trạng thái đèn từng tuyến (`traffic_set`). |
| | `dht20.h` | Cấu trúc dữ liệu nhiệt độ/độ ẩm, API khởi tạo cảm biến và đọc/cập nhật dữ liệu qua `I2C`. |
| | `lcd.h` | Địa chỉ LCD I2C, API `lcd_init`, `lcd_clear`, `lcd_set_cursor`, `lcd_print_string`, `lcd_print_number`. |
| **Máy trạng thái** *(độc lập phần cứng)* | `fsm_automatic.h` | Hàm khởi tạo và hàm chạy máy trạng thái chế độ tự động (đăng ký dưới dạng task của scheduler). |
| | `fsm_manual.h` | Hàm khởi tạo và hàm chạy máy trạng thái chế độ bằng tay. |
| | `fsm_tuning.h` | Hàm khởi tạo, hàm chạy máy trạng thái chế độ chỉnh thời gian và hàm kiểm tra tính hợp lệ tham số. |

---

## 2. Quy ước viết file `.h`

- **Include Guard bắt buộc:** Mọi file header phải được bao bởi `#ifndef __<TEN_FILE>_H__` / `#define __<TEN_FILE>_H__` / `#endif` (hoặc `#ifndef INC_<TEN_FILE>_H_`) để tránh lỗi nạp trùng khi biên dịch.
- **Đóng gói tối giản:** Chỉ khai báo các hằng số, kiểu dữ liệu và nguyên mẫu hàm công khai thực sự cần thiết cho lớp trên; không đưa định nghĩa biến toàn cục (trừ `extern`) hoặc mã nguồn hàm vào file `.h`.
- **Tách lớp:** Các header của lớp FSM (`fsm_*.h`) không được phụ thuộc vào các header HAL cấp thấp nếu không cần thiết.
