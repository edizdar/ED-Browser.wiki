# 📖 ED Browser v5.2.11 — Kullanım Kılavuzu & Rehber

> **Reklam yok, izleme yok, telemetri yok, gereksiz RAM tüketimi yok.**  
> **WinForms (.NET 10) + Chromium (Edge WebView2)** motoruyla tam web uyumlu; **Yeniden Başlatmasız Anlık VPN + Kill Switch**, **Bölünmüş Ekran**, **Dikey Sekmeler & Sekme Grupları**, **Oturum Kurtarma**, **Chrome/Edge Eklenti Mağazası** ve **Ultra Düşük RAM Yönetimi** sunan açık kaynak Windows tarayıcısı.

---

## İçindekiler

- [ED Browser Nedir?](#ed-browser-nedir)
- [Kurulum, Portable ve Veri Kayıt Konumları](#kurulum-portable-ve-veri-kayıt-konumları)
- [İlk Başlangıç ve Sürümler](#i̇lk-başlangıç-ve-sürümler)
- [Sekmeler, Dikey Sekmeler ve Oturum Kurtarma](#sekmeler-dikey-sekmeler-ve-oturum-kurtarma)
- [Bölünmüş Ekran (Split View)](#bölünmüş-ekran-split-view)
- [Adres Çubuğu (Omnibox) ve Yakınlaştırma](#adres-çubuğu-omnibox-ve-yakınlaştırma)
- [Yer İmleri](#yer-i̇mleri)
- [Tek Tıkla Anlık VPN, Bölge Filtresi ve Kill Switch](#tek-tıkla-anlık-vpn-bölge-filtresi-ve-kill-switch)
- [Gizlilik Kalkanı ve Reklam Engelleyici](#gizlilik-kalkanı-ve-reklam-engelleyici)
- [Chromium Eklenti Mağazası](#chromium-eklenti-mağazası)
- [RAM Yönetimi ve Görev Yöneticisi](#ram-yönetimi-ve-görev-yöneticisi)
- [Okuyucu Modu, Medya Merkezi ve PiP](#okuyucu-modu-medya-merkezi-ve-pip)
- [Çoklu Kullanıcı Profilleri](#çoklu-kullanıcı-profilleri)
- [Şifre Yöneticisi](#şifre-yöneticisi)
- [Geliştirici Araçları (CDP DevTools)](#geliştirici-araçları-cdp-devtools)
- [Geçmiş, İndirmeler, Ekran Görüntüsü ve Görünüm](#geçmiş-i̇ndirmeler-ekran-görüntüsü-ve-görünüm)
- [Klavye Kısayolları](#klavye-kısayolları)

---

## ED Browser Nedir?

ED Browser, v4/v5 nesliyle birlikte ağır Electron.js yapısından çıkıp **saf yerel WinForms (.NET 10, GDI+)** arayüze ve sistemdeki **Chromium (Microsoft Edge WebView2)** motoruna geçirilmiş ultra hafif bir Windows tarayıcısıdır.

| Özellik | Değer |
| :--- | :--- |
| **Motor & Arayüz** | WinForms (.NET 10) + Chromium (Edge WebView2 Runtime) |
| **Kurulum Dosyası (Setup)** | `ED.Browser.Setup.5.2.11.exe` (**~4,08 MB**) |
| **Taşınabilir Dosya (Portable)** | `ED.Browser.5.2.11.Portable.exe` (**~3,09 MB**) |
| **Gereksinimler** | Windows 10/11 (x64), Edge WebView2 Runtime, .NET 10 Desktop Runtime (x64) |
| **Telemetri** | **Sıfır** — geliştiriciye veya üçüncü taraflara kullanım verisi gönderilmez ([PRIVACY.md](https://github.com/edizdar/ED-Browser/blob/main/PRIVACY.md)) |

---

## Kurulum, Portable ve Veri Kayıt Konumları

### Ayarlar ve yer imleri her açılışta sıfırlanır mı?

**Hayır, sıfırlanmaz.** Hem **Setup (Kurulum)** hem de **Portable (Taşınabilir)** sürüm yaptığınız tüm ayarları, yer imlerini, şifreleri, eklentileri, açık sekmeleri ve site oturumlarını (çerezleri) diske kalıcı olarak kaydeder. Tarayıcıyı kapatıp tekrar açtığınızda tüm verileriniz kaldığı yerden yüklenir.

### 1. Setup (Kurulum) Sürümü Nereye Kaydeder?

- `ED.Browser.Setup.5.2.11.exe` varsayılan olarak programı **`%LOCALAPPDATA%\EDBrowser`** klasörüne kurar ve yanına `installed.flag` adlı işaret dosyasını yazar.
- Tarayıcı bu işareti gördüğünde tüm kişisel profil verilerinizi şu klasörde saklar:
  ```text
  %LOCALAPPDATA%\EDBrowser4
  (C:\Users\<KullanıcıAdınız>\AppData\Local\EDBrowser4)
  ```
- **Güncelleme yaparken veriler silinir mi?** Hayır. Yeni sürüm Setup çalıştırıldığında yalnızca `ED Browser.exe`, `installed.flag` ve `Uninstall.exe` güncellenir; `%LOCALAPPDATA%\EDBrowser4` klasörüne dokunulmaz.
- **Kaldırırken veriler silinir mi?** `Uninstall.exe` ekranındaki **"Kişisel profil verilerini (%LOCALAPPDATA%\EDBrowser4) de sil"** kutucuğu varsayılan olarak **işaretsizdir**; özellikle işaretlemediğiniz sürece yer imleriniz ve ayarlarınız korunur.

### 2. Portable (Taşınabilir) Sürüm Nereye Kaydeder?

- Portable sürümde `installed.flag` bulunmaz. Açılışta kendi `.exe` dosyasının bulunduğu klasörde yazma izni olup olmadığı kontrol edilir:
  - **Normal yazılabilir klasörlerde (USB bellek, Masaüstü, `D:\...` vb.):** Tüm veriler `.exe` dosyasının hemen yanındaki **`EDBrowserData\`** klasörüne kaydedilir:
    ```text
    <Portable_EXE_Klasörü>\EDBrowserData\
    ```
  - **Salt okunur veya yazma korumalı klasörlerde** (ör. yönetici izni isteyen `Program Files` veya kilitli medya): Verilerin kaybolmaması için otomatik olarak `%LOCALAPPDATA%\EDBrowser4` klasörüne düşer.
- **Taşıma ve Güncelleme İpucu:**
  - Portable `.exe`'yi başka bir klasöre veya USB'ye taşırken yanındaki **`EDBrowserData`** klasörünü de birlikte taşırsanız tüm yer imleriniz ve ayarlarınız sizinle gelir.
  - Sadece `.exe` dosyasını boş bir klasöre kopyalarsanız o klasörde yeni (boş) bir `EDBrowserData` oluşur.
  - Yeni Portable sürümüne geçerken eski `.exe`'yi yenisiyle değiştirip `EDBrowserData` klasörünü aynı yerde bırakmanız yeterlidir.

### 3. Veri Klasöründe Neler Saklanır?

| Dosya / Klasör | İçerik |
| :--- | :--- |
| `settings.json` | Tüm tarayıcı ayarları (tema, arama motoru, RAM/uyku limitleri, DoH, VPN/Proxy, Reklam Engelleyici vb.) |
| `bookmarks.json` | Yer imleri, klasörler ve sürükle-bırak sıralaması |
| `history.json` | Gezinme geçmişi (son 2000 kayıt) |
| `passwords.json` + `vault.key` | Kayıtlı şifreler (**AES-256-GCM** + **Windows DPAPI** ile kullanıcıya özel şifreli) |
| `extensions.json` + `Extensions\` | Yüklenen Chromium eklentileri |
| `session.json` | Açık sekmeler, sabitli sekmeler ve sekme grupları (Oturum Kurtarma için) |
| `shortcuts.json` | Yeni Sekme sayfasındaki hızlı kısayollar |
| `downloads.json` | İndirme geçmişi kayıtları |
| `adblock_remote.txt` | Güncellenen uzak reklam/izleyici filtre listesi |
| `WebView2Cache\` | Web sitelerinin çerezleri, açık hesap oturumları ve sayfa önbelleği |
| `Favicons\` | Önbelleğe alınmış site simgeleri |
| `Profiles\<profil_id>\` | Ek profiller oluşturulduğunda her profilin izole veri klasörü |

### 4. Kayıt İstisnaları

- **Gizli Pencere (`Ctrl+Shift+P`):** `IsInPrivateModeEnabled` + geçici profil klasörü ile açılır; pencere kapatıldığında geçici klasör diskten silinir ve hiçbir geçmiş, çerez, şifre veya ayar kaydedilmez.
- **Çıkışta Geçmişi Temizle:** Varsayılan olarak **kapalıdır**. Ayarlar → Gizlilik & Ağ içinden açarsanız tarayıcı kapanırken yalnızca gezinme geçmişi temizlenir; yer imleriniz, şifreleriniz ve ayarlarınız korunur.

---

## İlk Başlangıç ve Sürümler

1. **İndirme:** [GitHub Releases](https://github.com/edizdar/ED-Browser/releases/latest) sayfasından `ED.Browser.Setup.5.2.11.exe` (kurulum) veya `ED.Browser.5.2.11.Portable.exe` (taşınabilir) dosyasını indirin.
2. **Ana Sayfa ve Arama Motoru:** Sağ üstteki **`⋮` Menü → Ayarlar** (veya sol kenar çubuğu) üzerinden ana sayfanızı ve arama motorunuzu seçin.
3. **Diğer Tarayıcıdan Geçiş:** Ayarlar veya İçe Aktarım üzerinden Chrome/Edge/Firefox yer imlerini (HTML) ve Chrome/Edge şifrelerini (CSV) içe aktarın.
4. **Varsayılan Tarayıcı:** Ayarlar → **Windows Varsayılan Tarayıcı Yap** adımıyla sistem bağlantılarının ED Browser'da açılmasını sağlayabilirsiniz.
5. **Uygulama İçi Güncelleme:** Tarayıcı başlangıçta (Ayarlar'dan kapatılabilir) veya **Güncellemeleri Denetle** butonuyla GitHub Releases üzerinden yeni sürüm kontrolü yapar ve tek tıkla indirip günceller.

---

## Sekmeler, Dikey Sekmeler ve Oturum Kurtarma

- **Oturum Kurtarma:** Varsayılan olarak aktiftir (`RestoreSessionOnStartup`). Tarayıcı kapatılıp açıldığında son açık sekmeler, sabitli sekmeler ve sekme grupları RAM tüketmeyen pasif (`0 MB`) modda geri getirilir; tıkladığınız sekme anında yüklenir.
- **Dikey Sekmeler (`Ctrl+Shift+V`):** Sekme sayınız arttığında sol kenarda katlanabilir dikey sekme paneline geçebilirsiniz.
- **Renkli Sekme Grupları & Sabitleme:** Sekmeye sağ tıklayarak sekme grubu rengi/adı atayabilir, sekmeyi sabitleyebilir veya sesini kapatabilirsiniz (`🔊 / 🔇`).
- **Kapalı Sekmeyi Yeniden Aç:** `Ctrl+Shift+T` ile yanlışlıkla kapattığınız son sekmeyi geri getirebilirsiniz.

---

## Bölünmüş Ekran (Split View)

- **`Ctrl+Shift+X`** kısayolu veya araç çubuğundaki Bölünmüş Ekran butonu ile tek pencere içinde iki web sayfasını yan yana görüntüleyebilirsiniz.
- Sağ/sol bölmeler arası odak geçişi ve konum değiştirme desteklenir; araştırma, karşılaştırma veya video izlerken not alma için idealdir.

---

## Adres Çubuğu (Omnibox) ve Yakınlaştırma

- **Canlı Otomatik Tamamlama:** Adres yazarken odak çalmayan açılır listede yer imleriniz, geçmiş eşleşmeleri ve arama önerileri anlık listelenir.
- **Site Güvenlik & İstisna Menüsü (Kilit İkonu):**
  - 🔒 HTTPS güvenli bağlantı / ⚠️ HTTP bağlantı / 🌐 Yeni Sekme durumu gösterir.
  - Kilit ikonuna tıklayarak yalnızca o site için **Reklam Engelleyiciyi Duraklatabilir** veya **HTTPS-Only İstisnası** ekleyebilirsiniz.
- **Yerinde Sayfa Çevirisi (`A文` Simgesi & Sağ Tık):**
  - Adres çubuğunun sağındaki **`A文` Çevir** simgesine sol tıklayarak sayfayı tek tıkla **Türkçe**ye, sağ tıklayarak 9 dilden dilediğinize (İngilizce, Almanca, Fransızca, İspanyolca, Rusça, Arapça, İtalyanca, Japonca) sayfa düzenini bozmadan yerinde çevirebilirsiniz.
  - Çeviri sonrası üstte açılan çubuktan **`Orijinali Göster`** veya **`Dil Değiştir`** kullanabilirsiniz; seçili metni sağ tıklayıp **`Seçili Metni Türkçe'ye Çevir`** seçerek sağ altta kopyalanabilir anlık çeviri kartı açabilirsiniz.
- **Araç Çubuğu Açıklama İpuçları:** Tüm adres çubuğu ve araç çubuğu simgelerinin üzerine fareyle geldiğinizde odak çalmayan tema uyumlu açıklama kutuları görünür.
- **Yakınlaştırma Kontrolleri:** Adres çubuğunun hemen yanında yer alan **`− %100 +`** kontrolleriyle veya `Ctrl++` / `Ctrl+-` / `Ctrl+0` kısayollarıyla sayfa ölçeğini anlık değiştirebilirsiniz.

---

## Yer İmleri

- **Ekleme & Klasör Oluşturma:** Adres çubuğundaki ☆ yıldız ikonuna tıklayın veya `Ctrl+D` kullanın. Doğrudan açılan pencereden **`+ Yeni Klasör`** oluşturabilirsiniz.
- **Tam Özellikli Yer İmleri Yöneticisi (`Ctrl+Shift+O`):** **`⋮` Menü → Yer İmleri Yöneticisi**, **Ayarlar → Genel → Yer İmlerini Yönet / Düzenle** veya Sağ Yer İmleri Panelindeki **`Yönet / Düzenle`** butonundan açılır. Sol tarafta klasör ağacı, sağ tarafta başlık/URL arama, **`+ Yer İmi`**, **`+ Klasör`**, **`Yukarı/Aşağı`**, **`Düzenle`**, **`Sil`** ve liste içi sürükle-bırak sıralama sunar.
- **Yer İmi Çubuğu & Sürüklenebilir Klasör Menüsü:**
  - Çubuk üzerindeki öğeler doğrudan fare yakalamalı `BookmarkBarControl` ile sürüklenip sıralanabilir ve klasörlerin içine bırakılabilir.
  - Bir klasörü açtığınızda karşınıza çıkan **sürüklenebilir klasör menüsü (`BookmarkFolderPopup`)** içinde öğeleri yukarı/aşağı taşıyabilir, alt klasörlere bırakabilir veya yukarıdaki **Yer İmi Çubuğu üzerine sürükleyip** doğrudan çubuğa çıkarabilirsiniz.
  - Çubuktaki herhangi bir klasöre sağ tıklayıp **`İçeriği Çubuğa Çıkar`** seçeneğiyle içindeki tüm öğeleri tek tıkla çubuğa dizebilirsiniz.
  - Yer imi çubuğunu `Ctrl+Shift+B` veya `⋮` Menüdeki ayrı **`Yer İmi Çubuğunu Göster / Gizle`** satırından açıp kapatabilirsiniz.
- **Otomatik Tarayıcı Algılama & Klasör Yapılı İçe/Dışa Aktarım:** Windows üzerindeki **Google Chrome, Microsoft Edge, Brave, Opera, Opera GX, Yandex ve Vivaldi** profillerinden tek tıkla yer imi çekebilir (`Doğrudan Yer İmi Çubuğuna aktar` seçeneğiyle), klasör yapısını koruyarak Netscape HTML / Chromium JSON / Firefox JSON içe aktarabilir ve tüm yer imlerini HTML olarak dışa aktarabilirsiniz.

---

## Tek Tıkla Anlık VPN, Bölge Filtresi ve Kill Switch

ED Browser, tarayıcıyı **yeniden başlatmaya gerek kalmadan** yerel `LocalVpnRouterService` (`127.0.0.1` HTTP/CONNECT & SOCKS5) yönlendiricisi üzerinden çalışan bir VPN & tünel merkezine sahiptir. Adres çubuğundaki **`VPN`** rozetinden açılır:

### 5 Farklı Bağlantı Yöntemi

1. **Yerleşik Canlı Ücretsiz Sunucular (`Sunucu Bul`):**
   - GeoNode ve ProxyScrape üzerinden çekilen röleleri **`google.com/generate_204`** + **`cloudflare.com/cdn-cgi/trace`** ikili HTTPS doğrulamasından geçirir; bozuk/kısıtlı düğümleri eler.
   - **Bölge Filtresi (`Tümü / EU / US / AS`):** İstediğiniz bölgeye göre sunucu arayabilirsiniz.
   - **Otomatik Failover:** Aktif ücretsiz röle yanıt vermezse sıradaki doğrulanmış yedek sunucuya otomatik geçer ve rozeti günceller.
2. **Cloudflare WARP (`127.0.0.1:40000`):** Sistemde yerel SOCKS5 modunda çalışan Cloudflare WARP varsa tek anahtarla bağlanır (`WARP ✓`).
3. **Tor Ağı (`127.0.0.1:9050` / `9150`):** Sistemde Tor servisi veya Tor Browser açıksa trafiği Tor tünelinden geçirir (`TOR ✓`).
4. **Özel VPN / SOCKS5 / HTTPS Profilleri (`+ Ekle`):** Kendi WireGuard/OpenVPN SOCKS5 köprünüzü, SSH tünelinizi veya kullanıcı adı/şifre korumalı proxy sunucunuzu kaydedip **`IP Test Et`** ile çıkış IP/ülkesini doğrulayabilirsiniz.
5. **Chrome Web Store VPN Eklentileri:** Paneldeki **`VPN Eklentisi`** kısayoluyla Chrome Web Store'daki VPN uzantılarını kurabilirsiniz.

### Canlı Hız & VPN Kill Switch

- Panel içinde anlık **`↓ / ↑ KB/s`** aktarım hızı izlenir.
- **VPN Kill Switch** açıkken aktif VPN tüneli düşerse gerçek IP sızmasını önlemek için istekler `503` ile kesilir.

> ⚠️ **Şeffaflık Notu:** Ücretsiz topluluk röleleri IP/konum değiştirme ve HTTPS şifreli erişim için uygundur; ancak üçüncü taraf kamuya açık röleler sıfır-kayıt (no-log) garantisi vermediğinden bankacılık veya hassas hesaplar için kendi özel VPN profilinizi, Cloudflare WARP'ı veya Tor'u tercih etmeniz önerilir ([PRIVACY.md](https://github.com/edizdar/ED-Browser/blob/main/PRIVACY.md)).

---

## Gizlilik Kalkanı ve Reklam Engelleyici

| Katman | Açıklama |
| :--- | :--- |
| **Dinamik Reklam & İzleyici Engelleyici** | 150+ yerleşik alan adı + `Ayarlar → Gizlilik & Ağ` üzerinden güncellenebilen **Peter Lowe / EasyList** kuralları (`204 Blocked`). |
| **Kozmetik CSS Gizleme** | Engellenen reklamlardan kalan boş kutuları ve konteynerleri sayfadan gizler. |
| **HTTPS-Only Modu** | Harici `http://` bağlantıları otomatik `https://` yapar (SSL desteklemeyen yerel IP ve istisna sitelerde güvenli geri dönüşlü). |
| **URL İzleyici Temizleyici** | Adreslerden `utm_*`, `fbclid`, `gclid`, `dclid`, `yclid`, `msclkid`, `mc_cid`, `mc_eid`, `igshid`, `si`, `mkt_tok` etiketlerini otomatik temizler. |
| **WebRTC IP Sızıntı Koruması** | `--force-webrtc-ip-handling-policy=disable_non_proxied_udp` ve `--enforce-webrtc-ip-permission-check` ile VPN altında yerel IP sızıntısını önler. |
| **Parmak İzi & GPC/DNT** | İsteklere `DNT: 1` ve `Sec-GPC: 1` başlıkları ekler, `navigator.globalPrivacyControl = true` tanımlar ve `getBattery()` API'sini kapatır. |
| **Şifreli DNS (DoH)** | **Cloudflare (`1.1.1.1`)** (varsayılan), **Quad9 (`9.9.9.9`)**, **AdGuard DNS** veya Kapalı. |
| **Tarama Verilerini Temizle** | `Ctrl+Shift+Del` ile geçmiş, önbellek, çerez ve oturum verilerini seçerek temizleyin. |

---

## Chromium Eklenti Mağazası

- `CoreWebView2` eklenti altyapısı sayesinde **`Ctrl+Shift+E`** veya araç çubuğundaki Eklentiler butonundan gerçek Chromium eklentileri yönetilebilir:
  - **Chrome Web Store** ve **Microsoft Edge Add-ons** sayfalarında hem sayfa içindeki **`Chrome'a Ekle` / `Al`** butonuyla hem üstte açılan **`ED Browser'a Ekle`** çubuğuyla tek tıkla eklenti kurulabilir.
  - Yerel **`.crx` (CRX2/CRX3)**, **`.zip`** paketleri veya açık eklenti klasörü yüklenebilir.
  - Yüklenen eklentilerin popup ikonları araç çubuğunda görünür ve buradan açılabilir.

---

## RAM Yönetimi ve Görev Yöneticisi

ED Browser düşük RAM tüketimi için çok katmanlı bellek yönetimi uygular:

- **Pasif Sekme Bellek Kısıtlama:** Arka plandaki sekmelerde `MemoryUsageTargetLevel.Low` uygulanır ve renderer süreç limiti ayarlanabilir (`RendererProcessLimit`: `1–8`, varsayılan `2`).
- **Otomatik Sekme Uyutma (`💤`):** Varsayılan **2 dakika** (`1–120 dk`) kullanılmayan sekmeler `TrySuspendAsync()` ile uyutulur.
- **Derin Boşaltma (`❄️`):** Varsayılan **10 dakika** (`2–240 dk`) pasif kalan sekmelerin WebView belleği tamamen boşaltılır (`0 MB`); sekmeye tıkladığınızda geri yüklenir.
- **Canlı `⚡ RAM` Göstergesi:** Araç çubuğundan toplam bellek kullanımını görebilir ve tek tıkla manuel bellek temizliği yapabilirsiniz.
- **Görev Yöneticisi (`Shift+Esc`):** Her sekmenin/sürecin RAM & CPU durumunu görüntüleyip tek tıkla uyutabilir veya kapatabilirsiniz.

---

## Okuyucu Modu, Medya Merkezi ve PiP

- **Okuyucu Modu (`Ctrl+Alt+R`):** Makale ve haber sayfalarındaki menü, yan çubuk ve dikkat dağıtıcı öğeleri temizleyerek sade okuma görünümü sunar.
- **Medya Merkezi & PiP:** Araç çubuğundaki medya kontrolünden arka planda ses çalan sekmeleri yönetebilir, videoları **Resim İçinde Resim (Picture-in-Picture)** penceresine alabilirsiniz.

---

## Çoklu Kullanıcı Profilleri

- Araç çubuğundaki **Profil Seçici** üzerinden veya `--profile <ad>` başlangıç parametresiyle iş, kişisel veya test amaçlı tamamen izole profiller açabilirsiniz.
- Her profil kendi `Profiles\<profil_id>\` klasöründe ayrı çerez, yer imi, şifre, geçmiş ve eklenti seti taşır.

---

## Şifre Yöneticisi

- Kaydedilen şifreler **AES-256-GCM** ile `passwords.json` dosyasına yazılır; anahtar (`vault.key`) her Windows kullanıcısı için **Windows DPAPI (`ProtectedData`)** ile yerel olarak şifrelenir. Hiçbir şifre buluta gönderilmez.
- **Otomatik Doldurma:** Kayıtlı site açıldığında kullanıcı adı ve şifre tek tıkla doldurulabilir.
- **İçe Aktarma:** Chrome/Edge üzerinden dışa aktarılan şifre `.csv` dosyaları doğrudan içe aktarılabilir.

---

## Geliştirici Araçları (CDP DevTools)

**`F12`**, **`Ctrl+Shift+I`** veya sayfa sağ tık → **İncele** ile açılan yerleşik DevTools paneli `CoreWebView2` Chrome DevTools Protocol (CDP) kullanır:

- **Öğeler:** Canlı DOM ağacı, hesaplanan stiller ve anlık CSS düzenleme
- **Öğe Seçici (`Ctrl+Shift+C`):** Sayfadan doğrudan HTML öğesi seçme
- **Konsol (JS REPL):** Etkileşimli JavaScript çalıştırma ve log takibi
- **Ağ:** İstek/yanıt başlık ve gövde inceleme, önbellek devre dışı bırakma
- **Depo:** Çerezler, `LocalStorage`, `SessionStorage` görüntüleme/temizleme
- **Kaynak (`Ctrl+U`):** Sayfa kaynak kodu
- **Cihaz Emülasyonu & Konumlandırma:** Mobil/tablet ekran boyutları; sağa, alta veya harici tam Chromium DevTools penceresine yerleştirme

---

## Geçmiş, İndirmeler, Ekran Görüntüsü ve Görünüm

- **Modern `⋮` Menü & Sol Kenar Çubuğu (`Ctrl+Shift+L`):** Opera/Yandex tarzı isteğe bağlı sol kenar çubuğu; sayfa alanına tıklanınca otomatik kapanan modern `⋮` menüsü.
- **Tam Chrome Tarzı Sağ Tık Menüsü:** Bağlantıyı Yeni/Gizli Pencerede Aç ve Yer İmine Ekle; Resmi Panoya Kopyala ve Farklı Kaydet; Video PiP; Seçili Metni Çevir / Web'de Ara; Yazı alanında Düz Metin Olarak Yapıştır; Sayfayı Çevir, Kaydet, Yazdır, PDF ve İncele (`F12`).
- **Ekran Görüntüsü (`Ctrl+Shift+S`):** Araç çubuğundan tek tıkla tüm sayfa veya seçili alan olarak kaydetme.
- **Sayfada Ara (`Ctrl+F`) & Kaydet (`Ctrl+S` / PDF) & Yazdır (`Ctrl+P`):** Sayfa içi arama, HTML/PDF olarak kaydetme ve yazdırma.
- **Tam Ekran (`F11` / `ESC`):** Araç çubuğundaki Tam Ekran butonu veya `F11`.
- **Geçmiş (`Ctrl+H`):** Anlık arama, tekil kayıt silme ve sağ tıkla *"Bu Sitenin Tüm Geçmişini Sil"* desteği (son 2000 kayıt).
- **İndirme Yöneticisi (`Ctrl+Shift+J`):** Aç, Klasörde Göster ve görsellere sağ tıkla indirme desteği.
- **Tema:** Karanlık (varsayılan) ve Aydınlık tema desteği.

---

## Klavye Kısayolları

| Kısayol | İşlev |
| :--- | :--- |
| `Ctrl+T` / `Ctrl+W` / `Ctrl+Shift+T` | Yeni sekme / Sekmeyi kapat / Kapalı sekmeyi yeniden aç |
| `Ctrl+N` / `Ctrl+Shift+P` | Yeni pencere / Yeni gizli pencere |
| `Ctrl+1` … `Ctrl+9` | İlgili numaralı sekmeye geç |
| `Ctrl+Shift+V` / `Ctrl+Shift+X` | Dikey Sekmeleri aç-kapat / Bölünmüş Ekran (Split View) |
| `Ctrl+Alt+R` | Okuyucu Modu (Reader View) |
| `Shift+Esc` | Tarayıcı Görev Yöneticisi (RAM / CPU & Uyutma) |
| `Ctrl+L` / `F5` / `Ctrl+R` | Adres çubuğuna odaklan / Sayfayı yenile |
| `Alt+←` / `Alt+→` | Geri / İleri git |
| `Ctrl+D` / `Ctrl+Shift+O` / `Ctrl+Shift+B` | Yer imi ekle / Yer İmleri Yöneticisi / Yer imi çubuğu |
| `Ctrl+H` / `Ctrl+Shift+J` / `Ctrl+Shift+E` | Geçmiş / İndirilenler / Eklentiler |
| `Ctrl+Shift+L` | Sol Kenar Çubuğunu aç / gizle |
| `Ctrl+F` / `Ctrl+S` / `Ctrl+P` / `Ctrl+U` | Sayfada ara / Farklı kaydet / Yazdır / Kaynak kod |
| `Ctrl+Shift+S` / `Ctrl+Shift+Del` | Ekran görüntüsü al / Tarama verilerini temizle |
| `Ctrl++` / `Ctrl+-` / `Ctrl+0` | Yakınlaştır / Uzaklaştır / %100 sıfırla |
| `F11` / `ESC` | Tam ekran aç / çık |
| `F12` / `Ctrl+Shift+I` / `Ctrl+Shift+C` | Geliştirici araçları / Sayfadan öğe seçici |

---

*ED Browser — Geliştirici: [Erol Dizdar](https://www.eroldizdar.tr/p/ed-browser.html) • [GitHub Releases](https://github.com/edizdar/ED-Browser/releases/latest) • [Gizlilik Raporu](https://github.com/edizdar/ED-Browser/blob/main/PRIVACY.md) • [Sürüm Notları](https://github.com/edizdar/ED-Browser/blob/main/CHANGELOG.md)*
