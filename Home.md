Welcome to the Enderlib wiki!
Step One: Implement the mod:

In Your _build.gradle_: in repositories add:

```gradle
maven { url = "https://api.modrinth.com/maven" }
```

In dependencies add:
```gradle
modImplementation("maven.modrinth:enderlib:${enderlib}"
```

${enderlib} is the version of the mod that would be specified in the _gradle.properties_

***

Step Two:
In _gradle.properties_ write:
```properties 
enderlib = {the wanted version from Modrinth}
```

***

Step Three:
In _fabric.mod.json_ under dependencies add: 
```json
"enderlib": "~{The Version In gradle.properties}"
```
To insure that the game won't run without the library and crash when joining a world

