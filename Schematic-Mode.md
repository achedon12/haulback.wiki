# Schematic Mode

Use it to gather everything a build needs, process it, and optionally build it.

![Schematic tab](https://raw.githubusercontent.com/achedon12/haulback/main/docs/screenshots/schematic.png)

## Files

Put your files in the game's `schematics` folder (the **Dossier** button opens it), then click **Actualiser**. Supported formats:

- `.litematic` (Litematica)
- `.schem` (Sponge, WorldEdit 7+)
- `.schematic` (legacy MCEdit / Schematica)

## Bill of materials

When you select a file, Haulback shows its size, block count and number of block types, then a breakdown:

| Section | Meaning |
|---|---|
| **À récolter** | Raw blocks the bot will mine, with the count of blocks to break. |
| **Atelier automatique** | What the [[Automatic Workshop]] will smelt or craft, in order. |
| **Déjà dans les coffres** | What your chests already cover (known contents, checked again at start). |
| **À fournir toi-même** | Items that cannot come from mining (wool, dyes, mob drops...). Click one to make the bot search for that exact block in the world instead. |

The recipe tree is walked all the way down: stairs need planks, planks need logs; glass needs sand and fuel; iron blocks need ingots, ingots need raw iron.

## Building

- **Construire après la récolte** (toggle): build once everything is gathered and processed.
- **Ma position**: the schematic's minimum corner is placed where you stand.
- **Construire**: skip gathering and build with what is in your chests (the workshop still processes raw materials you already have).

The bot takes blocks from your chests, builds with Baritone, and goes back to restock when it runs out.
