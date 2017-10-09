# VFP: Nuggets
As of: mc1.11.2-3.2.1 (Sep-2017)

Nuggets let you create bite-sized finger foods from standard Minecraft food and most of the new VFP items. There are small individual nuggets, nuggets-by-the-handful, and several nugget-based meals that include a side of Furnace Fries.

 * [Beef, Fish, Chicken nuggets](#beef-fish-chicken)
 * [Vegetable nuggets](#vegetables)
 * [Twice Fried Pork nuggets](#twice-fried-pork)
 * [Nugget Meals](#nugget-meals) with Furnace Fries

## Individual Nuggets
![][nuggets_overview]

If you like eating only cookie-sized food for some reason, you're going to love the assortment of indivdiual nuggets VFP offers. There are jerky nuggets and battered 'fried' nuggets of meat, fish, chicken, veggies, and shrooms. A single cooked nugget restores 2-3pts of food value (![][hunger_2pts] to ![][hunger_3pts]).

### Beef, Fish, Chicken

The steak, fish, and chicken nuggets are basically prepared portions of beef, fish (salmon, squid, or cod), and chicken. You'll need a [Cutter][pg_miscitems] to cut up the larger-sized food item; then add either Jerky Rub Mix or Frying Batter Mix before smelting.

#### 1: Create nugget-sized portions
![][beef_portions] -or- ![][salmon_portions] -or- ![][chicken_portions]

Note that you can create "Bit o'" portions of just about any standard fish, poultry, or meat item including VFP's custom drops. By directly smelting the raw portions (no additional prep), you'll get generic Any Jerky bites.

#### 2: Prepare with batter or jerky-rub
![Raw Battered Beef Portions][battered_beef_portions] **+** ![Smelting][smelting] **=** ![Steak Nugget][label_steak_nugget]

![Raw Steak Jerky][jerky_beef_portions] **+** ![Smelting][smelting] **=** ![Steak Jerky][label_steak_jerky]

**[^Back To Top^](#)**

### Vegetables

The veggie nuggets are a bit more involved as Minecraft does not have any green vegetables except _maybe_ carrots if orange is the next green. If you've got additional food mods like Harvestcraft, RealWorld, or Caribbean Food Pantry, you can create veggie nuggets from raw items like zucchini, broccoli, eggplant, and okra. Without such a mod, you can make veggie nuggets only from VFP's own [Cactus Pads][pg_veggies] as shown below.

![Battered Veggie Nuggets][battered_veggie_nuggets] **+** ![Smelting][smelting] **=** ![][label_veggie_nuggets_1]

With other food mods present, additional vegetable combinations for nugget nirvana become possible. Any food item  registered under `ingredientVegNugget` will work; for example:

![Battered Veggie Nuggets RealWorld][veggie_nugget_rew] (a RealWorld option)

![Battered Veggie Nuggets Harvestcraft][veggie_nugget_hvc] (a Harvestcraft option)

#### Mushrooms (nature's nuggets)
You can make mushroom nuggets with any item registered under `foodMushroom`. VFP takes care of the builtin red and brown mushrooms. The example below shows standard mushrooms, VFP's cleaned mushroom, and another mod's mushroom.

![Battered Mushrooms][battered_mushrooms] **+** ![Smelting][smelting] **=** ![][label_fried_mushroom]

**[^Back To Top^](#)**

### Twice Fried Pork
You can create super crunchy, super delicious "twice fried" porkchop nuggets with a cooked porkchop and batter mix. The nuggetification and battering are done in a single step as shown below. Smelt for the final bites which retain the full 8pts food value (![][hunger_8pts]) of the underlying porkchop.

![Battered Porkchop][battered_porkchop] **+** ![Smelting][smelting] **=** ![][label_twice_fried_bites]

**[^Back To Top^](#)**

## Nugget Meals
![][nugget_meals_overview]

You can combine nuggets with some kind of french fried starch sticks ('Furnace Fries') to make a heftier meal. VFP can create three(3) types of fries using vanilla items: Potato, Carrot, and Klingon. If you've got other mods installed you might be able to craft other flavors like Sweet Potato or Cassava as well. Every nugget and fries meal restores 9pts (![][hunger_9pts]) of food value with the same saturation as cooked steak.

#### 1: Make some furnace fries

![Crafting Potato Fries][potato_fries] **+** ![Smelting][smelting] **=** ![][label_potato_fries]

![Crafting Klingon Fries][klingon_fries]

#### 2: Create your meal combo!
The recipe template is the same for most of the meals: you need three(3) nuggets of the same type (calamari, steak, mushroom, chicken, etc.), a side of furnace fries, and a piece of _standard_ paper as a wrapper.

![Crafting Calamari Nuggets and Fries][calamari_and_fries] ![][label_calamari_and_fries]

For the Veggie Nuggets meal, you must use VFP's Klingon Fries.

![Crafting Veggie Nuggets and Fries][veggie_nuggets_and_fries] ![][label_veggie_nuggets_and_fries]

**Tip:** You can also combine many of the fried nuggets with a [stuffed potato][pg_tatoes] to create over-stuffed potatoes. 

**[^Back To Top^](#)**

[pg_portions]: VFP-Portions
[pg_miscitems]: VFP-MiscItems
[pg_tatoes]: VFP-Tatoes
[pg_veggies]: VFP-Veggies

[smelting]: images/icon_smelting.png
[hunger_2pts]: images/HUD/hunger_2pts.png
[hunger_3pts]: images/HUD/hunger_3pts.png
[hunger_6pts]: images/HUD/hunger_6pts.png
[hunger_8pts]: images/HUD/hunger_8pts.png
[hunger_9pts]: images/HUD/hunger_9pts.png

[nuggets_overview]: images/VFP/fingerfood/vfp_nuggets_overview.png
[nugget_meals_overview]: images/VFP/fingerfood/vfp_nugget_meals_overview.png

[beef_portions]: images/VFP/fingerfood/vfp_crafting_beef_portions.png
[salmon_portions]: images/VFP/fingerfood/vfp_crafting_salmon_portions.png
[squid_portions]: images/VFP/fingerfood/vfp_crafting_squid_portions.png
[chicken_portions]: images/VFP/fingerfood/vfp_crafting_chicken_portions.png

[battered_beef_portions]: images/VFP/fingerfood/vfp_crafting_battered_beef_portions.png
[label_steak_nugget]: images/VFP/fingerfood/vfp_label_fried_steak_nugget.png
[jerky_beef_portions]: images/VFP/fingerfood/vfp_crafting_jerky_beef_portions.png
[label_steak_jerky]: images/VFP/fingerfood/vfp_label_steak_jerky_nugget.png

[battered_veggie_nuggets]: images/VFP/fingerfood/vfp_crafting_battered_veggies.png
[label_battered_veggie_nuggets]: images/VFP/fingerfood/vfp_label_battered_veggies.png
[veggie_nugget_hvc]: images/VFP/integration/vfp_crafting_battered_veggies_hvc.png
[veggie_nugget_rew]: images/VFP/integration/vfp_crafting_battered_veggies_rew.png
[label_veggie_nuggets]: images/VFP/fingerfood/vfp_label_veggie_nuggets.png
[label_veggie_nuggets_1]: images/VFP/fingerfood/vfp_label_veggie_nuggets_x.png
[battered_mushrooms]: images/VFP/fingerfood/vfp_crafting_battered_mushrooms.png
[label_fried_mushroom]: images/VFP/fingerfood/vfp_label_fried_mushroom.png
[battered_porkchop]: images/VFP/fingerfood/vfp_crafting_battered_porkchop_portions.png
[label_twice_fried_bites]: images/VFP/fingerfood/vfp_label_twice_fried_pork_bites.png

[potato_fries]: images/VFP/fingerfood/vfp_crafting_potato_fries.png
[klingon_fries]: images/VFP/fingerfood/vfp_crafting_klingon_fries.png
[label_potato_fries]: images/VFP/fingerfood/vfp_label_potato_fries.png

[steak_nuggets_and_fries]: images/VFP/fingerfood/vfp_crafting_steaknuggets_fries_meal.png
[label_steak_nuggets_and_fries]: images/VFP/fingerfood/vfp_label_steaknuggets_fries_meal.png
[calamari_and_fries]: images/VFP/fingerfood/vfp_crafting_calamari_fries_meal.png
[label_calamari_and_fries]: images/VFP/fingerfood/vfp_label_calamari_fries_meal.png
[veggie_nuggets_and_fries]: images/VFP/fingerfood/vfp_crafting_veggienuggets_fries_meal.png
[label_veggie_nuggets_and_fries]: images/VFP/fingerfood/vfp_label_veggienuggets_fries_meal.png
