# Installing scripts

[Home](Home) / Installing scripts

BetaMoon creates `.minecraft/betamoon/scripts` when it starts. It accepts:

- a single `.lua` file directly in that folder;
- a [packaged Lua mod](Packaged-Lua-Mods) directory containing `betamoon.mod.json`;
- a packaged mod ZIP containing `betamoon.mod.json` at the ZIP root.

On startup, BetaMoon moves an existing `.minecraft/lua_scripts` folder into
`.minecraft/betamoon/scripts` when the new scripts folder is absent. If both exist,
BetaMoon uses the new folder and leaves the old one untouched. If the move fails,
BetaMoon loads the old folder for that session and logs a warning.

## Install a single-file mod

1. Copy the package's Lua files into `betamoon/scripts`.
2. Copy accompanying assets, keeping their directory structure. Texture paths resolve from `betamoon/scripts`.
3. Include required dependency scripts. The package or example comments identify them.
4. Open BetaMoon's **Scripts** screen and check the load status and reported errors.

For example:

```text
.minecraft/
  betamoon/
    scripts/
      03_adv_06_gui_showcase.lua
      gui_showcase/
        panel.png
        state_on.png
        ...
```

For a packaged mod, copy its complete directory or ZIP into `betamoon/scripts` without extracting or rearranging its
internal paths. A ZIP must have `betamoon.mod.json` at its archive root. See [Packaged Lua mods](Packaged-Lua-Mods).

Use **Reload** on the Scripts screen or Ctrl+Shift+R after editing. Reload on save is optional; enable it with `scripts.hotReloadOnFileChange=true` in `.minecraft/config/betamoon.cfg`. The setting defaults to disabled and is read at startup. Persistent structural content requires a restart after changes; see [Hot reload and compatibility](Hot-Reload-and-Compatibility).

## Choosing scripts

Use scripts written for the version shown on [Home](Home). Check content IDs when combining packages and preserve saved-world identities when updating installed content.

The [example index](Examples) groups the existing scripts by topic and complexity. For your own script, start with [Getting started](Getting-Started).
