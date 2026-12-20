# KẾ HOẠCH PHÂN CÔNG VÀ TRIỂN KHAI BÀI TẬP LỚN
## Đề tài: Hệ thống đèn giao thông 2 tuyến đường trên mạch `XNUCLEO-F103RB` (chip `STM32F103RB`)

> Tài liệu này được biên soạn bám sát chính xác `docs/ThongBao_BTL_CO3009.docx` (Mục A1–A5, B0, Bước 1–7, B8) và `docs/Template_Report_BTL_CO3009.docx` (Trang bìa, Chương 1–5), đóng vai trò bản đồ điều phối kỹ thuật và theo dõi tiến độ cho nhóm 2 thành viên.

---

## 1. Thông tin chung & Cơ cấu nhóm (2 thành viên)

### 1.1 Bảng thông tin dự án

| Hạng mục | Thông tin chi tiết |
| :--- | :--- |
| **Môn học** | `CO3009 – Vi Xử Lý – Vi Điều Khiển` |
| **Đề tài** | *Hệ thống đèn giao thông 2 tuyến đường trên mạch `XNUCLEO-F103RB` (chip `STM32F103RB`)* |
| **Giảng viên hướng dẫn** | `TS. Lê Trọng Nhân` |
| **Lớp / Nhóm** | Lớp `[L0x]` \| Nhóm `[XX]` |
| **Quy mô nhóm** | `2 thành viên` *(hợp lệ theo quy định tối đa 3 sinh viên/nhóm ở Mục A1)* |
| **Kho lưu trữ GitHub** | `[https://github.com/<tai-khoan>/<ten-repo>]` |
| **Nhánh / Tag nộp bài** | `main` / `v1.0-final` |
| **Commit hash cuối (7 ký tự đầu)** | `[xxxxxxx]` |

### 1.2 Bảng mốc thời hạn theo Mục A3

| STT | Mốc kiểm tra / Nộp bài | Thời hạn | Ghi chú thực hiện |
| :---: | :--- | :---: | :--- |
| 1 | Đăng ký nhóm và link GitHub trên LMS | `[dd/mm/yyyy]` | Nhóm trưởng đăng ký họ tên, MSSV 2 thành viên và link repo GitHub. |
| 2 | Kiểm tra tiến độ giữa kỳ (`scheduler + kiểm thử phần cứng`) | `[dd/mm/yyyy]` | Nghiệm thu kết quả Bước 3 (GPIO, đèn, nút, I2C scan) và Bước 4 (Scheduler $O(1)$ + one-shot). |
| 3 | Nộp báo cáo PDF và mã nguồn | `[hh:mm, dd/mm/yyyy]` | Nộp `CO3009_Nhom<XX>_Report.pdf` + link GitHub có tag `v1.0-final` trên nhánh `main`. |
| 4 | Demo trực tiếp trên mạch `XNUCLEO-F103RB` | `[Tuần .. – theo lịch thông báo]` | Cả 2 thành viên cùng tham gia demo phần cứng và trả lời vấn đáp. |

### 1.3 Bảng phân vai tổng thể 2 thành viên (50% – 50%)

| STT | Họ và tên | MSSV | GitHub username | Vai trò | Tỷ lệ đóng góp | Phạm vi phụ trách chính |
| :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | **Võ Chí Cương** | `[MSSV]` | `@[github-username]` | **Nhóm trưởng** *(Thành viên 1 — nhánh `cuong`)* | **50%** | Quản trị GitHub & đăng ký LMS; **chủ sở hữu duy nhất** `.ioc`, `main.h/.c`, `global.h/.c` và các file CubeMX tự sinh (`Drivers/`, `Startup/`, `stm32f1xx_it.c`, `stm32f1xx_hal_msp.c`); kiểm thử LED `PA5` (3.1) & nút nhấn (3.3); **lõi Scheduler $O(1)$** (`scheduler.h/.c`); `software_timer.h/.c`, `button.h/.c`; thiết kế & hiện thực **`fsm_automatic.h/.c`**, **`fsm_manual.h/.c`**; kiểm thử an toàn chuyển chế độ & burn-in; viết 50% báo cáo & phát hành tag `v1.0-final`. |
| 2 | **Trần Duy Tiến** | `[MSSV]` | `@[github-username]` | **Thành viên 2** *(nhánh `tien`)* | **50%** | Thu thập datasheet/schematic phần cứng (`docs/datasheets/`); kiểm thử 4 tổ hợp đèn (3.2) & **I2C1 scan** (3.4); review chéo & kiểm thử biên Scheduler $O(1)$; **chủ sở hữu duy nhất** **`traffic_light.h/.c`**, **`dht20.h/.c`** (non-blocking ≥ `80 ms`, không `HAL_Delay`), **`lcd.h/.c`**; thiết kế bố cục LCD 3 chế độ; thiết kế & hiện thực **`fsm_tuning.h/.c`** (ràng buộc `T_Đỏ = T_Xanh + T_Vàng`); kiểm thử tích hợp/biên; viết 50% báo cáo, tổng hợp `report/figures/`, xuất `CO3009_Nhom<XX>_Report.pdf` & quay video demo dự phòng. |

---

## 2. Nguyên tắc phân công & Chiến lược phối hợp nhóm 2 người

### 2.1 Nguyên tắc tách sở hữu tuyệt đối 1 file – 1 thành viên (0% xung đột Git)

Nhằm triệt tiêu hoàn toàn xung đột (`merge conflict`) khi 2 thành viên làm việc song song, dự án áp dụng quy tắc **phân quyền tuyệt đối: mỗi file mã nguồn và tài liệu chỉ có duy nhất 1 chủ sở hữu (Sole Owner)** và gắn cố định với 1 nhánh làm việc (`cuong` hoặc `tien`). Tuyệt đối **không tồn tại file mã nguồn dùng chung hai người cùng sửa**.

| Thành viên (Nhánh cố định) | Nhóm phạm vi | Danh sách file / thư mục thuộc quyền sở hữu DUY NHẤT (Sole Owner) | Quy tắc sửa đổi & Phối hợp |
| :--- | :--- | :--- | :--- |
| **Võ Chí Cương** (`cuong`) | **Khung dự án & Cấu hình CubeMX** | `firmware/<ten-du-an>.ioc`, các file CubeMX tự sinh (`Drivers/`, `Startup/`, `.project`, `.cproject`, `stm32f1xx_it.c`, `stm32f1xx_hal_msp.c`), `firmware/Core/Inc/main.h`, `firmware/Core/Src/main.c` | Chỉ Cương được mở STM32CubeMX sinh code `.ioc` và sửa `main.c`; giữ nguyên `SYS -> Debug: Serial Wire` và chèn sẵn các hook gọi hàm của Tiến. |
| **Võ Chí Cương** (`cuong`) | **Biến dùng chung** | `firmware/Core/Inc/global.h`, `firmware/Core/Src/global.c` | Tiến chỉ đọc/sử dụng; nếu cần thêm biến hoặc định nghĩa mới, Tiến báo Cương cập nhật trên `cuong` → PR/merge vào `main` → Tiến pull về `tien`. |
| **Võ Chí Cương** (`cuong`) | **Lõi Scheduler $O(1)$** | `firmware/Core/Inc/scheduler.h`, `firmware/Core/Src/scheduler.c` | Cương cài đặt trên nhánh `cuong`; Tiến review chéo thuật toán và kiểm thử biên trước khi merge PR vào `main`. |
| **Võ Chí Cương** (`cuong`) | **Module thời gian & nút nhấn** | `firmware/Core/Inc/software_timer.h`, `firmware/Core/Src/software_timer.c`, `firmware/Core/Inc/button.h`, `firmware/Core/Src/button.c` | Đảm bảo đúng hợp đồng API ở Mục 4.2; không thay đổi chữ ký hàm công khai khi chưa thống nhất qua PR. |
| **Võ Chí Cương** (`cuong`) | **FSM Tự động & Bằng tay** | `firmware/Core/Inc/fsm_automatic.h`, `firmware/Core/Src/fsm_automatic.c`, `firmware/Core/Inc/fsm_manual.h`, `firmware/Core/Src/fsm_manual.c` | Tuyệt đối không chứa lệnh `HAL_*`; chỉ gọi qua module phụ trợ (`traffic_light`, `software_timer`, `button`) và biến trong `global.h`. |
| **Võ Chí Cương** (`cuong`) | **Tài liệu & kiểm thử (nhánh `cuong`)** | `README.md`, `.gitignore`, `design/hardware/README.md`, `design/diagrams/` *(Hình 1.2, 2.1, 3.1, 3.2)*, `tests/hardware/README.md`, `tests/scheduler/README.md` | Tổng hợp kết quả đo phần cứng & Scheduler; cập nhật `README.md` gốc và phát hành tag `v1.0-final`. |
| **Trần Duy Tiến** (`tien`) | **Module điều khiển đèn** | `firmware/Core/Inc/traffic_light.h`, `firmware/Core/Src/traffic_light.c` | Tiến cài đặt ánh xạ 4 tổ hợp màu đèn cho 2 tuyến và hàm hook test `traffic_test_combinations()` phục vụ Bước 3.2. |
| **Trần Duy Tiến** (`tien`) | **Module giao tiếp I2C & hiển thị** | `firmware/Core/Inc/dht20.h`, `firmware/Core/Src/dht20.c`, `firmware/Core/Inc/lcd.h`, `firmware/Core/Src/lcd.c` | Tiến cài đặt driver I2C non-blocking (không `HAL_Delay`), hook `dht20_i2c_scan()` (Bước 3.4), `dht20_task_read()` và `lcd_update_task()`. |
| **Trần Duy Tiến** (`tien`) | **FSM Chỉnh thời gian** | `firmware/Core/Inc/fsm_tuning.h`, `firmware/Core/Src/fsm_tuning.c` | Tuyệt đối không chứa lệnh `HAL_*`; xử lý chỉnh thời gian, kiểm tra ràng buộc `T_Đỏ = T_Xanh + T_Vàng` và cờ cảnh báo trên LCD. |
| **Trần Duy Tiến** (`tien`) | **Tài liệu & kiểm thử (nhánh `tien`)** | `docs/datasheets/*`, `design/diagrams/` *(Hình 3.3 & bố cục LCD)*, `tests/modules/README.md`, `tests/system/README.md`, `report/figures/*`, file Word báo cáo & `report/CO3009_Nhom<XX>_Report.pdf`, `demo/README.md` | Thu thập datasheet, lưu kết quả test module/hệ thống, chuẩn hóa hình ảnh, biên tập xuất PDF báo cáo và video demo dự phòng. |

#### Cơ chế tích hợp Hook không đụng `main.c` / `.ioc` / `global.h` (Zero-Conflict Hook Pattern)

- **Độc quyền `.ioc`, `main.c` và `global.h/.c`:** Chỉ **Võ Chí Cương** được phép mở STM32CubeMX chỉnh sửa `.ioc` và sửa trực tiếp `main.c` / `global.h/.c`. Cách làm này vừa triệt tiêu xung đột Git, vừa loại bỏ rủi ro 2 người cùng sinh lại code `.ioc` làm mất cấu hình sống còn `SYS -> Debug: Serial Wire`.
- **Chèn sẵn lời gọi hàm chuẩn (Hook) ngay từ Giai đoạn 1 (G1):** Trong `main.c`, Cương chèn sẵn các lời gọi hàm chuẩn thuộc module của Tiến:
  - Giai đoạn khởi tạo & kiểm thử Bước 3.2, 3.4: `traffic_init()`, `dht20_init()`, `lcd_init()`, cùng các hook kiểm thử `traffic_test_combinations()` và `dht20_i2c_scan()`.
  - Giai đoạn chạy Scheduler ở Bước 5–6: đăng ký sẵn task `dht20_task_read`, `lcd_update_task` và lời gọi `fsm_tuning_run()`.
- **Phát triển độc lập 100% trên nhánh `tien`:** Tiến chỉ cần hiện thực hoặc cập nhật thân hàm bên trong các file `.c` của riêng mình (`traffic_light.c`, `dht20.c`, `lcd.c`, `fsm_tuning.c`) mà **không bao giờ phải chỉnh sửa `main.c`**.
- **Quy trình cập nhật bổ sung (nếu phát sinh):** Nếu Tiến cần thêm chân GPIO trong `.ioc` hoặc thêm biến chia sẻ trong `global.h`, Tiến gửi yêu cầu để Cương cập nhật trên nhánh `cuong` → mở PR review chéo và merge vào `main` → Tiến chạy `git pull origin main` để đồng bộ về nhánh `tien`.

### 2.2 Chiến lược dùng chung 1 bộ mạch phần cứng `XNUCLEO-F103RB`

Vì nhóm chỉ sử dụng **1 bộ mạch phần cứng `XNUCLEO-F103RB`** (kèm 2 module đèn `D3–D6`, 2 module nút nhấn `D7–D10`, cảm biến `DHT20` và `LCD I2C`), lịch giữ mạch được phân chia rõ để không làm gián đoạn tiến độ của người còn lại:

- **Giai đoạn 1 (khi kiểm tra phần cứng) & Giai đoạn 3–4 (tích hợp / kiểm thử tổng thể):** Hai thành viên làm việc trực tiếp cùng nhau (**pair debugging / pair testing**) trên mạch để chốt bảng tra chân, kiểm tra đồng thời cả GPIO lẫn I2C, tích hợp 3 FSM và chạy kiểm thử dài hạn.
- **Giai đoạn 1 (cuối) & Giai đoạn 2 (phát triển song song — luân phiên giữ mạch theo ca):**
  - **Ca giữ mạch của Cương:** Cương nạp và kiểm thử trực tiếp LED `PA5` (3.1), nút nhấn `D7–D10`/`PC13` (3.3), **Scheduler $O(1)$** (test `PA5`, `PC9`, one-shot 3 s), **`software_timer`**, **`button`**, **`fsm_automatic`** và **`fsm_manual`**. Trong thời gian này, Tiến nghiên cứu datasheet `DHT20`/`LCD`, thiết kế hàm non-blocking, viết trước khung driver `traffic_light.h/.c`, `dht20.h/.c`, `lcd.h/.c` và vẽ sơ đồ Hình 3.3 / bố cục LCD.
  - **Ca bàn giao mạch cho Tiến:** Sau khi Cương merge khung Scheduler, hook `main.c` và các module của mình từ `cuong` vào `main`, Tiến pull `main` về nhánh `tien` và nhận mạch để nạp, kiểm thử thực tế 4 tổ hợp đèn (3.2 qua `traffic_test_combinations()`), **I2C1 scan** (3.4 qua `dht20_i2c_scan()`), **`traffic_light`**, **`lcd`**, **`dht20`** (đọc nhiệt độ/độ ẩm không chặn) và **`fsm_tuning`**. Trong thời gian này, Cương hoàn thiện tài liệu thiết kế Hình 1.2, 2.1, 3.1, 3.2 và bộ kiểm thử đơn vị tại `tests/scheduler/README.md`.
  - **Quy tắc bàn giao mạch:** Trước khi giao mạch, người đang giữ mạch phải ghi rõ trạng thái dây cắm hiện tại (`D3–D10`, khe I2C màu đỏ) và đảm bảo code vừa nạp trên mạch đang chạy ổn định (không khóa SWD).

### 2.3 Yêu cầu lịch sử commit cá nhân (Mục A1 & Tiêu chí 5)

- Mỗi thành viên **bắt buộc dùng tài khoản GitHub cá nhân của chính mình** (`git config user.name` và `git config user.email` khớp tài khoản GitHub đã đăng ký) trên mọi commit. Tuyệt đối không dùng chung máy rồi commit dưới danh nghĩa một người.
- Mọi thay đổi của Cương thực hiện trên nhánh **`cuong` → Pull Request + Review chéo → `main`**; mọi thay đổi của Tiến thực hiện trên nhánh **`tien` → Pull Request + Review chéo → `main`**.
- Sau mỗi cổng nghiệm thu giai đoạn (G1 → G4), nhóm trưởng chạy lệnh kiểm tra tỷ lệ đóng góp thực tế:
  ```bash
  git shortlog -sn --all
  ```
  Nhằm bảo đảm số lượng commit có ý nghĩa, khối lượng mã nguồn và mức độ tham gia của **Võ Chí Cương** và **Trần Duy Tiến** phản ánh đúng tỷ lệ **50% – 50%** ghi trên trang bìa và Mục 4.3 của báo cáo.

---

## 3. Ma trận phân công theo 6 tiêu chí đánh giá (Mục A5 — 100%)

| STT | Tiêu chí đánh giá (theo Mục A5) | Trọng số | Phụ trách chính (Primary) | Phối hợp / Review (Secondary) | Đầu ra kiểm chứng cụ thể |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Scheduler:** đầy đủ các hàm, `SCH_Update` đạt $O(1)$, hỗ trợ one-shot task | `[10]%` | **Võ Chí Cương** | **Trần Duy Tiến** *(review thuật toán & chạy/ghi nhận test biên)* | `scheduler.h/.c` cài đặt `SCH_Init`, `SCH_Add_Task`, `SCH_Delete_Task`, `SCH_Update` ($O(1)$), `SCH_Dispatch_Tasks`; kết quả test `PA5` (500 ms), `PC9` (1000 ms), one-shot 3 s và chèn đầu/giữa/cuối tại `tests/scheduler/README.md`. |
| **2** | **Thiết kế máy trạng thái:** chuyển đổi giữa các chế độ hợp lý và an toàn | `[30]%` | **Đồng chủ trì:** Cương (`fsm_automatic`, `fsm_manual`) & Tiến (`fsm_tuning`, giao diện LCD) | Hai thành viên review chéo lẫn nhau toàn bộ cung chuyển | Sơ đồ Hình 1.2, Hình 2.1, Hình 3.1–3.3; Bảng nút nhấn Mục 2.1; tài liệu phân tích 5 điểm ở Mục 2.3 (trạng thái đèn, timer/task, biến đếm, LCD, bất biến không để 2 tuyến cùng Xanh). |
| **3** | **Chức năng đèn giao thông:** tự động, bằng tay, chỉnh thời gian | `[20]%` | Cương *(Tự động & Bằng tay)*; Tiến *(Chỉnh thời gian & kiểm tra hợp lệ)* | Cương test biên `TUNING`; Tiến test chuyển pha `AUTO` / `MANUAL` | Hệ thống chạy thực tế đủ 3 chế độ trên `XNUCLEO-F103RB`; ràng buộc `T_Đỏ = T_Xanh + T_Vàng` hoạt động chuẩn xác, từ chối và cảnh báo giá trị sai. |
| **4** | **Module phụ trợ:** software timer, button, traffic light, DHT20, LCD | `[10]%` | Cương *(`software_timer`, `button`)*; Tiến *(`traffic_light`, `dht20`, `lcd`)* | Review chéo API và tích hợp qua Scheduler | 5 cặp file `.h/.c` chạy ổn định trên Scheduler; debounce nút 10 ms không dội; `traffic_light` bật đúng 4 tổ hợp; `dht20` đọc không chặn (0 `HAL_Delay`); LCD cập nhật nhiệt độ, độ ẩm và thông tin chế độ rõ nét. |
| **5** | **Tổ chức mã nguồn:** tách lớp phần cứng/phần mềm, quy ước đặt tên, lịch sử commit | `[10]%` | **Đồng phụ trách** *(Cương & Tiến)* | Áp dụng mô hình **2 nhánh cố định (`cuong`, `tien`) + 1 file code – 1 chủ sở hữu tuyệt đối**, review chéo PR trước khi merge vào `main` | 0 conflict khi merge; 0 lệnh `HAL_*` trong `fsm_*.c`; 0 lệnh `HAL_Delay()` từ Bước 4; đặt tên file `snake_case`, hàm `<module>_<hành_động>()`; `git shortlog -sn --all` cân bằng 50%–50%. |
| **6** | **Báo cáo và demo** | `[20]%` | **Đồng phụ trách:** viết báo cáo 50/50; Tiến *(biên tập xuất PDF, video dự phòng)*; Cương *(tag `v1.0-final`, cập nhật `README.md`)* | Cả 2 rà soát chéo toàn bộ báo cáo và diễn tập demo | File `CO3009_Nhom<XX>_Report.pdf` sạch chữ `[Hướng dẫn]`, đủ Hình/Bảng; repo tag `v1.0-final`; demo trực tiếp trên mạch và trả lời vấn đáp trôi chảy. |

---

## 4. Hợp đồng giao diện kỹ thuật giữa 2 thành viên (API & Shared State Contract)

Để **Cương** và **Tiến** lập trình song song trên 2 nhánh `cuong` và `tien` mà không xung đột file, hai thành viên thống nhất khóa cứng giao diện dữ liệu dùng chung và chữ ký hàm (**API Contract**) ngay tại cổng nghiệm thu Giai đoạn 1 (G1).

### 4.1 Hợp đồng trạng thái dùng chung (`firmware/Core/Inc/global.h` & `global.c`)

*Quyền sở hữu & sửa đổi: **Chỉ Võ Chí Cương được sửa `global.h/.c`** trên nhánh `cuong`. Trần Duy Tiến chỉ đọc và `#include "global.h"` để sử dụng. Nếu cần bổ sung biến hoặc hằng số mới, Tiến gửi đề xuất để Cương cập nhật trên `cuong` → merge PR vào `main` → Tiến chạy `git pull origin main` để nhận thay đổi.*

- **Định danh chế độ lớn & trạng thái chi tiết (`status`):**
  - Chế độ tổng quát (enum / define nhóm trạng thái): `MODE_AUTOMATIC`, `MODE_MANUAL`, `MODE_TUNING`.
  - Biến trạng thái hiện hành dùng chung cho toàn bộ FSM và LCD: `extern int status;` (hoặc kiểu `enum SystemState_t status;`), cùng trạng thái khởi tạo mặc định sau reset (`INIT` → `AUTO_RED1_GREEN2`).
- **Bộ tham số thời gian đèn giao thông hiện hành (thống nhất đơn vị `ms` trong timer hoặc `s` khi hiển thị LCD, quy đổi rõ ràng `time_ms = sec * 1000`):**
  - `extern uint32_t time_red;` *(mặc định gợi ý: `5000 ms` / `5 s`)*
  - `extern uint32_t time_green;` *(mặc định gợi ý: `3000 ms` / `3 s`)*
  - `extern uint32_t time_amber;` *(mặc định gợi ý: `2000 ms` / `2 s`; thỏa bất biến `time_red == time_green + time_amber`)*
- **Bộ giá trị tạm trong chế độ `TUNING` (chỉ áp dụng vào bộ thời gian thật khi người dùng xác nhận và hợp lệ):**
  - `extern uint32_t temp_red;`
  - `extern uint32_t temp_green;`
  - `extern uint32_t temp_amber;`
  - Cờ/biến phụ trợ hiển thị LCD: `extern uint8_t tuning_selected_color;` (Đỏ / Xanh / Vàng), `extern uint8_t tuning_error_flag;` (báo lỗi khi vi phạm ràng buộc).
- **Quy ước ánh xạ chỉ số nút nhấn thống nhất trong `button.h` / `global.h`:**
  - `BTN_MODE` (`index = 0` → `D7`): Chuyển chế độ / xác nhận tùy ngữ cảnh (theo Bảng 2.1 thiết kế).
  - `BTN_OPT_1` (`index = 1` → `D8`): Chuyển pha bằng tay / chọn đèn hoặc tăng giá trị.
  - `BTN_OPT_2` (`index = 2` → `D9`): Chuyển pha bằng tay hoặc giảm giá trị.
  - `BTN_CONFIRM` (`index = 3` → `D10`): Xác nhận lưu thời gian / thao tác phụ.
  - `BTN_USER` (`index = 4` → `PC13`): Nút trên bo mạch (khẩn cấp / reset về mặc định hoặc chức năng mở rộng do nhóm chốt ở `P3-01`).

### 4.2 API do Võ Chí Cương cung cấp cho Trần Duy Tiến (và Hook gọi sẵn trong `main.c`)

| Module | File header | Các kiểu dữ liệu & hàm công khai (Public API) | Cam kết hành vi |
| :--- | :--- | :--- | :--- |
| **Scheduler $O(1)$** | `scheduler.h` | `typedef struct { void (*pTask)(void); uint32_t Delay; uint32_t Period; uint8_t RunMe; uint32_t TaskID; } sTask;`<br>`void SCH_Init(void);`<br>`uint32_t SCH_Add_Task(void (*pFunc)(void), uint32_t DELAY, uint32_t PERIOD);`<br>`uint8_t SCH_Delete_Task(uint32_t taskID);`<br>`void SCH_Update(void);`<br>`void SCH_Dispatch_Tasks(void);` | Tick cơ sở `10 ms` (1 tick = 10 ms). `SCH_Update()` đạt **$O(1)$** trong ngắt `TIM2`. Truyền `PERIOD = 0` để chạy **one-shot task** (tự xóa sau 1 lần chạy); `DELAY = 0` để chạy ngay ở lần dispatch kế tiếp. |
| **Software Timer** | `software_timer.h` | `void setTimer(int index, uint32_t duration_ms);`<br>`uint8_t isTimerExpired(int index);` *(kèm hoặc đồng bộ mảng `extern uint8_t timer_flag[];`)*<br>`void timer_run(void);` | Được gọi định kỳ mỗi `10 ms` bởi scheduler. Quy ước rõ kênh timer: kênh `0` cho FSM chuyển pha đèn, kênh `1` cho nhấp nháy đèn / thông báo ở `TUNING`, kênh `2` dự phòng. |
| **Button** | `button.h` | `void button_reading(void);`<br>`uint8_t isButtonPressed(int index);`<br>`uint8_t isButtonLongPressed(int index);` | `button_reading()` chạy mỗi `10 ms`, chống dội nhiều mẫu liên tiếp. Gọi `isButtonPressed(index)` sẽ đọc và **tự xóa cờ** nhấn đơn (`return 1` đúng 1 lần cho mỗi lần nhấn), tránh lặp sự kiện. |

> **Ghi chú các Hook được Cương chèn sẵn trong `main.c` cho Tiến (Zero-Conflict Hook):** Ngay từ Giai đoạn 1 (G1), `main.c` gọi sẵn `traffic_init()`, `dht20_init()`, `lcd_init()`; cung cấp sẵn hook test `traffic_test_combinations()` (Bước 3.2) và `dht20_i2c_scan()` (Bước 3.4); đồng thời đăng ký sẵn task `dht20_task_read`, `lcd_update_task` và lời gọi `fsm_tuning_run()`. Tiến chỉ cần hiện thực/cập nhật nội dung bên trong các file `.c` của mình trên nhánh `tien`.

### 4.3 API do Trần Duy Tiến cung cấp cho Võ Chí Cương

| Module | File header | Các kiểu dữ liệu & hàm công khai (Public API) | Cam kết hành vi |
| :--- | :--- | :--- | :--- |
| **Traffic Light** | `traffic_light.h` | `typedef enum { TL_OFF = 0, TL_RED, TL_GREEN, TL_AMBER } TrafficColor_t;`<br>`void traffic_init(void);`<br>`void traffic_set(uint8_t lane, TrafficColor_t color);`<br>`void traffic_test_combinations(void);` | `lane ∈ {1, 2}` tương ứng Tuyến 1 (`D3–D4`) và Tuyến 2 (`D5–D6`). `traffic_set()` ánh xạ chính xác theo bảng 4 tổ hợp `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)` đo được ở Bước 3.2; `traffic_test_combinations()` phục vụ hook test phần cứng Bước 3.2 mà không sửa `main.c`. |
| **Cảm biến DHT20** | `dht20.h` | `void dht20_init(void);`<br>`void dht20_i2c_scan(void);`<br>`void dht20_task_read(void);`<br>`float dht20_get_temperature(void);`<br>`float dht20_get_humidity(void);` | Giao tiếp `I2C1` theo chuẩn non-blocking (tuyệt đối **KHÔNG** dùng `HAL_Delay`). `dht20_i2c_scan()` dùng cho hook test quét I2C Bước 3.4. Tách pha gửi lệnh kích đo và pha đọc 6–7 byte dữ liệu sau khi đợi tối thiểu `80 ms` (bằng state machine nhỏ hoặc one-shot task). Lưu giá trị nhiệt độ (°C) và độ ẩm (%RH) hợp lệ mới nhất. |
| **Màn hình LCD I2C** | `lcd.h` | `void lcd_init(void);`<br>`void lcd_clear(void);`<br>`void lcd_goto_xy(uint8_t row, uint8_t col);`<br>`void lcd_print_string(const char *str);`<br>`void lcd_print_number(int32_t val);`<br>`void lcd_update_task(void);` | Dùng địa chỉ 7-bit tìm được từ Bước 3.4 dịch trái 1 bit (`addr << 1`). `lcd_update_task()` tự động cập nhật nội dung màn hình theo `status` hiện tại (`AUTOMATIC` / `MANUAL` / `TUNING`), thông số đèn + đếm ngược và nhiệt độ/độ ẩm từ `dht20_get_*()` mà không xóa màn hình gây nhấp nháy. |

### 4.4 Bảng phân bổ task dự kiến trên Scheduler (Tick = `10 ms`, tham chiếu Mục 3.2.3 báo cáo)

| STT | Tên task | Hàm thực thi | Delay ban đầu | Chu kỳ (`Period`) | Loại task | Người phụ trách | Ghi chú vận hành |
| :---: | :--- | :--- | :---: | :---: | :--- | :---: | :--- |
| 1 | Quét & chống dội nút nhấn | `button_reading` | `0` (`0 ms`) | `1` (`10 ms`) | Tuần hoàn | **Võ Chí Cương** | Đọc đồng thời `D7–D10` và `PC13`, cập nhật cờ nhấn đơn & nhấn giữ. |
| 2 | Cập nhật Software Timer | `timer_run` | `0` (`0 ms`) | `1` (`10 ms`) | Tuần hoàn | **Võ Chí Cương** | Giảm các bộ đếm `timer_counter[]`, bật `timer_flag[]` khi về 0. |
| 3 | Chạy máy trạng thái chính | `fsm_run` *(điều phối `fsm_automatic_run`, `fsm_manual_run`, `fsm_tuning_run`)* | `0` (`0 ms`) | `1–2` (`10–20 ms`) | Tuần hoàn | **Cương** *(Auto/Manual)* & **Tiến** *(Tuning)* | Đọc nút nhấn, `timer_flag`, cập nhật `status` và gọi `traffic_set()`. |
| 4 | Đọc cảm biến môi trường DHT20 | `dht20_task_read` *(kích đo)* | `50` (`500 ms`) | `200` (`2000 ms`) | Tuần hoàn | **Trần Duy Tiến** | Gửi lệnh Trigger Measurement (`0xAC, 0x33, 0x00`), sau đó đặt one-shot task đọc dữ liệu. |
| 5 | Cập nhật màn hình LCD I2C | `lcd_update_task` | `20` (`200 ms`) | `20–50` (`200–500 ms`) | Tuần hoàn | **Trần Duy Tiến** | Ghi đè theo tọa độ cố định để tránh nhấp nháy; hiển thị chế độ, thời gian, `T` & `RH`. |
| 6 | Đọc kết quả DHT20 / Xóa cảnh báo LCD | `dht20_read_result_oneshot` / `lcd_clear_error_oneshot` | `9` (`90 ms` ≥ `80 ms`) / `200` (`2000 ms`) | **`0`** *(One-shot)* | **One-shot** | **Trần Duy Tiến** | Chứng minh rõ chức năng **one-shot task (`Period == 0`)** trong hệ thống thực tế (không `HAL_Delay`). |

---

## 5. Kế hoạch triển khai theo 4 Giai đoạn kỹ thuật (Bám sát B0 & Bước 1–7 đặc tả)

Lộ trình triển khai được tổ chức theo **4 Giai đoạn kỹ thuật (`G1` → `G4`)** dựa trên phụ thuộc từ dưới lên (bottom-up) và các cổng nghiệm thu (**Phase Gate**):

```text
[G1: Khởi tạo, Phần cứng & Scheduler O(1)]  ──(Cổng G1 — Mốc giữa kỳ Bước 1–4 + Chốt API)──►
[G2: 5 Module Phụ trợ song song trên 2 nhánh]  ──(Cổng G2 — Hoàn tất lớp Driver / Bước 5)──►
[G3: Thiết kế & 3 Máy trạng thái FSM + Tích hợp]  ──(Cổng G3 — Hoàn tất Bước 6)──►
[G4: Kiểm thử tổng thể, Báo cáo PDF & Demo]  ──(Chốt nộp: tag v1.0-final)
```

---

### Giai đoạn 1 (`G1`): Khởi tạo dự án, Phần cứng & Lõi Scheduler $O(1)$ *(Bước 1–4 — Cổng giữa kỳ)*

- **Mục tiêu & Cổng nghiệm thu (Phase Gate G1):**
  - Hoàn tất thiết lập repo GitHub (`main`, `cuong`, `tien`), phân quyền collaborator và đăng ký nhóm trên LMS (Bước 1).
  - Thu thập đầy đủ datasheet/schematic, chốt bảng tra chân `D3–D10`, `PA5`, `PC9`, `PC13`, `I2C1`; tạo dự án `STM32CubeIDE` chuẩn sống còn (`Board Selector: NUCLEO-F103RB`, `SYS -> Debug: Serial Wire`), cấu hình `TIM2` tick `10 ms` và chèn sẵn Zero-Conflict Hook trong `main.c` (Bước 2).
  - Kiểm thử thành công 4 phần ngoại vi rời: LED `PA5` không khóa SWD, 4 tổ hợp đèn cho 2 tuyến, mức logic 5 nút nhấn và quét `I2C1` thấy đủ `DHT20` + `LCD` (Bước 3).
  - Hoàn thiện lõi **Cooperative Scheduler $O(1)$** (`SCH_Init`, `SCH_Add_Task`, `SCH_Delete_Task`, `SCH_Update` $O(1)$, `SCH_Dispatch_Tasks`, one-shot `Period == 0`), bỏ hoàn toàn `HAL_Delay()`, đạt **Cổng G1 (Mốc kiểm tra tiến độ giữa kỳ Bước 3–4)** và khóa cứng **Hợp đồng giao diện kỹ thuật (Mục 4)** trên `main` (Bước 4).
- **Phân bổ dùng mạch `XNUCLEO-F103RB`:**
  - Đầu `G1`: Hai thành viên làm việc trực tiếp cùng nhau (**pair hardware check**) để đo bảng chân, test LED/nút nhấn, test 4 tổ hợp đèn và quét `I2C1`.
  - Giữa–cuối `G1`: **Cương** giữ mạch để nạp và kiểm thử `TIM2` + `Scheduler` (test `PA5` 500 ms, `PC9` 1000 ms, one-shot 3 s), sau đó cả 2 cùng nghiệm thu ca biên `SCH_Delete_Task` và chốt cổng G1.

| Mã task | Nội dung công việc | Phụ trách chính | Phối hợp / Review | Nhánh Git | Sản phẩm đầu ra | Tiêu chí hoàn thành (DoD) |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **`P1-01`** | Tạo GitHub repo, phân quyền collaborator cho Tiến, tạo 2 nhánh cố định `cuong` & `tien` từ `main`, kiểm tra `.gitignore`, thống nhất quy ước & đăng ký nhóm + link LMS. | **Võ Chí Cương** | Trần Duy Tiến | `cuong` | Repo GitHub (`main`, `cuong`, `tien`), đăng ký LMS hoàn tất | Cả 2 thành viên clone/push thử thành công lên nhánh riêng bằng tài khoản GitHub cá nhân; PR thử vào `main` thông suốt. |
| **`P1-02`** | Thu thập bộ datasheet/schematic (`STM32F103RB`, `XNUCLEO-F103RB`, shield `GROVE`, `DHT20`, `LCD I2C PCF8574`) lưu vào `docs/datasheets/`. | **Trần Duy Tiến** | Võ Chí Cương | `tien` | Bộ tài liệu chuẩn tại `docs/datasheets/` | Đầy đủ tài liệu tra cứu chân `D3–D10`, khe `I2C1` đỏ, giao thức `DHT20` (chờ ≥ `80 ms`) và tập lệnh `LCD I2C`. |
| **`P1-03`** | Tổng hợp tra cứu của cả 2 thành viên, hoàn thiện bảng tra chân `D3–D10`, `PA5`, `PC9`, `PC13`, `I2C1` (SCL/SDA), User Label vào `design/hardware/README.md`. | **Võ Chí Cương** *(tổng hợp)* | Trần Duy Tiến *(tra cứu I2C)* | `cuong` | Bảng tra chân hoàn chỉnh tại `design/hardware/README.md` (Mục 3.1) | 100% chân `D3–D10` và `I2C1` ánh xạ đúng sang chân `STM32` (`Pxx`), ghi rõ `Input`/`Output` và User Label. |
| **`P1-04`** | Tạo dự án `STM32CubeIDE` (`Board Selector: NUCLEO-F103RB`, bắt buộc `SYS -> Debug: Serial Wire`), cấu hình GPIO, `I2C1`, `TIM2` tick `10 ms` (`PSC`/`ARR` theo `f_TIM`) + NVIC; chèn sẵn hook gọi hàm chuẩn cho Tiến trong `main.c` + `extern I2C_HandleTypeDef hi2c1;` (dùng stub / `__attribute__((weak))` để build sạch). | **Võ Chí Cương** | Trần Duy Tiến *(kiểm tra `.ioc` & chữ ký hook)* | `cuong` | Dự án gốc `firmware/*.ioc`, `main.h/.c` build sạch | Build `0 errors, 0 warnings`; xác nhận `NUCLEO-F103RB` + `Serial Wire`; công thức `PSC`/`ARR` cho `10 ms` được ghi nhận. |
| **`P1-05`** | Test phần cứng Bước 3.1 (LED `PA5` 500 ms nạp nhiều lần không khóa SWD) & Bước 3.3 (mức logic nhấn `D7–D10`, `PC13`); cập nhật `tests/hardware/README.md`. | **Võ Chí Cương** | Trần Duy Tiến *(ghi nhận chéo)* | `cuong` | Bảng mức logic 5 nút & nhật ký test 3.1, 3.3 tại `tests/hardware/README.md` | Nạp lại ≥ 3 lần liên tiếp không lỗi SWD; xác định chính xác mức logic khi nhấn (`0` hay `1`) của cả 5 nút. |
| **`P1-06`** | Test phần cứng Bước 3.2 (4 tổ hợp `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)` cho 2 module đèn qua `traffic_test_combinations()`) & Bước 3.4 (quét I2C `1..127` tìm `DHT20` và `LCD` qua `dht20_i2c_scan()` — không sửa `main.c`); ghi kết quả tại `tests/modules/README.md` và gửi bảng số liệu cho Cương cập nhật `design/hardware/README.md`. | **Trần Duy Tiến** | Võ Chí Cương | `tien` | Bảng 4 tổ hợp đèn & nhật ký quét I2C (`DHT20` `0x38`, địa chỉ 7-bit `LCD`) tại `tests/modules/README.md` | Xác định đúng 4 trạng thái (Xanh/Vàng/Đỏ/Tắt) của 2 tuyến; mảng `found[]` phát hiện đủ **2 thiết bị** trên `I2C1`; 0 sửa đổi `main.c`. |
| **`P1-07`** | Thiết kế (so sánh Array vs Linked List) & hiện thực `scheduler.h/.c` (`SCH_Init`, `SCH_Add_Task`, `SCH_Delete_Task`, `SCH_Update` $O(1)$, `SCH_Dispatch_Tasks`, one-shot `Period == 0`), tích hợp `TIM2` 10 ms (`HAL_TIM_PeriodElapsedCallback`), bỏ `HAL_Delay()`, chạy test chuẩn Bước 4.2 (`PA5` 500 ms, `PC9` 1000 ms, one-shot 3 s) và chèn hook task cho Tiến trong `main.c`. | **Võ Chí Cương** | Trần Duy Tiến | `cuong` | `scheduler.h/.c` + firmware test chuẩn Scheduler trong `main.c` | `SCH_Update()` đạt **$O(1)$**; `PA5` (0,5 s) & `PC9` (1 s) chạy đồng thời không lệch nhịp; one-shot 3 s chạy đúng 1 lần rồi tự xóa; 0 `HAL_Delay()`. |
| **`P1-08`** | Tiến review chéo `scheduler.h/.c`, chạy test biên chèn đầu/giữa/cuối & `SCH_Delete_Task` (ghi nhận tại `tests/modules/README.md` → đồng bộ sang `tests/scheduler/README.md`), thiết kế khung header `traffic_light.h`, `dht20.h` (non-blocking ≥ `80 ms`), `lcd.h` (`addr << 1`); cả 2 nghiệm thu **Cổng G1 (Mốc kiểm tra tiến độ giữa kỳ Bước 3–4)** & khóa cứng API Contract (Mục 4) trên `main`. | **Trần Duy Tiến** *(review, test biên, khung driver)* & **Cả 2** *(chốt cổng G1)* | Review chéo PR | `tien` → `main` | Biên bản test biên Scheduler, khung `.h` driver, nhánh `main` đạt **Cổng G1** | Toàn bộ ca biên Scheduler đạt; có lưu đồ `DHT20` non-blocking; khóa cứng `global.h` & API Mục 4 trên `main`. |

---

### Giai đoạn 2 (`G2`): Hiện thực Song song 5 Module Phụ trợ (Lớp Driver) *(Bước 5)*

- **Mục tiêu & Cổng nghiệm thu (Phase Gate G2):**
  - Hiện thực đầy đủ 5 module phụ trợ đóng gói toàn bộ `HAL_*`: `software_timer`, `button`, `traffic_light`, `lcd`, `dht20`, mỗi module có chương trình kiểm thử nhỏ chạy trực tiếp trên Scheduler `10 ms`.
  - Hoàn tất kiểm toán kiến trúc (**Cổng G2 — Hoàn tất Bước 5**): `0 HAL_Delay()` và `0 HAL_*` ngoài các module phụ trợ và `main.c`.
- **Phân bổ dùng mạch `XNUCLEO-F103RB`:**
  - **Ca giữ mạch của Cương:** Cương test trực tiếp `software_timer` và `button` (debounce nhiều mẫu + nhấn giữ). Song song đó, Tiến cài đặt khung nguồn `traffic_light.c`, `lcd.c`, `dht20.c` dựa trên API Mục 4 đã khóa.
  - **Ca bàn giao mạch cho Tiến:** Sau khi Cương merge `cuong` vào `main`, Tiến pull về `tien` và nhận mạch để test thực tế `traffic_light` (4 màu cho 2 tuyến), `lcd` (hiển thị không nhấp nháy) và `dht20` (đọc non-blocking ~2 s in lên LCD).

| Mã task | Nội dung công việc | Phụ trách chính | Phối hợp / Review | Nhánh Git | Sản phẩm đầu ra | Tiêu chí hoàn thành (DoD) |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **`P2-01`** | Hiện thực & test `global.h/.c` và `software_timer.h/.c` (tick `10 ms`, đa kênh độc lập `setTimer`, `isTimerExpired`, `timer_run`). | **Võ Chí Cương** | Trần Duy Tiến | `cuong` | `global.h/.c`, `software_timer.h/.c` | Bộ đếm chính xác theo tick `10 ms`; không tràn số; test đa kênh timer độc lập bằng `timer_flag` chạy ổn định. |
| **`P2-02`** | Hiện thực & test `button.h/.c` (đọc `D7–D10` + `PC13` mỗi `10 ms`, chống dội nhiều mẫu liên tiếp, phát hiện nhấn đơn & nhấn giữ, tự xóa cờ sau khi đọc). | **Võ Chí Cương** | Trần Duy Tiến | `cuong` | `button.h/.c` + demo nhấn nút đổi trạng thái LED | Nhấn dứt khoát hoặc giữ lâu không bị nhận nhiều lần do dội phím; đáp ứng nhạy trong `20–30 ms`. |
| **`P2-03`** | Hiện thực & test `traffic_light.h/.c` (`traffic_init()`, `traffic_set(lane, color)` theo bảng 4 tổ hợp Bước 3.2 cho 2 tuyến `D3–D4`, `D5–D6`). | **Trần Duy Tiến** | Võ Chí Cương | `tien` | `traffic_light.h/.c` + demo test 2 tuyến | Gọi `traffic_set(1/2, TL_RED/GREEN/AMBER/OFF)` bật đúng màu mong muốn trên cả 2 module đèn thực tế. |
| **`P2-04`** | Hiện thực & test `lcd.h/.c` (khởi tạo LCD I2C `addr << 1`, xóa màn hình, đặt con trỏ `lcd_goto_xy`, in chuỗi/số, cập nhật cục bộ không gây nhấp nháy). | **Trần Duy Tiến** | Võ Chí Cương | `tien` | `lcd.h/.c` + demo hiển thị LCD | Hiển thị rõ nét chuỗi, số nguyên/thập phân tại đúng tọa độ; chạy cùng Scheduler không giật hay trễ nhịp. |
| **`P2-05`** | Hiện thực & test `dht20.h/.c` (non-blocking ≥ `80 ms` bằng one-shot task hoặc sub-state, 0 `HAL_Delay`) + demo định kỳ ~2 s đọc DHT20 hiển thị nhiệt độ/độ ẩm lên LCD trên Scheduler. | **Trần Duy Tiến** | Võ Chí Cương | `tien` | `dht20.h/.c` + demo DHT20 in LCD trên Scheduler | Nhiệt độ & độ ẩm hiển thị đúng giá trị thực, cập nhật định kỳ ~2 s; xác nhận **0 dùng `HAL_Delay()`**. |
| **`P2-06`** | Merge `cuong` & `tien` vào `main`, kiểm toán `0 HAL_Delay()` và `0 HAL_*` ngoài module phụ trợ & `main.c`, hoàn tất checklist Bước 5 tại `tests/modules/README.md` (**Cổng G2 — hoàn tất Bước 5**). | **Cả 2** | Review chéo PR | `main` | Nhánh `main` đạt **Cổng G2**; checklist Bước 5 hoàn tất | Cả 5 module phụ trợ chạy ổn định trên Scheduler; build `0 errors`; hoàn thành 100% checklist Bước 5. |

---

### Giai đoạn 3 (`G3`): Thiết kế & Hiện thực 3 Máy trạng thái (FSM) + Tích hợp Hệ thống *(Bước 6 — Trọng tâm 30% + 20%)*

- **Mục tiêu & Cổng nghiệm thu (Phase Gate G3):**
  - Hoàn chỉnh bộ sơ đồ kiến trúc, sơ đồ chuyển chế độ, 3 FSM chi tiết, bố cục LCD và phân tích 5 điểm Mục 2.3 **trước khi lập trình**.
  - Hiện thực 3 module máy trạng thái (`fsm_automatic`, `fsm_manual`, `fsm_tuning`) hoàn toàn độc lập phần cứng (`0 HAL_*`).
  - Tích hợp trọn vẹn 3 FSM + `DHT20` + `LCD` trên Scheduler $O(1)$ và kiểm tra liên động mọi cung chuyển (**Cổng G3 — hoàn tất Bước 6**).
- **Phân bổ dùng mạch `XNUCLEO-F103RB`:**
  - Đầu `G3`: Làm việc chung để vẽ sơ đồ và chốt logic chuyển chế độ + bất biến an toàn.
  - Giữa `G3`: Cương chạy test `fsm_automatic` + `fsm_manual` trên mạch; Tiến hoàn thiện `fsm_tuning` + `lcd_update_task` cho 3 chế độ.
  - Cuối `G3`: Hai thành viên ngồi cùng nhau (**pair integration**) để ghép toàn hệ thống và kiểm tra liên động mọi cung chuyển trên mạch.

| Mã task | Nội dung công việc | Phụ trách chính | Phối hợp / Review | Nhánh Git | Sản phẩm đầu ra | Tiêu chí hoàn thành (DoD) |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **`P3-01`** | **Chốt thiết kế trước khi code:** Cương vẽ Hình 1.2 (khối 4 lớp), Hình 2.1 (FSM 3 chế độ), chốt Bảng 2.1 (5 nút) & viết phân tích 5 điểm Mục 2.3.1 trên `cuong`; Tiến vẽ bố cục LCD 3 chế độ, viết phân tích 2.3.2–2.3.3 & ràng buộc `T_Đỏ = T_Xanh + T_Vàng` trên `tien`. | **Cả 2** | Cả 2 cùng duyệt thiết kế | `cuong` / `tien` | Bộ sơ đồ & tài liệu thiết kế tại `design/diagrams/` | Trả lời đủ 5 điểm cho cả 3 cung chuyển; chốt bất biến không có lỗ hổng làm 2 tuyến cùng sáng đèn Xanh. |
| **`P3-02`** | Vẽ Hình 3.1 & 3.2; hiện thực `fsm_automatic.h/.c` (4 pha đối lập) và `fsm_manual.h/.c` (`0 HAL_*`, chuyển pha bằng nút nhấn, xử lý an toàn khi chuyển pha lúc đèn đang Vàng). | **Võ Chí Cương** | Trần Duy Tiến | `cuong` | `fsm_automatic.h/.c`, `fsm_manual.h/.c`, Hình 3.1 & 3.2 | `AUTOMATIC` đếm lùi chuẩn theo `time_*`; `MANUAL` chuyển pha an toàn; **0 lệnh `HAL_*`** trong `fsm_*.c`. |
| **`P3-03`** | Vẽ Hình 3.3; hiện thực `fsm_tuning.h/.c` (`0 HAL_*`, chọn đèn Đỏ/Xanh/Vàng, tăng/giảm `temp_*`, kiểm tra `T_Đỏ == T_Xanh + T_Vàng` & min/max, báo lỗi & giữ giá trị cũ nếu sai) và hoàn thiện `lcd_update_task()` cho cả 3 chế độ. | **Trần Duy Tiến** | Võ Chí Cương | `tien` | `fsm_tuning.h/.c`, cập nhật `lcd_update_task()`, Hình 3.3 | Chỉnh được thời gian 3 đèn; từ chối & cảnh báo rõ trên LCD nếu sai ràng buộc; giữ giá trị cũ nếu sai/hủy; **0 lệnh `HAL_*`**. |
| **`P3-04`** | Merge `cuong` & `tien` vào `main`, chạy tích hợp toàn hệ thống (3 FSM vào `fsm_run()` + `DHT20` + `LCD` trên Scheduler), kiểm tra liên động mọi cung chuyển `AUTOMATIC <-> MANUAL <-> TUNING` (**Cổng G3 — hoàn tất Bước 6**). | **Cả 2** | Cả 2 pair debugging | `main` | Hệ thống tích hợp hoàn chỉnh đạt **Cổng G3** trên `main` | Cả 3 chế độ, 5 nút nhấn, 2 tuyến đèn, `DHT20`, `LCD` chạy đồng bộ trên `SCH_Dispatch_Tasks()`; hoàn tất checklist Bước 6. |

---

### Giai đoạn 4 (`G4`): Kiểm thử Tổng thể, Hoàn thiện Báo cáo & Bảo vệ Demo *(Bước 7 — Trọng số 20%)*

- **Mục tiêu & Cổng nghiệm thu (Chốt nộp `v1.0-final`):**
  - Hoàn tất kiểm thử toàn hệ thống, ca biên và chạy bền dài hạn (burn-in ≥ 15–30 phút).
  - Hoàn thiện báo cáo Word đúng chuẩn `Template_Report_BTL_CO3009.docx` (tỷ lệ viết 50/50), sạch 100% `[Hướng dẫn]` màu xám, xuất `CO3009_Nhom<XX>_Report.pdf`.
  - Gộp mã nguồn cuối vào `main`, cập nhật `README.md`, gắn & push tag `v1.0-final`, quay video demo dự phòng (`demo/README.md`), nộp LMS đúng hạn và sẵn sàng bảo vệ trực tiếp.
- **Phân bổ dùng mạch `XNUCLEO-F103RB`:** Hai thành viên làm việc trực tiếp cùng nhau trên mạch để chạy burn-in ≥ 15–30 phút, test các tình huống biên, chụp ảnh Hình 1.1, quay video demo dự phòng và diễn tập Demo 5 bước.

| Mã task | Nội dung công việc | Phụ trách chính | Phối hợp / Review | Nhánh Git | Sản phẩm đầu ra | Tiêu chí hoàn thành (DoD) |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **`P4-01`** | Kiểm thử hệ thống, tình huống biên & chạy bền dài hạn (burn-in ≥ 15–30 phút); grep kiểm chứng `0 HAL_*` trong `fsm_*.c` và `0 HAL_Delay`; hoàn thiện `tests/system/README.md` (Tiến) và cập nhật `tests/hardware/README.md`, `tests/scheduler/README.md` (Cương), `tests/modules/README.md` (Tiến) đúng chủ sở hữu. | **Cả 2** | Review chéo biên bản test | `cuong` / `tien` | Bộ biên bản kiểm thử hoàn chỉnh tại `tests/` | 100% ca test Pass; hệ thống chạy bền không treo, không lệch nhịp, không bao giờ để 2 tuyến cùng đèn Xanh. |
| **`P4-02`** | Soạn thảo nội dung báo cáo 50/50 theo Mục 6; chụp ảnh phần cứng hoàn chỉnh (Hình 1.1) & xuất toàn bộ sơ đồ sắc nét (Hình 1.2, 2.1, 3.1–3.3) vào `report/figures/`. | **Cả 2** | Đọc chéo thuật ngữ & số liệu | `cuong` / `tien` | Bản thảo các chương báo cáo & bộ ảnh `report/figures/` | Đủ tất cả mục Chương 1–5; hình ảnh sắc nét, thống nhất tên trạng thái và nút nhấn với mã nguồn. |
| **`P4-03`** | Ghép bản thảo Word theo `Template_Report_BTL_CO3009.docx`, cập nhật Mục lục (`Update entire table`), **xóa sạch 100% `[Hướng dẫn]` màu xám**, điền commit hash 7 ký tự & tag `v1.0-final` vào Trang bìa, xuất `report/CO3009_Nhom<XX>_Report.pdf`. | **Trần Duy Tiến** *(biên tập & xuất)* | **Võ Chí Cương** *(rà soát cuối)* | `tien` | `report/CO3009_Nhom<XX>_Report.pdf` | File PDF đúng tên quy định; 0 chữ `[Hướng dẫn]` sót lại; Trang bìa khớp thông tin nhóm, 50%–50%, link GitHub & commit hash. |
| **`P4-04`** | **Cương** cập nhật hoàn chỉnh `README.md` (Mục 1, 6, 7) trên `cuong`, merge cuối `cuong` & `tien` vào `main`, gắn & push tag `v1.0-final` (`git push origin main --tags`); **Tiến** quay video demo dự phòng (`demo/README.md` trên `tien` trước merge cuối), kiểm tra lại PDF & link nộp LMS trước hạn. | **Võ Chí Cương** *(Git, `README.md`, tag)* & **Trần Duy Tiến** *(Video, LMS)* | Xác nhận chéo link & file nộp | `cuong` / `tien` → `main` | Tag `v1.0-final` trên `main`, `README.md` hoàn chỉnh, `demo/README.md` | Nộp đúng hạn `[hh:mm, dd/mm/yyyy]` trên LMS; kiểm tra tải lại PDF và clone repo ở thư mục mới build sạch ngay. |
| **`P4-05`** | Diễn tập Demo trực tiếp 5 bước trên `XNUCLEO-F103RB` và ôn vấn đáp chéo giữa 2 thành viên theo Mục 9. | **Cả 2** | Cả 2 cùng hỏi đáp chéo | `main` (`v1.0-final`) | Sẵn sàng demo & bảo vệ 100% | Cả 2 nắm vững phần của mình lẫn kiến thức chung cốt lõi (Scheduler $O(1)$, I2C non-blocking, FSM an toàn). |

---

## 6. Bảng phân công viết Báo cáo chi tiết (theo `Template_Report_BTL_CO3009.docx`)

> **Quy tắc chung:** Tổng khối lượng soạn thảo chia đều **50% – 50%** giữa **Võ Chí Cương** và **Trần Duy Tiến**. Sau khi ghép bản thảo, **Trần Duy Tiến** biên tập định dạng và xuất PDF, **Võ Chí Cương** rà soát kỹ thuật lần cuối trước khi nộp.

| Mục trong `Template_Report_BTL_CO3009.docx` | Người viết chính | Người duyệt chéo | Nguồn dữ liệu / Hình ảnh minh họa cần đính kèm |
| :--- | :---: | :---: | :--- |
| **Trang bìa & Mục lục** | **Tiến** *(định dạng, Mục lục)* | **Cương** *(gửi tag & commit hash)* | Thông tin nhóm 2 thành viên (50%–50%), link GitHub, `main / v1.0-final`, commit hash 7 ký tự đầu; cập nhật `Update entire table`. |
| **1.1 Tổng quan** *(kèm Hình 1.1)* | **Cương** | **Tiến** | Mô tả bài toán ngã tư 2 tuyến, mạch `XNUCLEO-F103RB`; ảnh chụp hệ thống phần cứng hoàn chỉnh (`report/figures/`). |
| **1.2 Các chức năng của hệ thống** | **Cương** | **Tiến** | Bảng tổng hợp 4 chức năng chính (Tự động, Bằng tay, Chỉnh thời gian, DHT20/LCD) + chức năng mở rộng (nếu có). |
| **1.3 Sơ đồ khối hệ thống** *(Hình 1.2)* | **Cương** | **Tiến** | Hình 1.2 thể hiện 4 lớp: Phần cứng (GPIO, I2C1, TIM2) → Driver/Module → Scheduler $O(1)$ → Máy trạng thái (FSM). |
| **2.1 Tổng quan các chế độ hoạt động** | **Cương** | **Tiến** | Trạng thái khởi động sau reset và Bảng 2.1 ánh xạ chức năng 5 nút nhấn (`D7–D10`, `PC13`) trong cả 3 chế độ. |
| **2.2 Máy trạng thái chuyển chế độ** *(Hình 2.1)* | **Cương** | **Tiến** | Hình 2.1 sơ đồ chuyển đổi giữa `AUTOMATIC`, `MANUAL`, `TUNING` + Bảng chuyển chế độ (sự kiện, hành động). |
| **2.3.1 Từ chế độ tự động sang chế độ bằng tay** | **Cương** | **Tiến** | Phân tích đủ 5 điểm: đèn 2 tuyến, software timer/scheduler, biến đếm, nội dung LCD, cơ chế chống 2 tuyến cùng Xanh. |
| **2.3.2 Từ chế độ bằng tay sang chế độ chỉnh thời gian** | **Tiến** | **Cương** | Phân tích đủ 5 điểm (lưu ý nạp giá trị hiện hành vào `temp_*`, đưa đèn về trạng thái an toàn/cảnh báo khi chỉnh). |
| **2.3.3 Từ chế độ chỉnh thời gian về chế độ tự động** | **Tiến** | **Cương** | Phân tích đủ 5 điểm + giải thích kiểm tra ràng buộc `T_Đỏ = T_Xanh + T_Vàng`, xử lý khi sai và nạp thời gian mới vào chu kỳ tự động. |
| **3.1 Kết nối phần cứng** | **Cương** *(GPIO, nút, `MX_GPIO_Init`)* & **Tiến** *(bảng tổ hợp đèn, địa chỉ I2C)* | Review chéo | Bảng tra chân `D3–D10`, `PA5`, `PC9`, `PC13`, khe `I2C1` (kèm địa chỉ 7-bit), bảng 4 tổ hợp màu đèn và trích đoạn `MX_GPIO_Init()`. |
| **3.2 Hiện thực scheduler** (`3.2.1`, `3.2.2`, `3.2.3`) | **Cương** | **Tiến** | `3.2.1` so sánh Array vs Linked List + `sTask`; `3.2.2` bảng độ phức tạp & code `SCH_Update` $O(1)$, `SCH_Add_Task`, `SCH_Dispatch_Tasks`; `3.2.3` bảng task & cách tính `PSC`/`ARR` cho tick 10 ms. |
| **3.3.1 Software Timer** | **Cương** | **Tiến** | API trong `software_timer.h`, giải thích `setTimer`, `timer_run` 10 ms và ý nghĩa từng kênh timer. |
| **3.3.2 Button** | **Cương** | **Tiến** | API trong `button.h`, cơ chế chống dội 10 ms nhiều mẫu liên tiếp, phát hiện nhấn đơn & nhấn giữ, xóa cờ. |
| **3.3.3 Module điều khiển đèn giao thông** | **Tiến** | **Cương** | API `traffic_init()`, `traffic_set(lane, color)` và ánh xạ bảng tổ hợp 2 tín hiệu ở Mục 3.1. |
| **3.3.4 DHT20 và LCD (I2C)** | **Tiến** | **Cương** | Địa chỉ 7-bit (`addr << 1`), trình tự đọc `DHT20` non-blocking ≥ 80 ms, công thức tính `T`/`RH`, các hàm hiển thị LCD + bảng API 5 module. |
| **3.4.1 Máy trạng thái chế độ tự động** *(Hình 3.1)* | **Cương** | **Tiến** | Hình 3.1 + bảng chuyển trạng thái chi tiết cho 2 tuyến và timeout. |
| **3.4.2 Máy trạng thái chế độ bằng tay** *(Hình 3.2)* | **Cương** | **Tiến** | Hình 3.2 + mô tả chuyển pha bằng nút nhấn và trạng thái an toàn. |
| **3.4.3 Máy trạng thái chế độ chỉnh thời gian** *(Hình 3.3)* | **Tiến** | **Cương** | Hình 3.3 + mô tả chọn đèn, tăng/giảm, xác nhận hợp lệ/từ chối và hiển thị LCD. |
| **3.5 Hiện thực máy trạng thái** | **Cương** *(Automatic/Manual + quy ước đặt tên)* & **Tiến** *(Tuning)* | Review chéo | Trích đoạn code `fsm_*.c`, chứng minh không chứa lệnh `HAL_*` và quy ước đặt tên file/hàm/biến. |
| **4.1 Kết quả đạt được** | **Cương** | **Tiến** | Bảng 7 tiêu chí đánh giá mức độ hoàn thành dựa trên kết quả chạy thực tế. |
| **4.2 Hạn chế và hướng phát triển** | **Tiến** | **Cương** | Phân tích khách quan các giới hạn hiện tại (ví dụ: mở rộng UART logging, đèn đi bộ, cảm biến lưu lượng) và hướng cải tiến. |
| **4.3 Phân công và đóng góp** | **Cả 2** | Cả 2 cùng đối chiếu | Mô tả chi tiết công việc của từng người, khớp **50% – 50%** với Trang bìa và ảnh/thống kê `git shortlog -sn`. |
| **5.1 Cấu trúc thư mục** | **Cương** | **Tiến** | Cây thư mục thực tế của repo (`firmware/Core/Inc/`, `firmware/Core/Src/`, `*.ioc`, `README.md`...). |
| **5.2 Build và nạp chương trình** | **Cương** | **Tiến** | Các bước clone, mở `firmware/` trong `STM32CubeIDE`, kiểm tra `NUCLEO-F103RB` + `SYS -> Debug: Serial Wire`, build & nạp. |
| **5.3 Hướng dẫn vận hành** | **Tiến** | **Cương** | Hướng dẫn thao tác từng nút nhấn từ khi cấp nguồn, chuyển 3 chế độ, chỉnh thời gian + **link video demo dự phòng**. |
| **Tài liệu tham khảo** | **Tiến** | **Cương** | Datasheet `STM32F103RB`, User Manual `XNUCLEO-F103RB`, Datasheet `DHT20`, `PCF8574` LCD I2C, tài liệu môn học CO3009 *(kèm biên tập hợp nhất & xuất PDF `CO3009_Nhom<XX>_Report.pdf`)*. |

### Lưu ý bắt buộc trước khi xuất PDF
- Rà soát toàn bộ tài liệu Word bằng phím tìm kiếm (`Ctrl + F` từ khóa `[Hướng dẫn]` và `TODO`) để **xóa sạch 100% các đoạn hướng dẫn màu xám** và placeholder chưa điền.
- Cập nhật lại Mục lục (`Update Field -> Update entire table`) sau khi đã xóa hết chữ hướng dẫn và căn chỉnh trang ngắt dòng sạch đẹp.
- Xuất file định dạng PDF và đặt đúng tên theo quy định Mục A4: **`CO3009_Nhom<XX>_Report.pdf`** (với `<XX>` là mã số nhóm chính thức).

---

## 7. Quy trình Git, Review chéo & Quy ước đồng bộ

### 7.1 Mô hình 2 nhánh cố định & 1 nhánh gốc `main` (Zero-Conflict Branching Model)

```text
main  <──(Pull Request + Review chéo)──  cuong   (Võ Chí Cương — toàn bộ dự án)
  ▲
  └─────(Pull Request + Review chéo)──  tien    (Trần Duy Tiến — toàn bộ dự án)
```

- **`main`:** Nhánh gốc tích hợp ổn định, đồng bộ sau mỗi cổng nghiệm thu giai đoạn (G1 → G4) và gắn tag nộp bài `v1.0-final` ở Bước 7; luôn ở trạng thái biên dịch sạch (`0 errors`).
- **`cuong`:** Nhánh làm việc cố định duy nhất của **Võ Chí Cương** cho toàn bộ dự án.
- **`tien`:** Nhánh làm việc cố định duy nhất của **Trần Duy Tiến** cho toàn bộ dự án.

### 7.2 Bảng 2 nhánh duy nhất & Phạm vi file sở hữu tuyệt đối

| Nhánh cố định | Thành viên sở hữu | Danh sách file mã nguồn & tài liệu thuộc quyền sở hữu DUY NHẤT | Mã task tương ứng (`G1`–`G4`) |
| :---: | :---: | :--- | :--- |
| **`cuong`** | **Võ Chí Cương** | • Khung CubeMX & cấu hình: `firmware/<ten-du-an>.ioc`, `Drivers/`, `Startup/`, `.project`, `.cproject`, `stm32f1xx_it.c`, `stm32f1xx_hal_msp.c`, `firmware/Core/Inc/main.h`, `firmware/Core/Src/main.c`<br>• Biến dùng chung: `firmware/Core/Inc/global.h`, `firmware/Core/Src/global.c`<br>• Lõi Scheduler $O(1)$: `firmware/Core/Inc/scheduler.h`, `firmware/Core/Src/scheduler.c`<br>• Thời gian & nút nhấn: `firmware/Core/Inc/software_timer.h`, `firmware/Core/Src/software_timer.c`, `firmware/Core/Inc/button.h`, `firmware/Core/Src/button.c`<br>• Máy trạng thái: `firmware/Core/Inc/fsm_automatic.h`, `firmware/Core/Src/fsm_automatic.c`, `firmware/Core/Inc/fsm_manual.h`, `firmware/Core/Src/fsm_manual.c`<br>• Tài liệu & test: `README.md`, `.gitignore`, `design/hardware/README.md`, `design/diagrams/` *(Hình 1.2, 2.1, 3.1, 3.2)*, `tests/hardware/README.md`, `tests/scheduler/README.md` | `P1-01`, `P1-03`, `P1-04`, `P1-05`, `P1-07`, `P2-01`, `P2-02`, `P3-01`, `P3-02`, `P4-01`, `P4-02`, `P4-04` *(cùng chốt/tích hợp trên `main` tại `P1-08`, `P2-06`, `P3-04`, `P4-05`)* |
| **`tien`** | **Trần Duy Tiến** | • Điều khiển đèn giao thông: `firmware/Core/Inc/traffic_light.h`, `firmware/Core/Src/traffic_light.c`<br>• Giao tiếp I2C & hiển thị: `firmware/Core/Inc/dht20.h`, `firmware/Core/Src/dht20.c`, `firmware/Core/Inc/lcd.h`, `firmware/Core/Src/lcd.c`<br>• Máy trạng thái chỉnh thời gian: `firmware/Core/Inc/fsm_tuning.h`, `firmware/Core/Src/fsm_tuning.c`<br>• Tài liệu, test & báo cáo: `docs/datasheets/*`, `design/diagrams/` *(Hình 3.3 & bố cục LCD)*, `tests/modules/README.md`, `tests/system/README.md`, `report/figures/*`, file Word báo cáo & `report/CO3009_Nhom<XX>_Report.pdf`, `demo/README.md` | `P1-02`, `P1-06`, `P1-08`, `P2-03`, `P2-04`, `P2-05`, `P3-01`, `P3-03`, `P4-01`, `P4-02`, `P4-03`, `P4-04` *(cùng chốt/tích hợp trên `main` tại `P2-06`, `P3-04`, `P4-05`)* |

### 7.3 Lệnh khởi tạo 1 lần, đồng bộ sau mỗi giai đoạn & chốt nộp bài

1. **Khởi tạo 1 lần duy nhất ở Giai đoạn 1 (G1):**
   - Võ Chí Cương tạo và đẩy nhánh `cuong`:
     ```bash
     git checkout -b cuong
     git push -u origin cuong
     ```
   - Trần Duy Tiến tạo và đẩy nhánh `tien`:
     ```bash
     git checkout -b tien
     git push -u origin tien
     ```
2. **Đồng bộ sau mỗi lần merge PR vào `main` (khuyến nghị chọn *Create a merge commit* khi merge PR từ nhánh `cuong`/`tien` vào `main` để giữ nguyên lịch sử author từng commit):**
   - Sau khi PR của người này được review chéo và merge vào `main`, thành viên còn lại đồng bộ về nhánh của mình trước khi tiếp tục làm việc:
     ```bash
     git checkout tien   # (hoặc: git checkout cuong)
     git pull origin main
     ```
3. **Chốt tag nộp bài Bước 7 (Võ Chí Cương thực hiện sau khi cả `cuong` và `tien` đã merge PR cuối cùng vào `main`):**
   ```bash
   git checkout main
   git pull origin main
   git tag v1.0-final
   git push origin main --tags
   ```
   Sau khi push, lấy 7 ký tự đầu của commit hash (`git rev-parse --short=7 HEAD`) để điền chính xác vào Trang bìa báo cáo trước khi **Trần Duy Tiến** xuất file PDF cuối cùng.

### 7.4 Quy ước Commit Message & Checklist duyệt Pull Request (PR)

- **Quy ước commit message:** `<module>: <hành động ngắn gọn bằng tiếng Anh kỹ thuật>`
  - Ví dụ hợp lệ:
    - `"cubemx: init NUCLEO-F103RB with Serial Wire and 10ms TIM2"`
    - `"scheduler: add one-shot task support"`
    - `"button: implement 10ms debounce and long press"`
    - `"traffic_light: map 4 signal combinations for 2 lanes"`
    - `"dht20: implement non-blocking 80ms state read"`
    - `"fsm_tuning: validate red equals green plus amber"`
- **Checklist bắt buộc trước khi người review bấm Approve & Merge PR vào `main`:**
  1. **Đúng quyền sở hữu file:** Chỉ sửa các file thuộc quyền sở hữu của nhánh mình (`cuong` hoặc `tien` theo Bảng 7.2), không sửa chéo file của thành viên còn lại.
  2. Dự án build trên `STM32CubeIDE` đạt `0 errors` (không làm hỏng đường dẫn `.project`/`.ioc`).
  3. Không có `HAL_Delay()` (từ Bước 4 trở đi).
  4. Không có bất kỳ hàm `HAL_*` nào trong `fsm_automatic.c`, `fsm_manual.c`, `fsm_tuning.c`.
  5. Tuân thủ quy ước đặt tên file (`snake_case`) và tên hàm (`<module>_<hành_động>()`).
  6. Đã được kiểm thử thực tế trên mạch hoặc có nhật ký/bằng chứng test đi kèm.
  7. Không tự ý thay đổi chữ ký API ở Mục 4 làm gãy code của thành viên còn lại.

---

## 8. Quản lý rủi ro kỹ thuật & Phương án xử lý (liên kết Mục B8 đặc tả)

| STT | Rủi ro / Hiện tượng có thể gặp | Mức độ | Biện pháp phòng ngừa chủ động | Phương án khắc phục khi xảy ra | Người theo dõi |
| :---: | :--- | :---: | :--- | :--- | :---: |
| **1** | **Khóa mạch nạp sau lần nạp đầu tiên** *(nạp được 1 lần rồi báo mất kết nối ST-Link/SWD)* | **Rất cao** | Chỉ **Cương** được mở `.ioc`; bắt buộc tạo dự án từ **Board Selector (`NUCLEO-F103RB`)** và kiểm tra `Pinout & Configuration -> System Core -> SYS -> Debug: Serial Wire` trước mỗi lần sinh code `.ioc`. | Thực hiện lại đúng 2 bước chọn `NUCLEO-F103RB` + `SYS -> Debug: Serial Wire`, build lại và làm theo video khôi phục tại mục 2.3 đặc tả: [https://www.youtube.com/watch?v=qxaW6FMiVWQ](https://www.youtube.com/watch?v=qxaW6FMiVWQ); nếu vẫn lỗi thì liên hệ ngay GVHD. | **Cương** |
| **2** | **Đọc `DHT20` gây chặn (blocking) toàn hệ thống** nếu dùng `HAL_Delay(80)` trong task | **Cao** | Cấm tuyệt đối `HAL_Delay()` trong `dht20.c`; tách quá trình đọc thành 2 pha (gửi lệnh kích đo `0xAC` → đợi ≥ `80 ms` bằng **one-shot task** hoặc biến đếm state machine nhỏ rồi mới đọc I2C). | Kiểm tra bằng công cụ tìm kiếm toàn bộ `firmware/Core/Src/` để phát hiện và loại bỏ mọi `HAL_Delay`; chuyển sang one-shot delay 90 ms trên Scheduler. | **Tiến** |
| **3** | **Hai tuyến đèn cùng sáng đèn Xanh** khi chuyển chế độ đột ngột *(đặc biệt lúc đèn đang Vàng)* | **Rất cao** | Thiết kế bất biến an toàn trong Mục 2.3: mọi hàm chuyển vào `MANUAL` hoặc `TUNING` đều ép đặt cặp trạng thái hợp lệ cố định (ví dụ `MAN_RED1_GREEN2` hoặc `TUNING` nhấp nháy Vàng/Tắt toàn bộ) và chỉ dùng `fsm_automatic` theo 4 pha đối lập. | Kiểm tra từng nhánh `switch-case` và điều kiện chuyển chế độ; chạy test kịch bản bấm chuyển chế độ liên tục ngay tại pha Vàng để xác minh không bao giờ xảy ra `GREEN1 + GREEN2`. | **Cương** |
| **4** | **Nhập thời gian không hợp lệ ở chế độ `TUNING`** *(ví dụ `T_Đỏ ≠ T_Xanh + T_Vàng` hoặc vượt giới hạn)* | **Trung bình** | Tách bộ biến chỉnh tạm (`temp_red`, `temp_green`, `temp_amber`) khỏi bộ chạy thật (`time_*`); quy định rõ giới hạn min/max (ví dụ `1–99 s`) và chỉ cho phép lưu khi `temp_red == temp_green + temp_amber`. | Nếu vi phạm ràng buộc khi nhấn xác nhận, giữ nguyên bộ `time_*` cũ, bật thông báo lỗi trên LCD (tự tắt sau 2 s bằng one-shot task) để người dùng chỉnh lại. | **Tiến** |
| **5** | **Task không chạy, chạy sai chu kỳ hoặc hệ thống treo sau thời gian dài** | **Cao** | Tính đúng `PSC` & `ARR` theo `f_TIM` thực tế để ra tick `10 ms`; gọi `HAL_TIM_Base_Start_IT(&htim2)` và bật ngắt `TIM2` trong NVIC; kiểm tra giới hạn `SCH_MAX_TASKS` khi thêm task và xóa task đúng cách. | Rà soát `MX_TIM2_Init()`, kiểm tra breakpoint trong `SCH_Update()`; kiểm tra xem có task nào gọi `SCH_Add_Task` lặp lại vô hạn mà không xóa hay tràn mảng task không. | **Cương** |
| **6** | **Nhấn nút 1 lần nhận nhiều lần; LCD không hiển thị hoặc đèn hiển thị sai màu** *(Mục B8)* | **Trung bình** | Cương cài debounce nhiều chu kỳ 10 ms + xóa cờ trong `button.c`; Tiến lưu đúng bảng 4 tổ hợp đèn Bước 3.2 trong `traffic_light.c` và địa chỉ I2C 7-bit Bước 3.4 (`addr << 1`) trong `lcd.c`. | - Dội nút: kiểm tra reset cờ sau `isButtonPressed()`.<br>- LCD không hiện: chạy lại `dht20_i2c_scan()`, kiểm tra dịch trái 1 bit `addr << 1` và biến trở tương phản.<br>- Sai màu đèn: đối chiếu lại bảng tổ hợp trong `traffic_light.c` với thứ tự `TL1_A/B`, `TL2_A/B`. | **Cả 2** |
| **7** | **Xung đột Git hoặc sinh đè code `.ioc` khi làm việc song song** | **Thấp** *(đã phòng ngừa triệt để)* | Áp dụng mô hình **2 nhánh cố định (`cuong`, `tien`) + 1 file code – 1 chủ sở hữu tuyệt đối**, độc quyền `.ioc`/`main.c`/`global.h` cho Cương và cơ chế **Zero-Conflict Hook** cho Tiến nên gần như triệt tiêu hoàn toàn conflict và nguy cơ mất `Serial Wire`. | Nếu PR báo chạm file ngoài quyền sở hữu, không ép merge; giữ nguyên bản của chủ sở hữu file đó và đồng bộ lại qua `git pull origin main`. | **Cương** |
| **8** | **Xung đột thời gian sử dụng phần cứng khi chỉ có 1 mạch `XNUCLEO-F103RB`** | **Trung bình** | Tuân thủ lịch bàn giao mạch theo ca ở Mục 2.2; người không giữ mạch tập trung viết driver khung, tài liệu thiết kế, báo cáo và test case. | Nếu phát sinh vướng mắc đột xuất trên mạch, linh hoạt chuyển sang pair debugging trực tiếp giữa 2 thành viên. | **Cả 2** |
| **9** | **Lịch sử commit mất cân đối giữa 2 thành viên** *(lệch khỏi 50% – 50%)* | **Thấp** | Mỗi người luôn commit bằng tài khoản GitHub cá nhân trên nhánh riêng (`cuong` / `tien`) cho đúng file ở Mục 2.1; kiểm tra `git shortlog -sn --all` sau mỗi cổng nghiệm thu giai đoạn (G1 → G4). | Điều phối lại các task viết báo cáo, test biên hoặc tinh chỉnh tài liệu cho thành viên ít commit hơn để cân bằng thực chất trước Giai đoạn 4 (G4). | **Cương** |

---

## 9. Kế hoạch Demo & Phân vai vấn đáp

### 9.1 Kiểm tra chuẩn bị trước buổi Demo (Checklist T-1 giờ)

1. Kiểm tra chắc chắn mạch `XNUCLEO-F103RB` đã được nạp bản firmware mới nhất từ nhánh **`main` tại tag `v1.0-final`**.
2. Kiểm tra vật lý toàn bộ dây cắm: 2 module đèn (`D3–D4`, `D5–D6`), 2 module nút nhấn (`D7–D8`, `D9–D10`), `DHT20` và `LCD I2C` trên khe màu đỏ cắm chặt, không lỏng tiếp xúc.
3. Chuẩn bị sẵn laptop có mở `STM32CubeIDE` (để mở nhanh `.ioc`, `scheduler.c`, `fsm_*.c` nếu giảng viên yêu cầu xem code), bản PDF `CO3009_Nhom<XX>_Report.pdf` và video demo dự phòng.

### 9.2 Kịch bản Demo trực tiếp 5 bước (Phân vai rõ ràng)

| Bước | Nội dung trình diễn trên mạch | Người thao tác & Thuyết minh chính | Điểm nhấn kỹ thuật cần thể hiện |
| :---: | :--- | :---: | :--- |
| **Bước 1** | **Khởi động & Chế độ Tự động (`AUTOMATIC`)** | **Võ Chí Cương** | Cấp nguồn/reset mạch: chứng minh trạng thái khởi động an toàn, 2 tuyến đèn chạy luân phiên đúng chu kỳ mặc định, LCD hiển thị chế độ `AUTOMATIC`, đếm lùi và nhiệt độ/độ ẩm từ `DHT20`. |
| **Bước 2** | **Chế độ Bằng tay (`MANUAL`) & An toàn chuyển chế độ** | **Võ Chí Cương** | Nhấn chuyển từ `AUTOMATIC` sang `MANUAL` (đặc biệt thao tác ngay lúc đèn đang **Vàng**), điều khiển chuyển pha 2 tuyến bằng nút nhấn, chỉ rõ hệ thống không bao giờ để 2 tuyến cùng sáng Xanh. |
| **Bước 3** | **Chế độ Chỉnh thời gian (`TUNING`) & Kiểm tra hợp lệ** | **Trần Duy Tiến** | Chuyển sang `TUNING`, chọn đèn Đỏ/Xanh/Vàng, minh họa 2 trường hợp: (1) nhập bộ số **sai ràng buộc** `T_Đỏ ≠ T_Xanh + T_Vàng` để chứng minh hệ thống từ chối/báo lỗi; (2) nhập bộ số **hợp lệ**, xác nhận và chuyển về `AUTOMATIC` cho thấy đèn chạy ngay theo chu kỳ mới. |
| **Bước 4** | **Giám sát môi trường `DHT20` + `LCD` & Độ phản hồi hệ thống** | **Trần Duy Tiến** | Tác động nhẹ (thổi/che tay vào `DHT20`) để thấy nhiệt độ/độ ẩm trên LCD thay đổi sau ~2 s mà đèn giao thông và nút nhấn vẫn phản hồi tức thời (chứng minh non-blocking không `HAL_Delay`). |
| **Bước 5** | **Chứng minh kiến trúc mã nguồn trên `STM32CubeIDE`** | **Cương & Tiến** *(song song)* | Mở nhanh `scheduler.c` (chỉ ra `SCH_Update` $O(1)$ và one-shot task) và mở `fsm_*.c` (chứng minh 0 lệnh `HAL_*` bên trong máy trạng thái). |

### 9.3 Câu hỏi vấn đáp trọng tâm & Kiến thức chung bắt buộc cả 2 thành viên phải nắm

**A. Kiến thức chung bắt buộc (cả Cương và Tiến đều phải trả lời được):**
1. Giải thích vì sao chọn **Board Selector `NUCLEO-F103RB`** và bật **`SYS -> Debug: Serial Wire`**, hậu quả nếu quên và cách khôi phục?
2. Giải thích cơ chế hoạt động của **Scheduler $O(1)$**: tại sao dùng `Delay` tương đối, tại sao `SCH_Update()` chỉ tốn $O(1)$ trong ngắt `TIM2` 10 ms, và **one-shot task (`Period == 0`)** vận hành như thế nào?
3. Phân tích **5 điểm trọng tâm khi chuyển giữa 3 chế độ lớn** (trạng thái đèn 2 tuyến, timer/task, biến đếm, LCD, đảm bảo không bao giờ 2 tuyến cùng đèn Xanh).
4. Chứng minh sự **tách lớp phần cứng/phần mềm**: lớp nào được phép gọi `HAL_*`, lớp nào bị cấm tuyệt đối?

**B. Câu hỏi chuyên sâu theo mảng phụ trách:**
- **Dành cho Võ Chí Cương:**
  - Phân tích ưu/nhược điểm giữa Array và Linked List khi cài đặt Scheduler trên STM32F103RB.
  - Cách tính `PSC` và `ARR` từ xung nhịp `f_TIM` thực tế để đạt chu kỳ ngắt đúng `10 ms`.
  - Cơ chế chống dội (`debounce`) nhiều mẫu trong `button.c` và cách phân biệt nhấn đơn với nhấn giữ (`isButtonLongPressed`).
  - Xử lý chuyển tiếp khi người dùng chuyển từ `AUTOMATIC` (đang ở pha Vàng) sang `MANUAL`.
- **Dành cho Trần Duy Tiến:**
  - Bảng 4 tổ hợp tín hiệu `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)` của 2 module đèn giao thông và cách ánh xạ trong `traffic_light.c` (`traffic_set(lane, color)`).
  - Địa chỉ I2C 7-bit của `DHT20` và `LCD` tìm được qua scan là bao nhiêu; vì sao phải dịch trái 1 bit (`addr << 1`) khi gọi API `HAL_I2C_*`?
  - Trình tự đọc dữ liệu `DHT20` theo datasheet và cách cài đặt chờ ≥ `80 ms` không dùng `HAL_Delay()` để không làm đứng đèn giao thông.
  - Quy tắc ràng buộc thời gian `T_Đỏ = T_Xanh + T_Vàng` trong `fsm_tuning` và cách khôi phục giá trị an toàn nếu người dùng nhập sai hoặc thoát ngang.

---

## 10. Bảng theo dõi tiến độ tổng hợp (Checklist nghiệm thu theo Bước 1–7)

> Đánh dấu `[x]` khi hoàn thành và đã qua review/kiểm chứng trên mạch hoặc repo.

### Bước 1. Lập nhóm và tạo repository GitHub
- [ ] Repo GitHub đã tạo với nhánh `main`, `cuong`, `tien`, đủ 2 thành viên (`Võ Chí Cương`, `Trần Duy Tiến`) làm collaborator, có `.gitignore` và `README.md` — *(Phụ trách: **Võ Chí Cương**)*
- [ ] Đã đăng ký nhóm (2 thành viên), MSSV và link GitHub trên LMS đúng hạn — *(Phụ trách: **Võ Chí Cương**)*
- [ ] Nhóm đã thống nhất quy ước đặt tên (`snake_case`, `<module>_<hành_động>()`) và nguyên tắc 1 file code – 1 chủ sở hữu (50%–50%) — *(Phụ trách: **Cương & Tiến**)*

### Bước 2. Tìm hiểu phần cứng và tạo dự án STM32CubeIDE
- [ ] Bộ datasheet & schematic đã lưu đầy đủ trong `docs/datasheets/` — *(Phụ trách: **Trần Duy Tiến**)*
- [ ] Dự án trong `firmware/` tạo từ Board Selector **`NUCLEO-F103RB`**, cấu hình **`SYS -> Debug: Serial Wire`** và chèn sẵn hook cho Tiến trong `main.c` — *(Phụ trách: **Võ Chí Cương**)*
- [ ] Bảng tra chân `D3–D10`, `PA5`, `PC9`, `PC13`, khe `I2C1` đã hoàn thiện tại `design/hardware/README.md` — *(Phụ trách: **Võ Chí Cương** tổng hợp từ tra cứu của **Cương & Tiến**)*
- [ ] GPIO, `I2C1`, `TIM2` (`10 ms` + NVIC) đã cấu hình; dự án build `0 errors` và đã merge từ `cuong` vào `main` — *(Phụ trách: **Võ Chí Cương**)*

### Bước 3. Kiểm thử phần cứng
- [ ] LED `PA5` nháy đúng `500 ms`, nạp lại chương trình nhiều lần liên tiếp không lỗi SWD — *(Phụ trách: **Võ Chí Cương**)*
- [ ] Bảng 4 tổ hợp tín hiệu đèn (`0,0`, `0,1`, `1,0`, `1,1`) đã xác định chính xác cho cả 2 module đèn (`D3–D4`, `D5–D6`) qua hook `traffic_test_combinations()` — *(Phụ trách: **Trần Duy Tiến**)*
- [ ] Đã xác định mức logic khi nhấn của cả 4 nút (`D7–D10`) và nút `USER` (`PC13`) — *(Phụ trách: **Võ Chí Cương**)*
- [ ] Quét I2C qua hook `dht20_i2c_scan()` thấy đủ **2 thiết bị**; đã ghi lại địa chỉ 7-bit của `DHT20` và `LCD` — *(Phụ trách: **Trần Duy Tiến**)*

### Bước 4. Hiện thực scheduler $O(1)$
- [ ] Hai LED (`PA5` 500 ms, `PC9` 1000 ms) nháy đúng chu kỳ khi chạy đồng thời, không còn `HAL_Delay()` — *(Phụ trách: **Võ Chí Cương**)*
- [ ] One-shot task (`Period == 0`, ví dụ 3 s) chạy đúng 1 lần và tự xóa khỏi danh sách — *(Phụ trách: **Võ Chí Cương**)*
- [ ] `SCH_Delete_Task` xóa được task bất kỳ mà các task còn lại vẫn chạy đúng thời điểm — *(Phụ trách: **Trần Duy Tiến** kiểm thử & gửi kết quả)*
- [ ] Đã kiểm thử chèn task với nhiều giá trị `Delay` khác nhau (đầu, giữa, cuối danh sách) và đạt Mốc kiểm tra tiến độ giữa kỳ trên `main` — *(Phụ trách: **Trần Duy Tiến** & **Võ Chí Cương**)*

### Bước 5. Hiện thực các module phụ trợ
- [ ] `software_timer.h/.c` và `global.h/.c` hoạt động chính xác trên tick `10 ms` — *(Phụ trách: **Võ Chí Cương**)*
- [ ] `button.h/.c` chống dội ổn định, nhấn nút không bị nhận nhiều lần, hỗ trợ nhấn giữ — *(Phụ trách: **Võ Chí Cương**)*
- [ ] `traffic_light.h/.c` điều khiển chuẩn 4 trạng thái cho từng tuyến qua `traffic_set()` — *(Phụ trách: **Trần Duy Tiến**)*
- [ ] `lcd.h/.c` hiển thị rõ nét chuỗi/số không nhấp nháy với đúng địa chỉ `addr << 1` — *(Phụ trách: **Trần Duy Tiến**)*
- [ ] `dht20.h/.c` đọc nhiệt độ, độ ẩm non-blocking (0 `HAL_Delay`) và cập nhật định kỳ ~2 s lên LCD — *(Phụ trách: **Trần Duy Tiến**)*
- [ ] Kiểm toán sau khi merge `cuong` & `tien` vào `main`: xác nhận không còn lệnh `HAL_*` nào nằm ngoài các module phụ trợ và `main.c` — *(Phụ trách: **Cương & Tiến**)*

### Bước 6. Thiết kế và hiện thực máy trạng thái
- [ ] Sơ đồ khối (Hình 1.2), sơ đồ chuyển chế độ (Hình 2.1), 3 FSM chi tiết (Hình 3.1–3.3), bố cục LCD và phân tích 5 điểm Mục 2.3 đã vẽ/viết xong trước khi code — *(Phụ trách: **Cương & Tiến**)*
- [ ] `fsm_automatic.h/.c` và `fsm_manual.h/.c` chạy đúng thiết kế, chuyển pha an toàn — *(Phụ trách: **Võ Chí Cương**)*
- [ ] `fsm_tuning.h/.c` và bố cục LCD 3 chế độ chạy đúng, kiểm tra hợp lệ `T_Đỏ = T_Xanh + T_Vàng` — *(Phụ trách: **Trần Duy Tiến**)*
- [ ] Hệ thống sau khi merge vào `main` chạy đủ 3 chế độ, chuyển chế độ đúng thiết kế và **0 lệnh `HAL_*`** trong các file `fsm_*.c` — *(Phụ trách: **Cương & Tiến**)*
- [ ] Đã kiểm thử các tình huống biên: nhấn nút liên tục, chuyển chế độ đúng lúc đèn đang Vàng, nhập thời gian không hợp lệ — *(Phụ trách: **Cương & Tiến**)*

### Bước 7. Kiểm thử tổng thể, viết báo cáo và nộp bài
- [ ] Chạy kiểm thử ổn định liên tục (burn-in ≥ 15–30 phút) không lỗi, không treo, không 2 tuyến cùng Xanh — *(Phụ trách: **Võ Chí Cương**)*
- [ ] Hoàn thiện báo cáo 50%–50%, xóa sạch chữ `[Hướng dẫn]` màu xám, cập nhật Mục lục và xuất đúng tên `CO3009_Nhom<XX>_Report.pdf` — *(Phụ trách: **Trần Duy Tiến**)*
- [ ] Cập nhật đầy đủ `README.md`, merge `cuong` & `tien` vào `main`, gắn tag `v1.0-final`, đẩy lên GitHub (`git push origin main --tags`) và điền commit hash 7 ký tự vào báo cáo — *(Phụ trách: **Võ Chí Cương**)*
- [ ] Quay video demo dự phòng (`demo/README.md`), nộp báo cáo PDF & link GitHub trên LMS trước hạn — *(Phụ trách: **Trần Duy Tiến**)*
- [ ] Hoàn tất diễn tập và sẵn sàng Demo trực tiếp + Vấn đáp trên mạch `XNUCLEO-F103RB` — *(Phụ trách: **Cương & Tiến**)*
