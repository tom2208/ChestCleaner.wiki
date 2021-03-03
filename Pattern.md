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

![ID: LEFT_TO_RIGHT_TOP_TO_BOTTOM](https://proxy.spigotmc.org/243298270bc19870eb1f2485299c5bab797c7619?url=https%3A%2F%2Fcamo.githubusercontent.com%2Fa3fa954889e0692f425f7dd2c9553c61a7f447bd%2F68747470733a2f2f70726f78792e737069676f746d632e6f72672f386465396563356233333938336333393464396165663464623737313738373165353230313436633f75726c3d687474702533412532462532467777772e6d65646961666972652e636f6d253246636f6e766b65792532466631653325324666386a63636279327a6a616f686c767a672e6a7067)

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

