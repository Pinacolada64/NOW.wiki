A character at rest is located in one and only one room. 

# attributes
* "desc" for visual description: a string, for static descriptions.
* "desc_brief" for brief visual description.
* "scent" for odor descriptions: an array or list or dictionary.
* "coords" for geographical location: a tuple. (x, y, z, t)
 z, and t can be omitted if it is "on the surface" and "in the same time as" the surrounding area, so typically only x and y are used. If an altitude above sea level is wanted, do not use z for it, as that would be "above the surface" not "above sea level -- Use alt instead.
* "alt" distance that the surface is above sea or base level, a useful metric for atmosphere thickness, slope (when compared to another room).
* "size" for above-view footprint dimensions of the floor: either a radius or a height, width. This lets us compute the potential area of a room for the sake of capacity.
* "shape" above view footprint shape of the floor: a string SVG tag: circle, rect, poly.

# tags
* :[[region]] What geographical areas this room belongs to.

## Flags: See Flags/rooms