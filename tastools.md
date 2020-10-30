## Overview
Changes your config settings ingame... some of them are still in the config file

## Arguments
`/tastools` without an argument: Display the version and the MC-Version  
  
`duping`: Changes if duping is activated or not, meaning when pressing save and quit, there will either be a "latest_dupe" file generated or not  
  
`flintrig`: Command that makes gravel always drop flint
  
`freeze`:  
*Singleplayer/LAN*: When entering a world, the player will be frozen in place until he enters /freeze or press the keybind  
*Dedicated Multiplayer*: When starting the server, the freeze mode will be enabled... players can leave and join while in this mode and will still be frozen, until an operator disables it  
  
`folder`:  
Opens the folder where the Savestates get saved.  
  
`keystrokes`:  
*Singleplayer*: Enables/Disables the keystrokes  
*Multiplayer/LAN*: Add a playername and you can change his velocity settings  
`keytrokes [downLeft|downRight|upRIght|upLeft]`:  
Change the position of the keystrokes... No Multiplayer support for this bc I'm lazy  
  
`gameover`: Disables the "Reload Savestate" button in the game over screen
  
`gui`:
Tired of this stupid potion in the hotbar? You can disable it!  
Add a playername in Multiplayer and you can change his settings too!  
  
  
`reload`:  
*Singleplayer*: Reload your config!  
*Multiplayer*: Reload the server config!  
  
`velocity`:  
If that's disabled, the velocity won't be saved in the "latest_velocity" file.  
  
`pausemenu`:
Will enable/disable the "Make a Savestate" button in the pause menu. More [here](https://github.com/ScribbleLP/MC-TASTools/wiki/Savestate#saving-a-savestate)
  
`savestatetime`: Sets the time it takes to savestate. Increase this in big mc worlds if savestates are not saved correctly
  
## Config file  
The config file should be under `.minecraft/config/tastools.cfg`  
Additional to the commands above is the CustomGui option under savestate, which let's you enable or disable the Gui in case you have problems with other mods using this GUI...