# Pazar (Oyuncu Vendorları)

Pazar alanında bir vendor (tezgâhtar) kiralayıp eşyalarınızı başka oyunculara **gold** ya da **Rampage Coin** karşılığında satabilirsiniz. Alıcılar gold'u kumbaralarından, coin'i hesaplarından öder; satış parası vendorunuzda birikir.

## Vendor kiralamak

Safe Alan'daki pazar alanında **Vendor** taşları bulunur. Taşa tıklayınca kiralanmış olup olmadığı yazar.

1. Boş bir vendor taşının yanına gidin (en fazla 1 kare uzakta durun; vendor durduğunuz yerde oluşur).
2. Taşa çift tıklayın ve **"Burayı 1 haftalığına bana kirala!"** butonuna basın.
3. Vendorunuz yanınızda belirir.

| Kural           | Değer             |
| --------------- | ----------------- |
| Süre            | 7 gün             |
| Karakter başına | En fazla 1 vendor |

## Eşya satışa koymak

1. Vendorunuza çift tıklayın; vendorun çantası açılır. Satmak istediğiniz eşyaları bu çantaya koyun.
2. Fiyat komutunu yazın ve fiyat vermek istediğiniz eşyayı seçin:
   * **`.fiyat <miktar>`** gold fiyatı koyar (örnek: `.fiyat 1000000`). Fiyat en az **100**, en fazla **999.999.999** gold olabilir.
   * **`.fiyatrc <miktar>`** Rampage Coin fiyatı koyar (örnek: `.fiyatrc 10`). En fazla **999.999** coin olabilir.
   * Bir eşyaya iki fiyatı birden koyabilirsiniz; alıcı hangisiyle ödeyeceğini seçer.
   * `.fiyat 0` gold fiyatını, `.fiyatrc 0` coin fiyatını kaldırır.
   * Hiç fiyatı olmayan eşya satılmaz.
   * O sırada bir alıcının onay penceresi açık olan eşyanın fiyatı değiştirilemez.

## Eşya satın almak

1. Vendora çift tıklayın, çantasındaki eşyaları görün. Bir eşyaya tek tıklayınca gold ve Rampage Coin fiyatı yazar.
2. **`.satinal`** yazın (ya da yanında **satin al** deyin) ve almak istediğiniz eşyayı seçin.
3. Açılan pencerede eşyanın gold ve coin fiyatı yazar. **10 saniye içinde** **Gold ile al !** ya da **Rampage Coin ile al !** düğmesine basın.
4. Gold ile alırsanız fiyat kumbaranızdan, coin ile alırsanız hesabınızdaki Rampage Coin'den düşülür; eşya çantanıza gelir.

* Kumbaranızda ya da hesabınızda en az fiyat kadar gold / coin olmalıdır.
* Onay penceresi açıkken o eşyayı başka bir oyuncu alamaz ve vendor sahibi fiyatını değiştiremez. Fiyat değişirse eşyayı yeniden seçmeniz gerekir.
* Kendi hesabınızdaki karakterlerin vendorlarından eşya alamazsınız.

## Global Vendor (eşya arama)

Safe Alan'daki **Global Vendor** NPC'sine çift tıklayın (en fazla 2 kare uzaktan) ve aradığınız eşyanın adını yazın (en az 3 harf, sadece harf ve rakam).

* Bütün vendorlarda o isimde satılan eşyalar **en ucuzdan başlayarak** listelenir (en fazla 10 sonuç).
* Bir sonuca tıklayınca eşyanın ayrıntıları (satıcı, fiyat, vendorun konumu ve eşyanın özellikleri) görünür.
* **Satıcıya Git**: vendorun yerini gösteren bir ok açar. Oku iptal etmek için oka sağ tıklayın.
* **Gold ile Al** / **Coin ile Al**: vendora gitmeden eşyayı oradan satın alırsınız; fiyat kumbaranızdan ya da hesabınızdaki Rampage Coin'den düşer, eşya çantanıza gelir. Listede eşyanın gold ve coin fiyatı birlikte yazar.

## Vendor yönetimi

Kiraladığınız vendorun **taşına** çift tıklayınca yönetim menüsü açılır:

| Seçenek                | Açıklama                                                                                                                      |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Bir \[gün] daha kirala | Süreyi 1 gün uzatır. Vendora en fazla 2 kare yakın olmalısınız.                                                               |
| Vendoru terket         | Vendor birkaç saniye içinde kaldırılır; çantasındaki eşyalar bankanıza gönderilir. Vendora en fazla 2 kare yakın olmalısınız. |
| Banka                  | Bankanızı açar (vendora en fazla 4 kare yakın).                                                                               |
| Hasılat                | Vendorda biriken satış parasını görür ve çekersiniz.                                                                          |
| Yardım                 | Komutların kısa açıklaması.                                                                                                   |

Taşa tıklayınca vendorun kalan süresi de yazar.

### Hasılat

* Her satışta fiyatın **tamamı** vendorunuzun hasılatına eklenir; pazar kesinti almaz.
* Hasılat menüsünde çekmek istediğiniz tutarı yazıp **"Vendordaki hasılatı çek!"**'e basın. Para **banka çeki** olarak bankanıza konur (250.000.000'dan büyük tutarlar birden fazla çeke bölünür). Bir seferde en fazla 999.999.999 gold çekilebilir; tutar 0 ile başlayamaz.
* Bir vendorda gold hasılatı en fazla yaklaşık 1.900.000.000 gold birikebilir; dolarsa vendordan gold ile alışveriş yapılamaz.
* Coin ile yapılan satışlar **Coin Hasılat** olarak ayrı birikir. Hasılat menüsündeki **"Coin hasılatını hesabıma aktar!"** düğmesi coin'in tamamını hesabınıza aktarır.

## Süre bitince

Vendorun süresi dolduğunda (ya da vendoru terk ettiğinizde):

* Vendorun çantasındaki bütün eşyalar **bankanıza** gönderilir.
* Çekilmemiş gold hasılatı **banka çeki** olarak bankanıza konur, coin hasılatı hesabınıza aktarılır.
* Vendor taşı yeniden kiralanabilir hale gelir.

{% hint style="info" %}
Vendor süresini taştan takip edin. Süre bittiğinde eşyalarınız kaybolmaz ama satıştan kalkar ve bankanıza gider.
{% endhint %}

## Açık Arttırma (binek ihalesi)

Safe Alan'daki **Açık Arttırma** taşında zaman zaman yetkililerin açtığı **binek ihaleleri** yapılır. İhale başladığında ve sürerken saatte bir bütün sunucuya duyurulur; teklifler Discord'a da düşer.

* Taşa tek tıklayınca kalan süre ve son teklif görünür.
* İhale açıkken taşa çift tıklayınca menü açılır: ihaledeki binek, en yüksek teklif, **bitiş fiyatı**, son teklifi veren ve kalan süre.
* Teklif kutusuna tutarı **sadece rakamla** yazın (nokta koymadan, örnek: `150000000`) ve **TEKLİF VER**'e basın. Taşa en fazla 10 kare yakın olmalısınız.

| Kural             | Açıklama                                                                   |
| ----------------- | -------------------------------------------------------------------------- |
| İlk teklif        | En az başlangıç fiyatı kadar                                               |
| Sonraki teklifler | En yüksek tekliften fazla olmalı                                           |
| Ödeme             | Teklif verdiğiniz anda kumbaranızdan düşer                                 |
| Geçilen teklif    | Daha yüksek teklif gelince önceki teklif sahibinin kumbarasına iade edilir |
| Kendi teklifiniz  | Kendi teklifinizin üstüne teklif veremezsiniz                              |
| Bitiş fiyatı      | Bu tutara ulaşan teklif ihaleyi hemen kazanır; fazlası alınmaz             |
| Bekleme           | İki teklif arasında 5 saniye                                               |

* Süre dolunca en yüksek teklifi veren bineği kazanır ve bütün sunucuya duyurulur. Oyundaysa binek sahipli olarak yanında belirir; oyunda değilse figür olarak bankasına konur ve oyuna girince bildirilir.
* Hiç teklif gelmezse ihale teklifsiz kapanır.
