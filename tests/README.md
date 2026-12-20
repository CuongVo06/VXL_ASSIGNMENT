# Kế hoạch & Kịch bản kiểm thử (`tests/`)

Thư mục này quản lý toàn bộ kịch bản kiểm thử, checklist nghiệm thu từng giai đoạn và nhật ký xử lý lỗi theo chiến lược **kiểm thử từ dưới lên (Bottom-Up Testing)** nhằm bảo đảm mỗi tầng hoạt động ổn định trước khi tích hợp tầng cao hơn.

---

## 1. Chiến lược kiểm thử 4 tầng (Theo lộ trình B0)

1. [`hardware/`](./hardware/README.md) *(Bước 3)*: Kiểm chứng phần cứng độc lập (LED, bảng tổ hợp đèn giao thông, mức logic nút nhấn, quét địa chỉ I2C).
2. [`scheduler/`](./scheduler/README.md) *(Bước 4)*: Kiểm chứng bộ lập lịch $O(1)$, độ chính xác tick `10 ms`, one-shot task và `SCH_Delete_Task`.
3. [`modules/`](./modules/README.md) *(Bước 5)*: Kiểm chứng từng module phụ trợ (`software_timer`, `button`, `traffic_light`, `dht20`, `lcd`) chạy trên scheduler.
4. [`system/`](./system/README.md) *(Bước 6 – 7)*: Kiểm chứng tích hợp 3 chế độ FSM, các tình huống biên nguy hiểm và độ ổn định dài hạn.

---

## 2. Bảng tổng hợp lỗi thường gặp & Cách xử lý nhanh (Mục B8)

| STT | Hiện tượng lỗi | Nguyên nhân phổ biến | Cách kiểm tra & khắc phục nhanh |
| :---: | :--- | :--- | :--- |
| 1 | **Nạp được 1 lần rồi báo lỗi không nạp được nữa** | Chưa chọn `Board Selector: NUCLEO-F103RB` hoặc quên bật `SYS -> Debug: Serial Wire` trong `.ioc`. | Tạo/chỉnh lại `.ioc` bật `Serial Wire`, build lại và thực hiện quy trình khôi phục nạp ST-Link (xem `firmware/README.md`). |
| 2 | **Task không chạy hoặc chạy sai chu kỳ** | Quên bật ngắt Timer trong NVIC, quên gọi `HAL_TIM_Base_Start_IT()`, tính sai `PSC`/`ARR` theo `f_TIM`, hoặc quên gọi `SCH_Update()`/`SCH_Dispatch_Tasks()`. | Kiểm tra lại tab `Clock Configuration` (`f_TIM`), kiểm tra `NVIC`, đặt breakpoint hoặc chớp LED trong callback Timer để đo tick `10 ms`. |
| 3 | **Hệ thống bị treo sau một thời gian chạy** | Vẫn còn `HAL_Delay()` bên trong task/callback ngắt, tràn mảng `SCH_tasks_G`, hoặc treo bus I2C khi đọc `DHT20` quá dồn dập. | Xóa bỏ toàn bộ `HAL_Delay()`, kiểm tra điều kiện xóa one-shot task, giảm tần suất đọc `DHT20` (1–2 s/lần) và đặt timeout I2C hợp lý. |
| 4 | **Nhấn nút 1 lần nhưng hệ thống nhận nhiều lần** | Chưa có thuật toán chống dội phím (debounce) hoặc quên xóa cờ sự kiện nút sau khi xử lý. | Đọc nút mỗi `10 ms` qua thanh ghi dịch/đếm ổn định 2–3 mẫu liên tiếp; bảo đảm đọc-xóa cờ đúng chu kỳ. |
| 5 | **LCD không hiển thị hoặc chỉ hiện ô vuông** | Sai địa chỉ I2C 7-bit, quên dịch trái 1 bit (`addr << 1`) khi gọi hàm HAL, hoặc chưa chỉnh biến trở tương phản sau lưng LCD. | Chạy lại bài quét I2C ở Bước 3.4 xác nhận địa chỉ (`0x27`/`0x3F`), kiểm tra phép `addr << 1` và vặn nhẹ biến trở xanh trên module PCF8574. |
| 6 | **Đèn giao thông sáng sai màu** | Nhầm bảng ánh xạ tổ hợp 2 tín hiệu `(A, B)` hoặc cắm ngược/nhầm dây `D3–D4` với `D5–D6`. | Chạy lại bài test 4 tổ hợp `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)` ở Bước 3.2 và cập nhật lại ánh xạ trong `traffic_light.c`. |
