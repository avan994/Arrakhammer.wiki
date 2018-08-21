Nydus Canal usage is decidedly relatively low priority, as there are more urgent problems to solve, but I had some thoughts worth writing down. This covers the full high-level design. 

**Pathfinding, and Deciding Whether to Use the Canal**

In the eventual Future Zerg World, the unit will have three distinct options: follow a ground path, hop into an overlord, or visit a Nydus Canal (possibly by means of overlord transport). 

If its only goal is to get to the location as fast as possible, it will have to compare the three methods. If, however, the tactical analyzer wanted it to collide with its enemy head-on by specifically taking only the ground path, then the analyzer will have to specify that. 

For relative robustness, one should estimate the time each method takes with the ground path distances. Then, note the time it takes to reach a canal, travel through the network, and then reach the point from the other side of the network. 

Does it have to do so for every possible canal exit? For arbitrary networks, if we are concerned about optimal solutions, yes. But for a fully connected "centralized" or "circular" network (described further below), assuming negligible in-network travel time, it shouldn't. A "region" can be mapped to the closest canal, and a target location can identify its containing region. Then the unit simply needs to get to the nearest canal and follow the network. 

The network time is largely irrelevant (compared to travel time) for typical cases of small networks and small traffic -- I note why this will be the typical case in one of the sections below. 

Other Notes:

* Last time I used them, BWTA ground distance and pathfinding method were virtually guaranteed to crash in some frequently traveled spots on the map, so it may be necessary to switch to BWEM. 

* If the map is not an island map or a labyrinth, a quick-and-dirty heuristic of using air distance (instead of ground distance) may suffice. 

* The unit should probably cache its prior decision regarding this (at least for some time) and not re-calculate this every frame, unless some emergency occurs. The calculation may be costly. 



**Network Types**

It is necessary to decide on a policy to evolve the network, perhaps with ensuring connectivity in mind. Network evolution methods that come to mind are:

* Centralized Hub Evolution

Select one base, with the macro hatcheries, where we place all the Nydus Canals, which leads to every other base. 

Pros: Guaranteed 2-edge path to everywhere. Defensible. Relatively easy to code. Easy to pathfind through. 

Cons: Lose everything if network hub dies. May run out of room if map is huge, and chosen base is too small. High traffic through the one base. No guarantee of making back costs in short term. 

* Centralized Hub Evolution that allows 3 Nydus along 1 branch

Pros: Lose less if network hub dies. Guaranteed up-to-4-edge path to any node. Mostly defensible. Easy to pathfind through. Compatible with cost-saving evolution.

Cons: Difficult to code.

* Linear/Circular Evolution

For a Linear network, a node can only form 1 connection to another node which is not yet connected to anything else. A circular network can then be formed by connecting the two ends, if the network is getting really long (arguably, 5+ nodes). 

Pros: Compatible with Cost-Saving method. Relatively low cost. Will not lose entire network if any single important base dies. Easy to pathfind through. 

Cons: An extremely large circular network (60+ nodes) may have intolerable travel times between opposite nodes, but in realistic cases we would only expect 3-8 nodes. 

* Cost-Saving Evolution

Construct a Nydus only when and where we decide we need it. For example, if we can make up the cost by transferring workers - typically, from a base that is about to mine out to a new base. It can also be from the primary macro hive cluster to a new base, enabling the macro hatcheries to produce immediate drones for the new base. 

Pros: Minimalist. Pays for its own costs. Good way to start off the network. 

Cons: Bases mine out infrequently. Not guaranteed that the network will be connected everywhere. Hard to code and replace. May need to check every canal. 

The Cost-Saving network is mostly compatible with being transformed into a Linear network later in the game. 

* The One Nydus

We build only one Nydus. Arguably, the most important one is one that goes from the Zerg natural to any one base that's on an opposite corner of the map.

Pros: Good for testing.

Cons: Only one Nydus. 

**Nydus Priority Queue and Network Time**

Only one unit can go through a Nydus at a time, with a minimum delay between units. While in most cases it's unlikely that the Nydus will be flooded, it's possible. In such a case, we want the most important units to go through first, and the zerglings to wait (sorry, zerglings). 

Thus, we could set up a priority queue, if it turns out the Nydus is surrounded by units. Units that are not about to enter the canal may need to move aside for large units like ultralisks and lurkers. One may also opt to prefer healthy ultralisks over damaged ones. 

If the network time is a concern, to calculate the whole network time, we would have to account for the queue size at each node the unit would need to go through, and add about a second for every canal it has to travel through. The good news, however, is that for realistic situations, the time to travel through the network shouldn't matter, as the ground path time dominates the time value for reasonable cases. Travel to even an immediate, adjacent base typically takes 10-30 seconds for the average unit, whereas an 8-node network takes about 8 seconds to travel. 

The queue time, on the other hand, could get ridiculous with large numbers of units, particularly zerglings. However, in the typical case, since traveling long distances tends to devolve into a conga line (partially thanks to unavoidable chokepoints), the units will likely arrive at the Nydus Canal one by one. The queue delay factor is decreased until the units start piling on the canal. If there are alternative paths, and the decision is close, then one may impose a limit on how many units may enter the canal at a time, perhaps about 30 units.

** Placing Nydus Canals **

Defensive concerns aside, Nydus Canals should be placed towards the direction traffic is expected to come from, and exit through. Nydus Canals in the same base should be right next to each other, as we want to maintain negligible through-network travel time. 