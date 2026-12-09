# Momentum Rotasyonu

Bulunan varlıklardan momentumu en güçlü olanları tutun ve geride kalan bir varlıktan rotasyonla çıkın. Keşif likit varlıkları bulur, [özel skorlama](../090-custom-scoring.md) onları bir momentum okumasına göre sıralar ve en iyi beşi, [`dynamic.maxAssets`](../030-assets-and-budget.md#bulunan-varlıkları-sınırlamak) değerinin izin verdiği yerleri tutar. Liderlikten düşen bir varlık satılır; bu da yerini daha güçlü birine açar.

Bu tarif keşif için [Momentum Scalper](020-momentum-scalper.md) üzerine kurulur ve momentumunu [Platform Metrikleri](../040-metrics/025-platform-metrics.md#teknik-göstergeler)'nden okur.

> **Özel skorlama deneyseldir.** Henüz iyi test edilmemiştir; bu yüzden bu tarifi önce [sahte modda](../140-glossary.md#sahte-mod-fake-mode) çalıştırın ve gerçek fonlarla işlem yapmadan önce konsolu yakından izleyin. Bir şey yanlış görünürse lütfen bildirin.

## Motivasyon

Momentumun arkasındaki fikir, gücün bir süre devam etme eğiliminde olmasıdır: son birkaç günde güçlü yükselen bir varlık çoğu zaman bir süre daha öne çıkmaya devam eder. Bir rotasyon stratejisi, mevcut liderlerden küçük ve sabit bir sayıyı tutar ve liderliği kaybedenleri değiştirir.

Burada bunu iki şey mümkün kılar:

- **Özel skorlama açıkken boş yerler skoru izler.** Ne bakiyesi ne de açık alış emri olan bulunan bir varlık, daha iyi skorlu bir varlık beklediği anda yerini bırakır; böylece yerler her zaman mevcut liderlere gider. Bakiyesi olan bir varlık, satılana kadar yerini korur.
- **İki okuma, durum makinesine bir varlığın nerede durduğunu söyler.** `scoring.rank`, bulunan varlıklar arasında skora göre sırasıdır, `1` en iyisidir; `scoring.isSelected` ise bir yeri olduğu sürece `1`'dir. Satış yönü, geride kalan bir varlıktan çıkmak için bunları kullanır.

## Profil

Eksiksiz profil: [`docs/examples/recipe-momentum-rotation.jsonc`](../examples/recipe-momentum-rotation.jsonc). Öne çıkanlar aşağıda.

```jsonc
"dynamic": {
  "enabled": true,
  "duplex": false,
  "priceMin": 1e-8,
  "priceMax": "+",
  "volumeMin": 1000000,    // Bir günde işlem gören USDT, böylece yalnızca likit pariteler bulunur
  "volumeMax": "+",
  "spreadMin": 1e-8,
  "spreadMax": 0.5,        // % - geniş defterli pariteleri atla
  "maxAssets": 5           // Beş yer, momentumu en güçlü olanlar tutar
},

"metricsConstant": {
  "topPlaces": 5,          // Yalnızca ilk beşte al, yer sayısı kadar
  "exitRank": 7,           // Bir varlık 7. sıranın gerisine düştüğünde sat
  "minMomentum": 0         // Üstünde al, altında sat
},

"metricsSimple": {
  "marketSummary": { "bestBid": true, "bestAsk": true },
  "scoring": {             // Varlığın özel skora göre nerede durduğu, yalnızca özel skorlama açıkken
    "rank": true,          // 1, bulunan varlıklar arasında en güçlü momentumdur
    "isSelected": true     // Varlığın bir yeri olduğu sürece 1, aksi halde 0
  }
},

"metricsPlatform": {
  "momentum": {                                         // 25 dört saatlik mum üzerinden yüzde değişim, yani yaklaşık dört gün
    "use": "markets.marketIndicators.changePct25_val",
    "override": { "interval": "4h" }
  }
},

"scoringCustom": {
  "enabled": true,
  "partition": { "enabled": false },
  "sortBy": "momentum",    // Yerler ve sıralar momentumu izler
  "sortIn": "desc",        // En güçlü önce
  "sortUnknownLast": true  // Henüz momentumu olmayan bir varlık yeri en son alır ve sıra okumaz
},

"states": {
  "checkTop": {                                        // Alım buradan başlar: yalnızca ilk yerlerdeki bir varlık devam eder
    "check":     "scoring.rank <= topPlaces",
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
  "checkPlace": {                                      // Satış buradan başlar: yerini kaybeden bir varlık çıkar
    "check":     "scoring.isSelected < 1",
    "onTrue":    "rotateAsk",
    "onFalse":   "checkMomentumExit",
    "onUnknown": "misc.skip"
  },
  "checkMomentumExit": {                               // Momentumu tabanın altına dönen bir varlık çıkar
    "check":     "momentum < minMomentum",
    "onTrue":    "rotateAsk",
    "onFalse":   "checkRank",
    "onUnknown": "misc.skip"
  },
  "checkRank": {                                       // Çıkış sırasının gerisine düşen bir varlık çıkar ve yerini açar
    "check":     "scoring.rank > exitRank",
    "onTrue":    "rotateAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkTop",
"stateBeginSell": "checkPlace"
```

## Ayrıntılı inceleme

**Yerler momentumu izler.** `scoringCustom.sortBy` `momentum` adını verir, en güçlü önce. İkinci turdan itibaren beş yer, en güçlü beş bulunan varlığa gider; yalnızca bakiyesi ya da açık alış emri olan bir varlık yerini korur. Filtrelerden geçen her bulunan varlık her tur skorlanır, bir yer beklerken de; böylece yeni gelen bir varlık okuması ulaşır ulaşmaz sıralanır.

**İlk tur yalnızca ölçer.** Özel skorlama açıkken, bir başlatmadan sonraki ilk tur skorları okur ve hiçbir aksiyon almaz; bu yüzden yerleri hâlâ hacme göre dağılır. İkinci turdan itibaren skoru izlerler.

**Sıra alımları belirler.** `checkTop`, bir varlığın yalnızca `scoring.rank` değeri `topPlaces` içindeyken, `checkMomentum` ise yalnızca momentumu `minMomentum` değerinin üstündeyken almasına izin verir. Yalnızca bir yeri olan varlık alım bütçesi alır; bu yüzden bir yer bekleyen varlık asla almaz.

**Satış yönü rotasyon yapar.** `checkPlace`, artık bir yeri olmayan bir varlığı satar, örneğin hacmi `volumeMin` değerinin altına düşen bir varlığı. `checkMomentumExit`, momentumu tabanın altına dönen bir varlığı satar. `checkRank`, sırası `exitRank` değerinin gerisine düşen bir varlığı satar. Bir varlık satıldığında bakiyesi kalmaz; böylece yeri, bekleyen en güçlü varlığa gider.

**`exitRank` tampondur.** 5. sırada alınan bir varlık 6. sıraya kaydığı anda satılmaz; önce 7. sıranın gerisine düşmesi gerekir. Bu aralık olmasa, kenardaki bir varlık her küçük harekette alınıp yeniden satılırdı.

**Bilinmeyen momentum hiçbir şey işlemez.** Momentumunun henüz değeri olmayan bir varlık, örneğin geçmişi çok az olan biri, yeri değeri olan her varlıktan sonra alır (`sortUnknownLast: true`) ve sıra okumaz; bu yüzden `checkTop` ve her iki momentum denetimi onu `misc.skip`'e gönderir. Bu satış yönünü de kapsar: okuma bilinmediğinde sıraya da güvenilmez, bu yüzden onun üzerinden hiçbir şey satılmaz.

## Ayar düğmeleri

- **`maxAssets` ve `topPlaces`** - kaç liderin tutulduğu. İkisini eşit tutun ve `compete` değerini portföyün bir payına yakın tutun: beş yer için `"20%"`.
- **`exitRank`** - bir lider değiştirilmeden önceki tampon. Daha geniş bir aralık daha az işlem ve daha geç bir çıkış demektir.
- **Momentum okuması** - `4h` mumlarda `changePct25_val` yaklaşık dört gün geriye bakar. `1h` mumlarda yaklaşık bir gün geriye bakar ve daha hızlı rotasyon yapar; `1d` mumlarda yaklaşık bir ay, daha yavaş. Bkz. [Mum uzunluğunu seçmek](../040-metrics/025-platform-metrics.md#mum-uzunluğunu-seçmek). Skor herhangi bir okuma olabilir.
- **`minMomentum`** - taban. `0` yalnızca yükselen varlıkları tutar; pozitif bir sayı alımdan önce daha güçlü bir yükseliş ister.
- **`volumeMin` ve `spreadMax`** - aday evreni. Daha geniş bir evren, her yer için daha çok aday verir.

## Hata modları

- **Bir başlatmadan sonra bir süre hiçbir şey alınmıyor** - beklenen durumdur: ilk tur yalnızca ölçer ve okuma mumlarına ihtiyaç duyar. Geçmişi çok az olan bir varlığın momentumu olmaz ve atlanır.
- **Aynı varlık tekrar tekrar alınıp satılıyor** - `exitRank`, `topPlaces` değerine çok yakın. Aralığı genişletin.
- **Profil, `scoring.rank` özel skorlama gerektirir diyerek reddediliyor** - `scoringCustom.enabled` `false` ya da blok eksik. İki okuma yalnızca özel skorlama açıkken vardır.
- **Elde tutulan bir varlık sırası düşük olduğu hâlde yerini koruyor** - satılana kadar beklenen durumdur: bakiyesi ya da açık alış emri olan bir varlık yerini korur. Onu serbest bırakan satış yönüdür.
- **Yerleri konsolda kontrol etmek** - **type** sütunu, yer tutan bulunan bir varlık için `dynamic`, bekleyen için `unselected` gösterir; **score** sütunu ise her bulunan varlığın yerinin izlediği momentumu gösterir. Yerler bir turun başında, önceki turda okunan skorlardan belirlenir.

## Sırada ne var

- Satış yönüne bir kâr hedefi ya da zarar durdurma ekleyin, [Trailing Çıkışlı Trend Tutma](060-trend-hold-trailing-exit.md)'daki gibi.
- Varlıkları okumaların bir bileşimine göre sıralayın, örneğin momentumu ortalama gerçek aralığına göre, `sortBy` olarak bir [fonksiyonel metrikle](../040-metrics/040-functional-metrics.md).
