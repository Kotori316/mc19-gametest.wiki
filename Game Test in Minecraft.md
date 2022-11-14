# What is the Game Test
It is a test framework for Minecraft, which can run in both Client and Server. Running in Client enables you to see the progress of each tests, while server enables to run tests in headless mode then it runs on CI/CD system.

There are a lot of test framework for Java application such as JUnit. The target of these unit test framework is narrow for Minecraft. Unit test can test the work of a function, but it can't test how the feature works in real Minecraft world.

In this article, I use forge MDK to run Minecraft. Vanilla doesn't support Game Test in consumer side(see [Vanilla](#vanilla)). As for Fabric, it has a bit different system comparing to Forge.

# Environment
I used this environment to run Game Test.
```
> ./gradlew --version

------------------------------------------------------------
Gradle 7.5.1
------------------------------------------------------------

Build time:   2022-08-05 21:17:56 UTC
Revision:     d1daa0cbf1a0103000b71484e1dbfe096e095918

Kotlin:       1.6.21
Groovy:       3.0.10
Ant:          Apache Ant(TM) version 1.10.11 compiled on July 10 2021
JVM:          17.0.4.1 (Eclipse Adoptium 17.0.4.1+1)
OS:           Windows 10 10.0 amd64
```

# Run Game Test

## Vanilla

As I see patch from Forge, the game test is enables if `SharedConstants.IS_RUNNING_IN_IDE` is `true`, but there is no direct(I don't know access from reflection) way to change the variable. So you may not be able to run Game Test in vanilla environment.

## Forge

### Setup Forge environment

1. Get MDK from [Official Forge page](https://files.minecraftforge.net/net/minecraftforge/forge/).
2. Unzip the downloaded MDK and place it to your space.

### Add run config of (headless) Game Test

If you got MDK recently, you can skip this step.

This step is not necessary if you only run test in Client, as Forge enables test command in development Client.

In `build.gradle`, some run configs are defined in `minecraft.runs`.
Add these lines to enable Game Test Server.
```groovy
// This code is from official MDK, licensed under the LGPL 2.1. 
// This run config launches GameTestServer and runs all registered gametests, then exits.
// The gametest system is also enabled by default for other run configs under the /test command.
gameTestServer {
    workingDirectory project.file('run')

    property 'forge.logging.markers', 'REGISTRIES'

    property 'forge.logging.console.level', 'debug'

    property 'forge.enabledGameTestNamespaces', 'YOUR_MOD_ID'

    forceExit false

    mods {
        "YOUR_MOD_ID" {
            source sourceSets.main
        }
    }
}
```
You can change the `workingDirectory` if you want to separate the world and `source` in mods section to place codes in test instead of main source sets.

Then you can execute `./gradlew runGameTestServer`. It succeeds because there are 0 tests.

### Add Game Test

#### Code
In this article, I assume to use MDK from Forge, and settings(mod id, package, etc.) are unchanged. Please change these to match your environment.

Here is an example to register Game Test via annotation from Forge
```java
package com.example.examplemod.gametest;

import com.example.examplemod.ExampleMod;
import net.minecraft.core.BlockPos;
import net.minecraft.gametest.framework.GameTest;
import net.minecraft.gametest.framework.GameTestHelper;
import net.minecraft.world.level.block.Blocks;
import net.minecraftforge.gametest.GameTestHolder;

@GameTestHolder(ExampleMod.MODID)
public final class RegisterViaAnnotation {
    @GameTest
    public void placeDirt(GameTestHelper helper) {
        helper.setBlock(BlockPos.ZERO, Blocks.DIRT);
        helper.succeedIf(() -> helper.getBlockState(BlockPos.ZERO).is(Blocks.DIRT));
    }
}
```
This test just places a Dirt to origin position(this is a relative position prepared for each test) and check if Dirt exists in the position.

#### Structure

In above example, I placed the block manually, but it will be painful if you want to run more complicated test. Game Test generates structure for each test from structure file(`*.snbt`).
The structure file must be placed in `gamestructure` in save data directory (the same level as `mods` or `config`).

The `snbt` file seems to use JSON format, so human-readable and writable, but this file can be generated from `test` command after you placed blocks in real Minecraft world. The default name of structure is `<class name>.<method name>` in lowercase. For the above example(class name=`RegisterViaAnnotation`, method name=`placeDirt`), structure file name is `registerviaannotation.placedirt.snbt`.

This is an example of structure file whose size is (2, 2, 2).
```jsonc
{
    DataVersion: 3120,
    size: [2, 2, 2],
    data: [
        {pos: [0, 0, 0], state: "minecraft:polished_andesite"},
        {pos: [0, 0, 1], state: "minecraft:polished_andesite"},
        {pos: [1, 0, 0], state: "minecraft:polished_andesite"},
        {pos: [1, 0, 1], state: "minecraft:polished_andesite"},
        {pos: [0, 1, 0], state: "minecraft:air"},
        {pos: [0, 1, 1], state: "minecraft:air"},
        {pos: [1, 1, 0], state: "minecraft:air"},
        {pos: [1, 1, 1], state: "minecraft:air"}
    ],
    entities: [],
    palette: [
        "minecraft:polished_andesite",
        "minecraft:air"
    ]
}
```

### Run

After you prepared code and structure, you can run Game Test both in Client and Server.

#### Run in Client

1. Execute `./gradlew runClient` in your console or use IDE command to run Minecraft
2. Create world and enter
3. Execute `/test runall` in Minecraft to run all tests.

#### Run in Server

Just execute `./gradlew runGameTest`.

The result will be in log like this.
```
========= 2 GAME TESTS COMPLETE ======================
All 2 required tests passed :)
====================================================
```

If CI fails with daemon log, but the test seems to pass, add `forceExit false` in your `build.gradle` as above example shows.

### Conclusion

All you need is
- Setting in `build.gradle` if you want to run game test in headless mode
- Test code in Java.
    - The class should be annotated with `@GameTestHolder(ExampleMod.MODID)`
    - The methods must be annotated with `@GameTest`
- Structure
    - Located in `run/gameteststructures`
        - `run` is the working directory of `runClient` or `runGameTestServer`
    - See reference of `/test` to get how to create `snbt` files.

# References
- https://www.youtube.com/watch?v=vXaWOJTCYNg
    - In this video, the concept of Game Test is shown.
- https://github.com/MinecraftForge/MinecraftForge 
    - The GitHub code of [Minecraft Forge](https://files.minecraftforge.net/net/minecraftforge/forge/).
