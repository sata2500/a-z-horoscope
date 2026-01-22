# AZ-Horoscope v2: Admin Panel - AI Model Yönetimi

**Tarih:** 22 Ocak 2026  
**Durum:** Design & Implementation

---

## 🎯 Özet

Admin paneli üzerinden tüm AI modellerini yönetme, seçme, konfigüre etme ve monitoring yapma sistemi.

---

## 📋 Admin Panel Yapısı

```
Admin Dashboard
├── AI Settings
│   ├── Model Selection
│   ├── Model Parameters
│   ├── API Key Management
│   └── Usage Statistics
├── Palmistry Settings
│   ├── Model Selection
│   ├── Prompt Templates
│   └── Analysis Settings
├── Face Analysis Settings
│   ├── Model Selection
│   ├── Prompt Templates
│   └── Analysis Settings
└── Daily Horoscope Settings
    ├── Model Selection
    ├── Prompt Templates
    └── Analysis Settings
```

---

## 🤖 Model Seçimi

### Palmistry Modeli

```typescript
// components/admin/palmistry-model-selector.tsx

"use client"

import { useState } from "react"
import { Button } from "@/components/ui/button"
import { Card } from "@/components/ui/card"
import { Select } from "@/components/ui/select"

const PALMISTRY_MODELS = [
  {
    id: "gemini-2.5-flash",
    name: "Gemini 2.5 Flash",
    description: "Hızlı ve uygun fiyatlı. Çoğu analiz için yeterli.",
    speed: "Çok Hızlı",
    accuracy: "Yüksek",
    cost: "Düşük",
    recommended: true,
  },
  {
    id: "gemini-2.0-pro",
    name: "Gemini 2.0 Pro",
    description: "Daha yüksek doğruluk. Daha detaylı analizler.",
    speed: "Orta",
    accuracy: "Çok Yüksek",
    cost: "Yüksek",
    recommended: false,
  },
]

export function PalmistryModelSelector() {
  const [selectedModel, setSelectedModel] = useState("gemini-2.5-flash")
  const [isSaving, setIsSaving] = useState(false)

  const handleSave = async () => {
    setIsSaving(true)
    try {
      const response = await fetch("/api/admin/ai-models", {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          palmistryModel: selectedModel,
        }),
      })

      if (response.ok) {
        // Success toast
      }
    } finally {
      setIsSaving(false)
    }
  }

  return (
    <div className="space-y-4">
      <h3 className="text-lg font-semibold">Palmistry Modeli Seçimi</h3>

      <div className="grid gap-4">
        {PALMISTRY_MODELS.map((model) => (
          <Card
            key={model.id}
            className={`p-4 cursor-pointer border-2 transition-colors ${
              selectedModel === model.id
                ? "border-blue-500 bg-blue-50"
                : "border-gray-200"
            }`}
            onClick={() => setSelectedModel(model.id)}
          >
            <div className="flex items-start justify-between">
              <div>
                <h4 className="font-semibold">{model.name}</h4>
                <p className="text-sm text-gray-600">{model.description}</p>
                <div className="mt-2 flex gap-4 text-sm">
                  <span>⚡ Hız: {model.speed}</span>
                  <span>🎯 Doğruluk: {model.accuracy}</span>
                  <span>💰 Maliyet: {model.cost}</span>
                </div>
              </div>
              {model.recommended && (
                <span className="bg-green-100 text-green-800 px-2 py-1 rounded text-xs font-semibold">
                  Önerilen
                </span>
              )}
            </div>
          </Card>
        ))}
      </div>

      <Button onClick={handleSave} disabled={isSaving}>
        {isSaving ? "Kaydediliyor..." : "Kaydet"}
      </Button>
    </div>
  )
}
```

### Face Analysis Modeli

```typescript
// components/admin/face-analysis-model-selector.tsx

"use client"

import { useState } from "react"
import { Button } from "@/components/ui/button"
import { Card } from "@/components/ui/card"

const FACE_ANALYSIS_MODELS = [
  {
    id: "gemini-2.5-flash",
    name: "Gemini 2.5 Flash",
    description: "Hızlı ve uygun fiyatlı. Çoğu analiz için yeterli.",
    speed: "Çok Hızlı",
    accuracy: "Yüksek",
    cost: "Düşük",
    recommended: true,
  },
  {
    id: "gemini-2.0-pro",
    name: "Gemini 2.0 Pro",
    description: "Daha yüksek doğruluk. Daha detaylı analizler.",
    speed: "Orta",
    accuracy: "Çok Yüksek",
    cost: "Yüksek",
    recommended: false,
  },
]

export function FaceAnalysisModelSelector() {
  const [selectedModel, setSelectedModel] = useState("gemini-2.5-flash")
  const [isSaving, setIsSaving] = useState(false)

  const handleSave = async () => {
    setIsSaving(true)
    try {
      const response = await fetch("/api/admin/ai-models", {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          faceAnalysisModel: selectedModel,
        }),
      })

      if (response.ok) {
        // Success toast
      }
    } finally {
      setIsSaving(false)
    }
  }

  return (
    <div className="space-y-4">
      <h3 className="text-lg font-semibold">Face Analysis Modeli Seçimi</h3>

      <div className="grid gap-4">
        {FACE_ANALYSIS_MODELS.map((model) => (
          <Card
            key={model.id}
            className={`p-4 cursor-pointer border-2 transition-colors ${
              selectedModel === model.id
                ? "border-blue-500 bg-blue-50"
                : "border-gray-200"
            }`}
            onClick={() => setSelectedModel(model.id)}
          >
            <div className="flex items-start justify-between">
              <div>
                <h4 className="font-semibold">{model.name}</h4>
                <p className="text-sm text-gray-600">{model.description}</p>
                <div className="mt-2 flex gap-4 text-sm">
                  <span>⚡ Hız: {model.speed}</span>
                  <span>🎯 Doğruluk: {model.accuracy}</span>
                  <span>💰 Maliyet: {model.cost}</span>
                </div>
              </div>
              {model.recommended && (
                <span className="bg-green-100 text-green-800 px-2 py-1 rounded text-xs font-semibold">
                  Önerilen
                </span>
              )}
            </div>
          </Card>
        ))}
      </div>

      <Button onClick={handleSave} disabled={isSaving}>
        {isSaving ? "Kaydediliyor..." : "Kaydet"}
      </Button>
    </div>
  )
}
```

---

## ⚙️ Model Parametreleri

```typescript
// components/admin/model-parameters.tsx

"use client"

import { useState } from "react"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Slider } from "@/components/ui/slider"
import { Card } from "@/components/ui/card"

export function ModelParameters() {
  const [temperature, setTemperature] = useState(0.7)
  const [maxTokens, setMaxTokens] = useState(2000)
  const [topP, setTopP] = useState(0.9)
  const [topK, setTopK] = useState(40)
  const [isSaving, setIsSaving] = useState(false)

  const handleSave = async () => {
    setIsSaving(true)
    try {
      const response = await fetch("/api/admin/ai-models", {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          temperature,
          maxTokens,
          topP,
          topK,
        }),
      })

      if (response.ok) {
        // Success toast
      }
    } finally {
      setIsSaving(false)
    }
  }

  return (
    <Card className="p-6 space-y-6">
      <h3 className="text-lg font-semibold">Model Parametreleri</h3>

      {/* Temperature */}
      <div>
        <label className="block text-sm font-medium mb-2">
          Temperature: {temperature.toFixed(2)}
        </label>
        <Slider
          min={0}
          max={2}
          step={0.1}
          value={[temperature]}
          onValueChange={(value) => setTemperature(value[0])}
        />
        <p className="text-xs text-gray-600 mt-2">
          Düşük (0.0): Tutarlı, tekrarlayan yanıtlar
          <br />
          Yüksek (2.0): Yaratıcı, çeşitli yanıtlar
        </p>
      </div>

      {/* Max Tokens */}
      <div>
        <label className="block text-sm font-medium mb-2">
          Max Tokens: {maxTokens}
        </label>
        <Input
          type="number"
          min={100}
          max={4000}
          value={maxTokens}
          onChange={(e) => setMaxTokens(parseInt(e.target.value))}
        />
        <p className="text-xs text-gray-600 mt-2">
          Yanıtın maksimum uzunluğu (token sayısı)
        </p>
      </div>

      {/* Top P */}
      <div>
        <label className="block text-sm font-medium mb-2">
          Top P: {topP.toFixed(2)}
        </label>
        <Slider
          min={0}
          max={1}
          step={0.05}
          value={[topP]}
          onValueChange={(value) => setTopP(value[0])}
        />
        <p className="text-xs text-gray-600 mt-2">
          Nucleus sampling: Olasılık dağılımının ne kadarını kullanacak
        </p>
      </div>

      {/* Top K */}
      <div>
        <label className="block text-sm font-medium mb-2">
          Top K: {topK}
        </label>
        <Input
          type="number"
          min={1}
          max={100}
          value={topK}
          onChange={(e) => setTopK(parseInt(e.target.value))}
        />
        <p className="text-xs text-gray-600 mt-2">
          En olası K token'dan seçim yap
        </p>
      </div>

      <Button onClick={handleSave} disabled={isSaving} className="w-full">
        {isSaving ? "Kaydediliyor..." : "Parametreleri Kaydet"}
      </Button>
    </Card>
  )
}
```

---

## 🔑 API Key Yönetimi

```typescript
// components/admin/api-key-management.tsx

"use client"

import { useState } from "react"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Card } from "@/components/ui/card"
import { Eye, EyeOff, Copy, RotateCw } from "lucide-react"

export function ApiKeyManagement() {
  const [apiKey, setApiKey] = useState("••••••••••••••••••••••••••••••••")
  const [showKey, setShowKey] = useState(false)
  const [isTesting, setIsTesting] = useState(false)
  const [testResult, setTestResult] = useState<null | boolean>(null)

  const handleTestConnection = async () => {
    setIsTesting(true)
    try {
      const response = await fetch("/api/admin/ai-models/test", {
        method: "POST",
      })

      setTestResult(response.ok)
    } finally {
      setIsTesting(false)
    }
  }

  const handleRotateKey = async () => {
    // Yeni key oluştur
  }

  const handleCopyKey = () => {
    navigator.clipboard.writeText(apiKey)
  }

  return (
    <Card className="p-6 space-y-4">
      <h3 className="text-lg font-semibold">Google API Key Yönetimi</h3>

      <div>
        <label className="block text-sm font-medium mb-2">API Key</label>
        <div className="flex gap-2">
          <Input
            type={showKey ? "text" : "password"}
            value={apiKey}
            readOnly
            className="flex-1"
          />
          <Button
            variant="outline"
            size="icon"
            onClick={() => setShowKey(!showKey)}
          >
            {showKey ? <EyeOff size={18} /> : <Eye size={18} />}
          </Button>
          <Button
            variant="outline"
            size="icon"
            onClick={handleCopyKey}
          >
            <Copy size={18} />
          </Button>
        </div>
      </div>

      <div>
        <h4 className="font-medium mb-2">Bağlantı Testi</h4>
        <Button
          onClick={handleTestConnection}
          disabled={isTesting}
          className="w-full"
        >
          {isTesting ? "Test Ediliyor..." : "Bağlantıyı Test Et"}
        </Button>
        {testResult !== null && (
          <div className={`mt-2 p-2 rounded text-sm ${
            testResult
              ? "bg-green-100 text-green-800"
              : "bg-red-100 text-red-800"
          }`}>
            {testResult ? "✅ Bağlantı başarılı" : "❌ Bağlantı başarısız"}
          </div>
        )}
      </div>

      <div>
        <h4 className="font-medium mb-2">API Key Rotasyonu</h4>
        <Button
          variant="outline"
          onClick={handleRotateKey}
          className="w-full"
        >
          <RotateCw size={18} className="mr-2" />
          Yeni Key Oluştur
        </Button>
        <p className="text-xs text-gray-600 mt-2">
          Eski key otomatik olarak devre dışı bırakılacak
        </p>
      </div>
    </Card>
  )
}
```

---

## 📊 Kullanım İstatistikleri

```typescript
// components/admin/usage-statistics.tsx

"use client"

import { useEffect, useState } from "react"
import { Card } from "@/components/ui/card"
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip } from "recharts"

export function UsageStatistics() {
  const [stats, setStats] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    const fetchStats = async () => {
      try {
        const response = await fetch("/api/admin/ai-models/stats")
        const data = await response.json()
        setStats(data)
      } finally {
        setLoading(false)
      }
    }

    fetchStats()
  }, [])

  if (loading) return <div>Yükleniyor...</div>

  return (
    <div className="space-y-6">
      <div className="grid grid-cols-3 gap-4">
        <Card className="p-4">
          <h4 className="text-sm font-medium text-gray-600">Günlük Kullanım</h4>
          <p className="text-2xl font-bold mt-2">{stats?.dailyUsage || 0}</p>
        </Card>
        <Card className="p-4">
          <h4 className="text-sm font-medium text-gray-600">Aylık Kullanım</h4>
          <p className="text-2xl font-bold mt-2">{stats?.monthlyUsage || 0}</p>
        </Card>
        <Card className="p-4">
          <h4 className="text-sm font-medium text-gray-600">Tahmini Maliyet</h4>
          <p className="text-2xl font-bold mt-2">${stats?.estimatedCost || 0}</p>
        </Card>
      </div>

      <Card className="p-4">
        <h4 className="font-medium mb-4">Kullanım Trendi (Son 30 Gün)</h4>
        <LineChart width={500} height={300} data={stats?.trend || []}>
          <CartesianGrid strokeDasharray="3 3" />
          <XAxis dataKey="date" />
          <YAxis />
          <Tooltip />
          <Line type="monotone" dataKey="usage" stroke="#8884d8" />
        </LineChart>
      </Card>

      <Card className="p-4">
        <h4 className="font-medium mb-4">Analiz Türü Dağılımı</h4>
        <div className="space-y-2">
          <div>
            <div className="flex justify-between text-sm mb-1">
              <span>Palmistry</span>
              <span>{stats?.palmistryCount || 0}</span>
            </div>
            <div className="bg-gray-200 rounded-full h-2">
              <div
                className="bg-blue-500 h-2 rounded-full"
                style={{
                  width: `${(stats?.palmistryCount / stats?.totalCount) * 100}%`,
                }}
              />
            </div>
          </div>
          <div>
            <div className="flex justify-between text-sm mb-1">
              <span>Face Analysis</span>
              <span>{stats?.faceAnalysisCount || 0}</span>
            </div>
            <div className="bg-gray-200 rounded-full h-2">
              <div
                className="bg-green-500 h-2 rounded-full"
                style={{
                  width: `${(stats?.faceAnalysisCount / stats?.totalCount) * 100}%`,
                }}
              />
            </div>
          </div>
          <div>
            <div className="flex justify-between text-sm mb-1">
              <span>Daily Horoscope</span>
              <span>{stats?.horoscopeCount || 0}</span>
            </div>
            <div className="bg-gray-200 rounded-full h-2">
              <div
                className="bg-purple-500 h-2 rounded-full"
                style={{
                  width: `${(stats?.horoscopeCount / stats?.totalCount) * 100}%`,
                }}
              />
            </div>
          </div>
        </div>
      </Card>
    </div>
  )
}
```

---

## 📝 Prompt Templates

```typescript
// components/admin/prompt-templates.tsx

"use client"

import { useState } from "react"
import { Button } from "@/components/ui/button"
import { Textarea } from "@/components/ui/textarea"
import { Card } from "@/components/ui/card"

const DEFAULT_PROMPTS = {
  palmistry: `
    Lütfen bu el fotoğrafını detaylı bir şekilde analiz edin...
  `,
  faceAnalysis: `
    Lütfen bu yüz fotoğrafını detaylı bir şekilde analiz edin...
  `,
  horoscope: `
    Lütfen {zodiacSign} burcu için günlük bir yorum yapın...
  `,
}

export function PromptTemplates() {
  const [prompts, setPrompts] = useState(DEFAULT_PROMPTS)
  const [isSaving, setIsSaving] = useState(false)

  const handleSave = async () => {
    setIsSaving(true)
    try {
      const response = await fetch("/api/admin/prompts", {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(prompts),
      })

      if (response.ok) {
        // Success toast
      }
    } finally {
      setIsSaving(false)
    }
  }

  return (
    <div className="space-y-6">
      <h3 className="text-lg font-semibold">Prompt Templates</h3>

      {Object.entries(prompts).map(([key, value]) => (
        <Card key={key} className="p-4">
          <label className="block text-sm font-medium mb-2 capitalize">
            {key} Prompt
          </label>
          <Textarea
            value={value}
            onChange={(e) =>
              setPrompts({ ...prompts, [key]: e.target.value })
            }
            rows={6}
            className="font-mono text-sm"
          />
        </Card>
      ))}

      <Button onClick={handleSave} disabled={isSaving} className="w-full">
        {isSaving ? "Kaydediliyor..." : "Prompt'ları Kaydet"}
      </Button>
    </div>
  )
}
```

---

## 🔄 Veritabanı Şeması (Admin Settings)

```prisma
model AdminSettings {
  id                    String   @id @default(cuid())
  
  // Model Seçimleri
  palmistryModel        String   @default("gemini-2.5-flash")
  faceAnalysisModel     String   @default("gemini-2.5-flash")
  dailyHoroscopeModel   String   @default("gemini-2.5-flash")
  
  // Model Parametreleri
  aiTemperature         Float    @default(0.7)
  aiMaxTokens           Int      @default(2000)
  aiTopP                Float    @default(0.9)
  aiTopK                Int      @default(40)
  
  // API Settings
  googleApiKey          String   @db.Text
  apiKeyRotatedAt       DateTime?
  
  // Prompt Templates
  palmistryPrompt       String   @db.Text
  faceAnalysisPrompt    String   @db.Text
  horoscopePrompt       String   @db.Text
  
  // Rate Limiting
  palmistryRateLimit    Int      @default(10)  // per hour
  faceAnalysisRateLimit Int      @default(10)  // per hour
  
  // Maintenance
  maintenanceMode       Boolean  @default(false)
  
  // Metadata
  createdAt             DateTime @default(now())
  updatedAt             DateTime @updatedAt
  
  @@map("admin_settings")
}

model ApiUsageLog {
  id              String   @id @default(cuid())
  service         String   // "gemini-vision"
  analysisType    String   // "palmistry", "face", "horoscope"
  model           String
  inputTokens     Int
  outputTokens    Int
  duration        Int      // milliseconds
  success         Boolean
  errorMessage    String?
  cost            Float
  timestamp       DateTime @default(now())
  
  @@index([service, analysisType])
  @@index([timestamp])
  @@map("api_usage_logs")
}
```

---

## 📊 Admin Panel Sayfası

```typescript
// app/admin/ai-settings/page.tsx

"use client"

import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs"
import { PalmistryModelSelector } from "@/components/admin/palmistry-model-selector"
import { FaceAnalysisModelSelector } from "@/components/admin/face-analysis-model-selector"
import { ModelParameters } from "@/components/admin/model-parameters"
import { ApiKeyManagement } from "@/components/admin/api-key-management"
import { UsageStatistics } from "@/components/admin/usage-statistics"
import { PromptTemplates } from "@/components/admin/prompt-templates"

export default function AiSettingsPage() {
  return (
    <div className="space-y-6">
      <div>
        <h1 className="text-3xl font-bold">AI Model Yönetimi</h1>
        <p className="text-gray-600">
          Tüm AI modellerini yönetin, seçin ve konfigüre edin
        </p>
      </div>

      <Tabs defaultValue="models" className="w-full">
        <TabsList className="grid w-full grid-cols-4">
          <TabsTrigger value="models">Model Seçimi</TabsTrigger>
          <TabsTrigger value="parameters">Parametreler</TabsTrigger>
          <TabsTrigger value="api">API Key</TabsTrigger>
          <TabsTrigger value="stats">İstatistikler</TabsTrigger>
        </TabsList>

        <TabsContent value="models" className="space-y-6">
          <PalmistryModelSelector />
          <FaceAnalysisModelSelector />
        </TabsContent>

        <TabsContent value="parameters">
          <ModelParameters />
        </TabsContent>

        <TabsContent value="api">
          <ApiKeyManagement />
        </TabsContent>

        <TabsContent value="stats">
          <UsageStatistics />
        </TabsContent>
      </Tabs>

      <Tabs defaultValue="prompts">
        <TabsList>
          <TabsTrigger value="prompts">Prompt Templates</TabsTrigger>
        </TabsList>

        <TabsContent value="prompts">
          <PromptTemplates />
        </TabsContent>
      </Tabs>
    </div>
  )
}
```

---

## 🚀 Deployment Checklist

- [ ] Admin panel sayfası oluşturuldu
- [ ] Model seçimi bileşenleri
- [ ] Parametre ayarlama sistemi
- [ ] API key yönetimi
- [ ] Kullanım istatistikleri
- [ ] Prompt template yönetimi
- [ ] Error handling
- [ ] Logging sistemi
- [ ] Monitoring ve alerting

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Design & Implementation Ready
