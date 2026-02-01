The Screen Shaker shakes the player's screen. I know it's pretty self-explanatory.

How to use:
1. One Player Screen Shake:
```java
ScreenShaker.addScreenShake(player, intensity, duration);
```
2. Area? Shake: applies to all players in a specified radius(CUBIC):
```java
ScreenShaker.addScreenShake(serverWorld, centerPos, radius, intensity, duration);
```
This type will have the same intensity for all players in this radius.

3. Dynamic Shake (BETA): applies to all players in a specified radius(CUBIC) but the further the player is from the center the lower the intensity:
```java
ScreenShaker.addDynamicScreenShake(serverWorld, centerPos, radius, distanceModifier, intensity, duration);
```
4. Specific Player Screen Shake: uses a UUID: 
```java
ScreenShaker.addScreenShake(world, uuid, intensity, duration);
```