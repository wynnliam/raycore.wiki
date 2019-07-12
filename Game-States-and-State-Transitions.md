In this page, we shall discuss states, state transitions, and how to add a new state to the system.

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

* initialize: This is called during the loop_handling's `initialize` function. We call this when we first boot up the game.

* enter: We'll discuss this and leave in a few. When we enter a state, we call this.

* leave: Like enter, I'll discuss this in a few. As the name implies, we call this when we leave a state.

* process_input: This is called in `process_input` in `loop_handling.c`. This should be called when we want to check for input, as the name implies. However, as the example state shows, a lot of input handling logic can happen in update.

* update: Responsible for non-rendering per-frame logic. In theory, this should not include input handling, but it can (Example state does this).

* draw: Responsible for per-frame rendering logic.

* clean_up: When we exit the application, this function gets invoked. So any clean-up the state needs to do is done here.

* quit: A flag that if 0, will mean we want to stay in the application. If not 0, then we are requesting the application be shut down.

* next_state: Returns `STATE_ID_NONE` to mean we want to stay in this state. Otherwise, this will request that we change to the corresponding state when the frame is done.

* get_pass_message: If this state wants to pass some kind of data to the next state, it places it here. Note that the next state will be responsible for cleaning this message if we allocate memory, for example.

## An Aside: State ID's
Each state has a corresponding ID, which is defined in `state.h`. -1 is reserved for `STATE_ID_NONE`. Note too that that the state struct has an id member as well. MAKE SURE THE ID DEFINED IN `state.h` MATCHES THE ID FOR THE STATE STRUCT. The a later section will detail how to create and add a state to a game.

# State Transitions
As I noted above, the loop handler is responsible for state transitions. It does this with two functions, and some code in `do_loop`. The two functions are `get_state`, which returns a pointer to the state corresponding to the given id (or NULL if no state has the given id); and `change_state`, which takes the id of the current state, and the id of the next state, and facilitates the transition from the current to the next state. Finally, the block of code in `do_loop` is as follows:

```
next_state_id = (*(curr_state->next_state))();
if(next_state_id != STATE_ID_NONE)
    change_state(curr_state->id, next_state_id);
```

This could probably be it's own function (and likely will). It grabs the value returned by the current state's next_state function. Recall that this function specifies the state we want to transition to. If this value is not `STATE_ID_NONE`, we invoke `change_state`.

`change_state` is the core of this process. First, we get a pointer to the next_state struct using `get_state`. If this returns NULL, we stay in our state. Otherwise, we invoke the current state's `get_pass_message` which returns a message that we will pass (hence the terrible name) to the next state. Then we invoke the current state's `leave` function. At this point, we are now in a limbo between two states. However, this doesn't last since we assign the current state to be the pointer to the next state, and then promptly call the current state's (now the next state) enter function, and supply it the message and the id of the state that sent the message.

It's important that we tell it what state the message came from because the message is a void pointer. Void pointers are useful for pointers whose type is unknown or could be a number of things. In this case, we could transition from one state to one of many, so knowing where we came from can tell us what the type of message we expect.

# How do I add states to my game?
For this demo, I will walk through how to create and add an imaginary state "My Cool State". Wherever you see "My Cool" or some variation of it, use the name you'd like for your application.

Okay first, navigate to `state.h` in `src/states/`. Near the top of the file, you will see the id's for `STATE_MAIN_MENU` and `STATE_EXAMPLE`. In a similar fashion, add `#define STATE_MY_COOL 2`. Of course, the number needn't be 2, but 2 naturally follows from 1, and it's distinct from -1, 0, and 1. This is an important requirement: states must have unique id's.

Now that we've done this, create two files in `src/states`: `my_cool_state.h` and `my_cool_state.c`. In these files, you will put your code that defines functions for the state struct the system will use. If my state is called "My Cool State", then the prefix of each of my functions will be `state_my_cool_`. Hence, my function names would be:

* `state_my_cool_initialize`
* `state_my_cool_process_input`
* `state_my_cool_update`
* `state_my_cool_draw`

and so on. The definitions of these functions go in `my_cool_state.h` and their implementations go in `my_cool_state.c`.

Now supposing you've implemented these properly, navigate to `loop_handling.c`. Near the top of the file, you will see several state structs (well one is a pointer to a state struct, and there are state structs for the main menu and example states). In a similar fashion, add the line that says `static struct state state_my_cool`.

Next, navigate to the `initialize` function (still in `loop_handling.c`). You will see that we have code for our states that links the function pointers in the state structs to their respective functions. For example, the `state_example.initialize` member is set to `&state_example_initialize`. Do the same thing for `state_my_cool`. It will likely look like the following:

```
state_my_cool.initialize = &state_my_cool_initialize;
state_my_cool.enter = &state_my_cool_enter;
state_my_cool.leave = &state_my_cool_leave;
state_my_cool.process_input = &state_my_cool_process_input;
state_my_cool.update = &state_my_cool_update;
state_my_cool.draw = &state_my_cool_draw;
state_my_cool.clean_up = &state_my_cool_clean_up;
state_my_cool.quit = &state_my_cool_quit;
state_my_cool.next_state = &state_my_cool_next_state;
state_my_cool.get_pass_message = &state_my_cool_get_pass_message;
```

This will now link each of our functions we implemented in `my_cool_state.c` to the state struct the loop handler will use.

The last thing we need to set is the state ID. To do so, add this line below our block of function assignments: `state_my_cool.id = STATE_MY_COOL`.

Now that our state struct is created, the functions are paired, we've only a few more things to do. While still in `initialize` in `loop_handling.c`, you should see a small snippet that looks like this:

```
(*state_example.initialize)(renderer);
(*state_main_menu.initialize)(renderer);
```

We must initialize our state in a similar fashion. So add this line to the snippet: `(*state_my_cool.initialize)(renderer);`

Finally, we have to clean up our state. Go to `clean_up` in `loop_handling.c`. You should see that state_example and state_main_menu have their clean_up functions invoked. Do a similar thing: at the bottom of the function, add `(*state_my_cool.clean_up)();`.

And there you have it! Provided all your functions are implemented correctly, you shouldn't have anymore issues with your state.

# A quick note on naming states
As the above tutorial showed, naming states is hugely important. Not only is "My Cool State" uninformative, you're left with variables with offensively stupid names like "state_my_cool". Please do take a bit of time with naming, because it is important!