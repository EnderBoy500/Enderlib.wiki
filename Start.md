Step One: Implement the mod:

In Your _build.grade_: in repositories add:

**maven { url = "https://api.modrinth.com/maven" }**

In dependencies add:

**modImplementation("maven.modrinth:enderlib:${enderlib}")**

${enderlib} is the version of the mod that would be specified in the _gradle.properties_

***

Step Two:
In _gradle.properties_: write **enderlib= {the wanted version from Modrinth}**

***

Step Three:
In _fabric.mod.json_ under dependencies add: 

"enderlib": "~{The Version In gradle.properties}"

To insure that the game won't run without the library and crash when joining a world

