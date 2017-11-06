# World Commands for NOW

Since Evennia commands are MUX-inspired, we decided to extend their scheme in existing commands such as `SAY`, `WHO`, etc.  using options to the commands that are either a full name or a single letter. Other commands may be aliases for familiarity and ease of use - e.g. `WHO/Species` may be aliased as `WS`.  Fundamentally, most command extensions will be made to existing commands to allow using them in a different way.

> In addition Evennia using a multi-tiered set of permissions based on `access` to show what user-level commands exist. Using `help` provides a custom listing of which commands are available to the user.

### Customizations being considered
Command name conflicts are handled contextually and locally by command set merging, so global name conflicts will be less common.  
Under consideration 

* Using a symbol preceding the command to indicate that an object must be explicitly stated when using the "@" version of the command.  The format being @commandname [object#/name] [setting/boolean] = [details] 

## Command Standards
### Classifications by use
The help categories try to classify commands by their use. You should be able to use help on the commands listed below or their category.
#### Communication
Commands that signal other things on the world grid or players when they come online.
* `Say` speaks to all room contents and some inventory (some things you carry could potentially hear you).  It is important to note that this includes exits. It is possible that what you say aloud in a room could be heard by things in directions away from the current room. Speaking is only fully private in a private room. Not every object or character in the room might be able to hear, nor can everything speak - things can be deaf and/or mute and exits may or may not be able to convey sounds spoken at a normal volume.
* `Pose` poses action to all room contents and some inventory.
* `Emote` poses action to all room contents and some inventory, referencing any of them.
* `Whisper` whispers to some room contents or inventory.  Whispering is for targeted speaking at a lower volume. You can choose your target, which can include objects that contain or support other objects, like a whisper to the north or to the sofa would reach all occupants of the north exit and/or the sofa, but not to any other targets in the room. Whispers are never heard _in another room_, but that does not rule out whispers being heard by things occupying things that you've targeted in the room.
* `Page` sends a short text message beyond the room boundaries. Pages can only be sent to "awake" objects, like characters or currently animated NPC or objects listed in _who_. They only go to the players connected to the objects that are being paged.
* `Write` allows written communication if no player is currently connected to an object; you may be able to write a persistent letter to be delivered and read later.

#### [Navigation](https://github.com/Pinacolada64/NOW/wiki/Navigation)
Commands that change the location of things (usually characters) on the world grid.
##### 
#### Configuration
Commands that add or modify message on existing items (including oneself).

**change (verb) (condition)/(Boolean) (to ...)**

e.g. 
 change hug me to ... hugged you.

 change hug osee to ... hugged that fluffy critter.

 change hug osee/False to ... tries to hug that critter but is put off.

 change hug Tricuspa to covers you in fluffy friendship.

 change hug Tricuspa/False is not feeling very fluffy.

* This command adds and changes the different messages in the dictionary definition that are associated with a verb. If to is left blank is not provided it goes into Fill in the Blank mode, showing the current message.  The ... needs to refer to the possible customization he/she/it/etc her/him/it/etc.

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

Commands that spawn new items for builders will be different from commands that spawn items by a crafting system but will be similar.

##### Rooms
Commands that create rooms for builders will also be different from commands that claim a room for rent or ownership.  



* Understand the importance of **alias** so you can make commands the way you want them.
 
## Telnet / On-World
* `WS` - Who Species  (combine WS and WA in a "finder" (see WA below) and make one option for inside room (low power) and the other for realm/world/universe-wide ?) [`WHO/Species` aka `WHO/S`]
* WA - Where At  (@find-like?  Purchase a "finder" that can be tuned many ways.)
* `OOC` - Out of Character talk [`SAY/OOC` aka `SAY/O` per suggested conventions].  
* `CHANNEL` - Player or Character Communication Channels - (IRC like chat)

## Web Based / Off-World
* List of CharacterS awake
* Available NPCs to play

## Other Concerns & Thoughts
_A note on additional commands/alias "added" all of these should be a minimum of two letters to avoid inherent single letter commands which exist with Evennia such as directions.  Though I believe Evennia extends directions as well to NO, SO, EA, and WE so these should be avoided as well._

With the **WS** command being the first added command to be two or fewer characters long as an alias for the **who/species** switch, the advice is generally avoid command collisions that are a problem on FM.  Fortunately, commands are not actions/exits, in the sense that your character can not look at them - they are not in-world objects that your character can `sense`.

## Command list
**subdivided by access level and type**
### Prelogin
| Type | Command | Summary  |
|:------------- |:-------------|:----------------------------|
| Info | [about](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-about-cmdabout) | show mu* info |
| Info | [help](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-help-cmdunconnectedhelp) | show help before logging in |
| Info | [look](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki---unloggedin-look-command-cmdunconnectedlook) | look before logging in (shows summary of commands) |
| Accounts | [create](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-create-cmdunconnectedcreate) | create a new account |
| Connections | [connect](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-connect-cmdunconnectedconnect) | connect to your account |
| Connections | [quit](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-quit-cmdunconnectedquit) | quit before logging in |
| Connections | [who](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-who-cmdwho) | list who is currently online |
| Connections | screenreader | Alert server that your client uses a screenreader |
| Connections | encoding | Alert server that your client uses a character encoding other than ASCII or Unicode |
### Guest
**Currently not used. Guest account is a denizen, until multiple-guests spawning is completed -- then this will be its own user level.**
### Denizen
#### Info
- [access](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-access-cmdaccess) - show your current game access
- [color](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-color-cmdcolortest) - testing which colors 
your client supports
- [help](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-help-cmdhelp) - View help or a list of topics
- [time](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-time-cmdtime) - show world time and time-related location events
#### Settings
- [desc](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-desc-cmddesc) - describe self or the current room.
- [option](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-option-cmdoption) - Set your account options
- [password](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-password-cmdpassword) - change your password
- [alias/nick](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-nick-cmdnick) - Server side aliases for commands and object nicknames.
#### Character action
- [say](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-say-cmdsay) - speak as your character
- [whisper](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-whisper-cmdwhisper) - Speak privately as your character to another
- [pose](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-pose-cmdpose) - strike a pose
- [look](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-look-cmdlook) - look at location or object
- [inventory](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-inventory-cmdinventory) - view character inventory
- [home](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-home-cmdhome) - move to or set your character's 
- [quit](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-quit-cmdquit) - quit the game
home location
- [who](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-who-cmdwho) - list who is currently online
### Citizen
- [channel](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-channels-cmdchannels) - Operate channels available to you
- [give](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-give-cmdgive) - give away something to someone
- @[ooc](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-ooc-cmdooc) - stop puppeting and go ooc
- @[ic](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-ic-cmdic) - start puppeting and go ic
- @[sessions](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-sessions-cmdsessions) - check your connected session(s)
### Helper
- @[name](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-name-cmdname) - change the name and/or aliases of an object
- @[alias](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-alias-cmdsetobjalias) - adding permanent aliases for object

_Soon to be merged with `@name` because `@alias conflicts with "nick/alias" command, and `@name` can duplicate what `@alias` does._
### Crafter
- @[spawn](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-spawn-cmdspawn) - spawn objects from prototype
### Builder
- @[quell](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-quell-cmdquell) - use character's permissions instead of account's (Leave builder mode)
#### Building
- @[dig](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-dig-cmddig) - build new rooms and connect them to the current location
- @[link](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-link-cmdlink) - link existing rooms together with existing exits
- @[unlink](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-unlink-cmdunlink) - remove exit-connections between rooms
- @[open](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-open-cmdopen) - open a new exit from the current room
- @[tunnel](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-tunnel-cmdtunnel) - create new rooms in cardinal directions only
- @[tel](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-tel-cmdteleport) - teleport object to another location
#### Info
- @[examine](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-examine-cmdexamine) - get detailed information about an object
- @[find](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-find-cmdfind) - search the database for objects
### Helpstaff
- @[sethelp](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-sethelp-cmdsethelp) - Edit the help database.
- @[charcreate](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-charcreate-cmdcharcreate) - create a new character
### Mage
- @[emit](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-emit-cmdemit) - admin command for emitting message to multiple objects
- @[boot](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-boot-cmdboot) - kick an account from the server.
- @[wall](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-wall-cmdwall) - make an announcement to all
### Wizard
#### Accounts
- @[ban](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-ban-cmdban) - ban an account from the server
- @[unban](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-unban-cmdunban) - remove a ban from an account
- @[userpassword](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-userpassword-cmdnewpassword) - change the password of an account
#### Objects
- @[lock](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-lock-cmdlock) - assign a lock definition to an object
- @[perm](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-perm-cmdperm) - set the permissions of an account or object
- @[tag](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-tag-cmdtag) - handles the tags of an object
- @[set](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-set-cmdsetattribute) - set attribute on an object or account

### Immortal
#### Coding/Database
- @[cmdsets](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-cmdsets-cmdlistcmdsets) - list command sets defined on an object
- @[copy](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-copy-cmdcopy) - copy an object and its properties
- @[cpattr](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-cpattr-cmdcpattr) - copy attributes between objects
- @[mvattr](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-mvattr-cmdmvattr) - move attributes between objects
- @[objects](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-objects-cmdobjects) - statistics on objects in the database
- @[wipe](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-wipe-cmdwipe) - clear all attributes from an object
- @[py](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-py-cmdpy) - execute a snippet of python code
- @[typeclass](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-typeclass-cmdtypeclass) - set or change an object's typeclass
- @[script](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-script-cmdscript) - attach a script to an object
- @[scripts](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-scripts-cmdscripts) - list and manage all running scripts

_Soon to be merged with `@script` by listing all running scripts when no parameter is given_
#### Server
- @[reload](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-reload-cmdreload) - reload the server without disconnecting anyone
- @[reset](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-reset-cmdreset) - reset and reboot the server - will disconnect everyone
- @[shutdown](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-shutdown-cmdshutdown) - stop the server completely, nobody can connect
- @[server](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-server-cmdserverload) - show server load and memory statistics
- @[service](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-service-cmdservice) - manage system services
- @[irc2chan](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-irc2chan-cmdirc2chan) - link an evennia channel to an external IRC channel
- @[rss2chan](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-rss2chan-cmdrss2chan) - link an evennia channel to an external RSS feed
### Superuser
- @[delaccount](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-delaccount-cmddelaccount) - delete an account from the server
- @[batchcode](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-batchcode-cmdbatchcode) - build from batch-code file
- @[batchcommands](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-batchcommands-cmdbatchcommands) - build from batch-command file
### Unsorted, Removed, combined with another command, or renamed
- X@[ccreate](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-ccreate-cmdchannelcreate) - create a new channel
- X@[cdesc](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-cdesc-cmdcdesc) - describe a channel you control
- X@[cdestroy](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-cdestroy-cmdcdestroy) - destroy a channel you created
- X@[cemit](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-cemit-cmdcemit) - send an admin message to a channel
- X@[clock](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-clock-cmdclock) - change channel locks of a channel you control
- *@[create](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-create-cmdcreate) - create new objects
- X@[cwho](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-cwho-cmdcwho) - show who is listening to a channel
- X@[destroy](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-destroy-cmddestroy) - permanently delete objects
- X@[sethome](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-sethome-cmdsethome) - set an object's home location
- X[addcom](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-addcom-cmdaddcom) - add a channel alias and/or subscribe to a channel
- X[allcom](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-allcom-cmdallcom) - perform admin operations on all channels
- X@[cboot](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-cboot-cmdcboot) - kick an account from a 
channel you control
- X[delcom](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-delcom-cmddelcom) - remove a channel alias and/or unsubscribe from channel
- X[drop](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-drop-cmddrop) - drop something
- X[get](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-get-cmdget) - pick up something
- X[look](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-look-cmdooclook) - look while out-of-character
- X[page](https://github.com/evennia/evennia/wiki/Default-Command-Help#wiki-page-cmdpage) - send a private message to another account
