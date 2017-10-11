# World Commands for NOW

Since Evennia commands are MUX-inspired, we decided to extend their scheme in existing commands such as `SAY`, `WHO`, etc.  using options to the commands that are either a full name or a single letter. Other commands may be aliases for familiarity and easy of use - e.g. `WHO/Species` may be aliased as `WS`.  Fundamentally, most command extensions will be made to existing commands to allow using them in a different way.

> In addition Evennia using three different user-level commands, i.e. Wizards, Players and Character.  Customization will consider using a symbol preceding indicating the general user level of a command.

**Note**: At first consideration, I was for naming commands dependent on user level, function, and permission hierarchy, but commands self-classify in help categories already, and are not even visible if there is no permission given for the command.  Additionally, command name conflicts are handled contextually and locally by command set merging, so global name conflicts will be less common.

## Command Standards
### Classifications by use
The help categories try to classify commands by their use. You should be able to use help on the commands listed below or their category.
#### Communication
Commands that signal other things on the world grid or players when they come online.
* **Say** speaks to all room contents and some inventory (some things you carry could potentially hear you).  It is important to note that this includes exits. It is possible that what you say aloud in a room could be heard by things in directions away from the current room. Speaking is only fully private in a private room. Not every object or character in the room might be able to hear, nor can everything speak - things can be deaf and/or mute and exits may or may not be able to convey sounds spoken at a normal volume.
* **Pose** poses action to all room contents and some inventory.
* **Emote** poses action to all room contents and some inventory, referencing any of them.
* **Whisper** whispers to some room contents or inventory.  Whispering is for targeted speaking at a lower volume. You can choose your target, which can include objects that contain or support other objects, like a whisper to the north or to the sofa would reach all occupants of the north exit and/or the sofa, but not to any other targets in the room. Whispers are never heard _in another room_, but that does not rule out whispers being heard by things occupying things that you've targeted in the room.
* **Page** sends a short text message beyond the room boundaries. Pages can only be sent to "awake" objects, like characters or currently animated NPC or objects listed in _who_. They only go to the players connected to the objects that are being paged.
* **Write** allows written communication if no player is currently connected to an object; you may be able to write a persistent letter to be delivered and read later.

#### [Navigation](https://github.com/Pinacolada64/NOW/wiki/Navigation)
Commands that change the location of things (usually characters) on the world grid.
##### 
#### Configuration
Commands that add or modify message on existing items (including oneself).

**change (verb) (condition)/(Boolean) (to ...)**

* This command adds and changes the different messages in the dictionary definition that are associated with a verb. If to ... is not provided it goes into Fill in the Blank mode, showing the current message.

Example of Conditions
1.  me = What you sense when someone performs the verb on you.
1.  observer sees (osee) = Those in the same room but aren't the target of the action.
1.  observer hears (ohear) = Those in the same room but aren't the target of the action.
1.  target sees (tsee) =  The receiver is the one that allows the action to be directed to them
1.  target hears (thear) =  if your action is directed onto another individual.
1.  target feels (tfeel) = 
1.  <foo> sees = Adds to the dictionary for that particular player

(Boolean)
True - This is the assumption if no Boolean is provided
False - This is if the lock (or something else) prevents the verb from being performed

**clear (verb) (condition)/(Boolean)**
Removes message from verb

(Boolean)
True - This is the assumption if no Boolean is provided
False - This is if the lock (or something else) prevents the verb from being performed


#### Creation
##### Objects

Commands that spawn new items for builders will be different from commands that spawn items by a crafting system, but will be similar.

##### Rooms
Commands that create rooms for builders will also be different from commands that claim a room for rent or or ownership.  



* Understand the importance of **alias** so you can make commands the way you want them.
 
## Telnet / On-World
* `WS` - Who Species  (combine WS and WA in a "finder" (see WA below) and make one option for inside room (low power) and the other for realm/world/universe-wide ?) [`WHO/Species` aka `WHO/S`]
* WA - Where At  (@find-like?  Purchase a "finder" that can be tuned many ways.)
* `OOC` - Out of Character talk [`SAY/OOC` aka `SAY/O` per suggested conventions].  
* `CHANNEL` - Player or Character Communication Channels - (IRC like chat)

## Web Based / Off-World
* List of users Connected (How about "characters" awake, instead?)

## Other Concerns & Thoughts
_A note on additional commands/alias "added" all of these should be a minimum of two letters to avoid inherent single letter commands which exist with Evennia such as directions.  Though I believe Evennia extends directions as well to NO, SO, EA, and WE so these should be avoided as well._

With the **WS** command being the first added command to be two or less characters long as an alias for the **who/species** switch, the advise is generally to avoid command collisions, which is a problem on FM.  Fortunately, commands are not actions/exits, in the sense that your character can not look at them - they are not in-world objects that your character can sense.