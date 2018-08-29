Here I write my thoughts about low-level unit control problems. Higher-level unit control problems may be found in the "[Tactics](https://github.com/avan994/Arrakhammer/wiki/Tactics)" page instead. Some are implemented already - most are likely not. 

---

**Maintaining Formation**

Given that units are in proper formation, and given a singular point as a target location, assume the path to target location is such that all units may travel along, in a straight line, without impediment. Then, a formation can be maintained by selecting a central unit, which will go to the singular point exactly, and having all other units approach the point plus their personal offset relative to central unit. So long as the paths remain exactly parallel, and the units are of exactly equal speed, the formation is maintained. If the units are not of exactly equal speed, one may choose to have some slow down. So long as units do not collide much with one another, formation will be maintained. 

When terrain proves an issue, maintenance of formation should be irrelevant. The formation can be reformed when terrain is no longer an issue.

Note that due to unusual pathfinding problems with Brood War, it may be necessary to add flocking algorithms to reduce collisions. 

**Encouraging Formation**

Given that units are not in proper formation, and given a singular target position, define a "safe" formation as a concave, that is preferentially about 2-3 units thick, curled around the target. (A 1-unit thick concave is weak to attacks from the side)

We consider especially the worst, and yet common, case "conga line." To form a concave, an option is to "rotate" the line. In a flat plain, select an appropriate central location, then rotate around said point, until termination conditions - say, a measure of concavity - is achieved locally. 

We then examine other cases. In a flat plain, drawing a line between central location and target, it suffices to send left-of-line units more left, and right-of-line units more right. Hence, rotate in the direction closer to the perpendicular line.

With a wall on one side, say left side, the central location must be slightly towards the wall, so that all units have a preference to go more right, and avoid it. With a wall on both sides, no action should be taken, as the units must enter into a wider area before forming. Note that a wall may also be defined as being formed from immobile units or buildings, and not just from terrain. 

Note: There are indications that the encouragement of formation is something that machine learning is already capable of doing, which may be interesting to consider. 

**Pre-emptive Large-Scale Surround**

Suppose a long-range unit deathball has been formed. The goal for a lower-ranged army is maximization of surface area, which is accomplished by a large-scale pre-emptive surround, before starting the fight. Here we consider the radius units have to start this at, the optimal average separation distance between units to avoid collisions. 

Now, a deathball roughly approximates the shape of a circle (otherwise, it's not a deathball, and most likely should be treated as a concave or line, where attacking a side is favorable). Let's say the deathball has radius R1>4. Against a Terran army, one wants to be no closer than range 12 to the deathball's edge, because it may have siege tanks -- so let's say the surround is formed R2>R1+12 radius away from the deathball's center. 

To maximize surface area, one therefore wants to form roughly a circle around the deathball (which can be organically formed by finding the closest location R2 away from an enemy satisfying parameters). Additionally, we note that when the units charge in, the circle will contract, and adjacent units may collide. Collisions indicate inefficient use of surface area. To minimize collisions, then, the starting units need to be a certain distance apart. What is this distance?

First, assume no units die charging in, and that all units are of the same type. The circle will contract from radius R2 to R1, with relative circumferences 2πR2 and 2πR1. There can be no more than k2πR1 units on the outer circle, equally spaced apart, for some constant k. The expected range of k is [1,2] depending on the average size of the units (2 being zerglings, and 1 being ultralisks).

The spacing therefore can be determined from the extra space:

(2π)(R2-R1) / (k2πR1) = (R2-R1)(kR1)

Now, since some units will actually die charging in, so we want to underestimate this value most of the time. We can check a few possible values to see if variation would have any significance. Let's say R2-R1, the distance units will stay away from the deathball, will usually be 16. So we just want to vary k and R1:

= (16)(kR1)

A reasonably sized deathball may have 6<R1<10, and 1<k<2. kR1 is therefore bounded by 6-20. The result is then bounded by:

16/20 < separationDistance < 16/6 

0.8 < separationDistance < 2.6

This suggests that having a separation distance of 1 tile is a reasonable underestimate to use for a large-scale surround. Having too much separation distance with a small force would be bad, however, as units would be fighting too-separate battles, so we'd want to set 3 as the "maximum" separation distance. Additionally, units of very different range values, such as zerglings and hydralisks, may be allowed to be, and probably should be,  much closer together. 

There is also a point should we should start trying to pack them even tighter. Basically, it's fine as long as we have more than k2πR1 units, or the terrain is packed (in which case one should probably just find a better place to fight). For typical zerg units desiring surrounds (zerglings and hydralisks), we'd have k=2 and R1=8, so that would be more than 100 units. Fairly uncommon scenario. 

**Reactive Small-Scale Surrounds**

Detect the unit that is the most behind. Send the closer units to the opposite side of the enemy relative to the most behind unit. End the surround when an appropriate termination condition is satisfied -- for example, perhaps a sufficient number of units have gotten in range. Locally, a single unit may be allowed to stop under the right conditions, so long as it does not impede fellow units. The surround will happen like water flowing through the cracks -- the only complication is the termination condition. 

Termination conditions would likely be a combination of the following:

1. A sufficient number of enemy units are surrounded, locally. Considered if we have far more units than enemies.
2. A sufficient number of allies are in attack range, locally. Considered if we have far fewer units than enemies.

**Mutalisk Circling**

Simple enough with potential fields -- select, say, a point source (average position of threatening enemies), and a point drain (average position of workers). This generates a field that converges on the drain (except for exactly along the line through both points, on the side of the source, which can be exited with a random, small perturbation). Make the mutalisks follow this potential field when they are in doubt about fighting. 

**When to Kite**

Stage 1. "Single Target" Approach

We consider the case of a single target. The following are clear cases:

1. If the enemy has exceptionally higher range, do not kite (much).
2. If the enemy has both less range and less movement speed, kite.

Beyond that, we must also consider the attack speed, because many units must stop moving to attack -- moving is typically slower than a continuous attack. Suppose the enemy has only as much as a small range advantage. Its movement speed advantage does not factor in much.

3. If the enemy has faster attack speed, kite.
4. It follows that if the enemy has slower attack speed, or is running away, chase.

We consider drawbacks. Against many enemies, this approach may both kite too much, and too little. One must decide a sufficient measure to kite, chase, or stand, against many enemies. In particular, this approach tends to "chase" too much into risky situations, and also kite despite having front-line or terrain support. 

We consider possible measures: 

Stage 2. A "Pessimist" Approach

If ANY single enemy worth kiting is approaching, kite, according to the **average** kiting vector over all relevant enemies. Otherwise, stand or chase based on a singular target. 

We then consider drawbacks. This approach "kites too much," but does not "kite too little." Following this rule, one may kite into disadvantageous terrain or bad formation. Additionally, if we have front-line support, backing off would disadvantage the front-line. Hence, this rule does not sufficiently consider terrain and allied context. 

Stage 3. "Tactical" Adjustments

We start then with a "pessimist" approach, and then apply low-level tactical analysis. Required tactical analysis would, in theory, include the following considerations:

a. Determine the presence of front-line support, locally. So long as we have front-line, kiting away is unnecessary. Determine, also, whether the unit is serving as front-line support, possibly for artillery. 

b. Consider the level of mobility. If we have no room to kite, don't focus on kiting. If, instead, group mobility would be greatly enhanced by moving a single unit in another direction, then the unit's movement in said direction would be preferred (for example, if the unit is blocking a chokepoint with allies behind). 

c. Consider the impact on formation. If kiting would negatively impact formation, typically kiting should still be done, but with a minor tendency to maintain formation added, such as a small "force" towards the right direction. Small-scale formation benefits can be achieved with flocking-like tendencies to run towards allies for help, and to avoid collisions. 

d. Consider hazards to avoid, like storms and splash damage, and factor them into kiting. 

**Scarab Dodging**

The simple-yet-effective concept I implemented for scarab dodging is to predict the scarab's future position using its location and velocity. This achieves the goal of dodging the scarab if it is a threat, and not overreacting if it isn't, as a scarab tends to fizzle, and can only have one target. This has the drawback of requiring a unit to have sufficient movement speed to escape the scarab, however. Slower units, like workers, are advised to run preemptively. 

**Targeting -- Walls and Focus Fire**

Some bots still need to decide whether to attack a wall. Wall detection is easy enough. Simply iterate, recursively, through all relevant enemy buildings, checking if their edges are connected to at least two "distinct low mobility regions" -- whether that be other buildings or tight terrain -- and then mark them as being a wall if so. A heuristic for distinction could be that the two closest terrain edge-points are at least a 2x2 building apart. An anti-self-walling mechanism can be constructed in a similar fashion.

Regarding focus fire, we consider a simple case, where there is no artillery behind a front line to be concerned about -- say, all enemy units are identical, but with varying values. Focus firing should arise organically from, first, keeping track of allied targets, and second, selecting the lowest-HP (including allied target damage values) enemy unit, scaled by their value. 