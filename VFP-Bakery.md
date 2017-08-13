# VFP: Bakery Items
As of: mc1.11.2-3.2 (Aug-2017)

VFP's bakery items range from simple cookies you can craft on your player's grid and eat immediately to hefty specialty breads and egg pies that include 5-6 ingredients and require smelting.

 * [Flour and Dough](#flour-and-dough)
 * [Eggs and Sugar](#eggs-and-sugar)
 * [Breads](#breads)
   * [Rolls](#mini-breads-and-rolls)
   * [Sandwich Breads](#sandwich-breads)
   * [Specialty Breads](#specialty-breads)
 * [Cookies](#cookies)
 * [Muffins](#muffins)
 * [Egg Pies](#egg-pies)
    * [Fish Pie](#fish-pie)

## Flour and Dough
All of the baked goods in the mod use Flour or Dough. Flour is made from crafting wheat with some Drying Agent and Dough is made from crafting Flour, Leavening, and a Bit o' Water. Most of the recipes will also work with any other food mod's flour and dough provided those items are registered under the `foodFlour` and `foodDough` ids in the Forge registry.

![Wheat Flour Recipe][simple_wheat_flour] ![][flour_label]

![Simple Dough Recipe][plain_dough] ![][dough_label]

##### Getting Xp
With the exception of Cookies, all of the recipes using Dough or Flour create raw or unbaked items that you must smelt to get the final edible product; you cannot eat unbaked bread or raw dough. Having you smelt the unbaked item is intentional as it lets you gain experience points (Xp) when you smelt batches of sufficient size. This smelting Xp is in addition to the Xp you get from _crafting_ the item.

![Smelting Icon][smelting] Icon used to show smelting is required.

## Eggs and Sugar
When a recipe calls for a raw egg, you can use a standard chicken egg or substitute any mod's raw egg provided it's been registered under the `foodSimpleEgg` id in the Forge registry. When a recipe calls for sugar, you can use a standard sugarcane sugar or substitute a sugar-free equivalent item provided it's been registered under the `ingredientSweetener` id in the same registry. Read the [Food Dictionary][food_dictionary_desc] page for more information.

## Breads
There are three categories of breads: [Mini-breads or Rolls](#mini-breads-and-rolls), [Simple Breads](#sandwich-breads) for sandwiches, and [Specialty Breads](#specialty-breads). All recipes produce unbaked items that require smelting. Many of the bread recipes require food powders; read the [Food Powders][foodpowders_overview_desc] page to learn how to make these ingredients.  

### Mini-breads and Rolls
![Mini-breads Overview Picture][minibreads_overview_picture]

Mini-breads or rolls serve a couple purposes (get it?...rolls serving roles): they're either smaller portions of bread you can eat like a snack, or they're standalone mini-meals that let you ration an expensive ingredient into multiple portions, or they're a new way to use an easy-to-obtain food resource such as chicken eggs or sugar. 

The easiest roll to make is Fried Dough. Just create some Dough, smelt it, BAM! Food(![][hunger_3pts])! 

![Simple Dough Recipe][plain_dough] + ![Smelting][smelting] = ![][fried_dough_label]

Equally easy is Sweet Dough. Just take a dough ball, add some sugar or sugar substitute, smelt it, BAM! More Food! This is an easy way to use dough to create a long-lasting snack item(![][hunger_4pts]).

![Sweet Dough Recipe][sweet_dough] + ![Smelting][smelting] = ![][fried_sweet_dough_label]

If these two are not nutritious enough, and let's face it they really aren't, try the Egg-Stuffed Roll. Just take a dough ball, stick an egg in it, smelt it, BAM! Serious Food(![][hunger_7pts])!

![Egg Stuffed Roll Recipe][unbaked_egg_stuffed_roll] + ![Smelting][smelting] = ![][egg_stuffed_roll_label] WAY better use of chickens!

You can make a Flatbread as a one-for-one substitute for regular bread based on nutrition(![][hunger_5pts]). You also need Flatbread to make [Flatbread Sandwiches][sandwiches_overview_desc]. To make Flatbread just take a dough ball and flatten it with a Jar of Sand; smelt the raw dough, eat!

![Flat Bread Recipe][raw_flat_bread] + ![Smelting][smelting] = ![][flat_bread_label]

Finally, for the roll connoisseurs, there is the Meat-Stuffed Roll and the Cheesy Roll. The Meat-Stuffed Roll is an easy way to get a new food that uses standard meats and potatoes (any [Meat Portion][portions_overview_desc] is usable), while a Cheesy Roll is another way to use your [Homemade Cheese][cheese_overview_desc]. In both cases, you get two rolls per recipe with each roll having nutrition similar to a whole roast chicken(![][hunger_6pts])! 

![Cheesy Roll Recipe][unbaked_cheese_roll] + ![Smelting][smelting] = ![][cheese_roll_label]

![Meat Stuffed Roll Recipe][unbaked_meat_stuffed_roll] + ![Smelting][smelting] = ![][meat_stuffed_roll_label]

If you use a mod like The Spice Of Life that _requires_ food variety, rolls give you a quick way to create different foods from Dough easily. Once you've got the Dough, you can craft any of the mod's rolls in your 2x2 player crafting grid. 

**[^Back To Top^](#)**

### Sandwich Breads
![Sandwich Breads Overview Picture][simplebreads_overview_picture]

These are most like the standard bread item in Minecraft. With the exception of French Bread, all are based on the Enriched Bread's recipe: 2 dough balls, 1 raw egg, and 1 powdered milk. The mod's sandwich breads are more nutritious than standard bread, restoring between 7-18 food points with better saturation (it takes longer for your hunger to kick back in). You can use any sandwich bread as the `foodBreadSandwich` ingredient in recipes like our own [Single and Decker Sandwiches][sandwiches_overview_desc].

The staple Enriched Bread recipe is shown below; it restores 10 food points (![][hunger_10pts]) in one go, which is double that of a standard bread and on-par with cooked porkchops or steak.

![Basic Bread Recipe][enriched_bread] + ![Smelting][smelting] = ![][bread_label]

To get Potato Bread or Egg Bread just add the particular [Food Powder][foodpowders_overview_desc] to the mix in the bottom two crafting slots shown in pink below. The additional ingredients will increase the nutritional value of the final bread significantly. To ensure you don't lose food value (and time) these two breads are multi-use items which can restore their full value of 18 high saturation food points (**3x** ![][hunger_6pts]). The example below shows how to add two Potato Powders to get Potato Bread. By default, you get at least 5 food points (![][hunger_5pts]) or a standard Minecraft bread's food value every time you eat from the bread. The actual amount can be greater depending on what your actual hunger and health stats show at the time of consumption (the hungrier or more damaged you are, the more food value you can consume immediately).

![Potato Bread Recipe][potato_bread] + ![Smelting][smelting] = ![][potato_bread_label]

French Bread is a little different from the other sandwich breads because it only includes dough and [Egg Whites][misc_fooditems_overview]. French bread provides yet more breadsome variety and has a nutrition value better than standard bread, restoring 7 food points (![][hunger_7pts]) instead of 5. 

![French Bread Recipe][french_bread] + ![Smelting][smelting] = ![][french_bread_label]

**[^Back To Top^](#)**

### Specialty Breads
![Specialty Breads Overview Picture][specialbreads_overview_picture]

The specialty breads are sweetened breads; they're not meant to make sandwiches or to use as sides. Their base recipe is a sweet variation of Enriched Bread: 2 dough balls, 1 raw egg, and 1 sugar or sugar substitute. As with the sandwich breads, you adjust the bottom two ingredients to get the final bread you want. The example below shows how to add two Pumpkin Powders to get Pumpkin Bread. You can follow the same pattern for Apple Bread, Klingon Bread, and Muscle Bread. With the exception of Muscle Bread, specialty breads provide 14 food points (**3x** ![][hunger_5pts]) with decent saturation. And all specialty breads are multi-use, so you can chomp on one bread repeatedly until it's all used up.

![Pumpkin Bread Recipe][pumpkin_bread] + ![Smelting][smelting] = ![][pumpkin_bread_label]

Unlike the simple sandwich breads, the variable ingredients in specialty breads can be items other than Food Powders. For example, the Molasses Bread recipe calls for some Cocoa Powder as well as a Molasses Ball which you get from smelting Raw Sugar.

![Molasses Bread Recipe][molasses_bread] + ![Smelting][smelting] = ![][molasses_bread_label]

#### Muscle Bread

Muscle Bread is one of the mod's few Enhanced Foods; its food value is nuts at 20 food points (**4x** ![][hunger_5pts]) _and_ it gives bonus effects for enhanced combat abilities like Max Health Boost, Strength, and Damage Resistance for 2 minutes (all after removing negative effects like Weakness and Mining Fatigue). Muscle Bread is excellent to have with some Bottled Milk when you go mob hunting. To craft muscle bread, you'll need some [Muscle Mix][foodpowders_overview_desc] powder.

![Muscle Bread Recipe][muscle_bread] + ![Smelting][smelting] = ![][muscle_bread_label] & ![][muscle_bread_effects]

**[^Back To Top^](#)**

## Cookies
![Cookies Overview Picture][cookies_overview_picture]

The basic cookie recipe doesn't require any smelting and fits in your 2x2 crafting grid. There are five kinds of cookies: Sugar, Apple Sugar, Klingon, Cocoa, and Molasses. The base recipe is: 2 flours, 1 sugar or sugar substitute, and a flavor ingredient. 

![Cooke Recipe Template][cookie_template] Flavoring goes in bottom-right slot.

Each recipe produces 8 cookies, each with a food value equal to a standard Minecraft cookie (![][hunger_2pts]) which isn't very good, but hey it's a cookie! Below are some of the cookie recipes.

![Sugar Cookie Recipe][sugar_cookie] ![][sugar_cookie_label]

![Molasses Cookie Recipe][molasses_cookie] ![][molasses_cookie_label]

![Klingon Cookie Recipe][klingon_cookie] ![][klingon_cookie_label]

**[^Back To Top^](#)**

## Muffins
![Muffins Overview Picture][muffins_overview_picture]

There is only one kind of muffin in the mod, the Sweet Cheese Muffin, but it comes in three flavors: Carrot, Pumpkin, and Chocolate. The basic recipe requires some [Homemade Cheese][cheese_overview_desc] and some [Condensed Milk][milk_products_desc]. Cheese from other mods will work if they are registered under `foodCheese` in the Forge registry. The basic recipe is shown below; you add 2 Food Powders to get the final flavored muffin you want. 

![Sweet Muffin Recipe][muffin_template] Flavoring goes in left and right middle slots.

Each recipe produces 6 unbaked muffins that must be smelted to get the final edible muffin. Below is an example that adds 2 Carrot Powders to make Carrot Muffins. Note that for all that work, muffins aren't particularly nutritious, restoring only 4 food points (![][hunger_4pts]); however, their saturation is decent and it's easy to combine them with a drink like Tea or Milk for a better overall meal value. Besides, who wouldn't want to declare to their buddies in chat: "Yes I've just had a lovely meal of tea and muffins and I'm totally ready to help slay the Dragon! I've brought extras for anyone who needs them. Let's go!"

![Carrot Sweet Muffin Recipe][carrot_muffin] + ![Smelting][smelting] = ![][carrot_muffin_label]

**[^Back To Top^](#)**

## Egg Pies
![Egg Pies Overview Picture][eggpies_overview_picture]

We've saved the best for last. Egg Pies are HUUUEGE. Unlike say muffins, you get quite the payback for making an egg pie: each pie can restore a whopping 26-31 food points-- that's **6x** ![Two and a half hearts][hunger_5pts] or **3x** ![EIGHT hearts][hunger_16pts]) _and_ its high saturation means you won't get hungry for a long time. And because it's a multi-use food item, you can chomp away at an egg pie multiple times until all of its food value is used. Best of all, the main ingredient is something any player can get in ridiculous abundance with almost no effort -- eggs!

The basic recipe is: 3 raw eggs, 1 baked potato, 1 dough ball, 1 bottle of milk, and some cheese. You can substitute Powdered Cheese and/or Powdered Eggs or use another mod's versions of these two ingredients.

![Egg Pie Recipe][eggpie] + ![Smelting][smelting] = ![][eggpie_label]

There are four flavored egg pies as well: Mushroom Egg Pie, Chicken Egg Pie, Allium (or Onion) Egg Pie, and Grandma's Egg Pie. Each adds its ingredient to the left and right top slots in the basic recipe. The recipe below is how you make Grandma's Egg Pie with 2 Bits o' Ham. For mushroom pies use 2 of any mushroom or 2 Mushroom Powder. For chicken pies use 2 Bits o' Chicken. For allium pie use 2 Caramelized Allium portions.

![Grandma's Egg Pie Recipe][grandmas_eggpie] + ![Smelting][smelting] = ![][grandmas_eggpie_label]

### Fish Pie
Don't like 'em or are sick of egg pies? Got one of those fancy-pants AFK fish farms with enough fish to last like forever? Try the fish pie, in particular the Salmon Potato Pie! A fish pie has the same food value as an egg pie.

![Salmon Potato Pie Recipe][fishpie] + ![Smelting][smelting] = ![][fishpie_label]


**[^Back To Top^](#)**

[portions_overview_desc]: VFP-Portions.md
[foodpowders_overview_desc]: VFP-Powders.md
[cheese_overview_desc]: VFP-Produce.md
[sandwiches_overview_desc]: VFP-Sandwiches.md
[milk_products_desc]: VFP-Produce.md
[food_dictionary_desc]: VFP-FoodDictionary.md
[misc_fooditems_overview]: VFP-MiscFood.md

[smelting]: images/icon_smelting.png
[flour_label]: images/VFP/bread/vfp_label_flour.png
[dough_label]: images/VFP/bread/vfp_label_dough.png

[minibreads_overview_picture]: images/VFP/bread/vfp_minibreads.png
[simple_wheat_flour]: images/VFP/bread/vfp_crafting_flour.png
[plain_dough]: images/VFP/bread/vfp_crafting_dough.png
[smelting_dough]: images/VFP/bread/vfp_smelting_doughball.png
[fried_dough]: images/VFP/bread/vfp_smelted_dough.png
[sweet_dough]: images/VFP/bread/vfp_crafting_sweet_dough.png
[fried_sweet_dough]: images/VFP/bread/vfp_smelted_sweet_dough.png
[fried_dough_label]: images/VFP/bread/vfp_label_fried_dough.png
[fried_sweet_dough_label]: images/VFP/bread/vfp_label_fried_sweet_dough.png
[unbaked_egg_stuffed_roll]: images/VFP/bread/vfp_crafting_egg_stuffed_roll.png
[unbaked_egg_roll_label]: images/VFP/bread/vfp_label_unbaked_egg_stuffed_roll.png
[egg_stuffed_roll]: images/VFP/bread/vfp_smelted_egg_stuffed_roll.png
[egg_stuffed_roll_label]: images/VFP/bread/vfp_label_egg_stuffed_roll.png
[unbaked_meat_stuffed_roll]: images/VFP/bread/vfp_crafting_meat_stuffed_roll.png
[meat_stuffed_roll]: images/VFP/bread/vfp_smelted_meat_stuffed_roll.png
[meat_stuffed_roll_label]: images/VFP/bread/vfp_label_meat_stuffed_roll.png
[unbaked_cheese_roll]: images/VFP/bread/vfp_crafting_cheese_roll.png
[cheese_roll]: images/VFP/bread/vfp_smelted_cheese_roll.png
[cheese_roll_label]: images/VFP/bread/vfp_label_cheese_roll.png

[simplebreads_overview_picture]: images/VFP/bread/vfp_simplebreads.png
[french_bread]: images/VFP/bread/vfp_crafting_french_bread.png
[french_bread_label]: images/VFP/bread/vfp_label_french_bread.png
[enriched_bread]: images/VFP/bread/vfp_crafting_enriched_bread.png
[bread_label]:  images/VFP/bread/vfp_label_enriched_bread.png
[bread_recipe_template]: images/VFP/bread/vfp_crafting_enriched_bread_template.png
[potato_bread]: images/VFP/bread/vfp_crafting_enriched_potato_bread_template.png
[potato_bread_label]: images/VFP/bread/vfp_label_potato_bread.png
[unbaked_bread_label]: images/VFP/bread/vfp_label_unbaked_bread.png
[unbaked_french_bread_label]: images/VFP/bread/vfp_label_unbaked_french_bread.png
[unbaked_potato_bread_label]: images/VFP/bread/vfp_label_unbaked_potato_bread.png
[raw_flat_bread]: images/VFP/bread/vfp_crafting_flatbread.png
[flat_bread]: images/VFP/bread/vfp_smelted_flatbread.png
[flat_bread_label]: images/VFP/bread/vfp_label_flatbread.png
[flatbread_pocket]: images/VFP/sandwiches/vfp_crafting_flatbread_pocket.png

[specialbreads_overview_picture]: images/VFP/bread/vfp_specialty_breads.png
[pumpkin_bread]: images/VFP/bread/vfp_crafting_enriched_pumpkin_bread_template.png
[pumpkin_bread_label]: images/VFP/bread/vfp_label_pumpkin_bread.png
[molasses_bread]: images/VFP/bread/vfp_crafting_enriched_molasses_bread.png
[molasses_bread_label]: images/VFP/bread/vfp_label_molasses_bread.png
[muscle_bread]: images/VFP/bread/vfp_crafting_enriched_muscle_bread.png
[muscle_bread_label]: images/VFP/bread/vfp_label_muscle_bread.png
[muscle_bread_effects]: images/VFP/bread/vfp_muscle_bread_effects.png

[cookies_overview_picture]: images/VFP/bread/vfp_cookies.png
[cookie_template]: images/VFP/bread/vfp_crafting_cookie_template.png
[sugar_cookie]: images/VFP/bread/vfp_crafting_sugar_cookie.png
[sugar_cookie_label]: images/VFP/bread/vfp_label_sugar_cookie.png
[molasses_cookie]: images/VFP/bread/vfp_crafting_molasses_cookie.png
[molasses_cookie_label]: images/VFP/bread/vfp_label_molasses_cookie.png
[klingon_cookie]: images/VFP/bread/vfp_crafting_klingon_cookie.png
[klingon_cookie_label]: images/VFP/bread/vfp_label_klingon_cookie.png

[muffins_overview_picture]: images/VFP/bread/vfp_muffins.png
[muffin_template]: images/VFP/bread/vfp_crafting_sweetcheese_muffin_template.png
[carrot_muffin]: images/VFP/bread/vfp_crafting_sweetcheese_carrot_muffin.png
[carrot_muffin_label]: images/VFP/bread/vfp_label_sweetcheese_muffin_carrot.png

[eggpies_overview_picture]: images/VFP/bread/vfp_eggpies.png
[eggpie]: images/VFP/bread/vfp_crafting_eggpie.png
[eggpie_label]: images/VFP/bread/vfp_label_eggpie.png
[grandmas_eggpie]: images/VFP/bread/vfp_crafting_eggpie_grandma.png
[grandmas_eggpie_label]: images/VFP/bread/vfp_label_eggpie_grandma.png
[fishpie]: images/VFP/bread/vfp_crafting_fishpie.png
[fishpie_label]: images/VFP/bread/vfp_label_fishpie.png

[hunger_2pts]: images/HUD/hunger_2pts.png
[hunger_3pts]: images/HUD/hunger_3pts.png
[hunger_4pts]: images/HUD/hunger_4pts.png
[hunger_5pts]: images/HUD/hunger_5pts.png
[hunger_6pts]: images/HUD/hunger_6pts.png
[hunger_7pts]: images/HUD/hunger_7pts.png
[hunger_8pts]: images/HUD/hunger_8pts.png
[hunger_10pts]: images/HUD/hunger_10pts.png
[hunger_14pts]: images/HUD/hunger_14pts.png
[hunger_16pts]: images/HUD/hunger_16pts.png
[hunger_20pts]: images/HUD/hunger_20pts.png