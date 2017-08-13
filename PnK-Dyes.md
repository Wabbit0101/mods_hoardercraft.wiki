# PnK: Dyes
![](images/PnK/dyes_overview.png)

PinklySheep provides a small subset of pure _Dye Powders_ for your use. Several of the standard Minecraft "dye" items are dual-purpose; for instance, bonemeal acts as white dye, while cocoa beans act as brown dye. This dual-use prevents certain recipes from being possible: for example you cannot combine red and green dye to create brown dye because you'll be creating cocoa beans also. Another issue with dual-use is that it limits the source of dyes in standard Minecraft; for instance you cannot really obtain black or blue dyes except from squid (as black dye is the same as ink sacs) and lapis lazuli ore (as blue is the same as lapis gems).

## Recipes
Obtaining our dye powders requires [Bleaching Powder](PnK-BleachingOre.md). You can extract all of the basic dye powders by combining one bleaching powder with the standard Minecraft dye. It's a 1-to-3 conversion.

| Black | White | Brown |
| :---: | :---: | :---: |
| ![](images/PnK/dyes/pnk_crafting_blackdye.png) | ![](images/PnK/dyes/pnk_crafting_whitedye.png) | ![](images/PnK/dyes/pnk_crafting_browndye.png) |

| Green | Blue | 
| :---: | :---: |
| ![](images/PnK/dyes/pnk_crafting_greendye.png) | ![](images/PnK/dyes/pnk_crafting_bluedye.png) |

Alternatively, there are some additional ways to obtain some of the dye powders both from new sources and by combining our dye powders with existing dye items. 

| Black | White | Brown |
| :---: | :---: | :---: |
| ![](images/PnK/dyes/pnk_crafting_blackdye_with_coal.png) | ![](images/PnK/dyes/pnk_crafting_whitedye_from_ltgray.png) | ![](images/PnK/dyes/pnk_crafting_browndye_from_redgreen.png) |

| Green | Blue | 
| :---: | :---: |
| ![](images/PnK/dyes/pnk_crafting_greendye_from_blueyellow.png) | ![](images/PnK/dyes/pnk_crafting_bluedye_from_blackltblue.png) |

Once you have the basic dye powder, you can use it in any recipe that uses the Forge `dyeXXX` items in its definition. Note that the recipe must need the _dye_ not the alternate use (for instance must want brown dye not the cocoa bean).

![](images/PnK/dyes/pnk_crafting_limedye.png) -or- ![](images/PnK/dyes/pnk_dyeXXX_usage_1.png) -or- ![](images/PnK/dyes/pnk_dyeXXX_usage_2.png)

## Incompatibilities
If a recipe uses the Forge `dyeXXX` items in its definition, it will be able to use our dyes fine. However, some standard Minecraft recipes expect only the Minecraft dye items. For example, the shulker box dying recipe is a custom recipe that (for now) does not work with Forge's dye ids.
