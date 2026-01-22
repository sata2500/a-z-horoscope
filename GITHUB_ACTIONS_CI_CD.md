# AZ-Horoscope v2: GitHub Actions CI/CD Pipeline

**Tarih:** 22 Ocak 2026  
**Durum:** Production-Ready  
**Otomatik Deployment:** GitHub → Docker → Server

---

## 🎯 Pipeline Akışı

```
Developer Push (main)
    ↓
GitHub Actions Triggered
    ├─ 1. Code Checkout
    ├─ 2. Install Dependencies
    ├─ 3. Run Tests
    ├─ 4. Type Check
    ├─ 5. Lint Check
    ├─ 6. Build Application
    ├─ 7. Build Docker Image
    ├─ 8. Push to Registry
    └─ 9. Deploy to Server
        ├─ Pull Latest Code
        ├─ Pull Latest Image
        ├─ Run Migrations
        ├─ Restart Containers
        └─ Health Check
```

---

## 📋 GitHub Actions Workflow Files

### 1. .github/workflows/test.yml - Test Pipeline

```yaml
name: Test

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: test_db
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Generate Prisma Client
        run: npx prisma generate
      
      - name: Run linter
        run: npm run lint
      
      - name: Type check
        run: npm run type-check
      
      - name: Build application
        run: npm run build
      
      - name: Run tests
        run: npm test
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
```

### 2. .github/workflows/build-and-push.yml - Docker Build & Push

```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [main]
    tags: ['v*']

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix={{branch}}-
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ')
            VCS_REF=${{ github.sha }}
            VERSION=${{ github.ref_name }}
```

### 3. .github/workflows/deploy.yml - Deploy to Server

```yaml
name: Deploy to Self-Hosted

on:
  push:
    branches: [main]
  workflow_run:
    workflows: ["Build and Push Docker Image"]
    types: [completed]

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: github.event_name == 'push' || github.event.workflow_run.conclusion == 'success'
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Deploy via webhook
        run: |
          curl -X POST ${{ secrets.DEPLOY_WEBHOOK_URL }} \
            -H "Authorization: Bearer ${{ secrets.DEPLOY_TOKEN }}" \
            -H "Content-Type: application/json" \
            -H "X-GitHub-Event: push" \
            -H "X-GitHub-Delivery: ${{ github.run_id }}" \
            -d '{
              "version": "${{ github.sha }}",
              "ref": "${{ github.ref }}",
              "actor": "${{ github.actor }}",
              "message": "${{ github.event.head_commit.message }}",
              "timestamp": "'$(date -u +'%Y-%m-%dT%H:%M:%SZ')'"
            }'
      
      - name: Wait for deployment
        run: |
          echo "Deployment webhook gönderildi"
          echo "Server tarafında deployment başlıyor..."
          sleep 30
      
      - name: Health check
        run: |
          for i in {1..30}; do
            if curl -f ${{ secrets.APP_URL }}/api/health > /dev/null 2>&1; then
              echo "✅ Health check başarılı"
              exit 0
            fi
            echo "Deneme $i/30..."
            sleep 5
          done
          echo "❌ Health check başarısız"
          exit 1
      
      - name: Notify on failure
        if: failure()
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '❌ Deployment başarısız oldu. Logları kontrol edin.'
            })
```

---

## 🔐 GitHub Secrets Kurulumu

Repository Settings → Secrets and variables → Actions

### Gerekli Secrets:

```
DEPLOY_WEBHOOK_URL
  Değer: https://your-domain.com/api/deploy

DEPLOY_TOKEN
  Değer: (server tarafında oluşturulan webhook secret)

APP_URL
  Değer: https://azhoroscope.com

DOCKER_REGISTRY_USERNAME
  Değer: (Docker Hub username, opsiyonel)

DOCKER_REGISTRY_PASSWORD
  Değer: (Docker Hub token, opsiyonel)
```

---

## 🔌 Webhook Handler API

Server tarafında `/api/deploy` endpoint'i oluştur:

```typescript
// app/api/deploy/route.ts

import { NextRequest, NextResponse } from "next/server"
import crypto from "crypto"
import { exec } from "child_process"
import { promisify } from "util"

const execAsync = promisify(exec)

const WEBHOOK_SECRET = process.env.WEBHOOK_SECRET || ""

function verifyWebhookSignature(
  payload: string,
  signature: string
): boolean {
  const hmac = crypto.createHmac("sha256", WEBHOOK_SECRET)
  hmac.update(payload)
  const expectedSignature = "sha256=" + hmac.digest("hex")
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  )
}

export async function POST(req: NextRequest) {
  try {
    // 1. Signature doğrulama
    const signature = req.headers.get("x-webhook-signature") || ""
    const payload = await req.text()

    if (!verifyWebhookSignature(payload, signature)) {
      return NextResponse.json(
        { error: "Invalid signature" },
        { status: 401 }
      )
    }

    // 2. Payload'ı parse et
    const data = JSON.parse(payload)

    console.log("🚀 Deployment webhook alındı:", {
      version: data.version,
      ref: data.ref,
      actor: data.actor,
      timestamp: data.timestamp,
    })

    // 3. Deployment script'ini arka planda çalıştır
    execAsync("/opt/az-horoscope/scripts/deploy.sh", {
      cwd: "/opt/az-horoscope",
      timeout: 300000, // 5 dakika
    })
      .then(({ stdout, stderr }) => {
        console.log("✅ Deployment başarılı")
        console.log("STDOUT:", stdout)
        if (stderr) console.error("STDERR:", stderr)
      })
      .catch((error) => {
        console.error("❌ Deployment hatası:", error)
      })

    // 4. Hemen response döndür (deployment arka planda çalışacak)
    return NextResponse.json(
      {
        success: true,
        message: "Deployment başlıyor...",
        version: data.version,
      },
      { status: 202 }
    )
  } catch (error) {
    console.error("Webhook error:", error)
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    )
  }
}
```

---

## 📊 Deployment Status Monitoring

### GitHub Actions Dashboard
- Repository → Actions tab
- Tüm workflow'ları görmek
- Başarılı/başarısız deployment'ları kontrol etmek

### Server Logs
```bash
# Docker logs
docker-compose -f /opt/az-horoscope/docker-compose.yml logs -f app

# Deployment logs
tail -f /opt/az-horoscope/logs/deployment.log

# Systemd logs
journalctl -u az-horoscope -f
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

---

## 🔄 Rollback Prosedürü

Deployment başarısız olursa:

### Otomatik Rollback
```bash
# GitHub Actions'da başarısız olursa
# Önceki image'a geri dön

docker-compose -f /opt/az-horoscope/docker-compose.yml pull
docker-compose -f /opt/az-horoscope/docker-compose.yml down
docker-compose -f /opt/az-horoscope/docker-compose.yml up -d
```

### Manuel Rollback
```bash
# Belirli bir versiyon'a geri dön
cd /opt/az-horoscope

# Önceki commit'e geri dön
git reset --hard <commit-hash>

# Önceki image'ı çek
docker pull ghcr.io/sata2500/az-horoscope-v2:<tag>

# Containers'ı yeniden başlat
docker-compose up -d
```

---

## 📈 Monitoring ve Alerting

### GitHub Actions Notifications
Settings → Notifications → Actions

### Server-side Monitoring
```bash
# CPU/Memory kullanımı
docker stats

# Disk kullanımı
df -h /opt/az-horoscope

# Container durumu
docker-compose ps
```

### Email Notifications
GitHub Actions başarısız olursa otomatik e-posta gönder:

```yaml
- name: Send email on failure
  if: failure()
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 465
    username: ${{ secrets.EMAIL_USERNAME }}
    password: ${{ secrets.EMAIL_PASSWORD }}
    subject: "❌ AZ-Horoscope Deployment Failed"
    to: ${{ secrets.EMAIL_TO }}
    from: GitHub Actions
    body: |
      Deployment başarısız oldu!
      
      Commit: ${{ github.sha }}
      Actor: ${{ github.actor }}
      Branch: ${{ github.ref }}
      
      Logları kontrol edin: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
```

---

## 🛡️ Security Best Practices

### 1. Secrets Management
- ✅ Tüm sensitive data GitHub Secrets'te sakla
- ✅ .env dosyasını Git'e commit etme
- ✅ Webhook secret'ı güvenli tut

### 2. Signature Verification
- ✅ Webhook signature'ı doğrula
- ✅ HMAC-SHA256 kullan
- ✅ Timing-safe comparison yap

### 3. Rate Limiting
- ✅ Webhook'a rate limit ekle
- ✅ Deployment sıklığını kontrol et
- ✅ Spam'dan koru

### 4. Audit Logging
- ✅ Tüm deployment'ları logla
- ✅ Kim, ne zaman, ne yaptı kaydet
- ✅ Veritabanında sakla

---

## 📝 Deployment Checklist

Deployment öncesi:
- [ ] Tüm testler geçti
- [ ] Code review tamamlandı
- [ ] Breaking changes dokümante edildi
- [ ] Database migrations hazır
- [ ] Environment variables güncellendi

Deployment sırasında:
- [ ] GitHub Actions workflow başladı
- [ ] Docker image build edildi
- [ ] Image registry'ye push edildi
- [ ] Webhook server'a gönderildi
- [ ] Server deployment başladı

Deployment sonrası:
- [ ] Health check başarılı
- [ ] API'ler çalışıyor
- [ ] Database bağlantısı OK
- [ ] Loglar temiz
- [ ] Kullanıcılar erişebiliyor

---

## 🚨 Troubleshooting

### GitHub Actions başarısız
```bash
# Logları kontrol et
# Repository → Actions → Failed workflow

# Secrets doğru mu?
# Settings → Secrets and variables

# Workflow dosyası syntax hatası?
# .github/workflows/*.yml dosyaları kontrol et
```

### Deployment webhook başarısız
```bash
# Server logları kontrol et
tail -f /opt/az-horoscope/logs/deployment.log

# Webhook secret doğru mu?
grep WEBHOOK_SECRET /opt/az-horoscope/.env

# Firewall kuralları?
sudo ufw status
```

### Container başlamıyor
```bash
# Docker logs
docker-compose logs -f app

# Container durumu
docker-compose ps

# Health check
docker-compose exec app curl http://localhost:3000/api/health
```

---

## 📚 Kaynaklar

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Docker GitHub Actions](https://github.com/docker/build-push-action)
- [Webhook Security](https://docs.github.com/en/developers/webhooks-and-events/webhooks/securing-your-webhooks)

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Production-Ready
