#  **Commands**
Type: **/swapi** to display the available commands
#
Args:


"o" is an optional argument

>
>argument is required:
>
>[arg] 
>
>argument is optional:
>
>[o: arg] 

#
## Create new world:

**/swapi create [world-name]** - opens up the gui for creating the world

world settings are described here: [World settings](https://github.com/Norbit4/SimpleWorldAPI/wiki/Settings "Click")

>ex:
>
>/swapi create lobby
#
## Teleport to world:

**/swapi tp [world-name] [o: x] [o: y] [o: z]** - teleport player to world
>ex:
>
>/swapi tp lobby - teleport player to world in default loc x: 0 y: 61 z: 0
>
>/swapi tp lobby 20 70 - teleport player to world in loc x: 20 y: 61 z: 70
>
>/swapi tp lobby 20 50 70 - teleport player to world in loc x: 20 y: 50 z: 70
#
## Clone world:

**/swapi clone [clone-world] [new-world] [o: temp]** - clone existed world

#
Normal clone:
>ex:
>
>/swapi clone lobby betterlobby 
>
#
Temporary clone:

>ex:
>
>/swapi clone lobby betterlobby true
>
#
[temp] - temporary world, this world will be deleted after restarting the server!

***(true/false) default:false***

more about world settings: [World settings](https://github.com/Norbit4/SimpleWorldAPI/wiki/Settings "Click")
#
## Load world:

**/swapi load [world-name]** - load world from files

>ex:
>
>/swapi load lobby
