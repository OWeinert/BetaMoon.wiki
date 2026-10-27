# Hot reload and compatibility

[Home](Home) / Hot reload and compatibility

Reload on save is an optional feature that is disabled by default. Enable it by setting `scripts.hotReloadOnFileChange=true`
in `.minecraft/config/betamoon.cfg` and restarting Minecraft. BetaMoon then watches loose scripts, packaged-mod
files, and packaged ZIPs beneath `.minecraft/betamoon/scripts` and reloads after changes settle. You can always reload
manually through the **Reload** control on the Scripts screen or Ctrl+Shift+R. Use the screen and launcher console to
inspect the result.

## Reload lifecycle

For reloadable scripts, BetaMoon checks syntax before unloading, calls the old `modUnload()`, initializes the replacement scripts in dependency order, and calls successful `modReload()` hooks. See the [lifecycle reference](API-Script-Lifecycle).

Reload removes the old script's event subscriptions, overrides, exported modules, [asset registrations](API-Assets),
[sound events and active local sounds](API-Audio), [input maps, contexts, and hotkey callbacks](API-Input-and-Controls),
and [world-generation declarations](API-World-Generation). Re-register them in `modInit()`. If a replacement
world-generation declaration fails, the previous valid declaration remains active. Changes to a shared script can
require its dependent scripts to initialize again.

After unloading a script, its hotkey callback stops running, but the Controls entry remains until Minecraft restarts.
Re-registering the same hotkey key reuses that entry and preserves the player's current remap.

## Scripted hooks

[Hook callbacks](API-Hooks) unload with their owner and activate again only after replacement initialization
succeeds. Callback bodies, priorities, supported observation/edit modes and file paths can reload when all
exact methods belong to that owner's startup target set. Adding another hook on an already prepared method
is also compatible. A new target or new hook-owning package requires a restart. Invalid declarations or
restart-required preflight leave the current generation active. Initialization failure cleans up the replacement
owner; it does not reactivate the previous generation.

## Persistent registrations

Tile entities, containers and container GUIs define saved storage and structure. Their owning scripts are retained during reload; restart Minecraft to apply structural changes. Recipe type schemas and native material definitions also retain their identities and require a restart when their defining properties change.

Block and item identities can remain registered through compatible reloads. BetaMoon retains structural content for world safety, including registrations whose declarations disappear from a reload. Use the restart indication shown by BetaMoon when a change requires a fresh game process.

[Fluid registrations](API-Fluids#reload-compatibility) retain their paired block and optional bucket identities.
Fluid key, `material`, block IDs/roles, and bucket structure require restart; flow settings, appearance, and interaction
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

Correct errors in the Scripts screen or console, then reload again. A syntax error leaves the previous scripts loaded. An initialization error may occur after old registrations have been removed, so correct it before continuing to use affected scripts. Restart after changing retained definitions.

**Example:** [Reload lifecycle and cleanup](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_04_hot_reload_lifecycle.lua).

## Dimension compatibility

Keep [dimension keys](API-Dimensions) stable. Initialized dimensions retain compatible generation inputs; changing a
required generator, biome, population input, seed or environment can make that dimension unavailable after leaving it.
The active world keeps its effective settings through reload. Cosmetic names may change without changing terrain identity.
Pending [teleport requests](API-Teleportation) cancel when their owning script unloads; saved return history is retained.

If the current saved dimension is missing or incompatible, reopening offers retry/back and explicit backup-and-rescue
to Overworld. Its terrain and player data are retained. An unavailable unused dimension does not block unrelated worlds.
