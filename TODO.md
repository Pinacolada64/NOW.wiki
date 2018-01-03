Development "To Do" list and status:

# DONE

* Lock home/room so that join may only be done by owner (An attempt to join/summon opens one way portal to person summoning unless they are owner.
* "who" list Shows characters on web page. Pre-login "who" command also working.
* "back" command is smart and finds the room that you were last in and return you there. Works on paths, when teleporting to exitless rooms, and when in Nothingness.  Stores  *last_location* and *last_room* to be used for return.

## Generic world messages
* **awakens./sleeps.** character messages - add more detail with status information for all present. - High
* **entered/has left the game.** Pose with  **awakens./sleeps.** instead of default message.
* Update old player room descriptions to new player rooms


## Look
* Look links to characters, objects, and exits in the room.
* Go links in exits when looking at exits.



# READY to TEST/VERIFY

## Medium - Server Settings 
Instead of being hardcoded can include initial room desc, initial character desc, logo URL, Welcome URL
Default Player Room Descriptions

On movement from None: Currently semi-broken due to bug in Evennia.  On movement to None: **vanishes.**

## BUILD Command
High - Build (Show Design)
High - Build (Create Design)
Low - Build (Overwrite/Update Design)


## SET COMMANDS
High: 
Set => change/clear/show command per Tria  (Much of the functionality is completed)
https://github.com/Pinacolada64/NOW/wiki/commands#configuration

Add:
CHANGE/verb
CHANGE/name

Low:
```
Traceback (most recent call last):
  File "./commands/change.py", line 112, in func
    for each in settings_filtered)))
TypeError: 'NoneType' object is not iterable
User input was: 'change'.
```

# UNTESTED or UNSURE

## Med: Clothing Upgrades
Add "wear/remove" as a verb on clothes objects.
For "wear", this requires more complex
verb parsing than currently implemented, but
"remove" could be implemented first.

Low - Build (Selected Areas)
Low - Build (Prompt for updates)

High:
CmdRoll is a session global that accepts xdy with no +/- modifier or condition for success/fail.

High - about => Move to account level and extend, +prelogin "about" 

Med - Have a development branch for quicker testing and reverting back to working code.

Med - `@alias` => `@name/alias` (Consolidate @alias command - confused with "alias"/nick command)

Low - Error checking of roll command for non-values

Low - SU poses #dbref to all, when objects should not include #dbref to others.
(Maybe consider this a feature -- users know who's a superuser.)

Low - Add an /undo to desc command (writes to object's .ndb.desc to keep the last edit state)

Low - More work in grid rooms, regarding following/riding, and teleporting in (use breadcrumbs for teleporting into grid rooms).

Low - Some older objects do not have a drop lock. Also, drop locks should contain a contain/holding check, because a character cannot drop something not being held, so should not be given the option to.

Med - * Fixing weapon classes (They become a tool class)

# PLANNED



# SUGGESTED

Med-  Default Player Descriptions

Med - Show examples of how the MENU based command will look on What's been Implemented

Low - Add Morphing / Changing States

Med - Allow Claim to connect Room and become  (Needs User Stories, Requirements, Design)

Med - Help Ansi / Help Color brings up @color ansi 

Med - WS command show sleepers based on show sleepers option toggle

Med:
Add possessive detect to CmdPose object referencing

Low - Consider updating and adding more unit-tests. (???)

Low - Add NPC combat from the new turn-based Evennia combat contrib.

Low - seek/fetch action allow "starts with" matches, seek using GPS min/max rangeooc

High:
## Find the cause of this bug:
```
Traceback (most recent call last):
  File "./commands/verb.py", line 45, in func
    account.msg(self.suggest_command())
AttributeError: 'NoneType' object has no attribute 'msg'
Traceback (most recent call last):
  File "/home/NOW/NOWMU/evennia/evennia/commands/cmdhandler.py", line 743, in cmdhandler
    unformatted_raw_string, cmdset, session, account)
ErrorReported: park
```

## Another bug:
```
Traceback (most recent call last):
   File "./commands/verb.py", line 45, in func
     account.msg(self.suggest_command())
 AttributeError: 'NoneType' object has no attribute 'msg'
 Traceback (most recent call last):
   File "/home/NOW/NOWMU/evennia/evennia/commands/cmdhandler.py", line 743, in cmdhandler
    unformatted_raw_string, cmdset, session, account)
ErrorReported: into thepast
```
## Med: Pronoun Support (Needs User Stories, Requirements, Design)
"You set ohug message on  Tricuspa to: "Tricuspa coalesce around {target} to provide kindness, strength and protection."."
CHANGE/verb hug <- Gives all 5 hug messages and mentions(counts) custom messages
1 HUG==   What everyone sees when someone tries to hug  
2 HUG++   What {subject} sees on hug success
3 HUG+=   What {target} sees on hug success
4 HUG+-   What {others} see on hug success
5 HUG-+   What {subject} sees on hug fail
6 HUG-=   What {target} sees on hug fail
7 HUG--   What {others} see on hug fail

Verb parsing:
{subject} [verb modifier (adverb)] {verb} [verb modifier (preposition)] [target modifier (preposition)] [article] [modifier (adjective)] {target} [preposition] [article] {tool}
{others} observe.

verbs: Verb calls default method, named method, or custom code method.

Med: (Might be an Evennia issue)
Find the cause of this bug, using Evennia's built-in dice rolling:
Traceback (most recent call last):
  File "/home/NOW/NOWMU/evennia/evennia/commands/cmdhandler.py", line 591, in _run_command
    ret = cmd.func()
  File "/home/NOW/NOWMU/evennia/evennia/contrib/dice.py", line 216, in func
    rolls = rolls[0]
IndexError: tuple index out of range
2017-10-17T21:16:15+0000 [AMPProtocol,0,127.0.0.1] [EE] User input was: 'roll 0d0'.


Med - Accounts and channels need permissions/locks updated.
Enumerate them in batchcode, just like the tangibles.
DONE: channels' lock permissions updated via web admin (Only 3 channels)
 
Medium - @mail needs a viewable sent list and delete sent mail feature,
and a less verbose new mail check.
You seem to want to talk to someone, but I can't see whom.
 
Medium - Clean old and duplicate attributes (mainly from characters)
 
Medium - Can't use @objects (and some other commands) while @ooc or puppeting an NPC
(Some of Evennia default commands are on CHARACTER instead of ACCOUNT).

LOW - @script and @scripts combine
 
LOW (Downtime) -Read Trinity pdf "Starts on Page 233" for examples of conflict resolution
"159-161 seems to summarize the basics"

Low:
Color codes in names: Color codes should not be allowed as the name of a tangible, but
a feature to allow displaying color codes can be added. Perhaps in messages['name']
|530P|520y|510ro|500pr|510is|520m|221at|021i|023c
|044T|344w|244i|144n|=zk|244l|444i|044n|344g

## Web
Initially, web is for OOC actions and viewing status, but can expand to OOC building.

* web client - EvTable function - use <table> HTML instead of ASCII PrettyTable function? (Rulan) 

## In-game
Web client is considered in-game. Telnet/SSL/SSH or other methods in-game are to operate characters to interact with each other and their surroundings.

Low _(may want to recreate this entirely since this is more about Evennia)_ - ### Tutorial world cleanup: Tutorial items in non-tutorial rooms cause errors.  Best solution - remake tutorial items:



* Changing color scheme to match NOW (the tutorial class rooms become standard class to inherit standard color scheme.)

* Implement an "attack" command to kill mobs/other players.  (Battle system being tested. Battles/attacking/aggressive mobs only allowed in specific tagged rooms or wilderness areas.) - Low

### Pose
* More verbs and generic verb/message. Include sit, stand, eat, and drink. - Medium
* Pose code cleanup and creation of modules or modularization. - Low
* Be able to see your current 'rp' pose "Director View"

### Say
* Phase 2 of say improvements - See [[Say]] command - Med
* Phase 3 - including advanced say, emotes, and more roll-playing and social features. - Low


### Tasks:

* edit the "locks" table in @chan/list to something more understandable to the average person.
Fix the "locks" table to something more understandable to everyday folks - Rulan? - Med

* Message seen by people on the path when others pass by quickly:  caller.location.msg_contents("%s moves by you on the way to %s." % (caller.name, destination.name), exclude=caller) - Low

* Rework !channel command - needs updating to work with wclient branch.  Temporarily lowered permissions to use !channel (Prevent error message)  - Tria -Med

* annotation function in inlinefuncs.py -low

* Add a generic verb/message response, inline functions, also clean up the power posing command.  Go verb: Go <exit>
* More verbs and generic verb/message. Include sit, stand, eat, and drink.

* Tria: Project Groups: Designer, Player, Administrator

Project Sub-Groups: Games, Combat, Survival, RP

* Pose code cleanup and creation of modules or modularization.

***

___

### Pose
* rebooted pose command.