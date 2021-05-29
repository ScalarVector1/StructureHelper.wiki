## What can I build with?

Pretty much anything! The only known exception to this is items placed into item frames or on mannequins and (currently) chests. Structures with these will generate with them empty/naked. There are future plans for a system to define a set of rules to generate chests, you can find more information about it [here](https://github.com/TotallyNotAScalie/StructureHelper/issues/4).

## What should I watch out for?

* huge structures, as these can take up a large amount of space on your disc, or even cause the game to run out of memory when generated/saved. Consider splitting up your structure into smaller parts or using a multistructure for somthing like procedural generation.

* liquid being held by null tiles, as it will fall/disperse according to whatever is put in place of the null tiles. This wont cause the game to die but can cause unwanted generation

* large amounts of tile entities with lots of data, as these can inflate file size quickly.

## Tips and Tricks

* You can create "ramps" with null tiles to create an illusion of smooth terrain near the edges of a structure, like this:
![](https://imgur.com/OnEXwuf)

* You can outline an area filled with both null walls and null tiles with only null tiles to ensure no walls stick out of the ground if it generates solid.

* Don't be afraid to use paint, actuators, wire, or liquid! all of these are preserved in your structure file.

* Make sure to double-check your structure for any potential progression-breaking tiles, such as hellforges, mythril anvils, or modded crafting benches.