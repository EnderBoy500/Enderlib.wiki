Custom Sweep Effect:
1. In The Custom Item Class Implement **CustomSweepingEffect**

```java
public class ExampleWeapon extends Item implements CustomSweepingEffect {
...
}
```

2. Implement The Method **spawnHitParticles** and fill the following

```java
...
    @Override
    public void spawnHitParticles(PlayerEntity playerEntity) {
        double d = -MathHelper.sin(playerEntity.getYaw() * ((float) Math.PI / 180));
        double e = MathHelper.cos(playerEntity.getYaw() * ((float) Math.PI / 180));
        if (playerEntity.getWorld() instanceof ServerWorld) {
            ((ServerWorld) playerEntity.getWorld()).spawnParticles(ExampleModParticleTypes.EXAMPLE_SWEEP, playerEntity.getX() + d, playerEntity.getBodyY(0.5f), playerEntity.getZ() + e, 0,
                    d, 0, e, 0);
        }
    }
...
```

Notes: Make Sure The Particle Is Initialized In The Mod's Client Class Is As Following:
```java
@Override
public void onInitializeClient() {
...
    ParticleFactoryRegistry.getInstance().register(ExampleModParticleTypes.EXAMPLE_SWEEP, SweepAttackParticle.Factory::new);
...
}
```
***

Custom Attack Sound Effect: 
1. In The Custom Item Class Implement **CustomAttackSoundEffect**

```java
public class ExampleWeapon extends Item implements CustomAttackSoundEffect {
...
}
```

2. Implement The Method **playSoundEffect** and fill the following

```java
...
    @Override
    public void playSoundEffect(PlayerEntity playerEntity) {
        playerEntity.playSound(ExampleModSoundEvents.EXAMPLE_SOUND, 10, 1);
    }
...