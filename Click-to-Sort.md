* [Description](#Description)
* [Commands](#Commands)
* [Permissions ](#Permissions)

## Description
You can click outside of an inventory with the [middle mouse button](https://blog.chinavasion.com/wp-content/uploads/2014/04/middle-click-e1398188844290.png) or the right mouse buttons in newer versions to sort the inventory.
Note: The plugin uses the select block button (the middle mouse button is the minecraft default) if you changed that the middle mouse button will not work.

![ClickSort](https://github.com/tom2208/ChestCleaner/blob/master/assets/gif/clicksort.gif?raw=true)

You can configure (enable / disable) this feature for the server default and for the individual configuration.

## Commands

| Command | Description |
|---|---|
| `/sortingadmin ClickSort <true/false>` | Sets the server default for the click sort feature. |
| `/sortingconfig ClickSort <true/false>` | Sets the individual configuration for the click sort feature. |

## Permissions 

| Permission | Description |
|---|---|
| `chestcleaner.cmd.sortingconfig.clicksort` | Permission to execute: `/sortingconfig ClickSort <true/false>`  |
| `chestcleaner.cmd.admin.config` | Permission i.a. to execute: `/sortingadmin ClickSort <true/false>` |
| `chestcleaner.clicksort` | To sort via Click Sort. |