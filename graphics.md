## Graphics, or How to make spaceships look nice

Requirements for the graphical elements:
* scale-able
* not too processor intensive
* rotatable (this is important for the enemy spaceships!)

Canvas covers all of these points. It can utilize either pre-rendered images or vector graphics (utilizing something like KineticJS to help with this is highly advisable) and manipulate them appropriately.

Every frame will require an update to position and heading (facing) of each object. Projectiles only need heading updated once since they fly straight. The enemies, missiles, and the turret and aiming reticule will need both every frame. Explosions/hits stay in place and simply need to be animated to completion. Things like stars and the rift may animate (twinkling/pulsating) but are essentially static.

To figure out:
* Frame rate: tie game to fixed frame rate or run frames as fast as possible and have game operate on its own time scale? Fixed frame rate will mean there shouldn't be unnecessary frames (ie refreshing when little or nothing has changed) but could run into problems if the game bogs down such that it can't hit that frame rate.
* vector or pre-rendered images. Pre-rendered could be more detailed, but vector graphics generated in canvas will likely animate and rotate better. Depends on the desired art style too (vectors are ideal for recreating the look of old arcade games like Asteroids).
* maybe other things...