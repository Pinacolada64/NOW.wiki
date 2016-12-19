A character at rest is located in one and only one room. 

# attributes
* "desc" for visual description: a string, for static descriptions.
* "desc_brief" for brief visual description.
* "senses" for arbitrary (currently 5) sense descriptions: a dictionary of details (next entry)
* "details" are the descriptions of sensory aspects of an object, in this case a room.
* "coords" for geographical location: a tuple. (x, y, z, t)
 z, and t can be omitted if it is "on the surface" and "in the same time as" the surrounding area, so typically only x and y are used. If an altitude above sea level is wanted, do not use z for it, as that would be "above the surface" not "above sea level -- Use alt instead.
* "alt" distance that the location is above sea or base level, a useful metric for atmosphere thickness, slope (when compared to another room).
* "size" for above-view footprint dimensions of the floor: either a radius or a height, width. This lets us compute the potential area of a room for the sake of capacity.
* "shape" above view footprint shape of the floor: a string SVG tag: circle, rect, poly.

# tags
Rooms can be tagged in many ways, but here are two major ways:

## zones
Zones are geographical tags that subdivide the world into realms, regions, areas, and zones for builders.

A new command to set zones will be added next week:

* **realm** - entered by way of a RealmEntry type room. Existing examples of realms are **Past**, **NOW**, or **Narnia**.
* **region** - subdivides a realm into regions that may have similar climate or theme. An example is **Past**'s **central** region.
* **area** - subdivides a region into areas. An example is **central**'s streets, like **shine**
* **zone** - subdivides an area into zones. An example is **shine**'s zone, **FAAFC** building.

## Flags: See Flags/rooms

Flags are tags of the type "flags" that indicate a shared condition or aspect of a room.

## Security
The security level of a room depends on who controls it and what action is being attempted

Action |Public   |Semi-public|Semi-private|Private
-------|---------|-----------|--------|--------
Entry|all|unless excluded|unless included|owner

