Here I write my notes on designing Nydus Canal. It's been on my mind. It's decidedly relatively low priority, as there are more urgent problems to solve, but the design is here. 

**Pathfinding, and Deciding Whether to Use the Canal**

In the eventual Future Zerg World, the unit will have three distinct options: follow a ground path, hop into an overlord, or visit a Nydus Canal. 

If its only goal is to get to the location as fast as possible, it will have to compare the three methods. If, however, the tactical analyzer wanted it to collide with its enemy head-on by specifically taking only the ground path, then the analyzer will have to say so.

For relative robustness, one should estimate the time each method takes with the ground path distances. Then, note the time it takes to reach a canal, travel through the network, and then reach the point from the other side of the network. 

Does it have to do so for every possible canal exit? For arbitrary, disconnected networks, if we are concerned about robustness, most likely yes, as there'd be no guarantee the unit could reach the best canal. But for a fully connected "centralized" or "circular" network (described further below), assuming negligible in-network travel time, it shouldn't. A "region" can be mapped to the closest canal, and a target location can identify its containing region. Then the unit simply needs to get to the nearest canal and cycle through to the other end. 

The network time is indeed largely irrelevant (compared to travel time) for small networks and small traffic, but one can factor in the network time (described below) if necessary. Depending on how arbitrary, complex, and large the Nydus Network structure is, one may have to write a separate pathfinding algorithm for it.

Other Notes:

* Last time I used them, BWTA ground distance and pathfinding method are virtually guaranteed to crash in some spots on a map, so it may be necessary to switch to BWEM. Air distance may suffice in most cases, but most likely not on island maps where this feature may be desired. 

* The unit should probably cache its prior decision regarding this (at least for some time) and not re-calculate this every frame, unless some emergency occurs. The calculation may be costly. 



**Network Types**

We may need to build a Nydus network to connect all the bases, perhaps on an island map. Network evolution methods that come to mind are:

* Centralized Network Hub

Select one base, with the macro hatcheries, where we place all the Nydus Canals, which leads to every other base. 

Pros: Guaranteed 2-step network to everywhere. Defensible. Relatively easy to code. Easy to pathfind through the network. 

Cons: Lose everything if network hub dies. Hub may be too far away from units on-the-field. May run out of room if map is huge, and chosen base is too small. There will be high traffic through the one base. No guarantee of making back costs. 

* Linear/Circular Network

For a Linear network, a node can only form 1 connection to another node which is not yet connected to anything else. A circular network can then be formed by connecting the two ends, if the network is getting really long (arguably, 5+ nodes). 

Pros: Compatible with Cost-Saving method. Relatively low cost. Will not lose entire network if any single important base dies. 

Cons: An extremely large circular network (60+ nodes) may have intolerable travel times between opposite nodes, but in realistic cases we would only expect 3-8 nodes. 

* Cost-Saving Network Evolution

Construct a Nydus only when and where we decide we need it. For example, if we can make up the cost by transferring workers - typically, from a base that is about to mine out to a new base. It can also be from the primary macro hive cluster to a new base, enabling the macro hatcheries to produce immediate drones for the new base. 

Pros: Minimalist. Pays for its own costs. Good way to start off the network. 

Cons: Bases mine out infrequently. Not guaranteed that the network will be connected everywhere. Hard to code and replace. May need to check every canal. 

The Cost-Saving network is mostly compatible with being transformed into a Linear network later in the game. 

**Nydus Priority Queue and Network Time**

While in most cases it's unlikely that the Nydus canal will be flooded, it may be possible if a large number of zerglings, or an entire late-game army, are trying to get through the network. In such a case, we want the most important units to go through first, and the zerglings to wait (sorry, zerglings). 

Thus, we could set up a priority queue, if it turns out the Nydus is surrounded by units. Units that are not about to enter the canal may need to move aside for large units like ultralisks and lurkers. One may also opt to prefer healthy ultralisks over damaged ones. 

If the network time is a concern, to calculate the whole network time, we would have to account for the queue size at each node the unit would need to go through, and add about a second for every canal it has to travel through. The good news, however, is that for realistic situations, the time to travel through the network shouldn't matter, as the ground path time dominates the time value for reasonable cases. Travel to even an immediate, adjacent base typically takes 10-30 seconds for the average unit, and even with an 8-node long linear network and 15 units, it would only take about 8+15 seconds for the full group to travel all 8 nodes. 

The queue time could get ridiculous with large numbers of zerglings, in some cases. However, in the typical case, since traveling long distances tends to devolve into a conga line (partially thanks to unavoidable chokepoints), the units will likely arrive at the Nydus Canal one by one, and so the queue will most likely not fill up. 

Though, it is a concern whether we should ban extremely large zergling squads from using the Nydus Network. 