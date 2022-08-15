# Intro
There are a lot of new and challenging concepts that this modpack introduces. The greatest challenge we have as developers is to make these concepts make sense for players in a way that they can have fun with it. The most common feedback I hear is asking for resources to convey these concepts, and most commonly of those is "where do I find ...". 

Tooltips will be used to define the following
* Ores spawn by biomes; how do I know which biome?
* Many items are locked by skill trees (factions) and the tooltips are difficult to read; how do I know at-a-glance to which trees an item belongs?

## Relating Items to Biomes
Biome difficulty tiers correspond to numbers [1, 2, 3, 4, 5, 6] and colors [blue, cyan, green, yellow, orange, red], respectively. Borders can be created with a start and end color (which forms a gradient). These colors, used as a border indicating the range of biome tiers they appear in could be used as a visual indicator to tell the player where to find something at a glance. 

For example, Iron Ore appears predominately in biomes T2 and T3. Tier 2 is cyan and Tier 3 is green, so a cyan-to-green color code transition could indicate how to find these at a glance. 

## Relating Items to Factions

## Considerations
* There is a hard limit of 16 custom border codes (confirm this?)

### References
* https://github.com/AHilyard/LegendaryTooltips/wiki/Configuration-Instructions