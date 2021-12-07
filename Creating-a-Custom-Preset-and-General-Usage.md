### Warning: Head & Ears presets currently don't show up in-game for some reason. This will be looked into eventually.

To create a custom preset you will need [S3PE](http://www.simlogical.com/s3pe.htm) and the Face Preset Editor, of course.

First, open the Face Preset Editor. This will create a new empty project, it should look like this:
![](https://cdn.discordapp.com/attachments/699381841160962103/911286374517325824/unknown.png)

Here you can type in a name for your preset and the type of preset it is. This determines in what panel it will show up in CAS in-game.

Optionally, included is an "ExamplePreset.facepreset" file that you can open by going into File -> Open and locating it. This is an example Mouth preset I made, if you don't want to make one from scratch for your first one or if you just want to inspect it.

Clicking on the "Add" button will add an empty Slider with its value set to 0

![](https://cdn.discordapp.com/attachments/699381841160962103/911287978301743185/unknown.png)

Notice the Instance ID is set to 0x0... This is where S3PE comes into play. Inside of your Base Game Installation Folder/GameData/Shared/Packages folder, the FullBuild0.package and DeltaBuild0.package contain resources with the FACE Tag, by opening these packages with S3PE you can filter by this Tag. These are the slider resources you can use in your custom preset. You can also use custom sliders by opening their packages and locating their FACE resources.

![](https://cdn.discordapp.com/attachments/699381841160962103/911288418997256262/unknown.png)

Right click the one you want, click on "Details" then copy the Instance field and paste it into the Instance field of the Face Preset Editor, with your newly added slider selected.

![](https://cdn.discordapp.com/attachments/699381841160962103/911288842680684564/unknown.png)

Also give it a proper name in the Face Preset Editor, so you know what the slider does.

![](https://cdn.discordapp.com/attachments/699381841160962103/911289013531463710/unknown.png)

You can now use the controls below "Slider Amount:" to tweak the slider value.

![](https://cdn.discordapp.com/attachments/699381841160962103/911289219882815508/unknown.png)

With the Multiply field you can change the limit of the slider, so you can go out of bounds and make crazy presets. With the "Set NRaas Numeric Value" you can utilize the slider values that the MasterController displays in CAS, which range from -256 to 256.

Most sliders aren't meant to go below 0, most Bi-Directional sliders have two FACE files that take positive values. For example, Nose Scale is composed of NoseScaleUp and NoseScaleDown, so if you want to set Nose Scale to -0.5 you'd want to add the NoseScaleDown resource set to 0.5. 
There are exceptions to this however, such as the NoseNostrilScale slider, which despite being bi-directional only has one FACE resource. In this case, it can take a negative value for the left side.

When you're done adding and tweaking your sliders, you can go to File -> Save and choose an appropriate name and location for the project file. This is not the file format the game utilizes, but it has the ability to store the names you gave to the sliders which is useful. After this, you can go to File -> Export, which will generate a file the game can read, but if you import this file into the software slider names will be gone.

To see your Face Preset in-game, open S3PE, create a new empty package and import the file you exported with the software into it. Give it the CBLN Type

![](https://cdn.discordapp.com/attachments/699381841160962103/911291178635395142/unknown.png)

Then give it the same name you gave to it in the Face Preset Editor and click on FNV64 to generate an Instance ID

![](https://cdn.discordapp.com/attachments/699381841160962103/911291405958254663/unknown.png)

That should be it! Save the package, put it into your Mods folder and the new preset should show up In-Game.

If you wish to modify an existing EA preset, these can be found in your Base Game Installation Folder/GameData/Shared/Packages/FullBuild0.package. Open this package with S3PE and filter by the "CBLN" tag. You can extract these files and with the Face Preset Editor, go to File -> Import and locate them to modify them.

# (Probably) Easier way to find sliders

To find the FACE resources, you can also look for the FBLN resources, this might be easier. S3PE will display the TGI of the FACE resource associated with the slider on the preview on the right. If the slider is bi-directional, it will likely have two resources, if so the top one is the FACE resource for the right side (1 to 256) and the bottom one is the resource for the left side (-1 to -256)

![](https://cdn.discordapp.com/attachments/699381841160962103/911810963597049886/unknown.png)

