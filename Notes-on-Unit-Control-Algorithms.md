Here I write notes about micro algorithms, that I have designed, or thought about, which may or may not yet have been implemented. 

**Flanking**

The concept of flanking is necessary to efficient zerg play, and simple to a human -- send units around terrain, off the beaten path, to a location where they can hit, from behind, enemies that follow the beaten path. "Accidental" flanking occasionally occurs in current bots, but purposeful flanking has some advantages. To an AI, the required rule-based steps are the following:

1. Predict that an enemy will follow a beaten path

2. Decide whether the flanking will succeed

3. Allocate sufficient units for the flanking

4. Pathfind a safe way to the enemy's other side, **without getting detected**

5. Maintain and guess sufficient information on enemy, in spite of fog of war

6. Decide on a good location to fight, based on the army compositions

7. Set up a proper formation (see below)

8. Time the pincer attack correctly on both sides

Notes: It would be interesting if machine learning could solve this problem. 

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

**Surrounds**

Detect the unit that is the most behind. Send the closer units to the opposite side of the enemy relative to the most behind unit. End the surround when an appropriate termination condition is satisfied -- for example, perhaps a sufficient number of units have gotten in range. Locally, a single unit may be allowed to stop under the right conditions, so long as it does not impede fellow units. 

**When to Kite**

1. "Single Target" Approach

We consider the case of a single target. The following are clear cases:

1. If the enemy has exceeding higher range, do not kite (much).
2. If the enemy has both less range and less movement speed, kite.

Beyond that, we must also consider the attack speed, because many units must stop moving to attack -- moving is typically slower than a continuous attack. Suppose the enemy has only as much as a small range advantage. Its movement speed advantage does not factor in much.

3. If the enemy has faster attack speed, kite.
4. It follows that if the enemy has slower attack speed, or is running away, chase.

We consider drawbacks. Against many enemies, this approach may both kite too much, and too little. One must decide a sufficient measure to kite, chase, or stand, against many enemies. In particular, this approach tends to "chase" too much into risky situations, and also kite despite having front-line or terrain support. 

We consider possible measures: 

2. A "Pessimist" Approach

If ANY single enemy worth kiting is approaching, kite, according to the average kiting vector over all enemies. Otherwise, stand or chase based on a singular target. 

We then consider drawbacks. This approach "kites too much," but does not "kite too little." Following this rule, one may kite into disadvantageous terrain or bad formation. Additionally, if we have front-line support, backing off would disadvantage the front-line. Hence, this rule does not sufficiently consider terrain and allied context. 

3. "Tactical" Adjustments

We start then with a "pessimist" approach, and then apply tactical analysis. Required tactical analysis would, in theory, include the following considerations:

a. Determine the presence of front-line support, locally. So long as we have front-line, kiting away is unnecessary. Determine, also, whether the unit is serving as front-line support, possibly for artillery. 

b. Consider the level of mobility. If we have no room to kite, don't focus on kiting. If, instead, group mobility would be greatly enhanced by moving a single unit in another direction, then the unit's movement in said direction would be preferred (for example, if the unit is blocking a chokepoint with allies behind). 

c. Consider the impact on formation. If kiting would negatively impact formation, typically kiting should still be done, but with a minor tendency to maintain formation added, such as a small "force" towards the right direction. Small-scale formation benefits can be achieved with flocking-like tendencies to run towards allies for help, and to avoid collisions. 

**Scarab Dodging**

The simple-yet-effective concept I implemented for scarab dodging is to predict the scarab's future position using its location. This achieves the goal of dodging the scarab if it is a threat, and not overreacting if it isn't, as a scarab tends to fizzle, and can only have one target. This has the drawback of requiring a unit to have sufficient movement speed to escape the scarab, however. Slower units, like workers, are advised to run preemptively. 