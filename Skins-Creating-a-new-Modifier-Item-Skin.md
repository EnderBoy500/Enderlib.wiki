```java
public class ExampleItemSkin extends ModifierSkin {

}
```

Use the modify() method for when the skin is applied and the resetDefaults() method for when the skin is changed/reset.


***

Enderlib provides a WeaponSkin, which would allow changing the Sweep Attack Particle and Attack Sound;
```java
public static final ItemSkin EXAMPLE_SKIN = new WeaponSkin("example_skin", Identifier.ofVanilla("blaze_rod", Modifier.create(...));
```