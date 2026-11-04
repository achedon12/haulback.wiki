# Block Mode

Use it when you simply want *N* blocks of something in your chests.

![Block picker](https://raw.githubusercontent.com/achedon12/haulback/main/docs/screenshots/blocs.png)

## Picking blocks

- Type in the search field to filter by name or id.
- Use the category chips: **Tous** (all), **Minerais** (ores), **Bois** (wood), **Pierre** (stone), **Terre** (dirt and sand), **Moddés** (blocks added by mods).
- Click a block to add it with a default quantity of 64. Shift + click a selected block to remove it.

## Quantities

On the right, each selected block has a stepper: `-` / `+` change by 16, Shift + click by 1. The line under the name shows the amount in stacks, or **déjà en stock** when your chests already hold enough.

## What counts as "done"

Progress counts **blocks broken** of the chosen type. Some blocks drop something else (stone gives cobblestone, ores give raw ore): the bot still breaks the number of blocks you asked for.

Anything already in your chests is subtracted first, see [[Chests and Stock]].
