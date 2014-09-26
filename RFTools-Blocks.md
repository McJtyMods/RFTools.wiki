# Machine Frame

The basic block which is needed for all machines in this mod is the Machine Frame which is crafted as follows:

![](http://i.imgur.com/G519mWq.png)

# RF Monitor

The RF Monitor is a block that you place in the world and that can examine a nearby (currently 3x3x3 area around the monitor) block and give a visual indication of how much RF is left in that block. This block can also give out redstone signals in case the RF in the monitored block is too low or too high. You can craft this block with the following recipe:

![](http://i.imgur.com/OQoKQIT.png)

Here is how it looks in game:

![](http://i.imgur.com/6nfiHP8.png)

# Crafter

The Crafter is a powerful automatic crafting machine that can handle up to eight different recipes in a single block. It can be used to craft multiple items independent from each other or else it can be used for more complicated multi-step crafting recipes. By default it uses 100 RF for every crafting operation.

To make this crafter you have to use the following recipe:

![](http://i.imgur.com/bKyUG6a.png)

The Crafter UI looks like this:

![](http://i.imgur.com/a4jyCQ5.png)

In this example you can see two recipes. One for making wood planks out of wood and one for making chests out of that wood. The first recipe is set to 'Int' mode which means that the resulting wooden planks will go to the input inventory (the blue area). That means that these wooden planks can be used for subsequent steps (in this case the chest). The Chest recipe will output to the orange output buffer from where it can extracted by pipes.

With the 'Keep' button you can toggle between two modes. With 'Keep' the crafter will never consume the last item out of a slot in the internal inventory. That way you can be sure that it is always possible to pipe in new items. If you use 'All' then all items can be consumed.

The crafter uses 100 RF per tick for every crafting operation but this can be changed in the config.

# Storage Scanner

The Storage Scanner is a block that can scan the surrounding area for inventories (chests, furnaces, other devices, basically anything that can hold items) and show them in a list. You can then select an inventory in that list and it will display the contents of that inventory. Scanning the environment uses energy and can take a while if you select a big radius. It also uses RF to perform this scan.

To make this storage scanner you have to use the following recipe:

![](http://i.imgur.com/PtgB9fV.png)

The Storage Scanner UI looks like this:

![](http://i.imgur.com/82hJWmC.png)

The top list shows all the inventories that it could find. To get this list you need to press the 'Scan' button. It will scan a box with the radius indicated with the slider. With the slider set to 4 (as in this screenshot) it will scan a rectangular area of 9x9x9.

If the machine does not have enough energy to complete the scan it will pause and resume as soon as there is enough energy. You can also stop the scan at any point and restart it later.

You can then select an inventory in the top list to get a list of items in the bottom list. In the future I also plan to add a feature to let you search for items by name. That way you will be able to use this device to find an item in any of the hundreds of chests that you have around you.

