# GameImporter
[GameImporter](https://github.com/PassivePicasso/GameImporter) is a fork of UTinyRipper developed by Passive Picasso (AKA: Twiner). It is used for importing a game's assets and scripts into a Unity project for inspection.

## Why GameImporter and not UTinyRipper directly
While GameImporter is techincally a fork of UTinyRipper, GameImporter extracts the game's assets in such a way that allows them to be easily transfered to other ThunderKit managed projects. This is important, as trying to transfer any of Risk of Rain 2's assets that were extracted with UTinyRipper will cause issues in your ThunderKit project, such as missing scripts. This is due to the fact that UTinyRipper extracts the classes along with the assets, and as such, the extracted assets reference these individual class files. Moving the assets out of the project will cause the scripts within said assets to become missing, as they make use of the class files.

GameImporter instead changes it so these Assets reference the Risk of Rain 2 Assembly-CSharp.dll instead of individual classes, which bypasses this problem.

## Extracting the Game's assets using GameImporter

You will need to have the basic knowledge explained in [Thunderkit: First Steps](https://github.com/risk-of-thunder/R2Wiki/wiki/Thunderkit:-First-Steps).

* Begin by creating a new Unity project, and installing ThunderKit (see the first guide in [ThunderKit: First Steps](https://github.com/risk-of-thunder/R2Wiki/wiki/Thunderkit:-First-Steps) for a tutorial on this).

* Right click your `Packages` folder inside the Unity Editor and select `Show in Explorer`.

![](https://i.gyazo.com/c8e833b2b2fad13ab0c2993c9de03b6e.png)

* Open the packages folder, open `Manifest.json`. Add the following line to the manifest.json file inside the `Dependencies` section:
`"com.passivepicasso.unitygameimporter":"https://github.com/PassivePicasso/GameImporter.git",`

Your `Manifest.json` file should now look something like this:

![](https://i.gyazo.com/b23b8426944b3bbfe5e5da0d7b1f0e8a.png)

* Return to Unity and wait for it to download and install GameImporter.

* Once Unity becomes responsive and installs GameImporter, look in the upper part of the window and open `Tools`. If `Game Asset Importer` appears as one of the options, you've succcesfully installed GameImporter. Simply select that option and GameImporter will begin to extract RoR2's Assets. You can configure what you want to extract from Risk of Rain 2 from the ThunderKit settings window (`Tools > Thunderkit > Settings`).

* Remember that asset extraction takes time. Go do something else while GameImporter is busy Extracting the game's assets.