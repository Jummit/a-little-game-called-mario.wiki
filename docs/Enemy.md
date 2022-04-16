# Enemy

## Signals

### dying(killer)

Emitted when the enemy is moving into a dead state.

### dead(killer)

Emitted when the enemy has actually shuffled off this mortal coil.

## Members

### _dying

A midpoint between being alive and not. The enemy will die eventually,but will wait for things like animations to finish first.

## Methods

### is_dying() -> bool:

Is the enemy in a death state?

### _handle_dying(_killer):

Override this function to implement enemy-specific death animations,sounds, effects, etc.#Prepares the enemy for leaving their physical form. Trigger any deathanimations or sounds here. Supports yielding until animations, etc. arecompleted. Once this function returns the enemy will be removed.

### disable_collision():

Helper function to disable collision. Useful if you want the enemy tofall through the world, for instance.

### ai(_delta: float):

Override this function to implement enemy-specific AI.#The ai function is called every _process tick and is used to implementspecific AI traits for enemies such as deciding on movement or playerinteraction. Note that decisions about movement can happen here, butshould only be implemented in the move() function which happens duringthe physics step.

### move(_delta: float):

Override this function to implement enemy-specific movement.#Called every _physics_process tick to move the enemy, if necessary.
