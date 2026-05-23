# Cẩm nang thiết lập Cloudflare Tunnel

Đưa ứng dụng nội bộ (VM, homelab, office) ra Internet an toàn — **không port forward modem**, **không lo IP động**, **HTTPS mặc định** qua Cloudflare Edge.

> [!IMPORTANT]
> Tài liệu hướng dẫn triển khai Cloudflare Tunnel (`cloudflared`) để:
>
> - Public app chạy trên mạng nội bộ / VM / Docker
> - Không mở port inbound trên modem/firewall nhà
> - Che IP thật của server, tận dụng DDoS/WAF của Cloudflare
>
> **So sánh với VPS + Nginx + SSL:** xem [guideline_port_docker_nginx.md](./guideline_port_docker_nginx.md) và [guideline_stepbystep_docker_nginx.md](./guideline_stepbystep_docker_nginx.md).

## Mục lục

- [Tổng quan kiến trúc](#tổng-quan-kiến-trúc)
- [1. Port Forwarding vs Cloudflare Tunnel](#1-port-forwarding-vs-cloudflare-tunnel)
- [2. Nguyên lý hoạt động](#2-nguyên-lý-hoạt-động)
- [3. Chuẩn bị](#3-chuẩn-bị)
- [4. Tạo Tunnel trên Dashboard](#4-tạo-tunnel-trên-dashboard)
- [5. Cài cloudflared trên Ubuntu](#5-cài-cloudflared-trên-ubuntu)
- [6. Cấu hình Public Hostname](#6-cấu-hình-public-hostname)
- [7. Nhiều ứng dụng — một Tunnel](#7-nhiều-ứng-dụng--một-tunnel)
- [8. Tunnel + Docker / Nginx](#8-tunnel--docker--nginx)
- [9. Bảo mật](#9-bảo-mật)
- [10. Lệnh quản trị](#10-lệnh-quản-trị)
- [11. Gỡ lỗi](#11-gỡ-lỗi)
- [Kiến trúc production khuyến nghị](#kiến-trúc-production-khuyến-nghị)
- [Checklist triển khai](#checklist-triển-khai)
- [Khi nào dùng Tunnel vs VPS + Nginx](#khi-nào-dùng-tunnel-vs-vps--nginx)
- [Kết luận](#kết-luận)

---

## Tổng quan kiến trúc

```mermaid
flowchart TD
    User[Người dùng Internet]
    User --> CF[Cloudflare Edge]
    CF --> Tunnel[Cloudflare Tunnel]
    Tunnel --> VM[Ubuntu VM / Server nội bộ]
    VM --> App[App / Nginx / Docker]
    App --> Service[Backend / DB nội bộ]
```

**Điểm khác biệt cốt lõi:** `cloudflared` trên server **chủ động kết nối ra** Cloudflare (outbound). Không cần Internet vào thẳng IP nhà qua port 80/443.

---

## 1. Port Forwarding vs Cloudflare Tunnel

| Tiêu chí | Port Forwarding | Cloudflare Tunnel |
|----------|-----------------|-------------------|
| Hướng kết nối | Inbound (Internet → nhà) | Outbound (server → Cloudflare) |
| Mở port modem | Bắt buộc | Không cần |
| IP động | Dễ gãy khi IP đổi | Tunnel tự reconnect |
| HTTPS | Tự cấu hình (Certbot, …) | Terminate tại Cloudflare Edge |
| DDoS / WAF | Tự xử lý | Có (theo gói Cloudflare) |
| Lộ IP server thật | Có | Ẩn phía sau Cloudflare |
| Phù hợp | VPS có IP public cố định | Homelab, office, VM sau NAT |

### Port Forwarding truyền thống

```text
Internet → IP Public nhà → Modem → Port forward → Server :3000
```

**Nhược điểm:** lộ IP, dễ scan port, tự lo SSL và DDoS, phụ thuộc cấu hình modem.

### Cloudflare Tunnel

```text
Internet → Cloudflare Edge → Tunnel (outbound) → localhost:PORT trên server
```

**Ưu điểm:** không đụng modem, SSL sẵn, quản lý hostname trên Zero Trust Dashboard.

---

## 2. Nguyên lý hoạt động

> [!NOTE]
> Server **không lắng nghe** port 443 ra Internet. Thay vào đó, `cloudflared` giữ kết nối dài tới Cloudflare; request người dùng đi vào Edge rồi được đẩy ngược qua tunnel tới service nội bộ.

### Luồng dữ liệu

1. User truy cập `https://app.mydomain.com`
2. DNS (Cloudflare) trỏ về Cloudflare Edge
3. Edge chuyển request vào Tunnel đã gắn với connector `cloudflared`
4. `cloudflared` forward tới `http://localhost:3000` (hoặc URL cấu hình)
5. App xử lý và trả response ngược lại cùng đường

```mermaid
graph TD
    User[User]
    User --> CF[Cloudflare Edge]
    CF --> Tunnel[Tunnel / cloudflared]
    Tunnel --> VM[Ubuntu VM]
    VM --> Nginx[Nginx tùy chọn]
    Nginx --> App[Application]
```

---

## 3. Chuẩn bị

### Yêu cầu

| Hạng mục | Chi tiết |
|----------|----------|
| Tài khoản Cloudflare | Đăng ký tại [cloudflare.com](https://www.cloudflare.com) |
| Domain | Ví dụ `mydomain.com` |
| DNS | Nameserver domain trỏ về Cloudflare (bắt buộc) |
| Server | Ubuntu (hoặc Linux khác) có ra Internet được |
| Ứng dụng | Đã chạy và listen trên `localhost` (ví dụ `:3000`) |

> [!TIP]
> Kiểm tra DNS: trên Cloudflare Dashboard → domain → **DNS** → bản ghi do Cloudflare quản lý (proxy orange cloud khi cần).

### Zero Trust

Tạo Tunnel nằm trong **Zero Trust** (miễn phí có giới hạn người dùng; đủ cho homelab / dev):

```text
Dashboard → Zero Trust → Networks → Tunnels
```

---

## 4. Tạo Tunnel trên Dashboard

1. Đăng nhập [Cloudflare Dashboard](https://dash.cloudflare.com) → chọn **Zero Trust**
2. **Networks** → **Tunnels** → **Create a tunnel**
3. Chọn loại connector: **Cloudflared**
4. Đặt tên tunnel (ví dụ `ubuntu-homelab`)
5. Copy **install command** hoặc **token** (chỉ hiện một lần — lưu an toàn)

> [!WARNING]
> Token tunnel là secret. Không commit lên Git, không chia sẻ public.

---

## 5. Cài cloudflared trên Ubuntu

### Tải và cài (amd64)

```bash
curl -L --output cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb

sudo dpkg -i cloudflared.deb
cloudflared --version
```

**ARM64** (Raspberry Pi, VM ARM):

```bash
curl -L --output cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb

sudo dpkg -i cloudflared.deb
```

### Đăng ký systemd service

Dùng token từ bước tạo Tunnel (Dashboard cung cấp lệnh sẵn):

```bash
sudo cloudflared service install <TUNNEL_TOKEN>
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

Sau khi boot:

```text
cloudflared → kết nối Cloudflare → Tunnel HEALTHY (thường 10–30 giây)
```

Kiểm tra trên Dashboard: tunnel chuyển trạng thái **Healthy**.

### File cấu hình (tham khảo)

Khi cài bằng token, config thường nằm tại:

```text
/etc/cloudflared/config.yml
/etc/cloudflared/<tunnel-id>.json
```

Không chỉnh tay trừ khi bạn chuyển sang quản lý bằng file config (advanced).

---

## 6. Cấu hình Public Hostname

Trên Tunnel vừa tạo → **Public Hostname** → **Add a public hostname**:

| Trường | Ví dụ | Ghi chú |
|--------|-------|---------|
| Subdomain | `app` | FQDN: `app.mydomain.com` |
| Domain | `mydomain.com` | Domain đã add vào Cloudflare |
| Type | `HTTP` | HTTPS terminate tại Edge |
| URL | `localhost:3000` | Service **trên cùng máy** chạy cloudflared |

> [!TIP]
> Có thể dùng `http://127.0.0.1:3000` thay `localhost:3000` — tương đương trong hầu hết trường hợp.

### Mapping nhiều hostname

| Public Domain | Service nội bộ |
|---------------|----------------|
| `app.mydomain.com` | `localhost:3000` |
| `api.mydomain.com` | `localhost:8080` |
| `admin.mydomain.com` | `localhost:9000` |

```mermaid
graph LR
    A[app.mydomain.com] --> D[localhost:3000]
    B[api.mydomain.com] --> E[localhost:8080]
    C[admin.mydomain.com] --> F[localhost:9000]
```

Mỗi hostname = một dòng **Public Hostname** trên cùng một Tunnel.

### Tùy chọn hữu ích (Dashboard)

| Tùy chọn | Khi nào dùng |
|----------|----------------|
| **No TLS Verify** | Backend dùng HTTPS self-signed nội bộ |
| **HTTP Host Header** | Backend cần `Host` cụ thể |
| **Additional application settings** | Path, headers (tùy phiên bản UI) |

---

## 7. Nhiều ứng dụng — một Tunnel

Một connector `cloudflared` có thể phục vụ nhiều service:

```text
Frontend   → app.mydomain.com    → localhost:3000
Backend    → api.mydomain.com    → localhost:8080
Grafana    → grafana.mydomain.com → localhost:3001
```

**Không cần** tạo tunnel riêng cho từng app (trừ khi tách môi trường / team / vùng mạng khác nhau).

---

## 8. Tunnel + Docker / Nginx

### Docker (khuyến nghị giống guideline Docker)

Container bind localhost, Tunnel trỏ vào port đó:

```bash
docker run -d \
  --name myapp \
  --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  username/myapp:latest
```

Public Hostname URL: `localhost:3000`.

### Nginx trên cùng máy

Nếu đã có Nginx reverse proxy nội bộ:

```text
Tunnel → localhost:80 (Nginx) → 127.0.0.1:3000 / :8080 (containers)
```

Cấu hình Nginx giữ nguyên như [guideline_stepbystep_docker_nginx.md](./guideline_stepbystep_docker_nginx.md); **không cần** Certbot/Let's Encrypt trên máy nhà nếu chỉ expose qua Tunnel (SSL ở Edge).

### Tunnel trên máy khác với app

`localhost` trong Public Hostname = **máy chạy cloudflared**. App trên máy khác trong LAN cần dùng IP nội bộ, ví dụ `http://192.168.1.50:3000` (và đảm bảo firewall LAN cho phép).

---

## 9. Bảo mật

### Không dùng Tunnel

```text
Internet → IP nhà → :3000 (expose trực tiếp)
```

### Dùng Tunnel

```text
Internet → Cloudflare (WAF/DDoS theo gói) → Tunnel → localhost only
```

**Khuyến nghị thêm:**

- Bật **Cloudflare Access** (Zero Trust) để yêu cầu login trước khi vào admin/internal app
- Không publish DB/Redis ra `0.0.0.0` — chỉ `127.0.0.1` hoặc Docker network nội bộ
- Rotate token nếu lộ; tạo tunnel mới nếu cần
- Cập nhật `cloudflared` định kỳ

---

## 10. Lệnh quản trị

```bash
# Trạng thái service
sudo systemctl status cloudflared

# Log realtime
sudo journalctl -u cloudflared -f --no-pager

# Restart / stop / start
sudo systemctl restart cloudflared
sudo systemctl stop cloudflared
sudo systemctl start cloudflared
```

Kỳ vọng `systemctl status`: `active (running)`.

### Cập nhật cloudflared

```bash
curl -L --output cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared.deb
sudo systemctl restart cloudflared
```

---

## 11. Gỡ lỗi

| Triệu chứng | Nguyên nhân có thể | Hướng xử lý |
|-------------|-------------------|-------------|
| Tunnel **Inactive / Down** | Service chưa chạy, token sai | `systemctl status cloudflared`, cài lại token |
| **502** / Error 1033 | App không listen đúng port | `curl http://127.0.0.1:3000` trên server |
| Hostname không resolve | DNS chưa về Cloudflare | Kiểm tra nameserver, bản ghi CNAME tunnel |
| Chỉ lỗi HTTPS | Cấu hình SSL mode Cloudflare | Dashboard → SSL/TLS → Full hoặc Flexible (tùy backend) |
| App chạy trên máy khác | Dùng `localhost` nhầm | Đổi URL sang IP LAN của máy app |

```bash
# App có đang listen không?
sudo ss -tlnp | grep 3000
curl -v http://127.0.0.1:3000

# Log connector
sudo journalctl -u cloudflared -n 100 --no-pager
```

---

## Kiến trúc production khuyến nghị

```mermaid
graph TD
    User[User]
    User --> Cloudflare[Cloudflare Edge]
    Cloudflare --> Tunnel[Tunnel]
    Tunnel --> Nginx[Nginx localhost]
    Nginx --> Frontend[Frontend container]
    Nginx --> Backend[Backend container]
    Backend --> PostgreSQL[(PostgreSQL)]
    Backend --> Redis[(Redis)]
```

- Tunnel → Nginx (một điểm vào) → nhiều container `127.0.0.1`
- DB/Cache không expose ra LAN/Internet

---

## Checklist triển khai

- [ ] Domain dùng nameserver Cloudflare
- [ ] Tunnel trạng thái **Healthy** trên Dashboard
- [ ] `cloudflared` enabled + `active (running)`
- [ ] Public Hostname trỏ đúng `localhost:PORT` (hoặc IP nội bộ đúng máy)
- [ ] `curl` tới service nội bộ thành công trước khi test domain
- [ ] HTTPS qua domain hoạt động
- [ ] Không port forward modem cho app đó
- [ ] Token tunnel không lộ trên repo/public

---

## Khi nào dùng Tunnel vs VPS + Nginx

| Tình huống | Gợi ý |
|------------|--------|
| Server ở nhà / sau NAT / IP động | **Cloudflare Tunnel** |
| VPS có IP public, cần full control SSL/log trên máy | **Nginx + Certbot** ([step-by-step](./guideline_stepbystep_docker_nginx.md)) |
| Cần WAF + ẩn IP + không mở port | **Tunnel** |
| API chỉ nội bộ team, cần SSO | **Tunnel + Cloudflare Access** |

Có thể kết hợp: app production trên VPS dùng Nginx; môi trường dev homelab dùng Tunnel.

---

## Kết luận

> [!TIP]
> Cloudflare Tunnel phù hợp khi bạn muốn public app **không mở cổng inbound**, tận dụng HTTPS và lớp bảo vệ Cloudflare, đặc biệt cho homelab và mạng office.

```text
Internet → Cloudflare Edge (HTTPS) → Tunnel → localhost / Docker / Nginx → Application
```

**Lợi ích chính:** triển khai nhanh, không phụ thuộc IP tĩnh, không cấu hình modem, tích hợp Zero Trust (Access, policies) khi cần mở rộng bảo mật.
