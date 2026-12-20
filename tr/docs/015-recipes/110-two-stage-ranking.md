# İki Aşamalı Sıralama

Önce en likit varlıklardan bir kısa liste seçin, sonra bu kısa listeden momentuma göre en iyi birkaçını tutun. Bu tarif, kılavuzun bugün sunduğu şeylerle iki yol gösterir: kısa listeyi küçük bir Map direktifinde tutan tam bir tasarım ve profilin dışında hiçbir şeye ihtiyaç duymayan tamamen yerel bir tasarım. Her biri bir şeyden vazgeçer ve sayfa bunun ne olduğunu söyler.

Bu tarif, bulunan en iyi varlıkları tek bir skora göre tutan [Momentum Rotasyonu](080-momentum-rotation.md) üzerine kurulur. Önce [Özel Skorlama](../090-custom-scoring.md)'yı okuyun; çünkü her iki tasarım da yerlerin skoru nasıl izlediğine dayanır.

> **Özel skorlama deneyseldir.** Her iki tasarımı da önce [sahte modda](../140-glossary.md#sahte-mod-fake-mode) çalıştırın ve gerçek fonlarla işlem yapmadan önce konsolu yakından izleyin.

## Motivasyon

Bir rotasyonun çoğu zaman art arda iki sorusu vardır. Hangi varlıklar hiç işlem yapılacak kadar likit? Bunlar arasından hangi birkaçı en güçlü görünüyor? Özel skorlamanın tek bir skoru vardır ve bulunan varlıkların yerleri yalnızca o skoru izler; yani yerleşik bir ikinci aşama yoktur. İki tasarım ikinci aşamayı var olanlarla kurar:

- **Tam tasarım**, kısa listeyi dışarıdan tutulan ve bir sayı olarak okunan bir liste yapar ve skora katar; böylece listedeki her varlık diğer her varlığın önüne geçer.
- **Yerel tasarım**, varlıkları likiditenin kendisine göre sıralar, en likit birkaç yeri alır ve bu yerlerden hangisinin alınacağını durumlara bırakır.

Bir metrikle en üstteki varlıkları tutup yalnızca onları skora göre sıralayacak yerleşik bir kısa liste adımı planlanmaktadır. O gelince bu sayfa güncellenecektir.

## Tam tasarım, küçük bir map ile

Kısa liste, havuzunuzun bir [Map direktifidir](../040-metrics/025-platform-metrics.md#havuz-direktifleri) ve likit saydığınız varlıkları tutar; örneğin işlem hacmi en büyük beşi. Kurulumu [Havuzdan Favori Varlıklar](070-favorite-assets.md)'daki gibidir. Listeyi siz ya da kendi rutininiz havuzun sayfasından veya Platform API üzerinden tutarsınız. Yavaş değişir, ama stratejinin dışında yaşar.

```jsonc
"dynamic": {
  "enabled": true,
  "duplex": false,
  "maxAssets": 3           // Üç yer, en iyi skor tarafından tutulur
},

"metricsConstant": {
  "topPlaces": 3,
  "minMomentum": 0
},

"metricsSimple": {
  "scoring": { "rank": true }                          // 1, bulunan varlıklar arasında en iyi skordur
},

"metricsPlatform": {
  "isLiquid": {                                        // Havuz taranan varlığı listeliyorsa 1, listelemiyorsa 0
    "use": "pools.directiveValue.entries",
    "override": { "directiveKey": "liquid_assets" },
    "project": { "has": "{asset}" }
  },
  "momentum": {                                        // 25 dört saatlik mum üzerindeki yüzde değişim
    "use": "markets.marketIndicators.changePct25_val",
    "override": { "interval": "4h" }
  }
},

"metricsFunctional": {
  "shortlistScore": "momentum + 1000000 * isLiquid"    // Listedeki bir varlık listede olmayanın her zaman önüne geçer
},

"scoringCustom": {
  "enabled": true,
  "partition": { "enabled": false },
  "sortBy": "shortlistScore",
  "sortIn": "desc",
  "sortUnknownLast": true
},

"states": {
  "checkTop": {                                        // Alım buradan başlar: ilk yerlerin içinde
    "check":     "scoring.rank <= topPlaces",
    "onTrue":    "checkLiquid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkLiquid": {                                     // ...ve yalnızca kısa listedeki bir varlık
    "check":     "isLiquid == 1",
    "onTrue":    "checkMomentum",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkMomentum": {                                   // ...ve yalnızca momentumu tabanın üstündeyken
    "check":     "momentum > minMomentum",
    "onTrue":    "leaderBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkExit": {                                       // Satış buradan başlar: ilk yerlerin dışına düşen bir varlık çıkar
    "check":     "scoring.rank > topPlaces",
    "onTrue":    "rotateAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkTop",
"stateBeginSell": "checkExit"
```

Limitler, emir dağılımları ve aksiyonlar (`leaderBid`, `rotateAsk`) [Momentum Rotasyonu](080-momentum-rotation.md)'ndaki gibi tanımlanır.

**Nasıl çalışır.** Kısa liste, listedeki her varlığın skoruna bir milyon ekler; bu yüzden listede olmayan hiçbir varlık listedekinin üstünde skor alamaz ve listedekiler kendi aralarında momentum sırasında kalır. Üç yer onların en iyi üçüne gider. `checkLiquid` ikinci korumadır: kısa listeden skoru olan varlık üçten azsa kalan yerler listede olmayan varlıklara düşerdi; bu denetim onların alım yapmasını engeller.

**Nelerden vazgeçer.** Kısa listeyi elle ya da bir rutininiz tutar; yani strateji listesi kadar günceldir. Bir milyon sayısı, okuyabileceğiniz her momentumdan büyük olmalıdır. Yüzde cinsinden bir momentum ona asla yaklaşmaz.

## Tamamen yerel tasarım

Burada likidite bir [grafik metriğidir](../040-metrics/027-chart-metrics.md) ve yerlerin kendisi kısa listedir: en likit beş varlık beş yeri tutar ve hangisinin alınacağına durumlar karar verir.

```jsonc
"dynamic": {
  "enabled": true,
  "duplex": false,
  "maxAssets": 5           // Beş yer, en likit beş varlık tarafından tutulur
},

"budget": {
  "portfolio": "100%",
  "dust": 1,
  "default": {
    "compete": "33%",      // Her alım için portföyün üçte biri
    "max": "+",
    "tolerance": 0,
    "keep": 0
  }
},

"metricsConstant": {
  "minMomentum": 0
},

"metricsSimple": {
  "vaultPortfolio": { "available": true },
  "budget": { "buyTarget": true },
  "scoring": { "isSelected": true }
},

"metricsChart": {
  "liquidity": {                                       // 180 günlük mum üzerinden ortalama günlük hacim
    "indicator": "volumeMovingAverage",
    "interval": "1d",
    "params": { "period": 180 },
    "venue": "current"
  }
},

"metricsPlatform": {
  "momentum": {
    "use": "markets.marketIndicators.changePct25_val",
    "override": { "interval": "4h" }
  }
},

"scoringCustom": {
  "enabled": true,
  "partition": { "enabled": false },
  "sortBy": "liquidity",
  "sortIn": "desc",
  "sortUnknownLast": true
},

"states": {
  "checkMomentum": {                                   // Alım buradan başlar: varlığın bir yeri var ve momentumu yukarıda
    "check":     "momentum > minMomentum",
    "onTrue":    "checkCash",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkCash": {                                       // ...ve bir alımın tamamı için nakit boşta
    "check":     "vaultPortfolio.available >= budget.buyTarget",
    "onTrue":    "leaderBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkExit": {                                       // Satış buradan başlar: momentumu dönen bir varlık çıkar
    "check":     "momentum < minMomentum",
    "onTrue":    "rotateAsk",
    "onFalse":   "checkPlace",
    "onUnknown": "misc.skip"
  },
  "checkPlace": {                                      // ...yerini kaybeden de çıkar
    "check":     "scoring.isSelected < 1",
    "onTrue":    "rotateAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkMomentum",
"stateBeginSell": "checkExit"
```

**Nasıl çalışır.** Skor likiditenin kendisidir; bu yüzden beş yer en likit beş varlığa gider. Yalnızca bir yeri olan varlık alım bütçesi alır. Her alım portföyün üçte birini alır ve `checkCash` yalnızca o üçte birinin tamamı boştayken alır; böylece nakit üç alımdan sonra biter ve strateji aynı anda beşten üçünü tutar. Hangi üçü olacağı, hangi varlıkların momentumu önce gösterdiğine bağlıdır.

**Nelerden vazgeçer.**

- **İkinci aşama "nitelikli olan ilk" varlıklardır, kesin bir sıra değil.** Tutulan üç varlık, beşin en güçlü üçü değil, momentum denetimini ilk geçen üçüdür.
- **Likidite ortalamadır, medyan değil.** `volumeMovingAverage` günlük hacmin ortalamasını alır; bu yüzden çok büyük tek bir gün onu yükseltir. Medyan için bunun yerine `movingMedian` göstergesini `"source": "volume"` ile okuyun; uzunluğunu `windowSize` belirler.
- **Hacim, çiftin her günlük mumdaki haliyle 24 saatlik hacmidir**, [Hacim](../040-metrics/027-chart-metrics.md#hacim) bölümünde anlatıldığı gibi.

## Hangisi kullanılmalı

İkinci aşamanın gerçek bir sıra olması gerekiyorsa ve zaten likit varlıkların bir listesini tutuyorsanız tam tasarımı kullanın. Profilin dışında hiçbir şey istemiyorsanız ve likit varlıklar arasında ilk gelenin seçilmesi kabul edilebilirse yerel tasarımı kullanın.

## Hata modları

- **Tam tasarımda hiçbir şey alınmıyor** - direktif boş ya da bilinmiyor, bu yüzden `isLiquid` değersiz. Havuzun sayfasındaki listeyi kontrol edin.
- **Kısa liste dışındaki bir varlık yer tutuyor** - kısa listeden skoru olan varlık, yer sayısından az. `checkLiquid` onun alım yapmasını engeller ve varlık satıldığında yer boşalır.
- **Yerel tasarımda üçten az varlık tutuluyor** - bir üçte birin tamamı için nakit boşta olmadığında ya da beşin üçünden azı momentum gösterdiğinde beklenen durumdur.

## Sırada ne var

- Yerlerin skoru nasıl izlediğini [Özel Skorlama](../090-custom-scoring.md#bulunan-varlıklar-için-yerler)'da okuyun.
- Bir rotasyonun nakdinin nereden geldiğini [Bir rotasyon nakdini nereden alır?](../145-faq.md#bir-rotasyon-nakdini-nereden-alır) bölümünde öğrenin.
