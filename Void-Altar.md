Void altar is the main block around which the entire mod revolves. 

## Altar multiblock 

The altar alone won't work, you need to set up a proper multiblock structure to increase its level. Each level requires you to build an additional layer underneath similarly to a beacon. More layers means more levels and more levels mean the altar will be able to have more workers assigned as well as steal better items via performed rituals. Additionally void altars can be augmented with presence of end crystals, raising their worker capacity even further.

Each altar layer consists of a different block: 
- tier 1 - 9x Crying Obsidian
- tier 2 - 25x Warped Iron Block
- tier 3 - 49x Warped Gold Block
- tier 4 - 81x Warped Diamond Block
- tier 5 - 121x Warped Netherite block

Example of a max level altar:

<img width="1242" height="600" alt="image" src="https://github.com/user-attachments/assets/1964f297-fb6d-4d3f-8b52-a1ca0e905e0e" />

If you place an altar too close to an another altar, they will interfere with each other, setting the level of both altars to 0 regardless of their initial tier. Keep altars at a distance of minimum 11 blocks to make sure that the interference won't occur. This feature exists to make it impossible to make altars share base blocks.

By default, altar has 2 base capacity with +2 capacity per tier and +1 per crystal up to 4 crystals. As a result a tier 1 altar can have up to 4 workers and a maxed altar with crystal augmentation can have up to 16 workers. 

## Rituals

Altars let you perform one of the 6 ritual types. Each ritual type has its own loot table which by default look as follows:
- Wrath - Generates mob pearls, which are essentially spawn eggs except you can't spawn baby mobs nor modify spawners with these.
- Greed - Generates mining loot, strongly recommended for progressing through this mod since you'll need a lot of ores for better altars.
- Pride - Generates woods and plants
- Envy - Generates building blocks, dyes and other decorative materials. Tier 5 additionally has a tiny chance of producing end portal frames.
- Gluttony - Generates foods and items related to enchanting.
- Sloth - Generates loot from random structures.

Additionally rituals can produce extra portal matter when successful. Rituals will automatically fail if there's more than 50 items stuck on top of the altar as a feature to protect from lag (adjustable via config). 

All items produced by rituals spawn directly 3 blocks above the altar, you can use that fact to place flowing water or a hopper there to automate the item collection. High tier altars might additionally require you to sort everything you produce due to a large variety of loot you could potentially get from rituals.

Right click on an altar to learn about its statistics such as assigned worker count, tier or worker capacity. Right click on it with a portal matter to perform a ritual of a random type. Dedicated workers will perform rituals for you of a specified type for free, however at a slower pace than spending portal matter.

## Assignment Of Workers

A void altar will run checks every few seconds. First it will check if the altar multiblock is valid and scan for nearby crystals to calculate its tier and capacity. Then if the capacity has decreased, it will remove assigned Enderman Cultists and Ender Effigies until there's no excess space used (removing cultists first, then effigies). If Altar has unused space, it will try to assign Ender Effigies first from an area 5x3x5 around itself, and then nearby Enderman Cultists from within 8 blocks. 

TL;DR: It will automatically recruit nearby workers, prioritizing effigies.

Ender effigies unlike cultists take up 2 worker slots in an altar, however those by default work 3x faster.

Cultists can be manually assigned to altars via Cult Leader Staff while wearing Ender Cultist Helmet if you want to force their assignment manually.
