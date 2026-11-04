# Tools

## Basic tools

Before gathering, Haulback checks the inventory for a pickaxe, an axe, a sword and, if enabled, a shovel. A tool that is already there is **never** crafted again.

For each missing one, it runs the classic early game:

logs, planks, sticks, crafting table, wooden pickaxe, cobblestone, stone tools.

Which tools to make and whether to make them in wood or stone is set in [[Options]].

## Iron and diamond pickaxes

If some target blocks need a better pickaxe (iron ore needs stone; gold, diamond, redstone and emerald need iron; obsidian needs diamond), Haulback upgrades on its own:

- **Iron**: mines 3 iron ore and some coal, smelts the ingots in the workshop, crafts an iron pickaxe.
- **Diamond**: mines 3 diamonds with that iron pickaxe, crafts a diamond pickaxe.

Ingots or diamonds already in your chests are used first.

## Broken tools

If the pickaxe breaks during a mission, the bot crafts a new one and resumes.
