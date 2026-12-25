# Guild

Guild, oyuncuların birlikte savaştığı, ortak kudret kazandığı ve özel eşyalara eriştiği topluluktur. Bu sayfada guild kurmaktan guild marketine kadar her şeyi bulabilirsiniz.

## Guild kurma

1. Safe alandaki satıcı NPC'ye çift tıklayıp açılan menüden **Guild Belgesi** satın alın: **250.000 gold** (bankanızdaki kumbaradan düşülür).
2. Belgeye çift tıklayınca kurulumun yetkili tarafından yapıldığı yazar. Oyun içinde bir yetkili çağırın; guild taşınız yetkili tarafından yerleştirilir.

{% hint style="info" %}
Faction üyeleri guild kuramaz ve guilde katılamaz.
{% endhint %}

## Guild taşı ve guild menüsü

Guild menüsünü açmak için guild taşına en fazla 2 kare yaklaşıp çift tıklayın. Guild taşına tek tıklayınca guildin puanları, master'ı, adı ve kısa adı görünür.

Ana menüde şunlar bulunur:

| Bölüm                       | Kim kullanabilir                              | Ne yapar                                                                                                  |
| --------------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Haberler                    | Herkes görür, guildmaster ve yardımcısı yazar | Guild haberi ve guild taşının yıkılmasına kalan süre                                                      |
| Üye listesi (sağ üst buton) | Üyeler                                        | Üyelerin adı, rütbe puanı ve son giriş tarihi. Oyunda olanlar farklı renkte görünür.                      |
| Üye Davet Et                | Guildmaster ve yardımcısı                     | Hedeflediğiniz oyuncuya guild daveti gönderir                                                             |
| Guild Eşyaları              | Üyeler                                        | Guild kalkanı, pelerini ve bayrağı                                                                        |
| Guild Market                | Üyeler                                        | Guild kudretine göre açılan eşyalar                                                                       |
| Master Menü                 | Guildmaster ve yardımcısı                     | İsim, kısa isim, destek yönü, haber, guild rengi; devretme, yıkma ve yardımcı atama yalnız guildmaster'da |
| Guildden Ayrıl              | Üyeler                                        | Guildden çıkar                                                                                            |

Menünün üst kısmında guild başkanı, destek yönü, **kudret seviyesi** (ilerleme çubuğuyla), üye sayısı ve guildin savaş puanı yazar.

{% hint style="warning" %}
**Guild taşının süresi 30 gündür.** Süre dolarsa taş silinir ve guild dağılır. Guildmaster ya da yardımcısı, Haberler sayfasındaki "Guildstone yıkılmasına kalan süre" yazısının yanındaki butona basarak süreyi tekrar 30 güne çıkarabilir. Bunu düzenli olarak yapmayı unutmayın.
{% endhint %}

## Üyelik

* Bir guildde en fazla **75 üye** olabilir.
* **Davet:** Guildmaster ya da yardımcısı "Üye Davet Et" ile bir oyuncuyu hedefler. Oyuncu canlı olmalı ve başka bir guildde olmamalıdır. Oyuncuya bir davet penceresi açılır; kabul ederse guilde girer.
* **Ayrılma:** Menüden "Guildden Ayrıl" ya da şu komutlardan biri: `.guilddencik`, `.guildcik`, `.guildayril`, `.guilddenayril`. Guildmaster guildden ayrılamaz; önce guildi devretmelidir.
* **Atma:** Guildmaster ya da yardımcısı üye listesinde oyuncunun yanındaki butonla üyeyi guildden atar.
* Guildden ayrılan ya da atılan oyuncunun üzerindeki guild pelerini, guild kalkanı ve bayrağı çantaya düşer. Menüden ayrılırken ya da atılınca Order/Chaos kalkanları silinir.

## Guildmaster menüsü

| Seçenek                          | Açıklama                                                                                  |
| -------------------------------- | ----------------------------------------------------------------------------------------- |
| Guildin ismini değiştir          | 4-18 karakter                                                                             |
| Kısa ismi değiştir               | 2-5 karakter                                                                              |
| Destek yönünü değiştir           | Tarafsız, Order ya da Chaos. **4 saatte bir** değiştirilebilir, bütün sunucuya duyurulur. |
| Guild devret                     | Hedeflediğiniz guild üyesi yeni guildmaster olur                                          |
| Guildi Yık                       | Onay ister, geri alınamaz. Bütün sunucuya duyurulur. Köyü olan guild yıkılamaz.           |
| Haber ekle                       | Haberler sayfasındaki yazıyı değiştirir                                                   |
| Guild rengi seç                  | Aşağıdaki "Guild rengi" bölümüne bakın                                                    |
| Yardımcı ata / Yardımcıyı kaldır | Aşağıdaki "Guildmaster yardımcısı" bölümüne bakın                                         |

### Guildmaster yardımcısı

Guildmaster, Master Menü'den bir guild üyesini **yardımcısı** olarak atayabilir.

* Guildin tek yardımcısı olur. Yeni bir yardımcı atanınca eskisinin yetkisi biter. Aday üyeler yardımcı olamaz.
* **Yapabildikleri:** üye davet etme ve atma, aday kabul etme, ünvan verme, haber yazma, guildin ismini ve kısa ismini değiştirme, destek yönü ve guild rengi seçme, savaş ilanı ve barış, guild taşının süresini yenileme, köy kafesini açma.
* **Yapamadıkları:** guildmaster'ı guildden atma, guildi devretme ya da yıkma, yardımcı atama.
* Guildmaster Bayrağı, guildmaster'ın Guild Atı ve guildmaster ödülleri yalnız guildmaster'ındır.

## Destek yönü (Order / Chaos / Tarafsız)

Destek yönü, guildin hangi guild eşyalarını kullanabileceğini belirler:

|                | Tarafsız | Order        | Chaos        |
| -------------- | -------- | ------------ | ------------ |
| Guild kalkanı  | Yok      | Order Shield | Chaos Shield |
| Guild pelerini | Yok      | Var          | Var          |
| Guild bayrağı  | Yok      | Var          | Var          |

### Order / Chaos yardım engeli

Order ve Chaos guildlerinin üyeleri diğer guildlerle yardımlaşamaz. Engellenen yardımlar: **Heal**, **Greater Heal**, **Cure**, **Arch Cure**, **Resurrection** büyüleri ve **bandaj** (iyileştirme ve diriltme).

* Order ya da Chaos guildinin üyesi, **başka bir guildin** üyesine bu yardımları yapamaz.
* **Tarafsız** guildlerin üyeleri ve **guildsiz** oyuncular, Order ya da Chaos guildinin üyesine bu yardımları yapamaz.
* Serbest olanlar: kendinize ve kendi guildinize yardım; Order/Chaos üyesinin guildsiz oyuncuya yardımı; guildsiz ve Tarafsız oyuncuların birbirine yardımı; NPC'lere ve bineklere yardım; Takım Turnuvası'nda aynı takımdaki oyuncuların birbirine yardımı.
* Engellenen büyü atılmadan kesilir, mana gitmez; bandaj harcanmaz. Arch Cure alanındaki engelli oyuncular temizlenmez, diğerleri temizlenir.

## Guild kudreti

Guild kudreti guildin seviyesidir (1-10). Kudret arttıkça Guild Market'te yeni eşyalar açılır ve guild pelerini güçlenir. Kudret yükselince bütün sunucuya duyurulur.

**Kudret nasıl kazanılır:** Guild üyeleri canavar (NPC) öldürdükçe guilde kudret puanı kazandırır. Hayvanlar (binekler) puan vermez. Öldüren oyuncu ayrıca kazandığı kudret puanının üçte biri kadar fame alır (guildi olmasa da).

Guild üyeleri gold ile de kudret kazandırabilir: aşağıdaki **Kudret Bağışı** bölümüne bakın.

| Öldürülen NPC   | Kudret puanı    |
| --------------- | --------------- |
| Semidar         | 30.000 - 80.000 |
| Daemon of Might | 25.000 - 30.000 |
| 2000+ STR       | 400 - 600       |
| 1500 - 1999 STR | 350 - 450       |
| 1000 - 1499 STR | 250 - 300       |
| 500 - 999 STR   | 150 - 250       |
| 500'den az STR  | 70 - 125        |

**Bir sonraki seviyeye gereken puan** (seviye atlayınca puan sıfırdan başlar):

| Seviye | Gereken puan |
| ------ | ------------ |
| 1 → 2  | 165.000      |
| 2 → 3  | 455.620      |
| 3 → 4  | 2.043.752    |
| 4 → 5  | 5.185.087    |
| 5 → 6  | 9.896.870    |
| 6 → 7  | 18.068.793   |
| 7 → 8  | 26.192.547   |
| 8 → 9  | 38.047.809   |
| 9 → 10 | 25.057.890   |

Kudret 10 en yüksek seviyedir. Guild kudret sıralaması `.top10` menüsünden görülebilir.

## Guild eşyaları

Guild menüsünde "Guild Eşyaları" bölümünden ücretsiz alınır. Kalkan, pelerin ve bayrağı sadece Order ya da Chaos guildleri alabilir; Pazu Bandı bütün guildlere açıktır.

| Eşya           | Kim alabilir       | Açıklama                                                                                                                                                                                                      |
| -------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Guild Kalkanı  | Bütün üyeler       | Guildin yönüne göre Order ya da Chaos Shield. **24 saatte bir** alınabilir; yenisi alınınca eskileri silinir. Sadece aynı yöndeki guildlerin üyeleri kullanabilir.                                            |
| Guild Pelerini | Bütün üyeler       | Giyince statlarınıza bonus verir; bonus guildin kudret seviyesiyle birlikte artar. Giyilince guildin adını alır. İki görünümden birini seçersiniz: **Guild Pelerin** ya da **Guild Cape** (özellikleri aynı). |
| Guild Bayrağı  | Sadece guildmaster | Guildmaster'ın tutabileceği, guildin adını taşıyan bayrak. Yere atılırsa bankaya gider.                                                                                                                       |

{% hint style="info" %}
Order ve Chaos kalkanları sadece ana çantanızda taşınabilir; sandıklara ya da çanta içindeki çantalara konamaz.
{% endhint %}

### Guild Pazu Bandı

Guild Eşyaları sayfasındaki **"Guild Pazu Bandı"** ile alınır. Tarafsız guildler dahil **bütün guildlerin** üyeleri alabilir.

* Kolunuzda guildin rengiyle görünür ve guildin adını taşır. Stat vermez, sadece görünümdür.
* Guildin rengi değişince bant da değişir. Rengi seçilmemiş guildlerde bant renksizdir.
* Sadece guild üyeleri takabilir. Guildden ayrılınca ya da atılınca çantaya düşer.
* Bandı görmek için güncel istemci dosyaları gerekir.

### Guild Atı

Her guild üyesinin guilde özel bir atı vardır. Guildmaster'ın atı üyelerinkinden farklı görünür.

* **Çağırma:** Guild taşının menüsünde 2. sayfadaki **"Guild Atı"** butonuna basın (taşa en fazla 2 kare yakın olmalısınız). At gelir ve üstüne binersiniz. Başka bir bineğe biniyorsanız önce inin.
* **Gönderme:** At üstündeyken aynı butona basarsanız iner ve at geri gönderilir. Kendinize çift tıklayıp inerseniz at yerde kalır; butona basınca o at gelir.
* At guildin rengini taşır; yerdeyken sadece zırhı ve örtüsü boyalıdır.
* Her üyenin tek atı olur. Başkası binemez, ölürse diriltilemez (taştan yenisi çağrılır).
* **Geliştirme:** At düşük statla gelir; Binek Armor, Str, Dex ve Stat Full belgeleriyle diğer binekler gibi geliştirilir. Geliştirme size kaydedilir: at silinip taştan yeniden çağrıldığında, figürden açıldığında ya da rütbeniz değişip at türü değiştiğinde statları korunur. Stat dışında ata bir **özellik** de basılabilir (aşağıda).
* **Küçültme:** Animal Deed ile sadece sahibi küçültebilir. Figür size bağlıdır: yalnız siz açabilirsiniz, takas edilemez, başkasına ya da satıcıya verilemez, yere bırakılamaz; sadece kendi çantanızda ya da bankanızda durur. Taştan yeni at çağırırsanız figür geri alınır.
* Guildden ayrılınca ya da atılınca at ve figürü silinir. Guildmaster olduğunuzda ya da guildmaster'lıktan çıktığınızda atınızı taştan yeniden çağırırsınız.
* Atı görmek için güncel istemci dosyaları gerekir.

#### Guild Atı'na özellik basma

Guild Market'ten alınan **Animal Geliştirici** (guild kudreti 8 ve üstü) ile Guild Atı'nıza bir özellik basarsınız. Üç özellikten birini seçersiniz:

* PvP'de **silah hasarına** karşı koruma,
* **Büyü hasarını** azaltma,
* **Ferrin**'in yeteneğine karşı engel.

Kurallar:

* Safe alanda, attan inmişken ve atınız en fazla 3 kare uzaktayken kullanılır. Yalnız kendi Guild Atı'nıza basabilirsiniz.
* Aynı anda tek özellik olur. Farklı bir özellik basarsanız onayınızla eskisinin yerine geçer.
* Özellik size kayıtlıdır: at ölse ya da silinse bile taştan çağırdığınız yeni atta devam eder.
* Yalnız siz ata binerken işler.

### Kalkana bonus ekleme (Shield Bonus Book)

Guild Market'ten alınan **Shield Bonus Book** ile Order/Chaos kalkanınıza 24 saatlik bir koruma bonusu eklenir.

* Kitap safe alanda, çantanızdayken ve **Strengthening Force taşının** yanında kullanılır.
* Her ekleme için kumbaranızda **2.000.000 gold** bulunmalıdır (işlemde düşülür, kitap da harcanır).
* Seçilebilen bonuslar: Bleeding Block, Paradarbe Block, Stun Block, Disarm Block, Critical Block, Binek Defence, Stam Shot Block.
* Bir kalkanda aynı anda tek bonus olabilir. 24 saat dolunca bonus kalkar, kalkan kalır.

## Guild Market

Guild menüsündeki "Guild Market" bölümüdür. Ücret bankanızdaki **kumbaradan** düşülür (kumbarada fiyattan fazla gold olmalıdır). Eşyalar guildin kudret seviyesine göre açılır.

| Kudret | Eşya               | Fiyat     | Açıklama                                                                                               |
| ------ | ------------------ | --------- | ------------------------------------------------------------------------------------------------------ |
| 2      | Cleaver (guild)    | 250.000   | 7 günlük. Sadece guild üyeleri kullanır, sadece NPC'lere vurulur. Vurdukça canınızı biraz yeniler.     |
| 3      | Shield Bonus Book  | 500.000   | Order/Chaos kalkanına 24 saatlik bonus ekler (yukarıya bakın)                                          |
| 5      | Kudret Bağışı      | 250.000   | Guildinize 5.000 kudret puanı ekler (aşağıya bakın)                                                    |
| 6      | Super Npc Bow      | 500.000   | 7 günlük. Sadece NPC'lere vurulur; NPC'lere ekstra hasar verir, arada bir çok güçlü bir vuruş çıkarır. |
| 8      | Animal Geliştirici | 1.000.000 | Guild Atı'nıza özellik basar (yukarıdaki "Guild Atı" bölümüne bakın)                                   |

## Kudret Bağışı

Guild Market'ten yapılır (kudret 5 ve üstü). Her bağış **250.000 gold** tutar ve guildinize **5.000 kudret puanı** ekler.

* Bir guild günde en fazla **10 bağış** alabilir; hak bütün üyeler için ortaktır.
* Yalnız kendi guildinize bağış yapabilirsiniz.
* Guild kudreti 10 olunca bağış yapılamaz.

## Guild rengi

Guildmaster ya da yardımcısı, Master Menü'deki **"Guild rengi seç"** ile guildine bir renk seçer (43 renk). Üyelere tıklanınca **guild yazısı** bu renkte görünür; oyuncunun ismi normal renginde kalır. Aynı renk guild üyelerinin **Pazu Bandı**'nda ve **Guild Atı**'nda da görünür.

* Ücretsizdir. Her renk aynı anda tek bir guilde ait olabilir. Başka guildin kullandığı renk "Dolu" olarak görünür.
* "Guild rengini kaldır" ile renk bırakılır. Guild yıkılınca rengi boşa çıkar.
* Renk seçmemiş guildler normal guild renginde görünür.
* Oyuncu incognito kullanıyorsa ya da Oto PvP, sosyal, balık, kazı veya quest etkinliğindeyse renk görünmez.

## Guild puanı

Guild puanı (menüde "Savaş Puanı") guildin PvP başarısını gösterir.

* Bir guild üyesi, **başka bir guildin** üyesini öldürünce guildi **+1 puan** kazanır (öldürmenin puan sayılma şartları için **Sıralamalar** sayfasındaki "PvP öldürme puanı" bölümüne bakın).
* Guildin bir "genel" bir de "aylık" puanı vardır. Guild sıralaması aylık puana göre yapılır. Aylık puan her ayın 1'inde sıfırlanır ve birinci guildin üyeleri ödül alır (**Sıralamalar** sayfası).

## Köy

Guildler staff aracılığıyla bir köy kiralayabilir. Köyü olan guildin üyeleri köyün içinde günlük köy ödülü, Dilek Taşı ve Köy Bineği gibi haklardan yararlanır. Ayrıntılar için **Köyler** sayfasına bakın.

## Guild komutları

| Komut                                                        | Ne yapar                                                                                                                   |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `.g <mesaj>` ya da `.gc <mesaj>`                             | Oyundaki bütün guild üyelerine mesaj gönderir                                                                              |
| `.gonline`, `.gtakip`, `.guildonline`                        | Oyundaki guild üyelerini ve bulundukları bölgeyi listeler. Bir üyenin yanındaki butona basınca ok ile onu takip edersiniz. |
| `.takipiptal`                                                | Takibi bitirir                                                                                                             |
| `.guilddencik`, `.guildcik`, `.guildayril`, `.guilddenayril` | Guildden ayrılma onay penceresini açar                                                                                     |

{% hint style="success" %}
Moongate menüsündeki **"Guilde git!"** butonu sizi guild taşınızın yanına ışınlar.
{% endhint %}
