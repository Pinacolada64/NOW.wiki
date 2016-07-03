This is the area to post user stories. This summarizes what your expected experience might be like and we'll do our best to develop it.

User stories define what has to be built and are prioritized by you to indicate which are most important for NOW and will be broken down into tasks and estimated by the developer team.

When user stories are about to be implemented, the team should have the ability to talk to you about it. Sometimes the short stories are difficult to interpret, may require some background knowledge or the requirements may have changed since the story was written.

Every user story must at some point have one or more acceptance tests, allowing the team to test when the user story is done and also allowing you to validate it. Without a precise formulation of the requirements, prolonged nonconstructive arguments may arise when the product is to be delivered.

Feel free to add your story in an existing or new category role to this wiki page using the format similar to the ones below. Try to use an applicable [user story format](https://en.wikipedia.org/wiki/User_story#Format) to begin an informal and iterative version of [this process](https://upload.wikimedia.org/wikipedia/commons/e/e2/Waterfall_model.svg).


## General

### Better Error Message Handling

A command should get parsed before it initially runs to see if there are any errors with how the command and/or it parameters are being used.  This is in order to provide better detail to the user of what they need to do to actually get it right.  Currently if there is an error or command doesn't function properly it will provide either a Python error, or no message at all.  Neither of these are particularly helpful, the latter is worse because there is no indicator of success or failure and what did succeed.

_Response_:  Of course the statement "_Currently if there is an error or command doesn't function properly it will provide either a Python error, or no message at all._" is certainly _not true_ in all cases, and you are referring to _specific cases_ that were not written into the **requirement** stage, or not planned in the **design** stage, and not **implemented**.  This specific story is about the **verification** of a specific **implementation**, and should really be a response to the specific user story. Roll down to [Better tools for creating simple exits](https://github.com/Pinacolada64/NOW/wiki/User-Stories#better-tools-for-creating-simple-exits) and add a response there for specific feedback on its _implementation_.

## Builder

### Easy Reordering

I'd like to reorder the exits easily without having to recreate them.

![Implementation](https://raw.githubusercontent.com/Pinacolada64/NOW/master/NOWMU/NOW/world/buildmaps/3.Implementation.png)

_Response_: A mechanism is currently in-place on all rooms for the display of exits to re-order themselves dynamically according to a global sorting order. The global default sorting order for exits is an ordered list: ['north', 'south', 'east', 'west', 'northeast', 'northwest', 'southeast', 'southwest'] but additional sorting can be added when feature customization leaves the planning stages and enters the implementing stage.  Non-directional or non-standard exits are displayed after these directional exits, and their sorting order could be customized on a room by room basis. More user feedback is needed for this feature to develop - i.e. "How (what employed mechanism)  would you re-order exits?" and what is the priority?
<HR>

### Better tools for creating simple exits

I would make productive use of commands like @dig and @tun that create simple exits as the default instead of "exit" objects, or perhaps combine the commands, but allow the choice by a command switch.  Optionally a command to convert exits to simple exits that would also provide a solution. 

![Design](https://raw.githubusercontent.com/Pinacolada64/NOW/master/NOWMU/NOW/world/buildmaps/2.Design.png)

_Response_: Both @dig and @tun are **default commands**. The moment work begins on altering or removing them, they will not be available in a fully-functional form for awhile.  @dig primarily creates rooms, so not having the @dig command will halt room-making unless the web interface is used.  @tun is very much like the <direction>/add, so it makes sense to add the functionality of opposite directions automatically being created back from the destination room with a variation of the /add switch.

Converting exit objects to attributes can not be done intrinsically per se, and it is probably best to address that functionality later, since exit conversion is not a building priority currently - the database has less than twice the number of exits as it does rooms, which is well below what it normally would with only using the one-way exit paradigm. Extrinsically, exit objects can be re-tasked, so please do not @destroy them currently until after the verification phase of this feature.

The best way to approach this task is to break it into smaller ones, beginning with <direction>/tun <destination> or <direction>/tunnel <destination>.  Perhaps a /go switch will create the simple exit(s) and move the builder to the destination room. In the design phase, we need to explore use cases - how will the feature be used, and then enter implement phase with the agreed upon design based on builder requirements.

_Propose_:
`<direction>/add/del/tun/new/go` where switches do the following:
* **add** currently adds a simple exit going to the destination room.
* **del** currently removes a simple exit going to the destination room. It can be augmented to also remove the return exit from the destination room, if any. "del" would "collapse the tunnel" if the "tun" or "tunnel" switch was also given.
* **tun** or **tunnel** creates an exit back in opposite direction in the destination room.
* **new** creates a new destination room.
* **go** moves the builder to the destination room.

_If this is suitable design, then this will immediately move into the implementation phase._

Additional consideration should be given to up/down/in/out as additional simple exit directions.

_Follow-through_: _The idea shows promise but until there are more suitable and willing testers to help out and fulfill test cases - significant revision of and/or removal of "base @ default commands" should be minimized to a needed or for the sake of stability basis.  These older commands, while primitive, already have help provided and instructions on how to properly use.  There are other more interesting things to be done already requested to engage the user and player's experience that deserve more time and would encourage a more involved player base_

#### Needs testing
![Verification]
(https://raw.githubusercontent.com/Pinacolada64/NOW/master/NOWMU/NOW/world/buildmaps/4.Verification.png)
Ready for verification testing.

`Simple destinations are stored on the room in its 'exits' attribute in a dictionary.`
`All simple exits on the room use the same attribute, compared to object-based exits,`
`which create a new database object.  Simple exits use much less database space.`
`Actual exit objects superceed simple exits in every way.`

`<direction>/add [name] -- adds simple exit to destination in the given direction.`

`<direction>/del        -- removes simple exit in given direction.`

`<direction>/tun <name> -- adds simple exit from destination in opposite direction.`

`<direction>/new [name] -- creates a new room of given name as destination.`

`<direction>/go         -- after any above operations, move to destination.`

`<direction>/show       -- shows room exit information and back exit from <direction>.`

`Switches combine in some combinations e.g. west/del/tun/go would remove the exits`
`into and out of the room in the given direction, then take you to the destination room.`

`This command never deletes rooms, but can create them in a simple fashion when needed.`

## Player

### Isn't There is an Easier Way?

As an everyday player it would be nice if I can use some sort of line editor instead of the default _desc ..._ from telnet / clients?

![Maintenance](https://raw.githubusercontent.com/Pinacolada64/NOW/master/NOWMU/NOW/world/buildmaps/5.Maintenance.png)

_Response_: Use of an inline editor requires the player learn more commands than simply sending the description in one single command. To access this, use the command and switch: `desc/edit` that Rulan has tested, instead of simply using `desc`.  Be careful not to enter `desc /edit` which will immediately set your description to the text: `/edit`, erasing any current description. There are no equal signs or quotes needed, however, there is a markup for colors, styles and whitespace that you should know if you want to add them.  As a builder level, there is more advanced markup that uses nested inline functions for scripting dynamic display.
<HR>

## Character

### What Happened When I Entered NOW...

I awoke from, I am not sure what was it something bad I ate, or an accident, my body seemingly non-moving but my mind pacing :ghost:.  Where was I grey clouds everywhere, moisture in the air, I could see a vial in front of my hands or was it just in reach. could this of caused me the trouble.  No the vial was full, on it were the words "Drink Me".  Alice in Wonderland, could this be it, its far too foggy to tell.  Nonetheless I had no strength to left in my body, was drinking the only option I had.

My sense of smell sniffed at the bottle. Yes, it had a faint familiar scent, but the words weren't coming to me.  I think I recalled something about bitter, always avoid bitter things --  nature's way of telling you it's poisonous.  A sip could do no harm, I was sure, so I moved what I could and seem to take the container and its contents and licked it.  Again there was a familiar taste: somewhat sweet, somewhat salty.  "No, that isn't bitter," I thought. This should be safe enough.  My body could do not much else, so I imbibed the contents.

At half-way through the vial I stopped, it's as if I had a full course meal as well as drink and now the conversations were starting.  "What are you? animal, vegetable, mineral..."  What an odd question to be asked, since I am thinking there is no way I could be the latter two.  "I am animal; can't you tell?" I answered my host.  "Oh really, well what kind of animal are you?"  I never thought of that. Was I anything in particular, could I be anything? What an infinite set of options I could use to answer....

I decided what my answer was, and slowly the fog began to disappear and my body began to lift.  The fog dissolved... well sort of, but I could feel vitality seem to return my body could finally could fully control my self and I felt a bit of energy surge at the moment.  I stood up and looked around, no mirrors, just clouds and voices but I felt I was now in my own body.

Nonetheless, the vial still appeared half-full, as if to remind me if I made a mistake I still had one more chance to correct it.

![Requirements](https://raw.githubusercontent.com/Pinacolada64/NOW/master/NOWMU/NOW/world/buildmaps/1.Requirements.png)

_Response_: Use of a potion to set the species is functional now - the potion exists and is usually found in The Grande Shoppe, but it's possible it can be summoned or delivered to you by NPC, or found waiting when you enter the entry room for NOW realm.  Much of the world interactions are going to be designed to be done by using objects, not commands, while commands will still be the mainstay of the Past realm.  Play by pose enables you to trigger command-like responses from the world and objects within it while expressing your story narrative with your own poses instead of relying on default or pre-made response messages.  These features are still in the planning stages and are slowly being implemented.  To isolate you from the changes taking place in the NOW sections, it is recommended that until development is complete, you use the command-based action paradigm in a safe area of the Past.