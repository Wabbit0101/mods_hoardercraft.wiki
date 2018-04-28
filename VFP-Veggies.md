# VFP: More Veg(ish) Food!
As of: mc1.11.2-3.2 (Aug-2017)

VFP's focus is on making standard Minecraft fruit and vegetables more useful to players. However, modded items are also supported through the Forge Ore-Id registry. VFP will automatically integrate Harvestcraft and RealWorld crops and any other mod's items that are registered under the appropriate id as detailed in each section below.

 * [Pumpkin Slices](#pumpkin-slices)
 * [Roasted Vegetables](#roasted-vegetables)
 * [Cleaned Mushrooms](#cleaned-mushrooms)
 * [Roasted Seeds](#roasted-seeds)
 * [Caramelized Alliums](#caramelized-alliums)
 * [Edible Cactus](#edible-cactus)
 * [Glazed Carrots](#molasses-glazed-carrots)
 
## Pumpkin Slices
VFP allows you to use standard pumpkins as a direct food source in addition to its usual use in pumpkin pie. To get edible pumpkin you slice a pumpkin block like you would slice up a melon block using a [Flint Cutter][utensils_overview_desc] on a crafting table. Smelt the Pumpkin Slices to get Roasted Pumpkin. The roasted item restores 2 food points (![][hunger_2pts]), the raw slice just 1 point (![][hunger_1pt]). There are also many recipes that can use raw and roasted pumpkin slices as ingredients.

![Crafting Pumpkin Slices][crafting_pumpkin_slices] ![][label_pumpkin_slice]

![Roasting Pumpkin Slices][smelting_raw_pumpkin] ![][smelting_arrow] ![][roasted_pumpkin] ![][label_roasted_pumpkin_slice]

**[^Back To Top^](#)**

## Roasted Vegetables
Roasted Vegetables are derived from prepared Raw Vegetables. Raw vegetables are primarily standard vegetables (vanilla or VFP based on vanilla) with some allowance for modded vegetables. The basic recipe is shown below; the top and bottom rows are required as shown. You can use any food item registered under `ingredientKebabFill` for the middle row; standard items in this category include red and brown mushrooms, apples, and beetroot. Typical modded items include onions, zucchini, and bell peppers.

![Prepping Raw Vegetables][crafting_raw_vegetables] ![][label_raw_vegetables]

You can eat raw vegetables directly (![][hunger_6pts]), use them for [Veggie Kebabs][kebabs_overview_desc], or smelt them for Roasted Vegetables. Roasting increases the food value of the raw vegetables by 50% for a small loss in saturation (**3x** ![][hunger_4pts]). 

![Roasting Raw Vegetables][smelting_raw_vegetables] ![][smelting_arrow] ![][roasted_vegetables] ![][label_roasted_vegetables]

You can also split the roasted vegetables into three smaller portions for use in other recipes like [Pocket Sandwiches][sandwiches_overview_desc], [Over-Stuffed Potatoes][tatoes_overview_desc], and others.

![Splitting Roasted Vegetables to portions][craft_roasted_veg_portion] ![][label_roasted_veg_portion]

**[^Back To Top^](#)**

## Cleaned Mushrooms
VFP allows you to clean red and brown mushrooms so you can eat them directly. You can also clean modded mushrooms that have been registered under the `foodMushroom` id. To clean a mushroom, either right click it directly on a water source or use a crafting table with a [Bit o' Water][portions_overview_desc] as shown below. Each cleaned mushroom restores 2pts of food value like a cookie but with better saturation (![][hunger_2pts]).

![Cleaning a mushroom][cleaning_mushroom] ![][label_clean_mushroom]

In general, you can use mushrooms in many more ways with VFP than in the standard game. For example, you use them in Cave Stew, Mushroom Egg Pies, Deep Fried Mushrooms, and Roasted Vegetables. But most importantly, you need mushrooms to create [Leavening Agent][additives_overview_desc] which is required for [Dough][bakery_overview_desc] that all our breads require.

**[^Back To Top^](#)**

## Roasted Seeds
VFP adds Roasted Pumpkin Seeds and Roasted Sunflower Seeds as snack items similar to cookies (![][hunger_2pts]). You can also use roasted sunflower seeds for [Seed Oil][miscfood_overview_desc] and Sunflower Butter, a peanut butter alternative. You can create both items on a regular crafting grid using a [Bit o' Heat][portions_overview_desc]. 

![Roasting Sunflower Seeds with Bit o' Heat][roasting_sunflower_seeds] ![][label_sunflower_seeds]

Provided there isn't another smelting recipe installed, you can also smelt a single sunflower to get 24 roasted seeds. This setup may be more useful for continuous bulk production of roasted seeds for [Seed Oil][miscfood_overview_desc].

![Roasting Pumpkin Seeds with Bit o' Heat][roasting_pumpkin_seeds] ![][label_pumpkin_seeds]

**[^Back To Top^](#)**

## Caramelized Alliums
You can prepare Alliums to make caramelized and sauteed ingredients for [Sandwiches][sandwiches_overview_desc] and [Allium Egg Pie][bakery_overview_desc]. The basic idea is that you're chopping up the green bulby (make believe) parts of the allium plant, to use as you would an onion or a leek.

![Crafting Chopped Alliums][chopped_alliums] ![][label_chopped_alliums] 

With the prepared allium you can create Caramelized Alliums and Sauteed Allium Mix (both recipes will also accept anything registered under the `foodOnion` id in place of the prepped alliums).

![Crafting Caramelized Alliums][caramelized_alliums] ![][label_caramelized_alliums] 

![Crafting Sauteed Alliums and Mushrooms][sauteed_alliums_shrooms] ![][label_sauteed_alliums_shrooms] 

**[^Back To Top^](#)**

## Edible Cactus
VFP allows you to prepare standard cactus for use as a direct food source. You can create Steamed Cactus Heart for use like greens in salad or on sandwiches, and you can cut and de-spine the green side pads of the block for roasting.

![Crafting Steamed Cactus Heart][steamed_cactus_hearts] ![][label_steamed_cactus_hearts] (![][hunger_2pts])

You can use Roasted Cactus Pads as a vegetable ingredient in many of the mod's recipes. First you need to prepare the pad for roasting like you do with Raw Vegetables. A raw cactus pad restores 4 food points (![][hunger_4pts]) and a roasted one restores 6 (![][hunger_6pts]) making them pretty good to eat all by themselves!

![Preparing Cactus Pads][crafting_cactus_pads] ![][label_cactus_pads]

![Roasting Cactus Pads][smelting_raw_cactus_pad] ![][smelting_arrow] ![][grilled_cactus_pad] ![][label_grilled_cactus_pad]

#### Example Use In Recipes

A Llama and Cactus Decker! Uses steamed cactus hearts like any green vegetable.

![Using Edible Cactus In Recipe 2][example2_use_edible_cactus] 

A Veggie Kebab. Uses prepared cactus pads as the main ingredient. Yumilicious as-is or roasted! 

![Using Edible Cactus In Recipe 1][example1_use_edible_cactus]

**[^Back To Top^](#)**

## Molasses Glazed Carrots
Carrots are one of the first and easiest foods for a player to obtain. As with mushrooms, VFP provides many more ways to use carrots for food than just eating them raw. Molasses Glazed Carrots is a recipe designed for carrots specifically. It lets you create a dish that works as its own meal (restores ![][hunger_10pts]) or as a salad or sandwich ingredient. 

![Crafting Molasses Glazed Carrots][glazed_carrots] ![][label_glazed_carrots]

**[^Back To Top^](#)**

[utensils_overview_desc]: VFP-MiscItems
[portions_overview_desc]: VFP-Portions
[additives_overview_desc]: VFP-Additives
[sandwiches_overview_desc]: VFP-Sandwiches
[tatoes_overview_desc]: VFP-Tatoes
[kebabs_overview_desc]: VFP-Kebabs
[miscfood_overview_desc]: VFP-MiscFood
[bakery_overview_desc]: VFP-Bakery

[smelting]: images/icon_smelting.png
[smelting_arrow]: images/icon_smelting_arrow.png
[hunger_1pt]: images/HUD/hunger_1pt.png
[hunger_2pts]: images/HUD/hunger_2pts.png
[hunger_6pts]: images/HUD/hunger_6pts.png
[hunger_4pts]: images/HUD/hunger_4pts.png
[hunger_10pts]: images/HUD/hunger_10pts.png

[crafting_pumpkin_slices]: images/VFP/fooditems/vfp_crafting_pumpkin_slices.png
[label_pumpkin_slice]: images/VFP/fooditems/vfp_label_raw_pumpkin_slice.png
[roasted_pumpkin]: images/VFP/fooditems/vfp_smelted_roasted_pumpkin.png
[smelting_raw_pumpkin]: images/VFP/fooditems/vfp_smelting_raw_pumpkin.png
[label_roasted_pumpkin_slice]: images/VFP/fooditems/vfp_label_roasted_pumpkin.png

[crafting_raw_vegetables]: images/VFP/fooditems/vfp_crafting_raw_veggies.png
[label_raw_vegetables]: images/VFP/fooditems/vfp_label_raw_veggies.png
[smelting_raw_vegetables]: images/VFP/fooditems/vfp_smelting_raw_veggies.png
[roasted_vegetables]: images/VFP/fooditems/vfp_smelted_roasted_veg.png
[label_roasted_vegetables]: images/VFP/fooditems/vfp_label_roasted_veggies.png
[craft_roasted_veg_portion]: images/VFP/fooditems/vfp_crafting_roasted_veg_portions.png
[label_roasted_veg_portion]: images/VFP/fooditems/vfp_label_roasted_veg_portion.png

[cleaning_mushroom]: images/VFP/fooditems/vfp_crafting_cleaned_fungi.png
[label_clean_mushroom]: images/VFP/fooditems/vfp_label_cleaned_fungi.png
[roasting_pumpkin_seeds]: images/VFP/fooditems/vfp_crafting_roasted_pumpkin_seeds.png
[label_pumpkin_seeds]: images/VFP/fooditems/vfp_label_roasted_pumpkin_seeds.png
[roasting_sunflower_seeds]: images/VFP/fooditems/vfp_crafting_roasted_sunflower_seeds.png
[label_sunflower_seeds]: images/VFP/fooditems/vfp_label_roasted_sunflower_seeds.png

[chopped_alliums]: images/VFP/fooditems/vfp_crafting_chopped_alliums.png
[label_chopped_alliums]: images/VFP/fooditems/vfp_label_chopped_alliums.png
[caramelized_alliums]: images/VFP/fooditems/vfp_crafting_caramelized_alliums.png
[label_caramelized_alliums]: images/VFP/fooditems/vfp_label_caramelized_alliums.png
[sauteed_alliums_shrooms]: images/VFP/fooditems/vfp_crafting_sauteed_alliums_mushrooms.png
[label_sauteed_alliums_shrooms]: images/VFP/fooditems/vfp_label_sauteed_alliums_mushrooms.png

[steamed_cactus_hearts]: images/VFP/fooditems/vfp_crafting_cactus_hearts.png
[label_steamed_cactus_hearts]: images/VFP/fooditems/vfp_label_cactus_hearts.png
[crafting_cactus_pads]: images/VFP/fooditems/vfp_cutting_cactus_pads.png
[label_cactus_pads]: images/VFP/fooditems/vfp_label_cactus_pads.png
[smelting_raw_cactus_pad]: images/VFP/fooditems/vfp_smelting_raw_cactus_pad.png
[grilled_cactus_pad]: images/VFP/fooditems/vfp_smelted_cactus_pad.png
[label_grilled_cactus_pad]: images/VFP/fooditems/vfp_label_grilled_cactus_pad.png
[example1_use_edible_cactus]: images/VFP/fooditems/vfp_crafting_vkebabs_with_cactus.png
[example2_use_edible_cactus]: images/VFP/fooditems/vfp_crafting_deckers_with_cactus.png

[glazed_carrots]: images/VFP/fooditems/vfp_crafting_molasses_glazed_carrots.png
[label_glazed_carrots]: images/VFP/fooditems/vfp_label_molasses_glazed_carrots.png