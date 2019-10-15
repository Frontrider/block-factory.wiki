# Format

The format with the default values:
```json
{
"material" : "STONE",
"renderLayer" : "SOLID",
"canSpawnMobs" : true,
"isAir" :false,
"lightLevel" : 0,
"isInvisible" :false,
"hardness" : 1.0,
"isCollideable" : true,
"hasItem" : true,
"ticksRandomly":false,
"type" :["normal"]
}
```

### Material
Every minecraft block has one, it define it's default attributes (tool, map color, breaking sound etc).
It has some internals that I'm not going to touch for now, so you can only use the defaults.

* AIR
* STRUCTURE_VOID
* PORTAL
* CARPET
* PLANT
* UNDERWATER_PLANT
* REPLACEABLE_PLANT
* SEAGRASS
* WATER
* LAVA
* SNOW
* FIRE
* COBWEB
* REDSTONE_LAMP
* CLAY
* EARTH
* ORGANIC
* PACKED_ICE
* SAND
* SPONGE
* SHULKER_BOX
* WOOD
* BAMBOO_SAPLING
* BAMBOO
* WOOL
* TNT
* LEAVES
* GLASS
* ICE
* CACTUS
* STONE
* METAL
* SNOW_BLOCK
* ANVIL
* BARRIER
* PISTON
* PUMPKIN
* EGG
* CAKE

### RenderLayer
It controls how the block should be drawn:
* SOLID: The block is hard, no light can pass through, all connected sides will be cropped.
* CUTOUT_MIPPED:  Nothing is cropped around it, light can pass through. Looks better from far away. Leaves do this.
* CUTOUT: Nothing is cropped around it, light can pass through.
* TRANSLUCENT: Allows transparent textures.

Cutout layers will turn all pixels that are less than 10% opaque fully transparent and all other pixels completely opaque

### CanSpawnMobs

Toggles if mobs can spawn on this block.

### isAir

Weather or not the game should treat this block as if it was air.

### LightLevel

When set to anything higher then 0, it will emit light. 15 is the maximum value.

### IsInvisible

If set to true, the block won't render. (eg: barriers)

### Hardness

Controls how fast you can mine the block. The higher it is, the slower you can. When set to -1, the block is unbreakable.

### isCollideable

Weather or not entities should be able to touch this block.

### HasItem

If set to false, no items will be registered for this block. You can set it, but you will not be able to mine it.

### TicksRandomly

When set to true, the block will produce random ticks. Works with FunctionAPI.

### Type

It's an array, but currently you can not set more than 1 value, without crashing the game.

Types:
* normal
* fence (use it for walls)
* stairs
* slabs
