Here I write my thoughts on possible macro improvements. 

**Adaptive Macro Planning**

It proves relatively easy for a human, through trial and error, to optimize a build given a set of well-defined constraints (especially with a bot to write builds into, and the ability to run test games at 4x+ speed). These constraints may be categorized as being Economic, Tech, and Army constraints, by a given time. 

The primary challenge is, however, that constraints must be dynamically determined from a high-level analysis of scouting, known info, and opponent modeling. If plausible constraints can be defined, then the bot can easily generate sample builds in an attempt to satisfy them. 

Machine learning may prove to be useful here for determining constraints, if inputs and outputs can be appropriately defined for machine learning, and sufficient computing power and data are provided. I imagine, with current algorithms that I know of, the necessary computing power/data would be too large due to the space that it would need to explore. Possible constraint definitions may include the following:

1. Economic: Number of hatcheries/harvesting drones by a given time. Note that with infinite minerals, one would normally build as many hatcheries as possible, disregarding drone count. A typical constraint might simply be "acquire as many active drones/hatcheries as possible by a given time."

2. Tech: Specific technologies by a given time.

3. Army: Specific supply count or "combat score" by a given time. 

Once constraints are defined, the bot can algorithmically determine the requirements and the latest times to acquire the needed technologies, the latest time to begin army production (in the case of zerg, at least), and then fill in the holes with economic requirements. Income rate for such an algorithm should, for robustness, be measured by the bot as the game proceeds, based on the income rate of its own harvesting workers. If the algorithm finds that it is impossible to fulfill said requirements, relaxation of constraint timing is allowable. 

**Queue Mining**

Low saturation has, in practice, been found as good for my zerg bot, but mineral locking has also had minimal benefits at low saturation. I noticed it was not yet investigated whether queue mining is effective at low saturation. I hypothesize that one could reach near-optimal saturation with as few as 3 workers per 2 mineral patches with queue mining. 

I have implemented a queue-like version that does not include a queue. After some consideration, I determined that for robustness in the case of mineral fields at unusual (small or large) distances away from a base, a priority queue system, combined with a time slot allocation computation, and a dynamically computed max worker per field limit, would be required. Nonetheless, I think I will proceed with testing my implementation for now. 

**Reducing Worker Transfers**

Worker transfers are typically dangerous, and also costly, as the time it takes to reach a location can be considered as "lost mining time." 

For this reason, totally mining out a base is also bad economically, as it forces all of the workers to be transferred in order to restore productivity. Workers should therefore be transferred in advance of totally mining out, until an acceptable time-until-mineout minimum is reached. Additionally, in the bot, I have already instilled a preference for building drones at low-saturation bases before high-saturation bases, as larva can be allocated to either drones or army. 

**Cost Efficient Nydus Canals**

For any zerg that possesses hivetech, the transfer of at least 6 drones through a "unique" Nydus canal, from nearly mined-out bases to new bases (at least 20 seconds away, which covers ALL typical cases), is "practically guaranteed" to save minerals. Thus, if a base with over 7 "transfer-recommended" workers is about to mine-out, then a Nydus canal should be built well in advance. Likewise, if a macro base has larva to spare for drones, one can also build a Nydus canal there, to reduce travel times for newborn drones. 