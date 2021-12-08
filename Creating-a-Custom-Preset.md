# Pre-Requisites

To create a custom preset you will need [S3PE](http://www.simlogical.com/s3pe.htm), the Face Preset Editor and the mod for the game (The "ld_PresetMaker_Mod.zip" file in [Releases](https://github.com/LazyDuchess/FacePresetEditor/releases))

# Tutorial

1. Install the PresetMaker mod by extracting the ld_PresetMaker_Mod.zip into your **Documents/Electronic Arts/The Sims 3/Mods/Packages** folder.

2. Launch TS3, go into Create-A-Sim and edit a Sim's face to your liking, we'll be making presets from their face.

3. Open the CAS panel of the region you want to turn into a preset. For example, if you want to make a mouth preset, go to the Mouth section:

![](https://cdn.discordapp.com/attachments/699381841160962103/918271174755110943/unknown.png)

4. Open the console with Ctrl+Shift+C and type "presetexport (Name of your preset, without spaces)" like so:

![](https://cdn.discordapp.com/attachments/699381841160962103/918271504003792917/unknown.png)

5. Hit enter, and you should get a notification telling you the category of the preset and where it was saved:

![](https://cdn.discordapp.com/attachments/699381841160962103/918271708358651944/unknown.png)

6. You can now continue exporting as many presets as you want if you wish. When you're done making all the presets that you want, close the game.

7. Open the FacePresetEditor, head to Tools -> Batch Convert XMLs and locate the presets you exported from inside the game. They should be in your Documents/Electronic Arts/The Sims 3 folder.

![](https://cdn.discordapp.com/attachments/699381841160962103/918277824102674502/unknown.png)

![](https://cdn.discordapp.com/attachments/699381841160962103/918272326808789083/unknown.png)

From this window, you can select multiple presets at once, this is why I recommended you make all the presets you want while you're ingame.

8. You will be asked if you want to format the filenames in a way that you can easily import them into a S3PE package:

![](https://cdn.discordapp.com/attachments/699381841160962103/918272509797875712/unknown.png)

I recommend choosing yes, so you can simply create a new package in S3PE -> Import -> From file... and choose all the new .compblend files at once.

9. You will now have new .compblend files in the same location as your exported XML files:

![](https://cdn.discordapp.com/attachments/699381841160962103/918272857887371334/unknown.png)

These are ready to go into the game.

10. Open S3PE and go to -> File -> New.

11. Now you can right click on the white Resources area -> Import -> From file... And select all of your .compblend presets at once:

![](https://cdn.discordapp.com/attachments/699381841160962103/918273327108325396/unknown.png)

12. Save the package into your Mods folder and quit S3PE. If you did everything right, your new presets should show up in-game!

# Extra

1. Optionally, you can add a 1 after the name of your preset in the presetexport cheat. Like so:

![](https://cdn.discordapp.com/attachments/699381841160962103/918276224911015976/unknown.png)

This will force the preset to generate as a Head and Ears preset, and will include every single slider that affects the Sim, not just the ones pertinent to the head region.

2. You can go to File -> Open and load a game exported XML face preset file into FacePresetEditor, then modify it and File -> Export it into an usable .compblend. Do this if you wish to make manual adjustments to an exported preset, add sliders, etc.