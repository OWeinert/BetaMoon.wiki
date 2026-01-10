## Recommended: MultiMC installation
[MultiMC](https://multimc.org/) is the easiest and safest way to install legacy mods because it keeps everything in one instance without the need to modify the minecraft.jar yourself.
Of course you can use other similar clients like [Prism](https://prismlauncher.org/), but the setup process might be different there.
For Prism specifically, the setup may be the same since it's a direct fork of MultiMC.

1) Download and install Java 8
   - Download and install Java 8 using the link in [Requirements](#requirements).

2) Create a new instance in MultiMC
   - Instance version: Minecraft Beta 1.7.3
   - Right-click the instance -> Edit Instance -> Settings
   - Click on "Java installation" and "Browse..."
   - Select the javaw.exe from your Java 8 installation (for Adoptium it's defaulted to "C:/Program Files/Eclipse Adoptium/jre-W.X.YYY.Z-hotspot/bin/javaw.exe" on Windows, where W/X/Y/Z are numbers for the version you downloaded) <br> 
   For other OS' it will vary.<br>
   <br>
     
3) Install ModLoader and MinecraftForge
   - Download Risugami's ModLoader and MinecraftForge from the links in [Requirements](#requirements).
   - Right-click the instance -> Edit Instance -> Version tab
   - Click "Add to Minecraft.jar"
   - Add ModLoader first, then add MinecraftForge second
   - Order matters: ModLoader must be applied before Forge

4) Add BetaMoon and LuaJ
   - In the same Edit Instance window, open the "Loader mods" section
   - Add `betamoon-X.Y.Z.jar` (X.Y.Z is the version, e.g. "0.1.0") and `luaj-jse-3.0.1.jar` using the "Add" button on the top right.
   - If MultiMC lists them, make sure both are enabled

5) Run the instance
   - Start the instance and verify no ModLoader/MinecraftForge or BetaMoon errors appear on launch in the console.

6) Install BetaMoon scripts or start developing your own!

## Manual installation (not recommended, but possible)

1) Download and install Java 8
   - Download and install Java 8 using the link in ["Requirements"](#requirements).
   - Set Java 8 as the active version:
     - Windows: set `JAVA_HOME` to your Java 8 install and add `%JAVA_HOME%\\bin` to `PATH`.
     (for Adoptium it's defaulted to "C:/Program Files/Eclipse Adoptium/jre-W.X.YYY.Z-hotspot/bin/javaw.exe", where W/X/Y/Z are numbers for the version you downloaded)
     - macOS: `export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)` and ensure `$JAVA_HOME/bin` is first in `PATH`.
     - Linux: use `update-alternatives --config java` (or your distro's equivalent) to select Java 8.
   (You probably have to change back your Java version to whatever you need for other Java applications everytime you don't play Minecraft, that's mainly why this installation method is not recommended!)

2) Prepare `minecraft.jar`
   - Download Minecraft b1.7.3 through official methods.
   - Download Risugami's ModLoader and MinecraftForge from the links in ["Requirements"](#requirements).
   - Backup `minecraft.jar` (from your `.minecraft/bin` folder).
   - Open `minecraft.jar` with a zip tool (7-Zip/WinRAR).
   - Add ModLoader contents and delete `META-INF`.
   - Add MinecraftForge contents to the same jar (do not remove ModLoader).

3) Install BetaMoon and LuaJ
   - Put `betamoon-X.Y.Z.jar` (X.Y.Z is the version, e.g. "0.1.0") and `luaj-jse-3.0.1.jar` into `.minecraft/mods`.

4) Run the game
   - Launch Minecraft Beta 1.7.3.

5) Install BetaMoon scripts or start developing your own!