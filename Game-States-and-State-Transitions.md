In this page, we shall discuss states, state translations, and how to add a new state to the system.

# What is a State?
Let's get an intuition for a 'state' (often also called a 'game state') by thinking about a particular scenario. When you first boot up a game, you go through something like the following: first, you see a series of animations for developer logos; then you see the main menu, wherein you configure properties of the game; and then you hit 'play' and you are finally playing the game. Before the user could start playing, they had to pass several states: developer logos, main menu, and then the game.

So given this, we've an idea about what states are. Essentially, depending on the state of the game, we update and render things differently. In raycore, we currently have two states the game can be in: Main Menu and Example. Main Menu presents a graphic of how to use raycore, and Example renders an environment the user can walk around. These two states behave vastly different, so how do they work?

## Loop Handling
Before we can understand how states work, let's briefly explore how loop handling in raycore works. Go ahead and open up `loop_handling.c` and navigate to the `do_loop` function. Essentially, it does the following:

```
1. Check for keyboard input (process_input)
2. Do a step of non-rendering frame logic (update)
3. Do a step of rendering frame logic (draw)
4. Check if a state transition needs to occur
```

Obviously there's more to the `do_loop` function. Each of these steps invokes a function tied to the `curr_state` variable (also in `loop_handling.c`). Also found here are the variables `state_main_menu`, `state_example`. So `loop_handling.c` stores each state, updates the appropriate state, and handles state transitions. We know broadly what states are, and how they are managed in the system.

Let's now open up the file `src/states/state.h`. In here, we see the concrete definition of a game state. So in more formal terms, a state is responsible for handling the per-frame logic of the game at different times. It may be instructive to think of game states as mini-programs, each with their own per-frame logic. Looking at the state struct, we've the following functions:

initialize: This is called during the loop_handling's `initialize` function. We call this when we first boot up the game.

enter: We'll discuss this and leave in a few. When we enter a state, we call this.

leave: Like enter, I'll discuss this in a few. As the name implies, we call this when we leave a state.

process_input: This is called in `process_input` in `loop_handling.c`. This should be called when we want to check for input, as the name implies. However, as the example state shows, a lot of input handling logic can happen in update.

update: Governs how 
void (*draw)(SDL_Renderer*);
void (*clean_up)();
int (*quit)();
int (*next_state)();
void* (*get_pass_message)();


TODO: Finish me!