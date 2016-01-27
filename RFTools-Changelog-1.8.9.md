### 4.20beta14:
* Added /rfttp tp and list commands
* Added a new method to remove all destinations from a dimension

### 4.20beta12:
* Fixed a problem that the storage and filter slots were no longer accessible except with shift-click
* Fixed scaling of many models in rftools when holding them in your hand (3rd person view)
* The buttons to navigate in the manual work again
* Fixed a crash that sometimes occured when someone was standing on the matter transmitter

### 4.20beta11:
* Added forgotten recipes for the manual and smart wrench
* Fixed model and textures for machine frame and block
* Added API for teleportation system meant for the RFTools Dimensions addon
* The screen now correctly restores OpenGL state (meaning water no longer turns dark and some chests no longer turn inside-out)
* Fixed tooltips for items in the modular storage block GUI
* Dimensional ore now comes in three variations: normal, nether, and end.
* Dimensional Shards are now part of RFTools. If RFTools Dimensions is not present then a hard crafting recipe is enabled by default and the shard ores will spawn in the nether and the end. If RFTools Dimensions is present this does not happen unless you configure it.
* By default RFTools will perform retrogen on the dimensional shard ore. This can be disabled if needed.
* Renamed main.cfg -> rftools.cfg
* Ported the Machine Infuser from 1.7.10
* The coal generator is now infusable and if fully infused will produce twice as much power (120 RF/tick) and last 50% longer on the same coal.
* The coal generator WAILA tooltip now shows how much power is generated.
* The screen WAILA tooltip is less verbose and now only shows [NOT CONNECTED] and/or [NO POWER] if something is wrong.
* Added the creative only shard wand to fully infuse a machine.

### 4.20beta8:
* Fixed the rendering of the screen item so it no longer causes the screen to darken inside JEI.
* Fixed the modular storage so that you can actually take out items.
* Work on Modular Storage block rendering (the front cover). It should now be completely correct
* The logic blocks and wireless redstone system from 1.7.10 are ported: counter, sequencer, timer, redstone transmitter, and the redstone receiver.
* The screen modules that are related to those are ported: redstone module, button module, and counter module. That means interactive screens are back.
* Standing inside a big screen will no longer suffocate you.
* The coal generator is no longer able to generate RF out of any random item you pipe into it.

