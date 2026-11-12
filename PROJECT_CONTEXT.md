# 🤖 Telegram Business Auto-Responder Bot — Project Context

## 📌 Loyiha Haqida
Telegram Business hisobiga ulangan holda, mijozlar va shaxsiy xabarlarga 24/7 avtomatik ravishda aqlli, kontekstni eslab qoluvchi professional javob qaytaruvchi AI Business Bot. Render.com va VPS muhitlari uchun to'liq optimallashtirilgan.

## 🏗️ Arxitektura va Texnologiyalar
* **Framework:** Aiogram 3.x (`@dp.business_message()` handler)
* **AI Provayder:** AsyncOpenAI SDK orqali Google Gemini API (`gemini-2.5-flash` / OpenAI-mos endpoint)
* **Veb-server & Salomatlik:** Aiohttp HTTP server (`/health` va Render port binding `PORT=8080`)
* **Himoya va Xavfsizlik:**
  * Flood-limit (spamga qarshi bir nechta xabar cheklovi)
  * Sessiya xotirasi (har bir suhbatdosh uchun oxirgi 12 ta xabar)
  * Pre-commit security hook o'rnatilgan, maxfiy kalitlar faqat `.env` orqali boshqariladi.

## 📂 Fayllar Tuzilmasi
* `main.py` — Barcha Telegram Business ulanishlari, AI kontekst zanjiri va veb-server
* `Procfile` — Render/Railway bulutida ishga tushirish konfiguratsiyasi
* `requirements.txt` — Aiogram, aiohttp, openai, python-dotenv
* `.env` / `.env.example` — Standart konfiguratsiya andozasi

## 🌐 Git & GitHub
* **Repozitoriya:** `https://github.com/salomh46-rgb/telegram-business-bot.git`
