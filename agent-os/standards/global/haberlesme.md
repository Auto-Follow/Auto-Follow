## Pi ↔ Pixhawk haberleşmesi

- Raspberry Pi 5 ile Pixhawk 6C arasındaki **her mesaj** çatı repodaki ICD'ye (arayüz tanım dokümanı) uyar:
  `Auto-Follow/agent-os/specs/2026-12-08-m04-m05-pi-pixhawk-icd/`
- Mesaj türü, `name`/`array_id`, alan sırası, birim, frame ve "kişi yok / geçersiz / eski veri" davranışı **ICD değişmeden** değiştirilmez. Değişiklik gerekiyorsa önce ICD değişir (çatıda PR), sonra kod.
- ICD'de olmayan bir mesaj veya alan kendi başına eklenmez.
- ICD sabitleri (alan indeksleri, sürüm numarası, zaman aşımları) her repoda kendi kodunda tutulur; kopyanın yanında ICD sürümü yorum olarak yazılır. Alt repo kodu çalışırken çatıdaki dosyaları okumaz (`../` yok).
- Mesaj, alan ve parametre adları `global/terimler.md` kurallarına uyar.
- ICD'ye uymayan mevcut kod, ICD'deki "uyarlanacaklar listesi"ne göre kendi yol haritası maddesinin branch'inde düzeltilir.
