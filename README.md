<div align="center">

# ✈️ PilotPing

### Your flight companion, even when you're away from the cockpit.

**Flight monitoring · IVAO & VATSIM alerts · Landing analysis · Flight history**

[![Latest release](https://img.shields.io/github/v/release/erencevikk/PilotPing?style=flat-square&label=Latest%20release)](https://github.com/erencevikk/PilotPing/releases/latest)
![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square)
![MSFS](https://img.shields.io/badge/MSFS-2020%20%7C%202024-1465A3?style=flat-square)
![X-Plane](https://img.shields.io/badge/X--Plane%2012-Experimental-orange?style=flat-square)

**[⬇ Download Windows Installer](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-Setup.exe)** · **[📦 Download Portable ZIP](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-Portable.zip)**

[Latest Release](https://github.com/erencevikk/PilotPing/releases/latest) · [Report a Bug](https://github.com/erencevikk/PilotPing/issues/new) · [Türkçe ↓](#türkçe)

</div>

---

## 🌍 English

### Meet PilotPing

[Watch the PilotPing demo on YouTube (in Turkish, with Turkish captions)](https://youtu.be/O55r6WOE1uM)

PilotPing is a **Windows flight simulation companion** for Microsoft Flight Simulator 2020 & 2024. Stay informed of supported IVAO/VATSIM messages, configure Away and Present notifications, and review locally recorded flights and landings.

It is a companion, **not a replacement for your ATC client or pilot responsibilities**. Features depend on available simulator telemetry, compatible network clients and your setup.

### ✨ Features

| Feature | Description |
| :-- | :-- |
| 📩 **IVAO & VATSIM alerts** | Optional Telegram or Discord notifications for supported IVAO Altitude and VATSIM vPilot messages. |
| 💬 **Discord** | Link Discord in Settings to get alerts in your own private thread on the [PilotPing Discord server](https://discord.gg/j4GzN9q7Ty). No bot token needed. |
| 🧑‍✈️ **Away / Present** | Automatic and manual modes with configurable alerts. |
| 🛫 **Flight monitoring** | Selected flight event monitoring and manual top-of-descent reminders. Experimental, off-by-default automatic MSFS pause before the manual TOD. |
| 🗺️ **SimBrief** | Optional planned-route import. |
| 🛬 **Landing analysis** | Recorded landing metrics and 2D replay when enough data exists. |
| 📒 **Flight history** | Local flight log with CSV/JSON export. |
| 🌐 **Bilingual** | English and Turkish interface. |

### ⬇ Download v1.1.1

**What’s new in v1.1.1.** Easier Telegram setup: Settings → Telegram → Start Telegram setup walks you through BotFather with copy buttons, picks up the bot token as soon as you copy it and pairs your account; a video guide is one click away. Logbook times are now in Zulu (UTC), and the landing also shows the arrival airport's local time. v1.1.0 brought alerts on Discord: Settings → Discord → Link Discord gives you a private thread on the [PilotPing Discord server](https://discord.gg/j4GzN9q7Ty). ⚠️ **Automatic pause is still experimental** and not verified in a live MSFS session. It is off by default. Stay near the computer, watch your descent, do not use it online, and resume inside MSFS if the sim stays paused.

| Package | Download |
| :-- | :-- |
| Windows Installer (.exe) | **[Install PilotPing](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-Setup.exe)** |
| Portable (.zip) | [Portable ZIP](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-Portable.zip) |
| Checksums | [SHA-256](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-SHA256SUMS.txt) |
| Source archive | [Source ZIP](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-Source.zip) |

Use the **[latest releases page](https://github.com/erencevikk/PilotPing/releases/latest)** for updates.

### 🚀 Quick Start

1. Run the installer, or extract Portable ZIP and launch `PilotPing.exe`.
2. Launch MSFS 2020/2024 and check the simulator connection in PilotPing.
3. Configure notification preferences and optional integrations in Settings.
4. For Telegram alerts, click Settings → Telegram → Start Telegram setup and follow the three steps. For Discord alerts, use Settings → Discord → Link Discord.
5. If using IVAO or VATSIM, test client message detection before relying on notifications.
6. Review flight history and landing data after your flight.

Both Windows packages include the x64 SimConnect client.

### 🧩 Compatibility

| Simulator / Integration | Support | Notes |
| :-- | :-- | :-- |
| MSFS 2020 | ✅ Supported | SimConnect on Windows |
| MSFS 2024 | ✅ Supported | SimConnect on Windows |
| IVAO Altitude | ✅ Supported integration | Supported messages and client setup required |
| VATSIM vPilot | ✅ Supported integration | Supported messages and client setup required |
| VATSIM xPilot / swift | Client detection only | Telegram message forwarding is unavailable for these clients |
| Telegram | ✅ Optional | Requires user configuration |
| Discord | ✅ Optional (new) | Link in Settings; private thread on the PilotPing server |
| SimBrief | ✅ Optional | Planned-route import |
| X-Plane 12.1.1+ | 🧪 Experimental | Basic telemetry, feature coverage more limited than MSFS |

**X-Plane:** Uses the X-Plane Web API for basic parameters such as altitude, speed, position and fuel. Aircraft-specific autopilot status detection is available for ToLiss and Zibo. Select **Settings → Simulator → X-PLANE**, then check **Diagnostics**.

### 🔔 Updates, Privacy & Support

- **Updates:** Follow [GitHub Releases](https://github.com/erencevikk/PilotPing/releases/latest). Do not assume unattended auto-update.
- **Privacy:** Flight history is stored locally. If Telegram or Discord alerts are enabled, configured alert content is transmitted through Telegram or through the PilotPing relay to Discord (the relay does not store message contents).
- **Community:** [Join the PilotPing Discord](https://discord.gg/j4GzN9q7Ty) for help, landings and announcements.
- **Support:** [Open an issue](https://github.com/erencevikk/PilotPing/issues/new) with app version, simulator version and steps to reproduce. Remove tokens, chat IDs and other secrets from logs.
- **Verification:** Compare downloaded package checksums against the official SHA-256 file.

---

## 🇹🇷 Türkçe

### PilotPing nedir?

[PilotPing tanıtımını ve Telegram bildirim demosunu YouTube’da izle](https://youtu.be/O55r6WOE1uM)

PilotPing, **Microsoft Flight Simulator 2020 ve 2024** için geliştirilmiş bir Windows uçuş yardımcı uygulamasıdır. Desteklenen IVAO/VATSIM mesajlarını takip etme, Away/Present bildirimleri, uçuş geçmişi ve iniş analizi özelliklerini tek yerde toplar.

PilotPing, ATC istemcisinin ya da pilotun uçuşu takip etme sorumluluğunun yerine geçmez. Özelliklerin kapsamı simülatör verilerine, desteklenen istemcilere ve yapılandırmaya bağlıdır.

### ✨ Özellikler

| Özellik | Açıklama |
| :-- | :-- |
| 💬 **Discord** | Ayarlar'dan Discord'u bağla; uyarılar [PilotPing Discord sunucusunda](https://discord.gg/j4GzN9q7Ty) sana özel başlığa gelsin. Bot token gerekmez. |
| 📩 **IVAO ve VATSIM uyarıları** | Desteklenen IVAO Altitude ve VATSIM vPilot mesajları için isteğe bağlı Telegram veya Discord bildirimi. xPilot ve swift algılanabilir, ancak bu istemcilerden Telegram’a mesaj aktarımı desteklenmiyor. |
| 🧑‍✈️ **Away / Present** | Otomatik ve manuel pilot varlığı yönetimi. |
| 🛫 **Uçuş takibi** | Seçili uçuş olayları ve manuel TOD hatırlatmaları. Deneysel, varsayılan kapalı otomatik MSFS durdurma. |
| 🗺️ **SimBrief** | İsteğe bağlı planlanan rota aktarımı. |
| 🛬 **İniş analizi** | Kaydedilen iniş ölçümleri ve veri mevcutsa 2D tekrar. |
| 📒 **Uçuş geçmişi** | Yerel kayıtlar ve CSV/JSON dışa aktarma. |
| 🌐 **Dil desteği** | Türkçe / İngilizce arayüz. |

### ⬇ İndir v1.1.1

**v1.1.1’de yenilikler.** Daha kolay Telegram kurulumu: Ayarlar → Telegram → Telegram kurulumunu başlat; sihirbaz kopyala düğmeleriyle BotFather'da botunu oluşturmanı sağlar, kopyaladığın token'ı kendisi yakalar ve hesabını eşleştirir. Videolu anlatım bir tık uzakta. Seyir defterindeki saatler artık Zulu (UTC); inişin yanında inilen meydanın yerel saati de yazar. v1.1.0 ile gelen Discord uyarıları: Ayarlar → Discord → Discord'u bağla, [PilotPing Discord sunucusunda](https://discord.gg/j4GzN9q7Ty) sana özel başlık. Türkiye'de Discord için VPN gerekebilir. ⚠️ **Otomatik durdurma hâlâ deneyseldir**, gerçek MSFS oturumunda doğrulanmadı. Varsayılan olarak kapalıdır. Bilgisayarın yakınında ol, alçalışı takip et, online uçuşta kullanma; sim duraklatılmış kalırsa MSFS içinden devam ettir.

**[Windows Kurulum Dosyası (.exe)](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-Setup.exe)** · **[Portable ZIP](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-Portable.zip)** · **[En Güncel Sürüm](https://github.com/erencevikk/PilotPing/releases/latest)**

### 🚀 Kurulum

1. `PilotPing-v1.1.1-Setup.exe` kurulum dosyasını çalıştır veya Portable ZIP’i bir klasöre çıkarıp içindeki `PilotPing.exe` dosyasını aç.
2. MSFS 2020/2024'ü başlat ve simülatör bağlantısını denetle.
3. Ayarlar'dan dili, bildirimleri ve isteğe bağlı entegrasyonları yapılandır.
4. Telegram bildirimleri için Ayarlar → Telegram → Telegram kurulumunu başlat'a bas ve üç adımı izle. Discord için Ayarlar → Discord → Discord'u bağla.
5. IVAO/VATSIM mesaj algılamasını gerçek uçuş öncesinde test et.
6. Uçuş bittiğinde uçuş geçmişini ve iniş analizini incele.

**Deneysel X-Plane 12.1.1+ desteği:** X-Plane Web API üzerinden temel telemetriyi okur. ToLiss ve Zibo için uçağa özel otopilot durumu algılama desteği vardır. **Ayarlar → Simülatör → X-PLANE** bölümünü seç ve **Tanılama** ekranından doğrula. Telemetri kapsamı MSFS'ten daha sınırlıdır.

### 🛠 Güncellemeler ve Destek

- [Yeni sürümler ve değişiklikler](https://github.com/erencevikk/PilotPing/releases/latest)
- [PilotPing Discord sunucusu](https://discord.gg/j4GzN9q7Ty)
- [Hata bildir / özellik öner](https://github.com/erencevikk/PilotPing/issues/new)
- [İndirme dosyalarının SHA-256 doğrulaması](https://github.com/erencevikk/PilotPing/releases/download/v1.1.1/PilotPing-v1.1.1-SHA256SUMS.txt)

Uçuş kayıtları yerel saklanır. Telegram veya Discord etkinse seçtiğin bildirim içerikleri Telegram üzerinden ya da PilotPing aktarma sunucusu aracılığıyla Discord'a iletilir (aktarma sunucusu mesaj içeriklerini saklamaz). Hata raporlarında bot tokenı, Chat ID veya özel bilgi paylaşma.

---

<div align="center">

**Developed by Eren Çevik** · Built for the flight simulation community

[Download](https://github.com/erencevikk/PilotPing/releases/latest) · [Feedback](https://github.com/erencevikk/PilotPing/issues/new) · [Back to top ↑](#️-pilotping)

</div>
