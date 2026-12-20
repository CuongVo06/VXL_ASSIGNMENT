# Tài liệu kỹ thuật & Datasheet phần cứng (`docs/datasheets/`)

Thư mục này dùng để lưu trữ các tài liệu datasheet, reference manual và sơ đồ nguyên lý (schematic) phục vụ cho **Bước 2** (tìm hiểu phần cứng, ánh xạ chân) và **Bước 5** (hiện thực các module điều khiển thiết bị ngoại vi).

---

## 1. Danh sách tài liệu cần thu thập và tra cứu

| STT | Thiết bị / Thành phần | Nội dung cần tra cứu trọng tâm |
| :---: | :--- | :--- |
| 1 | **Vi điều khiển `STM32F103RB`** *(Datasheet & Reference Manual RM0008)* | Sơ đồ chân (Pinout), ánh xạ ngoại vi (GPIO, TIM, I2C1), cấu trúc thanh ghi Timer và sơ đồ cây xung nhịp (Clock Tree). |
| 2 | **Mạch `XNUCLEO-F103RB` & Mạch mở rộng `GROVE`** *(Schematic / User Manual)* | Bảng ánh xạ từ các chân chuẩn Arduino (`D3`–`D10`, khe `I2C`) sang chân GPIO tương ứng trên `STM32F103RB`, vị trí LED có sẵn (`PA5`, `PC9`) và nút `USER` (`PC13`). |
| 3 | **Cảm biến nhiệt độ – độ ẩm `DHT20`** *(Datasheet)* | Địa chỉ I2C mặc định (`0x38` ở dạng 7-bit), trình tự khởi tạo/kiểm tra thanh ghi trạng thái (`0x71`), lệnh kích đo (`0xAC, 0x33, 0x00`), thời gian chờ đo (~80 ms), khung dữ liệu 7 byte (gồm CRC) và công thức quy đổi độ ẩm (%RH), nhiệt độ (°C). |
| 4 | **Màn hình `LCD I2C`** *(Datasheet LCD1602/2004 & IC `PCF8574`)* | Địa chỉ I2C 7-bit của module (thường `0x27` hoặc `0x3F`, cần quét kiểm chứng), ánh xạ 8 bit của `PCF8574` tới chân `RS, RW, EN, Backlight, D4–D7`, chuỗi khởi tạo chế độ 4-bit. **Lưu ý:** Khi gọi hàm `HAL_I2C_Master_Transmit()`, phải **dịch trái 1 bit** địa chỉ 7-bit (`addr << 1`). |
| 5 | **Module đèn giao thông 2 tín hiệu & Module nút nhấn `GROVE`** | Nguyên lý mạch điện, mức logic kích sáng đèn tương ứng 2 dây tín hiệu điều khiển, cấu trúc điện trở kéo lên/kéo xuống của module nút nhấn để xác định mức logic khi nhấn. |

---

## 2. Quy ước đặt tên file lưu trữ

Đặt tên file ngắn gọn, không dấu, dùng gạch dưới để dễ tra cứu và trích dẫn trong mục *Tài liệu tham khảo* của báo cáo:

- `STM32F103RB_Datasheet.pdf`
- `STM32F103_Reference_Manual_RM0008.pdf`
- `XNUCLEO_F103RB_Schematic.pdf`
- `Grove_Base_Shield_Schematic.pdf`
- `DHT20_Datasheet.pdf`
- `LCD_PCF8574_Datasheet.pdf`
- `Grove_Traffic_Light_Button_Docs.pdf`
