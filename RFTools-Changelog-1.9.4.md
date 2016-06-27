### 4.67:
* Doubled the default powercell capability (from 500000 to 1000000 and from 2M to 4M for the advanced powercell) because the default was a bit too low given the high cost and difficulty of the powercell
* Power consumption for the elevator has changed. It is now based on traveled distance and checked at the beginning of the operation. That way the elevator will no longer get in a weird status when it runs out of power while moving

### 4.66:
* Added more debugging options for TOP display for the endergenic generator
* Support for TOP for the sequencer and the ender monitor
* Fixed a bug with the ender monitor block not working when it was placed vertically on top of the endergenic generator
* Fixed an issue with the logic blocks sometimes trying to access properties on air. This could cause rare and non-reproducable client-side crashes

### 4.65:
* For The One Probe the endergenic generator will now give better statistics
* New solid top and bottom dome shapes for the builder (non solid versions already existed)

### 4.64:
* Fixed collision for logic blocks so they have proper collision detection and you no longer get hurt when walking into them
* Added protection for the situation where you have the storage tablet open and somehow it gets removed from your hand
* Bringing back achievements from the 1.7.10 version and also added several new ones. This also fixes a crash with the achievements page
* Added a new sensor block that can detect blocks being placed, crops grown to a certain level as well as count all kinds of entities
* Cleaned up the logic block code. Moving things around

### 4.63:
* Fixed a problem in the builder in quarry mode. It would cause issues with Extra Utilities but it could just as well have crashed with ores from other mods too

### 4.62:
* Added a few extra items to the living matter table for the spawner (like reeds). To get this to work you have to let RFTools regenerate its config file though.
* TOP and WAILA tooltips for the spawner now round the matter numbers for a nicer display
* New inventory checker logic block that can emit a redstone signal if an inventory has a certain number of an item in a slot. It can check for any item or a specific item. With or without exact meta value matching and with or without ore dictionary matching.

### 4.61:
* Better machine relay textures. For some reason these were still using the old format
* Favorite destinations are now remembered when you die
* Fixed shield collision detection. You could (for example) not walk on a solid shield anymore
* Fixed a crash when right clicking an inventory module on something that is not a tile entity
* The inventory plus module now supports item handlers. This was forgotten

### 4.60:
* RFTools has been ported to McJtyLib 1.9.0 which brings many cleanups and changes. So don't forget to upgrade to that version!
* Some localization fixes and less chance of locale collisions with other mods
* The coal generator can now optionally reactor to a redstone signal
* Improved the spawner GUI. It will now also show the current level of mater (just like the WAILA or TOP tooltips do)
* Improved server/client efficiency of the spawner. It will no longer force a block render update everytime that the amount of matter changes
* The builder will now properly call the block harvest event so that other mods can correctly influence the drops
* It is no longer possible to harvest builder support blocks with silk touch
* Added a new config option to let the quarry replace with cobblestone instead of dirt

### 4.51:
* Fixed an accidental hard dependency on The One Probe

### 4.50:
* Vazkii fixed the wrench model so it looks proper when holding it in hand
* Fixed item model for the modular storage tablet
* Fixed a problem with the modular storage tablet gui being broken (caused client side crash)
* Fixed and sanitized the modular storage system. Both remote and local storage work fine now (remote storage was broken in 4.49)

### 4.49:
* Important: this version needs McJtyLib 1.8.7!
* Fixed a problem with elevators on client side which could cause crashes in rare cases
* The modular storage block and shield system are now a lot more efficient with regards to server->client network traffic by only sending the information to the client that is needed. In the case of the modular storage block that means that the entire inventory of the block is no longer sent to the client whenever the client has to update the block and the same goes for the shield. For the shield this has the additional benefit that it will no longer be possible to overflow network packages by making huge shields. This is a pretty involved change that could cause client desync problems if I did things wrong. I couldn't find any issues but if it suddenly looks as if you your modular storage no longer has items (should be only client side) then please let me know.
* Fixed all RFTools block to properly sync when the chunk is loaded. That means that modular storage will immediatelly show the contents bar and not only after opening the inventory and the same for many other blocks.
* Fixed redstone logic for all RFTools blocks which was completely broken in 1.9.4. This could even cause rftools to crash (for example, if placing a pearl injector next to an endergenic generator).
* All RFTools blocks now have proper The One Probe integration so they show at least the same information as WAILA does.
