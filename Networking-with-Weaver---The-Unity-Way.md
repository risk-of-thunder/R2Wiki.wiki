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

- ### How to use
	- Download the [archive](https://cdn.discordapp.com/attachments/562704639569428506/685298868342226957/UNetWeaver.zip) that contains the UNet Weaver.
	- Extract it.
	- Open a command terminal. `WIN+R cmd.exe`
	- `cd "path/to/folder/where/Unity.UNetWeaver.exe/is"`

Execute `Unity.UNetWeaver.exe ` with those arguments :
1. string unityEngine => Path to UnityEngine.CoreModule.dll
2. string unetDLL => Path to UnityEngine.Networking.dll
3. string outputDirectory => Folder Path where your patched assembly will be copied to.
4. string assembly => Path to the assembly.dll that need to be patched.
5. string extraAssemblyPath => Path to a folder where all the dll dependencies needed for compiling your assembly are.

Example :
```bat
Unity.UNetWeaver.exe "C:\LibsFolder\UnityEngine.CoreModule.dll" "C:\LibsFolder\UnityEngine.Networking.dll" "Patched" "NonPatched\MyPluginAssembly.dll" "C:\libsFolder"
```

If everything went correctly, your patched assembly will be in a folder called `Patched`.
If you feel like it, you can see what the Weaver changed in your assembly by opening it with dnSpy and looking at the networking classes you had. New generated methods and fields should be in them.