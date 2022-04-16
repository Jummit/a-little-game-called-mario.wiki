# PlayerProjectile

## Signals

### destroyed

Emitted before deletion.

## Methods

### start_moving(dir: Vector2 = Vector2()):

This is called by the player to set things in motion

### _handle_start(_dir: Vector2):

Override this to play sounds or other animations

### _handle_movement():

Override to do anything else than move in a straight line

### _handle_destruction():

Override to add fancy effects
