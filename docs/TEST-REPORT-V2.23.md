# Kiểm thử V2.23

Môi trường: Chromium headless, Playwright, dữ liệu mẫu, phiên đăng nhập giả lập, storage trong bộ nhớ và RPC giả lập. Không gửi dữ liệu đến Supabase thật. Kiểm tra mã JS bằng Node. Không kiểm thử mọi tổ hợp giao diện và dữ liệu sản xuất.

## Kết quả tự động
```
PASS eligibility
PASS duration
PASS remaining
PASS dashboard
PASS breadcrumb and description
PASS no start/result buttons
PASS completion sync
PASS undo
PASS filter
PASS schedule prefill
PASS move no duplicate
PASS total stable
PASS local persistence
PASS mobile card no overflow
PASS no page errors
PASS edit content and estimate
PASS date change
PASS delete schedule returns task
PASS description expand
PASS description collapse
PASS mock sync uses existing payload
PASS no errors extended
[]
```

Đã mở các tab Dashboard, Tasks, Goals, Projects, Calendar, Allocation, History, Scheduler, Reports, Daily không phát sinh pageerror với bộ dữ liệu mẫu. Đã xem ảnh giao diện mobile. Chưa xác minh đăng nhập, lưu trữ trình duyệt sau đóng tab thật, đồng bộ đa thiết bị, xung đột từ máy chủ hoặc GitHub Pages thật. Kiểm tra lại trên tài khoản thật sau khi sao lưu.
