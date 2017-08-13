# VFP: Sandwiches
As of: mc1.11.2-3.2 (Aug-2017)

VFP contains four kinds of sandwiches: stuffed rolls or turnovers (read the [Bakery Items page][breads_overview_desc] for details), pocket sandwiches, simple something-between-two-slices-of-bread sandwiches and, "N-Deckers" or multi-use sandwiches.

 * [Pocket Sandwiches](#pocket-sandwiches)
 * [Simple Sandwiches](#simple-sandwiches)
 * [Decker Sandwiches](#decker-sandwiches)
   * [Packaged Deckers](#packaged-deckers)
   * [King Me!](#king-me-deckers)

#### Sandwich Bread
Most of the sandwiches described on this page use simple [Sandwich Bread][breads_overview_desc]. Most of the recipes will also work with standard Minecraft bread and bread from other mods provided those modded items are registered under the `foodBreadSandwich` id in the Forge registry.  Read the VFP [Food Dictionary][food_dictionary_desc] page for more information. Our pocket sandwiches use Flat Bread Pockets which are crafted like so from Flat Bread:

![Crafting two pockets][crafting_flatbread_pockets] ![][label_flatbread_pockets]

**[^Back To Top^](#)**

## Pocket Sandwiches
![Pocket Sandwiches Pictured][pocket_sandwiches]

You make pocket sandwiches by stuffing a Flat Bread Pocket with a filling like a scambled eggs mix or some roasted vegetables. There are six different pocket sandwiches you can make with vanilla-based VFP food items. With modded vegetables and other goodies (spinach, tofu, avocado, etc.) you have even more choices. 

#### Eggwich Pockets
Most of the vanilla-based recipes are "egg-wiches" based on eggs, using the basic template recipe shown below. Change the two ingredients in the pink slots to change the type of crafted sandwich. Each recipe makes one sandwich that restores 8 food points (![][hunger_8pts]) and requires no smelting.

![Basic Eggwich Recipe][crafting_eggwich] General "egg-wich" recipe.

The recipe for the Egg and Mushroom pocket (any `foodMushroom`) is shown below. Recipes for Steak (Bits o' Raw Beef), Ham (Bits o' Ham), SPaM (Bits o' SPaM), and Spinach (any `foodSpinach`) eggwich pockets are also available.

![Crafting Mushroom Eggwich][crafting_mushroom_eggwich] ![][label_mushroom_eggwich]

#### Other Pockets
The recipes for the [Roasted Veggies][vegetables_overview_desc] pocket and the Grilled Fish Salad pocket are different from the egg-wich template. All of the ingredients are prepared separately and just combined to stuff the pocket bread. The food value is the same as an egg-wich.

![Crafting Veggie Pocket][crafting_veg_pocket] ![][label_veg_pocket]

![Crafting FishSalad Pocket][crafting_fishsalad_pocket] ![][label_fishsalad_pocket]

**[^Back To Top^](#)**

## Simple Sandwiches
![Simple Sandwiches Pictured][simple_sandwiches]

VFP adds several sandwiches that use some of the new ingredients from the mod. For instance, there  is a Cheese Sandwich, a Fried Egg Sandwich, and a Batty Burger! among others. You can create batches of 3 sandwiches or individual ones on your player craft grid. Depending on the kind of sandwich, a simple sandwich can restore between 6 food points (![][hunger_6pts]) and 8 food points (![][hunger_8pts]).

![Crafting Batch of Cheese Sandwiches][crafting_cheese_sandwiches] ![][label_cheese_sandwich]

![Crafting Batch of Ham and Egg Sandwiches][crafting_hamnegg_sandwiches] ![][label_hamnegg_sandwich]

Crafting a single sandwich requires a Bit o' Bread which you can make by cutting up a loaf of any sandwich bread. You can also use buttered bread slices or flat bread pockets.

![Making Bread Slices][crafting_breadslices] ![][label_breadslices]

![][crafting_spamNegg_sandwich] ![][label_spamNegg_sandwich]

![Crafting One Sandwich][crafting_friedegg_sandwich] ![][label_friedegg_sandwich]

**[^Back To Top^](#)**

## Decker Sandwiches
![Decker Sandwiches Pictured][decker_sandwiches]

The final category of VFP sandwiches is the N-Decker or just "Decker" sandwiches. Decker sandwiches are multi-use adhoc sandwiches you create from whatever food ingredient you want (within certain criteria that depends on the type of decker sandwich). The most general decker recipe layout is shown below; a sandwich bread and Decker Press must be put as shown. Only the pinkish slots are required to create a sandwich.

![Decker Sandwich Craft Template][gen_decker_craft_template] General "decker" recipe.

|Key |Ore Ids|Description|
|:---:|:---|:---|
|**B**| `foodBreadSandwich`| **Required.** Any whole sandwich bread like regular bread, Enriched Bread, or Potato Bread. Also accepts a whole Flat Bread. |
|**P**|`foodTofu`, `foodCheese`, `foodProteinCooked` | **One required.** A Protein such as VFP's cheese, all cooked standard and VFP meats, soy protein (modded tofu), "meat dishes" like VFP's meat and fish kebabs and (modded) meatloaf, etc. Also accepts VFP's Roasted Cactus Pads or Roasted Vegetables to allow for vegetarian sandwiches with only standard game foods. |
|**V**| `foodKebabVeggie`, `foodLightGreens` | **All optional.** A Vegetable or Green Salad ingredient including VFP's own Veggie Kebabs and Roasted Vegetables. |
|**C**| `ingredientCondiment` | **All optional.** Any condiment like ingredient such as Mayonnaise, ketchup (modded), or even a Bit o' Salt. |

All generic deckers look the same. Their textures pay homage to the sandwich found in [TerraFirmaCraft (TFC)][link_tfc] after which all deckers are patterned. The resulting decker's tooltip contains an alphabetized summary of its contents and the food value it has left.

![][craft_gen_decker_3] -or- ![][craft_gen_decker_2] -or-

![][craft_gen_decker_1] -or- ![][craft_gen_decker_4] -or-...

The food value of the final sandwich depends on the food value of the combined ingredients with a per-use portion estimated to be that of a standard loaf of bread or 5 food points (**N x** ![][hunger_5pts]). The sandwich's final saturation is a proportion weighted sum of its ingredient saturations. If the sandwich has some complexity, VFP adds an "Effort Bonus" of 4pts at saturation 1.

![][label_gen_decker_3] -vs- ![][label_gen_decker_2]

### Mod Integration

VFP integrates many of the following mods' food or crop items automatically: Pam's HarvestCraft, 10pak's RealWorld, Aquaculture, and Animania. If your favorite item is missing (it should fit into one of the food categories described in the table above), you can raise an enhancement request.

##### CookingForBlockheads
Because deckers use a custom dynamic recipe, it's not possible for CookingForBlockheads to know how to make every combination of possible deckers based on your cabinets' contents! Besides, the whole point of the decker sandwich is to let _you_ decide what to put in your sandwich from stuff you've got handy, not food the VFP authors think would make a good sandwich!

##### The Spice of Life
If you're using the SoL mod with diminishing returns, each use of any multi-use food including decker sandwiches still counts towards your totals for that food or the food's group! This greatly reduces the utility of adhoc deckers unless you create a custom formula for them (`vanillafoodpantry:decker:0` and `vanillafoodpantry:decker:3`).

**[^Back To Top^](#)**

### Packaged Deckers
There are several pre-packaged decker sandwiches in the mod. These deckers each have a unique predefined recipe and don't rely on the general decker layout. If you don't use many modded foods and crops, the packaged deckers may be all you need.

![Crafting a chicken decker][chikin_decker] ![][label_chikin_decker]

![Crafting an onion steak decker][onion_steak_decker] ![][label_onion_steak_decker]

![Crafting a cuban decker][cuban_decker] ![][label_cuban_decker]

There is also a pre-packaged Cheese Steak Decker and a Roasted Mutton Decker.

**[^Back To Top^](#)**

#### The Lumberjack
This is an insane sandwich; but it's a good craziness. The original that humans actually consume (as seen in a diner stop on a very long roadtrip) is even more eye-poppingly artery clogging! Based on vanilla ingredients, the minimum food value of this decker is 37 points (**6x** ![][hunger_6pts]) with saturation as good as a golden carrot. If you switch the bread to VFP's enriched bread or other sandwich bread, you can pack even more value into a single sandwich.

![Crafting a Lumberjack decker sandwich][lumberjack_decker] ![][label_lumberjack_decker]

You don't have to use Pink Mash specifically to make this decker. If you have a mod that defines items under `foodBreadSandwich`, `foodMashedpotato`, `foodEggFried`, or `foodRedMeatCooked` you can use those items. VFP takes care of integration with Harvestcraft. Note that you _do_ need to use VFP's Grilled Cactus Pad.

![Crafting a Lumberjack decker with Harvestcraft][lumberjack_decker_HVC] (Possible Harvestcraft variant)

**[^Back To Top^](#)**

### King-Me! Deckers
A King-Me! decker is made by stacking other sandwiches on top of each other (checkers or draughts style hence the name "king-me!"). You're allowed to stack up to three(3) edible sandwiches of any kind provided they've been registered under `foodSandwich`. The Decker Press MUST be placed in the bottom-rightmost slot just as you do for general decker sandwiches.

![Crafting a 'King Me' decker sandwich][kingme_decker] ![][label_kingme_decker]

There is a limit to the total food value of a King-Me decker sandwich as well as a limit to the food value of other _decker_ sandwiches that you can use as ingredients. A decker sandwich (of any kind) cannot have a food value of 26pts or higher to be used in a King-Me decker. A King-Me decker sandwich itself can only have a total food value of 80pts (or 10 cooked steaks, **10x** ![][hunger_8pts]) at most.

![Crafting a 'King Me' decker of other deckers][kingme_decker_decker] ![][label_kingme_decker_decker]

You can use other modded sandwiches in a King Me decker like the generic deckers. Below are some examples from the Harvestcraft and RealWorld mods.

![][kingme_decker_HVC] A foot-long, fish taco, and chicken sandwich arrive on deck...

![][kingme_decker_ReW] ![][label_kingme_decker_ReW] 

**[^Back To Top^](#)**

[link_tfc]: http://wiki.terrafirmacraft.com/Food
[portions_overview_desc]: VFP-Portions
[foodpowders_overview_desc]: VFP-Powders
[cheese_overview_desc]: VFP-Produce
[milk_products_desc]: VFP-Produce
[breads_overview_desc]: VFP-Bakery
[food_dictionary_desc]: VFP-FoodDictionary
[vegetables_overview_desc]: VFP-Veggies

[smelting]: images/icon_smelting.png
[hunger_5pts]: images/HUD/hunger_5pts.png
[hunger_6pts]: images/HUD/hunger_6pts.png
[hunger_8pts]: images/HUD/hunger_8pts.png

[pocket_sandwiches]: images/VFP/sandwiches/vfp_pocket_sandwiches_overview.png
[crafting_flatbread_pockets]: images/VFP/sandwiches/vfp_crafting_flatbread_pocket.png
[label_flatbread_pockets]: images/VFP/sandwiches/vfp_label_flatbread_pocket.png
[crafting_eggwich]: images/VFP/sandwiches/vfp_crafting_eggwich_template.png
[crafting_mushroom_eggwich]: images/VFP/sandwiches/vfp_crafting_mushroom_eggwich.png
[label_mushroom_eggwich]: images/VFP/sandwiches/vfp_label_mushroom_eggwich.png
[crafting_fishsalad_pocket]: images/VFP/sandwiches/vfp_crafting_fishsalad_pocket.png
[label_fishsalad_pocket]: images/VFP/sandwiches/vfp_label_fishsalad_pocket.png
[crafting_veg_pocket]: images/VFP/sandwiches/vfp_crafting_veggie_pocket.png
[label_veg_pocket]: images/VFP/sandwiches/vfp_label_veggie_pocket.png

[simple_sandwiches]: images/VFP/sandwiches/vfp_simple_sandwiches_overview.png
[crafting_cheese_sandwiches]: images/VFP/sandwiches/vfp_crafting_cheese_sandwichesx3.png
[label_cheese_sandwich]: images/VFP/sandwiches/vfp_label_cheese_sandwich.png
[crafting_hamnegg_sandwiches]: images/VFP/sandwiches/vfp_crafting_hamNegg_sandwichesx3.png
[label_hamnegg_sandwich]: images/VFP/sandwiches/vfp_label_hamNegg_sandwich.png
[crafting_friedegg_sandwich]: images/VFP/sandwiches/vfp_crafting_friedegg_sandwich.png
[label_friedegg_sandwich]: images/VFP/sandwiches/vfp_label_friedegg_sandwich.png
[crafting_breadslices]: images/VFP/sandwiches/vfp_crafting_bread_slices.png
[label_breadslices]: images/VFP/sandwiches/vfp_label_bread_slices.png
[crafting_spamNegg_sandwich]: images/VFP/sandwiches/vfp_crafting_spamNegg_sandwich.png
[label_spamNegg_sandwich]: images/VFP/sandwiches/vfp_label_spamNegg_sandwich.png

[decker_sandwiches]: images/VFP/sandwiches/vfp_decker_sandwiches_overview.png
[gen_decker_craft_template]: images/VFP/sandwiches/vfp_crafting_decker_template.png
[craft_gen_decker_1]: images/VFP/sandwiches/vfp_crafting_generic_decker_1.png
[label_gen_decker_1]: images/VFP/sandwiches/vfp_label_generic_decker_1.png
[craft_gen_decker_2]: images/VFP/sandwiches/vfp_crafting_generic_decker_2.png
[label_gen_decker_2]: images/VFP/sandwiches/vfp_label_generic_decker_2.png
[craft_gen_decker_3]: images/VFP/sandwiches/vfp_crafting_generic_decker_3.png
[label_gen_decker_3]: images/VFP/sandwiches/vfp_label_generic_decker_3.png
[craft_gen_decker_4]: images/VFP/sandwiches/vfp_crafting_generic_decker_4.png
[label_gen_decker_4]: images/VFP/sandwiches/vfp_label_generic_decker_4.png

[chikin_decker]: images/VFP/sandwiches/vfp_crafting_chikin_decker2.png
[label_chikin_decker]: images/VFP/sandwiches/vfp_label_chikin_decker.png
[cuban_decker]: images/VFP/sandwiches/vfp_crafting_cuban_decker.png
[label_cuban_decker]: images/VFP/sandwiches/vfp_label_cuban_decker.png
[onion_steak_decker]: images/VFP/sandwiches/vfp_crafting_steak_decker2.png
[label_onion_steak_decker]: images/VFP/sandwiches/vfp_label_steak_decker.png
[lumberjack_decker]: images/VFP/sandwiches/vfp_crafting_lumberjack_decker.png
[lumberjack_decker_HVC]: images/VFP/sandwiches/vfp_crafting_lumberjack_decker_HVC.png
[label_lumberjack_decker]: images/VFP/sandwiches/vfp_label_lumberjack_decker.png
[kingme_decker]: images/VFP/sandwiches/vfp_crafting_kingme_decker.png
[label_kingme_decker]: images/VFP/sandwiches/vfp_label_kingme_decker.png
[kingme_decker_decker]: images/VFP/sandwiches/vfp_crafting_kingme_decker_of_deckers.png
[label_kingme_decker_decker]: images/VFP/sandwiches/vfp_label_kingme_decker_of_deckers.png

[kingme_decker_HVC]: images/VFP/sandwiches/vfp_crafting_kingme_decker_HVC.png
[kingme_decker_ReW]: images/VFP/sandwiches/vfp_crafting_kingme_decker_ReW.png
[label_kingme_decker_ReW]: images/VFP/sandwiches/vfp_label_kingme_decker_ReW.png