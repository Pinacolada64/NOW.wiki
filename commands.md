# World Commands for NOW

Since Evennia commands are MUX-inspired, we decided to extend their scheme in existing commands such as `SAY`, `WHO`, etc.  using options to the commands that are either a full name or a single letter. Other commands may be aliases for familiarity and easy of use - e.g. `WHO/Species` may be aliased as `WS`.  Fundamentally, most command extensions will be made to existing commands to allow using them in a different way.

> In addition Evennia using three different user-level commands, i.e. Wizards, Players and Character.  Customization will consider using a symbol preceding indicating the general user level of a command.

**Note**: At first consideration, I was for naming commands dependent on user level, function, and permission hierarchy, but commands self-classify in help categories already, and are not even visible if there is no permission given for the command.  Additionally, command name conflicts are handled contextually, so even that isn't an issue anymore like it is on FurryMuck.

## Command Standards

> * @ - Players commands start with @
> * ! - Wizards  with !

> Admin may begin with $ or & as determined on a later date and IC commands should have non-letter preceding.
> Of course, players may make their own alias, and server command aliases by their nature could be any of these but will be noted as capitalized commands even though they can be entered in lower case.

**Note:** Classifying commands by level of access turns out to be too simplistic, because commands can do different things depending on user permissions and locks on the objects that the user is trying to affect with the command.  Assigning commands to specific user permissions alone does not cover all aspects of the command spectrum.  Commands self-classify, and only appear to those meeting the minimum requirement level, even though other aspects of a particular command might not be accessible or permitted.

We can not say that `@about` is a builder command - so it should not be an "@" command, however as it exists currently, it is certainly an OOC command.  It could evolve to accept a parameter, such as `@about Tricuspa` -- but what if the information provided that way was partly IC? Then "@" command does not mean "builder" or "OOC" at all - it is why `@about` was changed to `about`, and `@tel`, `@teleport` was changed to `tel`, `tport`, `teleport`.  It turns out that teleporting around isn't strictly only for building; it can also be an IC action with resource requirements and cost.

In the case of `@help` and `help`, the first makes help entries and the second reads them -- but they could be combined into one that accepts switches such as `/add` or `/edit` that check permissions before processing the action.

Looking forward, the "@" command paradigm seems too focused on "one and only one use" for a command, which as a concept feels too antiquated to withstand continued development. "Non-letter preceding" commands are confusing: Did you mean +help sense, help +sense, +help sense, or +help +sense - the non-sense of MUSH commands extending commands so that globals are not confused with non-globals?  Since command name conflicts are handled in a much more intelligent way, "global" commands (those on player and character classes) have priority in context.

For example, `@ban` and `ban` could be combined without concern because the single command can be context-aware e.g. Are you a character in a room wanting to ban another character from it, or are you an Immortal or SUPERUSER floating in the nowhere wanting to ban someone entirely from the world?  Even two different versions of `ban` can use locks to minimise conflicts, giving builders the ability to construct commands named the same as administrative commands they don't even know exist, as long as there's context in the world.  It's the context for the command that is much more meaningful to people than the non-letter preceding the command name.

_Anyone else have thoughts on this aspect of developing command standards?_

* Character command - **TRY**  This is the heart of being able to try and do things in NOW.  There are also means to add flourish.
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