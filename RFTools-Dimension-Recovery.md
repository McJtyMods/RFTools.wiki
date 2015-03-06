# Dimension Recovery

This is a guide that I hope you will never need. But due to bugs, harddisk problems or other circumstances it is always possible that dimensions get lost. In case that happens there may be several solutions available to you. In this guide I try to go over the different possibilities for dimension recovery.

## Backup! Backup! Backup!

First a tip. Make backups! Always. I backup my game world EVERY day before I start playing and I keep the last 5 to 6 backups. If you have a recent backup then perhaps you don't even need to read the rest of this guide. Just restore your latest working backup and continue playing from there.

## Some Information

Before we continue let us first explain how dimensions are stored in Minecraft and what RFTools adds to that. The actual dimension data (your blocks, buildings, machines, ...) are stored in your 'saves/<world>' folder. Every dimension that is in the game gets its own folder there. That includes the nether and the end (DIM1 and DIM-1) as well as any other dimensions added by other mods. RFTools dimensions can also be found there. For example, 'saves/<world>/DIM6' contains the chunks and blocks for dimension 6.

As long as those directores exist and are not really corrupt in some way it should be possible to get your dimension back.

Now for RFTools this is not enough. The dimension folder only contains the actual world contents but it does not tell the game how that world was generated and what the special features of that world are. If you want to explore such a dimension and Minecraft has to generate new chunks then the game has to know how to generate those chunks. For RFTools that information can be found in 'saves/<world>/data/RFToolsDimensionManager.dat'. This is a very important file that contains information about every RFTools dimension in the game. There is also 'saves/<world>/data/RFToolsDimensionStorage.dat' which contains the actual RF for every dimension.