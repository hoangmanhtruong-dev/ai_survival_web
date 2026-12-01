# Chính sách bảo mật

## Phiên bản được hỗ trợ

Chỉ nhánh `main` mới nhất được cập nhật bản vá.

## Báo cáo lỗ hổng

**Không mở issue công khai cho lỗ hổng bảo mật.**

Hãy dùng **Security → Report a vulnerability** trên repository này để gửi báo cáo riêng tư. Nội dung nên gồm:

- Mô tả lỗ hổng và mức độ ảnh hưởng.
- Các bước tái hiện.
- Đề xuất khắc phục (nếu có).

Vui lòng không truy cập dữ liệu của người khác, không gây gián đoạn dịch vụ và không thử nghiệm trên hệ thống thanh toán thật.

## Khi tự triển khai

- Đặt `ADMIN_SECRET_KEY` và `PAYMENT_WEBHOOK_SECRET` là chuỗi ngẫu nhiên, khác nhau.
- Chỉ dùng `SUPABASE_SERVICE_ROLE_KEY` ở phía máy chủ.
- Đọc kỹ các migration và rà soát chính sách Row Level Security trước khi mở cho người dùng thật.
- Thay khoá ngay nếu nghi ngờ bị lộ. Xoá tệp khỏi mã nguồn không xoá được khoá khỏi lịch sử git.
