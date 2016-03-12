## In General:
In the build maps, the old flags are displayed as letters following an object's ID number.
they are: W(izard), S(ticky), L(ink_OK), D(ark), J(ump_OK), K(ill_OK), C(hown_OK), H(aven), A(bode),
B(uilder), V(ehicle), Z(ombie), and The flags R(oom), E(xit), and P(layer) are also used.  Debug is the same flag as Dark, Silent as Sticky, Color as Chown_OK, and Bound as Builder.  F refers to a Muck Forth program, which we will implement in Python instead. An M followed by a 1, 2, or 3 gives the Mucker Level, but applied to exits, give the priority Level for
exits.

Flags vary by object Types. In the old MUCK scheme, there are 5 types of objects:
* Players are the objects users log in as; their avatars.
* Things are objects that can be carried, or that can sit about a room.
* Rooms are locations that contain players and things and linked exits.
* Exits are the means by which players move between rooms.
* Programs are player-written extensions to the game.

The first letter following an object's ID number indicates the type:
P(layer), E(xit), F(orth program), or R(oom).  Otherwise it's a Thing.

## In our system:
Flags are single-word tags of the flags category. We can add flags dynamically, and easily search based on flags - so the more flags, the better organized we and our objects are.

There can be more than 5 types of objects in our system, and there will be. How an object is used or behaves may be determined more by its flags than what type of object it is, however.  Object types will be addressed separately from their flags, however.

##  On rooms:
1.     road       - cars can drive into here, can take taxi from here.
1.     offroad    - Same as "road" - but unpaved, slower speed.
1.     outside    - weather occurs here, land and ascend to/from sky
1.     shelter    - weather observable here
1.     water      - there is water here, but also air
1.     underwater - there is water, no way to surface for air
1.     air        - flight into here
1.     cloud      - denser air type
1.     public     - anyone allowed here
1.     disk       - a stepdisk room, can jump to any other stepdisk from here.
1.     haunt      - a room that allows dark characters.
1.     diet       - room has food available. You can not starve here.
1.     stealth    - room does not announce when someone enters or leaves.

## On Player accounts
## On Characters
## On Objects