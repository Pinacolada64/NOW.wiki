Development "To Do" list and status:

# Recent changes 
**(2018 week 1)**
1. If you see (or have seen) an error or message regarding `__unloggedin_look_command`, don't bother to report and don't be concerned. It's Evennia-related development.
2. WHO for regular users now sorts alphabetically by character name. For superusers, WHO sorts by account name. (Pre-login WHO is still in order by arrival.)
3. Small tweek to `sweep` allows staff to sweep objects remotely. If you want something within reason swept, but can't, just ask.
4. For staff, `locate` command (an alias of find) gives the location of an object (if it has a location - it might be in "Nothingness") in addition to its name, aliases, and database number.  For users, if you've misplaced something, just ask and we can probably find it.
5. Fixed new character typing `change` command for first and second time causing error message. Error occurred only on new character and only when typing `change` without any parameters the first two times. Reproduced on test server and fix tested/verified good.
> TypeError: 'NoneType' object is not iterable
User input was: 'change'.
6. Added `change desc` and `change desc to` parsing to edit object's description.  Several users attempted this parse.

# READY to TEST/VERIFY
**  (Comment the entry after testing/verifying)**
## High
### BUILD Command
1. Build (Show Design)   `build/verbose <buildname>`
1. Build (Create Design) `build/run <buildname>`
1. (Low, but related) - Build (Overwrite/Update Design by running again) 

### SET COMMANDS
Set => change/clear/show command per Tria  (Much of the functionality is completed)
See: https://github.com/Pinacolada64/NOW/wiki/commands#configuration

To Add (still needs to be coded):
* CHANGE/verb
* CHANGE/name

### Global Dice
CmdRoll is a session global that accepts xdy with no +/- modifier or condition for success/fail.

**Need more input from Tria, as to why this is set HIGH priority**

## Medium
### Server Settings 
Instead of being hardcoded, 
#### Text
1. initial character desc
1. welcome art, including ascii, ansi, unicode.
#### Images
1. logo art URL
1. Welcome art URL

## Low:
Nothing currently

# To Code:

## Med
### Clothing Upgrades
1. Add "wear/remove" as a verb on clothes objects instead of a global character command.
1. For "wear", this requires more complex verb parsing than currently implemented, but "remove" could be implemented first.
1. Bug in `wear` command when wearing multi-worded named clothing.  Possibly mitigated by adding a display article (a, an, the) to the name that's not actually part of the object name.

## Low
### Build (Selected Areas)
Use a build plan file, but only build sections by building only certain ranges
### Build (Prompt for updates)
When repeating a build run from a plan file, prompt before updating any aspect of the in-world build from the plan file.

***
**Below this line needs more organizing**

High - about => Move to account level and extend, +prelogin "about" 

Med - Have a development branch for quicker testing and reverting back to working code.

Med - `@alias` => `@name/alias` (Consolidate @alias command - confused with "alias"/nick command)

Low - Error checking of roll command for non-values

Low - SU poses #dbref to all, when objects should not include #dbref to others.
(Maybe consider this a feature -- users know who's a superuser.)

Low - Add an /undo to desc command (writes to object's .ndb.desc to keep the last edit state)

Low - More work in grid rooms, regarding following/riding, and teleporting in (use breadcrumbs for teleporting into grid rooms).

Low - Some older objects do not have a drop lock. Also, drop locks should contain a contain/holding check, because a character cannot drop something not being held, so should not be given the option to.

# PLANNED
## Medium
* Show examples of how the MENU based command will look on What's been Implemented
* Allow Claim to connect Room and become  (Needs User Stories, Requirements, Design)
* Fixing weapon classes (They become a tool class)
## Low
* Add Morphing / Changing States

# SUGGESTED
## Medium
* Help Ansi / Help Color brings up @color ansi 
* WS command show sleepers based on show sleepers option toggle
* Add possessive detect to CmdPose object referencing
## Low
* Consider updating and adding more unit-tests. (???)
* Add NPC combat from the new turn-based Evennia combat contrib.
* seek/fetch action allow "starts with" matches, seek using GPS min/max range

## Med: Custom Action messages including Gender Pronoun Support
(Needs User Stories, Requirements, Design)
So far: subject, target, and others should be the 3 audiences shown different parts of these messages
**Example **"You set ohug message on  Tricuspa to: "Tricuspa coalesce around {target} to provide kindness, strength and protection."."

When you are shown a message containing {target} and you are the target, the message is replaced by "you"
When others are shown a message containing {target}, the message is replaced with your name or pronoun.

CHANGE/verb hug <- Gives all 5 hug messages and mentions(counts) custom messages
```
1 HUG==   What everyone sees when someone tries to hug  
2 HUG++   What {subject} sees on hug success
3 HUG+=   What {target} sees on hug success
4 HUG+-   What {others} see on hug success
5 HUG-+   What {subject} sees on hug fail
6 HUG-=   What {target} sees on hug fail
7 HUG--   What {others} see on hug fail
```

Verb parsing:
{subject} [verb modifier (adverb)] {verb} [verb modifier (preposition)] [target modifier (preposition)] [article] [modifier (adjective)] {target} [preposition] [article] {tool}
{others} observe.

verbs: Verb calls default method, named method, or custom code method.

Med: (Report/PR an Evennia issue)
Find the cause of this bug, using Evennia's built-in dice rolling:
```
Traceback (most recent call last):
  File "/home/evennia/evennia/commands/cmdhandler.py", line 591, in _run_command
    ret = cmd.func()
  File "/home/evennia/evennia/contrib/dice.py", line 216, in func
    rolls = rolls[0]
IndexError: tuple index out of range
User input was: 'roll 0d0'.
```

Med - Accounts and channels need permissions/locks updated.
Enumerate them in batchcode, just like the tangibles.
DONE: channels' lock permissions updated via web admin (Only 3 channels)
 
Medium - @mail needs a viewable sent list and delete sent mail feature,
and a less verbose new mail check.
You seem to want to talk to someone, but I can't see whom.
 
Medium - Clean old and duplicate attributes (mainly from characters)
 
Medium - Can't use @objects (and some other commands) while @ooc or puppeting an NPC
(Some of Evennia default commands are on CHARACTER instead of ACCOUNT).

LOW (Downtime) -Read Trinity pdf "Starts on Page 233" for examples of conflict resolution
"159-161 seems to summarize the basics"

LOW - @script and @scripts combine (Task for Evennia contributors to do)

Low:
Color codes in names: Color codes should not be allowed as the name of a tangible because that makes the tangible unsearchable by name, but a feature to allow displaying color codes can be added. Perhaps in messages['name']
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

## **Low:** Work on mini-games for player engagement similar to Pyroto/Ahknet
1. Apples to Apples - From a limited hand of "red apple" nouns, a judge calls out "green apple" an adjective.  As many players through in a red the judge decides which is the best answer for the green.
1. Voting Game - Sort of a reverse Apples to Apples a Phrase is stated and players vote for another player that would most fit that phrase.
1. Engage - Have a percentage of players "Do Something" within a given amount of time and reward all those that  participated if they are successful.



### Pose
* More verbs and generic verb/message. Include sit, stand, eat, and drink. - Medium
* Pose code cleanup and creation of modules or modularization. - Low
* Be able to see your current 'rp' pose "Director View"

### Say
* Phase 2 of say improvements - See [[Say]] command - Med
* Phase 3 - including advanced say, emotes, and more roll-playing and social features. - Low

### Misc Tasks:

* edit the "locks" table in @chan/list to something more understandable to the average person.
Fix the "locks" table to something more understandable to everyday folks - Rulan? - Med
* Message seen by people on the path when others pass by quickly:  caller.location.msg_contents("%s moves by you on the way to %s." % (caller.name, destination.name), exclude=caller) - Low
* Rework !channel command - needs updating to work with wclient branch.  Temporarily lowered permissions to use !channel (Prevent error message)  - Tria -Med
* annotation function in inlinefuncs.py -low
* Add a generic verb/message response, inline functions, also clean up the power posing command.  Go verb: Go <exit>
* More verbs and generic verb/message. Include sit, stand, eat, and drink.

* Tria: Project Groups: Designer, Player, Administrator

Project Sub-Groups: Games, Combat, Survival, RP

