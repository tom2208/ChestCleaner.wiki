There are two blacklists _**sorting, inventory**_. **The first is the sorting blacklist.** Items with the material on this list will not get stacked together if they get sorted. (normals 32 dirt and 21 dirt stack would get stacked together to 53 dirt, with dirt on the list you preserve the two stacks). 
**The second is the inventory blacklist.** This is the blacklist of materials (block types) that get ignored if you want to try sorting an inventory of a block (only works for "EventDetectionMode = true" mode). For instance you dont want your player to sort hopper, then you put the material of the hopper into the blacklist (below you can find commands to do this).

**Permission** for all **/blacklist commands**: `chestcleaner.cmd.blacklist`

##  Syntax And Usage
* **/blacklist _[sorting/inventories]_ addMaterial** : Adds the material of the item you are holding to the blacklist.

* **/blacklist _[sorting/inventories]_ addMaterial _[material]_** : Add the material [material] to the blacklist. Permission of this command: `chestcleaner.cmd.blacklist`

* **/blacklist _[sorting/inventories]_ removeMaterial** : Removes the material of the item you are holding from the blacklist.

* **/blacklist _[sorting/inventories]_ removeMaterial _[index/material]_** : Removes the material (if you want to use the index take the number of the material form the /blacklist list) from the blacklist.

* **/blacklist _[sorting/inventories]_ list**: To get the blacklist displayed.

* **/blacklist _[sorting/inventories]_ clear**: Clears the blacklist.