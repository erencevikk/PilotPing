# PilotPing (Türkçe Özet)

Güncel sürüm **v1.2.4**. İlk açılışta dil seçimi (10 dil), MSFS ile otomatik başlatma, SimBrief ve Telegram/Discord hızlı bağlantıları sunulur.

**Your Cockpit. Connected.** Uçuş izleme, 3D yaklaşma tekrarı, pist temas haritası ve mobil uyarı yardımcısı.

- **4 Ana Sekme + 10 Dil:** `Uçuş Paneli`, `Rota & TOD`, `Uçuşlar`, `Ayarlar` (Hızlı Kurulum + daraltılabilir Gelişmiş Ayarlar). `Olay Geçmişi` ve `Tanılama` `Diğer ▾` menüsünden erişilir.
- **3D Yaklaşma Tekrarı (A320/B737) & Pist Temas Haritası:** Gerçek Pitch/Bank/Heading açılarıyla 3B tekrar, Takip/Kule/Pist Başı kameraları, sıçrama (bounce) sayacı, eşik mesafesi ve merkez hattı sapması.
- **Uçuşlar, 3B Madalyalar & Kaptan Rütbeleri:** Zulu + varış yerel saati, 7 bileşenli iniş analizi, 2B tekrar, PNG iniş karnesi kartı, 3B madalyalar, temiz seri ve 3B kaptan rütbeleri.
- **Telegram & Discord:** 3 adımlı [Telegram kurulum sihirbazı](TELEGRAM_KURULUM.md) ve bot token gerektirmeyen Discord Relay (`Kapalı`, `Yedek`, `Her zaman`).
- **Sessiz `Present` Varsayılanları & Yayıncı Modu:** Yeni kurulumlarda kokpit sesleri ve 3B köşe bildirimleri kapalı/isteğe bağlı gelir; `Present` modundayken rutin popuplar bastırılır.
- **Mini HUD & Canlı Rota Haritası:** Konum hafızalı ve opaklık ayarlı Mini HUD, uygulama içi canlı Rota & ATC Radarı önizlemesi.
- **Güncelleme Bandı:** Yeni sürüm çıktığında pencere üstünde kalıcı güncelleme bandı ve sistem tepsisi bildirimi görünür.

## Başlangıç

1. `PilotPing-v1.2.4-Setup.exe` ile kurun veya taşınabilir ZIP’i ayrı bir klasöre açın (`SimConnect.dll` ve `PilotPing.Vpilot.dll` dahildir).
2. İlk kurulum penceresinden veya **Ayarlar**’dan Telegram/Discord bağlantısını yapın.
3. **Rota & TOD** sayfasında SimBrief ID girin; uygulama planı otomatik çeker, canlı rota haritasını gösterir ve son waypoint’e **100, 75, 50, 25 NM** kala uyarır.
4. İnişten sonra **Uçuşlar** sekmesinde **✨ Örnek Rapor** ile veya kendi uçuşlarınızla 3D tekrarınızı, pist temas haritanızı ve 3B madalyalarınızı inceleyin.

Kaynak kod MIT lisanslıdır. Derleme/test: `pwsh -File tools/build.ps1`. Ayrıntılar: [uyumluluk](COMPATIBILITY_MATRIX.md), [bilinen sınırlamalar](KNOWN_LIMITATIONS.md), [kurulum](INSTALLATION.md).
