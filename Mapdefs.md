In this article, I will discuss the mapdef structure. This will explain the various members of the mapdef struct, but it will NOT describe how a mapdef is loaded from file. That will be a separate article. 

# The Broad Overview
The mapdef struct describes _what_ we render. They specify the size of the environment, the textures used, the sprites, and so on. In addition, the mapdef stores objects we call "entities" which, as you will see, are the way we put game logic into our levels. Without entities, the most you can do is walk around a level.

## What exactly _is_ a mapdef?
I've explained in broad strokes the use of the mapdef. At their core, the mapdef is a grid of tiles. Each tile can either be a wall (walldef) or a floor/ceiling pair (floorcieldef). Furthermore, mapdefs store a list of the sprites we want to render (what we call "things") and a list of the entities, which govern game logic. So things like spawn points, level transitions, and so on, are entities.

There is of course much more to mapdefs than this. The rest of this article details the different parts of the mapdef.
You will find what members are, their purpose, and any quirks that exist in mapdefs (believe me, there are a lot of them).

# Properties
## Layout, Tile Count, Map dimensions
The environments we render are grids of tiles. Tiles are either walls or floor/ceiling pairs. But how do we describe the layout of a level? As it turns out, there's an array of unsigned integers called `layout`. `layout` tells us what the tile type is at a given position row and column. 

Suppose I accessed `layout` at row 4 and column 5. Intuitively, we might access that as `layout[4][5]` and I got the value 23. This would tell me what at row 4 and column 5, there is a tile type 23. In a moment, I will explain how to interpret a number like 23.

### A brief aside: How to index into the layout array
Notice how I indexed `layout` with two numbers. However, `layout` is a 1D array. The truth is, we don't index `layout` with two numbers. Instead, given a row and column pair, we can get a unique index as follows:

`index = row * map_width + column`

TODO: Derive this forumla!

## Interpreting the number you get when accessing layout
In the previous example, we got a number 23 when accessing `layout` at say row 4 and column 5. Using the formula above, the way we index layout is as follows:

`index = 4 * map_width + 5`
`layout[index] == 23`

So what does this 23 mean? Well as we will see, a tile of type 23 can either be a wall, or a floor/ceiling pair. Since we're using plain old C, we don't have a nice object-oriented way of representing multiple tile types. So instead, we have a rule:

A tile number from 0 to 99 is a floor/ceiling pair, and a tile number from 100 to 199 is a wall. Now, I agree, this is a stupid rule. It was a strange bi-product from an earlier version of the engine.

There are several implications for this. For one, you have `num_wall_tex` and `num_floor_ceils` variables, but they are always set to 100. Why is this the case? There's a strange bug hidden somewhere where if these values are not set to 100, then the system segfaults. In addition, this limits the number of floorcieldefs and walldefs each level can have to 100 each.

So going back to the example, layout tells us the tile type at each row and column. In addition, the number itself tells us if it's a floor/ceiling pair or a wall. In our example, given row 4 and column 5, found the corresponding tile was 23. Thus, this is a floor/ceiling pair.

## Map Dimensions
## Invisible Walls

## Fog
## Number of things and number of entities
## sky_surf

# Substructs
## walldef
## floorcieldef
## thingdef
### animdef
## entity

# Signals
## signal_level_transition and signal_next_spawn