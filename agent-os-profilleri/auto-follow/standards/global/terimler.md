## Terimler: sivil ve tarafsız dil

Bu bir **üniversite lisans tezi projesidir**: bir kişiyi kamerayla algılayıp belli bir mesafeden **takip eden (follow)** bir İHA. Projedeki her ad ve metin bunu açıkça yansıtır. Askerî veya saldırı çağrışımı yapan kelimeler **kullanılmaz**.

Kural her yerde geçerlidir: kod (değişken, fonksiyon, sınıf, dosya), PX4 parametre/modül/mesaj adları, MAVLink `name` alanları, log alanları, commit mesajları, branch ve PR adları, spec'ler ve dokümanlar.

### Yasak kelimeler ve yerine kullanılacaklar

| Kullanma | Yerine kullan (Türkçe) | Kodda (örnek) |
|---|---|---|
| hedef, target (takip edilen kişi için) | takip edilen kişi, kişi, özne | `kisi`, `subject`, `followed_person` |
| hedef vektörü, hedef doğrultusu | kişi doğrultusu, görüş doğrultusu | `bearing`, `dogrultu` |
| LOS, line of sight | görüş doğrultusu | `bearing`, `brg` |
| hedef tespiti / hedef seçimi | kişi algılama / takip edilecek kişinin seçimi | `detection`, `kisi_secimi` |
| hedef kaybı | kişi kaybı, algılama kaybı | `kisi_kayip`, `detection_lost` |
| kilitlenme, lock-on, kilitli takip | takibe başlama, takip ediliyor | `takip_basladi`, `following` |
| angajman, engage, intercept, önleme | takip, yaklaşma | `follow`, `approach` |
| nişan, aim, ateş, vuruş, strike, hit, imha | (karşılığı yoktur, kullanılmaz) | — |
| tehdit, threat, düşman, saldırı, attack | (karşılığı yoktur, kullanılmaz) | — |
| kovalama, chase, pursuit | takip | `follow` |
| kamikaze, mühimmat, silah, payload drop | (karşılığı yoktur, kullanılmaz) | — |

"Hedef" kelimesi **amaç** anlamında da kullanılmaz; yerine "amaç", "beklenen değer", "istenen değer" yazılır (ör. "hedef frekans" → "istenen frekans").

### İstisnalar (dokunulmaz)

Değiştiremediğimiz dış adlar olduğu gibi kullanılır, ama yeni adlarımıza örnek alınmaz:

- PX4 v1.17.0 ve MAVLink'in kendi adları (kilitli kod): `target_system`, `target_component`, `SET_POSITION_TARGET_LOCAL_NED`, `landing_target`, `kill switch` vb.
- Derleme araçlarının terimleri: `make` / CMake "target", Gazebo `gz_*` derleme hedefleri. Dokümanda "derleme hedefi (make target)" yazılabilir.

### Uygulama

- Yeni bir ad koyarken önce bu tabloya bak.
- Mevcut dosyalarda yasak bir kelime görürsen, dokunduğun iş kapsamındaysa düzelt; değilse spec'teki "uyarlanacaklar listesi"ne ya da repo sorumlusuna bildir.
- Tabloda olmayan ama aynı çağrışımı yapan bir kelimeyle karşılaşırsan kullanma; tabloya eklenmesi için repo sorumlusuna sor.
