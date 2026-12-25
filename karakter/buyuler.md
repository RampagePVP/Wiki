# Büyüler

Rampage PvP'de büyülerin çoğu klasik UO gibi çalışır ama PvP için önemli değişiklikler var: bazı büyüler kapalı, bazılarının hasarı sunucuya özel ayarlanmış, teleport'un özel kuralları var.

## Genel kurallar

* **Büyü yaparken hasar alırsan büyün bozulur.**
* Hasar almadığın sürece büyüler neredeyse hiç boşa gitmez (fizzle). Büyülerin çoğu için Magery 30 yeterlidir.
* Büyüye başlarken elinde büyü kitabı varsa sol elin boşaltılır; değilse elindeki silah ve kalkan çıkarılır. Staff of Mage ve büyü asası türü silahlar elinde kalır.
* Safe alandaki (koruma alanındaki) bir oyuncuya saldırı büyüsü atılamaz. Duvar ve alan büyüleri (Wall of Stone, Fire Field, Poison Field, Paralyze Field, Energy Field) safe alana, evlerin 10 kare, moongate'lerin 7 kare ve dispeller'ların 9 kare çevresine atılamaz.
* Bandaj kullanırken 3 saniye büyü atamazsın; bandajla birini dirilttikten sonra da kısa bir süre büyü atamazsın.
* Order ve Chaos guildlerinin üyeleri başka guildlerin üyelerine; Tarafsız guild üyeleri ve guildsiz oyuncular da Order/Chaos guild üyelerine **Heal, Greater Heal, Cure, Arch Cure ve Resurrection** atamaz (bkz. **Guild** sayfası, "Order / Chaos yardım engeli"). Takım Turnuvası'nda aynı takımdaki oyuncular bu engele takılmaz.
* Oyuncunun başlattığı bazı büyüler kapalıdır ("Kapali."):

| Kapalı büyüler                                                                                                                                                                                                                            |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cunning, Magic Trap, Magic Untrap, Magic Lock, Telekinesis, Unlock, Curse, Mana Drain, Recall, Blade Spirits, Incognito, Explosion, Mass Curse, Gate Travel, Mana Vampire, Polymorph, Summon Daemon, Air / Earth / Fire / Water Elemental |

## Saldırı büyüleri

| Büyü            | Mana | Magery | Büyü süresi   |
| --------------- | ---- | ------ | ------------- |
| Magic Arrow     | 3    | 20     | 0,5 sn        |
| Harm            | 6    | 20     | 1,1 sn        |
| Fireball        | 6    | 30     | 2,0 sn        |
| Lightning       | 11   | 30     | 2,0 sn        |
| Mind Blast      | 35   | 30     | 3,7 sn        |
| Energy Bolt     | 25   | 30     | 2,8 sn        |
| Flamestrike     | 40   | 30     | 3,5 sn        |
| Chain Lightning | 60   | 30     | 4,5 sn (alan) |
| Earthquake      | 50   | 20     | 4,0 sn (alan) |

* Harm atarken büyü vurana kadar yürüyemezsin; vurduğu anda yürüyebilirsin.
* Earthquake atarken büyü bitene kadar yürüyemezsin.
* Fireball ve Energy Bolt'un hasarı sunucuya özel sabit bir aralıktadır.
* Mind Blast'ın oyunculara hasarı hedefin DEX'inin INT'inden ne kadar yüksek olduğuna bağlıdır: warrior'lara karşı güçlüdür, INT'i DEX'inden düşük olmayana (mage gibi) hiç vurmaz. Hiçbir set ya da robe Mind Blast hasarını azaltmaz.
* Magic Arrow, armoru çok düşük ve 1. sayfa koruması olmayan hedefe biraz daha fazla vurur.
* Saldırı büyülerinin hasarından, hedefin büyü koruması kadar düşülür (bkz. **Kalkan ve Savunma**).
* Mage robesi giyen mage'ler Flamestrike, Energy Bolt, Lightning, Fireball ve Harm'a ekstra hasar ekler (bkz. **Robeler**).
* Mind Blast'ı Notum Robe şarjı tamamen engeller; Percheron binicileri Mind Blast'tan etkilenmez.
* Arctic Bear binicisinin Fireball'u zaman zaman daha sert vurur (`* Arctic Power *`).

## Özel davranışları olan büyüler

| Büyü                             | Bu sunucuda                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Poison**                       | Kendine atılamaz. Oyuncuya atıldığında hedefin yaptığı işlemi (büyüsünü) bozar. Yeni zehir mevcut zehirden güçlüyse hedefin paralizi, paralyze field etkisi ve halüsinasyonu kalkar. 4 kareden uzaktan atılan Poison daha zayıftır. Büyü süresi 2 sn; ilk 1,4 sn yürüyemezsin.                                                                                                                                                                                               |
| **Clumsy**                       | Hedef büyü yapıyorsa büyüsünü bozar (High Mage Robe ve Holy Robe giyenler hariç).                                                                                                                                                                                                                                                                                                                                                                                            |
| **Paralyze**                     | Hedef büyü yapıyorsa büyüsünü bozar. Çantasında **Pouch Trapped** olan oyuncuya Paralyze ve Paralyze Field işlemez; bir pouch patlar ("Tp Patlatir"). Hedefte Magic Reflection açıksa önce reflect harcanır ve Paralyze atana geri döner; pouch patlamaz.                                                                                                                                                                                                                    |
| **Magic Reflection** (Jux Sanct) | **Magic Arrow** ve **Paralyze** da reflect'e takılır: reflect harcanır, büyü atana geri döner. Başkasının **Fire Field**, **Paralyze Field** ya da **Poison Field** alanına girdiğinde reflect harcanır ve seni o temasta korur ("Magic Reflection alan büyüsünü engelledi ve harcandı"); alan büyüyü atana geri gitmez. Sonraki temaslarda Paralyze Field'a karşı Pouch Trapped korur, o da yoksa etkilenirsin. Reflect bir büyüyü geri gönderdiğinde buff ikonu da kalkar. |
| **Wall of Stone**                | Duvar, ejder desenli **RAMPAGE** yazısı şeklinde çıkar. Duvar karakterin durduğu kareyi atlar.                                                                                                                                                                                                                                                                                                                                                                               |
| **Fire Field**                   | Başkasının Fire Field'ının üstünden geçen invisible ya da hidden oyuncunun gizliliği bozulur ("Gizliliğiniz bozuldu."). Kendi alanınız sizi açmaz.                                                                                                                                                                                                                                                                                                                           |
| **Cure**                         | Çok güçlü zehirlerde (zehirli silah gibi) çoğunlukla tutmaz. Böyle zehirde Greater Cure potion ya da bandaj kullan. Büyü süresi 1,2 sn; ilk 1 sn yürüyemezsin.                                                                                                                                                                                                                                                                                                               |
| **Heal / Greater Heal**          | Sen zehirliyken atılamaz. Greater Heal zehirli hedefe de atılamaz.                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Agility, Strength, Bless**     | Üst üste binmez; yenisi atılınca eski Agility etkisi silinir.                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Protection / Reactive Armor**  | 250 saniye sürer; Reactive Armor sınırlı sayıda silah isabetinden sonra da biter. PvP'de Magery 20+ olanlara ek koruma verir (bkz. **Kalkan ve Savunma**).                                                                                                                                                                                                                                                                                                                   |
| **Invisibility**                 | NPC'lere ve bineklere atılamaz.                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Dispel**                       | Her zaman 20 mana harcar. Frozier binicisine atılamaz.                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Mark**                         | Sadece Rune Marker üzerine atılır. Mana ve Magery gerekmez; set ve silah giyerken de atılabilir, silahınız elinizden çıkmaz (içinde Mark olan büyü kitabı gerekir). İşaretlenen rune her zaman tam güçtedir. Bazı korunan alanlarda çalışmaz.                                                                                                                                                                                                                                |
| **Resurrection**                 | Sadece oyunculara, stuck kullanmamış olanlara atılır.                                                                                                                                                                                                                                                                                                                                                                                                                        |

## Teleport (Rel Por)

* Mana 9, Magery 30, büyü süresi 1,2 sn.
* Işınlanacağın yer bulunduğun yerden en fazla 5 birim yüksekte olabilir; hedef en fazla 14 kare uzakta olmalı.
* **Oyuncuların üstüne teleport olunamaz.** Bu kural herkes için geçerlidir; Manticore'a binmiş olsan da oyuncuya ışınlanamazsın.
* **Hayvanlara, bineklere ve korunan canavarlara** teleport olmak için **Manticore**'a binmiş olman gerekir.
* PvP turnuvası ve Takım Turnuvası arenalarında Rel Por arenanın içinde atılabilir; arenanın dışına, başka bir arenaya ya da dışarıdan arenaya ışınlanılamaz ("Arena sınırından Rel Por ile geçilemez.").

## Mage silahları: Tessen ve Staff of Mage

İkisini de sadece **mage** kullanabilir: Magery, Meditation ve Evaluating Intelligence 99.1 üstü, bütün savaş yetenekleri 20 altı olmalı. İkisi de **50 şarjla** gelir; tıklayınca kalan şarj görünür. Özellikleri **sadece Manticore'a binmişken** çalışır.

### Tessen: Rüzgâr Savuruşu

* Tessen elindeyken üstüne **çift tıklayıp** bir oyuncu seçersin; oyuncu senden uzağa **3 kare** geri savrulur. Arkasında duvar ya da engel varsa orada durur.
* Hedef en fazla **3 kare** uzakta ve görüş alanında olmalı.
* Her kullanımda 1 şarj gider; **20 saniyede bir** kullanılabilir. Şarj bitince Tessen silinir.
* Safe alanda ve safe alandaki oyunculara kullanılamaz.
* Boyanabilir.

### Staff of Mage

* **Koruma Delme:** Elinde şarjlı Staff of Mage varken attığın **Flamestrike, Lightning ve Energy Bolt**, hedefin büyü korumasının (robe, binek, Warlock Robe koruması) bir kısmını deler.
* Bu üç büyüden hedefe ulaşan **her biri 1 şarj** harcar. Bozulan ya da iptal olan büyü şarj harcamaz.
* **Mana Tasarrufu:** Elinde şarjlı Staff of Mage varken bütün büyülerin daha az mana harcar. Bu özellik şarj harcamaz.
* Boyanabilir.
* Şarj bitince Staff of Mage silinir.
