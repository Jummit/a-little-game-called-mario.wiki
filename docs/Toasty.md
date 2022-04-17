# Toasty[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd)

## Members

### target_coin_streak[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L25)

 The number of coins to be collected before CoinTimer runs out



### can_activate_secret[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L29)

 While the "toasty guy" is on screen, allow a certain button combo to activate

 a secret. This value is toggled by the AnimationPlayer.



### coins_collected_streak[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L33)

 The current number of coins collected since the last time CoinTimer ran out



### can_toasty[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L37)

 Whether or not the "toasty guy" can appear. On a cooldown defined by the Cooldown

 timer.



## Methods

### activate_secret() -> void[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/Toasty.gd#L55)

 Use this function when you add a secret trigger following a button combo.

