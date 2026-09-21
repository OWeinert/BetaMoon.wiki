# VS Code and LuaLS

[Home](Home) / [Getting started](Getting-Started) / VS Code and LuaLS

The **BetaMoon Lua API** extension supplies definitions for BetaMoon on Minecraft Beta 1.7.3.
LuaLS uses them for API completion, hover documentation, signatures and type checking.
This is development tooling: the extension can be packaged locally and has not been published to the Marketplace.

## Install and enable

1. Download the `.vsix` from the [Addon Repository](https://github.com/OWeinert/BetaMoon-VSC-Lua-Addon/releases) or build it yourself following the [README Instructions](https://github.com/OWeinert/BetaMoon-VSC-Lua-Addon#maintain-and-package).
2. Run **Extensions: Install from VSIX...** in VS Code and select the downloaded BetaMoon `.vsix` file.
   The extension declares [Lua by LuaLS](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) as a dependency.
   Offline installations need both extensions installed manually.
3. Open the folder containing your scripts and run **BetaMoon: Enable API for Workspace Folder**.
   Select the scripts folder if the workspace contains multiple folders.

Use the global `betamoon` directly, as shown in [Getting started](Getting-Started).
Do not copy the editor definitions into `.minecraft/lua_scripts` or load them from a script.
Minecraft supplies the API at runtime; the extension only describes it to the editor.

## Project settings

The command adds the bundled definitions directory to the selected folder's LuaLS libraries and preserves existing entries.
It updates `.luarc.json` or `.luarc.jsonc` when present at the folder root, preserving comments and other settings.
Otherwise it updates `Lua.workspace.library` in the folder's VS Code settings. Save pending configuration edits first.
Open the folder containing the LuaLS configuration; externally configured `Lua.misc.parameters` config files are not managed.

Enabled workspaces refresh their library path after extension updates. Other workspaces and global user settings are untouched.
The saved path is specific to the local or remote extension installation; each collaborator should enable their own copy.
For SSH, WSL and containers, install the extension remotely. Browser-only VS Code is not supported.

Run **BetaMoon: Disable API for Workspace Folder** before uninstalling to remove the library entry.
Disabling or uninstalling the extension by itself leaves the saved settings in place.

## Other LuaLS editors

The [addon repository](https://github.com/OWeinert/BetaMoon-VSC-Lua-Addon) also works as a regular
[LuaLS addon](https://luals.github.io/wiki/addons/). Add the checkout's `library` directory to your project's
LuaLS `workspace.library` setting. Use one installation method per project to avoid duplicate definitions.

### What Version to choose?

Use a definition version that matches your BetaMoon runtime and consult the [API reference](API-Documentation)
for supported fields and limitations. Editor type checks cannot verify runtime IDs, resources or world state.
