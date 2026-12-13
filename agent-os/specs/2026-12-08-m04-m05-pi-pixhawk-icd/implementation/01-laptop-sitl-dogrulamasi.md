# Laptop SITL doğrulaması (Görev grubu 6) — 2026-12-13

Spec 7.3 ("gönder–logla"), D4'ün SITL kısmı ve D3'ün donanım gerektirmeyen maddeleri. Hiçbir `.ulg`, CSV ya da log repoya eklenmedi; aşağıda yalnız sayılar ve kısa alıntılar var.

## Düzen

| | Değer |
|---|---|
| Laptop | Ubuntu 24.04.5 LTS |
| PX4 | Autopilot `ozellik/m04-m05-pi-pixhawk-icd` @ `beb159aa9b` (v1.17.0 kilidi sağlam; `main`'den farkı yalnız `tez/env/VERSIONS.md`) · `HEADLESS=1 make px4_sitl gz_x500` (Gazebo Harmonic) |
| Router | mavlink-router **v4** (`42529d55b6`), laptopta kaynaktan derlendi · `mavlink-routerd -c pi/mavlink-router/main-sitl.conf` |
| Vision | `ozellik/m04-m05-pi-pixhawk-icd` @ `08d7bbf` (ilk tur), `7725403` (sözlük düzeltmesinden sonra tekrar, aşağıda) · `.venv`, pymavlink 2.4.50 |
| Log çözümleme | pyulog 1.2.4 |
| Kayıt ayarı (Ö19) | `param set SDLOG_PROFILE 163`, SITL yeniden başlatıldı; `SDLOG_MODE = 1`. Bitince 131'e döndürüldü |

Router açılış çıktısı (beş uç da açıldı):
```
Opened UDP Client [4]bench: 127.0.0.1:14604
Opened UDP Client [6]kayit: 127.0.0.1:14603
Opened UDP Client [8]osd: 127.0.0.1:14602
Opened UDP Client [10]gonderici: 127.0.0.1:14601
Opened UDP Server [12]px4: 127.0.0.1:14540
```

## Sonuçlar (spec 7.3 görülecekler)

| # | Komut | Görülen | Sonuç |
|---|---|---|---|
| (d) önce | `gonder --sure 10` (14601) + `dinle --port 14604` | 100 gönderildi; 14604'te `1/1 DEBUG_FLOAT_ARRAY[KISI_BRG/1] (yankı)` 100 adet | **Geçti**: yankı var |
| (d) sonra | `gonder --sure 15 --yanki-kapat` + `dinle --port 14604` | `COMMAND_ACK` 0 (ACCEPTED); 150 gönderildi, 14604'te 1/1 kaynaklı `KISI_BRG` **0**; `mavlink status streams`'te 14580 bağlantısında `DEBUG_FLOAT_ARRAY` artık yok | **Geçti**. `TAKIP_DRM`'nin 10 Hz sürmesi m15'e kaldı (stream henüz yok) |
| (a) | gönderim sürerken `px4-listener debug_array -n 2` | `name: "KISI_BRG"`, `id: 1`, `data[0..19]` = TV1 (oturum 4897360, sıra 94), 20–57 sıfır | **Geçti** |
| (e) | `gonder --heartbeat-istegi` | `COMMAND_ACK` 4 (MAV_RESULT_FAILED) | **Geçti**: v1.17.0 reddediyor (Ö10) |
| (e) | `px4-mavlink stream -u 14580 -s HEARTBEAT -r 5` + `dinle --port 14604 --sure 10` | `1/1 HEARTBEAT` 50 adet, 5,00 Hz; `mavlink status streams`: `HEARTBEAT 5.00 (5.000) 21` | **Geçti** (D4'ün SITL kısmı) |
| (b) | ULog `16_10_23.ulg`, `debug_array` | 525 kayıt; hepsi `name = KISI_BRG`, `id = 1`; değerler TV1 ile aynı | **Geçti** |
| (c) | gönderilen / ULog'da | oturum 2726513: 100 / 95 · oturum 4897360: 150 / 150 · oturum 4815985: 300 / 280 | **Geçti** (kayıpların nedeni aşağıda) |

**Kayıpların nedeni:**
- İlk oturumda eksik olan 5 kayıt sıra 0–4'tür, yani ilk 0,5 s. `debug_array` konusu ilk mesajla oluşuyor ve logger yeni konuları belli aralıklarla tarıyor; ilk mesajlar logger konuya abone olmadan önce geldi. Sonraki oturumlarda kayıp yok. Uçuşta ham girdi `auto_follow_status` üzerinden kaydedileceği için (m15) bu bir sorun değil.
- Üçüncü oturumdaki 20 kayıp, router'ın bilerek 2 s kapatıldığı süreye denk geliyor (D3, aşağıda).

## D3: donanım gerektirmeyen maddeler

| Madde | Nasıl denendi | Görülen | Sonuç |
|---|---|---|---|
| Uçlar arası iletim (OSD `KISI_BRG`'yi router'dan okuyabiliyor mu, 2.4) | `dinle --port 14602` | `1/191 DEBUG_FLOAT_ARRAY[KISI_BRG/1] (router iletti)` 100/100, `1/191 HEARTBEAT` | **Geçti** |
| Bir program kapalıyken diğerleri | 14603'te hiç dinleyici yokken; 14602'de dinleyici 3 s açıldı, kapandı, 2 s sonra yeniden açıldı | 14604'te en uzun boşluk 0,019 s; 14602 iki açılışta da 30/30 `KISI_BRG` | **Geçti** |
| Router yeniden başlama (6.5) | `gonder --sure 30` ve `dinle --port 14604` sürerken router durduruldu, 2 s sonra yeniden başlatıldı | Programlar yeniden başlatılmadan akış geri geldi; 14604'te en uzun boşluk 2,02 s; PX4'e varan `KISI_BRG` 280/300 (kayıp yalnız kesinti süresinde) | **Geçti** |
| Çıkış süzgeci (Ö16) | 14604'ten (compid 25) `PARAM_SET COM_OBC_LOSS_T = 7` ve `SYSTEM_TIME` (yıl ≈ 2058) | Parametre değişmedi (`px4-param show`: 6,0 kaldı); PX4'ün `SYSTEM_TIME`'ı gerçek saati göstermeye devam etti | **Geçti** |
| Çıkış süzgeci, karşı deneme | Aynı `PARAM_SET` router'sız, PX4'ün GCS ucuna (18570) | Parametre 5,0 → 6,0 değişti; yani yukarıdaki engelleme PX4'ten değil süzgeçten | Kanıt. Parametre sonra 5,0'a döndürüldü |

## D14 Aşama 1 kuru denemesi (`zaman-olc`)

`zaman-olc --sure 30`: 300 soru, 300 cevap, kayıp 0; gidiş-dönüş ortanca 0,807 ms, %95 1,917 ms, en büyük 5,102 ms. SITL'de hat UDP'dir, bu sayılar seri hattı temsil etmez; amaç programı denemekti. Ölçümün asıl kısmı ekip üyesinin paketindedir.

## Karşılaşılan sorunlar ve bulgular

1. **pymavlink 2.4.50 `common` sözlüğü `AVAILABLE_MODES` (435) ve `CURRENT_MODE` (436) mesajlarını tanımıyor.** PX4 v1.17.0 bu mesajları gönderiyor ve ICD 4.1'de OSD bunları kullanıyor. `development` sözlüğü ikisini de tanıyor ve `common`'ı da içeriyor. Vision'da `vision.icd` ve test programı `development`'a geçirildi (`7725403`, testle korunuyor). **OSD (m24) ve kayıt (m26) da `development` sözlüğünü kullanmalı**: bu not spec Bölüm 9'a eklendi. `ESC_INFO` (290), `ESC_STATUS` (291), `LINK_NODE_STATUS` (8) gibi bazı mesajları iki sözlük de tanımıyor; bunlar ICD'de kullanılmıyor, 290/291 zaten kapatılan akışlarda (4.1).
2. **Aynı parametre art arda okunduğunda PX4 her seferinde cevap vermiyor.** Router üzerinden de, router'sız (GCS ucu) da aynı: üç okumadan genellikle yalnız ilki cevap aldı. Yani router'dan kaynaklanmıyor. OSD parametre okurken cevap gelmezse birkaç saniye arayla yinelemeli (m24'e not).
3. **TIMESYNC paketi 30 değil ≈ 26 bayt.** MAVLink 2 sondaki sıfır baytları kırpıyor. Bu yüzden iletim farkı 0,890 yerine 0,933 ms; aradaki 0,04 ms ihmal edilebilir. `zaman-olc` gerçekten gönderdiği paketin boyutunu kullanıyor.
4. `make px4_sitl` arka planda (terminalsiz) çalışınca `pxh` kabuğu girdi bekliyor. Komutlar `build/px4_sitl_default/bin/px4-<komut>` istemcileriyle verildi; çıktıları PX4 konsoluna yazılıyor.

## Uyumlu sürüm etiketi (kural 6, S6)

Yerel olarak açıldı, **gönderilmedi** (göndermek repo sorumlusunun onayıyla):
- Autopilot `beb159aa9b`: `tez-icd-sitl-1`
- Vision `7725403`: `tez-icd-sitl-1`

Etiket notu: "ICD sürüm 1 — laptop SITL doğrulaması (spec 7.3, D3 laptop, D4 SITL), 2026-12-13".
