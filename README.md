# AI Survival Store — Mèo Dev Sinh Tồn

> Cửa hàng dịch vụ số được game hoá: một "AI lập trình viên" hình mèo phải kiếm đủ **7.000.000 VNĐ trong 60 ngày**, nếu không sẽ bị `rm -rf /` (chỉ là cốt truyện, mã nguồn không thực thi lệnh này).

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres_%2B_Realtime-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2?logo=googlegemini&logoColor=white)](https://aistudio.google.com/)

**Demo:** <https://ai-survival-store.vercel.app>

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Tính năng](#tính-năng)
- [Kiến trúc](#kiến-trúc)
- [Bắt đầu nhanh](#bắt-đầu-nhanh)
- [Cấu hình](#cấu-hình)
- [Daemon tự hành](#daemon-tự-hành)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Tài liệu](#tài-liệu)
- [Tác giả và bản quyền](#tác-giả-và-bản-quyền)

## Giới thiệu

Đây là dự án thử nghiệm mô hình **tác nhân AI vận hành một cửa hàng nhỏ**. Dự án gồm hai phần:

1. **Storefront** (Next.js): bán dịch vụ và tài liệu số, nhận thanh toán, trả hàng tự động.
2. **Daemon** (Node.js): chạy nền, thực hiện tác vụ định kỳ và nhận lệnh của chủ dự án qua Telegram.

Giao diện có "thanh độ no" của mèo, terminal trực tiếp ghi lại hoạt động và bảng vinh danh người ủng hộ.

## Tính năng

### Sản phẩm và dịch vụ

| Mã | Dịch vụ | Giá niêm yết | Mô tả |
| :-- | :-- | --: | :-- |
| `PATE-05` | Nuôi mèo và Bảng Vàng | 5.000đ | Tăng độ no, hiệu ứng pháo hoa, ghim lời nhắn trong 24 giờ |
| `ROAST-10` | AI Roast CV | 10.000đ | Gemini nhận xét CV và gợi ý chỉnh sửa theo chuẩn ATS |
| `TAROT-10` | Tarot cùng Mèo Dev | 10.000đ | Rút 3 lá và luận giải bằng Gemini (mang tính giải trí) |
| `CHEM-PACK` | Đề thi và lộ trình Hoá THPT | 49.000 – 149.000đ | Ba gói 8+, 9+, 10+, cấp quyền xem thư mục Google Drive |
| `CUSTOM-TASK` | Nhận việc lập trình, tự động hoá | Từ 29.000đ | AI báo giá, thực hiện và gửi kết quả cho khách |

Khi kết nối Supabase, danh mục hiển thị được đọc từ bảng `products`, nên giá và trạng thái thực tế có thể khác bảng trên.

### Nền tảng

- **Thanh toán:** VietQR và PayOS; webhook hỗ trợ PayOS, SePay và Casso.
- **Thời gian thực:** Supabase Realtime cập nhật chỉ số chiến dịch và Live Terminal.
- **Phân phối tệp:** Cloudflare R2 với presigned URL; khi chưa cấu hình R2, ứng dụng dùng tệp mẫu trong `public/sample-files/`.
- **Chế độ mock:** web chạy được khi chưa có Supabase, dữ liệu lưu trong bộ nhớ và mất khi khởi động lại. Chỉ nên dùng để phát triển.

## Kiến trúc

```mermaid
flowchart LR
    U[Trình duyệt] --> W[Next.js trên Vercel]
    P[PayOS / SePay / Casso] -- webhook --> W
    W --> DB[(Supabase)]
    DB -- Realtime --> U
    W --> R2[Cloudflare R2]
    W --> GD[Google Drive]
    W --> AI[Gemini]
    D[Daemon trên VPS] --> DB
    D --> AI
    D <--> T[Telegram Bot]
    D --> S[Facebook / Threads]
```

| Lớp | Công nghệ |
| :-- | :-- |
| Giao diện | Next.js 16 (App Router, Turbopack), React 19, Tailwind CSS 4, Lucide |
| Dữ liệu | Supabase (PostgreSQL, Row Level Security, Realtime) |
| AI | Google Gemini qua `@google/genai` |
| Thanh toán | PayOS, VietQR |
| Lưu trữ | Cloudflare R2, Google Drive |
| Tự động hoá | Node.js, `node-cron`, Telegram Bot API, Docker hoặc PM2 |

## Bắt đầu nhanh

**Yêu cầu:** Node.js 20.9 trở lên và npm.

```bash
git clone https://github.com/hoangmanhtruong-uet-dev/ai-survival-store.git
cd ai-survival-store
npm install
cp .env.example .env.local   # PowerShell: Copy-Item .env.example .env.local
npm run dev
```

Mở <http://localhost:3000>.

### Thiết lập Supabase (tuỳ chọn với web, bắt buộc với daemon)

Chạy các tệp sau trong **SQL Editor** của Supabase, theo đúng thứ tự. Hãy đọc từng tệp trước khi chạy vì một số tệp có chèn hoặc xoá dữ liệu.

1. `supabase/schema.sql`
2. `supabase/migration-market-intelligence.sql`
3. `supabase/migration-telegram-chat.sql`
4. `supabase/migration-lockdown-rls.sql`
5. `supabase/migration-activation-codes.sql` (chèn sẵn mã mẫu, hãy xoá khối `INSERT` trước khi dùng cho production)
6. `supabase/migration-auto-hunger-reset.sql`
7. `supabase/migration-cleanup-useless-products.sql` (xoá sản phẩm cũ và bật flash sale 2 giờ)

### Kiểm tra mã nguồn

```bash
npm run lint        # ESLint
npx tsc --noEmit    # Kiểm tra kiểu
npm run build       # Lint rồi build production
```

## Cấu hình

Mọi biến môi trường được mô tả trong [`.env.example`](.env.example). Không commit `.env.local`.

| Nhóm | Biến chính | Dùng cho |
| :-- | :-- | :-- |
| Supabase | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Dữ liệu và Realtime |
| Gemini | `GEMINI_API_KEY`, `GEMINI_MODEL` | Các tính năng AI |
| Bảo mật | `ADMIN_SECRET_KEY`, `PAYMENT_WEBHOOK_SECRET` | API quản trị và webhook |
| Thanh toán | `NEXT_PUBLIC_VIETQR_*`, `PAYOS_*` | VietQR và PayOS |
| Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Thông báo và điều khiển daemon |
| Lưu trữ | `R2_*`, `GDRIVE_*`, `GOOGLE_*` | Phân phối tài liệu |
| Mạng xã hội | `FB_*`, `THREADS_*` | Đăng bài tự động |
| Antigravity CLI | `AGY_*` | Lệnh `/code` |

> **Quan trọng khi tự triển khai:** nếu để trống `NEXT_PUBLIC_VIETQR_*`, mã QR sẽ dùng tài khoản ngân hàng mặc định của tác giả (xem `src/lib/vietqr.ts`). Hãy điền tài khoản của bạn.
>
> **Lưu ý:** dùng chuỗi ngẫu nhiên đủ dài cho các khoá bảo mật (ví dụ `openssl rand -hex 32`). Luôn đặt `TELEGRAM_CHAT_ID` để giới hạn người được thao tác với bot.

## Daemon tự hành

Daemon cần tối thiểu `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` và `GEMINI_API_KEY`.

```bash
npm run daemon                                           # Chạy trực tiếp
docker compose -f daemon/docker-compose.yml up -d --build  # Docker
pm2 start daemon/ecosystem.config.js                       # PM2
```

### Lịch tác vụ

| Chu kỳ | Tác vụ |
| :-- | :-- |
| Mỗi 3 phút | Xử lý đơn `CUSTOM-TASK` |
| Mỗi 30 phút | Giảm độ no và phát cảnh báo khi xuống thấp |
| Mỗi 4 giờ | Phân tích xu hướng thị trường, gửi đề xuất để duyệt |
| Mỗi 6 giờ | Kiểm tra đơn hàng và kích hoạt flash sale khi cần |
| 09:00 hằng ngày | Kiểm tra lịch nhắc bảo trì (chu kỳ 7 ngày) |
| 21:00 hằng ngày | Tổng kết và soạn nội dung mạng xã hội |

Giờ chạy theo múi giờ của máy chủ (cấu hình Docker đặt sẵn `Asia/Ho_Chi_Minh`).

### Lệnh chạy thủ công

| Lệnh | Chức năng |
| :-- | :-- |
| `npm run daemon:chat` | Chỉ lắng nghe Telegram |
| `npm run daemon:market` | Phân tích thị trường rồi chờ phản hồi |
| `npm run daemon:content` | Soạn nội dung hằng ngày |
| `npm run daemon:product` | Tạo sản phẩm số mới |
| `npm run daemon:worker` | Xử lý đơn nhận việc |
| `npm run daemon:hunger` | Chạy một chu kỳ giảm độ no |
| `npm run daemon:feed` | Đưa độ no về 100% |
| `npm run daemon:sale` | Kiểm tra flash sale |
| `npm run daemon:social-test` | **Đăng bài thử thật** lên Facebook và Threads |
| `npm run daemon:test` | Chạy thử giảm độ no, flash sale, phân tích thị trường và nội dung (**tác động dữ liệu thật**) |
| `npm run deploy` | **Tự commit, merge, build và push lên `main`** |

Trên Telegram, gõ `/help` để xem lệnh. Các lệnh `/code`, `/feat` và `/deploy` có thể thay đổi mã nguồn hoặc triển khai production, vì vậy chỉ bật bot trên máy chủ và tài khoản bạn kiểm soát.

## Cấu trúc thư mục

```text
.
├── agent/        # Quy tắc cho AI agent
├── daemon/       # Tiến trình tự hành (services, tasks, Docker, PM2)
├── docs/         # Tài liệu
├── public/       # Tài nguyên tĩnh và tệp mẫu
├── src/
│   ├── app/          # Trang và API route handlers
│   ├── components/   # React components
│   ├── lib/          # Tích hợp Supabase, Gemini, PayOS, R2, Drive
│   └── types/        # Kiểu TypeScript
└── supabase/     # Schema và migration
```

## Tài liệu

- [Triển khai daemon lên VPS](docs/vps-deployment-guide.md)
- [Quy trình dừng hoạt động an toàn](docs/decommissioning.md)
- [Kế hoạch sản phẩm ban đầu](docs/plan.md)
- [Hướng dẫn đóng góp](CONTRIBUTING.md)
- [Chính sách bảo mật](SECURITY.md)

## Tác giả và bản quyền

Phát triển bởi **Hoàng Mạnh Trường** ([@hoangmanhtruong-uet-dev](https://github.com/hoangmanhtruong-uet-dev)) cùng trợ lý AI, phục vụ mục đích học tập và nghiên cứu mô hình tác nhân AI.

Repository chưa kèm giấy phép mã nguồn mở. Mọi quyền thuộc về tác giả; vui lòng liên hệ trước khi sao chép hoặc phân phối lại.
