## 2015/03/29

#### `src/minecraft/net/minecraft/item/crafting`

Interesting files in this package:
 * *CraftingManager.java* looks like the master list of items that can be produced on a crafting table. I don't see *FurnaceRecipes.java* mentioned in this file. Naïvely, I'd say it's going to be necessary to work those out too, and that kind of sucks.
 * *FurnaceRecipes.java* looks like the list of things that can be produced by smelting. I believe the deobfuscated signature for *addaddSmeltingRecipeForBlock* should be `addSmeltingRecipeForBlock(Block in, ItemStack out, float cookTime)`.

## 2015/03/30

#### `CraftingManager.java`

I'm looking for unique patterns now. I think that a reasonable good first step is to deal with CraftingManager.java recipes for now, then work out modelling and parsing others as I accumulate data.

```java
this.addRecipe(new ItemStack(Items.paper, 3), new Object[] {"###", '#', Items.reeds});
this.addShapelessRecipe(new ItemStack(Items.writable_book, 1), new Object[] {Items.book, new ItemStack(Items.dye, 1, EnumDyeColor.BLACK.getDyeColorDamage()), Items.feather});
this.addRecipe(new ItemStack(Blocks.oak_fence, 3), new Object[] {"W#W", "W#W", '#', Items.stick, 'W', new ItemStack(Blocks.planks, 1, BlockPlanks.EnumType.OAK.func_176839_a())});
this.addRecipe(new ItemStack(Items.golden_apple, 1, 0), new Object[] {"###", "#X#", "###", '#', Items.gold_ingot, 'X', Items.apple});
this.addRecipe(new ItemStack(Items.golden_apple, 1, 1), new Object[] {"###", "#X#", "###", '#', Blocks.gold_block, 'X', Items.apple});
```