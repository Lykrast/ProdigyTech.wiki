`import mods.prodigytech.atomicreshaper`

***
`addRecipe(IItemStack/IOreDictEntry in, IItemStack out, int primordium, @Optional int time)`

Adds a recipe that takes `in` as input and gives `out` in `time` ticks (at 250°C) for `primordium` Primordium units. If `time` is omitted it defaults to the config's base value.

_Note: if an item has both a valid itemstack recipe and oredict recipe, the itemstack recipe takes priority_

***
`addRecipeMulti(IItemStack in, int primordium, int time, IItemStack[] outputs, @Optional int[] weights)`

Adds a recipe that takes `in` as input and gives a random item from `outputs` in `time` ticks (at 250°C) for `primordium` Primordium units, respecting the weights in `weights`. If `weights` is omitted it defaults to 1 to all items (aka all items equally likely).

If `weights` is specified, it must be the same size as `outputs`. The nth item in `outputs` will have the nth number in `weights` as weight. Items with higher weights will be pulled more often.

_Note: if an item has both a valid itemstack recipe and oredict recipe, the itemstack recipe takes priority_

***
`removeRecipe(IItemStack/IOreDictEntry in)`

Removes the recipe that takes `in` as input.

***
`removeAll()`

Removes all recipes.