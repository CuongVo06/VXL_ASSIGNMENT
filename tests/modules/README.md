# Kiểm thử các Module phụ trợ — Bước 5 (`tests/modules/`)

Mỗi module phụ trợ phải có một chương trình thử nhỏ chạy trên `Scheduler O(1)` để chứng minh hoạt động độc lập, tin cậy trước khi kết nối với các máy trạng thái ở Bước 6.

---

## 1. Kịch bản kiểm thử từng module

| Module | Kịch bản kiểm thử trên Scheduler | Tiêu chí đạt |
| :--- | :--- | :--- |
| **`software_timer`** | Đăng ký task `timerRun()` mỗi `10 ms`; tạo 2 timer phần mềm (ví dụ `1000 ms` và `1500 ms`) để đảo LED `PA5` và `PC9`. | Cờ timeout bật đúng thời điểm cài đặt, không trễ nhịp khi đặt lại timer (`setTimer`). |
| **`button`** | Đăng ký task đọc nút mỗi `10 ms`; dùng 4 nút (`D7–D10`) để bật/tắt hoặc đếm số lần nhấn ra LED/LCD. | Nhấn 1 lần chỉ kích hoạt đúng 1 sự kiện (chống dội phím tốt); nhấn giữ hoạt động ổn định (nếu dùng); cờ nút được xóa sạch sau khi xử lý. |
| **`traffic_light`** | Cho scheduler chuyển lần lượt từng tuyến `ROAD_1` và `ROAD_2` qua các màu `RED`, `GREEN`, `YELLOW`, `OFF` bằng API `traffic_set()`. | Cả 2 module đèn sáng đúng màu tương ứng với lệnh gọi API, không nhầm chân/ngược bit. |
| **`dht20` & `lcd`** | Đăng ký task đọc cảm biến `DHT20` với chu kỳ hợp lý (ví dụ `2000 ms`/lần) và cập nhật giá trị nhiệt độ (°C), độ ẩm (%RH) lên `LCD I2C`. | Giá trị nhiệt độ, độ ẩm hiển thị hợp lý theo môi trường phòng, thay đổi khi thổi hơi/chạm tay nhẹ; LCD hiển thị sắc nét, không nhiễu ký tự và không gây treo bus `I2C1`. |

---

## 2. Kiểm tra ranh giới tách lớp HAL

- Rà soát toàn bộ mã nguồn để bảo đảm mọi lệnh `HAL_*` (`HAL_GPIO_*`, `HAL_I2C_*`, `HAL_TIM_*`) chỉ nằm trong `main.c` và 5 module phụ trợ (`software_timer`, `button`, `traffic_light`, `dht20`, `lcd`).

---

## 3. Checklist hoàn thành Bước 5

- [ ] `software_timer`: Cập nhật mỗi `10 ms`, kiểm chứng độ chính xác cờ timeout.
- [ ] `button`: Chống dội phím ổn định, không nhận trùng khi nhấn 1 lần, xóa cờ đúng cách.
- [ ] `traffic_light`: Điều khiển chính xác từng tuyến đèn (`ROAD_1`, `ROAD_2`) qua API sạch.
- [ ] `dht20`: Đọc đúng nhiệt độ và độ ẩm theo chu kỳ hợp lý (`1–2 s`), không đọc liên tục gây nghẽn I2C.
- [ ] `lcd`: Khởi tạo ổn định (đã dịch trái địa chỉ 7-bit), hiển thị chuỗi và số rõ ràng, không treo bus I2C.
- [ ] Toàn bộ chương trình thử nghiệm đều chạy trên `Scheduler O(1)`, không có `HAL_Delay()`.
