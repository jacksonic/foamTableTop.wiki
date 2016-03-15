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

### One Frame
1. New Frame starts
2. All calculations must be finished at this point; heading and position information for each entity is updated. Flag entities that are found to no longer exist. Flag new entities. Perhaps flag entities that have not changed to save work later.
3. Remove graphics for entities that no longer exist (ie. projectiles that impact this frame, destroyed enemies)
4. Add graphics for new entities (ie. newly arrived enemies, explosions)
5. Update heading and/or position of all entity graphics, except those flagged to have not changed. Entities that no longer exist are skipped because they have already been removed from the graphics side of things.
6. Remove entities that no longer exist from DAO(s). They're gone for good now.
7. End of Frame. Calculations for heading/position and existence for each entity are done again, and then a new frame starts.
