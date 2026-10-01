# Hot reload and compatibility

[Home](Home) / Hot reload and compatibility

Reload on save is an optional feature that is disabled by default. Enable it by setting `hotReloadOnFileChange=true`
in `.minecraft/config/betamoon.config` and restarting Minecraft. BetaMoon then watches loose scripts, packaged-mod
files, and packaged ZIPs beneath `.minecraft/lua_scripts` and reloads after changes settle. You can always reload
manually through the **Reload** control on the Scripts screen or Ctrl+Shift+R. Use the screen and launcher console to
inspect the result.

## Reload lifecycle

For reloadable scripts, BetaMoon checks source syntax before unloading, calls the old `modUnload()`, cleans up tracked resources, initializes the replacement scripts in dependency order, and calls successful `modReload()` hooks. See the [lifecycle reference](API-Script-Lifecycle).

Tracked resources include event subscriptions, overrides, exported modules, [asset registrations](API-Assets),
[sound events and active local sounds](API-Audio), [input maps, contexts, and hotkey callbacks](API-Input-and-Controls), and compiled [world-generation declarations](API-World-Generation).
Re-register them in `modInit()`. World-generation definitions publish as owner-scoped snapshots; a failed replacement
keeps that owner's previous active snapshot. Changes to a shared script can require its dependent scripts to
initialize again.

ModLoader cannot remove a native Controls entry. Unloading a script therefore detaches its hotkey callback while the
entry remains dormant until Minecraft restarts. Re-registering the same hotkey key reuses that entry and preserves the
player's current remap.

## Persistent registrations

Tile entities, containers and container GUIs define saved storage and structure. Their owning scripts are retained during reload; restart Minecraft to apply structural changes. Recipe type schemas and native material definitions also retain their identities and require a restart when their defining properties change.

Block and item identities can remain registered through compatible reloads. BetaMoon retains structural content for world safety, including registrations whose declarations disappear from a reload. Use the restart indication shown by BetaMoon when a change requires a fresh game process.

[Fluid registrations](API-Fluids#reload-compatibility) retain their paired block and optional bucket identities.
Fluid key, carrier material, block IDs/roles, and bucket structure require restart; policy, appearance, and interaction
changes can be republished. An advanced fluid definition must be bound during the same registration pass.

## Saved-world compatibility

Keep block/item IDs, metadata layouts, tile names, data field types and inventory slot indices stable for existing worlds. Explicit tile slot indices keep inventory mappings predictable. Back up a world before changing persistent schemas or removing content it uses.

Features, decorators and surfaces affect newly generated chunks. Test terrain changes in a fresh area or world.
Regional structure layouts and completed chunk slices are saved. An unfinished saved structure resumes only while
its referenced local templates and processors still match; a changed definition pauses remaining slices instead of
mixing old and new content. Restore the matching definition to resume it. Newly discovered starts use the current
regional declarations.
Beta 1.7.3 recomputes biome identity, so changing an active biome source can also change weather, colors and spawn
filters over existing terrain after reopening the world; it does not rebuild existing blocks.

## Recovering from errors

Correct errors in the Scripts screen or console, then reload again. A syntax preflight protects the current generation before unloading; initialization errors can occur after cleanup, so correct them before continuing to use affected scripts. Restart after changing retained definitions.

**Example:** [Reload lifecycle and cleanup](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_04_hot_reload_lifecycle.lua).
