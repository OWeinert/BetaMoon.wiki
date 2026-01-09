This page includes every function that is available to add custom content using BetaMoon.<br>
The documentary provides as much information as possible to make it mod development very easy and straightforward.

# Basic Mod Structure

Every Lua mod file (e.g. your_mod.lua) needs to have some fields and functions in order to be loaded successfully by BetaMoon.<br>
The most basic mod file looks as follows:

```lua
-- The name of your mod
name = "Mod Name"

-- A list of names of other Lua mods that have to be loaded before your mod.
-- This is needed in the case you want to add further functionality or content depending on the other mod's content.
dependencies = {}

-- This is the entrypoint of your mod.
-- Here you create and register any functionality or content your mod provides.
function modInit()

end
```

# Block API

## Ore Gen API

# Item API

# Tool API

# Tool Material API