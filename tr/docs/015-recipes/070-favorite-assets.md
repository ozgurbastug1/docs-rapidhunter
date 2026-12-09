# Havuzdan Favori Varlıklar

Bir stratejinin alabileceği varlıkların listesini profilde değil, havuzunuzda tutun. Strateji sabit bir aday kümesini tarar ve yalnızca havuzun o an listelediği varlıklarda, her biri için havuzun sakladığı derinlikte düşüşte alır. Listeyi havuzun sayfasında ya da kendi betiğinizden Platform API üzerinden değiştirin; onu okuyan her strateji bir tazeleme içinde, yeniden yayına almadan bunu izler.

Bu tarif [Düşüşte Al](010-buy-the-dip.md) üzerine kurulur. Direktifler sizin için yeniyse önce Platform Metrikleri'nin [Havuz direktifleri](../040-metrics/025-platform-metrics.md#havuz-direktifleri) bölümünü okuyun.

## Motivasyon

Bir havuzun görüşü sıklıkla bir profilin değişebileceğinden daha hızlı değişir: bu hafta hangi varlıklarda işlem yapmaya değer. Bu listeyi `fixed.assetsSpecific` içine yazmak, her değiştiğinde her stratejiyi yeniden yayına almak demektir. Bir **Map** direktifi onu tek bir yerde tutar. Strateji tüm tabloyu tek bir çağrıyla, tazeleme aralığı her dolduğunda yeniden okur ve taradığı her varlık kendi girdisine bakar.

## Direktifi kurmak

Havuzun sayfasında direktifleri açın ve **Favorite Assets** şablonundan başlayın. Büyük harfli varlık adlarından oluşan bir tablo yaratır; her adın yanında 0 ile 100 arasında bir sayı vardır ve anahtarı `favorite_assets`'tir (anahtarı editör gösterir; o ad havuzda zaten alınmışsa kısa bir kuyruk ekler ve profilin o anahtarı kullanması gerekir). **Readable through the Platform API** açık kalsın, çünkü bir strateji onu böyle okur.

Her varlık için bir girdi ekleyin; sayı, alışı tetikleyecek düşüşün yüzde olarak derinliğidir:

| Varlık | Sayı |
| --- | --- |
| `BTC` | `2` |
| `ETH` | `3` |
| `SOL` | `5` |

## Profil

Eksiksiz profil: [`docs/examples/recipe-favorite-assets.jsonc`](../examples/recipe-favorite-assets.jsonc). Öne çıkanlar aşağıda.

```jsonc
"fixed": {
  "enabled": true,
  "assetsSpecific": ["BTC", "ETH", "SOL", "XRP", "ADA", "AVAX", "LINK", "DOT"]   // Havuzun adlandırabileceği her varlık
},

"metricsPlatform": {
  "isFavorite": {                                      // Havuz taranan varlığı listeliyorsa 1, listelemiyorsa 0
    "use": "pools.directiveValue.entries",
    "override": { "directiveKey": "favorite_assets" },
    "project": { "has": "{asset}" }
  },
  "favoriteDip": {                                     // Havuzun taranan varlık için sakladığı sayı
    "use": "pools.directiveValue.entries",
    "override": { "directiveKey": "favorite_assets" },
    "project": { "path": "{asset}" }
  }
},

"states": {
  "checkFavorite": {                                   // Alış burada başlar: yalnızca havuzun listelediği varlıklar devam eder
    "check":     "isFavorite == 1",
    "onTrue":    "checkDip",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"                           // Direktif henüz bilinmiyor, bu yüzden hiçbir şey alınmaz
  },
  "checkDip": {                                        // Varlığın kendi sayısı kadar ya da daha derin bir düşüş
    "check":     "priceWindow.change + favoriteDip <= 0",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkSell": {                                       // Satış listeyi yok sayar; listeden çıkarılan bir varlık yine de çıkabilir
    "check":     "100 * (marketSummary.bestBid / balance.avgBuyPrice) - 100 >= takeProfitPct",
    "onTrue":    "scoopAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkFavorite",
"stateBeginSell": "checkSell"
```

## Ayrıntılı inceleme

**`{asset}` taranan varlıktır.** Bir tanım profil yüklenirken bir kez okunur, ama durum makinesi varlık başına bir kez çalışır. Varlığın adının geleceği yere `{asset}` yazmak, her varlığın kendi girdisini okumasını sağlar: `BTC` `BTC` girdisini, `SOL` `SOL` girdisini okur. Direktif, varlık sayısı kaç olursa olsun yine de tek bir çağrıdır.

**`has` evet ya da hayır yanıtlar.** `isFavorite`, tablonun listelediği bir varlık için `1`, listelemediği için `0` okur; yani listeden çıkarılan bir varlık düz bir *hayır*dır ve `onFalse` ile `misc.skip`'e gider.

**`path` varlığın sayısını okur.** `favoriteDip`, varlık için saklanan sayıyı okur. `priceWindow.change` bir düşüşte negatiftir, bu yüzden `priceWindow.change + favoriteDip <= 0`, varlık pencere boyunca en az o kadar yüzde düştüğünde doğru olur. Tabloda olmayan bir varlığın sayısı yoktur, ama buraya hiç gelmez, çünkü onu önce `checkFavorite` durdurur.

**Bilinmeyen, direktifin kendisinin bilinmediği anlamına gelir.** İlk yanıttan önce, direktif hiç oluşturulmamışsa, Platform API anahtarı kapalıysa ya da platform bir değere güvenilen süreden uzun yanıt vermediyse, her varlık için iki okuma da değer taşımaz. `onUnknown` varlığı `misc.skip`'e gönderir; böylece stratejinin göremediği bir listeye göre hiçbir şey alınmaz.

**Liste daraltır; asla eklemez.** Yalnızca `fixed.assetsSpecific` içindeki varlıklar taranır, dolayısıyla aranan tek onlardır. Havuzun listelediği ama profilin taramadığı bir varlığa hiç ulaşılmaz. Aday listesini havuzun isteyebileceği kadar geniş tutun.

**Satış listeyi yok sayar.** Satış tarafı direktifi hiç okumayan `checkSell` ile başlar. Listeden çıkarılan bir varlık alınmayı bırakır, ama elde tutulan her şey yine hedefinde çıkar.

## Ayar düğmeleri

- **Tablonun kendisi** - asıl ayar düğmesidir ve havuzda yaşar. Bir girdi eklemek ya da çıkarmak, stratejinin neyi aldığını yeniden yayına almadan bir tazeleme içinde değiştirir.
- **Varlık başına sayı** - daha küçük bir derinlik daha sık alır. Şablon 0 ile 100'e izin verir; `0` herhangi bir düşüşte alır, bu yüzden bu tarif için onu `1`'in üstünde tutun.
- **`fixed.assetsSpecific`** - adaylar. Ya da [Dinamik Varlıklar](../030-assets-and-budget.md#dinamik-varlıklar)'a geçin ve filtrelerin geçirdikleri arasından seçimi havuzun listesine bırakın.
- **`takeProfitPct`** ve zamansal pencere - [Düşüşte Al](010-buy-the-dip.md#ayar-düğmeleri)'daki gibi.

## Hata modları

- **Hiçbir şey alınmıyor, her varlık `onUnknown`'a düşüyor** - direktif okunamıyor. `override` içindeki anahtarın havuzun sayfasında görünen anahtar olduğunu ve **Readable through the Platform API**'nin açık olduğunu kontrol edin. Konsolun platform okumaları tablosu okumayı istenmiş ama tutulan bir değeri olmayan olarak gösterir.
- **Listedeki bir varlık hiç alınmıyor** - taranan varlıklar arasında değil. Onu `fixed.assetsSpecific` içine ekleyin.
- **Bir varlık listeden çıktı ama hâlâ satıyor** - bu amaçlanan davranıştır, yukarıya bakın. Satışı da durdurmak için satış tarafını önce `isFavorite == 1`'i kontrol eden bir durumdan başlatın.
- **Sayı yok sayılıyor** - girdi sayı yerine metin taşıyor. Favorite Assets şablonu yalnızca sayı kabul eder; metin girdili elle yapılmış bir Map, `path`'e değer vermez ve onun üzerindeki her kontrol `onUnknown`'a düşer.

## Sırada ne var

- Aynı tabloyu ikinci bir stratejiden okuyun: `favorite_assets` adını yazan havuzun her stratejisi tek listeyi izler.
- Listeyi, [Havuz direktifleri](../040-metrics/025-platform-metrics.md#havuz-direktifleri)'nde anlatıldığı gibi, dışarıdaki bir betiğin Platform API üzerinden tutmasına bırakın.
