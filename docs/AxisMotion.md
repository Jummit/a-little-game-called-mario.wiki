# AxisMotion

## Members

### _axis

Defines the vector along which motion is appliedfor this AxisMotion object. E.g., setting axis to (1, 0)will have all motion applied only to the x-axis.Defaults to (1, 1).

### max_speed

Defines the maximum speed of this AxisMotion object.

### max_accel

Defines the maximum acceleration of this AxisMotion object.

### max_jerk

Defines the maximum jerk of this AxisMotion object.

### _motion

Calculated vector motion of this object.

### _accel

Calculated acceleration of this object.

### _jerk

Calculated jerk of this object.

## Methods

### _init(axis: Vector2, speed_max: float, accel_max: float, jerk_max: float):

Initializes this AxisMotion with the given values.axis is normalized and then returned as a positive vector.

### set_axis(axis: Vector2):

Sets the axis of this motion to the (normalized) axis.

### update_motion() -> Vector2:

Updates the motion vector of this object, thenreturns the updated vector for convenience.Applies current jerk and acceleration, then setsthe new speed of the vector.

### get_motion() -> Vector2:

Gets the current motion vector of this object.

### set_motion(motion: Vector2):

Projects the given motion vector onto the axisof this object, then sets the motion vector to the result.Ignores max_speed.Useful for setting motion with move_and_slide.

### set_speed(new_speed: float):

Sets the speed of this AxisMotion to new_speed.

### get_speed() -> float:

Gets the current speed of this object.

### add_speed(added_speed: float):

Adds the given speed added_speed to this AxisMotion.

### interpolate_speed(target_speed: float, weight: float):

Linearlly interpolates the speed towards the target speedas scaled by weight. Useful if you wish to add automaticdeceleration along an axis.

### set_accel(new_accel: float):

Sets the acceleration of this AxisMotion to new_accel.

### add_accel(added_accel: float):

Adds the given acceleration added_accel to this AxisMotion.

### get_accel() -> float:

Gets the current acceleration of this object.

### set_jerk(new_jerk: float):

Sets the jerk of this AxisMotion to new_jerk.

### add_jerk(added_jerk: float):

Adds the given jerk added_jerk to this AxisMotion.

### get_jerk() -> float:

Gets the current jerk of this object.
