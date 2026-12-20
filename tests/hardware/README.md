# Kiểm thử phần cứng sơ khởi — Bước 3 (`tests/hardware/`)

Ở giai đoạn này, nhóm viết mã kiểm thử tạm thời trực tiếp trong vòng lặp `while (1)` của `main.c` để xác minh phần cứng và thông số thực tế trước khi đưa vào `Scheduler`.

---

## 1. Các bài kiểm thử bắt buộc (Bước 3.1 – 3.4)

### Bài 3.1: Kiểm thử LED & Quy trình nạp lặp lại
- **Thao tác:** Cho LED `PA5` nhấp nháy với chu kỳ `500 ms` (sáng `250 ms` / tắt `250 ms` hoặc đảo trạng thái mỗi `500 ms`).
- **Kỳ vọng:** LED `PA5` nháy đều đặn; thực hiện sửa chu kỳ và nạp lại chương trình **ít nhất 2–3 lần liên tiếp** thành công để khẳng định `SYS -> Debug: Serial Wire` đã cấu hình đúng.

### Bài 3.2: Xác định bảng tổ hợp 2 tín hiệu đèn giao thông
- **Thao tác:** Lần lượt xuất 4 tổ hợp mức logic `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)` ra cặp chân của Module đèn 1 (`D3–D4`) và Module đèn 2 (`D5–D6`), mỗi tổ hợp giữ `2 giây`.
- **Kỳ vọng:** Quan sát thực tế và điền đầy đủ bảng ánh xạ màu (Tắt / Đỏ / Xanh / Vàng) vào `design/hardware/README.md`.

### Bài 3.3: Xác định mức logic nút nhấn
- **Thao tác:** Lần lượt đọc từng chân nút nhấn (`D7`, `D8`, `D9`, `D10` và nút `USER` `PC13`), xuất trạng thái đọc được ra LED `PA5`.
- **Kỳ vọng:** Xác định chính xác nút nhấn ở trạng thái bình thường (nhả) trả về mức `0` hay `1`, và khi nhấn giữ trả về mức `0` hay `1`.

### Bài 3.4: Quét địa chỉ bus I2C (`I2C1`)
- **Thao tác:** Dùng hàm `HAL_I2C_IsDeviceReady(&hi2c1, addr << 1, ...)` quét toàn bộ dải địa chỉ 7-bit từ `1` đến `127` khi đã cắm cả `DHT20` và `LCD` vào khe `I2C` màu đỏ.
- **Kỳ vọng:** Phát hiện đủ **2 thiết bị** trên bus (`DHT20` và `LCD`), ghi nhận chính xác địa chỉ 7-bit của từng thiết bị vào `design/hardware/README.md`.

---

## 2. Checklist hoàn thành Bước 3

- [ ] LED `PA5` nháy đúng chu kỳ và nạp lại mạch nhiều lần không gặp lỗi kết nối ST-Link.
- [ ] Đã xác định chính xác 4 tổ hợp màu đèn cho cả Module đèn 1 (`D3–D4`) và Module đèn 2 (`D5–D6`).
- [ ] Đã xác định chính xác mức logic khi nhấn của cả 4 nút (`D7–D10`) và nút `USER` (`PC13`).
- [ ] Quét I2C tìm thấy đủ 2 địa chỉ 7-bit của `DHT20` và `LCD I2C`.
- [ ] Đã cập nhật toàn bộ kết quả đo đạc vào `design/hardware/README.md`.
