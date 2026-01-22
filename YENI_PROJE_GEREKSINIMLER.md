# AZ-Horoscope v2: Yeni Proje Gereksinimler ve Teknik Mimari

**Tarih:** 22 Ocak 2026  
**Versiyon:** 2.0 (Sıfırdan Başlangıç)  
**Yaklaşım:** MVP-First (Minimum Viable Product)  
**Deployment:** Vercel + Self-Hosted

---

## 🎯 Proje Vizyonu (Güncellenmiş)

**AZ-Horoscope v2**, yapay zeka destekli astroloji platformunun **production-ready, ölçeklenebilir ve self-hosted** versiyonudur. Proje:

- ✅ **Vercel'de** sorunsuz çalışabilir
- ✅ **Kendi sunucusunda** tek komutla kurulabilir
- ✅ **Admin paneli** ile AI modeli yönetimi
- ✅ **Versiyon yönetimi** ile geri dönüş
- ✅ **Veritabanı yedekleme/aktarımı** ile veri taşıyabilir
- ✅ **Ortam değişkenleri yönetimi** admin panelden
- ✅ **MVP-first** yaklaşımla hızlı yayına alma

---

## 📋 Temel Gereksinimler

### 1. Deployment Seçenekleri

#### 1.1 Vercel Deployment
```
Vercel → Next.js App → PostgreSQL (Neon/Supabase) → Gemini API
```
- Serverless functions
- Otomatik scaling
- Built-in monitoring
- Zero configuration

#### 1.2 Self-Hosted Deployment
```
Ubuntu Server → Docker → Next.js + PostgreSQL + Redis
```
- Tek kurulum scripti (`setup.sh`)
- Tüm bağımlılıklar Docker'da
- Otomatik veritabanı kurulumu
- Otomatik SSL sertifikası (Let's Encrypt)

### 2. Admin Paneli Özellikleri

#### 2.1 AI Modeli Yönetimi
```
Admin Panel → AI Settings
├── Model Seçimi (Gemini, OpenAI, Claude, Local LLM)
├── API Key Yönetimi
├── Model Parametreleri (temperature, max_tokens, vb.)
├── Prompt Templates
├── Model Performans Metrikleri
└── Fallback Modeller
```

#### 2.2 Versiyon Yönetimi
```
Admin Panel → Version Management
├── Mevcut Versiyon: v2.1.0
├── Versiyon Geçmişi
│   ├── v2.1.0 (Şu an)
│   ├── v2.0.5
│   ├── v2.0.0
│   └── v1.0.0
├── Geri Dönüş (Rollback)
│   └── "v2.0.5'e geri dön" (Veritabanı + Kod)
└── Otomatik Yedekleme
    └── Her versiyon değişiminde snapshot
```

#### 2.3 Veritabanı Yönetimi
```
Admin Panel → Database Management
├── Yedekleme
│   ├── Manuel Yedekleme (İndir)
│   ├── Otomatik Yedekleme (Günlük/Saatlik)
│   └── Yedek Geçmişi
├── Geri Yükleme
│   ├── Dosyadan Geri Yükle
│   └── Yedek Seçerek Geri Yükle
├── Veri Aktarımı
│   ├── Başka Makineden İçeri Aktar
│   ├── Bu Makineden Dışarı Aktar
│   └── Aktarım Geçmişi
├── Veritabanı İstatistikleri
│   ├── Toplam Boyut
│   ├── Tablo Sayısı
│   ├── Kayıt Sayısı
│   └── Son Yedekleme Tarihi
└── Veritabanı Temizliği
    └── Eski Logları Sil, Cache'i Temizle
```

#### 2.4 Ortam Değişkenleri Yönetimi
```
Admin Panel → Environment Variables
├── Görüntüle (Maskelenmiş)
├── Düzenle
│   ├── DATABASE_URL
│   ├── GOOGLE_API_KEY
│   ├── GEMINI_MODEL
│   ├── NEXTAUTH_SECRET
│   ├── NEXTAUTH_URL
│   └── Diğer Değişkenler
├── Ekle
├── Sil
├── Dışarı Aktar (.env dosyası)
└── İçeri Aktar (.env dosyası)
```

#### 2.5 Sistem Yönetimi
```
Admin Panel → System Management
├── Sistem Durumu
│   ├── CPU Kullanımı
│   ├── RAM Kullanımı
│   ├── Disk Kullanımı
│   ├── Veritabanı Bağlantısı
│   └── API Bağlantıları
├── Loglar
│   ├── Uygulama Logları
│   ├── Error Logları
│   ├── API Logları
│   └── Sistem Logları
├── Hizmetler
│   ├── Next.js Uygulaması
│   ├── PostgreSQL
│   ├── Redis
│   └── Nginx (Self-hosted)
└── Yeniden Başlat
    ├── Uygulamayı Yeniden Başlat
    ├── Veritabanını Yeniden Başlat
    └── Tüm Hizmetleri Yeniden Başlat
```

### 3. Teknik Gereksinimler

#### 3.1 Deployment Ortamları
- **Vercel:** Serverless, otomatik scaling
- **Self-Hosted:** Docker, Ubuntu 22.04+, 2GB RAM minimum

#### 3.2 Veritabanı
- **PostgreSQL 15+** (Vercel: Neon, Self-hosted: Docker)
- **Redis** (Cache, session, rate limiting)
- **Otomatik Yedekleme** (Günlük, Saatlik)

#### 3.3 AI Modelleri
- **Birincil:** Google Gemini 2.5 Flash
- **Alternatif:** OpenAI GPT-4, Anthropic Claude
- **Local:** Ollama (self-hosted için)

#### 3.4 Monitoring & Logging
- **Error Tracking:** Sentry
- **Performance:** Vercel Analytics (Vercel) / Prometheus (Self-hosted)
- **Logging:** Structured JSON logging

---

## 🏗️ Teknik Mimari

### Vercel Deployment
```
┌─────────────────────────────────────────────────────────┐
│                    Vercel Edge Network                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │     Next.js 16 (App Router)                      │  │
│  │  - Serverless Functions                         │  │
│  │  - Static Site Generation                       │  │
│  │  - Incremental Static Regeneration              │  │
│  └──────────────────────────────────────────────────┘  │
│                        │                                │
│  ┌────────────────────┴──────────────────────────────┐ │
│  │                                                  │ │
│  ▼                                                  ▼ │
│ ┌──────────────────┐                    ┌──────────────┐
│ │   Neon Database  │                    │ Google API   │
│ │  (PostgreSQL)    │                    │   (Gemini)   │
│ └──────────────────┘                    └──────────────┘
│
└─────────────────────────────────────────────────────────┘
```

### Self-Hosted Deployment
```
┌──────────────────────────────────────────────────────────┐
│              Ubuntu Server (Docker)                      │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │              Nginx (Reverse Proxy)                 │ │
│  │  - SSL/TLS (Let's Encrypt)                         │ │
│  │  - Load Balancing                                  │ │
│  └────────────────────────────────────────────────────┘ │
│                        │                                 │
│  ┌────────────────────┴──────────────────────────────┐  │
│  │                                                  │   │
│  ▼                                                  ▼   │
│ ┌──────────────────┐                    ┌──────────────┐
│ │  Next.js App     │                    │  PostgreSQL  │
│ │  (Node.js)       │                    │  (Docker)    │
│ │  - API Routes    │                    │              │
│ │  - SSR/SSG       │                    │  Redis       │
│ │  - Admin Panel   │                    │  (Docker)    │
│ └──────────────────┘                    └──────────────┘
│         │                                       │
│         └───────────────────┬───────────────────┘
│                             │
│                    ┌────────▼────────┐
│                    │  Backup Storage  │
│                    │  (Local/Cloud)   │
│                    └──────────────────┘
│
└──────────────────────────────────────────────────────────┘
```

---

## 📦 Teknoloji Seçimleri (En Son Sürümler)

| Kategori | Teknoloji | Versiyon | Neden |
|----------|-----------|---------|-------|
| **Framework** | Next.js | 16.0+ | App Router, SSR, API Routes |
| **Dil** | TypeScript | 5.4+ | Type safety, DX |
| **UI** | shadcn/ui | Latest | Accessible, customizable |
| **Styling** | Tailwind CSS | 4.0+ | Utility-first, performant |
| **Veritabanı** | PostgreSQL | 15+ | Reliable, feature-rich |
| **ORM** | Prisma | 6.0+ | Type-safe, migrations |
| **Cache** | Redis | 7.0+ | Session, rate limiting |
| **Auth** | NextAuth v5 | 5.0+ | Secure, flexible |
| **AI** | Gemini API | Latest | Powerful, cost-effective |
| **Deployment** | Docker | Latest | Consistency, portability |
| **Reverse Proxy** | Nginx | Latest | Performance, security |
| **SSL** | Let's Encrypt | Latest | Free, automated |

---

## 🚀 MVP Kapsamı (İlk Yayın)

### Faz 1: MVP (2-3 Hafta)

**Amaç:** Kullanılabilir, stabil bir sistem yayına almak

#### 1.1 Temel Özellikler
- ✅ Kullanıcı kayıt/giriş (Google OAuth)
- ✅ Burç yorumları (Günlük)
- ✅ Doğum haritası (Temel)
- ✅ Kişisel günlük (CRUD)
- ✅ Profil yönetimi

#### 1.2 Admin Paneli (MVP)
- ✅ Kullanıcı yönetimi
- ✅ Sistem istatistikleri
- ✅ AI Model Seçimi (Gemini/OpenAI)
- ✅ Ortam Değişkenleri (Temel)
- ✅ Veritabanı Yedekleme (Manuel)

#### 1.3 Deployment
- ✅ Vercel deployment (1-click)
- ✅ Self-hosted setup (setup.sh)
- ✅ Docker Compose

#### 1.4 Güvenlik & Monitoring
- ✅ Input validation (Zod)
- ✅ Rate limiting
- ✅ Security headers
- ✅ Basic logging

---

## 📊 Versiyon Yönetimi Sistemi

### Versiyon Yapısı
```
v2.0.0 (Major.Minor.Patch)
├── Major: Büyük özellik değişimleri
├── Minor: Yeni özellikler
└── Patch: Hata düzeltmeleri
```

### Yedekleme Stratejisi
```
Her Versiyon Değişiminde:
├── Kod Snapshot
│   ├── Git commit
│   ├── Docker image
│   └── Release notes
├── Veritabanı Snapshot
│   ├── PostgreSQL dump
│   ├── Tarihli yedek
│   └── Sıkıştırılmış dosya
└── Metadata
    ├── Versiyon numarası
    ├── Tarih/saat
    ├── Değişiklik listesi
    └── Rollback talimatları
```

### Geri Dönüş (Rollback) Süreci
```
Admin Panel → Version Management → v2.0.5'e Geri Dön
│
├── Veritabanı Kontrolü
│   └── Backup var mı? → Evet
│
├── Kod Rollback
│   ├── Docker image v2.0.5'i çek
│   ├── Container'ı durdur
│   ├── Yeni image ile başlat
│   └── Health check yap
│
├── Veritabanı Rollback
│   ├── Backup'ı geri yükle
│   ├── Migrations kontrol et
│   └── Data integrity kontrol et
│
└── Doğrulama
    ├── Sistem sağlık kontrolü
    ├── API testleri
    └── Kullanıcı bildirimi
```

---

## 🔧 Kurulum Seçenekleri

### Seçenek 1: Vercel (Önerilen - Kolay)
```bash
# 1. GitHub'a push et
git push origin main

# 2. Vercel'e bağlan
vercel link

# 3. Ortam değişkenlerini ayarla
# Vercel Dashboard → Settings → Environment Variables

# 4. Deploy et
vercel deploy --prod
```

### Seçenek 2: Self-Hosted (Gelişmiş - Güçlü)
```bash
# 1. Ubuntu Server'a SSH ile bağlan
ssh user@server.com

# 2. Setup script'i indir ve çalıştır
curl -fsSL https://raw.githubusercontent.com/sata2500/az-horoscope/main/setup.sh | bash

# 3. Ortam değişkenlerini ayarla
sudo nano /opt/az-horoscope/.env

# 4. Uygulamayı başlat
sudo systemctl start az-horoscope

# 5. Admin paneline erişim
# https://your-domain.com/admin
```

---

## 📋 Dosya Yapısı (Önerilen)

```
az-horoscope-v2/
├── app/
│   ├── (auth)/                 # Auth sayfaları
│   ├── admin/                  # Admin paneli
│   │   ├── layout.tsx
│   │   ├── page.tsx           # Dashboard
│   │   ├── ai-settings/       # AI Model yönetimi
│   │   ├── database/          # Veritabanı yönetimi
│   │   ├── environment/       # Ortam değişkenleri
│   │   ├── versions/          # Versiyon yönetimi
│   │   ├── system/            # Sistem yönetimi
│   │   └── users/             # Kullanıcı yönetimi
│   ├── api/
│   │   ├── admin/
│   │   │   ├── ai-settings/
│   │   │   ├── database/
│   │   │   ├── environment/
│   │   │   ├── versions/
│   │   │   └── system/
│   │   ├── horoscope/
│   │   ├── journal/
│   │   └── user/
│   ├── dashboard/
│   ├── horoscope/
│   ├── journal/
│   ├── natal-chart/
│   └── layout.tsx
├── components/
│   ├── admin/                 # Admin bileşenleri
│   ├── astrology/
│   ├── journal/
│   └── ui/
├── lib/
│   ├── admin/                 # Admin yardımcıları
│   ├── ai/                    # AI entegrasyonu
│   │   ├── gemini.ts
│   │   ├── openai.ts
│   │   └── ollama.ts
│   ├── backup/                # Yedekleme fonksiyonları
│   ├── database/              # Veritabanı yardımcıları
│   ├── deployment/            # Deployment yardımcıları
│   ├── version/               # Versiyon yönetimi
│   ├── db.ts
│   ├── validations.ts
│   └── utils.ts
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── scripts/
│   ├── setup.sh               # Self-hosted kurulum
│   ├── backup.sh              # Yedekleme script'i
│   ├── restore.sh             # Geri yükleme script'i
│   └── migrate.sh             # Veri aktarımı script'i
├── docker/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── nginx.conf
├── docs/
│   ├── DEPLOYMENT.md          # Deployment rehberi
│   ├── ADMIN_PANEL.md         # Admin paneli rehberi
│   ├── BACKUP_RESTORE.md      # Yedekleme/Geri yükleme
│   ├── MIGRATION.md           # Veri aktarımı
│   └── DEVELOPMENT.md         # Geliştirme rehberi
├── .env.example
├── docker-compose.yml
├── Dockerfile
├── next.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

---

## 🔐 Güvenlik Kontrol Listesi

### Vercel
- [ ] Environment variables güvenli
- [ ] API keys maskelenmiş
- [ ] HTTPS zorunlu
- [ ] Rate limiting aktif
- [ ] Input validation aktif

### Self-Hosted
- [ ] Firewall kuralları
- [ ] SSL sertifikası (Let's Encrypt)
- [ ] SSH key-based auth
- [ ] Regular backups
- [ ] Security updates
- [ ] Fail2ban (brute-force koruma)
- [ ] Nginx security headers

---

## 📈 Başarı Kriterleri (MVP)

- [ ] Vercel'de 1-click deploy
- [ ] Self-hosted'da 1-command setup
- [ ] Admin paneli temel özellikleri
- [ ] Veritabanı yedekleme/geri yükleme
- [ ] Ortam değişkenleri yönetimi
- [ ] AI Model seçimi
- [ ] Zero downtime deployment
- [ ] Otomatik SSL sertifikası
- [ ] Sistem monitoring
- [ ] Error tracking

---

## 🎯 Sonraki Fazlar (MVP Sonrası)

### Faz 2: Gelişmiş Özellikler (1 ay)
- Bildirim sistemi
- Sosyal özellikler
- İstatistikler ve grafikler
- Gelişmiş versiyon yönetimi

### Faz 3: Premium Model (1 ay)
- Stripe entegrasyonu
- Premium özellikler
- Abonelik yönetimi

### Faz 4: Global (1 ay)
- Çoklu dil
- Uluslararası ödeme

### Faz 5: Mobil (2 ay)
- React Native uygulaması
- iOS/Android

---

## 📝 Sonuç

Bu yeni mimari, AZ-Horoscope'u:
- ✅ **Hızlı yayına almaya** (MVP-first)
- ✅ **Kolay yönetmeye** (Admin paneli)
- ✅ **Güvenli tutmaya** (Backup/Restore)
- ✅ **Ölçeklendirmeye** (Vercel + Self-hosted)

olanak sağlayacaktır.

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Onay Bekliyor
