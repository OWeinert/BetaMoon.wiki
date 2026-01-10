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

To create a piece of custom content there are multiple functions which start this creation and configuration of said custom content.<br>
Under the following "API" sections you'll find the "create"-function and following configuration/registration functions.<br>
The code examples always include the "create"-method to give a context on when to call the function that is explained.<br>
In your code you only need to call the "create"-method once for each custom block/item/etc and then you can chain the calls to the other functions.<br>
If you don't really understand what that means you can look at the [examples](https://github.com/OWeinert/BetaMoon/tree/main/examples) to see how it looks directly in code.

# Block API

### betamoon.createBlock(blockId, material)

To create a block you simply have to call `betamoon.createBlock(blockId, material)`.<br>
This creates a BlockHandle which is not yet registered and basically empty.<br>
Any data or functionality is added to the block by the following functions.<br>
Every function can be chained together using `:` followed by the function name.
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
-- ...
```

### setBlockName(name)

`setBlockName(name)` sets the internal name of the block that is needed for some Minecraft functionality to refer to this block.<br>
It is neccessary to set this everytime you create a block!<br>
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :setBlockName("example_block")
-- ...
```

### setHardness(hardness)

Sets the harvest hardness of the block, so how long it takes to break the block (e.g. Stone has a hardness of 1.5).

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :setHardness(1.5)
-- ...
```

### setResistance(resistance)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :setHardness(1.5)
-- ...
```

### setBlockHarvestLevel(toolType, harvestLevel)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :setHardness(1.5)
-- ...
```

### setStepSound(stepSound)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :setHardness(1.5)
-- ...
```

### setTextureId(id)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :setHardness(1.5)
-- ...
```

### addTexture(texturePath)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :setHardness(1.5)
-- ...
```

### addCustomDrop(id, [Optional] minAmount, [Optional] maxAmount)

This function lets you add custom drops to your block when it's broken.<br>
If there is no item or block found under the given id, the mod will fail to load!<br>
If a minAmount is provided there has to be a maxAmount, too!<br>

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    :addCustomDrop(1000) -- This will drop 1 Item of Id 1000
-- ...

-- For a custom drop with random/specified amount use:
  betamoon.createBlock(200, "rock")
    :addCustomDrop(1000, 1, 4) -- This will drop 1-4 Items of Id 1000
-- ...
```

### register(displayName)

This registers the BlockHandle as a block in Minecraft and give it it's ingame name. This is always needed or otherwise your block will not show up!

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    -- Other block initialization...
    :register("Example Block")
-- ...
```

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

### addOreGen(veinsPerChunk, veinSize, minY, maxY) and finishOreGen()

After creating a block you can call `addOreGen(veinsPerChunk, veinSize, minY, maxY)` which makes it possible for the block to be generated as an ore.<br>
This temporarily creates a BlockOreGenHandle which needs to be finalized by calling `finishOreGen()`
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    --- ...
    :addOreGen(10, 8, 0, 60)
    :finishOreGen()
    --- continue block creation...
-- ...
```

### setDimension(dimensionName)

Defaultly it is assumed that ores are generated in the Overworld.<br>
This function makes it possible to generate ores in the Nether.<br>
The `dimensionName` can either be `"overworld"` or `"nether"`.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    --- ...
    :addOreGen(10, 8, 0, 60)
    :setDimension("nether")
-- ...
```

### setSpawnBlock(blockId)

This lets you set the block in which the ore can spawn. For example for the Overworld that would be something like Stone (BlockID: 1).

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    --- ...
    :addOreGen(10, 8, 0, 60)
    :setSpawnBlock("nether")
-- ...
```

### setBiomes(biomeNames)

This lets you restrict the ore spawn to specific biomes. The list of available biome names is below the code example.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock")
    --- ...
    :addOreGen(10, 8, 0, 60)
    :setBiomes({"forest", "taiga"})
-- ...
```

Biome Names
```
rainforest
swampland
seasonal forest
forest
savanna
shrubland
taiga
desert
plains
ice desert
tundra
hell
sky
```

# Item API

# Tool API

# Tool Material API