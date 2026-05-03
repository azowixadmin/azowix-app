# 🏗️ Architecture - Azowix AI Logo Generator

## System Design
┌──────────────┐ ┌───────────────┐ ┌──────────────────┐
│ Frontend │──────▶│ Backend │──────▶│ Pollinations.ai │
│ (Vercel) │ POST │ (Vercel) │ fetch │ (FLUX AI) │
│ React App │ │ Express API │ │ Free Public API │
└──────────────┘ └───────────────┘ └──────────────────┘
│ │
▼ ▼
┌──────────────┐ ┌──────────────┐
│ Base64 JSON │ │ Raw Image │
│ Response │ │ Generated │
└──────────────┘ └──────────────┘
