# Upsizer Mod
As of: mc1.12.2-4.0.1 (Jan-2018)

### What The Mod Does

This mod does one thing-- it up-sizes or increases the max stack size per slot of various Minecraft items in inventories (player, chests, dispensers, etc.). Ever get frustrated that you can stack 64 anvils into a slot but only 16 eggs? Or that it's OK to stack 64 fences and gates, but only 16 signs? Well be frustrated no more! Stack your eggs to the sky (well, 64 high)! Need to carry a double-chest's worth of lava buckets? Just stack those empties to 64 and head to the nearest lava lake-- 64 lava buckets, 1 slot, done! 

![](https://media.forgecdn.net/attachments/226/710/curseforge_upsizer_gallery.png)

Out of the box, upsizer mod will up-size items that are already stackable like signs, eggs, empty buckets, etc. However, you can also up-size items that are limited to just one item per slot by default (but first, read "the warning" below). Up-sizing is not limited to vanilla Minecraft items, you can also extend the mod's configuration to up-size items from other mods. Compatible with the [StackUp! mod](https://minecraft.curseforge.com/projects/stackup).

**MC 1.12.2 Mod Requirements**
* Minecraft 1.12.2
* Forge (at least 1.12.2-13.20.1.2655)

**MC 1.11.2 Mod Requirements**
* Minecraft 1.11.2
* Forge (at least 1.11.2-13.20.0.2255)

**MC 1.8.9 Mod Requirements**
* Minecraft 1.8.9
* Forge (at least 1.8.9-11.15.1.1722)

**MC 1.8 Mod Requirements**
* Minecraft 1.8
* Forge (at least 1.8-11.14.3.1450)

### And Now, The Warning...

When deciding what you should up-size keep the following three categories of items in mind:

* **Upsize-ready (Harmless) Items** - these are items that already support multiples per slot but have some imposed limit in the interest of "fair" or "balanced" game-play or some such thing. Examples include: signs, banners, eggs, ender pearls, buckets. Up-sizing these should not trigger any issues unless there is another mod installed that requires the vanilla stack size (which would be odd but you never know).
* **Damageable Items** - these are items that can take damage and are probably limited to one-per-slot as each damage level is effectively a new type of item. Up-sizing these sort of items is most effective for storing multiple new or undamaged items. You should still only use these items with one per inventory slot. In fact, when crafting new items don't even have a damaged version in your inventory as Minecraft might merge the new items into the same slot as the damaged one(s). Examples include: tools, weapons, and armor.
* **Contained/er and other special use Items** - these items may be limited because of how they are used. Up-sizing these items is also just a way to increase your storage of unused items as Minecraft is often hard-wired to assume use of a single unstacked item at a time. Examples include: cakes, stews, filled buckets, filled potion bottles, and enchanted books.
So here it is officially, "the warning": when you up-size items that are usually limited to a single item per inventory slot, pay attention before using the stacked items as a single item (this goes for using the item directly or indirectly via crafting or smelting). Or better yet, save yourself any pain and just don't do that. Store the items stacked; always unstack to a single item before using.

#### Potion Bottles
Do NOT up-size filled potion bottles (aka water bottles) unless you don't plan to use them for brewing. Minecraft requires that the potion items have a max stack size of 1; anything else is rejected and you cannot put that item into the brewing stand's inventory slots.

#### Item Filters and Sorters With Hoppers
If you have built standard item sorters or filters with hoppers for some of the items you want to up-size, you might need to adjust your hopper filters. In particular, you will need to make sure the number of filler items you use in the filter hopper is adjusted for the new max stack size. Normally, items like eggs and ender-pearls stack to 16 and so you'd use perhaps 12 filler items in your hopper filter; if you increase the max stack size for eggs or ender-pearls, you will need to adjust the number of filler items up (the exact change, if any, would depend on you filter's design and the max stack size you've chosen).

### Configuration
You can control whether the upsizer mod will touch a particular item or particular class of item (tools, weapons) by changing its configuration file ([wabbity_upsizer.cfg](http://jwaresoftware.org/files/mcmods/upsizer/mc1.11.2-3.1/wabbity_upsizer.cfg)). Note that out-of-the-box, the mod will only check and change items in the "Harmless" category as described above. All other items require that you add or change the proper configuration option. To up-size something, you need to tell upsizer mod to both check for that item and what the new max stack size should be. Read the linked config file for an example of how to do this.