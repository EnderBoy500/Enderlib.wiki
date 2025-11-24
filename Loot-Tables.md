In your mod initializer:

```java
LootTableModificationHelper.addLootTableModification({lootTableRegistryKey}, {Item}, {weight}, {minCountPerChect}, {maxCountPerChect})
```

Enderlib Also Provides Vanilla Chest Loot Table Registry Keys: 
```java 
VanillaChestLootTableList.END_CITY // as an example
 ```

***

Example:
```java
LootTableModificationHelper.addLootTableModification(VanillaChestLootTableList.END_CITY, ExampleItems.EXAMPLE_ITEM, 2, 0, 2)
```