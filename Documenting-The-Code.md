Documentation is a very important part of a collaborative project.

The documentation in the wiki is directly generated from the source code.

Here is an example of a documented script:

````gdscript
extends Sprite

"""@wiki
A basic enemy.

A more detailed description
spanning multiple lines.

**Markdown support!**

```gdscript
A code block
```
"""

# Emitted when the enemy is hit.
signal hit

# The enemies health.
# When hit, a signal is emitted.
var health: int = 10

# Hit the enemy.
func hit(amount):
   health -= 1
````

To be added to the wiki the docstring has to start with `@wiki`.