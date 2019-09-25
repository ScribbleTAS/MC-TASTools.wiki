### Overview
Freezes the player in place and saves the velocity
`/freeze` to freeze, enter it again to unfreeze  
  
There is also a keybind for this under *TASTools* in the control settings.  

Q: Why don't you use NBT tags to save the velocity?  
A: If you don't want velocity enabled for once, then you can quickly delete the textfile so velocity won't be applied.  
With NBTtags, it wouldn't be so easy to change them.

Q: But other entities can still move, how do you call this frozen?
A: Yes, only the player is frozen aka. he get's teleportet to the location 20 times/second.
It's probably the simplest way to do this and it probably won't break other mods with this.
  
Currently in versions below 1.10, the falldistance will also be saved, so you get the correct falldamage applied  
  
### Singleplayer
If you set Freeze to true in the (client)config, the player will be frozen when joining the world.

If you set velocity to true, the velocity will be saved once you leave the world, meaning it will be applied when joining again and when the player is frozen. So it means:

**velocity=true and freeze=true** -> velocity will be saved when leaving and freeze will be applied when joining. When disabeling freeze, the velocity will be applied

Freeze has to be enabled when joining the world to apply the velocity!  
So:
**velocity=true & freeze=false** -> Velocity won't be applied when joining the world... but it will be saved when leaving
  
Velocity will be saved in a text file in your world save folder under *latest_velocity.txt*. You can delete this file if you don't want the velocity to be applied and don't want to change the config just for that.  
  
  
You can change the settings with `/tastools freeze` and `/tastools velocity` and it will automatically applied to the config.  
### Open to LAN
NOT recommended
Same as above, but: The config of the host will be used, to set the freezing/unfreezing. If one of the clients is leaving, the velocity will be saved to a *[PlayerName]_velocity.txt*.  
When the host leaves, it will be saved to *latest_velocity.txt*.  
Changing settings with `/tastools freeze` and `/tastools velocity` will change the config in the host config.
  
### Dedicated Multiplayer
Now the **Server** has it's own config.
Works the same way as the singleplayer  
**You won't be able to freeze certain players, either everyone is frozen or no one!**

**velocity=true and freeze=true** -> velocity will be saved when leaving and freeze will be applied when starting the server. When disabeling freeze, the velocity will be reapplied

The Freeze state has to be enabled when joining the server to apply the velocity!  
So:
**velocity=true & freeze=false** -> Velocity won't be applied when joining the world... but it will be saved when leaving

Files will be saved in the world folder of the server.
`/tastools freeze` and `/tastools velocity` works also on the server and will change the serverconfig of tastools.