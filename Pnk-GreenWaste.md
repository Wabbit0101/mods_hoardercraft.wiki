As of: mc1.12.2-4.0b2 (Mar-2018)

## Table of Contents
 * [Green Waste](#green-waste)
 * [Compost](#compost)
 * [Earthworm Farming](#starter-earthworm-farm)
 * [Drying Leaves](#drying-leaves-pile)
 * [Green Litter Registry](#green-litter-registry)

## Green Waste
Green Waste blocks are used to create Raw Compost blocks and to farm Earthworms. Making green waste requires 3 parts a green organic product like Green Leaves or grass, 2 parts crop waste or a brown organic product like Dried Leaves or hay, a bit of raw manure as an innoculant, and Wastis Eaticus Larvae to do the heavy lifting of converting the raw products into wasted goodness. No special processing is required; just use a standard crafting grid with the appropriate ingredients.

![][crafting_green_waste_template] ![][arrow_right] ![Crafting Green Waste][crafting_green_waste_1] Using packed green & dried leaves.

### Wastis Eaticus Larvae
To make green waste, you must collect some manure drops from cows, sheep, horses, or llamas. From this manure you will get your larvae. Collect as much manure as you need to create at least a half-stack's worth of blocks: each block of manure holds 9 manure drops. Note that you're collecting the regular brown manure, not pinkly or toxic or any other kind. An easy way to collect lots of regular manure is to keep 4-5 cows just for this purpose; use hoppers or an equivalent to capture all the drops.

![Small Poop Herd][example_cows_for_poopin] ![][arrow_right] ![Crafting Block of Manure][crafting_manure_block]

Layout the manure blocks like you would layout gravel blocks for harvesting flint, and using a shovel repeatedly break the blocks and collect any larvae that drop out. A single block of manure will produce at least 3 larvae in total, more if a fortune-enchanted shovel is used. Manure blocks break apart when harvested, so you'll need to reform the blocks after breaking them. Each time a larva drops, some of the constituent manure is lost so you will eventually end up with all larvae and no manure just like with gravel and flint. 

![Preparing to do battle][example_harvesting_larvae_from_blocks] Preparing to do battle with a giant block of manure.

If you have a sifting type contraption, you can use it to speed up this process; for example, the SmartHoppers mod's Sifting Hopper works great but isn't nearly as much fun as rampaging through manure blocks.

If you want an earthworm starter farm, you'll need enough larvae to produce the green waste used to make a Raw Compost enclosure (at least 30 blocks) as well as the green waste used for growing and feeding the earthworms (at least 12 blocks). Read the [Earthworm Farm](#earthworm-farm) section to see how to best setup the blocks.

### Organic Material Sources

You can substitute a couple of standard items for the green and brown components of the recipe including crop waste like cactus for the green items and whole melons or mushroom blocks for the brown items.

|Item|Type|Description
|:---:|:---:|:---|
|![][dried_leaves_b]|B|Dried Leaves block (read '[How to dry leaves](#drying-leaves-pile)'). |
|![][dungcake_b]|B|Dried Dung Cake blocks (read '[How to farm Dung Cake][farming_dungcake_link]'). |
|![][icon_pumpkin_watermelon]|B|Whole pumpkin and watermelon blocks.|
|![][icon_wildpotato_pile]|B|Piles of potatoes (wild or regular if SuperBlocks mod installed).|
|![][icon_rotted_potatoes]|B|Rotted Drying Potatoes blocks.|
|![][green_leaves_b]|G|Green Leaves blocks. Packed block of regular `treeLeaves` and a little organic adhesive. |
|![][icon_cactus]|G|Whole cactus blocks.|

![][crafting_green_waste_2] -or- ![][crafting_green_waste_3] Possible substitutions.

#### SuperBlocks Mod Integration

The set of items you can use directly for the various parts of green waste is greatly expanded if you're using the SuperBlocks mod. You can plug many of this mod's packed items like Packed Grass Clippings, Packed Vines, and Packed Sticks directly into the Green Waste block recipe. You can even use packed crops like beets, potatoes, and carrots.

![Crafting Green Waste][crafting_green_waste_4] -or- ![][crafting_green_waste_4b]

**[^Back To Top^](#)**

## Compost Farming

Once you have your Green Waste blocks, you can convert them to Raw Compost blocks. Raw Compost blocks are primarily an intermediate product in the process of creating ripened Compost blocks, the mod's replacement for standard farmland and bonemeal. However, you can use raw compost to create Immature Mycelium and a few other things. As you might expect, making compost requires a lot of Manure!

![Crafting Raw Compost][crafting_raw_compost] ![][label_raw_compost]

To convert Raw Compost to Compost, you simply place down the blocks in a dry place and wait for them to age and ripen. You can stack the compost multiple layers without affecting the process; however make sure no ripened compost block is exposed to air on more than one side because air will dry out and deteriorate the compost over time. As the raw compost ages, its color changes from the green tinted brown to a deep dark brown. If you're unsure about the block's state, use F3, a Poop o' Meter gauge pole, or a mod like HYWLA or The One Probe to test a block's state before harvesting it-- breaking a raw compost block before it converts to compost drops manure, not [Compost Blobs][compost_blobs_link].

![Aging Raw Compost][example_aging_raw_compost] Aging blocks of raw compost (only tops exposed)

#### Tip: Crop Fields

To grow crops, you can just place the raw compost blocks where you would have placed your tillable dirt and let the raw blocks cure in place. When the compost is ready, put down your water sources and plant your crops as usual. Do NOT put down the water sources before the compost cures as the liquid acts as a deterrent to the process. And remember, you can grow more than just crops on compost: you can grow fungi, sugarcane, cocoa pods, netherwarts, etc.

![A compost crop farm][example_compost_crop_farm] ONE block of water is used by this compost field

#### Tip: Faster Aging

Natural aging or ripening is by far the cheapest way to make bulk compost but it is also the slowest way. For the impatient, you can speed up the process by applying lots of [Vermi Meal][fertilizer_link] to the raw compost blocks directly. However, this technique is fairly expensive even when used for just a few blocks of compost as vermimeal is hard to obtain initially. If you must have compost _NOW_, there is an instant but very expensive craft recipe for compost; the recipe uses Vermi Cake which requires quite a lot of vermimeal.

![Crafting Compost][crafting_compost_fast] ![][label_compost] Expensive until you have an earthworm farm

**[^Back To Top^](#)**

## Starter Earthworm Farm

**[^Back To Top^](#)**

## Drying Leaves Pile

**[^Back To Top^](#)**

## Green Litter Registry
PinklySheep mod considers items registered on these lists as valid for inclusion in loot table generated farmer's pouches and other special chests like beanstalk bark boxes. 

|Id|Description
|:---|:---|
|`greenLitterSeeds`| List of all seeds that are plantable and appropriate for generation by rainbow seeds and as rare green seed drops out of fresh green waste. Note that this list is very likely a small subset of Harvestcraft's `listAllseeds` (the two ids are not interchangeable). |
|`greenLitterFungi`| List of all fungi such as replantable mushrooms that are appropriate for generation by rainbow seeds, moo shroo poo bonemealing, and as  rare green seed drops out of fresh green waste and giant pinkly mushrooms. |
|`greenLitterTuber`| List of all plants propagated via replant tubers or cuttings and appropriate for generation by rainbow seeds. Includes most potato variants and standard carrots. Does NOT include sugarcane or cacti. |
|`treeSapling`| _Standard Forge registry listing._ List of all saplings that are appropriate for dropping by weakened and enchanted beanstalk leaves. |
|`greenLitterOther`| List of miscellaneous plantables that do not fit into the previous four categories but can be considered for generation by rainbow seeds and special super-fertilizers such as Miracle Tree Grow!. Includes items such as berry bushes, dwarf-saplings, large double plants like ferns and rose bushes, etc.|

#### Tips
Rabbits will not raid crop area planted with compost blocks instead of farmland (unless they're evil bunnies in which case all bets are off).

**[^Back To Top^](#)**

[arrow_right]: images/HUD/arrow_right.png
[farming_dungcake_link]: PnK-Farming-DungCake
[fertilizer_link]: PnK-Fertilizers
[compost_blobs_link]: PnK-Fertilizers#compost-blobs

[icon_pumpkin]: images/oredict/icon_pumpkin.png
[icon_watermelon]: images/oredict/icon_watermelon.png
[icon_pumpkin_watermelon]: images/oredict/icons_pumpkin_watermelon.png
[icon_cactus]: images/oredict/icon_cactus.png

[dried_leaves_b]: images/PnK/farming/icon_dried_leaves_block.png
[green_leaves_b]: images/PnK/farming/icon_green_leaves_block.png
[dungcake_b]: images/PnK/farming/icon_dungcake_block.png 
[icon_wildpotato_pile]: images/PnK/farming/icon_wildpotato_pile.png
[icon_rotted_potatoes]: images/PnK/farming/icon_rotted_drying_potatoes.png

[example_harvesting_larvae_from_blocks]: images/PnK/farming/pnk_prepare_to_battle_giant_wall_of_manure.png
[example_cows_for_poopin]: images/PnK/farming/pnk_simple_cowpen_4of.png
[crafting_manure_block]: images/PnK/farming/pnk_crafting_manure_block.png

[crafting_green_waste_template]: images/PnK/farming/pnk_crafting_green_waste_template.png
[crafting_green_waste_1]: images/PnK/farming/pnk_crafting_green_waste_1.png
[label_green_waste]: images/PnK/farming/pnk_label_green_waste.png
[crafting_green_waste_2]: images/PnK/farming/pnk_crafting_green_waste_2.png
[crafting_green_waste_3]: images/PnK/farming/pnk_crafting_green_waste_2b.png
[crafting_green_waste_4]: images/PnK/farming/pnk_crafting_green_waste_hcb.png
[crafting_green_waste_4b]: images/PnK/farming/pnk_crafting_green_waste_hcb2.png
[crafting_raw_compost]: images/PnK/farming/pnk_crafting_raw_compost.png
[label_raw_compost]: images/PnK/farming/pnk_label_raw_compost.png
[crafting_compost_fast]: images/PnK/farming/pnk_crafting_compost_fast.png
[label_compost]: images/PnK/farming/pnk_label_compost.png

[example_aging_raw_compost]: images/PnK/farming/pnk_example_aging_raw_compost.png
[example_compost_crop_farm]: images/PnK/farming/pnk_farming_sugarcane_compost_1water_small.png