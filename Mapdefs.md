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
Since our levels are grids of tiles, then we need two values to describe the size of a level. We do so with the variables `map_w` and `map_h`. `map_w` tells us the number of columns in a map, and `map_h` tells us the number of rows. Another useful way to think about `map_w` and `map_h` is as follows: `map_h` tells us how many rows of tiles there are, and `map_w` tells us how many tiles there are in a single row.

## Invisible Walls
There may be times you find it useful to have parts of levels that are floor/ceiling tiles but the player nonetheless cannot access. For such cases, we have an array for invisible walls called `invisible_walls`. This array is the same size as `layout` and access in the same way: give it a row and column, use the above formula to compute an index, then access `invisible_walls` with that index. 

If `layout` at some index is a wall, then the corresponding value in `invisible_walls` will be meaningless, because there is a wall there, but it isn't invisible.

## Fog
Maps can have fog in them. Fog is governed by four variables:

1. `use_fog`: If 0, we do not want fog. If not 0, we do want fog
2. `fog_r`: A value from 0 to 255 describing the red channel for the fog's color.
3. `fog_g`: A value from 0 to 255 describing the green channel for the fog's color.
4. `fog_b`: A value from 0 to 255 describing the blue channel for the fog's color.

At the moment, there is no way to manage the "distance" of the fog.

## Number of things and number of entities
There are two variables for keeping track of the number of things and entities in a level: `num_things` and `num_entities`. However, do note that these values are not used for much because theoretically, a thing/entity can be in their respective arrays anywhere. That is, you could have some entity at address A, and then the next entity could be either next to it (at A + 1 or A - 1) or some other address. So neither of these values are used for performing lookup of any kind.

## sky_surf
For levels with outdoor components, `sky_surf` is used to store the sky texture. If this is NULL, then the sky is just solid-colored [cornflower blue](https://en.wikipedia.org/wiki/Cornflower_blue)

# Substructs
What we have discussed so far are level properties that can be expressed without a special struct or something.
Fog, for example, needs only four integers to express it in a level. However, objects like walls, floor/ceiling pairs, and so on, need their own structs to fully and cleanly express them. We will discuss these structs in the following
sections in great detail.

## walldef
walldefs are the core of levels in raycore. While you can depict respectable levels without floors, ceilings, and sky textures, you cannot get far without walldefs. As the name implies, walldefs define wall textures for levels. If you look at their definition in `map.h`, you will see they've two properties: `path` and `surf`. `path` is a string that gives the location of a wall texture bitmap. `surf` is an SDL specific structure that is used for rendering.

## floorcieldef
If walldefs are the bread of rendering, floorcieldefs are the butter. One thing I've mentioned is a "floor/ceiling" pair. What gives?

To understand this strange notion, we need to understand how rendering is done a little bit. When
a ray hits a wall while doing raycasting, we draw a line at the corresponding column of screen pixels for that ray.
Furthermore, we draw this column of pixels such that it's midpoint is right on the middle row of the screen.

The implication here is that rendering is reflective about the middle row of the screen. As such, for every pixel of say ceiling we need to render, there is a corresponding floor pixel as well. We can utilize this fact to do simultaneous floor and ceiling rendering. Hence, when dealing with tiles that are floor and/or ceiling, we deal in pairs. Hence the name floorcieldef, and the "floor/ceiling pairs" that I refer too.

(Also, you may notice that I use "ciel" instead of "ceil" when talking about "floorcieldef". This was typo I made that chose not to fix.)

Just like the walldef, floorcieldefs represent textures with both a string and SDL_Surface. However, there's also a property `invisible_wall`. This is an unused variable in an early iteration of doing invisible walls. I realized later on in developing the invisible wall concept that it made more sense to decouple `invisible_wall` and `floorcieldef` so that I can have say two tiles that have the same floorcieldef texture but one is an invisible wall and the other is not.

## thingdef
Thus far, we've discussed walls and floor/ceiling pairs. There is a third and final class of objects which are rendered: things. These are essentially any object that needs to be rendered that isn't a tile. As such, we typically say that things have a sprite sheet which we render.

For more information [see this article](https://github.com/wynnliam/raycore/wiki/Thingdefs-and-Animations).

## entity

TODO: Move entity into its own article.

# Signals
## signal_level_transition and signal_next_spawn