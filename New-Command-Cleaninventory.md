* [Description](#description)
* [Commands](#commands)
* [Permissions](#permissions)

## Description
This commands sorts an inventory that is associated with a block (like a chest).

**Be careful when using a protection plugin, as this command allows a player to sort any block in any world.**

## Commands
* `/cleaninventory` : Sorts the inventory of the block you're look on, if available. Has a range of 12 blocks, so if your too far away from a chest or something else, it won't work.
* `/cleaninventory <x> <y> <z>` : Sorts the inventory of the block on the position x/y/z (x,y,z are integers) in your world if that block has an inventory. _Example: `/cleaninventory 234 34 -34`_
* `/cleaninventory <x> <y> <z> <worldname>` : Sorts the inventory of the block on the position x/y/z (x,y,z are integers) in the world with the name "worldname" if that block has an inventory. _Example: `/cleaninventory 234 34 -34 world_nether`_

## Permissions
Only Server OPs have this permission by default.

* `chestcleaner.cmd.cleaninventory`
    * allow player to use `/cleaninventory` command and all its variants.
