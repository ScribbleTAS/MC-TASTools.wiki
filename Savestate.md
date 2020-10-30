### Overview
Save your game without pressing save and quit! And load your game accordingly!  
What essentially happens is that the mod copies the current worldsave into a different directory.  
The logic behind the code is from bspkrs [WorldStateCheckpoints](https://github.com/bspkrs/WorldStateCheckpoints) which was originally from a person called MightyPork. _Edit: Since I've rewritten a lot of the savestate code, it looks nothing like the original anymore._ 
The Main difference is, that this mod is focusing on saving and loading a savestate fast, rather than clicking to much around in a Gui.  
Another difference is that this mod doesn't use multithreadding because it's not an absolute necessity (and I don't know how to get MT to work properly)
_Edit: I got multithreadding to work!_

### Saving a Savestate
There are a number of ways to do this. The probably most unhandy one is entering `/savestate save` as an operator  
You can also press a Keybind, the standard is `J`.  
The third option is pressing ESC and there should be a "Make a Savestate" option in the gui.
If there is not, then check the config file and under the option `savestates` to turn this on or off (in case you have problems with other mods).  
It also works on multiplayer servers, but the difference is, that the server will use the [Freeze](https://github.com/ScribbleLP/MC-TASTools/wiki/Freeze) feature to freeze all players, while saving.  
  
* When you play on big worlds, minecraft takes longer to save all the chunks... Therefore sometimes the savestate is not saved correctly. To fix this increase the time it takes to savestate with `/tastools savestatetime <time in milliseconds>`. The default is 5000 so 5 seconds maximum is 50000 and you shouldn't do anything below 1000

* A screenshot will be taken right before it savestates, and will be saved under the savestate folder. That way you know how where you savestated and don't have to search through your worlds. The same screenshot will be used as a world icon for 1.9+...  
**You have to enable this feature in the config file first!**  
* A command has been added to enable disable the savestate menu quickly. `/tastools pausemenu`

### Loading a Savestate
* Similar to Savestates, there are 3 options on how to do this. The first is `/savestate load` as an operator and the second is the Keybind `K`.  

* The third option is when dying and looking at the game over screen. There will be a button that lets you reload the savestate. This can be disabled with `/tastools gameover`  
  
* When you load a savestate, there will be a text for a few frames with "Loading a savestate". This is to fix a freezing issue caused by minecraft abruptly stopping... You can set the time until the savestate reloads in the config file under "loadstatetime"

### Folder structure
**Singleplayer/LAN**  
Savestates will get saved in `.minecraft/saves/savestates/<current-foldername>-Savestate<1-300>`
For safety reasons I put the max amount of savestates in that folder to 300.
So if you are running full, just clear out that folder  

  
When you load a savestate the following things will happen:
1. It searches through the savestates folder for the latest savestate (the folder with the highest number at the end)
2. If it finds one it will continue else it aborts 
3. The world will shutdown (like when pressing s+q)
4. The current worldfolder will be deleted (in `.minecraft/saves/<current-worldfolder>`)
5. The folder in `.minecraft/saves/savestates` will get copied to the current world folder location
6. The integrated server will launch again
  
Upon the first savestate it will generate a <worldname>-info.txt file... This counts how often you have been savestating and rerecording (=loading a savestate but in *fancy*)  

**Dedicated Multiplayer**  
Savestates will get saved the same way as in Singleplayer, with the only difference, that the folder is at a different location on the server side... meaning it will be saved in `serverfolder/savestates`. Info files will also be generated.

Loading a savestate works a bit different than on singleplayer...  
  
When quitting a world in SP, the client still has time to delete, copy and launch the world again.  
A dedicated server on the other hand can't be restarted by a mod once it's fully shut down... Also there is no time to delete the folders once the sever is shut down.  
Thats why on a dedicated server, it will load a savestate when the server **starts**!!
So it would go:
1. Player enters e.g. /savestate load
2. Write into the **server**config that it has to load on the next startup
3. Shuttng down.
4. Admin has to manually start the server
5. Checks the **server**config and sets the flag to false
6. Check if a savestate is available, aborts when there is none
7. Delete the world and copy from the savestates
8. Load the world and start the server

A big advantage is, that if you accidentally loaded a savestate you can still either save the world to a different folder, or set the flag in the serverconfig to false... The world will then start normally.