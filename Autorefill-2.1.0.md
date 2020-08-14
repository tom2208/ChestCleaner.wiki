* [Description](#description)
* [Permissions](#permissions)
* [Config](#config)

## Description
You can get blocks and consumables automatically refilled in the hotbar or extra-slot. This can be configured in the config.yml and will be active/inactive for the whole server. If it is active, you can deny people this feature by revoking the `chestcleaner.autorefill.blocks` and/or `chestcleaner.autorefill.consumables` permission for that player.


## Permissions
By default all players have these permissions.
* `chestcleaner.autorefill.blocks` 
    * allow player to get blocks refilled.
* `chestcleaner.autorefill.consumables` 
    * allow player to get consumables refilled.
* `chestcleaner.autorefill.*` 
    * allow player to get blocks and consumables refilled.

## Config
* the refill settings are saved/configured in config.yml and are valid for all players on the server. Players can not overwrite it. This is handled with permissions
```
default:
  refill:
    blocks: true
    consumables: true
    breakables: true
```
    

