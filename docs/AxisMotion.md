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

### set_axis

Sets the axis of this motion to the (normalized) axis.

### update_motion

Updates the motion vector of this object, thenreturns the updated vector for convenience.Applies current jerk and acceleration, then setsthe new speed of the vector.

### get_motion

Gets the current motion vector of this object.

### set_motion

Projects the given motion vector onto the axisof this object, then sets the motion vector to the result.Ignores max_speed.Useful for setting motion with move_and_slide.

### set_speed

Sets the speed of this AxisMotion to new_speed.

### get_speed

Gets the current speed of this object.

### add_speed

Adds the given speed added_speed to this AxisMotion.

### interpolate_speed

Linearlly interpolates the speed towards the target speedas scaled by weight. Useful if you wish to add automaticdeceleration along an axis.

### set_accel

Sets the acceleration of this AxisMotion to new_accel.

### add_accel

Adds the given acceleration added_accel to this AxisMotion.

### get_accel

Gets the current acceleration of this object.

### set_jerk

Sets the jerk of this AxisMotion to new_jerk.

### add_jerk

Adds the given jerk added_jerk to this AxisMotion.

### get_jerk

Gets the current jerk of this object.
