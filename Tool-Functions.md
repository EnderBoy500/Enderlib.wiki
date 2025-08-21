**Adding a Custom Function:**
in your ModInitializer:
```java
public class Example implements ModInitializer {
	public static final String MOD_ID = "example_mod";


	@Override
	public void onInitialize() {
		ToolFuntionRegistry.creatingShearFunction(Blocks.SLIME_BLOCK, Blocks.DIRT);// When Slime Is Sheared It turns to dirt
	}
```

1. The Funtions are as follows:
```java
ToolFuntionRegistry.creatingShearFunction(...)
ToolFuntionRegistry.creatingSwordFunction(...)
ToolFuntionRegistry.creatingShovellingFunction(...)
ToolFuntionRegistry.creatingTillingFunction(...) // Hoe Usage
```
2. State Modifications: 
```java
ToolFuntionRegistry.creatingShearStateModification(...)
ToolFuntionRegistry.creatingSwordStateModification(...)
ToolFuntionRegistry.creatingShovellingStateModification(...)
ToolFuntionRegistry.creatingTillingStateModification(...) // Hoe Usage
```

**Giving a tool custom funtions:**
* Current functions:
```java
harvestFunction(context);
tillFunction(context);
shearFunction(context);
shovelFuntion(context);
```
1. Step One: Import the ToolFunction interface:
```java
public class ExampleToolItem extends Item implements ToolFunction{
    public ExampleToolItem (Settings settings) {
        super(settings);
    }
}
```
2. Step Two: Add the following in your item class
```java

    @Override
    public ActionResult useOnBlock(ItemUsageContext context) {
        if(...) { //use checkCrop for harvestFunction and canTill for tillFunction
           {the wanted function}
           return ActionResult.SUCCESS;
        }
        return super.useOnBlock(context);
    }
```
