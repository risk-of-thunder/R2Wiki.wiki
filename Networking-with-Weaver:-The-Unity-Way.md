# Networking with Weaver - The Unity Way

***A detailed tutorial on how to use the UNetWeaver Utility for networking properly your mods.***

## Table of Contents

- ### [UNetWeaver](https://github.com/risk-of-thunder/R2Wiki/wiki/Custom-Item-Creation#r2api-1)

	- #### [*What is this ?*](https://github.com/risk-of-thunder/R2Wiki/wiki/Custom-Item-Creation#itemapi-1)

	- #### [*How to use*](https://github.com/risk-of-thunder/R2Wiki/wiki/Custom-Item-Creation#itemdropapi-1)
---
## UNetWeaver

- ### What is this ?

Ever wanted to use in your BepinEx plugin the [usual networking stuff used by Unity users](https://docs.unity3d.com/2018.3/Documentation/Manual/UNetActions.html) ? 
Now you can ! Using this utility from the [Unity code repository](https://github.com/Unity-Technologies/UnityCsReference/blob/2018.3/Extensions/Networking/Weaver/) itself, with some modifications, you'll be able to use it outside the Unity Editor on such [class](https://gist.github.com/xiaoxiao921/2aed4cdac1352a41e087908a51cf27ec) of your plugin for example.

It's an alternative, and probably a better one compared to what we have with [MiniRpcLib](https://thunderstore.io/package/wildbook/MiniRpcLib/) and [NetLib](https://thunderstore.io/package/Rein/NetLib/).
As its way easier to use and it's unity documented.

- ### How to patch

1. **As a Patcher.**

- Download the [archive](https://cdn.discordapp.com/attachments/562704639569428506/685606962712412200/UNetWeaver.zip) that contains the BepinEx Patcher UNet Weaver.
- Extract it in your `Risk of Rain 2\BepInEx\patchers` folder.
- If everything went correctly, your assembly will be patched when loading the game.

2. **As a PostBuild-Event**

- Download the [archive](https://cdn.discordapp.com/attachments/697919673664274563/697919946143039588/NetworkWeaver.zip) that contains the UnetWeaver executable.
- You can set it up how you want, but for now we'll assume that you extracted it in a folder called `NetworkWeaver` in your project root and your libraries are there too in a `libs` folder.
- In your project's properties, create the following postbuild event

   ```batch
   robocopy $(TargetDir) $(ProjectDir)\NetworkWeaver $(TargetFileName) > $(TargetDir)Robocopy
   cd $(ProjectDir)\NetworkWeaver
   Unity.UNetWeaver.exe "..\libs\UnityEngine.CoreModule.dll" "..\libs\UnityEngine.Networking.dll" "Patched/"  $(TargetFileName) "$(ProjectDir)\libs"
   del  $(TargetFileName).prepatch
   ren $(TargetFileName) $(TargetFileName).prepatch
   cd Patched
   robocopy . $(ProjectDir)  $(TargetFileName) > $(TargetDir)Robocopy
   del  $(TargetFileName)
   del $(TargetDir)Robocopy
   ```

- if everything went correctly, your patched plugin.dll will be in your project root whenever you build.

If you feel like it, you can see what the Weaver changed in your assembly by opening it with dnSpy and looking at the networking classes you had. New generated methods and fields should be in them.