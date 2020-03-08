## General Setup
* We are using Java 1.8 (higher should be fine).
* We are using the Spigot 1.13 API (the plugin runs on 1.13, 1.14 and 1.15 without problems).
* We use [JavaDoc standards](https://www.oracle.com/technetwork/java/javase/documentation/index-137868.html) to comment our code (https://en.wikipedia.org/wiki/Javadoc)

## Package and File Explainations
- chestcleaner/
     - commands/
           - BlackListCommand.java
           - CleaningItemCommand.java
           - CleanInventoryCommand.java
           - SortingConfigCommand.java
           - TimerCommand.java
     - config/
           - Config.java
     - listeners/
           - DataLoadingListener.java
           - RefillListener.java
           - SortingListener.java
     - main/
           - Main.java
           - UpdateChecker.java
     - playerdata/
           - PlayerData.java
           - PlayerDataManager.java
     - sorting/
           - AmountSorter.java
           - InventorySorter.java
           - Quicksort.java
           - SortingPattern.java
           - evaluator/
                 - BackBeginStringEvaluator.java
                 - BeginBackStringEvaluator.java
                 - Evaluator.java
                 - EvaluatorType.java
     - timer/
           - Counter.java
           - Timer.java
     - utils
           - BlockDetector.java
           - InventoryConverter.java
           - InventoryDetector.java
           - MaterialListUtils.java
           - messages/
                 - MessageID.java
                 - MessageSystem.java
                 - MessageType.java
                 - StringTable.java