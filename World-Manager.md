## Creating simple world object:
```java

    SimpleWorld simpleWorld = SimpleWorld
            .builder()
            .worldName("simpleWorld")
            .difficulty(Difficulty.HARD)
            .simpleWorldType(SimpleWorldType.VOID)
            .templateWorld(false)
            .loadOnStart(true)
            .fallDamage(false)
            .pvp(true)
            .build();

```
see more options here: [Settings](https://github.com/Norbit4/SimpleWorldAPI/wiki/Settings "Click")

## Creating a new world:
```java

    SimpleWorld simpleWorld = SimpleWorld
            .builder()
            .worldName("simpleWorld")
            .simpleWorldType(SimpleWorldType.VOID)
            .build();
    
    WorldManager.createWorld(simpleWorld);    
```
## Loading world from files:
```java
    World world = WorldManager.loadWorld("simpleWorld");
```
This function return null when:
- a world with that name is already loaded
- world does not exist in the files
## Cloning world:
```java
    boolean isTemporary = true;
    World newWorld = WorldManager.clone("oldWorld", "newWorld", isTemporary);
```
This function return null when:
- copied world does not exist in the files
- a world with that name already exists