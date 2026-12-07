# Bài tập 1: Xử lý sự cố sập Nginx

## 1. Phân tích nguyên nhân lỗi
- Thông báo lỗi: `nginx: [emerg] unexpected "proxy_set_header" in /etc/nginx/sites-enabled/app.conf:7`
- Nguyên nhân: Dòng `proxy_pass http://localhost:8080` thiếu dấu chấm phẩy (`;`) ở cuối chỉ thị, khiến Nginx hiểu nhầm dòng `proxy_set_header` ngay sau là tham số của `proxy_pass`.

## 2. Cấu hình sau khi sửa
```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
