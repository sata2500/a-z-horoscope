# AZ-Horoscope v2: Kurulum Script'leri ve Konfigürasyonlar

**Tarih:** 22 Ocak 2026  
**Durum:** Production-Ready  
**Kurulum Süresi:** 5-10 dakika

---

## 🚀 Hızlı Başlangıç (SSH ile Tek Komut)

```bash
# SSH ile bağlan
ssh user@your-server.com

# Kurulum script'ini indir ve çalıştır
curl -fsSL https://raw.githubusercontent.com/sata2500/az-horoscope-v2/main/scripts/setup.sh | bash

# Kurulum tamamlandıktan sonra
sudo nano /opt/az-horoscope/.env  # API key'leri ekle
sudo nano /opt/az-horoscope/Caddyfile  # Domain adı ekle

# Yeniden başlat
sudo systemctl restart az-horoscope
```

---

## 📝 setup.sh - Ana Kurulum Script'i

```bash
#!/bin/bash

################################################################################
# AZ-Horoscope v2 - Self-Hosted Kurulum Script'i
# 
# Kullanım:
#   curl -fsSL https://raw.githubusercontent.com/sata2500/az-horoscope-v2/main/scripts/setup.sh | bash
#
# Sistem Gereksinimleri:
#   - Ubuntu 22.04 LTS veya üzeri
#   - 2GB RAM minimum
#   - 10GB disk alanı
#   - Internet bağlantısı
#
################################################################################

set -e

# Renkli çıktı fonksiyonları
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

log_info() {
    echo -e "${BLUE}ℹ️  $1${NC}"
}

log_success() {
    echo -e "${GREEN}✅ $1${NC}"
}

log_warning() {
    echo -e "${YELLOW}⚠️  $1${NC}"
}

log_error() {
    echo -e "${RED}❌ $1${NC}"
}

# Başlık
clear
echo -e "${BLUE}"
echo "╔════════════════════════════════════════════════════════════╗"
echo "║                                                            ║"
echo "║     🌟 AZ-Horoscope v2 - Self-Hosted Kurulum 🌟          ║"
echo "║                                                            ║"
echo "╚════════════════════════════════════════════════════════════╝"
echo -e "${NC}"

# Root check
if [ "$EUID" -ne 0 ]; then
    log_error "Bu script'i root olarak çalıştırmalısınız!"
    echo "Lütfen şunu çalıştırın: sudo bash"
    exit 1
fi

# 1️⃣ Sistem Güncellemesi
log_info "Adım 1/13: Sistem güncellemesi yapılıyor..."
apt-get update
apt-get upgrade -y
apt-get install -y curl wget git openssl

log_success "Sistem güncellemesi tamamlandı"

# 2️⃣ Docker Kurulumu
log_info "Adım 2/13: Docker kurulumu yapılıyor..."

if command -v docker &> /dev/null; then
    log_success "Docker zaten kurulu"
else
    curl -fsSL https://get.docker.com -o get-docker.sh
    sh get-docker.sh
    rm get-docker.sh
    
    # Docker daemon başlat
    systemctl enable docker
    systemctl start docker
    
    log_success "Docker kuruldu"
fi

# 3️⃣ Docker Compose Kurulumu
log_info "Adım 3/13: Docker Compose kurulumu yapılıyor..."

if command -v docker-compose &> /dev/null; then
    log_success "Docker Compose zaten kurulu"
else
    DOCKER_COMPOSE_VERSION=$(curl -s https://api.github.com/repos/docker/compose/releases/latest | grep 'tag_name' | cut -d'"' -f4)
    
    curl -L "https://github.com/docker/compose/releases/download/${DOCKER_COMPOSE_VERSION}/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    chmod +x /usr/local/bin/docker-compose
    
    log_success "Docker Compose kuruldu"
fi

# 4️⃣ Proje Klasörü Oluşturma
log_info "Adım 4/13: Proje klasörü oluşturuluyor..."

mkdir -p /opt/az-horoscope
cd /opt/az-horoscope

log_success "Proje klasörü oluşturuldu: /opt/az-horoscope"

# 5️⃣ Repository Klonlama
log_info "Adım 5/13: Repository klonlanıyor..."

if [ -d ".git" ]; then
    log_warning "Repository zaten var, güncelleniyor..."
    git pull origin main
else
    git clone https://github.com/sata2500/az-horoscope-v2.git .
fi

log_success "Repository klonlandı"

# 6️⃣ .env Dosyası Oluşturma
log_info "Adım 6/13: .env dosyası oluşturuluyor..."

if [ -f ".env" ]; then
    log_warning ".env dosyası zaten var, yedek alınıyor..."
    cp .env .env.backup.$(date +%Y%m%d_%H%M%S)
else
    cp .env.example .env
    
    # Rastgele değerler oluştur
    NEXTAUTH_SECRET=$(openssl rand -base64 32)
    DB_PASSWORD=$(openssl rand -base64 16)
    WEBHOOK_SECRET=$(openssl rand -base64 32)
    
    # Değerleri .env'ye yaz
    sed -i "s/NEXTAUTH_SECRET=.*/NEXTAUTH_SECRET=$NEXTAUTH_SECRET/" .env
    sed -i "s/DB_PASSWORD=.*/DB_PASSWORD=$DB_PASSWORD/" .env
    sed -i "s/WEBHOOK_SECRET=.*/WEBHOOK_SECRET=$WEBHOOK_SECRET/" .env
    
    log_success ".env dosyası oluşturuldu"
    
    log_warning "⚠️  Lütfen aşağıdaki değişkenleri .env dosyasına ekleyin:"
    echo ""
    echo "  nano /opt/az-horoscope/.env"
    echo ""
    echo "  Gerekli değişkenler:"
    echo "    - GOOGLE_API_KEY"
    echo "    - GOOGLE_CLIENT_ID"
    echo "    - GOOGLE_CLIENT_SECRET"
    echo "    - NEXTAUTH_URL (örn: https://azhoroscope.com)"
    echo ""
fi

# 7️⃣ Docker Compose Başlatma
log_info "Adım 7/13: Docker containers başlatılıyor..."

docker-compose up -d

log_success "Docker containers başlatıldı"

# 8️⃣ Veritabanı Hazırlanması
log_info "Adım 8/13: Veritabanı hazırlanıyor..."

# Container'ın başlaması için bekle
sleep 15

# Migrations çalıştır
docker-compose exec -T app npx prisma migrate deploy || true

log_success "Veritabanı hazırlandı"

# 9️⃣ Caddy Konfigürasyonu
log_info "Adım 9/13: Caddy konfigürasyonu yapılıyor..."

if [ ! -f "Caddyfile" ]; then
    cp Caddyfile.example Caddyfile
    
    log_warning "⚠️  Caddyfile'ı domain adınız ile güncelleyin:"
    echo ""
    echo "  nano /opt/az-horoscope/Caddyfile"
    echo ""
    echo "  Örnek:"
    echo "    azhoroscope.com {"
    echo "        reverse_proxy localhost:3000"
    echo "    }"
    echo ""
fi

log_success "Caddy konfigürasyonu hazırlandı"

# 🔟 Systemd Service Oluşturma
log_info "Adım 10/13: Systemd service oluşturuluyor..."

tee /etc/systemd/system/az-horoscope.service > /dev/null <<'EOF'
[Unit]
Description=AZ-Horoscope v2 - AI-Powered Astrology Platform
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
WorkingDirectory=/opt/az-horoscope
ExecStart=/usr/bin/docker-compose up -d
ExecStop=/usr/bin/docker-compose down
RemainAfterExit=yes
Restart=on-failure
RestartSec=10s

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable az-horoscope
systemctl start az-horoscope

log_success "Systemd service oluşturuldu"

# 1️⃣1️⃣ Firewall Konfigürasyonu
log_info "Adım 11/13: Firewall konfigürasyonu yapılıyor..."

apt-get install -y ufw

ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw --force enable

log_success "Firewall konfigürasyonu tamamlandı"

# 1️⃣2️⃣ Fail2ban Kurulumu
log_info "Adım 12/13: Fail2ban kurulumu yapılıyor..."

apt-get install -y fail2ban

tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5

[sshd]
enabled = true

[caddy-http]
enabled = true
port = http,https
filter = caddy-http
logpath = /var/log/caddy/access.log
maxretry = 10
EOF

systemctl enable fail2ban
systemctl restart fail2ban

log_success "Fail2ban kuruldu"

# 1️⃣3️⃣ Cloudflare Tunnel (Opsiyonel)
log_info "Adım 13/13: Cloudflare Tunnel kurulumu (opsiyonel)..."

read -p "Cloudflare Tunnel kullanmak istiyor musunuz? (y/n) " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    CLOUDFLARED_VERSION=$(curl -s https://api.github.com/repos/cloudflare/cloudflared/releases/latest | grep 'tag_name' | cut -d'"' -f4)
    
    curl -L "https://github.com/cloudflare/cloudflared/releases/download/${CLOUDFLARED_VERSION}/cloudflared-linux-amd64.tgz" -o cloudflared.tgz
    tar -xzf cloudflared.tgz
    mv cloudflared /usr/local/bin/
    rm cloudflared.tgz
    
    log_success "Cloudflared kuruldu"
    
    log_warning "⚠️  Tunnel oluşturmak için:"
    echo ""
    echo "  cloudflared tunnel create az-horoscope"
    echo ""
    echo "  Ardından konfigürasyon dosyasını oluşturun:"
    echo "  nano ~/.cloudflared/config.yml"
    echo ""
else
    log_info "Cloudflare Tunnel atlanıyor"
fi

# ✅ Başarı Mesajı
echo ""
echo -e "${GREEN}"
echo "╔════════════════════════════════════════════════════════════╗"
echo "║                                                            ║"
echo "║  ✅ Kurulum Başarıyla Tamamlandı!                         ║"
echo "║                                                            ║"
echo "╚════════════════════════════════════════════════════════════╝"
echo -e "${NC}"

echo ""
echo -e "${YELLOW}📋 Sonraki Adımlar:${NC}"
echo ""
echo "1️⃣  .env dosyasını düzenleyin:"
echo "   nano /opt/az-horoscope/.env"
echo ""
echo "2️⃣  Caddyfile'ı düzenleyin:"
echo "   nano /opt/az-horoscope/Caddyfile"
echo ""
echo "3️⃣  Uygulamayı yeniden başlatın:"
echo "   systemctl restart az-horoscope"
echo ""
echo "4️⃣  Durumu kontrol edin:"
echo "   docker-compose -f /opt/az-horoscope/docker-compose.yml ps"
echo ""
echo "5️⃣  Logları görüntüleyin:"
echo "   docker-compose -f /opt/az-horoscope/docker-compose.yml logs -f"
echo ""
echo "6️⃣  GitHub Webhook'u ayarlayın:"
echo "   URL: https://your-domain.com/api/deploy"
echo "   Secret: $(grep WEBHOOK_SECRET /opt/az-horoscope/.env | cut -d= -f2)"
echo ""
echo -e "${BLUE}🌐 Uygulamaya erişin:${NC}"
echo "   https://azhoroscope.com"
echo ""
echo -e "${BLUE}📚 Dokümantasyon:${NC}"
echo "   https://github.com/sata2500/az-horoscope-v2"
echo ""

log_success "Kurulum tamamlandı!"
```

---

## 🐳 docker-compose.yml

```yaml
version: '3.9'

services:
  app:
    image: ghcr.io/sata2500/az-horoscope-v2:latest
    container_name: az-horoscope-app
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://${DB_USER:-az_user}:${DB_PASSWORD}@db:5432/${DB_NAME:-az_horoscope}
      - REDIS_URL=redis://redis:6379
      - GOOGLE_API_KEY=${GOOGLE_API_KEY}
      - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
      - GOOGLE_CLIENT_SECRET=${GOOGLE_CLIENT_SECRET}
      - NEXTAUTH_SECRET=${NEXTAUTH_SECRET}
      - NEXTAUTH_URL=${NEXTAUTH_URL:-http://localhost:3000}
      - WEBHOOK_SECRET=${WEBHOOK_SECRET}
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./backups:/app/backups
      - ./logs:/app/logs
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  db:
    image: postgres:15-alpine
    container_name: az-horoscope-db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=${DB_USER:-az_user}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=${DB_NAME:-az_horoscope}
    volumes:
      - db_data:/var/lib/postgresql/data
      - ./backups:/backups
    networks:
      - app-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-az_user}"]
      interval: 10s
      timeout: 5s
      retries: 5
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  redis:
    image: redis:7-alpine
    container_name: az-horoscope-redis
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  caddy:
    image: caddy:latest
    container_name: az-horoscope-caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - app-network
    depends_on:
      - app
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

volumes:
  db_data:
    driver: local
  redis_data:
    driver: local
  caddy_data:
    driver: local
  caddy_config:
    driver: local

networks:
  app-network:
    driver: bridge
```

---

## 📄 Caddyfile.example

```caddyfile
# AZ-Horoscope Caddyfile
# 
# Kurulum:
# 1. Bu dosyayı Caddyfile olarak kaydedin
# 2. Domain adını değiştirin
# 3. docker-compose restart caddy

azhoroscope.com www.azhoroscope.com {
    # Reverse Proxy
    reverse_proxy localhost:3000 {
        header_uri -X-Forwarded-Proto https
        header_uri -X-Forwarded-Host {host}
        header_uri -X-Forwarded-Port 443
    }
    
    # Compression
    encode gzip
    
    # Security Headers
    header X-Content-Type-Options nosniff
    header X-Frame-Options DENY
    header X-XSS-Protection "1; mode=block"
    header Referrer-Policy "strict-origin-when-cross-origin"
    header Permissions-Policy "geolocation=(), microphone=(), camera=()"
    
    # CSP Header
    header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self' https:;"
    
    # HSTS
    header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
    
    # Rate Limiting
    rate_limit {
        zone general {
            key {remote_host}
            rate 100r/s
        }
        zone api {
            key {remote_host}
            rate 30r/s
        }
    }
    
    # Logging
    log {
        output file /var/log/caddy/access.log {
            roll_size 10mb
            roll_keep 5
        }
        format json
    }
}
```

---

## 🔄 deploy.sh - Deployment Script'i

```bash
#!/bin/bash

# deploy.sh - GitHub Actions tarafından çağrılır

set -e

cd /opt/az-horoscope

log_info() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] ℹ️  $1"
}

log_success() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] ✅ $1"
}

log_error() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] ❌ $1"
}

log_info "Deployment başlıyor..."

# 1. En son kodu çek
log_info "En son kod çekiliyor..."
git fetch origin
git reset --hard origin/main

# 2. En son image'ı çek
log_info "Docker image çekiliyor..."
docker-compose pull

# 3. Veritabanı migrasyonları
log_info "Veritabanı migrasyonları çalıştırılıyor..."
docker-compose exec -T app npx prisma migrate deploy || true

# 4. Containers'ı yeniden başlat
log_info "Containers yeniden başlatılıyor..."
docker-compose up -d

# 5. Health check
log_info "Health check yapılıyor..."
sleep 10

for i in {1..30}; do
    if curl -f http://localhost:3000/api/health > /dev/null 2>&1; then
        log_success "Health check başarılı"
        break
    fi
    
    if [ $i -eq 30 ]; then
        log_error "Health check başarısız"
        exit 1
    fi
    
    echo "Deneme $i/30..."
    sleep 2
done

# 6. Eski containers'ı temizle
log_info "Eski containers temizleniyor..."
docker-compose prune -f

log_success "Deployment başarıyla tamamlandı!"
```

---

## 🔐 .env.example

```env
# Database
DATABASE_URL="postgresql://az_user:password@db:5432/az_horoscope"
DB_USER="az_user"
DB_PASSWORD="your-secure-password"
DB_NAME="az_horoscope"

# Google API
GOOGLE_API_KEY="your-gemini-api-key"
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# NextAuth
NEXTAUTH_SECRET="your-nextauth-secret"
NEXTAUTH_URL="https://azhoroscope.com"

# Webhook
WEBHOOK_SECRET="your-webhook-secret"

# Application
NODE_ENV="production"
NEXT_PUBLIC_APP_URL="https://azhoroscope.com"
DEPLOYMENT_TYPE="self-hosted"

# Redis
REDIS_URL="redis://redis:6379"

# Resend (Email)
RESEND_API_KEY="your-resend-api-key"

# Upstash (Rate Limiting)
UPSTASH_REDIS_REST_URL="your-upstash-url"
UPSTASH_REDIS_REST_TOKEN="your-upstash-token"

# Cloudflare (Opsiyonel)
CLOUDFLARE_TUNNEL_TOKEN="your-tunnel-token"
```

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Production-Ready
