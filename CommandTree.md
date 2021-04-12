## The Problem this Datastructure should solve
While implenting we got confronted with a repeating pattern of code: Some nested-ifs to assign the functionality to the right subcommand; syntax error messaging needed a high amount of hard-coding; the TabComplition for every new command was a very similar thing too.

## Solution: The CommandTree datastructure
Our solution is a tree structure for the commands. Every node represents a subcommand thus a command a CommandSender wants to execute would be a path on the command tree. I will elaborate it by using a cutout of the CommandTree of our CleaningItemCommand class.

![CommandTree Example: CleaningItemCommand](https://github.com/tom2208/ChestCleaner/blob/master/gifs/commandTreeExample.PNG?raw=true)

There are several types of nodes:
> executable node: short executables; colored blue; idicates an executable command. That means if a player trys to execute a command the algorithm goes through the CommandTree and if it ends on an executable command it will try to execute it.