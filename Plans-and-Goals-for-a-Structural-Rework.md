I have been pondering a full rework of the code structure for a while -- for starters, to support multiple independent squads, and clustered units. Jay Scott has, for similar reasons, started a rework for Steamhammer's as well. That said, I get the feeling we will diverge on key design points, so I think it will best to start on my own -- but first, I must figure out for myself what I want out of a rework, before I labor to change it. Here I write those thoughts. These are not final.

General Design Principles
* Provide interchangeable, but powerful, methods
* Support persistent state creation and maintenance
* Support persistent caching and reuse of calculations from previous frames
* Implement framework for an event-based handling system
* Write multithreading-compatible unit control code
* Condense unnecessary layers of abstraction and redundant modules
* Reduce entangled web of connections to well-defined, minimal connections (between modules)

Small Style Changes
* Use BWAPI Namespaces
* Change some modules to classes instead of namespaces

Ideally
* Design "key" modules to be replaceable with a learning AI module

**Squad Rework**

Support:
* Tracking of task completion, and reporting of task failure to commander
* Dynamic clustering for combat simulation purposes
* -Large clusters, extending at least as large as a surround, for large combat sim analysis, if it proves necessary
* -Subclusters, with localized combat sim analysis
* Dynamic, event-based, unit-to-squad allocation when tactical needs change
* -"Squads" may have units far apart, but "Clusters" may not. 


**Unit Rework**

Support:
* Reporting of mission failure to higher level modules
* All-unit and specific-unit code
* Event-based unit commands
* Persistent state, even through squad/hierarchy changes
* Inter-unit communication
* Expected "burst damage" tracking between ALL units
* Same-priority target tiebreaking that encourages focus fire
* Caching and use of pathfinding/mobility results

Changes:
* Final unit orders should be issued by a Unit Manager, with "suggestions" from other modules, after all "suggestions" are collected for a given unit
* A general simplification of the code, with fewer unit managers
* Sunken targeting code should be reworked to use the new expected burst damage tracking state

Possibly Also Add:
* A record of issued actions in that frame. It may help to check if and when units are being issued multiple orders per frame, unnecessarily. With a record, one can also prioritize one action over the other, if there are conflicts. 

**Map Analysis Tools into an API**

Currently the bot uses BWTA-specific methods in several locations, which would have to be hunted down for an update to a new library. Ideally, a design should make it so that replacement of map analysis libraries is as simple as copying in the library and changing the class.  

**Connections Diagram (Incomplete)**

Info Analyzer <-> Commander

Map Analysis <-> Commander

Commander <-> Building Placer <-> Unit (On-failure leftwards communication)

Map Analysis <-> Building Placer

Commander <-> Production Buildings (On-failure leftwards communication)
        
Commander <-> Squad <-> Unit (On-failure leftwards communication)

Cluster -> Unit

Map Analysis, Pathfinding <-> Unit