## Sorting Patterns and Evaluators
A sorting pattern is the path how the algorithm puts the items into the inventory. A Evaluator evaluates the items while sorting. That means which item comes before another item. The difference between a sorting pattern and an evaluator is the evaluator is sorting the list of items and the sorting pattern is the way the items form the list are getting put into the inventory (Examples of Patterns: https://github.com/tom2208/ChestCleaner/wiki/Command-sortingconfig#sorting-patterns-with-ids).

## Syntax and Usage
* **/sortingconfig pattern _[PATTERN_ID]_** : Sets the sorting pattern of the player performing this command. It will not effect other players. Permissions of this Command: `chestcleaner.cmd.sortingconfig.pattern`

* **/sortingconfig evaluator _[EVALUATOR_ID]_** : Sets the evaluator of the player performing this command. It will not effect other players. Permission for this command: `chestcleaner.cmd.sortingconfig.evaluator`


## Sorting Patterns With IDs
_**PATTERN_ID: LEFT_TO_RIGHT_TOP_TO_BOTTOM**_

![ID: LEFT_TO_RIGHT_TOP_TO_BOTTOM](https://proxy.spigotmc.org/8de9ec5b33983c394d9aef4db7717871e520146c?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2Ff1e3%2Ff8jccby2zjaohlvzg.jpg)

_**PATTERN_ID: RIGHT_TO_LEFT_BOTTOM_TO_TOP**_

![ID: RIGHT_TO_LEFT_BOTTOM_TO_TOP](https://proxy.spigotmc.org/e87a313db7c3525c36150744ee30e1ec76c66ddb?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2F1760%2Frle71sr5y4ktivbzg.jpg)

_**PATTERN_ID: TOP_TO_BOTTOM_LEFT_TO_RIGHT**_

![ID: TOP_TO_BOTTOM_LEFT_TO_RIGHT](https://proxy.spigotmc.org/55b95c433be9be4acee2854f9e144ca29e3b8aca?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2F69ac%2F4g41bxcw40zelv4zg.jpg)

**_PATTERN_ID: BOTTOM_TO_TOP_LEFT_TO_RIGHT_**

![ID: BOTTOM_TO_TOP_LEFT_TO_RIGHT](https://proxy.spigotmc.org/8ae91abe288fdbfcbc44cfb8a39fb58a9432b2c3?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2F5cc2%2Fg6w538t4ndv3jbzzg.jpg)

## Evaluator
![](https://proxy.spigotmc.org/6c2bf66e34454fa32f69928b63082705e7c7a436?url=http%3A%2F%2Fwww.mediafire.com%2Fconvkey%2Fc4e5%2Fsw3qv1p7oi3d7olzg.jpg)

**_EVALUATOR_ID: BACK_BEGIN_STRING_** (top arrangement) Sorts the items alphabetically beginning with last character.

**_EVALUATOR_ID: BEGIN_BACK_STRING_** (bottom arrangement) Sorts the items alphabetically beginning at the first character.

## Admin Configuration
* **/sortingconfig adminconfig setdefaultpattern _[PATTERN_ID]_** : Sets the default sorting patter, that gets used if the player sets no preverence with /sortingconfig pattern.
Permission: `chestcleaner.cmd.sorting.config.admincontrol`

* **/sortingconfig adminconfig setdefaultevaluator _[EVALUATOR_ID]_** : Sets the default evaluator, that gets used if the player sets no preverence with /sortingconfig evaluator.
Permission: `chestcleaner.cmd.sorting.config.admincontrol`

## Example:
For patterns: `/sortingconfig pattern TOP_TO_BOTTOM_LEFT_TO_RIGHT`

For evaluators: `/sortingconfig evaluator BACK_BEGIN_STRING`