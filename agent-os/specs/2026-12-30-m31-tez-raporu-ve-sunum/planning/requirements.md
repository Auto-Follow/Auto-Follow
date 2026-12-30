# Spec Requirements: Tez raporu ve sunum (m31)

## Initial Description

`raw-idea.md`. Yol haritası maddesi 31 (Lisans tezi raporu). İş, 2026-12-30'da sunumu da kapsayacak şekilde genişletildi.

## Requirements Discussion

### Kararlar (2026-12-30)

- İki teslim var: rapor ve sunum. İkisi de 3 Ocak 2027 Pazar gününe kadar biter.
- Önce rapor yazılır. Sunumun görev dağılımı 1 Ocak Cuma yapılır.
- Rapor ayrıntılıdır; sunum yapılan işi büyük resimde anlatır.
- Raporu üç kişi yazar, sunumda dört kişi yer alır. Yusuf Ortatepe raporda yazar değildir; onun yaptığı işleri (Hailo kurulumu, Pi'deki tespit programı, pikselden gövdeye dönüşüm) Hüseyin yazar.
- Her bölüm ayrı Word dosyası olarak hazırlanır, Drive'daki `1-Rapor` klasörüne yüklenir. Hüseyin birleştirir. İçindekiler birleştirmede oluşturulur.
- Şablondaki alt başlıklar örnektir, yazan kişi değiştirebilir. Ana başlıklar, numaralandırma ve biçim değişmez.

### Rapor dağılımı

| Bölüm | Yazan | Son tarih (23.59) | Dosya |
|---|---|---|---|
| Özet ve Abstract | Hüseyin | 1 Ocak Cuma | `0_Ozet_Huseyin.docx` |
| 1. Giriş | Hüseyin | 31 Aralık Perşembe | `1_Giris_Huseyin.docx` |
| 2. Sistem Mimarisi | Ahmet Kazalcı | 31 Aralık Perşembe | `2_SistemMimarisi_Ahmet.docx` |
| 3. Görüntü İşleme | Hüseyin | 31 Aralık Perşembe | `3_GoruntuIsleme_Huseyin.docx` |
| 4. Haberleşme | Hüseyin | 31 Aralık Perşembe | `4_Haberlesme_Huseyin.docx` |
| 5. Kontrol Katmanı ve PX4 | Yusuf Kurt | 31 Aralık Perşembe | `5_Kontrol_YusufKurt.docx` |
| 6. Simülasyon | Ahmet Kazalcı | 31 Aralık Perşembe | `6_Simulasyon_Ahmet.docx` |
| 7. Sonuçlar ve Öneriler | Yusuf Kurt | 1 Ocak Cuma | `7_Sonuclar_YusufKurt.docx` |

Slaytlar 2 Ocak Cumartesi, son kontrol 3 Ocak Pazar.

### Açık sorular

1. Kamera kalibrasyonu: kullanıcı yapıldığını söyledi, üç repoda da sonucu yok. `Vision/config/kamera/pi.yaml` nominal değer taşıyor ve "kalibre edilmemiş" yazıyor. Gerekenler: fx, fy, cx, cy, distorsiyon katsayıları, reprojection error, çözünürlük, fotoğraf sayısı, kullanılan yazılım.
2. Kamera montajı: −35° eğim ve [0,151; 0; 0,035] m öteleme önerilen değer olarak kayıtlı. Araçta ölçüldü mü?
3. ICD laptop'ta SITL ile doğrulandı. Pi 5 ↔ Pixhawk 6C donanımında denendi mi?
4. Raporun sayfa sınırı, sunumun süresi belli değil.
5. Kapak bilgileri eksik: üniversite, bölüm, öğrenci numaraları, danışman, tez başlığı.
6. Hailo anlatımı için öneri kullanıcıya sunuldu, onayı bekleniyor (aşağıda).

### Existing Code to Reference

- Pikselden gövdeye dönüşüm: Vision `src/vision/gorus_dogrultusu.py`, `kamera_modeli.py`; spec `2026-11-13-m10-piksel-body-frame`
- Hailo ve tespit programı: Vision `src/vision/insan_tespiti.py`, `config/tespit/pi.yaml`; spec `2026-12-05-m02-hailo-kurulum`, `2026-12-05-m00-pi-deploy`
- Haberleşme: çatı branch `ozellik/m04-m05-pi-pixhawk-icd`, spec `2026-12-08-m04-m05-pi-pixhawk-icd` ve `docs/teknik/mavlink-frame-yapisi.md`

## Visual Assets

- `visuals/01-hoca-bicim-kurallari.jpeg`: hocanın biçim kuralları tablosu.

## Requirements Summary

### Biçim kuralları (hoca)

| Konu | Değer |
|---|---|
| Kenar boşlukları | Sol 3 cm (cilt payı); sağ, üst ve alt 2,5 cm |
| Gövde metni | Times New Roman 12 pt, 1,5 satır aralığı, iki yana yaslı, paragraf sonrası 6 pt |
| Bölüm başlığı | 14 pt, kalın, büyük harf, her bölüm yeni sayfada |
| Alt başlıklar | 12 pt, kalın |
| Şekil / tablo başlığı | Şeklin altında / tablonun üstünde |
| Denklemler | Ortalı, numarası sağda: (3.1) |
| Sayfa numarası | Ön kısımda Roma rakamı, Giriş'ten itibaren 1, 2, 3 |
| Kaynak gösterimi | Metinde [1], [2]; kaynakça IEEE biçiminde |
| Dil | Türkçe, edilgen ve akademik; Abstract İngilizce |

### Hüseyin'in bölümlerinin içeriği

- **3. Görüntü İşleme:** YOLOv8s modeli, Hailo-8'e aktarım, kamera kalibrasyonu, iç ve dış parametrelerle pikselden gövde eksenine dönüşüm.
- **4. Haberleşme:** Pixhawk 6C ile Raspberry Pi 5 arasındaki hat, MAVLink frame yapısı, ICD, zaman eşleme.

### Doğrulanan teknik bilgiler

- Pi'de çalışan `yolov8s.hef`, Hailo Model Zoo v2.18.0'dan hazır derlenmiş olarak indirildi (giriş 640×640, COCO). Ekip dönüşümü kendisi yapmadı.
- `yolov8s_384x640.onnx` simülasyonda kullanılan ayrı dosyadır; HEF ondan üretilmedi.
- Öneri: dönüşüm zinciri yöntem olarak anlatılır, üreticinin derlediği HEF'in kullanıldığı açıkça yazılır.

### Scope Boundaries

**In Scope:** rapor şablonu, 1, 3 ve 4. bölümler, Özet, birleştirme, kaynakça; sunumun planı ve şablonu.

**Out of Scope:** 2, 5, 6 ve 7. bölümlerin yazımı (ilgili kişiler), yeni kod, kendi veri kümemizle model eğitimi.

### Technical Considerations

- Yapılan, simülasyonda denenen, gerçek donanımda denenen ve planlanan işler raporda ayrı gösterilir (yol haritası madde 31).
- Metin kullanıcıyla alt başlık alt başlık, onayı alınarak yazılır.
- Drive bağlantısı bu dosyaya yazılmaz: repo herkese açıktır ve bağlantıyı bilen herkes klasörü düzenleyebilir.
