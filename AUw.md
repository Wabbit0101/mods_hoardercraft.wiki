# Armor Underwear Mod
As of: mc1.12.2-1.0.0 (Jan-2018)

[[FULL CHANGELOG]][pg_changelog], [[CURSFORGE DOWNLOAD]][pg_download_curseforge]

The Armor Underwear mod (AUw) is primarily a [ToughAsNails][pg_TAN] (TAN) utility that lets you add and remove special liners to your existing armor-- underwear, for better body temperature control. By using underwear you can add the cooling or heating attributes of TAN's jelled slime and wool armors without giving up any additional protection of your advanced or custom armor.

![Example of Warm-Lined Chestplate][example_armorunderwear_custom_armor]

AUw is designed and tested as a Vanilla++ mod, so whether the method it uses to install liners works on specialized armors (like those created with mods like Tinkers or Silent's Gems) is unknown. Unless these mods have their own custom TAN integration, AUw's liners _should_ work OK.

## Table of Contents
 * [Simple Armor Liners](#simple-armor-liners)
 * [Reuse TAN Items](#reuse-tan-items)
 * [Removing Liners](#removing-liners)
 * [Warm and Cold Goo Paks](#warm-and-cold-goo-paks)
 * [Special Armor Liners](#special-armor-liners)

**[^Back To Top^](#)**

## Simple Armor Liners
![][header_simple_armor_liners]

There is a cooling liner and warming liner for every piece of standard armor. Each liner adjusts your temperature by 1 like the TAN armor pieces do. Liners have no durability but armor pieces do have a limit to the number of liners you can add to them, with a maximum of 3 liners for chestplates; a fully lined set of armor can adjust your temperature by 9 points which is twice what the TAN armors do.

#### 1. Make Some Goo
Goo is this mod's "magic sauce"; it's the stuff that helps your armor underwear keep you cool or warm. Use it to create your liners and other mod items. Goo uses slightly more expensive materials than the plain TAN armors but you get the added benefit of flexibility (and not dying quite so much). Note that the recipes require standard Minecraft slime balls.

![Crafting Cooling Goo][crafting_goo_cool] -and- ![Crafting Warming Goo][crafting_goo_warm]

You can also use Goo to create portable, single-use Goo Paks as a supplement to your lined armor for extreme environments. See JEI for recipe information.

#### 2. Make Some Lining Material
Lining material is the equivalent of iron ingots for iron armor or leather for leather armor, except lining is used to craft armor underwear. Note that the basic liner recipes require standard Minecraft string.

![Crafting Cooling Lining][crafting_cool_lining_material] -and- ![Crafting Warming Lining][crafting_warm_lining_material]

#### 3. Make Your Liners
The recipe for the a liner uses the same crafting pattern as the standard armor piece the liner is meant for.

![Crafting Warming Boots Liner][crafting_warm_boots_liner] -and- ![][crafting_warm_leggings_liner]

![Crafting Cooling Chestplate Liner][crafting_cool_chestplate_liner] -and-  ![][crafting_cool_helmet_liner]

#### 4. Line Your Armor
Finally add your liners to your regular armor. The armor can be enchanted or damaged down to 25% max durability; the liner will still attach. Repeat the recipe below until you get the adjustment you want or you reach the maximum "thickness" of liner that your armor piece will accept.

![Crafting a Cool Lined Diamond Chestplate][crafting_cool_lined_chestplate] ![][label_cool_lined_chestplate_x1]![][arrow_right]![][label_cool_lined_chestplate_x3]

Note that you have to wear your lined armor for it to help you. Keeping it in your inventory or hotbar does not count.

**[^Back To Top^](#)**

## Reuse TAN Items
You cannot add liners to ToughAsNails' armor. However, unless you have turned on the super-compatibility mode, _you can use your existing TAN armor as liners for your other armor;_ the TAN armor pieces work just like the custom mod liners do. These recipes are provided as a migration utility if you decide to do away with the basic TAN armor completely in favor of armor underwear.

![Lining Helmet with TAN Wool armor][crafting_warm_lined_helmet_with_tan_armor] ![][label_warm_lined_helmet]

You can also use TAN materials to make lining. Use jelled slime to replace cooling goo and wool blocks to replace warming goo. If you aren't interested in the other mod features like Goo Paks these recipes are cheaper than the goo-based versions.

![][crafting_cool_lining_material_with_tan_jelled_slime] If you don't need cooling goo...

![][crafting_warm_lining_material_with_tan_wool_block] Wool = easy renewable warmth

**[^Back To Top^](#)**

## Removing Liners
You can un-line your armor layer by layer with Liner Snips. The returned liners are reusable (the liners are left on the crafting grid when you remove your armor piece). If you originally lined your armor using TAN armor, you will NOT get those back; you'll get the mod's custom liner instead.

#### 1. Make Some Snips
Liner Snips are a craft-only item that you use to remove a single liner from your armor. Snips have no durability and you can reuse one item indefinitely.

![Crafting Liner Snips][crafting_liner_snips] One or two is all you'll ever need

#### 2. Remove Lining
To remove a liner, just place the armor piece with the snips on a crafting grid. The recipe output is the armor piece with _one_ liner removed. For simple liners, the snipped liner is left on the crafting grid where the original armor piece was placed. For special liners, _please read the section below BEFORE removing your liner._

![Snipping Lining][crafting_with_snips_to_remove_lining] ![][arrow_right] ![][example_liner_leftover_after_snipping]

Just as when you lined the armor piece, repeat the recipe above until you've removed all the liners or you have the temperature adjustment you want. To change an armor piece from warming to cooling or vice versa, snip out all the liners of the first type, then apply the liners of the other type. You can do this swapping as often as you need to.

**[^Back To Top^](#)**

## Warm and Cold Goo Paks
Goo Paks are an optional carry item that lets you add small amounts of cooling or warming for a fixed amount of time. They're like the hand warmers or dampened neck gaiters you might use when going hiking in real life. Right-click and hold a pak to activate it. An activated pak will adjust your temperature by 2 for about 8 minutes.

![Crafting Cooling Goo Paks][crafting_cooling_goopak] -and- ![Crafting Warming Goo Paks][crafting_warming_goopak]

For an activated goo pak to help you, you must keep it in your hotbar or offhand. Note however, the pak's "time-to-live" will continue to count down even if you put the pak back into your main inventory. You can have up to 5 paks count towards your temperature management at once. Once spent, a goo pak has no other purpose; you should throw it away.

![][activated_goopak] ![][arrow_right] ![][example_extreme_heat_4of]

#### Omitted by Default
Goo Paks are disabled by default; to include them you need to change the `include_goopaks` configuration option to `true`.

**[^Back To Top^](#)**

## Special Armor Liners
![][header_special_armor_liners]...

If you explore far and wide for long periods of time, constantly swapping armor or adjusting armor lining as you move between biomes and dimensions can become somewhat tedious. Additionally, there are some often-encountered environment conditions where temperatures become so extreme that even a maxed-out lined armor set isn't enough protection. Usually this is where you need to carry a set of TAN potions to prevent damage or stay put, sitting in water or next to a campfire until conditions improve. For example:

![Example Extreme Heat TAN][example_extreme_heat_1of] 

Just a bit of lava. Now imagine being in the nether or a mesa biome at midday. Full slime armor isn't helping much (-4). Even a fully lined armor set (-9) still is dangerously hot as shown below (had to back up a bit as I started to take hyperthermia damage).

![Example Extreme Heat Max Lining][example_extreme_heat_2of] 

#### Ozzy, Ollie, and Otto
Armor Underwear includes is trio of specialty liners called "Ozzy," "Ollie," and "Otto" that provide automatic temperature adjustment and protection even under harsh conditions. (They're named as such for no particular reason.) These liners are single install and while you can remove them with liner snips, you will not get back the original liner. You cannot combine special liners on the _same_ armor piece.

![Example Extreme Heat Ozzy Lining][example_extreme_heat_3of]

These temperatures reflect the original TAN jelled slime armor but with an regular iron chestplate lined with an extra cool Ozzy liner replacing the jelled slime chestplate. The Ozzy chestplate auto-regulates the player's temperature back into the supremely acceptable midrange. Aaaah...much better!

|Liner|Name|Description|
|:--:|:--|:--|
|![][icon_ozzy]|Ozzy|Auto-regulates player's body temperature so it stays at or near the mild mid-point of the TAN temperature scale. Supports addition of extra warming or cooling goo to handle extreme temperature conditions. Only a single piece of your armor needs an Ozzy liner for 100% protection.|
|![][icon_ollie]|Ollie|Provides a burn barrier for player; each piece supplies 25% coverage. Damage this liner protects against include: fire, lava, lightening burns, minor explosions, etc. Use this liner for traversing the nether, deep underground where lava pockets are common, etc.|
|![][icon_otto]|Otto|WIP. Provides an anti-freeze barrier for player; each piece supplies 25% coverage. Damage this liner protects against include: hypothermia, freezing or frostbite conditions of modded biomes (looking at you NetherEx). Can also provide a boost to the effective range of an Ozzy liner. |

#### Omitted by Default
Except for the Ozzys, special liners and associated items are disabled by default; to include them you need to change the `include_special_liners` configuration option to `true`. Also by default, none of the special liners are craftable and you obtain them from loot chests throughout your world. You can change this default by setting the `special_liners_craftable` option to `true`. Note however, the Otto liners are loot-only items, and this option won't change that.


**[^Back To Top^](#)**

[arrow_right]: images/HUD/arrow_right.png

[pg_download_curseforge]: https://minecraft.curseforge.com/projects/armor-underwear-mod
[pg_Forge]: http://files.minecraftforge.net/
[pg_TAN]: https://minecraft.curseforge.com/projects/tough-as-nails
[pg_carrotslib]: https://minecraft.curseforge.com/projects/carrots-lib
[pg_changelog]: AUw_ChangeLog

[header_simple_armor_liners]: images/AUw/header_simple_armor_liners.png
[header_special_armor_liners]: images/AUw/header_special_armor_liners.png

[crafting_goo_cool]: images/AUw/auw_crafting_cooling_goo.png
[crafting_goo_warm]: images/AUw/auw_crafting_warming_goo.png
[crafting_cool_lining_material]: images/AUw/auw_crafting_cooling_liner_material.png
[crafting_warm_lining_material]: images/AUw/auw_crafting_warming_liner_material.png
[crafting_cool_chestplate_liner]: images/AUw/auw_crafting_cool_chestplate_liner.png
[label_cool_chestplate_liner]: images/AUw/auw_label_cool_chestplate_liner.png
[crafting_warm_boots_liner]: images/AUw/auw_crafting_warm_boots_liner.png
[label_warm_boots_liner]: images/AUw/auw_label_warm_boots_liner.png
[crafting_warm_leggings_liner]: images/AUw/auw_crafting_warm_leggings_liner.png
[crafting_cool_helmet_liner]: images/AUw/auw_crafting_cool_helmet_liner.png

[crafting_cool_lined_chestplate]: images/AUw/auw_crafting_cool_lined_chestplate.png
[label_cool_lined_chestplate_x1]: images/AUw/label_cool_lined_chestplate_x1.png
[label_cool_lined_chestplate_x3]: images/AUw/label_cool_lined_chestplate_x3.png

[crafting_warm_lined_helmet_with_tan_armor]: images/AUw/crafting_warm_lined_helmet_with_tan_armor.png
[label_warm_lined_helmet]: images/AUw/auw_label_warm_lined_helmet.png
[crafting_cool_lining_material_with_tan_jelled_slime]: images/AUw/auw_crafting_cooling_liner_material_TAN.png
[crafting_warm_lining_material_with_tan_wool_block]: images/AUw/auw_crafting_warming_liner_material_TAN.png

[crafting_liner_snips]: images/AUw/crafting_liner_snips.png
[crafting_with_snips_to_remove_lining]: images/AUw/crafting_with_snips_to_remove_lining.png
[example_liner_leftover_after_snipping]: images/AUw/example_snipped_liner_leftover.png

[crafting_cooling_goopak]: images/AUw/auw_crafting_cooling_goopak.png
[crafting_warming_goopak]: images/AUw/auw_crafting_warming_goopak.png
[activated_goopak]: images/AUw/auw_activated_cool_goopak.png

[example_armorunderwear_custom_armor]: images/AUw/example_armorunderwear_custom_armor.png
[example_extreme_heat_1of]: images/AUw/example_extreme_heat_1of.png
[example_extreme_heat_2of]: images/AUw/example_extreme_heat_2of.png
[example_extreme_heat_3of]: images/AUw/example_extreme_heat_3of.png
[example_extreme_heat_4of]: images/AUw/example_extreme_heat_4of.png

[icon_ozzy]: images/AUw/icon_chestplate_autoreg.png
[icon_ollie]: images/AUw/icon_chestplate_burnbarrier.png
[icon_otto]: images/AUw/icon_chestplate_antifreeze.png