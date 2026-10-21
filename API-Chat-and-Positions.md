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

Displays a formatted local chat message. When a player is not yet available, up to 100 messages are queued and delivered when a player becomes available. The oldest message is discarded if the queue fills. Queued messages from an unloaded script are discarded.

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

When a script name is available, it is prefixed to the message. This is the `name` from `betamoon.mod.json` for a
packaged mod, or the script's `name` metadata for a loose script. Otherwise, the message is unprefixed.

## betamoon.positions:integer(x, y, z)

Returns a position containing exact integer `x`, `y`, `z`. All three arguments are required; fractional or non-finite values fail.

```lua
local position = betamoon.positions:integer(12, 64, -4)
```

## betamoon.positions:float(x, y, z)

Returns a position with finite numeric x/y/z stored at single-precision float accuracy. All arguments are required; values outside the float range fail. This represents coordinates without moving anything.

```lua
local position = betamoon.positions:float(12.5, 64, -4.5)
```

Read the position through its `x`, `y` and `z` properties.

World, entity, particle, teleport, and worldgen operations that take separate coordinates also accept a single `position` argument. Pass either position object or an ordinary named `{ x = ..., y = ..., z = ... }` table. Block coordinates must be exact integers, even when supplied through a float position. X/Z-only methods also accept `{ x = ..., z = ... }` and ignore `y` when present. Keep chunk coordinates in chunk units for chunk previews. New position-table forms reject unknown fields; existing table-taking methods retain their documented behavior. `:` and `.` calls both work with their usual receiver arguments.

```lua
local blockPos = betamoon.positions:integer(12, 64, -4)
ctx.world:setBlock(blockPos, 1, 0)
local height = ctx.world:getHeight(blockPos) -- Y is ignored here
ctx.entity:addVelocity({ x = 0, y = 0.2, z = 0 })
```

**Examples:** [Utilities](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_18_utilities.lua), [chat](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_19_chat.lua).
