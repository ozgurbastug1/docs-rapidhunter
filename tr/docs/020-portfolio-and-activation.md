# Portföy Varlığı ve Alış/Satış Aktivasyonu

> Örnekle öğrenmek mi? [Başlangıç Rehberi](012-getting-started.md), bu alanları kullanan tam bir profil üzerinden yürütür.

Bu üst seviye alanlar, Rapid Hunter'a *neyi* alıp satacağı ve her yönde *hareket edip etmeyeceği* hakkındaki temel bilgileri verir. Bunlar, sonraki varlık ve bütçe bölümleriyle birlikte profilin kökünde yer alır.

```jsonc
"portfolioAsset": "USDT",     // Portföy toplamının hangi varlık cinsinden (örneğin "USDT") hesaplanacağını ve taranacak marketlerin kote varlığını belirler ("X/USDT", "Y/USDT", vb.).
"useBuySide": true,           // Açık (`true`) ise ilgili varlıklarda alış yönünde kapışma gerçekleşir, aksi halde (`false`) hiçbir varlıkta kapışma olmaz ve mevcut alış emirleri iptal edilir.
"useSellSide": true,          // Açık (`true`) ise ilgili varlıklarda satış yönünde kapışma gerçekleşir, aksi halde (`false`) hiçbir varlıkta kapışma olmaz ve mevcut satış emirleri iptal edilir.
"fakeMode": true,             // Açık (`true`) ise turlamayı sahte bir biçimde yapar, yani ilgili kripto borsasından gerekli (ve gerçek) bilgileri çeker ama emir göndermez, hesabı değiştirecek başka bir aksiyon da (pozisyonlar, borçlar, transferler, zincir çağrıları, takaslar) göndermez; limit emirlerini borsada veya kasanın emirlerinde değil, stratejinin kendi sanal defterinde tutar. Bir sanal emir, piyasa fiyatına ulaştığında kendi fiyatından, yalnızca stratejinin kendi görünümünde gerçekleşir. Bu özellik açıksa strateji her başlatmadan 24 saat sonra, ya da fakeModeHours sonunda, otomatik durur ve bunu bir uyarıyla söyler.
"fakeModeHours": 24,          // [İsteğe bağlı] Sanal bir çalıştırmanın kendiliğinden durmadan önce ne kadar süreceği, 1 ile 720 arasında tam sayı olarak saat (yazılmazsa 24). Yalnızca sahte mod açıkken kullanılır.
"fakeModeBalances": { "USDT": 2000 },  // [İsteğe bağlı] Sanal bir çalıştırmanın hesabın bakiyeleri yerine başladığı tutarlar: en fazla 20 varlık, her biri pozitif bir tutarla (örneğin { "USDT": 2000, "BTC": 0.05 }). Yalnızca sahte mod açıkken kullanılır. Yazılmazsa sanal bir çalıştırma hesabın kendi bakiyeleriyle başlar. Bkz. aşağıdaki "Sanal Bakiyelerle Sanal Çalıştırmalar".
"insistBuySideIfHold": false, // Açık (`true`) ise ve elde bir varlık varsa alış mantığını daima çalıştırır, aksi halde (`false`) yalnızca alış potansiyeli olan seçilmiş varlıklarda alış mantığı çalışır. Normal şartlarda yalnızca alış potansiyeli olan seçilmiş varlıklara girilmesi tavsiye edilir (`false`); ama sürekli alış mantığı çalıştırılması gereken stratejiler için bu seçenek eklenmiştir.
"radarHours": 0,              // Aşağıda tanımlanan zamansal metriklerin hareketli penceredeki ölçümleri yalnızca alım/satımla ilgilendiğimiz varlıklarda yapılır; ancak bazı durumlarda ilgi alanından çıksa bile bir süre ölçüm yapmaya devam edilmesi gerekebilir (tekrar ilgi alanına girdiğinde bu metriklerin ölçümlerini kullanabilmek için). Bu süre radar saatleri olarak parametrelenmiştir; burada saat cinsinden bir tam sayı değer verilebilir.
```

> **`radarHours` hakkında:** Bu parametre yalnızca [zamansal metrikler](040-metrics/050-temporal-metrics.md) tanımlamışsanız ve yalnızca bulunan varlıklar açıkken (`dynamic.enabled: true`) önemlidir, çünkü seçime yalnızca bulunan bir varlık geri dönebilir; sabit bir listede yok sayılır. Hareketli pencerelerin nasıl çalıştığının özeti için bkz. [Temel Kavramlar › Zamansal pencereler ve bin'ler](008-core-concepts.md#zamansal-pencereler-ve-binler). `radarHours` ile `rateLimitations` arasındaki fark için bkz. [SSS](145-faq.md#radarhours-ile-ratelimitations-arasındaki-fark-nedir).

## Sanal Bakiyelerle Sanal Çalıştırmalar

[Sahte mod](140-glossary.md#sahte-mod-fake-mode) açıkken `fakeModeBalances`, sanal bir çalıştırmanın sizin seçtiğiniz tutarlarla başlamasını sağlar; böylece hesapta henüz hiçbir şey yokken bir stratejiyi deneyebilirsiniz. Bu alan olmadan sanal bir çalıştırma, her zaman olduğu gibi hesabın gerçek bakiyeleriyle başlar. Profil editöründe Execution altında Virtual Balances'tan, bir stratejinin ayarlar sayfasında ise sanal işlem anahtarının altındaki "Start from virtual balances"tan ayarlanır; ikisi de vault'un borsasının listelediği varlıkları sunar.

- **Bir çalıştırma nereden başlar.** Her bakiye okuması hesabın tutarları yerine bu tutarlardan başlar: listelenen varlıklar serbesttir, diğer her varlık sıfırdadır ve her biri, gerçek bakiyelerde olduğu gibi, borsanın o anki oranlarıyla portföy varlığı cinsinden değerlenir. Hesap yine okunur, ama bakiyeleri kullanılmaz. Spot tarafı olan her vault aynı tutarlardan başlar; yalnızca vadeli işlem yapan gibi spot tarafı olmayan bir vault'un başlayacağı spot bakiyesi yoktur.
- **Bakiyeler nasıl hareket eder.** Gerçekleşmeler taşıdıklarını ekler, açık emirler kendi paylarını tutar; böylece her an sanal bir bakiye, başlangıç tutarı artı çalıştırmanın gerçekleşmelerinin taşıdığı eksi açık emirlerin tuttuğu kadardır. Bir alış kote varlığını, bir satış baz varlığını tutar ve ücret, bir gerçekleşmenin getirdiğinden düşülür.
- **Olmayan para asla harcanmaz.** Son bakiye okumasından beri gerçekleşmeler ve açık emirler hesaba katıldığında serbest olandan fazlasına ihtiyaç duyan bir sanal emir, borsanın bakiye yetersizliğinden bir emri reddetmesi gibi reddedilir. Böylece aynı turdaki iki piyasa alışı aynı parayı harcayamaz. Aynı denetim, hesabın gerçek bakiyeleriyle yapılan sanal çalıştırmalar için de geçerlidir.
- **Hareket ettikçe gösterilir.** Stratejinin sayfası sanal bakiyeleri sanal emirlerin üstünde gösterir: her varlığın serbest ve tutulan miktarı ile değerleri, başlangıçtaki değerin yanında, çalıştırmanın son emri ya da gerçekleşmesi itibarıyla; örneğin "Virtual balances: started with 2,000 USDT, now worth 2,018.96 USDT (+0.95%)".
- **Başlangıç ve bitiş.** İlk tur çalıştırmanın nereden başladığını söyler, örneğin "Paper run from virtual balances: 2,000 USDT". Çalıştırma `fakeModeHours` süresine ulaştığında, onu durduran uyarı sonucu verir: başlangıçtaki ve sondaki değer, yüzde değişim ve sanal gerçekleşme sayısı. Her iki satır da canlı konsolda görünür ve stratejinin Issues bölümünde kalır. Hiçbir vault'un spot tarafı olmadığında, hiçbir vault onlardan başlamadığı için iki satır da sanal bakiyelerden söz etmez.

### Bir örnek

Bir çalıştırma, %0.1 maker ücretli bir borsada 2,000 USDT ile başlar. 50,000'den 0.01 BTC'lik bir alış limit emri 500 USDT tutar. En iyi satış 50,000'e ulaştığında emir tamamen gerçekleşir: 500 USDT çıkar ve 0.00999 BTC gelir (0.01 eksi ücret). Böylece çalıştırma 1,500 USDT ve 0.00999 BTC tutar, ortalama 50,050.05'ten alınmış olarak. 0.00999 BTC'yi daha sonra 52,000'den satmak ücret düşülmeden önce 519.48 USDT getirir, ücret düşüldükten sonra 518.96. Böylece çalıştırma 2,018.96 USDT ile, %0.95 artışla biter.

### Bir çalıştırmanın ömrü

- Bir durdurma ya da saatlerinin bitişi sanal defteri boşaltır ve gerçekleşmeleri unutur; böylece sonraki başlatma yeniden `fakeModeBalances` değerinden başlar.
- Bir profil değişikliği çalıştırmanın bakiyelerini ve gerçekleşmelerini korur, çalıştırmayı yalnızca `fakeModeBalances` değiştiyse baştan başlatır.
- Sanal bir çalıştırma stratejiyi çalıştıran makinenin belleğinde yaşar; bu yüzden bir node yeniden başlatması ya da başka bir makineye taşınma onu baştan başlatır ve başlangıç satırı konsolda ve Issues altında yeniden görünür.
- Sanal işlemi kapatmak yine stratejiyi durdurur, böylece sanal bir çalıştırma asla canlı işleme dönüşerek sürmez.

Gerçekleşmeler yine tamdır, emrin kendi fiyatındandır, sıra ve derinlik yoktur; dolayısıyla sanal bir çalıştırmanın sonucu, [SSS](145-faq.md#sahte-mod-ile-gerçek-arasındaki-fark-nedir)'nin dediği gibi bir üst sınır olarak kalır. Yalnızca spot emirler gerçekleşir.

