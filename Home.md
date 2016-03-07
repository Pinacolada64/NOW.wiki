# Welcome to the NOW Wiki!

NOW stands for "Novel Online World" and is the prototype for future text based worlds.  The framework uses [Evennia](https://github.com/evennia/evennia) as the server.  This was chosen due to its current development and usage of a more common object oriented languages that has a fairly active community.

# Planned Features of NOW
* Being able to "tag" rooms with attributes
* A three dimensional (3d) grid of rooms for simplification:on of "movement" specifically 4x4x8
* An award based system that encourages learning new things and regular usage and improvement by and for players
* Provides a familiarity for folks that are not ready to dive in to it via a portal to "The Past". 
* As rooms are maintained and updated they are promoted to the NOW, if desired.

## Development
Development Items Go Here

***

1. Identify major Hangouts of Furry MUCK for a basic infrastructure for The Past
1. Have a more reliable server with improved up-time


## Implementation
Implementations items Go Here

***

### _Amber's notes_
* I suspect Tria coined the name NOW from the words "Novel Online World" - but Tria can edit this next and let us know!

* FurryMUCK's development has halted - for all practical purposes.  _See [[Museum Analogy]] - Tricuspa_.  

* While I concede that FurryMUCK was ahead of its time, that time was in the [Past](#) and we want social and virtual interaction with our internals and external world in the [NOW](#). It tries to allow for a world simpler than FurryMUCK, meaning you can sit in one channel and chat [OOC](#)ly as a [player](#), or pursue your own story ICly with one or more [characters](#). Your story might be very MUD-like - versus mobs, puzzles, and environment, or MUSH-like with RP or scenes with characters.  I imagine as much depth as possible being built-in, and letting the player decide what activities are to be pursued.

* RE: > "tagging" rooms with attributes:
In the model I envision, objects are flagged (with tags of the "flags" category) to help categorize common aspects that may not be specific to object classes in Python.  They simply mark common aspects of what might be otherwise different classes of objects at varying levels of inheritance. 
I propose a set of [[flags|Flags]] (Like the alphabet flags common to MUCK and MUSH alike) that use words as flags instead)

* RE: > a 3-dimensional grid of rooms:
Granted, I advocate giving rooms a coordinate in Space-time (4-dimensions) and considering their volume, but I think it is an oversimplification to slot all rooms into a grid of any type; rooms may be of varying sizes, and usually are.  Rooms have different shapes, too.  Any room, even the most basic, can have a [coordinate](#), a [size](#), and a [shape](#).