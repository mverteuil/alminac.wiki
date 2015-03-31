2015/03/31
----------

I'm now at the stage where it's going to be important to figure out how I want to represent the data that I mine. That will be a guideline for how to slice and dice the raw data. 

In lines like this:
```java
addRecipe(new ItemStack(Blocks.brick_block, 1), new Object[] {"##", "##", '#', Items.brick});
```

The constituent parts are:
 - `addRecipe`
   - `new ItemStack`
     - `Blocks.brick_block`
     - `1`
   - `new Object[]`
     - `##`, `##`
     - `#`
       - `Items.brick`
     

 
