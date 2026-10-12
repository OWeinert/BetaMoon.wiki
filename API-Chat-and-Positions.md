# Chat and positions

[Lua API](API-Documentation) / Chat and positions

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.chat:send(format, ...)](#betamoonchatsendformat-)
- [betamoon.chat:broadcast(format, ...)](#betamoonchatbroadcastformat-)
- [BetaMoon chat formatting](#betamoon-chat-formatting)
- [betamoon.positions:integer(x, y, z)](#betamoonpositionsintegerx-y-z)
- [betamoon.positions:float(x, y, z)](#betamoonpositionsfloatx-y-z)

</details>

## betamoon.chat:send(format, ...)

Displays a formatted local chat message. When a player is not yet available, messages are queued (maximum 100, oldest discarded when full) and delivered when a player becomes available. Tracked pending messages are removed on owner cleanup.

```lua
betamoon.chat:send("Registered %i blocks", 3)
```

## betamoon.chat:broadcast(format, ...)

Attempts to send a formatted message to all players through an accessible server. In singleplayer, falls back to local chat. If no server is accessible in multiplayer, reports a warning.

```lua
betamoon.chat:broadcast("Machine ready: %b", true)
```

## BetaMoon chat formatting

The chat formatter supports these tokens.

| Token | Value |
| --- | --- |
| `%i` | Integer. |
| `%d` | Number, formatted numerically including fractional representation. |
| `%b` | Boolean. |
| `%s` | String. |
| `%o` | Value converted to text. |
| `%%` | Literal percent sign; consumes no argument. |

Unsupported tokens, dangling %, wrong argument types, or extra/missing arguments produce a warning and suppress the message. Minecraft color sequences use §0–§9, §a–§f, and §r.

When a current script owner is known, its declared mod `name` is prefixed to the message. This is the `name` from
`betamoon.mod.json` for a packaged mod, or the script's `name` metadata for a loose script. Internal entrypoint
filenames are never used as sender names. If display metadata is not available, BetaMoon leaves the message
unprefixed.

## betamoon.positions:integer(x, y, z)

Returns a position containing integer `x`, `y`, `z`. All three arguments are required.

```lua
local position = betamoon.positions:integer(12, 64, -4)
```

## betamoon.positions:float(x, y, z)

Returns a position with numeric x/y/z stored at single-precision float accuracy. All arguments required; represents coordinates without moving anything.

```lua
local position = betamoon.positions:float(12.5, 64, -4.5)
```

Read the position through its `x`, `y` and `z` properties.

**Examples:** [Utilities](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_17_utilities.lua), [chat](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_18_chat.lua).
