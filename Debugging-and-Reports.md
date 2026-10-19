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

**Export All** saves every category and includes the full diagnostic report as `script_report.txt`.
Each export creates a separate folder under `betamoon/debug/`. Use **Open export folder** in Debug Tools or
**Open Folder** in the result popup to open it. If an export is incomplete, inspect `manifest.txt` for the
failed categories; successfully exported files remain available.

## Read runtime logs

`betamoon/logs/latest.log` records runtime output. Scripts can use `print(...)`, `betamoon.log(level, message)`,
or methods such as `betamoon.log:debug(message)`. File and console output both default to `info` severity.
See [Logging](API-Logging) for thresholds, rotation, and usage.
