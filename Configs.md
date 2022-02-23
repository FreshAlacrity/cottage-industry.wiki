To keep things familiar, Cottage Industry makes minimal config changes to the included mods. This page is a list of the changes that have been made - we'll try to keep it complete and up-to-date but if you notice something missing, [[let me know!|Contact-Information]] See also [[Design Goals and Principles]] if you're curious about other design decisions made for the pack.

## Hexerei
* Not an official config option, but we've added Create's Tree Fertilizer and Supplementaries' Wild Flax as possible Herb Jar contents using the built-in 'herbs' tag

## Waystones
* Using Waystones within a dimension is set to free in this pack; it does however cost exp to bring along leashed entities and to cross between dimensions still. It's also possible for players to break waystones, make global waystones, use the inventory button to go to the nearest waystone, and every village should generate with a waystone in a central location.

## Falling Through
* You can also fall from the End to the Overworld and from the Overworld to the Nether if you can get through the bedrock - it's also possible to go up from the Nether to the Overworld if you can get onto the roof (these are defaults for Falling Through)
* Ideally, getting above the build limit height in the overworld will also transport the player to the End - the configs are set up for this already but it's [not currently working (as of 2/17/22)](https://github.com/FreshAlacrity/cottage-industry/issues/46)

## Xaero's Minimap and Xaero's Worldmap
* Minimap is visible by default
* Xaero's map mods include a feature where it'll make a popup when the game starts if there are new versions of the mods available; this is turned off for the pack so it's not popping up before there's a release for the whole pack available. You can enable the popups again by changing updateNotification from false to true and ignoreUpdate from 1000000 to 0 in the config files.

## Water Strainer
* Drop tables for both varieties of water strainer have been changed; new things have been added and dead fish have been removed.

## Asteroid Dimension
* The asteroid dimension and its biomes have been added to several disallow lists in various mods to prevent dungeons, urns, and other things showing up there
  * Details are available [in the readme for that datapack](https://github.com/FreshAlacrity/asteroid-dimension).

## Quark
* Natural generation of Shiba mobs and vanilla mob variants is turned off
