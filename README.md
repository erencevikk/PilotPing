<div align="center">

# ✈️ PilotPing

### Your cockpit. Connected.

**Flight monitoring · 3D Approach Replay · Runway Touchdown Map · IVAO & VATSIM Telegram/Discord alerts · 10 Languages**

[![Latest release](https://img.shields.io/github/v/release/erencevikk/PilotPing?style=flat-square&label=Latest%20release)](https://github.com/erencevikk/PilotPing/releases/latest)
![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square)
![MSFS](https://img.shields.io/badge/MSFS-2020%20%7C%202024-1465A3?style=flat-square)
![X-Plane](https://img.shields.io/badge/X--Plane%2012-Experimental-orange?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-10-10B981?style=flat-square)

**[⬇ Download Windows Installer (v1.2.4)](https://github.com/erencevikk/PilotPing/releases/download/v1.2.4/PilotPing-v1.2.4-Setup.exe)** · **[📦 Download Portable ZIP (v1.2.4)](https://github.com/erencevikk/PilotPing/releases/download/v1.2.4/PilotPing-v1.2.4-Portable.zip)**

[Latest Release](https://github.com/erencevikk/PilotPing/releases/latest) · [Report a Bug](https://github.com/erencevikk/PilotPing/issues/new) · [Türkçe ↓](#türkçe)

</div>

---

## English

PilotPing (`v1.2.4`) is a free Windows x64 desktop companion by **Eren Çevik** for flight-simulator pilots (**MSFS 2020 / MSFS 2024**, plus experimental **X-Plane 12**) who want local flight records, 3D approach & landing analysis, and optional Telegram or Discord alerts when away from the cockpit.

### ✨ What's Included

- **Streamlined 4-Tab Interface & 10 Languages:** `Dashboard`, `Flight Plan`, `Flights`, and `Settings` (Quick Setup + collapsible Advanced Settings), with `Event History` and `Diagnostics` under `More ▾`. Defaults to English on first launch with live switching across **English, Turkish, German, Spanish, French, Portuguese (Brazil), Italian, Polish, Russian, and Simplified Chinese**.
- **3D Approach Replay (A320/B737 Model):** Open an interactive 3D replay directly from any Flight Report with real Pitch/Bank/Heading attitudes, scaled runway & approach lighting, 3D glidepath track, playback speed controls, and **Chase / Tower / Threshold** cameras.
- **Runway Touchdown Map, Bounce Counter & Frame-Rate Capture:** Top-down runway visualization showing threshold distance, centerline offset, ideal TDZ zone, bounce detection badge, and touchdown G-load measured around confirmed contact (including `ACCELERATION BODY Y` fusion for aircraft like the PMDG 737).
- **Flight Logbook, 3D Captain Medals & Ranks:** Local flight history with Zulu & arrival local times, 7-component landing scoring, 2D approach replay, 1-click PNG landing report card export, 3D Captain medals (*Precision*, *Safe Flight*, *Wind Master*, *Online Captain*, *Perfect*), clean flight streaks, and 3D Captain ranks (*Cadet Pilot*, *First Officer*, *Line Captain*, *Check Airman*).
- **Telegram & Discord Mobile Alerts:** Guided 3-step Telegram setup wizard (automatic BotFather token pickup + pairing) and bot-free Discord Relay (`Off` / `Backup` / `Always` modes) with private threads.
- **Quiet Present Defaults, 3D Corner Notices & Streamer Mode:** 3D corner notifications and cockpit EFB chimes are opt-in and stay quiet while **Present**; **Streamer Privacy Guard** masks sensitive IDs, tokens, and message contents.
- **Mini HUD & Live Route Map:** Movable Mini HUD overlay with position memory, opacity slider, and `Smart` / `Fixed` / `Alerts only` modes, plus SimBrief auto-fetch, live in-app Route & ATC Radar preview, waypoint/TOD reminders, and experimental MSFS AutoPause.

### Setup

1. Run `PilotPing-v1.2.4-Setup.exe` or extract the portable ZIP into its own folder (.NET 8 runtime, x64 `SimConnect.dll`, and `PilotPing.Vpilot.dll` are included). Verify the SHA-256 checksum from the matching release.
2. Start your simulator and PilotPing. The first-run wizard lets you choose your language, MSFS/Windows startup, SimBrief ID, and launch Telegram or Discord setup.
3. Customize **3D corner notifications**, **cockpit EFB chimes**, **Mini HUD**, and **Present** filters in **Settings**.
4. After landing, open **Flights** (or click the top **Landing Report Ready** banner) for your 3D Approach Replay, Runway Touchdown Map, 3D medals/ranks, and PNG card export.

[Detailed setup](INSTALLATION.md) · [Known limits](KNOWN_LIMITATIONS.md) · [Privacy and security](SECURITY.md) · [Attribution](THIRD_PARTY.md) · [MIT license](LICENSE)

### Screenshots

![PilotPing Flight Dashboard](docs/screenshots/dashboard-demo.png)
![PilotPing Flight Report and Runway Touchdown Map](docs/screenshots/landing-demo.png)
![PilotPing 3D Approach Replay](docs/screenshots/landing-replay-3d-demo.png)
![PilotPing 3D Captain Medals and Ranks](docs/screenshots/stats-ranks-demo.png)

---

## Türkçe

PilotPing (`v1.2.4`), **Eren Çevik** tarafından **MSFS 2020 / MSFS 2024** (ve deneysel **X-Plane 12**) pilotları için geliştirilen ücretsiz bir Windows x64 uçuş yardımcısıdır. Uçuşları yerel olarak kaydeder, 3B yaklaşma/iniş analizi sunar ve bilgisayar başında olmadığınızda (`Away`) isteğe bağlı Telegram veya Discord uyarıları gönderir.

### ✨ Öne Çıkan Özellikler

- **Sadeleştirilmiş 4 Sekmeli Arayüz & 10 Dil Desteği:** `Uçuş Paneli`, `Rota & TOD`, `Uçuşlar` ve `Ayarlar` (Hızlı Kurulum + daraltılabilir Gelişmiş Ayarlar). `Olay Geçmişi` ve `Tanılama` `Diğer ▾` menüsü altındadır. **İngilizce, Türkçe, Almanca, İspanyolca, Fransızca, Brezilya Portekizcesi, İtalyanca, Lehçe, Rusça ve Basitleştirilmiş Çince** dillerini destekler.
- **3D Yaklaşma Tekrarı (A320/B737 Modeli):** Uçuş Karnesi içinden gerçek Pitch/Bank/Heading açıları, ölçekli 3B pist ve yaklaşma ışıkları, 3B süzülme izi ve **Takip / Kule / Pist Başı** kameralarıyla etkileşimli 3B yaklaşma tekrarı açılabilir.
- **Pist Temas Haritası, Sıçrama (Bounce) Sayacı & Hassas G Ölçümü:** Eşik mesafesi, merkez hattı sapması, ideal TDZ bölgesi ve sıçrama rozetiyle üstten pist temas haritası. PMDG 737 gibi uçaklar dâhil `ACCELERATION BODY Y` ile doğru temas darbe G'si hesaplanır.
- **Uçuşlar, 3B Kaptan Madalyaları & Rütbeleri:** Zulu + varış yerel saati, 7 bileşenli iniş puanlaması, 2B yaklaşma tekrarı, tek tıkla PNG iniş karnesi kartı, 3B madalyalar (*Hassas İniş*, *Güvenli Uçuş*, *Rüzgâr Ustası*, *Online Kaptan*, *Kusursuz Uçuş*), temiz seri sayacı ve 3B kaptan rütbeleri (*Öğrenci Pilot*, *Yardımcı Pilot*, *Hat Kaptanı*, *Baş Kaptan*).
- **Telegram & Discord Mobil Bildirimleri:** 3 adımlı otomatik Telegram kurulum sihirbazı ve bot token gerektirmeyen Discord Relay (`Kapalı` / `Yedek` / `Her zaman` modları).
- **Sessiz `Present` Varsayılanları, 3B Köşe Bildirimleri & Yayıncı Modu:** Kokpit sesleri ve 3B köşe bildirimleri yeni kurulumlarda isteğe bağlı/kapalı başlar; bilgisayar başındayken (`Present`) rutin popuplar çıkmaz. Yayıncı modu hassas bilgileri gizler.
- **Mini HUD & Canlı Rota Haritası:** Konum hafızalı ve opaklık ayarlı Mini HUD, otomatik SimBrief çekimi, canlı Rota & ATC Radarı önizlemesi, waypoint/TOD hatırlatmaları ve deneysel MSFS AutoPause.

### Kurulum

1. `PilotPing-v1.2.4-Setup.exe` kurulumunu çalıştırın veya taşınabilir ZIP’i ayrı bir klasöre açın (.NET 8, x64 `SimConnect.dll` ve `PilotPing.Vpilot.dll` pakete dahildir). İlgili sürümdeki SHA-256 özetiyle doğrulayın.
2. İlk kurulum sihirbazından dilinizi, MSFS/Windows başlangıcını, SimBrief ID’nizi ve Telegram/Discord kurulumunu başlatın.
3. İnişten sonra **Uçuşlar** sekmesinden (veya üstteki **İniş Raporu Hazır** bandından) 3D Yaklaşma Tekrarı, Pist Temas Haritası, 3B madalyalar ve PNG karnenizi inceleyin.

[Ayrıntılı kurulum](INSTALLATION.md) · [Bilinen sınırlamalar](KNOWN_LIMITATIONS.md) · [Gizlilik ve güvenlik](SECURITY.md)
