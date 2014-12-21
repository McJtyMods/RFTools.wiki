# Configuration

The dimension builder in RFTools is very configurable. The default configuration options attempt to make things as balancing as possible but it is possible to make things easier, or harder as you so desire. There are two config files.

## main.cfg

The rftools/main.cfg contains general configuration settings. Most of which not related to the dimension builder except for one section called 'dimlets'. The settings have comments with them explaining what they are for but basically you can control the amount of power the dimension building machines should use, the difficulty level of the dimension system (if power runs out you die versus you are kicked out), the rarity of dimlet dungeons and some other flags having to do with random feature selection of generated dimensions.


## dimlets.cfg

The rftools/dimlets.cfg file is very important and should never be deleted on an existing world as it contains a big table which links the dimlets to specific id's. If you delete this file (and some mods have changed for example) then you risk that the dimlets will get different id's which will potentially cause bad things to happen with your world. If you add, remove, or update mods on an existing world the dimlets.cfg file will be automatically updated with new ids (from biomes and liquids for example).

To understand how this configuration file works you have to understand that every dimlet has basically three important settings:

* Creation cost: this is the cost of creating a dimension (in RF/tick) when this dimlet is being used in a dimension.
* Maintenance cost: this is the cost of maintaining a dimension (in RF/tick) that was created with this dimlet. Note that random features that were not specified by using dimlets in the dimension tab will only contribute for a (configurable) 10%.

dimlets.cfg has the following sections:

* **general**: 