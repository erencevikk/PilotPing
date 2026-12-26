<div align="center">

# ✈️ PilotPing 2.0

### Her uçuş bir iz bırakır.

**MSFS 2020 / 2024 için ücretsiz uçuş yardımcısı (X-Plane deneysel). Artık kendi web sitesi ve pilot topluluğuyla.**

[![Son sürüm](https://img.shields.io/github/v/release/erencevikk/PilotPing?style=flat-square&label=Son%20s%C3%BCr%C3%BCm)](https://github.com/erencevikk/PilotPing/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square)
![MSFS](https://img.shields.io/badge/MSFS-2020%20%7C%202024-1465A3?style=flat-square)
![X-Plane](https://img.shields.io/badge/X--Plane-Deneysel-orange?style=flat-square)
![Dil](https://img.shields.io/badge/Dil-10-10B981?style=flat-square)
![Ücretsiz](https://img.shields.io/badge/%C3%9Ccretsiz-Reklams%C4%B1z-2ea44f?style=flat-square)

### 🌐 [pilotping.app](https://pilotping.app)

**[⬇ Windows Kurulum (v2.0.2)](https://github.com/erencevikk/PilotPing/releases/download/v2.0.2/PilotPing-v2.0.2-Setup.exe)** · **[📦 Taşınabilir ZIP](https://github.com/erencevikk/PilotPing/releases/download/v2.0.2/PilotPing-v2.0.2-Portable.zip)** · [Sürüm notları](https://github.com/erencevikk/PilotPing/releases/latest)

[🇬🇧 English](README.md) · [Discord](https://discord.gg/j4GzN9q7Ty) · [flightsim.to](https://flightsim.to/addon/119569/pilotping-ivao-vatsim-alerts-and-landing-analysis) · [YouTube](https://www.youtube.com/@eren_cevik) · [Hata bildir](https://github.com/erencevikk/PilotPing/issues/new)

![PilotPing uçuş raporu ve pist temas haritası](docs/screenshots/v2/flight-report.png)

</div>

---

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

![3B yaklaşma tekrarı](docs/screenshots/v2/replay-3d.png)
![Yaklaşma ve operasyon kartı](docs/screenshots/v2/approach-ops.png)

## Kariyer ve pasaport

- Çok kademeli **12 kaptan rütbesi** ve **100'den fazla madalya**, ayrıca VFR madalyaları.
- **Pilot Odası**: kimliğiniz, vitrininiz, hikâyeniz ve hedefleriniz.
- **Kişisel rekorlar ve seriler**, aylık/yıllık özet, uçak başına karne.
- **Pasaport**: çevrimdışı dünya haritası, bayraklar, kıta damgaları ve sıradaki uçuş önerisi.

![Pilot Odası](docs/screenshots/v2/pilot-room.png)
![Kariyer özeti](docs/screenshots/v2/career.png)
![Madalyalar](docs/screenshots/v2/medals.png)
![Pasaport dünya haritası](docs/screenshots/v2/passport-map.png)
![Yıllık özet](docs/screenshots/v2/wrapped.png)

## Uçuş planlama

- API anahtarı gerektirmeyen canlı **METAR / TAF** ve **VATSIM ATC** kapsamı.
- Yüklü **scenery ve uçakları** tanır, yalnız sahip olduklarınızı önerebilir.
- **Uygulama içinde SimBrief**; uçuştan sonra planla karşılaştırın.
- **Uçuş öncesi kartı**, günün meydan okuması, günün rotası.
- **Gölge uçuş**: gerçek bir yolcu uçağını takip edin, iki izi karşılaştırın.
- **VFR** brifingi, seçme meydanlar ve pattern çalışması.

![Sıradaki uçuş ve SimBrief](docs/screenshots/v2/next-flight.png)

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

**Eren Çevik** tarafından geliştirildi · Ücretsiz, reklamsız, aboneliksiz
Beğendiyseniz: [YouTube'da abone olun](https://www.youtube.com/@eren_cevik)

</div>
