This page will give you a high-level walk-through creating your first RoR2 mod. This walk-through is for Windows.

## What you need

- Risk of Rain 2
- <a href="https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16" target="_blank">Visual Studio Community</a>
- .netstandard2.0
![netstandard2.0 visual studio installer](https://github.com/risk-of-thunder/R2Wiki/blob/master/media/netstandard2.0Framework.png?raw=true)

That's it!

## Install BepInEx

Follow the instructions [here](https://github.com/risk-of-thunder/R2Wiki/wiki/BepInEx#how-to-install).

## Getting the boilerplate

Download the template project [from here](https://github.com/risk-of-thunder/R2Boilerplate/archive/master.zip).

Extract it somewhere you keep your Risk of Rain 2 modding projects as `R2Boilerplate/`.

Go into the `R2Boilerplate/libs` folder and run the `setup.bat` to download the libraries. Note, you'll need to have Git installed to run `setup.bat`.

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