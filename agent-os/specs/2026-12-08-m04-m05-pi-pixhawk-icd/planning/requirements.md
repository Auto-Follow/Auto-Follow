# Spec Requirements: m04 + m05 — Pi ↔ Pixhawk haberleşme yöntemi ve ICD

> Etiketler:
> - **Karar**: repo sorumlusu açıkça seçti.
> - **Karar (öneri kabul)**: önerilen varsayılan itirazsız kabul edildi.
> - **Varsayım**: m03 (frame ortak spec'i) yazılana kadar geçerli.
> - **Açık**: write-spec'te ya da ilgili maddede kararlaştırılacak.
> - **(doğrulanacak)**: kaynakta ya da donanımda kontrol edilecek.
>
> İsimlendirme `agent-os/standards/global/terimler.md`'ye, mesajlaşma kuralları `agent-os/standards/global/haberlesme.md`'ye uyar. Eski adlar (`TEZ_LOS`, `AF_LOS`, `los_govde_*`, `hedef_kutu_*`) bu dosyada yalnızca değiştirilecek mevcut adlar olarak geçer.

## Initial Description

Yol haritası madde 4 + 5 birleşik spec: Pi ↔ Pixhawk haberleşme yöntemi ve ICD (çatı repo, ortak spec).

Konuşmada netleşen kararlar:

1. **Fiziksel bağlantı:** Pi 5 UART → Pixhawk 6C TELEM2 (UART5, `/dev/ttyS3`, 3.3 V). USB uçuşta kullanılmaz, yalnızca bench ve hata ayıklama için kullanılır. Gerekçeler:
   - `CBRK_USB_CHK` varsayılanı 197848 olduğu için kontrol kapalı, ama PX4 "Flying with USB is not safe" uyarısı veriyor.
   - USB bağlıyken kritik batarya uyarı sesi ve avionik voltaj kontrolü atlanıyor.
   - Araç arm'lıyken USB yeniden yapılandırılmıyor.
   - Çift 5 V besleme oluşuyor.
2. **Kontrol PX4'te çalışır.** Pi yalnızca görüntüden çıkan bilgiyi gönderir (yaklaşım A).
3. **Mesaj:** `DEBUG_FLOAT_ARRAY` → uORB `debug_array` (58 float, id, name; ULog'da varsayılan olarak kayıtlı; başka modül okumuyor). PX4 timestamp'i alım anı olarak yazıyor; bu yüzden çekim zamanı ve gecikme dizinin içinde taşınmalı.
   - Elenen adaylar:
     - `DEBUG_VECT`: yalnızca 3 float.
     - `NAMED_VALUE_FLOAT`: tek değer.
     - `LANDING_TARGET`: iniş anlamı taşıyor, precland ve estimator'da yan etkisi var, yalnızca LOCAL_NED.
     - `FOLLOW_TARGET`: GPS lat/lon bekliyor.

Açık sorular: dizinin alan düzeni, Pi çıktısının türü (m10 ile ilişkisi), frame ve birim, frekans, zaman damgası, kişi yok / eski veri davranışı, baud rate, ICD sürümleme.

## Requirements Discussion

Not: Cevaplar repo sorumlusundan koordinatör aracılığıyla iletildi. İlk soru listesi yeni kararlar (iki yönlü haberleşme, `terimler.md`, ICD'nin standart olması) nedeniyle güncellendi. Aşağıdaki numaralar güncel listeye aittir.

### First Round Questions

**Q1:** Pi → PX4 içerik: m10'un body FRD birim kişi doğrultusu (bearing x, y, z), montaj açısı Pi'de uygulanmış, attitude kullanılmıyor, piksel sapması yok, mesafe yuvası NaN. Uygun mu?
**Answer:** Kabul (**Karar (öneri kabul)**). Ek olarak şu alanlar da gönderilecek (**Karar**):
- confidence (modelin güven skoru, 0–1)
- kamera tilt montaj açısı (yalnızca tilt, her mesajda)
- PX4 saatine çevrilmiş mutlak kare çekim zamanı (TIMESYNC ile)
- yaş (ms), yedek olarak; kullanıcı ifadesi: "önerini uygulayalım"
- hattaki ara zaman damgaları (çekim → algılama bitti → gönderim)

**Q2:** Mesaj `DEBUG_FLOAT_ARRAY`, `name="KISI_BRG"`, `array_id=1`; PX4 ikisiyle süzer; alan düzeni önerildi (bearing, yaş, sıra no, durum, sürüm, güven, kutu, mesafe). Uygun mu?
**Answer:** Mesaj türü, `name` önerisi ve `array_id` kabul (**Karar (öneri kabul)**). Adın kesinleşmesi ve kesin alan indeksleri write-spec'te belirlenir.

**Q3:** PX4 → Pi: Onboard modunun standart mesajları kullanılsın; Pi gereksiz akışları `SET_MESSAGE_INTERVAL` ile kapatsın. Uygun mu? Başka bilgi gerekli mi?
**Answer:** Haberleşme **iki yönlüdür** (**Karar**). Pi attitude'u bilir (**Karar**). OSD çizimi Pi'de yapılacak; bu yüzden bu verilerin Pi'de mevcut olması gerekiyor (kullanıcı vurgusu). Mesaj tablosu, ağır akışların kapatılması ve HEARTBEAT'in 5 Hz'e çıkarılması kabul (**Karar (öneri kabul)**). Mod ve mod geçişleri iki tarafça bilinmeli (**Karar**).

**Q4:** Takip modu durumu: bu sürümde yalnızca `HEARTBEAT`/`CURRENT_MODE` mu, yoksa `DEBUG_VECT` ile ayrı durum mesajı mı?
**Answer:** Yeni bir **takip durumu mesajı** olacak (**Karar**):
- PX4 mavlink modülünde yeni bir stream olarak gönderilir.
- Mesaj türü `DEBUG_FLOAT_ARRAY`, Pi'nin mesajından farklı bir `name` ile; yaklaşık 10 Hz.
- Kaynağı `auto_follow_status`.
- İçeriği m24-osd ihtiyaç listesinden gelir.

Flash konusunda kullanıcı "bazı ayarlar kapatılır, sorun olmaz" dedi.

**Q5:** Yankı: Onboard modu `DEBUG_FLOAT_ARRAY`'i 10 Hz geri yayınlıyor. Pi, sysid/compid ile süzsün ve `SET_MESSAGE_INTERVAL(350, -1)` ile yankıyı kapatsın. Uygun mu?
**Answer:** Sorun kabul edildi. Takip durumu mesajı da `DEBUG_FLOAT_ARRAY` olacağı için yankının kapatılması ile yeni stream'in çakışması birlikte çözülmeli. Çözüm write-spec'te kesinleşir (**Açık**).

**Q6:** Frame, birim ve işaret: FRD, orijin body, SI (yaş ms istisna), güven 0–1, kutu 0–1 normalize; "Varsayımlar" başlığıyla. Uygun mu?
**Answer:** Kabul (**Varsayım**, m03 yazılana kadar). Tilt açısının birimi write-spec'te belirlenir.

**Q7:** Frekans, baud ve zaman: işlenen kare başına bir mesaj (10–30 Hz); `MAV_1_CONFIG=102`, `MAV_1_MODE=Onboard`, `SER_TEL2_BAUD=921600`, akış kontrolü kapalı; zaman bilgisi yaş ile, TIMESYNC yalnızca belgelenir. Uygun mu?
**Answer:**
- Frekans ve PX4 ayarları kabul (**Karar (öneri kabul)**). `MAV_1_RATE` ICD'de değerlendirilir. Ayarların uygulanması m16/m23'e kalır.
- Zaman konusu **değişti** (**Karar**): iki taraf birbirinin zamanını bilir; Pi ile PX4 arasındaki saat farkı (offset) MAVLink TIMESYNC ile hesaplanır. Yaş yedek olarak kalır.

**Q8:** Kişi yok / geçersiz / eski veri: durum kodu 0/1/2; 0 ve 2'de bearing NaN; mesaj kişi yokken de gönderilir; PX4'te 0.5 s / 1.0 s / Hold; geçersiz mesaj atılır. Uygun mu?
**Answer:** Kabul (**Karar (öneri kabul)**). Sayılar "başlangıç değeri"dir.

**Q9:** Ek alanlar: güven ve kutu girsin (PX4 sadece loglar); kişi sayısı ve takip kimliği girmesin. Başka alan var mı?
**Answer:**
- Güven skoru **Karar**.
- Tilt açısı, çekim zamanı ve ara zaman damgaları eklendi (bkz. Q1).
- Pi'nin kendi durumu (başlıyor / kamera hazır / algılama çalışıyor / hata) yer kalırsa eklenecek (**Karar (koşullu)**).

**Q10:** Sürümleme ve test: ICD sürüm 1, mesajda taşınır; sabitler alt repolarda kopya olarak tutulur; ortak test vektörleri; SITL'de UDP; `CONSTRAINED_FLASH` koşulu. Uygun mu?
**Answer:** Kabul (**Karar (öneri kabul)**). SITL bağlantısı mavlink-router üzerinden kurulur (bkz. Follow-up 1).

**Q11:** Uyarlanacaklar listesi (m06, m15, m10); eksik var mı, sorumlular kim, main'den önce mi sonra mı?
**Answer:** ICD bir standarttır; mevcut mesajlaşma ona göre yeniden yazılır (**Karar**). Listeye Vision `origin/ozellik/m24-osd` ve derlenmiş standartlar eklendi. Uyarlamalar her repoda kendi branch'inde, main'e girmeden önce, ayrı PR ile yapılır. Sorumlular git log'a göre belirlendi (doğrulanacak).

**Q12:** Kapsam dışı listesi. Uygun mu?
**Answer:** Kabul (**Karar (öneri kabul)**). Spec'in çıktılarına mavlink-router sürüm ve kurulum doğrulaması eklendi.

### Existing Code to Reference

**Similar Features Identified:**
- **m15 takip kodu:** Autopilot `ozellik/m15-takip-kodu`, spec `agent-os/specs/2026-11-08-m15-takip-kodu/`.
  - Bölüm 3.4: Pi mesaj düzeni taslağı (`AF_LOS`: bearing, yaş ms, sıra no, var/yok).
  - Bölüm 3.7 ve 3.13: zaman aşımları (`AF_DATA_TOUT` = 0.5 s, `AF_LOST_T` = 1.0 s), `auto_follow_status` log mesajı.
  - Bölüm 10: testler.
  - Geçici gönderici `tez/sitl/af_los_gonder.py`, analiz script'i `tez/analiz/af_log_analiz.py`.
  - Bu spec'in istekleri eksiksiz karşılanacak.
- **m24-osd:** Vision `origin/ozellik/m24-osd`, `planning/grill-me-notlari.md`, "ICD için: OSD'nin FC → Pi ihtiyaç listesi" bölümü. Bu listedeki istekler de eksiksiz karşılanacak.
- **m10 piksel → body frame:** Vision `ozellik/m10-piksel-body-frame`.
  - `src/vision/gorus_dogrultusu.py` (`pikselden_govde_dogrultusu`: body FRD birim vektör ya da `None`).
  - `src/vision/kamera_modeli.py`, `config/kamera/sitl.yaml`, `config/kamera/pi.yaml` (tilt montaj açısının kaynağı).
- **m06 simülasyon ortamı:** Autopilot `ozellik/m06-sim-ortami`. Mevcut `TEZ_LOS`/`DEBUG_VECT` göndericisi, `--takip tez_los`, `--gecikme-ms`, UDP 14540 bağlantısı, `dogru_cevap.csv`.
- **PX4 v1.17.0 (kilitli, salt okunur):**
  - `src/modules/mavlink/mavlink_receiver.cpp:2815–2832`: `handle_message_debug_float_array`; `time_usec`'i atıyor, varış anını yazıyor; `#if !defined(CONSTRAINED_FLASH)` içinde.
  - `src/modules/mavlink/mavlink_main.cpp`: `MAVLINK_MODE_ONBOARD` varsayılan akışları; `DEBUG_FLOAT_ARRAY` 10 Hz ile geri yayınlanıyor.
  - `msg/DebugArray.msg`: 58 float32, `name` char[10]; PX4 `name[9]`'a sonlandırıcı yazdığı için en fazla 9 karakter kullanılabilir.
  - `src/modules/logger/logged_topics.cpp:291`: `debug_array` varsayılan olarak loglanıyor.
  - `src/modules/mavlink/module.yaml`: `MAV_1_CONFIG` varsayılanı boş, TELEM2 kapalı.
  - `boards/px4/fmu-v6c/default.px4board`: `CONFIG_BOARD_SERIAL_TEL2="/dev/ttyS3"`.

### Follow-up Questions

**Follow-up 1:** Pi'de birden fazla program (algılama/gönderici, OSD, m26 kayıt) tek TELEM2 hattını nasıl paylaşacak? Seçenekler:
- A: tek program
- B: kendi Python köprümüz
- C: mavlink-router
- D: ikinci fiziksel hat

**Answer:** **Karar: C — mavlink-router.** Gerekçeler:
- Kullanıcı "bir parçanın hatası diğerini düşürmesin" dedi; bu yüzden A elendi.
- D, ek port ve PX4'te ikinci bir MAVLink örneği gerektiriyor (flash); elendi.
- B yerine hazır, C++ ile yazılmış ve yaygın bir araç tercih edildi.
- SITL'de ve gerçek araçta programlar aynı UDP adresine bağlanır; sim ile gerçek araç arasındaki fark yalnızca router ayarındadır. SITL'deki tek UDP portu sorunu da böylece çözülür.

Görüntü aktarımı analog bir cihazla yapılacak; QGC Pi üzerinden bağlanmıyor, TELEM1 radyosunu kullanıyor (**Karar**).

**Follow-up 2:** Pi, PX4'e mod değiştirme komutu gönderecek mi?
**Answer:** Hayır. Modları yalnızca pilot değiştirir (RC/QGC) (**Karar**).

## Visual Assets

### Files Provided:
No visual assets provided. (`planning/visuals/` bash ile kontrol edildi; görsel dosya yok.)

### Visual Insights:
- Kullanıcı görsel vermedi. Spec yazılırken açıklayıcı şekiller üretilecek: bağlantı şeması (Pi 5 ↔ TELEM2), mavlink-router mimarisi, mesaj alan düzeni, zamanlama diyagramı.

## Requirements Summary

### Functional Requirements

**A. Bağlantı ve mimari**
- Fiziksel bağlantı Pi 5 UART → Pixhawk 6C TELEM2 (UART5, `/dev/ttyS3`, 3.3 V). USB yalnızca bench ve hata ayıklama için. **Karar**
- Kontrol PX4'te çalışır. Pi görüntüden çıkan bilgiyi gönderir. **Karar**
- PX4 ayarları: `MAV_1_CONFIG=102` (TELEM2), `MAV_1_MODE=Onboard`, `SER_TEL2_BAUD=921600`, akış kontrolü kapalı. **Karar (öneri kabul)**
  - `MAV_1_RATE` ICD'de değerlendirilir. PX4 varsayılanı baud/20 ≈ 46 kB/s; Pi'den istenen ve kapatılan akışlarla birlikte bant genişliği hesabı yapılır. **Açık**
  - Ayarların uygulanması m16/m23'e kalır.
- Pi'de bağlantı paylaşımı **mavlink-router** ile yapılır. **Karar** Kurallar:
  1. TELEM2'yi yalnızca mavlink-router açar.
  2. Her Pi programının kendi UDP kapısı ve compid'i olur (ör. algılama/gönderici 191, OSD ayrı). Kesin tablo ICD'de.
  3. TIMESYNC'e yalnızca algılama/gönderici programı cevap verir.
  4. `SET_MESSAGE_INTERVAL` yalnızca tek bir programdan gönderilir.
  5. Router bir systemd servisi olarak çalışır ve hata olursa otomatik yeniden başlar.
- mavlink-router'ın sabit sürümü seçilip `VERSIONS.md`'ye yazılır. Pi OS Trixie'de kurulumu (muhtemelen kaynaktan derleme) doğrulanır. Kurulamazsa yedek plan B (kendi Python köprümüz). **Açık / (doğrulanacak)**
- Pi, PX4'e mod değiştirme komutu göndermez. Modları yalnızca pilot değiştirir (RC/QGC). **Karar**
- QGC Pi üzerinden bağlanmaz (TELEM1 radyo). Görüntü aktarımı analog bir cihazla yapılır. **Karar**

**B. Pi → PX4: kişi doğrultusu mesajı**
- Mesaj `DEBUG_FLOAT_ARRAY` → uORB `debug_array`. `name` önerisi `KISI_BRG` (en fazla 9 karakter), `array_id=1`. PX4 mesajı ikisine birden bakarak süzer. **Karar (öneri kabul)**; ad write-spec'te kesinleşir.
- İçerik:
  - Body FRD birim kişi doğrultusu (bearing x, y, z): m10 çıktısı, montaj açısı Pi'de uygulanmış, attitude kullanılmıyor. **Karar (öneri kabul)**
  - Sıra no (her mesajda bir artar). **Karar (öneri kabul)**
  - Durum: 0 = kişi yok, 1 = geçerli, 2 = geçersiz. 0 ve 2'de bearing NaN. **Karar (öneri kabul)**
  - ICD sürümü. **Karar (öneri kabul)**
  - Confidence: modelin güven skoru, 0–1. **Karar**
  - Normalize kutu (u0, v0, u1, v1; 0–1). **Karar (öneri kabul)**
  - Mesafe yuvası: bu sürümde NaN. **Karar (öneri kabul)**
  - Kamera tilt montaj açısı: yalnızca tilt, her mesajda. PX4 açıyı log ve kontrol için alır; bearing yine Pi'de düzeltilmiş gelir. **Karar**
  - Kare çekim zamanı: PX4 saatine çevrilmiş mutlak değer (TIMESYNC offset'i ile). **Karar**
  - Yaş (ms), yedek olarak. m15 ile uyumludur; mutlak zaman ile yaş arasındaki fark offset'in kalitesini gösterir. **Karar**
  - Hattaki ara zaman damgaları (çekim → algılama bitti → gönderim), uçtan uca gecikmeyi ölçmek için. **Karar**
  - Pi'nin kendi durumu (başlıyor / kamera hazır / algılama çalışıyor / hata): yer kalırsa eklenir; `HEARTBEAT.system_status` ve/veya bir mesaj alanıyla. **Karar (koşullu)**
- Mesaj kişi yokken de aynı frekansta gönderilir. Her işlenen kare için bir mesaj gider, aynı kare iki kez gönderilmez. İstenen frekans 10–30 Hz; gerçek değer m23'te ölçülür. **Karar (öneri kabul)**
- Kesin alan indeksleri write-spec'te belirlenir. **Açık**
- Mutlak µs zamanı float32'de hassasiyetini kaybeder (dizi 58 × float32). Mutlak zamanın iki float'a bölünmesi gibi bir çözüm spec'te ele alınır. **Açık**

**C. PX4 → Pi**
- Onboard modunun varsayılan akışları Pi'ye zaten gelir (PX4 v1.17.0 `mavlink_main.cpp`):
  - ATTITUDE 100 Hz, GLOBAL_POSITION_INT 50, RC_CHANNELS 20, VFR_HUD 10, SYS_STATUS 5
  - GPS_RAW_INT her yeni veride
  - HEARTBEAT 1 Hz; Pi açılışta 5 Hz ister (m24 isteği)
  - HOME_POSITION 0.5, CURRENT_MODE 0.5, AVAILABLE_MODES 0.3, TIMESYNC 10
- Pi attitude'u bilir (ATTITUDE / ATTITUDE_QUATERNION). **Karar** OSD çizimi Pi'de yapılır; gereken veriler Pi'de mevcut olmalıdır.
- ICD'de bir akış tablosu olur: mesaj, Pi'de onu kim kullanıyor (OSD, algılama, m26 kayıt), hızı. Kullanılmayan ağır akışları (HIGHRES_IMU, ODOMETRY, ATTITUDE_QUATERNION vb.) Pi açılışta kapatır ya da seyreltir. **Karar (öneri kabul)**
- Modlar ve mod geçişleri iki tarafça bilinir: PX4 → Pi HEARTBEAT (5 Hz), CURRENT_MODE, AVAILABLE_MODES ve takip durumu mesajı. **Karar**
- **Takip durumu mesajı (yeni). Karar**
  - PX4 mavlink modülünde yeni bir stream. Mesaj türü `DEBUG_FLOAT_ARRAY`, Pi'nin mesajından farklı bir `name` ile (en fazla 9 karakter, `terimler.md`'ye uygun); yaklaşık 10 Hz; kaynağı `auto_follow_status`.
  - İçerik (m24-osd ihtiyaç listesinden):
    - takip durumu (PASIF / TAKIP / KAYIP_BEKLE / HOLD_ISTENDI; adlar `terimler.md`'ye göre gözden geçirilecek)
    - debug frame seçimi
    - NED vektör / konum farkı
    - filtreli ve ham mesafe
    - latency: uçtan uca gecikme, PX4'ün ölçtüğü kısım dahil
    - Pi mesajının kabul/ret durumu
  - Kilitli yol: `src/modules/mavlink`. Kilit listesi değişikliği m15 PR'ında yapılır.
  - Flash: kullanıcı "bazı ayarlar kapatılır, sorun olmaz" dedi; m14'e bağlı not.
- **Yankı ve çakışma:** Onboard modu `DEBUG_FLOAT_ARRAY`'i 10 Hz ile geri yayınlıyor ve `debug_array` tek bir uORB topic'i. Pi'nin mesajı ile PX4'ün durum mesajı çakışabilir. Değerlendirilecek çözümler:
  - Yeni stream'in ayrı bir uORB kaynağından (`auto_follow_status`) okuması
  - Pi'de `name`/sysid/compid ile süzme
  - Varsayılan yankı akışının `SET_MESSAGE_INTERVAL` ile kapatılması; bunun yeni stream'i etkileyip etkilemediği kontrol edilir

  Çözüm write-spec'te kesinleşir. **Açık / (doğrulanacak)**

**D. Zaman**
- İki taraf birbirinin zamanını bilir. Pi ile PX4 arasındaki saat farkı (offset) MAVLink TIMESYNC ile hesaplanır. PX4 Onboard modunda 10 Hz TIMESYNC gönderir ve cevap bekler; cevabı yalnızca algılama/gönderici programı verir. **Karar**
- Uçtan uca gecikme şu damgalardan hesaplanır **Karar**:
  - Pi damgaları: çekim, algılama bitti, gönderim
  - PX4 damgaları: varış, setpoint'e girdiği an

  PX4 toplam gecikmeyi takip durumu mesajıyla Pi'ye geri gönderir.

**E. Geçersiz ve eski veri (m15 ile uyumlu). Karar (öneri kabul)**
- Durum ≠ 1 ise "kişi kayıp" durumu hemen başlar.
- 0.5 s boyunca mesaj gelmezse ya da yaş 0.5 s'den büyükse "kişi kayıp" başlar.
- "Kişi kayıp" başladıktan 1.0 s sonra Hold'a geçilir. Bu süreler m15'teki `AF_DATA_TOUT`/`AF_LOST_T` parametreleridir; adları `terimler.md`'ye göre gözden geçirilebilir.
- Şu durumlarda mesaj atılır ve sayılır: sıra no geri gidiyorsa, değer NaN ya da sonsuzsa (geçerli durumda), bearing normu 1'den 1e-3'ten fazla sapıyorsa, ICD sürümü yanlışsa.
- Sayılar "başlangıç değeri"dir; m01 (başarı kriterleri) kesinleşince güncellenir.
- Pi tarafında: işleme süresi aşılırsa durum = 2 gönderilir.

**G. Sürümleme ve test. Karar (öneri kabul)**
- ICD sürümü 1 ile başlar ve mesajda taşınır.
- Sabitler (alan indeksleri, sürüm, zaman aşımları) her alt repoda kendi kodunda tutulur; yanında ICD sürümü yorum olarak yazılır. Alt repo kodu çatıdaki dosyaları okumaz (`haberlesme.md`, kural 7).
- Madde 5'in doğrulaması: iki repoda ortak örnek mesaj test vektörleri olur (Vision'da pytest, Autopilot'ta GoogleTest).
- Madde 4'ün doğrulaması: laptoptan pymavlink 2.4.50 ile gönderilen mesaj, SITL'de (router üzerinden) `debug_array` olarak görülür ve ULog'a yazılır.
- 6C firmware'i `CONSTRAINED_FLASH` ile derlenmez; aksi halde `DEBUG_FLOAT_ARRAY` işleyicisi ve stream'leri derlemeye girmez. Bu bir m14 notudur; gerçek kartta m23'te doğrulanır. **(doğrulanacak)**

**H. İzlenebilirlik. Karar**
- m15'in (bölüm 3.4, 3.7, 3.13, 10) ve m24-osd'nin ("OSD'nin FC → Pi ihtiyaç listesi") istekleri eksiksiz karşılanır.
- ICD'de her istek için bir tablo olur: istek, karşılandı mı, hangi mesaj ve alanla.

### Reusability Opportunities
- m10 çıktısı (`pikselden_govde_dogrultusu`) mesajdaki bearing alanlarının doğrudan kaynağıdır. Kamera profili YAML'ı tilt açısının kaynağıdır.
- m15'in `AF_LOS` düzeni ve zaman aşımı mantığı ICD'nin başlangıç noktasıdır. Yeni düzen bunu genişletir, adlar `terimler.md`'ye göre değişir.
- m15'in `af_los_gonder.py` script'i madde 4 SITL doğrulaması için uyarlanabilir (adı ve düzeni ICD'ye göre değişir).
- m24-osd'nin ihtiyaç listesi, takip durumu mesajının ve PX4 → Pi akış tablosunun içeriğini belirler.
- PX4'ün hazır parçaları: Onboard modu akışları, TIMESYNC (`mavlink_timesync`), `debug_array` loglaması. Yeni MAVLink mesajı ya da dialect eklenmez.

### Scope Boundaries
**In Scope:**
- ICD dokümanı:
  - iki yönlü mesaj tanımları (Pi → PX4 kişi doğrultusu mesajı; PX4 → Pi takip durumu mesajı ve standart akış tablosu)
  - alan düzeni, birimler, durum kodları, zaman ve gecikme modeli
  - kişi yok / geçersiz / eski veri davranışı
  - mavlink-router mimarisi, compid ve port tablosu
  - PX4 parametre değerleri, sürümleme
  - m15/m24 karşılama tablosu
  - uyarlanacaklar listesi
- İki repoda kullanılacak ortak örnek mesaj test vektörleri.
- Madde 4 SITL "gönder–logla" doğrulaması (router üzerinden).
- mavlink-router sabit sürümünün seçimi ve Pi OS Trixie'de kurulum doğrulaması.

**Out of Scope:**
- Kontrol algoritması (m13).
- PX4 takip modülü kodu ve yeni stream'in kodu (m15/m16).
- Vision gönderici kodu (m12).
- Takip edilecek kişinin seçimi (m11).
- Mesafe tahmini (yuva ayrılır, NaN gönderilir).
- Gecikme telafisi.
- OSD kodu (m24).
- m03 frame ortak spec'inin kendisi.
- Uyarlamaların kendisi; bu spec yalnızca listeyi verir.

**Uyarlanacaklar listesi (Karar):** ICD bir standarttır; mevcut mesajlaşma buna göre yeniden yazılır. Uyarlamalar her repoda kendi maddesinin branch'inde, main'e girmeden önce, ayrı PR ile yapılır.

| Repo / branch | Ne değişecek | Sorumlu |
|---|---|---|
| Autopilot `ozellik/m06-sim-ortami` | `TEZ_LOS`/`DEBUG_VECT` göndericisi → ICD mesajı; `--takip tez_los` seçeneği; `los_govde_*` ve `hedef_kutu_*` CSV sütun adları; `EKIP_ICIN_OZET.md` | Ahmet Kazal (doğrulanacak) |
| Autopilot `ozellik/m15-takip-kodu` | `AF_LOS` adı ve alan düzeni; `tez/sitl/af_los_gonder.py`; `AF_*` parametre adları; `auto_follow_status` alanları; V1 varsayımı "FC montaj açısını bilmez" (artık tilt açısı mesajla geliyor); spec ifadeleri (`terimler.md`); kilit listesine `src/modules/mavlink` yolu (yeni stream) | Yusuf Kurt (doğrulanacak) |
| Vision `ozellik/m10-piksel-body-frame` | `src/vision/gorus_dogrultusu.py` (1 yer), `tests/test_kamera_profili.py` (3 yer), spec'teki "hedef vektörü" ifadeleri | (doğrulanacak) |
| Vision `origin/ozellik/m24-osd` | Varsayımlar bölümü ICD'ye göre | Yusuf Kurt (doğrulanacak) |
| Autopilot ve Vision (derlenmiş standartlar) | `terimler.md` ve `haberlesme.md` alt repolara derlenir (`kurulum/agent-os-derle.sh`) | Repo sorumlusu |

### Technical Considerations

#### Varsayımlar
m03 (frame ortak spec'i) yazılana kadar geçerlidir. m03 yazılınca ICD ona göre güncellenir.
- Body frame PX4 FRD (x ileri, y sağ, z aşağı). Bearing'in orijini body orijinidir; kamera ile gövde arasındaki öteleme ihmal edilir (m10 ile aynı).
- Birimler SI. Yaş ve ara gecikmeler ms (m15 uyumu).
- Güven skoru 0–1. Kutu görüntü boyutuna göre normalize, 0–1 arası (u0, v0, u1, v1).
- Tilt açısının birimi ve işaret kuralı (m10'da "35° aşağı" pitch = −0.610865 rad) write-spec'te belirlenir. **Açık**
- NED, yalnızca PX4 → Pi durum mesajındaki vektör ve konum farkı için.

#### Diğer teknik notlar
- Yeni MAVLink mesajı ya da dialect eklenmez. MAVLink submodule'ü kilitlidir; yalnızca PX4 v1.17.0'ın desteklediği mesajlar kullanılır.
- PX4 v1.17.0 `debug_array`'e `time_usec`'i taşımaz, varış anını yazar. Zaman bilgisi `data[]` içinde taşınmak zorundadır.
- `name` alanına en fazla 9 karakter sığar; PX4 10. baytı sonlandırıcıyla ezer. İki mesajın `name` değerleri `terimler.md`'ye uymalıdır.
- `DEBUG_FLOAT_ARRAY` işleyicisi ve Onboard akışları `!CONSTRAINED_FLASH` koşuluna bağlıdır.
- `MAV_1_CONFIG` varsayılan olarak boş, yani TELEM2'de MAVLink kapalıdır; açıkça ayarlanması gerekir.
- 921600 baud ≈ 92 kB/s ham. Onboard akışlarının toplamı ile `MAV_1_RATE` sınırı karşılaştırılmalı; ağır akışlar kapatılmalı. **Açık**
- Python tarafı: pymavlink 2.4.50 (sabit). mavlink-router sürümü henüz sabitlenmedi; `VERSIONS.md`'ye yazılmadan kullanılmaz (kural 4).
- Simülatör Gazebo Harmonic. SITL'de seri hat yerine UDP kullanılır; router ayarı dışında mesaj içeriği aynıdır.
- PX4 kilitli yollarındaki değişiklikler (`src/modules/mavlink`, kilit listesi) repo sorumlusunun onayıyla m15 PR'ında yapılır.
- **Kullanılmayan alanlar 0, "değer yok" NaN (Karar, 2026-12-08):** MAVLink v2 payload'ın sonundaki sıfır baytlarını göndermez (truncation); alıcı eksik kısmı sıfırla doldurur. `DEBUG_FLOAT_ARRAY` tam haliyle 252 bayt içerik + 12 bayt çerçeve = 264 bayt; NaN'ın baytları sıfır olmadığı için NaN'la doldurulan dizi kırpılmaz. Bu yüzden dizinin **sonundaki kullanılmayan alanlar 0** gönderilir (ör. 20 alan kullanılırsa mesaj ≈ 112 bayt; 30 Hz'de ≈ 7,9 kB/s yerine ≈ 3,4 kB/s). NaN yalnızca **kullanılan alanların içinde** "değer yok" anlamında kullanılır (ör. kişi yokken bearing, bu sürümde mesafe). Alan sırası buna göre seçilir: her zaman dolu olan alanlar başta, ileride kullanılacaklar sonda.
- **Mesajların birleştirilmesi (Karar, 2026-12-08):** Standart veriler (attitude, batarya, GPS, mod vb.) PX4'ün standart MAVLink mesajlarıyla **ayrı ayrı** gelir; tek bir çatı mesajda toplanmaz (çerçeve yükü yalnız 12 bayt; her mesajın hızı farklı; PX4'te yeni paketleme kodu ve flash gerekir; float32 enlem/boylamı taşıyamaz; bir paket bozulunca yalnız o veri kaybolur; hazır araçlar standart mesajları tanır). Bize özel veriler her yönde **tek mesajda** toplanır: Pi → PX4'te aynı kareye ait bütün alanlar tek pakette (tutarlılık; ikiye bölünürse ikisi de `debug_array`'e düşer ve biri ötekinin üzerine yazabilir), PX4 → Pi'de takip durumu tek pakette.
- Video, log ve model dosyaları repoya girmez (kural 9). Test vektörleri küçük metin ya da ikili dosyalardır.

#### PX4 doküman ve kaynak taraması (2026-12-08)

PX4 MAVLink dokümanları (`docs.px4.io`, mavlink / mavlink_peripherals / companion_computer sayfaları) okundu; dokümanda bulunmayan ya da `main` sürümüne ait olan bilgiler kilitli **v1.17.0 kaynak kodundan** doğrulandı. Doküman `main` dalı v1.17'den ileridedir (sürüm menüsünde v1.18 "stable"); bu proje için doğru adres `https://docs.px4.io/v1.17/en/`'dir. Çelişki olursa **kaynak kod geçerlidir**.

| Konu | Bulgu | Kaynak | ICD'ye etkisi |
|---|---|---|---|
| `MAV_1_CONFIG` | Varsayılan boş: TELEM2'de MAVLink kapalı. 102 = TELEM2 | `src/modules/mavlink/module.yaml:47`, `Tools/serial/generate_config.py:92` | Açıkça ayarlanır |
| `MAV_1_MODE` | Varsayılan 2 = Onboard | `module.yaml:79` | Ayar gerekmez, yine de ICD'de yazılır |
| `MAV_1_RATE` | Varsayılan 0 = hattın teorik hızının yarısı (bayt/s) | `module.yaml:98`, doküman | Açık bir değer seçilir (**Açık**) |
| `MAV_1_FORWARD` | Varsayılan kapalı: Pi'nin mesajları TELEM1'deki yer istasyonuna iletilmez, yer istasyonunun mesajları Pi'ye gelmez | `module.yaml:113` | Kapalı kalır (**Karar önerisi**); açılırsa telemetri radyosu (düşük bant) dolar |
| `MAV_1_FLOW_CTRL` | Varsayılan 2 = otomatik algılama | `module.yaml:171-184` | RTS/CTS bağlanmadığı için 0 (zorla kapalı) yazılır |
| `SER_TEL2_BAUD` | Varsayılan 921600. PX4'ün Raspberry Pi rehberi 57600 diyor (çelişki) | `generate_config.py:95`, doküman | ICD 921600'ü açıkça yazar; Pi tarafı da aynı değeri kullanır |
| `MAV_PROTO_VER` | Varsayılan 2: her zaman MAVLink 2 | `src/modules/mavlink/mavlink_params.c:58` | Ayar gerekmez |
| `MAV_SYS_ID` / `MAV_COMP_ID` | Varsayılan 1 / 1 | `mavlink_params.c:41,50` | Kimlik tablosunun temeli |
| `UXRCE_DDS_CFG` | TELEM2'de MAVLink ile aynı anda kullanılamaz; 0 olmalı (ROS 2 kullanılmıyor) | doküman (pixhawk_rpi) | ICD'de koşul olarak yazılır |
| Mesaj imzalama | `main` dokümanında var, **v1.17.0 kaynağında yok** | kaynak taraması | Kullanılmaz; ICD'de "yok" diye yazılır |
| Pi bağlantısının izlenmesi | PX4, türü `MAV_TYPE_ONBOARD_CONTROLLER` olan heartbeat'i izler; `COM_OBC_LOSS_T` (varsayılan 5 s) boyunca gelmezse "onboard controller" kaybı uyarısı verir | `src/modules/commander/Commander.cpp:2795-2865`, `commander_params.c:380` | Bu heartbeat'i **yalnız algılama/gönderici programı** gönderir (OSD gönderirse algılama çökse de PX4 kaybı görmez). Soru 4'ün ("Pi bağlı değil" uyarısı) hazır karşılığı |
| TIMESYNC | PX4 hem soru gönderir hem gelen soruya (`tc1 == 0`) cevap verir; kendi sorusunun cevabından offset hesaplar | `src/modules/mavlink/mavlink_timesync.cpp:62-76` | Pi kendi sorusunu gönderip cevaptan offset hesaplayabilir; PX4'ün sorularına da tek program cevap verir |
| `MAV_CMD_SET_MESSAGE_INTERVAL` | Destekleniyor; profil varsayılanlarının üzerine yazar. Kalıcı olduğuna dair bilgi yok: PX4 yeniden başlayınca kaybolduğu varsayılır | doküman (mavlink_profiles) | Pi, PX4 yeniden başlayınca istekleri tekrarlar (Soru 2) |
| Yeni stream ekleme | `MavlinkStream`'den türeyen sınıf, `mavlink_messages.cpp`'deki `streams_list`'e kayıt; varsayılan olarak akmaz, `configure_stream_local()` ile profile eklenir ya da `mavlink stream -r` komutuyla açılır | doküman (streaming_messages) | Takip durumu mesajı için gereken kilitli dosyalar: `mavlink_messages.cpp`, yeni stream başlığı, (profile eklenecekse) `mavlink_main.cpp` |
| Onboard profili | "Hızlı bağlantıdaki (ör. Ethernet) yardımcı bilgisayar için" tanımlı; seri hatta akışların seyreltilmesi gerekir | doküman (mavlink_profiles) | Akış tablosu ve `MAV_1_RATE` kararını destekler |
| Pi kablolama | TELEM2 TX (pin 2) → Pi RXD (GPIO 15, fiziksel pin 10); TELEM2 RX (pin 3) → Pi TXD (GPIO 14, pin 8); GND → pin 6. Pi'de `/dev/ttyAMA0` (`/dev/serial0`); `enable_uart=1`, `dtoverlay=disable-bt` | doküman (pixhawk_rpi) | Rehber eski Pi modelleri için yazılmış; **Pi 5'te doğrulanacak** (m23) |
| mavlink-router | PX4 dokümanında geçmiyor | doküman | Kendi doğrulamamız gerekir (zaten görev) |

#### Hata durumları ve işletim kuralları (2026-12-08, hepsi **Karar (öneri kabul)**)

Gereksinimler gözden geçirilirken eksik kalan sekiz konu repo sorumlusuna soruldu; cevap: "Önerilen tamam."

1. **Pi uçuş sırasında yeniden başlarsa:** Pi her açılışta rastgele bir **oturum numarası** seçer ve mesajın bir alanında gönderir. Oturum numarası değişince PX4 sıra sayacını sıfırlar ve mesajları kabul etmeye devam eder ("sıra no geri giderse mesaj atılır" kuralı yalnız aynı oturum içinde geçerlidir).
2. **Açılış sırası ve PX4'ün yeniden başlaması:** Pi, PX4'ün heartbeat'ini görene kadar bekler, sonra akış hızı isteklerini (`SET_MESSAGE_INTERVAL`) gönderir. PX4'ün yeniden başladığını anlarsa (heartbeat kesilip geri gelirse) istekleri yeniden gönderir.
3. **Saat eşleme hazır değilken:** Mesajda bir **"saat eşlendi" bayrağı** bulunur. Bayrak 0 iken PX4 mutlak çekim zamanını kullanmaz, yalnız yaş alanını kullanır.
4. **Pi bağlı değilken / bağlantı koptuğunda:** PX4'ün hazır mekanizması kullanılır: `MAV_TYPE_ONBOARD_CONTROLLER` heartbeat'i `COM_OBC_LOSS_T` boyunca gelmezse PX4 uyarı verir. Bu heartbeat'i yalnız algılama/gönderici programı gönderir. Takip modülü ayrıca "Pi bağlı değil" durumunu takip durumu mesajına yazar. Pi yokken takip moduna geçişin engellenmesi m15/m16'nın kararıdır.
5. **Pi'den PX4'e izin verilen komutlar (izin listesi):** Serbest: `SET_MESSAGE_INTERVAL`, parametre **okuma**, TIMESYNC, heartbeat, ICD'deki veri mesajı. Yasak: parametre **yazma**, arm/disarm, mod değiştirme, görev (mission) komutları.
6. **Pi tarafı kayıt:** Pi gönderdiği her mesajı sıra no, oturum no ve zaman damgalarıyla kendi loguna yazar. PX4 ULog kaydıyla eşleştirme oturum no + sıra no üzerinden yapılır. Log dosyasının biçimi m17'de belirlenir.
7. **ICD değişiklik süreci:** Mesaj içeriğindeki her değişiklik (alan eklemek dahil) ICD sürümünü 1 artırır. Değişiklik önce çatıda PR olarak açılır ve repo sorumlusu onaylar; ardından iki alt repo güncellenir. Uçuş ve SITL testlerinde kullanılan ICD sürümü `tez-*` tag notuna yazılır.
8. **Kablo bağlantısı ICD'de yer alır:** TELEM2 TX → Pi RX, TELEM2 RX → Pi TX, GND ortak; TELEM2'nin 5V pini Pi'ye **bağlanmaz**. Pi 5'te kullanılacak UART ve pinler **(doğrulanacak)**; gerçek doğrulama m23'te.

Write-spec'te belirlenecek teknik ayrıntılar (repo sorumlusu spec'te görüp onaylar): yalnız MAVLink 2, imzalama yok; kimlik tablosu (sysid/compid); kutu koordinatının başlangıç noktası ve tilt açısının işareti; mutlak zamanın float32 dizisinde taşınması; sıra numarasının üst sınırı ve başa dönme kuralı; kesin alan indeksleri, mesaj adları, `MAV_1_RATE` hesabı.

#### Spec aşamasında değişen kararlar (2026-12-08)

- **Norm toleransı:** yukarıdaki "bearing normu 1'den 1e-3'ten fazla sapıyorsa" ifadesi geçersizdir. **Karar:** m15'teki `AF_NORM_TOL` (varsayılan 0,1) geçerlidir; tolerans dar tutulmaz, küçük sapma mesaj reddine yol açmaz.
- **Tilt açısı:** radyan değil **derece** gönderilir (**Karar**). Vision kamera profili dereceye geçirilir (uyarlanacaklar listesi).
- **Kaynak kodla düzeltilen bilgiler:** `debug_array` varsayılan olarak loglanmaz (yalnız `SDLOG_PROFILE` Debug biti açıkken); HEARTBEAT hızı `SET_MESSAGE_INTERVAL` ile değiştirilemez (PX4 reddeder). Ayrıntı `spec.md`'de.

