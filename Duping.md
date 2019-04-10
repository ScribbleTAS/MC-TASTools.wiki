# Duping
## Overview
Enables duping in MC-Forge, in **Singleplayer**.  
It saves the items on the ground and the contains of the surrounding chests to a file in your MC-World-Folder called latest_dupe.txt

## How it works:
### GroundDuping
1. Throw the item(s) you want to dupe on the ground.

2. Press Esc and "Save and quit" to menu ->This saves the inventory of the player and the world.

3. Reenter the world and pick up the item(s)

4. Alt+F4 the game immediately when you picked up the items ->This saves the inventory but not the world.

5. Open up MC and enter the world.

Result: The Items are in your inventory and a copy of the items are on the ground.

### ChetsDuping
1. Put the item(s) you want to dupe in 1 or more chests

2. Press Esc and "Save and quit" to menu ->This saves the inventory of the player and the world.

3. Reenter the world, open the chest(s) and grab the items you want to dupe out of the chest

4. Alt+F4 the game immediately when you clicked on the items and they are in the inventory ->This saves the inventory but not the world.

5. Open up MC and enter the world.

Result: The Items are in your inventory and a copy of the items are in the chests

## Commands
/dupe -> loads the items from latest_dupe.txt.

This is basically a way to skip pressing Alt+F4  
The dupe would go:

1. Throw the item(s) you want to dupe on the ground.

2. Press Esc and "Save and quit" to menu ->This saves the inventory of the player and the world.

3. Reenter the world and pick up the item(s)

4. Enter /dupe

Result: Items are duped correctly like doing Alt+F4