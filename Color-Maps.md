In your mod's onInitializeClient() method:

```Java
ColorMapHelper.assignBlockColor(ExampleBlocks.EXAMPLE, {TINT});
ColorMapHelper.assignBlockFoliageColor(ExampleBlocks.EXAMPLE_FOLIAGE, {TINT});
ColorMapHelper.assignBlockGrassColor(ExampleBlocks.EXAMPLE_GRASS, {TINT});
ColorMapHelper.assignBlockWaterColor(ExampleBlocks.EXAMPLE_WATER, {TINT});
ColorMapHelper.assignBlockDryFoliageColor(ExampleBlocks.EXAMPLE_DRY_FOLIAGE, {TINT});
```