# BÁO CÁO BÀI TẬP LỚN: KIỂM THỬ PHẦN MỀM

## BÀI 1: KIỂM THỬ HIỆU NĂNG VỚI CÔNG CỤ APACHE JMETER

### 1. Môi trường và Đối tượng kiểm thử
* **Công cụ sử dụng:** Apache JMeter 5.6.3 (Yêu cầu Java 8+)
* **Trang web kiểm thử:** `https://blazedemo.com`

### 2. Kịch bản kiểm thử (Test Scenario)
Hệ thống được thiết lập giả lập mức tải cơ bản với các thông số sau:
* **Số lượng người dùng giả lập (Number of Threads):** 10 users.
* **Thời gian tăng tải (Ramp-up Period):** 5 giây.
* **Số vòng lặp (Loop Count):** 1 lần.

### 3. Hình ảnh minh họa kết quả thực hiện

* **Cấu hình Thread Group trong JMeter:**
  Mô tả: Thiết lập số lượng người dùng và thời gian chạy giả lập.
  ![Cấu hình Thread Group](63ad46eb-6ddc-4f67-a69a-5a3a2ad898ec.jpg)

* **Kết quả chi tiết các lượt chạy (View Results Tree):**
  Mô tả: Tất cả 10 yêu cầu gửi đi đều được xử lý thành công (hiển thị màu xanh).
  ![Kết quả View Results Tree](7fb33403-7ae9-4922-bac9-0f3cd2d636ed.jpg)

* **Bảng thống kê hiệu năng (Summary Report):**
  Mô tả: Thống kê thời gian phản hồi, dung lượng và tỷ lệ lỗi của hệ thống dưới mức tải.
  ![Bảng thống kê Summary Report](b7a75725-4c4d-4988-ae48-557b21085c88.jpg)

### 4. Nhận xét kết quả kiểm thử
* Hệ thống phản hồi rất tốt dưới mức tải 10 người dùng cùng lúc.
* Tỷ lệ lỗi (Error %): **0.00%** (Không có request nào bị thất bại).
* Thời gian phản hồi trung bình (Average Response Time) ổn định, hệ thống hoạt động bình thường, đáp ứng đúng mục tiêu kịch bản.
