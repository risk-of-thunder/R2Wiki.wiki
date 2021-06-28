# GameImporter
GameImporter is a fork of UTinyRipper developed by Passive Picasso. It's used for importing base game assets into a Unity project and looking at a Game's Assets.

## Why GameImporter and not UTinyRipper directly.
While GameImporter is techincally a fork of UTinyRipper, GameImporter extracts the game's assets in such a way that allows them to be easily transfered to other Thunderkit managed projects. This is important, as trying to transfer any of ror2's assets that where extracted with UTinyRipper will cause issues in your thunderkit project, such as missing scripts. This is because in UTinyRipper the tool extracts the classes as well, and as such, the extracted assets reference these individual files. Move the assets out of the project and it cant find the files.

GameImporter instead changes it so these Assets reference directly the Risk of Rain 2 Assembly-CSharp.dll instead of individual classes. which bypasses this problem.

## Extracting the Game's assets using GameImporter.

You will need to have the basic knowledge explained in "Thunderkit: First Steps".

* Begin by creating a new unity project, and installing Thunderkit on it. Afterwards locate risk of rain 2's main .exe file.

* Once youve done this right click your "Packages" folder and click "showInExplorer"

![](https://i.gyazo.com/c8e833b2b2fad13ab0c2993c9de03b6e.png)

* Open the packages folder, and open "Manifest.json". once youve done this add the following line to the manifest.json file inside "Dependencies"
`"com.passivepicasso.unitygameimporter":"https://github.com/PassivePicasso/GameImporter.git",`

Your Manifest.json file should look something like this.:

![](https://i.gyazo.com/b23b8426944b3bbfe5e5da0d7b1f0e8a.png)

* Return to unity and wait for it to download and install gameImporter.

* Once Unity becomes responsive and installs GameImporter. look in the upper part of the window and click "Tools". if "Game Asset Importer" appears as one of the options, youve succcesfully installed GameImporter. Simply click that option and GameImporter will begin to extract RoR2's Assets.

* Remember that asset extraction takes time, go do something else while GameImporter is busy Extracting the game's assets.