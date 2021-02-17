As of: mc1.12.2-4.3 (Dec-2018)

## Tough As Nails (TAN)
![][label_waterbottle_thirst]

VFP integrates automatically with the ToughAsNails mod. You can disable all integration by turning off a couple of configuration options: `integration/tan/auto_integrate` and `general/treat_raw_water`.

The key areas of integration are:
  * Most liquid items, including soups and stews, quench some level of thirst
  * Soups, stews, and chowders can be reheated to help warm the player up to 8mins
  * Juices can be chilled to help cool the player up to 4mins
  * Sno-cones can be consumed at anytime to cool the player slightly
  * A craft-only item, Potable Water, is added to use in food recipes that require water buckets
  * TAN's Purified water can be used in all VFP recipes where water (bottle or bucket) is needed

### Potable Water
Potable water is a bucket of water that has been treated in some fashion to make it safe for consumption. By default you can use VFP's bit o' heat to "boil" a regular water bucket, TAN's own charcoal filter to filter a bucket of water, or PinklySheep's Bleaching Powder to disinfect the water.

![Crafting Potable Water][crafing_potable_water_bucket] Any universal bucket of water works...

Potable water is equivalent to TAN's Purified Water bucket but is directly consumable and is a very effective way to cooldown or warm up for an extended amount of time (up to 8 mins). However, there is a significant use cooldown for potable water so you can drink it in an emergency, but it's not really a good way to manage your thirst or body temperature. Potable water is meant for crafting food items.

![][label_potable_water_thirst]

If TAN is present, all water used for food recipes should trace from a potable water source. This means you are no longer able to directly fill empty bottles by right-clicking a water source; you'll need to treat a bucket of water and fill the bottles from that. Use JEI to see all the TAN-specific changes to the basic VFP recipes.

![][crafing_water_bottles_1of2] -or- ![][crafing_water_bottles_2of2]

### Temperature
![][label_warming_food_effect]  ![][label_cooling_food_effect]

You can (re)heat some foods and chill some drinks to provide relief from damaging cold and heat. In particular, all broths, soups, chowders, and stews (including their meal combos) can be easily reheated with a bit o' heat on a player's craft grid. If consumed, the warm food gives you a "Warming Food" buff of up to 2 levels, the same as two pieces of wool armor. Reheated food remains effective for up to 8 mins after it's been reheated; the amount of time left is shown in its tooltip. 

![Crafting Heated Cave Stew][reheating_stew_1of] Also has saturation boost!

Currently only VFP's juices can be chilled to provide a cooling effect. You need a TAN ice cube to cool down your juice. Juices will cool your temperature between 1-2 levels for up to 4 mins. The fortified juices like Cactus Juice and Ugli Fruit Drink are the best thirst quenchers and invigorating chilled drinks (non-TAN). Sno-cones are a cheaper but less effective way to cooldown; they have a builtin 1-level cooling effect that lasts for 2 mins.

![Crafting Chilled Cactus Juice][chilling_cactus_juice]

#### Take Note
  * Both heated and chilled items will lose their temperature differentials if held or kept in your hotbar. 
  * If you're traveling without supporting armor, it's best to heat or chill an item just before you consume it, as once heated or chilled, items no longer stack until they reset back to their normal state. 
  * Items can be reheated or rechilled indefinitely without any change to their food stats. 
  * Regardless of your hunger level, you can always consume a cold drink if you're very hot or a warmed soup if you're very cold.
  * Both Warming Food and Cooling Food are fortified potion effects which stick even if you drink a bucket of milk.

### Recipe Tweaks

Unless disabled, VFP adds a recipe to craft ice cubes from a block of ice using a bit o' heat so you avoid having to break ice blocks to get cubes. 

![Crafting Ice Cubes][crafting_ice_cubes]

TAN's purified water can be collected and kept in tanks for mass storage. If there is a VFP recipe that does not accept the purified water bucket directly, use the conversion recipe below (and create an issue).

![Converting Purified water bucket to Potable water][crafting_potable_from_purified]

**[^Back To Top^](#)**

[arrow_right]: images/HUD/arrow_right.png

[crafing_potable_water_bucket]: images/VFP/integration/vfp_crafting_potable_water.png
[label_potable_water_thirst]: images/VFP/integration/vfp_label_potable_bucket_thirst_TAN.png
[label_waterbottle_thirst]: images/VFP/integration/vfp_label_waterbottle_thirst_TAN.png
[crafing_water_bottles_1of2]: images/VFP/integration/vfp_crafting_bottled_water_TAN_2of.png
[crafing_water_bottles_2of2]: images/VFP/integration/vfp_crafting_bottled_water_TAN_3of.png

[label_warming_food_effect]: images/VFP/integration/vfp_label_warming_food_TAN.png
[label_cooling_food_effect]: images/VFP/integration/vfp_label_cooling_food_TAN.png

[reheating_stew_1of]: images/VFP/integration/vfp_crafting_reheated_stew_TAN_1of.png
[chilling_cactus_juice]: images/VFP/integration/vfp_crafting_chilled_juice_TAN.png
[label_chilled_cactus_juice]: images/VFP/integration/vfp_label_chilled_juice_TAN.png

[crafting_ice_cubes]: images/VFP/integration/vfp_crafting_icecubes_TAN.png
[crafting_potable_from_purified]: images/VFP/integration/vfp_crafting_potable_water_from_purified_TAN.png
