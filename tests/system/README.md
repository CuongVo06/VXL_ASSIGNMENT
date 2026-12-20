# Kiểm thử Tích hợp Hệ thống & Tình huống biên — Bước 6 & 7 (`tests/system/`)

Thư mục này lưu giữ kịch bản kiểm thử toàn hệ thống sau khi hoàn thiện 3 máy trạng thái (`fsm_automatic`, `fsm_manual`, `fsm_tuning`), tập trung vào tính đúng đắn chức năng, các tình huống biên nguy hiểm và độ ổn định lâu dài.

---

## 1. Kiểm thử chức năng 3 chế độ

1. **Chế độ `AUTOMATIC`:**
   - Hai tuyến đèn hoạt động luân phiên theo đúng thời gian Đỏ – Xanh – Vàng cài đặt.
   - Đếm ngược thời gian hiển thị đồng bộ trên LCD cùng thông số nhiệt độ, độ ẩm từ `DHT20`.
2. **Chế độ `MANUAL`:**
   - Chuyển sang `MANUAL` thành công; người dùng nhấn nút để chuyển pha đèn theo ý muốn; đèn giữ nguyên trạng thái cho tới khi có thao tác nút nhấn mới hoặc chuyển chế độ.
3. **Chế độ `TUNING`:**
   - Lần lượt chọn chỉnh thời gian cho đèn Đỏ, Xanh, Vàng; tăng/giảm giá trị hiển thị tức thời trên LCD; xác nhận lưu và kiểm tra chu kỳ mới được áp dụng khi quay về `AUTOMATIC`.

---

## 2. Kiểm thử các tình huống biên & An toàn (Bắt buộc)

| STT | Tình huống biên cần thử | Hành vi kỳ vọng bắt buộc |
| :---: | :--- | :--- |
| 1 | **Nhấn nút liên tục / nhấn nhanh nhiều lần** | Không bị loạn trạng thái, không treo scheduler, không bỏ sót hoặc nhảy cóc chế độ ngoài thiết kế. |
| 2 | **Chuyển chế độ đúng lúc đèn đang Vàng** *(ví dụ `AUTO -> MANUAL`, `AUTO -> TUNING`, `MANUAL -> AUTO`)* | Trạng thái đèn chuyển sang pha an toàn theo đúng thiết kế Mục 2.3; biến đếm thời gian và `software_timer` được reset sạch sẽ. |
| 3 | **Nhập giá trị thời gian không hợp lệ trong `TUNING`** *(ví dụ $T_{\text{RED}} \ne T_{\text{GREEN}} + T_{\text{YELLOW}}$ hoặc vượt ngưỡng)* | Hệ thống từ chối áp dụng bộ số sai, hiển thị thông báo/khôi phục theo quy ước thiết kế, không gây lỗi âm thời gian khi quay lại `AUTOMATIC`. |
| 4 | **Kiểm tra điều kiện an toàn tuyệt đối** | Trong mọi thao tác chuyển đổi và suốt chu kỳ chạy, **KHÔNG BAO GIỜ** xảy ra tình huống cả 2 tuyến cùng sáng đèn Xanh. |

---

## 3. Kiểm thử độ ổn định dài hạn & Kiểm tra kiến trúc

- **Chạy liên tục thời gian dài (Bước 7):** Cho mạch chạy liên tục và ghi nhận thời lượng kiểm thử thực tế (`[XX phút / giờ]`), quan sát chu kỳ đèn, nhiệt độ/độ ẩm `DHT20` và phản hồi nút nhấn để bảo đảm không treo máy hoặc rò rỉ task trong scheduler.
- **Kiểm tra tách lớp mã nguồn:** Rà soát các file `fsm_automatic.c`, `fsm_manual.c`, `fsm_tuning.c` bảo đảm **0 lời gọi `HAL_*`**.

---

## 4. Checklist hoàn thành Bước 6 & Bước 7

- [ ] Hệ thống chạy chính xác cả 3 chế độ `AUTOMATIC`, `MANUAL`, `TUNING`.
- [ ] Chuyển đổi qua lại giữa các chế độ hoạt động đúng thiết kế Mục 2.3.
- [ ] Vượt qua toàn bộ tình huống biên: nhấn liên tục, chuyển chế độ lúc đèn Vàng, nhập thời gian sai.
- [ ] Khẳng định không bao giờ 2 tuyến cùng sáng đèn Xanh.
- [ ] Không có lệnh `HAL_*` nào trong các file `fsm_*.c`.
- [ ] Đã chạy kiểm thử ổn định liên tục trong `[XX phút]` không treo, không lỗi I2C/LCD.
