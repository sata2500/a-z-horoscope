# AZ-Horoscope v2: Yeni Proje Başlangıç Rehberi

**Tarih:** 22 Ocak 2026  
**Versiyon:** 2.0 (Sıfırdan Başlangıç)  
**Yaklaşım:** MVP-First  
**Durum:** Başlamaya Hazır

---

## 🎯 Hızlı Özet

**AZ-Horoscope v2**, yapay zeka destekli astroloji platformunun **yeniden tasarlanmış versiyonu**dur. Bu versiyon:

- ✅ **Vercel'de** ve **Self-Hosted'da** çalışır
- ✅ **Admin paneli** ile AI modeli yönetimi
- ✅ **Versiyon yönetimi** ile geri dönüş
- ✅ **Veritabanı yedekleme/aktarımı**
- ✅ **MVP-first** yaklaşımla hızlı yayın
- ✅ **En son teknolojiler** (Next.js 16, Prisma 6, TypeScript 5.4+)

---

## 📋 Başlamadan Önce

### Gerekli Bilgiler
- GitHub: sata2500
- Domain: azhoroscope.com
- Geliştirici: Salih TANRISEVEN
- E-posta: salihtanriseven25@gmail.com

### Gerekli Araçlar
- Node.js 22.x+
- npm 10.x+
- Git
- Docker (Self-hosted için)
- PostgreSQL 15+ (Self-hosted için)

### Gerekli API Key'leri
- Google Gemini API Key
- Google OAuth Client ID/Secret
- Resend API Key (e-posta için)

---

## 🚀 Adım 1: Yeni Repository Oluşturma

### Seçenek 1: Mevcut Repo'yu Temizle
```bash
# Mevcut repo'ya git
cd /home/ubuntu/a-z-horoscope

# Yeni branch oluştur
git checkout -b v2-rewrite

# Tüm dosyaları sil (git history'yi koru)
git rm -r --cached .
git clean -fd

# .git klasörü hariç tüm dosyaları sil
rm -rf app components lib prisma public styles types
rm -f auth.ts proxy.ts next.config.ts tsconfig.json package.json

# Yeni dosyaları ekle (aşağıda)
```

### Seçenek 2: Yeni Repository Oluştur
```bash
# Yeni repo oluştur
mkdir az-horoscope-v2
cd az-horoscope-v2
git init
git remote add origin https://github.com/sata2500/az-horoscope-v2.git
```

---

## 📦 Adım 2: Proje Yapısını Oluştur

```bash
# Temel klasörleri oluştur
mkdir -p app/{admin,api,dashboard,horoscope,journal,natal-chart,zodiac}
mkdir -p components/{admin,astrology,journal,layout,ui}
mkdir -p lib/{admin,ai,backup,database,deployment,version}
mkdir -p prisma/migrations
mkdir -p scripts
mkdir -p docker
mkdir -p docs
mkdir -p public/{images,fonts}
mkdir -p styles
mkdir -p types
```

---

## 📝 Adım 3: package.json Oluştur

```json
{
  "name": "az-horoscope-v2",
  "version": "2.0.0",
  "description": "AI-Powered Astrology Platform",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "prisma generate && next build",
    "start": "next start",
    "lint": "eslint . --ext .ts,.tsx",
    "type-check": "tsc --noEmit",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev",
    "prisma:studio": "prisma studio",
    "db:push": "prisma db push",
    "db:seed": "tsx prisma/seed.ts",
    "admin:create": "tsx scripts/create-admin.ts",
    "backup:create": "bash scripts/backup.sh",
    "backup:restore": "bash scripts/restore.sh"
  },
  "dependencies": {
    "@auth/prisma-adapter": "^2.11.1",
    "@google/generative-ai": "^0.24.1",
    "@prisma/client": "^6.19.0",
    "@radix-ui/react-alert-dialog": "^1.1.15",
    "@radix-ui/react-avatar": "^1.1.11",
    "@radix-ui/react-checkbox": "^1.3.3",
    "@radix-ui/react-dialog": "^1.1.15",
    "@radix-ui/react-dropdown-menu": "^2.1.16",
    "@radix-ui/react-label": "^2.1.8",
    "@radix-ui/react-progress": "^1.1.8",
    "@radix-ui/react-select": "^2.2.6",
    "@radix-ui/react-slider": "^1.3.6",
    "@radix-ui/react-switch": "^1.2.6",
    "@radix-ui/react-tabs": "^1.1.13",
    "@upstash/ratelimit": "^2.0.7",
    "@upstash/redis": "^1.35.6",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "dotenv": "^17.2.3",
    "lucide-react": "^0.553.0",
    "next": "^16.0.1",
    "next-auth": "^5.0.0-beta.30",
    "next-themes": "^0.4.6",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-markdown": "^10.1.0",
    "recharts": "^3.4.1",
    "remark-gfm": "^4.0.1",
    "resend": "^6.4.2",
    "sweph": "^2.10.3-b-1",
    "tailwind-merge": "^3.4.0",
    "zod": "^4.1.12"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@tailwindcss/typography": "^0.5.19",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^9",
    "eslint-config-next": "^16.0.1",
    "prisma": "^6.19.0",
    "tailwindcss": "^4",
    "tsx": "^4.20.6",
    "typescript": "^5.4.0"
  },
  "engines": {
    "node": ">=22.0.0",
    "npm": ">=10.0.0"
  }
}
```

---

## ⚙️ Adım 4: Konfigürasyon Dosyaları

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "preserve",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true,
    "allowJs": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules"]
}
```

### next.config.ts
```typescript
import type { NextConfig } from "next"

const nextConfig: NextConfig = {
  reactStrictMode: true,
  swcMinify: true,
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "**.googleusercontent.com",
      },
    ],
  },
  headers: async () => {
    return [
      {
        source: "/:path*",
        headers: [
          {
            key: "X-Content-Type-Options",
            value: "nosniff",
          },
          {
            key: "X-Frame-Options",
            value: "DENY",
          },
          {
            key: "X-XSS-Protection",
            value: "1; mode=block",
          },
        ],
      },
    ]
  },
}

export default nextConfig
```

### .env.example
```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/az_horoscope"

# Google API
GOOGLE_API_KEY="your-gemini-api-key"
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# NextAuth
NEXTAUTH_SECRET="generate-with-openssl-rand-base64-32"
NEXTAUTH_URL="http://localhost:3000"

# Email Service
RESEND_API_KEY="your-resend-api-key"

# Upstash Redis (Rate Limiting)
UPSTASH_REDIS_REST_URL="your-upstash-url"
UPSTASH_REDIS_REST_TOKEN="your-upstash-token"

# Deployment
NEXT_PUBLIC_APP_URL="http://localhost:3000"
DEPLOYMENT_TYPE="vercel" # or "self-hosted"
```

### .gitignore
```
# Dependencies
node_modules/
.pnp
.pnp.js

# Testing
coverage/

# Next.js
.next/
out/
build/

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Logs
logs/
*.log
npm-debug.log*
yarn-debug.log*

# Database
prisma/dev.db
prisma/dev.db-journal

# Backups
backups/
*.backup
```

---

## 🗄️ Adım 5: Prisma Şeması

### prisma/schema.prisma
```prisma
// Temel şema (MVP)
// Detaylı şema YENI_PROJE_GEREKSINIMLER.md dosyasında

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole {
  USER
  ADMIN
}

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
  zodiacSign    String?
  role          UserRole  @default(USER)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  accounts      Account[]
  sessions      Session[]
  horoscopes    HoroscopeReading[]
  journals      JournalEntry[]

  @@map("users")
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
  @@map("accounts")
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("sessions")
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
  @@map("verification_tokens")
}

model HoroscopeReading {
  id          String   @id @default(cuid())
  userId      String
  zodiacSign  String
  readingType String   // "daily"
  content     String   @db.Text
  date        DateTime @default(now())
  createdAt   DateTime @default(now())

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId, zodiacSign, readingType])
  @@map("horoscope_readings")
}

model JournalEntry {
  id        String   @id @default(cuid())
  userId    String
  date      DateTime @default(now())
  title     String?
  content   String   @db.Text
  mood      Int      // 1-10
  tags      String[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId, date])
  @@map("journal_entries")
}

model AdminSettings {
  id              String   @id @default(cuid())
  aiProvider      String   @default("gemini")
  aiModel         String   @default("gemini-2.5-flash")
  aiTemperature   Float    @default(0.7)
  aiMaxTokens     Int      @default(1000)
  maintenanceMode Boolean  @default(false)
  updatedAt       DateTime @updatedAt

  @@map("admin_settings")
}
```

---

## 🔐 Adım 6: Auth Konfigürasyonu

### auth.ts
```typescript
import NextAuth from "next-auth"
import Google from "next-auth/providers/google"
import { PrismaAdapter } from "@auth/prisma-adapter"
import { prisma } from "@/lib/db"

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
  ],
  pages: {
    signIn: "/login",
  },
  callbacks: {
    async session({ session, user }) {
      session.user.id = user.id
      session.user.role = user.role
      return session
    },
  },
})
```

---

## 🚀 Adım 7: İlk Kurulum

```bash
# 1. Bağımlılıkları yükle
npm install

# 2. Prisma client'i oluştur
npx prisma generate

# 3. Veritabanı migrasyonları
npx prisma migrate dev --name init

# 4. Development server'ı başlat
npm run dev

# 5. http://localhost:3000 açarak kontrol et
```

---

## 📁 Sonraki Adımlar

### Haftası 1 (Altyapı)
1. [ ] Proje kurulumu tamamla
2. [ ] Vercel deployment ayarla
3. [ ] Self-hosted Docker setup
4. [ ] Auth sistemi test et
5. [ ] Veritabanı şeması finalize et

### Haftası 2 (Frontend & Admin)
1. [ ] Dashboard UI
2. [ ] Burç yorumları sayfası
3. [ ] Günlük sistemi
4. [ ] Admin paneli
5. [ ] Testing

### Haftası 3 (Deployment)
1. [ ] Vercel'e deploy
2. [ ] Self-hosted'a deploy
3. [ ] Performance optimization
4. [ ] Security audit
5. [ ] Production release

---

## 📚 Önemli Dosyalar

| Dosya | Amaç |
|-------|------|
| `YENI_PROJE_GEREKSINIMLER.md` | Teknik gereksinimler ve mimari |
| `MVP_FIRST_YOL_HARİTASI.md` | MVP kapsamı ve zaman çizelgesi |
| `DEPLOYMENT.md` | Vercel ve Self-hosted deployment |
| `ADMIN_PANEL.md` | Admin paneli özellikleri |
| `BACKUP_RESTORE.md` | Yedekleme ve geri yükleme |

---

## 🎯 Başarı Kriterleri

- [ ] Proje kurulumu tamamlandı
- [ ] Vercel deployment çalışıyor
- [ ] Self-hosted setup çalışıyor
- [ ] Tüm API endpoint'leri çalışıyor
- [ ] Admin paneli temel özellikleri
- [ ] Zero TypeScript errors
- [ ] Zero ESLint errors
- [ ] Build başarılı

---

## 💡 İpuçları

1. **Adım Adım İlerle:** Bir adımı tamamla, sonra diğerine geç
2. **Sık Commit Yap:** Her önemli adımda commit
3. **Test Et:** Her özelliği tamamladıktan sonra test et
4. **Dokümante Et:** Yeni özellikler için dokümantasyon yaz

---

**Hazırlayan:** Manus AI  
**Tarih:** 22 Ocak 2026  
**Durum:** Başlamaya Hazır
