## The Problem this Datastructure should solve
While implenting we got confronted with a repeating pattern of code: Some nested-ifs to assign the functionality to the right subcommand; syntax error messaging needed a high amount of hard-coding; the TabComplition for every new command was a very similar thing too.

## Solution: The CommandTree datastructure
Our solution is a tree structure for the commands. Every node represents a subcommand thus a command a CommandSender wants to execute would be a path on the command tree. I will elaborate it by using a cutout of the CommandTree of our CleaningItemCommand class.

![CommandTree Example: CleaningItemCommand](https://github.com/tom2208/ChestCleaner/blob/master/gifs/commandTreeExample.PNG?raw=true)

There are several types of nodes:

* _**type node**_: indicated with `type:<label>` in the image; this node checks if the argument can be interpreted as a special type (eg. BlacklistType, Player, String, Float)

*  _**executable node**_: short executables; colored blue; idicates an executable command. That means if a player trys to execute a command the algorithm goes through the CommandTree and if it ends on an executable command it will try to execute it (This would work for `/cleaningitem get`). This node can be a type node too.

* _**definite execute node**_: colored yellow; these nodes are similar to the executables but this node will not only execute if the alogrith ends here it further forces the alogirth ending and executing the command. This is useful for commands that need texts as an argument. In our example we got the command `/cleaningitem name <name>` a space would result in a new argument thus in an sytax error if the text is long enough. This node can be a type node too.

* _**neutral node**_: short neutrals; colored white; these nodes can not be executed if the algorith end on them and would result in an synatax error message sent to the CommandSender. An example for this node is `active`. (in our code this nodes is an executable too and sets the status of the cleaning item being active or not but we change that for our explanation)