# AZ-Horoscope v2: MVP-First Geliştirme Yol Haritası

**Tarih:** 22 Ocak 2026  
**Yaklaşım:** MVP-First (Minimum Viable Product)  
**Hedef:** 2-3 Hafta içinde Production-Ready MVP  
**Sonrası:** Sürüm sürüm geliştirme ve yeni özellikler

---

## 🎯 MVP Tanımı

**Minimum Viable Product (MVP)**, kullanıcıların astroloji platformunu kullanabilmesi için gerekli **en temel özellikler**i içeren bir versiyondur.

### MVP'nin Sağlaması Gereken
- ✅ Kullanıcılar kayıt olabilir ve giriş yapabilir
- ✅ Burç yorumlarını görebilir
- ✅ Doğum haritası hesaplayabilir
- ✅ Günlük tutabilir
- ✅ Admin paneli ile yönetim yapabilir
- ✅ Vercel'de deploy edilebilir
- ✅ Self-hosted'da kurulabilir

### MVP'de OLMAYACAK Şeyler
- ❌ Sosyal özellikler (takip, yorum, beğeni)
- ❌ Premium üyelik
- ❌ Çoklu dil
- ❌ Mobil uygulama
- ❌ Gelişmiş analizler
- ❌ Bildirim sistemi
- ❌ İstatistik dashboard'ları

---

## 📅 Zaman Çizelgesi (2-3 Hafta)

```
Hafta 1: Altyapı & Temel Özellikler
├── Gün 1-2: Proje kurulumu, Vercel & Docker setup
├── Gün 3-4: Veritabanı şeması, Auth sistemi
├── Gün 5: Burç yorumları API
└── Gün 6-7: Doğum haritası API

Hafta 2: Frontend & Admin Paneli
├── Gün 1-2: Dashboard, Burç yorumları UI
├── Gün 3-4: Günlük sistemi
├── Gün 5-6: Admin paneli (temel)
└── Gün 7: Testing & Bug fixing

Hafta 3: Deployment & Optimizasyon
├── Gün 1-2: Vercel deployment, Self-hosted setup
├── Gün 3-4: Performance optimization
├── Gün 5-6: Security audit
└── Gün 7: Production release
```

---

## 📦 MVP Kapsamı (Detaylı)

### 1. Kullanıcı Yönetimi

#### 1.1 Kimlik Doğrulama
- Google OAuth ile giriş/kayıt
- NextAuth v5 entegrasyonu
- Session yönetimi
- Şifre sıfırlama (e-posta)

**Veritabanı:**
```prisma
model User {
  id            String    @id @default(cuid())
  name          String?
  email         String?   @unique
  emailVerified DateTime?
  image         String?
  birthDate     DateTime?
  birthTime     String?
  birthPlace    String?
  birthLatitude Float?
  birthLongitude Float?
  natalChartData Json?
  zodiacSign    String?
  role          UserRole  @default(USER)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  
  accounts      Account[]
  sessions      Session[]
  horoscopes    HoroscopeReading[]
  journals      JournalEntry[]
}
```

**API Endpoint'leri:**
- `GET /api/auth/session` - Mevcut session
- `POST /api/auth/signin` - Giriş
- `POST /api/auth/signout` - Çıkış
- `POST /api/auth/callback/google` - Google OAuth callback

**Frontend Sayfaları:**
- `/login` - Giriş sayfası
- `/profile` - Profil yönetimi

#### 1.2 Profil Yönetimi
- Ad, e-posta güncelleme
- Doğum tarihi/saati/yeri
- Profil resmi (opsiyonel)

**API Endpoint'leri:**
- `GET /api/user/profile` - Profil bilgisi
- `PATCH /api/user/profile` - Profil güncelle

---

### 2. Burç Yorumları Sistemi

#### 2.1 Günlük Burç Yorumları
- Google Gemini AI ile üretilen yorumlar
- Kullanıcının burcu için kişiselleştirilmiş okumalar
- Cache'leme (günde bir kez)

**Veritabanı:**
```prisma
model HoroscopeReading {
  id          String   @id @default(cuid())
  userId      String
  zodiacSign  String
  readingType String   // "daily"
  content     String   @db.Text
  date        DateTime @default(now())
  createdAt   DateTime @default(now())
  
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@index([userId, zodiacSign, readingType])
}
```

**API Endpoint'leri:**
- `POST /api/horoscope/daily` - Günlük yorum oluştur
- `GET /api/horoscope/daily?sign=aries` - Günlük yorum getir
- `GET /api/public/horoscope/daily?sign=aries` - Herkese açık günlük

**Frontend Sayfaları:**
- `/horoscope` - Burç yorumları
- `/horoscope/[sign]` - Burç detayı

#### 2.2 Herkese Açık Burç Yorumları
- Giriş yapmayan kullanıcılar için
- Cache'lenmiş yorumlar
- Burç seçimi ile görüntüleme

**Veritabanı:**
```prisma
model PublicHoroscopeCache {
  id          String   @id @default(cuid())
  zodiacSign  String
  readingType String   // "daily"
  content     String   @db.Text
  date        DateTime
  createdAt   DateTime @default(now())
  expiresAt   DateTime
  
  @@unique([zodiacSign, readingType, date])
}
```

---

### 3. Doğum Haritası

#### 3.1 Doğum Haritası Hesaplama
- Swiss Ephemeris ile gezegen konumları
- Burç ve ev konumları
- Ascendant ve Midheaven
- AI destekli analiz

**Veritabanı:**
```prisma
model NatalChart {
  id          String   @id @default(cuid())
  userId      String   @unique
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  // Gezegen Konumları
  sunSign     String
  sunDegree   Float
  moonSign    String
  moonDegree  Float
  // ... diğer gezegenler
  
  // Açılar
  ascendant   String
  ascendantDegree Float
  midheaven   String
  midheavenDegree Float
  
  // Analiz
  analysis    String   @db.Text
  
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

**API Endpoint'leri:**
- `POST /api/astrology/natal-chart` - Doğum haritası hesapla
- `GET /api/astrology/natal-chart` - Kullanıcının doğum haritası
- `POST /api/public/natal-chart` - Herkese açık hesaplama

**Frontend Sayfaları:**
- `/natal-chart` - Doğum haritası
- `/natal-chart/public` - Herkese açık hesaplama

---

### 4. Kişisel Günlük

#### 4.1 Günlük CRUD
- Günlük oluşturma, okuma, düzenleme, silme
- Ruh hali takibi (1-10 skala)
- Etiket sistemi
- Tarih bazlı arama

**Veritabanı:**
```prisma
model JournalEntry {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  date      DateTime @default(now())
  title     String?
  content   String   @db.Text
  mood      Int      // 1-10
  tags      String[]
  
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  @@index([userId, date])
}
```

**API Endpoint'leri:**
- `GET /api/journal` - Günlük listesi
- `POST /api/journal` - Günlük oluştur
- `GET /api/journal/[id]` - Günlük detayı
- `PATCH /api/journal/[id]` - Günlük güncelle
- `DELETE /api/journal/[id]` - Günlük sil

**Frontend Sayfaları:**
- `/journal` - Günlük listesi
- `/journal/new` - Yeni günlük
- `/journal/[id]` - Günlük detayı
- `/journal/[id]/edit` - Günlük düzenleme

---

### 5. Admin Paneli (MVP)

#### 5.1 Admin Dashboard
- Sistem istatistikleri
- Kullanıcı sayısı
- Günlük sayısı
- Son aktiviteler

**API Endpoint'leri:**
- `GET /api/admin/stats` - İstatistikler
- `GET /api/admin/users` - Kullanıcı listesi

**Frontend Sayfaları:**
- `/admin` - Admin dashboard
- `/admin/users` - Kullanıcı yönetimi

#### 5.2 AI Model Yönetimi
- Model seçimi (Gemini, OpenAI)
- API Key yönetimi
- Model parametreleri (temperature, max_tokens)

**Veritabanı:**
```prisma
model AdminSettings {
  id              String   @id @default(cuid())
  
  // AI Settings
  aiProvider      String   @default("gemini") // "gemini", "openai"
  aiModel         String   @default("gemini-2.5-flash")
  aiTemperature   Float    @default(0.7)
  aiMaxTokens     Int      @default(1000)
  
  // System
  maintenanceMode Boolean  @default(false)
  
  updatedAt       DateTime @updatedAt
}
```

**API Endpoint'leri:**
- `GET /api/admin/settings` - Ayarları getir
- `PATCH /api/admin/settings` - Ayarları güncelle

**Frontend Sayfaları:**
- `/admin/ai-settings` - AI model yönetimi

#### 5.3 Ortam Değişkenleri Yönetimi
- .env dosyasını admin panelden düzenle
- Maskelenmiş görüntüleme
- Dışarı/içeri aktar

**API Endpoint'leri:**
- `GET /api/admin/environment` - Değişkenleri getir (maskelenmiş)
- `PATCH /api/admin/environment` - Değişkenleri güncelle
- `POST /api/admin/environment/export` - Dışarı aktar
- `POST /api/admin/environment/import` - İçeri aktar

**Frontend Sayfaları:**
- `/admin/environment` - Ortam değişkenleri

#### 5.4 Veritabanı Yönetimi (MVP)
- Manuel yedekleme
- Manuel geri yükleme
- Veritabanı istatistikleri

**API Endpoint'leri:**
- `POST /api/admin/database/backup` - Yedekleme
- `POST /api/admin/database/restore` - Geri yükleme
- `GET /api/admin/database/stats` - İstatistikler

**Frontend Sayfaları:**
- `/admin/database` - Veritabanı yönetimi

#### 5.5 Versiyon Yönetimi (MVP)
- Mevcut versiyon gösterimi
- Versiyon geçmişi
- Geri dönüş (rollback)

**API Endpoint'leri:**
- `GET /api/admin/versions` - Versiyon listesi
- `POST /api/admin/versions/rollback` - Geri dön

**Frontend Sayfaları:**
- `/admin/versions` - Versiyon yönetimi

---

## 🏗️ Teknoloji Stack (MVP)

| Kategori | Teknoloji | Versiyon |
|----------|-----------|---------|
| **Framework** | Next.js | 16.0+ |
| **Dil** | TypeScript | 5.4+ |
| **UI** | shadcn/ui | Latest |
| **Styling** | Tailwind CSS | 4.0+ |
| **Veritabanı** | PostgreSQL | 15+ |
| **ORM** | Prisma | 6.0+ |
| **Auth** | NextAuth v5 | 5.0+ |
| **AI** | Gemini API | Latest |
| **Astroloji** | Swiss Ephemeris | Latest |
| **Validation** | Zod | Latest |
| **Deployment** | Docker | Latest |
| **Reverse Proxy** | Nginx | Latest |

---

## 🚀 Deployment Seçenekleri (MVP)

### Vercel (Önerilen - Kolay)
```bash
# 1. GitHub'a push
git push origin main

# 2. Vercel'e bağlan
vercel link

# 3. Environment variables
# DATABASE_URL, GOOGLE_API_KEY, vb.

# 4. Deploy
vercel deploy --prod
```

### Self-Hosted (Docker)
```bash
# 1. Setup script'i çalıştır
curl -fsSL https://raw.githubusercontent.com/sata2500/az-horoscope-v2/main/setup.sh | bash

# 2. .env dosyasını düzenle
sudo nano /opt/az-horoscope/.env

# 3. Başlat
sudo systemctl start az-horoscope

# 4. https://your-domain.com
```

---

## 📊 MVP Başarı Kriterleri

- [ ] Vercel'de 1-click deploy ✅
- [ ] Self-hosted'da 1-command setup ✅
- [ ] Tüm API endpoint'leri çalışıyor ✅
- [ ] Admin paneli temel özellikler ✅
- [ ] Zero TypeScript errors ✅
- [ ] Zero ESLint errors ✅
- [ ] Build başarılı ✅
- [ ] Performance: < 3s sayfa yükleme ✅
- [ ] Security: OWASP Top 10 ✅
- [ ] Monitoring: Error tracking aktif ✅

---

## 📈 Post-MVP Geliştirme (Sürüm Sürüm)

### v2.1 (1-2 Hafta)
- Haftalık burç yorumları
- Aylık burç yorumları
- Burç uyumluluğu
- İstatistik dashboard'ı

### v2.2 (1-2 Hafta)
- Bildirim sistemi
- E-posta bildirimleri
- Otomatik yedekleme

### v2.3 (1-2 Hafta)
- Sosyal özellikler (takip, yorum)
- Favori sistemi
- Paylaşma özellikleri

### v2.4 (2-3 Hafta)
- Premium üyelik (Stripe)
- Premium özellikler
- Abonelik yönetimi

### v3.0 (1 ay)
- Çoklu dil desteği
- Uluslararası ödeme
- Global deployment

---

## 🎯 MVP Sonrası Stratejisi

### Sürüm Sürüm Geliştirme
```
MVP (v2.0.0) → Yayın
    ↓
v2.1 (Haftalık/Aylık Yorumlar) → Yayın
    ↓
v2.2 (Bildirimler) → Yayın
    ↓
v2.3 (Sosyal) → Yayın
    ↓
v2.4 (Premium) → Yayın
    ↓
v3.0 (Global) → Yayın
```

### Her Sürüm İçin
- ✅ Feature development (1 hafta)
- ✅ Testing & QA (3-4 gün)
- ✅ Documentation (2-3 gün)
- ✅ Release & deployment (1 gün)

### Kullanıcı Feedback
- ✅ GitHub Issues
- ✅ User surveys
- ✅ Analytics
- ✅ Error tracking

---

## 💡 MVP Geliştirme İpuçları

### 1. Scope Disiplini
- ❌ MVP'de yeni özellik ekleme
- ✅ Planlanan özellikleri tamamla
- ✅ Sonraki sürümde ekle

### 2. Hızlı Iterasyon
- ✅ Günlük commit
- ✅ Haftada 2-3 kez test
- ✅ Haftada 1 kez review

### 3. Kalite
- ✅ TypeScript strict mode
- ✅ ESLint kuralları
- ✅ Input validation
- ✅ Error handling

### 4. Deployment
- ✅ Vercel preview deployments
- ✅ Staging ortamı
- ✅ Production checks

---

## 📝 Sonuç

Bu MVP-first yaklaşımı:
- ✅ **Hızlı yayına alma** (2-3 hafta)
- ✅ **Kullanıcı feedback** alma
- ✅ **Sürüm sürüm geliştirme** yapma
- ✅ **Risk azaltma** (küçük release'ler)

olanak sağlayacaktır.

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Onay Bekliyor
