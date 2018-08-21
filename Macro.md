Here I write my thoughts on possible macro improvements. 

**Current Known Macro Problems**

In the longer term, the AI will have to move onto adaptive macro planning. In the meantime, here I will note down known flaws in Arrakhammer's current macro behavior (the Steamhammer family may share some). 

* If it is on one or two bases, it often does not expand, even if it sees that the enemy is expanding. This is a major issue in random, and for follow-up after a rush build. It can get stuck producing zerglings off 1-hatchery, which is clearly a dead-end. 
* Following a build, if it is under siege, it is under a constant state of alert, during which it will produce no extra drones. No issues are encountered if it does not detect a threat.
* It tends to make unnecessary tech switches still, when it cannot afford them, and when current technologies may suffice. In particular it may attempt to make both defilers and ultralisks at the same time, when perhaps it needs a stronger lurker army for the current threat. This may be acceptable in some cases, but not when it's under siege. 
* If corsairs arrive before a build has finished, the bot will not necessarily create spore colonies or attempt to make hydralisks. 
* It does not account for the time it takes to mine out the empty mineral field on Destination when reserving minerals. Technically, it should just mineral walk the drone through the field, however. 
* Creep colonies are still produced too early against detected threats, crippling the economy. The timing for creep colonies can be pushed back further, with proper analysis. 
* Against some rushes, simcity macro hatchery placement will be preferred over getting a third base.
* Gasless start 3-Hatch zergling, with improved zergling micro, will be a good idea to add to ZvP builds. 
* It does not go greedy enough after seeing a 2-base Protoss strategy. 

**Adaptive Macro Planning**

It proves relatively easy for a human, through trial and error, to optimize a build given a set of well-defined constraints (especially with a bot to write builds into, and the ability to run test games at 4x+ speed). These constraints may be categorized as being Economic, Tech, and Army constraints, by a given time. 

The primary challenge is, however, that constraints must be dynamically determined from a high-level analysis of scouting, known info, and opponent modeling. If plausible constraints can be defined, then the bot can easily generate sample builds in an attempt to satisfy them. 

Machine learning may prove to be useful here for determining constraints. I imagine, though, that the necessary computing power/data would be too large due to the space that it would need to explore, at least for my computer. Possible constraint definitions may include the following:

1. Economic: Number of hatcheries/harvesting drones by a given time. Note that with infinite minerals, one would normally build as many hatcheries as possible, disregarding drone count. A typical constraint might simply be "acquire as many active drones/hatcheries as possible by a given time."

2. Tech: Specific technologies by a given time.

3. Army: Specific supply count or "combat score" by a given time. 

Once constraints are defined, the bot can algorithmically determine the requirements and the latest times to acquire the needed technologies, the latest time to begin army production (in the case of zerg, at least), and then fill in the holes with economic requirements. Income rate for such an algorithm should, for robustness, be measured by the bot as the game proceeds, based on the income rate of its own harvesting workers. If the algorithm finds that it is impossible to fulfill said requirements, relaxation of constraint timing is allowable. 

**Queue Mining**

Low saturation has, in practice, been found as good for my zerg bot, but mineral locking has also had minimal benefits at low saturation. I noticed it was not yet investigated whether queue mining is effective at low saturation. I hypothesize that one could reach near-optimal saturation with as few as 3 workers per 2 mineral patches with queue mining. 

I have implemented a fast and dirty queue-like version that keeps the expected time until harvesting is done, instead of a queue. After some consideration, I determined that for robustness in the case of mineral fields at unusual (small or large) distances away from a base, a priority queue system, combined with a time slot allocation computation, and a dynamically computed max worker per field limit, would be required. Nonetheless, I think I will proceed with testing my implementation for now, as it should work fine in typical cases. 

**Reducing Worker Transfers**

Worker transfers are typically dangerous, and also costly, as the time it takes to reach a location can be considered as "lost mining time." 

For this reason, totally mining out a base is also bad economically, as it forces all of the workers to be transferred in order to restore productivity. Workers should therefore be transferred in advance of totally mining out, until an acceptable time-until-mineout minimum is reached. Additionally, in the bot, I have already instilled a preference for building drones at low-saturation bases before high-saturation bases, as larva can be allocated to either drones or army. 

**Cost Efficient [Nydus Canals](https://github.com/avan994/Arrakhammer/wiki/On-Implementing-Nydus-Canals)**

For any zerg that possesses hivetech, the transfer of at least 6 drones through a "unique" Nydus canal, from nearly mined-out bases to new bases (at least 20 seconds away, which covers ALL typical cases), is "practically guaranteed" to save minerals. Thus, if a base with over 7 "transfer-recommended" workers is about to mine-out, then a Nydus canal should be built well in advance. Likewise, if a macro base has larva to spare for drones, one can also build a Nydus canal there, to reduce travel times for newborn drones. 