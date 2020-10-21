# Step 1: Add Submodule Dependency
Add an `R2APISubmoduleDependency` attribute to your `BaseUnityPlugin`. Add `nameof(NetworkingAPI)` as a parameter.
```c#
// some usings...
namespace MyNamespace.Something
{
    // some other attributes...
    [R2APISubmoduleDependency(nameof(NetworkingAPI), nameof(SomeOtherAPI), nameof(ThatYouCanAddAPI)]
    public class MyModPlugin : BaseUnityPlugin
    {
        // some code...
    }
    
    // some other classes...
}
```

# Step 2: Implement `INetMessage`
Somewhere in your mod, you add a `using R2API.Networking.Interfaces;` in the file where you will implement the `INetMessage` interface. You make an empty class in the same file and implement the interface.
```c#
using R2API.Networking.Interfaces;
// other code
public class SyncSomething : INetMessage
{
  
}
```

# Step 3: Add the required override methods for the `INetMessage` interface
If you use Visual Studio, you can just hover over `INetMessage`, then click show potential fixes. After that, click `Implement Interface`.

![Implement Interface 1](https://i.imgur.com/KLEN0pu.png)

![Implement Interface 2](https://i.imgur.com/Fbb0omK.png)

The class should now look like this.
```c#
public class SyncSomething : INetMessage
{
        public void Deserialize(NetworkReader reader)
        {
            throw new System.NotImplementedException();
        }

        public void OnReceived()
        {
            throw new System.NotImplementedException();
        }

        public void Serialize(NetworkWriter writer)
        {
            throw new System.NotImplementedException();
        }
}
```

# Step 4: Determine which needs to be in sync
Now you must know what values must sync. In this example, we will play a sound on a player character for the clients. That means I need the `CharacterBody` of the player character. You have two choices here: You can either pass the `Vector3 position` of the player, or pass the `NetworkInstanceId` of the `CharacterBody.gameObject`. Either way will work. For the sake of demonstration, let's sync both.

# Step 5: Declare the variables then code in `Serialize` and `Deserialize`
Now we know that we will sync the `Vector3 position` and the `NetworkInstanceId netId` of the `CharacterBody.gameObject`. Declare them in the class that implemented the interface.
```c#
public class SyncSomething : INetMessage
{
        NetworkInstanceId netId;
        Vector3 position;

        // the methods...
}
```
Then you implement `Serialize`. `Serialize` is the method that will write the variables into the network coming from the caller of the machine. It will be used to send to the target clients or server. Order of writing them is important!
```c#
public class SyncSomething : INetMessage
{
        // other code
        public void Serialize(NetworkWriter writer)
        {
            writer.Write(netId);
            writer.Write(position);
        }
}
```