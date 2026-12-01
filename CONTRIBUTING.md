# Hướng dẫn đóng góp

## Chuẩn bị

Làm theo phần [Bắt đầu nhanh](README.md#bắt-đầu-nhanh). Dùng chế độ mock hoặc một project Supabase riêng, không phát triển trực tiếp trên dữ liệu production.

Dự án dùng Next.js 16, có nhiều thay đổi so với các phiên bản trước. Hãy đọc tài liệu trong `node_modules/next/dist/docs/` trước khi sửa phần liên quan đến framework.

## Quy trình

1. Tạo nhánh từ `main`: `feat/ten-tinh-nang`, `fix/ten-loi` hoặc `docs/noi-dung`.
2. Giữ mỗi pull request tập trung vào một việc.
3. Kiểm tra trước khi gửi:
   ```bash
   npm run lint
   npx tsc --noEmit
   npm run build
   ```
4. Viết commit theo [Conventional Commits](https://www.conventionalcommits.org/), ví dụ `fix(pricing): sửa công thức giảm giá`.
5. Mở pull request, mô tả thay đổi, lý do và cách kiểm thử.

## Quy ước

- Không commit khoá API, token, dữ liệu khách hàng hoặc `.env.local`.
- Thêm biến môi trường mới thì cập nhật `.env.example`.
- Thay đổi schema thì thêm tệp migration mới trong `supabase/`, không sửa migration đã áp dụng.
- API gọi tới Gemini cần giới hạn tần suất hoặc kiểm tra đơn đã thanh toán.

## Báo lỗi

Mở issue kèm các bước tái hiện, kết quả mong đợi và kết quả thực tế. Với lỗ hổng bảo mật, làm theo [SECURITY.md](SECURITY.md).
