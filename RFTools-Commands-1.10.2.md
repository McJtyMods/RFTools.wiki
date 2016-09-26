# Commands

Note, many commands in this page are only available in creative or with sufficient rights. Also many commands here are very dangerous and can mess up your world if you use them wrong. Make backups!

## RftDim: dimension commands

 * **/rftdim createdim \<name\> \<terrain\>**: create a new dimension. The terrain should be one of the terrain types ('Void', 'Flat', 'Normal', 'Amplified', 'Island', 'Liquid', 'Solid', ...). Warning! Case matters!
 * **/rftdim list**: list all RFTools dimensions and their current power status.
 * **/rftdim setpower \[\<rf\>\]**: set the power of the current dimension to the given amount of power. If no parameter is supplied it will set the power of the dimension to maximum.
 * **/rftdim info \[\<dimension\>\]**: dump the full information for the given dimension (or the current dimension if no number was given). This shows all randon and non-random features that were used when generating the dimension.
 * **/rftdim safedel \<dimension\>**: safer way to delete a dimension. This combines /rftdim deldim and /rftdim safedel and also cleans up the teleportation receiver from the list. If enabled in the config players can delete their own dimensions.
 * **/rftdim createtab \<dimension\>**: create a realized dimension tab for the given dimension.
 * **/rftdim setowner \<dimension\> \<playerName\>**: set the player that owns a dimension. This has to be done when the player is online.

## RftDb: debugging commands

 * **/rftdb testdimlet \<type\> \<mod\> \<name\>**: return the current rules for that dimlet (rarity/cost/...). Note: type is case senstive and must be a type like: Biome, Terrain, Material, Liquid, Special, Sky, ...
 * **/rftdb createdimlet \<type\> \<name\>**: Create a dimlet of a given name. Note: type is case senstive and must be a type like: Biome, Terrain, Material, Liquid, Special, Sky, ... The name syntax depends on the type. For material you have to use something like:


