# Tài liệu đề tài & Tiêu chuẩn đánh giá (`docs/`)

Thư mục này lưu trữ các văn bản hướng dẫn chính thức của môn học **Vi Xử Lý – Vi Điều Khiển (CO3009)** và tài liệu kỹ thuật phần cứng phục vụ quá trình thiết kế, lập trình và viết báo cáo.

---

## 1. Các tài liệu chính thức hiện có

1. **`ThongBao_BTL_CO3009.docx`**
   - Thông báo hành chính về Bài tập lớn môn CO3009.
   - Quy định chi tiết yêu cầu đề tài (Mục A2), mốc thời hạn, sản phẩm nộp (Mục A4), tiêu chí đánh giá (Mục A5), lộ trình thực hiện từng bước (Bước 1 – Bước 7) và tổng hợp các lỗi thường gặp (Mục B8).
2. **`Template_Report_BTL_CO3009.docx`**
   - Mẫu báo cáo chính thức của môn học (gồm 5 chương chuẩn, trang bìa, hướng dẫn trình bày sơ đồ, bảng tra chân, trích đoạn mã nguồn và tài liệu tham khảo).

> **Lưu ý:** Hai tài liệu đề bài `.docx` có sẵn trong thư mục này chỉ dùng để tra cứu và tham khảo trong nhóm, **không chỉnh sửa, không di chuyển và không cần nộp lại** trong sản phẩm cuối cùng. Các datasheet/schematic phần cứng tải thêm được lưu tập trung tại thư mục con [`datasheets/`](./datasheets/README.md).

---

## 2. Tóm tắt 6 tiêu chí đánh giá dự kiến (Mục A5)

| STT | Tiêu chí đánh giá | Trọng số dự kiến |
| :---: | :--- | :---: |
| 1 | **Scheduler:** Đầy đủ các hàm theo đặc tả, `SCH_Update` đạt độ phức tạp $O(1)$, hỗ trợ one-shot task. | **`[10]%`** |
| 2 | **Thiết kế máy trạng thái:** Sơ đồ FSM rõ ràng, chuyển đổi giữa các chế độ hợp lý và bảo đảm an toàn. | **`[30]%`** |
| 3 | **Chức năng đèn giao thông:** Hoạt động đúng ở cả 3 chế độ: Tự động, Bằng tay và Chỉnh thời gian. | **`[20]%`** |
| 4 | **Module phụ trợ:** Hoàn thiện và vận hành ổn định các module `software_timer`, `button`, `dht20`, `lcd` (và `traffic_light`). | **`[10]%`** |
| 5 | **Tổ chức mã nguồn:** Tách lớp phần cứng / phần mềm rõ ràng, tuân thủ quy ước đặt tên và thể hiện lịch sử commit minh bạch. | **`[10]%`** |
| 6 | **Báo cáo và Demo:** Trình bày báo cáo đầy đủ theo mẫu và trình diễn mạch hoạt động ổn định, trả lời vấn đáp tốt. | **`[20]%`** |

---

## 3. Danh mục sản phẩm nộp bài (Mục A4)

| STT | Sản phẩm nộp | Quy cách / Yêu cầu |
| :---: | :--- | :--- |
| 1 | **Báo cáo PDF** | Đặt tên đúng chuẩn `CO3009_Nhom<XX>_Report.pdf` và nộp lên hệ thống LMS đúng hạn. |
| 2 | **Mã nguồn GitHub** | Lưu trữ trên repository nhóm, cập nhật đầy đủ `README.md`, gộp vào nhánh `main` và gắn tag nộp bài (`v1.0-final`). |
| 3 | **Demo trực tiếp** | Trình diễn hoạt động thực tế trên phần cứng `XNUCLEO-F103RB` + mạch mở rộng `GROVE` theo lịch của giảng viên hướng dẫn. |
