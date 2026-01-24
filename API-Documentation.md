This page includes every function that is available to add custom content using BetaMoon.<br>
The documentation provides as much information as possible to make mod development easy and straightforward.

# Basic Script Structure

Every BetaMoon Lua script file (e.g. your_mod.lua) needs a few fields and functions in order to be loaded successfully by BetaMoon.<br>
<br> Additional .lua files don't need this structure. Only your main script that will be loaded by BetaMoon has to contain the following boilerplate.<br>
The most basic mod file looks as follows:

```lua
-- The name of your script "mod" (required)
name = "My Script"

-- Optional semantic version string (defaults to "0.0.0" if omitted).
version = "1.0.0"

-- Optional script description shown in the scripts UI.
description = "Short explanation of what this script does."

-- Optional list of names of other BetaMoon scripts that have to be loaded before your script.
-- This is needed when you want to add functionality or content depending on other scripts.
-- Only needed if you reference exported fields or functions of other scripts (normally aquired by `require("other_script")` in Lua).
-- IDs (no matter if block or item IDs) are handled by Minecraft so they can be used without including other scripts as dependencies.
dependencies = {}

-- This is the entrypoint of your script.
-- Here you create and register any functionality or content.
function modInit()

end
```

Creating custom content starts with a create function and then uses chained configuration calls.<br>
Under the following "API" sections you'll find the "create"-function and following configuration/registration functions.<br>
The code examples always include the "create"-method to give a context on when to call the function that is explained.<br>
In your code you only need to call the "create"-method once for each custom block/item/etc and then you can chain the calls to the other functions.<br>
If you don't really understand what that means you can look at the [examples](https://github.com/OWeinert/BetaMoon/tree/main/examples) to see how it looks directly in code.

# Script Modules (Export/Import)

BetaMoon can export script data as a Lua module and let other scripts import it reliably.<br>
This is useful when you want to share handles (blocks, items, materials, etc.) across scripts.

### betamoon.exportModule(name, [Optional] moduleTable)

Registers a Lua table under a module name and returns it.<br>
This makes it available to other scripts via `betamoon.requireModule(name)`.<br>
If you pass no table, an empty table is created for you.

```lua
-- This is called inside modInit()
local export = betamoon.exportModule("my_export")
export.myBlock = betamoon.createBlock(210, "rock", "my_block")
  :setHardness(2.0)
  :register("My Block")
```

### betamoon.requireModule(name)

Fetches a module that was previously exported by another script.<br>
Make sure your script lists the exporting script name in `dependencies` so it loads first.

```lua
-- At the top of the script:
dependencies = { "My Export Script" }

-- This is called inside modInit()
local export = betamoon.requireModule("my_export")
betamoon.startWorldGen()
  :addOreGen(export.myBlock, 10, 6, 0, 64)
  :finishWorldGen()
```

# Conventions

- All code examples are written as if they run inside `modInit()`.
- "Handle" means the Lua object returned by a create function (e.g. `BlockHandle`, `ItemHandle`), which you can chain with `:`.
- Where a function accepts ids, it may also accept handles; each function section calls this out explicitly.
- Item stack tables are documented in the [Item Stack Format](#item-stack-format) section.

# Block API

### betamoon.createBlock(blockId, material, name)

Creates a block by calling `betamoon.createBlock(blockId, material, name)`.<br>
Creates a BlockHandle which is not yet registered and basically empty.<br>
The provided name is only used internally by Minecraft and not the in-game display name. The default naming convention for these internal names is Snake Case (e.g. "my_block").<br>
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

Sets the explosion resistance of the block (e.g. Stone has a resistance of 10.0)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setResistance(10.0)
-- ...
```

### setBlockHarvestLevel(toolType, harvestLevel)

Sets the tool type and tool harvest level needed to break the block.<br>
The harvest level is only necessary if the tool type is "pickaxe".
A list of available tool types can be found [here](#tool-types)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setBlockHarvestLevel("pickaxe", 0)
-- ...
```

### setStepSound(stepSound)

Sets the step sound when the block is walked on.
A list of step sounds is found [here](#step-sounds)

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setStepSound("stone")
-- ...
```

### setTextureId(id)

Sets the texture index of the block in minecraft's internal texture atlas.<br>
There is a file called `terrain.png` inside the minecraft.jar which contains every block texture.<br>
Sets an index that selects which texture from the atlas is used for the block.<br>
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

Adds a custom texture for your block.<br>
The path is relative to the `./lua_scripts` folder.<br>
Texture files must be `.png` files.<br>
This applies the texture to all sides unless you override specific sides with `setSideTexture` or `setTextureMap`.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :addTexture("path/to/custom_texture.png")
-- ...
```

### setSideTexture(side, texture)

Sets a texture for a single side or group of sides.<br>
The `side` can be a number (0-5) or one of: `top`, `bottom`, `north`, `south`, `east`, `west`, `front`, `back`, `side`/`sides`, or `all`.<br>
The `texture` can be a vanilla texture index (number) or a custom texture path (string relative to `./lua_scripts`).<br>
If you pass a texture path, BetaMoon will register it and use its index automatically.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :setSideTexture("top", 0) -- vanilla texture index
    :setSideTexture("bottom", "textures/blocks/my_bottom.png")
    :setSideTexture("side", "textures/blocks/my_side.png")
-- ...
```

### setTextureMap(textureMap)

Sets multiple side textures at once using a table mapping side names to texture values.<br>
Texture values can be vanilla indices (numbers) or custom texture paths (strings).<br>
The keys are the same as in `setSideTexture`. Use `all` or `side` for broad assignments and override specifics as needed.

```lua
-- Grass-like block (top, bottom, sides)
  betamoon.createBlock(201, "grass", "my_grass")
    :setTextureMap({
      top = 0,
      bottom = 2,
      side = 3
    })
-- ...

-- Furnace-like block (top, bottom, front, sides/back)
  betamoon.createBlock(202, "rock", "my_furnace")
    :setTextureMap({
      top = 6,
      bottom = 6,
      front = 8,
      side = 7
    })
-- ...
```

### addCustomDrop(id, [Optional] minAmount, [Optional] maxAmount)

Adds custom drops to your block when it's broken.<br>
If there is no item or block found under the given id, the mod will fail to load!<br>
If a minAmount is provided there has to be a maxAmount, too!<br>

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :addCustomDrop(1000) -- numeric id
-- ...

-- For a custom drop with random/specified amount use:
  betamoon.createBlock(200, "rock", "my_block")
    :addCustomDrop(1000, 1, 4)
-- ...
```

For an item handle use:
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :addCustomDrop(my_item_handle)
-- ...
```

For a block handle use:
```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_block")
    :addCustomDrop(my_block_handle)
-- ...
```

### addOreGen(veinsPerChunk, veinSize, minY, maxY) [**Deprecated**]

**Deprecated:** `BlockHandle:addOreGen(...)` is deprecated. Use
`betamoon.startWorldGen():addOreGen(...)` from the [World Gen API](#addoregenblockidorhandle-veinsperchunk-veinsize-miny-maxy) instead.<br>
Legacy ore-generation entrypoint that hangs off a BlockHandle.<br>
Returns an OreGenHandle that must be finalized with `finishOreGen()` before you continue chaining block setup.<br>
All related functions are found in the [Ore Gen API](#ore-gen-api) section.

```lua
-- This is called inside modInit()
  betamoon.createBlock(200, "rock", "my_ore")
    -- block configuration...
    :addOreGen(10, 8, 0, 60)
      -- Ore gen configuration...
      :finishOreGen()
    -- Continue block configuration...
-- ...
```

### register(displayName)

Registers the BlockHandle as a block in Minecraft and assigns its in-game name. This is always required or your block will not show up.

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

# Item API

### betamoon.createItem(itemId, name)

Creates an item by calling `betamoon.createItem(itemId)`.<br>
Creates an ItemHandle which is not yet registered and basically empty.<br>
The provided name is only used internally by Minecraft and not the in-game display name. The default naming convention for these internal names is Snake Case (e.g. "my_item").<br>
Any data or functionality is added to the item by the following functions.<br>
Every function can be chained together using `:` followed by the function name.
```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
-- ...
```

### setIconCoord(x, y)

Sets the icon coordinates for this item.<br>
Items use a x/y coordinate system to point to a specific icon in the item texture atlas instead of an index like blocks use.<br>
You only need to use this if you want to use vanilla textures.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :setIconCoord(7, 3)
-- ...
```

### setMaxStackSize(stackSize)

Sets the max number of items per stack.<br>
For example Eggs have a max stack size of 16.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :setMaxStackSize(4)
-- ...
```

### setFull3D()

Enables 3D rendering when the item is held in hand like used for tools.<br>

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :setFull3D()
-- ...
```

### addTexture(texturePath)

Adds a custom texture for your item.<br>
The path is relative to the `./lua_scripts` folder.<br>
Texture files must be `.png` files.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :addTexture("path/to/custom_texture.png")
-- ...
```

### setFood(healAmount, isWolfFood)

Sets the item to a food item.<br>
Enables the item to heal the player on right click.<br>
`isWolfFood` defines if the item can be fed to wolves.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    :setFood(4, true)
-- ...
```

### register(displayName)

Registers the ItemHandle as an item in Minecraft and assigns its in-game name. This is always required or your item will not show up.

```lua
-- This is called inside modInit()
  betamoon.createItem(1000, "my_item")
    -- Other item initialization...
    :register("Example Item")
-- ...
```

# Tool API

### betamoon.createTool(itemId, toolMaterial, name)

Creates a tool by calling `betamoon.createTool(itemId, toolMaterial, name)`.<br>
Creates a PendingToolHandle (not yet a real tool) and you **must** choose a tool type first using one of the selector functions below.<br>
`itemId` must be a shifted item id (>= 256).<br>
`toolMaterial` can be a custom material created with `betamoon.createToolMaterial(...)` or a vanilla material name (e.g. `"wood"`, `"stone"`, `"iron"`, `"diamond"`, `"gold"`).<br>
The provided name is only used internally by Minecraft and not the in-game display name.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "diamond", "my_tool")
-- ...
```

For a custom tool material handle use:
```lua
-- This is called inside modInit()
  local my_material = betamoon.createToolMaterial("MY_MATERIAL", 3, 2048, 7.0, 3)
  betamoon.createTool(1001, my_material, "my_tool_custom")
-- ...
```

### sword()

Selects the sword tool type for this tool and returns a ToolHandle.<br>
After selecting the type you can use the standard Item API functions to configure the tool.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "diamond", "my_sword")
    :sword()
-- ...
```

### pickaxe()

Selects the pickaxe tool type for this tool and returns a ToolHandle.<br>
After selecting the type you can use the standard Item API functions to configure the tool.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "iron", "my_pickaxe")
    :pickaxe()
-- ...
```

### axe()

Selects the axe tool type for this tool and returns a ToolHandle.<br>
After selecting the type you can use the standard Item API functions to configure the tool.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "iron", "my_axe")
    :axe()
-- ...
```

### shovel()

Selects the shovel tool type for this tool and returns a ToolHandle.<br>
After selecting the type you can use the standard Item API functions to configure the tool.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "iron", "my_shovel")
    :shovel()
-- ...
```

### hoe()

Selects the hoe tool type for this tool and returns a ToolHandle.<br>
After selecting the type you can use the standard Item API functions to configure the tool.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "iron", "my_hoe")
    :hoe()
-- ...
```

### Item API functions

After you select a tool type (e.g. `:axe()`), the returned ToolHandle supports the same item configuration functions from the [Item API](#item-api), such as `setIconCoord`, `setMaxStackSize`, `setFull3D`, and `addTexture`.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "iron", "my_axe")
    :axe()
    :setIconCoord(3, 7)
    :setMaxStackSize(1)
    :register("Example Axe")
-- ...
```

### register(displayName)

Registers the ToolHandle as an item in Minecraft and assigns its in-game name. This is always required or your tool item will not show up.

```lua
-- This is called inside modInit()
  betamoon.createTool(1000, "diamond", "my_tool")
    :axe()
    -- Other item initialization (Item API functions)...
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

### betamoon.createArmor(itemId, armorMaterial, armorType, name)

Creates an armor item by calling `betamoon.createArmor(itemId, armorMaterial, armorType, name)`.<br>
Creates an ArmorHandle which is not yet registered and basically empty.<br>
`itemId` must be a shifted item id (>= 256).<br>
`armorMaterial` can be either a custom material created with `betamoon.createArmorMaterial(...)` or a vanilla material name/number.<br>
`armorType` must be one of: `helmet`, `chestplate`, `leggings`, `boots` (or their aliases `head`, `chest`, `legs`, `feet`).<br>
The provided name is only used internally by Minecraft and not the in-game display name.

```lua
-- This is called inside modInit()
  local my_material = betamoon.createArmorMaterial("MY_ARMOR", 3)
  betamoon.createArmor(1000, my_material, "helmet", "my_helmet")
-- ...
```

For a vanilla armor material name use:
```lua
-- This is called inside modInit()
  betamoon.createArmor(1001, "iron", "helmet", "my_iron_helmet")
-- ...
```

For a vanilla armor material id use:
```lua
-- This is called inside modInit()
  betamoon.createArmor(1002, 2, "helmet", "my_iron_helmet_alt")
-- ...
```

### Item API functions

Armor handles also support all item configuration functions from the [Item API](#item-api), such as `setIconCoord`, `setMaxStackSize`, `setFull3D`, and `addTexture`.

```lua
-- This is called inside modInit()
  betamoon.createArmor(1000, "iron", "helmet", "my_helmet")
    :setVanillaRenderIndex("iron")
    :setIconCoord(2, 0)
    :register("Example Helmet")
-- ...
```

### setVanillaRenderIndex(renderIndexOrName)

For vanilla armor materials you can select the render index directly.<br>
You can pass a number (0-4) or a vanilla material name (`leather`, `chain`, `iron`, `diamond`, `gold`).

```lua
-- This is called inside modInit()
  betamoon.createArmor(1000, "iron", "helmet", "my_helmet")
    :setVanillaRenderIndex("iron")
-- ...
```

```lua
-- This is called inside modInit()
  betamoon.createArmor(1001, "iron", "helmet", "my_helmet_alt")
    :setVanillaRenderIndex(2)
-- ...
```

### register(displayName)

Registers the ArmorHandle as an item in Minecraft and assigns its in-game name. This is always required or your armor will not show up.

```lua
-- This is called inside modInit()
  betamoon.createArmor(1000, "iron", "helmet", "my_helmet")
    -- Other armor initialization...
    :register("Example Helmet")
-- ...
```

# Armor Material API

### betamoon.createArmorMaterial(name, level)

Creates a new armor material with given name and level.<br>
The name should be in full caps to match vanilla conventions (e.g. `"MY_MATERIAL"`).<br>
`level` is the armor material strength tier (0 = leather, 1 = chain, 2 = iron, 3 = diamond, 4 = gold).<br>
The returned value can be passed to `betamoon.createArmor(...)` as the `armorMaterial`.

```lua
-- This is called inside modInit()
  local my_armor_material = betamoon.createArmorMaterial("MY_MATERIAL", 3)
-- ...
```

# Recipe API

### betamoon.addShapedRecipe(output, shape, keys)

Adds a shaped crafting recipe.<br>
`output` is an item stack definition (number id, handle, or table).<br>
Item stack tables can use either named fields (`id`, `count`, `damage`) or positional entries (`{ idOrHandle, [count], [damage] }`).
`shape` is a table of 2 or 3 strings that define the crafting grid.<br>
`keys` maps single characters to ingredient definitions.

```lua
-- This is called inside modInit()
  betamoon.addShapedRecipe(1000, { "XX", "XX" }, { X = 1 })
-- ...
```

```lua
-- This is called inside modInit()
  betamoon.addShapedRecipe({ id = 1000, count = 2 }, { "XX", "XX" }, { X = 1 })
-- ...
```

```lua
-- This is called inside modInit()
  betamoon.addShapedRecipe(my_item_handle, { "XX", "XX" }, { X = my_block_handle })
-- ...
```

### betamoon.addShapelessRecipe(output, inputs)

Adds a shapeless crafting recipe.<br>
`inputs` is a table of ingredient definitions (1 to 9 entries).<br>
Each entry in `inputs` is one ingredient. You can pass a numeric id, a BetaMoon item/block handle, or an item stack table.<br>
If you include `count` in an ingredient, it is ignored (ingredients are always treated as one item).<br>
Using `damage` lets you require a specific item damage/variant.

```lua
-- This is called inside modInit()
  betamoon.addShapelessRecipe(1000, { 1, 2, 3 })
-- ...
```

```lua
-- This is called inside modInit()
  betamoon.addShapelessRecipe({ id = 1000, count = 2 }, { 1, 2 })
-- ...
```

```lua
-- This is called inside modInit()
  betamoon.addShapelessRecipe(my_item_handle, { my_block_handle, 2 })
-- ...
```

### betamoon.addSmeltingRecipe(input, output)

Adds a furnace recipe.<br>
`input` can be a number id, a BetaMoon item/block handle, or a table with an id field.<br>
`output` is an item stack definition.

```lua
-- This is called inside modInit()
  betamoon.addSmeltingRecipe(1, 1000)
-- ...
```

```lua
-- This is called inside modInit()
  betamoon.addSmeltingRecipe({ id = 1 }, { id = 1000, count = 2 })
-- ...
```

```lua
-- This is called inside modInit()
  betamoon.addSmeltingRecipe(my_block_handle, my_item_handle)
-- ...
```

### Item Stack Format

Whenever a recipe expects an item stack you can use:
```
1000                      -- numeric id, count = 1, damage = 0
{ id = 1000 }             -- same as above
{ id = 1000, count = 4 }  -- custom stack size
{ id = 1000, damage = 3 } -- custom damage value
{ id = 1000, count = 4, damage = 3 } -- custom stack size and damage
{ my_item_handle }        -- positional handle, count = 1, damage = 0
{ my_item_handle, 4 }     -- positional handle with count
{ my_item_handle, 4, 3 }  -- positional handle with count and damage
my_item_handle            -- BetaMoon item handle
my_block_handle           -- BetaMoon block handle
```

# World Gen API

### betamoon.startWorldGen()

Starts a world-generation configuration scope and returns a WorldGenHandle.<br>
Use this handle to register ore generation and custom biomes, then call `finishWorldGen()` to commit changes.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    -- world gen configuration...
    :finishWorldGen()
-- ...
```

### addOreGen(blockIdOrHandle, veinsPerChunk, veinSize, minY, maxY)

Registers ore generation for a block.<br>
`blockIdOrHandle` can be a numeric block id, a block handle, or `{ id = ... }`.<br>
Returns an OreGenHandle with the same methods documented in the [Ore Gen API](#ore-gen-api).

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addOreGen(200, 10, 8, 0, 60)
      -- Ore gen configuration...
      :finishOreGen()
    :finishWorldGen()
-- ...
```

### addBiomeGen(name)

Creates a new custom biome with the given name and returns a BiomeGenHandle.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      -- Biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### addBiomeGenFromDefault(vanillaName, customName)

Creates a custom biome by copying a vanilla biome (by name) and overriding settings as needed.<br>
Accepts any of the Vanilla [biome names](#biome-names).<br>
Because of some Minecraft-internal restrictions, `:addBiomeGenFromDefault` can not copy the Temperature Range, Humidity Range and Tree Generator settings from Vanilla biomes.
So you'll have to set those manually.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGenFromDefault("Desert", "Example Desert Copy")
      :setTemperatureRange(0.95, 1.0)
      :setHumidityRange(0.0, 0.2)
      :setTreeGenerator("none")
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### finishWorldGen()

Commits all pending world generation entries added on the WorldGenHandle.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    -- world gen configuration...
    :finishWorldGen()
-- ...
```

# Biome Gen API

The following functions belong to the BiomeGenHandle returned by `addBiomeGen(...)` or
`addBiomeGenFromDefault(...)`.

### setColor(color)

Sets the biome tint color (integer RGB, e.g. `0x55cc88`).

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :setColor(0x55cc88)
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### setFoliageColor(color)

Sets the foliage tint color.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :setFoliageColor(0x33aa77)
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### setTopBlock(blockIdOrHandle)

Sets the top surface block for the biome.<br>
Accepts a block id, block handle, or `{ id = ... }`.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :setTopBlock(3) -- dirt
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### setFillerBlock(blockIdOrHandle)

Sets the filler block beneath the top surface block.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :setFillerBlock(13) -- gravel
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### setTemperatureRange(min, max)

Sets the temperature range for placement (0.0 to 1.0).

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :setTemperatureRange(0.2, 0.8)
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### setHumidityRange(min, max)

Sets the humidity range for placement (0.0 to 1.0).

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :setHumidityRange(0.1, 0.6)
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### setTreeGenerator(mode) [Optional]

Selects the tree generator mode for the biome.<br>
Valid modes: `"default"`, `"big"`, `"normal"`, `"none"`.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :setTreeGenerator("default")
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### setBigTreeChance(chance) [Optional]

Sets the big-tree chance when `setTreeGenerator("default")` is used.<br>
`chance` must be >= 1 (lower means more big trees).

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :setTreeGenerator("default")
      :setBigTreeChance(4)
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### clearSpawns(type) [Optional]

Clears one of the spawn lists.<br>
Valid types: `"monster"`, `"monsters"`, `"creature"`, `"creatures"`, `"animal"`, `"animals"`,
`"water"`, `"watercreature"`, `"watercreatures"`.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :clearSpawns("monsters")
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### addSpawn(type, entity, weight) [Optional]

Adds a spawn entry to the selected list.<br>
`entity` can be a vanilla entity name (e.g. `"Zombie"`) or numeric id.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :addSpawn("monsters", "Zombie", 8)
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### enableSnow() [Optional]

Enables snow and disables rain for this biome.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :enableSnow()
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### enableRain() [Optional]

Enables rain and disables snow for this biome.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :enableRain()
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### disableRain() [Optional]

Disables rain (and leaves snow disabled).

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      :disableRain()
      -- other biome gen configuration...
      :finishBiomeGen()
    :finishWorldGen()
-- ...
```

### finishBiomeGen()

Finalizes the biome configuration and returns the WorldGenHandle so you can continue chaining.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addBiomeGen("Example Biome")
      -- Biome gen configuration...
      :finishBiomeGen()
      -- other biome gen configuration...
    :finishWorldGen()
-- ...
```

### Biome Names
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

# Ore Gen API

### setDimension(dimensionName) [Optional]

Controls which dimension the ore generates in.<br>
Accepted values: `"overworld"`, `"nether"` (or `"hell"`), `"both"`/`"all"`.<br>
Defaults to `"overworld"`.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addOreGen(200, 10, 8, 0, 60)
      :setDimension("nether")
      -- other ore gen configuration...
      :finishOreGen()
    :finishWorldGen()
-- ...
```

### setSpawnBlock(blockId) [Optional]

Sets which block the ore can replace (e.g. Stone is id `1`).<br>
Defaults to Stone in the overworld and Netherrack in the nether.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addOreGen(200, 10, 8, 0, 60)
      :setSpawnBlock(1)
      -- other ore gen configuration...
      :finishOreGen()
    :finishWorldGen()
-- ...
```

### setBiomes(biomeNames) [Optional]

Restricts ore generation to specific biomes by name.<br>
Pass an empty table to allow all biomes (same as not calling this).

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addOreGen(200, 10, 8, 0, 60)
      :setBiomes({ "forest", "taiga" })
      -- other ore gen configuration...
      :finishOreGen()
    :finishWorldGen()
-- ...
```

### finishOreGen()

Finalizes ore generation configuration and returns the parent handle.<br>
If you used the deprecated BlockHandle entrypoint, this returns the BlockHandle so you can keep configuring it.

```lua
-- This is called inside modInit()
  betamoon.startWorldGen()
    :addOreGen(200, 10, 8, 0, 60)
      :finishOreGen()
      -- other ore gen configuration...
    :finishWorldGen()
-- ...
```

# Query API

## TODO


# Event API

## TODO