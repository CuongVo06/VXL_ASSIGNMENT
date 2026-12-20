# Kịch bản Demo trực tiếp & Chuẩn bị Vấn đáp (`demo/`)

Thư mục này lưu giữ kịch bản trình diễn thực tế trên mạch `XNUCLEO-F103RB`, danh sách câu hỏi vấn đáp trọng tâm (theo Mục A4, A5) và liên kết video demo dự phòng (theo Mục 5.3 báo cáo).

---

## 1. Checklist chuẩn bị trước buổi Demo

- [ ] Kiểm tra dây cắm `GROVE` chắc chắn đúng khe: Đèn 1 (`D3–D4`), Đèn 2 (`D5–D6`), Nút nhấn 1 (`D7–D8`), Nút nhấn 2 (`D9–D10`).
- [ ] Kiểm tra cảm biến `DHT20` và màn hình `LCD I2C` cắm đúng khe **`I2C` màu đỏ**; chỉnh sẵn độ tương phản LCD dễ nhìn.
- [ ] Kiểm tra cáp USB ST-Link và nguồn cấp ổn định (mang theo cáp dự phòng nếu cần).
- [ ] Đảm bảo mạch đã được nạp sẵn bản firmware chuẩn nhất lấy trực tiếp từ tag **`v1.0-final`** trên nhánh `main`.
- [ ] Chuẩn bị sẵn laptop cài `STM32CubeIDE` và mã nguồn mở sẵn để đối chiếu khi giảng viên kiểm tra hoặc yêu cầu nạp lại.

---

## 2. Kịch bản trình diễn trực tiếp từng bước (5 bước)

1. **Bước 1 — Khởi động / Reset mạch & Giám sát môi trường:**
   - Nhấn nút Reset trên mạch `XNUCLEO-F103RB`.
   - Chứng minh hệ thống tự động vào chế độ **`AUTOMATIC`**, 2 tuyến đèn Đỏ – Xanh – Vàng chạy luân phiên đúng chu kỳ mặc định; màn hình LCD hiển thị đồng hồ đếm ngược và **nhiệt độ, độ ẩm đọc từ cảm biến `DHT20`** (có thể thử chạm nhẹ/thổi vào cảm biến để thấy số liệu cập nhật).
2. **Bước 2 — Chế độ Bằng tay (`MANUAL`):**
   - Nhấn nút chuyển từ `AUTOMATIC` sang `MANUAL`.
   - Thực hiện chuyển trạng thái đèn bằng nút nhấn theo ý muốn, chứng minh đèn giữ nguyên trạng thái ổn định không tự nhảy pha.
3. **Bước 3 — Chế độ Chỉnh thời gian (`TUNING`):**
   - Chuyển sang chế độ `TUNING`; lần lượt thao tác chọn đèn Đỏ / Xanh / Vàng, tăng/giảm giá trị trên LCD.
   - Thử nhập **giá trị hợp lệ** (thỏa $T_{\text{RED}} = T_{\text{GREEN}} + T_{\text{YELLOW}}$) và thử trường hợp **giá trị không hợp lệ** để chứng minh cơ chế kiểm tra/từ chối hoặc điều chỉnh an toàn của hệ thống.
4. **Bước 4 — Quay về Tự động (`AUTOMATIC`):**
   - Xác nhận lưu và chuyển về chế độ `AUTOMATIC`.
   - Chứng minh chu kỳ đèn mới được áp dụng ngay lập tức và đếm ngược chính xác trên cả 2 tuyến.
5. **Bước 5 — Chứng minh chuyển chế độ an toàn ngay cả khi đang đèn Vàng:**
   - Canh đúng thời điểm một tuyến đang sáng **đèn Vàng**, thực hiện nhấn nút chuyển chế độ đột ngột (sang `MANUAL` / `TUNING` rồi quay lại `AUTOMATIC`).
   - Chứng minh hệ thống chuyển sang trạng thái an toàn theo thiết kế và **không bao giờ để 2 tuyến cùng sáng đèn Xanh**.

---

## 3. Các câu hỏi vấn đáp trọng tâm cần chuẩn bị

1. **Scheduler $O(1)$:**
   - Tại sao `SCH_Update()` đạt độ phức tạp $O(1)$? Ý nghĩa của **Delay tương đối** trong danh sách tác vụ là gì?
   - Nhóm chọn cài đặt bằng Array hay Linked List? Ưu và nhược điểm của lựa chọn đó trên STM32?
   - Cơ chế hoạt động của **one-shot task** (`Period == 0`) và xử lý cộng bù `Delay` khi gọi `SCH_Delete_Task()` diễn ra như thế nào?
2. **Tách lớp phần cứng / phần mềm (HAL vs FSM):**
   - Kiến trúc 4 lớp của nhóm được tổ chức ra sao? Tại sao không gọi trực tiếp `HAL_GPIO_*` trong `fsm_*.c`?
   - Tại sao không dùng `HAL_Delay()` và cách nhóm chống dội phím (`button.c`) bằng nhịp `10 ms`?
3. **An toàn chuyển chế độ & Ràng buộc thời gian:**
   - Điều gì xảy ra với `software_timer`, biến đếm và màn hình LCD khi chuyển đột ngột từ `AUTOMATIC` sang `MANUAL` lúc đèn đang Vàng?
   - Ràng buộc giữa $T_{\text{RED}}$, $T_{\text{GREEN}}$, $T_{\text{YELLOW}}$ là gì và hệ thống xử lý thế nào khi người dùng nhập sai?

---

## 4. Video Demo dự phòng

- **Link video demo thực tế (Google Drive / YouTube Unlisted):** `[https://... (cập nhật ở Bước 7)]`
- **Mô tả ngắn nội dung video:** Quay rõ mạch `XNUCLEO-F103RB`, đèn giao thông 2 tuyến, thao tác nút nhấn và màn hình LCD qua đầy đủ 5 bước kịch bản trên.
