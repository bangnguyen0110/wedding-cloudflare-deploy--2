# Hướng Dẫn Triển Khai Thiệp Cưới Lên Cloudflare Pages

## Cấu trúc thư mục
- `package.json`: Cấu hình NPM để chạy thử local (`npm run dev`) hoặc deploy (`npm run deploy`)
- `public/index.html`: Giao diện Trang Chủ (/), Quản trị (/adminne) và link khách mời (/[ten-khach-moi])
- `public/_worker.js`: Máy chủ Cloudflare Worker (API lưu KV, đăng nhập /adminne, thẻ preview Zalo/Messenger)
- `public/_redirects`: Quy tắc điều hướng SPA dự phòng
- `wrangler.toml`: File cấu hình Cloudflare Pages

## Chạy thử trên máy tính (Localhost)
1. Mở terminal tại thư mục vừa giải nén.
2. Chạy `npm install` rồi chạy `npm run dev` và mở `http://localhost:8788`.

## 3 bước đưa lên tên miền thật
1. Vào Cloudflare Dashboard -> Workers & Pages -> Pages -> Upload assets -> kéo thả thư mục `public/` lên và Deploy.
2. Tạo KV Namespace tên `WEDDING_KV` -> gắn vào dự án tại Settings -> Bindings (Variable name: `WEDDING_KV`).
3. Đặt biến `ADMIN_PASS` tại Settings -> Variables and Secrets (mật khẩu mặc định là `admin123`) rồi gắn tên miền tại Custom domains.
