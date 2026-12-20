# Bài tập lớn môn Vi Xử Lý – Vi Điều Khiển (CO3009)
## Hệ thống đèn giao thông 2 tuyến đường trên mạch `XNUCLEO-F103RB` (vi điều khiển `STM32F103RB`)

---

## 1. Thông tin chung & Thành viên nhóm

| Mục thông tin | Chi tiết |
| :--- | :--- |
| **Môn học** | Vi Xử Lý – Vi Điều Khiển (CO3009) |
| **Lớp** | `[L0x]` |
| **Nhóm** | `[XX]` |
| **Giảng viên hướng dẫn (GVHD)** | TS. Lê Trọng Nhân |
| **Phần cứng mục tiêu** | `XNUCLEO-F103RB` (vi điều khiển `STM32F103RB`) + mạch mở rộng `GROVE` |
| **Kho lưu trữ GitHub** | `[https://github.com/<username>/<repo>]` |
| **Nhánh / Tag nộp bài** | `main` / `v1.0-final` |
| **Commit hash cuối (7 ký tự đầu)** | `[xxxxxxx]` |

### Bảng phân công thành viên nhóm

| STT | Họ và tên | MSSV | GitHub username | Nhiệm vụ phụ trách | Đóng góp (%) |
| :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | **Võ Chí Cương** | `[MSSV]` | `@[github-username]` | Nhóm trưởng; `.ioc`/`main.c`/`global`, Scheduler $O(1)$, `software_timer`, `button`, `fsm_automatic`, `fsm_manual`, tag `v1.0-final` *(nhánh `cuong`)* | **50%** |
| 2 | **Trần Duy Tiến** | `[MSSV]` | `@[github-username]` | `traffic_light`, `dht20`, `lcd`, `fsm_tuning`, datasheets, kiểm thử hệ thống, biên tập PDF & video demo *(nhánh `tien`)* | **50%** |

---

## 2. Tổng quan yêu cầu đề tài (Mục A2)

Hệ thống điều khiển đèn giao thông tại ngã tư 2 tuyến đường, kết hợp giám sát môi trường và quản lý tác vụ theo thời gian thực với 5 yêu cầu cốt lõi:

1. **Chế độ tự động (`AUTOMATIC`):** Hai tuyến đèn **Đỏ – Xanh – Vàng** hoạt động luân phiên theo thời gian đã cài đặt, bảo đảm an toàn giao thông (không bao giờ để 2 tuyến cùng sáng đèn Xanh).
2. **Chế độ bằng tay (`MANUAL`):** Người dùng chủ động chuyển đổi trạng thái đèn giữa các pha bằng nút nhấn.
3. **Chế độ chỉnh thời gian (`TUNING`):** Cho phép thay đổi thời gian đèn **Đỏ – Xanh – Vàng** bằng nút nhấn, kiểm tra tính hợp lệ của bộ tham số và hiển thị trực quan trên màn hình **LCD**.
4. **Hiển thị môi trường:** Đọc dữ liệu từ cảm biến **DHT20** qua giao tiếp `I2C` và hiển thị nhiệt độ, độ ẩm lên màn hình **LCD**.
5. **Scheduler $O(1)$ (Bắt buộc):** Toàn bộ hệ thống vận hành trên bộ lập lịch tác vụ (cooperative scheduler) hỗ trợ đầy đủ các hàm `SCH_Add_Task`, `SCH_Delete_Task`, `SCH_Update` (độ phức tạp thời gian **$O(1)$**), `SCH_Dispatch_Tasks` và hỗ trợ **one-shot task** (`Period == 0`).

---

## 3. Cây thư mục dự án

```text
VXL_ASSIGNMENT/
├── .gitignore
├── README.md
├── plans/
│   └── ke_hoach_phan_cong.md
├── docs/
│   ├── README.md
│   ├── ThongBao_BTL_CO3009.docx
│   ├── Template_Report_BTL_CO3009.docx
│   └── datasheets/
│       └── README.md
├── design/
│   ├── README.md
│   ├── hardware/
│   │   └── README.md
│   └── diagrams/
│       └── README.md
├── firmware/
│   ├── README.md
│   └── Core/
│       ├── README.md
│       ├── Inc/
│       │   └── README.md
│       └── Src/
│           └── README.md
├── tests/
│   ├── README.md
│   ├── hardware/
│   │   └── README.md
│   ├── scheduler/
│   │   └── README.md
│   ├── modules/
│   │   └── README.md
│   └── system/
│       └── README.md
├── report/
│   ├── README.md
│   └── figures/
│       └── README.md
└── demo/
    └── README.md
```

### Mô tả vai trò từng thư mục chính

| Thư mục | Vai trò trong dự án |
| :--- | :--- |
| `plans/` | Lưu kế hoạch phân công chi tiết 50%–50%, ma trận sở hữu file tuyệt đối, hợp đồng API và lộ trình triển khai theo 4 giai đoạn kỹ thuật (G1 → G4) (`ke_hoach_phan_cong.md`). |
| `docs/` | Lưu tài liệu thông báo đề tài, mẫu báo cáo chính thức của môn học và các datasheet/schematic phần cứng (`docs/datasheets/`). |
| `design/` | Lưu tài liệu thiết kế trước khi lập trình: bảng tra chân, tổ hợp đèn, công thức timer (`hardware/`) và các sơ đồ kiến trúc, máy trạng thái (`diagrams/`). |
| `firmware/` | Chứa toàn bộ dự án `STM32CubeIDE` (`.ioc`, `Core/Inc/`, `Core/Src/`) được tổ chức theo kiến trúc phân lớp. |
| `tests/` | Lưu kịch bản và checklist kiểm thử từ dưới lên (bottom-up): phần cứng, scheduler $O(1)$, từng module phụ trợ và hệ thống tổng thể. |
| `report/` | Nơi soạn thảo báo cáo chính thức theo mẫu môn học (`CO3009_Nhom<XX>_Report.pdf`) và lưu hình ảnh minh họa (`figures/`). |
| `demo/` | Lưu kịch bản trình diễn trực tiếp trên mạch `XNUCLEO-F103RB`, bộ câu hỏi vấn đáp và link video demo dự phòng. |

---

## 4. Quy ước phát triển & Git Workflow

### Quản lý nhánh (Branching Model)
- `main`: Nhánh gốc tích hợp ổn định, đồng bộ sau mỗi cổng nghiệm thu giai đoạn và chốt tag nộp bài `v1.0-final` ở Bước 7.
- `cuong`: Nhánh làm việc cố định duy nhất của **Võ Chí Cương** cho toàn bộ dự án.
- `tien`: Nhánh làm việc cố định duy nhất của **Trần Duy Tiến** cho toàn bộ dự án.
- **Nguyên tắc 1 file code – 1 chủ sở hữu duy nhất (0% conflict Git):** Mỗi file mã nguồn và tài liệu chỉ thuộc quyền chỉnh sửa của một thành viên cố định *(xem bảng phân quyền chi tiết và cơ chế Zero-Conflict Hook tại `plans/ke_hoach_phan_cong.md`)*. Hai thành viên đồng bộ mã nguồn bằng cách tạo Pull Request kèm review chéo để merge vào `main`, sau đó chạy `git pull origin main` về nhánh cá nhân.

### Quy ước đóng góp & Commit
- **Tài khoản cá nhân:** Mỗi thành viên bắt buộc commit bằng tài khoản GitHub cá nhân của mình; lịch sử commit là căn cứ đánh giá mức độ đóng góp.
- **Đặt tên file:** Chữ thường nối bằng dấu gạch dưới (`snake_case`), ví dụ: `fsm_automatic.c`, `software_timer.h`.
- **Đặt tên hàm:** Theo cấu trúc `<module>_<hành_động>()`, ví dụ: `button_read()`, `traffic_set_state()`, `lcd_print_string()`.
- **Commit message:** Ngắn gọn, rõ phạm vi và nội dung thay đổi, ví dụ:
  - `"scheduler: add one-shot task support"`
  - `"button: implement 10ms debounce logic"`
  - `"fsm: handle safe transition from manual to automatic"`
- **Chốt phiên bản nộp bài:** Khi hoàn tất kiểm thử tổng thể, tiến hành gộp vào nhánh `main` và gắn tag nộp bài `v1.0-final`.

---

## 5. Lộ trình thực hiện theo 4 giai đoạn kỹ thuật

| Giai đoạn | Phạm vi kỹ thuật | Nội dung công việc chính & Cổng nghiệm thu |
| :---: | :--- | :--- |
| **Giai đoạn 1 (G1)** | **Bước 1 – 4: Khởi tạo, Phần cứng & Scheduler $O(1)$** | Thiết lập repo Git (`main`, `cuong`, `tien`), thu thập datasheet/schematic, cấu hình `.ioc` (`NUCLEO-F103RB`, `SYS -> Debug: Serial Wire`), kiểm thử LED/đèn/nút nhấn/I2C, hiện thực Scheduler $O(1)$ (`SCH_Add_Task`, `SCH_Delete_Task`, `SCH_Update` $O(1)$, `SCH_Dispatch_Tasks`, one-shot) và chốt API Contract tại **Cổng G1**. |
| **Giai đoạn 2 (G2)** | **Bước 5: 5 Module phụ trợ song song** | Hiện thực và kiểm thử độc lập 5 driver trên 2 nhánh: `software_timer`, `button` (`cuong`) và `traffic_light`, `lcd`, `dht20` non-blocking (`tien`); kiểm toán `0 HAL_Delay()` & `0 HAL_*` ngoài lớp driver/`main.c` tại **Cổng G2**. |
| **Giai đoạn 3 (G3)** | **Bước 6: Thiết kế & 3 Máy trạng thái (FSM) + Tích hợp** | Chốt thiết kế sơ đồ khối, FSM và bố cục LCD trước khi code; hiện thực `fsm_automatic`, `fsm_manual` (`cuong`) và `fsm_tuning` (`tien`) không chứa `HAL_*`; tích hợp trọn vẹn 3 FSM + `DHT20` + `LCD` và kiểm tra liên động tại **Cổng G3**. |
| **Giai đoạn 4 (G4)** | **Bước 7: Kiểm thử tổng thể, Báo cáo PDF & Demo** | Kiểm thử tình huống biên và chạy bền (burn-in ≥ 15–30 phút), hoàn thiện báo cáo `CO3009_Nhom<XX>_Report.pdf`, cập nhật `README.md`, quay video demo dự phòng, gắn tag `v1.0-final` trên `main` và diễn tập bảo vệ. |

### Checklist tổng quát
- [ ] Hoàn thành kiểm thử phần cứng cơ bản (GPIO đèn, nút nhấn, I2C `DHT20` & `LCD`).
- [ ] Hiện thực `SCH_Update()` đạt độ phức tạp $O(1)$ và hỗ trợ one-shot task.
- [ ] Hoàn thiện 5 module phụ trợ (`software_timer`, `button`, `traffic_light`, `dht20`, `lcd`).
- [ ] Hoàn thiện 3 máy trạng thái (`AUTOMATIC`, `MANUAL`, `TUNING`) không chứa hàm `HAL_*`.
- [ ] Kiểm thử chạy ổn định liên tục, không bao giờ để 2 tuyến cùng đèn Xanh.
- [ ] Hoàn thiện báo cáo `CO3009_Nhom<XX>_Report.pdf`, đẩy code lên `main` và gắn tag `v1.0-final`.

---

## 6. Hướng dẫn Build & Nạp nhanh trên `STM32CubeIDE`

1. **Tạo / Cấu hình dự án ban đầu (lưu ý sống còn):**
   - Trong `STM32CubeIDE`, chọn dự án từ thẻ **Board Selector** với bo mạch **`NUCLEO-F103RB`** (chip `STM32F103RB`).
   - Mở file `.ioc` → vào **`Pinout & Configuration -> System Core -> SYS`** → mục **Debug** bắt buộc chọn **`Serial Wire`** để tránh khóa chân nạp SWD sau lần nạp đầu tiên.
2. **Mở dự án có sẵn:**
   - Chọn **`File -> Open Projects from File System...`** và trỏ tới thư mục `firmware/`.
3. **Biên dịch (Build):**
   - Nhấn **`Ctrl + B`** (hoặc biểu tượng cây búa) để biên dịch cấu hình `Debug` hoặc `Release` và kiểm tra không có lỗi (`0 errors`).
4. **Nạp chương trình (Run / Debug):**
   - Kết nối mạch `XNUCLEO-F103RB` qua cáp USB ST-Link, nhấn **`Run`** (`Ctrl + F11`) để nạp firmware xuống vi điều khiển.

---

## 7. Hướng dẫn vận hành & Video Demo

> *[Phần này sẽ được nhóm cập nhật chi tiết ở Bước 7 sau khi hoàn tất tích hợp hệ thống và kiểm thử thực tế trên mạch.]*

- **Khởi động hệ thống:** `[Cập nhật ở Bước 7 — trạng thái mặc định khi cấp nguồn/reset, thông số hiển thị trên LCD]`
- **Chuyển đổi giữa các chế độ (`AUTOMATIC` / `MANUAL` / `TUNING`):** `[Cập nhật ở Bước 7 — chức năng từng nút nhấn trên D7–D10]`
- **Link video demo thực tế:** `[https://... (cập nhật ở Bước 7)]`
