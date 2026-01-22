# AZ-Horoscope v2.0: Kapsamlı Yol Haritası

**Proje Adı:** AZ-Horoscope v2.0  
**Başlangıç Tarihi:** 22 Ocak 2026  
**Hedef:** Global yapay zeka destekli astroloji platformu  
**Yaklaşım:** MVP-First, Sürüm Sürüm Geliştirme  

---

## 📊 Proje Özeti

**AZ-Horoscope**, kullanıcılara astroloji ve yapay zeka teknolojisini birleştirerek kişiselleştirilmiş rehberlik sunan bir platformdur.

### Deployment Seçenekleri
- ✅ **Vercel** - 1-click deployment
- ✅ **Self-Hosted** - SSH ile tek komut kurulum (Caddy + Docker)
- ✅ **Cloudflare Tunnel** - Port açmadan yayın

### Teknoloji Yığını
- **Frontend:** Next.js 16, TypeScript 5.4+, Tailwind CSS, shadcn/ui
- **Backend:** Next.js API Routes, Prisma ORM
- **Veritabanı:** PostgreSQL 15
- **Cache:** Redis 7
- **AI:** Google Gemini 2.5 Flash (Vision + Text)
- **Auth:** NextAuth v5
- **Deployment:** Docker, Docker Compose, GitHub Actions

---

## 🎯 Versiyon Yol Haritası

```
v2.0.0 (MVP)          v2.1.0 (Premium)      v2.2.0 (Advanced)      v2.3.0 (Platform)
├─ Burç Yorumları      ├─ Uyumluluk Analizi   ├─ Tarihsel Analiz      ├─ Mobil Uygulama
├─ Doğum Haritası      ├─ Palmistry          ├─ AI Fine-tuning       ├─ Offline Mod
├─ Palmistry           ├─ Face Analysis      ├─ Custom Prompts       ├─ Batch Processing
├─ Face Analysis       ├─ Kişisel Günlük     ├─ API Marketplace      └─ Sosyal Ağ
├─ Admin Panel         ├─ Email Bildirimleri ├─ Webhook Integration  
├─ Auth Sistemi        ├─ PDF Export         └─ Advanced Analytics   
└─ Self-Hosted         └─ Sosyal Paylaşma                            
```

---

# 📦 v2.0.0: MVP (Minimum Viable Product)

**Hedef:** 6-8 hafta  
**Durum:** Planning  
**Öncelik:** YÜKSEK

## 🎯 v2.0.0 Özellikleri

### 1. Temel Burç Sistemi
**Dosya:** `HOROSCOPE_SYSTEM.md`

#### Günlük Burç Yorumları
```
GET /api/horoscope/daily/{zodiacSign}
├─ Aşk ve İlişkiler
├─ Kariyer ve Para
├─ Sağlık ve Enerji
├─ Genel Tavsiyeler
└─ Şanslı Sayılar/Renkler
```

**Implementasyon:**
- Google Gemini 2.5 Flash ile AI-generated yorumlar
- Türkçe prompt templates
- Günlük cache (24 saat)
- Rate limiting (100 req/hour)

#### Haftalık & Aylık Yorumlar
```
GET /api/horoscope/weekly/{zodiacSign}
GET /api/horoscope/monthly/{zodiacSign}
```

**Implementasyon:**
- Aynı Gemini modeli
- Daha detaylı analizler
- Trend gösterimi

### 2. Doğum Haritası Sistemi
**Dosya:** `BIRTH_CHART_SYSTEM.md`

#### Doğum Bilgisi Girişi
```
POST /api/birth-chart
{
  "name": "string",
  "birthDate": "YYYY-MM-DD",
  "birthTime": "HH:mm",
  "birthLocation": "string",
  "latitude": number,
  "longitude": number
}
```

#### Hesaplamalar
- **Swiss Ephemeris** ile gezegen konumları
- Ev sistemleri (Placidus, Koch, vb.)
- Açılar (aspektler)
- Düğümler ve Lilith

#### Analiz Raporu
```
GET /api/birth-chart/{chartId}/analysis
├─ Güneş İşareti (Ego, Kimlik)
├─ Ay İşareti (Duygular, İç Dünya)
├─ Yükselen İşareti (Dış Görünüş)
├─ Gezegen Konumları
├─ Ev Analizi
├─ Açı Analizi
└─ Genel Yorum (Gemini ile)
```

**Implementasyon:**
- Swiss Ephemeris Python binding
- Prisma ile veritabanı depolaması
- Gemini ile AI yorum oluşturma

### 3. Palmistry (El Okuma)
**Dosya:** `PALMISTRY_FACE_ANALYSIS.md`

#### El Fotoğrafı Yükleme
```
POST /api/analysis/palmistry
Content-Type: multipart/form-data
{
  "file": <image_file>
}
```

#### Analiz Kategorileri
- El şekli (kare, dikdörtgen, üçgen, yuvarlak)
- Temel çizgiler (yaşam, akıl, kalp, kader)
- Minor çizgiler (Apollo, Mercury, Marriage, Travel)
- Tepeler (Venus, Jupiter, Saturn, Apollo, Mercury, Moon, Mars)

#### Rapor
```
{
  "handShape": "square",
  "dominantHand": "right",
  "lifeLineAnalysis": "...",
  "heartLineAnalysis": "...",
  "personalityProfile": "...",
  "lifePathGuidance": "...",
  "careerPotential": "...",
  "relationshipInsights": "...",
  "healthIndicators": "...",
  "financialOutlook": "...",
  "confidenceScore": 0.85
}
```

**Implementasyon:**
- Google Gemini Vision API
- Sharp ile image optimization
- Veritabanı depolaması

### 4. Face Analysis (Yüz Analizi)
**Dosya:** `PALMISTRY_FACE_ANALYSIS.md`

#### Yüz Fotoğrafı Yükleme
```
POST /api/analysis/face
Content-Type: multipart/form-data
{
  "file": <image_file>
}
```

#### Analiz Kategorileri
- Yüz şekli (oval, yuvarlak, kare, dikdörtgen, elmas, üçgen)
- Göz, burun, ağız, çene, kaş analizi
- Kişilik tipi (MBTI, Enneagram)
- Güçlü ve zayıf yönler

#### Rapor
```
{
  "faceShape": "oval",
  "personalityType": "ENFP",
  "temperament": "...",
  "strengths": ["...", "..."],
  "weaknesses": ["...", "..."],
  "relationshipStyle": "...",
  "careerSuggestions": ["...", "..."],
  "overallProfile": "...",
  "confidenceScore": 0.85
}
```

**Implementasyon:**
- Google Gemini Vision API
- Sharp ile image optimization
- Veritabanı depolaması

### 5. Kullanıcı Sistemi
**Dosya:** `AUTH_SYSTEM.md`

#### Kimlik Doğrulama
- Google OAuth 2.0
- Email/Şifre (opsiyonel)
- NextAuth v5

#### Kullanıcı Profili
```
User {
  id: string
  email: string
  name: string
  image: string
  birthDate: Date (opsiyonel)
  birthLocation: string (opsiyonel)
  role: "USER" | "ADMIN"
  createdAt: Date
  updatedAt: Date
}
```

#### Profil Yönetimi
- Kişisel bilgiler güncelleme
- Doğum bilgileri kaydetme
- Tercihler (dil, tema, vb.)

### 6. Admin Panel
**Dosya:** `ADMIN_AI_MODEL_MANAGEMENT.md`

#### AI Model Yönetimi
```
/admin/ai-settings
├── Model Seçimi
│   ├── Palmistry Model
│   ├── Face Analysis Model
│   └── Daily Horoscope Model
├── Model Parametreleri
│   ├── Temperature
│   ├── Max Tokens
│   ├── Top P
│   └── Top K
├── API Key Yönetimi
│   ├── Google API Key
│   ├── Bağlantı Testi
│   └── Key Rotasyonu
└── Kullanım İstatistikleri
    ├── Günlük/Aylık Kullanım
    ├── Analiz Türü Dağılımı
    └── Maliyet Tahmini
```

#### Sistem Yönetimi
```
/admin/system
├── Kullanıcı Yönetimi
├── Sistem Logları
├── Hizmet Durumu
├── Veritabanı Yönetimi
└── Backup & Restore
```

### 7. Self-Hosted Desteği
**Dosya:** `SELF_HOSTED_YOL_HARİTASI.md`

#### Kurulum
```bash
ssh user@server.com
curl -fsSL https://raw.githubusercontent.com/sata2500/az-horoscope-v2/main/scripts/setup.sh | bash
```

#### Bileşenler
- Docker Compose
- Caddy (Reverse Proxy)
- PostgreSQL
- Redis
- Next.js App

#### Özellikler
- Otomatik HTTPS (Let's Encrypt)
- GitHub Actions CI/CD
- Webhook Deployment
- Cloudflare Tunnel (opsiyonel)

### 8. Veritabanı Şeması
**Dosya:** `DATABASE_SCHEMA.md`

```prisma
model User {
  id                String   @id @default(cuid())
  email             String   @unique
  name              String?
  image             String?
  birthDate         DateTime?
  birthLocation     String?
  role              String   @default("USER")
  
  // Relations
  birthCharts       BirthChart[]
  palmistryReadings PalmistryReading[]
  faceAnalysisReadings FaceAnalysisReading[]
  
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
}

model BirthChart {
  id                String   @id @default(cuid())
  userId            String
  user              User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  name              String
  birthDate         DateTime
  birthTime         String
  birthLocation     String
  latitude          Float
  longitude         Float
  
  // Hesaplanan Veriler
  sunSign           String
  moonSign          String
  ascendant         String
  chartData         Json
  
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  
  @@index([userId])
}

model PalmistryReading {
  id                String   @id @default(cuid())
  userId            String
  user              User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  imageUrl          String
  imageHash         String   @unique
  
  handShape         String
  dominantHand      String
  lifeLineAnalysis  String   @db.Text
  heartLineAnalysis String   @db.Text
  headLineAnalysis  String   @db.Text
  fateLineAnalysis  String   @db.Text
  personalityAnalysis String @db.Text
  lifePathAnalysis  String   @db.Text
  careerAnalysis    String   @db.Text
  relationshipAnalysis String @db.Text
  healthAnalysis    String   @db.Text
  financialAnalysis String   @db.Text
  
  confidenceScore   Float
  analysisDetails   Json
  
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  
  @@index([userId])
}

model FaceAnalysisReading {
  id                String   @id @default(cuid())
  userId            String
  user              User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  imageUrl          String
  imageHash         String   @unique
  
  faceShape         String
  personalityType   String
  temperament       String   @db.Text
  characterProfile  String   @db.Text
  strengths         String   @db.Text
  weaknesses        String   @db.Text
  relationshipStyle String   @db.Text
  careerSuggestions String   @db.Text
  overallAnalysis   String   @db.Text
  
  confidenceScore   Float
  analysisDetails   Json
  
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  
  @@index([userId])
}

model AdminSettings {
  id                String   @id @default(cuid())
  
  palmistryModel    String   @default("gemini-2.5-flash")
  faceAnalysisModel String   @default("gemini-2.5-flash")
  horoscopeModel    String   @default("gemini-2.5-flash")
  
  aiTemperature     Float    @default(0.7)
  aiMaxTokens       Int      @default(2000)
  aiTopP            Float    @default(0.9)
  aiTopK            Int      @default(40)
  
  googleApiKey      String   @db.Text
  
  updatedAt         DateTime @updatedAt
}
```

---

## 📋 v2.0.0 Implementasyon Detayları

### Faz 1: Altyapı & Setup (1 hafta)

**Görevler:**
- [ ] Repository oluşturma ve ayarlama
- [ ] Next.js 16 + TypeScript kurulumu
- [ ] Tailwind CSS ve shadcn/ui entegrasyonu
- [ ] Prisma ORM kurulumu
- [ ] PostgreSQL veritabanı oluşturma
- [ ] NextAuth v5 kurulumu
- [ ] Docker & Docker Compose kurulumu
- [ ] GitHub Actions workflow'ları
- [ ] Environment variables ayarlama

**Dosyalar:**
- `package.json`
- `tsconfig.json`
- `next.config.ts`
- `prisma/schema.prisma`
- `docker-compose.yml`
- `Dockerfile`
- `.github/workflows/test.yml`
- `.github/workflows/deploy.yml`

### Faz 2: Kimlik Doğrulama (1 hafta)

**Görevler:**
- [ ] NextAuth v5 konfigürasyonu
- [ ] Google OAuth entegrasyonu
- [ ] Kullanıcı modeli oluşturma
- [ ] Login/Signup sayfaları
- [ ] Profil yönetimi sayfası
- [ ] Session yönetimi
- [ ] Role-based access control

**Dosyalar:**
- `auth.ts`
- `app/auth/login/page.tsx`
- `app/auth/signup/page.tsx`
- `app/profile/page.tsx`
- `middleware.ts`

### Faz 3: Burç Sistemi (1 hafta)

**Görevler:**
- [ ] Gemini API entegrasyonu
- [ ] Prompt templates oluşturma
- [ ] Daily horoscope API endpoint'i
- [ ] Weekly horoscope API endpoint'i
- [ ] Monthly horoscope API endpoint'i
- [ ] Horoscope sayfası UI
- [ ] Caching sistemi
- [ ] Rate limiting

**Dosyalar:**
- `lib/ai/gemini-text.ts`
- `app/api/horoscope/daily/route.ts`
- `app/api/horoscope/weekly/route.ts`
- `app/api/horoscope/monthly/route.ts`
- `app/horoscope/page.tsx`
- `components/horoscope-card.tsx`

### Faz 4: Doğum Haritası (1.5 hafta)

**Görevler:**
- [ ] Swiss Ephemeris kurulumu
- [ ] Doğum haritası hesaplama servisi
- [ ] Birth chart API endpoint'i
- [ ] Birth chart analiz endpoint'i
- [ ] Birth chart sayfası UI
- [ ] Harita görselleştirmesi
- [ ] Detaylı rapor oluşturma
- [ ] PDF export (v2.1'e erteleme)

**Dosyalar:**
- `lib/astrology/ephemeris.ts`
- `lib/astrology/birth-chart.ts`
- `app/api/birth-chart/route.ts`
- `app/api/birth-chart/[id]/analysis/route.ts`
- `app/birth-chart/page.tsx`
- `components/birth-chart-canvas.tsx`

### Faz 5: Palmistry (1 hafta)

**Görevler:**
- [ ] Gemini Vision API entegrasyonu
- [ ] Image processing servisi
- [ ] Palmistry analiz endpoint'i
- [ ] Palmistry sayfası UI
- [ ] Analiz raporu gösterimi
- [ ] Rate limiting
- [ ] Error handling

**Dosyalar:**
- `lib/ai/gemini-vision.ts`
- `app/api/analysis/palmistry/route.ts`
- `app/palmistry/page.tsx`
- `components/palmistry-upload.tsx`
- `components/palmistry-report.tsx`

### Faz 6: Face Analysis (1 hafta)

**Görevler:**
- [ ] Face Analysis analiz endpoint'i
- [ ] Face Analysis sayfası UI
- [ ] Analiz raporu gösterimi
- [ ] Kişilik profili gösterimi
- [ ] Rate limiting
- [ ] Error handling

**Dosyalar:**
- `app/api/analysis/face/route.ts`
- `app/face-analysis/page.tsx`
- `components/face-analysis-upload.tsx`
- `components/face-analysis-report.tsx`

### Faz 7: Admin Panel (1 hafta)

**Görevler:**
- [ ] Admin dashboard oluşturma
- [ ] AI model seçimi bileşenleri
- [ ] Model parametreleri ayarlama
- [ ] API key yönetimi
- [ ] Kullanım istatistikleri
- [ ] Sistem logları
- [ ] Kullanıcı yönetimi

**Dosyalar:**
- `app/admin/page.tsx`
- `app/admin/ai-settings/page.tsx`
- `app/admin/users/page.tsx`
- `components/admin/*`
- `app/api/admin/*`

### Faz 8: Testing & Optimization (1 hafta)

**Görevler:**
- [ ] Unit testler yazma
- [ ] Integration testler yazma
- [ ] E2E testler yazma
- [ ] Performance optimization
- [ ] Security audit
- [ ] SEO optimization
- [ ] Accessibility audit

**Dosyalar:**
- `__tests__/*`
- `e2e/*`
- `playwright.config.ts`

### Faz 9: Deployment & Launch (1 hafta)

**Görevler:**
- [ ] Vercel deployment
- [ ] Self-hosted setup script'i
- [ ] Cloudflare Tunnel kurulumu
- [ ] Domain ayarlama
- [ ] SSL sertifikası
- [ ] Monitoring setup
- [ ] Backup strategy
- [ ] Launch checklist

**Dosyalar:**
- `scripts/setup.sh`
- `Caddyfile`
- `.env.example`
- `DEPLOYMENT.md`

---

## 📅 v2.0.0 Timeline

```
Hafta 1: Altyapı & Setup
├─ Days 1-2: Repository & Next.js kurulumu
├─ Days 3-4: Database & Auth kurulumu
└─ Days 5-7: Docker & CI/CD setup

Hafta 2: Kimlik Doğrulama
├─ Days 1-2: NextAuth kurulumu
├─ Days 3-4: Login/Signup sayfaları
└─ Days 5-7: Profil yönetimi

Hafta 3: Burç Sistemi
├─ Days 1-2: Gemini entegrasyonu
├─ Days 3-4: API endpoint'leri
└─ Days 5-7: UI sayfaları

Hafta 4: Doğum Haritası
├─ Days 1-3: Swiss Ephemeris kurulumu
├─ Days 4-5: API endpoint'leri
└─ Days 6-7: UI sayfaları

Hafta 5: Palmistry
├─ Days 1-2: Gemini Vision entegrasyonu
├─ Days 3-4: API endpoint'i
└─ Days 5-7: UI sayfaları

Hafta 6: Face Analysis
├─ Days 1-2: API endpoint'i
├─ Days 3-4: UI sayfaları
└─ Days 5-7: Rapor gösterimi

Hafta 7: Admin Panel
├─ Days 1-3: Dashboard & model yönetimi
├─ Days 4-5: Kullanıcı yönetimi
└─ Days 6-7: Istatistikler

Hafta 8: Testing & Optimization
├─ Days 1-3: Unit & Integration testler
├─ Days 4-5: Performance optimization
└─ Days 6-7: Security audit

Hafta 9: Deployment & Launch
├─ Days 1-2: Vercel deployment
├─ Days 3-4: Self-hosted setup
├─ Days 5-6: Monitoring & backup
└─ Days 7: Launch
```

---

# 📦 v2.1.0: Premium Features

**Hedef:** 4-6 hafta (v2.0.0 sonrası)  
**Durum:** Backlog  
**Öncelik:** YÜKSEK

## 🎯 v2.1.0 Özellikleri

### 1. Uyumluluk Analizi
```
POST /api/compatibility
{
  "user1BirthChartId": "...",
  "user2BirthChartId": "..."
}

Response:
{
  "overallScore": 85,
  "sunCompatibility": 90,
  "moonCompatibility": 80,
  "venusCompatibility": 85,
  "marsCompatibility": 75,
  "analysis": "...",
  "recommendations": ["..."]
}
```

### 2. Kişisel Günlük
```
POST /api/diary
{
  "date": "2026-01-22",
  "mood": "happy",
  "entry": "...",
  "tags": ["love", "career"]
}

GET /api/diary?month=2026-01
```

### 3. Email Bildirimleri
```
Admin Panel → Email Settings
├── Daily Horoscope Email
├── Weekly Digest
├── Monthly Report
└── Special Events
```

### 4. PDF Export
```
GET /api/export/birth-chart/{chartId}/pdf
GET /api/export/palmistry/{readingId}/pdf
GET /api/export/face-analysis/{readingId}/pdf
```

### 5. Sosyal Paylaşma
```
- Share to Twitter
- Share to Facebook
- Share to WhatsApp
- Generate shareable link
```

---

# 📦 v2.2.0: Advanced Features

**Hedef:** 4-6 hafta (v2.1.0 sonrası)  
**Durum:** Backlog  
**Öncelik:** ORTA

## 🎯 v2.2.0 Özellikleri

### 1. Tarihsel Analiz
```
GET /api/birth-chart/{chartId}/history
├── Transits (Geçişler)
├── Progressions (İlerlemeler)
├── Directions (Yönlendirmeler)
└── Solar Returns (Güneş Dönüşleri)
```

### 2. AI Fine-tuning
- Custom model training
- User-specific prompts
- Personalized analysis

### 3. Custom Prompts
```
Admin Panel → Prompt Management
├── Create custom prompts
├── Test prompts
├── Version control
└── A/B testing
```

### 4. API Marketplace
```
/api/marketplace
├── Third-party integrations
├── Plugin system
├── Webhook support
└── API documentation
```

### 5. Advanced Analytics
```
/admin/analytics
├── User behavior
├── Feature usage
├── Conversion tracking
└── Revenue analytics
```

---

# 📦 v2.3.0: Platform Expansion

**Hedef:** 6-8 hafta (v2.2.0 sonrası)  
**Durum:** Backlog  
**Öncelik:** ORTA

## 🎯 v2.3.0 Özellikleri

### 1. Mobil Uygulama
- React Native + Expo
- iOS & Android
- Offline support
- Push notifications

### 2. Offline Mod
- Local data sync
- Offline analysis
- Sync when online

### 3. Batch Processing
- Bulk horoscope generation
- Scheduled reports
- Background jobs

### 4. Sosyal Ağ
- User profiles
- Follow system
- Comments & likes
- Messaging

---

## 🔧 Teknik Gereksinimler

### Zorunlu Bağımlılıklar
```json
{
  "next": "^16.0.0",
  "react": "^19.0.0",
  "typescript": "^5.4.0",
  "prisma": "^6.0.0",
  "@google/generative-ai": "latest",
  "next-auth": "^5.0.0",
  "tailwindcss": "^4.0.0",
  "@hookform/resolvers": "latest",
  "zod": "latest",
  "sharp": "latest",
  "redis": "latest"
}
```

### Opsiyonel Bağımlılıklar
```json
{
  "pymeeus": "^0.5.0",
  "ephem": "^4.1.0",
  "plotly": "latest",
  "pdfkit": "latest"
}
```

---

## 🔐 Güvenlik Gereksinimleri

- ✅ OWASP Top 10 uyumluluğu
- ✅ Rate limiting (API & UI)
- ✅ CORS configuration
- ✅ CSRF protection
- ✅ SQL injection prevention (Prisma)
- ✅ XSS protection
- ✅ Content Security Policy
- ✅ Secure headers
- ✅ Input validation (Zod)
- ✅ Authentication & Authorization

---

## 📊 Performans Gereksinimleri

| Metrik | Hedef |
|--------|-------|
| Page Load Time | < 2s |
| API Response Time | < 500ms |
| Horoscope Generation | < 5s |
| Birth Chart Calculation | < 3s |
| Palmistry Analysis | < 5s |
| Face Analysis | < 5s |
| Database Query | < 100ms |
| Uptime | > 99.9% |

---

## 📈 Ölçüm Metrikleri

### Teknik Metrikler
- Page load time
- API response time
- Error rate
- Uptime
- Database performance
- Cache hit rate

### İş Metrikleri
- User acquisition
- User retention
- Feature adoption
- Conversion rate
- Revenue per user
- Customer satisfaction

---

## 🚀 Launch Checklist (v2.0.0)

### Pre-Launch (1 hafta önce)
- [ ] All features implemented
- [ ] All tests passing
- [ ] Security audit completed
- [ ] Performance optimized
- [ ] Documentation complete
- [ ] Admin panel tested
- [ ] Monitoring setup
- [ ] Backup strategy ready

### Launch Day
- [ ] Deploy to production
- [ ] Verify all features
- [ ] Monitor error logs
- [ ] Check performance
- [ ] Announce on social media
- [ ] Send launch email

### Post-Launch (1 hafta)
- [ ] Monitor user feedback
- [ ] Fix critical bugs
- [ ] Optimize based on usage
- [ ] Prepare v2.0.1 patch

---

## 📞 Kontakt & Destek

**Proje Yöneticisi:** Salih TANRISEVEN  
**Email:** salihtanriseven25@gmail.com  
**Domain:** azhoroscope.com  
**GitHub:** https://github.com/sata2500/az-horoscope-v2

---

## 📝 Notlar

### AI Ajanlar İçin
1. Bu yol haritasını takip edin
2. Her versiyonda belirtilen görevleri yapın
3. Kendi araştırmalarınızı yapın
4. Best practices'i takip edin
5. Kod kalitesini koruyun
6. Testleri yazın
7. Dokümantasyonu güncelleyin

### Versiyon Kontrol
- `main` branch: Production-ready code
- `develop` branch: Development code
- `feature/*` branches: Feature development
- Semantic versioning kullanın

### Commit Mesajları
```
feat: Yeni özellik
fix: Bug düzeltme
docs: Dokümantasyon
test: Test ekleme
refactor: Kod refactoring
perf: Performance iyileştirmesi
chore: Build, CI/CD, vb.
```

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Onaylanmaya Hazır  
**Toplam Saatler:** ~360 saat (9 hafta)  
**Takım Boyutu:** 3-5 AI Ajanı
