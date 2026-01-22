# AZ-Horoscope v2: Google Gemini Vision API Entegrasyonu

**Tarih:** 22 Ocak 2026  
**API:** Google Gemini 2.5 Flash Vision  
**Durum:** Implementation Ready

---

## 🎯 Özet

Bu dokümantasyon, Google Gemini Vision API'yi AZ-Horoscope'a entegre etmek için gereken tüm adımları içerir.

---

## 🔑 API Key Alma

### Adım 1: Google Cloud Console'a Git
1. https://console.cloud.google.com adresine git
2. Yeni proje oluştur: "AZ-Horoscope"
3. Billing'i etkinleştir

### Adım 2: Gemini API'yi Enable Et
1. APIs & Services → Library
2. "Generative Language API" ara
3. Enable'a tıkla

### Adım 3: API Key Oluştur
1. APIs & Services → Credentials
2. Create Credentials → API Key
3. Key'i kopyala ve güvenli yerde sakla

### Adım 4: .env Dosyasına Ekle
```env
GOOGLE_API_KEY="your-api-key-here"
GOOGLE_GEMINI_MODEL="gemini-2.5-flash"
```

---

## 📦 Kurulum

### 1. Bağımlılıkları Yükle
```bash
npm install @google/generative-ai sharp
```

### 2. TypeScript Types
```typescript
// lib/types/gemini.ts

export interface GeminiAnalysisResult {
  success: boolean
  data: Record<string, any>
  confidence: number
  timestamp: Date
  model: string
}

export interface PalmistryAnalysis extends GeminiAnalysisResult {
  data: {
    handShape: string
    lifeLineAnalysis: string
    heartLineAnalysis: string
    headLineAnalysis: string
    fateLineAnalysis: string
    personalityProfile: string
    lifePathGuidance: string
    careerPotential: string
    relationshipInsights: string
    healthIndicators: string
    financialOutlook: string
  }
}

export interface FaceAnalysisResult extends GeminiAnalysisResult {
  data: {
    faceShape: string
    personalityType: string
    temperament: string
    strengths: string[]
    weaknesses: string[]
    relationshipStyle: string
    careerSuggestions: string[]
    overallProfile: string
  }
}
```

### 3. Gemini Service
```typescript
// lib/ai/gemini-vision.ts

import { GoogleGenerativeAI } from "@google/generative-ai"
import sharp from "sharp"

const client = new GoogleGenerativeAI(process.env.GOOGLE_API_KEY!)

export class GeminiVisionService {
  private model: string

  constructor(model: string = "gemini-2.5-flash") {
    this.model = model
  }

  /**
   * Görüntüyü Base64'e dönüştür
   */
  async imageToBase64(imagePath: string): Promise<string> {
    const imageBuffer = await sharp(imagePath).toBuffer()
    return imageBuffer.toString("base64")
  }

  /**
   * Görüntüyü optimize et
   */
  async optimizeImage(
    imagePath: string,
    options: {
      maxWidth?: number
      maxHeight?: number
      quality?: number
    } = {}
  ): Promise<Buffer> {
    const { maxWidth = 1024, maxHeight = 1024, quality = 80 } = options

    return sharp(imagePath)
      .resize(maxWidth, maxHeight, {
        fit: "inside",
        withoutEnlargement: true,
      })
      .jpeg({ quality })
      .toBuffer()
  }

  /**
   * Palmistry Analizi
   */
  async analyzePalmistry(imageBase64: string): Promise<PalmistryAnalysis> {
    try {
      const model = client.getGenerativeModel({ model: this.model })

      const prompt = `
        Lütfen bu el fotoğrafını detaylı bir şekilde analiz edin ve aşağıdaki JSON formatında yanıt verin:

        {
          "handShape": "el şekli (kare/dikdörtgen/üçgen/yuvarlak)",
          "dominantHand": "dominant el (sol/sağ)",
          "lifeLineAnalysis": "yaşam çizgisi analizi (detaylı)",
          "heartLineAnalysis": "kalp çizgisi analizi (detaylı)",
          "headLineAnalysis": "akıl çizgisi analizi (detaylı)",
          "fateLineAnalysis": "kader çizgisi analizi (detaylı)",
          "personalityProfile": "kişilik profili (detaylı)",
          "lifePathGuidance": "yaşam yolu rehberliği",
          "careerPotential": "kariyer potansiyeli",
          "relationshipInsights": "ilişki içgörüleri",
          "healthIndicators": "sağlık göstergeleri",
          "financialOutlook": "finansal görünüm"
        }

        Lütfen Türkçe ve detaylı bir şekilde analiz yapın.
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

      const text = response.response.text()
      const jsonMatch = text.match(/\{[\s\S]*\}/)

      if (!jsonMatch) {
        throw new Error("JSON response not found")
      }

      const data = JSON.parse(jsonMatch[0])

      return {
        success: true,
        data,
        confidence: 0.85,
        timestamp: new Date(),
        model: this.model,
      }
    } catch (error) {
      console.error("Palmistry analysis error:", error)
      throw error
    }
  }

  /**
   * Face Analysis
   */
  async analyzeFace(imageBase64: string): Promise<FaceAnalysisResult> {
    try {
      const model = client.getGenerativeModel({ model: this.model })

      const prompt = `
        Lütfen bu yüz fotoğrafını detaylı bir şekilde analiz edin ve aşağıdaki JSON formatında yanıt verin:

        {
          "faceShape": "yüz şekli (oval/yuvarlak/kare/dikdörtgen/elmas/üçgen)",
          "personalityType": "kişilik tipi (MBTI, Enneagram vb.)",
          "temperament": "mizaç ve karakter analizi (detaylı)",
          "strengths": ["güçlü yön 1", "güçlü yön 2", "güçlü yön 3"],
          "weaknesses": ["zayıf yön 1", "zayıf yön 2"],
          "relationshipStyle": "ilişki tarzı ve uyumluluk",
          "careerSuggestions": ["kariyer önerisi 1", "kariyer önerisi 2", "kariyer önerisi 3"],
          "overallProfile": "genel kişilik profili (detaylı)"
        }

        Lütfen Türkçe ve detaylı bir şekilde analiz yapın.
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

      const text = response.response.text()
      const jsonMatch = text.match(/\{[\s\S]*\}/)

      if (!jsonMatch) {
        throw new Error("JSON response not found")
      }

      const data = JSON.parse(jsonMatch[0])

      return {
        success: true,
        data,
        confidence: 0.85,
        timestamp: new Date(),
        model: this.model,
      }
    } catch (error) {
      console.error("Face analysis error:", error)
      throw error
    }
  }

  /**
   * Genel görüntü analizi
   */
  async analyzeImage(
    imageBase64: string,
    prompt: string
  ): Promise<GeminiAnalysisResult> {
    try {
      const model = client.getGenerativeModel({ model: this.model })

      const response = await model.generateContent([
        {
          inlineData: {
            data: imageBase64,
            mimeType: "image/jpeg",
          },
        },
        prompt,
      ])

      const text = response.response.text()

      return {
        success: true,
        data: { analysis: text },
        confidence: 0.85,
        timestamp: new Date(),
        model: this.model,
      }
    } catch (error) {
      console.error("Image analysis error:", error)
      throw error
    }
  }
}
```

---

## 🔌 API Endpoint'leri

### 1. Palmistry Analizi Endpoint

```typescript
// app/api/analysis/palmistry/route.ts

import { NextRequest, NextResponse } from "next/server"
import { auth } from "@/auth"
import { prisma } from "@/lib/db"
import { GeminiVisionService } from "@/lib/ai/gemini-vision"
import { writeFile, unlink } from "fs/promises"
import { join } from "path"
import { randomBytes } from "crypto"

const geminiService = new GeminiVisionService()

export async function POST(req: NextRequest) {
  try {
    // 1. Kimlik doğrulama
    const session = await auth()
    if (!session?.user) {
      return NextResponse.json({ error: "Unauthorized" }, { status: 401 })
    }

    // 2. Form data'yı oku
    const formData = await req.formData()
    const file = formData.get("file") as File

    if (!file) {
      return NextResponse.json(
        { error: "No file provided" },
        { status: 400 }
      )
    }

    // 3. Dosya validasyonu
    if (!file.type.startsWith("image/")) {
      return NextResponse.json(
        { error: "File must be an image" },
        { status: 400 }
      )
    }

    if (file.size > 10 * 1024 * 1024) {
      return NextResponse.json(
        { error: "File size must be less than 10MB" },
        { status: 400 }
      )
    }

    // 4. Dosyayı geçici olarak kaydet
    const buffer = await file.arrayBuffer()
    const tempPath = join("/tmp", `palmistry-${randomBytes(8).toString("hex")}`)
    await writeFile(tempPath, Buffer.from(buffer))

    try {
      // 5. Görüntüyü optimize et
      const optimizedBuffer = await geminiService.optimizeImage(tempPath)
      const imageBase64 = optimizedBuffer.toString("base64")

      // 6. Analiz yap
      const analysis = await geminiService.analyzePalmistry(imageBase64)

      // 7. Veritabanına kaydet
      const reading = await prisma.palmistryReading.create({
        data: {
          userId: session.user.id,
          imageUrl: `/api/images/${randomBytes(8).toString("hex")}.jpg`,
          imageHash: require("crypto")
            .createHash("sha256")
            .update(imageBase64)
            .digest("hex"),
          dominantHand: analysis.data.dominantHand,
          handShape: analysis.data.handShape,
          lifeLineAnalysis: analysis.data.lifeLineAnalysis,
          heartLineAnalysis: analysis.data.heartLineAnalysis,
          headLineAnalysis: analysis.data.headLineAnalysis,
          fateLineAnalysis: analysis.data.fateLineAnalysis,
          personalityAnalysis: analysis.data.personalityProfile,
          lifePathAnalysis: analysis.data.lifePathGuidance,
          careerAnalysis: analysis.data.careerPotential,
          relationshipAnalysis: analysis.data.relationshipInsights,
          healthAnalysis: analysis.data.healthIndicators,
          financialAnalysis: analysis.data.financialOutlook,
          confidenceScore: analysis.confidence,
          analysisDetails: analysis.data,
        },
      })

      return NextResponse.json({
        success: true,
        data: reading,
      })
    } finally {
      // Geçici dosyayı sil
      await unlink(tempPath).catch(() => {})
    }
  } catch (error) {
    console.error("Palmistry analysis error:", error)
    return NextResponse.json(
      { error: "Analysis failed" },
      { status: 500 }
    )
  }
}
```

### 2. Face Analysis Endpoint

```typescript
// app/api/analysis/face/route.ts

import { NextRequest, NextResponse } from "next/server"
import { auth } from "@/auth"
import { prisma } from "@/lib/db"
import { GeminiVisionService } from "@/lib/ai/gemini-vision"
import { writeFile, unlink } from "fs/promises"
import { join } from "path"
import { randomBytes } from "crypto"

const geminiService = new GeminiVisionService()

export async function POST(req: NextRequest) {
  try {
    // 1. Kimlik doğrulama
    const session = await auth()
    if (!session?.user) {
      return NextResponse.json({ error: "Unauthorized" }, { status: 401 })
    }

    // 2. Form data'yı oku
    const formData = await req.formData()
    const file = formData.get("file") as File

    if (!file) {
      return NextResponse.json(
        { error: "No file provided" },
        { status: 400 }
      )
    }

    // 3. Dosya validasyonu
    if (!file.type.startsWith("image/")) {
      return NextResponse.json(
        { error: "File must be an image" },
        { status: 400 }
      )
    }

    if (file.size > 10 * 1024 * 1024) {
      return NextResponse.json(
        { error: "File size must be less than 10MB" },
        { status: 400 }
      )
    }

    // 4. Dosyayı geçici olarak kaydet
    const buffer = await file.arrayBuffer()
    const tempPath = join("/tmp", `face-${randomBytes(8).toString("hex")}`)
    await writeFile(tempPath, Buffer.from(buffer))

    try {
      // 5. Görüntüyü optimize et
      const optimizedBuffer = await geminiService.optimizeImage(tempPath)
      const imageBase64 = optimizedBuffer.toString("base64")

      // 6. Analiz yap
      const analysis = await geminiService.analyzeFace(imageBase64)

      // 7. Veritabanına kaydet
      const reading = await prisma.faceAnalysisReading.create({
        data: {
          userId: session.user.id,
          imageUrl: `/api/images/${randomBytes(8).toString("hex")}.jpg`,
          imageHash: require("crypto")
            .createHash("sha256")
            .update(imageBase64)
            .digest("hex"),
          faceShape: analysis.data.faceShape,
          personalityType: analysis.data.personalityType,
          temperament: analysis.data.temperament,
          strengths: analysis.data.strengths.join(", "),
          weaknesses: analysis.data.weaknesses.join(", "),
          relationshipStyle: analysis.data.relationshipStyle,
          careerSuggestions: analysis.data.careerSuggestions.join(", "),
          overallAnalysis: analysis.data.overallProfile,
          confidenceScore: analysis.confidence,
          analysisDetails: analysis.data,
        },
      })

      return NextResponse.json({
        success: true,
        data: reading,
      })
    } finally {
      // Geçici dosyayı sil
      await unlink(tempPath).catch(() => {})
    }
  } catch (error) {
    console.error("Face analysis error:", error)
    return NextResponse.json(
      { error: "Analysis failed" },
      { status: 500 }
    )
  }
}
```

---

## 📊 Admin Panel - Model Yönetimi

```typescript
// app/api/admin/ai-models/route.ts

import { NextRequest, NextResponse } from "next/server"
import { auth } from "@/auth"
import { prisma } from "@/lib/db"

export async function GET(req: NextRequest) {
  try {
    const session = await auth()
    if (!session?.user?.role !== "ADMIN") {
      return NextResponse.json({ error: "Forbidden" }, { status: 403 })
    }

    const settings = await prisma.adminSettings.findFirst()

    return NextResponse.json({
      success: true,
      data: {
        palmistryModel: settings?.palmistryModel || "gemini-2.5-flash",
        faceAnalysisModel: settings?.faceAnalysisModel || "gemini-2.5-flash",
        dailyHoroscopeModel: settings?.dailyHoroscopeModel || "gemini-2.5-flash",
        temperature: settings?.aiTemperature || 0.7,
        maxTokens: settings?.aiMaxTokens || 2000,
      },
    })
  } catch (error) {
    console.error("Error fetching AI models:", error)
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    )
  }
}

export async function PATCH(req: NextRequest) {
  try {
    const session = await auth()
    if (!session?.user?.role !== "ADMIN") {
      return NextResponse.json({ error: "Forbidden" }, { status: 403 })
    }

    const body = await req.json()

    const settings = await prisma.adminSettings.updateMany({
      data: {
        palmistryModel: body.palmistryModel,
        faceAnalysisModel: body.faceAnalysisModel,
        dailyHoroscopeModel: body.dailyHoroscopeModel,
        aiTemperature: body.temperature,
        aiMaxTokens: body.maxTokens,
      },
    })

    return NextResponse.json({
      success: true,
      message: "AI models updated successfully",
    })
  } catch (error) {
    console.error("Error updating AI models:", error)
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    )
  }
}
```

---

## 🔐 Rate Limiting

```typescript
// lib/rate-limit.ts

import { Ratelimit } from "@upstash/ratelimit"
import { Redis } from "@upstash/redis"

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL,
  token: process.env.UPSTASH_REDIS_REST_TOKEN,
})

// Palmistry: 10 requests per hour per user
export const palmistryRateLimit = new Ratelimit({
  redis: redis,
  limiter: Ratelimit.slidingWindow(10, "1 h"),
  analytics: true,
})

// Face Analysis: 10 requests per hour per user
export const faceAnalysisRateLimit = new Ratelimit({
  redis: redis,
  limiter: Ratelimit.slidingWindow(10, "1 h"),
  analytics: true,
})
```

---

## 📊 Monitoring

```typescript
// lib/monitoring/gemini-monitor.ts

export class GeminiMonitor {
  async trackAnalysis(
    type: "palmistry" | "face",
    model: string,
    duration: number,
    success: boolean
  ) {
    // Veritabanına log kaydet
    await prisma.apiLog.create({
      data: {
        service: "gemini-vision",
        type,
        model,
        duration,
        success,
        timestamp: new Date(),
      },
    })
  }

  async getUsageStats(days: number = 30) {
    const stats = await prisma.apiLog.groupBy({
      by: ["type", "success"],
      where: {
        timestamp: {
          gte: new Date(Date.now() - days * 24 * 60 * 60 * 1000),
        },
      },
      _count: true,
    })

    return stats
  }
}
```

---

## 🚀 Deployment Checklist

- [ ] Google API key'i al
- [ ] Vision API'yi enable et
- [ ] Rate limiting ayarla
- [ ] Error handling kur
- [ ] Logging sistemi
- [ ] Monitoring ve alerting
- [ ] Backup stratejisi
- [ ] Disaster recovery plan
- [ ] Performance testing
- [ ] Security audit

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Implementation Ready
