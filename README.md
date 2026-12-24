# TechNova CTF

Lab CTF mô phỏng website công ty TechNova (PHP 7.4, Apache) với nhiều lỗ hổng nối tiếp nhau, từ web tới root.

## Chạy

```bash
docker compose up -d --build
```

| Dịch vụ | Địa chỉ |
|---|---|
| Web | http://localhost:8000 |
| SSH | `localhost:2222` |

Mục tiêu: lấy `/home/alice.nguyen/user.txt` và `/root/root.txt`. Hai flag được sinh khi build image.

## Chủ đề thực hành

- Dò đường dẫn ẩn và file sao lưu
- Command injection, vượt blacklist
- JWT dùng khoá yếu
- Lộ thông tin đăng nhập
- Leo thang đặc quyền qua cron

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `*.php`, `common/`, `include/` | Trang công khai |
| `internal/` | Khu vực nội bộ: đăng nhập nhân viên, công cụ mạng, bản sao lưu |
| `Dockerfile`, `entrypoint.sh`, `root_executor.sh`, `generate-*-flag.py` | Dựng môi trường (**có lời giải**, đừng đọc nếu muốn tự làm) |

> Ứng dụng cố ý có lỗ hổng thực thi lệnh. Chỉ chạy trong mạng lab, không mở ra Internet.
