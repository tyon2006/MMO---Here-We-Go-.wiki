[How to Use Ruins to Generate Clean Structures](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#how-to-use-ruins-to-generate-clean-structures)
* [Ruin-Making 101](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#ruin-making-101)
* [Commands](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#commands)
* [Reading the Config](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#reading-the-config)

[Refining Ruins](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#refining-ruins)
* [Command Blocks in Ruins](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#command-blocks-in-ruins)
* [Clean Ruin Embedding](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#clean-ruin-embedding)
* [Custom Treasure Chests](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#custom-treasure-chests)
* [Creating Multi-Structure Ruins](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#creating-multi-structure-ruins)
* [Randomizing Facing-Sensitive Ruins](https://github.com/tyon2006/MMO---Here-We-Go-/wiki/Ruins-Guide#randomizing-facing-sensitive-ruins)


Bookmark: 

https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#hr

https://docs.github.com/en/github/writing-on-github

***

# How to Use Ruins to Generate Clean Structures
This will be a guide on how to use Ruins, tricks on how to produce advanced effects, and other general tools needed by the MMO - Let's Go! modpack team. This is **not** an official guide from the Ruins mod makers. It is an unofficial document made from observations, experimentation, and other documentation for use by MMO - Let's Go! If you find this guide useful, however, that's great!

## Ruin-Making 101
A quick-and-dirty guide to using Ruins to parse a config file by reading an in-world structure can be found in this video by AtomicStryker, the mod's current maintainer.

https://www.youtube.com/watch?v=E9cNolY_LsQ

For those who are more lexically-oriented, the content of the video will be more or less reproduced below.

1. Choose your base plate material. 

The layer of blocks which designates the X and Z dimensions of the ruin is referred to as the base plate. A ruin's base plate can be made from any block, but the chosen block will be excluded from the template when parsed. This means you should generally only choose a block which will not be used in the finished ruin. Your base plate, when laid, should be rectangular in shape so as to give you clearer visualization of the area a ruin will affect when spawned. If the base plate is not rectangular, the template parser will complete the template file with a rectangular shape using the widest X and Y lengths of the structure when the command completes.

2. Build your ruin. 

On top of the base plate, build whatever you like! You can use any modded blocks, place spawners, and even place blocks with NBT data (more on how to use these later). All blocks that will be saved in the ruin's template file must be connected. You can use more blocks of the same kind as your base plate to connect detached parts of the structure in any way that you like; these extra base plate material blocks will be made into air in the template. Once you're done building your ruin, you'll be ready to parse it.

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

By default, the base plate material and any air blocks found within the scanned zone above the base plate will be set to Rule 0 in the template and spawn as air when the ruin is generated.

**/testruin**

**Syntax:**
/testruin [desired_file_name] [OPT: rotation 0|1|2|3]

When you enter this command, the ruin found in the entered template filename will be spawned centered on your player location in-world. You may specify a rotation value, entered as an integer argument in the command (signified with an Integer value 0 to 3) to spawn a rotated version of the ruin, where 0 is the default orientation and the consecutive numbers turn the ruin clockwise in 90-degree increments. Doing so will automatically reorient any blocks in the ruin which use the stair meta-ID system for determining alternate orientations. Otherwise, blocks will remain in their previous orientations, simply juxtaposed to a new relative, rotated position in the ruin.

_Notes:_ after using the **/parseruin** command to create a template, you may then immediately use the **/testruin** command with no additional arguments to spawn the saved ruin once. Thereafter, any further uses of **/parseruin** require the input of the desired ruin's file name.

You can only call a ruin to be tested if the file resides in the _templateparser_ folder, located in config/ruins_config. Thus, any ruins configuration you are actively working on should be kept in this folder until it is complete and ready to be assigned to another folder.

### Reading the Config
With much praise to the Ruins modding team, the config files for individual ruins is incredibly legible, and doesn't bear much explaining. Much of what you see here is just an iteration of the information the config file itself will already give you, with clarifications where necessary. 

**requiredMods=**

Default: [blank]

Criterion expression specifying mods (by ID) required to load the template. This string may include plus (+ signifying AND), minus (- signifying AND NOT, which prohibits a mod), comma (, signifying OR), and parentheses ( () for pairing expressions). All required mods listed must be present; no prohibited mods may be.

Mods in this expression are called by their mod ID. If you are unsure of what a desired mod's ID is, you may find it in the modInfo file located in the primary directory of a mod's .jar file. Simply view the .jar file in a file compression/extraction program such as 7Zip, extract a copy of the modInfo file, and view it in a text editor such as Notepad or Notepad++.

**weight=**

Default: 1

Weight, like in most cases, represents the likelihood this template will be chosen relative to all other templates qualified to spawn in a given set of conditions. When a ruin is called to spawn, Ruins will collect all ruins available for spawning in the selected location (according to filters such as biome and dimension), tally their weights, and then select from that weighted list. The higher a ruin's weight, the more likely it is to be chosen.

**dimensionsToSpawnIn=**

Default: [blank]

A list of dimensions in which this template may spawn. This configuration is obeyed even if the template file is stored in the _generic_ folder. This may consist of a list of none, one, or more dimension names separated by commas. If no dimension is specified, the ruin is eligible to spawn in any dimension.

Dimensions in this list are called by name, not dimension ID number. It can be tricky to acquire the names of dimensions. A list of the dimensions used in MMO - Let's Go! is provided below.

- overworld (ID 0)
- the_end (ID 1)
- the_nether (ID -1)
- EREBUS (ID 66)
- midnight (ID -66)
- the_aether (ID 3)

**biomesToSpawnIn=**

Default: [blank]

An explicit whitelist of biomes in which this template may spawn, separated by commas. The biome corresponding to the directory in which a template file is stored is always assumed to be included in this string, whether listed or not. Generic templates (those stored in the _generic_ directory) should leave this list empty. If this list is left blank, the ruin will be eligible to spawn in only the biome in whose directory it is stored (if specified) or it will be eligible to spawn in all biomes (if stored in the _generic_ directory).

Biomes in this list are called by internal name, not by ID number nor localized name. Fortunately, Ruins automatically generates an empty directory for all registered biomes, named with the internal name of the registered biome, making these easy to acquire.

**biomeTypesToSpawnIn=**

Default: [blank]

A criterion expression specifying biomes where the template may spawn by TYPE. This list is used in addition to those explicitly listed under **biomesToSpawnIn**. Generic templates should leave this list empty. If this list is left empty, the ruin will be eligible to spawn in accordance with the same parameters as noted under **biomesToSpawnIn**.

Biome TYPES are loosely-associated categories under which all biomes are catalogued. They are usually determined by Minecraft's base code. A list of biome types used by MMO - Let's Go! is given below.

- forest
- wasteland
- cold
- dead
- hot
- mountain
- coniferous
- mesa
- savanna
- rare
- plains
- end
- mushroom
- snowy
- nether
- void
- wet
- dry
- swamp
- lush
- water
- dense
- spooky
- magical
- ocean
- sparse
- beach
- sandy
- hills
- river
- jungle

**biomesToNotSpawnIn=**

Default: [blank]

An explicit blacklist of biomes in which this template may not spawn. This list takes precedence over **biomeTypesToSpawnIn**, but _not_ over **biomesToSpawnIn**, so use _either_ the whitelist (**biomesToSpawnIn**) or the blacklist (**biomesToNotSpawnIn**) method, not both. This entry should also be empty if **biomeTypesToSpawnIn** is empty.

Like **biomesToSpawnIn**, this entry uses biomes by internal name. See **biomesToSpawnIn** for details on finding these.

**embed_into_distance=**

Default: 0

The depth which template is pushed down into the surface when spawned. This embedding is relative to the Y-height at which the structure would have otherwise spawned. Used in clever combination with the preserve blocks rule, you can create dungeons embedded deep below the surface. This is an inverted value Integer; negative values will yield a shift in the positive Y direction (up). Positive values will yield a shift in the negative Y direction (down).

If your ruin has a "grass layer" and/or dirt layers, you will likely want to set this number equal to 1 plus the number of layers below the grass layer.

**random_height_offset=**

Default: 0,0

Random height offset is an Integer pair, separated by a comma that designates the min and max range of randomized additional embed depth on the Y axis. This is a modifier to the value of **embed_into_distance** randomly selected within the range and added during ruin generation. This applies individually for each ruin of the type spawned.

**acceptable_target_blocks=**

Default: [blank]

An explicit whitelist of block types on which the template may be spawned separated by commas. This list uses unlocalized names, including the mod ID, except for base Minecraft blocks, which may omit the mod ID (minecraft:stone for instance can be called instead stone). Metadata is specified in the normal format as well. Omitting a metadata value will flag all blocks of the listed name for inclusion on the list.

**unacceptable_target_blocks=**

Default: flowing_water,water,flowing_lava,lava

An explicit whitelist of block types on which the template may be spawned separated by commas. This list uses unlocalized names, including the mod ID, except for base Minecraft blocks, which may omit the mod ID (minecraft:stone for instance can be called instead stone).
Metadata is specified in the normal format as well. Omitting a metadata value will flag all blocks of the listed name for inclusion on the list.

Note: you may only specify one list type between **acceptable_target_blocks** and **unacceptable_target_block**, not both. Whichever you use, leave the other empty. If both entries are empty, the ruin will be eligible to spawn on any block.

**dimensions=**

Default: [derived from parsed ruin]

The over all size of template ruin. The values, in order, represent the number of layers (Y-axis), the number of rows per layer (X-axis), and the number of columns, or blocks per row (Z-axis). You will not generally need to change this value if you are parsing your ruins with the minimum-sized base plate possible (see **Refining Ruins** for details).

**allowable_overhang=**

Default: 0

The maximum number of missing (air) blocks allowed in surface beneath the template's prospective spawn location. This value helps reduce the chances of having a ruin spawn in an otherwise invalid location (such as having a dungeon spawn on top of a tree) by setting a hard limit to how much "foundation" can be missing under a ruin. When spawning, if a ruin is selected and the spawn site fails this check, it will be discarded and attempt with a different ruin. If the site is not eligible for any qualified ruin, no ruin is generated. In general, a ruin by default will only spawn in a place where there is ground under the entirety of the structure.

Setting this value to -1 disables this check.

**max_leveling=**

Default: 2

The depth/height limit affected by the terrain leveling feature. Doubles as the maximum bumpiness tolerated in surface beneath template.

The terrain leveling feature seeks to smooth out the ground around a ruin to improve accessibility and give the ruin flush terrain with its spawn height. This number indicates the depth and max height at which this leveling takes place relative to the ruin's bottom-most layer. _This flattening is done relative to the base plate's dimensions, not the ruin's actual dimensions which means it always results in a rectangular divot around the ruin if left active._

Setting this value to 0 disables this feature.

_Note:_ it is advised you disable this feature when attempting to generate a clean ruin that blends with the terrain effectively. See **Refining Ruins** for more details.

**leveling_buffer=**

Default: 0

This number indicates as the width out to which the flattening implemented by **max_leveling** occurs. _This occurs in a radius relative to the base plate dimensions of the ruin, regardless of the ruin's actual dimensions which means it always results in a rectangular divot around the ruin if left active._

Setting this value to -1 disables this feature.

_Note:_ it is advised you disable this feature when attempting to generate a clean ruin that blends with the terrain effectively. See **Refining Ruins** for more details.

**preventRotation=**

Default: 0

By default, Ruins will attempt to randomly rotate any ruin spawned to improve variation of templates. This entry is a boolean toggle to disable rotating the template randomly when spawned, when set to a value of 1.

Some structures may be composed of blocks that cannot effectively be rotated with this method, as only blocks that use the standard stair orientation metadata set will rotate correctly with this randomization. In these cases, it is advised to create four separate versions of the structure, rotated manually with the broken pieces corrected, and to spawn them using command blocks (see **Refining Ruins** for details).

**preserve_water=**

Default: 0

This setting is a boolean toggle that treats water blocks as air and protects them from rule0 when set to a value of 1. If this entry is not set to 1, all instances of water in the ruin template will be set to rule0 and be converted to air blocks in the template.

**preserve_lava=**

Default: 0

This setting is a boolean toggle that treats lava blocks as air and protects them from rule0 when set to a value of 1. If this entry is not set to 1, all instances of lava in the ruin template will be set to rule0 and be converted to air blocks in the template.

**uniqueMinDistance=**

Default: 0

The minimum distance (in chunks?) that this template must have from instances of itself in order to spawn.

**spawnMinDistance=**

Default: 0

The minimum distance from world spawn that this structure may spawn. Applies only to instances of the structure spawned in the overworld dimension (ID 0).

Setting this value to 0 disables the limit.

**spawnMaxDistance=**

Default: 0

The maximum distance from world spawn that this structure may spawn. Applies only to instances of the structure spawned in the overworld dimension (ID 0).

Setting this value to 0 disables the limit.

**adjoining_template=**

Default: [blank]

Syntax: [ruin_template_file_name];[relative X coord];[max allowed Y difference];[relative Z coord];[ [% chance to spawn] ] 

Designates and locates other templates to be built nearby whenever this ruin spawns. This entry may be used to spawn clusters of related ruins with this ruin as the central locus for the set, or to create multi-part ruins that procedurally generate.

_Notes:_ the % chance to spawn argument must be contained in [] (unlike all other arguments in this guide).

This entry may be iterated more than once to specify multiple neighbors.

## Ruin Rules

The next section of the configuration are the rules. A rule is a substitution value for a given number in the ruin's template file layer layout. Rules dictate the block to be placed, and any relevant properties in lieu of the rule's number directly in the template. The base rule, rule0 is never represented in this rule set and cannot be altered. For reference, **rule0=0,100,mineraft:air** meaning any place there is a 0 in a template's layers, an air block will spawn, replacing any block in world where the ruin is spawned and this rule is applied.

Rules are statements with multiple arguments. They will be broken down into their components below.

rule#=[option number starting at 0],[chance to be selected],[block ID and all relevant metadata including type and NBT]

The syntax for the creation of rules can be very complicated. We'll try to cover some of that here.

### Rule Parameters

The parameters for rules are divided into three sections: options, weight, and rule expression.

Each rule line can have multiple definitions, each requiring all three paramaters to be defined, with definition sets separated by a colon (;).  In this way, you can create randomized spawns either for individual blocks, chests, or even whole structures. You can also use this function to create randomized wear or damage to a structure by creating a definition for spawning air blocks or the **preserveBlocks** rule.

**Options Parameter**

The options parameter identifies each definition in a rule by sequential number, beginning at 0. The effective maximum number of definitions viable for a rule to have is 100 (ending at 99). This is not due to a hard cap on the options parameter, but instead due to the weight parameter (see below).

**Weight Parameter**

The weight parameter represents a % chance (out of 100) that the given definition will be chosen. The sum of weight values across all definitions in a rule must add up to 100, making this a hard percentile check, not a true weighted list. Thus, a single-definition rule _must_ have a weight parameter of 100.

**Rule Expression Parameter**

The expression is the actual rule itself, which determines the block that spawns in the space the rule is invoked. The simplest expression is a declarative expression, which uses the unlocalized name of the block to be spawned. (Note that many vanilla Minecraft blocks may be called by shorthand names such as "air" and "stone.")

More complex expressions may include defining blocks with metadata (such as stairs with a specific orientation), inventories via the **IInventory** rule, or NBT data. Expressions may also place and program command blocks. In this case, all command data for command blocks must be defined in the rule.

### Special Rules

These are hard-coded specialty rule expressions that allow for a few specific advanced functions when set. They stand in place of the rule expression in a given rule, and still require the option and chance parameters to precede them.

**preserveBlock**

The **preserveBlock** expression behaves precisely as its name implies: whatever block was already present in the coordinates where a **preserveBlock** rule is called will remain in place, unchanged, inside the ruin as it is spawned.
You can use this rule to smoothly embed a ruin into terrain, or allow existing blocks to protrude into a ruin (such as sand in a desert, tree leaves in a forest, and so on). See **Using preserveBlock To Embed Into Terrain** for more information on how to use this rule.

**IInventory**

The **IInventory** expression allows you to spawn any block that features a standard Minecraft IInventory and populate it with items either through explicit (selected and placed items) or implicit (randomly generated) means. Items explicitly added to an inventory with this rule may have any property declared -even NBT data! For more information on how to use this rule, see **Custom Treasure Chests**.

## Refining Ruins

Here are a series of tips, tricks, and guides for making your ruin really shine.

### Clean Ruin Embedding

To make ruins spawn flush with the ground, embedded properly in terrain, or otherwise generate "cleanly" a few specific steps must be taken. In almost all cases you should set the following configuration values in the parsed template to the shown values.

**max_leveling=0**

**leveling_buffer=-1**

It is essential that these values be set to prevent awkward "air squares" from being formed around and under the base of the ruin. Instead, focus on including terrain blocks in your ruin build to properly sculpt critical areas such as entrance ways and windows to keep them clear if desired. If these values are left at default, ruins will spawn with cubes of air cut out of the ground and terrain around them extending to 2 blocks of width on all sides and 2 blocks of height above the structure, creating jagged, awkward generation. This is normally default to allow ruins to have an egress of entry in case they spawn against the side of cliffs and hills. But proper use of the **preserveBlock** rule in combination with air blocks eliminates the need for this function in a much more elegant and clean fashion (see Using **preserveBlock** To Embed Into Terrain).

**embed_into_distance=1**

This setting should be at least 1 unless the ruin in question is intentionally raised off of the ground. At setting 0, the ruin will spawn with the bottom-most block layer at Y+1, one block above the ground level on which the ruin has been spawned. Setting this value to 1 will cause the bottom-most block layer to be flush with the ground. However, if your ruin has block layers in it that should extend _below_ the ground, you must set this value to 1 + the number of layers that should be buried.

**WARNING:** Burying layers requires careful planning and liberal use of the **preserveBlock** rule to properly embed the structure!

**Using preserveBlock To Embed Into Terrain**

The **preserveBlock** rule calls on the Minecraft Void Structure block to be placed wherever the rule is called. What this means is that any existing block in the space will remain when the structure is spawned rather than overwritten! This allows careful carving of terrain when combined with air blocks and standard ruin construction. As a rule, any blocks below the structure's floor level that are not part of the structure itself should be identified with the **preserveBlock** rule to cleanly embed the structure. In some cases, a combination of stone, dirt, and **preserveBlock** should be used to properly encase and hide a ruin's embedded structures to prevent caves from exposing the structure from below. 
You may also use **preserveBlock** _above_ the ground level to create invisible carving of walls to more naturally shape intruding terrain around the structure should the ruin be spawned in uneven terrain such as next to a cliff or hill.

_Defining the blocks for your **preserveBlock** rule:_

The easiest way to visualize and implement **preserveBlock** during the construction process is to designate a block that is "out of palette" for your design, that is, choose a block you are not using in your construction, preferably a block you would not use in any form of construction so as to keep it consistent for yourself. This will hereby be referred to as the substitution block. Then, once you have completed your structure, to include any buffering blocks (the stone, dirt, and other blocks that would provide supplementary terrain around the structure in case of overhangs or caves beneath), fill in any air blocks within the structure's maximum X- and Z-boundaries with your substitution block from the ground-layer downward (if your ruin extends into the ground). Then, at your discretion, you may choose to "carve" the edges around your structure to create gradual slopes or jagged forms out of the same block.

When doing so, imagine that the substitution block is any soil, stone, or dirt from the natural terrain into which the ruin will embed. Any space this block is placed will retain any existing terrain that otherwise occupies the space, to include liquid blocks. Thus, you are choosing to carve terrain around the structure to it's most extreme possibility -as if the structure were encased in it. In most circumstances, you should only aim to carve halfway up the structure's Y-axis height protruding above ground level. But _all_ of the structure's Y-axis layers below ground level should be entirely encased in these blocks. The easiest method is to use _WorldEdit_ to swap air for the substitution block, and then carve out the interior of your structure thereafter (since it will be filled with the substitution block).

Once you have completed placing all applicable substitution blocks, parse the ruin as normal. Then, in the template itself, seek out the rule that defines the block chosen for substitution and replace the rule with **preserveBlock**.
_Note:_ Do not forget to set the **max_leveling**, **leveling_buffer**, and **embed_into_distance** parameters at this time!


### Command Blocks in Ruins

**RUINSTRIGGER**

### Custom Treasure Chests
Treasure chests are regular inventories except they can be locked using locks and keys from Treasure2! Ruin theme should determine the type of chest used and the biome level should determine the lock type in this order: wood, stone, iron, gold, diamond. 

**Custom Loot Tables**

**Fixed Loot Contents**
rule7=0,100,IInventory;minecraft:chest;minecraft:book#{display:{Name:"Proulepf-Auttau"}}#0#7+minecraft:web#1#0#8+minecraft:reeds#8#0#9+minecraft:wheat_seeds#12#0#10+minecraft:pumpkin_seeds#9#0#17+minecraft:sapling#4#4#24-3

**Treasures 2! Locks and Chests**
This simple ruin spawns a chest and a ruinstrigger block above it. Note the coordinates in the command block that reference the block -1 below. You spawn a chest with an inventory on it, then run a treasure command on the block to lock it. 

rule1=0,100,IInventory;treasure2:viking_chest;ChestGenHook:chests/jungle_temple:1

rule2=0,100,CommandBlock:RUINSTRIGGER /blockdata ~ ~-1 ~ {lockStates: [{lockItem: {id: "treasure2:emerald_lock", Count: 1, Damage: 0}, slot: {face: 4, rotation: 180.0, x: 0.5, index: 0, y: 0.55, z: 0.83}}]}:@

### Creating Multi-Structure Ruins

rule1=0,100,CommandBlock:RUINSTRIGGER /testruin TP_Tree_GreatGnarledOak ~0 ~0 ~0:@

### Randomizing Facing-Sensitive Ruins

rule1=0,100,CommandBlock:RUINSTRIGGER /testruin TP_Tree_GreatGnarledOak ~0 ~0 ~0:@