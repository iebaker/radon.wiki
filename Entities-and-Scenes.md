## Entities
An `Entity` is a representation of anything which inhabits the world of a `Game`. An `Entity` is something like the player, an enemy, a bullet, or a wall. An `Entity` needs to support being viewed in three different ways

1. As something which can be drawn to the screen
2. As something which can move and be collided with for physics calculations
3. As something which tracks game logic, like taking or dealing damage

These views are often related, but with varying levels of detail. An `Entity` may be rendered as a complex shape, but collided with as a simpler one, and contain multiple logical connections/respnses related to things such as keyboard input, or a set of hitboxes being triggered.

## Scenes
A `Scene` is a collection of `Entity` objects, and some global properties such as gravity or distance fog.