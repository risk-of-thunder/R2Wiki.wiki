# Networking with Weaver - The Unity Way

 *A detailed tutorial on how to use the UNetWeaver Utility for networking properly your mods.*

---
## UNetWeaver

### What is this?

Ever wanted to use in your BepinEx plugin the [usual networking stuff used by Unity users](https://docs.unity3d.com/2018.3/Documentation/Manual/UNetActions.html) ?
Now you can! Using this utility from the [Unity code repository](https://github.com/Unity-Technologies/UnityCsReference/blob/2018.3/Extensions/Networking/Weaver/) itself, with some modifications, you'll be able to use it outside the Unity Editor on such [class](https://gist.github.com/xiaoxiao921/2aed4cdac1352a41e087908a51cf27ec) of your plugin for example.

It's an alternative, and probably a better one compared to what we have with [MiniRpcLib](https://thunderstore.io/package/wildbook/MiniRpcLib/) and [NetLib](https://thunderstore.io/package/Rein/NetLib/).
As its way easier to use and it's unity documented.

### How to Implement
The simplest example of networking is to simply send a message to the console of all users.
```cs
[BepInPlugin("com.networktest","ifISeethisInTechSupportIwillBerateYou","0.0.1")]
[R2API.Utils.R2APISubmoduleDependency(nameof(CommandHelper), nameof(PrefabAPI))]
class MyPluginClass : BaseUnityPlugin
{

    private static GameObject CentralNetworkObject;
    private static MyNetworkComponent ExampleComponent;

    public void Awake()
    {
        CentralNetworkObject = new GameObject("somethingUnique");
        CentralNetworkObject.AddComponent<NetworkIdentity>();
        CentralNetworkObject = CentralNetworkObject.InstantiateClone("somethingUniqueButDifferent");
        ExampleComponent = CentralNetworkObject.AddComponent<MyNetworkComponent>();

        CommandHelper.AddToConsoleWhenReady(); //To register our test command.
    }

    // ExecuteOnServer as a concommand flag makes sure it's always exectuted on the... you guessed it, server.
    [ConCommand(commandName = "test_networkLog", flags = ConVarFlags.ExecuteOnServer, helpText = "Logs a network message.")]
    private static void CCNetworkLog(ConCommandArgs args)
    {
        if (NetworkServer.active)
        {
            //Before we can Invoke our NetworkMessage, we need to make sure our centralized networkobject is spawned.
            NetworkServer.Spawn(CentralNetworkObject);
            foreach (NetworkUser user in NetworkUser.readOnlyInstancesList)
            {
                ExampleComponent.Invoke(user, string.Join(" ", args.userArgs));
            }
        }
    }

}
//Important to note that these classes can't be nested.
internal class MyNetworkComponent : NetworkBehaviour
{
    public void Invoke(NetworkUser user, string msg)
    {
        TargetLog(user.connectionToClient, msg);
    }

    // And this is the atribute that makes the weaver figure it out.
    [TargetRpc]
    private void TargetLog(NetworkConnection target, string msg)
    {
        Debug.Log(msg);
    }
}
```

### How to patch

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