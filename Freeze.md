### Overview
Freezes the player in place and saves the velocity
`/freeze` to freeze, enter it again to unfreeze  
  
Should work in multiplayer and LAN-Multiplayer.

Q: Why don't you use NBT tags to save the velocity?
A: If you don't want velocity enabled for once, then you can quickly delete the textfile so velocity won't be applied.  
With NBTtags, it wouldn't be so easy to change them.

### Singleplayer
If you set Freeze to true in the (client)config, the player will be frozen when joining the world.

If you set velocity to true, the velocity will be saved once you leave the world, meaning it will be applied when joining again and when the player is frozen. So it means:

**velocity=true and freeze=true** -> velocity will be saved when leaving and freeze will be applied when joining. When disabeling freeze, the velocity will be applied

Freeze has to be enabled when joining the world to apply the velocity!  
So:
**velocity=true & freeze=false** -> Velocity won't be applied when joining the world... but it will be saved when leaving

### Open to LAN
NOT recommended
Same as above, but: The config of the host will be used, to set it. If one of the clients is leaving, the velocity will be saved to a "[PlayerName]_velocity.txt". This file will be deleted once the player joins.  
When the host leaves, it will be saved to latest_velocity.txt this file won't be deleted when joining  
  
### Dedicated Multiplayer
Now the **Server** has it's own config, the admin has to change it.
Works the same way as the singleplayer

**velocity=true and freeze=true** -> velocity will be saved when leaving and freeze will be applied when joining. When disabeling freeze, the velocity will be applied

Freeze has to be enabled when joining the world to apply the velocity!  
So:
**velocity=true & freeze=false** -> Velocity won't be applied when joining the world... but it will be saved when leaving

Files will be saved in the world folder of the server... And will be deleted when joining.