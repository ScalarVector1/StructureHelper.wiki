# Install the mod
To start using StructureHelper, you'll first need to install the library. you can do this through the in-game mod browser, or the releases section of this repository. You'll also need some way to spawn items into the game to properly use the mod, I would recommend [DragonLens](https://github.com/ScalarVector1/DragonLens).

# Build your structure
After installation you can enter any world and create your desired structure or structures in-game however you like. For more in-depth information and tips see [Building Tips](https://github.com/TotallyNotAScalie/StructureHelper/wiki/Building-Tips), [Null Tiles](https://github.com/TotallyNotAScalie/StructureHelper/wiki/Null-Tiles-and-Null-Walls), and [Tile Entities](https://github.com/TotallyNotAScalie/StructureHelper/wiki/Tile-Entities). If you wish to include chests in your structure, see [Chest Wand](https://github.com/TotallyNotAScalie/StructureHelper/wiki/Chest-Wand).

# Save your structure
Next, use your item-spawning method of choice to give yourself either a [Structure Wand](https://github.com/TotallyNotAScalie/StructureHelper/wiki/Structure-Wand) or [Multistructure Wand](https://github.com/TotallyNotAScalie/StructureHelper/wiki/Multistructure-Wand) and use it to save your structure. (see the respective pages for usage and more information about which is right for your application). 

# Retrieve your structure
After this, locate the generated file (It should be in C:/Users/USERNAME/MyGames/Terraria/tModLoader/SavedStructures by default) and copy or move it to your mod's source directory.

# Add a dependency to your mod
Next add this mod as a reference to your own, ~~either by virtue of including the DLL directly in your source folder or~~ using TModLoader's mod dependency system. You can find more information about this [here](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content).

_**(NOTE: Due to an unfortunate tModLoader bug, DLL refferences will not function at the moment. Once this is fixed they'll be back!)**_

# Generate your structure
Finally, call the appropriate generation method from ``StructureHelper.API.Generator`` for the file type you want to generate from, and pass the appropriate parameters. Every method here is documented in the code, and here:
- https://github.com/ScalarVector1/StructureHelper/wiki/Generator-(3.0)
- https://github.com/ScalarVector1/StructureHelper/wiki/MultiStructureGenerator-(3.0)