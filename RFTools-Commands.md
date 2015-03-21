# Commands

## RftDim: dimension commands

 * /rftdim list: list all RFTools dimensions and their current power.
 * /rftdim deldim <dimension>: delete an RFTools dimension. The ID is not automatically reclaimed (i.e. it is not automatically made available for other RFTools dimensions). It is recommended to use /rftdim safedel instead of this command.
 * /rftdim reclaim <dimension>: reclaim a previously deleted dimension ID so that RFTools will use it for the next new dimension.
 * /rftdim safedel <dimension>: safer way to delete a dimension. This combines /rftdim deldim and /rftdim safedel and also cleans up the teleportation receiver from the list. After using this make sure to delete the dimension folder in your save so that a new dimension doesn't accidently use that data.

## RftTp: teleportation commands

## RftCfg: configuration commands

## RftDb: debugging commands

