Here I write notes about micro algorithms which are of interest to me, but which may or may not yet have been implemented

**Surrounds**

Detect the unit that is the most behind. Send the closer units to the opposite side of the enemy relative to the most behind unit. End the surround when an appropriate termination condition is satisfied -- for example, perhaps a sufficient number of units have gotten in range. Locally, a single unit may be allowed to stop under the right conditions, so long as it does not impede fellow units. 

**Maintaining Formation**

Given that units are in proper formation, and given a singular point as a target location, we will assume the path to target location is not greatly impeded by terrain, such that all units may approach it in a straight line. Then, a formation can be maintained by selecting a central unit, which will go to the singular point exactly, and having all other units approach the point plus their personal offset relative to central unit. Conceptually, the paths are parallel. 

**Encouraging Formation**

Given that units are not in proper formation, and given a singular target position, define a "safe" formation as a concave, that is preferentially about 2-3 units thick, curled around the target. 

We consider especially the worst, and yet common, case "conga line." To form a concave, an option is to "rotate" the line. In a flat plain, select an appropriate central location, then rotate around said point, until termination conditions - say, a measure of concavity - is achieved locally. 

We then examine other cases. In a flat plain, drawing a line between central location and target, it suffices to send left-of-line units more left, and right-of-line units more right. Hence, rotate in the direction closer to the perpendicular line.

With a wall on one side, say left side, the central location must be slightly towards the wall, so that all units have a preference to go more right, and avoid it. With a wall on both sides, no action should be taken, as the units must enter into a wider area before forming. Note that a wall may also be defined as being formed from immobile units or buildings, and not just from terrain. 

**Scarab Dodging**

The simple-yet-effective concept I implemented for scarab dodging is to predict the scarab's future position using its location. This achieves the goal of dodging the scarab if it is a threat, and not overreacting if it isn't, as a scarab tends to fizzle, and can only have one target. This has the drawback of requiring a unit to have sufficient movement speed to escape the scarab, however. Slower units, like workers, are advised to run preemptively. 

**When to Kite**

The following are clear cases:

1. If the enemy has exceeding higher range, do not kite it much. 
2. If the enemy has both less range and less movement speed, kite it. 

Beyond that, we must also consider the attack speed, because many units must stop moving to attack -- moving is typically slower than a continuous attack. Suppose the enemy has only as much as a small range advantage. Its movement speed advantage does not factor in much.

3. If the enemy has faster attack speed, it is worth it to kite it. 
4. It follows that if the enemy has slower attack speed, or is running away, it is best to chase it preemptively instead, to avoid being kited.

Now, this is for a single enemy. One must decide a sufficient measure to kite, chase, or stand, against many enemies. 

