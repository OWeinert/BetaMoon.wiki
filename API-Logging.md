# Logging

[API reference](API-Documentation) / Logging

Write runtime messages with automatic script identification:

```lua
betamoon.log("info", "Kiln formed")
betamoon.log:info("Kiln formed")
```

Both forms use the same logging settings. Logging a warning or error does not create a Script Issues entry,
throw an exception, or disable a callback.

## Functions

| Function | Description |
| --- | --- |
| `betamoon.log(level, message)` | Write a message at the selected level. |
| `betamoon.log:trace(message)` | Very detailed diagnostic output. |
| `betamoon.log:debug(message)` | Information useful while investigating script behavior. |
| `betamoon.log:info(message)` | Normal informational messages. |
| `betamoon.log:warn(message)` | A potential problem the script can handle. |
| `betamoon.log:error(message)` | A failure the script wants to record. |

`level` and `message` must be strings. Valid message levels are `trace`, `debug`, `info`, `warn`, and `error`.
Invalid levels or arguments raise a Lua error. `off` is only a configuration setting.

```lua
local level = succeeded and "info" or "warn"
betamoon.log(level, "Structure check finished")
betamoon.log:debug(string.format("Checked %d blocks", checkedBlocks))
```

Ordinary `print(...)` also logs at `info` level. It converts arguments with `tostring` and separates them with tabs.
Messages include a timestamp, severity, script source, and the current callback or operation when available.

## Output settings

Set these keys in the instance's `config/betamoon.cfg`, then restart Minecraft:

| Setting | Default | Description |
| --- | --- | --- |
| `logging.fileMinLevel` | `info` | Minimum severity written to the runtime log. |
| `logging.consoleMinLevel` | `info` | Minimum severity shown in the launcher console. |

The order is `trace`, `debug`, `info`, `warn`, `error`. Each threshold includes all higher severities.
For example, `warn` includes warnings and errors. `off` disables that output. The thresholds are independent;
use `debug` for the file and `info` for the console to collect additional details without showing them all in the console.

These settings do not hide recorded script issues from the Scripts screen or diagnostic reports.

## Files and reports

The current runtime log is `betamoon/logs/latest.log` inside the Minecraft instance. It contains BetaMoon messages,
script output, and recorded script warnings and errors, including available exception traces.

The previous log is archived at startup. Logs also rotate at approximately 4 MiB, retaining five runtime archives.
Existing script diagnostic reports are kept separately. Output is buffered and flushed periodically; abrupt process
termination can lose the last buffered messages. If logging cannot keep up, dropped entries are reported.
Exceptionally long entries are truncated with an explicit notice.

**Save report** in Script Issues or **Scripts → Debug** includes a bounded excerpt of recent log entries alongside
the full script diagnostics. **Copy all** copies only the formatted issue list.

See [Debug tools and reports](Debugging-and-Reports) for the report actions and available content exports.
