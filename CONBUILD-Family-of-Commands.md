### Developing and Renovation of "Buildings" in NOW

***

# What You Need to Know
Evennia allows for building by builder level players (and higher), however for the purpose of NOW the main process will be conditional building aka “conbuild” commands.  These are use for planning and refit building.  Conbuild is analogous to cordoning off an area to dig up and then place the basic structures in place as well as hang foundational items in the appropriate space.
# What You Need to Have
1. A `TAG` for your building(s) - group of rooms. **Must be Authorized** 
1. The account must have **BUILDER** permissions
1. A text file in where each room has an exclusive set of numbers 


## Be aware of

> * Most commands **require** "Build tags" reference build:\<your area\> build_id:\<room number\> i.e. **build:buildingname build_id:##**
> * If a number is repeated it WILL overwrite another room
> * Due to Evennnia features slow posting is required

# How You Do It
Its a good idea to draw out the map you are using or build it using an online resource

## Understanding the Commands

Build Tag Required
* confind :  Validates if Build Tag exists
* conbuild : Conditionally Builds *and Teleport* to the room **also removes** any exits connected with buildingname
* conteleport : Teleport to a room that has already been created with conbuild
* conopen /<open syntax/exits/>=/<Build Tags/> : Opens a standard exit, include comma separated aliases
* conexit /<simple directions e.g. North, South, Up, E, W/>=/<Build Tags/> : Opens a simple exit

Does NOT Use Build Tag
> * conname = ... : Names the current room you are in as well as apply any aliases (this is why = is required)
> * condesc ... : _No equal sign_ applies a description to the room similar to `desc/room`


## Example 
### "Circus" (case sensitive) has been authorized as a`TAG`for the builder
1. `conbuild build:Circus build_id:1` = _Builds Defined as Circus Area ID 1_
1. `conteleport build:Circus build_id:1` = _Take you to there_
1. `conname = The Center Ring` = _Names the area_
1. `condesc You're in the Center Ring of the Circus` = _Provides a simple description of the area_
>  If this is a fresh install - at this time you can not create directions because those areas don't exist yet
1. `conbuild build:Circus build_id:2` = _Builds Defined as Circus Area ID 2_
1. `conteleport build:Circus build_id:2` = _Take you to the second room_
1. `conname = Deeper into the Circus Tent` = _Names the area_
1. `condesc You've gone some place deeper in the tent than you were` = _Provides a description_
1. `conexit North=[/<Build Tags/>](build:Circus build_id:1)` = _This creates a North simple Exit which leads to "The Center Ring"_

1. `conbuild build:Circus build_id:3` = _Builds Defined as Circus Area ID 2_
1. `conteleport build:Circus build_id:3` = _Take you to the third room_
1. `conname = Outside into the Circus Tent` = _Names the area_
1. `condesc You are just outside of the circus tent` = _Provides a simple description_
1. `conopen West,enter,in,circus=build:Circus build_id:1` = _This creates an entrance into the Circus tent which may be accessed with west, enter, in or circus_
1. `conteleport build:Circus build_id:1` = _Take you back in to put the other the exit leading to the Center_
1. `conexit S=build:Circus build_id:2` = _This creates a South simple Exit to Deeper in_
1. `conopen east,exit,out=[/<Build Tags/>](build:Circus build_id:3)` = _This creates an exit from the Circus tent which may be accessed with east, exit, or out_

