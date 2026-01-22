# AZ-Horoscope v2: Self-Hosted Yol Haritası

**Tarih:** 22 Ocak 2026  
**Versiyon:** 2.0 (Advanced Self-Hosted)  
**Kurulum Süresi:** 5-10 dakika (SSH ile tek komut)  
**Durum:** Production-Ready

---

## 🎯 Özet

**AZ-Horoscope v2 Self-Hosted**, aşağıdaki teknolojiler ile kurulabilen, tamamen otomatik bir deployment sistemidir:

- ✅ **Caddy** - Reverse proxy (Nginx yerine)
- ✅ **GitHub Actions** - Otomatik CI/CD
- ✅ **Cloudflare Tunnel** - Port açmadan yayın
- ✅ **Docker Compose** - Tüm hizmetler containerized
- ✅ **Webhook** - GitHub'dan otomatik deployment
- ✅ **SSH tek komut** - 5 dakikada kurulum

---

## 🚀 Hızlı Başlangıç (SSH ile Tek Komut)

```bash
# 1. SSH ile server'a bağlan
ssh user@your-server.com

# 2. Kurulum script'ini çalıştır
curl -fsSL https://raw.githubusercontent.com/sata2500/az-horoscope-v2/main/scripts/setup.sh | bash

# 3. .env dosyasını düzenle
sudo nano /opt/az-horoscope/.env

# 4. Caddyfile'ı düzenle (domain adı)
sudo nano /opt/az-horoscope/Caddyfile

# 5. Yeniden başlat
sudo systemctl restart az-horoscope

# 6. Erişim
# https://azhoroscope.com
```

**Hepsi bu kadar!** ✨

---

## 📋 Sistem Mimarisi

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Repository                        │
│  • Code, Dockerfile, docker-compose.yml, setup.sh          │
└────────────────┬────────────────────────────────────────────┘
                 │
                 ▼
        ┌────────────────────┐
        │  GitHub Actions    │
        │  (CI/CD Pipeline)  │
        │                    │
        │ • Test & Build     │
        │ • Docker Image     │
        │ • Push to Registry │
        │ • Deploy Webhook   │
        └────────┬───────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│              Ubuntu Server (Self-Hosted)                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Caddy (Reverse Proxy)                   │  │
│  │  • Automatic HTTPS (Let's Encrypt)                  │  │
│  │  • Load Balancing                                    │  │
│  │  • Security Headers                                  │  │
│  └──────────────────────────────────────────────────────┘  │
│                        │                                    │
│  ┌────────────────────┴──────────────────────────────────┐ │
│  │                                                      │  │
│  ▼                                                      ▼  │
│ ┌──────────────────┐                        ┌──────────────┐
│ │  Next.js App     │                        │ PostgreSQL   │
│ │  (Docker)        │                        │ (Docker)     │
│ │  • API Routes    │                        │              │
│ │  • SSR/SSG       │                        │ Redis        │
│ │  • Admin Panel   │                        │ (Docker)     │
│ └──────────────────┘                        └──────────────┘
│         │                                           │
│         └───────────────────────┬───────────────────┘
│                                 │
│                    ┌────────────▼────────────┐
│                    │  Backup Storage         │
│                    │  (Local/Cloud)          │
│                    │  • Daily Backups        │
│                    │  • Version Snapshots    │
│                    └─────────────────────────┘
│
└─────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│         Cloudflare Tunnel (Opsiyonel)                       │
│  • No port forwarding needed                                │
│  • Automatic HTTPS                                          │
│  • DDoS protection                                          │
│  • Zero Trust security                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 📦 Bileşenler

### 1. Caddy (Reverse Proxy)
- Nginx yerine
- Otomatik HTTPS (Let's Encrypt)
- Basit konfigürasyon
- Performant ve güvenli

**Caddyfile:**
```caddyfile
azhoroscope.com {
    reverse_proxy localhost:3000
    encode gzip
    header X-Content-Type-Options nosniff
    header X-Frame-Options DENY
}
```

### 2. Docker Compose
- Next.js App
- PostgreSQL Database
- Redis Cache
- Caddy Reverse Proxy

**Hizmetler:**
- `app` - Next.js uygulaması (port 3000)
- `db` - PostgreSQL veritabanı
- `redis` - Redis cache
- `caddy` - Reverse proxy (port 80, 443)

### 3. GitHub Actions CI/CD
- Kod push edilince otomatik test
- Docker image build ve push
- Server'a deployment webhook gönder
- Health check

**Workflow dosyaları:**
- `test.yml` - Test pipeline
- `build-and-push.yml` - Docker build & push
- `deploy.yml` - Server'a deployment

### 4. Cloudflare Tunnel (Opsiyonel)
- Port açmaya gerek yok
- Otomatik HTTPS
- DDoS koruması
- Global CDN

---

## 🔄 Deployment Flow

```
1. Developer Push
   └─ git push origin main

2. GitHub Actions Triggered
   ├─ Run Tests
   ├─ Type Check
   ├─ Build Docker Image
   ├─ Push to Registry
   └─ Send Webhook

3. Server Webhook Handler
   ├─ Pull Latest Code
   ├─ Pull Latest Image
   ├─ Run Migrations
   ├─ Restart Containers
   └─ Health Check

4. Caddy Routes Traffic
   ├─ SSL Termination
   ├─ Reverse Proxy
   └─ Security Headers

5. Cloudflare Tunnel (Optional)
   ├─ Route to Cloudflare Edge
   ├─ DDoS Protection
   └─ Global CDN
```

---

## 📋 Kurulum Adımları (Detaylı)

### Adım 1: Server Hazırlığı

**Sistem Gereksinimleri:**
- Ubuntu 22.04 LTS veya üzeri
- 2GB RAM minimum
- 10GB disk alanı
- Internet bağlantısı

**Önerilen:**
- 4GB+ RAM
- 20GB+ disk
- Sabit IP adresi

### Adım 2: Kurulum Script'ini Çalıştır

```bash
# SSH ile bağlan
ssh user@your-server.com

# Root olarak çalıştır
sudo bash

# Kurulum script'ini indir ve çalıştır
curl -fsSL https://raw.githubusercontent.com/sata2500/az-horoscope-v2/main/scripts/setup.sh | bash
```

**Script yapacakları:**
1. ✅ Sistem güncellemesi
2. ✅ Docker kurulumu
3. ✅ Docker Compose kurulumu
4. ✅ Proje klasörü oluşturma
5. ✅ Repository klonlama
6. ✅ .env dosyası oluşturma
7. ✅ Docker containers başlatma
8. ✅ Veritabanı migrasyonları
9. ✅ Caddy konfigürasyonu
10. ✅ Systemd service oluşturma
11. ✅ Firewall konfigürasyonu
12. ✅ Fail2ban kurulumu
13. ✅ Cloudflare Tunnel (opsiyonel)

### Adım 3: Konfigürasyon

```bash
# .env dosyasını düzenle
sudo nano /opt/az-horoscope/.env

# Gerekli değişkenler:
# - GOOGLE_API_KEY
# - GOOGLE_CLIENT_ID
# - GOOGLE_CLIENT_SECRET
# - NEXTAUTH_URL (domain adınız)
```

```bash
# Caddyfile'ı düzenle
sudo nano /opt/az-horoscope/Caddyfile

# Domain adını değiştir:
# azhoroscope.com → your-domain.com
```

### Adım 4: Yeniden Başlat

```bash
# Uygulamayı yeniden başlat
sudo systemctl restart az-horoscope

# Durumu kontrol et
sudo docker-compose -f /opt/az-horoscope/docker-compose.yml ps

# Logları izle
sudo docker-compose -f /opt/az-horoscope/docker-compose.yml logs -f
```

### Adım 5: GitHub Webhook Kurulumu

1. GitHub Repository → Settings → Webhooks
2. Add webhook
3. Payload URL: `https://your-domain.com/api/deploy`
4. Content type: `application/json`
5. Secret: `/opt/az-horoscope/.env` dosyasındaki `WEBHOOK_SECRET`
6. Events: Push events
7. Active: ✅

### Adım 6: Cloudflare Tunnel (Opsiyonel)

```bash
# Cloudflared kur
curl -L --output cloudflared.tgz https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.tgz
tar -xzf cloudflared.tgz
sudo mv cloudflared /usr/local/bin/

# Tunnel oluştur
cloudflared tunnel create az-horoscope

# Konfigürasyon
nano ~/.cloudflared/config.yml

# DNS kaydı
cloudflared tunnel route dns az-horoscope azhoroscope.com

# Service
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

---

## 🔐 Güvenlik Ayarları

### Firewall (UFW)
```bash
# SSH
sudo ufw allow 22/tcp

# HTTP/HTTPS (Caddy)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Enable
sudo ufw enable
```

### Fail2ban
```bash
# Brute-force koruması
sudo systemctl status fail2ban

# Logları kontrol et
sudo tail -f /var/log/fail2ban.log
```

### SSL Sertifikası
- Caddy otomatik olarak Let's Encrypt'ten alır
- Renewal otomatik
- Cloudflare Tunnel kullanıyorsanız Caddy'ye gerek yok

---

## 📊 Monitoring ve Maintenance

### Sistem Durumu

```bash
# Container'ları görüntüle
docker-compose -f /opt/az-horoscope/docker-compose.yml ps

# Logları izle
docker-compose -f /opt/az-horoscope/docker-compose.yml logs -f

# Belirli container'ın logları
docker-compose -f /opt/az-horoscope/docker-compose.yml logs -f app

# Resource kullanımı
docker stats
```

### Health Check

```bash
# API health
curl https://azhoroscope.com/api/health

# Database
docker-compose -f /opt/az-horoscope/docker-compose.yml exec db pg_isready

# Redis
docker-compose -f /opt/az-horoscope/docker-compose.yml exec redis redis-cli ping
```

### Yedekleme

```bash
# Manuel yedekleme
docker-compose -f /opt/az-horoscope/docker-compose.yml exec db pg_dump -U az_user az_horoscope > backup.sql

# Geri yükleme
docker-compose -f /opt/az-horoscope/docker-compose.yml exec -T db psql -U az_user az_horoscope < backup.sql
```

---

## 🔄 Güncelleme Prosedürü

### Otomatik Güncelleme (GitHub Actions)
```
1. Developer push
2. GitHub Actions test & build
3. Webhook server'a gönder
4. Server otomatik güncelle
```

### Manuel Güncelleme
```bash
# Server'a SSH ile bağlan
ssh user@your-server.com

# En son kodu çek
cd /opt/az-horoscope
git pull origin main

# Docker image'ı güncelle
docker-compose pull

# Containers'ı yeniden başlat
docker-compose up -d

# Health check
curl https://azhoroscope.com/api/health
```

---

## 🚨 Troubleshooting

### Container'lar başlamıyor
```bash
# Logları kontrol et
docker-compose logs -f

# Container durumu
docker-compose ps

# Specific container
docker-compose logs app
```

### Database bağlantı hatası
```bash
# Database durumu
docker-compose exec db pg_isready

# Database'e bağlan
docker-compose exec db psql -U az_user -d az_horoscope
```

### Caddy SSL hatası
```bash
# Caddy logları
docker-compose logs -f caddy

# Caddyfile syntax kontrol et
docker-compose exec caddy caddy validate --config /etc/caddy/Caddyfile
```

### Cloudflare Tunnel bağlantı hatası
```bash
# Tunnel status
cloudflared tunnel list

# Tunnel info
cloudflared tunnel info az-horoscope

# Logları izle
sudo journalctl -u cloudflared -f
```

---

## 📁 Dosya Yapısı

```
/opt/az-horoscope/
├── app/                    # Next.js uygulaması
├── docker-compose.yml      # Docker Compose config
├── Caddyfile              # Caddy config
├── Dockerfile             # Docker image
├── .env                   # Environment variables
├── .env.example           # Example env
├── backups/               # Veritabanı yedekleri
├── logs/                  # Uygulama logları
├── scripts/
│   ├── setup.sh          # Kurulum script'i
│   ├── deploy.sh         # Deployment script'i
│   ├── backup.sh         # Yedekleme script'i
│   └── restore.sh        # Geri yükleme script'i
└── docs/
    ├── DEPLOYMENT.md
    ├── ADMIN_PANEL.md
    └── TROUBLESHOOTING.md
```

---

## 📚 Dokümantasyon

| Dosya | Amaç |
|-------|------|
| `SELF_HOSTED_ADVANCED_MIMARI.md` | Mimarisi ve bileşenler |
| `SETUP_SCRIPTS.md` | Kurulum script'leri |
| `GITHUB_ACTIONS_CI_CD.md` | CI/CD pipeline |
| `CLOUDFLARE_TUNNEL_SETUP.md` | Cloudflare Tunnel |
| `SELF_HOSTED_YOL_HARİTASI.md` | Bu dosya |

---

## ✅ Kontrol Listesi

Kurulum tamamlandığında:
- [ ] Docker containers çalışıyor
- [ ] Uygulamaya https://your-domain.com adresinden erişebiliyorum
- [ ] Admin paneline giriş yapabiliyorum
- [ ] GitHub Webhook çalışıyor
- [ ] Cloudflare Tunnel (opsiyonel) çalışıyor
- [ ] Yedekleme otomatik çalışıyor
- [ ] Loglar düzgün yazılıyor
- [ ] Health check başarılı
- [ ] SSL sertifikası geçerli

---

## 🎯 Post-Setup Görevleri

### Haftası 1
- [ ] Sistem monitoring kur
- [ ] Backup stratejisi belirle
- [ ] Email bildirimleri ayarla
- [ ] Analytics kur

### Haftası 2
- [ ] Performance optimization
- [ ] Security audit
- [ ] Load testing
- [ ] Disaster recovery plan

### Haftası 3+
- [ ] Yeni özellikler ekle
- [ ] Kullanıcı feedback al
- [ ] Sürüm sürüm geliştir

---

## 🚀 Başarı Kriterleri

- ✅ SSH ile tek komutla kurulum
- ✅ 5-10 dakikada kurulum tamamlanır
- ✅ Otomatik GitHub Actions deployment
- ✅ Cloudflare Tunnel ile port açmaya gerek yok
- ✅ Caddy otomatik HTTPS
- ✅ Zero downtime deployment
- ✅ Otomatik yedekleme
- ✅ Health monitoring
- ✅ Sorunsuz rollback

---

## 💡 İpuçları

1. **SSH Key-based Auth Kullan**
   ```bash
   # Server'da
   ssh-keygen -t ed25519
   cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
   
   # Local'de
   ssh -i ~/.ssh/id_ed25519 user@server.com
   ```

2. **Firewall Kurallarını Kontrol Et**
   ```bash
   sudo ufw status
   ```

3. **Logları Düzenli Kontrol Et**
   ```bash
   docker-compose logs -f --tail 100
   ```

4. **Yedekleri Düzenli Test Et**
   ```bash
   # Yedekten geri yükle ve test et
   ```

5. **Sistem Güncellemelerini Kur**
   ```bash
   sudo apt-get update && sudo apt-get upgrade -y
   ```

---

## 📞 Destek

Sorularınız varsa:
1. Logları kontrol edin
2. Troubleshooting bölümünü okuyun
3. GitHub Issues'a yazın
4. Dokümantasyonu tekrar okuyun

---

## 🎓 Öğrenme Kaynakları

- [Docker Documentation](https://docs.docker.com/)
- [Caddy Documentation](https://caddyserver.com/docs/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)
- [Next.js Deployment](https://nextjs.org/docs/deployment)

---

## 📝 Sürüm Notları

### v2.0.0 (22 Ocak 2026)
- ✅ Caddy reverse proxy
- ✅ GitHub Actions CI/CD
- ✅ Cloudflare Tunnel desteği
- ✅ SSH ile tek komut kurulum
- ✅ Otomatik HTTPS
- ✅ Docker Compose
- ✅ Webhook deployment

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Production-Ready  
**Kurulum Süresi:** 5-10 dakika  
**Zorluk Seviyesi:** Kolay ⭐⭐
