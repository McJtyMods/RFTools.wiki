# Items

* [[Machine Frame|RFTools Machine Frame]]: the basis for all machines in this mod
* [[RF Monitor|RFTools RF Monitor]]: check if another machine has sufficient RF in it
* [[Crafter|RFTools Crafter]]: a powerful crafting machine
* [[Storage Scanner|RFTools Storage Scanner]]: find your items quickly
* [[Power Relay|RFTools Power Relay]]: turn on/off parts of your RF network on demand




# Machine Frame

The basic block which is needed for all machines in this mod is the Machine Frame which is crafted as follows:

![](http://i.imgur.com/G519mWq.png)

***

# RF Monitor

The RF Monitor is a block that you place in the world and that can examine a nearby (currently 3x3x3 area around the monitor) block and give a visual indication of how much RF is left in that block. This block can also give out redstone signals in case the RF in the monitored block is too low or too high. You can use this redstone signal with the Power Relay (see below) to control parts of your RF network. You can craft this block with the following recipe:

![](http://i.imgur.com/OQoKQIT.png)

Here is how it looks in game:

![](http://i.imgur.com/6nfiHP8.png)

***

# Crafter

The Crafter is a powerful automatic crafting machine that can handle up to eight different recipes in a single block. It can be used to craft multiple items independent from each other or else it can be used for more complicated multi-step crafting recipes. By default it uses 100 RF for every crafting cycle (where it does all crafting operations in one step).

To make the first tier of this crafter you have to use the following recipe:

![](http://i.imgur.com/bKyUG6a.png)

The Crafter UI looks like this:

![](http://i.imgur.com/2iQB3Jw.png)

This is the GUI of a tier 3 crafter which supports up to 8 recipes. In this case all 8 recipes are set up and this machine will produce octuple compressed cobblestone given a steady input of cobblestone (which in this setup was given by a cobble generator from extra utilities). All steps in this crafting recipe are internal which means that they all go to the internal buffer except for the last step which is the one that produces the final octuple compressed cobblestone. That one will be extracted out by a pipe to a nearby chest. This is just an example, you can make many other setups with this.

With the 'Keep' button you can toggle between two modes. With 'Keep' the crafter will never consume the last item out of a slot in the internal inventory. That way you can be sure that it is always possible to pipe in new items. If you use 'All' then all items can be consumed. Important note! These two buttons are per recipe! So make sure to first select a recipe and then select the right modes to use for that recipe!

The crafter also has a redstone mode (button below which can be set to 'ignore', 'off', or 'on') and it also has a speed mode which is set to slow by default. In slow mode it does a cycle (all eight crafting recipes) every tick which is still rather fast. If you don't have sufficient energy then it is recommended to use slow mode as that consumes less energy.

The crafter uses 100 RF per tick for every crafting cycle but this can be changed in the config.

***

# Storage Scanner

The Storage Scanner is a block that can scan the surrounding area for inventories (chests, furnaces, other devices, basically anything that can hold items) and show them in a list. You can then select an inventory in that list and it will display the contents of that inventory. Scanning the environment uses energy and can take a while if you select a big radius. It also uses RF to perform this scan.

To make this storage scanner you have to use the following recipe:

![](http://i.imgur.com/eMAevuV.png)

The Storage Scanner UI looks like this:

![](http://i.imgur.com/WOYiqUE.png)

The top list shows all the inventories that it could find. To get this list you need to press the 'Scan' button. It will scan a box with the radius indicated with the slider. With the slider set to 4 (as in this screenshot) it will scan a rectangular area of 9x9x9. Note that one of the items in the list is marked as 'REMOVED'. This means that there was an inventory at that location but it was later removed. If you see something like this you should perform the scan again to update the list of inventories.

If the machine does not have enough energy to complete the scan it will pause and resume as soon as there is enough energy. You can also stop the scan at any point and restart it later.

You can then select an inventory in the top list to get a list of items in the bottom list.

With the text field below you can search for items in all inventories that it knows about. It will hilight all inventories containing an item that matches a part of that name with a yellow color. In the example above it hilights all inventories that contains something that has the word 'stone' in it.

In addition to all this you can also doubleclick on an inventory in the list. That will close the window and the inventory block will be hilighted for 5 seconds (configurable) so you can find out where it is.

***

# Power Relay

The Power Relay allows you to control how much RF to output based on a redstone signal. In its GUI you can set the amount of RF/tick to give in case redstone signal is off and also in case redstone signal is on. Typically you would use 0 in case the redstone signal is off and some other value in case the redstone signal is on. You can use this in combination with the RF Monitor to turn off a portion of your RF network in case power is low. For example, to turn off ore processing machines.

You can craft this block with the following recipe:

![](http://i.imgur.com/mVlcAEN.png)

Here is a screenshot of the user interface:

![](http://i.imgur.com/lq6OKCq.png)