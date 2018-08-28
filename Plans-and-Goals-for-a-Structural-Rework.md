I have been pondering a full rework of the code structure for a while -- for starters, to support multiple independent squads, and clustered units. Jay Scott has, for similar reasons, started a rework for Steamhammer's as well. That said, I get the feeling we will diverge on key design points, so I think it will best to start on my own -- but first, I must figure out for myself what I want out of a rework, before I labor to change it. Here I write those thoughts. These are not final.

General Design Principles
* Provide interchangeable, but powerful, methods
* Support persistent state creation and maintenance
* Support persistent caching and reuse of calculations from previous frames
* Implement framework for an event-based handling system
* Write multithreading-compatible unit control code
* Condense unnecessary layers of abstraction and redundant modules
* Reduce entangled web of connections to well-defined, minimal connections (between modules)
* Design "key" modules to be replaceable with a learning AI module

Style Changes
-Use the BWAPI Namespace where appropriate

Command Hierarchy

Per-module responsibilities should be noted in the Tactics page. 

*                                    v---|
* Commander --> Captain (Squad) --> Unit -
*                       Cluster -----^

**Squad Rework**

Support:
* Dynamic clustering for combat simulation purposes
* -Large clusters, extending at least as large as a surround, for large combat sim analysis, if it proves necessary
* -Subclusters, with localized combat sim analysis
* Localized orders from the tactical analyzer
* Dynamic unit-to-squad allocation
* -"Squads" may have units far apart, but "Clusters" may not. 


**Unit Rework**

Support:
-Event-based unit commands
--Maintain the stuck counter on each unit instead. 
-Inter-unit communication
--Expected "burst damage" tracking between ALL units
--Same-priority target tiebreaking that encourages focus fire
--Caching and use of pathfinding/mobility results

Changes:
-All final unit orders should be issued by a Unit Manager
-A general simplification of the code, with fewer unit managers
-Sunken targeting code should be reworked to use the new expected burst damage tracking state

Possibly Also Add:
-A record of issued actions in that frame. It may help to check if and when units are being issued multiple orders per frame, unnecessarily. With a record, one can also prioritize one action over the other, if there are conflicts. 

**Map Analysis Tools into an API**

Currently the bot uses BWTA-specific methods in several locations, which would have to be hunted down for an update to a new library. Ideally, a design should make it so that replacement of map analysis libraries is as simple as copying in the library and changing the class.  