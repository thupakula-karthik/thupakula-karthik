# 🌾 AgriMitra
### A farmer-first digital agriculture platform for Telangana

<p align="center">
  <strong>Understand the farmer. Connect useful information. Support better-informed decisions.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Smart%20Agriculture-2E7D32?style=for-the-badge" alt="Smart agriculture">
  <img src="https://img.shields.io/badge/Focus-Telangana%20Farmers-15803D?style=for-the-badge" alt="Telangana farmers">
  <img src="https://img.shields.io/badge/Type-Full--Stack%20%2B%20AI-0E7490?style=for-the-badge" alt="Full stack and AI">
</p>

---

## 🎬 The idea

Agriculture information can be spread across different services: crop-health guidance, weather forecasts, market prices and farmer-to-farmer knowledge. **AgriMitra brings these key areas into one platform**, with an initial focus on the practical needs of farmers in Telangana.

The goal is not to replace agricultural experts. It is to make useful information easier to access and help farmers take more informed next steps.

## 🧭 At a glance

| | |
|---|---|
| **Project category** | Smart Agriculture · AI-assisted web platform |
| **Primary audience** | Farmers, initially focused on Telangana |
| **Frontend** | Next.js · React · TypeScript |
| **Backend** | Python · FastAPI |
| **Data & authentication** | Supabase |
| **AI integration** | Google Gemini |
| **External data** | Open-Meteo · Government market data |

## ✨ The farmer experience

<table>
  <tr>
    <td width="50%">
      <h3>🌿 AI CropDoctor</h3>
      Upload a crop image and receive an AI-generated suggestion about possible crop diseases. It is an aid for initial understanding, not a confirmed expert diagnosis.
    </td>
    <td width="50%">
      <h3>🌦️ Weather Updates</h3>
      View current weather conditions and a five-day forecast to help keep weather information close at hand.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>📈 Mandi Market Prices</h3>
      Explore available crop market-price information to support more informed selling decisions.
    </td>
    <td width="50%">
      <h3>🤝 AgriConnect</h3>
      A community space to ask farming questions and share experiences, tips and success stories.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🗂️ Diagnosis History</h3>
      Revisit saved crop-diagnosis records and their results.
    </td>
    <td width="50%">
      <h3>👨‍🌾 Farmer Dashboard</h3>
      A central place to reach the platform's agriculture features.
    </td>
  </tr>
</table>

## 🏗️ How the platform is organised

The diagram below is a high-level view of the application's main responsibilities, not a deployment guarantee.

```mermaid
flowchart TB
    F["👨‍🌾 Farmer"] --> UI["AgriMitra Web App<br/>Next.js · React · TypeScript"]
    UI --> AUTH["Supabase Auth"]
    UI --> DB["Supabase Database"]
    UI --> STORE["Supabase Storage"]
    UI --> API["Application APIs"]
    API --> AI["FastAPI · AI CropDoctor"]
    AI --> GEM["Gemini AI"]
    API --> WX["Open-Meteo Weather"]
    API --> M["Agricultural Market Data"]
    UI --> COM["AgriConnect Community"]
    DB --> HIST["Diagnosis History"]
    DB --> COM
```

## 🔄 Example user journeys

**Crop-health support**

```mermaid
flowchart LR
    A["Choose crop image"] --> B["Upload image"]
    B --> C["AI analysis request"]
    C --> D["Possible disease suggestion"]
    D --> E["Review result and history"]
```

**Checking useful information**

```mermaid
flowchart LR
    A["Open dashboard"] --> B["Weather forecast"]
    A --> C["Mandi prices"]
    A --> D["AgriConnect"]
```

## 🧰 Engineering focus

- **Full-stack integration:** connecting a Next.js interface with backend services and APIs.
- **Authentication and data:** using Supabase for user access and application records.
- **Image workflow:** handling crop-image uploads and AI-assisted analysis.
- **External data integration:** presenting weather and agricultural market information.
- **User-centred design:** organising features around understandable farmer tasks.

## 🛠️ Technology map

| Layer | Tools |
|---|---|
| User interface | Next.js, React, TypeScript |
| Backend service | Python, FastAPI |
| Authentication & database | Supabase |
| Image storage | Supabase Storage |
| AI-assisted analysis | Google Gemini |
| Weather | Open-Meteo |
| Market information | Government agricultural market data |
| Supporting deployment services | Vercel, Render, Cloudflare Workers |

## 🚧 Scope and responsible use

- AI outputs are suggestions and should not be treated as a definitive diagnosis or a substitute for qualified agricultural advice.
- Market information depends on the source dataset's coverage and update frequency.
- Weather information depends on the external weather provider.
- Feature availability and live deployment status can change; this document explains the project design and feature areas, not a promise of uninterrupted service.

## 🌱 What this project represents

AgriMitra is an exercise in understanding a real user group before choosing technology. It brings together web development, backend APIs, AI integration, data handling and practical product thinking around one problem space.

---

<p align="center">
  <strong>AgriMitra — Technology for smarter farming.</strong><br>
  Built by <a href="https://github.com/thupakula-karthik">Thupakula Karthik</a>
</p>

<p align="center">
  <a href="../../">← Back to GitHub Profile</a> · <a href="../../blob/main/PROJECTS.md">All Engineering Projects</a>
</p>
