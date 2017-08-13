# PnK: Green Waste and Compost

## Green Waste

Green Waste blocks are used to create Raw Compost blocks and farm Earthworms. Making green waste requires 3 parts a green organic product like Green Leaves or grass, 2 parts a brown organic product like Dried Leaves or hay, a bit of raw Manure as an innoculant, and Wastis Eaticus Larvae to do the heavy lifting of converting the raw products into wasted goodness.

![Crafting Green Waste][crafting_green_waste_1]  Standard recipe with packed green & dried leaves.

### Organic Material Sources

You can substitute a couple of standard items for the green and brown components of the recipe including crop waste like cactus for the green items and whole melons or mushroom blocks for the brown items.

![][crafting_green_waste_2] -or- ![][crafting_green_waste_3] Possible substitutions.

|Item|Type|Description
|:---:|:---:|:---|
|![][dried_leaves_b]|B|Dried Leaves.|
|![][dungcake_b]|B|Dried Dung Cake block. Read [Farming Dung Cake][farming_dungcake_link] for more information. |
|![][green_leaves_b]|G|Green Leaves. Packed block of regular `treeLeaves` and a little organic adhesive. |

#### SuperBlocks Mod Integration

The set of items you can use directly for the various parts of green waste is greatly expanded if you install the SuperBlocks mod. You can plug many of this mod's packed items like Packed Grass Clippings or Packed Sticks directly into the Green Waste block recipe.

![Crafting Green Waste][crafting_green_waste_4]

**[^Back To Top^](#)**

## Compost Farming

Once you have your Green Waste blocks, you can convert them to Raw Compost blocks. Raw Compost blocks are primarily an intermediate product in the process of creating ripened Compost blocks, the mod's replacement for standard farmland. However, you can use raw compost to create Immature Mycelium and a few other things. As you might expect, making compost requires a lot of Manure!

![Crafting Raw Compost][crafting_raw_compost] ![][label_raw_compost]

To convert Raw Compost to Compost, you simply place down the blocks and wait for them to age and ripen. Make sure the compost block is not exposed to air on more than one side as the ripened compost block will deteriorate when exposed to too much air. As the raw compost ages its color changes; but if you're unsure about the stage, use a Poop o' Meter gauge pole or a mod like HYWLA or The One Probe to test a block's state before harvesting it. Breaking a raw compost block before it converts to compost just gives you back lots of manure, not compost blobs.

Natural aging or ripening is by far the cheapest way to make bulk compost but it is also the slowest way. For the impatient, you can speed up the process by applying lots of [Vermi Meal][fertilizer_link] to the raw compost blocks directly. However, this technique is fairly expensive even when used for just a few blocks of compost (vermimeal ain't cheap). If you want compost _NOW_, there is an instant but really very expensive craft recipe for compost; the recipe uses Vermi Cake which is a lot of vermimeal.

#### Very Expensive

![Crafting Compost][crafting_compost_fast] ![][label_compost]

**[^Back To Top^](#)**

## Earthworm Farming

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

[farming_dungcake_link]: PnK-Farming-DungCake.md
[fertilizer_link]: PnK-Fertilizers.md

[dried_leaves_b]: images/PnK/farming/icon_dried_leaves_block.png
[green_leaves_b]: images/PnK/farming/icon_green_leaves_block.png
[dungcake_b]: images/PnK/farming/icon_dungcake_block.png 

[crafting_green_waste_1]: images/PnK/farming/pnk_crafting_green_waste_1.png
[label_green_waste]: images/PnK/farming/pnk_label_green_waste.png
[crafting_green_waste_2]: images/PnK/farming/pnk_crafting_green_waste_2.png
[crafting_green_waste_3]: images/PnK/farming/pnk_crafting_green_waste_2b.png
[crafting_green_waste_4]: images/PnK/farming/pnk_crafting_green_waste_hcb.png
[crafting_raw_compost]: images/PnK/farming/pnk_crafting_raw_compost.png
[label_raw_compost]: images/PnK/farming/pnk_label_raw_compost.png
[crafting_compost_fast]: images/PnK/farming/pnk_crafting_compost_fast.png
[label_compost]: images/PnK/farming/pnk_label_compost.png