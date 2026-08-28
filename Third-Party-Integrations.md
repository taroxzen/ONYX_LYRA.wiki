# 🔌 Üçüncü Parti Entegrasyonlar / Third-Party Integrations

> 🌐 **Dil / Language:** 🇹🇷 **[Türkçe (Ana Dil)](#-türkçe-entegrasyonlar)** | 🇬🇧 **[English (Integrations)](#-english-integrations)**

---

# 🇹🇷 Türkçe (Entegrasyonlar)

ONYX LYRA, diğer popüler RGB ekosistemleri ve üçüncü parti araçlarla birlikte çalışabilecek esnek bir altyapıya sahiptir.

## 🌐 1. OpenRGB Desteği
- ONYX LYRA, GamePower LYRA 63K donanımı için doğrudan OpenRGB uyumlu C++ ve C# kontrolcü mimarisi (`RGBController_GamepowerLyra63K`) sunar.
- OpenRGB SDK istemcileri üzerinden klavye renkleri senkronize edilebilir.

## ⚡ 2. ASUS Aura Sync ve Razer Chroma Uyumu
- `AsusAuraSync.cs` modülü, anakart ve diğer çevre birimlerinin RGB sinyallerini dinleyerek klavye aydınlatmasını sistem genelindeki renklerle eşitleyebilir.

## 💬 3. Discord Rich Presence
- `DiscordRpcWatcher.cs` ile oynadığınız oyun, aktif profiliniz ve klavye aydınlatma modunuz Discord profil durumunuzda gösterilebilir.

## 🚀 4. Yerel HTTP REST SDK Sunucusu
- `HttpSdkServer.cs` yerel `http://127.0.0.1:18888` üzerinde bir REST API açarak Stream Deck, web siteleri veya Python scriptleri üzerinden klavye efektlerini kontrol etmenizi sağlar:
  - `POST /api/mode` -> `{"mode": 2, "color": 3}`
  - `POST /api/custom` -> `{"keys": [{"index": 17, "color": "#00FF66"}]}`

---
---

# 🇬🇧 English (Integrations)

Integration capabilities for OpenRGB, ASUS Aura Sync, Discord Rich Presence, and local HTTP REST SDK endpoints.
