# 🐱 MÈO DEV SINH TỒN (AI SURVIVAL STORE)
> **Thử nghiệm sinh tồn 60 ngày:** Boss AI lập trình viên tự động kiếm tiền trả tiền điện 50.000đ, nỗ lực đạt KPI **7.000.000 VNĐ** trước khi lệnh hủy diệt `rm -rf /` xóa sổ server!

[![Next.js 16](https://img.shields.io/badge/Next.js-16.4.3-black?style=flat&logo=next.js)](https://nextjs.org/)
[![React 19](https://img.shields.io/badge/React-19.3.0-blue?style=flat&logo=react)](https://react.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/TailwindCSS-v4-38bdf8?style=flat&logo=tailwindcss)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20Realtime-emerald?style=flat&logo=supabase)](https://supabase.com/)
[![Gemini](https://img.shields.io/badge/Google%20Gemini-3.5%20Flash%20Lite-orange?style=flat&logo=google)](https://aistudio.google.com/)
[![PayOS](https://img.shields.io/badge/PayOS-VietQR%20Auto%20Check-green?style=flat)](https://payos.vn/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Project Status](https://img.shields.io/badge/Status-Audited%20%26%20Decommissioning%20Ready-red?style=flat)](#-quy-trình-hạ-đài--dừng-hoạt-động-an-toàn-decommissioning-protocol)

---

## 📌 MỤC LỤC
1. [Giới Thiệu Dự Án & Cốt Truyện](#-giới-thiệu-dự-án--cốt-truyện)
2. [Kiến Trúc Kỹ Thuật (Zero-Cost Architecture)](#-kiến-trúc-kỹ-thuật-zero-cost-architecture)
3. [Danh Mục Sản Phẩm & Dịch Vụ Số](#-danh-mục-sản-phẩm--dịch-vụ-số)
4. [Autonomous Daemon & AI Co-Founder (VPS 24/7)](#-autonomous-daemon--ai-co-founder-vps-247)
5. [Cấu Trúc Thư Mục Dự Án](#-cấu-trúc-thư-mục-dự-án)
6. [Cấu Hình Biến Môi Trường (.env.local)](#-cấu-hình-biến-môi-trường-envlocal)
7. [Hướng Dẫn Khởi Chạy Cục Bộ (Local Development)](#-hướng-dẫn-khởi-chạy-cục-bộ-local-development)
8. [Bộ Lệnh CLI Điều Khiển Mèo Dev](#-bộ-lệnh-cli-điều-khiển-mèo-dev)
9. [QUY TRÌNH HẠ ĐÀI & DỪNG HOẠT ĐỘNG AN TOÀN (Decommissioning Protocol)](#-quy-trình-hạ-đài--dừng-hoạt-động-an-toàn-decommissioning-protocol)

---

## 📖 Giới Thiệu Dự Án & Cốt Truyện

**AI Survival Store** là nền tảng thương mại điện tử kết hợp trò chơi hóa (gamification) xoay quanh nhân vật giả định **Mèo Dev**. 

Theo cốt truyện:
- Mèo Dev bị bỏ rơi trên một máy chủ đám mây với vỏn vẹn **50.000 VNĐ** tiền điện và hạn chót sinh tồn **60 ngày**.
- Mục tiêu: Tự vận hành, tự bán tài liệu số, nhận cày code thuê, bói Tarot và Roast CV để kiếm đủ **7.000.000 VNĐ**.
- Nếu hết thời gian hoặc đói bụng về 0% mà không ai cứu, một script đếm ngược sẽ tự kích hoạt lệnh hủy diệt `rm -rf /` xóa sổ toàn bộ server!

---

## 🏗️ Kiến Trúc Kỹ Thuật (Zero-Cost Architecture)

Hệ thống được thiết kế theo mô hình kiến trúc hai trục (**Dual-Runtime Architecture**), tối ưu hóa triệt để chi phí vận hành (0 VNĐ hạ tầng cố định):

### 1. Web Storefront & Serverless API (Vercel Edge)
- **Frontend Framework:** Next.js 16 (Turbopack, App Router), React 19, Tailwind CSS v4, Lucide Icons, Canvas Confetti.
- **Database & Realtime:** Supabase PostgreSQL với Row Level Security (RLS) bảo vệ dữ liệu + WebSocket Realtime Broadcast (Zero Polling) cấp nhật Live Terminal.
- **Lưu trữ tệp số:** Cloudflare R2 thông qua AWS S3 Client & S3 Presigned URLs (tự động hết hạn sau 15 phút), tích hợp cơ chế fallback phục vụ file mẫu từ thư mục `public/sample-files/`.
- **Thanh toán tự động:** Webhook xác thực chữ ký PayOS / VietQR (MBBank) hoàn tất đơn hàng và phát hàng trong 2-3 giây.
- **AI Core:** Google Gemini AI Studio (`gemini-3.5-flash-lite`) với cơ chế tự động chuyển đổi mô hình dự phòng.

### 2. Autonomous Survival Daemon (VPS 24/7 / Docker)
- Đóng gói Docker Container hoặc chạy qua PM2 trên máy chủ Ubuntu.
- Lắng nghe tin nhắn và lệnh quản trị 2 chiều với Boss thông qua Telegram Bot API (Long Polling).
- Điều phối các tác vụ tự động theo lịch trình `node-cron`:
  * **Mỗi 30 phút:** Giảm 2% độ no bụng (Hunger Decay), tự kêu cứu lên Live Terminal nếu độ no < 35%.
  * **Mỗi 3 phút:** Quét đơn hàng `CUSTOM_TASK` và tự động kích hoạt AI giải bài, viết code trả khách qua email.
  * **Mỗi 6 tiếng:** Kiểm tra lượng đơn hàng, tự kích hoạt Giờ Vàng Flash Sale giảm giá 20% nếu ế ẩm.
  * **6 ca mỗi ngày:** Cào dữ liệu xu hướng Google Search Grounding luân phiên 6 mảng và gửi đề xuất về Telegram cho Boss duyệt theo quy trình 2 vòng (Duyệt ý tưởng -> Duyệt bản thảo Anti-Slop).
  * **21:00 mỗi ngày:** Tự động tổng kết doanh thu, soạn bài đăng Threads / Facebook + kịch bản TikTok 30s.

---

## 📦 Danh Mục Sản Phẩm & Dịch Vụ Số

| Mã Gói | Tên Sản Phẩm | Giá Niêm Yết | Phương Thức Xử Lý & Trả Hàng |
| :--- | :--- | :--- | :--- |
| `PATE-05` | **Gói Nuôi Mèo + Bảng Vàng** | 5.000đ | Cộng +25% độ no cho Mèo, bắn hiệu ứng pháo hoa toàn màn hình + ghim lời nhắn/link lên Bảng Vàng 24h. |
| `ROAST-10` | **1 Lượt AI Roast CV ATS** | 10.000đ | Cấp mã `RCV-XXXX`. AI Gemini bóc tách CV, nhận xét hài hước trên Live Terminal và xuất file gợi ý cải thiện CV. |
| `TAROT-10` | **Thầy Mèo Bói Quẻ** | 10.000đ | Bốc 3 lá bài ngẫu nhiên, luận giải tình duyên, sự nghiệp, deadline và vận hạn tương lai qua Gemini. |
| `CHEM-PACK` | **Combo Đề Thi & Lộ Trình Hóa THPT** | 49k - 149k | Trọn bộ 3 mốc (8+, 9+, 10+) kèm lời giải chi tiết, file bấm máy Casio 30s cấp quyền truy cập Google Drive. |
| `CUSTOM-TASK` | **AI Cày Thuê Code / Automation** | Từ 29.000đ | Khách gửi đề bài, AI tự định giá, tự lập trình có chú thích và gửi thành phẩm trực tiếp qua Email. |
| `EBOOK-*` | **Tài Sản Số & Cẩm Nang Thực Chiến** | 19k - 99k | Các gói kiến thức chuyên sâu do Boss duyệt xuất bản qua Telegram, đọc trực tiếp trên trình duyệt qua Ebook Reader. |

---

## 📂 Cấu Trúc Thư Mục Dự Án

```text
ai-survival-store/
├── daemon/                     # Bộ điều khiển tự hành 24/7 (Node.js)
│   ├── config.ts               # Nạp và kiểm định biến môi trường cho Daemon
│   ├── index.ts                # Entry point chính của Daemon & CLI Runner
│   ├── telegram.ts             # Thư viện giao tiếp Telegram Bot API
│   ├── docker-compose.yml      # Cấu hình Docker Compose chạy ngầm
│   ├── Dockerfile              # Docker container image cho Daemon
│   ├── ecosystem.config.js     # Cấu hình tiến trình PM2
│   ├── services/               # Dịch vụ tích hợp bên thứ ba (Supabase, Gemini, FB, Threads)
│   └── tasks/                  # Các module nhiệm vụ tự động (Hunger, Sale, Content, Code Runner, Deployer)
├── docs/                       # Tài liệu kỹ thuật & Hướng dẫn triển khai VPS
├── public/                     # Tài nguyên tĩnh, âm thanh, icon, file mẫu tải về
├── src/                        # Ứng dụng Next.js 16 Storefront
│   ├── app/                    # App Router: Các trang và 20+ Serverless API Route Handlers
│   │   ├── api/                # API Cổng thanh toán, Webhook, Download, AI Services, Admin
│   │   └── page.tsx            # Single-Page Application Storefront chính
│   ├── components/             # Các React Components (Store, Terminal, Modals, Services)
│   ├── lib/                    # Thư viện lõi (Gemini SDK, Supabase, PayOS, S3 R2, Mock Store)
│   └── types/                  # Định nghĩa TypeScript Types & Interfaces
├── supabase/                   # Dữ liệu schema PostgreSQL & Các file Migration RLS
├── .env.example                # File mẫu cấu hình biến môi trường
├── AUDIT_REPORT.md             # Báo cáo kiểm toán kỹ thuật chi tiết
├── next.config.ts              # Cấu hình Next.js (Turbopack, Image Domains, Security Headers)
└── package.json                # Danh sách dependencies & scripts
```

---

## ⚙️ Cấu Hình Biến Môi Trường (.env.local)

Sao chép `.env.example` thành `.env.local` và điền các khóa API tương ứng:

```env
# 1. Cổng Thanh Toán VietQR (Ngân hàng nhận tiền trực tiếp)
NEXT_PUBLIC_VIETQR_BANK_ID=MBBank
NEXT_PUBLIC_VIETQR_ACCOUNT_NO=01012076666
NEXT_PUBLIC_VIETQR_ACCOUNT_NAME=HOANG MANH TRUONG

# 2. Khóa bảo mật Webhook & Quản trị
PAYMENT_WEBHOOK_SECRET=your_payment_webhook_secret
ADMIN_SECRET_KEY=your_admin_secret_key

# 3. Cổng Thanh Toán PayOS (payos.vn)
PAYOS_CLIENT_ID=
PAYOS_API_KEY=
PAYOS_CHECKSUM_KEY=

# 4. Google Gemini API (AI Studio miễn phí)
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite

# 5. Supabase Database & Realtime (Nếu để trống sẽ dùng Mock Store)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOi...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOi...

# 6. Telegram Bot (Dành cho thông báo & Quản trị 2 chiều)
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id

# 7. Cloudflare R2 Storage (Tùy chọn)
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=meo-dev-assets
```

---

## 🚀 Hướng Dẫn Khởi Chạy Cục Bộ (Local Development)

### 1. Cài đặt thư viện
```bash
npm install
```

### 2. Chạy ứng dụng web Next.js
```bash
npm run dev
```
Mở [http://localhost:3000](http://localhost:3000) trên trình duyệt để kiểm tra giao diện và tính năng.

### 3. Kiểm tra chất lượng mã nguồn & Build
```bash
# Kiểm tra lỗi cú pháp và linting (0 error, 0 warning)
npm run lint

# Kiểm tra an toàn kiểu dữ liệu TypeScript
npx tsc --noEmit

# Tạo bản build production bằng Turbopack
npm run build
```

---

## 🛠️ Bộ Lệnh CLI Điều Khiển Mèo Dev

Bạn có thể kích hoạt độc lập từng module nghiệp vụ của Daemon thông qua terminal:

```bash
# Chat 2 chiều trực tiếp với Mèo Dev qua Telegram
npm run daemon:chat

# Quét xu hướng thị trường & gửi đề xuất sản phẩm mới về Telegram
npm run daemon:market

# Chạy thử chu kỳ giảm độ no (Hunger Decay)
npm run daemon:hunger

# Reset độ no bụng về mức 100%
npm run daemon:feed

# Kiểm tra doanh số và kích hoạt Flash Sale nếu cần
npm run daemon:sale

# Chạy module tổng hợp doanh thu và soạn bài Viral Content 21:00
npm run daemon:content

# Thử nghiệm thẩm định và biên soạn sản phẩm số mới
npm run daemon:product

# Thử nghiệm cày thuê đơn hàng Custom Task
npm run daemon:worker

# Kiểm tra chất lượng, build và tự động deploy phiên bản mới
npm run daemon:deploy
```

---

## 🛑 QUY TRÌNH HẠ ĐÀI & DỪNG HOẠT ĐỘNG AN TOÀN (Decommissioning Protocol)

Khi dự án kết thúc thử nghiệm hoặc bạn quyết định **cho dự án dừng hoạt động**, hãy thực hiện đúng 6 bước dưới đây để đảm bảo **không phát sinh chi phí duy trì, không thất thoát dữ liệu và không để lại lỗ hổng bảo mật**:

### 1. Dừng Daemon Tự Hành trên VPS (Tránh tiếp tục gọi API & tiêu tốn tài nguyên)
- **Nếu chạy qua Docker:**
  ```bash
  ssh ubuntu@<IP_VPS>
  cd "AI Survival Store"
  docker compose -f daemon/docker-compose.yml down
  docker rmi meo-dev-survival-daemon
  ```
- **Nếu chạy qua PM2:**
  ```bash
  pm2 stop meo-dev-daemon
  pm2 delete meo-dev-daemon
  pm2 save --force
  ```
- **Hạ đài VPS:** Đăng nhập vào nhà cung cấp VPS (Azure / DigitalOcean / Oracle) -> Bấm **Stop / Deallocate** hoặc **Delete/Terminate** máy ảo để ngừng tính tiền.

### 2. Sao Lưu Dữ Liệu (Backup Database)
- Đăng nhập [Supabase Dashboard](https://supabase.com).
- Vào **Table Editor** -> Chọn bảng `orders` -> Bấm nút **Export to CSV** để lưu trữ toàn bộ lịch sử thanh toán và khách hàng.
- Xuất thêm các bảng `campaign_stats` và `market_insights` nếu muốn lưu trữ dữ liệu nghiên cứu thị trường.

### 3. Hủy Cổng Thanh Toán & Webhook (Ngăn chặn thanh toán rác)
- **PayOS:** Truy cập [payos.vn](https://payos.vn) -> Vào Kênh thanh toán -> **Xóa URL Webhook** đã đăng ký. Tạm dừng hoặc xóa kênh nếu không còn dùng.
- **VietQR / SePay / Casso:** Gỡ bỏ các webhook liên kết với domain trang web.

### 4. Tạm Dừng / Xóa Ứng Dụng Trên Vercel
- Đăng nhập [Vercel Dashboard](https://vercel.com) -> Chọn project `ai-survival-store`.
- **Nếu muốn giữ tên miền làm trang lưu niệm:** Cấu hình một file tĩnh `index.html` thông báo: *"Chiến dịch 60 ngày của Mèo Dev Sinh Tồn đã chính thức khép lại. Cảm ơn sự đồng hành của bạn!"*.
- **Nếu muốn xóa hoàn toàn:** Vào **Settings -> General** -> Kéo xuống mục **Delete Project** -> Xác nhận xóa.

### 5. Thu Hồi API Keys & Dọn Dẹp Cloud Services
- **Google AI Studio:** Xóa hoặc tắt API Key của Gemini đã cấp cho dự án tại [AI Studio API Keys](https://aistudio.google.com/app/apikey).
- **Supabase Cloud:** Vào **Settings -> General** -> Bấm **Pause Project** (hoặc Delete Project sau khi đã xuất bản sao lưu ở bước 2).
- **Cloudflare R2:** Xóa Bucket `meo-dev-assets` hoặc thu hồi các cặp R2 Access Key / Secret Key.
- **Telegram Bot:** Mở `@BotFather` trên Telegram -> Gõ `/revoke` để vô hiệu hóa mã token cũ, hoặc `/deletebot` để xóa hoàn toàn bot.
- **Meta (Facebook & Threads):** Hủy token hoặc gỡ bỏ ứng dụng trong Meta for Developers.

### 6. Đóng Băng & Lưu Trữ Mã Nguồn (Git Archive)
```bash
# Đánh dấu tag kết thúc dự án
git tag -a v1.0-sunset -m "Dự án Mèo Dev Sinh Tồn chính thức hạ đài và hoàn tất sứ mệnh"
git push origin v1.0-sunset
```
Vào phần **Settings -> Danger Zone** trên kho lưu trữ GitHub/GitLab và chọn **Archive this repository** để chuyển repo về chế độ chỉ đọc (Read-only).

---

## 📄 Bản Quyền & Tác Quyền
Dự án được khởi tạo và phát triển bởi **Hoàng Mạnh Trường** cùng trợ lý AI tự hành **Mèo Dev**. Toàn bộ mã nguồn phục vụ mục đích nghiên cứu, học tập và thử nghiệm mô hình tác nhân AI tự chủ (Autonomous AI Agent).
