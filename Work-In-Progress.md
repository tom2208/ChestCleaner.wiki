# New Command Structure
**cleaninventory**
* `/cleaninventory` for player
* `/cleaninventory <x> <y> <z>` for player, clean block at pos
* `/cleaninventory <x> <y> <z> <world>` clean block at pos in world

**cleaningitem**
* `/cleaningitem get` for player, get cleaningitem
* `/cleaningitem set` for player, set cleaningitem to item in hand
* `/cleaningitem name` get cleaningitem name
* `/cleaningitem name <name>` set cleaningitem name
* `/cleaningitem lore` get cleaningitem lore
* `/cleaningitem lore <name>` set cleaningitem lore
* `/cleaningitem give <player/@a>` give entity cleaningitem
* `/cleaningitem active` get cleaningiteam active
* `/cleaningitem active <true/false>` set cleaningitem active
* `/cleaningitem durabilityLoss` get durabilityLoss active
* `/cleaningitem durabilityLoss <true/false>` set durabilityLoss active
* `/cleaningitem eventDetectionMode` get eventDetectionMode active
* `/cleaningitem eventDetectionMode <true/false>` set eventDetectionMode active

**blacklist**
* `/blacklist <sorting/inventory> list` get blacklist
* `/blacklist <sorting/inventory> list <page>` get blacklist
* `/blacklist <sorting/inventory> clear` clear blacklist
* `/blacklist <sorting/inventory> add` add item in hand to blacklist
* `/blacklist <sorting/inventory> add <name>` add item to blacklist
* `/blacklist <sorting/inventory> remove` remove item in hand from blacklist
* `/blacklist <sorting/inventory> remove <name>` remove item from blacklist

**sortingconfig**
* `/sortingconfig pattern` get sortingpattern for player
* `/sortingconfig pattern <name>` set sortingpattern for player
* `/sortingconfig categories` get category order for player
* `/sortingconfig categories list` get all available categories
* `/sortingconfig categories set <name,name,name,..>` set category order for player
* `/sortingconfig autosort` get autosort for player
* `/sortingconfig autosort <true/false>` set autosort for player

**sortingadmin**
* `/sortingadmin pattern` get default sortingpattern
* `/sortingadmin pattern <name>` set default sortingpattern
* `/sortingadmin categories` get default category order
* `/sortingadmin categories set <name,name,..>` set default category order
* `/sortingadmin categories addFromBook` add category from book in hand
* `/sortingadmin categories getAsBook <name>` get category as book
* `/sortingadmin autosort` get default autosort
* `/sortingadmin autosort <true/false>` set default autosort
* `/sortingadmin cooldown` get cooldown time
* `/sortingadmin cooldown set <int>` set cooldown time
* `/sortingadmin cooldown active` get cooldown active
* `/sortingadmin cooldown active <true/false>` set cooldown active
