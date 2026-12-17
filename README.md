# 🌾 Fasal Doctor

### AI-Powered Crop Disease Diagnosis & Agricultural Assistance for Indian Farmers

**Fasal Doctor** is a full-stack, multilingual Progressive Web Application (PWA) designed to make crop disease diagnosis and agricultural assistance more accessible to Indian farmers.

Farmers can capture or upload crop leaf images, receive AI-assisted disease information, explore organic and chemical treatment information, listen to voice-based guidance in their preferred language, and discover nearby agricultural stores.

Built with a mobile-first approach, Fasal Doctor combines AI, geospatial services, multilingual interfaces and offline-capable web technology into one platform.

**Languages Supported:** Hindi 🇮🇳 · Punjabi · English

---

## ✨ Key Features

### 🌱 AI-Powered Crop Disease Diagnosis
- Capture crop leaf images using a device camera.
- Upload images directly from the gallery.
- Analyze crop images using GPT-4o Vision.
- Built-in plant pathology knowledge engine as an alternative diagnosis path.
- Get disease information, symptoms, severity and confidence scores.
- Access organic remedies and chemical treatment information.

### 🗣️ Multilingual Voice Assistance
- Interface available in Hindi, Punjabi and English.
- Language-specific disease information and remedies.
- Text-to-speech support for spoken agricultural guidance.
- Integration with Google Cloud Text-to-Speech and Bhashini.
- Browser SpeechSynthesis fallback.
- Audio playback controls with pause, replay and speed adjustment.

### 📍 Nearby Agricultural Store Locator
- Interactive map powered by Leaflet and OpenStreetMap.
- Locate agricultural stores within a configurable 10 km radius.
- View store information, distance, contact details and available stock.
- Direct calling through phone links.
- Navigation through map directions.

### 📱 Progressive Web Application
- Installable on supported mobile and desktop devices.
- Responsive, mobile-first interface.
- Service Worker-based caching.
- Offline access to cached application assets.
- Camera and GPS access through browser APIs.
- High-contrast UI and touch-friendly navigation.

### 🧑‍🌾 Farmer-Centric Experience
- Simple navigation and large interactive controls.
- Clear visual indicators.
- Quick demonstration mode with sample crop diseases.
- Scan history and farmer language preferences.
- Government agricultural helpline access.

---

## 🏗️ System Architecture

Fasal Doctor follows a monorepo architecture with two primary applications:

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js 14, React, TypeScript | User interface and PWA |
| Styling | Tailwind CSS | Responsive UI |
| Backend | Node.js, Express, TypeScript | REST API and business logic |
| AI | GPT-4o Vision | Image-based crop diagnosis |
| LLM Integration | OpenAI / AI services | Intelligent disease information |
| Voice | Google Cloud TTS, Bhashini | Multilingual speech generation |
| Database | MongoDB / PostgreSQL | Application data |
| ORM / ODM | Prisma / Mongoose | Data management |
| Maps | Leaflet, OpenStreetMap | Nearby agricultural stores |
| Offline Support | Service Workers | Cached application assets |

### Architecture Overview

```text
                 FARMER
                    |
                    v
          Next.js Progressive Web App
                    |
          +---------+----------+
          |                    |
          v                    v
     Camera / Upload       Language UI
          |                    |
          +---------+----------+
                    |
                    v
              Express API
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
    AI Vision    Voice API   Store API
        |           |           |
        v           v           v
    GPT-4o      Google TTS   Geospatial
    Vision      / Bhashini   Search
        |           |           |
        +-----------+-----------+
                    |
                    v
                Database
```

---

## 📂 Project Structure

```text
fasal-doctor/
│
├── apps/
│   │
│   ├── web/                         # Next.js Frontend (PWA)
│   │   ├── public/
│   │   │   ├── manifest.json
│   │   │   ├── sw.js
│   │   │   ├── logo.jpg
│   │   │   ├── icon-192.png
│   │   │   └── icon-512.png
│   │   │
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── layout.tsx
│   │   │   │   ├── page.tsx
│   │   │   │   └── globals.css
│   │   │   │
│   │   │   ├── components/
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── CameraCapture.tsx
│   │   │   │   ├── AudioVoicePlayer.tsx
│   │   │   │   ├── DiagnosisResultCard.tsx
│   │   │   │   ├── StoreMap.tsx
│   │   │   │   └── BottomNav.tsx
│   │   │   │
│   │   │   ├── lib/
│   │   │   │   ├── api.ts
│   │   │   │   ├── speech.ts
│   │   │   │   └── translations.ts
│   │   │   │
│   │   │   └── types/
│   │   │
│   │   ├── next.config.mjs
│   │   ├── tailwind.config.ts
│   │   ├── tsconfig.json
│   │   └── package.json
│   │
│   └── server/                      # Express Backend
│       ├── prisma/
│       │   └── schema.prisma
│       │
│       ├── src/
│       │   ├── config/
│       │   │   ├── env.ts
│       │   │   └── db.ts
│       │   │
│       │   ├── controllers/
│       │   │   ├── scan.controller.ts
│       │   │   ├── voice.controller.ts
│       │   │   ├── store.controller.ts
│       │   │   └── disease.controller.ts
│       │   │
│       │   ├── models/
│       │   │   ├── User.model.ts
│       │   │   ├── Disease.model.ts
│       │   │   ├── ScanHistory.model.ts
│       │   │   └── AgriStore.model.ts
│       │   │
│       │   ├── services/
│       │   │   ├── aiVision.service.ts
│       │   │   ├── tts.service.ts
│       │   │   └── store.service.ts
│       │   │
│       │   ├── data/
│       │   │   ├── seedData.ts
│       │   │   └── seed.ts
│       │   │
│       │   └── index.ts
│       │
│       ├── .env.example
│       ├── tsconfig.json
│       └── package.json
│
├── package.json
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js 18 or later
- npm 9 or later
- MongoDB local installation or MongoDB Atlas account

Optional services:
- OpenAI API key
- Google Cloud Text-to-Speech credentials
- Bhashini API credentials
- PostgreSQL, if using the PostgreSQL configuration

### 1. Clone the Repository

```bash
git clone https://github.com/AkashChaudhary180/fasal-doctor.git

cd fasal-doctor
```

### 2. Install Dependencies

Install dependencies for the monorepo:

```bash
npm install
```

### 3. Configure Environment Variables

Copy the example environment file:

```bash
cp apps/server/.env.example apps/server/.env
```

Configure your environment variables:

```env
PORT=5001
NODE_ENV=development

MONGODB_URI=mongodb://127.0.0.1:27017/fasal_doctor

DATABASE_URL=postgresql://postgres:postgres@localhost:5432/fasal_doctor?schema=public

OPENAI_API_KEY=

GOOGLE_TTS_API_KEY=

BHASHINI_API_KEY=
BHASHINI_USER_ID=

CORS_ORIGIN=http://localhost:3000
```

Add the credentials for the services you intend to use.

**Security:** Never upload your `.env` file, API keys or other private credentials to GitHub.

### 4. Seed the Database

Populate the database with the included crop disease and agricultural store sample data:

```bash
npm run seed
```

### 5. Start the Application

Run the frontend and backend development servers:

```bash
npm run dev
```

Alternatively, start them separately.

**Backend:**

```bash
npm run dev:server
```

**Frontend:**

```bash
npm run dev:web
```

### 6. Open the Application

Frontend:

```text
http://localhost:3000
```

Backend:

```text
http://localhost:5001
```

---

## 🔌 API Reference

Fasal Doctor exposes REST APIs for crop diagnosis, voice generation, disease information and nearby store discovery.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/scan-crop` | Analyze crop leaf images |
| POST | `/api/generate-voice` | Generate spoken guidance |
| GET | `/api/nearby-stores` | Find nearby agricultural stores |
| GET | `/api/diseases` | Retrieve disease information |
| GET | `/api/health` | Check backend health |

### 1. Crop Disease Diagnosis

**Endpoint**

```http
POST /api/scan-crop
```

**Request Body**

```json
{
  "imageBase64": "data:image/jpeg;base64,...",
  "cropHint": "Wheat",
  "latitude": 29.6857,
  "longitude": 76.9905
}
```

**Response Structure**

```json
{
  "success": true,
  "scanId": "sample_scan_id",
  "data": {
    "cropType": "Wheat",
    "diseaseCode": "wheat_yellow_rust",
    "englishName": "Yellow Rust",
    "localNames": {
      "hi": "पीला रतुआ",
      "pa": "ਪੀਲੀ ਕੁੰਗੀ",
      "en": "Wheat Yellow Stripe Rust"
    },
    "confidence": 95,
    "symptoms": {},
    "remedies": {
      "organic": {},
      "chemical": {}
    },
    "severity": "CRITICAL",
    "recommendedProducts": [],
    "doctorAudioScript": {}
  }
}
```

### 2. Generate Voice Guidance

**Endpoint**

```http
POST /api/generate-voice
```

**Request Body**

```json
{
  "text": "Sample agricultural guidance",
  "language": "hi"
}
```

**Response**

```json
{
  "success": true,
  "data": {
    "format": "browser-speech-synthesis",
    "language": "hi-IN",
    "fallbackToBrowserSpeech": true
  }
}
```

### 3. Find Nearby Agricultural Stores

**Endpoint**

```http
GET /api/nearby-stores?lat=29.6857&lng=76.9905&radius=10
```

**Response Structure**

```json
{
  "success": true,
  "count": 1,
  "userLocation": {
    "latitude": 29.6857,
    "longitude": 76.9905
  },
  "radiusKm": 10,
  "stores": [
    {
      "id": "sample_store_id",
      "name": "Kisan Suvidha Krishi Seva Kendra",
      "phone": "+91XXXXXXXXXX",
      "address": "Sample address",
      "district": "Karnal",
      "state": "Haryana",
      "rating": 4.7,
      "distanceKm": 2.5,
      "verifiedKisanKendra": true,
      "availableStock": []
    }
  ]
}
```

---

## 🗄️ Database Design

The application includes models for managing farmer information, disease knowledge, scan history and agricultural stores.

| Model | Purpose |
|---|---|
| User | Farmer profiles and language preferences |
| Disease | Crop diseases, symptoms and remedies |
| ScanHistory | Records of crop diagnosis sessions |
| AgriStore | Agricultural store information and inventory |

### Geospatial Search

The store locator uses geospatial indexing and distance calculations to identify agricultural stores near a farmer's location.

The implementation uses MongoDB 2dsphere queries or Haversine-based distance calculations.

---

## 📱 PWA & Offline Capabilities

Fasal Doctor uses Progressive Web Application technology to provide an app-like experience.

- Installable through supported browsers.
- Web App Manifest for application metadata.
- Service Worker for caching application assets.
- Responsive layouts for mobile and desktop.
- Camera access through browser media APIs.
- GPS location access through browser geolocation APIs.
- Cached application shell for offline access.

**Note:** Offline caching of application assets does not mean AI diagnosis, external APIs, maps or database operations are available without an internet connection.

---

## 🧪 Build & Production

Build the application:

```bash
npm run build
```

Start the production application:

```bash
npm run start
```

For deployment, configure the required environment variables and database connections in your hosting environment.

---

## 🔒 Security & Responsible Usage

- Store API credentials in environment variables.
- Never expose private API keys in frontend code.
- Validate uploaded images and API inputs.
- Use HTTPS in production.
- Treat AI-generated disease predictions as decision-support information, not a guaranteed diagnosis.
- Verify treatment decisions with qualified agricultural experts and approved product labels.

---

## 🎯 Project Goals

Fasal Doctor aims to bring accessible digital agricultural assistance closer to farmers by combining:

- AI-assisted crop disease identification.
- Regional language accessibility.
- Voice-based agricultural guidance.
- Location-aware agricultural store discovery.
- Mobile-first and offline-capable technology.

---

## 👨‍💻 Author

**Akash Chaudhary**

B.Tech – Information Technology  
Indian Institute of Information Technology, Una

- GitHub: [@AkashChaudhary180](https://github.com/AkashChaudhary180)

---

## 📜 License

This project is licensed under the MIT License.

---

<p align="center">
  <b>🌾 Fasal Doctor — Making agricultural assistance more accessible through technology.</b>
</p>
