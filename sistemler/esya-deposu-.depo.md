# Eşya Deposu (.depo)

Eşya deposu; scroll, belge, hazine sandığı, set parçası, silah, golem ve binek figürü gibi eşyalarınızı çantanızı ve bankanızı doldurmadan saklamanızı sağlar. Her karakterin kendi deposu vardır. **Profiller** ile setinizi, silahınızı ve bineğinizi depodan tek tuşla çekebilirsiniz.

## Depoyu açmak

* **Safe Alan**'dayken ya da guildinizin kiraladığı **köyde** **`.depo`** yazın. Köyde depoyu sadece köyü kiralayan guildin üyeleri kullanabilir (adaylar kullanamaz). Başka yerde depo açılmaz.
* Ölüyken depo kullanılamaz.
* Bankanızı hiç açmadıysanız önce bir bankacıdan bankanızı bir kez açın.
* `.depo` komutu saniyede en fazla bir kez kullanılabilir.

Depo menüsü şu durumlarda kendiliğinden kapanır (en geç 1 saniyede):

* Bir adım attığınızda ya da ışınlandığınızda,
* Safe alandan ya da köyünüzden çıktığınızda (köyün kirası biterse ya da guildden çıkarsanız da),
* Öldüğünüzde,
* Başka bir menü açıldığında.

Tekrar açmak için `.depo` yazmanız yeterlidir.

## Menü

| Bölge | İçerik                                                                                                                                                      |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sol   | Kategoriler; **Profiller** butonu; taşıdığınız ağırlık; ayrı saklanan özel eşya sayınız (en fazla 300); depodaki binek sayınız (en fazla 1000)              |
| Sağ   | Seçili kategorideki eşyalar: resim, ad, **Depoda** ve **Çanta+Banka** sayıları, **Yatır** / **Çek** butonları. Sayfa başına 8 satır, sağ üstte sayfa okları |
| Alt   | Çekilecek miktar kutusu, **Hedefleyerek Yatır**, **Bu Kategoriyi Yatır**, **Hepsini Yatır**, **Kapat**; en altta her sayfada **Profil Çek** satırı          |

Kategoride depoda da çantada da olmayan türler gri yazılır.

## Arama

Menünün sağ üstündeki kutuya yazıp **Ara**'ya basınca bütün kategorilerde (binekler dahil) arama yapılır. Sonuçlar tek listede çıkar, her satırda adın altında kategorisi yazar. Yatır, Çek ve profile ekleme kategorideki gibi çalışır.

* Kelimeler sırayla aranır: `katana 15` yazınca Katana of Vanquishing (+15) bulunur. Büyük/küçük harf fark etmez.
* En az 2, en fazla 20 harf yazılır. Türkçe harf kullanmayın (c, g, i, o, s, u yazın): `canta` yazınca Silah Çantası bulunur.
* Binek satırında **Aç**'a basınca o türün binekleri açılır, **Geri** aramaya döner. `binek` aratınca bütün binek türleri çıkar.
* **Aramayı Kapat**'a ya da bir kategoriye basınca arama kapanır. Menü kapanınca arama sıfırlanır.

## Kategoriler

| Kategori             | İçindekiler                                                                                                                                                                                                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Scrolllar            | Upgrade Scroll (+12, +15), Mage Scroll (Arch), Binek Res Scroll, Repair Scroll                                                                                                                                                                                            |
| Belgeler             | Devil, Dragon, Ranger ve Godness Set Deed; Binek Armor, Stat Full, Str ve Dex Deed; Deed of Storm                                                                                                                                                                         |
| Kutu ve Çantalar     | Belirsiz Sandık, Değerli Hazine Sandığı, Ender Hazine, Silah Çantası (+12, +15), Puzzle Parça Çantası, Random Egg                                                                                                                                                         |
| Malzemeler           | Magic Log, Maden Ingotu, Çimento, Honor Point, Hediye Bileti, Silver Coin, Rampage Balığı, Solo Dungeon Key, Party Statue, Coin Ball, Dungeon Lockpick, Critical Stone, zanaat malzemeleri (Lanetli Kemik, Daemon Kemiği, Wyrm Kalbi, Kara Kan) ve bazı etkinlik eşyaları |
| Warrior Setleri      | Godness ve Dragon set parçaları ve kalkanları                                                                                                                                                                                                                             |
| Warlock/Mage Setleri | Ranger ve Devil set parçaları                                                                                                                                                                                                                                             |
| Helm ve Kalkanlar    | Armorer Helm (Orc ve Bone), Shadow Hood, Kasa, zanaat maskeleri (Mask of Anubis, Face Mask, Druid Mask, Antler Mask, Llama Mask, Canavar Maskesi), Mage Shield                                                                                                            |
| Silahlar             | Bütün +15 (Vanquishing) silahlar                                                                                                                                                                                                                                          |
| Kritik Silahlar      | Critical Stone basılmış silahlar (Silahlar'ın hemen altındaki kırmızı satır; aşağıya bakın)                                                                                                                                                                               |
| Robeler ve Diğer     | High Mage Robe, Holy Robe, Perfect Robe, Notum Robe, smokin takımı (Silindir Şapka, Smokin Ceketi, Smokin Pantolonu)                                                                                                                                                      |
| Golemler             | Advanced Golem, Tinker Golem ve Steel Golem figürleri, küçültülmüş golemler                                                                                                                                                                                               |
| Binekler             | Küçültülmüş binek figürleri                                                                                                                                                                                                                                               |

Sadece depo menüsünde listelenen eşyalar depoya konabilir.

## Eşyalar nasıl saklanır?

**Sayılan eşyalar:** Scroll, belge, sandık, malzeme ve golem figürleri depoda sadece **adet** olarak tutulur. Yatırınca eşya silinir, çekince yenisi oluşturulur.

**Zırh, silah ve robeler:**

* **Değişmemiş** (yeni çıktığı haliyle aynı) zırh, silah ve robeler de sayılarak saklanır. Depodan **orijinal renginde** çıkar; üzerindeki boya kaybolur.
* **Özel** eşyalar (upgrade/absorb'lu, zehirli, şarjı kullanılmış, adı değiştirilmiş, tamirle en yüksek dayanıklılığı düşmüş, zanaatta üretilmiş ve imzalı) **olduğu gibi** saklanır ve aynen geri gelir. Menüde kendi türünün altında **sarı** satırda, dayanıklılığıyla görünür. Depoda en fazla **300** özel eşya olabilir.
* Depodan çekilen +15 silahlar tam dayanıklılıkla gelir. Critical Stone basılmış (kritikli) silahlar sayılmaz, olduğu gibi saklanır.
* **Kritik Silahlar:** Kritikli silahlar Silahlar kategorisinde değil, kendi **Kritik Silahlar** sayfasında durur. Her silah türü tek satırdır: depodaki ve çanta+bankanızdaki kritikli silah sayısı yazar. **Çek** yazdığınız sayıda silahı depodaki sırayla verir (seçim yapılmaz); **Yatır** çantanızdaki ve bankanızdaki o türden kritikli silahları koyar. Silahın durumuna depodan çıkardıktan sonra bakabilirsiniz. Aramaya silah adını, `kritik` ya da `bloodstone` yazınca kritik tür satırı listenin sonunda çıkar.
* Kritikli silahın **zehri** depoya girerken ve depodan çıkarken silinir.
* Oyuncu satıcısından (vendor) satın aldığınız eşyalar da depoya normal şekilde konur.

**Küçültülmüş golemler ve binek figürleri** statları, armoru, adı ve geliştirmesiyle olduğu gibi saklanır. Hiç geliştirilmemiş standart binekler ise sayı olarak tutulur (aşağıdaki **Binekler** bölümü).

## Depoya konamayanlar

| Durum                      | Açıklama                                                                                                                                                        |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hasarlı zırh/silah/robe    | Dayanıklılığı en yüksek değerinin altındaysa önce tamir ettirin.                                                                                                |
| Süreli eşya                | Süreli eşyalar konamaz.                                                                                                                                         |
| Değiştirilmiş sayılan eşya | Boyanmış, sigortalı/kaybolmaz yapılmış ya da özelliği değişmiş scroll, belge, sandık vb. konamaz.                                                               |
| Yanlış yerdeki eşya        | Sadece **çantanızdaki ve bankanızdaki** (ve içlerindeki kaplardaki) eşyalar yatırılır. Giyili, elinizdeki, takas penceresindeki ve yerdeki eşyalar yatırılamaz. |
| Listede olmayan eşya       | "Bu eşya depoya konamaz" uyarısı çıkar.                                                                                                                         |

## Yatırmak

| Buton                   | Ne yapar                                                                                                                      |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Satırdaki **Yatır**     | Çantanızdaki ve bankanızdaki o türün hepsini yatırır                                                                          |
| **Hedefleyerek Yatır**  | Seçtiğiniz eşyayı yatırır; her eşyadan sonra hedef imleci yeniden açılır. Bitirmek için ESC'ye basın ya da boş yere tıklayın. |
| **Bu Kategoriyi Yatır** | Açık kategorideki bütün eşyalarınızı yatırır                                                                                  |
| **Hepsini Yatır**       | Depoya konabilen bütün eşyalarınızı yatırır (binek figürleri ve silahlar hariç)                                               |

Toplu yatırmada bir tıklamada en fazla 100 eşya ya da yığın yatırılır; fazlası için tekrar basın.

**Hepsini Yatır** silahlarınızı almaz, böylece kullandığınız silahlar yanlışlıkla depoya gitmez. Silahları yatırmak için **Silahlar** kategorisindeyken **Bu Kategoriyi Yatır**'a basın ya da satırdaki **Yatır** / **Hedefleyerek Yatır**'ı kullanın. Silah çantaları Hepsini Yatır ile yine depoya gider.

Hazine kasasından **Hepsini Al** ile aldığınız **Hazine Ganimeti** çantasındaki eşyalar da **Hepsini Yatır** ile tek tıkla depoya gider. Depoya konamayan eşyalar (gold çekleri gibi) çantada kalır.

## Çekmek

1. Alttaki **Çekilecek miktar** kutusuna sayıyı yazın (1–99999; 0 ile başlayamaz).
2. Satırdaki **Çek**'e basın.

Çekme **ya hep ya hiç** çalışır. Şu durumlarda hiç eşya verilmez ve sebebi yazılır:

| Durum                | Sınır                                                                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Depoda o kadar yoksa | —                                                                                                                                                      |
| Tek seferlik sınır   | Yığılan eşyalar 60.000; sandık, çanta, zırh ve silah 50; golem 3; standart binek 100                                                                   |
| Çanta dolu           | Çantanızın ana bölümünde en fazla 200 eşya olabilir; yığılmayan eşyalar tek tek yer kaplar                                                             |
| Ağırlık              | Çekilen eşyalar taşıyabileceğiniz ağırlığı aşamaz. Menüde "Taşıdığınız ağırlık: X / Y taş" yazar. Sığmazsa en fazla kaç adet çekebileceğiniz söylenir. |

Çekilen eşyalar **çantanıza** gelir. Özel (sarı) eşyalar satırdaki **Çek** ile tek tek çekilir.

## Binekler

Animal Deed ile küçültülmüş binek figürlerinizi bu bölümde saklayabilirsiniz (süreli figürler hariç).

* **Tür listesi:** Her binek türü bir satırdır (depodaki ve çanta+bankadaki adet). **Aç** o türdeki figürleri listeler, **Yatır** çanta ve bankadaki o türün hepsini koyar.
* **Figür listesi:** Her figür STR/DEX, armor ve geliştirme seviyesiyle görünür. **Çek** figürü çantanıza verir. Başlıktaki **Geri** tür listesine döner.
* **Standart binekler:** Fire Steed, Silver Steed, Silvercorn, Wolf, Manticore ve Frenzied Ostard'ın hiç değişmemiş (statı, adı ve görünümü ilk hâlindeki) figürleri tek tek listelenmez, **"Standart: N adet"** satırında sayı olarak durur. Alttaki kutuya sayı yazıp **Çek**'e basınca o kadar figür çantanıza gelir (tek seferde en fazla 100). Çantanızda yer ya da ağırlık sınırı yetmezse sığdığı kadarı verilir.
* Geliştirilmiş ya da değiştirilmiş figürler eskisi gibi tek tek, kendi satırında durur.
* Depoda en fazla **1000** binek figürü olabilir; standart binekler de bu sayıya dahildir.
* **Hepsini Yatır** binekleri (ve silahları) almaz; binekler için Binekler bölümündeyken **Bu Kategoriyi Yatır** ya da satırdaki **Yatır**'ı kullanın.

{% hint style="warning" %}
Çantanızda 3'ten fazla figür varken binek ya da golem çıkaramazsınız. Figür çektikten sonra fazlasını depoya ya da bankaya koyun.
{% endhint %}

## Profiller

Profil, depodan tek tuşla çekeceğiniz kayıtlı bir eşya listesidir: örneğin bir set, bir silah, birkaç scroll ve bir binek. Öldükten sonra safe alana gelip `.depo` yazın, en alttaki **Profil Çek** satırından profilinize basın; eşyalarınız ve bineğiniz çantanıza gelir.

Her karakterin **3 profili** vardır.

### Profil kurmak

1. Soldaki **Profiller** butonuna basın, üstten profili seçin (Profil 1, 2 ya da 3).
2. **Eşya Ekle**'ye basın. Kategorilerdeki satırlarda **Yatır** / **Çek** yerine **Ekle** çıkar.
3. Eklemek istediğiniz satırdaki **Ekle**'ye basın:
   * Set parçası, silah, scroll gibi eşyalarda alttaki kutuya yazdığınız sayı **adet** olarak eklenir. Aynı eşyayı tekrar eklerseniz adedi güncellenir.
   * Sarı satırdaki özel (upgrade/absorb'lu) eşyalarda eşyanın **kendisi** eklenir.
   * Binek için **Binekler** bölümünde türü **Aç**ın ve bineğin satırındaki **Ekle**'ye basın (standart binek satırı da eklenebilir). Her profilde bir binek olur; yeni eklediğiniz eskisinin yerine geçer.
4. Bitince alttaki **Eklemeyi Bitir**'e basın.

Profil sayfasında her satırın profildeki adedi ve depodaki durumu görünür (**Yok** = depoda kalmamış). **Sil** satırı profilden çıkarır; **Profili Temizle** (5 saniye içinde iki kez basın) bütün profili siler. Depodaki eşyalarınız bunlardan etkilenmez. Bir profilde en fazla 20 satır olabilir.

### Profil çekmek

Menünün en altındaki **Profil Çek** satırı her sayfada görünür; parantezde profildeki satır sayısı yazar.

* Eşyalar ve binek figürü **çantanıza** gelir. Eşyaları kendiniz giyersiniz, bineği figüre çift tıklayarak çıkarırsınız.
* Üzerinizde ya da çantanızda zaten olan kadarı verilmez. Örneğin profilde 10 Repair Scroll varsa ve çantanızda 4 tane duruyorsa 6 tane verilir. Aynı türden figür çantanızdaysa ya da o bineğe biniyorsanız binek verilmez.
* Eklediğiniz binek figürü depoda yoksa (çıkarıp kullandıysanız) depodaki aynı türden **en yüksek STR'li** figür verilir.
* Depoda kalmamış eşyalar "Depoda yok" diye yazılır, diğerleri yine verilir.
* Çantanızda yer yoksa ya da ağırlık taşıma sınırınızı aşıyorsa **hiçbir şey verilmez**; önce çantanızda yer açın.

{% hint style="info" %}
Profil sadece bir listedir; eşyaları depodan çeker. Profildeki eşyaların depoda bulunması gerekir. Depodaki adetleri profil sayfasında görebilirsiniz.
{% endhint %}

## Bekleme süreleri

| İşlem                           | Bekleme                                   |
| ------------------------------- | ----------------------------------------- |
| İki yatırma işlemi arası        | 0,4 saniye                                |
| İki çekme işlemi arası          | 3 saniye                                  |
| Profil Çek                      | 3 saniye (çekme ile aynı)                 |
| Kategori ya da sayfa değiştirme | 1 saniye ("Bu kadar hızlı yapamazsınız.") |
| `.depo` komutu                  | 1 saniye                                  |

## Listeden çıkarılan eşyalar

Oil Cloth, Pouch Trapped ve Bandage artık depoya konamaz. Bunlardan depoda kalanlar depoyu açtığınızda **bankanıza** geri konur ve size bilgi verilir.

{% hint style="info" %}
Depodaki eşyalar bankanızdaki eşyalar gibi kalıcıdır; karakterle birlikte saklanır. Boyalı zırh ve silahlarınızın rengini korumak istiyorsanız onları depoya koymayın; değişmemiş zırhlar depodan orijinal renginde çıkar.
{% endhint %}
