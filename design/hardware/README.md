# Thiết kế kết nối phần cứng & Thông số ngoại vi (`design/hardware/`)

Thư mục này lưu giữ toàn bộ thông số phần cứng đã đối chiếu từ schematic và kiểm chứng thực tế ở Bước 3, làm cơ sở cấu hình file `.ioc` và viết **Mục 3.1** trong báo cáo.

---

## 1. Tổng hợp kết nối thiết bị trên `XNUCLEO-F103RB` + `GROVE`

| Thiết bị / Ngoại vi | Vị trí cắm trên bo `GROVE` / `NUCLEO` | Giao tiếp / Ghi chú |
| :--- | :--- | :--- |
| **Module đèn giao thông 1** *(Tuyến 1)* | Chân `D3 – D4` | 2 tín hiệu số (GPIO Output) → tạo 4 trạng thái hiển thị |
| **Module đèn giao thông 2** *(Tuyến 2)* | Chân `D5 – D6` | 2 tín hiệu số (GPIO Output) → tạo 4 trạng thái hiển thị |
| **Module nút nhấn 1** *(2 nút)* | Chân `D7 – D8` | Nối trực tiếp GPIO Input |
| **Module nút nhấn 2** *(2 nút)* | Chân `D9 – D10` | Nối trực tiếp GPIO Input |
| **Cảm biến `DHT20` & Màn hình `LCD`** | Khe **`I2C`** *(màu đỏ)* | Dùng chung bus `I2C1` (mỗi thiết bị có địa chỉ riêng) |
| **LED tích hợp sẵn trên bo** | Chân `PA5` *(LD2)* và `PC9` | Dùng kiểm thử phần cứng & kiểm chứng `Scheduler O(1)` |
| **Nút nhấn `USER` trên bo** | Chân `PC13` | Dùng hỗ trợ kiểm thử GPIO Input ở Bước 3 |

---

## 2. Mẫu bảng tra chân Arduino `D3–D10` & Ngoại vi (Mục 3.1 Báo cáo)

> *Nhóm tra cứu schematic `XNUCLEO-F103RB` + `GROVE` ở Bước 2 để điền chính xác chân STM32 vào bảng dưới đây.*

| Chân Arduino / Bo | Chân STM32 | Thiết bị kết nối | Chế độ GPIO / Ngoại vi | User Label trong `.ioc` |
| :---: | :---: | :--- | :--- | :--- |
| `D3` | `[Pxx]` | Đèn giao thông 1 — Tín hiệu A | `GPIO_Output` | `[TRAFFIC1_A]` |
| `D4` | `[Pxx]` | Đèn giao thông 1 — Tín hiệu B | `GPIO_Output` | `[TRAFFIC1_B]` |
| `D5` | `[Pxx]` | Đèn giao thông 2 — Tín hiệu A | `GPIO_Output` | `[TRAFFIC2_A]` |
| `D6` | `[Pxx]` | Đèn giao thông 2 — Tín hiệu B | `GPIO_Output` | `[TRAFFIC2_B]` |
| `D7` | `[Pxx]` | Nút nhấn 1 *(chọn chế độ / ...)* | `GPIO_Input` | `[BTN_1]` |
| `D8` | `[Pxx]` | Nút nhấn 2 *(tăng / chuyển pha / ...)* | `GPIO_Input` | `[BTN_2]` |
| `D9` | `[Pxx]` | Nút nhấn 3 *(giảm / ...)* | `GPIO_Input` | `[BTN_3]` |
| `D10` | `[Pxx]` | Nút nhấn 4 *(xác nhận / ...)* | `GPIO_Input` | `[BTN_4]` |
| `I2C (SCL/SDA)` | `[PB8/PB9 hoặc PB6/PB7]` | `DHT20` & `LCD I2C` | `I2C1` | `I2C1_SCL / I2C1_SDA` |
| `LD2 / LED2` | `PA5` / `PC9` | LED kiểm thử trên bo | `GPIO_Output` | `LED_PA5` / `LED_PC9` |
| `USER BTN` | `PC13` | Nút `USER` trên bo | `GPIO_Input` | `BTN_USER` |

---

## 3. Mẫu bảng tổ hợp 2 tín hiệu đèn giao thông (Kiểm chứng Bước 3.2)

Mỗi module đèn nhận 2 bit tín hiệu `(Tín hiệu A, Tín hiệu B)`. Điền kết quả thực tế quan sát được:

| Tổ hợp `(A, B)` | Trạng thái Module đèn 1 (`D3, D4`) | Trạng thái Module đèn 2 (`D5, D6`) |
| :---: | :--- | :--- |
| `(0, 0)` | `[Tắt / Đỏ / Xanh / Vàng]` | `[Tắt / Đỏ / Xanh / Vàng]` |
| `(0, 1)` | `[Tắt / Đỏ / Xanh / Vàng]` | `[Tắt / Đỏ / Xanh / Vàng]` |
| `(1, 0)` | `[Tắt / Đỏ / Xanh / Vàng]` | `[Tắt / Đỏ / Xanh / Vàng]` |
| `(1, 1)` | `[Tắt / Đỏ / Xanh / Vàng]` | `[Tắt / Đỏ / Xanh / Vàng]` |

---

## 4. Mẫu bảng mức logic nút nhấn & Địa chỉ I2C (Kiểm chứng Bước 3.3 & 3.4)

### Mức logic nút nhấn
| Nút nhấn | Chân Arduino / STM32 | Trạng thái nhả (`Idle`) | Trạng thái nhấn (`Pressed`) | Ghi chú kéo lên/xuống |
| :--- | :---: | :---: | :---: | :--- |
| Nút 1 (`D7`) | `[Pxx]` | `[0 / 1]` | `[0 / 1]` | `[...]` |
| Nút 2 (`D8`) | `[Pxx]` | `[0 / 1]` | `[0 / 1]` | `[...]` |
| Nút 3 (`D9`) | `[Pxx]` | `[0 / 1]` | `[0 / 1]` | `[...]` |
| Nút 4 (`D10`) | `[Pxx]` | `[0 / 1]` | `[0 / 1]` | `[...]` |
| Nút `USER` | `PC13` | `[1]` | `[0]` | *(Active-low trên Nucleo)* |

### Địa chỉ I2C 7-bit phát hiện khi quét bus `I2C1`
- **Cảm biến `DHT20`:** Địa chỉ 7-bit = `[0x38]` → Giá trị truyền hàm HAL (`addr << 1`) = `[0x70]`
- **Màn hình `LCD I2C`:** Địa chỉ 7-bit = `[0x27 hoặc 0x3F]` → Giá trị truyền hàm HAL (`addr << 1`) = `[0x4E hoặc 0x7E]`

---

## 5. Công thức tính chu kỳ ngắt Timer tick `10 ms`

Để tạo nhịp chuẩn `10 ms` (`100 Hz`) cho hàm `SCH_Update()` và các module phụ trợ (`button`, `software_timer`), chu kỳ ngắt Timer được tính theo công thức:

$$T_{\text{tick}} = \frac{(\text{PSC} + 1) \times (\text{ARR} + 1)}{f_{\text{TIM}}}$$

- **Ví dụ minh họa (khi $f_{\text{TIM}} = 8\text{ MHz}$):**
  - Chọn `PSC = 7999`, `ARR = 9`:
  - $T_{\text{tick}} = \frac{(7999 + 1) \times (9 + 1)}{8\,000\,000} = \frac{8000 \times 10}{8\,000\,000} = 0{,}01\text{ s} = 10\text{ ms}$.
- **Lưu ý quan trọng:** Nhóm phải mở tab **Clock Configuration** trong `.ioc` để kiểm tra giá trị xung nhịp $f_{\text{TIM}}$ thực tế cấp cho Timer được chọn (ví dụ `TIM2` trên bus `APB1`) trước khi chốt `PSC` và `ARR` (ví dụ nếu $f_{\text{TIM}} = 64\text{ MHz}$ hoặc $72\text{ MHz}$ thì phải tính lại `PSC` tương ứng).
