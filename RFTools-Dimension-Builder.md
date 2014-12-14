# Dimension Builder

### Download

WARNING! This is a beta version of RFTools which is not intended for regular usage. Use this only if you want to test or play with the dimension builder and don't expect your saves to work when I make a new beta release (although in practice it will usually work). It is also generally recommended to delete the rftools config files when updating the beta. Make backups in all cases!

You have been warned!

http://www.mediafire.com/download/a87x49ocsp10q3i/rftools-2.00beta4.jar

### Information
Note: the dimension builder is not yet in the public release. It is work in progress and only for testing.

Blocks:

* Dimlet Researcher: put unknown dimlets in this machine to research them and return a random dimlet.
* Dimlet Scrambler: scramble three dimlets (of which at least two should be not craftable) into a new random dimlet.
* Dimension Enscriber: put an 'empty dimension tab' in this machine and a number of dimlets describing your world and then create a 'realized dimension tab'. You can also convert a realized dimension tab back into the dimlets.
* Dimension Builder: put a 'realized dimension tab' in this machine and wait until the dimension has finished building. When it is finished this machine will also maintain the power to the dimension. When you remove the realized dimension tab the dimension will keep on running on the internal buffer until that runs out.

Items:

* Teleporter Probe: creative only item to teleport to all known locations registered by the teleportation system (matter receivers) as well as all RfTools dimensions.
* Dimension Monitor: item that tells you how much RF is left in the internal buffer of the dimension you're currently in.
* Empty Dimension Tab: an empty dimension tab in which you can put researched dimlets.
* Realized Dimension Tab: a dimension tab that corresponds to an actual dimension.
* Unknown dimlet: a not specified dimlet that you can find in chests or as a rare drop from enderman.
* Known dimlet: a researched dimlet of a specific type that is used in the dimension enscriber to construct a realized dimension tab.

Console commands:

* /rftdim list: list all RFTools dimensions
* /rftdim deldim <id>: delete a dimension with this id. This will only work for RFTools dimensions and it will not actually remove the dimension data on disk. It just makes sure that RFTools forgets about this dimension and will not register it at world load time.
* /rftdim tp <id> <x> <y> <z>: teleport to a dimension at the given coordinate.
* /rftdim dumprarity dump a table (in the log) of all rarities for all dimlets.
* /rfttp list: list all matter receiver locations as well as RfTools dimension teleport points (spawn platform).
* /rfttp cleanup: cleanup all bad matter receivers. Those are matter receivers that no longer exist for some reason. Should never be needed but handy during debugging anyway.

### Changelog between 2.00beta3 and 2.00beta4:

* Completely changed the way known dimlet configuration is done (delete your dimlet configuration file!). There is now also an internal blacklist as well as a way to set defaults for known fluids from other mods. It is also possible to disable dimlets in the config file.
* Implemented a better rarity system for dimlets. Also added a /rftdim dumprarity command that you can use to dump the rarity distribution of all dimlets.
* Only create dimlets for fluids that can be placed in the world.
* Made a dimlet scrambler device. This device is capable of taking three dimlets (of which at most one can be a craftable dimlet). It will transform the dimlets into a new random dimlet. Depending on the rarity of the input dimlets you will get a higher chance on a rarer output dimlet as well.
* Added a new dimlet template item that can be crafted from dimensional shards and paper. That dimlet template will allow the player to craft more dimlet types (like flat terrain type for example).
* New Machine infuser that allows improving all RFTools machines in some way by feeding it dimensional shards.
* WAILA tooltip now also shows the infusion percentage.
* Randomize the RFTools dimensions based on a combination of the general seed and the dimension id.
* Spawn particles when a dimensional shard ore is harvested.
* Fixed a problem in the handling of the dimlet configuration file. Apparently categories are supposed to be lowercase to make sure they work correctly.
* Added dungeon generation to rftools dimensions where you can find nice dimlet related loot.
* Added a configuration option for dungeon rarity and made them somewhat less common by default.
* Also tried to sanitize the generation of the spawn platform and make it safer.
* When a dimension is first created the spawn chunk (0,0) is now generated so that the matter receiver in it is properly registered. This greatly cleans up and simplifies some of my code.
* Added craftable digit dimlets which can help to make unique dimensions.
* Replaced confusion debuff when a dimension is failing with slowdown.
* Removed a client-side dependency while reading the builtin dimlets.json file on the server.
* Fixed a big server/client problem with registering dimensions.
* Implemented first version of the island terrain generator.
* Dimensions only consume power when a dimension is actually loaded (players present or chunks loaded).
* Moved the terrain type 'spheres' to a feature type. Still not implemented but it is more a feature then a terrain.
* Implemented support for modifiers in dimlet descriptors. Liquid and Material are now modifiers. Material modifier can be used with terrain and oregen dimlets.
* Material modifier is now implemented for terrain and oregen.
* Added a new 'oregen' dimlet with the ability to add specific oregens for materials. Material modifiers should come before that feature.
* The WAILA tooltip for the matter receiver and transmitter now also shows the name and status of these blocks.
* Added modifier specific multipliers. So for example, a material modifier combined with terrain might cost more then a material modifier combined with oregen.
* Increased default RF/tick for the dimension builder to 50000.
* Added some new material dimlets (redstone, lapis, iron, ...)
* Initial balancing of the OP material blocks.

### Changelog between 2.00beta2 and 2.00beta3:
* Fixed a client-side dependency in the storage scanner.
* Fixed client/server side dependencies in two messages for the dimension builder system.
* Fixed a problem with the teleportation system (all teleports done by RFTools) where teleporting would cause nether portals to be generated in the destination dimension.
* Fixed a serious problem which would cuase RFTools dimensions to get unregistered as soon as one dimension (didn't matter what dimension) was unloaded. This could lead to all kinds of bad crashes
* Thanks to planetguy32 I added support for almost all possible wrenches in existence without having hard dependencies to all these mods. This should also finally get rid of the buildcraft dependency.

### Changelog between 2.00beta1 and 2.00beta2:

* The dialing device 'check' button works also for dimensions that haven't been realized yet (i.e. nobody has been there yet).
* Fixed a crash in the RFTools dimensions related to nether fortresses and hostile mob spawns. This would cause crashes as soon as a hostile mob spawned in a dimension that did *not* have a nether fortress in it.
* Fixed a crash when trying to extract an empty realized item tab.
* Fixed a hardcoded buildcraft depencency that would cause crashes when using a wrench on a RFTools machine.
* Shift-right click on a realized dimension tab will show the internal description string that shows an internal representation of the dimlets that were used. It will also display the actual features that were selected for this dimension.
* This same description string is also shown when shift-right clicking the dimension monitor.
* Reduced the chance of specific structures and terrain features being selected when they were not specified in the dimlets.
* Added dimensional shard ore and dimensional shards. Also added this block as oregen to RFTools dimensions. Currently the dimensional shards are not useful.
* Fixed a bug when saving a world and then loading again without quitting Minecraft. This would crash minecraft.
* Added crafting recipes for various things so that everything in the dimension builder system should now be possible to use in survival mode.