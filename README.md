# Bài tập 1 – Xử lý sự cố sập Nginx

![Sơ đồ kiểm tra và khôi phục Nginx](xu-ly-su-co.svg)

Dòng 6 của cấu hình thiếu dấu chấm phẩy sau `proxy_pass http://localhost:8080`. Nginx đọc tiếp chỉ thị ở dòng 7 và báo lỗi tại `proxy_set_header`. Dòng cần sửa trong [app.conf](app.conf) là:

```nginx
proxy_pass http://localhost:8080;
```

Lưu cấu hình đã sửa vào file site đang được bật, sau đó kiểm tra:

```bash
sudo nginx -t
sudo systemctl is-active nginx
```

Nếu kiểm tra cấu hình thành công và Nginx vẫn chạy, dùng reload để nạp cấu hình:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Nếu dịch vụ đã dừng hoặc đang ở trạng thái failed, khởi động lại:

```bash
sudo nginx -t && sudo systemctl restart nginx
```

Kiểm tra dịch vụ sau khi áp dụng:

```bash
sudo systemctl --no-pager status nginx
curl -i -H 'Host: example.com' http://127.0.0.1/
```

Để yêu cầu HTTP trả về phản hồi từ ứng dụng, backend phải lắng nghe tại `localhost:8080`.
