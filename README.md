# Thuê Mặt Bằng Maintenance Page

Trang này dùng để hiển thị khi production website đang bảo trì, cập nhật hệ thống hoặc cần tạm ngưng truy cập trong thời gian ngắn. File `index.html` là HTML tĩnh, CSS inline, không gọi API và không phụ thuộc Next.js/backend.

## Cấu trúc

```text
thuematbang.com.vn-maintenance/
  index.html
  README.md
```

## Cách dùng với Coolify

### Phương án đơn giản: deploy thành static app riêng

1. Tạo một resource mới trong Coolify.
2. Chọn repository hiện tại.
3. Chọn Static build pack nếu Coolify đang hỗ trợ lựa chọn này cho resource của bạn.
4. Đặt Base Directory là:

```text
/
```

5. Deploy resource này với domain phụ, ví dụ:

```text
https://maintenance.thuematbang.com.vn
```

Khi cần bật maintenance nhanh, tạm chuyển domain production chính sang resource maintenance trong Coolify, hoặc đổi routing ở proxy/DNS theo quy trình vận hành hiện tại.

### Phương án kiểm soát hơn: dùng Nginx container tĩnh

Nếu Static build pack không phù hợp, có thể tạo một Docker/Nginx static resource riêng và copy `index.html` vào web root của Nginx. Cách này vẫn giữ nguyên nguyên tắc quan trọng: maintenance page phải chạy độc lập với container app chính.

## Bật/tắt maintenance

Do chưa chốt cơ chế vận hành cuối cùng, nên nên chuẩn bị cả hai hướng sau:

### Chủ động

Dùng khi deploy lớn, migrate database, hoặc biết trước app sẽ tạm ngưng.

- Trước bảo trì: trỏ domain chính sang static maintenance resource.
- Sau bảo trì: trỏ domain chính về app chính.

Ưu điểm: đơn giản, dễ hiểu, ít rủi ro.

### Bị động

Dùng khi bạn kiểm soát reverse proxy ngoài Coolify hoặc có cấu hình proxy tùy chỉnh.

- Khi upstream app chính trả `502`, `503`, hoặc `504`, proxy trả về `index.html`.
- Cách này cần cấu hình ở tầng Nginx/Traefik/Caddy phía trước app.

Ví dụ Nginx tham khảo:

```nginx
server {
    server_name thuematbang.com.vn www.thuematbang.com.vn;

    location / {
        proxy_pass http://app_upstream;
        proxy_intercept_errors on;
        error_page 502 503 504 /maintenance.html;
    }

    location = /maintenance.html {
        root /var/www/thuematbang-maintenance;
        internal;
    }
}
```

Với cách này, copy file:

```text
thuematbang.com.vn-maintenance/index.html
```

thành:

```text
/var/www/thuematbang-maintenance/maintenance.html
```

## Kiểm tra

1. Mở trực tiếp `index.html` trên trình duyệt để kiểm tra giao diện.
2. Deploy thử với domain phụ `maintenance.thuematbang.com.vn`.
3. Kiểm tra trên mobile và desktop.
4. Nếu dùng fallback proxy, tạm dừng app chính trên môi trường test để xác nhận proxy trả về maintenance page khi upstream không sẵn sàng.

## Lưu ý vận hành

- Không đặt trang maintenance bên trong Next.js nếu mục tiêu là vẫn hiển thị được khi container Next.js không sẵn sàng.
- Không gọi API, CDN riêng, JS tracking hoặc asset từ app chính trong trang maintenance.
- Nếu dùng DNS để chuyển domain, cần cân nhắc TTL vì DNS có thể không đổi ngay lập tức.
- Nếu dùng Coolify proxy mặc định, phương án ổn định nhất thường là có một static resource riêng để chuyển domain sang khi cần.
