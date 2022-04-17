## Members

### max_speed[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L16)

 Defines the maximum speed of this AxisMotion object.



### max_accel[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L18)

 Defines the maximum acceleration of this AxisMotion object.



### max_jerk[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L20)

 Defines the maximum jerk of this AxisMotion object.



## Methods

### set_axis(axis: Vector2)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L40)

 Sets the axis of this motion to the (normalized) axis.



### update_motion() -> Vector2[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L48)

 Updates the motion vector of this object, then

 returns the updated vector for convenience.

 Applies current jerk and acceleration, then sets

 the new speed of the vector.



### get_motion() -> Vector2[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L55)

 Gets the current motion vector of this object.



### set_motion(motion: Vector2)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L63)

 Projects the given motion vector onto the axis

 of this object, then sets the motion vector to the result.

 Ignores max_speed.

 Useful for setting motion with move_and_slide.



### set_speed(new_speed: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L68)

 Sets the speed of this AxisMotion to new_speed.



### get_speed() -> float[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L73)

 Gets the current speed of this object.



### add_speed(added_speed: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L78)

 Adds the given speed added_speed to this AxisMotion.



### interpolate_speed(target_speed: float, weight: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L85)

 Linearlly interpolates the speed towards the target speed

 as scaled by weight. Useful if you wish to add automatic

 deceleration along an axis.



### set_accel(new_accel: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L90)

 Sets the acceleration of this AxisMotion to new_accel.



### add_accel(added_accel: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L95)

 Adds the given acceleration added_accel to this AxisMotion.



### get_accel() -> float[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L100)

 Gets the current acceleration of this object.



### set_jerk(new_jerk: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L105)

 Sets the jerk of this AxisMotion to new_jerk.



### add_jerk(added_jerk: float)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L110)

 Adds the given jerk added_jerk to this AxisMotion.



### get_jerk() -> float[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd#L115)

 Gets the current jerk of this object.



[Source Code ↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scripts/AxisMotion.gd)