## General Setup
* We are using Java 1.8 (higher should be fine).
* We are using the Spigot 1.13 API (the plugin runs on 1.13, 1.14 and 1.15 without problems).
* We use [JavaDoc standards](https://www.oracle.com/technetwork/java/javase/documentation/index-137868.html) to comment our code (https://en.wikipedia.org/wiki/Javadoc)

## Package and File Explainations
chestcleaner/
     - commands/
     - config/
     - listeners/
           - DataLoadingListener.java
           - RefillListener.java
           - SortingListener.java
     - main/
     - playerdata/
     - sorting/
           - evaluator/
     - timer/
     - utils
           - messages/