# Polymarket Autopilot Strategies Bot: BTC Up or Down turları için Telegram ile yönetilen çok kullanıcılı bot

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Interface](https://img.shields.io/badge/interface-Telegram-blue)
![Language](https://img.shields.io/badge/engine-Go-00ADD8)
![Default mode](https://img.shields.io/badge/default%20mode-paper-success)
![For sale](https://img.shields.io/badge/for%20sale-not%20yet-lightgrey)

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Türkçe** · [Español](README.es.md)

> **Bu bir tanıtım sayfasıdır.** Motor, strateji kodu ve tam açıklama özel bir depodadır. **Orijinallere erişim için [epiai.lab@gmail.com](mailto:epiai.lab@gmail.com) adresine yazın.** İş birliğine hazırız.

**Polymarket Autopilot Strategies Bot**, Polymarket Bitcoin “Up or Down” turları (5 dakika ve 15 dakika) için işlem motoru olan bir Telegram botudur. Tek bir sunucu birçok kullanıcıya hizmet verir. Yönetici, kimin erişim alacağına ve ne kadar süre alacağına karar verir. Her kullanıcı kendi anahtarlarını yükler, hazır stratejiler seçer ve kendi risk kurallarını belirler.

> **Sorumluluk reddi.** Bu proje geliştirme aşamasındadır ve finansal tavsiye değildir. Bu aşamada hiçbir şey satılmamaktadır. Geçmiş testlerin sonuçları gelecekteki sonuçların sözünü vermez. Tahmin piyasalarında ve kripto para ile işlem yapmak risklidir ve bazı ülkelerde kısıtlıdır: yerel yasaları ve Polymarket koşullarını kendiniz kontrol edin. **Varsayılan mod Paper modudur. Live modu kullanıcının kendi tercihi ve riskidir.** Bazı stratejiler doğrulanmamıştır ve yalnızca Paper modunda çalışır. Bu proje Polymarket ile bağlantılı değildir.

## Arayüz

Ekran görüntüleri, henüz işlem yapılmamış yeni bir hesapta alınmış arayüz örnekleridir. Sayılar bilerek sıfırdır.

| Ana menü | Bot ayarları | Kullanıcı profili | Cüzdan istatistikleri |
|---|---|---|---|
| ![Ana menü](assets/bot-main-menu.png) | ![Bot ayarları](assets/bot-settings.png) | ![Kullanıcı profili](assets/bot-profile.png) | ![Cüzdan istatistikleri](assets/bot-wallet-stats.png) |

Ana menünün altındaki mesaj, yeniden başlatma sonrası korumadır: botlar durdurulur ve işlem yalnızca kullanıcı Bot Settings içinde Start düğmesine bastığında devam eder.

**Watchdog.** Motorun her modülünün durumu; ekran görüntüsü alındığında hepsi sağlıklıdır.

![Watchdog modülleri](assets/bot-watchdog.png)

## Nasıl çalışır

| Bölüm | Ne yapar |
|---|---|
| Erişim | Yeni bir kullanıcı botu açabilir, ancak yönetici onaylayana kadar hiçbir şey göremez. Yönetici erişim süresini belirler. |
| Yönetici | Erişimi yönetir, hizmet durumunu (Watchdog) görür ve acil durum mesajları alır. Erişim koşulları ve ödeme yöneticinin Telegram hesabı üzerinden yürütülür. |
| Anahtarlar | Her kullanıcı kendi Polymarket anahtarlarını yükler. Pozisyonlar ve ayarlar kullanıcı başına saklanır. |
| Stratejiler | Bir kullanıcı aynı anda birden çok strateji çalıştırabilir. Yuva sayısı role bağlıdır. |
| Risk | Pozisyon büyüklüğü, stop loss, take profit, drawdown durdurma, işlem takvimi, uyarılar. |
| Emirler | Bot pozisyonları **limit emirlerle** ve **piyasa emirleriyle** açar. |
| Test | Kullanıcı, canlı işleme geçmeden önce bir stratejiyi ve botu Telegram içinde Paper modunda test edebilir. Testi başlatmak için proje sahibi motoru başlatır. |
| Modlar | **Paper**: gerçek zamanlı fiyatlarla sanal işlemler, varsayılan moddur. **Live**: kullanıcının gerçek hesabı. |
| Diller | Rusça ve İngilizce. Arayüz ve sistem uyarıları kullanıcının seçtiği dili izler. |
| Veri | Bot, Telegram sayısal kimliğini, rolü, erişim süresini, dili ve ayarları saklar. İsimler ve telefon numaraları toplanmaz. |

## Güvenilirlik

- **Otomatik yeniden başlatma.** Motor, arızalanan bir hizmeti kendisi yeniden başlatır. 10 başarısız denemeden sonra işlem duraklatılır.
- **Acil durum mesajları.** Bir veri akışı arızalandığında veya düzeldiğinde yönetici Telegram mesajı alır.
- **Watchdog.** Bir durum ekranı her hizmetin durumunu, sunucu yükünü ve Polymarket ile borsa arayüzlerinin yanıt süresini gösterir.
- **Çok kullanıcılı mod** proje sahibi tarafından test edilmiştir.

## Tam paket (özel depo)

Özel depo, bu tanıtım sayfasının gösterdiğinden daha fazlasını içerir:

- motor ve Telegram botu (Go);
- gösterge paneli: sunucuda toplanan verilerle fiyat ve sinyal grafiği;
- geriye dönük test aracı: Python betikleri, yapılandırmalar ve Go ile yazılmış bir yeniden oynatma aracı;
- strateji modülleri ve dağıtım betikleri.

API anahtarları dahil değildir. Erişim için epiai.lab@gmail.com adresine yazın.

## Teknoloji

| Bölüm | Ne kullanılır |
|---|---|
| Motor ve Telegram botu | Go |
| Kontrol arayüzü | Telegram botu (yönetici ve kullanıcılar her şeyi Telegram üzerinden yönetir) |
| Kullanıcılar, ayarlar ve işlemler | SQLite veritabanı |
| Motor ile bot arasındaki mesajlar | Redis |
| Geriye dönük testler ve araştırma araçları | Python (özel) |
| Dağıtım betikleri | Shell |

## Sunucu

| | |
|---|---|
| Asgari | 4 CPU çekirdeği ve 4 GB RAM. Bu, yaklaşık 4 müşteri için yeterlidir. |
| Daha fazla kullanıcı | Daha büyük bir sunucu gerekir. |
| Konum | EU1 ve EU2 bölgelerindeki sunucular önerilir: Polymarket CLOB, Gamma ve Data arayüzlerine en düşük gecikmeye sahip olmaları beklenir. |

## Strateji sonuçları (geriye dönük testler)

**Gerçek hesap.** Farklı stratejilerin gerçek parayla canlı test edildiği gerçek Polymarket hesabının ekran görüntüsü. Tüm zamanların kâr/zarar grafiği büyüme gösterir. Tutarlar gizlenmiştir. Aşağıda: geçmiş veriler üzerinde ayrı geriye dönük testlerin sonuçları.

![Gerçek Polymarket hesabı: kâr ve zarar grafiği, tutarlar gizli](assets/real-account.png)

Bu stratejiler geçmiş veriler üzerinde kontrol edilmiştir. Strateji kodu yayımlanmamıştır ve adlar kısa kodlardır.
**Win rate, doğru sinyallerin payıdır. Kâr değildir.** Geçmiş sonuçlar gelecekteki sonuçları garanti etmez.

| Strateji | Win rate | Sinyaller | Günlük | Nasıl test edildi |
|---|---|---|---|---|
| AF 5m | 81.3% (base 59.8%) | 75 | ~12 | out-of-sample, 7.4 gün |
| AF 15m | 50.0% (base 17.0%) | 26 | ~4 | out-of-sample, 7.4 gün |
| AF v5s 5m | 76.4% | 161 | ~27 | out-of-sample, 7.4 gün |
| AF v5s 15m | 43.6% | 55 | ~9 | out-of-sample, 7.4 gün |
| CONS3 T1 | 76% | 134 | 5.6 | ayarlama ile aynı dönem, 23.8 gün |
| CONS3 T2 | 69% | 272 | 11.4 | ayarlama ile aynı dönem, 23.8 gün |
| CONS3 T3 | 62% | 403 | 16.9 | ayarlama ile aynı dönem, 23.8 gün |
| CONS3 T4 | 66% | 529 | 22.2 | ayarlama ile aynı dönem, 23.8 gün |
| CONS3 T5 | 62% | 864 | 36.3 | ayarlama ile aynı dönem, 23.8 gün |
| CONS3+ (4 onaydan 3'ü) | 72% | 162 | 6.8 | ayarlama ile aynı dönem |
| F1 | 74% | 137 | 5.8 | ayarlama ile aynı dönem |
| F2 | 73% | 162 | 6.9 | ayarlama ile aynı dönem |
| F3 | 73% | 162 | 6.9 | ayarlama ile aynı dönem |
| D0 (base, Bybit/Binance) | 53.5% / 52.6% (hold-out 56.1% / 55.7%) | 3382 / 3526 | 198.9 / 207.4 | 17 gün + 7 gün hold-out; olumsuz sonuç |
| D0C | 63.1% | 225 | belirtilmedi | 15 gün; hücreler bir ızgaradan seçildi |
| D0_MACCI | 58.9% | 399 | belirtilmedi | 15 gün; hücreler bir ızgaradan seçildi |
| IS20 (Go replay) | 59.57% | 47 | belirtilmedi | tick yeniden oynatma, 8 gün |
| IS20 (Python screen) | 50.00% | 158 | belirtilmedi | anlık görüntüler, 22 gün; sonuç çalıştırmalar arasında işaret değiştirir |
| IS20 (TWAP screen) | 61.6% | 242 | belirtilmedi | boşluklu 38 gün |
| Atlas C1 / C2 / C3 / C5 (hold-out) | 54.9% / 48.3% / 67.4% / 82.9% | 51 / 60 / 46 / 146 | belirtilmedi | hold-out; raporlar bunlara ölü diyor |
| Market making, static grid, trend grid, two-stage entry | uygulanamaz | uygulanamaz | uygulanamaz | test edildi; parasal sonuç olumsuz |
| SuperTrend | dahil değil | | | test edildi, kötü sonuç, yayından çıkarıldı |

Testlerin bir kısmı, üçüncü taraf bir depodan alınan herkese açık 7 günlük fiyat verisi setini kullandı. Bazı stratejiler, hafta içi fiyat hareketlerinin hızlı olduğu ABD piyasası açılış saatlerini atlar.

## Planlar

- Tarife planına bağlı roller.
- Uzmanlarla davetiyeyle açık iş birliği.

Güvenlik ve sınırlamalarla ilgili ayrıntılar, davetiyeyle erişilebilen özel açıklamadadır.

> **Çeviri hakkında.** Bu sayfa bir yapay zekâ modeli tarafından çevrilmiştir ve hata içerebilir. Bir hata fark ederseniz epiai.lab@gmail.com adresine yazın veya [GitHub'da bir kayıt açın](https://github.com/Episode-lab/Polymarket-Autopilot-Strategies-Bot/issues) ve hatanın yerini belirtin.
