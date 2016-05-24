Development "To Do" list and status:

## Web
Initially, web is for OOC actions and viewing status, but can expand to OOC building.

* web client - EvTable function - use <table> HTML instead of ASCII PrettyTable function? (Rulan) 

## In-game
Web client is considered in-game. Telnet/SSL/SSH or other methods in-game are to operate characters to interact with each other and their surroundings.

### Tutorial world cleanup: Tutorial items in non-tutorial rooms cause errors.  Best solution - remake tutorial items:

* Fixing weapon classes (They become a tool class)

* Changing color scheme to match NOW (the tutorial class rooms become standard class to inherit standard color scheme.)

* Implement an "attack" command to kill mobs/other players.  (Battle system being tested. Battles/attacking/aggressive mobs only allowed in specific tagged rooms or wilderness areas.)

### Pose
* More verbs and generic verb/message. Include sit, stand, eat, and drink.
* Pose code cleanup and creation of modules or modularization.

### Say
* Phase 2 of say improvements - See [[Say]] command
* Phase 3 - including advanced say, emotes, and more roll-playing and social features.

### Generic world messages
* **awakens./sleeps.** character messages - add more detail with status information for all present.

### Tasks:

* edit the "locks" table in @chan/list to something more understandable to the average person.
Fix the "locks" table to something more understandable to everyday folks - Rulan?

* Message seen by people on the path when others pass by quickly:  caller.location.msg_contents("%s moves by you on the way to %s." % (caller.name, destination.name), exclude=caller)

* Rework !channel command - needs updating to work with wclient branch.  Temporarily lowered permissions to use !channel (Prevent error message)  - Tria?

* annotation function in inlinefuncs.py

* Add a generic verb/message response, inline functions, also clean up the power posing command.  Go verb: Go <exit>
* More verbs and generic verb/message. Include sit, stand, eat, and drink.

* Tria: Project Groups: Designer, Player, Administrator

Project Sub-Groups: Games, Combat, Survival, RP

* Pose code cleanup and creation of modules or modularization.

***

# Done

* "who" list (Shows players, not characters) on web page.
* "back" command should be smart and find the room that you were last in and return you there.  Currently only works on paths.  Stores  *last_location* and *last_room* to be used for return.
### Generic world messages
* **entered/has left the game.** Pose with  **awakens./sleeps.** instead of default message.
* On movement from None: **fades into view.**  On movement to None: **fades from view.**

### Look
* Look links to characters, objects, and exits in the room.
* Go links in exits when looking at exits.

### Pose
* Adjust posing to incorporate object interactions.
* Even the **try** command will pose the attempt.
* add a basic sit verb, and add a basic eat verb