## What you need

- Risk of Rain 2
- <a href="https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16" target="_blank">Visual Studio Community</a>
- Make sure that when installing Visual Studio that the **.NET desktop development** workload is ticked

![netstandard2.0 visual studio installer](https://github.com/risk-of-thunder/R2Wiki/blob/master/media/netstandard2.0Framework.png?raw=true)

## Install BepInEx and HookGenPatcher

- BepInEx is a tool that allow us to load the mods into the game.

Follow the instructions [here](https://github.com/risk-of-thunder/R2Wiki/wiki/BepInEx#how-to-install).

- You also need HookGenPatcher, it allow us to generate a dll assembly for hooking the game methods.

Download and follow the instructions [here](https://thunderstore.io/package/RiskofThunder/HookGenPatcher/).

## Getting the boilerplate

Download the boilerplate [from here](https://github.com/xiaoxiao921/R2Boilerplate/archive/master.zip).

Extract it.

## Building the Boilerplate

Open the `.sln` solution file with Visual Studio. Now build the solution:

![](https://raw.githubusercontent.com/risk-of-thunder/R2Wiki/master/media/bepinex/build_solution.png)

## Put the mod in the game

Find the `ExamplePlugin\bin\Debug\netstandard2.0\ExamplePlugin.dll` on your own machine.

Copy the `ExamplePlugin.dll` to your `Risk of Rain 2/BepInEx/plugins/` folder.

## Testing the mod

Start Risk of Rain 2. Go in singleplayer. Press F2. Our custom item should be spawning.

If you encounter any problem following this tutorial, please drop a message in the [modding discord](https://discord.gg/5MbXZvd)