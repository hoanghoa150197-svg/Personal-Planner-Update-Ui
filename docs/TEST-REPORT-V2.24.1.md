# V2.24.1 – Kiểm tra giao diện Compact Calendar

- JavaScript: node --check tất cả script nhúng – đạt.
- Chromium, viewport 390×844, nạp HTML trực tiếp và dùng tài khoản/dữ liệu mẫu, localStorage/sessionStorage giả lập: Tháng/Tuần chỉ có tên một dòng (nowrap), không có checkbox/nút xếp giờ, tổng hợp không có thời lượng, chuyển chế độ không sửa dữ liệu – đạt.
- Ngày: hiển thị 2 công việc có ngày, bỏ qua công việc không ngày; thu gọn/mở rộng và giữ trạng thái khi đổi chế độ; checkbox hoàn thành/bỏ hoàn thành cập nhật cùng dữ liệu và tổng kết ngày – đạt.
- Mô phỏng thêm/xóa block vào dữ liệu gốc: Calendar và Công việc hằng ngày cùng loại trừ/khôi phục công việc dự kiến – đạt. Chưa thao tác lưu form xếp giờ thực tế trong lần kiểm tra này.
- Năm/Timeline không có khung giao diện mới – đạt.
- Không ghi nhận lỗi JavaScript trong các luồng trên.
- Chưa xác minh Supabase thật, lưu qua lần tải lại, hoặc mọi kích thước/chủ đề giao diện.
- Giữ nguyên cơ chế giới hạn số mục tháng/tuần và nút xem thêm từ V2.24.
