* [Description](#description)
* [Commands](#commands)
* [Permissions](#permissions)
* [Config](#config)

## Description
You can configure an Item to be used as cleaning item. When you hold that item and: 
* `right-click` on a block with an inventory, that blocks inventory will get sorted.
* `shift + right-click`, your Inventory gets sorted.

The cleaningitem is configured for the whole server. 
You can select a craftable or stackable item for your cleaning item. If you do so players can craft their items themself, using sources to "pay" for the sorting, like the gold for the golden hoe.
If you pick a stackabale item for example a gold nugget, then the item gets removed from your inventory, like you're "paying" an item, in this example a gold nugget.

**SHIFT + RIGHT CLICK to sort own inventory**

![Sorting Own Inventory ](https://github.com/tom2208/ChestCleaner/blob/master/assets/gif/cleaningitem_sort_own_inventory.gif)

### Properties
When you change the item's name or lore, the previous cleaningitems will not work anymore. For example, first you have iron_hoe as cleaningitem. Every iron_hoe works as cleaningitem. Then you give it a name, like "mycleaningtool". Now all iron_hoes that don't have that name will not work anymore.

### Durability
You can activate or deactivate the cleaningitem durabilityLoss using the cleaningitem durabilityLoss toggle. 
When it is active, using the cleaningItem will reduce its durability, if it has one (eg a tool), or remove the item altogether if doesn't have durability, like paying with the item for sorting. 

**Sorting with an stackable item (durabilityLoss=true)**

![Sorting With Item](https://github.com/tom2208/ChestCleaner/blob/master/assets/gif/cleaningitem_item_sorting.gif) 

**Sorting with a tool (durabilityLoss=true)**

![Sorting With Tool](https://github.com/tom2208/ChestCleaner/blob/master/assets/gif/cleaningitem_tool_sorting.gif)

### Disable
You can disable the cleaningitem by setting the cleaningitem active toggle (in config.yml or with command). Then only [Autosorting](Autosort) and the [/cleaninventory](Command-Cleaninventory) command work for sorting.

### openEvent
There are two modes for the cleaningitem. Which mode is used is set by the cleaningitem.openEvent toggle.

When the openEvent mode is **true** the plugin will start sorting when you have opened an inventory, as a player, while holding your cleaning item. Thats usefull if you dont want other players to sort the chests of others, because you will only be able to sort inventories you are able to open. The disadvantage is: that mode has some conflicts with other plugins, inventories that are opened by other plugins will get sorted.

When the openEvent mode is **false** the plugin sorts the block the player is looking on, like the **cleaninventory** command. The problem is, players are able to sort every chest.

Technically:
* When openEvent is **true**, the sorting will take place in the InventoryOpenEvent.
* When openEvent is **false**, the sorting will take place in the PlayerInteractEvent.

 Permission for to change the toggle: `chestcleaner.cmd.admin.cleaningitem.setopenevent`

## Commands
* `/cleaningitem get` 
    * get a cleaningitem
* `/cleaningitem give <player/@a>` 
    * give player or all players a cleaningitem
* `/cleaningitem set` 
    * set the cleaningitem to the item in hand
* `/cleaningitem name` 
    * get the cleaningitem name
* `/cleaningitem name <name>` 
    * set the cleaningitem name 
    (You can use color-codes like: &1, &5, .. https://minecraft.tools/en/color-code.php just replace "§" to "&"). That doesn't mean that old cleaning items will get a new name, instead they will not work anymore. To get the working cleaning item use `/cleaningitem get`.
* `/cleaningitem lore` 
    * get the cleaningitem lore
* `/cleaningitem lore <name>` 
    * set the cleaningitem lore
    (You can use color-codes like: &1, &5, .. https://minecraft.tools/en/color-code.php just replace "§" to "&"). That doesn't mean that old cleaning items will get a new name, instead they will not work anymore. To get the working cleaning item use `/cleaningitem get`.
* `/cleaningitem active` 
    * get the value for the cleaningiteam active toggle
* `/cleaningitem active <true/false>` 
    * set the value for the cleaningitem active toggle
* `/cleaningitem durabilityLoss` 
    * get the durabilityLoss active toggle
* `/cleaningitem durabilityLoss <true/false>` 
    * set the durabilityLoss active toggle
* `/cleaningitem openEvent` 
    * get the openEvent active toggle
* `/cleaningitem openEvent <true/false>` 
    * set the openEvent active toggle
    
## Permissions
* `chestcleaner.cmd.cleaningitem.get` 
    * allow player to get a cleaningitem using the /cleaningitem get command
* `chestcleaner.cmd.cleaningitem.give` 
    * allow player to give a player/all players a cleaningitem using the /cleaningitem give command
* `chestcleaner.cmd.admin.cleaningitem.*` 
    * allow all changes to the cleaningitem and get & give commands
* `chestcleaner.cmd.admin.cleaningitem.setitem` 
    * whether the player can use the /cleaningitem set command
* `chestcleaner.cmd.admin.cleaningitem.rename` 
    * whether the player can use the /cleaningitem rename command
* `chestcleaner.cmd.admin.cleaningitem.setlore` 
    * whether the player can use the /cleaningitem lore command
* `chestcleaner.cmd.admin.cleaningitem.setactive` 
    * whether the player can use the /cleaningitem active command
* `chestcleaner.cmd.admin.cleaningitem.setdurabilityloss` 
    * whether the player can use the /cleaningitem durabilityLoss command
* `chestcleaner.cmd.admin.cleaningitem.setopenevent` 
    * whether the player can use the /cleaningitem openEvent command

## Config
* the cleaningitem is saved/configured in config.yml
```
cleaningItem:
  active: true
  durability: true
  openEvent: true
  item:
    ==: org.bukkit.inventory.ItemStack
    v: 2230
    type: IRON_HOE
    meta:
      ==: ItemMeta
      meta-type: UNSPECIFIC
      display-name: example name
      lore:
      - example lore
```
