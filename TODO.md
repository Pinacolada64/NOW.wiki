Development "To Do" list and status:

# Recent changes 
## 2018 week 4
1. Tested a 0.8 Evennia feature start menu and logging system. It combines both network and server logs into `server/logs/server.log` and seems to increase stability in network<->server traffic over the AMP connection. Initial tests were buggy with regard to webclient, but since have been fixed.
1. Minor database maintenance and editing a few room descriptions to include MXP markup (makes clickable links).
1. Moved entire MU* to new hardware server from the virtual hosting by fresh install and copying the live database.
1. Use WELCOME_... from `settings.py`, not hardcoded in other modules. This includes URL to image and text welcomes. 
1. Vehicle navigation by exits now works properly after moving orange exit navigation onto rooms to be more like object exits.
1. Setting up for CmdWho sort and filter options in the near future.  Default sorting is alphabetical.
1. More session cross-talk fixes, this time in `commands/command.py`
1. The object-name replacement used in say and pose was moved to a helper function and augmented to not only replace names of things that are in the room, but using the audit history, what was in the room.  This is handy for referencing someone or something that just left the room.

## Past
* **[2018 week 3](https://github.com/Pinacolada64/NOW/wiki/Changes#2018-week-3)**
* **[2018 week 2](https://github.com/Pinacolada64/NOW/wiki/Changes#2018-week-2)**
* **[2018 week 1](https://github.com/Pinacolada64/NOW/wiki/Changes#2018-week-1)**

# READY to TEST/VERIFY
**  (Comment the entry after testing/verifying)**
## HIGH

### Prelogin About
about => Move to account level and extend, +prelogin `about`
What pre-login things should we list in the pre-login about output?
Should we also offer a lesser version of `about <character>` so users can see details about characters they see listed in `who` ?

### BUILD Command
1. Build (Show Design)   `build/verbose <buildname>` **Tested** - _Tria: I prefer the verbose version when doing the show design - are there any errors it can determine from the script being run, can we make examples to test for such as unmatched or (no exit) as it shows the information? Overall satisfied._

1. Build (Create Design) `build/run <buildname>` **Tested** Please put feedback here.
1. (Low, but related) - Build (Overwrite/Update Design by running again) 

### SET COMMANDS
**Tested** Please put feedback here.
Set => change/clear/show command per Tria  (Much of the functionality is completed)
See: https://github.com/Pinacolada64/NOW/wiki/commands#configuration

To Add (still needs to be coded):
* CHANGE/verb
* CHANGE/name

### Global Dice
**Tested** Please put feedback here.
**Need more input from Tria, as to why this is set HIGH priority**
CmdRoll is a session global that accepts xdy with no +/- modifier or condition for success/fail.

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
Any of the recent changes.  Sometimes bugs get added unintentionally.

# To Code:

## HIGH
Any showstopping bugs in game code that cause errors that impact functionality.

## Medium
### Unit testing
#### Command testing
Adding unit-tests for commands will verify that commands work as intended, and automates testing. No more asking busy users to test commands that have unit tests written.  This will greatly help discover bugs and prevent new bugs from affecting stable working and tested existing commands, as well as speeding development on making new commands and features for them.
#### Other
Other areas of game code can be tested, also. The priority for this is currently much lower, but still useful for validating correct operation of fundamental features.
### Clothing Upgrades
1. Add "wear/remove" as a verb on clothes objects instead of a global character command.
1. For "wear", this requires more complex verb parsing than currently implemented, but "remove" could be implemented first.
1. Bug in `wear` command when wearing multi-worded named clothing.  Possibly mitigated by adding a display article (a, an, the) to the name that's not actually part of the object name.

Have a development branch for quicker testing and reverting back to working code.

- `@alias` => `@name/alias` (Consolidate @alias command - confused with "alias"/nick command)



## low
### Carry capacity limits rider numbers
* Use the carry capacity weight to limit the number of riders that a character/NPC can carry.
* This should also affect vehicles carrying passengers, though in a slightly different way.
* Portals are unaffected - they just work like an exit and don't actually carry anything.
### Build (Selected Areas)
Use a build plan file, but only build sections by building only certain ranges
### Build (Prompt for updates)
When repeating a build run from a plan file, prompt before updating any aspect of the in-world build from the plan file.

Error checking of roll command for non-values

 - SU poses #dbref to all, when objects should not include #dbref to others.
(Maybe consider this a feature -- users know who's a superuser.)

 - Add an /undo to desc command (writes to object's .ndb.desc to keep the last edit state)

 - More work in grid rooms, regarding following/riding, and teleporting in (use breadcrumbs for teleporting into grid rooms).

 - Some older objects do not have a drop lock. Also, drop locks should contain a contain/holding check, because a character cannot drop something not being held, so should not be given the option to.

PLANNED
=======

HIGH
----

Default choice of Starter Object for

1.  Piece of morph-able clothing – A piece of clothing that may be changed by
    the player to any of the Clothing types. This piece of clothing is basically
    immortal.

2.  Sack of tricks (Randomly generates something to RP off of no tangible
    created) – Starts with twelve things in it, but may be added by player or a
    group pull, folks may pull a particular theme out from it based on matches.

3.  Bag of Dice – An assortment of dice of going above and beyond built in
    command. Allows you custom make dice sets with additional functionality.

    1.  Dice should allow colors, possibly multiple colors for each sided die.

    2.  Dice can be used for skill checks (successes) in different systems.
        Player must be able to explain how it should function.

    3.  Dice can be rolled with owner only seeing it, all in room seeing it, or
        shared with a limited amount of others.

    4.  Custom die with specific faces can be made such as words, letters, folks
        in room etc.

4.  Pet – follows you around and sort of understands you and act as companion

    1.  Can be taught to follow, or scout ahead and indicate whose ahead.

    2.  Possibly assist with battles

    3.  When game mechanics in play perhaps has maintenance cost like needing to
        be fed

5.  Multi-Action-Tool – Like a virtual sonic screwdriver for being able to
    tinker into NOW.  Allows for a single “safe” Builder + Commands e.g. Teleport, Examine
    etc.

Medium
------
-   Show examples of how the MENU based command will look on What's been
    Implemented

-   Allow Claim to connect Room and become (Needs User Stories, Requirements,
    Design)

-   Fixing weapon classes (They become a tool class) \#\# low

-   Add Morphing / Changing States

-   Add Helper toggle - When Helper is TRUE names will appear with a # or specific unicode symbol in WHO

low
---

### Furniture

Add furniture cubicle/partition/air-walled area – allowing cubicle area to be a
private talk area (only those at the location, similar to couches, table etc. Is
this a property of objects sound control, vision control and other similar
mechanisms?

SUGGESTED
=========

Medium
------

-   Help Ansi / Help Color brings up \@color ansi - This doesn't involve coding, just involves setting a help entry for topics `color` and `ansi`.  See `help sethelp`

-   WS command show sleepers based on show sleepers option toggle

-   Add possessive detect to CmdPose object referencing

Accounts and channels need permissions/locks updated. Enumerate them in
batchcode, just

(IN-GAME)
---------

### Custom Action Messages Incl. Gender Pronoun Support

(Needs User Stories, Requirements, Design) So far: subject, target, and others
should be the 3 audiences shown different parts of these messages **Example**
"You set ohug message on Tricuspa to: "Tricuspa coalesce around {target} to
provide kindness, strength and protection."."

When you are shown a message containing {target} and you are the target, the
message is replaced by "you" When others are shown a message containing
{target}, the message is replaced with your name or pronoun.

CHANGE/verb hug \<- Gives all 5 hug messages and mentions(counts) custom
messages

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
1 HUG==   What everyone sees when someone tries to hug  
2 HUG++   What {subject} sees on hug success
3 HUG+=   What {target} sees on hug success
4 HUG+-   What {others} see on hug success
5 HUG-+   What {subject} sees on hug fail
6 HUG-=   What {target} sees on hug fail
7 HUG--   What {others} see on hug fail
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

\@mail needs a viewable sent list and delete sent mail feature, and a less
verbose new mail check. You seem to want to talk to someone, but I can't see
whom.

Verb parsing: {subject} [verb modifier (adverb)] {verb} [verb modifier
(preposition)] [target modifier (preposition)] [article] [modifier (adjective)]
{target} [preposition] [article] {tool} {others} observe.

Clean old and duplicate attributes (mainly from characters)

Can't use \@objects (and some other commands) while \@ooc or puppeting an NPC
(Some of Evennia default commands are on CHARACTER instead of ACCOUNT).

(Report/PR an Evennia issue) Find the cause of this bug, using Evennia's
built-in dice rolling:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Traceback (most recent call last):
  File "/home/evennia/evennia/commands/cmdhandler.py", line 591, in _run_command
    ret = cmd.func()
  File "/home/evennia/evennia/contrib/dice.py", line 216, in func
    rolls = rolls[0]
IndexError: tuple index out of range
User input was: 'roll 0d0'.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

low
---
-   Add NPC combat from the new turn-based Evennia combat contrib.

-   seek/fetch action allow "starts with" matches, seek using GPS min/max range
    Read Trinity pdf "Starts on Page 233" for examples of conflict resolution
    "159-161 seems to summarize the basics"

verbs: Verb calls default method, named method, or custom code method.

\@script and \@scripts combine (Task for Evennia contributors to do)

Color codes in names: Color codes should not be allowed as the name of a
tangible because that makes the tangible unsearchable by name, but a feature to
allow displaying color codes can be added. Perhaps in messages['name']
\|530P\|520y\|510ro\|500pr\|510is\|520m\|221at\|021i\|023c
\|044T\|344w\|244i\|144n\|=zk\|244l\|444i\|044n\|344g

-   Add ways to to trigger a script on an object (movie mode).

(WEB)
-----

Initially, web is for OOC actions and viewing status, but can expand to OOC
building.

-   web client - EvTable function – use /? like the tangibles. DONE: channels'
    lock permissions updated via web admin (Only 3 channels) ?/ - unsure if this
    sentence is intended to be part of this or if it means something else.

    HTML instead of ASCII PrettyTable function? (Rulan)

### Refine Dialog box Toggles better Control Panel settings

-   `HELP`, `LOOK` currently appears as a separate window along with many commands
    (rooms, individuals, object etc.).  Allow finer control of settings when selected (sub-boxes or multi-word). WHO(s), HELP, LOOK etc.

 (IN-GAME)
----------

Web client is considered in-game. Telnet/SSL/SSH or other methods in-game are to
operate characters to interact with each other and their surroundings.

low 
---
### Tutorial world cleanup

Tutorial items in non-tutorial rooms cause errors. Best solution - remake tutorial items: *(may want to recreate this entirely since this is more about Evennia)*

-   Changing color scheme to match NOW (the tutorial class rooms become standard
    class to inherit standard color scheme.)

-   Implement an "attack" command to kill mobs/other players. (Battle system
    being tested. Battles/attacking/aggressive mobs only allowed in specific
    tagged rooms or wilderness areas.) - Low

### NEW Command: Page
Allows user to send a remote message privately to each other.

-   Consider limitations (only from specific locations, an allowance, etc.) to let realms prevent "telepathy" when not desired.

-   Keep a log of the conversation (last few things said) similar to text messaging allowing folks to see where they last left off with the other.


### Pose

-   More verbs and generic verb/message. Include sit, stand, eat, and drink. -
    Medium

-   Pose code cleanup and creation of modules or modularization. - Low

-   Be able to see your current 'rp' pose "Director View"

### Say

-   Phase 2 of say improvements - See [[Say](#say)] command - Med

-   Phase 3 - including advanced say, emotes, and more roll-playing and social
    features. - Low

### Miscellaneous Tasks:

Medium
------

-   edit the "locks" table in \@chan/list to something more understandable to
    the average person. Fix the "locks" table to something more understandable
    to everyday folks - Rulan? 

-   Rework !channel command - needs updating to work with wclient branch.
    Temporarily lowered permissions to use !channel (Prevent error message) -
    Tria

low
---
-   Message seen by people on the path when others pass by quickly:
    caller.location.msg_contents("%s moves by you on the way to %s." %
    (caller.name, destination.name), exclude=caller) - Low

-   annotation function in inlinefuncs.py -low

-   Add a generic verb/message response, inline functions, also clean up the
    power posing command. Go verb: Go

-   More verbs and generic verb/message. Include sit, stand, eat, and drink.

-   Tria: Project Groups: Designer, Player, Administrator

Project Sub-Groups: Games, Combat, Survival, RP

### Mini-game to encourage player engagement similar to Pyroto/Ahknet

Scoring – Pascal’s Triangle 1 + 2 (3, 5, 8, 13, 21, 34, 55, 89, 144 etc.).
Players “level up” once they exceed the max number in the triangle, their score
resets to zero and they attempt to achieve the next number to climb up the
triangle. Some game examples to score points. 
1. **Apples to Apples** - Apples
to Apples - From a limited hand of nouns [7] "red apples", a judge calls out an
adjective "green apple". As many players throw in a red, the judge then decides
which of the nouns the best answer is for them. 
1. **Voting Game** - Sort of a
reverse Apples to Apples, a phrase is stated that could define someone and
players vote for someone (may be themselves) that would most fit that phrase.
The votes are then counted; the highest vote wins the point, in the case of a
tie the judge decides from the tie. 
1. **Engage** - Have a percentage of players
participating "Do Something" giving limited amount of time, reward all those
that participated if they are successful in reaching the percentage. 
1. **Awesome Award** – State something you think someone else did well if it gets
approved by majority of group it relates to aimed for then that character scores
a point.
