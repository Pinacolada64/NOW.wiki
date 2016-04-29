**Say** differs from [[Pose]] in that NPCs are listening to what is said, but might not respond to what is posed.
### Out-of-character
Out-of-character speech does not make use of say verbs, however NPC's also listen to [[Spoof]] and **Say/ooc** text.  
### Custom say verb
Ten slots, 0–9 are available to define your own say verbs. 
#### Set your own verbs
 Here is an example of how to set them:

`say/verb 0=yaps`

`say/verb 1=yips`

Up to verb 9
#### Using the verbs you set
`say/1 I'm yappy!` speaks `Amber yaps, "I'm yappy!"`
### Custom say quote
You can set your quote pair, also. If you choose non-ascii quotes, they may be substituted for ascii for people who can not view your particular encoding. If only given a single character, **say** will use the same glyph at each end.

`say/quote «»` or `say/quote '`

### Making an alias for your says
If you set slot 2's verb and want to access it with an easy-to-remember command:

`say/verb 2=grumps` then `alias grump=say/2` then `grump Bah!` speaks `Scrooge McDuck grumps, "Bah!"`

### Choose/change default
Default says will use slot 0's verb unless you choose to default to another one:

`say/5/default That's right!` speaks `Daisy quacks, "That's right!"` and sets slot 5's verb as the new default for future says.

### Pose then say.
For one-time verbs, use `say/pose folds her arms=I don't believe it!` which sends `Ms. Pacman folds her arms and says, "I don't believe it!"`

You can mix this with any of your say verb slots, such as `say/pose/4 throws a tantrum=Nooo!` which sends `Andromeda throws a tantrum and growls, "Nooo!"`

An NPC only hears "Nooo!", so you can liven your character's interaction with NPCs by using **say/pose**s. 

### Single use verb
For one-time verbs, use `say/verb stammers=G-g-g-ghosts?!` which speaks `Ms. Pacman stammers, "G-g-g-ghosts?!"`

## More features!
Phase 1 of Say command is complete. The current feature list above is phase 2 - in progress, and is intended to be a foundation for expressive speech in a consistent and simple format.

Additional features for phase 3 development might be added, such as splits, filters, queries, mumble, and lingo.  Other features old and new will be considered later in development, so feel free to suggest ideas that you think might actually be used.