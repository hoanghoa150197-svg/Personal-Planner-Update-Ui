# V2.23 — Công việc dự kiến

## Phạm vi đã chốt
- Khung luôn hiện ngay dưới Danh sách công việc, kế thừa CSS và các thành phần mô tả, breadcrumb của phiên hiện tại.
- Công việc lá có ít nhất ngày bắt đầu hoặc hạn chót, giao với ngày đang xem và không có block hiện hành ở bất kỳ ngày nào. Không lấy việc chưa đặt ngày; không thêm tùy chọn lấy việc chưa đặt ngày. Cha chỉ xuất hiện trong breadcrumb.
- Tổng số dòng và thời lượng ước lượng bao gồm việc đã hoàn thành; thời lượng còn lại loại trừ việc hoàn thành. Bộ lọc riêng không thay đổi tổng của ngày.
- Checkbox cập nhật kết quả của task gốc qua applyTaskResult; giữ phút và ngày thực tế cũ; không tạo block hay lịch sử giả. Công việc đã hoàn thành qua việc tiếp nối không thể bỏ tích trực tiếp trên việc khác trong nhóm.
- Xếp giờ dùng editBlock hiện hành, chọn ngày đang xem và ước lượng gốc (nếu không hợp lệ, hiển thị cảnh báo). Áp dụng kiểm tra trùng lịch, kết quả, công việc lá, lịch duy nhất. Việc đã xác nhận chưa hoàn thành/bỏ lỡ tuân thủ quy tắc tiếp nối hiện hữu.
- Sau xếp giờ, dòng chuyển sang danh sách phiên theo ngày đã lưu. Xóa lịch trả về danh sách dự kiến nếu vẫn phù hợp điều kiện. Không tạo công việc mới.
- Tổng quan tính phiên hiện hành và việc dự kiến; tổng kết ngày và thống kê ngày hiển thị thêm dữ liệu dự kiến. Calendar hiển thị danh sách dự kiến riêng ngoài lưới thời gian. Phân bổ và báo cáo có chỉ số riêng cho dự kiến chưa xếp giờ; biểu đồ phiên và thực tế không bị gán giờ giả.
- Công việc có khoảng ngày dài có thể xuất hiện trên nhiều ngày; đó là cùng một task, không phải nhiều phiên. Báo cáo theo khoảng tính mỗi task một lần. Tổng thời lượng giữ nguyên khi xếp đúng ngày với thời lượng bằng ước lượng; nếu người dùng chọn ngày/thời lượng khác, tổng thay đổi theo dữ liệu thực tế.
- Không thêm schema, không đổi APP_ID, khóa lưu hay cấu hình Supabase; dữ liệu mới chỉ là góc nhìn từ tasks/blocks đã có. Giữ nguyên Service Worker đang tắt và các file legacy.
