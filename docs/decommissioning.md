# Quy trình dừng hoạt động an toàn

Làm theo các bước dưới đây khi kết thúc dự án, để tránh phát sinh chi phí, mất dữ liệu hoặc để sót khoá truy cập.

> Hãy sao lưu dữ liệu (bước 2) trước khi xoá bất kỳ dịch vụ nào. Các thao tác xoá không hoàn tác được.

## 1. Dừng daemon trên VPS

**Docker:**

```bash
cd ai-survival-store
docker compose -f daemon/docker-compose.yml down --rmi local
```

**PM2:**

```bash
pm2 stop meo-dev-daemon
pm2 delete meo-dev-daemon
pm2 save --force
```

Sau đó dừng (deallocate) hoặc xoá máy ảo trên trang quản trị của nhà cung cấp để ngừng tính phí.

## 2. Sao lưu dữ liệu

Trong Supabase Dashboard, xuất CSV bảng `orders`, và nếu cần thì thêm `campaign_stats`, `market_insights`. Bảng `orders` chứa thông tin khách hàng: lưu ở nơi riêng tư, **không** đưa vào repository.

## 3. Ngừng nhận thanh toán

- **PayOS:** xoá URL webhook, tạm dừng hoặc xoá kênh thanh toán.
- **SePay / Casso:** gỡ các webhook trỏ về tên miền của dự án.

## 4. Gỡ ứng dụng trên Vercel

- Muốn giữ tên miền: triển khai một trang tĩnh thông báo chiến dịch đã kết thúc.
- Muốn xoá hẳn: **Settings → General → Delete Project**.

## 5. Thu hồi khoá và dọn dịch vụ

| Dịch vụ | Thao tác |
| :-- | :-- |
| Google AI Studio | Xoá API key Gemini |
| Supabase | Pause hoặc Delete project (sau khi đã sao lưu) |
| Cloudflare R2 | Xoá bucket, thu hồi access key |
| Google Cloud / Drive | Xoá khoá service account, rà soát quyền chia sẻ thư mục |
| Telegram | Trong `@BotFather`, dùng `/revoke` hoặc `/deletebot` |
| Meta | Thu hồi token Facebook Page và Threads |

## 6. Lưu trữ mã nguồn

```bash
git tag -a v1.0-sunset -m "Kết thúc dự án"
git push origin v1.0-sunset
```

Cuối cùng, trên GitHub vào **Settings → Danger Zone → Archive this repository**.
