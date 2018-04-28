# Mob Drops
As of: mc1.12.2-4.1.0 (Oct-2017)

VFP adds many new passive mob drops and a couple hostile mob drops to the standard Minecraft game. The VFP drops will add to the regular drops for the large farm animals like pigs and cows, and will introduce something new for bats, squid, wolves, horses, llamas, ocelots, polar bears, and even guardians. For example, if you can actually catch the little buggers, bats will give you bat meat, small bones, and even guano (yes, bat poop) for fertilizing your crops or making lingering potions.

You can disable _all_ of the mod's new drops by setting the `drops_enabled` configuration option to `false`. Note that this option controls all kinds of drops not just mob drops. To disable a one or two specific drops, use the per-mob options described below.

Many of the new drops will be very useful if you play in peaceful mode where you cannot easily obtain some critical items, like string or slimeballs, from hostile mobs. VFP doesn't add any new base potions, but several of the new drops allow you to make new [custom potion blends][pg_brewing] of existing items.

 * [Pigs](#pigs)
 * [Bats](#bats)
 * [Polar Bears](#polar-bears)
 * [Wolves](#wolves)
 * [Squid](#squid)
 * [Llamas](#llamas)
 * [Horses](#horses)
 * [Calves](#calves)
 * [Ocelots](#ocelots)
 * [Guardians](#guardians)
 * [Zombies](#zombie-villagers)

### Important Notes
 * Although named `upsize_meat_drops` this configuration option applies to all items normally dropped by animals. So it includes things like hide, feathers, or wool as well as meat.
 * Item quantity up-sizing and many uncommon drops only occur for direct kills by real players.
 * Any animal that can drop bones is affected by the `include_bone_drops` configuration option.
 * Drops are usually exclusive to adult animals. Calf Stomach Lining is the notable exception as it's dropped by adolescent cows _only_.
 * Many new items are not dropped _ever_ if the animal is on fire when it dies (typically from lava or a tool with Fire Aspect enchant). These items are flagged as such.
 * Meat will usually be dropped as a cooked version if the animal is on fire when it dies.
 * Ocelot drops are _living_ drops; you must keep the animal alive and healthy to obtain.

### Butchering Tools
To ensure you always get the new animal drops, use a butchering tool; otherwise, the new items may or may not get dropped as that's randomly selected by the game. A Butchering Axe is very easy to make but has a fairly limited durability and cannot be enchanted. Note that a butchering axe is effective only on animals, gourds like pumpkins and melons, and large mushroom blocks. You cannot use it as a weapon against other players or against hostile mobs (no matter what the tooltip says).

![Crafting a Butchering Axe][crafting_butchering_tool] Craft a Butchering Axe from any flint and a stick.

A butchering tool doesn't only help with new animal drops, it increases the efficiency of existing animal drops as well. This means you get more food for each animal killed with such a tool. You can also use a butchering tool as a substitute for the flint cutter item in crafting recipes (the tool takes 1pt of damage per recipe).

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

**Note #1:** if you kill a polar bear with fire, the meat dropped is the burnt variant of the raw meat and it can poison you still.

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
|![][icon_fleece_block]|Fleece|-|-|-|Llama fleece blocks. Dropped from adult llamas only. Each block produces 6 strings. Not dropped if llama is on fire at death. There are four types of fleece blocks, one for each coloring variant of llamas. |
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

## Ocelots
Related configuration: `include_ocelot_drops`.

**Note #1:** ocelots will not drop _any_ of these items if they've been tamed, are in poor health (health less than 1/3 max), or are fed anything other than raw pufferfish.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_felis_life]|Felis Life Essence|-|-|-|Living drop from untamed ocelets that are fed pufferfish. Used to reanimate villagers from dropped zombie villager's souls and to brew [potions of Undying][pg_brewing]. |

Neither luck nor looting have an effect on the amount of life essence you get from an ocelot. The only way to possibly increase the drop rate is with the special "Bane of Ocelots" pufferfish dropped occasionally by Creepers. **Tip:** To improve your chance of getting the essence drop, try to _slow down_ the ocelot with a potion of slowness or other means, before feeding it the pufferfish.

**[^Back To Top^](#)**

## Guardians
Related configuration: `include_guardian_drops`, `exclude_guardian_meat`.

**Note #1:** these drops are for regular guardians only, _not_ the boss elder guardians. 

**Note #2:** because guardians are hostile mobs, a Butchering Axe is ineffective. Use a proper weapon with looting if trying to get special drops.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_guardian_meat]|Guardian Meat|y|-|-|Meat dropped from guardians. If eaten raw, will give a player food poisoning about 25% of the time; best to cook before eating. Cooked food points: ![][hunger_8pts].|
|![][icon_guardian_fins]|Tail Fins|-|-|-|Guardian tail fins. Use guardian fins to create shulker boxes. If VFP is the only change to standard guardian drop tables, fins will replace prismarine shard drops about 50% of the time (so shard drops are reduced by same amount).|
|![][icon_guardian_airsac]|Air Sac|-|-|-|Air or Lung sacs dropped by regular guardians. Right-click to refill your air supply under water with a short-term water-breathing potion buff. Each air sac has 4 uses or "puffs" before it's used up.|

**[^Back To Top^](#)**

## Zombie Villagers
Related configuration: `include_ocelot_drops`.

**Note #1:** these drops are linked to ocelot drop configuration as they require ocelot life essence drops to be of any use.

|Item|Name|Loot|Luck|Axe|Description|
|:---:|:---|:---:|:---:|:---:|:---|
|![][icon_tainted_soul]|Tainted Villager Soul|-|-|-|Special item dropped rarely by zombie villagers. Use to reanimate villagers when combined with an ocelot's Life Essence. |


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

[icon_felis_life]: images/VFP/drops/icon_felis_life.png
[icon_tainted_soul]: images/VFP/drops/icon_tainted_soul_vanishing2.png

[icon_guardian_meat]: images/VFP/drops/icon_guardian_meat.png
[icon_guardian_fins]: images/VFP/drops/icon_guardian_fins.png
[icon_guardian_airsac]: images/VFP/drops/icon_guardian_airsac.png
[crafting_orange_shulkerbox]: images/VFP/drops/vfp_crafting_shulkerbox_from_guardian_scales.png