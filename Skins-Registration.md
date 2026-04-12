Step One:

Register the skin:
```java
public static final ItemSkin EXAMPLE_SKIN = new ItemSkin("example_skin", Identifier.ofVanilla("blaze_rod"));
```

Step Two:

Applying the skin to an item:
```java
ItemSkinSet.registerSkinSet(Items.DIAMOND_SWORD, List.of(EXAMPLE_SKIN));
```

You can apply multiple skins to the same item