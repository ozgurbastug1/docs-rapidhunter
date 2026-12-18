# Özel Skorlama

> **Özel skorlama deneyseldir.** Henüz iyi test edilmemiştir; bu yüzden dikkatli kullanın: onu açan bir profili önce [sahte modda](140-glossary.md#sahte-mod-fake-mode) çalıştırın ve gerçek fonlarla işlem yapmadan önce konsolu yakından izleyin. Bir şey yanlış görünürse lütfen bildirin. Hata bildirimlerine açığız.

Varsayılan olarak Rapid Hunter her varlığı, gerçek bütçesinin hedef bütçesinden ne kadar uzak olduğuna göre skorlar ve ardından varlıkları skor sırasında tarar. Özel skorlama, bunu kendi parçalama ve parça-içi sıralamanızla geride bırakmanızı sağlar; istediğiniz herhangi bir metriğe göre.

Her varlığın varsayılan skorlaması, gerçek bütçe (tutulan miktar ve emirler dahil) ile hedef bütçe arasındaki mesafe kontrol edilerek yapılır; bu da belirli bir turda mevcut kaynakları/bütçeyi dağıtırken bazı varlıkları diğerlerine göre önceliklendirir. Bu davranış, kullanıcıların daha önce tanımlanan metriklere göre grup içinde parçalama/gruplama ve skorlama tanımlayabileceği aşağıda tanımlanan özel skorlama yapısı ile özelleştirilebilir. Bu yapı, bu özelleştirmelerden sorumludur.

```jsonc
"scoringCustom": {                    // Özel skorlama yapısı
  "enabled": true,                    // Özel skorlamayı etkinleştir (true), aksi halde (false) devre dışı
  "partition": {                      // Tüm varlıkları parçalara/gruplara bölmek için parçalama stratejisi
      "enabled": true,                // Parçalamayı etkinleştir
      "sortBy": "budget.sumTarget",   // Parçalama için varlığın "budget.sumTarget" metrik değerini kullan
      "sortIn": "desc",               // "budget.sumTarget" değerlerini parçalama için kullanırken azalan sıra ("desc") kullan; aksi halde artan sıra ("asc")
      "pieces": 5,                    // Toplam 5 parça/dilim
      "pieceUnknown": 5,              // Bilinmeyen değerleri özellikle 5. parçaya yerleştir (veya ilk parçaya yerleştirilebilir, yani 1)
      "intervals": "auto"             // "budget.sumTarget" değerleri aralığına göre varlıkları otomatik olarak 4 eşit aralığa böl (bilinmeyenler için bir parça hariç). Aralıkların özel olarak belirtilmesi için beş parça için dört belirli aralık tanımlanabilir, örneğin [0, 10.0, 1000.0, 1000000.0]
  },
  "sortBy": "balance.converted_total",  // Her parça/dilim içinde, varlıkları "balance.converted_total" metrik değerine göre sırala
  "sortIn": "asc",                      // Parça içinde sıralamada artan sıra ("asc") kullan; aksi halde azalan sıra ("desc")
  "sortUnknownLast": true,              // Bilinmeyen sıralama değerlerine sahip varlıklar sona yerleştirilsin (true), aksi halde başa (false)
  "tags": {                             // Özel parçalama ve sıralamaya ek olarak, belirli etiketlere sahip varlıklar bu yapı ile özel olarak işlenebilir
      "special": {                      // "special" olarak etiketlenmiş varlıklar için bir skorlama kuralı tanımla
          "enabled": true,                      // Bu kuralı etkinleştir
          "piece": 1,                           // Tüm etiketli varlıkları özellikle 1. parçaya yerleştir (5. parça bilinmeyen parçalama değerlerini tutar ve etiket parçaları aralığın başında ya da sonunda yer alır)
          "sortBy": "balance.converted_total",  // 1. parça içinde, bu varlıkları sıralamak için "balance.converted_total" metrik değerini kullan
          "sortIn": "asc",                      // "balance.converted_total" değerlerini sıralama için kullanırken artan sıra ("asc") kullan; aksi halde azalan sıra ("desc")
          "sortUnknownLast": true               // Bilinmeyen sıralama değerlerine sahip varlıklar sona yerleştirilsin (true), aksi halde başa (false)
      }
  }
},
```

Yukarıdaki yapıda görüldüğü gibi, "special" olarak etiketlenmiş varlıkları özellikle 1 numaralı parçaya/dilime yerleştirdik ve parçalama değeri olmayan varlıkların 5. parçaya yerleştirildiğini gözlemledik. Bu nedenle 2-4 parçaları borsadaki diğer varlıklar için özel skorlama yapmak için etkili şekilde kullanılır. Özel skorlama etkinleştirildiğinde, strateji ilk turda özel skorlama için kullanılan metriklerin değerlerini ölçmesi gerekir (aksi halde beklenmeyen davranış); bu nedenle hiçbir aksiyon beklenmez. Sonraki turlarda strateji her varlık için normal durum kontrolünü yapar ve aynı zamanda bu metriklerin değerlerini özel skorlama için günceller. Bu metriklerin güncellenmiş değerlerine göre, varlıklar her turun başında sıralanır.

### Neleri yazmayabilirsiniz

- **`partition.enabled` açıkken `partition.pieces` zorunludur** ve 2 ile 20 arasında olmalıdır. Parçalardan biri aynı zamanda bilinmeyen parçasıdır; dolayısıyla tek parça, geri kalan varlıklara — ya da bir etikete — oturacak yer bırakmaz.
- **`partition.intervals` her iki biçimi de kabul eder.** `"auto"` aralığı eşit böler; artan sayılardan oluşan bir dizi sınırları elle belirler ve bunlardan `pieces - 2` adet ister.
- **Bir etiket girdisine yalnızca `piece` ve `sortBy` gerekir.** `enabled`, siz `false` yazmadıkça açıktır; `sortIn` azalandır; `sortUnknownLast` bilinmeyenleri sona koyar. Aynı parçayı paylaşan iki etiket yine de üçünde de anlaşmalıdır.

### Bulunan varlıklar için yerler

[`dynamic.maxAssets`](030-assets-and-budget.md#bulunan-varlıkları-sınırlamak) bulunan varlıkları sınırladığında özel skorlama, ikinci turundan itibaren, tarama sırasında yaptığı gibi, hangilerinin yerleri tutacağına da karar verir:

- **Bakiyesi ya da açık alış emri olan bir varlık yerini korur**, özel skorlama olmadığındaki gibi.
- **Boş yerler en iyi skorlara gider**, `sortBy` ile `sortIn` yönünde; skoru olmayan varlıklar `sortUnknownLast`'ın dediği gibi başa ya da sona konur. Eşit skorlarda hacmi yüksek olan öne geçer.
- **İkisi de olmayan bir varlık artık sırf yeri vardı diye onu korumaz.** Daha iyi skorlu bir varlık beklediği anda yerini bırakır. İptal edilecek emri yoktur; bu yüzden yerler, emirler iptal edilip yeniden verilmeden her tur sıralamayı izleyebilir.
- **Yerler yalnızca `sortBy` ile belirlenir.** Parçalar ve etiket parçaları yalnızca tarama sırasını şekillendirir.
- **Filtrelerden geçen her bulunan varlık her tur skorlanır**, bütçesiz bir yer beklerken de; böylece yeri skorunu izleyebilir. Konsolda, bulunan bir varlığın **score** sütunu yerinin izlediği skoru gösterir.

İki okuma, profile bir varlığın nerede durduğunu söyler: bulunan varlıklar arasında özel skora göre sırası olan `scoring.rank` ve bir yeri olup olmadığını gösteren `scoring.isSelected`. İkisi de özel skorlama gerektirir ve onsuz bunları kullanan bir profil yüklenirken reddedilir. Kendi skoru bilinmeyen bir varlık sıra okumaz; bu yüzden onun üzerindeki bir denetim `onUnknown` dalına gider, yeri ise yine `sortUnknownLast` ile belirlenir. Satış yönü bunları, ilk sıraların dışına düşen bir varlıktan çıkıp yerini daha iyisine açmak için kullanabilir. Okumalar için bkz. [Basit Metrikler](040-metrics/020-simple-metrics.md#bir-varlığın-özel-skora-göre-nerede-durduğu), eksiksiz bir profil için [Momentum Rotasyonu](015-recipes/080-momentum-rotation.md).

### Skordan önce bir kısa liste

Yerler tek bir skoru izler; bu yüzden bir metrikle en üstteki birkaç varlığı tutup yalnızca onları başka bir metrikle sıralayan yerleşik bir ikinci aşama yoktur. Bugün iki tasarım onu kurar, [İki Aşamalı Sıralama](015-recipes/110-two-stage-ranking.md)'da: küçük bir Map direktifinde tutulan bir kısa listeyi skora katan tam bir tasarım ve varlıkları likiditeye göre sıralayıp yerler arasından seçimi durumlara bırakan tamamen yerel bir tasarım. Yerleşik bir kısa liste adımı planlanmaktadır. Bir tarih belirlenmemiştir.

Özel skorlama kapalıyken yerler, tarama sırası ve emirler tam olarak [Bulunan varlıkları sınırlamak](030-assets-and-budget.md#bulunan-varlıkları-sınırlamak) bölümünde anlatıldığı gibi çalışır.

> Not: özel skorlama etkinken, süreç yeniden başlatıldıktan sonraki ilk tur yalnızca ölçüm yapar ve aksiyon almaz. Nedeni için bkz. [Mimari › Özel skorlama](150-architecture.md#özel-skorlama).
