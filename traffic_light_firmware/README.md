# Mã nguồn Firmware STM32CubeIDE (`traffic_light_firmware/`)

Thư mục này chứa toàn bộ dự án `STM32CubeIDE` cho bo mạch **`XNUCLEO-F103RB`** (vi điều khiển **`STM32F103RB`**).

---

## 1. Cảnh báo cấu hình sống còn (Bước 2.3 — Bắt buộc tuân thủ)

Khi tạo hoặc cấu hình dự án trên `STM32CubeIDE`, **BẮT BUỘC** thực hiện đúng 2 bước sau:
1. Tạo dự án mới từ thẻ **Board Selector** và chọn đúng bo mạch **`NUCLEO-F103RB`** *(khác hoàn toàn với chip `STM32F103C6` thường dùng khi mô phỏng Proteus)*.
2. Mở file cấu hình `.ioc` → vào **`Pinout & Configuration -> System Core -> SYS`** → tại mục **Debug**, bắt buộc chọn **`Serial Wire`**.

> **CẢNH BÁO QUAN TRỌNG:** Nếu quên chọn **`Debug: Serial Wire`**, mạch `XNUCLEO-F103RB` sẽ **chỉ nạp được duy nhất một lần** rồi mất khả năng nạp/debug ở các lần sau (do chân SWDIO/SWCLK bị cấu hình lại thành GPIO thường).
>
> **Cách khắc phục nếu đã lỡ nạp sai:** Thực hiện lại đúng 2 bước trên (chọn `SYS -> Debug: Serial Wire`), lưu `.ioc`, build lại dự án và làm theo hướng dẫn khôi phục nạp được nêu tại mục 2.3 của `docs/ThongBao_BTL_CO3009.docx`: [https://www.youtube.com/watch?v=qxaW6FMiVWQ](https://www.youtube.com/watch?v=qxaW6FMiVWQ).

---

## 2. Cấu hình `.ioc` ban đầu (Bước 2.4)

1. **GPIO:** Cấu hình các chân Output cho 2 module đèn giao thông (`D3–D6`), LED trên bo (`PA5`, `PC9`) và Input cho 4 nút nhấn (`D7–D10`) + nút `USER` (`PC13`) đúng theo bảng tra chân phần cứng của nhóm.
2. **I2C:** Bật ngoại vi **`I2C1`** (chế độ Standard/Fast phù hợp cho cả `DHT20` và `LCD I2C` trên khe đỏ).
3. **Timer:** Cấu hình một Timer (ví dụ **`TIM2`**) với giá trị `PSC` và `ARR` đã tính theo `f_TIM` thực tế để tạo ngắt chu kỳ chính xác **`10 ms`**, đồng thời **bật ngắt Timer trong thẻ NVIC Settings**.

---

## 3. Cấu trúc dự án STM32CubeIDE hiện tại

- Dự án `Traffic_Light.ioc` đã được tích hợp đầy đủ trong `traffic_light_firmware/` gồm: `.project`, `.cproject`, `.mxproject`, `.settings/`, `Traffic_Light.ioc`, `Traffic_Light.launch`, `STM32F103RBTX_FLASH.ld`, `Drivers/` và `Core/` (`Startup/`, `Inc/`, `Src/`). *(Thư mục `Debug/` do IDE tự sinh khi build đã được `.gitignore` loại trừ.)*
- Thành viên trong nhóm sau khi `git clone` chỉ cần mở trực tiếp bằng thao tác **`File -> Open Projects from File System...`** trỏ tới `traffic_light_firmware/`, sau đó build (`Ctrl + B`) và nạp (`Run`) ngay mà không cần cấu hình lại đường dẫn.

---

## 4. Nguyên tắc lập trình bắt buộc

1. **Cấm `HAL_Delay()` từ Bước 4 trở đi:**
   - Chỉ được dùng `HAL_Delay()` tạm thời ở Bước 3 (kiểm thử phần cứng sơ khởi). Từ Bước 4 trở đi, **tuyệt đối không dùng `HAL_Delay()`** trong chương trình chính hoặc trong các tác vụ; mọi tác vụ định thời phải chạy thông qua `Scheduler O(1)` và `software_timer`.
2. **Tách lớp phần cứng / phần mềm nghiêm ngặt:**
   - Chỉ các module phụ trợ (`software_timer`, `button`, `traffic_light`, `dht20`, `lcd`) và `main.c` mới được phép gọi hàm thư viện `HAL_*` (`HAL_GPIO_*`, `HAL_I2C_*`, `HAL_TIM_*`).
   - Tuyệt đối **KHÔNG** gọi bất kỳ hàm `HAL_*` nào bên trong các file máy trạng thái (`fsm_automatic.c`, `fsm_manual.c`, `fsm_tuning.c`).
3. **Quy ước đặt tên:**
   - Tên file viết thường, nối bằng dấu gạch dưới (`snake_case`), ví dụ: `fsm_automatic.c`, `traffic_light.h`.
   - Tên hàm theo dạng `<module>_<hành_động>()`, ví dụ: `button_read()`, `traffic_set_state()`, `dht20_read_data()`.
