# Gaussian Kanalı

Bir varlığın fiyatı, bir Gaussian filtresinin çevresine çizilen kanalın üstünde kapanırsa varlığı alın, fiyat filtrenin altına geri düştüğünde çıkın. Filtre, düğümün kendisinin hesapladığı bir [grafik göstergesidir](../040-metrics/027-chart-metrics.md); kanalın genişliği ise platformun ortalama gerçek aralığından gelir.

Bu tarif düzeni için [Düşüşte Al](010-buy-the-dip.md) üzerine, aksiyonları için [Momentum Rotasyonu](080-momentum-rotation.md) üzerine kurulur. Farklı olan metrikleri ve durumları gösterir; limitlerin, emir dağılımlarının ve aksiyonların tanımlarını bu iki tarife bırakır.

## Motivasyon

Gaussian filtresi, kapanışı birkaç kez üst üste yumuşatan bir hareketli ortalamadır; bu yüzden fiyatı az gecikmeyle ve az sahte dönüşle izler. Kanal, filtrenin üstüne ve altına birer bant eklenmiş halidir. Üst bandın üzerindeki bir fiyat hareketin güçlü olduğunu, filtrenin altına dönen bir fiyat ise hareketin bittiğini söyler.

Birçok tüccarın çizdiği klasik kanalın üç parçası vardır:

- **Orta çizgi**, burada 144 periyotlu ve 4 geçişli, günlük mumlarda bir Gaussian filtresidir.
- **Bantlar**, orta çizginin bir aralık değerinin 1,414 katı kadar üstünde ve altındadır.
- **Sinyal**, fiyatın bantlara ve orta çizgiye göre durumudur.

Kılavuz iki sürüm sunar. Birincisi bugün yazılabilir; klasik kanaldan iki noktada ayrılır ve bunlar aşağıda belirtilmiştir. İkincisi tam olarak aynı kanaldır ve bir sonraki düğüm sürümüyle gelen bir ayara ihtiyaç duyar.

## Bugünkü sürüm

Orta çizgi bir grafik metriğidir. Bantlar, platformun günlük mumlardaki 21 mumluk ortalama gerçek aralığını kullanır; bu, platformun zaten sunduğu aralık değeridir.

```jsonc
"metricsConstant": {
  "bandFactor": 1.414      // Bantların orta çizgiden kaç aralık uzakta durduğu
},

"metricsSimple": {
  "marketSummary": { "bestBid": true }
},

"metricsChart": {
  "gcMid": {
    "indicator": "ehlersGaussianFilter",
    "interval": "1d",
    "params": { "period": 144, "passes": 4 },
    "venue": "current"      // Vault'unuzun kendi borsasının günlük mumları
  }
},

"metricsPlatform": {
  "gcRange": {              // 21 günlük mum üzerinden ortalama gerçek aralık, varlığın kendi fiyatında
    "use": "exchanges.exchangeMarketIndicators.atr21_val",
    "override": { "venue": "current", "interval": "1d" }
  }
},

"metricsFunctional": {
  "gcUpper": "gcMid + bandFactor * gcRange",
  "gcLower": "gcMid - bandFactor * gcRange"
},

"states": {
  "checkBreakout": {                                   // Alım buradan başlar: fiyat üst bandın üstünde
    "check":     "marketSummary.bestBid > gcUpper",
    "onTrue":    "leaderBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkExit": {                                       // Satış buradan başlar: fiyat orta çizginin altına geri düştü
    "check":     "marketSummary.bestBid < gcMid",
    "onTrue":    "rotateAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkBreakout",
"stateBeginSell": "checkExit"
```

`gcLower`, yukarıdaki iki durumda kullanılmaz. Kanalın altına bir zarar durdurma koymak ya da alt banda kadar inen bir düşüşü beklemek istediğinizde okuyun.

Klasik kanaldan farkları:

- **Filtre kapanışı okur.** Klasik kanal filtreye en yüksek, en düşük ve kapanışın ortalamasını (HLC3) verir; grafik göstergesi ise yalnızca kapanışı okur.
- **Aralık bir ortalama gerçek aralıktır.** Klasik kanal aynı filtreyi her mumun gerçek aralığı üzerinde çalıştırır. Platformun okuması bunun 21 mumluk ortalamasıdır; yakın bir akraba, ama aynı çizgi değil.

İki parça da bilerek aynı borsaya ve aynı mum uzunluğuna sabitlenmiştir. `"venue": "current"`, filtrenin ve aralığın vault'unuzun kendi marketini okumasını sağlar; ikisinde de `1d`, ikisini aynı mumlarda tutar. Platform okumasında `interval` yazmazsanız okuma 5 dakikalık mumlarda alınır ve günlük mumlarda çizilen bir orta çizgi için bantlar çok dar olurdu.

Orta çizgi, uzun belleği olan bir göstergenin geçmişine ihtiyaç duyar. Bkz. [Bir gösterge ne kadar geçmiş alır](../040-metrics/027-chart-metrics.md#bir-gösterge-ne-kadar-geçmiş-alır).

## Tam sürüm

> **Bu sürüm bir sonraki düğüm sürümüyle gelir.** Grafik göstergelerinde henüz olmayan bir `source` alanını kullanır. Daha eski bir düğüm onu adlandıran profili reddeder; bu yüzden düğümünüz güncellenene kadar bugünkü sürümü kullanın.

`source` alanı, bir göstergenin mumun hangi serisini okuyacağını söyler. Yalnızca kapanışı okuyan bir gösterge bunun yerine `open`, `high`, `low`, `hl2`, `hlc3`, `ohlc4`, `trueRange` ya da `volume` okuyabilir. `source` ile aynı filtre `hlc3`'ü ya da her mumun `trueRange` değerini okuyabilir. Böylece klasik kanal tam olarak yazılır: orta çizgi HLC3 üzerinde filtredir, aralık aynı filtrenin gerçek aralık üzerindeki halidir ve bantlar orta çizgiden 1,414 aralık uzakta durur.

```jsonc
"metricsConstant": {
  "bandFactor": 1.414
},

"metricsChart": {
  "gcMid": {
    "indicator": "ehlersGaussianFilter",
    "interval": "1d",
    "source": "hlc3",
    "params": { "period": 144, "passes": 4 },
    "venue": "current"
  },
  "gcRange": {
    "indicator": "ehlersGaussianFilter",
    "interval": "1d",
    "source": "trueRange",
    "params": { "period": 144, "passes": 4 },
    "venue": "current"
  }
},

"metricsFunctional": {
  "gcUpper": "gcMid + bandFactor * gcRange",
  "gcLower": "gcMid - bandFactor * gcRange"
}
```

Durumlar bugünkü sürümdekilerle aynıdır. Yazmadığınız bir `source` kapanıştır; bu yüzden `source`'tan önce yazılmış profiller değerlerini korur.

## Ayrıntılı inceleme

**Tek bir tanım her varlığa yeter.** İki grafik metriği de `market` adlandırmaz; bu yüzden taranan her varlık kendi günlük mumlarını okur.

**Bantlar oynaklığı izler.** Geniş bir aralık geniş bir kanal demektir; sakin bir varlık küçük bir hareketle yukarı kırar, çılgın bir varlık büyük bir hareket ister.

**Yeni bir değer günde bir kez gelir.** Düğüm bir `1d` göstergesini yalnızca yeni bir günlük mum kapandığında yeniden hesaplar; bu yüzden kanal gün boyunca aynıdır ve her tur aynı sayıları okur. Yalnızca fiyat ona göre hareket eder. Bkz. [Değerler ne zaman hesaplanır](../040-metrics/027-chart-metrics.md#değerler-ne-zaman-hesaplanır).

**Bilinmeyen, hiçbir şeyin yapılmadığı anlamına gelir.** Henüz günlük mumu olmayan bir varlığın orta çizgisi yoktur; bu yüzden iki durum da `onUnknown`'a gider ve onu atlar.

## Ayar düğmeleri

- **`period` ve `passes`** - daha uzun bir periyot daha yavaş, daha pürüzsüz bir çizgi verir. Daha çok geçiş onu daha da yumuşatır. Her aralık [referanstadır](../040-metrics/028-chart-indicators-reference.md).
- **`bandFactor`** - daha geniş bir çarpan alımdan önce daha güçlü bir kırılma ister ve daha az işlem yapar.
- **Çıkış** - orta çizgide çıkmak hızlı seçimdir. `gcLower`'da çıkmak daha fazla gürültüyü taşır.

## Hata modları

- **Hiçbir şey alınmıyor** - kanal varlık için çok geniş. `bandFactor` değerini düşürün ya da `gcRange` okumasının `1d` mumlarda okunduğunu kontrol edin.
- **Bantlar çok dar görünüyor** - platform okumasında `interval` yok, bu yüzden 5 dakikalık mumlarda alınıyor. Onu `1d`'ye sabitleyin.
- **Profil `source`'u anarak reddediliyor** - düğümünüzde alan henüz yok. Bugünkü sürümü kullanın.
- **Profil, göstergenin `source` almadığını söyleyerek reddediliyor** - o gösterge her mumun diğer parçalarını kendisi okur. Yalnızca kapanışı okuyan bir gösterge `source` alır.

## Sırada ne var

- Bir zarar durdurma ve trailing çıkış ekleyin, [Trailing Çıkışlı Trend Tutma](060-trend-hold-trailing-exit.md)'daki gibi.
- Yalnızca en güçlü varlıkları [özel skorlamayla](../090-custom-scoring.md) tutun, [Momentum Rotasyonu](080-momentum-rotation.md)'ndaki gibi.
