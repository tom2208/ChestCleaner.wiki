* [Description](#description)
* [Patterns](#patterns)
* [Commands](#commands)
* [Permissions](#permissions)
* [Config](#config)

## Description
The sorting pattern is the way the sorted items (sorted by the [Categories](Categories-2.0)) are put into the inventory. 
The images give a visual explanation, which explains it a lot better.

There is a default pattern for the server, but with the correct permission, players may overwrite the pattern for themself.


## Patterns
_**LEFT_TO_RIGHT_TOP_TO_BOTTOM**_

![ID: LEFT_TO_RIGHT_TOP_TO_BOTTOM](https://proxy.spigotmc.org/8de9ec5b33983c394d9aef4db7717871e520146c?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2Ff1e3%2Ff8jccby2zjaohlvzg.jpg)

_**RIGHT_TO_LEFT_BOTTOM_TO_TOP**_

![ID: RIGHT_TO_LEFT_BOTTOM_TO_TOP](https://proxy.spigotmc.org/e87a313db7c3525c36150744ee30e1ec76c66ddb?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2F1760%2Frle71sr5y4ktivbzg.jpg)

_**TOP_TO_BOTTOM_LEFT_TO_RIGHT**_

![ID: TOP_TO_BOTTOM_LEFT_TO_RIGHT](https://proxy.spigotmc.org/55b95c433be9be4acee2854f9e144ca29e3b8aca?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2F69ac%2F4g41bxcw40zelv4zg.jpg)

**_BOTTOM_TO_TOP_LEFT_TO_RIGHT_**

![ID: BOTTOM_TO_TOP_LEFT_TO_RIGHT](https://proxy.spigotmc.org/8ae91abe288fdbfcbc44cfb8a39fb58a9432b2c3?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2F5cc2%2Fg6w538t4ndv3jbzzg.jpg)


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

