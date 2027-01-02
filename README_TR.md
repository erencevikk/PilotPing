<div align="center">

# PilotPing

**Teker koyduğun noktayı ve puanını neyin etkilediğini gör.**
PilotPing uçuşunu bilgisayarına kaydeder, yaklaşmanı 3B izletir.

**[⬇ Windows için indir (v2.0.7)](https://github.com/erencevikk/PilotPing/releases/download/v2.0.7/PilotPing-v2.0.7-Setup.exe)** · **[Taşınabilir ZIP](https://github.com/erencevikk/PilotPing/releases/download/v2.0.7/PilotPing-v2.0.7-Portable.zip)** · [SHA-256 doğrulama](#indirdiğin-dosyayı-doğrula) · [Sürüm notları](https://github.com/erencevikk/PilotPing/releases/latest) · [English](README.md)

[![Son sürüm](https://img.shields.io/github/v/release/erencevikk/PilotPing?style=flat-square&label=Son%20s%C3%BCr%C3%BCm)](https://github.com/erencevikk/PilotPing/releases/latest)

Windows 10/11 x64 · MSFS 2020/2024 · X-Plane 11/12 deneysel · Yerel kayıt için hesap gerekmez

![Puanı ve pistte işaretli temas noktasını gösteren PilotPing iniş karnesi](docs/screenshots/v2/landing-proof.png)

![3B yaklaşma tekrarı](docs/screenshots/v2/replay-3d.png)

</div>

## Hızlı başlangıç

1. **Setup.exe** dosyasını çalıştır ya da **taşınabilir ZIP**'i ayrı bir klasöre çıkarıp `PilotPing.exe`'yi aç. Masaüstü uygulamasını Community klasörüne koyma.
2. PilotPing'i aç, simülatörde uçuş başlat ve bağlantı durumunu kontrol et.
3. Uçuş tamamlandığında defterden raporu aç.

[Site](https://pilotping.app/) · [İndirme sayfası](https://pilotping.app/download.html) · [Discord](https://discord.gg/j4GzN9q7Ty) · [Flightsim.to](https://flightsim.to/addon/119569/pilotping-ivao-vatsim-alerts-and-landing-analysis) · [YouTube](https://www.youtube.com/@eren_cevik) · [Hata bildir](#sorun-bildir)

## İçindekiler

- [İniş analizi](#iniş-analizi)
- [ATC ve uçuş bildirimleri](#atc-ve-uçuş-bildirimleri)
- [Defter, kariyer ve pasaport](#defter-kariyer-ve-pasaport)
- [MSFS eklentilerini yönet](#msfs-eklentilerini-yönet)
- [Simülatörün içinde](#simülatörün-içinde)
- [Uçuş planlama](#uçuş-planlama)
- [Web sitesi](#web-sitesi)
- [Kurulum ve güncelleme](#kurulum-ve-güncelleme)
- [İndirdiğin dosyayı doğrula](#indirdiğin-dosyayı-doğrula)
- [Gizlilik](#gizlilik)
- [Bilmen gerekenler](#bilmen-gerekenler)
- [Sorun bildir](#sorun-bildir)

## İniş analizi

Her iniş yedi ölçütle, 100 üzerinden puanlanır:

| Ölçüt | Puan |
|---|---|
| Temas anındaki tepe G | 25 |
| Dikey hız | 20 |
| Teker koyma bölgesi | 15 |
| Merkez hattı | 10 |
| Burun hizası | 10 |
| Yatış (bank) | 10 |
| Yunuslama (pitch) | 10 |

Yan rüzgârlı inişler rüzgâr bonusu kazanabilir. Sekme, merkezden sapma ve çok sert temas puan düşürür.

- **İniş karnesi** ve iniş koçu puanın nereden gittiğini açıklar.
- **Pist temas haritası** eşikten uzaklığını, merkez hattından sapmanı ve ideal teker koyma bölgesini gösterir.
- **3B yaklaşma tekrarı** takip, kule ve pist başı kameralarıyla açılır. 2B görünüm de var.
- **Yaklaşma ve operasyon kartı** 1000 ve 500 ft stabilize kapılarını, flare'i, rollout'u, kalan pisti ve prosedür uyarılarını gösterir.

Önce sayıları denemek istersen [iniş puanı hesaplayıcısını](https://pilotping.app/landing-analysis.html) kullan.

<details>
<summary>Diğer iniş ekranları</summary>

![Uçuş raporunun tamamı](docs/screenshots/v2/flight-report.png)
![Yaklaşma ve operasyon kartı](docs/screenshots/v2/approach-ops.png)

</details>

## ATC ve uçuş bildirimleri

PilotPing şu durumlarda **Telegram** veya **Discord** üzerinden haber verebilir:

- VATSIM veya IVAO kontrolörü seninle iletişim kurmak istediğinde ya da özel mesaj geldiğinde
- otopilot devreden çıktığında veya irtifandan saptığında
- waypoint ya da alçalma noktası yaklaştığında
- iniş raporun hazır olduğunda

VATSIM için vPilot, IVAO için Altitude gerekir. Kurulumu [bildirim rehberinde](https://pilotping.app/atc-alerts.html) bulursun. Bildirim yalnızca hatırlatmadır, frekansı takip etmek yine senin sorumluluğundadır.

Taşınabilir Mini HUD ve yayıncı gizlilik modu da var.

## Defter, kariyer ve pasaport

- **Otomatik uçuş defteri** rotayı, süreyi, uçağı ve meydanları yazar. Uçuşun kaydedilip kaydedilmediğini durum satırında görürsün.
- **Uçuş iptali** 10 saniye içinde geri alınabilir. Yarım kalan uçuşları arşivleyip sonra geri getirebilirsin.
- **12 kaptan rütbesi** ve **100'den fazla madalya**, ayrıca VFR madalyaları.
- **Pilot Odası**, kişisel rekorlar, seriler, aylık ve yıllık özet, uçak başına karne.
- **Pasaport**: çevrimdışı dünya haritası, bayraklar, kıta damgaları ve sıradaki uçuş önerisi.
- **Yedekleme, geri yükleme ve PDF uçuş defteri.**

<details>
<summary>Kariyer ve pasaport ekranları</summary>

![Pilot Odası](docs/screenshots/v2/pilot-room.png)
![Kariyer özeti](docs/screenshots/v2/career.png)
![Madalyalar](docs/screenshots/v2/medals.png)
![Pasaport dünya haritası](docs/screenshots/v2/passport-map.png)
![Yıllık özet](docs/screenshots/v2/wrapped.png)

</details>

## MSFS eklentilerini yönet

Değişiklikleri uygulamadan önce gözden geçir. PilotPing yönettiği bağlantıları açıp kapatabilir ve son değişikliği geri alabilir. Fiziksel klasörler ve başka araçların oluşturduğu bağlantılar korunur.

## Simülatörün içinde

İsteğe bağlı araç çubuğu paneli (MSFS 2020/2024) ve EFB tablet uygulaması (MSFS 2024); yaklaşma kapılarıyla canlı uçuşu, pist şemalı iniş karnesini, planını ve kariyerini gösterir. Bu paketleri masaüstü uygulamasından ayrı olarak PilotPing kurar ve kaldırır. [EFB kurulum rehberi](https://pilotping.app/msfs-efb.html).

PilotPing'i MSFS açtıysa oyunla birlikte kapanır. Bu davranışı kapatabilirsin.

## Uçuş planlama

- API anahtarı gerektirmeyen canlı **METAR / TAF** ve **VATSIM ATC** kapsamı.
- **Uygulama içinde SimBrief** ve uçuştan sonra planla karşılaştırma.
- Yüklü **sahneleri ve uçakları** tanır, yalnız sahip olduklarını önerebilir.
- **Uçuş öncesi kartı**, günün meydan okuması ve günün rotası.
- **Gölge uçuş**: gerçek bir yolcu uçağını takip et, iki izi karşılaştır.
- **VFR** brifingi, seçme meydanlar ve meydan turu çalışması.

<details>
<summary>Planlama ekranı</summary>

![Sıradaki uçuş ve SimBrief](docs/screenshots/v2/next-flight.png)

</details>

## Web sitesi

[pilotping.app](https://pilotping.app/) isteğe bağlıdır. Ücretsiz hesapla profilini, uçuşlarını ve madalyalarını paylaşabilir, canlı haritada görünebilir, grup uçuşlarına, etkinliklere ve kulüplere katılabilirsin.

Kayıt için e-posta gerekir. Neyin paylaşılacağını sen seçersin. Uçuşunu geri çekebilir veya hesabını silebilirsin.

<details>
<summary>Site ekranları</summary>

![PilotPing ana sayfa](docs/screenshots/v2/web-home-tr.png)
![PilotPing canlı uçuş radarı](docs/screenshots/v2/web-live-tr.png)

</details>

## Kurulum ve güncelleme

| Ne yapmak istiyorsun? | Seçimin |
|---|---|
| İlk kez kuruyorum | **Setup.exe** (önerilen). Çalıştır ve adımları izle. |
| Kurulum istemiyorum | **Taşınabilir ZIP**. Tüm dosyaları ayrı bir klasöre çıkar, `PilotPing.exe`'yi oradan çalıştır. |
| Güncelliyorum | PilotPing'i sistem tepsisinden kapat, kullandığın paket türünün güncel sürümünü al. |
| Kokpitte kullanacağım | Önce masaüstü uygulamasını kur, sonra isteğe bağlı [MSFS 2024 EFB](https://pilotping.app/msfs-efb.html) paketini ekle. |

.NET 8, x64 `SimConnect.dll` ve vPilot eklentisi pakettedir. İlk kurulum penceresi dil, otomatik başlatma, SimBrief ve bildirimleri sorar. Güncellemede ayarların ve uçuş defterin korunur.

Kurulum dosyası kod imzalı olmadığı için Windows SmartScreen uyarı gösterebilir.

## İndirdiğin dosyayı doğrula

PowerShell'de kendi dosyana ait satırı çalıştır:

```powershell
Get-FileHash .\PilotPing-v2.0.7-Setup.exe -Algorithm SHA256
Get-FileHash .\PilotPing-v2.0.7-Portable.zip -Algorithm SHA256
```

Sonucu [sürüm sayfasındaki](https://github.com/erencevikk/PilotPing/releases/tag/v2.0.7) SHA-256 listesinde aynı dosya adının satırıyla karşılaştır. Bu işlem dosyanın bozulmadığını gösterir, kod imzası yerine geçmez.

Değerler GitHub dosyaları içindir. Flightsim.to arşivinin adı farklıdır ve bu listeyle eşleştirilmemiştir.

## Gizlilik

Uçuş defterin varsayılan olarak bu bilgisayarda kalır. Uçuş özetlerini ve kariyer verini paylaşıp paylaşmayacağını sen seçersin. İsteğe bağlı çevrim içi özellikler kendi hizmetlerini kullanır.

- **Site hesabı:** uçuş özeti, kariyer ve canlı konum ayrı ayrı seçilir.
- **Yüklü eklenti meydan kodları:** yalnız izin verirsen hesabına gönderilir.
- **Anonim kullanım sayacı:** sen açmadıkça kapalıdır.
- **Telegram ve Discord bildirimleri:** kurduğun hizmet üzerinden gider.

Ayrıntı: [gizlilik](https://pilotping.app/privacy.html) · [kullanım koşulları](https://pilotping.app/terms.html).

## Bilmen gerekenler

- 2.0.7 otomatik testlerden geçiyor. Son yapıyla MSFS'te **baştan sona bir test uçuşu yapılmadı**.
- X-Plane 11/12 desteği deneyseldir.
- Alçalma öncesi otomatik durdurma deneyseldir ve kapalı gelir.
- PilotPing yalnız uçuş simülasyonu içindir, gerçek havacılıkta kullanılmaz.
- 10 dilde kullanılabilir: English, Türkçe, Deutsch, Español, Français, Português (Brasil), Italiano, Polski, Русский, 简体中文.

## Sorun bildir

[Yeni kayıt aç](https://github.com/erencevikk/PilotPing/issues/new) ve şunları yaz:

- PilotPing sürümü ve paket türü (Setup veya ZIP)
- simülatörün
- beklediğin ve gördüğün sonuç

Token, hesap kodu veya ayıklanmamış günlük paylaşma.

---

<div align="center">

**Eren Çevik** tarafından geliştirildi · Ücretsiz, reklamsız, aboneliksiz

</div>
