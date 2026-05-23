# Cẩm nang Port, Docker và Nginx Reverse Proxy

> [!NOTE]
> Tài liệu này giải thích từ gốc rễ:
>
> - Port hoạt động như thế nào
> - Docker mapping port ra sao
> - Nginx reverse proxy điều hướng request thế nào
> - Luồng dữ liệu từ Internet vào server
> - Best practices cho môi trường production
>
> **Triển khai thực hành từng bước:** xem [guideline_stepbystep_docker_nginx.md](./guideline_stepbystep_docker_nginx.md).

## Mục lục

- [1. Bản chất về Port](#1-bản-chất-về-port)
- [2. Cơ chế mạng của Docker](#2-cơ-chế-mạng-của-docker)
- [3. Phân tích Port Mapping](#3-phân-tích-port-mapping)
- [4. Nginx Reverse Proxy](#4-nginx-reverse-proxy)
- [5. Kiến trúc Production khuyến nghị](#5-kiến-trúc-production-khuyến-nghị)
- [6. Kiểm tra và gỡ lỗi](#6-kiểm-tra-và-gỡ-lỗi)
- [7. Security checklist](#7-security-checklist)
- [Kết luận](#kết-luận)

---

## 1. Bản chất về Port

### 1.1 Port là gì?

> Nếu IP là địa chỉ tòa nhà thì Port là số căn hộ bên trong tòa nhà.

```text
Client
   ↓
IP Server
   ↓
Port
   ↓
Application
```

#### Một số Port phổ biến

| Port | Dịch vụ | Ghi chú |
|------|---------|---------|
| 22 | SSH | Quản trị server |
| 80 | HTTP | Thường redirect sang 443 |
| 443 | HTTPS | Cổng public chính cho web |
| 3000 | Node.js / dev | Nên bind localhost khi có Nginx |
| 5432 | PostgreSQL | Không publish ra Internet |
| 3306 | MySQL | Không publish ra Internet |
| 6379 | Redis | Không publish ra Internet |

### 1.2 Quy tắc độc quyền Port

> [!WARNING]
> Một port chỉ được **một process** lắng nghe trên cùng một IP (ví dụ `0.0.0.0:3000` hoặc `127.0.0.1:3000`).

```text
Process A → bind 127.0.0.1:3000  ✅

Process B → bind 127.0.0.1:3000  ❌ EADDRINUSE
```

**Lưu ý:** `127.0.0.1:3000` và `0.0.0.0:3000` là hai binding khác nhau; cùng số port nhưng interface khác nhau vẫn có thể gây xung đột tùy cấu hình OS.

---

## 2. Cơ chế mạng của Docker

### 2.1 Mỗi Container là một Network Namespace riêng

```mermaid
graph LR
    A[Frontend Container]
    B[Backend Container]
    C[Redis Container]
    A --> D[172.17.0.2]
    B --> E[172.17.0.3]
    C --> F[172.17.0.4]
```

Hai container có thể cùng lắng nghe port `80` **bên trong** namespace riêng:

```text
172.17.0.2:80   ← Frontend
172.17.0.3:80   ← Backend API
```

Docker coi đây là hai địa chỉ khác nhau.

### 2.2 Cú pháp `-p` (host:container)

```bash
docker run -p <HOST_IP>:<HOST_PORT>:<CONTAINER_PORT>
```

| Thành phần | Ý nghĩa |
|------------|---------|
| `HOST_IP` | Interface trên máy host (`127.0.0.1`, `0.0.0.0`, hoặc IP cụ thể) |
| `HOST_PORT` | Port bạn gọi từ host / Nginx |
| `CONTAINER_PORT` | Port app lắng nghe **trong** container (thường khớp `EXPOSE` trong Dockerfile) |

**Ví dụ:** App trong container listen `80`, bạn muốn Nginx trên host gọi qua `127.0.0.1:3000`:

```bash
docker run -p 127.0.0.1:3000:80 ...
```

### 2.3 Chế độ mạng thường gặp

| Mode | Mô tả ngắn |
|------|------------|
| `bridge` (mặc định) | Container có IP riêng; dùng `-p` để map ra host |
| `host` | Container dùng trực tiếp network stack của host — ít cô lập, cẩn thận xung đột port |
| `none` | Không có mạng — dùng cho job nội bộ |

Production web app thường dùng **bridge** + bind `127.0.0.1` + Nginx reverse proxy.

---

## 3. Phân tích Port Mapping

### 3.1 Publish ra toàn bộ interface (không khuyến nghị cho app)

```bash
docker run -p 3000:80
# tương đương
docker run -p 0.0.0.0:3000:80
```

```text
Internet → IP_PUBLIC:3000 → Container
```

> [!CAUTION]
> Bất kỳ ai trên Internet đều có thể truy cập trực tiếp app, bỏ qua Nginx (SSL, rate limit, logging tập trung).

### 3.2 Chỉ mở Localhost (khuyến nghị)

```bash
docker run -p 127.0.0.1:3000:80
```

```text
Nginx (trên host) → 127.0.0.1:3000 → Container
Internet → ❌ không vào thẳng port 3000
```

| Truy cập từ | Kết quả |
|-------------|---------|
| Process trên cùng server (Nginx) | Có |
| Internet trực tiếp port 3000 | Không |

### 3.3 Nhiều service trên một server

```bash
# Frontend
docker run -d --name fe -p 127.0.0.1:3000:3000 ...

# Backend API
docker run -d --name api -p 127.0.0.1:8080:8080 ...
```

Nginx route theo `server_name` / `location`:

```nginx
location /       { proxy_pass http://127.0.0.1:3000; }
location /api/   { proxy_pass http://127.0.0.1:8080; }
```

---

## 4. Nginx Reverse Proxy

### 4.1 Vai trò

Nginx đóng vai trò:

- Gateway duy nhất cho HTTP/HTTPS (80/443)
- Terminate SSL (Let's Encrypt)
- Ẩn port nội bộ của container
- Tập trung log, rate limit, header bảo mật

### 4.2 Không dùng Nginx

```text
Internet → :3000  (Frontend)
Internet → :8080  (API)
Internet → :9000  (Admin)
```

**Vấn đề:** quá nhiều port public, khó SSL, khó firewall, khó audit.

### 4.3 Có Nginx

```mermaid
graph TD
    A[Internet]
    A --> B[80 / 443]
    B --> C[Nginx]
    C --> D[Frontend 127.0.0.1:3000]
    C --> E[Backend 127.0.0.1:8080]
    C --> F[Admin 127.0.0.1:9000]
```

**Lợi ích:**

- Chỉ mở 22, 80, 443 trên firewall
- SSL một chỗ (Certbot + Nginx)
- Logging và giới hạn request tập trung

### 4.4 Header proxy tối thiểu

```nginx
proxy_set_header Host              $host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

App backend cần đọc `X-Forwarded-Proto` để biết request gốc là HTTPS (cookie secure, redirect URL, v.v.).

---

## 5. Kiến trúc Production khuyến nghị

```mermaid
graph TD
    Internet --> Firewall[UFW / Cloud Firewall]
    Firewall --> Nginx
    Nginx --> Frontend[Frontend container]
    Nginx --> Backend[Backend container]
    Backend --> PostgreSQL[(PostgreSQL)]
    Backend --> Redis[(Redis)]
```

### Trạng thái Port trên server

| Port | Trạng thái | Ghi chú |
|------|------------|---------|
| 22 | Public (hạn chế IP nếu có thể) | SSH |
| 80 | Public | HTTP → redirect HTTPS |
| 443 | Public | HTTPS |
| 3000, 8080, … | Internal (`127.0.0.1`) | Chỉ Nginx / process local |
| 5432, 6379 | Internal | DB/Cache không publish |

---

## 6. Kiểm tra và gỡ lỗi

### 6.1 Xem port đang lắng nghe trên host

```bash
sudo ss -tlnp | grep -E ':80|:443|:3000|:8080'
```

Hoặc:

```bash
sudo lsof -i -P -n | grep LISTEN
```

### 6.2 Xem mapping port của container

```bash
docker ps
docker port <container_name>
docker inspect <container_name> --format '{{json .NetworkSettings.Ports}}' | jq
```

### 6.3 Test từ trong server

```bash
curl -I http://127.0.0.1:3000
curl -I http://app.example.com
```

### 6.4 Lỗi thường gặp

| Triệu chứng | Nguyên nhân có thể | Hướng xử lý |
|-------------|-------------------|-------------|
| `EADDRINUSE` | Port host đã bị chiếm | `ss -tlnp`, đổi `HOST_PORT` hoặc dừng process cũ |
| 502 Bad Gateway | Container chưa chạy / sai port `proxy_pass` | `docker ps`, `curl 127.0.0.1:PORT` |
| Truy cập được `:3000` từ ngoài | Bind `0.0.0.0` thay vì `127.0.0.1` | Chạy lại với `-p 127.0.0.1:3000:...` |
| SSL không hoạt động | DNS chưa trỏ, firewall chặn 80/443 | Kiểm tra A record, `ufw status` |

---

## 7. Security checklist

- [ ] Docker publish chỉ `127.0.0.1` cho app (không `-p 3000:3000` trần)
- [ ] Firewall chỉ mở 22, 80, 443 (và hạn chế 22 theo IP nếu được)
- [ ] PostgreSQL / Redis / MySQL không map ra `0.0.0.0`
- [ ] Nginx reverse proxy + SSL (Let's Encrypt)
- [ ] `proxy_set_header` đầy đủ cho backend
- [ ] Docker `--restart unless-stopped` hoặc `always`
- [ ] Không commit secret vào image; dùng env / secret manager
- [ ] Cập nhật image và OS định kỳ

---

## Kết luận

> [!TIP]
> Kiến trúc production tiêu chuẩn:

```text
Internet
   ↓
80 / 443 (Nginx + SSL)
   ↓
127.0.0.1:PORT (Docker containers)
   ↓
Database / Redis (internal only)
```

- Bảo mật hơn: ít surface attack, DB không public
- Dễ mở rộng: thêm service = thêm container + block Nginx
- Dễ vận hành: SSL và log tập trung tại Nginx

**Bước tiếp theo:** làm theo [Hướng dẫn triển khai từng bước](./guideline_stepbystep_docker_nginx.md).
