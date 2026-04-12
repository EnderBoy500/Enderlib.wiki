Step One:
Add the item you want to the crossbow ammo tag:
path: ```data/enderlib/tags/item/crossbow_ammo.json```
Your Json file should look like this: 
```json
{
  "values": [
     "examplemod:example_ammo"
  ]
}
```

Step Two:
Add a model to the crossbow item. In your mod initializer:
```java
CustomCrossbowItemModel.addNewModel(ExampleItems.EXAMPLE_AMMO, Identifier.of(ExampleMod.MOD_ID, "example_crossbow"));
```
"example_crossbow" is your model file.
Make sure to add your model files to the assets!

