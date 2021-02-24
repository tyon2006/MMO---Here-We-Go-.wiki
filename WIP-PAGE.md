# How to Use Ruins to Generate Clean Structures
This will be a guide on how to use Ruins, tricks on how to produce advanced effects, and other general tools needed by the MMO - Let's Go! modpack team. This is **not** an official guide from the Ruins mod makers. It is an unofficial document made from observations, experimentation, and other documentation for use by MMO - Let's Go! If you find this guide useful, however, that's great!

## Ruin-Making 101
A quick-and-dirty guide to using Ruins to parse a config file by reading an in-world structure can be found in this video by AtomicStryker, the mod's current maintainer.

https://www.youtube.com/watch?v=E9cNolY_LsQ

For those who are more lexically-oriented, the content of the video will be more or less reproduced below.

1. Choose your base plate material. 

The layer of blocks which designates the X and Z dimensions of the ruin is referred to as the base plate. A ruin's base plate can be made from any block, but the chosen block will be excluded from the template when parsed. This means you should generally only choose a block which will not be used in the finished ruin. Your base plate, when laid, should be rectangular in shape so as to give you clearer visualization of the area a ruin will affect when spawned. If the base plate is not rectangular, the template parser will complete the template file with a rectangular shape when the command completes.

2. Build your ruin. 

On top of the base plate, build whatever you like! You can use any modded blocks, place spawners, and even place blocks with NBT data (more on how to use these later). All blocks that will be saved in the ruin's template file must be connected. You can use more blocks of the same kind as your base plate to connect detached parts of the structure in any way that you like; these extra base plate material blocks will be made into air in the template. Once you're done building you're ruin, you'll be ready to parse it.

3. Use the **/parseruin** command to make your template!

Simply type **/parseruin** and the name of your new structure to save it as a template! Then, to complete the process, break any block in the base plate at the lowest point of the structure. Congratulations, you have created a raw ruin template file! Remember, any blocks in the entire structure that were made from the base plate's material will not be included in the final ruin.

We'll talk about advanced techniques in the **Refining Ruins** section.

### Commands
**/parseruin**

**Syntax:**
/parseruin [desired_file_name]

After entering this command, break any block in the desired structure's base plate and the template parser will scan all contiguous blocks in the structure attached to the plate and generate a template configuration file with X and Z dimensions spanning the length and width of the base plate, and Y dimension extending upward until no further non-air contiguous blocks are found. The Y-layer on which the initial base plate is laid will not be included in the template. 

_Notes:_ breaking a block after this command is used will cause the broken block to be immediately replaced as the template file is parsed. This command can be triggered by breaking the block in both Creative (1) and Survival (0) game modes, but it is recommended to do so in Creative.

You must break a block at the lowest level of any included base plate material to generate the template file correctly.

If you parse a ruin using the same file name as a template already present in the _templateparser_ folder, the old configuration will be completely overwritten by the newly parsed ruin template file.

By default, the base plate material and any air blocks found within the scanned zone will be set to Rule 0 in the template and spawn as air when the ruin is generated.

**/testruin**

**Syntax:**
/testruin [desired_file_name] [OPT: rotation 0|1|2|3]

When you enter this command, the ruin found in the entered template filename will be spawned centered on your player location in-world. You may specify a rotation value, entered as an integer argument in the command (signified with an Integer value 0 to 3) to spawn a rotated version of the ruin, where 0 is the default orientation and the consecutive numbers turn the ruin clockwise in 90-degree increments. Doing so will automatically reorient any blocks in the ruin which use the stair meta-ID system for determining alternate orientations. Otherwise, blocks will remain in their previous orientations, simply juxtaposed to a new relative, rotated position in the ruin.

_Notes:_ after using the **/parseruin** command to create a template, you may then immediately use the **/testruin** command with no additional arguments to spawn the saved ruin once. Thereafter, any further uses of **/parseruin** require the input of the desired ruin's file name.

You can only call a ruin to be tested if the file resides in the _templateparser_ folder, located in config/ruins_config. Thus, any ruins configuration you are actively working on should be kept in this folder until it is complete and ready to be assigned to another folder.

### Reading the Config
With much praise to the Ruins modding team, the config files for individual ruins is incredibly legible, and doesn't bear much explaining. Much of what you see here is just an iteration of the information the config file itself will already give you, with clarifications where necessary. 

**requiredMods=**
Criterion expression specifying mods (by ID) required to load the template. This string may include plus (signifying AND), minus (signifying AND NOT), comma (signifying OR), and parentheses (for pairing expressions). all required mods listed must be present; no prohibited mods may be.



likelihood this template will be chosen relative to all others
e.g., a weight=6 template is chosen 3X as often as one with weight=2
**weight=1**

list of dimensions in which this template may spawn, even if generic
one or more dimension names, separated by commas (blank = all)
**dimensionsToSpawnIn=**

list of other biomes in which this template may spawn
biome corresponding to directory is always assumed, listed or not
generic templates should leave this list empty
**biomesToSpawnIn=**

criterion expression specifying types of biome where template spawns
this is in addition to those explicitly listed as biomesToSpawnIn
generic templates should leave this list empty
**biomeTypesToSpawnIn=**

list of biomes in which this template may not spawn
takes precedence over biomeTypesToSpawnIn, but NOT biomesToSpawnIn
should be empty if biomeTypesToSpawnIn is empty
**biomesToNotSpawnIn=**

depth template is pushed down into the surface when built
offset is min/max range of random additional bury depth
**embed_into_distance=0**
**random_height_offset=0,0**

whitelist/blacklist of block types on which template may be built
specify one, not both; leave the other empty (both empty = allow all)
**acceptable_target_blocks=**
**unacceptable_target_blocks=flowing_water,water,flowing_lava,lava**

size of template (#layers, #rows per layer, #blocks per row)
**dimensions=2,1,1**

#max number of missing blocks allowed in surface beneath template
**allowable_overhang=0**

depth/height limit affected by terrain leveling
also maximum bumpiness tolerated in surface beneath template
**max_leveling=2**

padding applied to all sides of template horizontal footprint
expands area affected by terrain leveling (-1 = no leveling)
**leveling_buffer=0**

do not rotate template randomly when built (1 = no rotation)
**preventRotation=0**

treat water/lava blocks as air and protect them from rule0 (1 = yes)
**preserve_water=0**
**preserve_lava=0**

minimum distance this template must have from instances of itself
**uniqueMinDistance=0**

min/max distances this template can be from world spawn (0 = no limit)
only applies to overworld--i.e., dimension 0
**spawnMinDistance=0**
**spawnMaxDistance=0**

other template built nearby whenever this one is
syntax: <name>;<relativeX>;<maxYdifference>;<relativeZ>[;<chance>]
may be used more than once to specify multiple neighbors
**adjoining_template=**

## Refining Ruins

### Command Blocks in Ruins

**RUINSTRIGGER**
