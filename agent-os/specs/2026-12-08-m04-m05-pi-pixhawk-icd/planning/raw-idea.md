# Ham Fikir: Pi ↔ Pixhawk haberleşme yöntemi ve ICD (m04 + m05)

Tarih: 2026-12-08

## Açıklama

Yol haritası madde 4 + 5 birleşik spec: Pi ↔ Pixhawk haberleşme yöntemi ve ICD (çatı repo, ortak spec). Konuşmada netleşen kararlar: (1) Fiziksel bağlantı Pi 5 UART → Pixhawk 6C TELEM2 (UART5, /dev/ttyS3, 3.3V); USB uçuşta kullanılmaz, sadece bench/hata ayıklama (gerekçe: CBRK_USB_CHK varsayılan 197848 ile kontrol kapalı ama PX4 'Flying with USB is not safe' diyor; USB bağlıyken kritik batarya uyarı sesi ve avionik voltaj kontrolü atlanıyor; arm'lıyken USB yeniden yapılandırılmıyor; çift 5V besleme). (2) Kontrol PX4'te çalışır; Pi yalnızca görüntüden çıkan takip edilen kişiye ait bilgiyi gönderir (yaklaşım A). (3) Mesaj: DEBUG_FLOAT_ARRAY → debug_array uORB (58 float, id, name; ULog'da varsayılan kayıtlı; başka modül okumuyor). PX4 timestamp'i alım anı olarak koyuyor, bu yüzden çekim zamanı/gecikme dizinin içinde taşınmalı. Elenen adaylar: DEBUG_VECT (3 float), NAMED_VALUE_FLOAT (tek değer), LANDING_TARGET (iniş semantiği, precland/estimator yan etkisi, yalnız LOCAL_NED), FOLLOW_TARGET (GPS lat/lon). Açık sorular: dizinin alan düzeni, Pi çıktısının türü (piksel sapması / açı / body frame yön vektörü — m10 ile ilişkisi), frame/birim, frekans, zaman damgası, kişi yok/eski veri davranışı, baud rate, ICD sürümleme.
