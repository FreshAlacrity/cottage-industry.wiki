Soon you will be able to get a written book in-game with these commands in a clickable format by using this command:  
`/function cottage_industry:op_command_book`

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