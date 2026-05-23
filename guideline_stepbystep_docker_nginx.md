# Hướng dẫn triển khai ứng dụng: Docker, Docker Hub, Nginx và SSL

> [!IMPORTANT]
> Tài liệu mô tả quy trình triển khai từ:
>
> - Máy local → Docker Hub → Linux server
> - Domain + Nginx reverse proxy + HTTPS (Let's Encrypt)
>
> theo mô hình production thực tế.
>
> **Hiểu sâu về Port / Docker mapping / Nginx:** xem [guideline_port_docker_nginx.md](./guideline_port_docker_nginx.md).

## Mục lục

- [Bản đồ triển khai](#bản-đồ-triển-khai)
- [Bước 1 — Build image tại local](#bước-1--build-image-tại-local)
- [Bước 2 — Chuẩn bị server](#bước-2--chuẩn-bị-server)
- [Bước 3 — Firewall](#bước-3--firewall)
- [Bước 4 — Pull và chạy container](#bước-4--pull-và-chạy-container)
- [Bước 5 — Cài và cấu hình Nginx](#bước-5--cài-và-cấu-hình-nginx)
- [Bước 6 — SSL Let's Encrypt](#bước-6--ssl-lets-encrypt)
- [Bước 7 — Monitoring](#bước-7--monitoring)
- [Bước 8 — Cập nhật phiên bản mới](#bước-8--cập-nhật-phiên-bản-mới)
- [Docker Compose (tùy chọn)](#docker-compose-tùy-chọn)
- [Kiến trúc production](#kiến-trúc-production)
- [Security checklist](#security-checklist)
- [Gỡ lỗi nhanh](#gỡ-lỗi-nhanh)
- [Kết luận](#kết-luận)

---

## Bản đồ triển khai

```mermaid
flowchart LR
    A[Local Machine]
    A --> B[Docker Build]
    B --> C[Docker Hub]
    C --> D[Linux Server]
    D --> E[Docker Container]
    E --> F[Nginx]
    F --> G[SSL]
    G --> H[User]
```

---

## Bước 1 — Build image tại local

### Mục tiêu

Biến source code thành Docker image và đẩy lên Docker Hub.

```text
Source Code → docker build → Image → docker push → Docker Hub
```

> [!TIP]
> Image giống “gói cài đặt” immutable: server chỉ cần `pull` và `run`, không cần copy source lên production.

### Tạo Dockerfile

Ví dụ ứng dụng Node.js:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

| Thành phần | Ý nghĩa |
|------------|---------|
| `FROM` | Base image |
| `WORKDIR` | Thư mục làm việc trong container |
| `COPY` / `RUN` | Cài dependency (tách layer để cache build) |
| `EXPOSE` | Tài liệu hóa port app listen **trong** container |
| `CMD` | Lệnh khởi động mặc định |

> [!NOTE]
> `EXPOSE` không tự mở port ra host; vẫn cần `-p` khi `docker run`.

### Đăng nhập Docker Hub

```bash
docker login
```

Nên dùng **Access Token** thay vì password tài khoản.

### Build image

```bash
docker build -t username/myapp:latest .
docker build -t username/myapp:1.0.0 .   # tag version cụ thể (khuyến nghị)
```

### Push image

```bash
docker push username/myapp:latest
docker push username/myapp:1.0.0
```

---

## Bước 2 — Chuẩn bị server

### Cập nhật hệ thống (Ubuntu)

```bash
sudo apt update && sudo apt upgrade -y
```

### Cài Docker (official repository)

```bash
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Kiểm tra:

```bash
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
# Kỳ vọng: active (running)
```

**Tùy chọn — chạy docker không cần `sudo`:**

```bash
sudo usermod -aG docker $USER
# đăng xuất SSH và đăng nhập lại
```

---

## Bước 3 — Firewall

### Chỉ mở port cần thiết

| Port | Mục đích | Public |
|------|----------|--------|
| 22 | SSH | Có (nên hạn chế IP nếu được) |
| 80 | HTTP | Có |
| 443 | HTTPS | Có |
| 3000 | App | Không — bind `127.0.0.1` |
| 5432 | PostgreSQL | Không |
| 6379 | Redis | Không |

### Cấu hình UFW

> [!WARNING]
> Luôn mở port **22** trước khi `ufw enable`, tránh tự khóa SSH.

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

---

## Bước 4 — Pull và chạy container

### Đăng nhập và pull

```bash
docker login
docker pull username/myapp:latest
```

### Chạy container (bind localhost)

```bash
docker run -d \
  --name myapp \
  --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  -e NODE_ENV=production \
  username/myapp:latest
```

| Tham số | Giải thích |
|---------|------------|
| `-d` | Chạy nền (detached) |
| `--name` | Tên container |
| `--restart unless-stopped` | Tự khởi động lại khi reboot / crash |
| `-p 127.0.0.1:3000:3000` | Chỉ host local truy cập port 3000 |
| `-e` | Biến môi trường (secret nên dùng file/env riêng, không hardcode) |

> [!IMPORTANT]
> **Không dùng** `-p 3000:3000` (mặc định bind `0.0.0.0`) trên production.
>
> **Nên dùng** `-p 127.0.0.1:3000:3000` để Nginx là cổng duy nhất ra Internet.

Kiểm tra:

```bash
docker ps
curl -I http://127.0.0.1:3000
```

---

## Bước 5 — Cài và cấu hình Nginx

### Cài Nginx

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

### DNS

Trỏ bản ghi **A** (và **AAAA** nếu dùng IPv6) của domain về IP public server:

```text
app.example.com  →  A Record  →  IP_SERVER
```

Chờ DNS propagate (vài phút đến vài giờ) trước khi cấp SSL.

### Tạo virtual host

```bash
sudo nano /etc/nginx/sites-available/app.example.com
```

Nội dung mẫu:

```nginx
server {
    listen 80;
    server_name app.example.com www.app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Kích hoạt site:

```bash
sudo ln -s /etc/nginx/sites-available/app.example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

> [!TIP]
> Sau khi chỉnh config hợp lệ, ưu tiên `reload` thay vì `restart` để giảm downtime.

---

## Bước 6 — SSL Let's Encrypt

### Cài Certbot

```bash
sudo apt install -y certbot python3-certbot-nginx
```

### Cấp chứng chỉ

```bash
sudo certbot --nginx -d app.example.com -d www.app.example.com
```

Chọn **redirect HTTP → HTTPS** khi Certbot hỏi.

### Gia hạn tự động

Certbot tạo systemd timer. Kiểm tra:

```bash
sudo systemctl status certbot.timer
sudo certbot renew --dry-run
```

---

## Bước 7 — Monitoring

```bash
# Container đang chạy
docker ps

# Log realtime
docker logs -f --tail 100 myapp

# CPU / RAM
docker stats

# Nginx error log
sudo tail -f /var/log/nginx/error.log
```

---

## Bước 8 — Cập nhật phiên bản mới

### Tại local

```bash
docker build -t username/myapp:latest -t username/myapp:1.0.1 .
docker push username/myapp:latest
docker push username/myapp:1.0.1
```

### Tại server

```bash
docker pull username/myapp:latest
docker stop myapp && docker rm myapp
docker run -d \
  --name myapp \
  --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  -e NODE_ENV=production \
  username/myapp:latest
```

**Zero-downtime (nâng cao):** dùng tag version (`1.0.1`), blue/green hai container + đổi `proxy_pass`, hoặc orchestrator (Compose/Swarm/K8s).

---

## Docker Compose (tùy chọn)

`docker-compose.yml` mẫu trên server:

```yaml
services:
  myapp:
    image: username/myapp:latest
    container_name: myapp
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      NODE_ENV: production
    # env_file:
    #   - .env
```

Triển khai:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Cập nhật:

```bash
docker compose pull && docker compose up -d
```

---

## Kiến trúc production

```mermaid
graph TD
    User[User]
    User --> HTTPS[HTTPS :443]
    HTTPS --> Nginx[Nginx]
    Nginx --> FE[Frontend container]
    Nginx --> API[Backend container]
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis)]
```

---

## Security checklist

- [ ] Container bind `127.0.0.1`, không expose app port ra `0.0.0.0`
- [ ] UFW chỉ 22, 80, 443 (và harden SSH)
- [ ] Nginx reverse proxy + HTTPS
- [ ] DB / Redis không publish port ra Internet
- [ ] `--restart unless-stopped`
- [ ] Secret qua env file / vault, không bake vào image
- [ ] Image tag có version, không chỉ `latest` trên production quan trọng
- [ ] Certbot renew chạy được (`certbot renew --dry-run`)

---

## Gỡ lỗi nhanh

| Vấn đề | Kiểm tra |
|--------|----------|
| 502 Bad Gateway | `docker ps`, `curl http://127.0.0.1:3000`, khớp port trong `proxy_pass` |
| Certbot fail | DNS đã trỏ đúng IP, port 80 mở, không có service khác chiếm 80 |
| Không vào được từ ngoài | `ufw status`, security group cloud (AWS/GCP…) |
| Port 3000 lộ ra Internet | `ss -tlnp`, phải thấy `127.0.0.1:3000` không phải `0.0.0.0:3000` |

Chi tiết lý thuyết port: [guideline_port_docker_nginx.md](./guideline_port_docker_nginx.md).

---

## Kết luận

> [!TIP]
> Luồng production khuyến nghị:

```text
Internet → :443 (Nginx + SSL) → 127.0.0.1:PORT (Docker) → Database nội bộ
```

**Lợi ích:** bảo mật, SSL tập trung, dễ scale thêm service, phù hợp CI/CD (`build` → `push` → `pull` → `up`).
