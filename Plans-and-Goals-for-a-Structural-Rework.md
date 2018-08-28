I have been pondering a full rework of the code structure for a while -- for starters, to support multiple independent squads, and clustered units. Jay Scott has, for similar reasons, started a rework for Steamhammer's as well. That said, I get the feeling we will diverge on key design points -- but first, I must figure out for myself what I want out of a rework, before I labor to change it. Here I write those thoughts. These are not final.

General Design Principles
1. 1. Design "key" modules to be replaceable with a learning AI module
1. 2. Provide interchangeable, but powerful, methods
1. 3. Support persistent state creation and maintenance
1. 4. Support persistent caching and reuse of calculations from previous frames
1. 5. Implement framework for an event-based handling system
1. 6. Condense unnecessary layers of abstraction and redundant modules
1. 7. Write multithreading-compatible unit control code
1. 8. Reduce entangled web of connections to well-defined, minimal connections (between modules)

Style Changes
-Use the BWAPI Namespace where appropriate

Command Hierarchy

Commander --> Orders (per-captain) --> Captain (Squad) --> Orders (per-unit)
Cluster --> Order & Unit

**Squad Rework**

Support:
-Dynamic clustering for combat simulation purposes
--Large clusters, extending at least as large as a surround, for large combat sim analysis, if it proves necessary
--Subclusters, with localized combat sim analysis
-Localized orders from the tactical analyzer
-Dynamic unit-to-squad allocation
--"Squads" may have units far apart, but "Clusters" may not. 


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

**Pathfinding Module**

-An API should be created to 