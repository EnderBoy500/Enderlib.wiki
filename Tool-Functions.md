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
ToolFuntionRegistry.creatingAxeFunction(...)
ToolFuntionRegistry.creatingSwordFunction(...)
ToolFuntionRegistry.creatingShovellingFunction(...)
ToolFuntionRegistry.creatingTillingFunction(...) // Hoe Usage
```
2. State Modifications: 
```java
ToolFuntionRegistry.creatingShearStateModification(...)
ToolFuntionRegistry.creatingAxeStateModification(...)
ToolFuntionRegistry.creatingSwordStateModification(...)
ToolFuntionRegistry.creatingShovellingStateModification(...)
ToolFuntionRegistry.creatingTillingStateModification(...) // Hoe Usage
```