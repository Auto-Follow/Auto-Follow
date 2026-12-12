<!-- cspell:disable -->
# MAVLink frame yapısı: Pi'den Pixhawk'a bir mesaj nasıl gider?

> **Bu doküman ne?** Raspberry Pi'nin Pixhawk'a gönderdiği "kişi doğrultusu" mesajının (`KISI_BRG`) hatta **bayt bayt** nasıl taşındığını anlatan bilgilendirme notu. Yanında hattın kendisini de anlatır: Pi'deki programlar, mavlink-router, UART ve PX4 arasında paket nasıl dolaşır. Amaç, ICD spec'indeki kararları (alan düzeni, paket boyutu, kimlikler, portlar) neye dayandığını bilerek onaylayabilmek. Derine inmez; kod yazmak için değil, resmi görmek içindir.
>
> **Kaynak:** MAVLink 2 serileştirme sayfası, https://mavlink.io/en/guide/serialization.html (okunma: 2026-12-12). Örnek paket pymavlink 2.4.50 ile üretilmiştir. Alan düzeni ICD sürüm 1 **taslağına** göredir (`agent-os/specs/2026-12-08-m04-m05-pi-pixhawk-icd/spec.md`, Bölüm 3); taslak değişirse bu doküman da güncellenir.

## Verilenler

| Büyüklük | Sembol | Değer | Not |
|---|---|---|---|
| Seri hat hızı | $R$ | $921\,600\ \text{bit/s}$ | TELEM2 ↔ Pi UART |
| Bir baytın hattaki uzunluğu | $b$ | $10\ \text{bit}$ | 8N1: 1 başlangıç + 8 veri + 1 bitiş biti |
| MAVLink 2 başlığı | $H$ | $10\ \text{bayt}$ | Her pakette sabit |
| CRC | $C$ | $2\ \text{bayt}$ | Her pakette sabit |
| İmza | — | $0\ \text{bayt}$ | Kullanmıyoruz (olsaydı 13 bayt) |
| Mesaj | — | `DEBUG_FLOAT_ARRAY`, kimlik $350$ | PX4'te hazır; yeni mesaj tanımlamıyoruz |
| Mesajın sabit alanları | $n_0$ | $8 + 2 + 10 = 20\ \text{bayt}$ | `time_usec`, `array_id`, `name` |
| Sayı dizisi `data[]` | — | $58 \times 4 = 232\ \text{bayt}$ | 58 adet float32 |
| Kullandığımız sayı adedi | $k$ | $20$ | `data[0]` … `data[19]` |
| Gönderenin kimliği | — | sysid $1$, compid $191$ | Raspberry Pi 5'teki algılama/gönderici programı |
| Pi içindeki dağıtıcı | — | mavlink-router | Seri hattı tek başına açar, programlara UDP ile dağıtır |
| Pi'deki programların uçları | — | UDP $14601$ – $14604$ | Hepsi `127.0.0.1` üzerinde (Pi'nin kendi içi) |
| Mesaj frekansı | $f$ | $10$ – $30\ \text{Hz}$ | İşlenen kare başına bir mesaj |

## Kim nerede çalışır?

Dokümanda geçen "program" kelimesi her zaman **Raspberry Pi 5'in içinde çalışan bir yazılımı** anlatır. İki ayrı kart var; aralarındaki tek fiziksel bağlantı UART kablosudur.

| Ad | Hangi kartta | Ne |
|---|---|---|
| Algılama/gönderici programı | Raspberry Pi 5 | Kameradan kişiyi bulur, `KISI_BRG` mesajını gönderir (bizim Python kodumuz, `Vision` reposu) |
| OSD programı, kayıt programı | Raspberry Pi 5 | PX4'ten gelen veriyi görüntüye yazar / dosyaya kaydeder (bizim Python kodumuz) |
| mavlink-router | Raspberry Pi 5 | Hazır bir araç; Pi'deki programlar ile seri hat arasında paket dağıtır |
| PX4 | Pixhawk 6C | Uçuş yazılımı; MAVLink alıcısı ve takip modülü bunun içindedir (`Autopilot` reposu) |

Yani "program ↔ router" konuşması Pi'nin **kendi içinde** kalır (UDP, kablo yok); kabloya çıkan tek şey router ile Pixhawk arasındaki UART'tır.

## Adım 1 · Büyük resim: frame nedir, neden var?

**Fikir:** Seri hat yalnızca arka arkaya bayt taşır; "mesaj nerede başlıyor, nerede bitiyor, yolda bozuldu mu" bilgisini taşımaz. Bu bilgiyi mesajın etrafına sarılan zarf verir. Zarfıyla birlikte mesaja **frame** (paket) denir.

![senaryo](img/mavlink-frame/senaryo.png)

- Raspberry Pi 5'teki algılama/gönderici programı 20 sayıyı hazırlar ve MAVLink kütüphanesine verir. Kütüphane bunları bir frame'e sarar.
- Frame, mavlink-router üzerinden UART'a, oradan Pixhawk'a gider.
- PX4 frame'i açar, sağlamsa içindeki sayıları takip modülüne iletir.

Zarfı biz yazmıyoruz; iki tarafta da hazır MAVLink kütüphanesi yapıyor. Bizim tasarladığımız kısım **zarfın içindeki sayıların sırası ve anlamı** (ICD'nin işi).

$$\boxed{\text{frame} = \text{başlık} + \text{içerik (payload)} + \text{CRC}}$$

## Adım 2 · Hat uçtan uca: mavlink-router ne yapar?

**Fikir:** Bir seri portu aynı anda yalnız **bir** program açabilir. Bizde ise Raspberry Pi 5'in içinde PX4 ile konuşmak isteyen en az üç program çalışıyor (algılama, OSD, kayıt). Çözüm: Pi'nin seri portunu yalnız mavlink-router açar (o da Pi'de çalışır); programlar router'a Pi'nin kendi içindeki UDP portlarından bağlanır.

![hat](img/mavlink-frame/hat.png)

- **Router paketlerin içine bakmaz, değiştirmez.** Bir uçtan gelen frame'i olduğu gibi diğer uçlara kopyalar. Baktığı tek yer başlıktaki kimliklerdir: hangi sysid/compid'in hangi uçta olduğunu öğrenir ve belli bir alıcıya yazılmış mesajı yalnız o uca gönderir. Alıcısı belli olmayan mesajlar (bizim `KISI_BRG`, telemetri akışları) bütün uçlara gider.
- **PX4 → Pi yönü:** PX4'ün gönderdiği her paket Pi'deki dört program ucuna birden dağıtılır. OSD de kayıt da aynı telemetriyi görür.
- **Pi → PX4 yönü:** Pi'deki bir programın gönderdiği paket seri hatta çıkar. Bu yönde düzenli konuşan tek program algılama/göndericidir.
- **Kablo:** yalnız üç tel. Pi'nin TX'i Pixhawk'ın RX'ine, RX'i TX'ine, toprak toprağa. 5 V teli bağlanmaz; Pi kendi beslemesinden çalışır.
- **Pi'deki bir program çökerse** diğerleri etkilenmez: her birinin kendi portu var ve router o porta göndermeye devam eder.
- **SITL'de** tek fark router'ın PX4 ucudur: seri hat yerine PX4 SITL'in UDP bağlantısı (router 14540'ta dinler). Bu durumda programlar ve router Pi yerine laptopta çalışır; portları ve kodu aynı kalır, laptopta sınadığımız düzen Pi'de de geçerlidir.
- **QGC bu hatta yoktur.** Yer istasyonu TELEM1'deki radyodan bağlanır.

Ayar dosyasının kabaca görünüşü (taslak; yazımı seçilen sürümde doğrulanacak, ICD'de D3):

```
[UartEndpoint px4]       Device = /dev/ttyAMA0     Baud = 921600
[UdpEndpoint gonderici]  Address = 127.0.0.1       Port = 14601
[UdpEndpoint osd]        Address = 127.0.0.1       Port = 14602
[UdpEndpoint kayit]      Address = 127.0.0.1       Port = 14603
[UdpEndpoint bench]      Address = 127.0.0.1       Port = 14604
```

$$\boxed{\underbrace{\text{program} \;\xleftrightarrow{\ \text{UDP}\ }\; \text{mavlink-router}}_{\text{Raspberry Pi 5'in içinde}} \;\xleftrightarrow{\ \text{UART kablosu}\ }\; \underbrace{\text{PX4}}_{\text{Pixhawk 6C}}}$$

## Adım 3 · Frame'in parçaları

**Fikir:** Frame üç bölümdür. Başlık "kimden, hangi mesaj, kaç bayt" sorularını cevaplar; içerik asıl veridir; CRC sondaki sağlama sayısıdır.

![frame](img/mavlink-frame/frame.png)

| Bayt no | Alan | Boyut | Ne işe yarar |
|---|---|---|---|
| 0 | STX | 1 | Başlangıç işareti. MAVLink 2'de her zaman `0xFD` |
| 1 | LEN | 1 | İçeriğin bayt sayısı (0 – 255) |
| 2 | INC FLAGS | 1 | "Anlamıyorsan paketi at" bayrakları. Tek tanımlı olan `0x01` = imzalı paket |
| 3 | CMP FLAGS | 1 | "Anlamıyorsan da oku" bayrakları. Kullanılmıyor |
| 4 | SEQ | 1 | Gönderenin paket sayacı (0 – 255, sonra başa döner). Kayıp paketi saymak için |
| 5 | SYS ID | 1 | Gönderen sistem (araç) |
| 6 | COMP ID | 1 | Gönderen bileşen (araçtaki bir cihaz ya da Pi'deki bir program) |
| 7 – 9 | MSG ID | 3 | Mesajın türü. İçeriğin nasıl çözüleceğini bu söyler |
| 10 … | PAYLOAD | $n$ | Mesajın alanları |
| son 2 | CRC | 2 | Sağlama sayısı |

İçerik $n$ bayt ise paketin toplam uzunluğu:

$$\boxed{L = H + n + C = 10 + n + 2 = n + 12\ \text{bayt}}$$

En kısa paket 12 bayt (içerik yok), en uzun paket 280 bayttır (255 bayt içerik + 13 bayt imza).

## Adım 4 · Başlık: bizim mesajda 10 bayt ne taşıyor?

**Fikir:** Başlıktaki her alanın bizim sistemde belli bir değeri var. Bu değerlerin çoğu ICD'de "kimlik tablosu" olarak karara bağlanıyor.

| Alan | Bizdeki değer | Hattaki bayt | Açıklama |
|---|---|---|---|
| STX | `0xFD` | `FD` | MAVLink 2 |
| LEN | $100$ | `64` | Adım 6'da hesaplanıyor |
| INC FLAGS | $0$ | `00` | İmza yok |
| CMP FLAGS | $0$ | `00` | — |
| SEQ | örnekte $7$ | `07` | Kütüphane her pakette kendisi artırır |
| SYS ID | $1$ | `01` | Araçla aynı sistem. PX4, Pi'nin heartbeat'ini ancak böyle sayıyor |
| COMP ID | $191$ | `BF` | `MAV_COMP_ID_ONBOARD_COMPUTER`: Pi'deki algılama/gönderici programı |
| MSG ID | $350$ | `5E 01 00` | `DEBUG_FLOAT_ARRAY` |

- Pi'deki her program aynı SYS ID'yi, farklı COMP ID'yi kullanır (OSD 157, kayıt 155). Böylece bir paketin hangi programdan çıktığı başlıktan anlaşılır.
- **SEQ ile bizim `sira_no` aynı şey değildir.** SEQ 255'te döner, bağlantıdaki bütün mesaj türleri için ortaktır ve PX4 içinde takip modülüne ulaşmaz. Bu yüzden ICD, içeriğin içine ayrı bir `sira_no` ve `oturum_no` koyuyor.

$$\boxed{\text{başlık} = \texttt{FD 64 00 00 07 01 BF 5E 01 00}}$$

## Adım 5 · İçerik (payload): 20 sayımız nereye oturuyor?

**Fikir:** `DEBUG_FLOAT_ARRAY` mesajı bir zaman, bir numara, bir ad ve 58 sayılık bir diziden oluşur. Biz dizinin ilk 20 yuvasına kendi alanlarımızı yerleştiriyoruz. Hangi yuvada ne olduğunu MAVLink bilmez; bunu ICD tanımlar.

![payload](img/mavlink-frame/payload.png)

- **Alan sırası.** MAVLink alanları hatta büyükten küçüğe dizer: önce 8 baytlık (`time_usec`), sonra 2 baytlık (`array_id`), sonra 1 baytlık (`name`) alanlar. `data[]` sonradan eklenmiş bir "uzantı" alanıdır; uzantılar her zaman en sonda durur.
- **`name` ve `array_id`.** Aynı mesaj türünü başkaları da kullanabilir. PX4'teki takip modülü yalnızca adı `KISI_BRG` ve numarası 1 olan mesajı kendisine ait sayar.
- **`data[0] = icd_surum`.** Alıcı diğer yuvaları yorumlamadan önce buna bakar; sürüm tutmuyorsa mesajı kullanmaz.

Hiçbir şey kırpılmasaydı içerik:

$$\boxed{n_{\text{tam}} = n_0 + 58 \times 4 = 20 + 232 = 252\ \text{bayt} \;\Rightarrow\; L_{\text{tam}} = 264\ \text{bayt}}$$

## Adım 6 · Kırpma: paket neden 264 değil 112 bayt?

**Fikir:** MAVLink 2, içeriğin **sonundaki** sıfır baytlarını göndermez; LEN alanına kısaltılmış boyu yazar. Alıcı eksik kalan kısmı sıfırla doldurur. Biz 58 yuvanın yalnız 20'sini kullandığımız için geri kalan 38 yuva (152 bayt) hatta hiç görünmez.

Kullanılan $k = 20$ sayı için:

$$n = n_0 + 4k = 20 + 4 \times 20 = 100\ \text{bayt}$$

$$\boxed{L = n + 12 = 112\ \text{bayt}}$$

İki ayrıntı:

- Kırpma yalnızca **sondaki** sıfırları siler; aradaki sıfırlara dokunmaz. Örneğin `brg_y = 0` olması bir şeyi değiştirmez.
- Son kullandığımız yuva `mesafe_m` bu sürümde hep NaN'dır ("değer yok"). NaN'ın baytları sıfır olmadığı için paket boyu sabit 112 bayt kalır. O yuvaya 0 yazsaydık paket 108 bayta düşerdi (pymavlink ile denendi).

## Adım 7 · Sayılar bayta nasıl çevrilir?

**Fikir:** Çok baytlı her sayı hatta **küçük baytı önce** (little-endian) gönderilir. `data[]` içindeki her yuva 4 baytlık float32'dir; tam sayı taşımak istediğimizde de float32 kullanmak zorundayız.

![little-endian](img/mavlink-frame/little-endian.png)

- "Değer yok" için NaN kullanılır; hattaki baytları `00 00 C0 7F`.
- float32'nin 24 bitlik basamak yeri vardır. Bu yüzden tam sayıları ancak şu sınıra kadar hatasız taşır:

$$\boxed{2^{24} = 16\,777\,216}$$

Bu sınırın ICD'deki iki sonucu:

- `sira_no` ve `oturum_no` en fazla $16\,777\,215$ olur, sonra başa döner.
- PX4 saati mikrosaniye sayar ve bu sınırı $16{,}7\ \text{s}$'de aşar. Bu yüzden çekim zamanı iki yuvaya bölünür: tam saniye (`cekim_s`) ve mikrosaniye kalanı (`cekim_us`). Örnek: $12\,345{,}678901\ \text{s} \rightarrow$ `cekim_s` $= 12\,345$, `cekim_us` $= 678\,901$.

## Adım 8 · CRC: bozuk paketi ve uyumsuz tanımı yakalamak

**Fikir:** Gönderen, paketin baytlarından 16 bitlik bir sağlama sayısı hesaplayıp sona ekler. Alıcı aynı hesabı yapar; sonuç tutmuyorsa paketi atar.

- Yöntem: CRC-16/MCRF4XX. STX dışındaki bütün başlık ve içerik baytları hesaba girer (bayt 1 … 109).
- Hesabın sonuna hatta gönderilmeyen gizli bir bayt daha katılır: **CRC_EXTRA**. Bu bayt mesajın tanımından (alan adları, türleri, sırası) türetilir; `DEBUG_FLOAT_ARRAY` için değeri $232$. İki tarafın mesaj tanımı farklıysa CRC tutmaz ve paket atılır.
- Örnek pakette sonuç `0x700A`; hatta küçük bayt önce: `0A 70`.

$$\boxed{\text{CRC} = \text{CRC-16/MCRF4XX}\big(\text{bayt } 1 \ldots 109,\ \text{CRC\_EXTRA} = 232\big) = \texttt{0x700A}}$$

**CRC'nin yakalamadığı şey:** CRC_EXTRA yalnız `DEBUG_FLOAT_ARRAY`'in kendi tanımını korur. "`data[10]` tilt açısıdır" gibi **bizim** anlaşmamızı bilmez. Pi ile PX4 farklı ICD sürümü kullanırsa CRC yine tutar. Bu açığı `data[0]`'daki `icd_surum` kapatır.

## Adım 9 · Gerçek bir paket, bayt bayt

**Fikir:** Yukarıdaki her şeyi tek bir örnekte görmek. Aşağıdaki 112 bayt, pymavlink ile üretilmiş gerçek bir `KISI_BRG` paketidir: kişi geçerli, doğrultu $(0{,}8;\ 0;\ 0{,}6)$, tilt $-35°$, saat eşlenmiş.

![gercek-paket](img/mavlink-frame/gercek-paket.png)

| Bayt no | Baytlar | Alan | Değer |
|---|---|---|---|
| 0 – 9 | `FD 64 00 00 07 01 BF 5E 01 00` | Başlık | LEN 100, SEQ 7, sysid 1, compid 191, msgid 350 |
| 10 – 17 | `35 1C DC DF 02 00 00 00` | `time_usec` | $12\,345\,678\,901\ \mu\text{s}$ |
| 18 – 19 | `01 00` | `array_id` | 1 |
| 20 – 29 | `4B 49 53 49 5F 42 52 47 00 00` | `name` | "KISI_BRG" (ASCII) + 2 boş bayt |
| 30 – 33 | `00 00 80 3F` | `data[0]` `icd_surum` | 1 |
| 42 – 45 | `00 00 80 3F` | `data[3]` `durum` | 1 (geçerli) |
| 70 – 73 | `00 00 0C C2` | `data[10]` `tilt_deg` | $-35{,}0$ |
| 74 – 85 | `CD CC 4C 3F` · `00 00 00 00` · `9A 99 19 3F` | `data[11…13]` `brg_x/y/z` | $0{,}8;\ 0;\ 0{,}6$ |
| 106 – 109 | `00 00 C0 7F` | `data[19]` `mesafe_m` | NaN (değer yok) |
| 110 – 111 | `0A 70` | CRC | `0x700A` |

Doğrultu vektörünün normu: $\sqrt{0{,}8^2 + 0^2 + 0{,}6^2} = 1$. PX4 bunu denetler (tolerans $0{,}1$).

## Adım 10 · Alıcı tarafı: PX4 paketi nasıl açar?

**Fikir:** Alıcı bayt akışında başlangıç işaretini arar, LEN kadar bayt okur, CRC'yi denetler. Buraya kadarı MAVLink'in hazır kodudur. Bizim kurallarımız bundan sonra başlar.

![alici](img/mavlink-frame/alici.png)

- CRC tutmazsa paket sessizce atılır; yeniden gönderme yoktur. Bir sonraki kare zaten yeni mesaj getirir.
- MSG ID 350 olan paketin içeriği PX4 içinde `debug_array` adlı uORB konusuna yazılır. **Başlıktaki bilgiler (SEQ, sysid, compid) bu aşamada kaybolur**; takip modülü yalnız `name`, `array_id` ve `data[]`'yı görür.
- Takip modülü sırayla bakar: ad ve numara bizim mi, `icd_surum` tutuyor mu, zorunlu sayılar geçerli mi, sıra numarası ileri gidiyor mu, veri eski mi. İlk başarısız kontrol mesajı reddettirir ve nedeni sayılır (ICD Bölüm 6.3).

$$\boxed{\text{MAVLink: "paket sağlam mı?"} \qquad \text{ICD: "içindeki bilgi kullanılabilir mi?"}}$$

## Adım 11 · Hatta ne kadar yer ve süre tutar?

**Fikir:** Paket boyu belli olunca hat üzerindeki süresi ve saniyedeki yükü basit çarpmadır.

Bir paketin hattan geçiş süresi:

$$t = \frac{L \cdot b}{R} = \frac{112 \times 10}{921\,600} \approx 1{,}22 \times 10^{-3}\ \text{s}$$

$$\boxed{t \approx 1{,}2\ \text{ms}}$$

Hattın taşıyabildiği en yüksek yük $R / b = 92\,160\ \text{bayt/s}$. En yüksek frekansta ($f = 30\ \text{Hz}$) bizim mesajın yükü:

$$L \cdot f = 112 \times 30 = 3\,360\ \text{bayt/s}$$

$$\boxed{\frac{3\,360}{92\,160} \approx \%3{,}6}$$

Kırpma olmasaydı aynı mesaj $264 \times 30 = 7\,920\ \text{bayt/s}$ tutardı. Pi → PX4 yönünde hat neredeyse boş; asıl yük PX4 → Pi yönündeki telemetri akışlarıdır (ICD Bölüm 4.1).

## Adım 12 · Açılıştan ilk mesaja: hat nasıl ayağa kalkar?

**Fikir:** Hat bir anda çalışmaya başlamaz; belli bir sırayla kurulur. Bu sıra ICD'de yazılıdır (Bölüm 6.4), aşağıdaki şekil onun kaba özetidir.

![acilis](img/mavlink-frame/acilis.png)

1. **Router başlar** (Raspberry Pi 5 açılınca kendiliğinden) ve Pi'nin seri ucunu açar.
2. **PX4 konuşmaya başlar:** heartbeat ve varsayılan telemetri akışları gelir; router bunları Pi'deki bütün programlara dağıtır.
3. **Pi'deki gönderici program kendini tanıtır:** saniyede bir heartbeat. PX4 bunu görünce "Pi bağlı" der; 2,5 s gelmezse bağlantıyı kopmuş sayar.
4. **Gönderici akışları düzenler:** PX4'e "şu mesajı kapat, şunu yavaşlat" isteklerini yollar ve her biri için onay bekler. Bu istekler kalıcı değildir; PX4 yeniden başlarsa tekrarlanır.
5. **Saatler eşlenir:** iki taraf TIMESYNC mesajlarıyla birbirinin saatini sorar; Pi aradaki farkı hesaplar. Böylece "kare ne zaman çekildi" bilgisi PX4'ün saatiyle söylenebilir.
6. **Asıl iş başlar:** işlenen her kare için bir `KISI_BRG` paketi (bu dokümandaki 112 bayt) gider.
7. **PX4 cevap verir:** saniyede 10 kez `TAKIP_DRM` (takip durumu, son mesajın kabul/ret sonucu, ölçülen gecikme) ve telemetri gelir; OSD ve kayıt programları da bunları alır.

Hattın kesilmesi durumunda kimse yeniden bağlanma el sıkışması yapmaz: mesajlar yeniden akmaya başlayınca iş kaldığı yerden sürer. PX4 0,5 s boyunca geçerli mesaj alamazsa "kişi kayıp" durumuna geçer, 1,0 s sonra hâlâ veri yoksa Hold ister (ICD Bölüm 6.1).

$$\boxed{\text{router} \rightarrow \text{heartbeat} \rightarrow \text{akış ayarı} \rightarrow \text{saat eşleme} \rightarrow \texttt{KISI\_BRG} \rightleftarrows \texttt{TAKIP\_DRM}}$$

## Özet

| Konu | Sonuç |
|---|---|
| Hat | Raspberry Pi 5 içinde: program ↔ UDP ↔ mavlink-router · kablo: UART (921600) · Pixhawk 6C: PX4 TELEM2 |
| "Program" | Raspberry Pi 5'te çalışan yazılım (algılama/gönderici, OSD, kayıt) |
| Router'ın işi | Paketi değiştirmeden dağıtmak; seri portu tek başına açmak |
| Frame | Başlık (10) + içerik ($n$) + CRC (2); $L = n + 12$ |
| Başlıkta bizim değerler | STX `0xFD`, sysid 1, compid 191, msgid 350 |
| Kullandığımız mesaj | `DEBUG_FLOAT_ARRAY`: `time_usec` + `array_id` + `name` + 58 float32 |
| Bizim mesajı ayıran | `name = "KISI_BRG"`, `array_id = 1`, `data[0] = icd_surum` |
| Kırpma | Sondaki sıfırlar gönderilmez: 252 bayt yerine 100 bayt içerik |
| Paket boyu | $\boxed{112\ \text{bayt}}$ |
| Bayt sırası | Küçük bayt önce (little-endian) |
| float32 tam sayı sınırı | $2^{24} = 16\,777\,216$ |
| CRC | CRC-16/MCRF4XX; tanım uyuşmazlığını CRC_EXTRA (232) yakalar, ICD sürümünü yakalamaz |
| Hat süresi | $\approx 1{,}2\ \text{ms}$ |
| Hat yükü (30 Hz) | $3\,360\ \text{bayt/s} \approx \%3{,}6$ |

**Bu bilgi ICD'deki hangi önerilere dayanak oluyor?**

| Öneri | Bu dokümandaki karşılığı |
|---|---|
| Ö1 · adlar `KISI_BRG` / `TAKIP_DRM` | `name` alanı 10 bayt; PX4 son baytı ayırdığı için en fazla 9 karakter (Adım 5) |
| Ö2 · 20 alan, 112 bayt | Kırpma ve paket boyu hesabı (Adım 6) |
| Ö3 · çekim zamanı iki alanda | float32'nin $2^{24}$ sınırı (Adım 7) |
| Ö4 · `sira_no` / `oturum_no` aralıkları | Aynı sınır; başlıktaki SEQ'in neden yetmediği (Adım 4, 7) |
| Ö7 · sysid 1, compid 191 / 157 / 155 / 25 | Başlıktaki kimlik alanları (Adım 4) |
| Ö7 · UDP uçları 14601 – 14604 | Pi'deki her programın router'daki kendi ucu (Adım 2) |
| Ö11 · yankı çözümü | Geri gelen mesaj da kimlik 350'dir; ayırt etmek için `name` + `array_id` + kaynak kimliğine bakılır (Adım 4, 5) |
| Ö12 · `TAKIP_DRM` 23 alan, 124 bayt | Aynı formül: $20 + 4 \times 23 + 12 = 124$ (Adım 6) |
| Ö17 · mavlink-router v4 | Hattın ortasındaki dağıtıcı (Adım 2); sürüm sabitlenmeden kullanılmaz |
| Ö18 · OSD ve kayıt heartbeat göndermez | "Pi bağlı" bilgisini yalnız gönderici verir (Adım 12, madde 3) |

## Kaynaklar

- MAVLink 2 paket yapısı, alan sıralama, kırpma, CRC_EXTRA: https://mavlink.io/en/guide/serialization.html (MAVLink 2; okunma 2026-12-12).
- `DEBUG_FLOAT_ARRAY` (kimlik 350) tanımı: MAVLink `common` mesaj kümesi; alan sırası ve CRC_EXTRA pymavlink 2.4.50'den okundu.
- mavlink-router: https://github.com/mavlink-router/mavlink-router (sürüm henüz sabitlenmedi; ICD'de öneri v4, doğrulama D3).
- PX4 v1.17.0'da mesajın `debug_array` konusuna yazılması: `Autopilot/src/modules/mavlink/mavlink_receiver.cpp:2815-2832`.
- Alan anlamları, kimlikler ve kurallar: `agent-os/specs/2026-12-08-m04-m05-pi-pixhawk-icd/spec.md` (ICD sürüm 1 taslağı).
