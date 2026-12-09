# Grafik Göstergesi Sinyali

Bir grafik göstergesi sinyal verdiğinde taranan her varlığı alın, ters yönde sinyal verdiğinde satın. Gösterge düğüm tarafından platformun mumlarından hesaplanır, bu yüzden stratejinin script'e ya da dış pakete ihtiyacı yoktur. Bu tarif 1h mumlarda Stochastic RSI kullanır.

Bu tarif düzeni için [Düşüşte Al](010-buy-the-dip.md) üzerine kurulur ve sinyalini [Grafik Metrikleri](../040-metrics/027-chart-metrics.md)'nden okur.

## Motivasyon

Stochastic RSI, RSI'nin kendi yakın aralığı içinde nerede durduğunu ölçer. RSI'nin kendisinden daha sık düşükle yüksek arasında gidip gelir. Düşük bir okuma, varlığın bir süredir sert satıldığını söyler. Yüksek bir okuma tersini söyler. Birçok tüccar düşük ucu alım, yüksek ucu satım yeri olarak okur.

Bir grafik metriği bunu tek bir tanım yapar:

- **Her varlık kendi marketini okur.** Tanımda `market` yoksa BTC `BTC/USDT`'yi, ETH `ETH/USDT`'yi okur ve böyle devam eder. Bu yüzden tek bir tanım taranan her varlığa yeter.
- **İlk turdan hazırdır.** Düğüm göstergeyi platformun mumlarından başlatır, bu yüzden strateji, zamansal bir metrikte olduğu gibi bir pencerenin dolmasını beklemez.
- **Buraya her gösterge konabilir.** `stochasticRsi` yerine `supertrend` ya da [referanstaki](../040-metrics/028-chart-indicators-reference.md) başka bir göstergeyi yazın ve iki eşiği o göstergenin çizdiğine uyacak şekilde değiştirin.

## Profil

Eksiksiz profil: [`docs/examples/recipe-chart-indicator-signal.jsonc`](../examples/recipe-chart-indicator-signal.jsonc). Öne çıkanlar aşağıda.

```jsonc
"metricsConstant": {
  "oversold":     20,      // Bu okumanın altında al (gösterge 0 ile 100 arasında çalışır)
  "overbought":   80,      // Bu okumanın üstünde sat, kârdayken
  "minProfitPct": 0.5      // Satışın ortalama alış fiyatının % kaç üstünde olması gerektiği
},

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
  },
  "checkHigh": {
    "check":     "stochHour > overbought",
    "onTrue":    "checkProfit",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkProfit": {
    "check":     "100 * (marketSummary.bestBid / balance.avgBuyPrice) - 100 >= minProfitPct",
    "onTrue":    "scoopAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkBuy",
"stateBeginSell": "checkHigh"
```

## Ayrıntılı inceleme

**Tek tanım, üç varlık.** Profil BTC, ETH ve SOL'u listeler. `stochHour` içinde `market` yoktur, bu yüzden her varlık her turda kendi değerini alır.

**Gösterge, 1h'nin tuttuğundan fazla muma ihtiyaç duyar.** Stochastic RSI 100 muma ihtiyaç duyar ve platform 60 kesin `1h` mumu tutar. Düğüm kesin mumların arkasına yaklaşık eski mumlar koyar, bu yüzden gösterge ilk turdan itibaren değer verir. En yeni mumlar her zaman kesindir. Bkz. [Geçmiş ve yaklaşık eski mumlar](../040-metrics/027-chart-metrics.md#geçmiş-ve-yaklaşık-eski-mumlar).

**Değer saatte bir değişir.** Düğüm göstergeyi yalnızca yeni bir `1h` mum kapandığında, kapanışından yaklaşık 5 saniye sonra yeniden hesaplar. Arada her tur aynı sayıyı okur. Bu yüzden bir turda tetiklenen bir alım, saat dönene kadar sonraki turlarda da tetiklenme eğilimindedir. Bütçe ve emir dağılımı bunu sindirmek için vardır.

**Alım ve satım aynı göstergeyi kullanır.** `checkBuy`, `oversold` altında alır. Satış yönü `checkHigh` ile başlar ve yalnızca `overbought` üstünde, pozisyon kârdayken satar. Böylece osilatör yüksek diye bir strateji asla zararına satmaz.

**Bilinmeyen, hiçbir şey olmaması demektir.** Bir başlangıçtan hemen sonra ya da platform bir varlık için hiç mum tutmuyorsa metriğin değeri yoktur. Her kontrol `onUnknown` dalını `misc.skip`'e yönlendirir.

## Ayar düğmeleri

- **`oversold` ve `overbought`** - strateji harekete geçmeden önce göstergenin ne kadar uç olması gerektiği. Stochastic RSI 0 ile 100 arasında çalışır, bu yüzden 20 ve 80 olağan işaretlerdir. Başka bir gösterge kendi ölçeğinde çizer: konsoldaki ilk değerlerine bakın ve iki sayıyı ona uydurun.
- **`interval`** - `15m` daha erken tepki verir ve daha çok işlem yapar, `4h` daha dengelidir ve daha az işlem yapar.
- **`period`** - göstergenin kendi uzunluğu. Daha kısa bir periyot daha hızlı salınır. Her göstergenin aralığı [referanstadır](../040-metrics/028-chart-indicators-reference.md).
- **`exactOnly`** - yaklaşık eski mumları reddetmek için `"exactOnly": true` ekleyin. O zaman değer, yeterli kesin mum oluşana kadar bilinmeyen kalır. Bu gösterge için `1h` mumlarda bu asla olmaz, bu yüzden yalnızca kesin geçmişin karşıladığı bir göstergeyle kullanın.
- **`minProfitPct`** - satış yönünün istediği kâr.

## Hata modları

- **Profil yüklenirken reddediliyor** - mesaj grafik metriğinin adını söyler. Olağan nedenler yanlış yazılmış bir gösterge anahtarı, göstergenin sahip olmadığı bir ayar ya da aralığının dışında kalan bir ayardır. Anahtarı ve ayarları [referanstan](../040-metrics/028-chart-indicators-reference.md) kopyalayın.
- **Hiçbir şey alınmıyor** - eşik göstergenin ölçeğine uymuyor. Değeri konsoldan okuyun, sonra `oversold` değerini göstergenin gerçekten çizdiği aralığa taşıyın.
- **Bir başlangıçtan sonra birkaç saniye hiçbir şey alınmıyor** - beklenen durum: ilk mumlar henüz gelmedi, bu yüzden metriğin değeri yok ve her kontrol `onUnknown` dalını izliyor.
- **Metrik kalıcı olarak bilinmeyen kalıyor** - platform o market için hiç mum tutmuyor ya da `exactOnly` açık ve kesin geçmiş çok kısa.

## Sırada ne var

- [Grafik Metrikleri](../040-metrics/027-chart-metrics.md)'ndeki [sabitlenmiş örnekte](../040-metrics/027-chart-metrics.md#bir-fonksiyonel-metriğin-kullandığı-sabitlenmiş-trend-filtresi) olduğu gibi, alım yönünü Bitcoin'in trendiyle süzün.
- [Trailing Çıkışlı Trend Tutma](060-trend-hold-trailing-exit.md)'daki gibi bir zarar durdurma ve trailing çıkış ekleyin.
