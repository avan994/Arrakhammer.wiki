Here I write my thoughts on possible macro improvements. 

**Adaptive Macro Planning**

It seems to be sufficiently easy for a human, through trial and error, to optimize a build given a set of well-defined constraints -- in fact, given a bot to pre-program with an opening build, a human can solve it really quickly with a few tries. These constraints may be categorized as being Economic, Tech, and Army constraints, by a given time. 

The primary challenge is, however, that constraints must be dynamically determined from a high-level analysis of scouting, known info, and opponent modeling. If plausible constraints can be defined, then the bot can easily generate sample builds in an attempt to satisfy them. 

Machine learning may prove to be useful here, either for determining constraints or for directing the generation of sample builds, if inputs and outputs can be appropriately defined for machine learning. 

**Queue Mining**

Low saturation has, in practice, been found as good for my zerg bot, but mineral locking has also had minimal benefits at low saturation. I noticed it was not yet investigated whether  

**Reducing Worker Transfers**

Worker transfers are typically dangerous, and also costly, as the time it takes to reach a location can be considered as "lost mining time." 

For this reason, totally mining out a bad is also bad economically, as it forces all of the workers to be transferred in order to restore productivity. Workers should therefore be transferred in advance of totally mining out, until an acceptable time-until-mineout minimum is reached. Additionally, in the bot, I have already instilled a preference for building drones at low-saturation bases before high-saturation bases, as larva can be allocated to either drones or army. 

**Cost Efficient Nydus Canals**

For any zerg that possesses hivetech, the transfer of at least 6 drones through a "unique" Nydus canal, from nearly mined-out bases to new bases (at least 20 seconds away, which covers ALL typical cases), is "practically guaranteed" to save minerals. Thus, if a base with over 7 "transfer-recommended" workers is about to mine-out, then a Nydus canal should be built well in advance. Likewise, if a macro base has larva to spare for drones, one can also build a Nydus canal there, to reduce travel times for newborn drones. 