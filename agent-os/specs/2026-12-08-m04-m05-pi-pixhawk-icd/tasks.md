# Görev Listesi: Pi ↔ Pixhawk haberleşme yöntemi ve ICD (m04 + m05) — ICD sürüm 1

- **Spec:** `spec.md` (bu klasör) · kaynak: `planning/requirements.md` · yol haritası maddeleri 4 ve 5 (`agent-os/product/roadmap.md`)
- **Tür:** ortak spec (çatı repo). Spec, test vektörlerinin asıl kopyası ve sonuç dokümanları bu klasörde durur (Ö20). **Kod yalnız `Vision/` ve `Autopilot/` içine yazılır**; her repoda ayrı branch (`ozellik/m04-m05-pi-pixhawk-icd`) ve ayrı PR açılır.
- **Alt repo kodu çatıyı okumaz (kural 7):** test vektörleri ve ICD sabitleri alt repoya **kopyalanır**, kopyanın başına ICD sürümü ve kaynağı yazılır.
- **Her grubun son alt görevi commit'tir (kural 10).** Commit mesajı: `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu N — <ne yapıldı>`. Commit'ten önce: doğru repoda mıyım (`git rev-parse --show-toplevel`), `main`'de değil miyim, dosyalar adıyla eklendi mi (`git add -A` yok). `.ulg`, log, CSV ölçüm çıktısı, video repoya girmez (kural 9). Push, amend, rebase kullanıcı istemeden yapılmaz.
- **Dil:** `terimler.md`'ye uyulur. Kişi için "hedef/target" yok; yeni adlarda askerî çağrışım yok.

## Kapsam özeti

| Bu spec'te yapılır | Bu spec'te yapılmaz (ilgili madde) |
|---|---|
| Test vektörleri dosyası TV1–TV14 (7.2) ve Vision'da pytest ile pakete-ve-geri sınaması | PX4'te `TAKIP_DRM` stream'i, kabul/ret mantığı ve **Autopilot GoogleTest sınaması** (m15/m16; gerekçe aşağıda) |
| Laptop doğrulaması: mavlink-router v4 kaynaktan derleme, sürüm sabitleme (Ö17), SITL "gönder–logla" (7.3, D4), D3'ün donanımsız maddeleri | Vision gönderici programının asıl uygulaması (m12), OSD (m24), kayıt (m26) |
| Ekip üyesi doğrulama paketi: router ayarı, servis dosyası, test göndericisi, TIMESYNC ölçüm programı, adım adım liste, sonuç formu (D1, D2, D3 donanım maddeleri, D14 Aşama 1) | Uçuş testleri, D14 Aşama 2, D6, D10, D12, D13 (m23) |
| Sonuçların `implementation/` klasörüne yazılması, spec'in güncel tutulması | Bölüm 9'daki uyarlamalar (m06, m10, m15, m24 dalları; `companion.md` güncellemesi repo sorumlusunda) |

**Autopilot GoogleTest neden m15'te (karar önerisi):** 7.2'deki Autopilot sınaması "paketten karara"dır; yani `KISI_BRG`'yi okuyup kabul/ret kodu üreten PX4 kodunu sınar. Bu kod `src/modules/auto_follow/` altında, Autopilot `ozellik/m15-takip-kodu` dalındadır ve `main`'de yoktur. Burada GoogleTest yazmak PX4 karar mantığını bu spec'te yazmak demektir; bu ise spec'in "Kapsam dışı" bölümüne aykırıdır (m15/m16). Bölüm 9'da m15 satırı "ortak test vektörleri" uyarlamasını zaten m15'e verir. Bu spec Autopilot'a yalnız vektör dosyasını ve her vektörün beklenen kodunu içeren bir **devir notu** bırakır (Görev grubu 9). Sonuç: yol haritası **madde 5'in doğrulaması** ("iki repoda da arayüz testleri geçer") m15'teki GoogleTest geçince tamamlanır; madde 4 bu spec'in laptop doğrulamasıyla tamamlanır.

## Önerilen dosya yerleri

| Ne | Yer | Gerekçe |
|---|---|---|
| Test vektörlerinin asıl kopyası | Çatı: `agent-os/specs/2026-12-08-m04-m05-pi-pixhawk-icd/test-vektorleri/icd-v1-test-vektorleri.yaml` | Ö20 |
| Vision'daki kopya | `Vision/tests/veri/icd_v1_test_vektorleri.yaml` (başında ICD sürümü, kaynak yolu, kopya tarihi) | Kural 7, 7.1 |
| ICD sabitleri ve paketleme/çözümleme | `Vision/src/vision/icd.py` | Test vektörleri ve test programları için gerekli en küçük parça; m12 göndericisi bunu kullanır **(repo sorumlusuna sorulacak, S1)** |
| Router ayarları, servis dosyası, kurulum betiği | `Vision/pi/mavlink-router/` (`main-sitl.conf`, `main-pi.conf`, `mavlink-router.service`, `kur.sh`, `README.md`) | Vision'daki mevcut kalıp `pi/insan-tespiti/`, `pi/kamera-kayit/`; Pi'ye yalnız Vision klonlanır (kural 7) |
| Test programları (gönderici, dinleyici, TIMESYNC ölçümü) | `Vision/src/vision/icd_dogrulama.py` (`python -m vision.icd_dogrulama gonder | dinle | zaman-olc`) | Laptop ve Pi'de aynı program; pymavlink 2.4.50 Vision'da sabit |
| Adım adım doğrulama listesi ve sonuç formu | Çatı: bu spec klasöründe `ekip-dogrulama/DOGRULAMA-LISTESI.md`, `ekip-dogrulama/SONUC-FORMU.md`; Vision `pi/mavlink-router/README.md` buraya değil, kendi kurulum adımlarına yer verir **(repo sorumlusuna sorulacak, S2)** | Doküman çatıda; ekip üyesi listeyi tarayıcıdan okur, komutları Pi'deki Vision klonunda çalıştırır |
| mavlink-router sürümü | `Autopilot/tez/env/VERSIONS.md`, `Vision/requirements/pi.txt` (pip dışı paketler yorum bloğu), `docs/02-ortak-yazilim-surumleri.md`, `agent-os/product/tech-stack.md` | Kural 4, Ö17 |
| Sonuçlar | `implementation/01-laptop-sitl-dogrulamasi.md`, `implementation/02-pi-pixhawk-dogrulamasi.md`, `implementation/03-autopilot-devir-notu.md` | 7.3, 7.4 |

Toplam: 10 görev grubu (0–9), 73 alt görev.

## Görev Listesi

### Hazırlık

#### Görev grubu 0: Branch'ler ve çalışma düzeni
**Repo:** Vision, Autopilot (çatı branch'i zaten var: `ozellik/m04-m05-pi-pixhawk-icd`)
**Bağımlılık:** yok

- [x] 0.0 Branch'leri hazırla
  - [x] 0.1 Her repoda durumu kontrol et: `git -C Vision status -sb`, `git -C Autopilot status -sb`. `main`'deyse commit atma; kullanıcıdan `ozellik/m04-m05-pi-pixhawk-icd` branch'ini açmasını iste (ya da onayıyla aç)
  - [x] 0.2 Autopilot'ta `tez/pin/verify_pin.sh --worktree` geçiyor; PX4 v1.17.0 kilidine bu spec'te dokunulmayacak (yalnız `tez/env/VERSIONS.md` değişir; izinli yol olduğunu `tez/pin/allowed-paths.txt`'ten kontrol et)
  - [x] 0.3 Vision'da `.venv` sabit sürümlerle kurulu (`requirements/laptop.txt`); `pytest -q` ve `ruff check .` başlangıçta yeşil

**Kabul ölçütleri:**
- Vision ve Autopilot'ta `ozellik/m04-m05-pi-pixhawk-icd` branch'i var; hiçbir repoda `main`'e commit atılmadı
- Başlangıç kontrolleri yeşil (sonradan çıkan hata bu spec'in değişikliğine aittir)

---

### Test vektörleri ve ICD kodu (madde 5)

#### Görev grubu 1: Test vektörleri dosyası (asıl kopya)
**Repo:** çatı (bu spec klasörü) · **Spec:** 3.2, 3.3, 4.2, 5.4, 6.1, 6.3, 7.1, 7.2 · **Karar:** Ö2, Ö3, Ö4, Ö12, Ö20
**Bağımlılık:** yok

- [x] 1.0 TV1–TV14'ü tam sayılarla yaz
  - [x] 1.1 Biçimi seç ve dosya başına gerekçesini yaz. Öneri: YAML (`.nan` ile NaN yazılabilir, yorum alır; PyYAML 6.0.3 Vision'da zaten sabit). Autopilot tarafı m15'te vektörleri C++ sabitlerine elle kopyalar (7.1: sabitler her repoda kendi kodunda)
  - [x] 1.2 Dosya başlığı: `icd_surum: 1`, kaynak spec yolu, tarih, "alt repolara kopyalanır, kopyaya ICD sürümü yazılır" notu
  - [x] 1.3 `KISI_BRG` vektörleri (TV1–TV12): her biri için 20 alanın hepsi (indeks 0–19, sayı ya da `.nan`), `name`, `array_id`, `time_usec`; ayrılmış 20–57 yazılmaz (0 kabul edilir)
  - [x] 1.4 PX4 kararı için bağlam alanları: "PX4 şimdi" [µs], varış zamanı [µs], önceki kabul edilen `oturum_no`/`sira_no`, `AF_NORM_TOL = 0,1`, zaman aşımı 0,5 s. TV5, TV6, TV7 iki mesajlık dizi olarak yazılır (önceki + yeni)
  - [x] 1.5 Beklenen sonuçlar: `kontrol_sonuc` kodu (6.3 sırasıyla), kabulde `gecikme_yontem` (TV1 → 2, TV4 → 1), paket boyutu (TV1: 112 bayt; TV13: 124 bayt), TV12 bölme/birleştirme (12 345,678901 s → 12345 / 678901)
  - [x] 1.6 `TAKIP_DRM` vektörleri (TV13, TV14): 23 alanın hepsi; TV14'te indeks 14–22 NaN, `son_oturum_no = 0`; beklenen: Pi tarafı çözümleme ve "veri yok"
  - [x] 1.7 Elle kontrol tablosu (dosyanın sonunda yorum olarak): her vektörde normlar (TV1: 0,8² + 0,6² = 1; TV10: norm 1,2), çekim zamanı ile "PX4 şimdi" arasındaki fark, sıra farkı (TV5: (0 − 16 777 215) mod 2²⁴ = 1). Vektör, kontrol sırasında yalnız **bir** kontrolü bozacak şekilde seçilir (ör. TV11 yaş 600 ms ama diğer her şey geçerli)
  - [x] 1.8 Gözden geçirme: her TV, 7.2 tablosundaki satırla birebir aynı mı; adlar `terimler.md`'ye uygun mu
  - [x] 1.9 Commit (çatı): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 1 — test vektörleri TV1–TV14`

**Kabul ölçütleri:**
- 14 vektörün hepsi dosyada, her alanı açık değerli (boş yer yok); beklenen kod 7.2 ile aynı
- Elle kontrol tablosu her vektörün neden o kodu aldığını gösteriyor
- Dosya küçük metin dosyası; kod yok (çatıda kod olmaz)

#### Görev grubu 2: Vision'da ICD sabitleri, paketleme/çözümleme ve pakete-ve-geri sınaması
**Repo:** Vision · **Spec:** 2.3, 2.4, 3.1–3.3, 4.2, 4.3 (çözüm parça 4), 7.1, 7.2 · **Karar:** Ö2, Ö3, Ö7, Ö11, Ö12, Ö20
**Bağımlılık:** Görev grubu 1

- [x] 2.0 ICD modülünü ve testlerini tamamla
  - [x] 2.1 En fazla 8 odaklı test yaz: `tests/test_icd.py` (parametreli TV testi tek test sayılır)
    - TV1–TV12: alanlar → `DEBUG_FLOAT_ARRAY` → bayt → geri; NaN'lar NaN, sayılar float32 eşit
    - TV1 paketi 112 bayt, TV13 paketi 124 bayt (MAVLink 2 sondaki sıfır kırpması dahil)
    - TV12: çekim zamanı bölme ve birleştirme hatasız
    - TV13 çözülüyor; TV14 "veri yok" olarak çözülüyor (indeks 14–22 → `None`)
    - Süzgeç: kaynak 1/191 olan ya da `name = KISI_BRG` / `array_id = 1` olan 350 kimlikli mesaj `TAKIP_DRM` sayılmıyor (yankı, 4.3); `icd_surum = 2` olan `TAKIP_DRM` kullanılmıyor ve bu görünür (7.1)
    - Vektör kopyasının başındaki ICD sürümü modüldeki sürüm sabitiyle aynı
  - [x] 2.2 Vektör kopyası: `tests/veri/icd_v1_test_vektorleri.yaml` (asıl kopyadan birebir; başta ICD sürümü, kaynak, kopya tarihi)
  - [x] 2.3 `src/vision/icd.py`: sabitler (sürüm, iki mesajın alan indeksleri, `name`/`array_id`, UDP uçları 14601–14604, compid 191/157/155/25, zaman aşımları 0,5 s / 1,0 s / 0,2 s / 500 ms), her sabit bloğunun yanında `# ICD sürüm 1` yorumu
  - [x] 2.4 Paketleme: `KISI_BRG` alanlarından mesaj üretme (`name` en fazla 9 karakter, ayrılmış alanlar 0), çekim zamanını bölme/birleştirme (3.2 Ö3). Çözümleme: `TAKIP_DRM` (kaynak 1/1 + ad + `array_id` + sürüm süzgeci, NaN → "veri yok")
    - pymavlink 2.4.50; MAVLink 2 için `pymavlink.dialects.v20.common` doğrudan kullanılır (ortam değişkenine bağlı kalınmaz)
    - Vision'ın kendi ön doğrulaması (göndermeden önce kutu sırası vb.) m12'nin işidir; burada yazılmaz
  - [x] 2.5 Ad kontrolü: yeni adlarda "hedef/target/los" yok (`terimler.md`); docstring'lerde ICD sürümü ve spec yolu (yalnız metin olarak, dosya okunmaz)
  - [x] 2.6 Yalnız bu testleri çalıştır: `pytest -q tests/test_icd.py`; ardından `ruff check .` ve `ruff format --check .`
  - [x] 2.7 Commit (Vision): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 2 — ICD sabitleri, paketleme ve test vektörleri`

**Kabul ölçütleri:**
- `tests/test_icd.py` geçiyor (Python 3.12; CI'da 3.12 ve 3.13)
- TV1 112 bayt, TV13 124 bayt; TV12 birleştirme hatasız
- Yankı ve sürüm süzgeci testle gösterildi
- Vision kodu çatıdaki hiçbir dosyayı okumuyor (`../` yok)

---

### mavlink-router (madde 4, D3, Ö17)

#### Görev grubu 3: mavlink-router v4'ü laptopta derleme ve sürümü sabitleme
**Repo:** Autopilot (`tez/env/VERSIONS.md`), Vision (`requirements/pi.txt`), çatı (`docs/02-ortak-yazilim-surumleri.md`, `agent-os/product/tech-stack.md`) · **Spec:** 7.4 · **Karar:** Ö17 · **Doğrulama:** D3 (derleme kısmı, laptop)
**Bağımlılık:** Görev grubu 0

- [x] 3.0 Etiketi doğrula, derle, sürümü dört yere yaz
  - [x] 3.1 Etiketi kontrol et: https://github.com/mavlink-router/mavlink-router/releases ve `git ls-remote --tags` ile `v4` etiketinin commit özetini al; adres ve tarih sonuç dokümanına yazılır
  - [x] 3.2 Derleme bağımlılıklarını belirle (proje README'si; meson, ninja, pkg-config, g++ ve mavlink alt modülü) ve laptopta apt'den gelen sürümlerini oku (`dpkg-query -W`). Bunlar da yeni araçtır: sürümleriyle `VERSIONS.md`'ye yazılmadan kullanılmaz (kural 4)
  - [x] 3.3 Kaynağı repo dışında bir klasöre al (`git clone --branch v4 --recurse-submodules`), derle ve kur; `mavlink-routerd --version` çıktısını kaydet. Derleme klasörü hiçbir repoya girmez
  - [x] 3.4 Sürümü yaz (kural 4; birbirine bağlantı veren üç ayrı PR, aynı anda birleştirilir; çatı PR'ı = bu spec'in PR'ı):
    - `Autopilot/tez/env/VERSIONS.md`: mavlink-router v4 + commit özeti + "kaynaktan derleme" + derleme bağımlılıklarının sürümleri; "Sürüm kontrolü" bölümüne `mavlink-routerd --version`
    - `Vision/requirements/pi.txt`: pip dışı paketler yorum bloğuna mavlink-router v4 (Pi'de kaynaktan derlenir; Trixie sürümleri Görev grubu 8'de eklenir)
    - `docs/02-ortak-yazilim-surumleri.md`: ekip özeti satırı (sade dil)
    - `agent-os/product/tech-stack.md`: Bölüm 6'ya mavlink-router satırı **(S4: ürün planını yalnız repo sorumlusu günceller; değişiklik hazırlanır, onayı ona bırakılır)**
  - [x] 3.5 Kontrol: dört dosyada sürüm ve commit özeti aynı; Autopilot'ta `tez/pin/verify_pin.sh --worktree` hâlâ geçiyor
  - [x] 3.6 Commit (her repoda ayrı): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 3 — mavlink-router v4 sürümü`

**Kabul ölçütleri:**
- `mavlink-routerd --version` laptopta v4 etiketini/commit'ini gösteriyor
- Sürüm dört dosyada aynı; derleme bağımlılıkları sürümleriyle yazılı
- PX4 kilit kontrolü geçiyor; kilitli PX4 dosyası değişmedi

#### Görev grubu 4: Router ayar dosyaları, servis dosyası ve kurulum betiği
**Repo:** Vision (`pi/mavlink-router/`) · **Spec:** 2.1–2.4, 6.4, 6.5, 6.6, 7.4 · **Karar:** Ö7, Ö16, Ö17 · **Doğrulama:** D3 (ayar yazımı)
**Bağımlılık:** Görev grubu 3 (seçilen sürümün ayar sözdizimi), Görev grubu 2 (sabitler)

- [x] 4.0 Pi ve SITL için router dosyalarını hazırla
  - [x] 4.1 En fazla 6 odaklı test yaz: `tests/test_mavlink_router_dosyalari.py` (mevcut `tests/test_servis_dosyalari.py` kalıbı: dosya `configparser` ile okunur, gerçek systemd/router çalıştırılmaz)
    - İki ayar dosyasında program uçları 127.0.0.1:14601–14604 ve bu değerler `vision.icd` sabitleriyle aynı
    - Pi ayarında PX4 ucu `/dev/ttyAMA0`, 921600, akış kontrolü yok; SITL ayarında PX4 ucu UDP 14540
    - PX4 ucunun çıkış süzgecindeki mesaj kimlikleri 6.6 serbest listesiyle aynı: `HEARTBEAT` 0, `PARAM_REQUEST_READ` 20, `COMMAND_LONG` 76, `TIMESYNC` 111, `DEBUG_FLOAT_ARRAY` 350
    - Servis dosyasında otomatik yeniden başlama var; `kur.sh` `bash -n` ile hatasız ve `v4` etiketini kullanıyor
  - [x] 4.2 `main-sitl.conf` ve `main-pi.conf`: v4 belgesindeki sözdizimiyle (ayar adları sürümden okunur, tahmin edilmez). Router program uçlarına **kendisi gönderir** (sabit adres/port), program o portta dinler (2.3). Ayar adının v4'te olup olmadığı belirsizse not düşülür, Görev grubu 6'da denenir
  - [x] 4.3 Çıkış süzgeci (Ö16): v4'te mesaj kimliğine göre çıkış süzgeci varsa PX4 ucuna yazılır. Bilinen sınır yoruma yazılır: süzgeç mesaj **kimliğine** bakar; `COMMAND_LONG` içindeki komut türünü (mod değiştirme, arm) ayıramaz, bu kural programlarda kalır
  - [x] 4.4 `mavlink-router.service`: `Restart=` ve `RestartSec=` ile otomatik yeniden başlama, seri port izni (dialout). **Sistem servisi mi kullanıcı servisi mi (S3)**: Vision'daki diğer servisler kullanıcı servisi; kullanıcı servisi oturum açılmadan başlamaz (`loginctl enable-linger` gerekir). Öneri: sistem servisi; karar repo sorumlusunda
  - [x] 4.5 `kur.sh`: Trixie'de apt bağımlılıkları (sürümleri ekrana yazar), `v4` etiketini klonlama ve derleme, ayar dosyasını `/etc/mavlink-router/` altına kopyalama, servisi etkinleştirme. Kurulum betiği ne yaptığını her adımda sade Türkçe yazar
  - [x] 4.6 `README.md`: dosyaların ne işe yaradığı, SITL ve Pi farkı (yalnız PX4 ucu), kurulum komutları (sade dil, ekip git'e yeni başlıyor)
  - [x] 4.7 Yalnız bu testleri çalıştır: `pytest -q tests/test_mavlink_router_dosyalari.py`; `ruff check .`
  - [x] 4.8 Commit (Vision): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 4 — mavlink-router ayar ve servis dosyaları`

**Kabul ölçütleri:**
- Testler geçiyor; ayar dosyaları Bölüm 2.3 uç tablosuyla ve 6.6 serbest listesiyle birebir aynı
- Pi ve SITL ayarları arasındaki tek fark PX4 ucu
- Servis dosyası otomatik yeniden başlamayı içeriyor; S3 kararı dosyanın başında yazılı

#### Görev grubu 5: Test programları (gönderici, dinleyici, TIMESYNC ölçümü)
**Repo:** Vision (`src/vision/icd_dogrulama.py`) · **Spec:** 2.2 (kural 3, 4), 2.4, 4.1 (HEARTBEAT, `SET_MESSAGE_INTERVAL`), 4.3, 5.2, 5.4 (Aşama 1), 6.4 · **Karar:** Ö3, Ö10, Ö11, Ö13 · **Doğrulama:** D3, D4, D14
**Bağımlılık:** Görev grubu 2

- [x] 5.0 Laptop ve Pi'de aynı çalışan test programını yaz
  - [x] 5.1 En fazla 6 odaklı test yaz: `tests/test_icd_dogrulama.py` (bağlantı taklit edilir, ağ/seri port yok)
    - Gidiş-dönüş istatistiği: bilinen listede ortanca, %95'lik değer, en büyük doğru; +0,9 ms iletim farkı (82 × 10 / 921 600 s) eklenmiş hat gecikmesi tahmini doğru
    - TIMESYNC cevabı yalnız kaynak 1/1 **ve** `ts1` programın gönderdiği değerse sayılıyor
    - `gonder` alt komutu TV1'i her mesajda `sira_no` 1 artırarak üretiyor; `oturum_no` 1 … 16 777 215 aralığında
    - Dinleyici, kaynağa ve `name`'e göre ayırıyor: kaynak 1/1 `KISI_BRG` = yankı, kaynak 1/191 `KISI_BRG` = uçlar arası iletim
  - [x] 5.2 `gonder`: compid 191, tür 18 heartbeat 1 Hz; TV1 10 Hz (vektör dosyasından değil, `vision.icd` ile üretilir; çalışırken çatıyı okumaz); gönderilen mesaj sayısını sonda yazar. Seçenekler:
    - `--yanki-kapat`: `SET_MESSAGE_INTERVAL(350, −1)`, `COMMAND_ACK` bekler, en fazla 3 yineleme (6.4 adım 4)
    - `--heartbeat-istegi`: `SET_MESSAGE_INTERVAL(0, 200 000 µs)` gönderir, gelen `COMMAND_ACK` sonucunu yazar (Ö10: reddedilmesi beklenir)
    - `--baglanti` (varsayılan `udpin:127.0.0.1:14601`), `--sure`
  - [x] 5.3 `dinle`: verilen uçta (14602, 14603 ya da 14604) gelen mesajları kaynak sysid/compid + mesaj kimliği + (350 için) `name`/`array_id` bazında sayar, saniyedeki hızı ve en uzun boşluğu yazar; `--sure` sonunda özet. 30 dakikalık kararlılık testi bu alt komutla yapılır
  - [x] 5.4 `zaman-olc` (D14 Aşama 1): 10 Hz TIMESYNC sorusu (`tc1 = 0`, `ts1` = Pi tekdüze saati [ns]), varsayılan 600 s; her cevabın gidiş-dönüşü; sonda ortanca / %95 / en büyük, kaybolan cevap sayısı ve hat gecikmesi ≈ gidiş-dönüş / 2 + 0,9 ms. Ham ölçümler repo dışındaki bir klasöre CSV olarak yazılır (kural 9). PX4'ün kendi sorularına cevap vermez (ölçümü yalnız kendi sorusu belirler; davranış dosyada yorumla açıklanır)
  - [x] 5.5 Kural 3 ve 4 notu: `gonder` ve `zaman-olc` gönderici rolündedir, 14601'i kullanır ve **aynı anda çalıştırılmaz**; README ve programın yardım metninde yazılı
  - [x] 5.6 Yalnız bu testleri çalıştır: `pytest -q tests/test_icd_dogrulama.py`; `ruff check .`, `ruff format --check .`
  - [x] 5.7 Commit (Vision): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 5 — ICD test programları`

**Kabul ölçütleri:**
- Testler donanımsız geçiyor
- Üç alt komut `--help` ile sade Türkçe açıklama veriyor
- Program 6.6 izin listesinin dışında hiçbir mesaj göndermiyor (yalnız `HEARTBEAT`, `TIMESYNC`, `KISI_BRG`, `SET_MESSAGE_INTERVAL`)

---

### Laptop doğrulaması (madde 4)

#### Görev grubu 6: Gazebo Harmonic SITL ile "gönder–logla" ve D3'ün donanımsız maddeleri
**Repo:** çatı (`implementation/01-laptop-sitl-dogrulamasi.md`); kod değişmez · **Spec:** 2.3, 4.1, 4.3, 6.6, 7.3, 7.4 · **Karar:** Ö10, Ö11, Ö16, Ö17, Ö19 · **Doğrulama:** D3 (laptop), D4
**Bağımlılık:** Görev grupları 3, 4, 5

Bu grup kod yazmaz; kabul ölçütü 7.3'teki "görülecekler"dir. Her adımda kullanılan komut ve gerçek çıktı sonuç dokümanına yazılır.

- [x] 6.0 SITL'de doğrula ve sonucu yaz
  - [x] 6.1 Düzen: Autopilot `main` (v1.17.0) ile `make px4_sitl gz_x500`; router `main-sitl.conf` ile; Vision `.venv`. Kullanılan Autopilot ve Vision commit'leri not edilir
  - [x] 6.2 Kayıt ayarı (Ö19): pxh'de `param set SDLOG_PROFILE 163`; logger profili açılışta okuduğu için SITL yeniden başlatılır. SITL varsayılanı `SDLOG_MODE = 1` (açılıştan disarm'a kadar kayıt; `init.d-posix/rcS:180`); arm gerekmez
  - [x] 6.3 (d) yankı, önce: `gonder` 14601'den TV1 10 Hz, `dinle` 14604'te → kaynak 1/1 `KISI_BRG` geri geliyor (yaklaşık 10 Hz)
  - [x] 6.4 (d) yankı, sonra: `gonder --yanki-kapat` → `COMMAND_ACK` kabul; `dinle` kaynak 1/1 `KISI_BRG` görmüyor. `TAKIP_DRM`'nin 10 Hz sürdüğü kısmı m15'tedir (stream henüz yok); sonuçta "m15'e kaldı" diye yazılır
  - [x] 6.5 (a) pxh'de `listener debug_array`: `name = KISI_BRG`, `id = 1`, değerler TV1 ile aynı
  - [x] 6.6 (e) HEARTBEAT: `gonder --heartbeat-istegi` → `COMMAND_ACK` ret (sonuç kodu yazılır); pxh'de `mavlink stream -u 14580 -s HEARTBEAT -r 5` → `dinle` 14604'te kaynak 1/1 HEARTBEAT ≈ 5 Hz; `mavlink status streams` çıktısı eklenir
  - [x] 6.7 (b), (c) ULog: SITL kapatılır; `.venv-tez` içindeki pyulog 1.2.4 ile (`ulog_info`, `ulog2csv -m debug_array`) `debug_array` kayıtları ve sayısı; `gonder`'in yazdığı sayıyla karşılaştırma (kayıp varsa sayısı ve olası nedeni). `.ulg` ve CSV repoya girmez; yalnız sayılar ve kısa alıntı yazılır
  - [x] 6.8 D3, uçlar arası iletim: `dinle` 14602'de kaynak 1/191 `KISI_BRG` görünüyor mu (OSD'nin router üzerinden okuması, 2.4). Görünmüyorsa ayar değişikliği denenir ve sonuç yazılır
  - [x] 6.9 D3, bir program kapalıyken diğerleri: 14602 ve 14603'te dinleyici yokken / kapatılıp açılırken `gonder` ve 14604'teki `dinle` kesintisiz (en uzun boşluk değeri yazılır)
  - [x] 6.10 D3, çıkış süzgeci: 14604'ten izinsiz bir mesaj gönderilir (ör. zararsız bir parametre için `PARAM_SET` ve `SYSTEM_TIME`); PX4 tarafında etkisi yok (parametre değeri değişmedi). Süzgeç v4'te yoksa ya da çalışmıyorsa bu yazılır; kural programlarda kalır (6.6)
  - [x] 6.11 D3, router yeniden başlama (6.5 son satır): router durdurulup başlatılır; `dinle` ve `gonder` yeniden başlatılmadan veri akışı geri geliyor
  - [x] 6.12 Temizlik: SITL parametre dosyası (`build/px4_sitl_default/rootfs/parameters*.bson`) sıfırlanır (test-writing standardı)
  - [x] 6.13 `implementation/01-laptop-sitl-dogrulamasi.md`: düzen, sürümler, commit'ler, (a)–(e) ve D3 maddeleri için komut / görülen / sonuç (geçti, kaldı, m15'e kaldı), karşılaşılan sorunlar
  - [x] 6.14 Uyumlu sürüm etiketi (kural 6): kullanılan Autopilot ve Vision commit'leri aynı adlı `tez-*` etiketiyle işaretlenir (ör. `tez-icd-sitl-1`), etiket notuna ICD sürüm 1 yazılır (7.1). **Etiketi açmak ve göndermek repo sorumlusunun onayıyla (S6)**
  - [x] 6.15 Commit (çatı): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 6 — laptop SITL doğrulaması`

**Kabul ölçütleri (7.3 görülecekler):**
- (a) `debug_array`'de `KISI_BRG`, kimlik 1 ve TV1 değerleri
- (b) ULog'da aynı kayıtlar (`SDLOG_PROFILE` = 163)
- (c) gönderilen / alınan sayıları yazılı
- (d) yankı istekten önce geliyor, sonra gelmiyor
- (e) HEARTBEAT isteği reddediliyor; `mavlink stream` ile 5 Hz (D4'ün SITL kısmı)
- D3 donanımsız maddeler (uçlar arası iletim, bir program kapalıyken diğerleri, çıkış süzgeci, router yeniden başlama) için geçti/kaldı ve kanıt yazılı
- Hiçbir `.ulg`, CSV ya da log repoya girmedi

---

### Ekip üyesi doğrulaması (Pi 5 + Pixhawk 6C)

#### Görev grubu 7: Ekip üyesi doğrulama paketi
**Repo:** çatı (`ekip-dogrulama/`); Vision dosyaları Görev grupları 4–5'ten · **Spec:** 1.1, 1.2, 5.4 (Aşama 1), 7.4 · **Doğrulama:** D1, D2, D3 (donanım), D14 Aşama 1
**Bağımlılık:** Görev grubu 6 (komutlar laptopta denenmiş olmalı)

Okuyucu git'e ve Pixhawk'a yeni başlayan bir ekip üyesidir: her adım tek iş, komut kopyalanabilir, beklenen çıktı örnekli.

- [x] 7.0 Ekip üyesinin yalnız deneyeceği paketi hazırla
  - [x] 7.1 Kaynak araştırması: Pi 5'te GPIO 14/15 UART'ı, `config.txt` ayarı ve seri konsolun kapatılması (https://www.raspberrypi.com/documentation/computers/configuration.html ve ilgili sayfalar); PX4 Pi rehberi (https://docs.px4.io/v1.17/en/companion_computer/pixhawk_rpi); Holybro Pixhawk 6C TELEM2 pin şeması. Adresler ve sürümler listeye yazılır; bulunamayan bilgi "doğrulanacak" kalır, tahmin kesin gibi yazılmaz
  - [x] 7.2 `DOGRULAMA-LISTESI.md` bölümleri; her adımda **Komut**, **Beklenen çıktı**, **Olmazsa ne yapılır**:
    - Hazırlık ve güvenlik: pervaneler takılı değil; TELEM2 pin 1 (5 V) Pi'ye **bağlanmaz**; Pi kendi beslemesinden; Vision klonunun commit'i yazılır
    - D1: Pi 5 UART ayarı, yeniden başlatma, `/dev/ttyAMA0` (`/dev/serial0`) görünüyor; Pixhawk bağlamadan önce TX–RX köprü kablosuyla 921600 baud geri döngü denemesi
    - D2: TELEM2 pin sırasının Holybro şemasıyla karşılaştırılması (pin 2 → Pi pin 10, pin 3 → Pi pin 8, pin 6 → Pi pin 6); fotoğraf forma eklenir (repoya değil)
    - PX4 ayarı (yalnız bu deneme için, QGC ile): Bölüm 1.2 parametreleri; denemeden sonra eski değerlere dönülüp dönülmediği forma yazılır (araca kalıcı uygulama m16/m23'tedir) **(S5)**
    - D3 donanım: `kur.sh` ile Trixie'de derleme ve kurulum (çıktıdaki paket sürümleri forma), `systemctl status`, `mavlink-routerd --version`; servisi `kill -9` ile öldürüp kendiliğinden yeniden başladığını görme; `dinle` ile seri hattan PX4 mesajları; `gonder --yanki-kapat` ile TV1 10 Hz, QGC'de (TELEM1/USB) ya da MAVLink konsolunda `listener debug_array`; 30 dakika kesintisiz `dinle` (en uzun boşluk, toplam sayı)
    - D14 Aşama 1: `gonder` durdurulur, `zaman-olc --sure 600`; ortanca / %95 / en büyük ve +0,9 ms'li hat gecikmesi forma
    - Bitiş: ham CSV ve loglar repoya **eklenmez**; yalnız form doldurulur
  - [x] 7.3 `SONUC-FORMU.md`: doldurulacak alanlar — tarih, kişi, Pi OS imajı ve çekirdek, Vision commit'i, mavlink-router sürümü ve apt bağımlılık sürümleri, `config.txt` satırları, her adım için geçti/kaldı + not, 30 dk sonuçları, D14 sayıları, karşılaşılan sorunlar. Form PR ile değil, repo sorumlusuna gönderilerek de teslim edilebilir (ekip git'e yeni başlıyor)
  - [x] 7.4 Kuru deneme: listedeki her komut laptopta SITL karşılığıyla (seri uç yerine UDP 14540) denenir; yazım ve yol hataları düzeltilir. Denenemeyen (yalnız Pi'ye özgü) adımlar listede işaretlenir
  - [x] 7.5 Sade dil ve ad kontrolü (`terimler.md`); `docs/01-ekip-rehberi.md`'de yeni bir iş akışı adımı gerekiyorsa (ör. "doğrulama paketi nasıl alınır") eklenir
  - [x] 7.6 Commit (çatı): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 7 — ekip üyesi doğrulama paketi`

**Kabul ölçütleri:**
- Paket; router ayarı, servis dosyası, test göndericisi, TIMESYNC ölçüm programı (Vision'da), doğrulama listesi ve sonuç formunu (çatıda) içeriyor
- D1, D2, D3 donanım maddeleri ve D14 Aşama 1'in her biri listede en az bir adıma ve formda bir alana karşılık geliyor
- Her adımda komut, beklenen çıktı ve "olmazsa ne yapılır" var
- Laptopta denenebilen her komut denendi

#### Görev grubu 8: Ekip üyesi sonuçlarının işlenmesi
**Repo:** çatı (`implementation/02-pi-pixhawk-dogrulamasi.md`, `spec.md`); gerekirse Autopilot `VERSIONS.md` ve Vision `requirements/pi.txt` · **Spec:** 1.1, 5.4, 7.4, 11 · **Doğrulama:** D1, D2, D3, D14
**Bağımlılık:** Görev grubu 7 + ekip üyesinin doldurduğu form (zamanı ekip üyesine bağlı; Görev grubu 9'un spec dışı kısımları beklemeden yapılabilir)

- [ ] 8.0 Sonuçları yaz ve spec'i güncelle
  - [ ] 8.1 `implementation/02-pi-pixhawk-dogrulamasi.md`: formdaki bilgiler, adım adım geçti/kaldı, D14 sayıları (ortanca / %95 / en büyük; +0,9 ms'li hat gecikmesi)
  - [ ] 8.2 Spec güncellemesi: 1.1'e Pi 5 `config.txt` ayarı (D1) ve doğrulanan pin sırası (D2); 5.4 Aşama 1'e ölçülen değerler; 7.4'e Trixie sonucu (D3)
  - [ ] 8.3 Trixie'de kullanılan derleme bağımlılığı sürümleri `Autopilot/tez/env/VERSIONS.md` ve `Vision/requirements/pi.txt`'ye (kural 4; laptop sürümlerinden farklıysa ikisi de yazılır)
  - [ ] 8.4 Bir madde kaldıysa: neden ve seçenekler repo sorumlusuna sunulur; router Pi'de kurulamaz ya da kararsızsa yedek plan B (pyserial 3.5 + UDP köprüsü, 7.4) kararı repo sorumlusundadır ve yeni bir görev olarak eklenir
  - [ ] 8.5 Commit (her değişen repoda ayrı): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 8 — Pi 5 + Pixhawk 6C doğrulama sonuçları`

**Kabul ölçütleri:**
- D1, D2, D3 (donanım), D14 Aşama 1 için sonuç ve kanıt `implementation/`'da
- Spec'teki "doğrulanacak" ifadeleri sonuçla değiştirildi ya da neden açık kaldığı yazıldı
- Pi tarafı sürümleri sürüm dosyalarında

---

### Kapanış

#### Görev grubu 9: Test gözden geçirme, Autopilot devir notu ve spec'in kapanışı
**Repo:** Vision (yalnız gerekirse ek test), çatı (`spec.md`, `implementation/03-autopilot-devir-notu.md`) · **Spec:** 7.2, 9, 11, 12.1
**Bağımlılık:** Görev grupları 1–6 (8'in sonuçları gelince 9.5 yinelenir)

- [ ] 9.0 Testleri gözden geçir ve spec'i kapat
  - [x] 9.1 Görev grupları 2, 4, 5'teki testleri gözden geçir (toplam en fazla 20); yalnız bu spec'in kritik boşlukları için **en fazla 4** ek test yaz (ör. TV dosyasındaki her vektörün bir testte kullanıldığının kontrolü)
  - [ ] 9.2 Yalnız bu spec'in testlerini çalıştır: `pytest -q tests/test_icd.py tests/test_mavlink_router_dosyalari.py tests/test_icd_dogrulama.py`; Vision PR'ında CI (3.12 ve 3.13) yeşil
  - [x] 9.3 `implementation/03-autopilot-devir-notu.md`: m15'e devredilenler — vektör dosyasının yolu ve kopyalama kuralı (başa ICD sürümü), her TV'nin beklenen `kontrol_sonuc` ve `gecikme_yontem` değeri, GoogleTest'in "paketten karara" kapsamı, D4'ün `TAKIP_DRM` kısmı, D5 ve D11. Not: madde 5'in doğrulaması bu testler geçince tamamlanır
  - [x] 9.4 Spec güncellemesi: Bölüm 11'de D3, D4, D14 (Aşama 1) durumu; 7.3 ve 7.4'e sonuç dokümanlarının bağlantısı; mavlink-router sürümünün "Öneri"den "Kesin"e geçtiği; ICD sürümü değişmediği (yalnız içerik değişirse sürüm artar, 7.1)
  - [x] 9.5 İlgili maddeler için not listesi (görev değil): m15 (GoogleTest, stream, D4'ün kalanı, D5, D11), m12 (gönderici `vision.icd`'yi kullanır), m16/m23 (HEARTBEAT 5 Hz `extras.txt`, D6, D10, D12, D13, D14 Aşama 2), Bölüm 9 uyarlamaları (özellikle `companion.md`'deki `udp:127.0.0.1:14540` satırı artık router uçlarıyla çelişiyor; repo sorumlusu)
  - [x] 9.6 Yol haritası: madde 4'ün işaretlenmesi önerisi (laptop doğrulaması geçtiyse) ve madde 5'in m15'i beklediği notu; `roadmap.md`'yi yalnız repo sorumlusu günceller
  - [x] 9.7 Commit (her değişen repoda ayrı): `2026-12-08-m04-m05-pi-pixhawk-icd: Görev grubu 9 — test gözden geçirme ve spec kapanışı`

**Kabul ölçütleri:**
- Bu spec'in Vision testleri geçiyor; en fazla 4 ek test
- Autopilot devir notu m15'in GoogleTest'i yazması için yeterli (her TV'nin beklenen kodu var)
- Spec, `implementation/` sonuçlarıyla tutarlı; açık kalan her D maddesinin hangi maddede kapanacağı yazılı

## Uygulama durumu (2026-12-13)

- **Bitti:** Görev grupları 0–7 ve 9 (9.2 hariç). Commit'ler her repoda `ozellik/m04-m05-pi-pixhawk-icd` dalında; hiçbir şey gönderilmedi (push yok).
- **Bekliyor:** Görev grubu 8 (ekip üyesinin sonuç formu) · 9.2 (CI: PR'lar açılınca) · `tez-icd-sitl-1` etiketlerinin gönderilmesi (S6) · `tech-stack.md` satırının onayı (S4).
- Sonuçlar: `implementation/01-laptop-sitl-dogrulamasi.md`, `implementation/03-autopilot-devir-notu.md`.

## Uygulama sırası

| Sıra | Grup | Repo | Not |
|---|---|---|---|
| 1 | 0 Hazırlık | Vision, Autopilot | Branch'ler |
| 2 | 1 Test vektörleri | çatı | 3 ile paralel yapılabilir |
| 2 | 3 mavlink-router derleme + sürüm | Autopilot, Vision, çatı | 1 ile paralel |
| 3 | 2 ICD modülü + pytest | Vision | 1'e bağlı |
| 4 | 4 Router dosyaları | Vision | 2 ve 3'e bağlı |
| 4 | 5 Test programları | Vision | 2'ye bağlı; 4 ile paralel |
| 5 | 6 Laptop SITL doğrulaması | çatı | 3, 4, 5'e bağlı |
| 6 | 7 Ekip üyesi paketi | çatı | 6'ya bağlı |
| 7 | 9 Kapanış | Vision, çatı | 1–6'ya bağlı |
| 8 | 8 Ekip sonuçları | çatı (+ sürüm dosyaları) | Ekip üyesinin formuna bağlı; gelince 9.4 yinelenir |

## Repo sorumlusunun kararları (2026-12-13)

Repo sorumlusu S1–S7 önerilerinin hepsini onayladı.

| # | Karar | İlgili görev |
|---|---|---|
| S1 | ICD sabitleri ve paketleme/çözümleme bu spec'te `Vision/src/vision/icd.py` olarak yazılır; m12 kullanır | 2 |
| S2 | Doğrulama listesi ve sonuç formu çatıda (`ekip-dogrulama/`); Vision README'si yalnız kurulumu anlatır | 7 |
| S3 | mavlink-router **sistem servisi**dir (Pi açılınca oturum açılmadan başlar) | 4 |
| S4 | Her repoda bir PR, açıklamalarında birbirine bağlantı; üçü birlikte birleştirilir. `tech-stack.md` değişikliği çatı PR'ında hazırlanır, onayı repo sorumlusundadır | 3 |
| S5 | Ekip üyesi Bölüm 1.2 parametrelerini yalnız deneme için ayarlar; listede eski değerlere dönme adımı olur | 7 |
| S6 | Laptop SITL doğrulaması için iki repoda `tez-icd-sitl-1` etiketi açılır (göndermek repo sorumlusunun onayıyla) | 6 |
| S7 | Autopilot GoogleTest m15'te yazılır; madde 5 m15 testleri geçince işaretlenir | 9 |
