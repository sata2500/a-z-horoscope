# AZ-Horoscope v2: Advanced Self-Hosted Mimarisi

**Tarih:** 22 Ocak 2026  
**Teknoloji:** Caddy + GitHub Actions + Cloudflare Tunnel  
**Kurulum:** SSH ile tek komut  
**Durum:** Production-Ready

---

## 🎯 Mimari Özeti

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Repository                        │
│  (Kod, Dockerfile, docker-compose.yml, setup.sh)           │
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
        │ • Deploy Signal    │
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
│         Cloudflare Tunnel (Optional)                        │
│  • No port forwarding needed                                │
│  • Automatic HTTPS                                          │
│  • DDoS protection                                          │
│  • Zero Trust security                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔄 Deployment Flow

```
1. Developer Push
   └─ git push origin main

2. GitHub Actions Triggered
   ├─ Run Tests
   ├─ Build Docker Image
   ├─ Push to Docker Registry
   └─ Send Webhook to Server

3. Server Webhook Handler
   ├─ Pull Latest Code
   ├─ Pull Latest Docker Image
   ├─ Run Database Migrations
   ├─ Stop Old Container
   ├─ Start New Container
   └─ Health Check

4. Caddy Reverse Proxy
   ├─ Route Traffic
   ├─ SSL Termination
   └─ Load Balancing

5. Cloudflare Tunnel (Optional)
   ├─ Expose to Internet
   ├─ DDoS Protection
   └─ Zero Trust Security
```

---

## 🏗️ Sistem Bileşenleri

### 1. Caddy (Reverse Proxy)

**Neden Caddy?**
- ✅ Otomatik HTTPS (Let's Encrypt)
- ✅ Basit konfigürasyon
- ✅ Performant
- ✅ Security headers otomatik
- ✅ Reload without downtime
- ✅ JSON API

**Caddyfile Örneği:**
```caddyfile
azhoroscope.com {
    reverse_proxy localhost:3000 {
        header_uri -X-Forwarded-Proto https
        header_uri -X-Forwarded-Host azhoroscope.com
    }
    
    encode gzip
    
    # Security Headers
    header X-Content-Type-Options nosniff
    header X-Frame-Options DENY
    header X-XSS-Protection "1; mode=block"
    header Referrer-Policy "strict-origin-when-cross-origin"
    
    # Rate Limiting
    rate_limit {
        zone general {
            key {remote_host}
            rate 100r/s
        }
    }
}
```

### 2. GitHub Actions CI/CD

**Pipeline Aşamaları:**
1. Code Push
2. Tests (Unit, Integration)
3. Build Docker Image
4. Push to Registry
5. Deploy Signal (Webhook)
6. Health Check

**Workflow Dosyası:**
```yaml
name: Deploy to Self-Hosted

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker Image
        run: docker build -t az-horoscope:${{ github.sha }} .
      
      - name: Push to Registry
        run: |
          docker tag az-horoscope:${{ github.sha }} az-horoscope:latest
          docker push az-horoscope:latest
      
      - name: Deploy to Server
        run: |
          curl -X POST https://your-server.com/api/deploy \
            -H "Authorization: Bearer ${{ secrets.DEPLOY_TOKEN }}" \
            -H "Content-Type: application/json" \
            -d '{"version": "${{ github.sha }}"}'
```

### 3. Cloudflare Tunnel

**Avantajları:**
- ✅ Port açmaya gerek yok
- ✅ Otomatik HTTPS
- ✅ DDoS koruması
- ✅ Zero Trust security
- ✅ Global CDN

**Kurulum:**
```bash
# Cloudflared yükle
curl -L --output cloudflared.tgz https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.tgz
tar -xzf cloudflared.tgz

# Tunnel oluştur
./cloudflared tunnel create az-horoscope

# Konfigürasyon
cat > ~/.cloudflared/config.yml <<EOF
tunnel: az-horoscope
credentials-file: /root/.cloudflared/az-horoscope.json

ingress:
  - hostname: azhoroscope.com
    service: http://localhost:3000
  - service: http_status:404
EOF

# Başlat
./cloudflared tunnel run az-horoscope
```

---

## 📦 Docker Compose Konfigürasyonu

```yaml
version: '3.9'

services:
  app:
    image: az-horoscope:latest
    container_name: az-horoscope-app
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:password@db:5432/az_horoscope
      - REDIS_URL=redis://redis:6379
      - GOOGLE_API_KEY=${GOOGLE_API_KEY}
      - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
      - GOOGLE_CLIENT_SECRET=${GOOGLE_CLIENT_SECRET}
      - NEXTAUTH_SECRET=${NEXTAUTH_SECRET}
      - NEXTAUTH_URL=https://azhoroscope.com
    depends_on:
      - db
      - redis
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

  db:
    image: postgres:15-alpine
    container_name: az-horoscope-db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=az_user
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=az_horoscope
    volumes:
      - db_data:/var/lib/postgresql/data
      - ./backups:/backups
    networks:
      - app-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U az_user"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: az-horoscope-redis
    restart: unless-stopped
    volumes:
      - redis_data:/data
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  caddy:
    image: caddy:latest
    container_name: az-horoscope-caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - app-network
    depends_on:
      - app

volumes:
  db_data:
  redis_data:
  caddy_data:
  caddy_config:

networks:
  app-network:
    driver: bridge
```

---

## 🚀 Otomatik Kurulum Script'i

```bash
#!/bin/bash

# setup.sh - AZ-Horoscope v2 Self-Hosted Kurulum Script'i
# Kullanım: curl -fsSL https://raw.githubusercontent.com/sata2500/az-horoscope-v2/main/setup.sh | bash

set -e

echo "🚀 AZ-Horoscope v2 Self-Hosted Kurulum Başlıyor..."

# Renkli çıktı
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

# 1. Sistem Güncellemesi
echo -e "${YELLOW}1. Sistem güncellemesi yapılıyor...${NC}"
sudo apt-get update
sudo apt-get upgrade -y

# 2. Docker Kurulumu
echo -e "${YELLOW}2. Docker kurulumu yapılıyor...${NC}"
if ! command -v docker &> /dev/null; then
    curl -fsSL https://get.docker.com -o get-docker.sh
    sudo sh get-docker.sh
    sudo usermod -aG docker $USER
    rm get-docker.sh
fi

# 3. Docker Compose Kurulumu
echo -e "${YELLOW}3. Docker Compose kurulumu yapılıyor...${NC}"
if ! command -v docker-compose &> /dev/null; then
    sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    sudo chmod +x /usr/local/bin/docker-compose
fi

# 4. Proje Klasörü Oluşturma
echo -e "${YELLOW}4. Proje klasörü oluşturuluyor...${NC}"
sudo mkdir -p /opt/az-horoscope
cd /opt/az-horoscope

# 5. Repository Klonlama
echo -e "${YELLOW}5. Repository klonlanıyor...${NC}"
sudo git clone https://github.com/sata2500/az-horoscope-v2.git .

# 6. .env Dosyası Oluşturma
echo -e "${YELLOW}6. .env dosyası oluşturuluyor...${NC}"
if [ ! -f .env ]; then
    sudo cp .env.example .env
    
    # Rastgele değerler oluştur
    NEXTAUTH_SECRET=$(openssl rand -base64 32)
    DB_PASSWORD=$(openssl rand -base64 16)
    
    # .env dosyasını güncelle
    sudo sed -i "s/NEXTAUTH_SECRET=.*/NEXTAUTH_SECRET=$NEXTAUTH_SECRET/" .env
    sudo sed -i "s/DB_PASSWORD=.*/DB_PASSWORD=$DB_PASSWORD/" .env
    
    echo -e "${YELLOW}⚠️  .env dosyasını düzenleyin:${NC}"
    echo "sudo nano /opt/az-horoscope/.env"
    echo ""
    echo "Gerekli değişkenler:"
    echo "  - GOOGLE_API_KEY"
    echo "  - GOOGLE_CLIENT_ID"
    echo "  - GOOGLE_CLIENT_SECRET"
    echo "  - NEXTAUTH_URL (domain adınız)"
    echo ""
fi

# 7. Docker Compose Başlatma
echo -e "${YELLOW}7. Docker containers başlatılıyor...${NC}"
sudo docker-compose up -d

# 8. Veritabanı Migrasyonları
echo -e "${YELLOW}8. Veritabanı migrasyonları çalıştırılıyor...${NC}"
sleep 10
sudo docker-compose exec -T app npx prisma migrate deploy

# 9. Caddy Konfigürasyonu
echo -e "${YELLOW}9. Caddy konfigürasyonu yapılıyor...${NC}"
if [ ! -f Caddyfile ]; then
    echo "Caddyfile oluşturuluyor..."
    sudo cp Caddyfile.example Caddyfile
    echo -e "${YELLOW}Caddyfile'ı domain adınız ile güncelleyin:${NC}"
    echo "sudo nano /opt/az-horoscope/Caddyfile"
fi

# 10. Systemd Service Oluşturma
echo -e "${YELLOW}10. Systemd service oluşturuluyor...${NC}"
sudo tee /etc/systemd/system/az-horoscope.service > /dev/null <<EOF
[Unit]
Description=AZ-Horoscope v2
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
WorkingDirectory=/opt/az-horoscope
ExecStart=/usr/bin/docker-compose up -d
ExecStop=/usr/bin/docker-compose down
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable az-horoscope
sudo systemctl start az-horoscope

# 11. Firewall Konfigürasyonu
echo -e "${YELLOW}11. Firewall konfigürasyonu yapılıyor...${NC}"
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw --force enable

# 12. GitHub Webhook Kurulumu
echo -e "${YELLOW}12. GitHub Webhook kurulumu yapılıyor...${NC}"
WEBHOOK_SECRET=$(openssl rand -base64 32)
echo "WEBHOOK_SECRET=$WEBHOOK_SECRET" | sudo tee -a .env > /dev/null

echo -e "${YELLOW}GitHub Webhook URL:${NC}"
echo "https://your-domain.com/api/deploy"
echo ""
echo -e "${YELLOW}Webhook Secret:${NC}"
echo "$WEBHOOK_SECRET"

# 13. Cloudflare Tunnel (Opsiyonel)
echo -e "${YELLOW}13. Cloudflare Tunnel kurulumu (opsiyonel)...${NC}"
read -p "Cloudflare Tunnel kullanmak istiyor musunuz? (y/n) " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    curl -L --output cloudflared.tgz https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.tgz
    tar -xzf cloudflared.tgz
    sudo mv cloudflared /usr/local/bin/
    rm cloudflared.tgz
    
    echo "Cloudflare Tunnel kurulumu tamamlandı."
    echo "Tunnel oluşturmak için:"
    echo "cloudflared tunnel create az-horoscope"
fi

# 14. Başarı Mesajı
echo ""
echo -e "${GREEN}✅ Kurulum tamamlandı!${NC}"
echo ""
echo "Sonraki adımlar:"
echo "1. .env dosyasını düzenleyin:"
echo "   sudo nano /opt/az-horoscope/.env"
echo ""
echo "2. Caddyfile'ı düzenleyin:"
echo "   sudo nano /opt/az-horoscope/Caddyfile"
echo ""
echo "3. Uygulamayı yeniden başlatın:"
echo "   sudo systemctl restart az-horoscope"
echo ""
echo "4. Durumu kontrol edin:"
echo "   sudo docker-compose -f /opt/az-horoscope/docker-compose.yml ps"
echo ""
echo "5. Logları görüntüleyin:"
echo "   sudo docker-compose -f /opt/az-horoscope/docker-compose.yml logs -f"
echo ""
echo "Uygulamaya erişin: https://azhoroscope.com"
```

---

## 🔄 GitHub Actions CI/CD Pipeline

```yaml
name: Build and Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '22'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Type check
        run: npm run type-check
      
      - name: Build
        run: npm run build

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Log in to Container Registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha
      
      - name: Build and push Docker image
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Deploy to self-hosted
        run: |
          curl -X POST ${{ secrets.DEPLOY_WEBHOOK_URL }} \
            -H "Authorization: Bearer ${{ secrets.DEPLOY_TOKEN }}" \
            -H "Content-Type: application/json" \
            -d '{
              "version": "${{ github.sha }}",
              "ref": "${{ github.ref }}",
              "actor": "${{ github.actor }}"
            }'
```

---

## 📡 Cloudflare Tunnel Konfigürasyonu

```bash
# 1. Cloudflared Kurulumu
curl -L --output cloudflared.tgz https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.tgz
tar -xzf cloudflared.tgz
sudo mv cloudflared /usr/local/bin/

# 2. Tunnel Oluşturma
cloudflared tunnel create az-horoscope

# 3. Konfigürasyon Dosyası
cat > ~/.cloudflared/config.yml <<EOF
tunnel: az-horoscope
credentials-file: /root/.cloudflared/az-horoscope.json

ingress:
  - hostname: azhoroscope.com
    service: http://localhost:3000
  - hostname: admin.azhoroscope.com
    service: http://localhost:3000
  - service: http_status:404
EOF

# 4. DNS Kaydı Oluşturma
cloudflared tunnel route dns az-horoscope azhoroscope.com
cloudflared tunnel route dns az-horoscope admin.azhoroscope.com

# 5. Systemd Service
sudo tee /etc/systemd/system/cloudflared.service > /dev/null <<EOF
[Unit]
Description=Cloudflare Tunnel
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/cloudflared tunnel run az-horoscope
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable cloudflared
sudo systemctl start cloudflared

# 6. Durumu Kontrol Et
cloudflared tunnel list
cloudflared tunnel info az-horoscope
```

---

## 🔒 Güvenlik Ayarları

### Firewall (UFW)
```bash
# SSH
sudo ufw allow 22/tcp

# HTTP/HTTPS (Caddy)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Cloudflare Tunnel (opsiyonel)
# Port açmaya gerek yok

# Enable
sudo ufw enable
```

### Fail2ban (Brute-force Koruması)
```bash
# Kurulum
sudo apt-get install fail2ban

# Konfigürasyon
sudo tee /etc/fail2ban/jail.local > /dev/null <<EOF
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
EOF

# Başlat
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

### SSL Sertifikası (Caddy Otomatik)
```
Caddy otomatik olarak Let's Encrypt'ten sertifika alır.
Caddyfile'da domain adı belirtmek yeterli.
```

---

## 📊 Monitoring ve Logging

### Docker Logs
```bash
# Tüm container'ları görüntüle
sudo docker-compose -f /opt/az-horoscope/docker-compose.yml ps

# Logları izle
sudo docker-compose -f /opt/az-horoscope/docker-compose.yml logs -f

# Belirli container'ın logları
sudo docker-compose -f /opt/az-horoscope/docker-compose.yml logs -f app
```

### Health Check
```bash
# API Health
curl https://azhoroscope.com/api/health

# Database
sudo docker-compose -f /opt/az-horoscope/docker-compose.yml exec db pg_isready -U az_user

# Redis
sudo docker-compose -f /opt/az-horoscope/docker-compose.yml exec redis redis-cli ping
```

---

## 🔄 Deployment Akışı

### 1. Developer Pushes Code
```bash
git push origin main
```

### 2. GitHub Actions Triggers
- Tests çalışır
- Docker image build edilir
- Image registry'ye push edilir
- Webhook gönderilir

### 3. Server Webhook Handler
```bash
# /api/deploy endpoint'i
POST /api/deploy
Authorization: Bearer WEBHOOK_SECRET
Content-Type: application/json

{
  "version": "abc123",
  "ref": "refs/heads/main",
  "actor": "developer"
}
```

### 4. Deployment Script
```bash
#!/bin/bash
cd /opt/az-horoscope

# Pull latest code
git pull origin main

# Pull latest image
docker-compose pull

# Run migrations
docker-compose exec -T app npx prisma migrate deploy

# Restart containers
docker-compose up -d

# Health check
curl -f http://localhost:3000/api/health || exit 1
```

### 5. Caddy Routes Traffic
- Incoming request
- SSL termination
- Reverse proxy to app
- Response

### 6. Cloudflare Tunnel (Optional)
- Tunnel to Cloudflare edge
- DDoS protection
- Global CDN
- Zero Trust security

---

## 📋 Kontrol Listesi

- [ ] Docker ve Docker Compose kurulu
- [ ] GitHub Actions workflow yapılandırıldı
- [ ] Webhook secret oluşturuldu
- [ ] .env dosyası dolduruldu
- [ ] Caddyfile domain adı ile güncellendi
- [ ] Firewall kuralları ayarlandı
- [ ] Systemd service aktif
- [ ] Cloudflare Tunnel (opsiyonel) kuruldu
- [ ] Health check'ler çalışıyor
- [ ] Loglar düzgün yazılıyor
- [ ] Backup'lar otomatik çalışıyor

---

## 🚨 Troubleshooting

### Container'lar başlamıyor
```bash
sudo docker-compose logs -f
```

### Database bağlantı hatası
```bash
sudo docker-compose exec db psql -U az_user -d az_horoscope
```

### Caddy SSL hatası
```bash
sudo docker-compose logs -f caddy
```

### Cloudflare Tunnel bağlantı hatası
```bash
cloudflared tunnel info az-horoscope
```

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Production-Ready
