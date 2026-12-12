# JTypeWriter — Ürünleştirme ve Olgunluk Analizi

**Baseline:** `v1.1.7`, commit `dde4fa2` (main), 13 Aralık 2026
**Kapsam:** Yerel depo (kod, test, betik, iş akışı, belge), GitHub deposu ve
profil API'si, `hyperpostulate.github.io/JTypeWriter` tanıtım sayfası ve yayın
varlıkları.
**Yöntem:** Belge sıfırdan yazıldı; önceki `docs/analysis.md` okunmadan
kaldırıldı. Her sayısal iddia ya depodan bir komutla ya da GitHub API'sinden
alındı; kanıt komutları Ek A'da. Tahmin ile ölçüm ayrı işaretlendi.

**Ürünleştirme tanımı (bu belgede):** Çalışan bir programı; bulunabilen,
indirilebilen, güvenilen, kurulabilen, ilk 10 dakikada anlaşılan, günlük
kullanımda elde tutulan ve tek kişiye bağlı kalmadan sürdürülebilen bir ürüne
dönüştürmek. Kod kalitesi bunun yalnızca bir bileşeni.

---

## 0. Yönetici özeti

**Olgunluk skoru: 69 / 100.**

| Katman | Seviye | Kısa karar |
|---|---|---|
| Mühendislik ve veri güvenliği | **L4 / 5** (ölçülen, denetlenen) | Ürünün en güçlü yeri; sektör ortalamasının belirgin üstünde |
| Dağıtım ve tedarik zinciri güveni | **L2 / 5** (tanımlı, doğrulanmamış) | Ardışık düzen güçlü, son kullanıcıya giden uç zayıf |
| Ürün deneyimi | **L3 / 5** (tutarlı, dar) | Bilinçli bir niş için tutarlı; büyüme için dar |
| Erişilebilirlik | **L2 / 5** | Kısmi; denetlenmemiş |
| Topluluk ve sürdürülebilirlik | **L1 / 5** | Tek kişi, sıfır katkı altyapısı, sıfır saha sinyali |

**Tek cümlelik teşhis:** JTypeWriter, ürünleştirmenin *iç* yarısını (kod, test,
veri güvenliği, sürüm disiplini) üst düzeyde bitirmiş; *dış* yarısında (imza,
paket kanalları, dosya ilişkilendirmesi, keşfedilebilirlik, topluluk) henüz
başlangıç seviyesinde. Bu yüzden ürün "iyi yazılmış" ama "zor bulunan, zor
güvenilen" durumda.

**En büyük üç kaldıraç (sırayla):**

1. **Dağıtım güveni ve tamamlanmışlık hissi** — Windows kod imzası, dosya
   ilişkilendirmesi + tek örnek IPC devri, yapı kökeni (provenance) kanıtı.
2. **Keşfedilebilirlik ve dönüşüm yüzeyi** — depo konu etiketleri, boş
   `homepage`, sürüm notlarının kullanıcı dili, tanıtım sayfasının
   Open Graph/canonical/JSON-LD eksikliği.
3. **Katkı ve destek altyapısı** — `SECURITY.md`, `CONTRIBUTING.md`, issue/PR
   şablonları, `CHANGELOG`, sponsorluk; bus factor'ı 1'den çıkarmanın en ucuz
   yolu.

**Skoru 90'ın üzerine taşıyan şey yeni özellik değil.** Aşağıdaki Pareto
bölümünde gösterildiği gibi, eksik puanların yaklaşık yarısı ~2 haftalık düşük
maliyetli, geri alınabilir işle kapanıyor; kalan yarısı kod imzalama bütçesi ve
yazma deneyimi yatırımı istiyor.

---

## 1. Ürün ve pazar konumu

JTypeWriter tek belge, düz metin, çevrimdışı bir masaüstü yazı aracı. Üç
savunulabilir iddiası var:

- **Silinemez taslak:** YOLO modu Backspace/Delete/Cut/Undo'yu kapatır
  (`YoloPolicy`), geri alma belge sınırında durur.
- **Görünür veri güvenliği:** atomik kayıt, dönen `.bak` yedekleri, 30 sn'lik
  kurtarma taslağı, çökme sonrası geri teklif, kodlama kayıpsızlığı.
- **Yazma ritüeli:** daktilo sesi, üç tema, altı metin rengi, canlı sayaçlar.

Hedef kullanıcı: roman/öykü/günlük yazan, bulut ve hesap yorgunu kişi. Bu dar
ama tutarlı bir niş. Ürünün bugünkü sınırı, yazma döngüsünün *içinde* değil
*dışında*: o döngüye ulaşmak (indirme → kurma → ilk açılış → güncelleme) hâlâ
sürtünmeli.

Rakip kümesi (FocusWriter, iA Writer, Typora, Obsidian, LibreOffice Writer)
özellik sayısıyla değil, **kurulum güveni ve keşfedilebilirlik** ile kazanıyor.
JTypeWriter'ın veri güvenliği bu kümenin çoğundan iyi; buna karşılık hiçbiri
kadar görünür değil.

---

## 2. Ölçüm kartı

| Gösterge | Değer | Kaynak |
|---|---|---|
| Üretim kodu | 83 sınıf / 17.185 satır | `find src/main/java` |
| Test kodu | 75 test sınıfı / 15.891 satır | `find src/test/java` |
| Test sonucu | **728 test, 0 hata, 0 atlama** | `mvn -o test` (bu baseline) |
| Arayüz dili | 6, paket başına **193 anahtar** | `messages*.properties` |
| Commit | 247 (ilk: 2026-07-02) | `git rev-list --count HEAD` |
| Etiket / sürüm | 12: v1.0.0 (04.11) → v1.1.7 (28.11) | `git tag` |
| Yayın varlığı | 12 sürüm × 6 dosya = 72 | GitHub API |
| Toplam varlık indirmesi | **91** (tüm sürümler, tüm dosyalar) | GitHub API `download_count` |
| GitHub yıldız / çatal / açık issue | **2 / 0 / 0** | GitHub API |
| Depo konu etiketi / `homepage` | **yok / boş** | GitHub API |
| Katkıda bulunan | 2: `hyperpostulate` (243), `dependabot[bot]` (4) | GitHub API |
| Açılan issue / birleşen PR | 0 / 4 (hepsi Dependabot) | GitHub API |
| Profil | 37 public depo, 76 takipçi, 20 toplam yıldız | GitHub API |
| CI matrisi | `ubuntu-latest`, `windows-latest` (x64) | `verify-build.yml` |
| Çalışma zamanı | Yok; jlink + gömülü JavaFX | `scripts/package.sh` |
| Paket boyutu | imaj ≈ 73 MiB, `.deb` 44,1 MiB, `.msi` 44,6 MiB | README + release API |
| Ağ kullanımı | Kullanıcının başlattığı iki eylem | `UpdateService`, About |
| Tanıtım yüzeyi | README (EN/TR, 67/73 KB) + 6 dilli tek sayfa | `README*.md`, `site/` |

**Okuma:** 91 indirme, 12 sürüm ve 72 varlık için son derece düşük. En iyi
sürüm bile toplam 13 indirmede (v1.0.2); son sürüm v1.1.7 dokuz. 2 yıldız /
0 çatal / 0 issue, ürünün teknik olarak değil, **dağıtım kanalı ve görünürlük
olarak** durduğunu gösteriyor.
(İndirme sayıları yazarın kendi indirmelerini de içerir; yani gerçek kullanıcı
sayısı bundan da düşük olabilir.)

---

## 3. Olgunluk rubriği

Ağırlıklar, ürünleştirme tanımına katkıya göre seçildi. Her boyut 0–5 arası
puanlanır, ağırlıkla çarpılır.

| # | Boyut | Ağırlık | Neden bu ağırlık |
|---|---|---|---|
| 1 | Mimari ve kod kalitesi | 20 | Ürünün sürdürülebilirliğinin ve değişim hızının temeli |
| 2 | Test ve doğrulanabilirlik | 15 | İddiaların kanıtı; veri güvenliği iddiasının ön koşulu |
| 3 | Veri bütünlüğü ve güvenilirlik | 15 | Ürünün ana vaadi; hata maliyeti en yüksek alan |
| 4 | Dağıtım ve tedarik zinciri güveni | 15 | Kullanıcının ürüne ulaşma ve güvenme kapısı |
| 5 | Ürün deneyimi ve kapsam | 10 | Elde tutma ve günlük kullanım |
| 6 | Erişilebilirlik ve yerelleştirme | 10 | Kapsayıcılık + kurumsal/okul kabulü |
| 7 | Dokümantasyon ve ürün yüzeyi | 5 | Anlaşılma ve dönüşüm |
| 8 | Topluluk, sürdürülebilirlik, benimseme | 10 | Uzun vadeli hayatta kalma |
| | **Toplam** | **100** | |

Seviye tanımı: **L1** başlangıç (niyet var, kanıt yok) · **L2** tanımlı (kural
yazılı, doğrulanmamış) · **L3** tutarlı (kural uygulanıyor, ölçülüyor) ·
**L4** yönetilen (ölçüm sürekli, sapma yakalanıyor) · **L5** optimize
(geri bildirim döngüsü kendini iyileştiriyor).

---

## 4. Boyut bazlı değerlendirme

### 4.1 Mimari ve kod kalitesi — **17 / 20 (L4)**

Kanıt:

- Manuel DI, tek kompozisyon kökü (`AppGraph`); JavaFX dışı `service/` ve
  `print/` katmanları; kararların saf sınıflara çekilmesi (`YoloPolicy`,
  `ExitDisposition`, `AutosaveHealth`, `DialogSizing`, `ToolbarFit`,
  `TextCodec`, `StartupArguments`, `RecoveryRetention`, `VersionOrder`).
- Tek komut envanteri (`EditorAction`) üzerinden menü, kısayol ve araç çubuğu;
  sapma `EditorActionTest` ile yasak.
- Bağımlılıksız PDF yazıcı ve minimal TrueType okuyucu (`PdfWriter`,
  `TrueTypeFont`) — iddialı ama testli.
- `mvn -o test`: 728/0/0/0; `src/main` içinde `TODO/FIXME/XXX` **0**.

Eksikler (puan kaybı):

- `module-info.java` yok; jlink modül listesi elle bakımlı
  (`RUNTIME_MODULES="java.base,java.desktop,java.logging,java.scripting,jdk.unsupported"`).
  Yeni bir JDK servis bağımlılığı sessizce çalışma zamanı dışında kalabilir;
  `jdk.compiler` yokluğu betikte kontrol ediliyor ama modül grafiği derleyiciye
  bırakılmıyor.
- `TextArea` tabanlı tek tampon: sanallaştırma yok, 64 MiB belge tavanı
  (`FileService.MAX_DOCUMENT_BYTES`) var. Çok büyük metinlerde mimari sınır.
- Ürünün çalışması ~70 KB kabuk/Python betiğine bağlı (package, verify, smoke,
  icons, capture, checksums, badge). Bu betikler testli ama bakım yüzeyi geniş.

### 4.2 Test ve doğrulanabilirlik — **13 / 15 (L4)**

Kanıt:

- 728 test, JavaFX toolkit'i başlatmadan; `tr-TR` ve `de-DE` sistem yerelleriyle
  CI'da tekrar (`verify-build.yml`).
- `ProcessCrashRecoveryTest`: alt JVM `destroyForcibly()` ile öldürülüp ikinci
  JVM'de ASCII dışı metnin birebir kurtarıldığı kanıtlanıyor.
- Kaynak düzeyi sözleşme testleri: `DropContractTest`, `FindPanelContractTest`,
  `UpdateWiringTest`, `SystemBrowserTest`, `EditorUndoContractTest`,
  `CiGatesTest`, `SitePageTest`, `ReadmeMediaTest`.
- Performans eşiği: 10 MiB belgede istatistik tazeleme < 50 ms
  (`StatsPerfHarnessTest`).
- Paket doğrulaması iki katmanlı: bayt karşılaştırması (`verify-artifacts.sh`)
  + gerçek başlatma (`smoke-appimage.sh`, Xvfb/`xwininfo`).

Eksikler:

- UI davranışı ve görsel regresyon testi yok (bilinçli tasarım; ama bedeli
  gerçek). Yarım kalan bir yerleşim hatası ancak kullanıcı fark ederse görülür.
- Erişilebilirlik iddiasını doğrulayan tek bir test yok.
- Kaynak taramalı sözleşme testleri güçlü ama kırılgan: bir dosya yeniden
  adlandırıldığında testin niyeti değil, metni bozulur.

### 4.3 Veri bütünlüğü ve güvenilirlik — **14 / 15 (L4)**

Kanıt:

- Atomik yazma: geçici dosya + `fsync` + rename + dizin flush (`AtomicFiles`).
- Dönen yedekler ve izin koruma (`BackupKeeper`); kurtarma taslağı ve park
  politikası (`RecoveryStore`, `RecoveryRetention`: 20 dosya / 64 MiB / 30 gün).
- Çıkış matrisi (`ExitDisposition`), yapışkan otomatik kayıt arıza durumu
  (`AutosaveHealth`), eski taslağın yolu düşürmesi (rollback engeli).
- Kurtarma başlığındaki yolun mutlak/kökte kalma doğrulaması
  (`RecoveryTargetPath`) — fail-closed.
- Kodlama: BOM tutarlılığı, katı UTF-8, Windows-1254 sorusu, kayıpsız `?` yasağı
  (`TextCodec`, `EncodingMatrixTest`).
- Sınırlar tanımlı ve belgelenmiş (64 MiB belge, 3×1 MB log).

Eksikler:

- Uygulama içi "tüm verileri sil" yok; kaldırma veriyi bırakıyor (README'de
  dürüstçe yazılı).
- 64 MiB tavanı aşıldığında kullanıcıya sunulan yol yalnızca ret; akış/parça
  okuma yok.

### 4.4 Dağıtım ve tedarik zinciri güveni — **7 / 15 (L2)**

Kanıt (güçlü taraf):

- `maven.yml` ve `release.yml` ayrı adım listeleri değil, tek
  `verify-build.yml` çağırıyor; etiket sürümü `pom.xml` ile eşleşmezse yayın
  başlamıyor.
- Action'lar tam SHA'ya sabit; `contents: write` yalnızca publish işine veriliyor.
- `SHA256SUMS`, beş varlık, bayt karşılaştırması, smoke kurulum/kaldırma.
- Elle çalıştırma yalnızca dry-run; yayın sadece etiketten.

Eksikler (asıl puan kaybı):

- **Kod imzası yok.** `scripts/` ve `.github/` içinde `signtool`, `codesign`,
  GPG imzası veya sertifika adımı geçmiyor. Sonuç: Windows SmartScreen
  "bilinmeyen yayıncı", Linux'ta `apt` imza doğrulaması yok. `SHA256SUMS`
  bütünlüğü kanıtlıyor, **kaynağı** kanıtlamıyor.
- **Dosya ilişkilendirmesi yok.** `package.sh` yalnızca `--linux-shortcut`,
  `--win-menu`, `--win-shortcut`, `--win-dir-chooser` kullanıyor;
  `--file-associations` veya `.desktop` `MimeType` yok. `.txt` çift tıklaması
  uygulamayı açmıyor.
- **Tek örnek IPC devri yok.** İkinci başlatma uyarıp çıkıyor; çalışan pencereye
  dosya aktarmıyor. İlişkilendirme eklense bile çift tıklama yarım çalışır.
- **Tek kanal:** GitHub Releases. `winget`, Chocolatey, Scoop, Flatpak, Snap,
  AUR veya apt deposu yok.
- **SBOM / provenance yok.** `pom.xml` yorumu SBOM okuyucularından söz ediyor,
  depoda CycloneDX/SPDX çıktısı veya `attest-build-provenance` adımı yok.
- **Yalnızca x64.** ARM64 runner yok; `release-assets.sh` adı tanısa da üreten
  iş yok. macOS kapsam dışı (bilinçli, ama pazar kaybı).
- **Otomatik güncelleme bildirimi yok.** Var olan denetim kullanıcı menüyü
  açmazsa çalışmıyor; kullanıcı eski sürümde kalıyor.

### 4.5 Ürün deneyimi ve kapsam — **6 / 10 (L3)**

Kanıt:

- Altı dil, üç tema, altı metin rengi; hepsi yazarken değiştirilebiliyor.
- Bul/değiştir arka planda tarıyor (`FindScanService`), kartlar modal değil.
- Yazdırma ve PDF tek pagination modelinden, gömülü fontla, bayt-deterministik.
- Oturum geri yükleme imleç ve kaydırma konumuna kadar.
- Tek örnek kilidi, sürükle-bırak, CLI argümanı.

Eksikler:

- Yazım denetimi yok (hedef kitle için masaüstünde neredeyse standart).
- Kelime hedefi, günlük seri, oturum geçmişi/grafik yok; `SessionStats` yalnızca
  anlık.
- Sekme/bölünmüş görünüm yok (kapsam kararı, ama ilk gün sürtünmesi).
- Arayüz ölçeklenmiyor: chrome fontu sabit, yalnızca editör yazı boyutu değişiyor.
- Son dosyalar listesi yönetilemiyor (temizle/sabitle yok, 10 kayıt).
- "Otomatik kayıt" beklentisi yönetilmiyor: 30 sn'lik döngü yalnızca taslak
  yazıyor, `.txt` dosyasına dokunmuyor. Doğru karar, ama görünür bir açıklama
  ve isteğe bağlı "gerçek dosyaya otomatik kaydet" yok.
- Yazdırma sabit (A4/20 mm/tek font, önizleme ve sayfa aralığı yok).

### 4.6 Erişilebilirlik ve yerelleştirme — **6 / 10 (L2/L3)**

Kanıt:

- Altı bundle'ın anahtar eşitliği ve `Messages` referans zorunluluğu
  (`MessagesTest`); yerel ayardan bağımsız çözümleme; TR/DE CI koşuları.
- Kontrast testi: durum çubuğu, otomatik yedek uyarısı, araç çubuğu, popup
  satırı, odak halkası ve minimum 13 px (`ContrastRatioTest`).
- Klavye sırası ve kısayollar tek envanterden; kartlar Escape/Enter ile kapanıyor.

Eksikler:

- `AccessibleText` yalnızca birkaç yüzeyde; menü, durum çubuğu ve diyaloglar için
  sistematik ekran okuyucu hikâyesi yok.
- `src/test` içinde erişilebilirlik doğrulaması yok.
- Sistem yüksek kontrast tercihini izleyen tema yok; arayüz yakınlaştırması yok.
- Kontrast kapsamı araç çubuğu/menü/kart gövdelerinin tamamını kapsamıyor.

### 4.7 Dokümantasyon ve ürün yüzeyi — **4 / 5 (L4)**

Kanıt:

- İki dilli README, altı dilli tek sayfa, altı dilli hero GIF; hepsi testle
  pinli (`ReadmeMediaTest`, `SitePageTest`, `ReadmeTestTableTest`).
- Sürüm notu şablonu iki dilli, `@VERSION@`/`@TAG@`/`@COMMITS@` ile besleniyor;
  imzasızlık açıkça yazılıyor.
- Site JavaScript olmadan okunuyor; yalnızca GitHub ve `mailto:` bağlantısı var.

Eksikler:

- README 67 KB (TR 73 KB). GitHub ziyaretçisi için ezici; indirme sayfası bunu
  kısmen telafi ediyor ama README ilk izlenim olmaya devam ediyor.
- `CHANGELOG.md` yok; sürüm notları commit başlıklarından üretiliyor, yani
  kullanıcıya "ne değişti, neden önemli" diyen bir üst bölüm standardı yok.
- Site metadatası eksik: Open Graph/Twitter card, `canonical`, `sitemap`,
  JSON-LD yok. Paylaşılan bağlantı çıplak görünüyor.
- `docs/` yalnızca medya ve şablon; kullanıcı kılavuzu/SSS yok.

### 4.8 Topluluk, sürdürülebilirlik, benimseme — **2 / 10 (L1)**

Kanıt:

- Katkıda bulunan: 1 insan + Dependabot. Bus factor = 1.
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, issue/PR şablonu,
  `CODEOWNERS`, `FUNDING.yml`, `CHANGELOG.md` **yok**.
- Dependabot yalnızca `github-actions` ekosistemini izliyor; JavaFX/JUnit/Mockito
  elle güncelleniyor.
- 2 yıldız, 0 çatal, 0 issue, 0 tartışma (kapalı), boş `topics`, boş `homepage`.
- Son push 29 Kasım; 12 sürüm 25 günde çıkmış, sonra tempo durmuş.
- Gelir modeli yok; kod imzalama gibi maliyetli adımlar bu yüzden erteleniyor
  olabilir.
- Gizlilik gereği telemetri yok (doğru karar), ama yerine opt-in tanılama veya
  yapılandırılmış geri bildirim yolu da yok.

---

## 5. Skor

| Boyut | Ağırlık | Puan (0–5) | Katkı |
|---|---:|---:|---:|
| Mimari ve kod kalitesi | 20 | 4,25 | 17,0 |
| Test ve doğrulanabilirlik | 15 | 4,33 | 13,0 |
| Veri bütünlüğü ve güvenilirlik | 15 | 4,67 | 14,0 |
| Dağıtım ve tedarik zinciri | 15 | 2,33 | 7,0 |
| Ürün deneyimi ve kapsam | 10 | 3,00 | 6,0 |
| Erişilebilirlik ve yerelleştirme | 10 | 3,00 | 6,0 |
| Dokümantasyon ve ürün yüzeyi | 5 | 4,00 | 4,0 |
| Topluluk ve sürdürülebilirlik | 10 | 1,00 | 2,0 |
| **Toplam** | **100** | | **69,0** |

**Yorum:** 69, "iyi mühendislik, olgunlaşmamış dağıtım" profilidir. 80+ için
gereken şey daha iyi kod değil; daha iyi **dağıtım ve destek**. 90+ için kod
imzalama bütçesi ve yazma deneyimi yatırımı gerekir.

**Boyut içi dağılım (eksik puanlar):** dağıtım 8, topluluk 8, ürün 4,
erişilebilirlik 4, mimari 3, test 2, veri 1, doküman 1 — toplam 31.

---

## 6. Güçlü yönler (korunması gerekenler)

1. **Veri güvenliği mimarisi.** Atomik yazma + dönen yedek + kurtarma taslağı +
   kodlama disiplini birlikte, rakiplerin çoğunda olmayan bir bütünlük
   oluşturuyor. Çökme testi bunu iddia değil kanıt yapıyor.
2. **Test edilebilir tasarım.** Kararların JavaFX dışına çıkarılması, 728 testin
   toolkit olmadan koşmasını ve yerel ayar matrisinin ucuz olmasını sağlıyor.
3. **Tek kaynak disiplini.** Sürüm (`pom.xml` → filtrelenmiş kaynak), ikon
   (SVG → manifest), font (`AppFonts`), komut envanteri (`EditorAction`), site
   metni (bundle'lar). Kopya azaldıkça sürüklenme azalıyor.
4. **Yayın hattı.** Aynı kapılar dal ve etiket için; bayt doğrulaması + gerçek
   başlatma; elle çalıştırmanın yayınlayamaması. Bu, çoğu açık kaynak
   projesinden daha sıkı.
5. **Gizlilik duruşu ve onunla tutarlı metin.** Tek ağ eylemi kullanıcıya bağlı;
   README ve site aynı şeyi söylüyor; `UpdateWiringTest` bunu yapısal olarak
   koruyor.
6. **Tanıtım yüzeyinin çok dilli olması.** Altı dilde aynı sayfa, aynı paragraf,
   dile özel kayıt; testle pinli. Küçük bir proje için sıra dışı.

---

## 7. Zayıf yönler — ürün hunisiyle

| Huni aşaması | Sürtünme | Kanıt |
|---|---|---|
| **Bulma** | Depoda konu etiketi yok, `homepage` boş, site metadatası yok, README çok uzun | GitHub API; `site/index.html` |
| **İndirme** | İmzasız kurulum, tek kanal, "bilinmeyen yayıncı" uyarısı | `scripts/` (imza yok); release notu |
| **Kurma** | Dosya ilişkilendirmesi yok; `.txt` çift tıklaması çalışmıyor | `package.sh` |
| **İlk açılış** | Splash/geri bildirim yok; 73 MiB imaj; "autosave" beklentisi yanlış anlaşılıyor | README; `AutoSaveService` |
| **Günlük kullanım** | Yazım denetimi yok, hedef/seri yok, arayüz ölçeklenmiyor, sekme yok | `src/main/java` taraması |
| **Güncelleme** | Bildirim yok; kullanıcı eski sürümde kalıyor | `UpdateService` |
| **Geri bildirim** | Issue şablonu, SSS, tanılama paketi yok; telemetri yok | `.github/` |
| **Katkı** | `CONTRIBUTING.md`, `SECURITY.md`, `CODEOWNERS` yok; bus factor 1 | depo kökü |
| **Elde tutma kanıtı** | Hiç issue yok; hangi hatanın kaç kişide olduğu bilinmiyor | GitHub API |

**Kritik gözlem:** Huninin ilk üç aşamasındaki sürtünme, ürünün en güçlü
tarafından (veri güvenliği) bağımsız olarak indirme kararını öldürüyor. Bu
yüzden "yeni özellik" bu aşamada yanlış kaldıraç.

---

## 8. Risk tablosu

| Risk | Olasılık | Etki | Mevcut azaltma | Kalan açık |
|---|---|---|---|---|
| İmzasız kurulum yüzünden terk | Yüksek | Yüksek | SHA256SUMS, açık kaynak, dürüst sürüm notu | Kod imzası yok |
| Çift tıklamanın çalışmaması | Yüksek | Orta | CLI argümanı, sürükle-bırak | İlişkilendirme + IPC yok |
| Ürünün keşfedilmemesi | Yüksek | Yüksek | Tanıtım sayfası, README | Kanal/SEO/topluluk yok |
| Kullanıcının eski sürümde kalması | Yüksek | Orta | Elle denetim | Bildirim yok |
| Tek geliştiriciye bağımlılık | Orta | Yüksek | Dokümantasyon, test disiplini | Bus factor 1 |
| Saha hatasının görülmemesi | Orta | Orta | Yerel log, çökme diyaloğu | Opt-in tanılama yok |
| Büyük belgede UI takılması | Orta | Orta | 64 MiB tavan, artımlı istatistik | Sanallaştırma yok |
| Erişilebilirlik reddi | Düşük | Orta | Kısmi `AccessibleText`, dar kontrast testi | Tam denetim yok |
| Sürüm temposunun durması | Orta | Orta | Sürüm hattı hazır | 29 Kasım'dan beri sürüm yok |
| Doküman-kod çelişkisi | Orta | Düşük | Birçok metin testle pinli | Sayısal politikalar pinli değil |

---

## 9. Pareto analizi

### 9.1 Yöntem

Pareto ilkesi burada şu şekilde uygulanıyor: **eksik puanların çoğu, az sayıda
düşük eforlu girişimde toplanıyor.** Her girişimin puan etkisi *tahminidir*
(ölçüm değil); efor, tek geliştirici varsayımıyla takvim günü cinsindendir.
Bağımlılıklar ve dış maliyetler ayrıca işaretlendi.

Eksik puan toplamı: **31**.

### 9.2 Etki / efor tablosu

| # | Girişim | Boyut | Puan Δ | Efor | Dış maliyet | Bağımlılık |
|---|---|---|---:|---:|---|---|
| P1 | Depo + site hijyeni: `topics`, `homepage`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue/PR şablonları, `CHANGELOG`, OG/canonical/sitemap/JSON-LD | Topluluk, Doküman | **+4,5** | 0,5–1 gün | 0 | — |
| P2 | Dosya ilişkilendirmesi (`.txt`/`.md`) + tek örnek IPC devri | Dağıtım, Ürün | **+3,0** | 2–4 gün | 0 | — |
| P3 | Yapı kökeni kanıtı (`actions/attest-build-provenance`) + CycloneDX SBOM | Dağıtım | **+2,0** | 1 gün | 0 | — |
| P4 | Opt-in güncelleme bildirimi (varsayılan kapalı, tek HTTPS, kapatılabilir) | Ürün, Dağıtım | **+2,0** | 1–2 gün | 0 | P1 (metinler) |
| P5 | `winget` manifestosu + AppImage veya kendi Flatpak deposu | Dağıtım, Benimseme | **+3,0** | 3–5 gün | 0 | P3 (hash/atıf) |
| P6 | ARM64 imajları (ubuntu/windows arm runner) | Dağıtım | **+1,0** | 1–2 gün | CI dakikesi | — |
| P7 | Windows kod imzalama (OV/EV) + `.deb` GPG imzası | Dağıtım | **+3,0** | 1–2 gün + bekleme | Sertifika (~yıllık) | P3 |
| P8 | Yazım denetimi + kelime hedefi/seri/oturum geçmişi | Ürün | **+2,0** | 1–2 hafta | 0 | — |
| P9 | Erişilebilirlik denetimi + arayüz yakınlaştırma + yüksek kontrast | Erişilebilirlik | **+2,0** | 1–2 hafta | 0 | — |
| P10 | Kullanıcı dili sürüm notu üst bölümü + `CHANGELOG` bakımı | Doküman | **+0,5** | 0,5 gün | 0 | P1 |

### 9.3 Pareto eşiği

- **İlk 4 kalem (P1, P2, P3, P4):** **+11,5 puan**, ~5–8 gün. Eksik puanların
  **%37'si**, eforun ~%20'si.
- **İlk 5 kalem (+P5):** **+14,5 puan**, ~8–13 gün. Eksik puanların **%47'si**,
  eforun ~%30'u.
- **Kalan 5 kalem (P6–P10):** +8,5 puan, ~3–5 hafta + sertifika maliyeti.

Yani **girişimlerin %20'si (P1–P2), kazanılabilir puanların ~%24'ünü 3–5 günde**
getiriyor; **%50'si (P1–P5), puanların ~%47'sini iki haftada** getiriyor.
Pareto kesişimi P4 ile P5 arasında: buradan sonrası ya para (P7) ya da haftalar
(P8, P9) istiyor.

**Önemli:** P1'in puan etkisi yüksek görünüyor çünkü topluluk boyutu 10 puan
ağırlığında ve şu anda 1/5'te. Bu, "kolay puan" değil, gerçek bir eksiklik:
depoya gelen bir geliştirici ne yapacağını, güvenlik açığını nereye bildireceğini
ve sürümler arasında neyin değiştiğini bilmiyor.

### 9.4 Öneri paketleri

**Paket A — "Görünür ve güvenilir" (1–1,5 hafta, maliyetsiz)**
P1 + P3 + P4 + P10. Çıktı: depo ve site profesyonel görünür; indirilen dosyanın
kökeni doğrulanabilir; kullanıcı yeni sürümü kaçırmaz. Kod değişikliği az,
etki geniş.

**Paket B — "Tam bir masaüstü uygulaması" (2–3 hafta)**
Paket A + P2 + P5 + P6. Çıktı: çift tıklama çalışır, ikinci dosya çalışan
pencereye düşer, paket yöneticisinden kurulur, ARM64'te çalışır. Bu, "ürün
gerçekten kurulabilir" eşiğidir.

**Paket C — "Güven ve deneyim" (4–6 hafta + bütçe)**
Paket B + P7 + P8 + P9. Çıktı: imzalı kurulum, yazım denetimi/hedef, erişilebilir
arayüz. Skor 88–92 bandına oturur.

**Yapılmaması gerekenler (bu aşamada):** yeni tema, yeni dil, yeni görsel efekt,
sekme mimarisi. Bunlar mevcut skoru artırmıyor; dağıtım borcunu büyütüyor.

---

## 10. 90 günlük plan ve çıkış kriterleri

### Sprint 0 — Hafta 1: Görünürlük ve köken
- Depo: konu etiketleri (`text-editor`, `writing`, `javafx`, `offline`,
  `privacy`, `desktop`), `homepage` = tanıtım sayfası.
- `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue/PR şablonları,
  `FUNDING.yml` (opsiyonel), `CHANGELOG.md`.
- Site: OG/Twitter meta, `canonical`, `sitemap.xml`, `JSON-LD SoftwareApplication`.
- `actions/attest-build-provenance` + CycloneDX SBOM yayın varlıklarına.

**Çıkış kriteri:** `gh attestation verify <dosya> --repo hyperpostulate/JTypeWriter`
başarılı; SBOM yayında; site bağlantısı sosyal önizlemede başlık+görsel
gösteriyor; depo sayfasında konu etiketleri ve site bağlantısı var.

### Sprint 1 — Hafta 2–3: Kurulabilirlik
- `--file-associations` (`.txt`, `.md`) + `.desktop` `MimeType`.
- Tek örnek IPC: ikinci çağrı dosyayı çalışan pencereye aktarsın; yol doğrulama
  ve eşzamanlılık testleri.
- `winget` manifestosu (ilk kanal); AppImage veya Flatpak.
- Opt-in güncelleme bildirimi.

**Çıkış kriteri:** Temiz Windows'ta `.txt` çift tıklaması uygulamayı açar;
uygulama açıkken ikinci `.txt` mevcut pencereye düşer; `winget install
JTypeWriter` çalışır; güncelleme bildirimi varsayılan kapalı ve tek istek.

### Sprint 2 — Hafta 4–6: Güven ve erişilebilirlik
- Windows kod imzalama altyapısı (sertifika varsa) / yoksa imzasızlık notu +
  SmartScreen yönergesi.
- Erişilebilirlik denetimi: ekran okuyucu, odak sırası, arayüz yakınlaştırma,
  yüksek kontrast; en az bir otomatik erişilebilirlik testi.
- Yazım denetimi ve kelime hedefi/seri (tek bir "yazma motivasyonu" dilimi).

**Çıkış kriteri:** SmartScreen uyarısı yok veya yayın notunda gerekçeli;
ekran okuyucuyla aç/kaydet/bul akışı tamamlanıyor; arayüz %150 ölçekte
kırpılmıyor.

### Sürekli — Ölçüm
- Aylık: indirme sayısı, issue sayısı, yıldız, sürüm temposu.
- Her sürümde: `verify-artifacts.sh` + `smoke-appimage.sh` + provenance.
- Üç ayda bir: skor tablosunun yeniden ölçümü.

---

## 11. Skoru gerçekten artırdığını nasıl doğrularız

| Girişim | Doğrulama | Başarısızlık sinyali |
|---|---|---|
| P1 | Depo API'sinde `topics` dolu, `homepage` dolu; OG hata ayıklayıcıda kart görünüyor; şablonlar depoda | Bağlantı hâlâ çıplak; katkı rehberi yok |
| P2 | Çift tıklama + ikinci örnek senaryosu paketlenmiş imajda elle test | Yalnızca CLI'da çalışıyor |
| P3 | `gh attestation verify` + SBOM dosyası yayında | Varlık var, kanıt yok |
| P4 | Ağ izinde tek istek; ayar kapalıyken sıfır istek | Açılışta istek |
| P5 | `winget install` temiz makinede; Flatpak/AppImage açılışı | Manifest düşük sürümde kalıyor |
| P7 | `signtool verify` / `dpkg-deb --info` imza alanı | Sertifika yok, not güncellenmemiş |
| P8 | Kelime hedefi ve seri oturumlar arası kalıcı | Yalnızca anlık sayaç |
| P9 | Ekran okuyucu akışı + %150 ölçek + yüksek kontrast | Kırpma/odak kaybı |

**Skor hedefi:** Paket A sonunda **74**, Paket B sonunda **82**, Paket C sonunda
**88–92**. Bu aralıklar tahmindir; ölçüm tablosu her üç ayda yenilenmeli.

---

## Ek A — Kanıt komutları

```bash
# Baseline
git log -1 --format='%h %ad %s' --date=short      # dde4fa2 2026-11-29 ...
git rev-list --count HEAD                          # 247
git tag --sort=creatordate                         # v1.0.0 … v1.1.7

# Kod ve test hacmi
find src/main/java -name '*.java' | wc -l          # 83
find src/test/java -name '*Test.java' | wc -l      # 75
find src/main/java -name '*.java' | xargs wc -l | tail -1   # 17185
find src/test/java -name '*.java' | xargs wc -l | tail -1   # 15891
grep -c '^[A-Za-z][A-Za-z0-9]*=' src/main/resources/messages.properties  # 193

# Test
mvn -o test
# → 728 test, 0 hata, 0 atlama

# Dağıtım boşlukları
grep -rn "file-associations\|MimeType" scripts/ .github/    # yok
grep -rni "signtool\|codesign\|gpg" scripts/ .github/ pom.xml  # yok
grep -rni "winget\|flatpak\|snap\|chocolatey\|scoop" scripts/ .github/  # yok
grep -rn "RUNTIME_MODULES" scripts/package.sh               # elle modül listesi
ls src/main/java/module-info.java                           # yok

# Depo hijyeni
ls SECURITY.md CONTRIBUTING.md CODE_OF_CONDUCT.md CHANGELOG.md  # yok
find .github -iname '*template*' -o -iname 'CODEOWNERS'          # yok
cat .github/dependabot.yml                                  # yalnızca github-actions

# GitHub API (13 Aralık 2026)
# repo: stars=2 forks=0 open_issues=0 topics=[] homepage=""
# releases: 12 sürüm, 72 varlık, toplam download_count=91
# contributors: hyperpostulate 243, dependabot[bot] 4
# issues (PR hariç): 0; pull requests: 4 (hepsi birleşmiş)

# Site
grep -in "og:\|twitter:\|canonical\|sitemap\|application/ld+json" site/index.html  # yok
```

## Ek B — Bu belgenin sınırları

- GitHub indirme sayıları yazarın kendi indirmelerini içerir; gerçek kullanıcı
  sayısı için alt sınır değil, üst sınırdır.
- Puan deltaları ve takvim tahminleri **mühendislik yargısıdır**, ölçüm değil.
  Ölçüm için Bölüm 11'deki doğrulama tablosu kullanılmalı.
- Kod imzalama bütçesi ve sertifika temini bu depodan doğrulanamaz; P7 bu
  yüzden "dış maliyet" olarak işaretlendi.
- Windows davranışı (SmartScreen, dosya ilişkilendirmesi) bu makinede
  çalıştırılmadı; iddialar betik ve yapılandırma taramasına dayanıyor.
- Test sayısı bu baseline'da `mvn -o test` ile doğrulandı; JavaFX toolkit'i
  başlatılmadı, yani UI davranışı kapsam dışı.
