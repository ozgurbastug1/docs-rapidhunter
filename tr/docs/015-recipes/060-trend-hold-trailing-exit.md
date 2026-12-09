# Trailing Çıkışlı Trend Tutma

Pozisyon tutan bir trend takibi stratejisi: dört saatlik trend yukarıdayken al, trend sürdüğü kadar tur boyunca pozisyonu koru ve üç çıkıştan ilkinde sat - bir zarar durdurma, günün zirvesinin altında bir trailing çıkış ya da trendin aşağı dönmesi.

Birçok profilin karşılaştığı bir soruyu yanıtlar: bir profilin yazabileceği değişkenler yokken strateji "bir işlemin içinde" olduğunu nasıl hatırlar? Bu tarif hiçbirine ihtiyaç duymaz. Pozisyonun kendisi hafızadır.

## Motivasyon

Bir trend stratejisinin iki hâli vardır: bir trendi beklemek ve ona binmek. Binmek, turlar arası hafıza ister - nereden aldığınız, o zamandan beri fiyatın ne kadar yükseldiği - ve Rapid Hunter'da turlar arası kullanıcı yazılabilir durum yoktur. Bunun yerine, stratejinin zaten tuttuğu üç şey iş görür:

- **Elde tutulan varlık.** Alım dolduktan sonra varlık, bir satış dolana kadar tutulur. Hâl budur.
- **Ortalama alım fiyatı.** `balance.avgBuyPrice` nereden aldığınızı gerçek işlemlerinizden hatırlar.
- **Bir zamansal pencere.** Bir [zamansal metrik](../140-glossary.md#zamansal-metrik) son günün en yüksek fiyatını tur tur hatırlar.

## Profil

Eksiksiz profil: [`docs/examples/recipe-trend-hold-trailing-exit.jsonc`](../examples/recipe-trend-hold-trailing-exit.jsonc). Öne çıkanlar aşağıda.

```jsonc
"metricsConstant": {
  "entryGap":     1.0,     // Alım, yalnızca satış fiyatı hızlı ortalamanın en fazla bu kadar üstündeyken, yüzde olarak
  "stopLossPct": -6.0,     // En iyi alış ortalama alım fiyatının bu kadar altındayken sat, yüzde olarak
  "trailPct":    -4.0      // Kârdayken, en iyi alış günün zirvesinin bu kadar altındayken sat, yüzde olarak
},

"metricsPlatform": {
  "emaFast": { "use": "markets.marketIndicators.ema9_val",  "override": { "interval": "4h" } },
  "emaSlow": { "use": "markets.marketIndicators.ema21_val", "override": { "interval": "4h" } }
},

"metricsFunctional": {
  "entryRoom": "100.0 * (marketSummary.bestAsk / emaFast) - 100.0",
  "fromBasis": "100.0 * (marketSummary.bestBid / balance.avgBuyPrice) - 100.0"
},

"metricsTemporal": {
  "dayPrice": {
    "use":         "marketSummary.lastPrice",
    "binSecs":     900,       // On beş dakikalık bin'ler
    "counts":      96,        // On beş dakikalık 96 bin, yani son gün
    "minimumBins": 4,
    "calculate": {
      "fromPeak": "100.0 * (marketSummary.bestBid / high) - 100.0"
    }
  }
},

"states": {
  "checkEntry": {
    "check":     "emaFast > emaSlow && entryRoom >= 0.0 && entryRoom <= entryGap",
    "onTrue":    "enterTrend",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkStop": {
    "check":     "fromBasis <= stopLossPct",
    "onTrue":    "exitTrend",
    "onFalse":   "checkTrail",
    "onUnknown": "checkTrail"
  },
  "checkTrail": {
    "check":     "fromBasis > 0.0 && dayPrice.fromPeak <= trailPct",
    "onTrue":    "exitTrend",
    "onFalse":   "checkTrend",
    "onUnknown": "checkTrend"
  },
  "checkTrend": {
    "check":     "emaFast < emaSlow",
    "onTrue":    "exitTrend",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkEntry",
"stateBeginSell": "checkStop"
```

## Adım adım

**Kendiliğinden tutan bir rejim.** Trend, iki [platform göstergesinden](../040-metrics/025-platform-metrics.md#teknik-göstergeler) okunur: dört saatlik grafiğin 9 ve 21 mumluk üstel ortalamaları. Hızlı olan yavaş olanın üstünde olduğu sürece trend yukarıdadır ve bu, profil hiçbir şey depolamadan günlerce doğru kalır. İki değer de tamamlanmış mumlardan kurulur, bu yüzden yalnızca bir dört saatlik mum kapandığında değişirler.

**Katı bir giriş, gevşek bir çıkış.** Alım tarafı aynı anda üç şey ister: trend yukarıda, fiyat hızlı ortalamanın üstünde ve ondan `entryGap`'ten fazla yukarıda değil; böylece strateji zaten koşmuş bir muma kapışmaz. Satış tarafı üç çıkışından yalnızca birine ihtiyaç duyar. İçeri girmek içeride kalmaktan zor olduğu için küçük hareketler tutulan bir pozisyonu sarsmaz: varlığı bir kez tuttuğunda, bir çıkış aksini söyleyene kadar tutmaya devam eder. Yine de bir çıkıştan sonra, giriş hâlâ geçerliyse sonraki tur yeniden alır, bkz. [Hata modları](#hata-modları).

**Pozisyon, hâlin kendisidir.** Alım aksiyonu, varlığın `compete` bütçesinden varlığın zaten tuttuğunu çıkarak hedefler; böylece pozisyon dolduğunda, `checkEntry` ne kadar sık doğru çıkarsa çıksın alım tarafının yerleştirecek bir şeyi kalmaz. Satış tarafı ise her tur, tutulanın üzerinde çalışır.

**Sırayla üç çıkış.** Satış tarafı `checkStop` ile başlar ve aşağı düşer:

1. **Zarar durdurma.** `fromBasis`, en iyi alışı gerçek alımlarınızın ortalama fiyatı olan `balance.avgBuyPrice` ile karşılaştırır. Onun `stopLossPct` altına inince sat.
2. **Trailing çıkış.** `dayPrice.fromPeak`, en iyi alışın son günün en yüksek fiyatının ne kadar altında durduğunu ölçer. Pozisyon kârdayken bu zirveden `trailPct` kadar bir düşüş satar; böylece geri dönen bir yükseliş kazandığının yalnızca bir kısmını geri verir.
3. **Trend çıkışı.** Hızlı ortalama yavaş olanın altına geçtiğinde, işlemi haklı çıkaran trend bitmiştir, bu yüzden sat.

**Neden alımdan beri en yüksek değil, pencere zirvesi.** Profil girişinden beri görülen en yüksek fiyatı depolayamaz, ama bir zamansal pencere sabit bir sürenin en yüksek fiyatını tutabilir. Bir gün boyunca bu, bir trailing stop'a yaklaşır: referans fiyatla birlikte yükselir ve yeni zirveler gelmeye devam ettiği sürece asla düşmez. Tanınmış bir trailing stop olan Chandelier Exit de aynı şekilde, sabit sayıda mumun en yüksek zirvesinden çalışır.

## Ayarlar

- **`stopLossPct`** - bir işlemin kesilmeden önce ne kadar zarar alabileceği. Daha sıkı stoplar, toparlanacak daha çok işlemi keser.
- **`trailPct`** ve pencere (`binSecs` × `counts`) - daha küçük bir düşüş ya da daha kısa bir pencere kazançları daha erken kilitler ama sıradan geri çekilmelerde satar; daha uzun bir pencere trende nefes aldırır.
- **`entryGap`** - alımın hızlı ortalamanın ne kadar üstünde hâlâ serbest olduğu. Sıfır, yalnızca tam ortalamada almak demektir; daha büyük değerler daha sık ama daha kötü fiyattan alır.
- **`override` içindeki mum uzunluğu** - `"1h"` daha çabuk tepki verir ve daha çok işlem verir; `"1d"` daha az, daha uzun işlem verir.
- **`compete`** - varlık başına pozisyonun büyüklüğü.

## Hata modları

- **Aldıktan hemen sonra satıyor.** Trailing çıkış pozisyonun kârda olmasını ister, trend çıkışı istemez: ortalamalar kesişmek üzereyse yeni bir alım birkaç mum sonra bir trend çıkışıyla karşılaşabilir. Girişte ortalamalar arasında biraz mesafe isteyin, örneğin `checkEntry` içinde `emaFast > 1.005 * emaSlow`, ya da trendi daha uzun bir mum uzunluğundan okuyun.
- **Bir çıkıştan hemen sonra yeniden alıyor.** Zarar durdurma ve trailing çıkış trend hâlâ yukarıdayken satabilir ve satan geri çekilme fiyatı tam hızlı ortalamada bırakabilir; böylece sonraki turun `checkEntry`'si yeniden alır. Bir satıştan sonra durmak için `metricsSimple` içinde `"tradesSideCross": { "ownToday": true }` tanımlayın ve `checkEntry`'ye `tradesSideCross.ownToday == 0` ekleyin. Alım tarafında bu, strateji o gün (UTC) sattıysa 1'dir; böylece ertesi güne kadar yeni alım gelmez.
- **Hiç almıyor.** `entryRoom` çoğu zaman `0` ile `entryGap` aralığının dışındadır; yani fiyat ya hızlı ortalamanın altındadır ya da ondan öne geçmiştir. Konsolda `level: "detailed"` ile `entryRoom`'u izleyin.
- **Trailing çıkış ilk saatte hiç tetiklenmiyor.** `dayPrice`, `minimumBins` bin dolana kadar değer taşımaz; bu yüzden `checkTrail` bilinmeyen dalına gider ve `checkTrend`'e düşer. Bu beklenendir.
- **Hızlı bir fitilde çıkıyor.** `fromPeak`, canlı en iyi alışı tek bir sivri hareketten gelebilecek bir zirveyle karşılaştırır. Daha büyük bir `trailPct` ya da daha büyük bin'ler bunu yumuşatır.

## Sonraki adım

- Onu dışarıdan yönlendirin: bir [havuz direktifini](../040-metrics/025-platform-metrics.md#havuz-direktifleri) `checkEntry` içinde bir anahtar olarak okuyun; böylece çıkışlara dokunmadan yeni girişleri durdurabilirsiniz.
- [Dinamik Varlıklar](../030-assets-and-budget.md#dinamik-varlıklar) ve bulunan varlıklar için bir sınırla daha çok varlık ekleyin, bkz. [Bir strateji kaç varlık çalıştırabilir?](../145-faq.md#bir-strateji-kaç-varlık-çalıştırabilir)
