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

Existing file values override matching defaults. Missing declared object fields receive their defaults in the returned table; extra file fields remain available. A dictionary collection keeps its saved key set, so removing a default entry stays removed after reload. A field whose type differs from its default makes the file invalid. If the file is invalid when opened, BetaMoon reports a script error and returns the defaults without replacing the file.

Config values are ordinary table entries. `pairs(config)` visits the data fields; the `save` and `reload` methods are not included. Assigning a field changes the in-memory table until it is saved or reloaded.

## Configure in game

Select a loaded script on the **Scripts** screen and click the gear (**Configure**) beside the bottom of its icon. The button appears when that script opened at least one config. If it opened several, the top button cycles through their sections. Each section is one JSON file and has its own Save action.

The editor infers text fields for strings and numbers, True/False buttons for booleans, nested sections and array entries from the defaults. Nested sections, lists and dictionaries start closed; click their heading or chevron to show their entries and add controls. Labels appear beside their controls; hover over an entry to see its default, optional description and lock reason. Read-only entries and their controls are gray. An asterisk at a control's top-right corner marks a value different from the editor's baseline. **Save** checks the full draft, writes that section's file and updates the running Lua table. **Reset to Defaults** changes only the draft, including nested declared fields and collection entries; extra JSON fields outside declared collections remain untouched. Each declared field also has a **Reset** button, enabled when that field differs from its declared default. A field reset changes the draft only; Save applies it. Fixed-object resets retain extra saved fields. **Cancel** discards unsaved edits after confirmation. Array entries can be edited or removed in order; adding to an empty array needs `element.default` metadata. The editor limits arrays to 64 entries by default, or a smaller declared `maxItems`.

Invalid edits identify the affected field and focus its control, opening a closed section when needed. If another program changes the file while the editor is open, Save refuses to overwrite it. **Reload Draft** reads the current file into the editor; Save is still required to apply those values. Cancel leaves the running table and its original disk revision unchanged. An unreadable file is left untouched until **Replace Invalid File** is chosen and Save succeeds. A failed migration or newer schema cannot be replaced through the editor; repair the file or script and use **Reload Draft**. Extra JSON fields remain available to Lua but have no generated controls.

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
        tags = { expanded = true, element = { default = "new tag" }, maxItems = 8 },
    },
    onChange = function(values, previous, changedPaths)
        -- Rebuild any state cached from values.enemyHealth here.
    end,
})
```

At the top level, `options` accepts `label`, `description`, `fields`, optional `layout` and `onChange`. Each declared field may have `label`, `description` and, when applicable, `input`, numeric `min`, `max`, `step`, `choices`, nested object `fields` and `layout`, array `element`, collection `kind`, `key`, `value` and `maxItems`. Set `expanded = true` on a nested object, list, dictionary or multi-select field to show its entries when Configure first opens; otherwise it starts closed. `expanded` does not apply to scalar fields or collections edited in one text field. Players can toggle collapsible fields while the screen is open. `readOnly = true` keeps a field visible but locked in the editor; add `readOnlyReason` to explain why. These options are separate from saved values and do not appear in the JSON file.

For saved schema changes, `options` also accepts `schemaVersion` and `migrate`, described below.

### Input methods

| `input` | Value type | Control |
| --- | --- | --- |
| `"text"` | String, number, list or dictionary | Text field. Default for strings and numbers. For a list or dictionary, also declare `kind` and an entry type. |
| `"slider"` | Number | Drag or use arrow keys to select a stepped value. Requires `min`, `max` and `step`, with `min < max`. |
| `"choice"` | String or number | Dropdown menu. Requires `choices`. |
| `"cycle"` | String, number or boolean | Button that advances one value per click. Strings and numbers require `choices`; booleans cycle True and False by default. |
| `"collection"` | List or dictionary table | Add entries with `+` and remove them with `x`. Requires `kind = "list"` or `kind = "dictionary"`. |
| `"multiSelect"` | List of strings or numbers | Expand a summary and toggle values from a fixed `choices` list. An empty default `{}` is allowed. |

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

### Multi-select and layout

Use `input = "multiSelect"` when players may enable several entries from a fixed set. The default is a list of unique choice values; `{}` means none selected. `choices` must be a nonempty dense list of up to 64 unique strings or up to 64 unique finite numbers, all of one type. Every default entry must be in `choices`. A multi-select does not use `kind`, `element`, `key`, `value`, `maxItems` or numeric bounds. The editor shows selected values with `[x]` and lets players toggle them with mouse, Enter or Space. Toggling writes the draft list in choice declaration order. An untouched list keeps its saved order, including when another field is saved. Invalid or removed saved choices cause a field-path error on load; migrate old values with `schemaVersion` and `migrate` rather than dropping them implicitly.

Optional `layout` arranges declared fields and inserts `{ heading = "Text" }` or `{ divider = true }`. A string entry names a field in the same object. Put `layout` on `options` for top-level fields, or on a fixed object's field metadata for its children. Fields not listed appear afterward in their usual order. Unknown or repeated field names and dangling headings or dividers are errors. Headings and dividers do not create config values; omit `layout` entirely when the default order is sufficient.

```lua
local config = betamoon.config("mymod:display", {
    effects = { "fog" },
    hints = true,
    music = 0.5,
}, {
    layout = {
        { heading = "Visual" }, "effects", "hints",
        { divider = true }, { heading = "Audio" }, "music",
    },
    fields = {
        effects = {
            input = "multiSelect",
            choices = {
                { value = "fog", label = "Fog" },
                { value = "particles", label = "Particles" },
            },
        },
        music = { input = "slider", min = 0, max = 1, step = 0.25 },
    },
})
```

`config.effects` remains an ordinary Lua array and is saved as a JSON array. A changed multi-select reports the existing indexed `onChange` paths, such as `effects[1]`.

### Collection controls

Use `input = "collection"` to show an add button for a list or dictionary. The `kind` must match the default table. Declare one `element` control for a list, or one `value` control and a text `key` control for a dictionary. A new list item uses `element.default`; a new dictionary entry uses `value.default` and starts with an editable `new_key` name. Dictionary values can be strings, numbers or booleans. `maxItems` limits GUI entries to 1–64 and must hold the defaults; without it, the editor allows 64 entries. Lua saves are not limited by this editor setting. Dictionary keys must be nonempty and unique.

```lua
local config = betamoon.config("mymod:collections", {
    tasks = { "Gather wood" },
    channelLevels = { music = 0.5, effects = 0.75 },
}, {
    fields = {
        tasks = {
            input = "collection", kind = "list", maxItems = 8,
            element = { default = "New task", input = "text" },
        },
        channelLevels = {
            input = "collection", kind = "dictionary", maxItems = 8,
            key = { input = "text" },
            value = { default = 0.5, input = "slider", min = 0, max = 1, step = 0.25 },
        },
    },
})
```

Both controls save ordinary Lua tables and JSON arrays or objects. Each entry uses the declared element or value input method. Editing a dictionary key renames that entry while keeping its value. Removing a default dictionary key and saving keeps it removed when the config reloads. **Reset to Defaults** restores the original entries in the draft.

### Compact text and fixed objects

Use `input = "text"` with the same `kind` and entry metadata to edit a dynamic list or dictionary in one text field. Separate list values with commas and dictionary pairs with commas; each pair uses `key:value`. For example, `red, blue` is a string list and `music:0.5, effects:0.75` is a numeric dictionary. The entry default determines whether values are strings, numbers or booleans. Boolean values accept `True` and `False` in either letter case. Empty text makes an empty collection. Surround an empty string or an entry containing a comma, colon or outer spaces with double quotes, such as `"red, blue"` or `"main:music":0.5`. Inside quotes, use `\"`, `\\`, `\n`, `\r`, `\t` or `\uXXXX` for escapes. Invalid syntax, duplicate or empty keys, values outside declared bounds or choices, and values beyond `maxItems` prevent Save.

```lua
local config = betamoon.config("mymod:sound", {
    tags = { "music", "ambient" },
    channelLevels = { voice = 0.75 },
    volumes = { music = 0.5, effects = 0.75 },
}, {
    fields = {
        tags = {
            input = "text", kind = "list", maxItems = 8,
            element = { default = "new" },
        },
        channelLevels = {
            input = "text", kind = "dictionary", maxItems = 8,
            key = { input = "text" },
            value = { default = 0.5, min = 0, max = 1, step = 0.25 },
        },
        volumes = {
            expanded = true,
            fields = {
                music = { input = "slider", min = 0, max = 1, step = 0.25 },
                effects = { input = "slider", min = 0, max = 1, step = 0.25 },
            },
        },
    },
})
```

The `volumes` object has predefined fields. The editor shows controls for `music` and `effects` with no add or remove buttons. Missing declared fields regain their defaults when the file loads. Use a dynamic dictionary only when players should be able to change its keys.

`onChange(values, previous, changedPaths)` runs at the next safe client or server update after a changed GUI Save, `config.save()` or `config.reload()`. The values and previous values are detached snapshots. Paths identify changed nested fields, for example `loot.dropRate` or `tags[2]`. Unchanged saves do not call the handler. A callback failure is reported as a script issue; the settings screen offers **Retry Apply** for transient failures. Files cannot undo arbitrary effects already performed by a callback, so make handlers repeatable.

Scripts that read the config table when they act see edits immediately. Use `onChange` for derived state cached elsewhere. Config edits do not rerun `modInit` or rebuild declarations such as block IDs, native materials or registry layouts. Mark such fields `readOnly` unless the script has its own safe live application path.

## Evolving saved fields

Set a positive `schemaVersion` when changing a saved config's field names or types. A versioned file stores `$schemaVersion` in JSON; this marker is not a Lua config field. An existing unversioned file is version `0`. Provide `migrate(old, fromVersion)` to return the complete values for every older version you support:

```lua
local config = betamoon.config("mymod:gameplay", { enemyHealth = 1 }, {
    schemaVersion = 2,
    migrate = function(old, fromVersion)
        if fromVersion == 0 or fromVersion == 1 then
            return { enemyHealth = old.health or 1 }
        end
        error("Unsupported saved config version")
    end,
})
```

The old table and its nested tables are read-only snapshots. The callback receives the file's version and returns values for the current schema in one step. BetaMoon validates the entire result against current defaults and writes it atomically only after validation. Extra returned fields remain available as ordinary config values. A missing callback, failed migration, invalid result or newer file version leaves the original file untouched and reports a script issue. Saves from that config instance remain blocked until the file or migration is repaired and reloaded. The editor's **Reload Draft** button can retry a repaired file. Existing configs without `schemaVersion` keep their unversioned format and behavior.

## config.save()

Writes the current table to its file and returns `true`. It validates the values, then writes the complete JSON file. If the file changed on disk since the table last loaded it, `save()` raises an error rather than overwriting those edits. Call `config.reload()` to accept the disk changes before saving again.

## config.reload()

Reads the file again, discards unsaved changes, updates the same config table, and returns `true`. Existing references to nested tables also receive the new fields. If the file was deleted, `reload()` recreates it from defaults. An invalid file raises an error and leaves the current table unchanged.

Reloading a config changes the table values; scripts must use those values when applying their behavior. It does not automatically rebuild blocks, world generation, or other declarations already made by the script.
