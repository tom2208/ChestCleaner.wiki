# Introduction

## How to add Categories?
Copy the category descriptions into a book. You have to copy each page seperatly. After that do not sign the book just hold it in your main hand and use the command: `/sortingadmin categories addFromBook`.

# Overview
* [Useful master categories MCv.1.16](#useful-master-categories-mc-v-116)
    * [RedstoneMaster](#redstonemaster---a-category-to-sort-redstone-stuff)
    * [ToolsMatSortedList](#toolsmatsortedlist---to-sort-your-tools)
    * [FoodList](#foodlist--to-sort-your-food)
# Useful Categories (MC v. 1.16)
## RedstoneMaster - A Category to sort redstone stuff
![RedstoneMaster](https://github.com/tom2208/ChestCleaner/blob/master/assets/png/RedstoneMaster_v1.16.png?raw=true)

**You have to add the following categories for that:**

#### PressurePlateWord Category:
```
==: WordCategory
name: PressurePlateWord 
word: pressure_plate
```
#### ButtonWord Category
```
==: WordCategory
name: ButtonWord
word: button 
```
#### SubRedstoneList Category
Page 1:
```
==: ListCategory
name: SubRedstoneList
list:
- redstone_torch
- lever
- tripwire_hook
- daylight_detector
- target
- redstone_block
- slime_block
- honey_block
- observer
- piston
- sticky_piston
```
Page 2:
```
- note_block
- redstone
- repeater
- comparator
- tnt
- redstone_lamp
- dropper
- dispenser
- hopper
- trapped_chest
```
#### TrapdoorWord Category
```
==: WordCategory
name: TrapdoorWord
word: trapdoor 
```
####  FenceGateWord Category
```
==: WordCategory
name: FenceGateWord
word: fence_gate
```
####  DoorWord Category
```
==: WordCategory
name: DoorWord
word: _door 
```
####  RedstoneMaster Category
This is the final category you should use.
```
==: MasterCategory
name: RedstoneMaster
list:
- PressurePlateWord
- ButtonWord
- SubRedstoneList
- TrapdoorWord
- FenceGateWord
- DoorWord
```

## ToolsMatSortedList - to sort your Tools
![](https://github.com/tom2208/ChestCleaner/blob/master/assets/png/toolsMatSortedList.png?raw=true)

First page:
```
==: ListCategory
name: ToolsMatSortedList
list:
- wooden_pickaxe
- wooden_axe
- wooden_shovel
- wooden_hoe
- stone_pickaxe
- stone_axe
- stone_shovel
- stone_hoe
- iron_pickaxe
- iron_axe
```
Second page:
```
- iron_shovel
- iron_hoe
- golden_pickaxe
- golden_axe
- golden_shovel
- golden_hoe
- diamond_pickaxe
- diamond_axe
- diamond_shovel
- diamond_hoe
- netherite_pickaxe
- netherite_axe
- netherite_shovel
- netherite_hoe
```
Third Page:
```
- shears
- fishing_rod
- flint_and_steel
- compass
- clock
```
## FoodList- to sort your Food
![](https://github.com/tom2208/ChestCleaner/blob/master/assets/png/FoodList.png?raw=true)

First page:
```
==: ListCategory
name: FoodList
list:
- porkchop
- cooked_porkchop 
- beef
- cooked_beef
- chicken
- cooked_chicken
- mutton
- cooked_mutton
- rabbit
- cooked_rabbit
- salmon 
```
Second page:
```
- cooked_salmon
- cod
- cooked_cod
- rotten_flesh
- potato
- baked_potato
- carrot
- golden_carrot
- beetroot
- apple
- golden_apple
- enchanted_golden_apple
```
Third page:
```
- melon_slice
- sweet_berries
- dried_kelp
- beetroot_soup
- rabbit_stew
- mushroom_stew
- bread
- honey_bottle
- cookie
- pumpkin_pie
- cake
```