# Autopilot devir notu: m15'e kalanlar (ICD sürüm 1)

Karar S7 (2026-12-13): PX4 tarafı arayüz testi (GoogleTest, "paketten karara") m15'te yazılır. Sınadığı kod, yani `KISI_BRG`'yi okuyup kabul/ret kodu üreten mantık, `ozellik/m15-takip-kodu` dalında. Yol haritası **madde 5**, bu testler geçince işaretlenir. Madde 4'ün laptop kısmı bu spec'te geçti (`01-laptop-sitl-dogrulamasi.md`).

## 1. Test vektörleri

- Asıl kopya: çatı `agent-os/specs/2026-12-08-m04-m05-pi-pixhawk-icd/test-vektorleri/icd-v1-test-vektorleri.yaml`.
- Autopilot'a **kopyalanır** (kural 7: PX4 kodu çatıyı okumaz). Değerler C++ sabitlerine elle yazılır; kopyanın başına `ICD sürüm 1`, asıl kopyanın yolu ve kopya tarihi eklenir (spec 7.1).
- Vision'daki kopya: `tests/veri/icd_v1_test_vektorleri.yaml`. Beklenen kodların spec 6.3 ile tutarlı olduğunu Vision'daki başvuru testi (`tests/test_icd.py::test_beklenen_kodlar_spec_6_3_ile_tutarli`) gösteriyor. Bu test PX4 kodu değil; GoogleTest aynı sonucu PX4 kodunda göstermeli.

| TV | Adım | Beklenen `kontrol_sonuc` | `gecikme_yontem` | Not |
|---|---|---|---|---|
| TV1 | 1 | 0 | 2 | Geçerli, saat eşlenmiş; gerçek yaş 65 ms |
| TV2 | 1 | 6 | — | Kişi yok; ret sayılmaz, ayrı sayaç; kişi kayıp hemen |
| TV3 | 1 | 11 | — | Karesiz geçersiz; zaman alanları NaN olduğu halde kontrol 3 geçer |
| TV4 | 1 | 0 | 1 | Saat eşlenmemiş; gerçek yaş 64 ms |
| TV5 | 1, 2 | 0, 0 | 2, 2 | 16 777 215 → 0 ileri sayılır |
| TV6 | 1, 2 | 0, 0 | 2, 2 | Oturum değişti; sıra karşılaştırılmaz |
| TV7 | 1, 2, 3 | 0, 4, 4 | 2, —, — | Tekrar ve geri; adım 3'te "önceki" hâlâ adım 1 |
| TV8 | 1 | 10 | — | ICD sürümü 2 |
| TV9 | 1 | 2 | — | `durum = 1`, `brg_y` NaN (kontrol 7) |
| TV10 | 1 | 3 | — | Norm 1,2, `AF_NORM_TOL = 0,1` |
| TV11 | 1 | 5 | — | Gerçek yaş 604 ms |
| TV12 | 1 | 0 | 2 | Çekim zamanı 12 345 678 901 µs = 12345 s + 678901 µs |
| TV13 | — | — | — | `TAKIP_DRM` örneği (Pi tarafı çözümleme; PX4 stream'inin ürettiği paketle karşılaştırılabilir, 124 bayt) |
| TV14 | — | — | — | `TAKIP_DRM`, PASIF, hiç kabul yok |

Her adımın bağlamı (`varis_us`, `px4_simdi_us`) dosyada yazılı. Sabitler: `AF_NORM_TOL = 0,1`, zaman aşımı 0,5 s, tutarlılık eşiği 100 ms.

## 2. Bu spec'in m15'e bıraktığı açık nokta

- **TV14'te `kontrol_sonuc`:** Spec 4.2 bu alana "değer yok" demiyor. Hiç mesaj gelmemişken ne yazılacağı tanımlı değil. Vektörde **0** yazıldı ve "`kabul_sayisi = 0` ile birlikte okunur" notu düşüldü. m15 başka bir değer seçerse (ör. ayrı bir "henüz mesaj yok" kodu) önce spec 4.2 ve vektör dosyası değişir, ardından ICD sürümünün artıp artmayacağına bakılır (7.1).

## 3. m15'e kalan doğrulamalar

| # | Ne | Kaynak |
|---|---|---|
| D4 (kalan) | Yankı kapatıldıktan sonra `TAKIP_DRM`'nin 10 Hz sürmesi; yeni stream `streams_list`'te `DEBUG_FLOAT_ARRAY`'den **sonra** | spec 4.3 |
| D5 | Yeni stream ve yeni alanların flash maliyeti (`make px4_fmu-v6c_default`) | spec 4.3 |
| D11 | `pi_bagli`'nin `telemetry_status.heartbeat_type_onboard_controller`'dan okunması | spec 4.2 |
| GoogleTest | TV1–TV12 "paketten karara"; TV13 stream çıktısı | spec 7.2, yukarıdaki tablo |

## 4. SITL'de görülen ve m15'i ilgilendiren davranışlar (2026-12-13)

- `SET_MESSAGE_INTERVAL(350, -1)`, SITL'de 14580 bağlantısından `DEBUG_FLOAT_ARRAY` stream'ini siliyor (`COMMAND_ACK` ACCEPTED). Yeni stream eklenince aynı isteğin onu etkilememesi D4'ün kalan kısmıdır.
- `debug_array`'in ilk ≈ 0,5 s'si ULog'a girmiyor: logger yeni konuya sonradan abone oluyor. Ham girdinin kaydı `auto_follow_status` üzerinden yapılırsa (m15) bu sorun olmaz.
- Router ucu: m06 ve m15'teki SITL göndericileri 14540 yerine **14601**'e bağlanır (`udpin:127.0.0.1:14601`). Router: `mavlink-routerd -c Vision/pi/mavlink-router/main-sitl.conf`.
- Pi programları MAVLink'i `development` sözlüğüyle okur (spec Bölüm 9).
