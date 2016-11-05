Settings on your character allow you to control how some commands work for you. Here are the first settings implemented on NOW and how to use them:

`set/<option> <setting name>`

Options are **/on**, **/off**, **/toggle**, and **/list**

By default, the **set** command will list all settings that have been applied.
Using no option will act the same as the **/list** option.

If your client allows, clicking the option will toggle it.

## Summary Chart

Setting                | Default |Note             | Function   
-----------------------|:--------:|----|:----------:
lead others    |  on | Useful to turn off to avoid unwanted followers| follow
follow others  |  on | Useful to turn off to avoid unwanted following| follow
look notify    |  on | Useful to turn off to avoid unwanted notices| look
look arrive    |  on | Look at room on arrival (instead of brief view) | look
see commands   | off | Useful if you want to see what others are typing| commands
broadcast commands | off | Useful if you want others to see what you're typing| commands

### Lead/Follow

To toggle following another character, use the command: 

`set/toggle follow others`


To toggle following another character, use the command: 

`set/toggle lead others`

### Look notify
`set/toggle look notify`

### Help Mode
Those folks starting NOW might want to have the helpmode activated when first getting accustomed to operating a character.  When other characters are in the same room as you, if they perform an action that you can see, you will see what actual command they typed to create the effect which follow in Parenthesis 

The message seen is: `Amber toggles passenger ventilation fan on Monorail 192.`

`(Amber) operate/toggle passenger ventilation fan` tells you who typed what.

Amber typed `operate/toggle passenger ventilation fan`

To be able to send what commands you are typing, use the command: `set/on broadcast commands`

To be able to see what commands others are typing, use the command: `set/on see commands`
