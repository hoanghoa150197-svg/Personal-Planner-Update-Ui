# Personal Planner V2.25 – Multi-Day Task Management

- Tách kết quả phiên, kết quả theo ngày và kết quả toàn bộ công việc.
- Công việc nhiều ngày hỗ trợ nhiều phiên; không bắt buộc chia đều thời lượng.
- Hoàn thành toàn bộ trước hạn: loại bỏ lịch chưa thực hiện, giữ lịch sử.
- Bổ sung taskDailyRecords trong snapshot JSON; giữ APP_ID và cấu hình Supabase hiện có.
- Calendar tháng/tuần giữ hiển thị gọn của V2.24.1.
- Trước khi nâng cấp: xuất JSON, tránh dùng đồng thời phiên bản cũ và mới trên các thiết bị.
- Đã kiểm tra 36 phép kiểm tra tự động trên Chromium với dữ liệu mẫu và lưu trữ giả lập; chưa xác minh Supabase thật, thao tác đầy đủ trên trình duyệt hoặc đồng bộ giữa thiết bị.

# Personal Planner V2.12 — Webdesign Discipline Edition

- Style: Tech Utility + Data-Dense Dashboard. Taste dial: standard / minimal / compact.
- Changes: CSS presentation layer in index.html; self-contained clock SVG replaces external clock image. No new dependencies.
- All JavaScript unchanged except presentation-only clock image URL. All other original files unchanged, including config.js and Supabase SQL. Legacy HTML versions retained.
- QA: Chromium rendered 14 pages at 375, 390, 768, 1280, 1440 px in both light and dark, with empty data and a simulated session in a test-only copy. No uncaught page errors or main/body horizontal overflow detected. Real Supabase authentication and synchronization were not tested.
- Deploy: Back up JSON first. Replace index.html on existing GitHub Pages repository, or upload all files from this ZIP. Keep the same site URL for local data.
