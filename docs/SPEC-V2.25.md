# Personal Planner V2.25 – Multi-Day Task Management

- Tách kết quả phiên, kết quả theo ngày và kết quả toàn bộ công việc.
- Công việc nhiều ngày hỗ trợ nhiều phiên; không bắt buộc chia đều thời lượng.
- Hoàn thành toàn bộ trước hạn: loại bỏ lịch chưa thực hiện, giữ lịch sử.
- Bổ sung taskDailyRecords trong snapshot JSON; giữ APP_ID và cấu hình Supabase hiện có.
- Calendar tháng/tuần giữ hiển thị gọn của V2.24.1.
- Trước khi nâng cấp: xuất JSON, tránh dùng đồng thời phiên bản cũ và mới trên các thiết bị.
- Đã kiểm tra 36 phép kiểm tra tự động trên Chromium với dữ liệu mẫu và lưu trữ giả lập; chưa xác minh Supabase thật, thao tác đầy đủ trên trình duyệt hoặc đồng bộ giữa thiết bị.

## Quy tắc

- Phiên hoàn thành không tự hoàn thành ngày hoặc đầu ra.
- Hoàn thành ngày không tự hoàn thành đầu ra.
- Hoàn thành đầu ra do người dùng xác nhận; không phụ thuộc số phút hoặc ngày đã thực hiện.
- Công việc một ngày giữ quy tắc một lịch. Công việc đã có dữ liệu nhiều ngày tiếp tục được quản lý theo mô hình mới để bảo toàn lịch sử.
- Tổng thời lượng của công việc nhiều ngày không phải khối lượng riêng mỗi ngày.
- Bản ghi ngày gộp theo taskId và date; xung đột khi gộp được báo lỗi thay vì tự ghi đè.
