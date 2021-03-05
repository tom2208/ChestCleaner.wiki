# Introduction

## How to add Categories?
Copy the category descriptions into a book. You have to copy each page seperatly. After that do not sign the book just hold it in your main hand and use the command: `/sortingadmin categories addFromBook`.

# Categories
## Overview
* [Useful master categories MCv.1.16](#useful-master-categories-mc-v-116)
    * [RedstoneMaster](#redstonemaster---a-category-to-sort-redstone-stuff)

## Useful Master Categories (MC v. 1.16)
### RedstoneMaster - A Category to sort redstone stuff
![RedstoneMaster](https://github.com/tom2208/ChestCleaner/blob/master/gifs/RedstoneMaster_v1.16.png?raw=true)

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