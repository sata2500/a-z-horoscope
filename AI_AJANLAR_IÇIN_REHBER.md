# AZ-Horoscope: AI Ajanlar İçin Geliştirme Rehberi

**Tarih:** 22 Ocak 2026  
**Hazırlayan:** Manus AI  
**Amaç:** AI Ajanların (Manus, Cursor, Windsurf, Antigravity vb.) projeyi verimli bir şekilde geliştirebilmesi için gerekli tüm bilgileri sağlamak

---

## 🎯 Proje Özeti (30 Saniye)

**AZ-Horoscope**, Google Gemini 2.5 Flash AI ve Swiss Ephemeris astroloji motoru tarafından desteklenen, **profesyonel astroloji platformu**dur. Kullanıcılara:
- 🌟 Kişiselleştirilmiş burç yorumları
- 📊 Doğum haritası analizi
- 📝 Kişisel günlük sistemi
- 🤖 AI destekli analizler

sunan **Next.js 16 + TypeScript + PostgreSQL** tabanlı web uygulamasıdır.

---

## 📋 Hızlı Başlangıç (AI Ajanlar İçin)

### 1. Projeyi Klonla
```bash
git clone https://github.com/sata2500/a-z-horoscope.git
cd a-z-horoscope
```

### 2. Önemli Dosyaları Oku (Sırasıyla)
1. **Bu dosya** - AI ajanlar için rehber
2. `PROJE_ANALIZ_RAPORU.md` - Mevcut durum ve özellikler
3. `GUNCELLENMIŞ_YOL_HARİTASI.md` - Geliştirme planı
4. `FEATURE_IDEAS.md` - Yeni özellik fikirleri
5. `README.md` - Kurulum talimatları

### 3. Geliştirme Ortamını Kur
```bash
# Bağımlılıkları yükle
npm install

# Prisma client'i oluştur
npx prisma generate

# Ortam değişkenlerini ayarla
cp .env.example .env
# .env dosyasını doldur (GitHub'dan al)

# Development server'ı başlat
npm run dev
```

### 4. Kod Kalitesini Kontrol Et
```bash
# TypeScript hataları kontrol et
npx tsc --noEmit

# ESLint hataları kontrol et
npm run lint

# Build yap
npm run build
```

---

## 🏗️ Proje Yapısı (Hızlı Referans)

```
app/
├── api/                    # 30+ API endpoint
│   ├── horoscope/         # Burç yorumları
│   ├── journal/           # Günlük sistemi
│   ├── astrology/         # Doğum haritası
│   └── user/              # Kullanıcı işlemleri
├── dashboard/             # Kullanıcı dashboard
├── journal/               # Günlük sayfaları
├── natal-chart/           # Doğum haritası
└── zodiac/                # Burç detayları

lib/
├── gemini.ts              # Google Gemini AI
├── swisseph.ts            # Swiss Ephemeris
├── db.ts                  # Prisma client
├── validations.ts         # Zod schemas
└── zodiac.ts              # Burç bilgileri

components/
├── astrology/             # Astroloji bileşenleri
├── journal/               # Günlük bileşenleri
└── ui/                    # shadcn/ui bileşenleri
```

---

## 🔑 Temel Konseptler

### 1. Burç Sistemi
- **12 Burç:** Koç, Boğa, İkizler, Yengeç, Aslan, Başak, Terazi, Akrep, Yay, Oğlak, Kova, Balık
- **Özellikleri:** Element (Ateş, Toprak, Hava, Su), Kalite (Kardinale, Sabit, Değişken)
- **Tarih Aralıkları:** Her burç ~30 gün
- **Dosya:** `lib/zodiac.ts`

### 2. Doğum Haritası (Natal Chart)
- **Gezegen Konumları:** Güneş, Ay, Merkür, Venüs, Mars, Jüpiter, Satürn, Uranüs, Neptün, Pluto
- **Ev Sistemi:** 12 ev (ev 1-12)
- **Açılar:** Ascendant (ASC), Midheaven (MC)
- **Hesaplama:** Swiss Ephemeris ile
- **Dosya:** `lib/swisseph.ts`, `app/api/astrology/natal-chart/route.ts`

### 3. AI Entegrasyonu
- **Model:** Google Gemini 2.5 Flash
- **Kullanım:** Burç yorumları, günlük analizi
- **Prompt Engineering:** İyi yapılandırılmış promptlar
- **Dosya:** `lib/gemini.ts`

### 4. Veritabanı Şeması
- **User:** Kullanıcı profili ve doğum bilgileri
- **HoroscopeReading:** Burç yorumları (günlük/haftalık/aylık)
- **JournalEntry:** Günlük girişleri
- **PublicHoroscopeCache:** Giriş yapmayan kullanıcılar için cache
- **Dosya:** `prisma/schema.prisma`

---

## 🚀 Geliştirme Kuralları (ZORUNLU)

### 1. Kod Yazma Kuralları
- ✅ **TypeScript Strict Mode:** Tüm kod TypeScript'te yazılmalı
- ✅ **Türkçe Yorumlar:** Tüm yorumlar Türkçe olmalı
- ✅ **Anlamlı Değişken Adları:** `const userData` (✅) vs `const x` (❌)
- ✅ **Error Handling:** Tüm API'ler hata yönetimi yapmalı
- ✅ **Input Validation:** Zod ile input doğrulama

### 2. Git Workflow
```bash
# Yeni özellik başlat
git checkout -b feat/feature-name

# Değişiklikleri commit et
git commit -m "feat: açıklamayı türkçe yaz"

# GitHub'a push et
git push origin feat/feature-name

# PR oluştur ve review al
```

### 3. Commit Mesajları (Conventional Commits)
- `feat:` - Yeni özellik
- `fix:` - Hata düzeltme
- `docs:` - Dokümantasyon
- `style:` - Kod formatı
- `refactor:` - Kod yeniden yapılandırma
- `test:` - Test ekleme
- `chore:` - Bağımlılık güncellemesi

**Örnek:**
```
feat: günlük analizi AI destekli hale getir
fix: doğum haritası hesaplama hatasını düzelt
docs: API dokümantasyonu güncelle
```

### 4. Testing
- ✅ Yeni özellikler için unit test yazılmalı
- ✅ API endpoint'leri test edilmeli
- ✅ E2E testler kritik user flow'lar için
- ✅ Test coverage %80+ hedefi

### 5. Performance
- ✅ API response süresi < 500ms
- ✅ Bundle size < 300KB (first load)
- ✅ Lighthouse score > 90
- ✅ Database query'leri optimize edilmeli

---

## 📝 Sık Yapılan İşlemler

### Yeni API Endpoint Ekleme

```typescript
// app/api/horoscope/custom/route.ts
import { NextRequest, NextResponse } from "next/server"
import { auth } from "@/auth"
import { prisma } from "@/lib/db"

export async function POST(req: NextRequest) {
  try {
    // 1. Kimlik doğrulama
    const session = await auth()
    if (!session?.user) {
      return NextResponse.json(
        { error: "Unauthorized" },
        { status: 401 }
      )
    }

    // 2. Request body'yi oku
    const body = await req.json()

    // 3. Input validation (Zod ile)
    // const validatedData = yourSchema.parse(body)

    // 4. İş mantığını uygula
    // const result = await someFunction()

    // 5. Response döndür
    return NextResponse.json({
      success: true,
      data: result,
    })
  } catch (error) {
    console.error("Error:", error)
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    )
  }
}
```

### Yeni UI Bileşeni Ekleme

```typescript
// components/astrology/custom-component.tsx
"use client"

import { useState } from "react"
import { Button } from "@/components/ui/button"

interface CustomComponentProps {
  title: string
  onAction?: () => void
}

export function CustomComponent({ title, onAction }: CustomComponentProps) {
  const [isLoading, setIsLoading] = useState(false)

  const handleClick = async () => {
    setIsLoading(true)
    try {
      // İş mantığı
      onAction?.()
    } finally {
      setIsLoading(false)
    }
  }

  return (
    <div className="space-y-4">
      <h2 className="text-2xl font-bold">{title}</h2>
      <Button onClick={handleClick} disabled={isLoading}>
        {isLoading ? "Yükleniyor..." : "Başla"}
      </Button>
    </div>
  )
}
```

### Veritabanı Modeli Ekleme

```prisma
// prisma/schema.prisma
model CustomModel {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  title     String
  content   String   @db.Text
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([userId])
  @@map("custom_models")
}
```

Ardından:
```bash
npx prisma migrate dev --name add_custom_model
```

---

## 🔍 Debugging İpuçları

### TypeScript Hataları
```bash
npx tsc --noEmit
```

### ESLint Hataları
```bash
npm run lint
```

### Prisma Sorunları
```bash
# Prisma client'i yeniden oluştur
npx prisma generate

# Veritabanı durumunu kontrol et
npx prisma db push

# Prisma Studio'yu aç (GUI)
npx prisma studio
```

### API Debugging
```bash
# Console.log kullan
console.log("Debug:", variable)

# Network tab'ını kontrol et (DevTools)
# Request/Response'ları inceле
```

---

## 📚 Önemli Dosyalar

| Dosya | Amaç |
|-------|------|
| `PROJE_ANALIZ_RAPORU.md` | Mevcut durum, özellikler, kalite metrikleri |
| `GUNCELLENMIŞ_YOL_HARİTASI.md` | Geliştirme planı, faz, zaman çizelgesi |
| `FEATURE_IDEAS.md` | Yeni özellik fikirleri ve teknik spesifikasyonlar |
| `IMPROVEMENT_ROADMAP.md` | Eski yol haritası (referans) |
| `NEXT_SESSION_GUIDE.md` | Önceki sohbetten kalan notlar |
| `README.md` | Kurulum ve başlangıç talimatları |
| `auth.ts` | NextAuth konfigürasyonu |
| `proxy.ts` | Security headers |
| `prisma/schema.prisma` | Veritabanı şeması |

---

## 🎯 Başlangıç Görevleri (Faz 0)

Yeni bir sohbete başlarken, bu görevlerden birini seç:

### Görev 1: Testing Framework Kurulumu (3-4 gün)
```bash
npm install --save-dev jest @testing-library/react @testing-library/jest-dom
```
- Jest konfigürasyonu
- Unit testler yazma
- Test coverage %60+ hedefi

### Görev 2: E2E Testing (4-5 gün)
```bash
npm install --save-dev @playwright/test
```
- Playwright konfigürasyonu
- Kritik user flow'lar için testler
- CI/CD entegrasyonu

### Görev 3: Error Monitoring (1-2 gün)
```bash
npm install @sentry/nextjs
```
- Sentry entegrasyonu
- Error boundary'ler
- Production monitoring

### Görev 4: Bundle Optimization (2-3 gün)
```bash
npm install --save-dev @next/bundle-analyzer
```
- Bundle analizi
- Code splitting
- Performance iyileştirme

### Görev 5: API Dokümantasyonu (2-3 gün)
- OpenAPI/Swagger spec
- Swagger UI entegrasyonu
- Tüm endpoint'leri dokümante etme

---

## 💬 Sohbet Başlangıç Şablonu

Yeni bir sohbete başlarken bu prompt'u kullan:

```
Merhaba! AZ-Horoscope projesini geliştirmeye devam edeceğiz.

Proje GitHub'da: https://github.com/sata2500/a-z-horoscope

Lütfen şu adımları yap:
1. Projeyi klonla
2. Şu dosyaları oku:
   - PROJE_ANALIZ_RAPORU.md (mevcut durum)
   - GUNCELLENMIŞ_YOL_HARİTASI.md (geliştirme planı)
   - AI_AJANLAR_IÇIN_REHBER.md (bu dosya)

3. Ardından Faz 0'dan bir görev seç:
   - Testing Framework Kurulumu
   - E2E Testing
   - Error Monitoring
   - Bundle Optimization
   - API Dokümantasyonu

GitHub erişim bilgileri:
- Kullanıcı: sata2500
- Token: [Proje sahibinden al]
- Geliştirici: Salih TANRISEVEN

Başlayalım!
```

---

## 🔐 Güvenlik Notları

- ❌ **Asla** API key'leri, token'ları veya şifreleri Git'e commit etmeyin
- ✅ `.env` dosyası `.gitignore` içinde olmalı
- ✅ Hassas bilgileri paylaşırken şifreli kanallar kullanın
- ✅ GitHub'ın secret scanning özelliği aktif

---

## 📞 İletişim ve Destek

### Sorular Sorma
1. Önce `PROJE_ANALIZ_RAPORU.md` oku
2. Ardından `GUNCELLENMIŞ_YOL_HARİTASI.md` kontrol et
3. Hala cevap yoksa, soruyu açıkça sor

### Hata Raporlama
1. Hatayı reproduce et
2. Error message'ı kaydet
3. Hangi adımda oluştuğunu açıkla
4. Çözüm önerileri sun

---

## ✨ Başarı İçin İpuçları

1. **Adım Adım Ilerle:** Bir özelliği tamamen bitir, sonra diğerine geç
2. **Test Yazarken Geliştir:** Test yazma → Kod yazma → Refactor
3. **Commit Sık:** Her küçük adımda commit yap
4. **Dokümante Et:** Yeni özellikler için dokümantasyon yaz
5. **Code Review:** PR'lar review edilmeli
6. **Performance:** Optimize etmeyi unutma
7. **Security:** Güvenliği her zaman düşün

---

## 🎓 Öğrenme Kaynakları

### Astroloji
- [Swiss Ephemeris Docs](https://www.astro.com/swisseph/)
- [Astrology Basics](https://www.astrology.com/)

### Teknik
- [Next.js 16 Docs](https://nextjs.org/docs)
- [Prisma Docs](https://www.prisma.io/docs/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)

### Best Practices
- [Google Web Vitals](https://web.dev/vitals/)
- [OWASP Security](https://owasp.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

## 🏆 Başarı Kriterleri

Bir görev tamamlandığında:
- ✅ TypeScript hatasız (`npx tsc --noEmit`)
- ✅ ESLint hatasız (`npm run lint`)
- ✅ Build başarılı (`npm run build`)
- ✅ Testler geçiyor (`npm test`)
- ✅ Anlamlı commit mesajları
- ✅ Dokümantasyon güncellendi
- ✅ PR oluşturuldu

---

## 📝 Son Notlar

Bu proje **AI Ajanlar tarafından geliştirilmek** üzere tasarlanmıştır. Tüm dokümantasyon, kod yapısı ve görevler bu amaç göz önünde bulundurularak hazırlanmıştır.

**Başarılar dilerim! 🚀**

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Versiyon:** 1.0  
**Durum:** Aktif
