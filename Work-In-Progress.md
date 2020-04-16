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
* `/blacklist <sorting/inventory> list <pageNr>` get blacklist
* `/blacklist <sorting/inventory> clear` clear blacklist
* `/blacklist <sorting/inventory> add` add item in hand to blacklist
* `/blacklist <sorting/inventory> add <name>` add item to blacklist
* `/blacklist <sorting/inventory> remove` remove item in hand from blacklist
* `/blacklist <sorting/inventory> remove <name>` remove item from blacklist

**sortingconfig**
* `/sortingconfig pattern` get sortingpattern for player
* `/sortingconfig pattern <pattern>` set sortingpattern for player
* `/sortingconfig categories` get category order for player
* `/sortingconfig categories list` get all available categories
* `/sortingconfig categories set <name,name,name,..>` set category order for player
* `/sortingconfig autosort` get autosort for player
* `/sortingconfig autosort <true/false>` set autosort for player

**sortingadmin**
* `/sortingadmin pattern` get default sortingpattern
* `/sortingadmin pattern <pattern>` set default sortingpattern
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


# Categories
Categories replace the old Evaluator. They can be configured and added by the user to make a custom sorting system.
Categories work internally by sequentially subdividing the inventory into smaller "categories".
For Example the the is_fuel Category will subdivide one existing category into two smaller ones. One of the new categories will contain all Items that can be used as fuel, and the other category will contain all Items that cannot be used as fuel. Those two categories will then both be individually fed into the next Category, and so on. 

## Types
* Built-in Categories
* Configurable Categories
  * WordCategory
  * ListCategory
  * MasterCategory

### Built-in Categories
* alpha_asc
* alpha_desc
* alpha_back_asc
* alpha_back_desc
* is_block
* is_item
* is_edible
* is_fuel
* is_flammable

### WordCategory
A WordCategory is defined by a word/text. Any Item which contains that word in its name will be separated into one category, and all other Items into another category. The category with Items containing the word is sorted before the category with Items not containing the word.

### ListCategory
A ListCategory is defined by an ordered list of Item names. Any Item in the list will be separated into one category, and all other items into another category. The Items in the first category are sorted by their respective position defined in the list. That category is sorted before the category with Items not in the list.

### MasterCategory
A MasterCategory is defined by an ordererd list of other category names. It is a way to abstract the complexity of a sorting algorithm. The Items will be fed through all categories defined by the MasterCategory, but not split up into multiple categories. MasterCategories may contain other MasterCategories. 