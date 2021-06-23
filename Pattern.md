* [Description](#description)
* [Patterns](#patterns)
* [Commands](#commands)
* [Permissions](#permissions)
* [Config](#config)

## Description
The sorting pattern is the way the sorted items (sorted by the [Categories](Categories)) are put into the inventory. 
The images give a visual explanation, which explains it a lot better.

There is a default pattern for the server, but with the correct permission, players may overwrite the pattern for themself.


## Patterns
_**LEFT_TO_RIGHT_TOP_TO_BOTTOM**_

![ID: LEFT_TO_RIGHT_TOP_TO_BOTTOM](https://github.com/tom2208/ChestCleaner/blob/master/assets/png/lrtb.png?raw=true)

_**RIGHT_TO_LEFT_BOTTOM_TO_TOP**_

![ID: RIGHT_TO_LEFT_BOTTOM_TO_TOP](https://github.com/tom2208/ChestCleaner/blob/master/assets/png/rlbt.png?raw=true)

_**TOP_TO_BOTTOM_LEFT_TO_RIGHT**_

![ID: TOP_TO_BOTTOM_LEFT_TO_RIGHT](https://github.com/tom2208/ChestCleaner/blob/master/assets/png/tblr.png?raw=true)

**_BOTTOM_TO_TOP_LEFT_TO_RIGHT_**

![ID: BOTTOM_TO_TOP_LEFT_TO_RIGHT](https://github.com/tom2208/ChestCleaner/blob/master/assets/png/btlr.png?raw=true)


## Commands
* `/sortingconfig pattern` 
    * get the currently configured pattern of the player performing the command. Falls back to the default pattern if not set.
* `/sortingconfig pattern <pattern>` 
    * Sets the pattern of the player performing this command. It will not affect other players.
* `/sortingadmin pattern` 
    * get the currently configured default pattern for the server.
* `/sortingadmin pattern <pattern>` 
    * Sets the default pattern for the server. It will affect every player that hasn't overwritten the pattern for themself.
    
## Permissions
* `chestcleaner.cmd.sortingconfig.pattern` 
    * allow player to overwrite the pattern for themself.

* `chestcleaner.cmd.admin.config` 
    * allow player to overwrite the default pattern for the server.

## Config
* the default pattern is saved/configured in config.yml
```
default:
  pattern: LEFT_TO_RIGHT_TOP_TO_BOTTOM
```
    
* the player patterns are saved/configured in playerdata.yml
```
<player id>:
  pattern: LEFT_TO_RIGHT_TOP_TO_BOTTOM
```

