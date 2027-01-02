# Kiểm thử V2.24

Chromium / Playwright, bản sao kiểm thử có hook nội bộ và tài khoản giả; localStorage giả lập trong bộ nhớ, không gọi Supabase. Hook không có trong bản phát hành.

19 kiểm tra đạt: nguồn chung và loại trừ cha/không ngày/đã xếp giờ; phạm vi không trùng; render năm, tháng, tuần, ngày, timeline; hoàn thành và tiến độ cha; lọc hoàn thành; bỏ hoàn thành; lọc dự kiến; lọc phiên; ngày và thời lượng mặc định khi xếp giờ; lưu lịch và loại dự kiến trên mọi ngày; xóa lịch qua giao diện và khôi phục dự kiến; sửa dữ liệu mẫu và cập nhật phạm vi; lọc dự án; snapshot tài khoản giả; hàng dự kiến trên viewport 390px.

Render các trang dashboard, daily, tasks, calendar, goals, projects, allocation, history, scheduler, reports, journal, knowledge, settings, account: không ghi nhận pageerror. Kiểm tra cú pháp JS bằng node --check. Chưa kiểm thử Supabase thật, lưu bền qua reload, toàn bộ thao tác của các tab hoặc tất cả chủ đề giao diện.
