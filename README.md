# Bài tập lớn môn Vi Xử Lý – Vi Điều Khiển (CO3009)
## Hệ thống đèn giao thông 2 tuyến đường trên mạch `XNUCLEO-F103RB` (vi điều khiển `STM32F103RB`)

---

## 1. Thông tin chung & Thành viên nhóm

| Mục thông tin | Chi tiết |
| :--- | :--- |
| **Môn học** | Vi Xử Lý – Vi Điều Khiển (CO3009) |
| **Lớp** | `TN01` |
| **Nhóm** | `[XX]` |
| **Giảng viên hướng dẫn (GVHD)** | TS. Lê Trọng Nhân |
| **Phần cứng mục tiêu** | `XNUCLEO-F103RB` (vi điều khiển `STM32F103RB`) + mạch mở rộng `GROVE` |
| **Kho lưu trữ GitHub** | `https://github.com/CuongVo06/VXL_ASSIGNMENT` |
| **Nhánh / Tag nộp bài** | `main` / `v1.0-final` |
| **Commit hash cuối (7 ký tự đầu)** | `a74acb1` |

### Bảng phân công thành viên nhóm

| STT | Họ và tên | MSSV | GitHub username | Nhiệm vụ phụ trách | Phân công dự kiến (%) |
| :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | **Võ Chí Cương** | 2410420 | `@CuongVo06` | Phụ trách `.ioc`, `main`, `global`, `scheduler`, `software_timer` và `fsm_automatic`. Kiểm tra hai đèn đỏ 0,5 s sau reset, tác vụ one-shot và bốn pha AUTO. Viết, biên tập báo cáo, hoàn thiện sơ đồ tổng thể và xuất PDF. | **50%** |
| 2 | **Trần Duy Tiến** | 2413488 | `@neit087` | Phụ trách `button`, `fsm_manual`, `fsm_tuning`, `traffic_light`, `dht20` và `lcd`. Soạn ca thử nút nhấn, chuyển chế độ, lưu bộ thời gian đúng/sai, đối chiếu LED với LCD và kiểm tra chu kỳ DHT20 5 s. Chuẩn bị sơ đồ MANUAL/TUNING, bảng kết quả, ảnh có chú thích và kịch bản demo gửi Cương để chèn trực tiếp vào báo cáo. | **50%** |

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
├── docs/
│   ├── README.md
│   ├── ThongBao_BTL_CO3009.docx
│   └── Template_Report_BTL_CO3009.docx
├── traffic_light_firmware/
│   ├── .cproject
│   ├── .mxproject
│   ├── .project
│   ├── .settings/
│   ├── Drivers/
│   ├── STM32F103RBTX_FLASH.ld
│   ├── Traffic_Light.ioc
│   ├── Traffic_Light.launch
│   ├── README.md
│   └── Core/
│       ├── README.md
│       ├── Startup/
│       │   └── startup_stm32f103rbtx.s
│       ├── Inc/
│       │   ├── button.h, dht20.h, fsm_automatic.h, fsm_manual.h, fsm_tuning.h,
│       │   ├── global.h, lcd.h, scheduler.h, software_timer.h, traffic_light.h,
│       │   ├── main.h, stm32f1xx_hal_conf.h, stm32f1xx_it.h
│       │   └── README.md
│       └── Src/
│           ├── button.c, dht20.c, fsm_automatic.c, fsm_manual.c, fsm_tuning.c,
│           ├── global.c, lcd.c, scheduler.c, software_timer.c, traffic_light.c,
│           ├── main.c, stm32f1xx_hal_msp.c, stm32f1xx_it.c,
│           ├── syscalls.c, sysmem.c, system_stm32f1xx.c
│           └── README.md
└── report/
    ├── CO3009_NhomXX_Report.docx
    ├── README.md
    └── figures/
        ├── fig_1_2_system_block.png
        ├── fig_2_1_mode_fsm.png
        ├── fig_3_1_fsm_automatic.png
        ├── fig_3_2_fsm_manual.png
        ├── fig_3_3_fsm_tuning.png
        └── README.md
```

### Mô tả vai trò từng thư mục chính

| Thư mục | Vai trò trong dự án |
| :--- | :--- |
| `docs/` | Lưu tài liệu thông báo đề tài và mẫu báo cáo chính thức của môn học. |
| `traffic_light_firmware/` | Chứa toàn bộ dự án `STM32CubeIDE` (`.ioc`, `Core/Inc/`, `Core/Src/`) được tổ chức theo kiến trúc phân lớp. |
| `report/` | Nơi soạn thảo báo cáo chính thức theo mẫu môn học (`CO3009_Nhom<XX>_Report.pdf`) và lưu hình ảnh minh họa (`figures/`). |

---

## 4. Quy ước phát triển & Git Workflow

### Làm việc trên nhánh `main`

Hai thành viên đồng bộ bằng `git pull --ff-only origin main` trước khi làm việc và push các commit của mình lên `main`. Cương commit phần lõi, kết quả kiểm thử AUTO và các bản cập nhật báo cáo. Tiến đưa bản firmware chung lên khi nhóm sẵn sàng, sau đó commit phần ngoại vi, kiểm thử và minh chứng.

### Quy ước đóng góp & Commit
- **Tài khoản cá nhân:** Mỗi thành viên bắt buộc commit bằng tài khoản GitHub cá nhân của mình; lịch sử commit là căn cứ đánh giá mức độ đóng góp.
- **Đặt tên file:** Chữ thường nối bằng dấu gạch dưới (`snake_case`), ví dụ: `fsm_automatic.c`, `software_timer.h`.
- **Đặt tên hàm:** Theo cấu trúc `<module>_<hành_động>()`, ví dụ: `button_read()`, `traffic_set_state()`, `lcd_print_string()`.
- **Commit message:** Ngắn gọn, rõ phạm vi và nội dung thay đổi, ví dụ:
  - `"scheduler: add one-shot task support"`
  - `"button: implement 10ms debounce logic"`
  - `"fsm: handle safe transition from manual to automatic"`
- **Chốt phiên bản nộp bài:** Sau khi kiểm thử tổng thể, nhóm gắn tag `v1.0-final` tại commit dùng để nộp trên `main`.

---

## 5. Trạng thái hoàn thiện & Checklist tổng quát

Firmware đã được hiện thực đầy đủ trong `traffic_light_firmware/` và **demo thành công trên mạch thật `XNUCLEO-F103RB`**. Nhóm đang hoàn tất commit tích hợp trên `main`, build kiểm chứng lại và biên tập báo cáo.

### Checklist tổng quát
- [x] Kiểm thử phần cứng cơ bản (GPIO đèn, nút nhấn, I2C `DHT20` & `LCD`).
- [x] Hiện thực `SCH_Update()` đạt độ phức tạp $O(1)$ và hỗ trợ one-shot task.
- [x] Hoàn thiện 5 module phụ trợ (`software_timer`, `button`, `traffic_light`, `dht20`, `lcd`).
- [x] Hoàn thiện 3 máy trạng thái (`AUTOMATIC`, `MANUAL`, `TUNING`) không chứa hàm `HAL_*`.
- [x] Demo chạy ổn định trên mạch thật, không bao giờ để 2 tuyến cùng đèn Xanh.
- [x] Tích hợp đủ các module của hai thành viên và build lại firmware từ nhánh `main`.
- [x] Hoàn thiện báo cáo `CO3009_Nhom<XX>_Report.pdf`, gắn tag `v1.0-final` và nộp bài.

---

## 6. Hướng dẫn Build & Nạp nhanh trên `STM32CubeIDE`

1. **Tạo / Cấu hình dự án ban đầu (lưu ý sống còn):**
   - Trong `STM32CubeIDE`, chọn dự án từ thẻ **Board Selector** với bo mạch **`NUCLEO-F103RB`** (chip `STM32F103RB`).
   - Mở file `.ioc` → vào **`Pinout & Configuration -> System Core -> SYS`** → mục **Debug** bắt buộc chọn **`Serial Wire`** để tránh khóa chân nạp SWD sau lần nạp đầu tiên.
2. **Mở dự án có sẵn:**
   - Chọn **`File -> Open Projects from File System...`** và trỏ tới thư mục `traffic_light_firmware/`.
3. **Biên dịch (Build):**
   - Nhấn **`Ctrl + B`** (hoặc biểu tượng cây búa) để biên dịch cấu hình `Debug` hoặc `Release` và kiểm tra không có lỗi (`0 errors`).
4. **Nạp chương trình (Run / Debug):**
   - Kết nối mạch `XNUCLEO-F103RB` qua cáp USB ST-Link, nhấn **`Run`** (`Ctrl + F11`) để nạp firmware xuống vi điều khiển.

---

## 7. Hướng dẫn vận hành & Video Demo

### 7.1 Khởi động hệ thống
- Khi cấp nguồn hoặc nhấn nút Reset, hệ thống bật ngay **`Đỏ / Đỏ`** an toàn trên cả 2 tuyến trong **`0,5 s` (`500 ms`)**.
- Sau `500 ms`, tác vụ one-shot `start_controller` khởi tạo nút nhấn (bỏ qua phím đang giữ sẵn lúc khởi động), kích hoạt chế độ **`AUTOMATIC`** tại pha `0` (**`R/G`**: Tuyến 1 Đỏ – Tuyến 2 Xanh) với bộ thời gian mặc định **`Đỏ = 5 s`, `Xanh = 3 s`, `Vàng = 2 s`**, đồng thời đăng ký vòng điều khiển `control_run` chu kỳ `10 ms`.
- Màn hình LCD 16x2 hiển thị:
  - **Dòng 1:** `AUTO R/G <t>s` (đếm lùi thời gian pha hiện tại).
  - **Dòng 2:** `T:<t>C RH:<h>%` (cảm biến `DHT20` cập nhật định kỳ mỗi **`5 s`**; hiển thị `DHT20: --` nếu chưa có mẫu hợp lệ hoặc mất kết nối I2C).

### 7.2 Thao tác các nút nhấn (`D7–D10`) trong 3 chế độ

> *(Nút `USER` / `PC13` trên bo mạch không được gán chức năng trong 3 chế độ vận hành chính.)*

- **Chế độ Tự động (`AUTOMATIC`):**
  - Hai tuyến tự động luân phiên qua 4 pha an toàn: **`R/G` → `R/Y` → `G/R` → `Y/R`** (tuyệt đối không có trạng thái 2 tuyến cùng Xanh).
  - **Nút 1 (`D7` / `PA8` – `MODE_KEY`):** Chuyển sang chế độ **`MANUAL`** (đặt ngay pha `R/G` và dừng bộ đếm tự động).
- **Chế độ Bằng tay (`MANUAL`):**
  - LCD dòng 1 hiển thị `MAN <phase> 234:Next`, dòng 2 giữ nguyên nhiệt độ/độ ẩm `T/RH`.
  - **Nút 2 (`D8`), Nút 3 (`D9`), Nút 4 (`D10`):** Nhấn bất kỳ nút nào để chuyển tuần tự sang pha kế tiếp (`R/G` → `R/Y` → `G/R` → `Y/R`).
  - **Nút 1 (`D7` / `PA8` – `MODE_KEY`):** Chuyển sang chế độ **`TUNING`**.
- **Chế độ Chỉnh thời gian (`TUNING`):**
  - LCD dòng 1 hiển thị `SET <Red|Green|Yellow> <v>s`, dòng 2 hiển thị `1:Save 2:Select`; Tuyến 1 sáng màu đèn đang chỉnh, Tuyến 2 luôn giữ **Đỏ** an toàn.
  - **Nút 2 (`D8` – `NEXT_KEY`):** Chuyển trường đang chỉnh (`Red` → `Green` → `Yellow` → `Red`).
  - **Nút 3 (`D9` – `UP_KEY`):** Tăng thời gian thêm **`1 s`** (tối đa `99 s`).
  - **Nút 4 (`D10` – `DOWN_KEY`):** Giảm thời gian đi **`1 s`** (tối thiểu `1 s`).
  - **Nút 1 (`D7` – `MODE_KEY`):** Kiểm tra ràng buộc **`Đỏ = Xanh + Vàng`**.
    - Nếu **hợp lệ:** lưu bộ thời gian mới và quay về **`AUTOMATIC`** tại pha `R/G`.
    - Nếu **không hợp lệ:** giữ nguyên ở **`TUNING`**, không ghi đè giá trị cũ và hiển thị cảnh báo **`Need R=G+Y`** ở dòng 2 LCD.

### 7.3 Video Demo
- **Link video demo (nếu có):** `[https://...]`
