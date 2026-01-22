# AZ-Horoscope v2: Palmistry & Face Analysis Özellikleri

**Tarih:** 22 Ocak 2026  
**Teknoloji:** Google Gemini Vision API  
**Durum:** Design Phase

---

## 🎯 Özellik Özeti

AZ-Horoscope'a iki yeni AI-destekli analiz özelliği eklenecek:

### 1. Palmistry (El Okuma)
Kullanıcının el fotoğrafını yükleyerek:
- ✅ Kişilik özellikleri
- ✅ Yaşam yolu ve kaderi
- ✅ Sağlık durumu
- ✅ Kariyer potansiyeli
- ✅ İlişki ve aşk hayatı
- ✅ Finansal durum
- ✅ Ruh sağlığı ve duygusal durumu

### 2. Face Analysis (Yüz Analizi)
Kullanıcının veya başkasının yüz fotoğrafını yükleyerek:
- ✅ Kişilik tipi
- ✅ Mizaç ve karakter
- ✅ Güçlü ve zayıf yönler
- ✅ Sosyal özellikler
- ✅ Liderlik potansiyeli
- ✅ Yaratıcılık ve inovasyon
- ✅ Uyum ve esnek yönler
- ✅ Potansiyel zorluklar

---

## 📊 Sistem Mimarisi

```
User Upload Image
    ↓
┌─────────────────────────────────────────┐
│  Image Processing & Validation          │
├─────────────────────────────────────────┤
│ • File size check (< 10MB)              │
│ • Image format validation (JPG, PNG)    │
│ • Image quality check                   │
│ • EXIF data removal (privacy)           │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  Google Gemini Vision API                │
├─────────────────────────────────────────┤
│ • Image analysis                        │
│ • Feature extraction                    │
│ • AI-powered interpretation             │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  Analysis Processing                    │
├─────────────────────────────────────────┤
│ • Structured data extraction            │
│ • Confidence scoring                    │
│ • Personalization                       │
│ • Database storage                      │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  User Interface                         │
├─────────────────────────────────────────┤
│ • Detailed report                       │
│ • Visual presentation                   │
│ • PDF export                            │
│ • Sharing options                       │
└─────────────────────────────────────────┘
```

---

## 🖼️ Palmistry (El Okuma) Özelliği

### Kullanıcı Akışı

```
1. Kullanıcı "/palmistry" sayfasına gider
2. El fotoğrafı yükler
3. Sistem fotoğrafı analiz eder
4. Detaylı rapor gösterilir
5. Raporu kaydedebilir/paylaşabilir
```

### Analiz Kategorileri

#### 1. Temel Kişilik Özellikleri
- **Dominant Hand Analysis**
  - Sol el: Doğuştan gelen özellikler
  - Sağ el: Yaşanmış deneyimler

- **Hand Shape**
  - Kare el: Pratik, mantıksal
  - Dikdörtgen el: Enerjik, dinamik
  - Üçgen el: Duygusal, yaratıcı
  - Yuvarlak el: Sosyal, iletişimci

- **Hand Size**
  - Büyük el: Detaylara dikkat
  - Küçük el: Büyük resmi görme

#### 2. Çizgi Analizi (Major Lines)
- **Life Line (Yaşam Çizgisi)**
  - Uzunluk: Yaşam süresi
  - Derinlik: Yaşam kalitesi
  - Şekil: Yaşam olayları

- **Head Line (Akıl Çizgisi)**
  - Uzunluk: Zeka kapasitesi
  - Şekil: Düşünme tarzı
  - Yön: Yaratıcılık vs Mantık

- **Heart Line (Kalp Çizgisi)**
  - Uzunluk: Duygusal kapasite
  - Şekil: İlişki tarzı
  - Derinlik: Duygusal derinlik

- **Fate Line (Kader Çizgisi)**
  - Varlığı: Kader vs Seçim
  - Uzunluk: Yaşam yönü
  - Kesintiler: Yaşam değişimleri

#### 3. Minor Lines
- Apollo Line: Başarı, yaratıcılık
- Mercury Line: İletişim, ticaret
- Marriage Lines: İlişkiler
- Travel Lines: Seyahat, macera

#### 4. Mounts (Tepeler)
- Mount of Venus: Aşk, tutkular
- Mount of Jupiter: Liderlik, ambisyon
- Mount of Saturn: Sorumluluk, disiplin
- Mount of Apollo: Sanat, başarı
- Mount of Mercury: Zeka, iletişim
- Mount of Moon: Hayal gücü, sezgi
- Mount of Mars: Cesaret, enerji

#### 5. Detaylı Raporlar
- Kişilik profili
- Yaşam yolu tavsiyesi
- Kariyer önerileri
- İlişki uyumluluğu
- Sağlık uyarıları
- Finansal potansiyel
- Ruh sağlığı önerileri

### Veritabanı Şeması

```prisma
model PalmistryReading {
  id                String   @id @default(cuid())
  userId            String
  user              User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  // Görüntü
  imageUrl          String
  imageHash         String   @unique
  
  // Analiz Sonuçları
  dominantHand      String   // "left", "right"
  handShape         String   // "square", "rectangle", "triangle", "round"
  handSize          String   // "large", "medium", "small"
  
  // Çizgiler
  lifeLineLength    String
  lifeLineDepth     String
  lifeLineShape     String
  headLineLength    String
  headLineShape     String
  heartLineLength   String
  heartLineShape    String
  fateLinePresence  Boolean
  fateLineLength    String
  
  // Minor Çizgiler
  apolloLine        String?
  mercuryLine       String?
  marriageLines     String?
  travelLines       String?
  
  // Tepeler
  mountVenus        String
  mountJupiter      String
  mountSaturn       String
  mountApollo       String
  mountMercury      String
  mountMoon         String
  mountMars         String
  
  // Detaylı Analiz
  personalityAnalysis    String   @db.Text
  lifePathAnalysis       String   @db.Text
  careerAnalysis         String   @db.Text
  relationshipAnalysis   String   @db.Text
  healthAnalysis         String   @db.Text
  financialAnalysis      String   @db.Text
  mentalHealthAnalysis   String   @db.Text
  
  // Güven Skoru
  confidenceScore   Float    // 0-1
  analysisDetails   Json     // Detaylı veriler
  
  // Metadata
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  
  @@index([userId])
  @@map("palmistry_readings")
}
```

---

## 👤 Face Analysis (Yüz Analizi) Özelliği

### Kullanıcı Akışı

```
1. Kullanıcı "/face-analysis" sayfasına gider
2. Yüz fotoğrafı yükler
3. Sistem fotoğrafı analiz eder
4. Kişilik profili gösterilir
5. Uyumluluk analizi yapılabilir
```

### Analiz Kategorileri

#### 1. Yüz Şekli (Face Shape)
- Oval: Dengeli, uyumlu
- Yuvarlak: Dostça, duygusal
- Kare: Güçlü, kararlı
- Dikdörtgen: Enerjik, dinamik
- Elmas: Yaratıcı, hassas
- Üçgen: Analitik, zeki

#### 2. Göz Analizi
- Göz rengi: Duygusal derinlik
- Göz şekli: Kişilik tipi
- Göz konumu: Sosyal yetkinlik
- Göz parlaklığı: Enerji seviyesi
- Bakış yönü: Odaklanma

#### 3. Burun Analizi
- Burun şekli: Karakter gücü
- Burun boyutu: Özgüven
- Burun genişliği: Pratiklik
- Burun ucu: Duyarlılık

#### 4. Ağız Analizi
- Dudak boyutu: Duygusallık
- Dudak şekli: İletişim tarzı
- Gülüş: Samimiyeti
- Ağız konumu: Sosyal yetkinlik

#### 5. Çene Analizi
- Çene şekli: Kararlılık
- Çene boyutu: Güç
- Çene konumu: Liderlik

#### 6. Kaş Analizi
- Kaş şekli: Mizaç
- Kaş kalınlığı: Enerji
- Kaş konumu: Sosyal beceri

#### 7. Cilt Analizi
- Cilt durumu: Sağlık
- Cilt rengi: Enerji seviyesi
- Cilt dokusu: Yaşam tarzı

#### 8. Genel Kişilik Profili
- **Kişilik Tipi**
  - MBTI türü tahmini
  - Büyük Beş kişilik modeli
  - Enneagram tipi

- **Mizaç ve Karakter**
  - Duygusal durumu
  - Sosyal yetkinliği
  - Liderlik potansiyeli
  - Yaratıcılık seviyesi

- **Güçlü Yönler**
  - Doğal yetenekler
  - Başarı alanları
  - Sosyal beceriler

- **Zayıf Yönler**
  - Potansiyel zorluklar
  - Gelişim alanları
  - Dikkat edilmesi gereken noktalar

- **İlişki Analizi**
  - İlişki tarzı
  - Uyumluluk faktörleri
  - Potansiyel partner tipi

- **Kariyer Önerileri**
  - Uygun meslekler
  - Kariyer yolu
  - Başarı faktörleri

### Veritabanı Şeması

```prisma
model FaceAnalysisReading {
  id                String   @id @default(cuid())
  userId            String
  user              User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  // Görüntü
  imageUrl          String
  imageHash         String   @unique
  
  // Yüz Şekli
  faceShape         String   // "oval", "round", "square", "rectangle", "diamond", "triangle"
  
  // Göz Analizi
  eyeColor          String?
  eyeShape          String?
  eyePosition       String?
  eyeBrightness     String?
  
  // Burun Analizi
  noseShape         String?
  noseSize          String?
  noseWidth         String?
  noseTip           String?
  
  // Ağız Analizi
  lipSize           String?
  lipShape          String?
  smileQuality      String?
  
  // Çene Analizi
  chinShape         String?
  chinSize          String?
  
  // Kaş Analizi
  eyebrowShape      String?
  eyebrowThickness  String?
  
  // Cilt Analizi
  skinCondition     String?
  skinColor         String?
  skinTexture       String?
  
  // Kişilik Analizi
  personalityType   String?  // MBTI, Enneagram, vb.
  temperament       String   @db.Text
  characterProfile  String   @db.Text
  
  // Güçlü Yönler
  strengths         String   @db.Text
  
  // Zayıf Yönler
  weaknesses        String   @db.Text
  
  // İlişki Analizi
  relationshipStyle String   @db.Text
  compatibilityFactors String @db.Text
  
  // Kariyer Önerileri
  careerSuggestions String   @db.Text
  
  // Genel Analiz
  overallAnalysis   String   @db.Text
  
  // Güven Skoru
  confidenceScore   Float    // 0-1
  analysisDetails   Json     // Detaylı veriler
  
  // Metadata
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  
  @@index([userId])
  @@map("face_analysis_readings")
}
```

---

## 🤖 Google Gemini Vision API Entegrasyonu

### API Seçimi

**Neden Google Gemini?**
- ✅ Görsel analiz için en iyi performans
- ✅ Türkçe dil desteği
- ✅ Uygun fiyatlandırma
- ✅ Güvenilir ve hızlı
- ✅ Geniş API özellikleri

### Kullanılacak Modeller

```
Gemini 2.5 Flash (Önerilen)
├─ Hızlı yanıt
├─ Düşük maliyet
├─ Yeterli doğruluk
└─ Vision desteği

Gemini 2.0 Pro (İsteğe bağlı)
├─ Daha yüksek doğruluk
├─ Daha detaylı analiz
├─ Daha yavaş
└─ Daha pahalı
```

### API Kullanımı

```typescript
// Örnek: Palmistry Analizi
import { GoogleGenerativeAI } from "@google/generative-ai"

const client = new GoogleGenerativeAI(process.env.GOOGLE_API_KEY)

async function analyzePalmistry(imageBase64: string) {
  const model = client.getGenerativeModel({
    model: "gemini-2.5-flash-vision",
  })

  const prompt = `
    Lütfen bu el fotoğrafını detaylı bir şekilde analiz edin.
    
    Aşağıdaki kategorilerde analiz yapın:
    1. El şekli (kare, dikdörtgen, üçgen, yuvarlak)
    2. Temel çizgiler (yaşam çizgisi, akıl çizgisi, kalp çizgisi, kader çizgisi)
    3. Minor çizgiler
    4. Tepeler (Venus, Jupiter, Saturn, Apollo, Mercury, Moon, Mars)
    5. Kişilik özellikleri
    6. Yaşam yolu tavsiyesi
    7. Kariyer potansiyeli
    8. İlişki ve aşk hayatı
    9. Sağlık durumu
    10. Finansal potansiyel
    
    Lütfen JSON formatında detaylı bir rapor oluşturun.
  `

  const response = await model.generateContent([
    {
      inlineData: {
        data: imageBase64,
        mimeType: "image/jpeg",
      },
    },
    prompt,
  ])

  return response.response.text()
}
```

---

## 🔐 Gizlilik ve Güvenlik

### Görüntü İşleme
- ✅ EXIF verilerini kaldır
- ✅ Görüntü hash'i oluştur (duplikat kontrol)
- ✅ Görüntü boyutunu sınırla (< 10MB)
- ✅ Desteklenen formatlar: JPG, PNG, WebP

### Veri Gizliliği
- ✅ Görüntüleri şifreli olarak sakla
- ✅ Kullanıcı tarafından silinebilir
- ✅ GDPR uyumlu
- ✅ Veri saklama politikası

### API Güvenliği
- ✅ Rate limiting
- ✅ API key rotasyonu
- ✅ Request validation
- ✅ Error handling

---

## 📱 Kullanıcı Arayüzü

### Palmistry Sayfası
```
/palmistry
├── Upload Section
│   ├── Drag & Drop
│   ├── File Input
│   └── Preview
├── Analysis Section
│   ├── Loading State
│   ├── Progress Bar
│   └── Results
└── Report Section
    ├── Detailed Analysis
    ├── PDF Export
    └── Share Options
```

### Face Analysis Sayfası
```
/face-analysis
├── Upload Section
│   ├── Drag & Drop
│   ├── File Input
│   └── Preview
├── Analysis Section
│   ├── Loading State
│   ├── Progress Bar
│   └── Results
└── Report Section
    ├── Personality Profile
    ├── Compatibility Check
    ├── PDF Export
    └── Share Options
```

---

## 📊 Admin Panel - AI Model Yönetimi

### Model Seçimi
```
Admin Panel → AI Settings
├── Palmistry Model
│   ├── Gemini 2.5 Flash (Önerilen)
│   └── Gemini 2.0 Pro
├── Face Analysis Model
│   ├── Gemini 2.5 Flash (Önerilen)
│   └── Gemini 2.0 Pro
└── Daily Horoscope Model
    ├── Gemini 2.5 Flash (Önerilen)
    └── Gemini 2.0 Pro
```

### Model Parametreleri
```
Temperature: 0.7 (Yaratıcılık vs Tutarlılık)
Max Tokens: 2000 (Yanıt uzunluğu)
Top P: 0.9 (Çeşitlilik)
Top K: 40 (Seçenekler)
```

### API Key Yönetimi
```
Admin Panel → API Keys
├── Google API Key
│   ├── Maskelenmiş görüntü
│   ├── Güncelle
│   └── Test
├── API Usage Stats
│   ├── Günlük kullanım
│   ├── Aylık kullanım
│   └── Maliyet tahmini
└── Rate Limiting
    ├── Requests/min
    ├── Requests/day
    └── Quota management
```

---

## 💰 Maliyet Tahmini

### Google Gemini API Fiyatlandırması

```
Gemini 2.5 Flash Vision
├─ Input: $0.075 / 1M tokens
├─ Output: $0.30 / 1M tokens
└─ Ortalama analiz: ~$0.01-0.05

Aylık Tahmini (1000 analiz)
├─ Palmistry: ~$30-50
├─ Face Analysis: ~$30-50
└─ Daily Horoscope: ~$20-30
└─ TOPLAM: ~$80-130/ay
```

---

## 🔄 Deployment Checklist

- [ ] Google Gemini API key'i al
- [ ] Vision API'yi enable et
- [ ] Rate limiting ayarla
- [ ] Error handling kur
- [ ] Logging sistemi
- [ ] Monitoring ve alerting
- [ ] Backup stratejisi
- [ ] Disaster recovery plan

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Design Phase
