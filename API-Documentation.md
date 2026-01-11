This page includes every function that is available to add custom content using BetaMoon.<br>
The documentary provides as much information as possible to make it mod development very easy and straightforward.

# Basic Script Structure

Every BetaMoon Lua script file (e.g. your_mod.lua) needs to have some fields and functions in order to be loaded successfully by BetaMoon.<br>
<br> additional .lua files don't need this structure. Only your main script that will be loaded by BetaMoon has to contain the following boilerplate.<br>
The most basic mod file looks as follows:

```lua
-- The name of your script "mod"
name = "My Script"

-- A list of names of other BetaMoon scripts that have to be loaded before your script.
-- This is needed in the case you want to add further functionality or content depending on the other scripts' content.
dependencies = {}

-- This is the entrypoint of your script.
-- Here you create and register any functionality or content.
function modInit()

end
```

To create a piece of custom content there are multiple functions which start this creation and configuration of said custom content.<br>
Under the following "API" sections you'll find the "create"-function and following configuration/registration functions.<br>
The code examples always include the "create"-method to give a context on when to call the function that is explained.<br>
In your code you only need to call the "create"-method once for each custom block/item/etc and then you can chain the calls to the other functions.<br>
If you don't really understand what that means you can look at the [examples](https://github.com/OWeinert/BetaMoon/tree/main/examples) to see how it looks directly in code.

# Block API

### betamoon.createBlock(blockId, material, name)

To create a block you simply have to call `betamoon.createBlock(blockId, material, name)`.<br>
This creates a BlockHandle which is not yet registered and basically empty.<br>
The provided name is only used internally by Minecraft and not the ingame display name. The default naming convention for these internal names is Snake Case (e.g. "my_block").<br>
Any data or functionality is added to the block by the following functions.<br>
Every function can be chained together using `:` followed by the function name.
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
-- ...
```

### setHardness(hardness)

Sets the harvest hardness of the block, so how long it takes to break the block (e.g. Stone has a hardness of 1.5).

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setHardness(1.5)
-- ...
```

### setResistance(resistance)

This sets the explosion resistance of the block (e.g. Stone has a resistance of 10.0)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setResistance(10.0)
-- ...
```

### setBlockHarvestLevel(toolType, harvestLevel)

This sets the tool type and tool harvest level needed to break the block.<br>
The harvest level is only neccessary if the tool type is "pickaxe".
A list of available tool types can be found [here](#tool-types)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setBlockHarvestLevel("pickaxe", 0)
-- ...
```

### setStepSound(stepSound)

This sets the step sound when the block is walked on.
A list of step sounds is found [here](#step-sounds)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setStepSound("stone")
-- ...
```

### setTextureId(id)

This sets the texture index of the block in minecrafts internal texture atlas.<br>
There is a file called `terrain.png` inside the minecraft.jar which contains every block texture.<br>
This function will set an index that selects which of these textures in the atlas is used for the block.<br>
IMPORTANT: If you use `addTexture(texturePath)` do not use this function because BetaMoon will automatically assign a texture index to your block!<br>
Only use if you want to use vanilla textures.<br>
If neither this function or `addTexture(texturePath)` is called, the texture index defaults to `0`.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setTextureId(1)
-- ...
```

### addTexture(texturePath)

This will add a custom texture for your block.<br>
The path is relative to the `./lua_scripts` folder.<br>
texture files have to be `.png` files.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :addTexture("path/to/custom_texture.png")
-- ...
```

### addCustomDrop(id, [Optional] minAmount, [Optional] maxAmount)

This function lets you add custom drops to your block when it's broken.<br>
If there is no item or block found under the given id, the mod will fail to load!<br>
If a minAmount is provided there has to be a maxAmount, too!<br>

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :addCustomDrop(1000) -- This will drop 1 Item of Id 1000
-- ...

-- For a custom drop with random/specified amount use:
  betamoon.createBlock(200, "rock", "my_block")
    :addCustomDrop(1000, 1, 4) -- This will drop 1-4 Items of Id 1000
-- ...
```

### register(displayName)

This registers the BlockHandle as a block in Minecraft and assigns it's ingame name. This is always needed or otherwise your block will not show up!

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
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

## Tool Types

All vanilla tool types are available:
```
"pickaxe"
"axe"
"shovel"
"hoe"
"sword"
```

## Ore Gen API

### addOreGen(veinsPerChunk, veinSize, minY, maxY)

After creating a block you can call `addOreGen(veinsPerChunk, veinSize, minY, maxY)` which enables ore-like world generation for the block.<br>
This temporarily creates a BlockOreGenHandle which needs to be finalized by calling `finishOreGen()` before any block configuration/registration can continue.<br>
`veinsPerChunk` sets how many veins of this block generate per chunk.<br>
`veinSize` sets how many block can spawn per vein at max.<br>
`minY` and `maxY` set the minimum and maximum Y coordinates where the block can be generated at.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    -- ...
    :addOreGen(10, 8, 0, 60)
      -- configure ore generation ...
-- ...
```

### setDimension(dimensionName)

Defaultly it is assumed that ores are generated in the Overworld.<br>
This function makes it possible to generate ores in the Nether.<br>
The `dimensionName` can either be `"overworld"` or `"nether"`.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    --- ...
    :addOreGen(10, 8, 0, 60)
      :setDimension("nether")
-- ...
```

### setSpawnBlock(blockId)

This lets you set the block in which the ore can spawn. For example for the Overworld that would be something like Stone (BlockID: 1).

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    --- ...
    :addOreGen(10, 8, 0, 60)
      :setSpawnBlock("nether")
-- ...
```

### setBiomes(biomeNames)

This lets you restrict the ore spawn to specific biomes. The list of available biome names is below the code example.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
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

### finishOreGen()

This finalizes the ore generation configuration for the block and returns the BlockHandle which can be further configured with any method from
[Block API](#block-api).
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    -- ...
    :addOreGen(10, 8, 0, 60)
      -- Ore gen configuration...
      :finishOreGen()
    -- Other block configuration or registration...
-- ...
```

# Item API

### betamoon.createItem(itemId, name)

To create an item you simply have to call `betamoon.createItem(itemId)`.<br>
This creates an ItemHandle which is not yet registered and basically empty.<br>
The provided name is only used internally by Minecraft and not the ingame display name. The default naming convention for these internal names is Snake Case (e.g. "my_item").<br>
Any data or functionality is added to the item by the following functions.<br>
Every function can be chained together using `:` followed by the function name.
```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
-- ...
```

### setIconCoord(x, y)

This sets the icon coordinates for this item.<br>
Items use a x/y coordinate system to point to a specific icon in the item texture atlas instead of an index like blocks use.<br>
You only need to use this if you want to use vanilla textures.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :setIconCoord(7, 3)
-- ...
```

### setMaxStackSize(stackSize)

This sets the max number of items per stack.<br>
For example Eggs have a max stack size of 16.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :setMaxStackSize(4)
-- ...
```

### setFull3D()

This enables 3D rendering when the item is held in hand like used for tools.<br>

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :setFull3D()
-- ...
```

### addTexture(texturePath)

This will add a custom texture for your item.<br>
The path is relative to the `./lua_scripts` folder.<br>
texture files have to be `.png` files.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :addTexture("path/to/custom_texture.png")
-- ...
```

### setFood(healAmount, isWolfFood)

This sets the item to a food item.<br>
Enables the item to be heal the player on right click.<br>
`isWolfFood` defines if the item can be fed to wolfs.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :setFood(4, true)
-- ...
```

### register(displayName)

This registers the ItemHandle as an item in Minecraft and assigns it's ingame name. This is always needed or otherwise your item will not show up!

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    -- Other item initialization...
    :register("Example Item")
-- ...
```

# Tool API

### betamoon.createTool(itemId, toolMaterial, name)

TODO

### sword()

TODO

### pickaxe()

TODO

### axe()

TODO

### shovel()

TODO

### hoe()

TODO

### addTexture(texturePath)

This will add a custom texture for your tool.<br>
The path is relative to the `./lua_scripts` folder.<br>
texture files have to be `.png` files.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "diamond", "my_tool")
    -- Tool choice. E.g. :axe()
    :addTexture("path/to/custom_texture.png")
-- ...
```

### register(displayName)

This registers the ToolHandle as an item in Minecraft and assigns it's ingame name. This is always needed or otherwise your tool item will not show up!

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "diamond", "my_tool")
    -- Tool choice. E.g. :axe()
    -- Other item initialization...
    :register("Example Tool")
-- ...
```

# Tool Material API

### betamoon.createToolMaterial(name, harvestLevel, maxUses, havestSpeed, damage)

Creates a new tool material with given name, harvestLevel, maxUses, havestSpeed and damage.<br>
The arguments mean the following:<br>
- "name" is the materials name. This has to be in full caps so Minecraft doesn't complain.
- "harvestLevel" is a number from 0-3 where 0 is equal to Wood tools and 3 is equal to Diamond tools.
- "maxUses" is the amount of blocks that can be broken before the tool breaks.
- "harvestSpeed" is how fast the tool breaks blocks.
- "damage" is how much damage the sword of this material deals to entities.

```lua
-- This is called inside modInit()
  -- The material name is generally in SCREAMING_SNAKE_CASE like in the example.
  local my_tool_material = betamoon.createToolMaterial("MY_MATERIAL", 3, 2048, 7.0, 3)
  -- You don't need to assign the tool material to a variable, 
  -- but it makes usage easier if you want to use it for custom tools.
-- ...
```


# Armor API

### TODO

# Armor Material API

### TODO