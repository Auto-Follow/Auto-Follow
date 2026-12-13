# Specification: Pi ↔ Pixhawk haberleşme yöntemi ve ICD (m04 + m05) — ICD sürüm 1

- **Repo / dal:** çatı repo · `ozellik/m04-m05-pi-pixhawk-icd` · spec klasörü `agent-os/specs/2026-12-08-m04-m05-pi-pixhawk-icd/`
- **Bu doküman nedir:** Raspberry Pi 5 ile Pixhawk 6C arasındaki her mesajın uyacağı **standart** (ICD = arayüz tanım dokümanı). Kod içermez. Kaynağı `planning/requirements.md`'dir.
- **Durum:** ICD sürüm **1**, taslak. Bölüm 12'deki Ö1–Ö21 önerilerinin hepsi 2026-12-13'te repo sorumlusunca karara bağlandı; metindeki "Karar Ö*n*" etiketleri bunu gösterir.
- **Etiketler:** **Karar** = repo sorumlusu seçti · **Karar (öneri kabul)** = önerilen varsayılan kabul edildi · **Varsayım** = m03 (frame ortak spec'i) yazılana kadar geçerli · **Karar Ö*n*** = bu spec'te önerildi, Bölüm 12'de onaylandı · **Açık A*n*** = karar yok · **(doğrulanacak) D*n*** = kaynakta ya da donanımda görülecek.
- **Kaynak gösterimi:** `dosya:satır` gösterimleri `Autopilot/` altındaki kilitli PX4 v1.17.0 içindir (`main` dalı). Doküman adresleri `https://docs.px4.io/v1.17/en/` altındadır. Çelişkide kaynak kod geçerlidir.
- **Eski adlar** (`AF_LOS`, `TEZ_LOS`, `los_*`, `target_*`, `hedef_*` vb.) bu dokümanda yalnızca **değiştirilecek mevcut adlar** olarak geçer (`agent-os/standards/global/terimler.md`).

## Amaç

Pi 5'in görüntüden çıkardığı kişi doğrultusunu Pixhawk 6C'ye, Pixhawk'ın uçuş ve takip durumunu Pi'ye taşıyan iki yönlü haberleşmeyi tek bir standartta tanımlamak: fiziksel bağlantı, PX4 ayarları, Pi yazılım mimarisi, mesajların alan düzeni, zaman eşleme ve hata durumlarındaki davranış. Yeni MAVLink mesajı eklenmez; yalnızca PX4 v1.17.0'ın desteklediği mesajlar kullanılır.

## Kullanıcı hikâyeleri

- Vision geliştiricisi olarak, kişi doğrultusu mesajının her alanının indeksini, birimini ve "değer yok" kodlamasını tek tablodan okumak istiyorum; böylece göndericiyi (m12) PX4 koduna bakmadan yazabileyim.
- Autopilot geliştiricisi olarak, gelen mesajı hangi koşullarda reddedeceğimi ve Pi'ye hangi takip durumu alanlarını göndereceğimi bilmek istiyorum; böylece takip modülü (m15/m16) ve OSD (m24) aynı anlaşmaya göre çalışsın.
- Test yapan ekip üyesi olarak, SITL'de ve gerçek araçta aynı adreslere bağlanmak ve ortak örnek mesajlarla iki repoyu sınamak istiyorum; böylece sim ile gerçek araç arasındaki fark yalnız ayarda kalsın.

## Özel gereksinimler

**1. Fiziksel bağlantı ve PX4 parametreleri (Karar)**
- Pi 5 UART ↔ Pixhawk 6C TELEM2; USB yalnız bench ve hata ayıklama içindir. Ayrıntı ve tablolar: **Bölüm 1**.
- Parametreleri araca uygulamak m16/m23'ün işidir; ICD yalnız değerleri verir.

**2. Pi yazılım mimarisi: mavlink-router (Karar)**
- TELEM2'yi yalnız mavlink-router açar; her Pi programı kendi UDP ucundan bağlanır. Uç ve kimlik tabloları: **Bölüm 2**.
- SITL'de programlar aynı UDP uçlarını kullanır; yalnız router'ın PX4 tarafındaki ucu değişir.

**3. Pi → PX4: kişi doğrultusu mesajı (Karar (öneri kabul); alan düzeni Karar Ö2)**
- `DEBUG_FLOAT_ARRAY`, `name = "KISI_BRG"`, `array_id = 1`; işlenen her kare için bir mesaj, kişi yokken de. Alan tablosu: **Bölüm 3**.
- Kullanılmayan son alanlar 0, "değer yok" yalnız kullanılan alanların içinde NaN (**Karar**).

**4. PX4 → Pi: standart akışlar ve takip durumu mesajı (Karar)**
- Standart veriler PX4'ün kendi MAVLink mesajlarıyla ayrı ayrı gelir; bize özel veriler tek mesajda toplanır (**Karar**). Akış tablosu ve bant genişliği: **Bölüm 4.1**.
- Takip durumu: PX4 mavlink modülünde yeni stream, `DEBUG_FLOAT_ARRAY`, `name = "TAKIP_DRM"`, `array_id = 2`, 10 Hz, kaynağı `auto_follow_status`. Alan tablosu ve yankı çözümü: **Bölüm 4.2–4.3**.

**5. Zaman eşleme ve uçtan uca gecikme (Karar)**
- Pi ile PX4 arasındaki saat farkı MAVLink TIMESYNC ile hesaplanır; yaş alanı yedek olarak kalır. Yöntem ve zamanlama şeması: **Bölüm 5**.

**6. Davranış kuralları (Karar (öneri kabul))**
- Kişi yok / geçersiz / eski veri, zaman aşımları (0,5 s / 1,0 s başlangıç değerleri), reddetme koşulları, yeniden başlama, açılış sırası, komut izin listesi, Pi tarafı kayıt: **Bölüm 6**.

**7. Sürümleme, test vektörleri ve doğrulamalar (Karar (öneri kabul))**
- ICD sürümü mesajda taşınır; her içerik değişikliği sürümü 1 artırır. Ortak test vektörleri, madde 4 SITL "gönder–logla" doğrulaması ve mavlink-router sürüm sabitlemesi: **Bölüm 7**.

**8. İzlenebilirlik ve uyarlamalar (Karar)**
- m15 ve m24-osd isteklerinin her biri bir mesaj/alanla karşılanır: **Bölüm 8**. Mevcut mesajlaşma ICD'ye göre yeniden yazılır: **Bölüm 9**.

---

## 1. Fiziksel bağlantı ve PX4 parametreleri

### 1.1 Kablo (Karar)

| TELEM2 pini | Sinyal (Pixhawk tarafı) | Pi 5 (40 pinli başlık) | Not |
|---|---|---|---|
| 1 | VCC 5 V | **bağlanmaz** | Pi kendi beslemesinden çalışır; çift 5 V besleme olmaz (**Karar**) |
| 2 | TX (UART5_TX, Pixhawk çıkışı) | pin 10 — GPIO 15 (RXD) | |
| 3 | RX (UART5_RX, Pixhawk girişi) | pin 8 — GPIO 14 (TXD) | |
| 4 | CTS | bağlanmaz | Akış kontrolü kullanılmıyor |
| 5 | RTS | bağlanmaz | Akış kontrolü kullanılmıyor |
| 6 | GND | pin 6 — GND | Ortak toprak zorunlu |

- TELEM2 = UART5 = `/dev/ttyS3` (`boards/px4/fmu-v6c/default.px4board:6`; https://docs.px4.io/v1.17/en/flight_controller/pixhawk6c). Sinyal seviyesi 3,3 V.
- Pin 2, 3, 6 eşlemesi: https://docs.px4.io/v1.17/en/companion_computer/pixhawk_rpi. Pin 1, 4, 5'in sırası Pixhawk bağlantı standardına göre yazıldı; Holybro 6C pin şemasından **(doğrulanacak) D2**.
- Pi tarafı: `/dev/ttyAMA0` (GPIO 14/15'teki UART0), 921600 baud, 8N1, akış kontrolü yok. PX4 rehberi eski Pi modelleri için yazılmış (`enable_uart=1`, `dtoverlay=disable-bt`); Pi 5'te hangi UART ve hangi `config.txt` ayarının gerektiği ekip üyesinin doğrulama paketinde **(doğrulanacak) D1**. Raspberry Pi belgesine göre (https://www.raspberrypi.com/documentation/computers/configuration.html, "Configure UARTs", 2026-12-13'te okundu) Pi 5'te `/dev/serial0` varsayılan olarak ayrı hata ayıklama konektörünü (`/dev/ttyAMA10`) gösterir; bu yüzden ayarlarda `serial0` değil `ttyAMA0` yazılır. `enable_uart=1`, hata ayıklama konektörü boşsa çekirdek mesajlarını GPIO 14/15'e yönlendirebilir: seri konsol kapalı olmalıdır (doğrulama listesi 2.1).

### 1.2 PX4 parametreleri

| Parametre | ICD değeri | PX4 varsayılanı | Kaynak | Etiket / not |
|---|---|---|---|---|
| `MAV_1_CONFIG` | 102 (TELEM2) | boş (kapalı) | `src/modules/mavlink/module.yaml:47`, `Tools/serial/generate_config.py:92-95` | Karar (öneri kabul) |
| `MAV_1_MODE` | 2 (Onboard) | 2 | `module.yaml:79` | Karar (öneri kabul) |
| `SER_TEL2_BAUD` | 921600 | 921600 | `generate_config.py:95` | Karar (öneri kabul). PX4'ün Pi rehberi 57600 der; ICD geçerlidir |
| `MAV_1_FLOW_CTRL` | 0 (zorla kapalı) | 2 (otomatik) | `module.yaml:171-184` | Karar (öneri kabul); RTS/CTS bağlı değil |
| `MAV_1_FORWARD` | 0 (kapalı) | kapalı | `module.yaml:113` | Karar (öneri kabul); açılırsa telemetri radyosu dolar |
| `MAV_1_RATE` | **46080 B/s** | 0 (= baud/20 = 46080) | `module.yaml:83-98`, `mavlink_main.cpp:2203-2205` | **Karar Ö9**; hesap Bölüm 4.1 |
| `UXRCE_DDS_CFG` | 0 | — | https://docs.px4.io/v1.17/en/companion_computer/pixhawk_rpi; modül kartta derli (`default.px4board:72`) | Koşul: TELEM2'de MAVLink ile aynı anda kullanılamaz |
| `MAV_PROTO_VER` | 2 (dokunulmaz) | 2 | `mavlink_params.c:58` | Yalnız MAVLink 2; `data[]` bir extension alanıdır (`common.xml:7630-7631`) |
| `MAV_SYS_ID` / `MAV_COMP_ID` | 1 / 1 (dokunulmaz) | 1 / 1 | `mavlink_params.c:41,50` | Kimlik tablosunun temeli |
| `COM_OBC_LOSS_T` | 5 s (dokunulmaz) | 5 s | `commander_params.c:380` | Pi heartbeat kaybı uyarısı |

- Mesaj imzalama kullanılmaz (v1.17.0 kaynağında yok).
- 6C firmware'i `CONSTRAINED_FLASH` ile derlenmez; derlenirse `DEBUG_FLOAT_ARRAY` işleyicisi (`mavlink_receiver.cpp:2748-2833`) ve stream'leri (`mavlink_messages.cpp:140-161`, `mavlink_main.cpp:1530-1542`) derlemeden çıkar. Bugün kart ayarında bu bayrak yok (`default.px4board`; tanım `cmake/kconfig.cmake:357-359`). m14 notu; gerçek kartta m23'te **(doğrulanacak) D6**.

## 2. Pi yazılım mimarisi

### 2.1 Şema

```mermaid
flowchart LR
  subgraph PIX["Pixhawk 6C — PX4 v1.17.0 (sysid 1, compid 1)"]
    T2["TELEM2 /dev/ttyS3<br/>MAVLink 2, Onboard, 921600"]
    T1["TELEM1 (radyo)"]
  end
  subgraph PI["Raspberry Pi 5"]
    R["mavlink-router<br/>(systemd servisi)"]
    G["algılama/gönderici (m12)<br/>compid 191 — UDP 14601"]
    O["OSD (m24)<br/>compid 157 — UDP 14602"]
    K["kayıt (m26)<br/>compid 155 — UDP 14603"]
    B["bench / hata ayıklama<br/>UDP 14604"]
  end
  QGC["QGC (yer istasyonu)"]
  T2 <-- "UART 3,3 V: TX, RX, GND" --> R
  R <--> G
  R <--> O
  R <--> K
  R <--> B
  T1 <-. "radyo" .-> QGC
```

SITL'de fark yalnız router'ın PX4 ucundadır: seri hat yerine PX4 SITL'in Onboard UDP bağlantısı.

### 2.2 Kurallar (Karar)

1. TELEM2'yi (SITL'de PX4'ün Onboard UDP ucunu) yalnız mavlink-router açar.
2. Her Pi programının kendi UDP ucu ve compid'i vardır; bir programın çökmesi diğerlerini etkilemez.
3. PX4'ün TIMESYNC sorularına yalnız algılama/gönderici programı cevap verir.
4. `SET_MESSAGE_INTERVAL` yalnız algılama/gönderici programından gönderilir.
5. Router bir systemd servisidir; hata olursa otomatik yeniden başlar.
6. Pi, PX4'e mod değiştirme komutu göndermez; modları yalnız pilot değiştirir (RC/QGC).
7. QGC Pi üzerinden bağlanmaz (TELEM1 radyo); görüntü aktarımı analog cihazladır.

### 2.3 UDP uç tablosu (Karar Ö7)

Bütün uçlar `127.0.0.1` üzerindedir; Pi'de ve SITL laptopunda aynıdır.

| Uç | Port | Kim | Yön |
|---|---|---|---|
| PX4 ucu (Pi) | seri: `/dev/ttyAMA0`, 921600 | router | iki yön |
| PX4 ucu (SITL) | UDP 14540'ta dinler; PX4 14580'den gönderir | router | iki yön |
| Program ucu 1 | 14601 | algılama/gönderici (m12); SITL'de test göndericileri de bu ucu kullanır | iki yön |
| Program ucu 2 | 14602 | OSD (m24) | iki yön |
| Program ucu 3 | 14603 | kayıt (m26) | iki yön (pratikte dinler) |
| Program ucu 4 | 14604 | bench / hata ayıklama | iki yön |

- Router program uçlarına **kendisi gönderir** (sabit adres ve port); program o portta dinler. Böylece program açılmadan önce bir şey göndermek zorunda kalmaz ve kapalı programın ucu diğerlerini etkilemez. Ayar dosyasının yazımı seçilen router sürümünde **(doğrulanacak) D3**.
- SITL ucu: PX4 SITL'in "API/Offboard" bağlantısı yerel 14580, uzak 14540, Onboard modunda (`ROMFS/px4fmu_common/init.d-posix/px4-rc.mavlink:4-5, 26`). Router 14540'ı aldığı için **hiçbir program 14540'a doğrudan bağlanmaz**; m06 ve m15'teki göndericiler 14601'e geçer (Bölüm 9).
- 146xx aralığı PX4 SITL'in kullandığı portlarla (14030+, 14280+, 14540+, 14580+, 13030+, 13280+, 18570+; `px4-rc.mavlink:4-11`) çakışmaz.
- SITL bağlantısının veri hızı sınırı 4 000 000 B/s'dir (`px4-rc.mavlink:26`); bant genişliği sınırı SITL'de sınanamaz, m23'te gerçek hatta ölçülür.

### 2.4 Kimlik ve görev tablosu (Karar Ö7, Ö18)

| Program | sysid | compid | HEARTBEAT gönderir mi | TIMESYNC | `SET_MESSAGE_INTERVAL` | Parametre okuma | `KISI_BRG` |
|---|---|---|---|---|---|---|---|
| PX4 | 1 | 1 (`MAV_COMP_ID_AUTOPILOT1`) | 1 Hz (istenen 5 Hz, Bölüm 4.1) | soru sorar, soruya cevap verir | — | — | alır |
| algılama/gönderici (m12) | 1 | 191 (`MAV_COMP_ID_ONBOARD_COMPUTER`) | **evet**, 1 Hz, tür `MAV_TYPE_ONBOARD_CONTROLLER` (18) | PX4'ün sorusuna cevap verir; kendi sorusunu sorar | **evet (tek program)** | evet | **gönderir** |
| OSD (m24) | 1 | 157 (`MAV_COMP_ID_OSD`) | hayır | hayır | hayır | evet (`BAT1_N_CELLS`, debug frame parametresi) | göndermez |
| kayıt (m26) | 1 | 155 (`MAV_COMP_ID_LOG`) | hayır | hayır | hayır | evet | göndermez |
| bench / hata ayıklama | 1 | 25 (`MAV_COMP_ID_USER1`) | hayır | hayır | hayır | evet | göndermez |

- **sysid 1 zorunludur:** PX4 heartbeat'i yalnız kendi sysid'inden ya da yer istasyonundan gelirse sayar (`mavlink_receiver.cpp:2152-2154`). Tür 18 olan heartbeat "onboard controller" olarak izlenir (`:2167-2169`); 2,5 s gelmezse bayrak düşer (`msg/TelemetryStatus.msg:38`, `mavlink_receiver.cpp:2924`), `COM_OBC_LOSS_T` (5 s) sonunda PX4 uyarı verir (`Commander.cpp:2795-2806, 2863-2869`).
- Tür 18 heartbeat'ini **yalnız algılama/gönderici** gönderir (**Karar (öneri kabul)**). OSD gönderseydi algılama çökse de PX4 kaybı görmezdi. Bu yüzden OSD ve kayıt programları hiç heartbeat göndermez (**Karar Ö18**).
- Uyarı yalnız en az bir heartbeat görüldükten sonra çalışır (`Commander.cpp:2863`); Pi hiç bağlanmadıysa PX4 uyarmaz. Bu boşluğu `TAKIP_DRM.pi_bagli` alanı kapatır (Bölüm 4.2).
- Gönderici heartbeat'inde `autopilot = MAV_AUTOPILOT_INVALID`, `system_status` Pi durumunu taşır: başlıyor → `MAV_STATE_BOOT`, kamera hazır → `MAV_STATE_STANDBY`, algılama çalışıyor → `MAV_STATE_ACTIVE`, hata → `MAV_STATE_CRITICAL` (**Karar (koşullu)**: Pi durumu; aynı bilgi `KISI_BRG.pi_durum` alanında da var).
- Her Pi programı yalnız **kaynağı sysid 1 / compid 1** olan mesajları PX4 verisi sayar. Router, bir programın gönderdiği yayın türü mesajı (ör. `KISI_BRG`, TIMESYNC) öbür program uçlarına da iletebilir; OSD `KISI_BRG`'yi (kaynak 1/191) kutu ve güven bilgisi için bu yoldan okuyabilir **(doğrulanacak) D3**.
- PX4 tarafı gönderenin kimliğini göremez: `debug_array` konusunda kaynak alanı yok (`msg/DebugArray.msg:1-5`). PX4'te süzme yalnız `name` + `array_id` + ICD sürümü ile yapılır.

## 3. Pi → PX4: kişi doğrultusu mesajı

### 3.1 Zarf (Karar; ad 2026-12-12'de kesinleşti)

| Alan | Değer | Not |
|---|---|---|
| Mesaj | `DEBUG_FLOAT_ARRAY` (id 350) | PX4'te uORB `debug_array`'e yazılır (`mavlink_receiver.cpp:2815-2832`) |
| `name` | `KISI_BRG` | 8 karakter; en fazla 9 kullanılabilir, PX4 10. baytı sonlandırıcıyla ezer (`:2825`, `msg/DebugArray.msg:4`) |
| `array_id` | 1 | PX4 `name` ve `array_id`'ye birlikte bakar |
| `time_usec` | Çekim zamanı, PX4 saatiyle [µs]; saat eşlenmediyse 0 | PX4 bu alanı atar, varış anını yazar (`:2822`); yalnız Pi tarafı kayıt için (**Karar Ö21**, 2026-12-13) |
| Frekans | İşlenen kare başına bir mesaj; istenen 10–30 Hz | Gerçek değer m23'te ölçülür **(doğrulanacak) D10** |

### 3.2 `data[]` alan tablosu (Karar Ö2–Ö6)

"Tam sayı" yazan alanlar float32 olarak taşınır ve en yakın tam sayıya yuvarlanarak okunur. float32 tam sayıları yalnız 16 777 216'ya (2²⁴) kadar hatasız taşır; aralıklar buna göre seçildi.

| İndeks | Ad | Birim | Aralık | "Değer yok" | Açıklama |
|---|---|---|---|---|---|
| 0 | `icd_surum` | — | 1 | olamaz | ICD sürümü. İlk alandır; alıcı diğer alanları yorumlamadan önce buna bakar |
| 1 | `oturum_no` | — | tam sayı 1 … 16 777 215 | olamaz | Gönderici program her başladığında rastgele seçer; 0 kullanılmaz ("hiç mesaj yok" anlamı için ayrıldı) |
| 2 | `sira_no` | — | tam sayı 0 … 16 777 215 | olamaz | Her mesajda 1 artar; 16 777 215'ten sonra 0'a döner (kural: Bölüm 6.3) |
| 3 | `durum` | — | 0 = kişi yok, 1 = geçerli, 2 = geçersiz | olamaz | |
| 4 | `saat_eslendi` | — | 0 / 1 | olamaz | 1: `cekim_s`/`cekim_us` PX4 saatiyle güvenilir (ölçüt: Bölüm 5.3) |
| 5 | `pi_durum` | — | 0 = başlıyor, 1 = kamera hazır, 2 = algılama çalışıyor, 3 = hata | olamaz | Karar (koşullu): yer kaldığı için eklendi |
| 6 | `cekim_s` | s | tam sayı 0 … 16 777 215 | NaN (`saat_eslendi = 0` ya da kare yok) | Karenin çekim zamanının PX4 saatindeki tam saniyesi: ⌊t / 1 000 000⌋ (≈194 gün çalışma süresine kadar hatasız) |
| 7 | `cekim_us` | µs | tam sayı 0 … 999 999 | NaN (aynı koşul) | Aynı zamanın saniye altı kalanı. PX4'te çekim zamanı [µs] = `cekim_s` × 1 000 000 + `cekim_us` |
| 8 | `yas_ms` | ms | ≥ 0 | NaN (yalnız karesiz `durum = 2` mesajında) | Çekimden gönderime geçen süre (Pi'nin tekdüze saatiyle). Yedek zaman bilgisi |
| 9 | `algilama_ms` | ms | 0 … `yas_ms` | NaN (aynı koşul) | Çekimden algılamanın bitişine geçen süre. Ara zaman damgası |
| 10 | `tilt_deg` | derece | −90 … +90 | olamaz | Kamera tilt montaj açısı; işaret kuralı aşağıda |
| 11 | `brg_x` | — | −1 … 1 | NaN (`durum ≠ 1`) | Kişi doğrultusu, body FRD birim vektör, x (ileri) |
| 12 | `brg_y` | — | −1 … 1 | NaN (`durum ≠ 1`) | y (sağ) |
| 13 | `brg_z` | — | −1 … 1 | NaN (`durum ≠ 1`) | z (aşağı) |
| 14 | `guven` | — | 0 … 1 | NaN (kişi yoksa) | Modelin güven skoru (confidence) |
| 15 | `kutu_u0` | — | 0 … 1 | NaN (kişi yoksa) | Kutu sol kenarı |
| 16 | `kutu_v0` | — | 0 … 1 | NaN (kişi yoksa) | Kutu üst kenarı |
| 17 | `kutu_u1` | — | 0 … 1 | NaN (kişi yoksa) | Kutu sağ kenarı |
| 18 | `kutu_v1` | — | 0 … 1 | NaN (kişi yoksa) | Kutu alt kenarı |
| 19 | `mesafe_m` | m | > 0 | **NaN (bu sürümde her zaman)** | Kişiye mesafe; yuva ayrıldı, tahmin kapsam dışı |
| 20–57 | (ayrılmış) | — | 0 | — | Gönderen 0 yazar; MAVLink 2 sondaki sıfırları göndermez |

**Tanımlar**
- **Bearing (Karar (öneri kabul)):** m10'un `pikselden_govde_dogrultusu` çıktısı; montaj açısı Pi'de uygulanmış, attitude kullanılmamış, normu 1. Piksel sapması gönderilmez.
- **Çekim zamanının bölünmesi (Karar Ö3, 2026-12-13):** PX4 saati açılıştan beri geçen mikrosaniyedir; tek float32'ye sığmaz (16,7 s'den sonra µs hassasiyeti kaybolur). İki alana bölünce iki parça da 2²⁴'ün altında kalır ve hatasız taşınır.
- **Ara zaman damgaları (Karar):** çekim t0, algılama bitti t1 = t0 + `algilama_ms`, gönderim t2 = t0 + `yas_ms`.
- **Tilt (Karar, 2026-12-08):** Açı **derece** olarak gönderilir (radyan değil): body FRD y ekseni etrafında, **pozitif = optik eksen yukarı, aşağı eğik kamera negatif**. Örnek: 35° aşağı = −35,0. Vision kamera profilindeki `montaj.pitch` bugün radyandır; Vision tarafı dereceye geçirilir (Bölüm 9, uyarlanacaklar). Kaynak (Vision `origin/ozellik/m10-piksel-body-frame`: `config/kamera/sitl.yaml`, `src/vision/kamera_modeli.py:173-174`). Roll ve yaw montajı gönderilmez (**Karar**: yalnız tilt). PX4 açıyı log ve kontrol için alır; bearing yine Pi'de düzeltilmiş gelir.
- **Kutu (Karar Ö6):** OpenCV piksel kuralı; orijin görüntünün **sol üst** köşesi, u sağa, v aşağı. (`u0`, `v0`) kutunun sol üst, (`u1`, `v1`) sağ alt köşesi. Değer = piksel / kamera profilindeki tam kare boyutu (u için genişlik, v için yükseklik), 0–1'e kırpılır; `u0 < u1`, `v0 < v1`. PX4 kutu ve güveni yalnız loglar, doğrulamaz; Vision göndermeden önce doğrular.
- **Alan sırası (Karar):** her zaman dolu alanlar başta (0–10), "değer yok" olabilenler sonra, ileride kullanılacak yuva en sonda.

### 3.3 Paket boyutu

Paket = 12 bayt çerçeve (MAVLink 2 başlık 10 + CRC 2, imza yok) + 20 bayt (`time_usec` 8 + `array_id` 2 + `name` 10) + 4 × (kullanılan alan sayısı).

| | Değer |
|---|---|
| Kullanılan alan | 20 (indeks 0–19; son alan NaN olduğu için kırpılmaz) |
| Paket boyutu | 12 + 20 + 80 = **112 bayt** (kırpılmasaydı 264 bayt) |
| 10 Hz | 1 120 B/s |
| 30 Hz | 3 360 B/s (hattın 92 160 B/s ham kapasitesinin ≈ %3,6'sı) |
| Hatta geçiş süresi | 112 bayt × 10 bit / 921 600 ≈ 1,2 ms |

Pi → PX4 yönünde diğer trafik: heartbeat 21 B/s, TIMESYNC soru + cevap ≈ 600 B/s, açılışta birkaç komut. Toplam ≈ 4 kB/s.

## 4. PX4 → Pi

### 4.1 Standart akış tablosu ve bant genişliği

Onboard modunun varsayılan hızları `src/modules/mavlink/mavlink_main.cpp:1474-1544`'ten alındı. "Boyut" = içerik + 12 bayt çerçeve; PX4 de bütçe hesabında bu tam boyutu kullanır (`mavlink_main.cpp:1283-1305`).

**Kullanılan akışlar (hızlar Karar Ö8, 2026-12-13; HEARTBEAT için Ö10)**

| Mesaj (id) | PX4 varsayılanı | ICD hızı | Boyut | B/s | Kim kullanır |
|---|---|---|---|---|---|
| `HEARTBEAT` (0) | 1 Hz (`:2285-2286`) | **5 Hz** (aşağıdaki not) | 21 | 105 | OSD: arm, uçuş süresi, mod; gönderici: PX4 var mı / yeniden başladı mı |
| `TIMESYNC` (111) | 10 Hz (`:1476`) | 10 Hz | 30 | 300 | gönderici (zaman eşleme) |
| `ATTITUDE` (30) | 100 Hz (`:1480`) | 50 Hz | 40 | 2 000 | OSD pusula; algılama (Pi attitude'u bilir, **Karar**); kayıt |
| `GLOBAL_POSITION_INT` (33) | 50 Hz (`:1502`) | 10 Hz | 40 | 400 | OSD irtifa, eve uzaklık; kayıt |
| `LOCAL_POSITION_NED` (32) | 30 Hz (`:1479`) | 10 Hz | 40 | 400 | kayıt; NED değerlerinin yorumu |
| `VFR_HUD` (74) | 10 Hz (`:1526`) | 10 Hz | 32 | 320 | OSD hız |
| `SYS_STATUS` (1) | 5 Hz (`:1523`) | 5 Hz | 55 | 275 | OSD batarya voltajı |
| `RC_CHANNELS` (65) | 20 Hz (`:1520`) | 5 Hz | 54 | 270 | OSD RSSI |
| `GPS_RAW_INT` (24) | her yeni veride (`:1506`) | dokunulmaz | 64 | ≈ 640 (10 Hz alıcıda) | OSD uydu sayısı, fix tipi; kayıt |
| `HOME_POSITION` (242) | 0,5 Hz (`:1508`) | 0,5 Hz | 72 | 36 | OSD eve uzaklık ve ok |
| `CURRENT_MODE` (436) | 0,5 Hz (`:1495`) | 0,5 Hz | 21 | 11 | mod bilgisi (iki tarafça bilinir, **Karar**) |
| `AVAILABLE_MODES` (435) | 0,3 Hz (`:1492`) | 0,3 Hz | 58 | 17 | OSD mod adları (AUTO FOLLOW harici moddur) |
| `BATTERY_STATUS` (147) | 0,5 Hz | 0,5 Hz | 66 | 33 | kayıt; OSD yedek |
| `EXTENDED_SYS_STATE` (245) | 5 Hz | 5 Hz | 14 | 70 | kayıt (yerde / havada) |
| `SYSTEM_TIME` (2) | 1 Hz | 1 Hz | 24 | 24 | kayıt (UTC etiketi) |
| `STATUSTEXT` (253) | olay oldukça | dokunulmaz | 66 | — | kayıt; uyarı metinleri |
| `TAKIP_DRM` (350, yeni stream) | — | 10 Hz | 264 (bütçe) / 124 (hatta) | 2 640 / 1 240 | OSD, kayıt, gönderici |
| Dokunulmayan küçük akışlar (`ESTIMATOR_STATUS`, `VIBRATION`, `PING`, `GPS_GLOBAL_ORIGIN`, `GPS_STATUS`, `SCALED_PRESSURE`, `LINK_NODE_STATUS`, `OPEN_DRONE_ID_*`) | 0,5–1 Hz | dokunulmaz | — | ≈ 520 | kullanılmıyor; küçük oldukları için istek listesi uzatılmaz |
| **Toplam (ICD)** | | | | **≈ 8,1 kB/s** | `MAV_1_RATE`'in ≈ %18'i |

**Kapatılan akışlar (Pi açılışta `SET_MESSAGE_INTERVAL` ile aralık = −1 gönderir; Karar (öneri kabul), liste Karar Ö8, 2026-12-13)**

| Mesaj (id) | PX4 varsayılanı | Kazanç (B/s) |
|---|---|---|
| `ODOMETRY` (331) | 30 Hz (`:1487`) | 7 350 |
| `HIGHRES_IMU` (105) | 50 Hz (`:1478`) | 3 750 |
| `ATTITUDE_QUATERNION` (31) | 50 Hz (`:1490`) | 3 000 |
| `DEBUG_FLOAT_ARRAY` (350) — yankı | 10 Hz (`:1532`) | 2 640 (Bölüm 4.3) |
| `ESC_STATUS` (291), `ESC_INFO` (290) | 10 Hz | ≤ 1 270 |
| `POSITION_TARGET_LOCAL_NED` (85), `POSITION_TARGET_GLOBAL_INT` (87) | 10 Hz | 1 260 |
| `WIND_COV` (231), `SERVO_OUTPUT_RAW` (36), `ATTITUDE_TARGET` (83), `ALTITUDE` (141), `NAV_CONTROLLER_OUTPUT` (62) | 10 Hz | 2 320 |
| `DEBUG` (254), `DEBUG_VECT` (250), `NAMED_VALUE_FLOAT` (251) | 10 Hz | ≤ 930 |

**Bant genişliği ve `MAV_1_RATE` (Karar Ö9)**

| Durum | Yük (B/s) | 46 080 B/s'ye oranı |
|---|---|---|
| Pi istek göndermeden (bütün varsayılanlar; kaba hesap, yayınlanmayan konular 0 sayıldı, ölçülmedi **D13**) | ≈ 31 600 | ≈ %69 |
| ICD akışları | ≈ 8 100 | ≈ %18 |
| Hattın ham kapasitesi (921 600 baud, 8N1) | 92 160 | — |

- Öneri: `MAV_1_RATE = 46080` (hattın yarısı; bugünkü varsayılanın açık yazılmış hâli). Gerekçe: (1) Pi isteklerini göndermeden önce ya da PX4 uçuşta yeniden başlarsa varsayılan akışlar da sınıra sığar, PX4 hiçbir akışı seyreltmez; (2) ICD akışları sınırın beşte birinden az yer tutar, yeni alan ya da akış için pay kalır; (3) değer açık yazılınca baud değişse de kendiliğinden kaymaz.
- Sınır aşılırsa PX4 mesajları bekletmez; sabit hızlı olanlar dışındaki bütün akışları aynı oranda seyreltir (`mavlink_main.cpp:1283-1352`; akış kontrolü kapalıyken çarpan 1'i geçmez, `:1313-1315`).

**HEARTBEAT 5 Hz: karar aynı, yöntem değişti (Karar Ö10)**

- Kararda HEARTBEAT'in Pi'den `SET_MESSAGE_INTERVAL` ile 5 Hz'e çıkarılması vardı. **v1.17.0 bunu reddeder:** `set_message_interval` HEARTBEAT için doğrudan hata döner (`mavlink_receiver.cpp:2247-2249`).
- Önerilen yöntem: hız PX4 tarafında açılışta `mavlink stream` komutuyla verilir (`mavlink_main.cpp:3231, 3319-3324`; ada göre arar, `:1155-1175`). Gerçek kartta SD karttaki `etc/extras.txt` bu iş için uygundur: MAVLink başladıktan sonra çalışır (`ROMFS/px4fmu_common/init.d/rcS:25, 506-508, 598-603`) ve kilitli dosya değişmez. SITL'de aynı komut `tez/` altındaki başlatma adımından verilir. Uygulama m16/m23; SITL'de ve kartta **(doğrulanacak) D4, D12**.
- Güvence: arm durumu ve uçuş modu ayrıca `TAKIP_DRM` içinde 10 Hz taşınır (`arac_arm`, `nav_state`); OSD, HEARTBEAT 1 Hz'te kalsa bile bu iki bilgiyi 0,1 s içinde görür.

**`SET_MESSAGE_INTERVAL` davranışı (kaynaktan doğrulandı)**
- Komut yalnız geldiği bağlantıyı (TELEM2) etkiler (`mavlink_receiver.cpp:2285`). Router arkasındaki bütün programlar aynı bağlantıyı paylaştığı için isteği tek program gönderir (Kural 4).
- Aralık < 0 akışı siler, > 0 hızı ayarlar, 0 profil varsayılanına döndürür (`mavlink_receiver.cpp:2267-2277`, `mavlink_main.cpp:1155-1195`).
- Kalıcı değildir; PX4 her açılışta profil varsayılanlarını yeniden kurar (`mavlink_main.cpp:2296`). Pi, PX4 yeniden başlayınca istekleri tekrarlar (Bölüm 6.5).

### 4.2 Takip durumu mesajı `TAKIP_DRM` (Karar; alan düzeni Karar Ö12)

| Alan | Değer |
|---|---|
| Mesaj | `DEBUG_FLOAT_ARRAY` (id 350), kaynak sysid 1 / compid 1 |
| `name` / `array_id` | `TAKIP_DRM` (9 karakter) / 2 (**Karar, 2026-12-12**) |
| `time_usec` | `auto_follow_status.timestamp` [µs, PX4 saati]; uint64 olduğu için hatasız |
| Hız | 10 Hz |
| Kaynak | uORB `auto_follow_status` (m15); stream yalnız bu konuyu okur, `debug_array`'e dokunmaz |
| Ne zaman | Takip modülü çalıştığı sürece, mod PASIF iken de. Modül çalışmıyorsa mesaj gelmez |

`data[]` alan tablosu ("eski ad" sütunu m15 dalındaki bugünkü alan adıdır; `terimler.md`'ye uymayanlar Bölüm 9'a göre değişecek):

| İndeks | Ad | Birim | Aralık | "Değer yok" | Açıklama | m15'teki bugünkü alan (eski ad) |
|---|---|---|---|---|---|---|
| 0 | `icd_surum` | — | 1 | olamaz | ICD sürümü | yeni |
| 1 | `takip_durum` | — | 0 = PASIF, 1 = TAKIP, 2 = KAYIP_BEKLE, 3 = HOLD_ISTENDI | olamaz | Takip modülünün durumu | `state` |
| 2 | `mod_aktif` | — | 0 / 1 | olamaz | Araç şu an AUTO FOLLOW modunda mı | `mode_active` |
| 3 | `arac_arm` | — | 0 / 1 | olamaz | Araç arm'lı mı (Ö10) | yeni |
| 4 | `nav_state` | — | tam sayı 0 … 30 | olamaz | PX4 `vehicle_status.nav_state` (uçuş modu, Ö10) | yeni |
| 5 | `mod_nav_state` | — | 23 … 30; kayıt yoksa 0 | olamaz | AUTO FOLLOW'a atanan `nav_state` | `mode_nav_state` |
| 6 | `pi_bagli` | — | 0 / 1 | olamaz | PX4, Pi'nin heartbeat'ini görüyor mu | yeni |
| 7 | `debug_frame` | — | 0 = kapalı, 1 = kamera, 2 = body, 3 = NED | olamaz | Debug frame parametresinin değeri (ad m15/m24'te, **A5**) | yeni |
| 8 | `kontrol_sonuc` | — | aşağıdaki kod tablosu | olamaz | Son `KISI_BRG` mesajının kabul / ret sonucu | `check_result` |
| 9 | `kabul_sayisi` | — | tam sayı, 16 777 216'da başa döner | olamaz | Kabul edilen mesaj sayısı | `accept_count` |
| 10 | `ret_sayisi` | — | tam sayı, 16 777 216'da başa döner | olamaz | Reddedilen mesaj sayısı (kod 1–5, 7–11 toplamı; neden bazında sayaçlar ULog'da) | `reject_*_count` toplamı |
| 11 | `son_oturum_no` | — | 1 … 16 777 215; hiç kabul yoksa 0 | olamaz | Son kabul edilen mesajın oturum numarası | yeni |
| 12 | `son_sira_no` | — | 0 … 16 777 215 | olamaz | Son kabul edilen mesajın sıra numarası | `los_seq` |
| 13 | `gecikme_yontem` | — | 0 = yok, 1 = yaş alanından, 2 = mutlak çekim zamanından | olamaz | `gecikme_ms`'in nasıl hesaplandığı (Bölüm 5.4) | yeni |
| 14 | `gecikme_ms` | ms | ≥ 0 | NaN (kabul edilen mesaj yok) | Uçtan uca gecikme: çekimden PX4'ün veriyi kullandığı ana | `latency` |
| 15 | `islem_ms` | ms | ≥ 0 | NaN | PX4 içi süre: varıştan kullanıma | yeni |
| 16 | `varis_s` | s | tam sayı 0 … 16 777 215 | NaN | Son kabul edilen mesajın PX4'e varış zamanının tam saniyesi | `los_timestamp` |
| 17 | `varis_us` | µs | tam sayı 0 … 999 999 | NaN | Aynı zamanın saniye altı kalanı | `los_timestamp` |
| 18 | `ned_x` | m | — | NaN (kestirim yok) | Araçtan kişiye vektör, NED kuzey; filtreli kişi konumu − araç konumu (PX4 aynı çevrimde hesaplar) | `target_est_ned` − araç yerel konumu |
| 19 | `ned_y` | m | — | NaN | Aynı vektör, NED doğu | aynı |
| 20 | `ned_z` | m | — | NaN | Yükseklik farkı, aşağı pozitif (ham; filtre z kestirmez) | `height_diff` |
| 21 | `mesafe_filtreli_m` | m | ≥ 0 | NaN | Filtre çıktısından yatay mesafe | `range_est` |
| 22 | `mesafe_ham_m` | m | ≥ 0 | NaN | Son ölçümden yatay mesafe (filtre öncesi) | `range_meas` |
| 23–57 | (ayrılmış) | — | 0 | — | | |

- Paket boyutu: 12 + 20 + 4 × 23 = **124 bayt**; 10 Hz'te 1 240 B/s. PX4'ün bütçe hesabı stream'in bildirdiği boyuta bakar; en kötü durum 264 bayt × 10 = 2 640 B/s alındı.
- **Durum adları:** PASIF, TAKIP, KAYIP_BEKLE, HOLD_ISTENDI `terimler.md`'ye göre gözden geçirildi; yasak kelime içermiyor, adlar ve sayılar m15'teki gibi kalır.
- `pi_bagli` için önerilen kaynak `telemetry_status.heartbeat_type_onboard_controller` (`msg/TelemetryStatus.msg:43`); uygulama m15'te **(doğrulanacak) D11**.
- Yeni alanlar `auto_follow_status`'a eklenir (m15), böylece aynı değerler ULog'a da yazılır ve stream tek konudan okur.

`kontrol_sonuc` kodları (0–9 m15'teki sırayla aynı; 10 ve 11 yeni):

| Kod | Anlam | Sayılır mı | m15'teki eski sabit |
|---|---|---|---|
| 0 | Kabul edildi | `kabul_sayisi` | `CHECK_OK` |
| 1 | `name` / `array_id` bizim değil | ret | `CHECK_NAME` |
| 2 | Zorunlu alanda NaN / sonsuz / aralık dışı değer | ret | `CHECK_NONFINITE` |
| 3 | Bearing normu 1'den fazla sapıyor | ret | `CHECK_NORM` |
| 4 | Sıra no ileri gitmiyor | ret | `CHECK_SEQ` |
| 5 | Veri eski (gerçek yaş ≥ zaman aşımı) | ret | `CHECK_AGE` |
| 6 | `durum = 0`: kişi yok (bozuk veri değil) | ayrı sayaç | `CHECK_NO_TARGET` |
| 7 | Araç yerel konumu geçersiz | ret | `CHECK_POSITION` |
| 8 | Aşağı bakış açısı çok küçük | ret | `CHECK_DEPRESSION` |
| 9 | Menzil sınır dışı | ret | `CHECK_RANGE` |
| 10 | ICD sürümü uyuşmuyor | ret | yeni |
| 11 | `durum = 2`: Pi veriyi geçersiz bildirdi | ret | yeni |

### 4.3 Yankı ve aynı mesaj kimliği sorunu: çözüm (Karar Ö11)

**Sorun.** Onboard modu `DEBUG_FLOAT_ARRAY`'i 10 Hz yayınlar (`mavlink_main.cpp:1532`); bu stream `debug_array` konusunu okur (`streams/DEBUG_FLOAT_ARRAY.hpp:58-79`), yani Pi'nin kendi `KISI_BRG` mesajı Pi'ye geri döner. Yeni takip durumu stream'i de aynı MAVLink kimliğini (350) taşır.

**Kaynaktan doğrulananlar**

| Soru | Bulgu | Kaynak |
|---|---|---|
| Stream'ler neye göre bulunur? | **Ada göre.** Çalışan stream'ler ve desteklenenler listesi ad karşılaştırmasıyla aranır | `mavlink_main.cpp:1169-1170, 1187`; `mavlink_messages.cpp:539-551` |
| Aynı kimlikli iki stream sınıfı birlikte olabilir mi? | **Evet.** PX4'te örneği var: `SERVO_OUTPUT_RAW_0` ve `SERVO_OUTPUT_RAW_1` aynı kimliği, farklı adı taşır | `streams/SERVO_OUTPUT_RAW.hpp:49-58`; `mavlink_messages.cpp:368-371` |
| `SET_MESSAGE_INTERVAL(350, …)` neyi etkiler? | Kimlik önce ada çevrilir: `streams_list`'te **bu kimliği taşıyan ilk kayıt** bulunur, sonra o ada sahip stream ayarlanır. Aynı kimlikli ikinci stream etkilenmez | `mavlink_receiver.cpp:2282-2286`; `mavlink_messages.cpp:527-537` |
| Mevcut yankı stream'i listede nerede? | `MavlinkStreamDebugFloatArray`, adı `DEBUG_FLOAT_ARRAY` | `mavlink_messages.cpp:402-404` |
| Aralık −1 ne yapar? | Stream o bağlantıdan silinir | `mavlink_receiver.cpp:2270-2271`; `mavlink_main.cpp:1175-1178` |

**Çözüm (dört parça)**

1. **Ayrı stream, ayrı kaynak:** Takip durumu için yeni bir stream sınıfı yazılır; MAVLink kimliği 350, stream adı `DEBUG_FLOAT_ARRAY`'den **farklı** (adı m15 belirler), okuduğu konu `auto_follow_status`. Takip modülü `debug_array`'e yazmaz; böylece Pi'nin mesajları ezilmez.
2. **Listede sıra:** Yeni sınıf `streams_list`'e mevcut `DEBUG_FLOAT_ARRAY` kaydından **sonra** eklenir. Önce eklenirse `SET_MESSAGE_INTERVAL(350, −1)` yankıyı değil takip durumu stream'ini kapatır.
3. **Profil:** Yeni stream Onboard profiline 10 Hz ile eklenir (`CONSTRAINED_FLASH` koşullu blok). Pi bu stream'i `SET_MESSAGE_INTERVAL` ile açıp kapatamaz ve hızını değiştiremez (kimlik araması yankı stream'ini bulur); hız PX4 tarafında sabittir.
4. **Pi tarafı:** Gönderici açılışta `SET_MESSAGE_INTERVAL(350, −1)` ile yankıyı kapatır. Bundan bağımsız olarak her Pi programı 350 kimlikli mesajı yalnız şu koşulda `TAKIP_DRM` sayar: kaynak sysid 1 / compid 1 **ve** `name = "TAKIP_DRM"` **ve** `array_id = 2`. Yankı kapatılamasa bile (`KISI_BRG`, 1) süzgeçten geçemez.

- Kullanılmayacaklar: `MAV_CMD_GET_MESSAGE_INTERVAL(350)` ve `MAV_CMD_REQUEST_MESSAGE(350)`; ikisi de çalışan stream'ler içinde bu kimliği taşıyan ilk kaydı bulur (`mavlink_receiver.cpp:769, 2299`), hangisi olduğu belirsizdir.
- SITL'de doğrulanacak **D4**: yankı kapatma isteğinden sonra `KISI_BRG` geri gelmiyor, `TAKIP_DRM` 10 Hz sürüyor.

**Değişecek kilitli dosyalar (m15 PR'ındaki kilit listesi talebine eklenecek)**

| Yol | Değişiklik |
|---|---|
| `src/modules/mavlink/streams/<yeni stream>.hpp` | Yeni dosya: takip durumu stream sınıfı (adı m15'te) |
| `src/modules/mavlink/mavlink_messages.cpp` | Başlığın eklenmesi (`:140-161` bloğu) ve `streams_list`'e bir kayıt (`:404`'ten sonra) |
| `src/modules/mavlink/mavlink_main.cpp` | Onboard profiline bir satır (`:1530-1542` bloğu) |
| `msg/AutoFollowStatus.msg` (m15 talebinde zaten var) | Bölüm 4.2'deki yeni alanlar ve ad değişiklikleri |

- `tez/pin/allowed-paths.txt`'i ajan düzenlemez; ekleme repo sorumlusunun onayıyla m15 PR'ında açıkça görünür.
- **Flash:** 6C'de m15'in son ölçümünde 28 668 bayt boş (%98,54 dolu; m15 `spec.md`, "Kilitli yollar ve flash"). Yeni stream ve yeni alanların maliyeti `make px4_fmu-v6c_default` çıktısından ölçülüp m15 spec'ine ve PR'a yazılır **(doğrulanacak) D5**. `region FLASH overflowed` olursa repo sorumlusuna haber verilir; yer açma m14'ün işidir (kullanıcı notu: "bazı ayarlar kapatılır"). m14 `CONSTRAINED_FLASH`'i açamaz (Bölüm 1.2).

### 4.4 Mesaj akışı

```mermaid
sequenceDiagram
  participant G as algılama/gönderici (Pi)
  participant R as mavlink-router
  participant P as PX4 (TELEM2)
  participant O as OSD / kayıt (Pi)
  P->>R: HEARTBEAT + Onboard varsayılan akışları
  R->>G: (hepsi)
  R->>O: (hepsi)
  G->>P: HEARTBEAT 1 Hz (tür: onboard controller)
  G->>P: SET_MESSAGE_INTERVAL × N (kapat / seyrelt; 350 → −1)
  P->>G: COMMAND_ACK × N
  loop 10 Hz
    P->>G: TIMESYNC (PX4'ün sorusu)
    G->>P: TIMESYNC (cevap)
    G->>P: TIMESYNC (Pi'nin sorusu)
    P->>G: TIMESYNC (cevap) → Pi saat farkını hesaplar
  end
  loop işlenen her kare (10–30 Hz)
    G->>P: KISI_BRG (array_id 1)
  end
  loop 10 Hz
    P->>O: TAKIP_DRM (array_id 2) + ICD akışları
  end
```

## 5. Zaman eşleme

### 5.1 Saatler

| Saat | Tanım |
|---|---|
| PX4 saati | Açılıştan beri geçen süre [µs] (`hrt_absolute_time`); PX4 yeniden başlayınca sıfırlanır |
| Pi saati | Pi'nin tekdüze (monotonic) saati; duvar saati kullanılmaz (ağ saat eşlemesiyle sıçrayabilir) |
| Çekim anı (t0) | Kameranın kareye verdiği sensör zaman damgası; Pi saatine nasıl bağlandığı m12/m23'te **(doğrulanacak) D7**. Yoksa karenin programa ulaştığı an |

### 5.2 TIMESYNC yöntemi (Karar)

| Adım | Kim | Ne yapar | Kaynak |
|---|---|---|---|
| 1 | PX4 | 10 Hz soru gönderir: `tc1 = 0`, `ts1` = PX4 saati [ns] | `streams/TIMESYNC.hpp:58-67`, `mavlink_main.cpp:1476` |
| 2 | gönderici | Kaynağı 1/1 ve `tc1 = 0` olan soruya cevap verir: `tc1` = Pi saati [ns], `ts1` = gelen değer | — |
| 3 | PX4 | Cevaptan kendi kayıtlarını günceller; gidiş-dönüş süresi ULog'da `timesync_status` olarak görülür | `mavlink_timesync.cpp:73-76`; `src/lib/timesync/Timesync.cpp:112-120`; `logged_topics.cpp:168` |
| 4 | gönderici | Kendi sorusunu gönderir: `tc1 = 0`, `ts1` = Pi saati [ns] (10 Hz, **Karar Ö13**) | — |
| 5 | PX4 | Soruya cevap verir: `tc1` = PX4 saati [ns], `ts1` = gelen değer | `mavlink_timesync.cpp:62-71` |
| 6 | gönderici | Cevabı alır (`ts1` kendi gönderdiği değerse): gidiş-dönüş = alış anı − `ts1`; **saat farkı = `tc1` + gidiş-dönüş / 2 − alış anı** | — |

- Dönüşüm: PX4 zamanı = Pi zamanı + saat farkı. Çekim zamanı bu dönüşümle PX4 saatine çevrilip `cekim_s` / `cekim_us` olarak gönderilir.
- PX4'ün sorularına yalnız gönderici cevap verir (Kural 3). Diğer programlar TIMESYNC'i yok sayar.
- PX4, `KISI_BRG` içindeki zamanı kendi saatine çevirmez; çeviri Pi'dedir (PX4 mesajın `time_usec` alanını atar, `mavlink_receiver.cpp:2822`).

### 5.3 "Saat eşlendi" ölçütü (Karar Ö13, 2026-12-13; sayılar başlangıç değeridir)

`saat_eslendi = 1` olması için hepsi sağlanmalıdır:
- Gidiş-dönüş süresi 20 ms'yi aşmayan en az 10 cevap alınmış (daha yavaş cevaplar hesaba katılmaz).
- Saat farkı, **son 10 iyi cevabın ortancasıdır (kayan pencere)**; son kabul edilen cevap 5 s'den eski değil.
- Saat kayması (drift) ayrıca izlenmez. Gerekçe: 10 Hz'te pencere ≈ 1 s'dir; kristal farkından doğan kayma bu sürede ≈ 0,1 ms'yi geçmez, ölçüm hatası (≈ 1 ms) bundan büyüktür. PX4'ün kendi filtresi (`src/lib/timesync/Timesync.cpp`: farkı ve kayma hızını birlikte izleyen üstel yumuşatma, ≈ 500 örnekte oturur) seyrek ölçüm için uygundur; Pi'de ortanca daha basittir, ≈ 1 s'de oturur ve tek tük bozuk cevabı yok sayar. Gecikme telafisi (araç durumunu çekim anına taşımak) ayrı bir konudur ve kapsam dışıdır.
- PX4 yeniden başlamamış (Bölüm 6.5). Yeniden başlarsa bayrak 0'a düşer ve sayım baştan başlar.

Bayrak 0 iken PX4 mutlak çekim zamanını kullanmaz, yalnız `yas_ms`'i kullanır (**Karar (öneri kabul)**).

### 5.4 Uçtan uca gecikme (Karar)

```
Pi saati    t0 çekim       t1 algılama bitti     t2 gönderim
             |------------------|--------------------|
             |<-- algilama_ms ->|                    |
             |<------------- yas_ms ---------------->|
                                                     |  router + UART (112 bayt ≈ 1,2 ms)
PX4 saati                                            |----->| t3 varış          t4 kullanım
                                                            |-------------------|
                                                            |<---- islem_ms --->|
             |<---------------------- gecikme_ms --------------------------->|
```

| Damga | Nerede ölçülür | Nerede taşınır |
|---|---|---|
| t0 çekim | Pi | `KISI_BRG.cekim_s` + `cekim_us` (PX4 saatiyle) |
| t1 algılama bitti | Pi | `KISI_BRG.algilama_ms` = t1 − t0 |
| t2 gönderim | Pi | `KISI_BRG.yas_ms` = t2 − t0 |
| t3 varış | PX4 (`debug_array.timestamp`) | `TAKIP_DRM.varis_s` + `varis_us` |
| t4 kullanım | PX4: örneğin setpoint hesabına girdiği çevrim | `TAKIP_DRM.islem_ms` = t4 − t3 |

- **Tanım:** uçtan uca gecikme = t4 − t0.
- **Yöntem 2 (mutlak, `saat_eslendi = 1`):** `gecikme_ms` = t4 − çekim zamanı (ikisi de PX4 saatinde). Hat süresi dahildir.
- **Yöntem 1 (yaş, yedek):** `gecikme_ms` = (t4 − t3) + `yas_ms`. Hat süresi (birkaç ms) sayılmaz. m15'teki bugünkü hesap budur.
- **Tutarlılık kontrolü (Karar Ö13):** iki yöntemin sonucu 100 ms'den fazla ayrışırsa ya da çekim zamanı PX4'ün "şimdi"sinden ilerideyse PX4 yöntem 1'e döner (`gecikme_yontem = 1`). Fark, saat eşlemenin kalitesini gösterir (**Karar**).
- PX4 toplam gecikmeyi `TAKIP_DRM` ile Pi'ye geri gönderir (**Karar**); Pi kendi kaydındaki oturum no + sıra no ile eşleştirip hat süresini (t3 − t2) de hesaplayabilir.
- **Hat gecikmesinin (t2 → t3) ölçümü (Karar Ö3, 2026-12-13), iki aşama:**
  - **Aşama 1, bu spec'in ekip üyesi paketinde (PX4'e kod gerekmez):** t3 − t2 tek başına saat farkı ile hat gecikmesinin toplamıdır; ikisi ayrılamaz. Bu yüzden ilk ölçüm saat farkı gerektirmeyen yolla yapılır: Pi 5'teki test programı Pixhawk 6C'ye 10 dakika boyunca 10 Hz TIMESYNC sorusu gönderir ve her cevabın gidiş-dönüş süresini kaydeder. Hat gecikmesi ≈ gidiş-dönüş / 2 (router dahil). Rapor: ortanca, %95'lik değer, en büyük. `KISI_BRG` (112 bayt) ile TIMESYNC (30 bayt) arasındaki iletim farkı (82 × 10 bit / 921 600 ≈ 0,9 ms) hesapla eklenir. Sonuç forma yazılır **D14**. (SITL'de görüldü: MAVLink 2 sondaki sıfırları kırptığı için gerçek TIMESYNC paketi ≈ 26 bayt, fark ≈ 0,93 ms; program gerçek boyutu kullanır.)
  - **Aşama 2, m23:** `TAKIP_DRM` PX4'te yazıldıktan sonra her `KISI_BRG` için hat gecikmesi = t3 − (t2 + saat farkı); Aşama 1 ile karşılaştırılır. Sınır: hat ≈ 1–3 ms, saat eşleme hatası ≈ 1 ms; mesaj başına değer kabadır.
  - Ayrı spec gerekmez.
- Gecikme telafisi bu sürümde yoktur (kapsam dışı).

## 6. Davranış kuralları

### 6.1 Kişi yok / geçersiz / eski veri (Karar (öneri kabul); sayılar başlangıç değeri)

| Olay | PX4 davranışı |
|---|---|
| `durum = 1`, bütün kontroller geçti | Veri kullanılır; durum TAKIP |
| `durum = 0` (kişi yok) | "Kişi kayıp" **hemen** başlar (KAYIP_BEKLE) |
| `durum = 2` (geçersiz) | "Kişi kayıp" **hemen** başlar; ret sayılır |
| 0,5 s boyunca kabul edilen mesaj yok **ya da** gerçek yaş ≥ 0,5 s | "Kişi kayıp" başlar |
| "Kişi kayıp" başladıktan 1,0 s sonra hâlâ geçerli veri yok | Hold istenir (HOLD_ISTENDI) |

- Süreler m15'teki `AF_DATA_TOUT` (0,5 s) ve `AF_LOST_T` (1,0 s) parametreleridir; m01 (başarı kriterleri) kesinleşince güncellenir **A2**.
- Gerçek yaş: `saat_eslendi = 1` ve tutarlıysa (şimdi − çekim zamanı), değilse (şimdi − varış) + `yas_ms`.
- Mesaj kişi yokken de aynı frekansta gönderilir; aynı kare iki kez gönderilmez (**Karar (öneri kabul)**).

### 6.2 Pi tarafı kuralları

- İşlenen her kare için bir mesaj: kişi varsa `durum = 1`, yoksa `durum = 0`.
- m10 dönüşümü sonuç vermezse (`None`) ya da karenin yaşı gönderim anında 500 ms'yi geçtiyse `durum = 2` gönderilir; bearing NaN (**Karar (öneri kabul)**: işleme süresi aşımı; 500 ms eşiği **Karar Ö14**).
- Son mesajdan beri 0,2 s boyunca işlenmiş kare çıkmadıysa gönderici **karesiz** bir `durum = 2` mesajı gönderir (zaman alanları NaN) ve kare gelene kadar 0,2 s arayla tekrarlar. Böylece PX4 "Pi çalışıyor ama görüntü yok" ile "bağlantı koptu"yu ayırır (**Karar Ö14**).
- `sira_no` her mesajda (karesiz olanlar dahil) 1 artar.

### 6.3 Mesaj reddetme koşulları (PX4; Karar (öneri kabul))

Kontroller bu sırayla yapılır; ilk başarısız olan mesajı attırır, neden `kontrol_sonuc`'a yazılır ve sayılır. Atılan mesaj hiçbir hesaba girmez.

| Sıra | Kontrol | Kod |
|---|---|---|
| 1 | `name = "KISI_BRG"` ve `array_id = 1` | 1 |
| 2 | `icd_surum = 1` | 10 |
| 3 | İndeks 0–5 ve 10 sonlu ve aralığında | 2 |
| 4 | Oturum ve sıra kuralı (aşağıda) | 4 |
| 5 | `durum = 2` | 11 |
| 6 | `durum = 0` (bozuk veri değil; kişi kayıp başlar) | 6 |
| 7 | `durum = 1`: bearing ve `yas_ms` sonlu; `saat_eslendi = 1` ise çekim zamanı sonlu | 2 |
| 8 | `durum = 1`: bearing normu 1'den en fazla 0,1 sapıyor (PX4 parametresi `AF_NORM_TOL`, m15'teki değer) | 3 |
| 9 | Gerçek yaş < 0,5 s | 5 |
| 10 | Takip modülünün kendi kontrolleri (yerel konum, aşağı bakış açısı, menzil; m15) | 7, 8, 9 |

**Oturum ve sıra kuralı (Karar (öneri kabul); sayısal kural Karar Ö4)**
- `oturum_no` son kabul edilenden farklıysa: Pi yeniden başlamıştır; sıra karşılaştırması yapılmaz, mesaj yeni oturumun ilki sayılır.
- Aynı oturumda: fark = (yeni `sira_no` − önceki) mod 16 777 216. **1 ≤ fark < 8 388 608 ise ileri** (kabul; fark − 1 kayıp mesaj sayısıdır). Aksi hâlde tekrar ya da geri giden mesajdır, atılır. Bu kural 16 777 215 → 0 dönüşünü de doğru sayar (30 Hz'te ≈ 155 saatte bir).
- "Önceki", 1–4. kontrolleri geçen son mesajın numarasıdır (m15'teki kural korunur).
- **Norm toleransı (Karar, 2026-12-08):** m15'teki değer geçerlidir: `AF_NORM_TOL` varsayılanı 0,1 (0,9–1,1 arası kabul), alt sınırı 0,01; m15'te değişiklik gerekmez. İlk öneri olan 1e-3 fazla dar bulundu: Pi vektörü normalize ederek gönderir (float32 hatası ≈ 1e-7), bu kadar sapma beklenmez; gelirse de küçük bir sapma yüzünden mesaj reddedilmesin. Tolerans yalnız bozuk veriyi yakalamak içindir. m15'teki "0,5 s sessizlikten sonra sıra numarasını unut" kuralı oturum numarası geldiği için gereksizdir, kaldırılması önerilir (**Karar Ö15**; Bölüm 9).

### 6.4 Açılış sırası (Karar (öneri kabul))

| Adım | Ne olur |
|---|---|
| 1 | mavlink-router başlar (systemd), PX4 ucunu açar |
| 2 | Gönderici başlar; rastgele `oturum_no` seçer; heartbeat'e başlar (`pi_durum = 0`, başlıyor) |
| 3 | Gönderici PX4'ün heartbeat'ini (kaynak 1/1) görene kadar bekler |
| 4 | Akış isteklerini gönderir (Bölüm 4.1; 350 → −1 dahil); her biri için `COMMAND_ACK` bekler, gelmezse en fazla 3 kez yineler, sonucu kaydeder |
| 5 | TIMESYNC sorularına başlar |
| 6 | Kamera hazır (`pi_durum = 1`), algılama çalışıyor (`pi_durum = 2`); `KISI_BRG` gönderimi başlar. Saat eşlenmeden de gönderilir (`saat_eslendi = 0`) |

OSD ve kayıt programları sıradan bağımsızdır; veri geldikçe çalışırlar, gelmeyen değer için "veri yok" gösterirler.

### 6.5 Yeniden başlama ve bağlantı kaybı (Karar (öneri kabul))

| Olay | Nasıl anlaşılır | Davranış |
|---|---|---|
| Pi (gönderici) yeniden başladı | `oturum_no` değişti | PX4 sıra sayacını sıfırlar, mesajları kabul etmeye devam eder |
| PX4 yeniden başladı | PX4 heartbeat'i kesilip geri geldi; ya da PX4 saati geriye gitti; ya da kapatılmış bir akıştan mesaj geldi | Pi adım 4'ü yineler, `saat_eslendi = 0` yapar, eşlemeyi baştan kurar |
| Pi bağlantısı koptu | Tür 18 heartbeat'i gelmiyor | PX4 `COM_OBC_LOSS_T` sonunda uyarır; `TAKIP_DRM.pi_bagli = 0`; mesaj gelmediği için 0,5 s + 1,0 s kuralı işler |
| Pi hiç bağlanmadı | `pi_bagli = 0` | Pi yokken takip moduna geçişin engellenmesi m15/m16'nın kararıdır **A3** |
| Router yeniden başladı | Kısa veri kesintisi | Programlar UDP ucunda dinlemeye devam eder; kesinti 0,5 s'yi aşarsa PX4'te kişi kayıp başlar |

### 6.6 Pi'den PX4'e izin verilen mesajlar (Karar (öneri kabul); eklemeler Karar Ö16, 2026-12-13)

| Serbest | Yasak |
|---|---|
| `HEARTBEAT` (yalnız gönderici) | Parametre **yazma** (`PARAM_SET` vb.) |
| `TIMESYNC` (yalnız gönderici) | Arm / disarm |
| `DEBUG_FLOAT_ARRAY` `KISI_BRG` (yalnız gönderici) | Mod değiştirme |
| `COMMAND_LONG` içinde yalnız `MAV_CMD_SET_MESSAGE_INTERVAL` (yalnız gönderici) | Görev (mission) komutları |
| Parametre **okuma** (`PARAM_REQUEST_READ`) | `SYSTEM_TIME` (PX4 bu mesajla kendi saatini ayarlayabilir, `mavlink_timesync.cpp:81-103`) — Ö16 |
| | Listede olmayan her mesaj ve komut — Ö16 |

- Ek güvence (Karar Ö16): router'ın PX4 ucunda yalnız serbest listedeki mesaj kimliklerinin çıkmasına izin veren süzgeç; seçilen sürümde **(doğrulanacak) D3**. Süzgeç yoksa kural yine geçerlidir; yalnız zorla uygulanmaz.

### 6.7 Pi tarafı kayıt (Karar (öneri kabul))

- Gönderici, gönderdiği her mesajı `oturum_no`, `sira_no`, t0 / t1 / t2 (Pi saati ve PX4 saatine çevrilmiş hâli), o anki saat farkı ve gidiş-dönüş süresiyle kendi loguna yazar.
- ULog ile eşleştirme `oturum_no` + `sira_no` üzerinden yapılır. Log dosyasının biçimi m17'de belirlenir **A4**. Log dosyaları repoya girmez.

## 7. Sürümleme, test ve doğrulama

### 7.1 Sürümleme ve değişiklik süreci (Karar (öneri kabul))

- ICD sürümü **1** ile başlar; iki mesajın da `data[0]` alanında taşınır. Sürümü uyuşmayan `KISI_BRG` reddedilir (kod 10); sürümü uyuşmayan `TAKIP_DRM`'yi Pi programları kullanmaz ve bunu görünür kılar.
- Mesaj içeriğindeki her değişiklik (alan eklemek dahil) sürümü 1 artırır. Sıra: önce çatıda PR ve repo sorumlusunun onayı, sonra iki alt repo.
- Sabitler (alan indeksleri, sürüm, zaman aşımları, port ve kimlikler) her alt repoda kendi kodunda tutulur; yanında ICD sürümü yorum olarak yazılır. Alt repo kodu çatıdaki dosyaları okumaz.
- Uçuş ve SITL testlerinde kullanılan ICD sürümü `tez-*` tag notuna yazılır.

### 7.2 Ortak test vektörleri (madde 5'in doğrulaması)

Aynı örnek mesajlar iki repoda sınanır: Vision'da pytest (alanlardan pakete ve geri), Autopilot'ta GoogleTest (paketten karara). Vektörlerin asıl kopyası bu spec klasöründe küçük bir metin dosyası olarak durur, alt repolara **kopyalanır**; kopyanın yanına ICD sürümü yazılır (**Karar Ö20**).

| Vektör | İçerik | Beklenen |
|---|---|---|
| TV1 | Geçerli: `durum = 1`, bearing (0,8; 0; 0,6), tilt −35,0, saat eşlenmiş | Kabul (0); paket 112 bayt |
| TV2 | Kişi yok: `durum = 0`, bearing / güven / kutu NaN | Kod 6; kişi kayıp hemen |
| TV3 | Karesiz geçersiz: `durum = 2`, zaman alanları NaN | Kod 11 |
| TV4 | Saat eşlenmemiş: `saat_eslendi = 0`, çekim zamanı NaN, `yas_ms = 60` | Kabul; gecikme yöntemi 1 |
| TV5 | Sıra başa dönüyor: 16 777 215 ardından 0 | İkisi de kabul |
| TV6 | Oturum değişiyor, `sira_no` küçülüyor | Kabul |
| TV7 | Aynı oturumda `sira_no` tekrar / geri | Kod 4 |
| TV8 | `icd_surum = 2` | Kod 10 |
| TV9 | `durum = 1` ama `brg_y` NaN | Kod 2 |
| TV10 | Bearing normu 1,2 (tolerans 0,1'in dışında) | Kod 3 |
| TV11 | `yas_ms = 600` | Kod 5 |
| TV12 | Çekim zamanı bölme: 12 345,678901 s → `cekim_s = 12345`, `cekim_us = 678901` | Geri birleştirme hatasız |
| TV13 | `TAKIP_DRM` örneği: TAKIP, bütün alanlar dolu | Pi tarafı çözümleme; paket 124 bayt |
| TV14 | `TAKIP_DRM` örneği: PASIF, hiç kabul yok (indeks 14–22 NaN) | Pi tarafı "veri yok" |

### 7.3 Madde 4 SITL "gönder–logla" doğrulaması

- Düzen: Gazebo Harmonic SITL + mavlink-router (PX4 ucu UDP 14540) + laptoptan pymavlink 2.4.50 ile 14601 üzerinden TV1, 10 Hz.
- Görülecekler: (a) PX4'te `debug_array` konusunda `KISI_BRG`, kimlik 1 ve gönderilen değerler; (b) ULog'da aynı kayıtlar; (c) gönderilen / alınan mesaj sayısı; (d) yankı isteği öncesi geri gelen `KISI_BRG`, istekten sonra gelmediği; (e) `SET_MESSAGE_INTERVAL`'in HEARTBEAT için reddedildiği ve `mavlink stream` ile 5 Hz olduğu (D4).
- **Düzeltme (Karar Ö19, 2026-12-13):** `debug_array` varsayılan olarak loglanmaz; yalnız `SDLOG_PROFILE`'ın 5. biti (Debug) açıkken loglanır (`src/modules/logger/logged_topics.cpp:289-294, 569-570`; varsayılan 1, `logger/module.yaml:71-104`; SITL 131, `init.d-posix/rcS:182`). Doğrulamada bu bit açılır (SITL'de 163). Uçuşta ham girdinin kaydı `auto_follow_status` üzerinden olur (m15).
- Sonuçlar bu spec'in `implementation/` klasörüne yazılır; `.ulg` dosyası repoya girmez.
- **Sonuç (2026-12-13): (a)–(e) geçti**; `TAKIP_DRM`'nin 10 Hz sürmesi m15'e kaldı. Ayrıntı: [`implementation/01-laptop-sitl-dogrulamasi.md`](implementation/01-laptop-sitl-dogrulamasi.md). Uyumlu sürüm etiketi `tez-icd-sitl-1`.

### 7.4 mavlink-router sürümü ve Trixie doğrulaması (Açık → Karar Ö17)

- **Kesin (2026-12-13):** mavlink-router **v4** (`42529d55b6`) etiketi (projenin son yayını; https://github.com/mavlink-router/mavlink-router/releases), kaynaktan derleme. Kullanılmadan önce etiket ve commit özeti `Autopilot/tez/env/VERSIONS.md`'ye, özeti `docs/02-ortak-yazilim-surumleri.md` ve `agent-os/product/tech-stack.md`'ye aynı PR'da yazılır (kural 4). Laptopta (SITL) ve Pi'de aynı sürüm kullanılır. Laptopta derlendi ve sürüm dosyalarına yazıldı; dosyalar Vision `pi/mavlink-router/`.
- Pi OS Trixie'de doğrulanacaklar **D3**: derleme ve kurulum; systemd servisi ve otomatik yeniden başlama; seri uç 921600; Bölüm 2.3'teki uçlar; bir program kapalıyken diğerlerinin çalışması; yerel uçlar arası iletim; çıkış süzgeci; en az 30 dakikalık kesintisiz çalışma.
- **Doğrulama donanımı (Karar, 2026-12-13; 2026-12-08 tarihli "Pi 3B" kararının yerine geçer):** Repo sorumlusunun elinde Raspberry Pi ve Pixhawk yoktur. İş ikiye bölünür:
  - **Laptop (bu spec'in görevi):** mavlink-router laptopa kurulur, PX4 ucu Gazebo Harmonic SITL'e (UDP 14540) bağlanır. D4 (Bölüm 7.3), D3'ün donanım gerektirmeyen maddeleri (ayar dosyası, uçlar arası iletim, bir program kapalıyken diğerlerinin çalışması, çıkış süzgeci) ve Ö17'deki etiket/derleme kontrolü burada yapılır.
  - **Pi 5 + Pixhawk 6C (ekip üyesi):** Bu donanım bir ekip üyesindedir. Spec ona yalnız denemek kalacak bir paket hazırlar: router ayar dosyası, systemd servis dosyası, test göndericisi, adım adım doğrulama listesi (komut, beklenen çıktı, olmazsa ne yapılır) ve sonuç formu. Pi OS Trixie'de derleme ve kurulum, servis ve otomatik yeniden başlama, 30 dakikalık kesintisiz çalışma (D3), Pi 5 UART ve `config.txt` ayarı (D1), TELEM2 pin sırası ve 921600 baud gerçek seri hat (D2) bu pakette doğrulanır. Sonuçlar bu spec'in `implementation/` klasörüne yazılır.
- **Yedek plan B:** kurulamaz ya da kararsız çıkarsa aynı uç ve kimlik tablosunu sağlayan kendi Python köprümüz (pyserial 3.5 + UDP) yazılır; ICD'nin geri kalanı değişmez.

## 8. İzlenebilirlik

### 8.1 m15 istekleri (Autopilot `origin/ozellik/m15-takip-kodu`, `planning/requirements.md`)

| İstek (m15 bölümü) | Karşılandı mı | Mesaj / alan |
|---|---|---|
| Body FRD birim doğrultu (3.4) | Evet | `KISI_BRG.brg_x/y/z` |
| Yaş [ms] (3.4, 3.13) | Evet | `KISI_BRG.yas_ms` |
| Sıra numarası; float32 kesinliği (3.4, 3.7) | Evet | `KISI_BRG.sira_no` + başa dönme kuralı (6.3) |
| Kişi var / yok bayrağı (3.4, 3.13) | Evet, genişletildi | `KISI_BRG.durum` (0 / 1 / 2) |
| Ada göre süzme; ad ≤ 9 karakter; `array_id` (3.4) | Evet | `name = KISI_BRG`, `array_id = 1` |
| MAVLink 2 zorunluluğu; yeni MAVLink mesajı yok (3.4) | Evet | Bölüm 1.2 |
| `CONSTRAINED_FLASH` notu (3.4) | Evet | Bölüm 1.2 |
| Frekans 10–30 Hz (3.4) | Evet | Bölüm 3.1 |
| Sonluluk, norm, ad, yaş, sıra kontrolleri; atılan mesajın sayılması (3.7) | Evet | Bölüm 6.3; `TAKIP_DRM.kontrol_sonuc`, `ret_sayisi` |
| Aşağı bakış açısı, menzil, yerel konum kontrolleri (3.7) | Modül içi; sonucu taşınır | `kontrol_sonuc` 7, 8, 9 |
| Süreler 0,5 s / 1,0 s (3.7) | Evet | Bölüm 6.1 |
| Gerçek yaşa göre eskilik kontrolü (3.13) | Evet, güçlendi | Bölüm 6.1 (mutlak çekim zamanı + yaş yedeği) |
| Gecikmenin loglanması (3.13) | Evet | `auto_follow_status` + `TAKIP_DRM.gecikme_ms`, `islem_ms` |
| "Pi mutlak saat gönderirse yalnız girdi okuyan kısım değişir" (3.13) | Evet | `cekim_s` / `cekim_us`, `saat_eslendi` |
| Yeniden başlayan Pi'nin kabulü (spec Bölüm 2) | Evet | `oturum_no` |
| Geçici gönderici ve SITL bağlantısı; bozuk veri birim testleri (3.12, spec Bölüm 11) | Evet | Bölüm 2.3 (uç 14601), 7.2 (ortak vektörler) |
| Vision ile girdi biçimi anlaşması (Bölüm 10, "ICD" satırı) | Evet | Bölüm 3 |
| Eksen eşlemesi m10 ile (V6) | Varsayım | Bölüm 10 (m03'e kadar) |
| Kamera eğiminin kaynağı (Bölüm 10, "m06" satırı) | Evet | `KISI_BRG.tilt_deg`; kullanımı **A6** |

### 8.2 m24-osd istekleri (Vision `origin/ozellik/m24-osd`, `planning/grill-me-notlari.md`, "ICD için" bölümü)

| OSD isteği | Karşılandı mı | Mesaj / alan (ICD hızı) |
|---|---|---|
| 1 Batarya voltajı (en az 1–2 Hz) | Evet | `SYS_STATUS.voltage_battery` (5 Hz) |
| 1 Hücre sayısı (bir kez) | Evet | Parametre okuma `BAT1_N_CELLS` (izin listesinde) |
| 2 Uçuş süresi, 13 arm / disarm, 5 uçuş modu (5 Hz istendi) | Evet; yöntem değişti (Ö10) | `HEARTBEAT` 5 Hz (PX4 açılış ayarı) + `TAKIP_DRM.arac_arm`, `nav_state` (10 Hz) |
| 5 Mod adları | Evet | `AVAILABLE_MODES` (0,3 Hz); AUTO FOLLOW'un numarası `TAKIP_DRM.mod_nav_state` |
| 3 Hız (5 Hz) | Evet | `VFR_HUD.groundspeed` (10 Hz) |
| 4 İrtifa (5 Hz) | Evet | `GLOBAL_POSITION_INT.relative_alt` (10 Hz) |
| 7 Pusula (10 Hz; 20–30 Hz iyi) | Evet | `ATTITUDE.yaw` (50 Hz) |
| 8 Eve uzaklık ve ok | Evet | `HOME_POSITION` (0,5 Hz) + `GLOBAL_POSITION_INT` (10 Hz) |
| 9 GPS (1 Hz) | Evet | `GPS_RAW_INT` (her yeni veride) |
| 11 RSSI (2 Hz) | Evet | `RC_CHANNELS.rssi` (5 Hz) |
| 6 AUTO FOLLOW durumu | Evet | `TAKIP_DRM.takip_durum`, `mod_aktif` |
| 12 Debug frame seçimi | Evet | `TAKIP_DRM.debug_frame`; açılışta parametre okuma serbest |
| 12 NED x, y (filtreli; farkı PX4 alsın) | Evet | `TAKIP_DRM.ned_x`, `ned_y` |
| 12 NED z | Evet | `TAKIP_DRM.ned_z` |
| 12 Mesafe (filtreli) | Evet | `TAKIP_DRM.mesafe_filtreli_m` |
| 12 Mesafe (ham) | Evet | `TAKIP_DRM.mesafe_ham_m` |
| 12 `lat` (gecikme) | Evet | `TAKIP_DRM.gecikme_ms` (+ `islem_ms`, `gecikme_yontem`) |
| 10 Kutu ve güven; 12 kamera / body değerleri | Pi'nin kendi verisi | `KISI_BRG.kutu_*`, `guven`, `brg_*` (OSD router üzerinden de okuyabilir, D3) |
| Açılışta HEARTBEAT 5 Hz isteği | Yöntem değişti (Ö10) | PX4 açılış ayarı; Pi'den istenemez |
| Ağır akışların seyreltilmesi | Evet | Bölüm 4.1 kapatılanlar listesi |
| Açık konu: baud ve `MAV_1_RATE` | Evet | 921600; 46080 (Ö9) |
| Açık konu: bağlantının paylaşımı | Evet (öneriden farklı) | mavlink-router (**Karar**); OSD ayrı programdır, ucu 14602 |
| Açık konu: kapatılacak akışlar | Evet | Bölüm 4.1 |
| Açık konu: takip durumu taşıyıcısı ve adı | Evet | Yeni stream + `DEBUG_FLOAT_ARRAY`, `TAKIP_DRM` / 2 |

## 9. Uyarlanacaklar listesi (Karar)

ICD bir standarttır; mevcut mesajlaşma buna göre yeniden yazılır. Her uyarlama kendi repo ve maddesinin dalında, main'e girmeden önce, ayrı PR ile yapılır. Bu spec yalnız listeyi verir. Sorumlular git geçmişine göre yazıldı **(doğrulanacak) D9**.

| Repo / dal | Dosya | Ne değişecek | Sorumlu |
|---|---|---|---|
| Autopilot `ozellik/m06-sim-ortami` | `TEZ_LOS` / `DEBUG_VECT` göndericisi; `--takip tez_los` seçeneği; CSV sütunları `los_govde_*`, `hedef_kutu_*`; `EKIP_ICIN_OZET.md` | Gönderici `KISI_BRG` düzenine geçer; bağlantı 14540 yerine router ucu 14601; eski adlar `terimler.md`'ye göre değişir | Ahmet Kazal (D9) |
| Autopilot `ozellik/m15-takip-kodu` | `src/modules/auto_follow/*` | Girdi: `AF_LOS` düzeni → Bölüm 3.2; `array_id`, sürüm, oturum, başa dönme, `durum` 0/1/2, mutlak çekim zamanı; "sessizlikte sıra unutma" kuralı (Ö15) | Yusuf Kurt (D9) |
| aynı | `msg/AutoFollowStatus.msg`, `log-sozlugu.md`, `tez/analiz/af_log_analiz.py` | Yeni alanlar (Bölüm 4.2) ve eski adlar: `los_*`, `target_*`, `CHECK_NO_TARGET` vb. → `terimler.md`'ye uygun adlar; kod 10 ve 11 | Yusuf Kurt (D9) |
| aynı | `src/modules/mavlink/` (3 dosya, Bölüm 4.3), `tez/pin/allowed-paths.txt` talebi | Takip durumu stream'i; kilit listesi talebine mavlink yolları eklenir; flash ölçümü | Yusuf Kurt; onay repo sorumlusu |
| aynı | `tez/sitl/af_los_gonder.py` | Ad ve düzen ICD'ye göre; router ucu 14601; ortak test vektörleri | Yusuf Kurt (D9) |
| aynı | `AF_*` parametre adları ve spec ifadeleri | `terimler.md`'ye göre gözden geçirme | Yusuf Kurt (D9) |
| aynı | m15 `spec.md` Varsayım V1 | "FC montaj açısını bilmez" **artık geçerli değil**: tilt açısı her mesajda geliyor (`tilt_deg`, derece). V2 (taşıma) ve Açık A5 bu ICD ile kapanır | Yusuf Kurt (D9) |
| Vision `ozellik/m10-piksel-body-frame` | `src/vision/gorus_dogrultusu.py` (1 yer), `tests/test_kamera_profili.py` (3 yer), spec ifadeleri | Eski terimler → kişi doğrultusu; docstring'deki ICD atfı bu dokümana | Yusuf Emre Ortatepe (D9) |
| aynı | Kamera profili (`config/kamera/*.yaml` → `montaj.pitch`) ve onu okuyan kod/testler | Tilt açısı **radyan yerine derece** tutulur ve `KISI_BRG.tilt_deg` olarak derece gönderilir (Karar, 2026-12-08). İç hesaplarda radyana çevirme kod içinde yapılır; işaret kuralı değişmez | Yusuf Emre Ortatepe (D9) |
| Vision `origin/ozellik/m24-osd` | Spec'in Varsayımlar bölümü | ICD'ye göre: ayrı program + uç 14602, `TAKIP_DRM` alanları, HEARTBEAT yöntemi, eski terimler | Yusuf Kurt (D9) |
| Çatı `agent-os-profilleri/auto-follow/standards/python/companion.md` | "MAVLink bağlantısı" satırı | `udp:127.0.0.1:14540 ↔ /dev/ttyAMA0` yerine router uçları (Bölüm 2.3) | Repo sorumlusu |
| Autopilot ve Vision (derlenmiş standartlar) | `agent-os/standards/` | `terimler.md`, `haberlesme.md` ve güncellenen `companion.md` alt repolara derlenir (`kurulum/agent-os-derle.sh`) | Repo sorumlusu |
| Vision m24 (OSD), m26 (kayıt) ve MAVLink okuyan her Pi programı | pymavlink sözlük seçimi | `pymavlink.dialects.v20.development` kullanılır, `common` değil: pymavlink 2.4.50'nin `common`'ında PX4 v1.17.0'ın gönderdiği `AVAILABLE_MODES` (435) ve `CURRENT_MODE` (436) yok (SITL'de görüldü; `vision.icd` bu sözlüğü kullanır). OSD parametre okurken cevap gelmezse birkaç saniye arayla yineler: PX4 aynı parametrenin art arda okunmasına her zaman cevap vermiyor (router'sız da aynı) | m24, m26 sorumluları |
| Çatı ve Autopilot sürüm dosyaları | `VERSIONS.md`, `docs/02-ortak-yazilim-surumleri.md`, `agent-os/product/tech-stack.md` | mavlink-router sürümü; "Pi ↔ Pixhawk haberleşme yöntemi ve ICD" satırının "Kesin"e alınması | Repo sorumlusu |

## 10. Varsayımlar

m03 (frame ortak spec'i) yazılana kadar geçerlidir; m03 yazılınca ICD ona göre güncellenir ve sürüm artar.

| # | Varsayım |
|---|---|
| V1 | Body frame PX4 FRD'dir (x ileri, y sağ, z aşağı). Bearing'in orijini body orijinidir; kamera ile gövde arasındaki öteleme ihmal edilir (m10 ile aynı) |
| V2 | Birimler SI'dır. Süreler ms, çekim ve varış zamanının kalan kısmı µs (float32'ye sığması için) |
| V3 | Güven skoru 0–1. Kutu tam kare boyutuna göre normalize, 0–1; orijin sol üst (Bölüm 3.2) |
| V4 | Tilt açısı derece; pozitif = optik eksen yukarı (m10 kuralı) |
| V5 | NED yalnız `TAKIP_DRM`'deki vektör için kullanılır: PX4 yerel konum frame'i (x kuzey, y doğu, z aşağı) |
| V6 | Piksel kuralı OpenCV'dir (orijin sol üst, u sağa, v aşağı) |

## 11. Açık konular ve doğrulanacaklar

| # | Konu | Nerede kapanır |
|---|---|---|
| A1 | Frame, eksen ve işaret tanımlarının kesinleşmesi | m03 |
| A2 | 0,5 s / 1,0 s ve diğer başlangıç sayılarının son değerleri | m01 |
| A3 | Pi bağlı değilken takip moduna geçişin engellenmesi | m15 / m16 |
| A4 | Pi log dosyasının biçimi | m17 |
| A5 | Debug frame parametresinin adı | m15 / m24 |
| A6 | PX4'ün `tilt_deg`'i kontrolde nasıl kullanacağı (ör. takip açısı parametresinin yerine) | m13 / m15 |
| D1 | Pi 5'te UART, pinler, `config.txt` ayarı, 921600 baud | Ekip üyesinin doğrulama paketi (Bölüm 7.4) |
| D2 | TELEM2 pin 1 / 4 / 5 sırası | Holybro pin şeması; ekip üyesinin doğrulama paketi (Bölüm 7.4) |
| D3 | mavlink-router: Trixie'de derleme, ayar yazımı, yerel uçlar arası iletim, çıkış süzgeci, kararlılık | **Laptop kısmı geçti (2026-12-13)**: ayar yazımı, uçlar arası iletim, bir program kapalıyken diğerleri, router yeniden başlama, çıkış süzgeci (`implementation/01`). Trixie'de derleme, servis, 30 dk: ekip üyesinin paketi |
| D4 | SITL: yankı isteği yalnız yankıyı kapatıyor; HEARTBEAT isteği reddediliyor; `mavlink stream` ile 5 Hz | **SITL kısmı geçti (2026-12-13)**; `TAKIP_DRM`'nin yankı kapatıldıktan sonra sürmesi m15 |
| D5 | Yeni stream ve alanların flash maliyeti | m15 |
| D6 | 6C firmware'inde `CONSTRAINED_FLASH` kapalı, işleyici derli | m14, m23 |
| D7 | Kamera sensör zaman damgasının Pi saatine bağlanması | m12 / m23 |
| D8 | GPS alıcısının güncelleme hızı (`GPS_RAW_INT` yükü) | m23 |
| D9 | Uyarlama sorumluları | Repo sorumlusu |
| D10 | Gerçek mesaj frekansı (10–30 Hz) | m23 |
| D11 | `pi_bagli`'nin `telemetry_status`'tan okunması | m15 |
| D12 | SD karttaki `etc/extras.txt` ile HEARTBEAT 5 Hz | m23 |
| D13 | Varsayılan akışların gerçek toplamı (`mavlink status`) | m23 |
| D14 | Hat gecikmesi: TIMESYNC gidiş-dönüşüyle (Aşama 1), mesaj başına (Aşama 2) | Ekip üyesinin doğrulama paketi (Bölüm 5.4); Aşama 2 m23 |

## Mevcut koddan yararlanma

**PX4 v1.17.0 hazır parçaları (kilitli, salt okunur)**
- `DEBUG_FLOAT_ARRAY` alıcısı → `debug_array` (`mavlink_receiver.cpp:2815-2832`); yeni mesaj ya da dialect gerekmez.
- Onboard modu akışları ve `SET_MESSAGE_INTERVAL` (`mavlink_main.cpp:1474-1544`, `mavlink_receiver.cpp:2245-2290`).
- TIMESYNC (`mavlink_timesync.cpp`, `streams/TIMESYNC.hpp`) ve onboard controller heartbeat izleme (`Commander.cpp:2795-2869`).
- Aynı kimlikli iki stream örneği: `streams/SERVO_OUTPUT_RAW.hpp`; yeni stream için kalıp `streams/DEBUG_FLOAT_ARRAY.hpp`.

**m15 takip kodu (Autopilot `origin/ozellik/m15-takip-kodu`)**
- `auto_follow_status` konusu `TAKIP_DRM`'nin tek kaynağıdır; doğrulama sırası ve sayaçlar Bölüm 6.3'ün temelidir.
- `tez/sitl/af_los_gonder.py` madde 4 doğrulaması ve test vektörü gönderimi için uyarlanır.
- Flash ölçüm tablosu ve kilit listesi talebi yöntemi aynen sürdürülür.

**m10 piksel → body frame (Vision `origin/ozellik/m10-piksel-body-frame`)**
- `pikselden_govde_dogrultusu` çıktısı `brg_x/y/z`'nin doğrudan kaynağıdır; `None` sonucu `durum = 2`'ye karşılık gelir.
- Kamera profili YAML'ındaki `montaj.pitch` `tilt_deg`'in, `genislik` / `yukseklik` kutu normalizasyonunun kaynağıdır.

**m24-osd ihtiyaç listesi (Vision `origin/ozellik/m24-osd`)**
- Akış tablosunun ve `TAKIP_DRM` alanlarının içeriğini belirledi; darboğaz hesabı Bölüm 4.1'in girdisidir.

**m06 simülasyon ortamı (Autopilot `ozellik/m06-sim-ortami`)**
- Mevcut gönderici, `--gecikme-ms` seçeneği ve `dogru_cevap.csv` ICD mesajına uyarlanarak SITL senaryolarında kullanılır.

## Kapsam dışı

- Kontrol algoritması (m13) ve gecikme telafisi.
- PX4 takip modülü kodu ve yeni stream'in kodu (m15/m16); Vision gönderici kodu (m12); OSD kodu (m24).
- Takip edilecek kişinin seçimi (m11); kişi sayısı ve takip kimliği alanları.
- Mesafe tahmini (yuva ayrıldı, NaN gönderilir).
- m03 frame ortak spec'inin kendisi.
- Bölüm 9'daki uyarlamaların kendisi; bu spec yalnız listeyi verir.
- PX4 parametrelerinin araca uygulanması ve gerçek kart doğrulamaları (m16/m23); flash'ta yer açma (m14).
- Pi'den mod değiştirme, arm/disarm, parametre yazma; QGC'nin Pi üzerinden bağlanması; görüntü aktarımı.
- Yeni MAVLink mesajı ya da dialect; mesaj imzalama; ROS 2 / uXRCE-DDS.
- Pi log dosyası biçimi (m17).

## 12. Öneriler ve kararları (onay turu 2026-12-13 kapandı)

Bu tabloda **Karar** yazan satırlar repo sorumlusunca onaylanmıştır; metindeki "Karar Ö*n*" etiketleri o satırlar için **Karar** olarak okunur. Etiketi olmayan satırlar hâlâ onay bekler.

| # | Öneri | Bölüm |
|---|---|---|
| Ö1 | ~~Öneri~~ → **Karar (2026-12-12):** Pi → PX4 `KISI_BRG` / `array_id` 1; PX4 → Pi `TAKIP_DRM` / `array_id` 2. Daha genel bir ad (`KISI_ALGI`) ve mesajı bölme seçeneği değerlendirildi, ikisi de seçilmedi: `debug_array` konusunda kuyruk olmadığı için aynı kareye ait iki mesaj birbirini ezebilir; tek mesaj kareyi bölünmeden taşır | 3.1, 4.2 |
| Ö2 | **Karar (2026-12-12).** `KISI_BRG` alan düzeni: 20 alan, sürüm ilk alanda, `pi_durum` dahil; paket 112 bayt | 3.2 |
| Ö3 | **Karar (2026-12-13).** Mutlak çekim zamanı iki alanda: tam saniye + mikrosaniye kalanı ; hat gecikmesi iki aşamada ölçülür (Aşama 1 ekip üyesi paketinde TIMESYNC gidiş-dönüşü, Aşama 2 m23) | 3.2, 5.4 |
| Ö4 | **Karar (2026-12-12).** `sira_no` 0 … 16 777 215, modüler "ileri" kuralı; `oturum_no` 1 … 16 777 215 | 3.2, 6.3 |
| Ö5 | ~~Tilt: radyan~~ → **Karar (2026-12-08): derece**, aşağı eğik = negatif; Vision tarafı uyarlanır | 3.2 |
| Ö6 | **Karar (2026-12-12).** Kutu: orijin sol üst; (`u0`, `v0`) sol üst, (`u1`, `v1`) sağ alt; tam kare boyutuna bölünür | 3.2 |
| Ö7 | **Karar (2026-12-12).** Kimlikler (sysid 1; compid 191 / 157 / 155 / 25) ve UDP uçları 14601–14604; router program uçlarına kendisi gönderir | 2.3, 2.4 |
| Ö8 | **Karar (2026-12-13).** Akış hızları (`ATTITUDE` 50, `GLOBAL_POSITION_INT` 10, `LOCAL_POSITION_NED` 10, `RC_CHANNELS` 5 Hz) ve kapatılan akışlar listesi | 4.1 |
| Ö9 | **Karar (2026-12-12).** `MAV_1_RATE = 46080` B/s | 1.2, 4.1 |
| Ö10 | **Karar (2026-12-12).** 5 Hz kalır. HEARTBEAT 5 Hz Pi'den istenemiyor (kaynakta reddediliyor): PX4 açılışında `mavlink stream` ile ayarlanır; ayrıca `TAKIP_DRM`'ye `arac_arm` ve `nav_state` eklenir | 4.1 |
| Ö11 | **Karar (2026-12-12).** Yankı çözümü: ayrı stream + ayrı uORB kaynağı + listede sıra + Onboard profiline 10 Hz + Pi'de `SET_MESSAGE_INTERVAL(350, −1)` ve ad/kimlik süzgeci; üç kilitli mavlink dosyası | 4.3 |
| Ö12 | **Karar (2026-12-12).** Uçuş modu ve arm bilgisi OSD için zorunludur (`nav_state`, `mod_aktif`, `arac_arm`). `TAKIP_DRM` alan düzeni: 23 alan; `kontrol_sonuc` kodları (10 ve 11 yeni); paket 124 bayt | 4.2 |
| Ö13 | **Karar (2026-12-13).** Zaman eşleme sayıları: Pi sorusu 10 Hz; gidiş-dönüş ≤ 20 ms; en az 10 cevap; 5 s tazelik; 100 ms tutarlılık eşiği; saat farkı son 10 iyi cevabın ortancası (kayan pencere), kayma ayrıca izlenmez | 5.2–5.4 |
| Ö14 | **Karar (2026-12-12).** Pi tarafı süreler: yaş > 500 ms → `durum = 2`; 0,2 s karesiz → karesiz `durum = 2` mesajı | 6.2 |
| Ö15 | **Karar (2026-12-12).** m15 uyarlaması: "sessizlikte sıra unutma" kuralı kaldırılır. ~~Norm toleransı 1e-3~~ → **Karar (2026-12-08): m15'teki 0,1 kalır** | 6.3, 9 |
| Ö16 | **Karar (2026-12-13).** Yasak listesine `SYSTEM_TIME` ve "listede olmayan her şey" eklenir; router'da çıkış süzgeci | 6.6 |
| Ö17 | **Karar (2026-12-12).** Etiket ve derleme önce laptopta (SITL) görülür, sonra `VERSIONS.md`'ye yazılır. mavlink-router v4, kaynaktan derleme; laptop ve Pi'de aynı sürüm | 7.4 |
| Ö18 | **Karar (2026-12-12).** OSD ve kayıt programları heartbeat göndermez | 2.4 |
| Ö19 | **Karar (2026-12-13).** Madde 4 doğrulamasında `SDLOG_PROFILE` Debug biti açılır (`debug_array` varsayılan olarak loglanmıyor) | 7.3 |
| Ö20 | **Karar (2026-12-12).** Test vektörlerinin asıl kopyası bu spec klasöründe; alt repolara kopyalanır | 7.2 |
| Ö21 | **Karar (2026-12-13).** `KISI_BRG.time_usec` = çekim zamanı (PX4 saati); PX4 kullanmaz, yalnız Pi kaydı için | 3.1 |

### 12.1 Onay turunun kapanışı (2026-12-13)

21 önerinin hepsi karara bağlandı. Son tur (2026-12-12 / 13) özeti:

- **Ö3:** Repo sorumlusu hat gecikmesinin ölçülmesini istedi. Karar: iki aşama (Bölüm 5.4); Aşama 1 ekip üyesinin paketinde, PX4 kodu gerektirmez.
- **Ö8:** Fazla akışlar sorun değildir; kapatmak iyileştirmedir (Pi'de ≈ 450 yerine ≈ 130 paket/s). Onaylandı.
- **Ö13:** "Interpolasyon" sorusu: PX4'ün filtresi kaymayı da izler; Pi'de 10 Hz ölçüm ve ≈ 1 s pencere ile ortanca yeterlidir (Bölüm 5.3). Onaylandı.
- **Ö16, Ö19, Ö21:** Onaylandı (`time_usec` = çekim zamanı).

**Konuşulan, tabloya girmeyen noktalar**

- **Mesaj frekansı (Bölüm 3.1).** Sabit bir Hz seçilmedi; kural "işlenen kare başına bir mesaj"dır. 10–30 Hz aralığı ölçüme dayanmaz; gerçek değer m23'te ölçülür (D10).
- **HEARTBEAT 5 Hz (Ö10).** Bilinen sakıncası yoktur (105 B/s; yalnız TELEM2). SITL'de görülecek (D4).
- **Bilgilendirme dokümanı.** `docs/teknik/mavlink-frame-yapisi.md` (PDF'i aynı klasörde).

**Doğrulama planı (Bölüm 7.4)**

- Laptop kısmı bu spec'in görevidir: mavlink-router + Gazebo Harmonic SITL.
- Pi kısmını Raspberry Pi 5 ve Pixhawk 6C'si olan bir ekip üyesi yapar: D1, D2, D3'ün donanım maddeleri ve D14 Aşama 1. Spec ona hazır paket verir (ayar dosyası, servis dosyası, test programları, adım adım liste, sonuç formu).

**Sıradaki adım:** `/agent-os:create-tasks`: laptop doğrulaması, ekip üyesi için doğrulama paketi, test vektörleri.
