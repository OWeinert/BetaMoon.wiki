# Installing BetaMoon

[Home](Home) / Installation

BetaMoon runs on **Minecraft Beta 1.7.3**. See [Home](Home) for the documented BetaMoon version.

Replace `<version>` in the example JAR paths with the version you installed.

## Requirements

- Java 8, selected for the Minecraft instance.
- Risugami's ModLoader for Beta 1.7.3.
- MinecraftForge for Beta 1.7.3; the project setup uses Forge 1.0.6.
- The BetaMoon JAR for the version shown on [Home](Home).

The packaged BetaMoon JAR includes LuaJ 3.0.1 and the Java agent's runtime dependencies.

Download links are maintained in the code repository's [requirements](https://github.com/OWeinert/BetaMoon/blob/main/README.md#requirements). Use the matching Beta 1.7.3 files.

## Instance setup

These steps use MultiMC's instance controls.

1. Create a Minecraft Beta 1.7.3 instance.
2. Open **Edit Instance → Settings**, enable the instance's Java setting and select the Java 8 executable. On Windows, select `bin/javaw.exe` inside the Java installation.
3. Open **Version → Add to Minecraft.jar**. Add ModLoader first and Forge second.
4. In **Loader mods**, add and enable the BetaMoon JAR.
5. Add the BetaMoon Java agent as described below.
6. Launch the instance and inspect the console for initialization errors.

## Java agent

The BetaMoon JAR also supplies the Java agent used for engine hooks, including callbacks on existing content and global block/item interaction events. Add the following to the instance's **JVM arguments**, using the actual absolute path:

```text
-javaagent:"F:/Games/MultiMC/instances/BetaMoon/.minecraft/mods/betamoon-<version>.jar"
```

On Windows, use forward slashes and quote the path as shown, especially when it contains spaces. The agent path must point to the same installed BetaMoon version. Restart Minecraft after changing JVM arguments. Click the argument in BetaMoon's agent warning to copy it for the detected JAR location.

## Manual JAR setup

For a launcher that uses a manually modified `minecraft.jar`, back up the original JAR. Add ModLoader's files, remove the original `META-INF` signature directory, then add Forge's files. Put BetaMoon in the instance's `mods` folder and configure Java 8.

Append the following to the instance's JVM arguments, replacing the example with the absolute path to the installed JAR:

```text
-javaagent:"C:/Users/YourName/AppData/Roaming/.minecraft/mods/betamoon-<version>.jar"
```

For a script that launches Java directly, place this option before the main class or `-jar` argument in the existing command. Restart Minecraft after changing the arguments.

## Next steps

[Install scripts](Install-Scripts), or [create your first script](Getting-Started). Check the Scripts screen and launcher console when loading content. See [Troubleshooting](Troubleshooting) for common errors.
