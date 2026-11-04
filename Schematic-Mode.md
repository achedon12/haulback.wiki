# Schematic Mode

Use it to gather everything a build needs, process it, and optionally build it.

![Schematic tab](https://raw.githubusercontent.com/achedon12/haulback/main/docs/screenshots/schematic.png)

## Files

Put your files in the game's `schematics` folder (the **Folder** button opens it), then click **Refresh**. Supported formats:

- `.litematic` (Litematica)
- `.schem` (Sponge, WorldEdit 7+)
- `.schematic` (legacy MCEdit / Schematica)

## Bill of materials

When you select a file, Haulback shows its size, block count and number of block types, then a breakdown:

| Section | Meaning |
|---|---|
| **To gather** | Raw blocks the bot will mine, with the count of blocks to break. |
| **Automatic workshop** | What the [[Automatic Workshop]] will smelt or craft, in order. |
| **Already in the chests** | What your chests already cover (known contents, checked again at start). |
| **Provide yourself** | Items that cannot come from mining (wool, dyes, mob drops...). Click one to make the bot search for that exact block in the world instead. |

The recipe tree is walked all the way down: stairs need planks, planks need logs; glass needs sand and fuel; iron blocks need ingots, ingots need raw iron.

## Three modes

| Mode | What happens |
|---|---|
| **Materials** | Gathers and processes everything, stores it in your chests. No building. |
| **Build** | No gathering: builds with what is in your chests. Raw materials already there are still processed by the workshop (sand into glass, logs into planks...). |
| **Both** | Gathers, processes, then builds. |

**My position** sets the origin: the schematic's minimum corner is placed where you stand. It is required for **Build** and **Both**.

While building, the bot takes blocks from your chests and goes back to restock when it runs out. If a block cannot be placed in its exact orientation from any reachable spot, it uses the closest orientation and says so in the chat.
