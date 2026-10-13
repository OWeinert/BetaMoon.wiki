# Your first BetaMoon script

[Home](Home) / Getting started

Install [BetaMoon](Install-Instructions), then save the following as `hello.lua` directly inside the instance's `.minecraft/betamoon/scripts` folder.

```lua
name = "Hello BetaMoon"
version = "1.0.0"
description = "A first registered item and crafting recipe."

function modInit()
    local token = betamoon.items:add {
        id = 6000,
        key = "mymod:item/hello_token",
        displayName = "Hello Token",
        icon = { x = 10, y = 1 },
        maxStackSize = 16
    }

    betamoon.recipes:add {
        type = "shapeless",
        output = betamoon.stack(token, 1),
        ingredients = { betamoon.stack(280), betamoon.stack(331) }
    }
end
```

Choose another item ID if 6000 is already occupied. Use your own namespace in place of `mymod` for a lasting mod.
Open BetaMoon's **Scripts** screen to inspect loading status and errors. In a world, craft one stick with one redstone
dust to obtain the token.

`name` identifies this script for [dependencies](API-Script-Lifecycle#metadata). `modInit()` registers the item and its recipe. `items:add` returns the item reference used by `betamoon.stack` to describe the recipe output.

## Continue by topic

- [VS Code and LuaLS](VS-Code-and-LuaLS) adds API completion and hover documentation to your editor.
- [Items](API-Items) describes every item declaration field.
- [Blocks](API-Blocks) introduces block declarations.
- [Callbacks](API-Item-Callbacks) adds behavior to item interactions.
- [Examples](Examples) links to working scripts for each API area.

Use the Scripts screen or Ctrl+Shift+R to [hot reload](Hot-Reload-and-Compatibility). Reload on save is optional and can be enabled in the BetaMoon config. Keep registered IDs stable when iterating on content used in saved worlds.
