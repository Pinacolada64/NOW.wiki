## Basic posing
* pose <pose text>
* pose's <pose text>

    Example:
      pose is standing by the wall, smiling.
       -> Those in the room will see:
      Tom is standing by the wall, smiling.

      pose's collar is turned up.
       -> Those in the room will see:
      Tom's collar is turned up.

    Describe an action being taken. The pose text will
    automatically begin with the character's name or a.k.a.

    Alternative aliases of this command are ":", ";", and "emote".

        In some cases, the pose should be flush with the posed name, as 's,
        for which the pose will have no separate between the name and the emote
        when the leading character is one of these: ' ’ , ; : . ? ! …

## Power posing
This form allows two things in one command by sending an interaction attempt and posing to others that you are doing so.
It poses AND triggers the ATTEMPT at the action. A success or fail message will follow.

This pose form uses two colons to separate the verb trigger command from the pose, so be careful when trying to do a normal pose with :: in it.

pose verb noun::pose

Examples:

        :go north::cartwheels off into the distance.
        :flip switch::swishes her tail, tripping the switch.
        :smash guitar::swings the guitar and smashes it against the lamppost.
        :light candle::squeezes the plush dragon, which belches out a quick flame to light the tall red candle.
        :search here::looks around for something out of place.
        :search Rulan::ruffles through Rulan's fur.
        :wear hat::puts on his favorite hat.
        :hide watch::tucks his pocket watch into his pocket.
        :sing::sings a haunting melody in a high timbre.

(When there is no noun supplied, the noun is understood to be your character.)

 Any verb, any noun - which makes power posing much more versatile than making a command for every verb that might ever be used. Saves you the trouble of writing a bunch of commands, huh."

### @verb: Setting object responses

Ahead of time, the owner of the object or anyone who controls it can set verb responses on an object with @verb, or check to see what its response is:

@verb object (lists verbs that have a message set on the object)
@verb object/verb (lists the message for a specific verb set on the object)
@verb object/verb=object's posed response to being verbed. (sets the posed response on the object when it is verbed.)

Examples:
* @verb guitar/smash=smashes into a thousand and two splinters.
* @verb candle/light='s flickering flame adds a soft wavering light to the room.
* @verb here/search=is searched and a secret door in the brick wall to the north is revealed!
* @verb me/search='s fur reveals nothing, but now it's mussed.

The verb and noun tell the parser what we want to do, and the pose tells others how we did it.

### Special verbs

Some verbs have additional effects after the object pose is made.

#### examine

Power posing yourself examining an will display the object's list of verb responses that have been set, to allow a player to know how to interact with it.

#### affect items in your inventory:

##### wear/remove

When an inventory item is worn, (worn) will be appended to its name in your inventory list.

        :wear hat::puts on his favorite hat.
        :remove hat::reverently removes his favorite hat.

##### hide/show 

When an inventory item is hidden, (hidden) will be appended to its name in your inventory list. Others will not see hidden items listed as being carried by you when they look at you.

        :hide watch::tucks his pocket watch into his pocket.
        :show watch::pulls his pocket watch from his striped vest pocket.

#### Endless verbs

You can set yourself and your objects and rooms to respond to any verb you can imagine.
Here is an actual list that a clever user has made:

tip, fluff, snuggle, bagel, pounce, tackle, grope, lick, molest, fondle, coffee, caffeinate, de-caffeinate, bribe, defenestrate, exsanguinate, mallet, bap, whap, slap, whallop, sting, polish, shark, unf, yiff, touche, petpetpet, hump, glom, glomp, salt, pepper, mustard, ketchup, mayonnaise, steak, sauce, stake, nibble, gnaw, chew, bite, chomp, blesse, curse, cheese, vinegar, spice, ranche, cucumber, pickle, carrot, celery, onion, devour, inverse, exverse, reverse, rewind, fast-forward, pause, stop, play, washe, soap, scrub, brushe, even, odd, spinz, butter, bribecheck, unblesse, smite, excommunicate, banishe, cuddle, fuzzle, behead, slaughter, maim, mutilate, hack, slashe, slice, julienne, mince, chop, cut, ordain, sanctifie, crown, pink, lime, lemon, juice, peanut-butter, spin, twirl, zip, paint, coat, bleache, seed, gets-drunk-and-passes-out-on, inebriate, scribble, draw, doodle, sketche, magic-marker, oil-paint, canvasse, Soylent-Green, translocate, transfigure, picture, shiver-at, sharpen-knives-in, sharpen-fangs-on, sharpen-claws-on, sharpen-talons-on, wing-wrap, wing-snuggle, wing-cuddle, wing-hug, wave, pop, explode, de-compresse, compresse, de-fragment, fragment, splinter, shred, tickle, fluffle, de-scale, skin, de-bone, de-organ, de-vein, brain-washe, brain-polishe, brain-replace, lobotomize, vasectomize, hysterctomize, ovarectomize, testeroctomize, neuter, spay, castrate, emasculate, defeminate, butter-and-cinnamon, yip, yerf, yipyipyip, @screw, @beat, @die, coldwetnose, shave, clip, cwnzor, tailmaul, correct, hipbump, splorflehug, kisse, DOOOOOOOOOM, munche, nosesmooche, bribelist, wind, honk, snug, poke, hugspam, kiss, tweed, fuzzlesnug, spork, skoosh, kerpouncehugglefuzzlesnug, scritche, intern, nosesmooch, goose, shine, skritch, buff, repair, maintain, fix, pat, patpat, petpet, nuzzle, masticate, burn, incinerate, shock, boilerwarm, prod, assimilate, mechanize, tear, saber, cattleprod, tea, pancake, entropy, notaponyhug, battery, bellyrub, gyrate, bounce, sniperfluff, cyclonicfluff, broomattack, karma, popoi, morehumanthanhuman, dragonoix, spoink, finalcountdown, aol, compaq, apple, discombobulate, wingerize, vixen, tankvixen, nakedvixen, wingervixen, rearrange, atomize, ker-fluff, deathfluff, turbohyperfluffofdeath, gray, wolfcat, demote, @toad, peanus, format, reinstall, fdisk, medicate, coma, zonk, zoink, deltasave, fullsave, pneumonoultramicroscopicsilicovolcanoconeosis, nonglobalhug, euthanize, degauss, fold, package, post, UUEncode, PGPencrypt, dimlove, kill-9, frag, gib, respawn, Life3, slurplick, squeak, ker*SQUIDGE*, hoard, scritch, low4, hi4, low5, hi5, low3, hi3, feel, sense, hear, taste, brownie, cheesecake, brain, pinch, jiggle, neeble, bunny, mouse, rat, toon, mink, minq, minque, shug, bride, groom, warmwetnose, warmdrynose, colddrynose, @squidge, @kersquidge, nose, whuffle, whickernose, nudge, horse-kick, trample, skwik, gropefondlemolest, nosebeep, spank, dnl, cinnamon, pie, waxe, schnuzzle, squeek, wibble, wobble, woggle, wogglebug, burp, drie, towel, winghug, rattle, sbh, sbp, reformat, accuse, cook, stir, baste, roast, bake, frie, boil, broil, barbecue, swirl, grind, puree, serve, dust, love, hate, like, dislike, flush, flushe, coldnose, ook, ookook, ookookook, ookeekeekook, eekeek, asplode, demon, dragon, gryphon, horse, fox, wolf, cat, pi, goof, anvil, rotate, shake, reboot, high-five, high-four, high-three, low-five, low-four, low-three, enema, everything, nothing, something, anything, @armageddon, @ragnarok, raep, rib, @chown, pwn, pwnz, @PWN, @pwnz, eviscerate, gut, adore, admire, study, french, pimp, flip, tempt, spoon, worship, resurrect, earrub, weigh, bend, unbend, hold, squeeze, touch, oogle, check, Smack, pouncetacklehuggle, corrupt, flea, ubermegahyperfluff, maul, uberspin, raspberry, j*ggle, cookie, make, Cyrll, bench, zerbert, jiggleh, jello, purify, purifie, @cake, @pie, cake, polishe, ping, noodle, grak, flay, fillet, upgrade, downgrade, pocket, massage, rubrub, rubrubrub, wiggle, shoo, @asplode, @asplodie, @asplodifie, @asplodify, asplodifie, asplodify, asplodie, probe, Clinton, Lewinsky, Bobbitize, bajr, badger, goodger, Michael_Jacksonize, @cheese, @cheddar, @mozzarella, @parmesan, @brie, @camembert, @pepperjack, @cream-cheese, @meunster, @limbergher, jellicle, cheesemink, inhale, plushify, briecheck, minkerbliss, raise, freeze, pay, fish, fishe, otterize, fork, foon, bacon, verb, hug, inspect, mare, milk, remix, restock, return, yiif, swipe, use, egg, tomato, roo, menu, oyster, steal, turkey, garlic, clove, cilantro, derp, herp, tentacle, hentai, tentacle-hentai, wubba, brie, marker, crayon, SUPERULTRAMEGAHYPERGIGAMAXIFLUFF!, cheesebunny, cheesebunnymink, bunnymink, kangonny, skunk, unicorn, alicorn, preen, banana, shrink, tug, squirrel, skwerl, skwerlie, skwerlify, sqrl, quack, doublemink, doubleminq, aziz, ponify, pnut, troll, bat, fennec, deer, pwny, otter, wah, xnor, snow, skwrl, bear, cobra, @beer, @fish, snowkat, ocelot, hawk, pine