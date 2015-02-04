* Make the Storage Scanner a bit faster. Now it takes ages to scan a 20x20x20 area
* Animate front cover of crafter if it is busy crafting
* Global config factor to lower/increase costs globally
* Make a Fluid Monitor block similar to the RF Monitor Block
* To allow mods like funky locomotion to move the transmitter and receiver a checkbox to the UI of those blocks could be added to enable a check to see if they are still where they think they should be. Or perhaps based on a redstone signal.
* More precision for the RF monitor in its display (i.e. more then just 5 steps)
* Endergenic feeder: insert food and RF -> you get food (half the nutrition value)
* Animate front cover of storage scanner if it is busy scanning
* Add a fast/slow option to the storage scanner to enable a 'fast' mode that uses more energy but goes a lot faster
* Some kind of RF based auto-defense system.
* An RF based audio alarm (can be used in combination with dimension monitor for example).
* An entity/player detector (can be used in combination with the alarm above).
* Added different tiers of shields to support shields that can handle more shield blocks (bigger shields).
* Improve the visuals of the matter transmitter beam.
* New 'energy transmitter' block that can send RF directly into machines. This would add a percentage loss based on distance to the machine.
* Some type of wireless redstone.
* More logic blocks (also possibly using wireless redstone). For example, a counter. Emit a pulse if a certain amount of pulses has been reached.
* RF Based chunk loader.
* A modular environmental control block. This block would affect a certain range around it. Need RF and add buffs to all players in that range. Think of this as a more powerful and RF based beacon. Some possible buffs are:
    * Flight ability
    * Regeneration
    * Saturation
    * Night vision
    * Haste
    * Speed
* Matter Receiver enhancements:
    * Add a way to mark receivers as 'favorite' so they stand out more in the list
* Single charge teleporter item. An item that has to be charged and allows you to do a single teleport to a preset matter receiver.
* Screen system:
    * Support multi-block screens (i.e. 2x2 screens)
    * Dimension Map module: show map of area around spawn point in dimension
    * Map module: show map of a selected area
    * 3D Render module: nice to have but somewhat more complicated. Show a 3D render of an area. Possibly tied to a camera system.
    * OpenComputers/ComputerCraft modules
    * Modules for other mods like RotaryCraft/Big Reactors, ...
    * Finish implementation of the inventory module. Possibly based on slot index in selected inventory.
* Dimension features:
    * Allow turning off the dimension builder with a redstone signal.
    * Animated plasma skies if I can find an efficient way to do that
    * Integrate with Recurrent Complex mod to add ruined cities to some dimensions.
    * Dimlet to make a safer and closed spawn platform.
    * Biome asorber
    * Add a new mechanic to decompose dimlets into parts and construct new dimlets out of them. Using this system you will be able to craft any dimlet in existance but you will have to deconstruct other dimlets for this. For example, to make a rarity 5 dimlet you will at the very least have to deconstruct one other rarity 5 dimlet.


Done:
* Add scrollwheel support in the GUI of many RFTools machines.
* RF Network Monitor enhancements:
    * Add a filter to only show blocks within a certain distance or name.
    * Add a sorting option.
* Matter Receiver enhancements:
    * Sort the list of receivers.
* Dimension features:
    * Add a filter to only show receivers you have access too (in the dialing device) -> you only see the receivers you have access too provided the dimension of the receiver is loaded.
    * Shallow Ocean Feature: adds a shallow ocean (level 30 or so) to void type worlds (void, island, islands, plateaus, chaotic and grid)
    * Flooded Cavern terrain type: new type of cavern that is completely filled with some fluid.
