# Script configuration

[Lua API](API-Documentation) / Script configuration

`betamoon.config(key, defaults[, options])` opens a JSON config file for a script. If the file does not exist, BetaMoon creates it from the default values. The returned value is a Lua table: read and change its fields directly, including nested fields. A config belongs to the Minecraft instance or dedicated server where the script runs. `options` adds labels, editor rules and a change callback; the two-argument form remains valid.

For a first working script, see [Beginner 12: Script Configuration](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_12_script_config.lua). It shows saved defaults, editor labels and a greeting that updates after Save.

```lua
local config = betamoon.config("mymod", {
    enemyHealth = 1.0,
    showDamageNumbers = true,
    loot = { dropRate = 0.25 },
})

local health = baseHealth * config.enemyHealth

config.loot.dropRate = 0.35
config.save()
```

## Files and keys

Files live in the instance's `betamoon/config` folder. BetaMoon's own Minecraft mod settings remain in the shared `config` folder. Keys use lowercase names and cannot contain path traversal.

| Key | File under the instance folder |
| --- | --- |
| `"mymod"` | `betamoon/config/mymod.json` |
| `"mymod:gameplay"` | `betamoon/config/mymod/gameplay.json` |

Use the short key for a single config file. A named key lets one script package split settings into several files. Each client or server reads its own local file; changing one machine's file does not synchronize it to other machines.

## Values and defaults

The defaults table accepts booleans, finite numbers, strings, nested tables with string fields, and dense arrays. Config files use JSON, so comments and Lua expressions are unsupported. `save` and `reload` are reserved top-level field names.

Existing file values override matching defaults. Missing fields receive their defaults in the returned table; extra file fields remain available. A field whose type differs from its default makes the file invalid. If the file is invalid when opened, BetaMoon reports a script error and returns the defaults without replacing the file.

Config values are ordinary table entries. `pairs(config)` visits the data fields; the `save` and `reload` methods are not included. Assigning a field changes the in-memory table until it is saved or reloaded.

## Configure in game

Select a loaded script on the **Scripts** screen and click the gear (**Configure**) beside the bottom of its icon. The button appears when that script opened at least one config. If it opened several, the top button cycles through their sections. Each section is one JSON file and has its own Save action.

The editor infers text fields for strings and numbers, True/False buttons for booleans, nested sections and array entries from the defaults. Labels appear beside their controls; hover over an entry to see its default, optional description and lock reason. An asterisk at a control's top-right corner marks an unsaved value. **Save** checks the full draft, writes that section's file and updates the running Lua table. **Reset to Defaults** changes only the draft, including nested declared fields; extra JSON fields remain untouched. **Cancel** discards unsaved edits after confirmation. Array entries can be edited or removed in order; adding to an empty array needs `element.default` metadata. The editor limits arrays to 64 entries by default, or a smaller declared `maxItems`.

If another program changes the file while the editor is open, Save refuses to overwrite it. **Reload Draft** reads the current file into the editor; Save is still required to apply those values. Cancel leaves the running table and its original disk revision unchanged. An unreadable file is left untouched until **Replace Invalid File** is chosen and Save succeeds. Extra JSON fields remain available to Lua but have no generated controls.

### Optional editor metadata

```lua
local config = betamoon.config("mymod:gameplay", {
    enemyHealth = 1.0,
    showDamageNumbers = true,
    tags = {},
}, {
    label = "Gameplay",
    fields = {
        enemyHealth = { label = "Enemy health", input = "slider", min = 0.5, max = 5, step = 0.5 },
        tags = { element = { default = "new tag" }, maxItems = 8 },
    },
    onChange = function(values, previous, changedPaths)
        -- Rebuild any state cached from values.enemyHealth here.
    end,
})
```

At the top level, `options` accepts `label`, `description`, `fields` and `onChange`. Each declared field may have `label`, `description` and, when applicable, `input`, numeric `min`, `max`, `step`, `choices`, nested object `fields`, array `element` and `maxItems`. `readOnly = true` keeps a field visible but locked in the editor; add `readOnlyReason` to explain why. These options are separate from saved values and do not appear in the JSON file.

### Input methods

| `input` | Value type | Control |
| --- | --- | --- |
| `"text"` | String or number | Text field. Default for both types. |
| `"slider"` | Number | Drag or use arrow keys to select a stepped value. Requires `min`, `max` and `step`, with `min < max`. |
| `"choice"` | String or number | Dropdown menu. Requires `choices`. |
| `"cycle"` | String, number or boolean | Button that advances one value per click. Strings and numbers require `choices`; booleans cycle True and False by default. |

The slider's range and default must align with its positive step; a slider supports at most one million steps. `choices` is a dense list of unique values of the same type as the default and must include that default. Each value can be written directly or given a display label:

```lua
local config = betamoon.config("mymod:display", {
    quality = "normal",
    retryCount = 2,
}, {
    fields = {
        quality = {
            input = "choice",
            choices = {
                { value = "low", label = "Fast" },
                { value = "normal", label = "Balanced" },
                { value = "high", label = "Detailed" },
            },
        },
        retryCount = { input = "cycle", choices = { 1, 2, 3 } },
    },
})
```

Selecting **Balanced** saves `"normal"`, not the caption. Bounds, steps and choices also validate typed GUI edits. Set `input` once in an array's `element` metadata to use that control for every element. Boolean fields use the True/False cycle button; other input methods are unsupported for them. These rules govern edits in the GUI; Lua code can still set valid config values directly and call `config.save()`.

`onChange(values, previous, changedPaths)` runs at the next safe client or server update after a changed GUI Save, `config.save()` or `config.reload()`. The values and previous values are detached snapshots. Paths identify changed nested fields, for example `loot.dropRate` or `tags[2]`. Unchanged saves do not call the handler. A callback failure is reported as a script issue; the settings screen offers **Retry Apply** for transient failures. Files cannot undo arbitrary effects already performed by a callback, so make handlers repeatable.

Scripts that read the config table when they act see edits immediately. Use `onChange` for derived state cached elsewhere. Config edits do not rerun `modInit` or rebuild declarations such as block IDs, native materials or registry layouts. Mark such fields `readOnly` unless the script has its own safe live application path.

## config.save()

Writes the current table to its file and returns `true`. It validates the values, then writes the complete JSON file. If the file changed on disk since the table last loaded it, `save()` raises an error rather than overwriting those edits. Call `config.reload()` to accept the disk changes before saving again.

## config.reload()

Reads the file again, discards unsaved changes, updates the same config table, and returns `true`. Existing references to nested tables also receive the new fields. If the file was deleted, `reload()` recreates it from defaults. An invalid file raises an error and leaves the current table unchanged.

Reloading a config changes the table values; scripts must use those values when applying their behavior. It does not automatically rebuild blocks, world generation, or other declarations already made by the script.
