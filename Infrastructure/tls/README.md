# TLS — NGINX + Let's Encrypt (chỉ production)

NGINX chỉ **giải mã HTTPS** rồi chuyển nguyên request sang Kong. Không route, không rate-limit —
việc đó Kong làm. Máy dev không cần thư mục này (FE gọi thẳng Kong `:8000`).

```
Internet :443 (HTTPS) → tls-proxy (nginx) → http://kong:8000 → BE
Internet :80          → redirect HTTPS (trừ /.well-known/acme-challenge/ cho certbot)
```

Tổng quan hạ tầng: [../README.md](../README.md)

## Điều kiện

- VM có tên miền trỏ về IP công khai; cổng 80 và 443 mở.
- Kong đã chạy (cùng `ticket-system-network`) **trước** NGINX — chạy riêng thư mục này thì không có
  `depends_on` (Kong ở compose khác); prod (`../docker-compose.prod.yml`) có `depends_on: kong service_healthy`.
  NGINX gọi Kong bằng tên service `kong`.
- Thay `your-domain.com` ở **4 chỗ** trong `nginx.conf` (2 `server_name`, `ssl_certificate`, `ssl_certificate_key`)
  bằng đúng tên miền dùng ở `-d` của certbot (prod: `api.<domain>`) — certbot ghi cert vào `live/<tên -d đầu tiên>/`,
  sai một chỗ là NGINX không nạp được cert.

Service `certbot` ở file gốc có `entrypoint: "true"` (để `up` không làm gì) — `run` giữ entrypoint đó, nên chạy
riêng thư mục này phải thêm `--entrypoint certbot`. Prod (`docker-compose.prod.yml` cùng thư mục) đã đặt entrypoint
`certbot` + profile `tools`, lệnh đầy đủ ở comment đầu `../docker-compose.prod.yml` và `DEPLOYMENT.md` mục 1.

## Lần đầu: xin chứng chỉ

NGINX cần chứng chỉ để lên cổng 443 (khối 443 trỏ tới file cert), nên xin chứng chỉ **trước** khi bật NGINX,
bằng chế độ `--standalone` (certbot tự nghe cổng 80, cổng phải còn trống):

```bash
docker compose run --rm -p 80:80 --entrypoint certbot certbot certonly --standalone \
  -d <tên-miền> -m <email> --agree-tos --non-interactive
docker compose up -d nginx
```

Chứng chỉ nằm ở `./certbot/conf` (không commit).

## Gia hạn (90 ngày/lần)

NGINX đang chạy và phục vụ `/.well-known/acme-challenge/` trên cổng 80 → gia hạn bằng webroot:

```bash
docker compose run --rm --entrypoint certbot certbot renew --webroot -w /var/www/certbot
docker compose exec nginx nginx -s reload
```

Nên đặt cron trên VM chạy 2 lệnh này hằng ngày (task 6.4).

Các lệnh trên chạy riêng thư mục này (cần `--entrypoint certbot`, reload qua `docker compose exec nginx`). Trên VM
prod dùng dạng của `DEPLOYMENT.md` mục 1: `$P run --rm certbot renew --webroot -w /var/www/certbot` (prod đã đặt
entrypoint) và `docker exec tls-proxy nginx -s reload` (`tls-proxy` = `container_name` của nginx) — cùng tác dụng.

## Kiểm tra

```bash
docker compose exec nginx nginx -t                  # cú pháp nginx.conf
curl -I http://<tên-miền>                           # 301 → https
curl -I https://<tên-miền>/api/auth/me              # 401 từ BE = đi thông tới Kong và BE
```

## Timeout

`proxy_read_timeout` / `proxy_send_timeout` 60s khớp `read_timeout` / `write_timeout` 60000ms của
service trong `../kong/kong.yml`. Đổi một bên thì đổi cả bên kia.

## Tồn đọng (B29)

NGINX gửi `X-Forwarded-For`, nhưng Kong chưa cấu hình `KONG_TRUSTED_IPS` + `KONG_REAL_IP_HEADER`
→ Kong thấy mọi request đến từ IP của NGINX → rate-limit theo IP thành 1 hạn mức chung cho mọi người.
