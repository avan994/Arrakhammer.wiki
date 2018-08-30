Here I write my thoughts on tactics. I foresee that a major tactical revolution is required to bring about further progress in Zerg bots. 

**Thoughts regarding Structuring Tactical Analyzers**

Many things could be termed as a tactical analyzer. In the context of the Steamhammer Zerg family, I imagine tactical analyzers may handle the following cases, and would input and output the following:

Commander - Assignment of Target Locations to Clusters of Units
* Inputs the current game state and prior knowledge
* Estimates, or takes as input estimates of, important uncertainties
* Outputs a target location, and task metadata, for every unit

Currently this assignment is handled by the combat commander in Steamhammer, which in most cases targets the main enemy base(s) without exception. Clustering may occur naturally through similar assignments, though the tactical analyzer may decide to "group" units together for its decisions. If the programmer wishes, it may also choose to assign targets to existing clusters, which then delegate them to the units. 

Logistician - Assignment of Goals for Production
* Inputs the current game state and prior knowledge
* Estimates, or takes as input estimates of, important uncertainties
* Outputs a set of high-level constraints/goals for [macro](https://github.com/avan994/Arrakhammer/wiki/Macro)

Clairvoyant - Estimation of Important Uncertainties
* Inputs the current game state and prior knowledge
* Constructs, and updates, an opponent model
* Outputs an estimate of uncertainties based on opponent model

**Interception**

If a force is already behind the enemy force, and it is implausible to directly engage the enemy, then it can prevent enemy units from further reinforcing their friends ahead. This is best achieved by a zergling or mutalisk group roaming the map. Prime and high-priority targets are stray marines, siege tanks, zealots, and dragoons. This is extremely important for Zerg to learn in the early game, as enemy Terran/Protoss deathballs can get out of hand.

Interception is extremely important for sniping the siege tanks that Terrans require to siege a sunken colony line in typical early game pushes. 

Conceptually, it is somewhat similar to flanking, as described below.

**Commander**

A list of the priorities that a Commander (as described above) may have to consider when allocating a given unit to a task:

Recon
* Find Hidden Enemy Expansion
* Find Hidden Enemy Army
* Check Enemy Base (Defenses, Tech)
* Direct Attack
* Self Defense
* Escape/Hide

Defense
* Direct Attack
* Ambushes
* Flanking
* Stall
* Escort (builder drone to expansion, defiler to army, overlords for detection)

Attack Enemy Base
* Attack Expansions vs. Main
* Direct Attack
* Base Trades
* Drop Attacks
* Runbies

Attack Enemy Army
* Direct Attack
* Flanking
* Interception
* Contains
* Ambushes
* Stall
* Runbies

**Flanking**

The concept of flanking is necessary to efficient zerg play, and simple to a human -- send units around terrain, off the beaten path, to a location where they can hit, from behind, enemies that follow the beaten path. "Accidental" flanking occasionally occurs in current bots, but purposeful flanking has some advantages. To an AI, the required rule-based steps are the following:

1. Predict that an enemy will follow a beaten path

2. Decide whether the flanking will succeed

3. Allocate sufficient units for the flanking

4. Pathfind a safe way to the enemy's other side, **without getting detected**

5. Maintain and guess sufficient information on enemy, in spite of fog of war

6. Decide on a good location to fight, based on the army compositions

7. Set up a proper formation (see Unit Control notes)

8. Time the pincer attack correctly on both sides

**Drop Tactics for Zerg**

Drop tactics are expensive for Zerg to get the tech for, but in the late game, are an effective way to break through certain variations of enemy turtling. Zerg ground units are capable of decimating buildings and missile turrets, unlike small Zerg air forces. The capacity for drop tactics should be taken into consideration by a tactical analyzer, which outputs appropriate target locations for general attacks, based on its understanding of drop capabilities. 

Once target locations are assigned, fundamentally, unit drops can be considered similar to regular movement. If a ground unit path-finds that the fastest (and "safe-enough") way to travel to a target is by transport, it should do so at the last moment before air travel is necessary (unless for some reason it is slow, or big like a lurker or ultralisk), and it can unload whenever. Exiting a location can be done similarly. The basic condition for a doom drop, then, is to simply bring many overlords along. Drops would therefore arise from advanced path-finding. 

It is only when escape from combat is predicted to be difficult that exiting is no longer an option. In such cases, the units may decide to fight to the death, and will be considered ineligible for transport. The overlords must flee. In a small attack, the defiler should just leave with the overlord. 


**Bucket List of Other Smart Tactics Decisions**

* Avoiding a deadly chokepoint, and taking the long way around instead
* Contains, and/or waiting for the enemy at a favorable battle location
* Setting up an ambush
* Allocating units for defense well in advance of an unseen threat
* Assigning tactical defensive/offensive positions for units (lurkers near ramp, siege tanks up a cliff)
* Counterattacks or base trades
* Avoiding heavily defended enemy bases and attacking poorly defended ones
* Clearing out spider mines with a drone and an overlord


**Opponent Modeling**

As of 2018, current bots use opponent modeling to decide opening build orders. This has largely been a successful venture, for solid openings. Opponent modeling has also been used to try to predict builds, but many such predictions are not sufficiently accurate, or if they are accurate, then they cover insufficient cases. When something is unexpected, reaction tends to be suboptimal.

A basic opponent model may take on the prediction of an opponent's current state, and future goals, as defined as:

1. Economic state, now and later, in workers/bases/resources

2. Technology access, and tech goals by a certain time

3. Exact units (including guesses of their positions), and unit production goals by a certain time

**The Instability of Combat Simulation**

It has been shown, in practice, that combat sim is unstable. I hypothesize that the instability is primarily due to the fog of war. Proper opponent modeling, with regards to the locations and capabilities of enemy units, should reduce the instability substantially. 

**Notes on Potential for Machine Learning**

With the current schema, it involves learning after performing several tasks that are dependent on each other, which recurrence may be useful for. Specifically:

0. Condense situation estimates into relevant information (hidden layers may suffice)
1. Develop orders 
1. Assign or reassign units to perform orders (over time)
1. Abort or "lock in" mission

Then, it needs to learn from the degree of success/failure of each mission - mission success/failure can likely be determined by algorithms. 