In this article, I will go into great detail about thingdefs. This will include a survey of the members of the thingdef struct, a similar survey of the animation struct, and then finally how to add animations to things.

The name "thing" came from the original DOOM, which was a name given to objects that were not geometry. In the same vein, we call objects "things" if they are not a tile, but rendered using a sprite sheet of some kind.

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

![Example](https://github.com/wynnliam/raycore/blob/master/bin/assests/sprites/statue.bmp)

* `animclass == 1`: For each of the cardinal and intercardinal (N, NE, E, SE, S, SW, W, NW) directions, there is a single frame.

![Example](https://github.com/wynnliam/raycore/blob/master/bin/assests/sprites/officer.bmp)

* `animclass == 2`: For each of the cardinal and intercardinal directions, there is both an animation and still frame.

![Example](https://github.com/wynnliam/raycore/blob/master/bin/assests/sprites/guard.bmp)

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

