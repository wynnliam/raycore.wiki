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
Thus far, we've discussed walls and floor/ceiling pairs. There is a third and final class of objects which are rendered: things. The name "thing" came from the original DOOM, which was a name given to objects that were not geometry. In the same vein, we call objects "things" if they are not a tile, but rendered using a sprite sheet of some kind. thingdefs have several of their own properties, which we shall discuss in great detail here.

### thingdef position and distance
The first two properties worth discussing are position and distance. As you will hopefully see, these two are more related to each other than one would think.

position is as you would think it is: it is a 2D point in global space that specifies where the thing is on the level. The first number is the x position and the second number is the y position.

distance is a value used by the rendering system to determine the distance from the player. One of the first steps of rendering is to computer the distance of each thing to the given player position. It then sorts sprites by distance such that things farther away from the player are rendered first. This way, we create the sense that closer objects appear closer since they will obscure farther things as is the case in real life vision.

### rotation
In addition to position, things have a global rotation, specified as an integer degree value between 0 and 359 (bounds inclusive). Rotation specifies the direction a thing is facing. This value is particularly used by the animclass of the thing, which we shall discuss promptly.

### thingdef surf
Before discussing animations in great detail, we need to discuss _what_ gets rendered when dealing with things. The thingdef texture is the surf member, which is an SDL surface. Often times it is referred to as a sprite sheet, which is a colloquialism for an image that holds all the animation frames of an object in a game.

The implication here is that the thingdef surf can be animated. Indeed, the surf can be a single graphic or a collection of them. This way, if you wanted say an NPC that would do a walking animation, you can have that. However, you can't just pack a bunch of frames into a single texture and expect it to magically work. The animation rules have to be coded in. The next few sections will discuss how this is done.

### animclass
In any game, different objects will have different sets of animations. For a given thing in raycore, the way we animate it is dependent on its "animation class" (called animclass). The animclass is an id that specifies the animation algorithm we use. In raycore, we have three default animation algorithms:

* `animclass == 0`: There is no animation, so we render a single image.
* `animclass == 1`: For each of the cardinal and intercardinal (N, NE, E, SE, S, SW, W, NW) directions, there is a single frame. 
* `animclass == 2`: For each of the cardinal and intercardinal directions, there is both an animation and still frame.

In the next sections, I will discuss the animdef stucture itself (which stores animation data), and then I will discuss how to add a new animation to the system

## animdef
An `animdef` defines a single sequence of frames for an animation. Animations progress from left to right and typically they are are a single row of frames on the texture. This ought to imply that every animation starts at the leftmost side of a texture and progress towards the rightmost side. However, animations can start anywhere (although they will always go right).

### num_frames, frame_time, and curr_frame
The number of frames is explicitly defined by `num_frames`. It's not enough to keep track of the number of frames, we also want to know the time we stay on a particular frame. This is governed by the `frame_time` value. It tells us how long a single frame is displayed in milliseconds. Finally, we need to know what frame we currently are on. This is controlled by `curr_frame`.

### bRepeats and bRunning
`bRepeats` tells us if an animation is be played once, or if it is to be played as a loop. In addition, `bRunning` will tell us if an animation is currently running or if it is stopped.

### start_ticks
`start_ticks` is used to update the animation. Essentially, the value stores the tick when the animation starts. This way, we can compare the tick count later to this and when their difference is greater than the `frame_time` we change the frame as needed. I would look at `animation.c` to see where and how this value is used.

### start_x and start_y
`start_x` and `start_y` are a way to control where an animation starts on the sprite sheet. Recall that all frames are 64 pixels squared. So `start_x` and `start_y` will not be a specific pixel, but a values we multiply by 64 to get the desired pixel on the screen. For example, if `start_x` is 2 and `start_y` is 3, then the pixel row and column we start an animation at is 192 and 128 respectively.

It's important to note how these values are used in conjunction with `curr_frame`. Essentially, `start_y` specifies the row of the texture an animation begins, `start_x` is the column. Recall that animations are defined as a row of frames. So `curr_frame` is like an offset applied to `start_x` to resolve the 64 squared pixel frame we want to render.

## How to add an animation class
A large part of adding a new animation is drawing the frames. Although you'd think this goes without saying, I feel it's worth mentioning here, as well as some rules:

* All animation frames must be 64 pixels by 64 pixels.
* I would recommend making your texture dimensions integer multiples of 64 so that you will not run the risk of partial frames or weird rendering issues
* The start of an animation can be anywhere (that is a multiple of 64). When I mean "start" I mean the top-left pixel of the first frame.
* Continuing from above, all animations progress from left to right, so the frames of your animation should be from left to right as well.

And that's about it. Next, we need to choose a number to identify the animation class. I will assume a number greater than 2, because 0, 1, and 2 are already used by the system. For this tutorial, let's go with 3.

Now, go to `thing.c`. The cool thing about animation classes is that their entire definition is dealt with in this file, so we needn't jump around the entire project. Near the top of the file, you will see something like this:

```
static void initialize_anim_class_0(struct thingdef* empty_thingdef);
static void initialize_anim_class_1(struct thingdef* empty_thingdef);
static void initialize_anim_class_2(struct thingdef* empty_thingdef);

static void update_anim_class_0(struct thingdef* thing, const int player_rot);
static void update_anim_class_1(struct thingdef* thing, const int player_rot);
static void update_anim_class_2(struct thingdef* thing, const int player_rot);
```

the `initialize_anim_class_` function actually fills out all the animdef data for a thing whose anim class is the one we are creating. the `update_anim_class_` function will govern when we change frames and what not. Take a look at those functions to get an idea of how you might want to implement your animation.

Once you've created these functions, navigate to `create_thingdef`. You should see an if-statement that looks like this:

```
if(anim_class == 0)
    initialize_anim_class_0(empty_thingdef);
else if(anim_class == 1)
    initialize_anim_class_1(empty_thingdef);
else if(anim_class == 2)
    initialize_anim_class_2(empty_thingdef);
else {
    printf("WARNING: thing has bad anim_class. Make sure it is set to 0, 1, or 2\n");
    initialize_anim_class_0(empty_thingdef);
}
```

Add an `else if` clause for your animation class that calls your implementation of `initialize_anim_class_`. Now your animation should be initialized. Our last step is to call our implementation of `update_anim_class_`. Navigate to
`update_thing_anims`. You should see an if-else block that looks like the following:

```
if(map->things[i].anim_class == 0)
    update_anim_class_0(&map->things[i], player_rot);
else if(map->things[i].anim_class == 1)
    update_anim_class_1(&map->things[i], player_rot);
else if(map->things[i].anim_class == 2)
    update_anim_class_2(&map->things[i], player_rot);
```

Add an else-if statement that checks your anim class id and calls you implementation of `update_anim_class_`. At this point your animation is now being used by the system!

## entity

TODO: Move entity into its own article.

# Signals
## signal_level_transition and signal_next_spawn