An homage to Mortal Kombat.

Upon collecting 10 coins in 2 seconds, Gassy Randal appears in the bottom right
corner of the screen and an audio clip plays saying "toasty" in a high-
pitched voice.

To avoid constant or repeated triggers, there's a five minute cooldown timer,
the Cooldown node.

In Mortal Kombat, if you pressed Down and Start while the "toasty guy" was on
the screen, you would be transported to a secret level.

As of now, this "toasty guy" doesn't have a secret, but there is a variable
that controls whether or not a future secret feature can be activated.

TODO: add a button combo that triggers the secret. It would probably go in an
_input function or _process.


## Members

### target_coin_streak[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L24)

 The number of coins to be collected before CoinTimer runs out



### can_activate_secret[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L28)

 While the "toasty guy" is on screen, allow a certain button combo to activate

 a secret. This value is toggled by the AnimationPlayer.



### coins_collected_streak[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L32)

 The current number of coins collected since the last time CoinTimer ran out



### can_toasty[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L36)

 Whether or not the "toasty guy" can appear. On a cooldown defined by the Cooldown

 timer.



## Methods

### activate_secret() -> void[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L54)

 Use this function when you add a secret trigger following a button combo.



[Source Code ↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd)