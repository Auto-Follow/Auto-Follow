# Raspberry Pi 5 + Pixhawk 6C doğrulama listesi (ICD sürüm 1)

Bu liste, elinde **Raspberry Pi 5** ve **Pixhawk 6C** olan ekip üyesi içindir. Kod yazmana gerek yok: komutları sırayla çalıştır, gördüğünü **`SONUC-FORMU.md`**'ye yaz. Formu doldurup repo sorumlusuna gönder (PR açman gerekmez).

- Neyi doğruluyoruz: Pi ile Pixhawk'ın kabloyla konuşması (spec Bölüm 1–2), router'ın Pi'de servis olarak çalışması ve kablonun gecikmesi. Spec'teki adları: **D1, D2, D3, D14 Aşama 1**.
- Süre: yaklaşık 1,5 saat. Bunun 30 dakikası ve 10 dakikası bekleme.
- Bir adım tutmazsa "Olmazsa" satırına bak. Orada da çözülmezse adımı formda "kaldı" diye işaretle, gördüğün hatayı aynen yaz ve sonraki bölüme geç. Hiçbir şeyi zorlama.
- Komutlar Pi'de, **kullanıcı olarak** çalıştırılır (başında `sudo` yazmayan komutları sudo'suz çalıştır).
- Laptopta önceden denendi (2026-12-13, SITL): Bölüm 1'deki `--help`, Bölüm 5, 6 (`gonder`, `listener debug_array`), 8.1 (`dinle`), 8.2 (`zaman-olc`) ve 2.3'teki geri döngü kodu (sahte seri portla). Yalnız Pi'de denenebilenler: Bölüm 2.1–2.2 (UART ayarı), 3 (`kur.sh`), 4 (kablo, Pixhawk ayarları), 7 (systemd).

Kaynaklar (her adımın dayanağı):
- Pi 5 UART: https://www.raspberrypi.com/documentation/computers/configuration.html → "Configure UARTs" (Pi 5'te `/dev/ttyAMA0` = GPIO 14/15'teki UART0, `/dev/ttyAMA10` = ayrı hata ayıklama konektörü; `/dev/serial0` Pi 5'te varsayılan olarak `ttyAMA10`'u gösterir).
- PX4 ↔ Pi bağlantısı: https://docs.px4.io/v1.17/en/companion_computer/pixhawk_rpi (Pi 4 için yazılmış; Pi 5'e özgü bir şey söylemiyor).
- Pixhawk 6C pinleri: https://docs.holybro.com/autopilot/pixhawk-6c/pixhawk-6c-pinout → "Telem 2 Port".

---

## Bölüm 0 · Hazırlık ve güvenlik

| | |
|---|---|
| **Yap** | Pervaneler **takılı değil**. Pixhawk'ı USB'den laptopa (QGroundControl v5.1.4) bağla; araç bataryası gerekmez. Pi kendi adaptöründen beslenir. |
| **Dikkat** | TELEM2'nin **pin 1'i (kırmızı, +5 V) Pi'ye bağlanmaz.** Pi'nin 5 V pinleriyle Pixhawk'ın 5 V'u birleşirse iki kart da zarar görebilir. Bu doğrulamada yalnız 3 kablo var: TX, RX, GND. |
| **Forma yaz** | Tarih, adın, Pi'nin imaj sürümü (`cat /etc/os-release \| grep PRETTY`), çekirdek (`uname -r`). |

## Bölüm 1 · Vision kodunu Pi'ye al

| | |
|---|---|
| **Komut (laptopta)** | `cd ~/Desktop/Projects/Auto-Follow/Vision && python3 pi/deploy/deploy.py tez-icd-sitl-1` |
| **Beklenen** | Deploy aracı Pi'ye bağlanır, `~/Desktop/Projects/Auto-Follow/Vision`'ı bu etikete getirir, `.venv`'i kurar; son satırlarda hata yoktur. |
| **Olmazsa** | `tez-icd-sitl-1` bulunamadı hatası: repo sorumlusu etiketi henüz göndermemiştir, ona sor. SSH hatası: Vision `README.md` → "Raspberry Pi 5" → "Deploy". |
| **Forma yaz** | Pi'de: `git -C ~/Desktop/Projects/Auto-Follow/Vision rev-parse --short HEAD` |

Kontrol (Pi'de):
```bash
cd ~/Desktop/Projects/Auto-Follow/Vision
.venv/bin/python -m vision.icd_dogrulama --help      # üç alt komut görünmeli: gonder, dinle, zaman-olc
```

## Bölüm 2 · D1: Pi 5'in UART'ını aç (Pixhawk henüz bağlı değil)

### 2.1 Seri konsolu kapat, UART donanımını aç

| | |
|---|---|
| **Komut** | `sudo raspi-config` → **3 Interface Options** → **I6 Serial Port** → "login shell over serial?" **No** → "serial port hardware enabled?" **Yes** → Finish → yeniden başlat (`sudo reboot`) |
| **Neden** | Seri konsol açık kalırsa Pi açılış mesajlarını ve giriş ekranını Pixhawk'a giden hatta yazar. Pi 5'te `enable_uart=1` ayarı, hata ayıklama konektörü boşsa çekirdek mesajlarını GPIO 14/15'e yönlendirebilir (Raspberry Pi belgesi, "Configure UARTs"). |

### 2.2 Ayarı kontrol et

```bash
ls -l /dev/ttyAMA0 /dev/serial0 /dev/ttyAMA10
grep -n -E "uart|serial|disable-bt" /boot/firmware/config.txt
cat /proc/cmdline
groups | grep -o dialout
```

| | |
|---|---|
| **Beklenen** | `/dev/ttyAMA0` **var**. `/proc/cmdline`'da `console=ttyAMA0` ya da `console=serial0` **yok**. `groups` çıktısında `dialout` var. |
| **Olmazsa: `/dev/ttyAMA0` yok** | `/boot/firmware/config.txt`'in sonuna (`[all]` altına) şu satırı ekle ve yeniden başlat: `dtparam=uart0=on`. Hâlâ yoksa bu satırı sil, yerine `dtoverlay=uart0-pi5` yaz, yeniden başlat. Hangisinin işe yaradığını forma yaz: spec'e bu girecek (**D1**). İkisi de olmazsa adımı "kaldı" işaretle. |
| **Olmazsa: cmdline'da `console=serial0` / `ttyAMA0` var** | raspi-config adımını tekrarla (login shell **No**). Hâlâ varsa durumu forma yaz. |
| **Olmazsa: `dialout` yok** | `sudo usermod -aG dialout $USER`, çık-gir (ya da yeniden başlat). |
| **Forma yaz** | Bu 4 komutun çıktısı (kopyala-yapıştır). `disable-bt` satırı var mı? Pi 5'te gerekmemeli; varsa ne zaman eklendiğini yaz. |

### 2.3 Geri döngü denemesi (921600 baud)

Pin 8 (GPIO 14, TXD) ile pin 10'u (GPIO 15, RXD) bir dişi-dişi jumper kabloyla birbirine bağla. Pi kendi gönderdiğini geri okuyacak.

```bash
sudo systemctl stop mavlink-router 2>/dev/null   # kuruluysa portu bırakması için
cd ~/Desktop/Projects/Auto-Follow/Vision
.venv/bin/python -c "
import serial, time
s = serial.Serial('/dev/ttyAMA0', 921600, timeout=1)
s.reset_input_buffer()
veri = bytes(range(256)) * 16
s.write(veri); time.sleep(0.3)
geri = s.read(len(veri))
print('geri döngü:', 'TAMAM' if geri == veri else f'HATA ({len(geri)}/{len(veri)} bayt)')
"
```

| | |
|---|---|
| **Beklenen** | `geri döngü: TAMAM` |
| **Olmazsa** | `Permission denied`: `dialout` adımına dön. `HATA (0/4096)`: jumper pin 8–10 arasında mı? `/dev/ttyAMA0` doğru UART mı? (2.2'deki "Olmazsa"). Eksik bayt: aynı komutu 3 kez dene, sonuçları yaz. |
| **Sonra** | Jumper kabloyu **çıkar**. |

## Bölüm 3 · D3: mavlink-router'ı kur

```bash
bash ~/Desktop/Projects/Auto-Follow/Vision/pi/mavlink-router/kur.sh
```

| | |
|---|---|
| **Beklenen** | Beş adım da biter. Adım 1'de paket sürümleri listelenir, adım 2'de `Commit: 42529d55b6 (doğru)`, adım 3'te `mavlink-router version v4`, adım 5'te `active (running)`. |
| **Olmazsa: apt hatası** | İnternet bağlantısını kontrol et; hatayı aynen forma yaz. |
| **Olmazsa: derleme hatası** | Son 30 satırı forma yaz, Bölüm 4'e geçme; repo sorumlusuna haber ver (yedek plan: spec 7.4 "plan B"). |
| **Olmazsa: servis `activating (auto-restart)`** | `journalctl -u mavlink-router -n 20 --no-pager` çıktısını yaz. `Could not open /dev/ttyAMA0` ise Bölüm 2'ye dön. |
| **Forma yaz** | Adım 1'deki paket sürümleri, adım 3'teki sürüm satırı. |

## Bölüm 4 · Kablo (D2) ve Pixhawk ayarları

### 4.1 Pin sırasını kontrol et (D2)

Holybro şemasına göre TELEM2 (pin 1 kartın sağ tarafından sayılır):

| TELEM2 pini | Kablo rengi | Sinyal | Pi 5'te |
|---|---|---|---|
| 1 | kırmızı | +5 V | **bağlama** |
| 2 | siyah | TX (Pixhawk'tan çıkan) | pin 10 (GPIO 15, RXD) |
| 3 | siyah | RX (Pixhawk'a giren) | pin 8 (GPIO 14, TXD) |
| 4 | siyah | CTS | bağlama |
| 5 | siyah | RTS | bağlama |
| 6 | siyah | GND | pin 6 (GND) |

| | |
|---|---|
| **Yap** | Kablonun pin 1'inin (kırmızı) gerçekten kartın sağ tarafında olduğunu ve kendi kablonun renklerinin bu tabloya uyduğunu kontrol et. Ardından yalnız pin 2, 3, 6'yı bağla. |
| **Forma yaz** | Tablo kendi kartına uyuyor mu? Uymuyorsa farkı yaz. Bağlantının fotoğrafını çek ve formla birlikte gönder (**repoya ekleme**). |

### 4.2 Pixhawk parametreleri (yalnız bu deneme için)

Önce **şu anki değerleri** QGroundControl → Parameters'tan oku ve forma yaz; deneme bitince bunlara döneceksin (Bölüm 9).

| Parametre | Ayarlanacak değer |
|---|---|
| `MAV_1_CONFIG` | TELEM 2 (102) |
| `MAV_1_MODE` | Onboard (2) |
| `SER_TEL2_BAUD` | 921600 8N1 |
| `MAV_1_FLOW_CTRL` | 0 (zorla kapalı) |
| `MAV_1_FORWARD` | 0 (kapalı) |
| `MAV_1_RATE` | 46080 |
| `UXRCE_DDS_CFG` | 0 (Disabled) |

| | |
|---|---|
| **Yap** | Değerleri ayarla, Pixhawk'ı yeniden başlat (QGC: Vehicle Setup → Parameters → Tools → Reboot Vehicle). `SER_TEL2_BAUD` ve `MAV_1_FLOW_CTRL` ancak `MAV_1_CONFIG` ayarlanıp yeniden başlatıldıktan sonra görünebilir; görünmüyorsa bir kez daha yeniden başlat. |
| **Forma yaz** | Eski değerler ve "ayarlandı" işareti. |

## Bölüm 5 · Pixhawk'tan mesaj geliyor mu?

```bash
sudo systemctl restart mavlink-router
cd ~/Desktop/Projects/Auto-Follow/Vision
.venv/bin/python -m vision.icd_dogrulama dinle --port 14604 --sure 15
```

| | |
|---|---|
| **Beklenen** | Tabloda `1/1 HEARTBEAT` (≈ 1 Hz), `1/1 ATTITUDE`, `1/1 TIMESYNC` gibi satırlar ve "toplam ... mesaj". |
| **Olmazsa: hiç mesaj yok** | (1) TX ve RX ters olabilir: pin 2 ↔ 3'ü yer değiştir, tekrar dene. (2) QGC'de `MAV_1_CONFIG` ve baud doğru mu, Pixhawk yeniden başlatıldı mı? (3) `journalctl -u mavlink-router -n 20 --no-pager`. Ne denediğini yaz. |
| **Forma yaz** | Tablonun ilk 10 satırı ve "toplam" satırı. |

## Bölüm 6 · Pi → Pixhawk: `KISI_BRG` gönder

Terminal 1:
```bash
cd ~/Desktop/Projects/Auto-Follow/Vision
.venv/bin/python -m vision.icd_dogrulama gonder --yanki-kapat --heartbeat-istegi --sure 60
```
Gönderim sürerken QGroundControl → **Analyze Tools → MAVLink Console**'a şunu yaz:
```
listener debug_array
```

| | |
|---|---|
| **Beklenen (terminal)** | `PX4 heartbeat görüldü`, `HEARTBEAT 5 Hz isteği: ... 4 (MAV_RESULT_FAILED)` (bu beklenen sonuç), `Yankı kapatma ...: 0 (MAV_RESULT_ACCEPTED)`, sonda `Gönderilen KISI_BRG: 600`. |
| **Beklenen (QGC)** | `name: "KISI_BRG"`, `id: 1`, `data:` dizisi `1.00000, <oturum>, <sıra>, 1.00000, 1.00000, 2.00000, 100.00000, 250000.00000, 60.00000, 40.00000, -35.00000, 0.80000, 0.00000, 0.60000, ...` ile başlıyor. |
| **Olmazsa** | QGC'de `never published`: Bölüm 5 geçti mi? Router çıkış süzgeci (Ö16) `DEBUG_FLOAT_ARRAY`'e izin veriyor; `journalctl -u mavlink-router` hata yazıyor mu? |
| **Forma yaz** | Terminal çıktısı ve QGC'deki `listener` çıktısı. |

## Bölüm 7 · D3: servis dayanıklılığı

### 7.1 Çökünce kendiliğinden kalkıyor mu?

```bash
systemctl show -p MainPID -p NRestarts mavlink-router
sudo kill -9 $(systemctl show -p MainPID --value mavlink-router)
sleep 3
systemctl show -p MainPID -p NRestarts mavlink-router
systemctl is-active mavlink-router
```

| | |
|---|---|
| **Beklenen** | İkinci çıktıda `MainPID` farklı, `NRestarts` 1 artmış, son satır `active`. |
| **Olmazsa** | `journalctl -u mavlink-router -n 30 --no-pager` çıktısını yaz. |

### 7.2 Pi açılınca kimse giriş yapmadan başlıyor mu?

`sudo reboot`. Pi açılınca **masaüstüne/SSH'a giriş yapmadan önce** bekleme yok; sonra SSH ile bağlanıp:
```bash
systemctl is-active mavlink-router
systemctl show -p ActiveEnterTimestamp mavlink-router
uptime
```

| | |
|---|---|
| **Beklenen** | `active`; servisin başlama zamanı açılıştan birkaç saniye sonra (giriş yaptığın andan önce). |

## Bölüm 8 · Uzun deneme (30 dk) ve D14 Aşama 1

### 8.1 30 dakika kesintisiz dinleme

```bash
cd ~/Desktop/Projects/Auto-Follow/Vision
.venv/bin/python -m vision.icd_dogrulama dinle --port 14604 --sure 1800
```

| | |
|---|---|
| **Beklenen** | 30 dk sonunda tablo. `1/1 HEARTBEAT` ≈ 1800 adet; "herhangi iki mesaj arasındaki en uzun boşluk" 1 s'nin altında. |
| **Forma yaz** | `1/1 HEARTBEAT`, `1/1 ATTITUDE` satırları ve "toplam" satırı. |

### 8.2 Hat gecikmesi ölçümü (10 dk)

`gonder` çalışıyorsa önce durdur (ikisi aynı anda çalışmaz).
```bash
mkdir -p ~/auto-follow-kayitlar
cd ~/Desktop/Projects/Auto-Follow/Vision
.venv/bin/python -m vision.icd_dogrulama zaman-olc --sure 600 --csv ~/auto-follow-kayitlar/zaman-olc-$(date +%Y%m%d-%H%M).csv
```

| | |
|---|---|
| **Beklenen** | Son üç satır: gönderilen / alınan / kayıp; gidiş-dönüş ortanca, %95, en büyük; "Hat gecikmesi tahmini". Kabaca beklenen: gidiş-dönüş birkaç ms, kayıp 0'a yakın. |
| **Olmazsa: `hiç cevap alınmadı`** | Bölüm 5 geçti mi? Router çalışıyor mu? |
| **Forma yaz** | Son üç satır aynen. CSV dosyasını **repoya ekleme**; repo sorumlusu isterse ayrıca gönder. |

## Bölüm 9 · Bitiş

| | |
|---|---|
| **Pixhawk** | Parametreleri Bölüm 4.2'de yazdığın eski değerlere döndür, yeniden başlat. (Araç için kalıcı ayar yol haritası m16/m23'te yapılacak.) |
| **Pi** | Router servisi kurulu kalabilir; istemezsen `sudo systemctl disable --now mavlink-router`. |
| **Form** | `SONUC-FORMU.md`'yi doldur, fotoğrafla birlikte repo sorumlusuna gönder. Ham CSV, log ve fotoğraf **hiçbir repoya eklenmez**. |
