# Chests and Stock

## Selecting chests

- `J` while looking at a chest or barrel: add it, or remove it if it is already selected.
- Both halves of a double chest count as one chest.
- `/haulback chest list` prints them, `/haulback chest clear` empties the list. The panel footer has the same actions.

## Survey

A mission always starts by visiting every selected chest, nearest first, and reading its contents. Haulback then subtracts the stock from the plan **at every level of the recipe tree**:

- you need 64 oak stairs and have 20 in a chest: it makes 44;
- you need planks and have planks: fewer logs to cut;
- you need 6 logs and have 4: it cuts 2.

Contents are also remembered whenever *you* open one of the selected chests, so the panel can preview the deduction before you start.

## Depositing

The bot deposits into the **nearest chest that is not full**, moving on to the next one when a chest fills up. It keeps on itself: tools, armor, food, totems, and a small reserve of throwaway blocks (dirt, cobblestone) that Baritone uses to bridge and pillar. Everything else it picked up goes into the chests.
