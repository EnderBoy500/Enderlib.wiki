Custom Sweep Effect:
1. In The Custom Item Class Implement **CustomSweepingEffect**

```java
public class ExampleWeapon extends Item implements CustomSweepingEffect {
...
}
```

2. Implement The Method **sweepParticles** and fill the following

```java
...
    @Override
    public ParticleEffect sweepParticles() {
        return ExampleModParticleType.EXAMPLE_SWEEP;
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