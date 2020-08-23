* [Description](#description)
* [Commands](#commands)
* [Permissions](#permissions)
* [Config](#config)

## Description
ChestCleaner has server defaults for all configuration options. 
Players with certain permissions can overwrite some of these defaults for themself.
These player settings will not affect the server defaults or other players.
Following settings may be changed by players:
* [autosort toggle](Autosort)
* [pattern](Pattern)
* [categories](Categories) (the category order, players can't add their own categories)

Most of the default server settings can be changed using the `/sortingadmin` command, whereas the player settings can be changed using the `/sortingconfig` command.


## Commands
This section is only for the `/sortingadmin` command. Also for the feature explanations, check the respective page.
* Settings pertaining to the Cleaningitem can be changed using the [/cleaningitem](Cleaningitem) command.
* The blacklist can be changed using the [/blacklist](Blacklist) command.


* `/sortingadmin autosort` 
    * get the currently configured autosort toggle for the server.
* `/sortingadmin autosort <true/false>` 
    * Sets the autosort toggle for the server. It will affect every player that hasn't overwritten the toggle for themself.
* `/sortingadmin pattern` 
    * get the currently configured default pattern for the server.
* `/sortingadmin pattern <pattern>` 
    * Sets the default pattern for the server. It will affect every player that hasn't overwritten the pattern for themself.
* `/sortingadmin categories` 
    * get the default category order
* `/sortingadmin categories set <name,name,..>` 
    * set the default category order. Same syntax as `/sortingconfig categories set`
* `/sortingadmin categories addFromBook` 
    * add a category from the book in hand.
* `/sortingadmin categories getAsBook <name>` 
    * get a category as a book.
* `/sortingadmin cooldown` 
    * get the currently configured [cooldown](Cooldown-2.0) time for ther server.
* `/sortingadmin cooldown <timeInMilliseconds>` 
    * Sets the cooldown time for the server. 
    It will affect every player who hasn't got the `chestcleaner.cooldown.immune` permission.
* `/sortingadmin cooldown active` 
    * get if the cooldown is currently active for the server.
* `/sortingadmin cooldown active <true/false>` 
    * activates or deactivates the default of  the sorting cooldown for the server. 
    It will affect every player who hasn't got the `chestcleaner.cooldown.immune` permission.
* `/sortingadmin chatNotification <true/false>`
    * activates or deactivates the default chat notification for sorting.
* `/sortingadmin sortingSound <true/false>`
    * activates or deactivates the default sorting sound.
* `/sortingadmin refill <blocks/consumables/breakables> <true/false>`
    * activates or deactivates the autorefill for blocks/consumables/breakables.
* `/sortingadmin refill <true/false>`
    * activates or deactivates the autorefill for blocks and consumables and breakables.
* `/sortingadmin ClickSort <true/false>`
    * Sets the server default for the click sort feature.

## Permissions
Only Server OPs have these permissions by default.

* `chestcleaner.cmd.admin.*` 
    * allow player to change all defaults for the server.
* `chestcleaner.cmd.admin.config` 
    * allow player to change all defaults for the server except blacklist, cleaningitem and cooldown. They have separate permissions.
* `chestcleaner.cmd.admin.cooldown` 
    * allow player to change all defaults for the server except blacklist, cleaningitem and cooldown. They have separate permissions.
* `chestcleaner.cmd.admin.blacklist` 
    * allow player to change both blacklists for the server.
* `chestcleaner.cmd.admin.cleaningitem.*` 
    * allow all changes to the cleaningitem and get & give commands

## Config
* the server defaults are saved/configured in config.yml
```
updateMessage: true
locale:
  lang: en
  country: GB
default:
  autosort: false
  pattern: LEFT_TO_RIGHT_TOP_TO_BOTTOM
  categories:
    - AlphaBackAsc
    - IsBlock
  autorefill:
    breakables: true
  sorting:
    notification: true
    sound: true
  refill:
    blocks: true
    consumables: true
    breakables: true
cleaningItem:
  active: true
  durability: true
  openEvent: true
  item:
    ==: org.bukkit.inventory.ItemStack
    v: 2230
    type: IRON_HOE
cooldown:
  active: true
  time: 5000
blacklist:
  stacking:
    - air
  inventory:
    - furnace

# Changeable through books
categories:
  words:
    - ==: WordCategory
      name: StoneWord
      word: stone
    - ==: WordCategory
      name: StairWord
      word: stair
    - ==: WordCategory
      name: SlabWord
      word: slab
    - ==: WordCategory
      name: CarpetWord
      word: carpet
  lists:
    - ==: ListCategory
      name: StoneList
      list:
        - stone
        - stone_bricks
        - mossy_stone_bricks
        - cracked_stone_bricks
        - chiseled_stone_bricks
        - smooth_stone
        - granite
        - polished_granite
        - diorite
        - polished_diorite
        - andesite
        - polished_andesite
        - gravel
    - ==: ListCategory
      name: DirtList
      list:
        - dirt
        - grass_block
        - grass_path
        - coarse_dirt
        - podzol
        - mycelium
  master:
    - ==: MasterCategory
      name: StoneMaster
      list:
        - StoneList
        - StoneWord
```

