# AZ-Horoscope v2: Cloudflare Tunnel Setup & Security

**Tarih:** 22 Ocak 2026  
**Durum:** Production-Ready  
**Avantajlar:** Port açmaya gerek yok, DDoS koruması, Global CDN

---

## 🎯 Cloudflare Tunnel Nedir?

Cloudflare Tunnel (eski adı Argo Tunnel), sunucunuzun IP adresini internete açmadan, güvenli bir şekilde Cloudflare aracılığıyla erişilmesini sağlar.

### Avantajları
- ✅ **Port açmaya gerek yok** - Firewall kuralları basit
- ✅ **Otomatik HTTPS** - Let's Encrypt'e gerek yok
- ✅ **DDoS Koruması** - Cloudflare'in global ağı
- ✅ **Zero Trust Security** - Kimlik doğrulama, authorization
- ✅ **Global CDN** - Hızlı content delivery
- ✅ **Analytics** - Trafik analizi
- ✅ **WAF** - Web Application Firewall

### Dezavantajları
- ❌ Cloudflare'e bağımlılık
- ❌ Biraz latency eklenebilir
- ❌ Free plan sınırlamaları

---

## 🚀 Kurulum Adımları

### 1. Cloudflare Hesabı Oluşturma

1. https://dash.cloudflare.com/sign-up adresine git
2. E-posta ve şifre ile kayıt ol
3. E-posta doğrulaması yap

### 2. Domain'i Cloudflare'e Ekle

1. Cloudflare Dashboard → Add a site
2. Domain adını gir (azhoroscope.com)
3. Plan seç (Free yeterli)
4. Nameserver'ları güncelle (domain registrar'da)
5. DNS records'u kontrol et

### 3. Cloudflared Kurulumu

```bash
# SSH ile server'a bağlan
ssh user@your-server.com

# Cloudflared indir
curl -L --output cloudflared.tgz https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.tgz

# Extract et
tar -xzf cloudflared.tgz

# System'e kopyala
sudo mv cloudflared /usr/local/bin/

# Çalıştırılabilir yap
sudo chmod +x /usr/local/bin/cloudflared

# Doğrula
cloudflared --version
```

### 4. Tunnel Oluşturma

```bash
# Tunnel oluştur
cloudflared tunnel create az-horoscope

# Çıktı:
# Tunnel credentials written to /root/.cloudflared/az-horoscope.json
# Created tunnel az-horoscope with id abc123...
```

### 5. Konfigürasyon Dosyası

```bash
# Konfigürasyon dosyasını oluştur
nano ~/.cloudflared/config.yml
```

**Dosya içeriği:**
```yaml
tunnel: az-horoscope
credentials-file: /root/.cloudflared/az-horoscope.json

# Ingress rules
ingress:
  # Ana domain
  - hostname: azhoroscope.com
    service: http://localhost:3000
  
  # www subdomain
  - hostname: www.azhoroscope.com
    service: http://localhost:3000
  
  # Admin panel (opsiyonel)
  - hostname: admin.azhoroscope.com
    service: http://localhost:3000
    originRequest:
      # IP whitelist (opsiyonel)
      access:
        required: true
  
  # API (opsiyonel)
  - hostname: api.azhoroscope.com
    service: http://localhost:3000
  
  # Catch-all
  - service: http_status:404
```

### 6. DNS Kaydı Oluşturma

```bash
# CNAME kaydı oluştur
cloudflared tunnel route dns az-horoscope azhoroscope.com

# www subdomain
cloudflared tunnel route dns az-horoscope www.azhoroscope.com

# Admin (opsiyonel)
cloudflared tunnel route dns az-horoscope admin.azhoroscope.com

# Doğrula
cloudflared tunnel list
```

### 7. Systemd Service Oluşturma

```bash
# Service dosyasını oluştur
sudo nano /etc/systemd/system/cloudflared.service
```

**Dosya içeriği:**
```ini
[Unit]
Description=Cloudflare Tunnel
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/root
ExecStart=/usr/local/bin/cloudflared tunnel run az-horoscope
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

```bash
# Service'i etkinleştir
sudo systemctl daemon-reload
sudo systemctl enable cloudflared
sudo systemctl start cloudflared

# Durumu kontrol et
sudo systemctl status cloudflared
```

### 8. Doğrulama

```bash
# Tunnel durumu
cloudflared tunnel list

# Tunnel info
cloudflared tunnel info az-horoscope

# Logları izle
sudo journalctl -u cloudflared -f
```

---

## 🔒 Güvenlik Ayarları

### 1. Cloudflare Dashboard Ayarları

#### SSL/TLS
1. Dashboard → SSL/TLS
2. Encryption level: Full (strict)
3. Minimum TLS Version: 1.2
4. HSTS: Enable (max-age: 31536000)

#### Firewall Rules
1. Dashboard → Security → WAF
2. Managed Rules: Enable
3. Rate Limiting: 100 req/min per IP

#### DDoS Protection
1. Dashboard → Security → DDoS
2. Sensitivity Level: High
3. Advanced DDoS: Enable (Pro plan)

#### Access (Zero Trust)
1. Dashboard → Zero Trust
2. Applications: Add application
3. Authentication: Google OAuth, GitHub, etc.
4. Policies: Define access rules

### 2. Server-side Security

#### Firewall (UFW)
```bash
# SSH sadece Cloudflare IP'lerinden
sudo ufw allow from 173.245.48.0/20 to any port 22

# HTTP/HTTPS (Cloudflare Tunnel kullanıyor)
sudo ufw allow 3000/tcp  # Next.js app

# Enable
sudo ufw enable
```

#### Fail2ban
```bash
# Kurulum
sudo apt-get install fail2ban

# Konfigürasyon
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5

[sshd]
enabled = true

[nextjs-http]
enabled = true
port = 3000
filter = nextjs-http
logpath = /var/log/nextjs.log
maxretry = 10
```

```bash
# Başlat
sudo systemctl enable fail2ban
sudo systemctl restart fail2ban
```

### 3. Application-level Security

#### CORS
```typescript
// lib/cors.ts
export const corsHeaders = {
  "Access-Control-Allow-Origin": "https://azhoroscope.com",
  "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, Authorization",
  "Access-Control-Max-Age": "86400",
}
```

#### Rate Limiting
```typescript
// lib/rate-limit.ts
import { Ratelimit } from "@upstash/ratelimit"
import { Redis } from "@upstash/redis"

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL,
  token: process.env.UPSTASH_REDIS_REST_TOKEN,
})

export const ratelimit = new Ratelimit({
  redis: redis,
  limiter: Ratelimit.slidingWindow(100, "1 h"),
})
```

#### Security Headers
```typescript
// middleware.ts
import { NextResponse } from "next/server"
import type { NextRequest } from "next/server"

export function middleware(request: NextRequest) {
  const response = NextResponse.next()

  // Security Headers
  response.headers.set("X-Content-Type-Options", "nosniff")
  response.headers.set("X-Frame-Options", "DENY")
  response.headers.set("X-XSS-Protection", "1; mode=block")
  response.headers.set(
    "Strict-Transport-Security",
    "max-age=31536000; includeSubDomains; preload"
  )
  response.headers.set(
    "Content-Security-Policy",
    "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'"
  )

  return response
}

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
}
```

---

## 🔄 Cloudflare Tunnel + Caddy

Eğer hem Cloudflare Tunnel hem Caddy kullanmak istiyorsanız:

### Seçenek 1: Cloudflare Tunnel Kullan (Önerilen)
```yaml
# .cloudflared/config.yml
tunnel: az-horoscope
credentials-file: /root/.cloudflared/az-horoscope.json

ingress:
  - hostname: azhoroscope.com
    service: http://localhost:3000
  - service: http_status:404
```

**Avantajları:**
- ✅ Port açmaya gerek yok
- ✅ Otomatik HTTPS
- ✅ DDoS koruması
- ✅ Caddy'ye gerek yok

### Seçenek 2: Caddy + Cloudflare Tunnel
```yaml
# .cloudflared/config.yml
tunnel: az-horoscope
credentials-file: /root/.cloudflared/az-horoscope.json

ingress:
  - hostname: azhoroscope.com
    service: http://localhost:80  # Caddy
  - service: http_status:404
```

```caddyfile
# Caddyfile
azhoroscope.com {
    reverse_proxy localhost:3000
    encode gzip
}
```

**Avantajları:**
- ✅ Caddy'nin ek özellikleri (compression, etc.)
- ✅ Local SSL (Let's Encrypt)
- ✅ Cloudflare DDoS koruması

---

## 📊 Monitoring ve Analytics

### Cloudflare Analytics
1. Dashboard → Analytics & Logs
2. Traffic, Requests, Bandwidth
3. Top Pages, Top Countries
4. Cache Performance

### Server-side Monitoring
```bash
# Tunnel status
cloudflared tunnel info az-horoscope

# Tunnel logs
sudo journalctl -u cloudflared -f

# Real-time logs
cloudflared tunnel run az-horoscope --loglevel debug
```

### Health Check
```bash
# API health
curl https://azhoroscope.com/api/health

# Tunnel connectivity
cloudflared tunnel list

# DNS resolution
nslookup azhoroscope.com
dig azhoroscope.com
```

---

## 🔄 Deployment Flow (Cloudflare Tunnel ile)

```
1. Developer Push
   └─ git push origin main

2. GitHub Actions
   ├─ Test & Build
   ├─ Docker Image
   └─ Deploy Signal

3. Server Webhook
   ├─ Pull Code
   ├─ Pull Image
   ├─ Migrations
   └─ Restart App

4. Cloudflare Tunnel
   ├─ Route Traffic
   ├─ DDoS Protection
   └─ Global CDN

5. User Access
   └─ https://azhoroscope.com
```

---

## 🛠️ Troubleshooting

### Tunnel bağlantı hatası
```bash
# Logları kontrol et
sudo journalctl -u cloudflared -f

# Credentials dosyasını kontrol et
ls -la /root/.cloudflared/

# Tunnel'ı yeniden başlat
sudo systemctl restart cloudflared
```

### DNS kaydı çalışmıyor
```bash
# DNS resolution test et
nslookup azhoroscope.com

# Cloudflare DNS
dig azhoroscope.com @1.1.1.1

# Tunnel route'ları kontrol et
cloudflared tunnel route list
```

### Slow performance
```bash
# Tunnel latency test et
cloudflared tunnel run az-horoscope --loglevel debug

# Cloudflare Analytics'te kontrol et
# Dashboard → Analytics & Logs

# Server performance
docker stats
```

### SSL/TLS hatası
```bash
# Cloudflare SSL ayarları
# Dashboard → SSL/TLS → Overview

# Minimum TLS Version: 1.2
# Encryption level: Full (strict)

# Server'da HTTPS gerek yok (Tunnel handle ediyor)
```

---

## 📋 Checklist

- [ ] Cloudflare hesabı oluşturuldu
- [ ] Domain Cloudflare'e eklendi
- [ ] Nameserver'lar güncellendi
- [ ] Cloudflared kuruldu
- [ ] Tunnel oluşturuldu
- [ ] Konfigürasyon dosyası oluşturuldu
- [ ] DNS kaydı oluşturuldu
- [ ] Systemd service aktif
- [ ] Health check başarılı
- [ ] SSL/TLS ayarları yapıldı
- [ ] Firewall kuralları ayarlandı
- [ ] Fail2ban aktif
- [ ] Analytics kontrol edildi

---

## 🚀 Hızlı Başlangıç

```bash
# 1. Cloudflared kur
curl -L --output cloudflared.tgz https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.tgz
tar -xzf cloudflared.tgz
sudo mv cloudflared /usr/local/bin/

# 2. Tunnel oluştur
cloudflared tunnel create az-horoscope

# 3. Konfigürasyon
cat > ~/.cloudflared/config.yml <<EOF
tunnel: az-horoscope
credentials-file: /root/.cloudflared/az-horoscope.json
ingress:
  - hostname: azhoroscope.com
    service: http://localhost:3000
  - service: http_status:404
EOF

# 4. DNS kaydı
cloudflared tunnel route dns az-horoscope azhoroscope.com

# 5. Service
sudo tee /etc/systemd/system/cloudflared.service > /dev/null <<EOF
[Unit]
Description=Cloudflare Tunnel
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/cloudflared tunnel run az-horoscope
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable cloudflared
sudo systemctl start cloudflared

# 6. Doğrula
cloudflared tunnel list
```

---

## 📚 Kaynaklar

- [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)
- [Cloudflare Zero Trust](https://developers.cloudflare.com/cloudflare-one/)
- [Cloudflare Security](https://www.cloudflare.com/security/)

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Production-Ready
