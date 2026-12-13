# Setler

Setler armor vermenin yanında PvP'de oyunculardan aldığın silah hasarını azaltır. Her sınıfın kendi set sıralaması vardır; set bonusu için setin ana parçalarının hepsini aynı anda giymen gerekir.

## Set listesi

| Set            | Sınıf          | Ana parçalar                                                | Giyme şartı                                       |
| -------------- | -------------- | ----------------------------------------------------------- | ------------------------------------------------- |
| **Godness**    | Warrior        | Breastplate, Gauntlets, Helm, Leggings, Sleeves, Gorget (6) | Warrior (Tactics \~100, Magery ve Meditation \~0) |
| **Dragon**     | Warrior        | Breastplate, Gauntlets, Helm, Leggings, Sleeves, Gorget (6) | Warrior                                           |
| **Ranger**     | Warlock / Mage | Sleeves, Gloves, Gorget, Leggings, Tunic (5)                | Magery 40 üstü                                    |
| **Devil Özel** | Warlock / Mage | Sleeves, Gloves, Gorget, Leggings, Tunic (5)                | Magery 40 üstü                                    |

* Godness ve Dragon setinin kalkanı (Godness Shield, Dragon Shield) set bonusu için gerekmez ama setle birlikte gelir.
* Set tamamlanınca karakterinin üstünde `* Godness Power *`, `* Dragon Power *`, `* Ranger Power *` ya da `* Devil Power *` yazar.
* Set belgeleri (Set Deed) çantanda çift tıklanınca parçalar doğrudan üstüne giydirilir.

## Set görünümleri

* **Godness:** `.godness` yazın ya da giyili bir Godness parçasına çift tıklayın. Beş görünümden birini seçersiniz: **Fire, Earth, Cindermaw, Eski Godness** ve **Blackrock**. Ücretsizdir ve istediğiniz zaman değiştirebilirsiniz; sadece görünüm değişir. Blackrock'ta boyanmamış parçalar Blackrock rengini alır, başka görünüme geçince renk geri alınır. Kendi boyadığınız parçalar rengini korur.
* **Dragon:** Dragon seti Bloodrock görünümündedir. Giyili bir Dragon parçasına çift tıklayınca kafalık menüsü açılır. Dragon Helm için **Plate Helm, Closed Helm, Helmet, Bascinet, Nose Helm** ya da **Chainmail Coif** görünümünü seçersiniz. Ücretsizdir; seçiminiz sonradan giydiğiniz Dragon Helm'e de uygulanır.

## Setlerin sıralaması

Her sınıfta setler en güçlüden en zayıfa şöyle sıralanır:

| Sınıf          | En güçlü | Giriş      |
| -------------- | -------- | ---------- |
| Warrior        | Godness  | Dragon     |
| Warlock / Mage | Ranger   | Devil Özel |

Setler birbirinin karşılığıdır: **Ranger ↔ Godness**, **Devil Özel ↔ Dragon**. Giriş setlerinin belgeleri (Devil Set Deed, Dragon Set Deed) safe alandaki **Armor Stone**'dan gold ile alınır.

{% hint style="info" %}
Warlock ve mage setleri tek başına karşılığı olan warrior setinden daha az korur, çünkü warlock ve mage'ler **Protection** ve **Reactive Armor** büyüleriyle ek koruma alır. İki büyüsü de açık bir warlock/mage, karşılığı olan kalkansız warrior'dan daha az hasar alabilir. Büyüsüz bir warlock/mage ise belirgin şekilde daha fazla hasar alır; Reactive Armor birkaç vuruşta bittiği için büyülerini yenilemek önemlidir.
{% endhint %}

## Set bonusları

| Set        | Ek özellik                                                                               |
| ---------- | ---------------------------------------------------------------------------------------- |
| Godness    | Bütün parçalar giyiliyken STR bonusu.                                                    |
| Dragon     | **Dragon Shield** zaman zaman gelen hasarın tamamını engeller ("Damage Absorb Edildi!"). |
| Ranger     | —                                                                                        |
| Devil Özel | —                                                                                        |

{% hint style="info" %}
**Setler büyülere karşı koruma vermez.** Godness ve Dragon setinin saldırı büyüsü ve Mind Blast koruması, Ranger setinin Lightning bağışıklığı kaldırıldı. Set giyen oyuncu saldırı büyülerine karşı yalnızca **Magic Resistance** yeteneğiyle korunur; warrior için ek büyü koruması geliştirilmiş guild bineğinden gelir. Ayrıntılar **Kalkan ve Savunma** sayfasında.
{% endhint %}

## PvP hasar indirimi nasıl çalışır?

Bir oyuncu sana sunucu silahlarıyla (`+9`, `+12`, `+15` vb.) vurduğunda vuruşun hasarından bir **oran** düşülür.

* Sahip olduğun seçenekler (set, setsiz armor, Armored Steed) arasından **en iyi koruyan** uygulanır. Set giyen oyuncu hiçbir zaman setsiz halinden kötü durumda kalmaz.
* İndirim oransal olduğu için hızlı ve yavaş silahlar her sete karşı aynı ölçüde etkilenir.
* Warlock ve mage'ler (Magery 20 ve üstü) üzerlerindeki **Protection** büyüsüyle bu indirimin üstüne ek koruma alır; **Reactive Armor** ise bitene kadar bazı vuruşların büyük kısmını emer. İki büyü birlikte tek büyüden daha fazla korur. Warrior bir wand ya da upgrade sonucu bu büyüleri alsa bile ek korumayı almaz.
* Bu indirim sadece **oyuncuların silah vuruşlarına** karşıdır. Canavar vuruşlarında ve büyülerde kullanılmaz.
* Kalkanlı oyuncular buna ek olarak **Parry Blow** ile her vuruşta biraz daha hasar emer (bkz. **Kalkan ve Savunma**).

## Setsiz oyuncular

Set bonusu olmayan oyuncunun koruması toplam armoruna (AC) göre belirlenir: armor arttıkça aldığın hasar azalır. Warlock ve mage'lerin setsiz koruması warrior'lardan biraz düşüktür (büyü bonusu bunu kapatır).

{% hint style="warning" %}
Armoru **20 ve altında** olan oyuncu vuruşlardan **normalden fazla** hasar alır. Set giymeyen mage'ler için bu ceza daha hafiftir ama yine de en azından robe dışında bir şeyler giymek ciddi fark yaratır.
{% endhint %}

## Armored Steed ve geliştirilmiş guild bineği

**Armored Steed**'e binmek armor verir ve armora göre ayrı bir koruma hesabı kullanır; armoru yüksek oyuncuda bu koruma güçlüdür. Yine setin, setsiz armorun ve binek korumasından en iyisi uygulanır; warlock/mage'in büyü bonusu bunun üstüne eklenir.

## Diğer zırhlar

| Zırh           | Parçalar  | Not                                        |
| -------------- | --------- | ------------------------------------------ |
| Armorer Helm's | Tek parça | Sadece Warlock ve Mage (Magery 99.1 üstü). |

Robeler ve sınıfa özel kalkanlar için **Robeler** ve **Kalkan ve Savunma** sayfalarına bakın.
