# Personal Planner V2.25 – Multi-Day Task Management

- Tách kết quả phiên, kết quả theo ngày và kết quả toàn bộ công việc.
- Công việc nhiều ngày hỗ trợ nhiều phiên; không bắt buộc chia đều thời lượng.
- Hoàn thành toàn bộ trước hạn: loại bỏ lịch chưa thực hiện, giữ lịch sử.
- Bổ sung taskDailyRecords trong snapshot JSON; giữ APP_ID và cấu hình Supabase hiện có.
- Calendar tháng/tuần giữ hiển thị gọn của V2.24.1.
- Trước khi nâng cấp: xuất JSON, tránh dùng đồng thời phiên bản cũ và mới trên các thiết bị.
- Đã kiểm tra 36 phép kiểm tra tự động trên Chromium với dữ liệu mẫu và lưu trữ giả lập; chưa xác minh Supabase thật, thao tác đầy đủ trên trình duyệt hoặc đồng bộ giữa thiết bị.

# V2.24.1 – Compact Calendar

- Tháng/Tuần: tên công việc dự kiến một dòng, dấu … nếu dài; không hiện thời lượng hoặc nút thao tác. Giữ giới hạn mục và nút xem thêm.
- Ngày: khung dự kiến thu gọn/mở rộng, thời lượng, checkbox, Xếp giờ, tổng và còn lại.
- Giữ nguyên nguồn dữ liệu, bộ lọc, cơ chế lưu và đồng bộ.

# V2.24 — Unified Calendar

- Thêm chỉ báo dự kiến trong lịch năm, thẻ trong lịch tháng, hàng riêng trên lưới giờ tuần/ngày.
- Checkbox hoàn thành, mở công việc gốc, xếp giờ theo ngày được chọn.
- Bộ lọc đã xếp giờ, dự kiến, hoàn thành; giữ bộ lọc phạm vi.
- Tổng thời lượng duy nhất trong phạm vi, không tạo dữ liệu trùng.
- Giữ nguyên Timeline theo giờ và schema đồng bộ.

# V2.23 — Flexible Daily Planning
- Thêm khung Công việc dự kiến dưới Danh sách công việc; lấy công việc lá có ngày phù hợp và chưa có lịch hiện hành từ db.tasks.
- Tái sử dụng giao diện dòng phiên, breadcrumb và mô tả; chỉ có checkbox hoàn thành và Xếp giờ, không tạo giờ thực tế giả định.
- Xếp giờ với ngày đang xem, thời lượng gốc; Tổng quan, tổng kết ngày, Calendar, phân bổ và báo cáo lấy dữ liệu hiện hành.
- Giữ schema, khóa lưu, ID ứng dụng và RPC đồng bộ; không cần migration.
- Kiểm thử Chromium với dữ liệu và đồng bộ giả lập; chưa kiểm thử Supabase thật.

# V2.22 — Dashboard Optimization
- Tổng quan chỉ tóm tắt phiên hôm nay, cùng phạm vi phiên hiện hành với Daily; không đếm lịch sử.
- Bỏ danh sách phiên, cảnh báo phiên, thống kê chi tiết, nhật ký hôm nay và công cụ lập lịch trùng lặp khỏi Tổng quan.
- Giữ mục tiêu, quá hạn chót, thao tác nhanh. Nút mở Daily luôn chuyển đến hôm nay và lọc tất cả.
- Không thay đổi dữ liệu, nghiệp vụ hoặc giao diện Daily.

# V2.21.1 — Daily Focus UI
- Tab Công việc hằng ngày mặc định chỉ mở Timeline và danh sách; 6 nhóm phụ bật/tắt riêng.
- Lưu thiết lập hiển thị và mật độ theo tài khoản trên trình duyệt; không đổi dữ liệu đồng bộ.
- Điều chỉnh typography, spacing và responsive bằng biến màu hiện có; giữ thao tác phiên và bộ lọc.
- Kiểm tra JS và Chromium với phiên đăng nhập giả lập; chưa kiểm thử Supabase thật.

# V2.21
- Thống nhất registry nhãn/màu trạng thái và chú thích tại các tab liên quan.
- Mô tả trực tiếp, thu gọn/mở rộng, breadcrumb khác kiểu chữ.
- Dropdown thời gian, khoảng tùy chỉnh, tùy chọn việc không đặt ngày.
- Bộ lọc kết hợp giữ nguyên Tree/List/Kanban; Kanban phân theo trạng thái, nhóm riêng.
- Cập nhật Daily, Dashboard, Calendar, Mục tiêu, Dự án, Phân bổ, Lịch sử, Scheduler, Thống kê.
- Giữ schema và cơ chế đồng bộ gốc. Tăng tên cache dự phòng; không bật lại service worker.
- Xem docs/SPEC-V2.21.md và docs/TEST-REPORT-V2.21.md.
