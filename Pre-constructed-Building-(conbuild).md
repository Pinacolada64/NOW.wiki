# What You Need to Know
Evennia allows for building by builder level players (and higher), however for the purpose of NOW this process is used for conditionally building “conbuild”, that is pre-planning the building.  Conbuild is analogous to cordoning off an area to dig up and then place the basic structure and hanging foundational items in the appropriate space.
# What You Need to Have
1. A Tag for your Group of Rooms (provided by appropriate access)
1. Builder permissions
1. A text file in which each room has a unique number
## Be aware of
"Build tags" reference build:\<your area\> build_id:\<room number\> i.e. **build:buildingname build_id:##**
# How You Do It

## Example (this will actually be a real example like Circus)
1. conbuild build:\<your area\> build_id:\<room #\>
1. conteleport build:\<your area\> build_id:\<room #\> 
1. Choose an exit type 
  * conopen \<open syntax\>=\<build tags..\> for regular exits or..
  * conexit \<simple exit name(e.g.:north, south, e, w) \>=\<build tags\> for simple exits..
4. _Optional:_ Describe your rooms with name here= and desc/room 
5. Repeat above steps per room

