# Installing scripts

[Home](Home) / Installing scripts

Place each script directly inside the active Minecraft instance's `.minecraft/lua_scripts` folder. BetaMoon creates this folder when it starts. Discovery includes regular files ending in lowercase `.lua` at that location.

## Install a script package

1. Copy the package's Lua files into `lua_scripts`.
2. Copy accompanying assets, keeping their directory structure. Texture paths resolve from `lua_scripts`.
3. Include required dependency scripts. The package or example comments identify them.
4. Open BetaMoon's **Scripts** screen and check the load status and reported errors.

For example:

```text
.minecraft/
  lua_scripts/
    03_adv_06_gui_showcase.lua
    gui_showcase/
      panel.png
      state_on.png
      ...
```

Use **Reload** on the Scripts screen or Ctrl+Shift+R after editing. Reload on save is optional; enable it with `hotReloadOnFileChange=true` in `.minecraft/config/betamoon.config`. The setting defaults to disabled and is read at startup. Persistent structural content requires a restart after changes; see [Hot reload and compatibility](Hot-Reload-and-Compatibility).

## Choosing scripts

Use scripts written for the version shown on [Home](Home). Check content IDs when combining packages and preserve saved-world identities when updating installed content.

The [example index](Examples) groups the existing scripts by topic and complexity. For your own script, start with [Getting started](Getting-Started).
