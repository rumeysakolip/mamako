# MAMAKO

Kedim için sıfırdan yaptığım akıllı mama makinesi. Hazır ürün almak yerine kendim tasarlıyorum: ucuz malzemelerle, 3D yazıcı kullanmadan, ESP32 ile.

> **Durum:** Planlama ve yazılım tasarımı aşaması. Web arayüzünün ilk sürümü hazır (demo cihazıyla çalışıyor), mekanik ve ESP32 yazılımı sırada.

Proje sürecini video serisi olarak paylaşıyorum:
- YouTube: [oynatma listesi linki]
- Instagram: [Instagram linki]

## Fikir

Makine, kedinin kasesine belirli saatlerde, belirli miktarda mama döküyor. Miktarı ve saatleri istediğim zaman bir programdan değiştirebiliyorum.

Mamayı ölçülü vermenin yolu olarak **döner diskli cep sistemi** seçtim. Neden bu sistem?
- Mama doğrudan boşalmıyor, bu yüzden etrafa saçılma ve sıkışma riski az.
- Her seferinde eşit miktar düşüyor, çünkü miktarı cebin hacmi belirliyor.
- Mekanik olarak basit, 3D yazıcı gerektirmiyor.

## Nasıl çalışacak?

1. Üstte yaklaşık 6 litrelik bir **hazne** var. Mama yerçekimiyle aşağı iniyor.
2. Haznenin altında, tek delikli bir **üst plaka** duruyor.
3. Onun altında iki cepli bir **döner disk** var. Cepler diskin iki zıt ucunda.
4. Diskin altında, deliği üstteki deliğin tam karşısında olan bir **alt plaka** bulunuyor.
5. Üstteki cep dolarken alttaki cep boşalıyor. Disk yarım tur dönünce roller değişiyor. Yani her yarım turda bir cep dolusu mama kaseye düşüyor.
6. Düşen mama eğimli bir **tüple** kaseye iniyor.
7. Haznenin ayakları, kedi başını altına sokup rahatça yiyebilsin diye yükseklik bırakıyor. Yükseklik kedinin boyuna göre ayarlanacak.

Diski bir **step motor** (28BYJ-48 + ULN2003 sürücü) döndürüyor, motoru bir **ESP32** kontrol ediyor. ESP32 mama saatlerini kendi hafızasında tutuyor ve saati internetten alıyor. Bilgisayar kapalıyken bile program çalışmaya devam ediyor.

```
Hazne -> Üst plaka -> Döner disk (2 cep) -> Alt plaka -> Tüp -> Kase
                          ^
                    Step motor <- ESP32 <- Program (saatler, miktar)
```

## Planlanan bileşenler

| Bileşen | Görevi |
|---|---|
| ESP32 | Beyin: saat takibi, program, motor kontrolü, Wi-Fi, web arayüzünü sunma |
| 28BYJ-48 step motor + ULN2003 | Diski çevirir |
| Hazne (yaklaşık 6 L) | Mamayı saklar |
| Üst ve alt plaka | Mamanın yalnızca doğru zamanda ve doğru yerden geçmesini sağlar |
| Döner disk (2 cep) | Ölçülü mama taşır |
| Ev anahtarı (mikro anahtar) | Diskin başlangıç konumunu bilmek için |
| Ayaklar, tüp, kase | Gövde ve mamanın yolu |

Malzemelerin kesin listesi ve fiyatları, prototip bittikçe bu depoya eklenecek.

## Yazılım

| Parça | Durum | Açıklama |
|---|---|---|
| [Web arayüzü](web/) | İlk sürüm hazır | Telefon ve bilgisayardan açılan arayüz: ana sayfa, program, kalibrasyon, geçmiş, ayarlar. ESP32'nin kendisi sunacak. Şimdilik sahte (demo) bir cihazla çalışıyor. |
| ESP32 yazılımı | Sırada | Motor, saat (NTP), program, geçmiş ve web arayüzünün konuştuğu API. |
| Masaüstü uygulaması | Opsiyonel | İleride C# ile, aynı API'yi kullanarak. |

Arayüz ile cihaz arasındaki konuşma bir **REST API** üzerinden yapılıyor. API'nin tanımı [web/README.md](web/README.md) dosyasında. Böylece web arayüzü, C# uygulaması ve ESP32 yazılımı birbirinden bağımsız geliştirilebiliyor.

Mama miktarı **cep** cinsinden verilir. Bir cebin kaç gram taşıdığı **kalibrasyon** ekranında deneyle (10 cebi tartarak) ölçülür. Günlük gram sınırı da yazılımla konur.

## Depo yapısı

```
mamako/
├── README.md        Genel proje anlatımı (bu dosya)
├── LICENSE          MIT
└── web/             Web arayüzü
    ├── README.md    Arayüz ve API belgesi
    ├── index.html   ESP32'ye yüklenecek sürüm
    ├── fonts/       Yazı tipi dosyaları
    ├── mamako-demo.html   Tek dosyalık demo (çift tıklayıp aç)
    └── mockup/      Tasarım görselleri (PNG)
```

## Hemen denemek istersen

`web/mamako-demo.html` dosyasını tarayıcıda aç. Gerçek bir cihaz olmadan, sahte bir MAMAKO ile tüm ekranlar çalışır (mama ver, saat ekle, kalibrasyon, geçmiş…).

## Yol haritası

- [x] Fikir ve sistem tasarımı
- [x] 3D görsel ve çalışma prensibi anlatımı
- [x] Web arayüzü tasarımı (mockup)
- [x] Web arayüzü ilk sürüm (demo cihazıyla)
- [ ] Malzemelerin toplanması
- [ ] Mekanik prototip (hazne, plakalar, disk)
- [ ] ESP32 ile motor kontrolü
- [ ] Saat ve program desteği
- [ ] Web arayüzünün ESP32'ye bağlanması
- [ ] Kalibrasyon ve gerçek kullanım testi
- [ ] Masaüstü uygulaması (opsiyonel)

## Notlar

- Bu proje bir hobi projesi ve öğrenme amaçlı. Tasarım denemelerle değişebilir.
- Geliştirme sürecinde yapay zekâdan yardım alıyorum. Karar veren ve yapan ben olduğum için sorumluluk bende.
- Arayüzdeki gram değerleri örnek veridir. Gerçek değerler kalibrasyondan gelecek.

## Lisans

[MIT](LICENSE)
