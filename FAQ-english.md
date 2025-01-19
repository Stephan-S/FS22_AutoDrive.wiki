**During route network debugging, i've seen several target point entries in the AD_Debug folder. What do these mean?**  
- 1_ = end of a one-way route without connection  
- 2_ = angle for driving backwards is greater than 90°  
- 3_ = start of a one-way route without connection  
- 4_ = start or end of a two-way line without connection  
- 5_ = waypoints are on top of each other  
- 9_ = there could be a problem  

These disappear automatically when you disable route network debugging.

**Which line color means what?**
- green = one-way route (main road)
- yellow = one-way route (secondary road)
- dark blue = passable in both directions (main road)
- brown = passable in both directions (secondary road)
- light blue = can be reversed 
 
**AutoDrive does not start / is not displayed in the modlist**  
Delete all ZIP files with the name "AutoDrive" from your mods folder.  
Then download the file again from here: https://github.com/Stephan-S/FS22_AutoDrive/releases/latest/download/FS22_AutoDrive.zip  

**The waypoints are no longer displayed but the lines are**  
Press the right CTRL key.  

**Neither waypoints nor lines are displayed.**  
Close the game and navigate to the folder "Documents\My Games\FarmingSimulator2022\shader_cache". Delete all files contained there.  
If you now load a savegame, the AD network should be visible again.  
Note: the cache will be rebuilt and the game may stutter during this time.  