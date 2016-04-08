### 4.23beta41:
* Ported the environmental controller from 1.7.10 to 1.9 with a totally new look.
* Added the syringe as that is needed to craft some of the modules for the controller.
* Fixed a bug in the shield system where it would fail to check for allowed player names correctly.
* Make the matter transmitter safer by storing the player name during teleportation instead of the actual player. That way there is no longer the risk of crashing when the server/client is stopped while someone is in mid-teleportation

### 4.23beta40:
* The modular storage renders fine now (overlay for number of items and filter)
* WAILA is back so integration has been enabled again (needs new McJtyLib beta14)
* Ported the simple dialer logic block from 1.7.10

### 4.23beta39:
* More fixes related to latest forge.
* Needs McJtyLib beta13 to fix a problem with tooltips.
* Added a creative powercell: like a normal advanced powercell but it has an internal generator that does 1000000 RF/tick
* The charged portal item model is now fixed (renders correctly)

### 4.23beta38:
* Fixes for latest forge.

### 4.23beta37:
* Fixes for latest McJtyLib (beta12)
* Fixed a problem with many RFTools machines as they implemented IItemHandler the wrong way which made some things (like hoppers) insert and extract items from slots that they shouldn't
* Made remote storage a bit more optimal
* Made testing for chunkloaded chunks a bit more correct

### 4.22beta36:
* Fixes for latest Forge
* Teleportation sound works again

### 4.22beta35:
* Fixed a bug with powercells not being correctly registered as being advanced. This could cause wrong power values to be used sometimes
* Added waila information on RF/t per side as well as extraction cost
* Made the powercell code more robust by fully updating the network if blocks are added or removed
* New version of mcjtylib with a feature from mezz to push aside the JEI buttons for the RFTools side buttons so they no longer overlap
* Elec332 also cleaned up the preferences handling (for gui style) in McJtyLib. This is why version McJtyLib beta10 is now required

### 4.22beta34:
* Removed unneeded retrogen spam
* The modular storage block looks at least a little bit nicer but the overlay isn't working
* Several model fixes
* Worked around the problem that SoundType.getBreakSound() is client-side only. This should make rftools builder work on servers
* Fixed shield block rendering (shouldSideBeRendered)