# VFP: Mob Drops
As of: mc1.11.2-3.2.1 (Sep-2017)

VFP adds new animal drops to the standard Minecraft game. The VFP drops will add to the regular drops for the large farm animals like pigs and cows, and will introduce something new for bats, squid, wolves, horses, llamas, and even polar bears. For example, if you can actually catch the little buggers, bats will give you bat meat, small bones, and even guano (yes, bat poop) for fertilizing your crops or making lingering potions.

Many of the new drops will be very useful if you play in peaceful mode where you cannot easily obtain some critical items, like string or slimeballs, from hostile mobs. VFP doesn't add any new base potions, but several of the new drops allow you to make new [custom potion blends][pg_brewing] of existing items.

 * [Pigs](#pigs)
 * [Bats](#bats)
 * [Polar Bears](#polar-bears)
 * [Wolves](#wolves)
 * [Squid](#squid)
 * [Llamas](#llamas)
 * [Horses](#horses)
 * [Calves](#calves)

### Important Notes
 * Although named `upsize_meat_drops` this configuration option applies to all items normally dropped by animals. So it includes things like hide, feathers, or wool as well as meat.
 * Item quantity up-sizing and many uncommon drops only occur for direct kills by real players.
 * Any animal that can drop bones is affected by the `include_bone_drops` configuration option.
 * Drops are usually exclusive to adult animals. Calf Stomach Lining is the notable exception as it's dropped by adolescent cows _only_.
 * Many new items are not dropped _ever_ if the animal is on fire when it dies (typically from lava or a tool with Fire Aspect enchant). These items are flagged as such.
 * Meat will usually be dropped as the cooked version if the animal is on fire when it dies.

### Butchering Tools
To ensure you always get the new animal drops, use a butchering tool; otherwise, the new items may or may not get dropped as that's randomly selected by the game. A Butchering Axe is very easy to make but has a fairly limited durability and cannot be enchanted. Note that a butchering axe is effective only on animals and squash like pumpkins and melons. You cannot use it as a weapon against other players or against hostile mobs (no matter what the tooltip says).

![Crafting a Butchering Axe][crafting_butchering_tool] Craft a Butchering Axe from flint and a stick.

A butchering tool doesn't only help with new animal drops, it increases the efficiency of existing animal drops as well. This means you get more food for each animal killed with such a tool.

**[^Back To Top^](#)**

## Pigs
Related configuration: `include_pig_drops`.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_pig_hocks]|Pig Hocks|y|-|Y|Pig hocks. Dropped from adult pigs only. Can be salted before smoking (smelting). Looting has a fixed effect and a single pig will drop at most three(3) hocks. Cooked food points: ![][hunger_5pts].|
|![][icon_pigtail]|Pigtail|-|-|Y|Pig's tail. Dropped from adult pigs only. Must be salted before using. Looting has no effect and a single pig will drop at most one(1) tail. Cooked food points: ![][hunger_4pts].|
|![][icon_bone]|Bone|y|y|y|Up to two(2) bones can drop from an adult pig if none have been dropped by other mods.|

**[^Back To Top^](#)**

## Bats
Related configuration: `include_bat_drops`.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_bat_meat]|Bat Meat|y|-|y|Meat dropped from bats. At least two(2) pieces if using a butchering axe or item with fortune. Much more if bat is NOT on fire. Cooked food points: ![][hunger_4pts].|
|![][icon_bat_sonar]|Bat Sonar Sac|-|y|Y|Special single drop from bats. Use to brew night vision potions. Never dropped if bat is burning on death. Required for 'Bat Splat' achievement.|
|![][icon_bat_poop]|Bat Poop or Guano|Y|-|Y|Animal waste as dropped by a fighting-mad bat. Lots of uses: as bonemeal substitute, as poison additive (eg to make rotten flesh), or for brewing lingering potions. Much lower chance to drop if bat is burning. |
|![][icon_small_bone]|Small Bone|-|-|-|A single small bone might be dropped from a bat if it's not burning.|


**[^Back To Top^](#)**

## Polar Bears
Related configuration: `include_bear_drops`.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_polarbear_meat]|Bear Meat|-|-|-|Meat dropped from adult polar bears only. Poisonous if consumed directly when raw; should be prepared for safe use in food. Cooked food points: ![][hunger_8pts].|
|![][icon_polar_crystal_heart]|Polar Crystal Heart|y|Y|Y|Uncommon drop from adults used to create Polar Crystals for brewing [potions of Bear's Spirit I+II][pg_brewing]. Never dropped if bear is burning on death.|
|![][icon_bone]|Bones|y|y|y|At least two(2) bones always dropped unless blocked by another mod. Looting and butchering-axe affects quantity not drop chance.|

**[^Back To Top^](#)**

## Wolves
Related configuration: `include_wolf_drops`, `exclude_wolf_meat`.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_wolf_meat]|Wolf Meat|y|-|y|Meat dropped from adult untamed wolves only. Cooked food points: ![][hunger_5pts]. Looting and butchering-axe affects quantity slightly.|
|![][icon_wolf_essense]|Wolf Spirit Essense|Y|Y|Y|Uncommon drop from tamed and untamed wolves used to create Wolf's Essense for brewing [potions of Wolf's Spirit I+II][pg_brewing]. Note: drops _rarely_ from tamed wolves and only enhanced looting levels affect drop chance.|
|![][icon_small_bone]|Small Bones|y|-|y|Bones dropped from untamed wolves only unless blocked by another mod. Looting affects quantity slightly.|

**[^Back To Top^](#)**

## Squid
Related configuration: `include_squid_drops`, `exclude_squid_meat`.

**Note #1:** because so many other mods already add squid meat drops, VFP's raw squid drop is _disabled_ by default. Re-enable it by setting the `exclude_squid_meat` option to `false`.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_raw_squid]|Raw Squid|Y|-|Y|Squid meat dropped always. Delicious in chowder! Cooked food points: ![][hunger_4pts].|
|![][icon_ink_pearl_fragment]|Ink Pearl Fragment|Y|y|Y|Common drop used to create Ink Pearls and to brew [potions of The Ocean Deep][pg_brewing]. Never dropped if squid is burning on death. Luck affects quantity slightly not drop chance. |

**[^Back To Top^](#)**

## Llamas
Related configuration: `include_llama_drops`, `exclude_llama_meat`, `llamas_drop_regular_wool`.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_llama_meat]|Llama Meat|-|-|y|Llama meat. Dropped from adult llamas only. Cooked food points: ![][hunger_7pts].|
|![][icon_fleece_block]|Fleece|-|-|-|Llama fleece blocks. Dropped from adult llamas only. Each block produces 6 strings. Not dropped if llama is on fire at death. |
|![][icon_bone]|Bone|y|y|y|Up to two(2) bones can drop from an adult llamas if none have been dropped by other mods.|

**[^Back To Top^](#)**

## Horses
Related configuration: `include_horse_drops`, `exclude_horse_meat`.

**Note #1:** most of the drops described apply to horses-horses, donkeys, and mules. Any items dropped by horses only are flagged as such.

**Note #2:** the animals will not drop _any_ of these additional items if they're on fire at death (as when killed with lava or a sword carrying the Fire Aspect enchant). This includes the meat drops!

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_horse_meat]|Horse Meat|Y|-|Y|Meat dropped from horses, donkeys, and mules; adolescents drop at most one(1) piece regardless of looting or butchering axe use. Cooked food points: ![][hunger_10pts].|
|![][icon_horse_hoof]|Horse Hoof|-|-|Y|Up to two(2) hoofs can drop from an adult horse, donkey, or mule. Use to obtain slimeballs and to create Sticky Paste. |
|![][icon_horse_tear]|Horse Tear|y|y|Y| Uncommon drop from adult horses used to brew potions of Regeneration II. Looting affects only the final quantity not the drop chance. |
|![][icon_horse_sweat]|Horse Sweat|-|y|y|Uncommon drop from adult horses, donkeys, and mules used to brew potions of Strength. An adult horse will drop at most one(1) gland regardless of looting. |
|![][icon_bone]|Bones|y|-|y|At least two(2) bones always dropped unless blocked by another mod or horse meat drops are excluded. Looting and butchering-axe affects quantity not drop chance.|

**[^Back To Top^](#)**

## Calves
Related configuration: `include_calf_drops`.

**Note #1:** calves will not drop _any_ of these items if they're on fire at death.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_calf_stomach]|Calf Stomach Lining|-|-|Y|Drop from adolescent cows. Used to create rennet or curdling agent for cheese making. Never dropped if animal is on fire at death. |
|![][icon_small_bone]|Small Bone|-|-|-|A single small bone will drop from a calf.|

**[^Back To Top^](#)**

[pg_brewing]: VFP-Brewing

[hunger_4pts]: images/HUD/hunger_4pts.png
[hunger_5pts]: images/HUD/hunger_5pts.png
[hunger_7pts]: images/HUD/hunger_7pts.png
[hunger_8pts]: images/HUD/hunger_8pts.png
[hunger_10pts]: images/HUD/hunger_10pts.png

[icon_bone]: images/oredict/icon_bone.png
[icon_small_bone]: images/oredict/icon_small_bone.png
[crafting_butchering_tool]: images/VFP/misc/vfp_crafting_butchering_tool.png

[icon_pig_hocks]: images/VFP/drops/icon_pig_hocks.png
[icon_pigtail]: images/VFP/drops/icon_pigtail.png

[icon_bat_meat]: images/VFP/drops/icon_bat_meat.png
[icon_bat_sonar]: images/VFP/drops/icon_bat_sonar.png
[icon_bat_poop]: images/VFP/drops/icon_bat_poop.png

[icon_horse_meat]: images/VFP/drops/icon_horse_meat.png
[icon_horse_hoof]: images/VFP/drops/icon_horse_hoof.png
[icon_horse_sweat]: images/VFP/drops/icon_horse_sweat.png
[icon_horse_tear]: images/VFP/drops/icon_horse_tear.png

[icon_wolf_meat]: images/VFP/drops/icon_wolf_meat.png
[icon_wolf_essense]: images/VFP/drops/icon_wolf_spirit_elements.png

[icon_polarbear_meat]: images/VFP/drops/icon_polarbear_meat.png
[icon_polar_crystal_heart]: images/VFP/drops/icon_polar_crystal_heart.png

[icon_raw_squid]: images/VFP/drops/icon_raw_squid.png
[icon_ink_pearl_fragment]: images/VFP/drops/icon_ink_pearl_fragment.png

[icon_llama_meat]: images/VFP/drops/icon_llama_meat.png
[icon_fleece_block]: images/VFP/drops/icon_llama_fleece_cream.png

[icon_calf_stomach]: images/VFP/drops/icon_calf_stomach.png