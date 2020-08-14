## Description
This command lets the user make his individual configurations. This configurations overrides the server defaults you can configure with the `/sortingconfig` command (for more read [administration](Administration-2.1.0)).

## Commands
| Command  |  Description  |
|----------|:-------------:|
| `/sortingconfig autosort <true/false>` |  Overrides the autosort activitys server default for the executing player |
| `/sortingconfig categories <...>` | Configures and overrides the categories for the executing player. For more click here: [Categories](Categories-2.1.0)|
| `/sortingconfig pattern <...>` | Configures and overrides the patern for the executing player. For more click here: [Pattern](Pattern-2.1.0)|
| `/sortingconfig chatNotification <true/false>` | Overrides the sorting notifiaction activitys server default for the executing player |
| `/sortingconfig refill <blocks/consumables/breakables> <true/false>` | activates or deactivates the autorefill for blocks/consumables/breakables by overwriting the server default for the executing player|
| `/sortingconfig refill <true/false>` | activates or deactivates the autorefill for blocks and consumables and breakables by overwriting the server default for the executing player|
| `/sortingconfig refill` | resets the configuration of the execution player |
| `/sortingcondig sortingSound <true/false>` | Overrides the sorting sound activitys server default for the executing player |

## Permissions
| Permission |  Description  |
|----------|:-------------:|
| `chestcleaner.cmd.sortingconfig.*` | parent permission for sortingconfig |
| `chestcleaner.cmd.sortingconfig.categories` | allow player to override the category order for themself using the /sortingconfig categories command |
| `chestcleaner.cmd.sortingconfig.setautosort` | allow player to override the autosort toggle for themself using the /sortingconfig autosort command |
| `chestcleaner.cmd.sortingconfig.setchatnotification` | allow player to toggle the chat sorting notification. |
| `chestcleaner.cmd.sortingconfig.setsortingsound` | allow player to toggle the sorting sound |
| `cmd.sortingconfig.reset` | allow player to reset her/his configuration |