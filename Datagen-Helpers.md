* Recipe Helper

In your mod's Recipe Generator extend RecipeGeneratorHelper instead of RecipeGenerator to gain access to the following helpers:
```java
offer2x2CompactingRecipe(...);
offerReversible2x2CompactingRecipe(...);
offerHelmetRecipe(...);
offerChestplateRecipe(...);
offerLeggingsRecipe(...);
offerBootsRecipe(...);
createFullArmorRecipes(...);
offerSwordRecipe(...);
offerShovelRecipe(...);
offerPickaxeRecipe(...);
offerAxeRecipe(...);
offerHoeRecipe(...);
createToolRecipes(...);
offerFenceAndGateRecipes(...);
offerWallRecipe(...);
offerBarOrPaneRecipe(...);
offerDoorAndTrapDoorRecipes(...);
offerPressurePlateAndButtonRecipes(...);
offerWoodRecipe(...);
offerPlankRecipe(...);
offerSignsRecipe(...);
offerBoatRecipes(...);
createWoodSetRecipes(...);
createCompleteFullWoodSetRecipes(...);
offerStairsRecipeWithStonecutting(...);
offerSlabRecipeWithStonecutting(...);
offerWallRecipeWithStonecutting(...);
createBrickRecipes(...);
createAllStoneRecipes(...);
createCutMetalRecipes(...);
createFullMetalSmeltGenerator(...);
createAllDyingRecipes(...);
createAllUniversalDyingRecipes(...);
```

***


* Model Helper

In your mod's Model Provider extend ModelProviderHelper instead of FabricModelProvider to gain access to the following helpers:
```java
registerBar(...);
generateFullArmor(...);
registerCutBlocks(...);
registerStoneBlocks(...);
generateFullToolSet(...);
```