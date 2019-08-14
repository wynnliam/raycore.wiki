In this article, I will discuss the mapdef structure. This will explain the various members of the mapdef struct, but it will NOT describe how a mapdef is loaded from file. That will be a separate article. 

# The Broad Overview
The mapdef struct describes _what_ we render. They specify the size of the environment, the textures used, the sprites, and so on. In addition, the mapdef stores objects we call "entities" which, as you will see, are the way we put game logic into our levels. Without entities, the most you can do is walk around a level.

## What exactly _is_ a mapdef?
I've explained in broad strokes the use of the mapdef. At their core, the mapdef is a grid of tiles. Each tile can either be a wall (walldef) or a floor/ceiling pair (floorcieldef). Furthermore, mapdefs store a list of the sprites we want to render (what we call "things") and a list of the entities, which govern game logic. So things like spawn points, level transitions, and so on, are entities.

There is of course much more to mapdefs than this. The rest of this article details the different parts of the mapdef.
You will find what members are, their purpose, and any quirks that exist in mapdefs (believe me, there are a lot of them).

# Properties
## Layout, Tile Count, Map dimensions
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