# RFTools on Servers

If you are a server admin and you are worried about players going overboard with their RFTools dimensions there are several things that you can do. In this document we describe all the commands that are available to help you manage dimensions as well as what options you can set to limit dimension building on a player level.

## Void Dimensions Only

The first thing you can do is make sure that only void dimensions can be made. You should do this if you have a server running on a relatively bad computer where memory and space is a big concern. This can be done with by setting the 'voidOnly' config option to true like this:

`    B:voidOnly=true
`

When this option is true all non-void terrain dimlets are blacklisted and randomly created dimensions will always be void. Void dimensions are actually good for servers as they can reduce lag (they generally don't contain a lot of entities and stuff).

## Owner Dimlets

Starting with RFTools 4.12 there are two ways to limit the number of dimensions per player. The way described here is also available in older versions of RFTools. It is basically a way to limit the amount of dimensions a player can construct by making sure that dimension tabs can only be created if they contain a 'owner' dimlet. These dimlets are never generated randomly and cannot be found as loot. The only way to get owner dimlets is by getting them from an admin. So the server admin could give out a number of owner dimlets in the starter pack of a player or they could be made available in the in-game shop of the server (mind you! Not for real money as the Minecraft EULA forbids that). To enable this option you have to set the following option in the config:

`    B:ownerDimletsNeeded=true
`

When this is true a player can only construct a dimension tab if there is an owner dimlet in it. If you deconstruct a dimension tab for which the dimension hasn't been created yet then the player will get the dimlet back. If you deconstruct a dimension tab for a created dimension then the owner dimlet is lost.