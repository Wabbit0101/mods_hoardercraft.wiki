As of: mc1.12.2-4.0b7 (Sep-2018)

## Table of Contents
 * [Albino Melons](#albino-melons)
 * [Wild Pinkly Potatoes](#wild-potatoes)
 * [Albino Pods](#albino-pods)
 * [Toxic Crops](#toxic-crops)
 * [Tainted Souls Wart](#tainted-souls-wart)

## Albino Melons
Albino Melon plants are an uncommon seedling generated when you apply [Pinkly Poo][pinkly_poo_link] to a dirt or grass area. Albino melon plants grow like and appear similar to regular melon plants, except their stems and melons have no color and when you harvest the melon it produces 2-4 Rainbow Slices rather than regular melon slices.

To obtain the seed of an albino melon plant for farming, you MUST allow the original seedling to mature fully _and_ produce at least one melon; otherwise, breaking the plant just destroys it with no seed dropped. Bonemeal has no effect on albino melon plants and you cannot silk-touch harvest the melon blocks. Harvesting albino melons with a Fortune III enchanted tool makes a significant difference in drop quantity and quality.

![Albino Melon Seedling][albino_melon_seedling]  ![Albino Melon Garden][albino_melon_garden]

(On Left) Melon seedling found after spaming a grass area with pinkly poo. (On Right) An albino melon farm.

**TIP:** Because of their lack of color, the generated seedlings can be very difficult to spot in their early growth stages. However, the seedlings emit bright light during this stage. Just check the area where you've applied the fertilizer as it gets dark; any block that is now hosting a melon seedling will be lit and easy to spot. Plant a marker near the seedling so you don't accidentally destroy it before it's grown enough to be clearly visible.

#### Rainbow Slices
Rainbow slices are the edible fruit drops of an albino melon plant. Every slice restores 5 hunger points(![][_5pts]) immediately, has a very high saturation value, and a 2 min saturation buff (which restores even more hunger and health). There are several types of rainbow slices as indicated by their different colors. When eaten, some types have additional beneficial effects such as instant health, regeneration, or good luck. These special slices are always edible and their bonus effect is shown in their tooltips. Note that a bonus effect's duration depends on the type of the effect; the duration can also vary based on what potions are in effect when a player eats the rainbow slice.

![Dropped Rainbow Slices][rainbow_slices_sample]  ![Regeneration Slice][rainbow_tooltip_1]

Some rainbow slices have a special "(++)" marker next to their names; these are **amplifier slices**-- when consumed, they will increase the strength of an _active potion of the same type_ by one level to a max of level IV. While most amplifiers work against a single effect, there is a generic amplifier slice named the "**PowerUp!**" slice. When consumed this slice boosts the strength of _every effect_ by one level, up to a maximum of level V each.

**TIP:** You should harvest the melons with a tool that has at least a Fortune II enchant to have a good chance of getting special amplifier slices. Fortune also increases the number of slices dropped per harvest so it's worth getting on your harvesting tool as melon plants have a limited lifetime and cannot be silk-touched.

##### Brewing a Rainbow...
You can convert many enhanced rainbow slices into their equivalent potions. Just put the rainbow slice into your brewing stand with some prepared Awkward potion. Plain rainbow slices will always brew into simple saturation potions. To disable the brewing feature, set the `rainbow_slice_brewing` config option to `false`.

![Brewing Rainbow-Sourced potions][brewing_rainbow_potion]

##### Playing the Lottery...
There is one particular rainbow slice that you should be a little cautious about consuming: it is the sparkly multi-colored slice with the "**Suspicious Brew...**" effect. Suspicious slices do not have a fixed standard potion or other buff associated with them. Instead, when you eat them they will give you a random effect from the set defined by the `lottery_potions_types` config option. By default the lottery set includes some positive effects from the Vanilla Food Pantry, Rustic, PotionCore, and Cyclic Magic mods. You can alter this list to include other mod potions including negative effects, or just empty the list to disable the lottery feature entirely.

#### Plant Longevity - Limited Lifespan
Albino Melon plants have a limited lifespan. When planted on dirt, regular farmland, or compost blocks, each plant typically produces between 5-10 harvests before it dies. On rare occasions you can get up to 18 melons per plant. There is one way to extend an albino melon's life indefinitely-- use [Blessed Earth][blessed_earth_link] as its growth medium instead of dirt or compost. The blessed earth will perpetually replenish the melon stems and they will produce melon harvests as long as the underlying blessed earth is present and viable.

**[^Back To Top^](#)**

## Wild Potatoes
[Wild Potato plants][farming_wildpotatoes_link] are a random seedling generated when you apply [Pinkly Poo][pinkly_poo_link] to a [Dirty Dirt][farming_dirtydirty_link] area _with a water source nearby_. All wild potatoes are more nutritious and hardy than standard potatoes and they come in a variety of sub-types natural to different biomes. Some wild potatoes provide unique extracts you need to craft or farm other mod items. Most wild potatoes are unsafe for direct consumption raw as they can be poisonous; you'll need to prepare these potatoes with some [Edible Clay][edible_clay_link] before eating them.

Please note that in the table descriptions "generating" refers to the generation rate for farm-planted wild potato crops. Wild potatoes are not part of normal Minecraft biome generation and you must use Pinkly Poo to obtain your original plantlings.

| Icon | Name | Natural Biome | Description |
|:---:|:---|:---|:---|
|![][icon_wild_potato_2]| Wild Gold Potato | Temperate Forests | An uncommon wild potato generating 15% of the time in its natural biomes. No special properties at this time; keep them as that will change in a future update. |
|![][icon_wild_potato_3]| Wild Blue Potato | Extreme Hills, Cold Taiga, Mushroom | An uncommon wild potato generating 20% of the time in cold mountainous or mushroom biomes and 2% of time in other biomes. Only natural source of Altitude Dust. |
|![][icon_wild_potato_4]| Wild Red Potato | Jungles, Swamps | The rarest wild potato, generating 10% of the time in its natural biomes and 2% of time in other biomes. Only natural source of [Fecundity Dust][fecundity_dust_link], the super fertilizer enhancer. |
|![][icon_wild_potato_1]| Wild Potato (Poison) | All of the above biomes | The most prolific and common wild potato. Poisonous; should be prepared with [Edible Clay][edible_clay_link] for roasting. Excellent replacement for standard potatoes in recipes using `foodPotato`. Use to create Wilder Potato Mash and [SunFrost Dried Potatoes][sunfrost_potatoes_link] for Miner's Stew. |

Farming wild potatoes effectively takes a little planning but you'll want to setup one or two [Wild Potato Farms][farming_wildpotatoes_link] as soon as possible to build up your stocks of the rarer most valuable potatoes.

**[^Back To Top^](#)**

## Albino Pods
Albino Pods are found growing under the bark knots of normal [Beanstalks][beanstalk_desc]. Beanstalks are the only natural source for these pods and you cannot farm them by other means. When harvested, albino pods drop Rainbow Seeds and very rarely, they will reveal a hidden Lost Bean. A single pod will drop one rainbow seed typically, but if you harvest the pod with at least a Fortune III enchanted axe you have a good chance of getting more seeds.

![Albino Pods on Beantalk][albino_pods_on_beanstalk] Beanstalk Albino Pod...harvest for rainbow seeds.

#### Rainbow Seeds
Rainbow Seeds are dropped by the Albino Pods found growing on normal [Beanstalks][beanstalk_desc]. However, you don't need Albino Pods to obtain rainbow seeds; pods are just an abundant source for them. You can also produce rainbow seeds from [Albino Melon seeds](#albino-melons), [Fecundity Dust][fecundity_dust_link], and Vermicake using the following craft recipe:

![Rainbow Seeds Recipe][rainbow_seeds_crafting] ![][rainbow_seeds_label]

Use rainbow seeds to plant a tilled area up to **5x5** with a random assortment of crops or fungi (use a mycelium patch instead of tilled earth to get mushrooms). The choice of crops and fungi is not biome-dependent but does depend on the set of crop-supplying mods present. PinklySheep relies on Vanilla Food Pantry mod integration to automatically support Harvestcraft, Natura, and Plant Mega Pack crops and plants if those mods are active. Other mods or modpack makers can register other crops using one of the [Green Litter Registry][green_litter_registry_link] lists.

**[^Back To Top^](#)**

## Toxic Crops
Toxic crops result when you apply some form of poison or infestation to a regular crop such as potatoes or carrots. In general you do not want to eat any of these crops. When harvested, a toxic crop will produce its own custom drop and usually enough toxic seeds or replant tubers for some level of reproduction via farming. By default, the initial way to obtain toxic crops is to spam a field of regular crops with [Sludge Renew! anti-fertilizer][sludge_renew_link]; however, the mod also has a config option to install a set of easy crafting recipes for these crops so you have a way to obtain them in large quantities; see `quick_crafting`.

#### ![][icon_toxic_carrot] Stunted Carrots
Toxic version of a regular carrot. When harvested drops multiple stunted carrots so is easily reproduced via farming once you've created one or two carrots from direct poisoning. These carrots are an easy, abundant source of potion ingredients for tipped arrows and soaked squishy ammo. Brew stunted carrots to create potions of weakness from water or potions of harming from awkward potion. Stunted carrots also have the modifier effects of fermented spider eye on other potions. 

Under normal circumstances you should not eat these carrots; however, you can eat a stunted carrot if you have at least four(4) potion buffs in effect. A buff is is a _positive_ potion effect like strength or speed. Combining that many buffs with a stunted carrot will trigger ["The Crazies"][pg_potions] potion overload debuff which can actually improve the effectiveness of certain weapons like the Drunken Crystal sword and the Slurried Slicer.

#### ![][icon_blighted_seeds] Blighted Wheat
Toxic version of regular wheat. Difficult to reproduce via farming due to typical infestation of blight grubs which afflicts the host plant preventing it from maturing properly. When harvested, drops Blighted Seeds very rarely but occasionally will drop one or two juicy Blight Grubs if its been really infested. Blight grubs are an excellent nutrition source and fish trap bait especially for salmon. You can create large amounts of blighted wheat quickly by poisoning a field of regular wheat directly.

![Garden of Toxic Crops][farming_toxic_crops] You can grow toxic crops on farmland like other crops.

#### ![][icon_toxic_potato] Toxic Potatoes
Toxic version of a regular potato. When harvested will drop a poisonous potato and most times a toxic potato replant tuber so you can use a toxic potato farm as a reliable source of poisoned potatoes which are required to make the drying agent used to create food powders and wild potato enzyme powders. A toxic potato farm will be difficult to sustain solely on replant tubers as they are dropped only ~80% of the time. The best way to create large amounts of toxic potatoes is to poison a field of regular potatoes directly. Brew toxic potatoes to create potions of poison from water or awkward potion.

#### Oozy Beets (in development)
Toxic version of regular beet root plants. 

**[^Back To Top^](#)**

## Tainted Souls Wart
Tainted Souls Wart grows spontaneously from very slurry-saturated soul sand blocks called Darkened Soul Sand sludge. Harvesting aged darkened soul sand for warts is a little dangerous, but if you can obtain at least one wart, you can create your own farm with any darkened soul sand that is slurry-soaked but not too toxic; read [Farming Tainted Souls Warts][souls_wart_farming_link] to learn how to do this safely.

![Farming Souls Wart][farming_souls_wart]

#### Main Uses
 * To craft Darkened Eyes to create Impressed Bones from "mob thwacking"
 * To farm Tainted Souls to repair a [Grim Reaper sword][grim_reaper_sword], for villager breeding, or as a source of experience
 * To brew Harming and Withering potions for tipped arrows, [soaked squishy ammo][squishy_ammo_link], or a [Thirsty Crystal Sword][thirsty_sword_link]


**[^Back To Top^](#)**

[beanstalk_desc]: PnK-Beanstalk-Overview
[pg_potions]: PnK-Potions
[pinkly_poo_link]: PnK-Fertilizers#pinkly-poo-of-rainbow-awesomeness
[fecundity_dust_link]: PnK-Fertilizers#fecundity-dust
[farming_wildpotatoes_link]: PnK-Farming-WildPotatoes
[farming_dirtydirty_link]: PnK-Farming-WildPotatoes#farming-dirty-dirt
[sunfrost_potatoes_link]: PnK-Farming-WildPotatoes#sunfrost-dried-potatoes
[sludge_renew_link]: PnK-Fertilizers#sludge-renew-
[edible_clay_link]: PnK-Curatives#edible-clay
[souls_wart_farming_link]: PnK-SoulsWart
[green_litter_registry_link]: PnK-GreenWaste
[blessed_earth_link]: PnK-AlbinoMycelium#blessed-earth
[squishy_ammo_link]: PnK-Squishies-Slingshot
[thirsty_sword_link]: PnK-Thirsty-Crystal-Sword
[grim_reaper_sword]: PnK-Grim-Reaper-Sword

[albino_pods_on_beanstalk]: images/PnK/beanstalk/pnk_beanstalk_albino_pods_3.png
[albino_melon_seedling]: images/PnK/farming/pnk_albino_melon_seedling_2.png
[albino_melon_garden]: images/PnK/farming/pnk_albino_melon_garden.png
[rainbow_slices_sample]: images/PnK/farming/rainbow_melonslices_example_2.png
[rainbow_tooltip_1]: images/PnK/farming/pnk_rainbow_slice_tooltip_1.png
[rainbow_tooltip_2]: images/PnK/farming/pnk_rainbow_slice_tooltip_2.png
[rainbow_seeds_crafting]: images/PnK/farming/pnk_crafting_rainbow_seeds.png
[rainbow_seeds_label]: images/PnK/farming/pnk_label_rainbow_seeds.png
[brewing_rainbow_potion]: images/PnK/brewing/pnk_brewing_rainbow_slice_potion.png

[farming_souls_wart]: images/PnK/farming/pnk_farming_souls_wart_1c.png
[farming_toxic_crops]: images/PnK/farming/pnk_toxic_crops_garden_small.png

[icon_wild_potato_1]: images/PnK/farming/icon_wildpotato.png
[icon_wild_potato_2]: images/PnK/farming/icon_gold_wildpotato.png
[icon_wild_potato_3]: images/PnK/farming/icon_blue_wildpotato.png
[icon_wild_potato_4]: images/PnK/farming/icon_red_wildpotato.png
[icon_toxic_carrot]: images/PnK/farming/icon_toxic_carrot_inline.png
[icon_toxic_potato]: images/PnK/farming/icon_toxic_potato_inline.png
[icon_blighted_seeds]: images/PnK/farming/icon_blighted_wheatseeds_inline.png

[_5pts]: images/HUD/hunger_5pts.png