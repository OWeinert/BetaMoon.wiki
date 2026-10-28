# Debug tools and reports

Open **Scripts** from the BetaMoon menu to inspect script issues. Choose **Debug** at the bottom of the Scripts
screen to open **Debug Tools**.

## Inspect and copy issues

Select a script to view its errors and warnings. Script names appear red when errors are recorded and yellow when
only warnings are recorded. Errors are listed before warnings.

Click an issue in the script details or **Script Issues** popup to copy its complete diagnostic. In the popup,
**Copy all** copies the currently displayed issues as a formatted list. **Dismiss** closes the notification;
the issues remain available in Scripts.

## Save a full report

Choose **Save report** in the Script Issues popup or the pinned **Full script report** section of Debug Tools.
The Debug Tools action is available even when no issues are recorded.

A report includes all recorded errors and warnings, their occurrence times and callback context, script versions
and dependencies, environment details, relevant settings, and recent log entries. It includes recorded warnings
even when warning notifications are disabled.

Reports are saved in `betamoon/reports/` inside the Minecraft instance. The result popup shows a clickable path
that opens the saved report.

## Export registered content

Below the report section, choose **Export** beside a category:

| Category | Contents |
| --- | --- |
| Content keys and IDs | Blocks, items, canonical keys, numeric IDs, and lookup names. |
| Assets and sounds | Assets, sounds, models, particles, and resource paths. |
| Recipes | Registered recipes and recipe types. |
| Entities and machines | Entity definitions, tile entities, containers, and GUIs. |
| World content | Biomes, world generation, dimensions, and teleportation information. |
| Scripts and modules | Installed scripts, modules, and script issues. |
| Runtime diagnostics | Compatibility status and active-registration counts. |
| Native Interop API | Detailed class/member catalogs, origin information, source-file indexes, and native diagnostics. |

**Export All** saves every category and includes the full diagnostic report as `script_report.txt`.
Native data is compact by default: `native_summary.txt`, `native_failures.txt`, `native_failures.json` and `native_hooks.json` report discovery status,
coverage, counts and failures. Enable **Include detailed native catalogs** beside Export All to add the large
class/member catalogs and source-file index. The checkbox starts unchecked when opening Debug Tools and
retains its selection while that menu remains open. Choosing **Export** beside **Native Interop API** explicitly
requests the detailed report regardless of the checkbox.

Detailed native exports show the current file and completed-file count in a progress popup. Use **Cancel** or
leave the popup to cancel unfinished work. The completed folder appears only after the export finishes;
cancellation removes the unfinished run. Only one detailed native export runs at a time. Reports keep the
captured discovery generation and counters even if scripts reload or discovery refreshes during export.
For **Export All**, the other categories are collected first, then native files finish with the same progress
popup and all results are saved in one folder.

Detailed native output includes `native_origins.json`, `native_classes.jsonl`, `native_members.jsonl`,
`native_sources.jsonl` and the full authoring catalog. The compact `native_hooks.json` is included in both
compact and detailed output; see [hook states and counters](API-Hooks#status-and-diagnostics). JSONL catalogs have a header and a completion record that
reports any truncation; size-limited exports are marked incomplete. Reports describe one published discovery
generation and include metadata rather than source bodies or live object values. The checkbox affects only
report contents. For focused searches and source reads, see [Discovery and Reflection](API-Native-Discovery).

Detailed output also contains `native_catalog.json` and `native_catalog.jsonl` for the Lua addon's native-definition
generator. Keep these two files together. The authoring catalog includes the entire captured index or fails;
its manifest distinguishes transport completeness from discovery coverage. An index that is still pending cannot
produce this catalog. See [importing your instance into VS Code](VS-Code-and-LuaLS#add-your-instances-native-catalog).
The failure JSON contains bounded, deduplicated execution diagnostics: reason/count, requested and resolved selectors,
phase/policy and origin/loader evidence when available. It contains no live receivers. The extension shows matching
failures during member inspection when this optional file accompanies an imported catalog.

Each export creates a separate folder under `betamoon/debug/`. Use **Open export folder** in Debug Tools or
**Open Folder** in the result popup to open it. If an export is incomplete, inspect `manifest.txt` for the
failed categories; successfully exported files remain available.

## Read runtime logs

`betamoon/logs/latest.log` records runtime output. Scripts can use `print(...)`, `betamoon.log(level, message)`,
or methods such as `betamoon.log:debug(message)`. File and console output both default to `info` severity.
See [Logging](API-Logging) for thresholds, rotation, and usage.
