# Bạn Đồng Hành — Hệ thống hỗ trợ tâm lý học đường

Ứng dụng web hỗ trợ tư vấn và chăm sóc sức khỏe tâm lý cho học sinh: khảo sát sàng lọc, chatbot AI tham vấn ban đầu, đặt lịch và gọi video với chuyên viên, nhật ký cảm xúc, tin tức và truyện tranh tâm lý.

- **Trang web triển khai:** https://spncvip-spnc.vercel.app

## Thành viên thực hiện (Nhóm 6)

| Họ và tên | MSSV |
| --- | --- |
| Nguyễn Hoàng Đại Phú | 49.01.103.063 |
| Nguyễn Hoàng Phúc | 49.01.103.066 |
| Trần Hoàng Nam | 49.01.103.051 |
| Phan Gia Huy | 49.01.103.032 |

## Công nghệ sử dụng

- **Khung ứng dụng:** Next.js (React, TypeScript)
- **Cơ sở dữ liệu:** PostgreSQL trên Neon
- **Triển khai:** Vercel
- **Chatbot AI:** Google Gemini API
- **Gọi video:** WebRTC (máy chủ TURN của Cloudflare, không bắt buộc)

## Chức năng chính

### Phân hệ học sinh

- Khảo sát sàng lọc tâm lý và nhận gợi ý mức độ hỗ trợ (`/khao-sat`)
- Trò chuyện với chatbot AI tham vấn ban đầu, có nhận diện tín hiệu khủng hoảng (`/tham-van`)
- Đăng nhập, xem lại các phiếu khảo sát đã làm (`/dang-nhap`, `/tai-khoan`)
- Đặt lịch tư vấn với chuyên viên (`/dat-lich`) và gọi video trực tuyến (`/goi-video`)
- Viết nhật ký cảm xúc (`/nhat-ky`)
- Đọc tin tức tư vấn tâm lý (`/tin-tuc`) và truyện tranh tâm lý (`/truyen`)

### Phân hệ chuyên viên (`/chuyen-vien`)

- Xem và xử lý phiếu khảo sát (`/chuyen-vien/phieu`)
- Theo dõi lịch hẹn tư vấn (`/chuyen-vien/lich-hen`)
- Xuất dữ liệu ra Excel (`/chuyen-vien/xuat-excel`)
- Biên soạn truyện tranh tâm lý (`/chuyen-vien/truyen`)

## Cài đặt và chạy trên máy cục bộ

1. Cài đặt thư viện:

   ```bash
   npm install
   ```

2. Tạo tệp biến môi trường từ tệp mẫu, sau đó điền giá trị:

   ```bash
   cp .env.example .env.local
   ```

3. Khởi chạy và truy cập http://localhost:3000:

   ```bash
   npm run dev
   ```

## Biến môi trường

Trên Vercel, thiết lập tại **Settings → Environment Variables**, sau đó chọn **Redeploy** để áp dụng.

| Biến | Bắt buộc | Mục đích |
| --- | --- | --- |
| `DATABASE_URL` | Có | Chuỗi kết nối Neon PostgreSQL (phiếu khảo sát, tài khoản, lịch hẹn, nhật ký, truyện) |
| `STAFF_PASSWORD` | Có | Mật khẩu truy cập phân hệ chuyên viên (tối thiểu 10 ký tự) |
| `GEMINI_API_KEY` | Có | Khóa API cho chatbot |
| `GEMINI_CHAT_MODEL` | Không | Đổi mô hình Gemini dùng cho chatbot |
| `CLOUDFLARE_TURN_KEY_ID`, `CLOUDFLARE_TURN_API_TOKEN` | Không | Máy chủ TURN giúp gọi video ổn định qua mạng trường |
| `ANTHROPIC_API_KEY` | Không | Nhà cung cấp AI thay thế cho chatbot |

Không ghi khóa API hoặc mật khẩu vào mã nguồn hay README.

## Tệp cấu hình chính

- `lib/siteConfig.ts`: tên trường, số điện thoại, kênh liên hệ
- `lib/survey.ts`: bộ câu hỏi khảo sát
- `lib/systemPrompt.ts`: định hướng và quy tắc phản hồi của chatbot
- `lib/safety.ts`: từ khóa nhận diện tình huống khủng hoảng
- `lib/booking.ts`: ngày và khung giờ đặt lịch tư vấn
