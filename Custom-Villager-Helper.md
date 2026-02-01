* Villager Registration

To register a Villager's POI and profession. Do the following steps:

Create a class where the villagers will be registered:
```java
public class ModVillagers {
...
}
```
Register the POI and the POI key:
```java
...
    public static final RegistryKey<PointOfInterestType> EXAMPLE_POI_KEY = VillagerHelper.registerPOIKey("example_poi");
    public static final PointOfInterestType EXAMPLE_POI = VillagerHelper.registerPOI("example_poi", ExampleBlocks.EXAMPLE_BLOCK);
...
```
Then, register the profession and its key:
```java
...
    public static final RegistryKey<VillagerProfession> EXAMPLE_KEY = RegistryKey.of(RegistryKeys.VILLAGER_PROFESSION, Identifier.of(Example.MOD_ID, "example"));
    public static final VillagerProfession EXAMPLE_PROFESSION = VillagerHelper.registerProfession("example_profession", EXAMPLE_POI_KEY, "villager.example.example_profession", ModSoundEvents.VILLAGER_WORK_EXAMPLE);
...
```


***

* Trades

To create a trade. Put in your mod initializer:
```java
...
    VillagerHelper.createVillagerTrade(ModVillager.EXAMPLE_PROFESSION, VillagerHelper.TraderLevel.NOVICE, ModItems.EXAMPLE_ITEM, 1, ModItems.EXAMPLE_ITEM_2, 10, 4, 7, 0.1f);
...
```
You can also specify the trader level using a number instead.

1: Novice, 2: Apprentice, 3: Journeyman, 4: Expert, 5: Master
```java
...
    VillagerHelper.createVillagerTrade(ModVillager.EXAMPLE_PROFESSION, 1, ModItems.EXAMPLE_ITEM, 1, ModItems.EXAMPLE_ITEM_2, 10, 4, 7, 0.1f);
...
```
To create a wandering trader trade. Put in your mod initializer:
```java
...
    VillagerHelper.createWanderingTraderTrade(Identifier.of(Example.MOD_ID, "example_item_for_example_item_2"), 1, ModItems.EXAMPLE_ITEM, 1, ModItems.EXAMPLE_ITEM_2, 10, 4, 7, 0.1f);
...
```

You can set the values, items, and trader level to what you prefer