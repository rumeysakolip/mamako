# MAMAKO Web Arayüzü

MAMAKO'yu telefondan ve bilgisayardan yönetmek için yazdığım arayüz. Tek sayfalık, derleme gerektirmeyen, düz HTML/CSS/JS. Telefon öncelikli tasarlandı, geniş ekranda yan menülü masaüstü düzenine geçer.

> **Durum:** İlk sürüm. Arayüz tamam ve sahte (demo) bir cihazla çalışıyor. ESP32 tarafı henüz yazılmadı, aşağıdaki API onun için yazılmış bir sözleşme.

## Hemen dene

`mamako-demo.html` dosyasını tarayıcıda aç. İçinde yazı tipleri de gömülü olduğu için tek dosya yeter. Telefondan denemek için dosyayı telefona atıp açabilirsin.

Demo cihaz tarayıcının `localStorage` alanını kullanır, yaptığın değişiklikler sayfayı yenileyince kalır. Sıfırlamak için Ayarlar > Fabrika ayarlarına dön.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | ESP32'ye yüklenecek sürüm. Yazı tiplerini `fonts/` klasöründen okur. |
| `fonts/` | Bricolage Grotesque (600 ve 800 kalınlık, latin + latin-ext, Türkçe karakterler dahil). Toplam yaklaşık 65 KB. |
| `mamako-demo.html` | Aynı arayüz, yazı tipleri gömülü, tek dosya. Her yerde açılır. |
| `mockup/` | Tasarım görselleri. Arayüzün çıkış noktası. |

`index.html` ve `mamako-demo.html` aynı kodun iki paketlenişi. Kodu değiştirirken ikisini birlikte güncelle.

## Ekranlar

| Ekran | Ne yapılır |
|---|---|
| Ana sayfa | Sıradaki mama ve geri sayım, "Şimdi mama ver", bugünün listesi ve günlük toplam. |
| Şimdi mama ver | Cep sayısı seçilir (1-4). Günlük limit aşılacaksa buton kapanır. Mama verilirken ilerleme çemberi ve "Durdur" görünür. |
| Program | Mama saatleri: ekle, düzenle, sil, aç/kapat. Saat, cep sayısı ve günler seçilir. |
| Kalibrasyon | 10 cep dökülür, kaptaki mama tartılır, gram/cep hesaplanıp kaydedilir. Günlük limit buradan ayarlanır. |
| Geçmiş | Verilen mamaların kaydı, günlere göre gruplu. Hepsi / Manuel / Hatalar filtresi var. |
| Ayarlar | Cihaz adı, saat dilimi, motor testi, başlangıç konumunu bulma, fabrika ayarlarına dönme. |
| Bağlantı yok | Cihaza ulaşılamazsa kırmızı uyarı çıkar, mama verme butonu kapanır. Cihaz dönünce kendiliğinden toparlanır. |

## Arayüz cihazı nasıl bulur?

Sayfa açılınca önce `/api/durum` adresine istek atar.
- Geçerli bir cevap gelirse **gerçek cihaz** modunda çalışır.
- Cevap gelmezse ya da dosya olarak açılmışsa (`file://`) **demo** moduna geçer. Adrese `?demo` eklenerek demo zorlanabilir.

Demoda üstte "Bağlı · demo" yazar. Demo cihaz, aşağıdaki API'nin aynısını konuşur, yani gerçek cihaza geçince arayüz kodunda değişiklik gerekmez.

Durum her 2,5 saniyede bir yenilenir (mama verirken 0,7 saniye). İstek başarısız olursa "Çevrimdışı" gösterilir ve 4 saniyede bir yeniden denenir.

## API

Hepsi JSON konuşur. Hata durumunda 2xx dışı bir kod dönülür. Cihaz meşgulken (disk dönerken) yeni bir mama isteğine `409` dönülmelidir, arayüz bunu "Cihaz şu an meşgul" diye gösterir. Başka her hata arayüzde "bağlantı yok" sayılır.

| Metot | Yol | Gövde | Ne yapar |
|---|---|---|---|
| GET | `/api/durum` | | Cihazın tüm anlık durumu |
| GET | `/api/gecmis` | | Son kayıtlar (en yeni başta) |
| POST | `/api/program` | `{"program":[...]}` | Tüm programı değiştirir |
| POST | `/api/mama` | `{"cep":2}` | Manuel mama verir (1-4 cep) |
| POST | `/api/durdur` | | Dönen diski durdurur |
| POST | `/api/kal/test` | | 10 cep döker (kalibrasyon testi) |
| POST | `/api/kal` | `{"gram":152}` | 10 cebin tartılan gramını verir, cihaz g/cep'i hesaplar |
| POST | `/api/ayar` | `{"ad":"MAMAKO","tz":"Europe/Istanbul","limit":120}` | Verilen alanları günceller, hepsi isteğe bağlı |
| POST | `/api/motor` | | Motor testi, yarım tur |
| POST | `/api/home` | | Başlangıç konumunu bulur |
| POST | `/api/sifirla` | | Program, kalibrasyon ve geçmişi siler |

### `GET /api/durum`

```json
{
  "now": 1796160000,
  "busy": null,
  "gramCep": 15,
  "limit": 120,
  "ad": "MAMAKO",
  "tz": "Europe/Istanbul",
  "wifi": "EvAğı",
  "sync": true,
  "host": "mamako.local",
  "program": [
    { "id": 1, "t": "07:30", "cep": 2, "gun": [1,1,1,1,1,1,1], "aktif": 1 }
  ]
}
```

| Alan | Anlamı |
|---|---|
| `now` | Cihazın saati, Unix saniyesi. Arayüz gösterdiği saati buna göre ayarlar. |
| `busy` | Boştaysa `null`. Çalışıyorsa `{"tur":"manuel","cep":2,"ilerleme":40}`. `tur` değerleri: `manuel`, `oto`, `kalibrasyon`, `motor`, `home`. `ilerleme` 0-100. |
| `gramCep` | Bir cebin gramı (kalibrasyondan). |
| `limit` | Günlük en fazla gram. |
| `tz` | IANA saat dilimi adı. |
| `program[].t` | `"SS:DD"` biçiminde saat (cihazın saat diliminde). |
| `program[].gun` | 7 elemanlı dizi, **Pazartesi ilk**. `1` o gün çalışır. |
| `program[].aktif` | `1` açık, `0` kapalı. |

### `GET /api/gecmis`

```json
[
  { "ts": 1796159407, "tur": "oto", "cep": 2, "g": 30, "sid": 3, "hata": "" },
  { "ts": 1796072400, "tur": "hata", "cep": 1, "g": 0, "sid": 2, "hata": "Disk takıldı" }
]
```

`tur`: `oto`, `manuel` veya `hata`. `sid` otomatik kayıtta programdaki `id`, manuelde `0`. `g` verilen gram, hatada `0`.

### Mantık kimde?

- **Cihaz** (ESP32) yapar: saat takibi, programa göre mama verme, motor, kayıt tutma, limit kontrolü.
- **Arayüz** yapar: gösterim, geri sayım, "bugünün listesi" hesabı, günlük toplam. Hepsini `durum` ve `gecmis` verisinden türetir.
- Günlük limiti cihaz da zorlamalı. Arayüz sadece uyarır, asıl koruma cihazda olmalı.

## ESP32 tarafı için notlar

Bunlar yazılım yazılırken bakılacak notlar, henüz uygulanmadı.

- `index.html` ve `fonts/` **LittleFS**'e yüklenecek, `/` adresinden sunulacak. Toplam boyut yaklaşık 115 KB. Gerekirse `index.html` gzip'lenip `Content-Encoding: gzip` ile sunulabilir.
- Adres olarak `mamako.local` için mDNS açılacak.
- JSON için ArduinoJson iyi bir seçim.
- Saat NTP ile alınacak. `tz` alanındaki IANA adı (`Europe/Istanbul`) ESP32'nin anlayacağı POSIX biçimine (`<+03>-3`) çevrilmeli. Arayüzdeki 7 şehir için küçük bir tablo yeter.
- Program, kalibrasyon değeri ve geçmiş flash'ta (Preferences ya da LittleFS) tutulacak, elektrik kesilince kaybolmayacak.
- Mama verirken `/api/durum` istekleri yanıt vermeye devam etmeli. Motor kodu bloklamamalı.
- Kimlik doğrulama yok. Arayüz yalnızca ev ağı için tasarlandı, internete açılmamalı.

## Tasarım

Sıcak krem arka plan, lacivert yazı, turuncu vurgu. Yazı tipi Bricolage Grotesque.

| Renk | Değer |
|---|---|
| Arka plan | `#fff7ee` |
| Yazı (lacivert) | `#1d2b36` |
| Vurgu (turuncu) | `#f08a3c` / `#e5732a` |
| Yumuşak turuncu | `#ffe8d0` |
| Başarılı | `#2f9e6e` |
| Hata | `#d64545` |

Tasarım görselleri `mockup/` klasöründe. `00-ozet-pano.png` hepsini tek bakışta gösterir.

## Bilinen eksikler

- Masaüstü düzeni var ama masaüstü için ayrıca tasarlanmış tek tek mockup yalnızca Ana sayfa ve Program için çizildi.
- Wi-Fi bilgisi şimdilik sadece gösteriliyor, arayüzden değiştirilemiyor.
- Kullanıcı girişi yok.
- Gerçek cihazla henüz denenmedi.
