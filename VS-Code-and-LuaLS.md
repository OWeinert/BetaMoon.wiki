# VS Code and LuaLS

[Home](Home) / [Getting started](Getting-Started) / VS Code and LuaLS

The [**BetaMoon API** extension](https://marketplace.visualstudio.com/items?itemName=OWeinert.betamoon-api) supplies definitions for BetaMoon on Minecraft Beta 1.7.3.
LuaLS uses them for API completion, hover documentation, signatures and type checking.

## Install and enable

1. Open [BetaMoon API on the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=OWeinert.betamoon-api) and select **Install** to open VS Code.
   Alternatively, open VS Code's Extensions view and search for `@id:OWeinert.betamoon-api`.
2. Confirm installation in VS Code. [Lua by LuaLS](https://marketplace.visualstudio.com/items?itemName=sumneko.lua)
   is installed as a dependency.
3. Open the folder containing your scripts and run **BetaMoon: Enable API for Workspace Folder**.
   Select the scripts folder if the workspace contains multiple folders.

With the VS Code command-line tool installed, you can also run:

```sh
code --install-extension OWeinert.betamoon-api
```

Use the global `betamoon` directly, as shown in [Getting started](Getting-Started).
Do not copy the editor definitions into `.minecraft/betamoon/scripts` or load them from a script.
Minecraft supplies the API at runtime; the extension only describes it to the editor.

## Project settings

The command adds the BetaMoon API definitions to the selected folder's LuaLS libraries,
preserving existing entries.
It updates `.luarc.json` or `.luarc.jsonc` when present at the folder root, preserving comments and other settings.
Otherwise it updates `Lua.workspace.library` in the folder's VS Code settings. Save pending configuration edits first.
Open the folder containing the LuaLS configuration; externally configured `Lua.misc.parameters` config files are not managed.

Enabled workspaces refresh their library path after extension updates. Other workspaces and global user settings are untouched.
The saved path is specific to the local or remote extension installation; each collaborator should enable their own copy.
For SSH, WSL and containers, install the extension remotely. Browser-only VS Code is not supported.

Run **BetaMoon: Disable API for Workspace Folder** before uninstalling to remove the library entry.
Disabling or uninstalling the extension by itself leaves the saved settings in place.

## Add your instance's native catalog

Import your instance's catalog for Minecraft, Forge and installed-mod class/member completion. Native definitions
are generated locally after import, keeping the extension download small:

1. Start that instance and open **Scripts → Debug**. Wait for native discovery to finish, then click **Export**
   beside **Native Interop API**. For **Export All**, first enable **Include detailed native catalogs**.
2. In VS Code's Command Palette, run **BetaMoon: Import Native Catalog**.
3. Choose the Minecraft instance folder or the export folder. Alternatively, select `native_catalog.json` directly.
   If several exports are found, choose one; the newest appears first.

The extension generates and configures completion automatically. No Node.js command or manual library configuration
is needed. When copying an export, keep `native_catalog.json` and `native_catalog.jsonl` together. Imported metadata is
cached locally and works with Minecraft closed, even after the original export is removed.

After changing installed mods, export again and run **BetaMoon: Refresh Native Catalog**. Import another instance
to switch the selected catalog. Selection is per workspace folder; cancellation or invalid input preserves the
working library. **BetaMoon: Remove Instance Native Catalog** removes that instance's definitions and keeps
the BetaMoon API definitions enabled.

Known native roots, editor-selected types, returned objects, fields and exact references get generated signatures.
Unambiguous literals also receive inference when the complete literal list fits LuaLS's declaration limits.
Use **Search Native Classes** for typed references and class factories in larger catalogs. Call a copied class
factory with `ctx.native` or `ctx.native:direct()` inside an eligible callback.
For example, an exact method reference preserves its return type:

```lua
local World = betamoon.native:type("net.minecraft.src.World")
local getBlockId = World:method("getBlockId", "(III)I")
function modInit()
    betamoon.events:on("world_tick", function(ctx)
        local world = ctx.native:world()
        if world then
            local id = getBlockId:call(world, 0, 64, 0)
            betamoon.log:debug("Block ID: " .. id)
        end
    end)
end
```

Arbitrary computed class/member names and name-based `access:call(...)` retain conservative types.
The editor describes metadata; it cannot establish runtime loadability, access, phase or lifetime permissions.
See [Native Interop API](API-Native-Access) for scoped views, exact values and invocation rules.

## Author scripted hooks

The addon completes `betamoon.hooks:createRegistry()`, required registration fields, callback data and typed
edit methods. A file named `betamoon.hooks.json` receives path-array validation automatically. It contains
only relative `.lua` paths; targets and callbacks belong in those Lua files. Import your instance's native
catalog to find exact classes/methods, then use their `Type:method(name, descriptor)` references as targets.
See [Scripted Hooks API](API-Hooks) for a complete package and lifecycle rules.

## Find members and Java sources

| Command | Use |
| --- | --- |
| **BetaMoon: Search Native Classes** | Search class, package or origin names; copy or insert a Lua type reference. |
| **BetaMoon: Inspect Native Member** | Select an exact overload, inspect owner/descriptor/origin/coverage and matching exported failures; copy or insert its reference. Interface methods also offer typed callback templates. |
| **BetaMoon: Inspect Native Hook** | Inspect exported hook declarations, exact sites, observed matches, capabilities and refusals. |
| **BetaMoon: Open Native Source** | Find source by class or browse all indexed source files, including files without a class association. |
| **BetaMoon: Reset Native Source Locations** | Clear remembered editor-local source roots after moving attachments. |

Open a Lua file in the selected folder before inserting a reference. Duplicate class names require an explicit
origin; those IDs are session-specific and must be selected again after restarting Minecraft.

Java sources are separate attachments. Configure them in the game's `betamoon/config/native-access.json`, then
export a refreshed catalog; see [source attachments](API-Native-Discovery#attached-source).
The first source-opening action asks for the matching directory or source JAR/ZIP on the editor's machine.
Source bodies are not included in the catalog. This allows local, remote and copied-instance workflows.

Content must match the exported hash. Moved or changed attachments prompt for a matching location. Archive entries
open read-only. A verified parsed owner and exact erased descriptor enable member-line navigation, including
overloads and nested classes. Ambiguous or unsupported source constructs open at the class/file with an explicit
fallback message. Sources are used for navigation, not loaded as game classes.

## Other LuaLS editors

The [matching addon source](https://github.com/OWeinert/BetaMoon-VSC-Lua-Addon/tree/main) also works as a regular
[LuaLS addon](https://luals.github.io/wiki/addons/). Add the checkout's `library` directory to your project's
LuaLS `workspace.library` setting. Use one installation method per project to avoid duplicate definitions.

### Choosing a version

Use a definition version that matches your BetaMoon runtime. If the Marketplace extension describes a different
release, use the matching addon source or its packaged VSIX. Consult the [API reference](API-Documentation) for
supported fields and limitations.
Editor type checks cannot verify runtime IDs, resources or world state.

## Inspect exported failure evidence

Keep `native_failures.json` beside `native_catalog.json` and `native_catalog.jsonl` when copying a full
export. **Inspect Native Member** shows matching failure causes and guidance for the selected overload and
origin. **Inspect Native Hook** joins declarations to their exact exported sites and refusal records.
The report identifies its namespace, generation and snapshot. `live = false` means exported evidence,
not current game activation. `verified_export` means the diagnostic bytes match that export's manifest;
older catalogs can report `legacy_generation_match`, which verifies only the recorded generation and mapping.
Missing, stale or invalid optional diagnostics leave class completion and source browsing usable, with
`diagnosticEvidence.available = false`. Export again and refresh the catalog to obtain updated evidence.
Detailed catalog export remains opt-in through **Include detailed native catalogs**.
