# Files

## index.ts
This is where much of the game logic is handled. All of the socket listeners are created here. There are two pieces of code that run periodically. The first is an action queue (for more info on this, see queue.ts). The second is a function that checks if the game has ended and decides a winner.

## effects.ts
This is where the effects of an action are applied. `applyEffects` is run after an action is completed and is successful.

## init.ts
This is where all of the initial game data is initialized. Currently, the things initialized are the actions, networks graphs, and the teams. This code runs if the `.init` file does not exist.

## queue.ts
The ActionQueue class keeps track of the actions that are currently running. When an action reaches its end time, it is popped off of the queue and processed.

## game-state.ts
Functions related to managing the game state. The game state is the data stored in the Game single type.

## utilities.ts
Functions that are shared between files.

## consts.ts
Any constants that are meant to be changed easily.

## types.ts
The different interfaces and types used in the code.