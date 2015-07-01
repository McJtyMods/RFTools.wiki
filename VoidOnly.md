It is possible to restrict RFTools so that only void dimensions can be made. This can be useful if you have a server and are worried about performance/overhead of too many 'heavy' dimensions but still want your users to be able to make void worlds (those are actually good for servers). To do this you have to blacklist all dimlets except for the void dimlet *and* use MineTweaker or similar to remove the crafting recipe for the flat terrain dimlet.

To blacklist all terrain dimlets except for void you can add these lines to config/rftools/dimlets.cfg:

> knowndimlets {  
>   I:"dimlet.Terrain.Flat"=-1  
>   I:"dimlet.Terrain.Amplified"=-1  
>   I:"dimlet.Terrain.Normal"=-1  
>   I:"dimlet.Terrain.Cavern"=-1  
>   I:"dimlet.Terrain.Island"=-1  
>   I:"dimlet.Terrain.Islands"=-1  
>   I:"dimlet.Terrain.Chaotic"=-1  
>   I:"dimlet.Terrain.Plateaus"=-1  
>   I:"dimlet.Terrain.Grid"=-1  
>   I:"dimlet.Terrain.Low Cavern"=-1  
>   I:"dimlet.Terrain.Flooded Cavern"=-1  
>   I:"dimlet.Terrain.Nearlands"=-1  
> }  

