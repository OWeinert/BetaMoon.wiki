# Script lifecycle

[Lua API](API-Documentation) / Script lifecycle

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [Script discovery](#script-discovery)
- [Metadata](#metadata)
- [modInit()](#modinit)
- [modUnload()](#modunload)
- [modReload()](#modreload)
- [Reload sequence](#reload-sequence)

</details>

## Script discovery

BetaMoon scans regular files whose names end in `.lua` directly inside the instance's `.minecraft/lua_scripts` directory. Discovery is not recursive. Every discovered file is evaluated as a script and needs `name` and `modInit`.

## Metadata

Declare metadata at the top level, before initialization.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `name` | string | Required | Non-empty script name, unique among loaded scripts; used by dependencies and the Scripts screen. |
| `version` | string | `"0.0.0"` | Display version. A semantic-version format is useful but not enforced. |
| `description` | string | Absent | Description displayed in the Scripts screen. |
| `image` | string | Absent | Script image path relative to `lua_scripts`. |
| `dependencies` | list of strings | `{}` | Names of scripts that must initialize first. Missing, failed or cyclic dependencies prevent dependent initialization. |

```lua
name = "Example"
version = "1.0.0"
dependencies = { "Shared Materials" }
```

Numeric content IDs do not establish load order. Declare a dependency whenever initialization requires another script's content or exported module.

## modInit()

Initializes the script after its dependencies. Required function. Register content, subscriptions and module exports here.

```lua
function modInit()
    betamoon.chat:send("Example initialized")
end
```

Top-level code is evaluated while reading scripts; dependency ordering applies to initialization, so do not import dependency modules at the top level.

## modUnload()

Optional cleanup function for the old script generation before it is reloaded. Tracked subscriptions, overrides and other reversible resources also receive automatic cleanup.

```lua
function modUnload()
    -- Release additional Lua-side state owned by this generation.
end
```

This is not a promise of a shutdown callback on every process exit. Structural scripts retained during reload do not undergo the ordinary unload/reinitialize cycle.

## modReload()

Optional function called for the replacement generation after successful hot-reload initialization. It is not called on initial game startup.

```lua
function modReload()
    betamoon.chat:send("Reloaded")
end
```

## Reload sequence

For reloadable scripts: old `modUnload()`, tracked cleanup, dependency-ordered new `modInit()`, then successful reload hooks. A source syntax preflight runs before unloading. A later initialization error is not a transactional rollback of every old script.

Reload on save is optional and disabled by default. Enable it with `hotReloadOnFileChange=true` in `.minecraft/config/betamoon.config`; the setting is read at startup. Saving a top-level Lua file then triggers reload after changes settle. Manual Reload remains available on the Scripts screen; the default gameplay shortcut is Ctrl+Shift+R. See [Hot reload and compatibility](Hot-Reload-and-Compatibility).

**Examples:** [Lifecycle signatures](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_01_base.lua), [reload lifecycle](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_04_hot_reload_lifecycle.lua).
