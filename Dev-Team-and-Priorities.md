### This is a placeholder for identifying which areas folks are working on and what they want to do.
#### Specific people:
* Amber working on [[todo]] list and implementing [[user stories]] received - giving what users need now a priority over long-term planning.
* Tricuspa currently working with Amber for thirty (30+) minutes a week to build up Python skills and pair programming.

#### in-game positions by world hierarchy: (See **access/groups** command.)  
##### Guests
Guest service not currently implemented yet.

##### Players
give feedback on basic and introductory features and supply user stories and narrate use cases. This is the default for anyone creating a new account on the server.

##### Crafters
verify implemented features work as required and designed.

##### PlayerHelpers
have the ability to create/edit help entries. They can help by reviewing and write help topics for newly needed and old commands. and help all others by viewing limited information on other characters.

##### Helpstaff
facilitate all others, and proofread help topics.

##### Builders
build rooms, areas, and regions files (maps) of future build areas for prototype use, or update and add to existing features and locations in the game world.

##### Mages
generate build files (maps) of realms and help builders with realm entry and advanced building.

##### Wizards
maintain and encourage development and assist Builders, resolve object name and lock issues. Wizards are also able to kick players when necessary.

##### Immortals
support all others above, maintain player accounts and assist with resolving world/code issues. Immortals are to restart/shutdown the server as well as changing the permission levels.

##### SUPERUSERS
manage development process, resolve site and server issues, and support staff and users.

# Coding
This sections refers to the development and continued programming of NOW

Lock functions and lock management tools: Preventing use of commands/actions to only specific context with specific locations and objects.  Lock functions are important in enforcing the need and use of resources - bottled air for underwater breathing, drinking only from water sources, mailing letters only from your home mailbox or a post office, only battling where permitted, only allowing mobs to wander and roam where allowed (wilderness areas), etc. Builders require lock functions to make these locks to create the setting they intended in their areas. (Requirements to Design phase)

Proposed Ideas
* A lock should be able able to store lists (players, characters, NPC)

It does. This is the lock for player 1 or character #4:  `ppid(1) or pid(4)`
* A lock should be able to understand logical operators.

It does.  You can use **and**, **or**, and **not**
* A lock should be able to check an attribute(s) on another object.

It does. You can use `attr(*attrname*)` - checks if a certain attribute exists on accessing_object.
* Locks should be capable of interpreting time

It does not, but lock functions can be written to succeed/fail based on time.
* Locks should know when they were last used, last succeeded, last failed, and why they failed.

The lock test or success or fail of an action must write an attribute that can be tested by the next use of the lock.
* Locks should be able to store information on them for use to be "smarter"

Locks *are* information stored on an object. Locks can test any information put on an object and also they can be made to change the state of the object, so it's up to the success or failure of an action to place more information on the state of that particular object.
* Can a lock be bypassed by a different access level other than the Superuser?

It does. Permission locks work like this example: `perm(Wizards)` - must be in the Wizards group or higher.
![Requirements](https://raw.githubusercontent.com/Pinacolada64/NOW/master/world/buildmaps/1.Requirements.png)


Basically, if you need a lock that doesn't exist, then a new lock function is made.

* Pre-Logon Commands:  WHO - to see who is on before logging in.  Other commands for information and status can be made, also. (Requirements needed)

![Requirements](https://raw.githubusercontent.com/Pinacolada64/NOW/master/world/buildmaps/1.Requirements.png)

* Channel Management: Wizards manage channels.  Public radio bands might be a resource for basic players, however. (Design to Implementation phase) (Channels are currently a problem on the VM due to file handle usage restrictions there.)

![Design](https://raw.githubusercontent.com/Pinacolada64/NOW/master/world/buildmaps/2.Design.png)

# Internet Experience
This section refers to the web based interface / html / css / javascript side of NOW
* Web Site Beautification - Currently no work being done. (Requirements to Design phase)

![Requirements](https://raw.githubusercontent.com/Pinacolada64/NOW/master/world/buildmaps/1.Requirements.png)

* Object / Room Editor - Currently minimal work being done. (Design to Implementation phase)

![Requirements](https://raw.githubusercontent.com/Pinacolada64/NOW/master/world/buildmaps/1.Requirements.png)

* Character Generator - Currently no work being done. (Requirements to Design phase)

![Requirements](https://raw.githubusercontent.com/Pinacolada64/NOW/master/world/buildmaps/1.Requirements.png)

# Online World
This sections refers to the in-game realms of NOW
* Post Office - stamps as a resource, home mailbox and post office box locations for send/receive letters. (Requirements to Design phase)
* Object Types / Defaults - Currently three types: basic, consumable, tool, dispenser (Design to Implementation phase)
* Object Types / Characters - Currently two types: basic, NPC (Design to Implementation phase)
* Area Sampling - ? (Requirements needed)

![Requirements](https://raw.githubusercontent.com/Pinacolada64/NOW/master/world/buildmaps/1.Requirements.png)

* Past Implementation - currently at 100 rooms with a goal of 300, and 30 of them being "hangouts" (Design to Implementation phase)

![Design](https://raw.githubusercontent.com/Pinacolada64/NOW/master/world/buildmaps/2.Design.png)