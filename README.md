<div align="center">

# ✈️ PilotPing 2.0

### Every flight leaves a trace.

**A free flight companion for MSFS 2020 / 2024 (X-Plane experimental), now with its own website and pilot community**

[![Latest release](https://img.shields.io/github/v/release/erencevikk/PilotPing?style=flat-square&label=Latest%20release)](https://github.com/erencevikk/PilotPing/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square)
![MSFS](https://img.shields.io/badge/MSFS-2020%20%7C%202024-1465A3?style=flat-square)
![X-Plane](https://img.shields.io/badge/X--Plane-Experimental-orange?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-10-10B981?style=flat-square)
![Price](https://img.shields.io/badge/Price-Free%2C%20no%20ads-2ea44f?style=flat-square)

### 🌐 [pilotping.app](https://pilotping.app)

**[⬇ Windows Installer (v2.0.2)](https://github.com/erencevikk/PilotPing/releases/download/v2.0.2/PilotPing-v2.0.2-Setup.exe)** · **[📦 Portable ZIP](https://github.com/erencevikk/PilotPing/releases/download/v2.0.2/PilotPing-v2.0.2-Portable.zip)** · [Release notes](https://github.com/erencevikk/PilotPing/releases/latest)

[🇹🇷 Türkçe](#türkçe) · [Discord](https://discord.gg/j4GzN9q7Ty) · [flightsim.to](https://flightsim.to/addon/119569/pilotping-ivao-vatsim-alerts-and-landing-analysis) · [YouTube](https://www.youtube.com/@eren_cevik) · [Report a bug](https://github.com/erencevikk/PilotPing/issues/new)

![PilotPing flight report with runway touchdown map](docs/screenshots/v2/flight-report.png)

</div>

---

## Contents

- [New in 2.0](#new-in-20)
- [The website](#the-website--pilotpingapp)
- [Landing analysis](#landing-analysis)
- [Career and passport](#career-and-passport)
- [Planning your flight](#planning-your-flight)
- [Inside the simulator](#inside-the-simulator)
- [Phone alerts](#phone-alerts)
- [Install](#install)
- [Privacy](#privacy)
- [Good to know](#good-to-know)

## New in 2.0

| | |
|---|---|
| 🌐 **A website and community** | [pilotping.app](https://pilotping.app): profile, live map, clubs, events, pilots |
| 🎖️ **Career 2.0** | 12 Captain ranks, 100+ medals, VFR medals, Pilot Room |
| 🗺️ **Passport** | Offline world map, country flags, continent stamps, next-flight ideas |
| 🛬 **Better analysis** | New score formula, approach and operations card, landing coach |
| 🧭 **Planning** | METAR/TAF, VATSIM ATC, SimBrief in the app, pre-flight card, shadow flight, VFR |
| 🖥️ **In the sim** | Toolbar panel and EFB tablet for MSFS |
| ▶️ **Start / Finish flight** | A status line shows whether the flight is being recorded, with one button; recording stays automatic, you never have to press it |
| ↩️ **Cancel a flight** | Drop the current flight with 10 seconds to undo; archive unfinished flights and bring them back |
| 🚪 **Closes with MSFS** | When MSFS started PilotPing, it also closes with the simulator (can be turned off) |
| 💾 **Your data** | Backup and restore, PDF logbook |

## The website · pilotping.app

PilotPing is no longer only a desktop app. Connect it to a free account and your flying continues in the browser.

![PilotPing home page](docs/screenshots/v2/web-home.png)

- **Profile, flights and medals** – your career and passport, visible where you choose.
- **Live flight radar** – see members who share their position, with filters for aircraft, phase, IFR/VFR, network and altitude.
- **Fly together** – group flights, events and clubs with a monthly club ranking.
- **Discover and pilots** – find other simmers and see their profiles.
- **You stay in control** – the account is optional. Signing up needs an e-mail address. You choose what is shared, and you can withdraw a flight or delete the account.

![PilotPing live flight radar](docs/screenshots/v2/web-live.png)

## Landing analysis

A soft touchdown is not the whole story. Every landing is scored out of 100 in seven parts:

| Component | Points |
|---|---|
| Peak G at impact | 25 |
| Vertical speed | 20 |
| Touchdown zone | 15 |
| Centerline | 10 |
| Nose alignment | 10 |
| Bank | 10 |
| Pitch | 10 |

Crosswind landings can earn a wind bonus. Bounces, off-centre or very hard touchdowns cost points.

- **3D and 2D approach replay** with chase, tower and threshold cameras.
- **Runway touchdown map**: threshold distance, centerline offset, ideal touchdown zone.
- **Approach and operations card**: stable gates at 1000 and 500 ft, flare, rollout, runway remaining, procedure alerts.
- **Landing coach** and a plain explanation of where points went.

![3D approach replay](docs/screenshots/v2/replay-3d.png)
![Approach and operations card](docs/screenshots/v2/approach-ops.png)

## Career and passport

- **12 Captain ranks** and **100+ medals** in several tiers, plus separate VFR medals.
- **Pilot Room**: your identity, showcase, story and goals.
- **Personal records and streaks**, monthly and yearly summaries, a report card per aircraft.
- **Passport**: offline world map, flags, continent stamps and a suggestion for where to fly next.

![Pilot Room](docs/screenshots/v2/pilot-room.png)
![Career overview](docs/screenshots/v2/career.png)
![Medals](docs/screenshots/v2/medals.png)
![Passport world map](docs/screenshots/v2/passport-map.png)
![Yearly summary](docs/screenshots/v2/wrapped.png)

## Planning your flight

- Live **METAR / TAF** and **VATSIM ATC** coverage, no API key needed.
- Detects installed **scenery and aircraft** and can suggest only what you own.
- **SimBrief inside the app**, then compare the plan with what you flew.
- **Pre-flight card**, daily challenge, route of the day.
- **Shadow flight**: follow a real airliner and compare both tracks.
- **VFR** briefing, curated airfields and pattern practice.

![Next flight and SimBrief](docs/screenshots/v2/next-flight.png)

## Inside the simulator

An optional toolbar panel (MSFS 2020 / 2024) and EFB tablet app (MSFS 2024) show your live flight with approach gates, the landing card with a runway diagram, your plan and career. PilotPing installs and removes these packages for you.

## Phone alerts

When you are away from the cockpit, PilotPing can notify **Telegram** or **Discord**: IVAO/VATSIM controller contact requests and private messages, autopilot disconnect, altitude deviation, waypoint and top-of-descent reminders, and the landing report. A movable Mini HUD and streamer privacy mode are included.

**10 languages:** English, Türkçe, Deutsch, Español, Français, Português (Brasil), Italiano, Polski, Русский, 简体中文.

## Install

1. Close an older PilotPing from the system tray.
2. Run `PilotPing-v2.0.2-Setup.exe`, or extract the portable ZIP into its own folder. .NET 8, x64 `SimConnect.dll` and the vPilot plugin are included.
3. Optional: compare the file with the SHA-256 list on the release page.
4. Start the simulator and PilotPing. The first-run wizard covers language, autostart, SimBrief and notifications.

Upgrading keeps your settings and logbook. The installer is not code-signed, so Windows SmartScreen may warn you.

## Privacy

The app works offline and keeps your logbook on your PC. Nothing goes to the website unless you connect an account and share it. The anonymous usage counter is off unless you turn it on. Details: [pilotping.app/privacy](https://pilotping.app/privacy.html) · [terms](https://pilotping.app/terms.html).

## Good to know

- 2.0.2 passes its automated tests; the final build has **not had a complete live test flight** in MSFS. Please [report anything odd](https://github.com/erencevikk/PilotPing/issues/new).
- X-Plane support is experimental.
- Automatic pause before descent is experimental and off by default.
- PilotPing is for flight simulation only, not for real-world aviation.

---

## Türkçe

**Her uçuş bir iz bırakır.** **MSFS 2020 / 2024 için ücretsiz uçuş yardımcısı (X-Plane deneysel). Artık kendi web sitesi ve pilot topluluğuyla.**

**[⬇ Windows Kurulum (v2.0.2)](https://github.com/erencevikk/PilotPing/releases/download/v2.0.2/PilotPing-v2.0.2-Setup.exe)** · **[📦 Taşınabilir ZIP](https://github.com/erencevikk/PilotPing/releases/download/v2.0.2/PilotPing-v2.0.2-Portable.zip)** · 🌐 [pilotping.app](https://pilotping.app)

## İçindekiler

- [2.0'da neler yeni](#20da-neler-yeni)
- [Web sitesi](#web-sitesi--pilotpingapp)
- [İniş analizi](#iniş-analizi)
- [Kariyer ve pasaport](#kariyer-ve-pasaport)
- [Uçuş planlama](#uçuş-planlama)
- [Simülatörün içinde](#simülatörün-içinde)
- [Telefon bildirimleri](#telefon-bildirimleri)
- [Kurulum](#kurulum)
- [Gizlilik](#gizlilik)
- [Bilmeniz gerekenler](#bilmeniz-gerekenler)

## 2.0'da neler yeni

| | |
|---|---|
| 🌐 **Web sitesi ve topluluk** | [pilotping.app](https://pilotping.app): profil, canlı harita, kulüpler, etkinlikler, Pilotlar |
| 🎖️ **Kariyer 2.0** | 12 kaptan rütbesi, 100'den fazla madalya, VFR madalyaları, Pilot Odası |
| 🗺️ **Pasaport** | Çevrimdışı dünya haritası, ülke bayrakları, kıta damgaları, sıradaki uçuş |
| 🛬 **Daha iyi analiz** | Yeni puan formülü, yaklaşma ve operasyon kartı, iniş koçu |
| 🧭 **Planlama** | METAR/TAF, VATSIM ATC, uygulama içinde SimBrief, uçuş öncesi kartı, gölge uçuş, VFR |
| 🖥️ **Sim içinde** | MSFS araç çubuğu paneli ve EFB tablet |
| ▶️ **Uçuşa başla / Uçuşu bitir** | Uçuşun kaydedilip kaydedilmediğini yazan satır ve tek düğme; kayıt yine otomatik, basmak zorunda değilsiniz |
| ↩️ **Uçuş iptali** | Süren uçuşu iptal edin, 10 saniye içinde geri alın; yarım kalan uçuşları arşivleyip geri getirin |
| 🚪 **Oyunla kapanma** | PilotPing'i MSFS açtıysa oyunla birlikte kapanır (kapatılabilir) |
| 💾 **Verileriniz** | Yedekleme / geri yükleme, PDF uçuş defteri |

## Web sitesi · pilotping.app

PilotPing artık yalnız bir masaüstü uygulaması değil. Ücretsiz bir hesaba bağlayın, uçuşlarınız tarayıcıda da yaşasın.

![PilotPing ana sayfa](docs/screenshots/v2/web-home-tr.png)

- **Profil, uçuşlar ve madalyalar** – kariyeriniz ve pasaportunuz, sizin seçtiğiniz görünürlükte.
- **Canlı uçuş radarı** – konumunu paylaşan üyeler; uçak, aşama, IFR/VFR, ağ ve irtifa filtreleri.
- **Birlikte uç** – grup uçuşları, etkinlikler ve aylık sıralamalı kulüpler.
- **Keşfet ve Pilotlar** – diğer simcileri bulun, profillerine bakın.
- **Kontrol sizde** – hesap isteğe bağlı. Kayıt için e-posta gerekir. Neyin paylaşılacağını siz seçersiniz; uçuşu geri çekebilir, hesabı silebilirsiniz.

![PilotPing canlı uçuş radarı](docs/screenshots/v2/web-live-tr.png)

## İniş analizi

Yumuşak teker koymak her şey değil. Her iniş yedi parçada, 100 üzerinden puanlanır:

| Bileşen | Puan |
|---|---|
| Temas anındaki tepe G | 25 |
| Dikey hız | 20 |
| Touchdown bölgesi | 15 |
| Centerline | 10 |
| Burun hizası | 10 |
| Yatış (Bank) | 10 |
| Yunuslama (Pitch) | 10 |

Yan rüzgârlı inişler rüzgâr bonusu kazanabilir. Sekme, merkezden sapma ve çok sert temas puan düşürür.

- **3B ve 2B yaklaşma tekrarı**; takip, kule ve pist başı kameraları.
- **Pist temas haritası**: eşik mesafesi, centerline sapması, ideal touchdown bölgesi.
- **Yaklaşma ve operasyon kartı**: 1000 ve 500 ft stabilize kapıları, flare, rollout, kalan pist, prosedür uyarıları.
- **İniş koçu** ve puanın nereden gittiğini anlatan açıklama.


## Kariyer ve pasaport

- Çok kademeli **12 kaptan rütbesi** ve **100'den fazla madalya**, ayrıca VFR madalyaları.
- **Pilot Odası**: kimliğiniz, vitrininiz, hikâyeniz ve hedefleriniz.
- **Kişisel rekorlar ve seriler**, aylık/yıllık özet, uçak başına karne.
- **Pasaport**: çevrimdışı dünya haritası, bayraklar, kıta damgaları ve sıradaki uçuş önerisi.


## Uçuş planlama

- API anahtarı gerektirmeyen canlı **METAR / TAF** ve **VATSIM ATC** kapsamı.
- Yüklü **scenery ve uçakları** tanır, yalnız sahip olduklarınızı önerebilir.
- **Uygulama içinde SimBrief**; uçuştan sonra planla karşılaştırın.
- **Uçuş öncesi kartı**, günün meydan okuması, günün rotası.
- **Gölge uçuş**: gerçek bir yolcu uçağını takip edin, iki izi karşılaştırın.
- **VFR** brifingi, seçme meydanlar ve pattern çalışması.


## Simülatörün içinde

İsteğe bağlı araç çubuğu paneli (MSFS 2020 / 2024) ve EFB tablet uygulaması (MSFS 2024); yaklaşma kapılı canlı uçuş, pist şemalı iniş karnesi, plan ve kariyer. Paketleri PilotPing kurar ve kaldırır.

## Telefon bildirimleri

Kokpitten uzaktayken **Telegram** ya da **Discord** bildirimi: IVAO/VATSIM iletişim talepleri ve özel mesajlar, otopilot kesilmesi, irtifa sapması, waypoint ve alçalma noktası hatırlatmaları, iniş raporu. Taşınabilir Mini HUD ve yayıncı gizlilik modu da var.

**10 dil:** English, Türkçe, Deutsch, Español, Français, Português (Brasil), Italiano, Polski, Русский, 简体中文.

## Kurulum

1. Eski PilotPing açıksa sistem tepsisinden kapatın.
2. `PilotPing-v2.0.2-Setup.exe` dosyasını çalıştırın ya da taşınabilir ZIP'i ayrı bir klasöre açın. .NET 8, x64 `SimConnect.dll` ve vPilot eklentisi pakettedir.
3. İsterseniz dosyayı sürüm sayfasındaki SHA-256 listesiyle doğrulayın.
4. Simülatörü ve PilotPing'i açın. İlk kurulum penceresi dil, otomatik başlatma, SimBrief ve bildirimleri sorar.

Yükseltmede ayarlar ve uçuş defteri korunur. Kurulum dosyası kod imzalı olmadığı için Windows SmartScreen uyarı gösterebilir.

## Gizlilik

Uygulama çevrimdışı çalışır ve uçuş defterini bilgisayarınızda tutar. Hesap bağlayıp paylaşmadıkça siteye hiçbir şey gitmez. Anonim kullanım sayacı siz açmadıkça kapalıdır. Ayrıntı: [gizlilik](https://pilotping.app/privacy.html) · [kullanım koşulları](https://pilotping.app/terms.html).

## Bilmeniz gerekenler

- 2.0.2 otomatik testlerden geçiyor; son yapıyla MSFS'te **baştan sona bir canlı test uçuşu yapılmadı**. Tuhaf bir şey görürseniz [bildirin](https://github.com/erencevikk/PilotPing/issues/new).
- X-Plane desteği deneyseldir.
- Alçalma öncesi otomatik durdurma deneyseldir ve kapalı gelir.
- PilotPing yalnız uçuş simülasyonu içindir, gerçek havacılıkta kullanılmaz.

---

<div align="center">

Made by **Eren Çevik** · Free, no ads, no subscription
If you enjoy it: [subscribe on YouTube](https://www.youtube.com/@eren_cevik)

</div>
