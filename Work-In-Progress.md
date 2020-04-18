# New Command Structure

**cleaninventory**

| Command | Description |
| --- | --- |
| `/cleaninventory` | for player, clean block the player is looking at (12 block radius)
| `/cleaninventory <x> <y> <z>` | for player, clean block at location
| `/cleaninventory <x> <y> <z> <world>` | clean block at location in world

**cleaningitem**

| Command | Description |
| --- | --- |
| `/cleaningitem get` | for player, get a cleaningitem
| `/cleaningitem set` | for player, set the cleaningitem to the item in hand
| `/cleaningitem name` | get the cleaningitem name
| `/cleaningitem name <name>` | set the cleaningitem name, same item without name won't function
| `/cleaningitem lore` | get the cleaningitem lore
| `/cleaningitem lore <name>` | set the cleaningitem lore, same item without lore won't function
| `/cleaningitem give <player/@a>` | give player or all players a cleaningitem
| `/cleaningitem active` | get the value for the cleaningiteam active toggle
| `/cleaningitem active <true/false>` | set the value for the cleaningitem active toggle
| `/cleaningitem durabilityLoss` | get the durabilityLoss active toggle
| `/cleaningitem durabilityLoss <true/false>` | set the durabilityLoss active toggle
| `/cleaningitem eventDetectionMode` | get the eventDetectionMode active toggle
| `/cleaningitem eventDetectionMode <true/false>` | set the eventDetectionMode active toggle

**blacklist**

| Command | Description |
| --- | --- |
| `/blacklist <sorting/inventory> list` | get the respective blacklist
| `/blacklist <sorting/inventory> list <pageNr>` | get the respective blacklist page
| `/blacklist <sorting/inventory> clear` | clear the respective blacklist
| `/blacklist <sorting/inventory> add` | add the item in hand to the respective blacklist
| `/blacklist <sorting/inventory> add <name>` | add the item to the respective blacklist
| `/blacklist <sorting/inventory> remove` | remove the item in hand from the respective blacklist
| `/blacklist <sorting/inventory> remove <name>` | remove the item from the respective blacklist

**sortingconfig**

| Command | Description |
| --- | --- |
| `/sortingconfig pattern` | get the sortingpattern for the player
| `/sortingconfig pattern <pattern>` | set the sortingpattern for the player
| `/sortingconfig categories` | get the category order for the player
| `/sortingconfig categories list` | get all available categories
| `/sortingconfig categories set <name,name,name,..>` | set the category order for the player
| `/sortingconfig autosort` | get the autosort toggle for the player
| `/sortingconfig autosort <true/false>` | set the autosort toggle for player

**sortingadmin**

| Command | Description |
| --- | --- |
| `/sortingadmin pattern` | get the default sortingpattern
| `/sortingadmin pattern <pattern>` | set the default sortingpattern
| `/sortingadmin categories` | get the default category order
| `/sortingadmin categories set <name,name,..>` | set the default category order
| `/sortingadmin categories addFromBook` | add a category from the book in hand
| `/sortingadmin categories getAsBook <name>` | get a category as a book
| `/sortingadmin autosort` | get the default autosort toggle
| `/sortingadmin autosort <true/false>` | set default autosort toggle
| `/sortingadmin cooldown` | get the sorting cooldown time
| `/sortingadmin cooldown set <int>` | set the sorting cooldown time
| `/sortingadmin cooldown active` | get the cooldown active toggle
| `/sortingadmin cooldown active <true/false>` | set the cooldown active toggle


# Categories
Categories replace the old Evaluator. They can be configured and added by the user to make a custom sorting system.

Categories work internally by sequentially subdividing the inventory into smaller parts. The resulting parts of the first category are fed into the second category, those parts into the third, and so on. The new part is always put infront of the part it was separated from. 

A Category mustn't necessarily create a new part. If no item matches, nothing will happen. Additionally some Built-In Categories (eg. all Alpha* Categories) and all MasterCategories do not create new parts, but only rearrange the items within existing parts.

See the examples for a visual explanation.

## Types
* Built-in Categories
* Configurable Categories
  * WordCategory
  * ListCategory
  * MasterCategory

### Built-in Categories
* doesn't create new parts
    * alpha_asc
    * alpha_desc
    * alpha_back_asc
    * alpha_back_desc
* creates new parts if applicable
    * is_block
    * is_item
    * is_edible
    * is_fuel
    * is_flammable

### WordCategory
A WordCategory is defined by a word/text. Items which contain that word in their name will be separated into a new part.

### ListCategory
A ListCategory is defined by an ordered list of exact Item names. Items present in the list will be separated into a new part, sorted by their respective position defined in the list. 

### MasterCategory
A MasterCategory is defined by an ordererd list of other category names. The Items will be fed through all subcategories defined by the MasterCategory, however the resulting parts will all be merged back to one part. MasterCategories may contain other MasterCategories. 
See Example 2 for a visual explanation.

### Example 1
![Images/tutorial_lists.png](Images/tutorial_lists.png)
* Notes
    * AlphaAsc - notice that the Built-In AlphaAsc Category doesnt create any new parts. It simply orders the items in the existing part(s). Creating a category for each letter would be counterproductive.
    * StoneWord - notice that the stone gets separated from the StoneList part. Granite and Diorite don't, as they don't contain "stone" in their name. In the end it doesn't make a difference in this case, but it shows how all three previous parts get subdivided and we end up with six new parts, which all get fed individually into the RedstoneList Category.
    * StairWord - notice that there are two stair parts, not one. That is because the StoneWord Category already separated a couple of stairs into their own part, along with the other "stone" blocks, that were not on the StoneList. In Example 2 we see how to prevent that using a MasterCategory.

### Example 2
![example MasterCategory](Images/tutorial_master.png)
* Notes
    * StoneMaster - MasterCategories don't subdivide the existing categories. However they still sort the items inside them, according to their defined subcategories. So it's as if we took the Result from the StoneWord Category, from Example 1, and merged it back to the two parts we got from the IsBlock Category. 
