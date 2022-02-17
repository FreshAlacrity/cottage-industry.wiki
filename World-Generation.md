# Overworld
## Terralith
Terralith can make it difficult to find vanilla biomes, so it helps to check out the world in advance and make sure there are suitable swamps and jungles nearby. Terralith can also [interfere with Stronghold spawning](https://github.com/FreshAlacrity/cottage-industry/issues/47) due to how Minecraft is handling that in the base code (it's not something they can fix but hopefully will be working again in future versions of Minecraft). If you don't wish to double-check those things for yourself, the easiest way to make sure your worlds will have these features is using a datapack version of Terralith with a seed from the list below. Just be sure to delete the mod version of Terralith from your mods folder when using the datapack!  
**Note:** The seed from /seed is INCORRECT; with Terralith you need to use the seed found in overworld.json, or, more conveniently, the number found in the name of the zipped datapack file. (There may not be a good way to get the seed used in the mod version - if you find one please let me know!)
Seed ideas from the [Curated Seeds List for Terralith](https://seedfix.stardustlabs.net/seeds/)
* [spawns you in a massive canyon full of blooming biomes](https://seedfix.stardustlabs.net/seeds/3480508649305364)
* [five villages and beautiful mountains near spawn](https://seedfix.stardustlabs.net/seeds/-2823420731214867186)

## Quark
Quark adds new stone types, corundum crystals, colorful trees, rings of flowers with treasure in the middle, and more! Quark dungeons do spawn in the overworld in this pack (including megadungeons, which can be found using the /locate command as usual even with Terralith installed). Quark also adds Monster Boxes and these have been included in the pack, to add a little danger to spelunking when mob spawning is turned off - they work similar to spawners in that you need to get close for the mobs to spawn, but will only spawn a limited number of mobs and then disappear.
Also may be included but haven't been spotted yet: Glimmering Weald biome, permafrost

## Supplementaries
Supplementaries adds wild flax, urns, and cute little way-signs that point the way to nearby landmarks (like Villages)

## Waystones
Waystones can be found dotted around the world; the most reliable (but not guaranteed) place to find them is in villages. Activating these will allow you to fast-travel to other activated Waystones!

# Nether
## [Amplified Nether](https://www.curseforge.com/minecraft/mc-mods/amplified-nether)
3d nether biomes and a taller ceiling for an epic feel to the Nether

## Quark
Adds obsidian spikes which can hide a Blaze Spawner inside (look for the Blaze Lantern)

## Tinker's Construct
Adds Ichor Crystal geodes (the ones I found were near the Nether roof)

# End
## [Fokastudio's Ender Expansion](https://www.planetminecraft.com/data-pack/fokastudio-s-ender-expansion/)
adds many new striking and colorful biomes to the End - recently updated to FokaStudio's Ender Expansion v1.2a!

## Quark
Adds large Myalite deposits and dungeons
Also may be included but haven't been spotted yet: Spiral Spires

# Setting Up
## Chunky Pregenerator
* See [[Commands]] for how to use Chunky Pregenerator to generate chunks when you start a new world, so you don't get lag from chunks generating when exploring later on!
## Servers
* Create a singleplayer world with Terralith/Amplified Nether and any other datapacks you are using. Make sure you add the datapacks using the datapack button or place them in `global_packs/required_data` so that they load in when the world generation is happening.
* As soon as you load the overworld, leave the game.
* On your server, delete the world, the_nether, and the_end folders.
* Find the folder of the entire singleplayer world (it is the folder that contains the region folder).
* Rename that folder to world, and move it to your server.
(Instructions from the Stardust Labs Discord Server <3)