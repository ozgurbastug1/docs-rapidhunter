# Grafik Metrikleri

Grafik metriği, bir tüccarın fiyat grafiğine çizeceği bir okumadır: hareketli ortalama, osilatör, bant, hacim göstergesi, mum formasyonu ya da grafik formasyonu. Düğüm bunu platformun mumlarından kendisi hesaplar. Bu yüzden hazır bir sayı okursunuz ve kendi script'inizi ya da paketinizi çalıştırmazsınız.

Bunlardan 439 tane vardır ve her birine **grafik göstergesi** (`indicator`) denir. [Grafik Göstergeleri Referansı](028-chart-indicators-reference.md) her göstergeyi, ayarlarını, her ayarın varsayılanını ve aralığını, bir de ihtiyaç duyduğu mum sayısını listeler.

Grafik metrikleri bir başlangıçtan sonraki ilk [turlarda](../140-glossary.md#tur) değer verir, çünkü düğüm platformun zaten tuttuğu geçmişi okur. Bu onları, yalnızca strateji çalışırken gördüklerinden dolan [zamansal metrikten](050-temporal-metrics.md) ayırır.

## Tanım

Grafik metrikleri, platform metrikleri gibi **açık bir katalogdur**: adı siz seçersiniz ve gösterge tanımın içinde bir kez yazılır.

```jsonc
"metricsChart": {
  "universalOsc": {                             // Grafik metriğini istediğiniz gibi adlandırın
    "indicator": "ehlersUniversalOscillator",   // Zorunlu: referanstan bir gösterge anahtarı
    "interval": "4h",                           // Zorunlu: mum uzunluğu, 1m, 5m, 15m, 1h, 4h, 1d ya da 1w
    "params": { "band": 20 },                   // İsteğe bağlı: göstergenin ayarları, her biri kendi aralığında
    "output": "value",                          // İsteğe bağlı: boş bırakılırsa value, yalnızca mesaAdaptiveMovingAverage başka bir çıktı verir, fama
    "market": "BTC/USDT",                       // İsteğe bağlı: tek bir marketi sabitler. Boş bırakırsanız taranan her varlığın kendi marketi okunur
    "venue": "current",                         // İsteğe bağlı: tek bir borsanın kendi mumları, "current" vault'unuzun borsası demektir. Boş bırakırsanız tüm borsalar birleşik okunur
    "exactOnly": false                          // İsteğe bağlı: true, yaklaşık eski mumları hiç kullanmaz
  }
}
```

| Alan | Zorunlu | Ne yapar |
| --- | --- | --- |
| `indicator` | evet | [Referanstan](028-chart-indicators-reference.md) kopyalanan gösterge anahtarı. |
| `interval` | evet | Mum uzunluğu: `1m`, `5m`, `15m`, `1h`, `4h`, `1d` ya da `1w`. |
| `params` | hayır | Göstergenin ayarları. Boş bıraktığınız bir ayar varsayılanını alır. |
| `output` | hayır | Hangi çıktının okunacağı, boş bırakılırsa `value`. İkinci bir çıktısı yalnızca `mesaAdaptiveMovingAverage` göstergesinde vardır: onu izleyen daha yavaş çizgi olan `fama`. |
| `market` | hayır | Tek bir marketi sabitler, `BTC/USDT` gibi yazılır. |
| `exactOnly` | hayır | `true`, yaklaşık eski mumları reddeder. Bkz. [Geçmiş](#geçmiş-ve-yaklaşık-eski-mumlar). |
| `source` | hayır | Yalnızca kapanışı okuyan bir göstergenin bunun yerine okuduğu mum serisi: `open`, `high`, `low`, `hl2`, `hlc3`, `ohlc4`, `trueRange` ya da `volume`. Yazılmazsa kapanış. Bkz. [Gaussian Channel tarifi](../015-recipes/100-gaussian-channel.md#tam-sürüm). |

Bir tanımda aşağıdakilerden biri varsa profil yüklenirken reddedilir:

- bilinmeyen bir gösterge, mum uzunluğu, çıktı ya da `source`
- göstergenin sahip olmadığı bir ayar
- aralığının dışında kalan bir ayar ya da göstergenin tam sayı istediği yerde kesirli bir sayı
- `BTC/USDT` gibi yazılmamış bir market
- her mumun diğer parçalarını kendisi okuyan bir göstergede, örneğin `supertrend`'de, `source`
- başka herhangi bir alan

Mesaj metriğin adını söyler, bu yüzden bir yazım hatasını bulmak kolaydır.

## Grafik metriklerinin yeri

Bu aile `metricsPlatform`'dan hemen sonra, `metricsDerived`'dan önce gelir:

```
sabit → basit → platform → grafik → türetilmiş → fonksiyonel → zamansal → alternatif → final
```

Fonksiyonel, zamansal, alternatif ve final metrikler, [durumlar](../080-states-and-start.md), [limitler](../050-limits.md) ve [aksiyonlar](../070-actions.md) bir grafik metriğini adıyla kullanabilir. Grafik metriğinin kendisi yalnızca mumları okur, başka bir metriği asla okumaz.

## Varlık başına bir değer ya da tur için bir değer

- **`market` olmadan**, taranan her varlığın kendi değeri olur ve değer, kendi marketinden, stratejinin kote varlığına karşı hesaplanır. USDT'li bir stratejide BTC için bu `BTC/USDT`'dir.
- **`market` ile**, metrik o tek marketi okur ve turdaki her varlık aynı değeri görür. Bu, "yalnızca Bitcoin yükseliş trendindeyken işlem yap" gibi bir filtreye uyar.

Çift, varlıkla birlikte vault'unuzun borsasının yazdığı biçimde adlandırılır.

## Tüm borsalar ya da tek bir borsa

`venue`, göstergenin kimin mumlarını okuyacağına karar verir ve bir [platform okumasındaki](025-platform-metrics.md#borsayı-sabitlemek) gibi üç biçimi vardır.

| Yazdığınız | Mumlar |
| --- | --- |
| hiçbir şey | Platformun takip ettiği tüm borsalar üzerindeki **birleşik market**. Platformun birleşik bir marketi olmayan bir varlığın değeri olmaz. |
| `"venue": "current"` | **Vault'unuzun kendi borsasının** mumları. Strateji nerede çalışırsa oraya uyar. |
| `"venue": "kucoin"` | Strateji hangi borsada çalışırsa çalışsın, **adı verilen o tek borsanın** mumları. |

Bir borsanın mumları, aynı pay içinde, market başına bir çağrıyla okunur. Birleşik mumlar ise en fazla 100 market için tek çağrıda gelir. Platform bir borsanın marketini, borsanın yazdığı çift üzerinden bulur. Bu yüzden yalnızca o borsanın listelediği bir varlığın da mumları vardır.

## Değerler ne zaman hesaplanır

Düğüm mumları turların arasında, her mum kapandıktan yaklaşık 5 saniye sonra platformdan okur. Düğümdeki her strateji bu okumaları paylaşır, bu yüzden bir market, kaç strateji kullanırsa kullansın bir kez okunur. Düğüm bir göstergeyi yalnızca yeni bir mum kapandığında yeniden hesaplar. Dolayısıyla 4h bir gösterge dört saatte bir değişir ve arada hiçbir maliyeti yoktur.

Bir tur bunların hiçbirini beklemez. Hazır olan değeri kullanır. Düğüm mumları yalnızca bellekte tutar ve diske hiçbir şey yazmaz.

## Geçmiş ve yaklaşık eski mumlar

Bir gösterge, değer vermeden önce belli sayıda muma ihtiyaç duyar. Platform her uzunluk için kesin mumları şöyle tutar:

| Mum | Kesin geçmiş | Tutulan mum |
| --- | --- | ---: |
| `1m` | 8 saat | 480 |
| `5m` | 60 saat | 720 |
| `15m` | 60 saat | 240 |
| `1h` | 60 saat | 60 |
| `4h` | 12 hafta | 504 |
| `1d` | 240 gün | 240 |
| `1w` | 240 gün | 34 |

Bundan fazlasına ihtiyaç duyan bir gösterge yine de hemen başlar. Düğüm, kesin mumların arkasına yaklaşık eski mumlar koyar. Bunlar platformun sakladığı başka bir mum uzunluğundan kurulur ve göstergenin ihtiyaç duyduğu mum sayısının iki katına kadar mum kullanılır:

| Mum | Eski mumların kurulduğu uzunluk |
| --- | --- |
| `1m` | `5m` |
| `5m`, `15m`, `1h` | `4h` |
| `4h` | `12h` |
| `1d`, `1w` | 73 saatlik mumlar |

En yeni mumlar her zaman kesindir. Eski olanlar yalnızca göstergeyi ısıtır. Platformun eski geçmişinde bir boşluk olduğunda düğüm, boşluktan önceki mumdan sonrakine düz bir çizgiyle köprü kurar ve köprülenen bu mumlar hacim taşımaz. Onları reddetmek için `"exactOnly": true` yazın. O zaman kesin geçmiş göstergenin ihtiyacından kısa olduğu sürece değer bilinmeyen kalır. Platform sabit bir pencere tuttuğu için, kısa bir mumdaki uzun bir göstergede bu her zaman demektir.

## Bir gösterge ne kadar geçmiş alır

Bir gösterge, platformun o mum uzunluğu için tuttuğu her kesin mumu alır, yukarıdaki tablodaki sayılara kadar: `1d` için bu 240 muma kadardır. Referansta gerekli diye listelenen mum sayısına kesilmez ve daha uzun bir pencere düğümün daha fazlasını istemesine yol açmaz.

Önceki değerini ileri taşıyan bir gösterge, yani `ehlersGaussianFilter` gibi özyinelemeli bir filtre, kendisine verilen en eski mumdan başlar ve en yeniye doğru ilerler. Değeri, arkasındaki geçmiş kadar oturmuştur. `1d` mumlarda 144 periyot ve 4 geçişle verilebilecek 240 mum yeterlidir: bunlardan önceki bütün mumlar filtrenin en yeni değerinde on milyonda birden az ağırlık taşır, bu yüzden yıllarca geçmişi olan bir grafik aynı çizgiyi çizer.

Yakın zamanda listelenmiş bir varlığın bundan az mumu vardır; bu yüzden filtresi daha az oturmuştur. İlk değerlerinin, varlığın tam bir geçmişi olduğunda aynı filtrenin çizdiği çizgiden farklı olmasını bekleyin ve üzerindeki erken bir sinyale dikkatle yaklaşın. `"exactOnly": true` ayarı bunu değiştirmez; yalnızca yukarıda anlatılan yaklaşık eski mumları reddeder.

## Bir değer bilinmediğinde

Bir grafik metriğinin değeri yoktur ve onu kullanan bir durum kontrolü `onUnknown` dalını izler, eğer:

- ilk mumlar henüz gelmediyse, ki bu bir başlangıçtan sonraki ilk saniyelerde olur
- platform o market için hiç mum tutmuyorsa
- geçmiş çok kısaysa ve `exactOnly` açıksa
- gösterge o geçmişte bir değer vermiyorsa, örneğin düz bir markette
- en yeni mum üç mum uzunluğundan daha önce kapanmışsa, yani okuma gelmeyi bırakmışsa

Bilinmeyen bir değer asla uydurma bir değerle değiştirilmez. Bir yedek istiyorsanız metriği bir [alternatif metrikle](060-alternative-metrics.md) eşleştirin.

## Hacim

Bir mumun hacmi, çiftin o mumdaki haliyle son 24 saatlik işlem hacmidir. Mumun içinde işlem gören hacim değildir. Bu yüzden hacmi okuyan bir gösterge bir yaklaşımdır ve referans bu göstergeleri hacim sütununda işaretler. Platformun hacim tutmadığı bir mum hacim taşımaz, asla sıfır olarak okunmaz; hacmi okuyan her gösterge böyle bir mumu ya atlar ya da değer vermez.

## Platform payı

Grafik okumaları, havuz anahtarınızın [Platform API](../140-glossary.md#platform-api) payı içinde kalır. Düğüm, tüm geçmişi gereken marketler için tek çağrıda en fazla 20 market, yalnızca en yeni mumlar gerektiğinde ise en fazla 100 market okur. Her strateji turda en fazla 6 mum okuması yapar; dakikada en fazla 24 okuma ise bu düğümdeki havuzun tüm stratejileri için ortaktır.

## Değerler neye benzer

Her değer düz bir sayıdır. Bir formasyon göründüğü yerde `1`, görünmediği yerde `0` verir. Birkaçı düşüş biçimi için `-1` verir. Diğer göstergeler, olağan tanımlarının verdiği sayıyı verir: bir ortalama için fiyat seviyesi ya da bir osilatör için bir ölçek üzerindeki konum gibi. Bir eşik seçmeden önce konsoldaki ilk değerlere bakın.

## Örnekler

### Taranan her varlıkta bir kontrol

Taranan her varlık kendi marketinde okunur. Kontrol, 0 ile 100 arasında çalışan osilatör düşük olduğunda alır.

```jsonc
"metricsConstant": { "oversold": 20 },
"metricsChart": {
  "stochHour": {
    "indicator": "stochasticRsi",
    "interval": "1h",
    "params": { "period": 14 }
  }
},
"states": {
  "checkBuy": {
    "check":     "stochHour < oversold",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

`market` yoktur, bu yüzden USDT'li bir stratejide BTC `BTC/USDT`'yi, ETH `ETH/USDT`'yi okur. Stochastic RSI 100 muma ihtiyaç duyar ve `1h` 60 kesin mum tutar, bu yüzden düğüm göstergeyi yaklaşık eski mumlarla ısıtır. İlk turdan itibaren değer verir.

### Bir fonksiyonel metriğin kullandığı sabitlenmiş trend filtresi

Bitcoin'in 4h mumlardaki iki ortalaması `market` ile sabitlenir ve bir fonksiyonel metrik bunları her varlığın kullanabileceği tek bir sayıya çevirir.

```jsonc
"metricsConstant": { "minTrend": 0 },
"metricsChart": {
  "btcFast": {
    "indicator": "doubleExponentialMovingAverage",
    "interval": "4h",
    "params": { "period": 21 },
    "market": "BTC/USDT"
  },
  "btcSlow": {
    "indicator": "doubleExponentialMovingAverage",
    "interval": "4h",
    "params": { "period": 55 },
    "market": "BTC/USDT"
  }
},
"metricsFunctional": {
  "btcTrend": "100 * (btcFast / btcSlow - 1)"      // Hızlı ortalamanın yavaş ortalamanın % kaç üstünde durduğu
},
"states": {
  "checkTrend": {
    "check":     "btcTrend > minTrend",
    "onTrue":    "checkBuy",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

Her iki metrik de bir market taşır, bu yüzden hangi varlık taranırsa taransın tüm tur tek bir `btcTrend` görür. İki ortalamanın oranı fiyat seviyesine bağlı değildir.

### `exactOnly` ile bir mum formasyonu

Bir formasyon yalnızca birkaç muma ihtiyaç duyar ve kesin `1h` geçmişi bunu karşılar. `exactOnly`, çağrıya hiçbir yaklaşık mumun katılmamasını sağlar.

```jsonc
"metricsChart": {
  "hammerHour": {
    "indicator": "hammer",
    "interval": "1h",
    "exactOnly": true
  }
},
"states": {
  "checkBuy": {
    "check":     "hammerHour == 1",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

Metrik, bir hammer kapandıktan sonraki turdan bir sonraki mum kapanana kadar `1`, diğer zamanlarda `0` okur. Bir başlangıçtan sonraki ilk anlarda, kesin mumlar gelene kadar bilinmeyen kalır.

## Grafik metrikleri ve platform göstergeleri

[Platform metrikleri](025-platform-metrics.md#teknik-göstergeler) RSI 14 ve EMA 21 gibi hazır teknik gösterge okumalarından oluşan bir kümeyi hâlâ yayımlar. Bunlar Platform API'ye ve dış ajanlara da uyar. Grafik metriği ise 439 grafik göstergesinin herhangi birini, ayarlarının herhangi biriyle, düğümde hesaplanmış olarak okumanın yoludur.

## Sırada ne var

- Her gösterge ve ayarları için [Grafik Göstergeleri Referansı](028-chart-indicators-reference.md).
- Tek bir gösterge üzerine kurulu eksiksiz bir strateji olan [Grafik Göstergesi Sinyali](../015-recipes/090-chart-indicator-signal.md).
- Bir grafik metriğini girdi olarak kullanabilen [Fonksiyonel Metrikler](040-functional-metrics.md) ve [Zamansal Metrikler](050-temporal-metrics.md).
