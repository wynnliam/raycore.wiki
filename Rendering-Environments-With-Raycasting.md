In this page, I will briefly discuss how environments are rendered via raycasting.

# What is raycasting?
"Raycasting" is a technique that can be used for a plethora of problems. Usually, such problems are in the realm of computer graphics. At the core of raycasting are "rays". Rays are just lines. However, the "casting" part of "raycasting" implies that these rays travel. This is indeed so. Essentially, rays are casted (spawned or start) at some position, and travel in a fixed direction until they collide with a surface. From here, you use this intersection to do something.

In the case of raycore, we render a vertical line of pixels with some length depending on the distance the ray traveled.
Essentially, the overall algorithm boils down to:

```
For each column of pixels on the screen:
    1. Cast a ray, and have it travel in some fixed direction.
    2. If the ray hits a wall:
        a. Determine where the wall was hit, and how far the ray had to travel before it hit that wall.
        b. Render the appropriate column of wall texture pixels onto the current screen column. Be sure
           to scale this texture column such that it's smaller the farther the ray traveled.
```

# The underlying mathematics and theory of raycore's raycasting system
As it turns out, I've already documented the mathematics and theory for raycasting in raycore. Here are a series of posts on this topic:

1. Wall Rendering: https://wynnliam.github.io/raycaster/news/tutorial/2019/03/23/raycaster-part-01.html
2. Sprite Rendering: https://wynnliam.github.io/raycaster/news/tutorial/2019/04/03/raycaster-part-02.html
3. Floor/Ceiling Rendering: https://wynnliam.github.io/raycaster/news/tutorial/2019/04/09/raycaster-part-03.html
4. Optimization Techniques: https://wynnliam.github.io/raycaster/news/tutorial/2019/05/03/raycaster-part-04.html

With these articles, you should have an easier time following most of the raycasting code.

## A brief aside: Why do you keep spelling it as "raycasting" instead of "ray casting"
Yeah I know it's wrong. At first this was a mistake I kept making early on, and I think it got ingrained in my head. One day I may fix that, but I kind of like it as like a strange marketing thing.