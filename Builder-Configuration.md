The Builder is very configurable with a file called 'config/rftools/userbuilder.json'. This file is empty but you can create it and add your own rules. The internal default file looks like this (and userbuilder.json follows the same format):

![](http://i.imgur.com/TBJ0UrC.png)

* The builder can move/swap tile entities but there is a rule system associated with this. First there is a predefined set of rules to control what tile entities are safe to move and the relative cost. There are three safety levels: ok, warn, and error. By default RFTools will not move tile entities with the 'error' tag associated with them as these are known to cause issues. Tile Entities that are tagged with 'warn' will move but may have some loss (Big Reactors have less fuel after moving for example).
* It is possible to configure the cost for moving tile entities. Vanilla mob spawners are by default 50 times more expensive while Thaumcraft nodes are 2000 times as expensive.
