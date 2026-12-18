# Tarifler

Bu bölüm, gerçek dünya Rapid Hunter stratejilerinin bir yemek kitabıdır. Her tarif, gerekçesi, ayrıntılı incelemesi, çevirebileceğiniz ayar düğmeleri ve dikkat etmeniz gereken hata modlarıyla birlikte eksiksiz, çalıştırılabilir bir profildir.

Bunları başlangıç şablonu olarak kullanın. Bir profili kopyalayın, parametreleri ayarlayın, konsol beklediğiniz gibi okuyana kadar [sahte modda](../140-glossary.md#sahte-mod-fake-mode) çalıştırın, sonra canlıya alın.

## Başlangıç noktası seçin

| Tarif | Stil | Varlık sayısı | Risk | Ne için ideal |
| --- | --- | --- | --- | --- |
| [Düşüşte Al](010-buy-the-dip.md) | Ortalamaya dönüş | 2–5 sabit | Düşük | Likit varlıklarda kısa vadeli düşüşleri yakalama |
| [Momentum Scalper](020-momentum-scalper.md) | Trend takibi | Çok sayıda dinamik | Orta-Yüksek | Volatil marketlerde hızlı kapışma |
| [Bütçe Ölçeklendirmeli DCA](030-dca-with-budget-scaling.md) | Birikim | Birkaç etiketli | Düşük-Orta | Uzun vadeli pozisyon inşası |
| [Risk Yönetimli Grid](040-risk-managed-grid.md) | Grid alım-satım | Birkaç sabit | Orta | Aralık-bağlı varlıklarda devre kesicili tekrarlanabilir kâr |
| [Borsalar Arası Kopukluk](050-cross-exchange-dislocation.md) | Göreli değer | Birkaç sabit büyük | Orta | Kendi borsanız diğer tüm borsalara göre ucuzken almak |
| [Trailing Çıkışlı Trend Tutma](060-trend-hold-trailing-exit.md) | Trend takibi | 2–5 sabit | Orta | Bir trend boyunca pozisyon tutmak; zarar durdurma ve trailing çıkışla |
| [Havuzdan Favori Varlıklar](070-favorite-assets.md) | Ortalamaya dönüş | Havuzda tutulan bir liste | Düşük | Yalnızca havuzunuzun listelediği varlıklarda işlem yapmak, yeniden yayına almadan değiştirilebilir |
| [Momentum Rotasyonu](080-momentum-rotation.md) | Trend takibi | Çok sayıda dinamik, beşi tutulur | Orta-Yüksek | Bulunan varlıklardan en güçlülerini tutmak ve geride kalanlardan rotasyonla çıkmak |
| [Grafik Göstergesi Sinyali](090-chart-indicator-signal.md) | Osilatör sinyali | Birkaç sabit | Orta | Her varlığı düğümün hesapladığı bir grafik göstergesine göre almak ve satmak |
| [Gaussian Kanalı](100-gaussian-channel.md) | Kanal kırılması | Birkaç sabit | Orta | Bir Gaussian filtresi kanalının üstündeki kapanışı almak ve orta çizgisinde çıkmak |
| [İki Aşamalı Sıralama](110-two-stage-ranking.md) | Trend takibi | Çok sayıda dinamik, üçü ile beşi tutulur | Orta-Yüksek | Likit bir kısa listeden en iyi birkaçını tutmak; küçük bir map ile ya da tamamen profilin içinde kurulur |

Yeniyseniz, **[Düşüşte Al](010-buy-the-dip.md)** ile başlayın — doğrudan [Başlangıç Rehberi](../012-getting-started.md) öğreticisinin üzerine kurulur.

[Borsalar Arası Kopukluk](050-cross-exchange-dislocation.md) diğerlerinden ayrılır: borsanın yayımlamadığı veriyi okur, bu yüzden ondan önce [Platform Metrikleri](../040-metrics/025-platform-metrics.md)'ni okuyun. [Havuzdan Favori Varlıklar](070-favorite-assets.md) bir havuz direktifi okur; aynı sayfa onu da anlatır. [Momentum Rotasyonu](080-momentum-rotation.md) bir platform göstergesi de okur ve varlıklarını deneysel olan [özel skorlama](../090-custom-scoring.md) ile sıralar. [Grafik Göstergesi Sinyali](090-chart-indicator-signal.md) sinyalini [Grafik Metrikleri](../040-metrics/027-chart-metrics.md)'nden okur. [Gaussian Kanalı](100-gaussian-channel.md) aynı grafik metriklerini okur ve ikinci yarısı henüz çıkmamış bir düğüm sürümü gerektirir. [İki Aşamalı Sıralama](110-two-stage-ranking.md), deneysel olan [özel skorlama](../090-custom-scoring.md) üzerine kurulur.

## Her tarif neler içerir

- **Gerekçe** — alım-satım fikri sade Türkçe ile.
- **Profil** — JSON yapılandırması. Her profil ayrıca [`docs/examples/`](../examples/) altında çalıştırılabilir bir dosya olarak da mevcuttur.
- **Ayrıntılı inceleme** — profilin neden bu şekilde yapılandırıldığı, katman katman.
- **Ayar düğmeleri** — değiştirmeye en değer birkaç parametre ve her birini çevirdiğinizde ne değişir.
- **Hata modları** — en yaygın hatalar ve bunları konsolda nasıl fark edeceğiniz.

## Kurallar

- Tüm profiller `"fakeMode": true` kullanır, böylece güvenle çalıştırabilirsiniz. Yalnızca konsol çıktısı doğru göründükten sonra `false`'a çevirin.
- Tüm profiller `portfolioAsset: "USDT"` varsayar. Farklı bir kotada alım-satım yapıyorsanız, sabiti en üstte bir kez değiştirin.
- Sayılar açıklayıcıdır — boşluk yüzdeleri, bütçe boyutları ve zaman pencereleri *örneklerdir*, öneri değildir. Varlıklarınıza ve risk toleransınıza göre ayarlayın.
