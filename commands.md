# World Commands for NOW

Since Evennia commands are MUX-inspired, we decided to extend their scheme in existing commands such as SAY, WHO, etc.  using switches to the commands that are either a full name single letter. Other commands may be aliases for familiarity and easy of use - e.g. WHO /Species may be aliased as WS.  Fundamentally, most command extensions will be made to existing commands to allow using them in a different way.

In addition Evennia using three different user-level commands, i.e. Wizards, Players and Character.  Customization will consider using a symbol preceding indicating the general user level of a command.  

## Command Standards

* @ - Players commands start with @
* ! - Wizards  with !

Admin may begin with $ or & as determined on a later date and IC commands should have non-letter preceding.
Of course, players may make their own alias, and server command aliases by their nature could be any of these but will be noted as capitalized commands even though they can be entered in lower case.

* Character command - **TRY**  This is the heart of being able to try and do things in NOW.  There are also means to add flourish.
* Understand the importance of **alias** so you cane make commands the way you want them.
 
## Telnet / On-World
* WS - Who Species  (combine WS and WA in a "finder" (see WA below) and make one option for inside room (low power) and the other for realm/world/universe-wide ?) [WHO /Species aka WHO /S]
* WA - Where At  (@find-like?  Purchase a "finder" that can be tuned many ways.)
* OOC" - Out of Character talk [SAY /OOC aka SAY /O per suggested conventions].  
* @CHANNELS - Player Communication [[Channels]] - (IRC like chat)

## Web Based / Off-World
* WHO - List of users Connected (How about "characters" awake, instead?)

## Other Concerns & Thoughts
_A note on additional commands/alias "added" all of these should be a minimum of two letters to avoid inherent single letter commands which exist with Evennia such as directions.  Though I believe Evennia extends directions as well to NO, SO, EA, and WE so these should be avoided as well._

With the **WS** command being the first added command to be two or less characters long as an alias for the **who/species** switch, the advise is generally to avoid command collisions, which is a problem on FM.  Fortunately, commands are not actions/exits, in the sense that your character can not look at them - they are not in-world objects that your character can sense.