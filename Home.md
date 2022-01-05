
**Links to Wikis of other versions:**
| Version                                        |
| ---------------------------------------------- |
| [2.4.0 - 2.4.2](https://github.com/tom2208/ChestCleaner/blob/v2.4.2/wiki.md) |

Welcome to the ChestCleaner wiki! Here you can find tutorials and explanations for all (if the wiki is finished) features of the plugin. 
**Here is the [Wiki for developers.](For-Developers)**
[Here you can find the wiki for chestcleaner version 1.7.](https://github.com/tom2208/ChestCleaner/wiki/Home-1.7)

# ATTENTION
when migrating to version 2.0. A lot of things have changed, that is why it is a new major version. Read the [Migration Guide](Migration-Guide-2.0) **BEFORE** upgrading. If you are not upgrading, but installing this plugin for the first time, you can disregard this.


## Installation
* Download the **ChestCleaner.jar** from spigot: https://www.spigotmc.org/resources/chestcleaner-sorting-plugin-api.40313/
* Move the **ChestCleaner.jar** from your download folder into the plugin folder of your spigot server.
* Start the server. If everything works you will see "_[ChestCleaner] Enabling ChestCleaner_"  without an error message in your console. 

## Features

![Sorting Example](https://github.com/tom2208/ChestCleaner/blob/master/assets/gif/sorting.gif)

Click on the titles for further details.

### [Autorefill](Autorefill)
You can get blocks and consumables automatically refilled in the hotbar or extra-slot.

### [Cleaning Item](Cleaningitem)
You can configure an Item to be used as cleaning item. When you hold that item and: 
* `right-click` on a block with an inventory, that blocks inventory will get sorted.
* `shift + right-click`, your Inventory gets sorted.

Alternatively you can use the [/cleaninventory](Command-Cleaninventory-2.0) command

### [Sorting Categories](Categories)
Allows you to define how the items are sorted.

### [Sorting Pattern](Pattern)
Allows you to define how the items are put into the inventory slots after sorting.

### [Sorting Cooldown](Cooldown)
Set a time in milliseconds, which must expire before being able to sort an inventory again.

### [Sorting Admin](Administration)
Configure server defaults and allow players to overwrite them for themself.

### [Autosort](Autosort)
Automatically sort inventories when closing them. Doesn't work for the player inventory.

### [Blacklist](Blacklist)
Allow you to either define items that get ignored during stacking (eg for Stack Plugins), or define blocks whose inventories won't be sorted.

### Other Features
**Update Notification**

If you have the `chestcleaner.update` permission and there is a new update for this plugin available, you will get a message saying so on joining the server.

## [Permissions](Permissions)
Overview of all permissions. Details are in the feature pages.

## [Commands](Commands)
Overview of all commands. Details are in the feature pages.

## Configuration
ChestCleaner can be configured by through the **config.yml** File in your server's **/plugins/ChestCleaner** Folder. 
The Folder is created when you first start or reload your server with the ChestCleaner plugin installed.

Players with certain permissions may overwrite those defaults for themself. These settings are stored in **playerdata.yml** file.

**To reset the whole plugin configuration delete the ChestCleaner Folder.**

For the actual default config.yml used, see: [config.yml](https://github.com/tom2208/ChestCleaner/blob/master/config.yml)
