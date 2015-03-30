## 2015/03/29

The stuff I need is going to be in: `src/minecraft/net/minecraft/item/crafting`.

Interesting files in this package:
 * *CraftingManager.java* looks like the master list of items that can be produced on a crafting table. I don't see *FurnaceRecipes.java* mentioned in this file. Naïvely, I'd say it's going to be necessary to work those out too, and that kind of sucks.