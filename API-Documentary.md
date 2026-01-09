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

### createBlock(blockId, material)

To create a block you simply have to call `betamoon.createBlock(blockId, material)`.<br>
This creates a BlockHandle which is not yet registered and basically empty.<br>
Any data or functionality is added to the block by the following functions.<br>
Every function can be chained together using `:` followed by the function name.
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
-- ...
```

### Block:setBlockName(name)

`setBlockName(name)` sets the internal name of the block that is needed for some Minecraft functionality to refer to this block.<br>
It is neccessary to set this everytime you create a block!<br>
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :setBlockName("example_block")
-- ...
```

### Block:setHardness(hardness)

### Block:setResistance(resistance)

### setBlockHarvestLevel(toolType, harvestLevel)

### setStepSound(stepSound)

### setTextureId(id)

### addTexture(texturePath)

### addCustomDrop(id, [Optional] minAmount, [Optiona] maxAmount)

### register(displayName)

## Materials

All vanilla materials are available:
```
"air"
"grass"
"ground"
"wood"
"rock"
"stone" -> this is an alias for "rock"
"iron"
"water"
"lava"
"leaves"
"plants"
"sponge"
"cloth"
"fire"
"sand"
"circuits"
"glass"
"tnt"
"ice"
"snow"
"builtsnow"
"cactus"
"clay"
"pumpkin"
"portal"
"cake"
```

The `"rock"` material also has the alias `"stone"` for consistency.

## Step Sounds

All vanilla step sounds are available:
```
"stone"
"wood"
"gravel"
"grass"
"metal"
"glass"
"cloth"
"sand"
```

## Ore Gen API

# Item API

# Tool API

# Tool Material API