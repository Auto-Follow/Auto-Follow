# Sonuç formu: Raspberry Pi 5 + Pixhawk 6C doğrulaması (ICD sürüm 1)

Doldurma: her satırda `[ ]` işaretini `geçti` / `kaldı` / `yapılmadı` yap, istenen çıktıyı ```` ``` ```` blokların içine yapıştır. Bitince bu dosyayı (ya da kopyasını) fotoğraflarla birlikte repo sorumlusuna gönder. Liste: `DOGRULAMA-LISTESI.md`.

## Genel

| Alan | Değer |
|---|---|
| Tarih | |
| Doğrulamayı yapan | |
| Pi OS (`/etc/os-release` PRETTY_NAME) | |
| Çekirdek (`uname -r`) | |
| Vision commit (Bölüm 1) | |
| Pixhawk firmware (QGC → Summary) | |

## Bölüm 2 · D1: Pi 5 UART

- 2.1 raspi-config (login shell No, hardware Yes): `[ ]`
- 2.2 `/dev/ttyAMA0` var: `[ ]` — işe yarayan ayar: ☐ yalnız raspi-config ☐ `dtparam=uart0=on` ☐ `dtoverlay=uart0-pi5` ☐ başka: ________
```
(ls -l /dev/ttyAMA0 /dev/serial0 /dev/ttyAMA10)

(grep -n -E "uart|serial|disable-bt" /boot/firmware/config.txt)

(cat /proc/cmdline)
```
- 2.3 Geri döngü 921600: `[ ]` (3 denemenin sonucu): ________

## Bölüm 3 · D3: mavlink-router kurulumu

- `kur.sh` beş adım: `[ ]`
- Commit `42529d55b6` doğrulandı: `[ ]`
```
(adım 1'deki paket sürümleri)

(adım 3: mavlink-routerd --version)
```

## Bölüm 4 · D2 ve Pixhawk ayarları

- 4.1 Pin tablosu kartla uyuşuyor: `[ ]` — fark varsa: ________ — fotoğraf gönderildi: `[ ]`
- 4.2 Eski parametre değerleri:

| Parametre | Eski değer | Ayarlandı |
|---|---|---|
| `MAV_1_CONFIG` | | `[ ]` |
| `MAV_1_MODE` | | `[ ]` |
| `SER_TEL2_BAUD` | | `[ ]` |
| `MAV_1_FLOW_CTRL` | | `[ ]` |
| `MAV_1_FORWARD` | | `[ ]` |
| `MAV_1_RATE` | | `[ ]` |
| `UXRCE_DDS_CFG` | | `[ ]` |

## Bölüm 5 · Pixhawk'tan mesaj

- `dinle` PX4 mesajlarını görüyor: `[ ]` — TX/RX yer değiştirmek gerekti mi: ________
```
(tablonun ilk 10 satırı ve "toplam" satırı)
```

## Bölüm 6 · `KISI_BRG` gönderimi

- HEARTBEAT isteği reddedildi (FAILED): `[ ]`
- Yankı kapatma kabul edildi (ACCEPTED): `[ ]`
- QGC `listener debug_array` → `KISI_BRG`, id 1: `[ ]`
```
(terminal çıktısı)

(QGC listener çıktısı)
```

## Bölüm 7 · Servis dayanıklılığı

- 7.1 `kill -9` sonrası yeniden başladı: `[ ]` — NRestarts önce/sonra: ____ / ____
- 7.2 Yeniden başlatmadan sonra giriş yapmadan `active`: `[ ]`
```
(7.2 çıktısı)
```

## Bölüm 8 · Uzun deneme ve hat gecikmesi

- 8.1 30 dk dinleme: `[ ]`
```
(1/1 HEARTBEAT, 1/1 ATTITUDE ve "toplam" satırları)
```
- 8.2 D14 Aşama 1 (`zaman-olc --sure 600`): `[ ]`
```
(son üç satır)
```

## Bölüm 9 · Bitiş

- Pixhawk parametreleri eski değerlere döndü: `[ ]`
- Router servisi: ☐ kurulu bırakıldı ☐ kapatıldı

## Karşılaşılan sorunlar ve notlar

(Ne oldu, ne denedin, ne işe yaradı.)
