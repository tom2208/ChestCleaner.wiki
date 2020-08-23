## Description
This command lets the user make his individual configurations. This configurations overrides the server defaults you can configure with the `/sortingconfig` command (for more read [administration](Administration)).

## Commands
| Command  |  Description  |
|----------|:-------------:|
| `/sortingconfig autosort <true/false>` |  Overrides the autosort activitys server default for the executing player |
| `/sortingconfig categories <...>` | Configures and overrides the categories for the executing player. For more click here: [Categories](Categories)|
| `/sortingconfig categories reset` | Resets the individual category configuration to the server default. |
| `/sortingconfig pattern <...>` | Configures and overrides the patern for the executing player. For more click here: [Pattern](Pattern)|
| `/sortingconfig chatNotification <true/false>` | Overrides the sorting notifiaction activitys server default for the executing player |
| `/sortingconfig refill <blocks/consumables/breakables> <true/false>` | activates or deactivates the autorefill for blocks/consumables/breakables by overwriting the server default for the executing player|
| `/sortingconfig refill <true/false>` | activates or deactivates the autorefill for blocks and consumables and breakables by overwriting the server default for the executing player|
| `/sortingconfig reset` | resets the configuration of the execution player |
| `/sortingcondig sortingSound <true/false>` | Overrides the sorting sound activitys server default for the executing player |
| `/sortingconfig ClickSort <true/false>` | Sets the individual configuration for the click sort feature. |

## Permissions
| Permission |  Description  |
|----------|:-------------:|
| `chestcleaner.cmd.sortingconfig.*` | parent permission for sortingconfig |
| `chestcleaner.cmd.sortingconfig.categories` | allow a player to override the category order for themself using the /sortingconfig categories command |
| `chestcleaner.cmd.sortingconfig.categories.reset` | allow a player to use the command /sortingconfig categories reset |
| `chestcleaner.cmd.sortingconfig.setautosort` | allow a player to override the autosort toggle for themself using the /sortingconfig autosort command |
| `chestcleaner.cmd.sortingconfig.setchatnotification` | allow a player to toggle the chat sorting notification. |
| `chestcleaner.cmd.sortingconfig.setsortingsound` | allow a player to toggle the sorting sound |
| `cmd.sortingconfig.reset` | allow a player to reset her/his configuration |
| `chestcleaner.cmd.sortingconfig.pattern` | allow player to override the sorting pattern for themself using the /sortingconfig pattern command |
| `chestcleaner.cmd.sortingconfig.refill.blocks` | allow a player to configure the autorefill of blocks. |
| `chestcleaner.cmd.sortingconfig.refill.breakables` | allow a player to configure the autorefill of breakbales. |
| `chestcleaner.cmd.sortingconfig.refill.consumables` |  allow a player to configure the autorefill of consumables. |
| `chestcleaner.cmd.sortingconfig.refill.*` | allow a player to configure all autorefills. |
| `chestcleaner.cmd.sortingconfig.clicksort` | Permission to execute: `/sortingadmin ClickSort <true/false>` |