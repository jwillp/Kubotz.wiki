 A hitbox is the main structure to represent the execution of an attack. It is also used to represent how the   
physical structure of the entities in the game interact with attacks.

##Hitbox types
The ones with [COLLIDE] tag means that they will change their movement when another [COLLIDE] collides with it.  
The ones with [NON-COLLIDE] tag means the they will pass through anything

* **Inert**      : Boxes used solely for collision detection, not responding to any attacks. [COLLIDE]
* **Damageable**  : Hurt box, the vulnerable area of an entity. [COLLIDE]
* **Offensive**   : Used for most attacks, they deal damage upon collision with another hitbox. [NON-COLLIDE]
* **Intangible**  : These act like sensors and no damage will be taken upon collision with it. [NON-COLLIDE]
* **Invincible**  : These hitbox will collide, but no damage will be taken
* **Grab**      : These are used for the Grab reach of an entity [NON-COLLIDE]

##Interaction

**Inert** + **ANYTHING** = nothing

**Damageable** + **Offensive** = take damage
**Damageable** + **ANYTHING_ELSE ** = nothing


**Offensive** + **Offensive** = if the difference between both attacks is more or less 5 they clash, otherwise the strongest one is prioritized


