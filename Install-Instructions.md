## Requirements
- Minecraft Beta 1.7.3 (Recommended to be installed via MultiMC or similar client)
- [Risugami's ModLoader](https://mcarchive.net/mods/modloader?gvsn=b1.7.3)
- [MinecraftForge (1.0.6 is recommended)](https://mcarchive.net/mods/minecraftforge?gvsn=b1.7.3)
  - Note: 1.0.7 may crash when used with ModLoaderMP, so it is not recommended if you need ModloaderMP. 
    (1.0.6 can be found when you click the "7 more" button below the 1.0.7 downloads on MCArchive)
- [LuaJ (luaj-jse-3.0.1.jar)](https://central.sonatype.com/artifact/org.luaj/luaj-jse/3.0.1/versions)

## Recommended: MultiMC installation
[MultiMC](https://multimc.org/) is the easiest and safest way to install legacy mods because it keeps everything in one instance without the need to modify the minecraft.jar yourself.
Of course you can use other similar clients like [Prism](https://prismlauncher.org/), but the setup process might be different there.
For Prism specifically, the setup may be the same since it's a direct fork of MultiMC.

1) Create a new instance
   - Instance version: Minecraft Beta 1.7.3

2) Install ModLoader and MinecraftForge
   - Download Risugami's ModLoader and MinecraftForge from the links in ["Requirements"](#requirements).
   - Right-click the instance -> Edit Instance -> Version tab
   - Click "Add to Minecraft.jar"
   - Add ModLoader first, then add MinecraftForge 1.0.6 second
   - Order matters: ModLoader must be applied before Forge

3) Add BetaMoon and LuaJ
   - In the same Edit Instance window, open the "Loader mods" section
   - Add `betamoon-X.Y.Z.jar` (X.Y.Z is the version, e.g. "0.1.0") and `luaj-jse-3.0.1.jar` using the "Add" button on the top right.
   - If MultiMC lists them, make sure both are enabled

4) Run the instance
   - Start the instance and verify no ModLoader/MinecraftForge or BetaMoon errors appear on launch in the console.

5) Install BetaMoon mods or start modding yourself!

## Manual installation (not recommended, but possible)
1) Prepare `minecraft.jar`
   - Download Risugami's ModLoader and MinecraftForge from the links in ["Requirements"](#requirements).
   - Backup `minecraft.jar` (from your `.minecraft/bin` folder).
   - Open `minecraft.jar` with a zip tool (7-Zip/WinRAR).
   - Add ModLoader contents and delete `META-INF`.
   - Add MinecraftForge contents to the same jar (do not remove ModLoader).

2) Install BetaMoon and LuaJ
   - Put `betamoon-X.Y.Z.jar` (X.Y.Z is the version, e.g. "0.1.0") and `luaj-jse-3.0.1.jar` into `.minecraft/mods`.

3) Run the game
   - Launch Minecraft Beta 1.7.3.

4) Install BetaMoon mods or start modding yourself!