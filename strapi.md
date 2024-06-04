# Types

## Action
An action that a user can perform. Effects are what happens after the action completes and is successful.

## Pending-Action
An action that is currently running.

## Resolved-Action
An action that has completed.

## Message
A message that a user has sent to another.

## Team
The two teams. Currently, the game assumes that there are only two teams and will not work with more. The modifiers for the roles are stored here.

## User
A registered user. Set the team and role here.

## Node
A network node.

## Edge
An edge that connects two nodes.

## Game
Information related to the game state.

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

# Adding an Action Effect
1. Create a new effect component in Strapi.
2. Add the component to the `effects` dynamic zone in Action.
3. Add a case to the switch statement in `effects.ts` and add your code there.