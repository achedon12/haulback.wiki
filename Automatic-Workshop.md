# Automatic Workshop

When a build needs processed blocks, Haulback sets up a small workshop **next to your first chest** and runs every step itself.

## What it does

1. **Crafting table**: crafted from planks (or a log) if you do not have one, then placed beside the chest.
2. **Furnaces**: up to three, crafted from cobblestone, so smelting runs in parallel.
3. **Smelting**: glass, smooth stone, stone, bricks, terracotta, ingots... Inputs and fuel are taken from the chests, loaded into the furnaces, collected when done.
4. **Crafting**: planks, sticks, stairs, slabs, walls, panes, fences, doors, blocks of ingots... using the game's own recipe book, so results match vanilla exactly.
5. **Storing**: every product goes back into the chests before the next step.

The table and furnaces stay in place and are reused by the next missions.

## Fuel

Coal and charcoal first, then logs or planks that are not needed as ingredients. When planning a schematic, Haulback adds the coal it will need to the gathering list.

## When a step cannot be done

If a recipe is unknown or ingredients are missing, the step is skipped, the chat says why, and the rest of the mission continues.
