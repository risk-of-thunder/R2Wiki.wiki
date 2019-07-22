
### Get reference to local player

```C#
PlayerCharacterMasterController.instances[0].master
```

### GodMode for players

```C#
On.RoR2.HealthComponent.TakeDamage += (orig, self, damageInfo) => {
    var charComponent = self.GetComponent<CharacterBody>();
    if (charComponent != null && charComponent.isPlayerControlled)
    {
        return;
    }
    orig(self, damageInfo);
};
```

### Toggle the mouse
```C#
using R2API.Utils;

public int ToggleCursor()
{
    var pes = MPEventSystemManager.primaryEventSystem;
    pes.cursorOpenerCount = pes.cursorOpenerCount > 0 ? 0 : 1;
    return pes.cursorOpenerCount;
}
```

### Redirect the log output from the logfile to the game console
```C#
On.RoR2.RoR2Application.UnitySystemConsoleRedirector.Redirect += orig => { };
```

### MonoBehaviour process flow:

https://docs.unity3d.com/uploads/Main/monobehaviour_flowchart.svg