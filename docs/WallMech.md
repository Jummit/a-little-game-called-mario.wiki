Using the Enemy class that someone else made.

The Bub enemy is using collision layer 4 and mask 2 so this enemy is as well.
Unfortunately, most of the worlds are made as layer 1 so we need to mask 1
WallMech so it interacts with most worlds. This should be refactored later.
Also reusing the `res://scenes/enemies/Bullet.tscn` and `res://scenes/SimpleExplosion.tscn` for now


## Members

### max_speed[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd#L25)

 Exported vars for level designers

 For reference, Vector2.LEFT = (-1, 0) Vector2.DOWN = (0 ,1)



## Methods

### ai(_delta: float) -> void[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd#L46)

 This is function from Enemy.gd that we're overwriting



### move(_delta: float) -> void[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd#L52)

 This is function from Enemy.gd that we're overwriting



### kill(killer: Object, damage: int = 1) -> void[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd#L84)

 The PlayerProjectile.gd expects the enemy to be in the "enemy" group

 and have a "kill(killer)" function. I think this would be better as a

 genearl signal, but this is how it is currently done.

 Here I am overwriting the Enemy.gd's kill function since this unit

 has health and therefore acts differently.

 PlayerProjectile.gd does NOT supply a damage value, however

 I added a damage var here in case other powerups will eventually

 It is set to 1 here so the game doesn't complain if the projectile has no

 damage var.



[Source Code ↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd)