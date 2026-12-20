# Kiểm thử Bộ lập lịch $O(1)$ — Bước 4 (`tests/scheduler/`)

Thư mục này chứa kịch bản kiểm chứng độ chính xác định thời, độ phức tạp $O(1)$ của `SCH_Update()` và cơ chế quản lý tác vụ của `scheduler.c` (Bước 4.2).

---

## 1. Kịch bản kiểm thử bắt buộc (Tick Timer = `10 ms`)

1. **Chạy song song nhiều tác vụ định kỳ khác chu kỳ:**
   - Đăng ký task nháy LED `PA5` chu kỳ `500 ms` (`Period = 50` tick).
   - Đăng ký task nháy LED `PC9` chu kỳ `1000 ms` (`Period = 100` tick).
   - **Kỳ vọng:** Hai LED nháy độc lập, đúng nhịp `0,5 s` và `1 s` mà không làm trễ nhau.

2. **Kiểm chứng One-shot Task (`Period == 0`):**
   - Đăng ký một tác vụ có `Delay = 300` tick (`3 giây`) và `Period = 0` (ví dụ bật LED hoặc đảo trạng thái chỉ 1 lần).
   - **Kỳ vọng:** Sau đúng `3 giây`, tác vụ thực thi **duy nhất 1 lần** và tự động bị xóa khỏi hàng đợi scheduler, không lặp lại ở giây thứ 6.

3. **Kiểm chứng hàm `SCH_Delete_Task()`:**
   - Thêm nhiều tác vụ đồng thời, sau đó gọi `SCH_Delete_Task(TaskID)` để xóa một tác vụ bất kỳ (ở đầu, giữa hoặc cuối danh sách).
   - **Kỳ vọng:** Tác vụ bị xóa ngừng thực thi; **Delay tương đối** của các tác vụ còn lại được cộng bù chính xác nên các tác vụ còn lại vẫn chạy đúng thời điểm ban đầu.

4. **Kiểm chứng chèn tác vụ với nhiều giá trị `Delay` khác nhau:**
   - Thử nghiệm thêm các tác vụ mới có `Delay` nhỏ hơn phần tử đầu (chèn đầu), nằm giữa hai phần tử (chèn giữa) và lớn hơn phần tử cuối (chèn cuối), kể cả trường hợp `Delay == 0` (chạy ngay ở lần dispatch kế tiếp).
   - **Kỳ vọng:** Danh sách luôn duy trì thứ tự tăng dần theo tổng thời gian chờ, không bị lệch tích lũy.

5. **Kiểm chứng ổn định bộ nhớ & không còn `HAL_Delay()`:**
   - Kiểm tra toàn bộ `main.c` và `scheduler.c` không còn bất kỳ lời gọi `HAL_Delay()`.
   - Cho mạch chạy liên tục tối thiểu vài phút để xác nhận không tràn mảng `SCH_tasks_G` (hoặc không rò rỉ bộ nhớ nếu dùng Linked List).

---

## 2. Checklist hoàn thành Bước 4

- [ ] Ngắt Timer tạo nhịp chuẩn `10 ms` (đo kiểm thực tế đúng chu kỳ LED `500 ms` / `1000 ms`).
- [ ] `SCH_Update()` đạt độ phức tạp $O(1)$ (chỉ xử lý phần tử đầu danh sách).
- [ ] Hai LED `PA5` (`500 ms`) và `PC9` (`1000 ms`) chạy đồng thời chính xác.
- [ ] One-shot task (`Period = 0`, `Delay = 300` tick = `3 s`) chạy đúng 1 lần và tự xóa.
- [ ] `SCH_Delete_Task()` xóa đúng task ở các vị trí đầu/giữa/cuối mà không làm sai lệch thời điểm các task còn lại.
- [ ] Không tràn mảng/rò rỉ bộ nhớ và đã loại bỏ hoàn toàn `HAL_Delay()`.
