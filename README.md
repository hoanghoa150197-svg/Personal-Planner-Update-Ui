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

# Personal Planner V2.24 — Unified Calendar

## Nâng cấp
1. Xuất bản sao lưu JSON trong ứng dụng hiện tại trước khi cập nhật.
2. Giải nén ZIP; thay nội dung repository bằng các file cùng cấp index.html (giữ nguyên địa chỉ GitHub Pages và cấu hình Supabase).
3. Tải lại trang bằng Ctrl+F5, đăng nhập tài khoản cũ, đối chiếu dữ liệu và thử các chức năng chính.
4. Xem CHANGELOG.md, docs/SPEC-V2.24.md và docs/TEST-REPORT-V2.24.md. Bản phát hành chưa được kiểm thử Supabase thật.

## Tài liệu lịch sử từ V2.5
# Personal Planner V2.5 — Chủ đề kiến thức và bộ lọc

## Tính năng mới
- Thư viện kiến thức → **Quản lý chủ đề**: tạo, đổi tên và xóa chủ đề độc lập, không phân cấp.
- **Thêm/Sửa kiến thức**: chọn chủ đề từ danh sách dropdown, không phải nhập thủ công.
- **Lọc theo chủ đề**: tất cả, từng chủ đề hoặc chưa phân loại. Có thể kết hợp lọc với tìm kiếm.
- Đổi tên chủ đề cập nhật tất cả kiến thức thuộc chủ đề.
- Xóa chủ đề không xóa bài kiến thức: các bài sẽ về **Chưa phân loại**, sau khi xác nhận.
- Phòng tránh chủ đề trùng tên không phân biệt chữ hoa/thường.

## Giữ dữ liệu cũ
- Vẫn dùng khóa lưu localStorage `personal_planner_v2_2026`.
- Khi tải dữ liệu V2.4, các tên chủ đề trong các bài kiến thức cũ được nhập thành danh sách chủ đề phẳng, **giữ nguyên nguyên văn** (kể cả tên cũ có dấu `/`).
- Cấu trúc mới thêm mảng `knowledgeTopics`, được lưu khi xuất/nhập JSON và đồng bộ cùng payload Supabase.
- Luôn xuất bản sao lưu JSON trước khi nâng cấp. Nếu mở file HTML ở một địa chỉ khác, sử dụng Nhập JSON.

## Triển khai GitHub Pages
- Upload toàn bộ nội dung ZIP vào repository đã bật GitHub Pages.
- Đồng bộ cần điền URL và anon/publishable key Supabase trong `config.js`; dùng `supabase.sql` nếu chưa tạo bảng. Không bao giờ đưa service_role key vào mã nguồn.

## Lưu ý
- Các tính năng lập lịch, lịch sử, phiên độc lập, mục tiêu và dự án kế thừa V2.4.
- Không tạo đường dẫn phân loại hoặc cây chủ đề. Mỗi kiến thức được gắn một chủ đề.

## V2.24
Calendar hiển thị công việc dự kiến theo năm, tháng, tuần, ngày; Timeline chỉ có phiên đã xếp giờ. Bộ lọc độc lập với tab Công việc. Không thay đổi cấu trúc lưu trữ hoặc cấu hình Supabase.
