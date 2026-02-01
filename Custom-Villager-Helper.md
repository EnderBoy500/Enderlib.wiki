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