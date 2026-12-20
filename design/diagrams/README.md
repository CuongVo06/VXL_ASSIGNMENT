# Thiết kế sơ đồ khối & Máy trạng thái (`design/diagrams/`)

Thư mục này lưu giữ file nguồn của toàn bộ các sơ đồ kiến trúc và máy trạng thái (có thể vẽ bằng `draw.io`, `Graphviz`, `PlantUML`, `Mermaid`, v.v.) trước khi xuất thành ảnh chất lượng cao sang `report/figures/`.

---

## 1. Danh sách 5 sơ đồ bắt buộc

| STT | Tên sơ đồ | Mã hình trong Báo cáo | Nội dung cần thể hiện |
| :---: | :--- | :---: | :--- |
| 1 | **Sơ đồ khối kiến trúc phân lớp hệ thống** | `Hình 1.2` | 4 lớp rõ ràng từ dưới lên: Hardware (`GPIO`, `I2C`, `Timer`) → Drivers / Modules (`software_timer`, `button`, `traffic_light`, `dht20`, `lcd`) → `Scheduler O(1)` → Application / FSM (`fsm_automatic`, `fsm_manual`, `fsm_tuning`). |
| 2 | **Máy trạng thái chuyển đổi giữa 3 chế độ lớn** | `Hình 2.1` | Trạng thái khởi tạo, 3 chế độ lớn `AUTOMATIC`, `MANUAL`, `TUNING`, điều kiện nút nhấn/sự kiện chuyển qua lại giữa các chế độ. |
| 3 | **Máy trạng thái chế độ tự động (`fsm_automatic`)** | `Hình 3.1` | 4 trạng thái đèn luân phiên cho 2 tuyến: `(RED1, GREEN2)`, `(RED1, YELLOW2)`, `(GREEN1, RED2)`, `(YELLOW1, RED2)` cùng điều kiện hết thời gian đếm ngược. |
| 4 | **Máy trạng thái chế độ bằng tay (`fsm_manual`)** | `Hình 3.2` | Các trạng thái đèn cho phép người dùng chủ động chuyển pha bằng nút nhấn, giữ trạng thái vô hạn tới khi có lệnh mới hoặc thoát chế độ. |
| 5 | **Máy trạng thái chế độ chỉnh thời gian (`fsm_tuning`)** | `Hình 3.3` | Luồng chọn thông số chỉnh (`RED`, `GREEN`, `YELLOW`), tăng/giảm giá trị, hiển thị LCD, xác nhận lưu hoặc hủy bỏ, kiểm tra tính hợp lệ trước khi áp dụng. |

---

## 2. Trọng tâm đánh giá (30% điểm — Mục 2.3 Báo cáo): Phân tích chuyển chế độ

Với **mỗi cung chuyển đổi giữa các chế độ lớn** (ví dụ: `AUTOMATIC -> MANUAL`, `MANUAL -> TUNING`, `TUNING -> AUTOMATIC`, `AUTOMATIC -> TUNING`, v.v.), tài liệu thiết kế phải phân tích tường minh **5 khía cạnh sau**:

1. **Trạng thái đèn của 2 tuyến ngay sau khi chuyển:** Tuyến nào Đỏ, tuyến nào Xanh/Vàng hoặc giữ pha an toàn như thế nào?
2. **Quản lý `software_timer` và task trong `Scheduler`:** Xóa/dừng những task hoặc timer nào của chế độ cũ, thêm hoặc khởi tạo lại task/timer nào cho chế độ mới?
3. **Xử lý các biến đếm thời gian:** Đặt lại bộ đếm giây hiện tại của 2 tuyến như thế nào để không bị thừa/âm hoặc lệch chu kỳ?
4. **Cập nhật nội dung hiển thị trên `LCD`:** Giao diện LCD chuyển từ màn hình chế độ cũ sang màn hình chế độ mới (tên mode, bộ đếm, giá trị đang chỉnh, nhiệt độ/độ ẩm `DHT20`) như thế nào?
5. **Bảo đảm an toàn giao thông:** Chứng minh **không bao giờ** xảy ra tình huống 2 tuyến đường cùng sáng đèn Xanh (kể cả khi người dùng nhấn nút chuyển chế độ ngay lúc một tuyến đang ở pha Vàng).

---

## 3. Ràng buộc hợp lệ thời gian đèn (Đỏ – Xanh – Vàng)

Để chu kỳ đèn 2 tuyến đường luôn khớp nhau và không gây xung đột:
- **Quy tắc bắt buộc:** Tổng thời gian đèn Xanh và đèn Vàng của một tuyến phải khớp với thời gian đèn Đỏ của tuyến đối diện (với hệ thống đối xứng cùng bộ tham số `T_RED`, `T_GREEN`, `T_YELLOW`, phải thỏa mãn:
  $$T_{\text{RED}} = T_{\text{GREEN}} + T_{\text{YELLOW}}$$
  đồng thời mỗi giá trị nằm trong khoảng giới hạn cho phép, ví dụ `1 s .. 99 s` và $T_{\text{YELLOW}} \ge 1\text{ s}$, $T_{\text{GREEN}} \ge 1\text{ s}$).
- **Xử lý khi người dùng nhập giá trị không hợp lệ trong `TUNING`:**
  - Thiết kế rõ cơ chế xử lý: **từ chối lưu + cảnh báo trên LCD + tự động điều chỉnh/khôi phục về giá trị hợp lệ trước đó** (và mô tả rõ quy ước này trong Báo cáo & Kịch bản kiểm thử biên).
