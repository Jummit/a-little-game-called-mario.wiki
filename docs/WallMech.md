# WallMech[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd)

## Members

### max_speed[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd#L21)

 Exported vars for level designers

 For reference, Vector2.LEFT = (-1, 0) Vector2.DOWN = (0 ,1)



## Methods

### ai(_delta: float) -> void[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd#L42)

 This is function from Enemy.gd that we're overwriting



### move(_delta: float) -> void[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd#L48)

 This is function from Enemy.gd that we're overwriting



### kill(killer: Object, damage: int = 1) -> void[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/WallMech.gd#L80)

 The PlayerProjectile.gd expects the enemy to be in the "enemy" group

 and have a "kill(killer)" function. I think this would be better as a

 genearl signal, but this is how it is currently done.

 Here I am overwriting the Enemy.gd's kill function since this unit

 has health and therefore acts differently.

 PlayerProjectile.gd does NOT supply a damage value, however

 I added a damage var here in case other powerups will eventually

 It is set to 1 here so the game doesn't complain if the projectile has no

 damage var.

