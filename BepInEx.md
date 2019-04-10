BepInEx is a multi-mod injector/patcher for Unity apps.

### Links

- [Current Release](https://thunderstore.io/package/bbepis/BepInExPack/) <-- use this
- [Github](https://github.com/BepInEx/BepInEx)
- [Releases](https://github.com/BepInEx/BepInEx/releases)
- [Bleeding-edge](http://bepisbuilds.dyn.mk/bepinex_be)
- [Official Install Notes](https://github.com/BepInEx/BepInEx/wiki/Installation)

## How To Install

Download BepInEx from [this link](https://thunderstore.io/package/bbepis/BepInExPack/)

Inside the archive, find the files:

![](https://raw.githubusercontent.com/risk-of-thunder/R2Wiki/master/media/bepinex/bepinex_archive_files.PNG)

Drag all **these** files to the **root**/**base** of the Risk of Rain 2 game directory:

![](https://raw.githubusercontent.com/risk-of-thunder/R2Wiki/master/media/bepinex/drag_to_install.png)

That's it.

## Getting the boilerplate

Download the template project [from here](https://github.com/risk-of-thunder/R2Boilerplate/archive/master.zip).

Extract it somewhere you keep your Risk of Rain 2 modding projects as `R2Boilerplate/`.

## Building the ExamplePlugin

Open the `.sln` solution file with Visual Studio. Now build the solution:

![](https://raw.githubusercontent.com/risk-of-thunder/R2Wiki/master/media/bepinex/build_solution.png)

In the output you can see that two `.dll` files were produced:
```
1>------ Build started: Project: PlayerMultiplier, Configuration: Debug Any CPU ------
2>------ Build started: Project: ExamplePlugin, Configuration: Debug Any CPU ------
1>PlayerMultiplier -> B:\RoR2\R2Boilerplate\PlayerMultiplier\bin\Debug\netstandard2.0\PlayerMultiplier.dll
2>ExamplePlugin -> B:\RoR2\R2Boilerplate\ExamplePlugin\bin\Debug\netstandard2.0\ExamplePlugin.dll
========== Build: 2 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
```

## Installing the ExamplePlugin

Find the `ExamplePlugin/bin/Debug/netstandard2.0/ExamplePlugin.dll` on your own machine.

Create a `ExamplePlugin/` folder inside the `Risk of Rain 2/BepInEx/plugins/` folder.

Copy the `ExamplePlugin.dll` to your new `Risk of Rain 2/BepInEx/plugins/ExamplePlugin/` folder:

![](https://raw.githubusercontent.com/risk-of-thunder/R2Wiki/master/media/bepinex/install_plugin.png)

## Testing the ExamplePlugin

Start Risk of Rain 2. You should see a terminal window appear with the standard output of the process:

![](https://raw.githubusercontent.com/risk-of-thunder/R2Wiki/master/media/bepinex/terminal.png)

If so, it is probably working. Once in game, hit `F2` to spawn red items:

![](https://raw.githubusercontent.com/risk-of-thunder/R2Wiki/master/media/bepinex/example_plugin_video.gif)