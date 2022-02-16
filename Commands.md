Soon you will be able to get a written book in-game with these commands in a clickable format by using this command:  
`/function cottage_industry:op_command_book`

# OP Commands
You will need OP to use these commands. OP can be given on a server by typing op <username> from the server console or by enabling cheats in singleplayer (enabled by default if the world is set to Creative).

## Commands for [Chunky Pregenerator](https://www.curseforge.com/minecraft/mc-mods/chunky-pregenerator-forge)
```
/chunky start Starts a new chunk generation task
/chunky pause Pauses the current chunk generation tasks, and saves progress
/chunky continue Continues running current or saved chunk generation tasks
/chunky cancel Stops the current chunk generation tasks, and cancels progress
/chunky world <world> Sets the currently selected world
/chunky worldborder Automatically sets the center and radius based on the currently selected world
/chunky center <x> <z> Sets the current center block location
/chunky spawn Set the center to the spawn point
/chunky radius <radius> Sets the current radius
/chunky corners <x1> <z1> <x2> <z2> Set by corner coordinates
/chunky shape <shape> Set the shape to generate
/chunky pattern <pattern> Set the generation pattern
/chunky silent Toggle displaying update messages
/chunky quiet <interval> Set the quiet interval in seconds for update messages
```

## Creative Mode/Building
`/function cottage_industry:creative_mode_inventory_cleanup`  
Clears the inventory then gives the player an OP command book and Create Wrench and equips Create Goggles in the head slot
(Later I'd like to figure out how to store the cleared inventory and have a second command to get it back)

`/ftbquests editing_mode`  
Turns on editing mode for FTQ Quests

## Boss Bar Pomodoro
Start a pomodoro unit: `/function pom:start`

## Bongo Commands
(#todo)

## Handy Individual Gamerules
```
/gamerule sendCommandFeedback true
/gamerule sendCommandFeedback false
/gamerule mobGriefing false
```

## Gamerule Groups
### House Rules
```
/function cottage_industry:setup/house_rules
# includes:
/gamerule disableRaids true
/gamerule doPatrolSpawning false
/gamerule doTraderSpawning false
/gamerule doLimitedCrafting false
/gamerule playersSleepingPercentage 1
/gamerule disableElytraMovementCheck true
```
### Stone & Skyblock Rules
```
/function cottage_industry:setup/stone_and_sky_rules
# includes:
/gamerule doInsomnia false
/gamerule doLimitedCrafting false
/gamerule doMobSpawning false
/gamerule keepInventory true
```
### Showcase Rules (for creative mode)
```
/function cottage_industry:setup/showcase_rules
# includes:
/weather clear
/gamerule doDaylightCycle false
/gamerule doWeatherCycle false
/gamerule doMobSpawning false
```
### Showcase Undo
```
/function cottage_industry:setup/showcase_undo
# includes:
/gamerule doDaylightCycle true
/gamerule doWeatherCycle true
/gamerule doMobSpawning true
```

## Development & Debug
`/data get entity @s SelectedItem`  
(#todo include command to kill all the common hostile types here)

## Spark Profiler Commands
`/spark tickmonitoring`