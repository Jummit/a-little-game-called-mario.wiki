# Enemy[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/Enemy.gd)

## Signals

### dying(killer)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/Enemy.gd#L6)

Emitted when the enemy is moving into a dead state.

### dead(killer)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/Enemy.gd#L8)

Emitted when the enemy has actually shuffled off this mortal coil.

## Members

### alive[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/Enemy.gd#L12)

Determines if the enemy is alive or not. AI and movement will onlybe processed if alive is true.

## Methods

### is_dying() -> bool[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/Enemy.gd#L33)

Is the enemy in a death state?

### disable_collision()[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/Enemy.gd#L63)

Helper function to disable collision. Useful if you want the enemy tofall through the world, for instance.

### ai(_delta: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/Enemy.gd#L74)

Override this function to implement enemy-specific AI.#The ai function is called every _process tick and is used to implementspecific AI traits for enemies such as deciding on movement or playerinteraction. Note that decisions about movement can happen here, butshould only be implemented in the move() function which happens duringthe physics step.

### move(_delta: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/Enemy.gd#L81)

Override this function to implement enemy-specific movement.#Called every _physics_process tick to move the enemy, if necessary.